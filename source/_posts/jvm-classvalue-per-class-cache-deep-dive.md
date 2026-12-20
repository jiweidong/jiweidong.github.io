---
title: 【JVM 底层】ClassValue 深度解析：每类缓存的正确姿势、类卸载边界与并发陷阱
date: 2026-12-20 08:00:00
tags:
  - Java
  - JVM
  - ClassValue
  - 类加载
  - 缓存
  - 面试
categories:
  - Java 底层
author: 东哥
---

# 【JVM 底层】ClassValue 深度解析

## 面试官：我要给每个 Class 缓存一份元数据，用 `ConcurrentHashMap<Class<?>, Meta>` 有什么问题？

答案是：**ClassLoader 永远卸载不掉**。

`ConcurrentHashMap` 的 key 是 `Class` 的强引用，你的缓存是静态的（挂在某个类的 static 字段上），于是引用链变成：

```
静态缓存 Map ──强引用──▶ Class ──▶ ClassLoader ──▶ 所有它加载的类 + 元数据
```

只要你的应用跑在会反复创建/销毁 ClassLoader 的环境里（热部署、插件化、SPI 容器、动态编译、测试框架），这条链就会把每一个旧的 ClassLoader 连同它加载的全部类钉在 Metaspace 里。你观察到的现象是：**Full GC 之后 Metaspace 不降，`jmap -clstats` 里 ClassLoader 数量只增不减**。

有人会换 `WeakHashMap<Class<?>, Meta>`，但 WeakHashMap 是 `synchronized` 的（并发读也要抢锁），而且它的 value 是强引用——如果 value 里恰好引用了 `Class`、`MethodHandle`、`Constructor`、`Lookup`，或者更糟，引用了 ClassLoader，那么"弱 key"只是个装饰：**value 强引用 key**，一样卸载不掉。

JDK 7 引入的 `ClassValue<T>` 就是为这个场景设计的。

---

## 一、ClassValue 的定位：把缓存挂在 Class 身上

API 只有三个方法：

```java
public abstract class ClassValue<T> {
    protected abstract T computeValue(Class<?> type);
    public T get(Class<?> type)          // 取值，未计算则调用 computeValue
    public void remove(Class<?> type)    // 让某个类的缓存失效
}
```

它的存储模型是：

```
Class 对象
 └── classValueMap（JDK 内部字段）
      ├── ClassValue#1  →  value（该类对应的缓存）
      ├── ClassValue#2  →  value
      └── ...
```

**缓存表就长在 Class 对象内部**。这一点是整个设计的关键：

- 不需要全局 Map，没有全局锁竞争；
- `Class` 不可达时，它身上的表和表里的 value 一起变成垃圾，**不会反向钉住 ClassLoader**；
- `get()` 的缓存命中路径只是"从这个类自己的表里按 ClassValue 查一下"，不需要 hash 一个 `Class`、不需要装箱、不需要走 `ConcurrentHashMap` 的分段锁。

于是同一个 `ClassValue` 可以服务所有类，而每个类各有一份值：

```java
public class SerializerRegistry {
    private static final ClassValue<BeanMeta> META = new ClassValue<>() {
        @Override
        protected BeanMeta computeValue(Class<?> type) {
            return BeanMeta.introspect(type);   // 反射一次，缓存下来
        }
    };

    public static BeanMeta metaOf(Class<?> type) {
        return META.get(type);
    }
}
```

---

## 二、版本号与 remove：它不是"一次性"缓存

每个缓存条目内部维护一个版本状态：**未计算 / 计算中 / 已计算**。`remove(type)` 做的事情是把该条目的版本失效，于是下一次 `get(type)` 会重新调用 `computeValue`。

JDK 文档明确写了两条约束，很多人没读过：

1. **`computeValue` 可能被多次调用**。多个线程同时 `get` 同一个尚未计算的类时，可能都进入 `computeValue`；`remove` 之后也会重算。
2. 因此 `computeValue` 必须是**幂等、线程安全、无副作用**的：不要在里面注册全局监听、不要往静态列表里 add、不要发消息。它只应该"算出一个值并返回"。

```java
// 错误示范：computeValue 里有副作用，并发下会重复执行
static final ClassValue<Audit> BAD = new ClassValue<>() {
    @Override protected Audit computeValue(Class<?> type) {
        auditLog.add(type.getName());   // 可能执行多次
        return new Audit(type);
    }
};
```

如果 `computeValue` 抛异常，该值不会被缓存，异常会从 `get()` 抛出；下次 `get` 会再算一遍。所以**"把异常当缓存"是危险的**：一个总是抛异常的 computeValue 会让每次 get 都付出反射成本，还会把异常栈刷满。

---

## 三、为什么它能不阻止类卸载

这是面试里最能区分"用过"和"理解过"的一题。

`ClassValue` 的值存在 Class 的 `classValueMap` 里。当 Class 不可达、被卸载时，**map 和 value 一起被回收**。所以：

```java
static final ClassValue<byte[]> CACHE = ...;  // 静态的 ClassValue 实例
// CACHE 只持有"怎么算"，不持有"算给谁"
```

引用关系里没有一条"全局表 → Class"的边，只有"Class → 表 → value"。Class 本身被 ClassLoader 引用，ClassLoader 由应用程序引用；当 ClassLoader 不再被引用，整条链一起消失。

但要注意三个**例外**，它们会让这个设计失效：

### 例外 1：value 被外部持有

```java
static final List<Object> GLOBAL = new ArrayList<>();  // 全局静态

static final ClassValue<Object> CV = new ClassValue<>() {
    @Override protected Object computeValue(Class<?> type) {
        Object v = new Something(type);     // 内部持有 type
        GLOBAL.add(v);                      // ← 外部静态引用
        return v;
    }
};
```

`GLOBAL` 强引用了 value，value 强引用了 `Class`，Class 强引用了 ClassLoader。ClassValue 帮不了你，因为**是你自己把 value 挂到了全局根上**。

### 例外 2：value 里放了 MethodHandle / Lookup / Constructor

这些对象直接引用 `Class` 或方法所在的类。如果它们只在 value 里，没问题（循环引用不影响回收）；一旦被别处逃逸（例如放进了线程池队列、`ThreadLocal`、静态注册表），就会把 Class 拽回来。**`ThreadLocal` 是这类泄漏的高发区**：线程池的线程生命周期等于应用生命周期，ThreadLocal 里的 value 让 ClassLoader 无法回收，除非显式 `remove()`。

### 例外 3：`remove` 用得太随意

有些热部署框架会在 reload 时遍历所有类调 `remove`，或者反过来忘记 `remove`。前者代价高（所有类都要重算，且并发下会重复计算），后者表现为"代码热更新了，但缓存里还是老逻辑"。

**建议**：`remove` 只在"确定这个类的语义变了"时调用（如插件热替换），不要做成周期性的"清缓存"。

---

## 四、并发：版本号机制的三个陷阱

### 陷阱 1：重算期间的重复计算

`computeValue` 被两个线程同时执行时，**两个都会算完**，最后一个写入的生效。所以：

- `computeValue` 要便宜，或者内部用双检锁/单例模式；别在里面做 JIT 级别的重活；
- 不要依赖"只执行一次"。要真只执行一次，需要额外一层 `computeIfAbsent` 语义，用 `ClassValue` 配一个 `ConcurrentHashMap` 或者 `AtomicReference` 自己兜。

### 陷阱 2：递归调用可能栈溢出

如果 `computeValue(A.class)` 里又去 `get(A.class)`，因为值还没写入，会再次进入 `computeValue`，无限递归。写的时候必须保证：**computeValue 不依赖自身的缓存结果**。

### 陷阱 3：多个 ClassValue 互相依赖的死锁

这是生产上真实会出现的一类问题：

```
线程1: A.get(X) → A.computeValue 里调用 B.get(X)
线程2: B.get(X) → B.computeValue 里调用 A.get(X)
```

两个线程分别占据了 A 和 B 的条目、互相等待对方算完，就形成循环等待。**规避方式很简单：建立"缓存依赖方向"，让 ClassValue 的 computeValue 只做"叶子计算"，不跨 ClassValue 调用**。如果确实要跨，用一个统一的 `MetaRegistry`（单一 ClassValue，里面一次算完所有元数据），而不是拆成多个互相依赖的 ClassValue。

---

## 五、一个实战例子：用 ClassValue 缓存 Lambda 生成的属性访问器

比反射 `Field.get` 快一个量级，比"每次调用都 `LambdaMetafactory`"更是快得多。关键是**结果要按类缓存**，这里正好用 ClassValue：

```java
@FunctionalInterface
public interface PropertyGetter {
    Object get(Object bean);
}

final class GetterRegistry {

    private static final ClassValue<Map<String, PropertyGetter>> CACHE = new ClassValue<>() {
        @Override
        protected Map<String, PropertyGetter> computeValue(Class<?> type) {
            try {
                // 私有字段需要 privateLookupIn；类型在未命名模块时可直接用 lookup()
                MethodHandles.Lookup lookup = MethodHandles.privateLookupIn(
                        type, MethodHandles.lookup());

                Map<String, PropertyGetter> map = new HashMap<>();
                for (Field f : type.getDeclaredFields()) {
                    if (Modifier.isStatic(f.getModifiers())) continue;

                    MethodHandle getter = lookup.unreflectGetter(f);
                    CallSite site = LambdaMetafactory.metafactory(
                            lookup,
                            "get",
                            MethodType.methodType(PropertyGetter.class),
                            MethodType.methodType(Object.class, Object.class),
                            getter,
                            MethodType.methodType(f.getType(), type));

                    map.put(f.getName(), (PropertyGetter) site.getTarget().invoke());
                }
                return Map.copyOf(map);
            } catch (Throwable t) {
                throw new IllegalStateException("introspect failed: " + type, t);
            }
        }
    };

    static PropertyGetter getter(Class<?> type, String field) {
        PropertyGetter g = CACHE.get(type).get(field);
        if (g == null) {
            throw new IllegalArgumentException(type.getName() + "." + field + " not found");
        }
        return g;
    }
}
```

几个细节：

- `map.put` 之后 `Map.copyOf`，避免调用方拿到可变 map；
- `computeValue` 抛的 `Throwable` 要包成 `IllegalStateException`，否则 `Error`（例如 `InaccessibleObjectException` 是 `RuntimeException`）会直接穿透，难以定位；
- `privateLookupIn` 在模块化环境下要求目标包**未被强封装**（`opens`/`exports`），否则抛出 `IllegalAccessException`。这跟测试和热部署框架踩的是同一个坑（可参考《JDK 强封装与 --add-opens 治理》）；
- 这段代码本身**不持有任何全局列表**，所以类卸载时 Map 与 Lambda 类一起被回收。

---

## 六、与其它方案的对比

| 方案 | 阻断类卸载？ | 并发性能 | 失效控制 | 适用场景 |
|---|---|---|---|---|
| `ConcurrentHashMap<Class<?>, V>`（static） | **会**（强 key） | 好（分段/CAS） | `remove(key)` | 类生命周期与进程一致（应用类） |
| `WeakHashMap<Class<?>, V>` | 不一定（value 可能反引用） | 差（全表 synchronized） | 依赖 GC 清理 | 极低并发的小工具 |
| `ClassLoader` 级 map（挂在 loader 上） | 不会（loader 回收则表回收） | 好 | 随 loader 失效 | SPI / 插件容器，能拿到 loader |
| `ClassValue<V>` | 不会（表挂在 Class 内） | 好（无全局锁） | `remove(type)` | **per-class 元数据缓存的默认选择** |
| `ThreadLocal` 缓存类型信息 | 会（线程池长命） | 最好（无竞争） | 手动 remove | 高频热点且线程私有，须极其小心 |

结论：**只要能表达成"每个 Class 一份值"，就优先 ClassValue。** 只有当 key 不是 Class（比如 `(Class, String field)` 或 `(Class, Locale)`）时，才需要在 ClassValue 的值里再套一层 Map——就像上面的 `GetterRegistry`。

---

## 七、和 Hidden Class 的关系

JEP 371 的 Hidden Class 也是 Class 对象，只是没有二进制名、不可被普通反射查找、生命周期默认弱。用 ClassValue 缓存它们没有问题：条目挂在该隐藏 Class 上，隐藏类卸载时条目一起走。

但要注意：**隐藏类的数量可能极大**（Lambda、动态代理、序列化代理、字节码框架每生成一次就是一个类）。如果你的 ClassValue 的 value 里还有大对象或原生资源，类卸载前它们不会释放；再叠加 `computeValue` 的重复计算（隐藏类通常一次性使用，缓存收益极低），就不划算。**隐藏类不适合做 per-class 缓存**，它的正确用法是"生成即用、用完即弃"。

---

## 八、怎么验证"没有泄漏"

```bash
# 1) 类加载器统计：看数量是否随重部署单调增长
jcmd <pid> VM.classloader_stats

# 2) 类直方图：看哪些类的实例/占用异常
jcmd <pid> GC.class_histogram

# 3) 堆 dump 后按 ClassLoader 查（MAT / JProfiler）
jmap -dump:live,format=b,file=heap.hprof <pid>
```

Metaspace 的观测还可以配合 `jcmd <pid> VM.metaspaces`（或 `-XX:+PrintMetaspaceStatistics` 在特定版本）以及 NMT 的 `Class` 分类。判断标准不是"Metaspace 有波动"，而是**在触发若干次 Full GC、且旧 ClassLoader 已无强引用后，Metaspace 是否能回到基线附近**。回不去，再去查是谁拉住了 ClassLoader——第一步就是搜索所有 `static` 容器里有没有 `Class`、`MethodHandle`、`Lookup`、`Constructor`。

---

## 九、面试追问

**Q1：ClassValue 和 ThreadLocal 有什么区别？**
ThreadLocal 是**每线程**一份，典型问题是线程池复用导致脏数据/泄漏，需要 `remove()`；ClassValue 是**每 Class** 一份，生命周期与 Class 绑定、随卸载自动清理。两者都可以做缓存，但维度不同：ClassValue 用来放"类的元数据"，ThreadLocal 用来放"线程的状态"。不要用 ThreadLocal 存 per-class 元数据（线程池长命 + Key 是 Class → 类卸载不了）。

**Q2：`ClassValue.get` 的缓存命中要加锁吗？**
不需要全局锁。值挂在 Class 自身的表里，命中路径是读该表的条目；只有未命中/版本失效时才可能进入计算并同步。也就是说**稳态是读多写零**，这也是它比"全局 ConcurrentHashMap"更轻的原因之一。

**Q3：一个 ClassValue 的 value 是可变对象，有并发问题吗？**
有。ClassValue 只保证"每个类拿到同一个引用"，不保证 value 自身线程安全。如果需要可变，要么在 value 内做同步（如 `ConcurrentHashMap`），要么返回不可变对象 + `remove` 后重建。

**Q4：能不能用 ClassValue 缓存 Spring Bean？**
方向错了。Bean 是"每个容器/每个实例"的东西，维度不是 Class；而且 Spring 已经用单例池管理，缓存 Bean 到 ClassValue 会制造循环引用与生命周期混乱。ClassValue 适合无状态、可重建、纯计算的元数据（序列化器、校验器、访问器、类型描述）。

**Q5：类卸载时，ClassValue 的 value 里的 `Cleaner` 会执行吗？**
会走正常的 GC 路径：Class 不可达 → 表和 value 一起不可达 → 若 value 关联了 `Cleaner`/`PhantomReference`，按引用处理流程回收。但**不要依赖 ClassValue 做资源释放的时机保证**，显式 `close` 仍然必须有。

---

## 十、一页速查

| 问题 | 结论 |
|---|---|
| 数据结构 | 值挂在 Class 内部的 ClassValueMap |
| 类卸载 | 不阻止；表随 Class 一起回收 |
| 计算次数 | `computeValue` 可能多次执行，必须幂等 |
| 失效 | `remove(type)`，下一次 get 重算 |
| 并发 | 无全局锁，但有重复计算与跨 ClassValue 死锁风险 |
| 反模式 | value 逃逸到静态容器 / ThreadLocal / 线程池 |
| 适用 | per-class 纯计算元数据：序列化器、访问器、类型校验 |
| 不适用 | 隐藏类、Bean、需要"只算一次"的重资源 |

一句话：**`ClassValue` 不是"更快的 ConcurrentHashMap"，它是"把缓存的所有权交给 Class"**——理解这句话，就能理解它为什么不泄漏、以及为什么你一旦把 value 泄出去，它就失效了。
