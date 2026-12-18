---
title: 【Java 基础】Compact Strings 深度解析：Latin-1/UTF-16 双编码、内存账与 JDK 9 之后的字符串真相
date: 2026-12-18 08:00:00
tags:
  - Java
  - JVM
  - String
  - Compact Strings
  - 内存优化
categories:
  - Java 基础
author: 东哥
---

# 【Java 基础】Compact Strings 深度解析

## 前言

面试里问「String 为什么不可变」，大部分人都能答：`final class`、`private final char[]`、不提供修改方法、`substring` 不共享底层数组（JDK 7 之后）。

但如果面试官接着问一句：

> 「那 `String` 里面的 `char[]` 是什么时候没的？」

很多人就卡住了。

JDK 9 的 JEP 254（Compact Strings）把 `String` 的内部存储从 `char[]` 换成了 `byte[]`，并额外引入了一个 `byte coder` 字段。从此，一个只含 ASCII 字符的字符串，在堆里只需要原来一半的字符数据空间。这个改动看起来很小，实际上牵动了 `String` 的几乎每一个方法、JIT intrinsic、序列化、反射、G1 字符串去重，以及 JDK 9 升级时一堆「反射读 `String.value` 报类型转换异常」的线上事故。

这篇把 Compact Strings 拆开讲：结构、编码选择、升级路径、内存账、性能影响、坑，以及面试怎么答。

## 一、JDK 8 之前：一个 char 两字节，一半可能白装

`String` 在 JDK 8 里是这样的：

```java
public final class String {
    private final char[] value;
    private int hash; // Default to 0
    // ...
}
```

Java 的 `char` 是 UTF-16 code unit，固定 2 字节。这个设计换来两个好处：

- `length()`、`charAt(i)` 都是 O(1)，下标就是数组下标；
- 任意 Unicode 字符（BMP 内）可以直接按 char 处理，代理对才需要额外逻辑。

但在真实系统里，绝大多数字符串是 ASCII 或 Latin-1 范围：HTTP header、JSON key、日志、枚举、ID、URL、英文商品名。它们的每个字符高 8 位全是 0，却占了两个字节。对一座堆里 40% 都是 String 的服务来说，这不是小浪费。

一个粗略的账：

| 字符串 | char[] 版本 | byte[]（Latin-1）版本 |
|---|---|---|
| `"orderId"`（7 字符） | 16 + 14 = 30 → 32B | 16 + 7 = 23 → 24B |
| 20 字符 ASCII | 16 + 40 = 56B | 16 + 20 = 36 → 40B |
| 20 字符中文（UTF-16） | 16 + 40 = 56B | 16 + 40 = 56B（不省） |

注意：中文在 UTF-16 下仍然是 2 字节一个 char，`byte[]` 里就是 4 字节一个字符（两个 char 的字节），所以**非 Latin-1 的字符串不会省任何空间，只会多一个 coder 字段**。Compact Strings 不是「把 String 变成 UTF-8」，这个误解一定要纠正。

## 二、JDK 9 之后的结构：byte[] + coder

JDK 9 之后（JDK 17/21 也一样），`String` 的核心字段是：

```java
public final class String {
    private final byte[] value;
    private final byte coder;   // LATIN1 = 0, UTF16 = 1
    private int hash;
    private boolean hashIsZero;
}
```

类注释里写得很清楚：

- `value` 是字节数组，编码由 `coder` 决定；
- `coder == 0`：每个字节是一个 Latin-1 字符，`value.length == String.length()`；
- `coder == 1`：每两个字节是一个 UTF-16 code unit，`value.length == String.length() * 2`；
- 默认开启，`-XX:-CompactStrings` 可关闭（关闭后所有字符串走 UTF-16 路径）。

| 属性 | Latin-1 | UTF-16 |
|---|---|---|
| `coder` | 0 | 1 |
| 每字符字节数 | 1 | 2 |
| `charAt(i)` | `(char) value[i]` | `getChar(value, i)`（读两个字节） |
| `length()` | `value.length` | `value.length >> 1` |
| 升级触发 | 出现 `c > 0xFF` 的字符 | 一旦升级不会降级 |

`-XX:-CompactStrings` 的实际效果是：所有字符串都用 UTF-16 存，连创建时都不去判断能否压缩。什么时候该关？几乎没有场景，除非有 JNI/Agent 代码假定了 UTF-16 布局，或者你要做非常特殊的字符串布局实验。生产上不要关。

### 2.1 升级只发生一次，降级不会发生

字符串创建时，JDK 会先判断能不能压缩：

```java
// String 构造/拼接的示意逻辑
static byte[] compress(char[] val, int off, int len) {
    // 扫描一遍，发现任何 c > 0xFF 就返回 null，走 UTF16
}
```

所以：

- `"abc"` → Latin-1；
- `"abc中文"` → UTF-16；
- `"abc".concat("中文")` → 两边 coder 不同，结果 UTF-16；
- 后续即使 `substring` 把所有中文都截掉了，结果仍然是 UTF-16（`substring` 会继承 coder，除非显式重新压缩——JDK 实际实现里 `substring` 保留 coder，不做降级）。

这就是为什么「一个超长字符串里混了一个 emoji，整串都变成 2 字节/字符」。如果内存敏感，且确定要做纯 ASCII 的切片，可以在边界上用 `new String(bytes, LATIN1)` 之类的路径重新构造（但通常不值得，除非你确实有超大文本）。

### 2.2 为什么不用 UTF-8？

这是一个高频追问。UTF-8 对 ASCII 也是 1 字节，看起来更省。但 `String` 的 API 契约要求：

- `length()` 返回 UTF-16 code unit 数；
- `charAt(i)` O(1)。

UTF-8 是变长编码，一个中文字符 3 字节、emoji 4 字节，按字节下标无法 O(1) 定位第 i 个 char，`charAt` 会退化成 O(n)，`length()` 也要额外维护或扫描。而 Latin-1 是定长 1 字节、UTF-16 是定长 2 字节，两种都能 O(1)。**定长编码才能保住 String 的随机访问语义**，这是选择 Latin-1 + UTF-16 而不是 UTF-8 的核心原因。

另外，`String` 的「外部编码」和「内部编码」是两回事：网络/文件里是 UTF-8，进 JVM 后可能变成 Latin-1 或 UTF-16；`getBytes(UTF_8)` 会做转码。内部用什么不影响对外的字符语义。

## 三、方法分发：StringLatin1 与 StringUTF16

`String` 的方法基本都变成「按 coder 分发」：

```java
public char charAt(int index) {
    if (isLatin1()) {
        return StringLatin1.charAt(value, index);
    } else {
        return StringUTF16.charAt(value, index);
    }
}

public int length() {
    return value.length >> coder; // coder=0 时原样，coder=1 时除以 2
}
```

`StringLatin1` / `StringUTF16` 里是两套平行实现。JDK 对常用操作做了 intrinsic，比如：

- `StringLatin1.indexOf` / `StringUTF16.indexOf` 走向量化的 `indexOf` intrinsic；
- `StringLatin1.equals` 逐字节比较，`StringUTF16.equals` 按 char 比较；
- `StringUTF16.compareToUTF16` 有 intrinsic；
- `StringLatin1.toUpperCase` 走 `Character.toUpperCase` 循环，而 `StringUTF16` 走另一套 Unicode 大小写映射。

这意味着：**同一段代码处理 ASCII 字符串和中文字符串时，走的 native 路径可能完全不同**。压测时如果数据分布变了（比如灰度引入了中文），性能曲线可能变化，不要只盯业务指标，也要看字符串的 coder 分布（可以用 JFR 的 `jdk.JavaMonitorEnter`? 不，字符串 coder 没有直接事件，通常用堆 histogram 或 NMT/自写采样）。

### 3.1 equals 与 hashCode 的两个细节

`String.equals` 先比较引用，再比较长度（`length()`），再按 coder 分支。如果两个字符串 coder 不同，长度相同也可能不相等，最终按字符语义比较；但实现上如果 coder 不同，会直接判定不相等吗？实际上**不会**——Latin-1 字符串不可能等于 UTF-16 字符串，因为任何在 UTF-16 里超出 0xFF 的字符都不可能出现在 Latin-1 中；反过来如果 UTF-16 字符串全是 <= 0xFF，JDK 创建时就会被压缩成 Latin-1，所以「coder 不同但内容相同」的情况理论上不存在。实现里也利用这一点快速失败。

`hashCode` 有两个字段：

```java
private int hash;        // 缓存
private boolean hashIsZero; // 区分「没算过」和「算出来就是 0」
```

如果没有 `hashIsZero`，一个 hashCode 恰好为 0 的字符串每次都会重算；有了它，`hash == 0 && !hashIsZero` 才算「未计算」。这个细节常被用来问「String 的 hashCode 为什么有缓存」「为什么 hash 不是 volatile」——因为字符串不可变，重复计算无害，最坏是多算几次，不需要同步。

## 四、内存账：到底省了多少

先看对象布局。JDK 17 64 位开启压缩指针：

```
String 对象:
  12B  header (mark 8 + klass 4)
   4B  byte[] value 引用
   1B  coder
   4B  hash
   1B  hashIsZero
   --- 对齐到 8 的倍数 ---
   共 24B  (12+4+1+4+1 = 22 → 24)
```

JDK 8 的 String 对象：

```
  12B header
   4B char[] value 引用
   4B hash
   -> 20B -> 24B
```

对象头一样大，所以节省全部来自数组：

| 内容 | char[]（JDK 8） | byte[]（JDK 9+，Latin-1） |
|---|---|---|
| 数组头 | 16B | 16B |
| 20 字符 | 40B | 20B |
| 合计（对齐） | 56B | 40B |
| 每字符串节省 | — | 16B |

如果 1 亿个 20 字符左右的 ASCII 字符串（固定不变，仅存字符数组），省下约 1.6GB。但真实系统里字符串大小分布长尾，平均长度可能更大，收益按长度线性增长：**每个 Latin-1 字符串恰好省下它长度一半的字节数**。

不过要提醒：这只省「字符数组」的部分。String 对象头、引用、hash 都还在。别指望「开启 Compact Strings 后堆直接减半」。

另外还要考虑：

- **StringBuilder**：内部同样是 `byte[]` + coder，其扩容/toString 也遵循同一套逻辑；
- **G1 String Deduplication**：它合并的是内容相同的 `byte[]`，要求 coder 一致；开启 dedup 与 Compact Strings 不冲突，dedup 对长重复字符串更有效；
- **堆外/序列化**：不影响 `getBytes` 的对外语义；
- **JOL 验证**：`jol-cli` 可以打印实际大小，面试时可以直接说「我跑过 JOL 验证」。

```java
public class StringSize {
    public static void main(String[] args) throws Exception {
        String a = "orderId";          // 7 字符
        String b = "订单编号";          // 4 字符，UTF-16
        System.out.println(org.openjdk.jol.info.ClassLayout.parseInstance(a)
                .instanceSize());      // String 对象本身 24
        // 用 ClassLayout 看数组需要拿 value 字段，或直接按公式算
    }
}
```

## 五、升级到 JDK 9+ 时的真实坑

Compact Strings 是 JDK 9 的系统性改动，很多老代码在这里翻过车。

### 5.1 反射读 String.value 的类型变了

```java
Field f = String.class.getDeclaredField("value");
f.setAccessible(true);
char[] chars = (char[]) f.get("abc"); // JDK 9+ 直接 ClassCastException
```

现在 `value` 是 `byte[]`。更糟的是 JDK 16+ 强封装后，`setAccessible(true)` 对 `java.lang` 内部字段会抛 `InaccessibleObjectException`，需要确认的 `--add-opens java.base/java.lang=ALL-UNNAMED`（这只是权宜，正确做法是别动 String 内部）。

这类代码常见于：

- 老版本的序列化/字符串工具；
- 某些「零拷贝修改 String」的黑魔法；
- 字节码增强 Agent。

### 5.2 注解处理器/Agent 假设 `char[]`

自己写的 ASM/ByteBuddy 代码如果生成「读取 String.value 再按 char 处理」的字节码，必须改成按 `coder` 分支或走 `String` 的公开 API。JDK 9 之后的 Java Agent 兼容性问题，很多都是这类。

### 5.3 序列化与 `serialVersionUID`

`String` 的序列化格式是对象序列化协议里的 `TC_STRING` + 修改过的 UTF-8 编码，和内部 coder 无关。`serialVersionUID` 也没变，所以跨 JDK 版本的序列化数据兼容。

但如果你用某些第三方二进制序列化框架（Kryo、Hessian、自定义的「直接写 char[]」协议），它们可能直接读字段，这就是升级时最容易忽略的地方。**升级前先搜一遍依赖里有没有直接反射 `String.value` 的代码**。

### 5.4 大小写、substring 的 coder 继承

```java
String s = "中文ABC";
String t = s.substring(2);   // "ABC"
// t 的 coder 仍是 UTF16，不是 Latin1
```

`substring` 不会做「重新压缩」，因为它要额外扫描，而且无法在构造时保证 O(1)。于是「从包含中文的源串截出来的纯 ASCII 片段」依然占 2 字节/字符。这通常不是大问题，但如果你的系统经常从大文本里截取 ID/URL 并长期缓存，可以评估是否需要 `new String(t.getBytes(StandardCharsets.US_ASCII), StandardCharsets.US_ASCII)` 这样的重构造（只在确定是 ASCII 时）。

## 六、性能：Compact Strings 会让代码变慢吗

不会变慢的直觉来自「少了一半内存、缓存命中更高」，但实际是双向的：

**可能的收益**

- 数组更小，L2/L3 缓存压力降低，GC 扫描的引用/数组大小下降；
- 大量 ASCII 字符串的拷贝、哈希、比较的带宽减半（`byte[]` 逐字节比较 vs `char[]` 逐 2 字节比较）；
- 堆占用下降。

**可能的成本**

- 每次 `charAt`/`length` 多一次 coder 判断（分支预测通常很准，成本很低）；
- `StringUTF16` 的字节序处理、`getChar` 的 `(value[i] << 8) | ...` 比直接 char 访问多几条指令，但 JIT 会优化；
- 混合 coder 的字符串拼接要多一次类型判断；
- 代码缓存里多了一套 `StringLatin1`/`StringUTF16` 方法（HotSpot 自身也不小，但相对整个 CodeCache 可忽略）。

**关闭 Compact Strings 会怎样**：所有字符串 UTF-16，ASCII 字符串内存翻倍，一般只会更差。唯一可能的例外是某些极端 JNI 场景，但生产上不推荐。

实测方法：`-XX:+UnlockDiagnosticVMOptions -XX:+PrintFlagsFinal | grep CompactStrings` 确认默认 true；用 JOL + `jcmd GC.class_histogram` 看 `[B` 与 `[C` 的变化（关闭后 `[B` 少 `[C` 多），做同一批请求的堆采样对比。

## 七、把它和 G1 String Deduplication 分清楚

很多面试会混着问。

| 机制 | 做什么 | 何时生效 | 代价 |
|---|---|---|---|
| Compact Strings | 单串内部的编码压缩（Latin-1 vs UTF-16） | 每次创建 String | 几次分支，几乎无感 |
| G1 String Dedup | 多个**内容相同**的 String 共享同一 `byte[]` | 并发标记阶段 | 发现重复需要扫描、去重表、GC 开销 |
| `String.intern()` | 放进全局字符串池，共享引用 | 显式调用 | 池竞争、Metaspace/堆外、不可回收风险 |
| 常量池 | 编译期字面量共享 | 类加载 | 无 |

三者解决的是不同问题：Compact Strings 解决「一个字符串内部有冗余」，Dedup 解决「很多字符串重复」，intern 解决「运行时动态字符串想复用」。

G1 Dedup 的一个细节：JDK 9+ 之后它只处理 `byte[]` 的字符串，且要求 coder 相同（不同 coder 不可能内容相同，前面已论证）。被 dedup 的字符串在 GC 时可能被「去重失败」恢复独立数组，这是正常的（并发去重不是强保证）。

## 八、面试追问合集

**Q1：Compact Strings 是为了省内存，为什么不直接用 UTF-8？**
因为 `String` 要求 `length()`/`charAt(i)` O(1)。UTF-8 变长，无法按下标 O(1) 取第 i 个 UTF-16 code unit；Latin-1/UTF-16 都是定长编码。

**Q2：一个字符串 `"abc"`，在堆里 `value.length` 是多少？**
Latin-1 下是 3；所以 `length()` 返回 3。如果是 `"中文"`，`value.length` 是 4，`length()` 是 2（右移 1 位）。

**Q3：`hashIsZero` 做什么用？**
区分 `hash` 未计算（0 且 hashIsZero=false）与已计算且结果为 0（hashIsZero=true），避免 hash 为 0 的字符串反复计算。

**Q4：为什么 `String` 的 `hash` 不需要 volatile/同步？**
不可变对象的派生值可以重复计算，最坏是多算几次，不会产生不正确结果。`hash` 的写入是宽松的，竞态下读到 0 会重算，结果一致。

**Q5：`substring` 会把 UTF-16 变回 Latin-1 吗？**
不会。JDK 9+ 的 `substring` 继承 coder，不重新压缩。要压缩得显式重建。

**Q6：关闭 Compact Strings 后，`String.length()` 会变吗？**
不会。`length()` 是字符语义（UTF-16 code unit 数），不是字节数。变的是 `value` 的字节长度和 coder。

**Q7：`String` 为什么不可变，和 Compact Strings 有关系吗？**
不可变是安全/线程安全/哈希缓存的基础，Compact Strings 只是内部表示改变，没有改变 final 语义。注意 `value` 虽 final，但数组内容理论上可通过反射/Unsafe 改——这是被禁止的，不能因为「final 引用」就认为绝对安全。

## 九、小结

- Compact Strings（JEP 254）把 `String` 从 `char[]` 改成 `byte[] + coder`，Latin-1 每个字符 1 字节，UTF-16 仍 2 字节；
- 这是内部表示优化，不是对外编码变化；`length()`、`charAt()` 语义不变；
- 升级 JDK 9+ 要特别注意反射、字节码 Agent、第三方序列化框架对 `String.value` 的假设；
- 内存收益按 Latin-1 字符串长度线性增长，别把它和 String Dedup/intern 混为一谈；
- 面试答的关键：定长编码保证 O(1) 访问、coder 的升级不降级、hashIsZero 的作用。

一个 `char[]` 换成 `byte[]`，背后是二十年字符串内存账的折中。理解了它，再看 `StringBuilder`、`String.join`、`StringConcatFactory`、G1 dedup 这些话题，就会串成一条线。
