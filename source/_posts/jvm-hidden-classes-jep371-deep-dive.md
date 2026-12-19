---
title: 【JVM 底层】Hidden Classes 深度解析：JEP 371、弱引用可卸载类与框架动态生成的暗面
date: 2026-12-19 08:00:00
tags:
  - Java
  - JVM
  - Hidden Classes
  - JEP 371
  - 动态代理
  - 类加载
  - 面试
categories:
  - Java 底层
author: 东哥
---

# 【JVM 底层】Hidden Classes 深度解析

## 面试官：Lambda 生成的类是哪个 ClassLoader 加载的？为什么它卸载不掉？

如果你看过栈轨迹里的这种名字：

```text
at com.example.OrderService$$Lambda/0x0000000800c0a040.apply(<Unknown>:1000001)
```

或者用 `-verbose:class` 看到过 `com.example.Foo$$Lambda$14/0x0000000800c01000`，说明你已经在和 **Hidden Class（隐藏类，JEP 371）** 打交道了。

过去面试里问"Lambda 是怎么实现的"，标准答案是：`invokedynamic` + `LambdaMetafactory` + 运行时生成一个类。但再往下问：

1. 这个类为什么不在 `Class.forName` 的结果里？
2. 为什么它的 `getName()` 里带一个 `/0x...` 的后缀？
3. 它什么时候能被卸载？为什么以前动态生成的类总是泄漏 Metaspace？

答案就是 JDK 15 引入的 hidden class。它不是一个语法特性，而是给**框架和语言运行时**用的底层机制：允许定义一个"没有名字、无法被字节码引用、可被独立卸载"的类。

---

## 一、先看普通动态生成类的问题

在没有 hidden class 的年代，框架要动态生成一个类，通常有两条路：

### 路线 A：`ClassLoader.defineClass`

```java
Class<?> clazz = new MyClassLoader(parent).defineClass("com.example.Proxy$1", bytes, 0, bytes.length);
```

问题很直接：

- **必须起名字**。起了名字，其它代码就能通过 `Class.forName` 找到它；同一个 ClassLoader 里不能重复定义同名类，所以框架要不断生成 `Foo$1`、`Proxy$23` 这种名字，或者为每个类建一个 ClassLoader。
- **生命周期和 ClassLoader 绑定**。普通类只有在定义它的 ClassLoader 被回收时才能卸载。框架如果用"一个 ClassLoader 一个动态类"的办法，ClassLoader 数量会爆炸，内存开销大。
- **访问私有成员受限**。动态生成的类想访问宿主类的 private 成员，要么生成 package-private 桥接方法，要么用反射 `setAccessible(true)`。

### 路线 B：`sun.misc.Unsafe.defineAnonymousClass`

这条路以前被 Lambda、反射代理等大量使用。它能定义"匿名"类，但有几个硬伤：

- 需要访问 `sun.misc.Unsafe` 的非标准 API；
- 支持 constant-pool patching（把常量池里的某个位置替换成对象），这让它和 JVM 内部实现强耦合；
- 语义模糊，规范上没有保证，迁移成本高。

JEP 371 的目标就是提供一个**标准的、受支持的替代品**，同时把"不可发现、可卸载、可加入 nest"这三件事做成正式能力。

---

## 二、Hidden Class 到底是什么

用一句话概括：

> Hidden class 是由 `Lookup.defineHiddenClass` 定义的类，它**不能被其它类的字节码按名字引用**，不能通过 `Class.forName`/`ClassLoader.loadClass` 发现，可以通过 `Class` 对象反射使用，并且**可以在没有外部引用时被独立卸载**。

注意几个"不是"：

- **它不是匿名类**。它有名字，`Class.getName()` 能返回，只是这个名字不是合法的二进制名。
- **它不是 VM 匿名类（VM anonymous class）**。那是 `Unsafe.defineAnonymousClass` 的产物，没有标准 API 保障。
- **它不是把类藏起来不让你看见**。它只是不能被"按名字链接"，通过 `Class` 对象该反射还是能反射。

### 1. 名字长什么样

名字的构造规则（以 HotSpot 实现为例）：

```text
二进制名（内部形式） + '.' + JVM 选定的后缀
  com/example/Foo.1234
    ↓ 转成 Class.getName() 的形式
  com.example.Foo/1234
```

实际 HotSpot 的后缀通常是 `0x...` 形式，所以你会看到：

```text
com.example.OrderService$Generated/0x0000000800c0a040
```

这个字符串**既不是二进制名，也不是二进制名的内部形式**。它不能被 `ClassLoader.loadClass` 接受（`/` 不是合法二进制名字符），也不能被 `Class.forName` 加载。想拿到这个 `Class`，唯一的办法是保存 `defineHiddenClass` 返回的 `Lookup`，再调用 `lookupClass()`。

### 2. 几个反射行为

| 行为 | 结果 |
|---|---|
| `clazz.isHidden()` | `true` |
| `clazz.getCanonicalName()` | `null`（没有规范名） |
| `clazz.getName()` | `pkg.Name/0x...` 形式，不是二进制名 |
| `Class.forName(clazz.getName())` | 失败（不是合法二进制名） |
| `ClassLoader.loadClass(...)` | 找不到 |
| 反射访问 public 成员 | 可以 |
| 反射修改 hidden class 的 final 字段 | 抛 `IllegalAccessException`，即使 `setAccessible(true)` |
| Instrumentation 重定义/重转换 | 不允许 |

最后两条是 JEP 明确规定的限制：hidden class 的 `Class` 对象**不能被 Instrumentation agent 修改**，也不能被 JVM TI agent redefine/retransform；`final` 字段也不能通过 `Field.set` 改值。APM、热修复、Mock 框架在读到这里时要特别注意：**不要假设所有类都能被 retransform**。

### 3. 不能被当作类型使用

因为其它类无法在常量池里"按名字"引用 hidden class，所以：

- 不能把 hidden class 作为其它类的父类；
- 不能把它作为字段类型、方法返回类型、参数类型；
- 不能把它写进 `extends`/`implements`；
- 甚至 hidden class 自己也不能把自己当作字段类型或方法签名里的类型。

但这不妨碍它**在自身内部**直接 `new` 自己：hidden class 的字节码可以通过 `this_class` 的常量池项直接引用自己，不需要名字。框架通常通过 `Lookup.findConstructor(...).invoke()` 或反射创建实例。

---

## 三、API：怎么定义一个 hidden class

核心 API 只有一个：

```java
public Lookup defineHiddenClass(byte[] bytes, boolean initialize, ClassOption... options)
        throws IllegalAccessException
```

参数含义：

- `bytes`：完整的 ClassFile 字节；
- `initialize`：定义后是否立即执行 `<clinit>`；
- `options`：
  - `ClassOption.NESTMATE`：把 hidden class 加入 lookup class 所在的 nest，从而可以访问宿主类的 private 成员；
  - `ClassOption.STRONG`：让 hidden class 与定义它的 ClassLoader 保持和普通类一样的强关系（只有 ClassLoader 可回收时才能卸载）。默认不传，是**弱关系**。

返回值是一个新的 `Lookup`，它的 lookup class 就是新定义的 hidden class。想拿 `Class` 对象：

```java
Class<?> hiddenClass = hiddenLookup.lookupClass();
```

### 1. 第一个例子：用 ByteBuddy 生成字节，再用 hidden class 定义

假设我们在 `com.example` 包里：

```java
package com.example;

import net.bytebuddy.ByteBuddy;
import net.bytebuddy.description.modifier.Visibility;
import net.bytebuddy.implementation.FixedValue;

import java.lang.invoke.MethodHandles;
import java.lang.invoke.MethodHandles.Lookup;
import java.lang.invoke.MethodHandles.Lookup.ClassOption;
import java.lang.invoke.MethodType;

public class HiddenClassDemo {

    public static void main(String[] args) throws Throwable {
        // 1. 生成字节码：类名必须和 lookup class 在同一个运行时包里
        byte[] bytes = new ByteBuddy()
                .subclass(Object.class)
                .name("com.example.GeneratedWorker")
                .defineMethod("work", String.class, Visibility.PUBLIC)
                .intercept(FixedValue.value("done"))
                .make()
                .getBytes();

        // 2. 用当前类的 Lookup 定义 hidden class
        Lookup lookup = MethodHandles.lookup();
        Lookup hiddenLookup = lookup.defineHiddenClass(bytes, true, ClassOption.NESTMATE);

        Class<?> type = hiddenLookup.lookupClass();
        System.out.println(type.getName());          // com.example.GeneratedWorker/0x...
        System.out.println(type.isHidden());         // true
        System.out.println(type.getCanonicalName()); // null

        // 3. 通过 Lookup 创建实例并调用方法
        Object instance = hiddenLookup
                .findConstructor(type, MethodType.methodType(void.class))
                .invoke();
        Object result = hiddenLookup
                .findVirtual(type, "work", MethodType.methodType(String.class))
                .invoke(instance);
        System.out.println(result);                  // done
    }
}
```

几个容易踩的点：

- **包必须一致**。`lookup.defineHiddenClass` 要求类字节的运行时包和 lookup class 的运行时包相同，否则 `IllegalAccessException`。例子中生成类名是 `com.example.GeneratedWorker`，lookup class 也在 `com.example`，所以通过。不同 ClassLoader 下即使包名相同也不是同一个运行时包。
- **`NESTMATE` 需要权限**。lookup 需要拥有 `PRIVATE` 和 `MODULE` 访问权限。`MethodHandles.lookup()` 在类内部调用时是 full privilege 的，满足条件；`MethodHandles.publicLookup()` 不行。
- **`initialize=true`** 会在这个时刻执行静态初始化。如果静态初始化依赖外部资源，请注意定义时的异常会直接抛出来。

### 2. 直接 `defineHiddenClass` 和 `defineClass` 的对比

| 维度 | `Lookup.defineClass` | `Lookup.defineHiddenClass` |
|---|---|---|
| 名字 | 必须是合法二进制名 | 名字由 JVM 生成，不可被按名引用 |
| 可发现性 | `Class.forName` 可找到 | 不可通过名字发现 |
| 生命周期 | 跟随定义类加载器 | 默认弱引用，可独立卸载 |
| nest 成员 | 定义时不能动态加入 | 可传 `NESTMATE` 动态加入 |
| final 字段反射修改 | 可以（需 `setAccessible`） | 不可以 |
| Instrumentation retransform | 可以 | 不可以 |

---

## 四、生命周期：为什么它"天然可卸载"

这是 hidden class 最核心的价值，也是最容易误解的地方。

### 普通类

普通类与定义它的 ClassLoader 是强关系：Class 对象引用 ClassLoader，ClassLoader 里也有已加载类的表。只要 ClassLoader 还活着，它定义的普通类通常不能被卸载（因为 ClassLoader 随时可能被要求再次加载同名类，重新执行静态初始化会产生不可预期行为）。

所以框架想卸载一个动态类，只能连 ClassLoader 一起扔——这就是"每个类一个 ClassLoader"方案的由来，代价很大。

### Hidden class

Hidden class **不是由 ClassLoader 加载的**，JEP 原文的说法是：没有任何 ClassLoader 被记录为它的 initiating loader，也不会为它生成 loading constraints。它只有一个"名义上的 defining ClassLoader"，用来解析它引用的其它类型。

因此：

- 默认情况下（不传 `STRONG`），当**没有任何活引用指向 hidden class 的实例或 `Class` 对象**时，它就可以被卸载，**即使定义它的 ClassLoader 还活着**；
- 只要还有活引用（实例、`Class`、`Lookup`）指向它，它就会保持自己的名义 ClassLoader 存活；
- 如果传了 `ClassOption.STRONG`，它就和普通类一样，只有 ClassLoader 被回收时才能卸载。

这条规则直接决定了两个实践问题：

1. **每次调用都 `defineHiddenClass` 会不断产生新类**。即使你只调用 `work()` 一次，类也不会自动消失，除非对应的实例和 `Class` 引用都被回收。高频路径上应该缓存类/实例，而不是每次生成。
2. **静态字段是每个 hidden class 定义一份**。每次 `defineHiddenClass` 都是一个新的类，静态状态不共享。不要指望"我改了这个 hidden class 的 static 字段，下次生成的类能看到"。

### 一个故意制造泄漏的例子

```java
// 错误示范：把 Class 放进静态 Map，永不清理
private static final Map<String, Class<?>> CACHE = new ConcurrentHashMap<>();

public Class<?> define(String key, byte[] bytes) throws IllegalAccessException {
    return CACHE.computeIfAbsent(key, k -> {
        try {
            return MethodHandles.lookup().defineHiddenClass(bytes, true).lookupClass();
        } catch (IllegalAccessException e) {
            throw new RuntimeException(e);
        }
    });
}
```

如果 `key` 无限增长，`CACHE` 就无限增长，hidden class 也永远卸载不了，Metaspace 会一直涨。缓存要有上限（LRU）或者用弱引用；缓存 key 也要能区分字节码版本。

---

## 五、Nestmate：为什么 Lambda 能访问宿主类的 private 方法

JEP 181 在 Java 11 引入了 nest（巢）的概念：同一个 nest 的类可以互相访问 private 成员，而不需要生成桥接方法。普通类的 nest 关系是**静态**的：宿主类在 class 文件里用 `NestMembers` 列出成员，成员用 `NestHost` 指向宿主。

动态生成的类在编译期不知道宿主是谁，没法提前写进 `NestMembers`。hidden class 的 `NESTMATE` 选项解决了这个问题：**在定义时把 hidden class 动态加入 lookup class 所在的 nest**。

Lambda 就是典型用法：

```java
public class LambdaHost {
    private int base = 41;

    Runnable r = () -> System.out.println(base + 1);
}
```

这个 lambda 的函数体被 `LambdaMetafactory` 定义成 hidden class，并以 `NESTMATE` 加入 `LambdaHost` 的 nest，所以它能直接访问 `base`，不需要把 `base` 复制到一个"捕获对象"里再通过字段访问（当然 lambda 捕获的局部变量仍然要走合成参数或字段，但 private 成员访问是 nest 机制保障的）。

几个细节：

- `getNestHost()`、`isNestmateOf()` 对 hidden class 正常工作；
- `getNestMembers()` **不会返回动态加入的 hidden class**。JEP 明确说这是有意为之：hidden class 是不可发现的实现细节，不应该通过 nest 成员枚举泄漏出去；
- `NESTMATE` 只影响访问权限，不改变生命周期（除非同时传 `STRONG`）。

---

## 六、框架里谁在用

JEP 371 里点名了 JDK 内部的几个使用者：

| 使用者 | 用途 |
|---|---|
| `LambdaMetafactory` | 为 lambda 表达式定义函数体类 |
| `StringConcatFactory` | 为字符串拼接生成方法 |
| `LambdaForms` | `MethodHandle` 的组合与适配 |

这些场景的共同点是：**生成的类只被框架自己用，不应该被别人按名字找到，也应该能随时卸载**。

第三方生态里，字节码生成库（ByteBuddy 等）、表达式引擎、序列化/映射框架、Mock 框架都在不同程度上使用或支持 hidden class。你在业务代码里直接用的机会不多，但面试问"为什么动态代理/ Lambda 不泄漏了"、"为什么 Arthas 有时看不到某些类"时，这个概念就是答案。

---

## 七、调试和观测：它藏在哪里

### 1. 栈轨迹默认不显示

出于"实现细节不干扰业务排查"的考虑，**hidden class 的方法帧默认不出现在栈轨迹里**。`Throwable.getStackTrace()`、`Thread.getStackTrace()`、`StackWalker` 默认都会跳过。

如果需要看到：

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+ShowHiddenFrames ...
```

打开后你会看到 `Foo/0x...` 形式的帧。

### 2. `-verbose:class`

```bash
java -verbose:class ...
```

会打印类的加载信息，hidden class 的名字也可能出现在其中（名字带 `/0x...`）。注意它显示的是 JVM 生成的名称，不是人类可读的类名。

### 3. JFR 与 JVM TI

JEP 371 扩展了 JVM TI 和 JDI，支持判断类是否为 hidden、把 hidden class 纳入"已加载类"列表、发送 hidden class 创建事件。JFR 的类加载事件里也能看到 hidden class。采集类加载/卸载指标时，不要假设所有类都有合法的二进制名。

### 4. 堆转储和 Metaspace

hidden class 的 `Class` 对象和元数据仍然占 Metaspace。如果堆转储里看到大量 `pkg.Foo/0x...` 的 Class 对象，说明动态类没有被卸载。排查方向：

- 是否有静态缓存持有 `Class`/实例；
- 是否有 `ThreadLocal` 持有实例；
- 是否有监听器、回调注册表没有注销；
- 是否每个请求都在 `defineHiddenClass`。

> 注意：hidden class 不能被 retransform，意味着某些依赖"类重定义"的在线诊断/热修复工具对它们无效。这不是 bug，是设计约束。

---

## 八、生产踩坑清单

### 坑 1：每次请求都生成 hidden class

```java
// 不要这样
public Object handle(byte[] scriptBytes) {
    Lookup lookup = MethodHandles.lookup();
    Lookup hidden = lookup.defineHiddenClass(scriptBytes, true, ClassOption.NESTMATE);
    ...
}
```

`defineHiddenClass` 本身比 `ClassLoader.defineClass` 轻，但仍然是类定义：要解析字节码、分配元数据、可能触发 JIT。高 QPS 下会打爆 Metaspace 和类加载相关的锁。**按字节码哈希/脚本版本缓存**。

### 坑 2：静态缓存没有上限

见上一节的例子。缓存要么有容量上限，要么用 `WeakHashMap`/弱引用；缓存 key 要包含字节码版本，避免"脚本更新了但还在用旧类"。

### 坑 3：序列化

Java 原生序列化在反序列化时会根据流里的类名去 `Class.forName` 加载类。hidden class 的名字不是合法二进制名，**反序列化会失败**。不要把 hidden class 用作需要 Java 序列化的 DTO、Session 属性或 RPC 参数类型。

### 坑 4：反射框架按名字找类

Spring、MyBatis、Jackson 等框架的很多路径会通过 `Class.forName`、`getDeclaredClasses`、`getNestMembers` 查找类。hidden class 在这些路径里是"不可见"的。把 hidden class 当作普通 bean 注册到容器里，大概率会以奇怪的方式失败。

### 坑 5：Agent/APM 的 retransform 假设

很多 APM 或热修复工具会对"所有已加载类"做 retransform。hidden class 不在可修改范围内，工具需要跳过它们（或通过 JVM TI 的 hidden class 事件单独处理）。如果你在写 agent，记得检查 `Instrumentation.isModifiableClass()`，不要把"修改失败"当成业务异常。

### 坑 6：NESTMATE + 不受信任的字节码

`NESTMATE` 会让生成的类获得宿主类的 private 访问权。**绝对不要把用户输入直接编译成字节码再用 `NESTMATE` 定义**——这等于把代码注入和私有成员访问一起交出去。动态脚本/表达式求值要用独立的沙箱（类加载器隔离、权限控制、资源限额），不要图省事用 hidden class。

### 坑 7：类卸载的引用链

即使默认是弱关系，只要有一条强引用链，类就卸载不掉：

```text
Spring 单例 → 动态代理对象 → hidden class 实例 → hidden class Class → ClassLoader
```

排查泄露时，用堆转储找 hidden class 的实例，顺着 GC Roots 看是谁持有它。常见持有者：静态 Map、单例的字段、ThreadLocal、未注销的监听器、线程池里的任务。

---

## 九、和普通类的选型对比

| 场景 | 建议 |
|---|---|
| Lambda、方法引用 | JDK 自动用 hidden class，无需关心 |
| 一次性、可丢弃的代码生成（表达式求值、脚本） | hidden class + 版本化缓存 |
| 需要被其它类按名字引用、需要作为 bean/字段类型 | 普通类（`defineClass`） |
| 需要长期驻留、与框架生命周期一致 | 普通类或 hidden + `STRONG` |
| 需要 Java 序列化/反序列化 | 普通类 |
| 需要被 Java Agent 修改 | 普通类（hidden 不可 retransform） |
| 每个请求都想生成一个新类 | 重新思考：缓存，或者改用解释执行 |

---

## 十、面试常见追问

**问：hidden class 和匿名内部类有什么区别？**

匿名内部类在编译期生成 `Outer$1.class`，有正常的二进制名，能被 `Class.forName` 找到（虽然名字带 `$1`）；hidden class 是运行时定义的，名字不可按名引用，不能被 `Class.forName` 发现，并且可以独立于 ClassLoader 卸载。两者只是"看起来都没有名字"，机制完全不同。

**问：为什么 Lambda 用 hidden class 之后就不泄漏了？**

以前 Lambda 用 `Unsafe.defineAnonymousClass` 生成 VM 匿名类，或者用普通类加载，类的生命周期容易和 ClassLoader 绑在一起；现在用 hidden class，默认是弱关系，lambda 实例和 Class 引用被回收后类就可以卸载，不再需要为每个 lambda 创建一个 ClassLoader，也不需要生成大量永久占用的类。

**问：`NESTMATE` 和 `STRONG` 能一起用吗？**

可以，两个 `ClassOption` 不冲突。`NESTMATE` 决定访问权限，`STRONG` 决定生命周期。比如一个需要长期驻留、又要访问宿主 private 成员的生成类，可以同时传这两个。

**问：hidden class 能继承普通类吗？**

可以。hidden class 的字节码里可以写 `extends SomeBase`，只要 `SomeBase` 能被它的名义 ClassLoader 解析。限制是反过来：其它类不能继承 hidden class，因为无法按名字引用它。

**问：能不能通过反射绕过限制，把 hidden class 当普通类注册到 Spring？**

技术上你可以拿到 `Class` 对象并做很多反射操作，但 Spring 的 bean 定义、类型匹配、按名字查找类等路径大量依赖 `Class.forName`/类名，hidden class 在这些路径上不可发现。强行注册是在和框架的假设对抗，不建议。需要给容器用的类就用普通类。

---

## 总结

- Hidden class 是 JDK 15（JEP 371）引入的标准机制：**不可按名引用、不可通过类加载器发现、可独立卸载、可动态加入 nest**；
- 通过 `Lookup.defineHiddenClass(bytes, initialize, options)` 定义，`options` 有 `NESTMATE`、`STRONG`；
- 默认弱生命周期：没有实例/`Class`/`Lookup` 引用即可卸载，和 ClassLoader 是否存活无关；
- 不能作为其它类的父类/字段类型，不能被 Instrumentation retransform，final 字段不能反射修改；
- 栈轨迹默认隐藏，`-XX:+ShowHiddenFrames` 可以看到；
- 框架使用的核心场景是 lambda、字符串拼接、方法句柄适配；业务里用要缓存、控生命周期、别碰序列化和按名查找。
