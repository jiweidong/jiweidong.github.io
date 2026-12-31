---
title: 【JVM 底层】HotSpot 自动向量化深度解析：SuperWord、循环展开与那些「写了也白写」的循环
date: 2026-12-31 08:00:00
tags:
  - JVM
  - JIT
  - 性能调优
  - Java
categories:
  - JVM
author: 东哥
---

# 【JVM 底层】HotSpot 自动向量化深度解析

## 前言

先说一个反直觉的现象：同一个数组求和，用 **Vector API** 显式写能跑得很快；但你把循环写成"最标准的样子"，有时却一点没变快——C2 压根没有生成向量指令。

Compile 日志里显示方法被 C2 编译了、内联了、循环也展开了，可 `PrintAssembly` 出来的还是 `add`/`mov` 一条一条地走。原因就在 **SuperWord**：HotSpot 的自动向量化不是"看到循环就向量化"，它有一串相当具体的门槛，踩中任意一条就放弃，而且**放弃是静默的**。

这篇讲清楚四件事：C2 的循环优化流水线、SuperWord 的打包机制、不向量化的高频原因表、以及怎么验证到底有没有向量化。最后给一份"什么时候该上 Vector API"的判断。

> 分工说明：`java-vector-api-simd-deep-dive.md` 讲的是**显式**向量（`jdk.incubator.vector` 的 API 与用法）；本篇讲的是**隐式**向量（C2 自己干），两者是"手动 vs 自动"的关系。

## 一、C2 里循环被处理的顺序

一个热点循环进来，C2 大致按这个顺序动手：

```
解析 → 内联（关键）→ 循环识别（CountedLoop）→ 循环展开（unrolling）
     → 范围检查消除（RCE）→ SuperWord 向量化 → 指令选择（x86_64.ad）→ 寄存器分配
```

几个要点：

1. **循环必须先是"计数循环"（CountedLoop）**。C2 靠 `PhaseIdealLoop` 识别形如 `for (int i = a; i < b; i += c)` 的循环，并抽出 `TripCountNode`。`while (true) { if (cond) break; }`、`i` 在循环体里被改写、`long` 与 `int` 混用的边界判断，都可能让它认不出计数循环，后面的展开与向量化就都无从谈起。
2. **展开在向量化之前**。SuperWord 的做法是"先把标量循环展开成 k 份，再把 k 份里同型的操作打包成一个向量节点"。所以展开因子与向量宽度是同一件事的两面。
3. **范围检查消除（RCE）是前置条件**。如果每次迭代的数组下标都要单独做边界检查，SuperWord 要么放弃、要么退化成标量。经典的 `for (int i = 0; i < a.length; i++)` 之所以友好，是因为 C2 能证明 `i < a.length`，把检查提到循环外。
4. 最后才轮到平台指令：`AddVI` → `vpaddd`、`MulVF` → `vmulps`，宽度取决于 `UseAVX` 与 `MaxVectorSize`。

## 二、SuperWord 是怎么打包的

以 `int[]` 加法 `c[i] = a[i] + b[i]` 为例：

1. 循环展开成 8 份（AVX2 一个 256 位寄存器装 8 个 int）；
2. 把 8 个独立的 `LoadI` 节点合并成一个 `LoadVector`，8 个 `AddI` 合并成 `AddVI`，8 个 `StoreI` 合并成 `StoreVector`；
3. 这要求这 8 份之间**没有依赖**（不能是 `a[i] = a[i-1]` 这种跨迭代依赖），且 `a`、`b` 与 `c` 之间**不能证明可能别名**（写 `c` 会不会影响读 `a`）；
4. 归约（reduction）是特殊路径：`sum += a[i]` 这种"纵向变横向"的操作，需要 `SuperWordReductions`（默认开）支持，且只对整数加法/乘法、min/max 类成立。

关于宽度，有两个 flag 值得知道：

- `-XX:+UseSuperWord`（默认开）：关掉就只能靠内联与手工向量化；
- `-XX:MaxVectorSize`：C2 允许的最大向量字节数。x86 上的默认值是 16（SSE 宽度），想用满 AVX2 的 256 位通常要显式设 `-XX:MaxVectorSize=32`，同时确认 `-XX:UseAVX` 是 3（AVX2）。**不要照抄别人的参数**，用 `-XX:+PrintFlagsFinal | grep -E 'MaxVectorSize|UseAVX'` 看你这个 JDK 发行版的实际值——不同发行版、不同 JDK 版本默认值不一样。
- `-XX:LoopUnrollLimit`（默认 60）：循环体节点数低于这个阈值才展开。循环体一复杂（比如里面塞了两次方法调用又没内联），就直接不展开了，自然也就没有向量化。

## 三、不向量化的高频原因（对照排查）

这张表是实战里最常用的，按命中率排序：

| # | 原因 | 代码特征 | 处理方式 |
|---|---|---|---|
| 1 | 循环内有未内联的方法调用 | 循环体调 `helper(i)`，helper 太大/太热未内联 | 让方法足够小、避免虚调用；用 `-XX:+PrintInlining` 确认 |
| 2 | 跨迭代依赖 | `a[i] = a[i-1] + 1`、前缀和 | 算法级改写（分块/两趟），或显式 Vector API |
| 3 | 可能别名 | 两个数组参数 `void f(int[] a, int[] b)`，写 `a[i]` 读 `b[i]` | 局部化（先把引用拷到 final 局部变量）、用 `System.arraycopy`、或改签名为不重叠语义 |
| 4 | 边界检查消不掉 | `for (int i = 0; i < n - 1; i++)` 访问 `a[i+1]`；`i` 类型混用 | 上界直接用 `a.length`、保持 int 索引、必要时 `Objects.checkIndex` 提示范围 |
| 5 | 循环体有分支 | 循环内 `if (a[i] > 0)` | 拆成两趟（过滤 + 计算）或显式掩码向量 |
| 6 | 浮点归约 | `double sum = 0; sum += a[i]` | **不会向量化**（浮点加法不满足结合律），除非用 min/max 或显式 API |
| 7 | 非计数循环 | `while (it.hasNext())`、增强 for 遍历集合 | 换成索引循环；集合遍历本来就不走这条路 |
| 8 | 对象/装箱/泛型 | `List<Integer>`、`Optional`、`Stream` | 原始类型数组 |
| 9 | 循环体过大 | 超过 `LoopUnrollLimit` 的节点预算 | 拆小循环体、提取不变式 |
| 10 | 内存语义访问 | `ByteBuffer`、`Unsafe`、`MemorySegment`、跨步访问 | 一般不走 SuperWord，考虑 `VarHandle`/显式向量或布局调整 |
| 11 | 未编译/去优化 | 方法还在解释执行，或刚被去优化重编译 | `-XX:+PrintCompilation` 看 `made not entrant` |

第 6 条值得单独强调：**"浮点数组求和"是最容易以为被优化、实际没有的场景**。原因不是 JIT 偷懒，而是 Java 语义要求 `(a+b)+c == a+(b+c)` 之外的结果不允许出现——向量化归约会改变加法顺序，因此默认被禁。要快就得自己承担重排精度：分块累加（lane 内累加再合并），结果与标量可能有末位差异。

第 3 条也很常见：写一个工具方法 `static void add(int[] a, int[] b, int[] c)`，如果调用方可能传 `a == c`，C2 不能假设不重叠，向量化就没了。把 `a`、`b` 先赋给 `final` 局部变量有时能帮助别名分析（C2 对 final 局部引用的处理更"死"），但根治还是**让调用方保证不重叠**或者换成显式向量（显式向量的语义本身就声明了按元素独立）。

## 四、怎么验证：别猜，看汇编

三层手段，从粗到细：

1. **`-XX:+PrintCompilation`**：确认目标方法被 C2（`4` 层）编译，且没有反复 `made not entrant`（说明在去优化，可能是 profile 变化或 uncommon trap）。
2. **`-XX:+PrintInlining`**：确认循环体里的调用真的内联了。没内联，后面全免谈。
3. **`-XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly`**（需要 hsdis 插件），或者更省事地用 **JITWatch** 看编译产物。搜这些指令判定有没有向量化：

```
vpaddd  %ymm1,%ymm2,%ymm3      ; 8 × int32 加法
vpmulld %ymm0,%ymm1,%ymm2      ; 8 × int32 乘法
vaddps  %ymm1,%ymm2,%ymm3      ; 8 × float 加法
vfmadd213ps ...                ; FMA
```

看到 `add`/`mov` 一条条、没有 `v` 前缀的 256 位寄存器（`%ymm`），就是没向量化。看到 `%ymm` 但也别高兴太早，还得看循环是否正确（`-XX:+PrintAssembly` 里配合 `-XX:+PrintCompilation` 的方法名定位）。

调试用的 `TraceSuperWord` 这类 flag 属于 develop 级别，**只有 fastdebug 构建的 JDK 才有**，生产环境的 product JDK 上大概率报 `Unrecognized VM option`。别把"我在网上看到这个参数"当成事实。

## 五、一个可复现的对比实验

三个版本，同一个算法（数组点积，`int` 与 `float` 各一份）：

```java
// 1) 标量，C2 可向量化
static int dotScalar(int[] a, int[] b) {
    int s = 0;
    for (int i = 0; i < a.length; i++) s += a[i] * b[i];
    return s;
}

// 2) 浮点归约：语义上不允许重排，通常不会自动向量化
static double sumFloat(float[] a) {
    double s = 0;
    for (float v : a) s += v;   // 增强 for 之上还有 float→double 提升
    return s;
}

// 3) 显式向量（JDK 25 仍为 incubator，需要 --add-modules jdk.incubator.vector）
static int dotVector(int[] a, int[] b) {
    var sp = IntVector.SPECIES_PREFERRED;
    var sum = IntVector.zero(sp);
    int i = 0;
    for (; i + sp.length() <= a.length; i += sp.length()) {
        sum = sum.add(IntVector.fromArray(sp, a, i)
                         .mul(IntVector.fromArray(sp, b, i)));
    }
    int s = sum.reduceLanes(VectorOperators.ADD);
    for (; i < a.length; i++) s += a[i] * b[i];
    return s;
}
```

量级上的经验（数组长度 1000 万、预热充分、x86 AVX2、`MaxVectorSize=32`）：

| 版本 | 相对标量 | 说明 |
|---|---|---|
| 标量 `dotScalar` | 1.0× | 受制于每周期 1 条整数乘加与 L1 带宽 |
| 自动向量化（满足全部条件） | 2× ~ 4× | 主要收益来自访存合并；整数性能提升有限 |
| 显式 Vector API | 3× ~ 6× | 可控制分块、对齐、多累加器，避免依赖链 |
| `sumFloat` 浮点归约 | 接近 1.0× | 不向量化，且 float→double 提升是额外成本 |

说明：这是**量级示意**，不是承诺。具体倍数强依赖 JDK 版本、CPU、内存带宽与 JIT 版本；要写进结论必须在本机 JMH 复现。真正稳定的结论是趋势：**整数垂直运算自动向量化收益尚可，浮点归约基本没有；显式向量在能控制分块时更快。**

一个实用小技巧：标量点积的依赖链（`s += a[i]*b[i]`）是性能杀手，即使不向量化，把它拆成四个局部累加器（`s0..s3`）也常能提速 2 倍以上，因为打破了串行的加法依赖。这类"算法级"的改写往往比等 JIT 更划算。

## 六、什么时候该动 Vector API

判断表：

| 场景 | 建议 |
|---|---|
| 热点循环是纯数组算术、边界简单、无分支 | 先让 C2 自动做，用 PrintAssembly 验证；不够再上显式 |
| 有跨步/掩码/条件选择（如按 bitset 过滤） | 显式向量（掩码 `VectorMask`），自动向量化基本不会生成 |
| 浮点求和/精度敏感 | 不要指望自动；要么显式分块接受重排，要么保持标量 |
| 一次性的业务循环、非热点 | 什么都别做，JIT 已经够了 |
| 项目对 incubator 模块有合规限制 | 用 `Arrays`/`System.arraycopy`/BLAS 库，别引 `jdk.incubator.vector` |

注意 Vector API 到 JDK 25 仍是 incubator（需要 `--add-modules jdk.incubator.vector`），升级 JDK 时 API 可能变；这也是很多团队"知道它快但不敢上生产"的真实原因。生产上的替代路径是：把重计算下沉到成熟的本地库（BLAS/onnxruntime）或者用 `Math.fma`/`Arrays.parallelPrefix` 这类被内在化的 API。

## 七、常见误判与踩坑

1. **"我打开了 `-XX:+UseSuperWord` 就该向量化"** —— 默认就是开的；门槛在循环形状，不在开关。
2. **"加了 `-XX:MaxVectorSize=32` 就变快"** —— 若循环没被向量化，或者内存带宽已经是瓶颈，改了没收益；而且在某些 CPU 上 256 位反而因为降频持平。必须 JMH 前后对比。
3. **用 `-XX:UseAVX=4` 期待 AVX-512** —— 较新的 HotSpot 已经移除了 x86 AVX-512 支持，主流上限是 AVX2（`UseAVX=3`），别照抄老文章。
4. **在 JMH 里用 `@Setup` 之外的共享数组** —— 别名分析/逃逸分析结论被破坏，测出来的往往是"混合了别的优化"的结果。
5. **忘记关掉 `-XX:-TieredCompilation` 的干扰** —— 正常分层的预热曲线很重要，否则测的是 C1 的代码。
6. **以为 Stream 也能自动向量化** —— `IntStream.range().map().sum()` 走的是另一套路径（循环内联后仍可能被优化，但可预测性差得多），热点部分直接用索引循环更稳。

## 八、面试追问

**Q：SuperWord 的输入输出分别是什么？**
A：输入是循环展开后的 Ideal Graph（含 `AddI`/`LoadI` 这类标量节点），输出是把同型节点合并成的向量节点（`AddVI`/`LoadVector`），再由 `.ad` 文件匹配到机器指令。它依赖计数循环、无跨迭代依赖、无别名、边界检查已消除这几个前提。

**Q：为什么浮点求和不会被自动向量化？**
A：向量归约会按 lane 重排加法顺序，而 Java 语言规范要求浮点运算结果确定（不允许编译期假设结合律）。除非用 `strictfp` 之下的显式 API 或自己分块，否则 C2 不会做。`min/max` 这类满足结合律与交换律的操作可以。

**Q：`MaxVectorSize` 默认 16 是不是意味着永远用不了 AVX2？**
A：不必然，取决于发行版与 CPU 特性探测；但很多情况下 256 位需要显式打开。判断方式是 `PrintFlagsFinal` 看实际值 + `PrintAssembly` 看有没有 `%ymm`。这也是"同样的代码在别人机器上快一倍"的常见原因。

**Q：怎么判断一个循环到底有没有向量化？**
A：三步：`PrintCompilation` 确认 C2 编译且未去优化；`PrintInlining` 确认循环体内调用已内联；`PrintAssembly`/JITWatch 看是否出现 `vpaddd`/`vfmadd` 类指令与 `%ymm` 寄存器。

**Q：自动向量化和 Vector API 该怎么选？**
A：先自动、后显式。只要循环形状干净（计数循环、无分支、无别名、边界可证），自动向量化是零成本的；一旦需要掩码、跨步、多累加器、浮点重排，自动路径就无能为力，这时才值得承担 incubator 的升级风险。另外"算法级改写"（拆分累加器、分块、把分支提出来）常常比换向量 API 更划算。

## 九、小结

SuperWord 是一个"门槛型"优化：条件满足就给足收益，条件不满足静默放弃。所以正确的工作方式是**先建立可见性**（PrintCompilation / PrintInlining / PrintAssembly），再决定是改循环形状、改算法，还是上显式向量。

三句话收尾：**循环形状决定能不能向量化，别名与边界检查决定敢不敢，浮点语义决定愿不愿。**
