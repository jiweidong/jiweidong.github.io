---
title: 【JVM 底层】CodeCache 回收机制深度解析：Sweeper、nmethod 状态机与分段缓存碎片
date: 2026-12-15 08:00:00
tags:
  - Java
  - JVM
  - JIT
  - CodeCache
  - 性能调优
categories:
  - JVM
author: 东哥
---

# 【JVM 底层】CodeCache 回收机制深度解析：Sweeper、nmethod 状态机与分段缓存碎片

## 前言

`CodeCache is full. Compiler has been disabled` 这句话，很多同学只在面试八股里见过，真在生产日志里看到时往往第一反应是「加机器」。但实际上 CodeCache 满的后半段故事更值得搞清楚：**满了以后 JVM 会先试着回收，回收不动才会禁用编译器**；而「回收不动」的原因，八成不是容量不够，而是**碎片**和**僵尸 nmethod 释放不掉**。

CodeCache 的基础结构（三段式 CodeHeap、分层编译、`ReservedCodeCacheSize`）在《JVM 实战】Code Cache 代码缓存深度解析》里已经讲过，这篇不重复，专门讲**回收**：nmethod 的生命周期、Sweeper 线程什么时候干活、为什么 `compilation: enabled` 却再也编译不出新方法、以及怎么观测。

## 一、先纠正一个直觉：nmethod 不是「编译完就一直躺着」

nmethod 是 HotSpot 里对「一块已编译代码 + 元数据」的封装。它的状态机大致是：

| 状态 | 含义 | 还能进入新调用吗 | 内存能回收吗 |
| --- | --- | --- | --- |
| `not_installed` | 刚生成，还没挂进方法表 | 否 | 可以 |
| `in_use` | 正常服役 | 能 | 不能 |
| `not_entrant` | 已被反优化（made not entrant） | **不能** | 不能，栈上可能还有帧 |
| `zombie` | 栈上已无帧、无 oop 引用 | 否 | **可以**，等 Sweeper 处理 |
| `unloaded` | 已释放 | 否 | 已回收 |

关键在于 `in_use → not_entrant` 这一步。触发它的情况不止「热点代码被反优化」一种：

- 类卸载（ClassUnloading）：持有该类元数据的 nmethod 必须失效；
- 依赖假设被打破（比如某个 `final` 方法被重定义、某个接口多了一个实现导致 CHA/`inline_cache` 失效）；
- 分层编译升级：C1 版本被 C2 版本取代，老的 C1 nmethod 变成 not_entrant；
- 显式 `CompileCommand` 排除、JIT 编译策略变化。

用 `-XX:+PrintCompilation` 就能看到这类日志：

```text
  2841 1287       4       java.util.HashMap::get (145 bytes)   made not entrant
  2841 1290       3       com.demo.OrderService::calc (231 bytes)   made zombie
```

`synchronization`：**made not entrant 不等于可以回收**。它可能正被几十个线程停在栈上执行，线程返回地址指向这块代码，栈帧里还有指向堆对象的 oop。GC 必须能扫到这些 oop，所以这块代码必须留着。

## 二、真正干活的是谁：Sweeper 与 GC 的分工

回收分两步，两步的责任方不同：

1. **判定可以死**：nmethod 变成 `not_entrant`（deopt 时打标），随后当所有栈帧退出，在某个 safepoint 上确认没有任何线程执行它、也没有 oop 引用，它变成 `zombie`。
2. **真正把内存还回 CodeHeap**：由 `CodeCacheSweeperThread`（JVM 内部的并发线程）在 GC 周期中扫描并释放 zombie nmethod。

这解释了两个常见现象。

**现象 1：看到很多 "made not entrant" 但 CodeCache 占用不降。**
因为转化成 zombie 需要等到「没有任何线程还在这个方法里」。如果某个方法被卡在慢 IO 上，或者有长事务的线程停在它的栈帧里，就会一直挂着。这类残留会让 `profiled nmethods` / `non-profiled nmethods` 空间长期不降。

**现象 2：MethodHandle / Lambda 用得多的服务，CodeCache 特别容易满。**
每个 `LambdaMetafactory` 生成的隐藏类、每个绑定后的 MethodHandle 适配器，都可能激发独立编译，产生大量小 nmethod。它们单个不大，但数量多，且高度分散，最容易把空闲空间切碎。

Sweeper 不是随时能跑：它依赖 GC 和 safepoint。**如果 GC 长时间不发生（ZGC 尤其明显，因为 ZGC 大部分工作并发、暂停极少），zombie 的回收也会被推迟**。这是很多人用 ZGC 之后 CodeCache 反而更容易报满的原因之一。

## 三、满了以后：UseCodeCacheFlushing 到底做了什么

JVM 发现「空闲空间低于 `CodeCacheMinimumFreeSpace`（默认 500KB 量级）」时，会按下面的顺序处理：

1. 触发一次清理：把冷门的 `not_entrant` nmethod 尽早标记、让 Sweeper 释放；
2. 如果腾挪之后仍然放不下，打印 `CodeCache is full. Compiler has been disabled.`（分段模式下会是 `CodeHeap 'profiled nmethods' is full...`）；
3. 之后所有编译请求被拒绝，新热点只能解释执行，直到有足够空间被归还；
4. 进程继续活着 —— **这就是最坑的地方：服务不挂、不报错、只是慢慢变慢**。

对应开关：

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `-XX:+UseCodeCacheFlushing` | true（JDK 8+） | 允许在满的时候 flush 冷 nmethod，而不是直接禁用 |
| `-XX:CodeCacheMinimumFreeSpace` | 500KB 量级 | 剩余空间低于它就认为「放不下新代码」 |
| `-XX:ReservedCodeCacheSize` | 240MB | 三段 CodeHeap 的总预留 |
| `-XX:+SegmentedCodeCache` | 240MB 及以上、分层编译开启时默认 true | 分成 non-nmethods / profiled / non-profiled |
| `-XX:+PrintCodeCache` | false | JVM 退出时打印汇总 |

注意 `-XX:+PrintCodeCache` **只在退出时打印**，线上想实时看只能用 `jcmd`：

```bash
# 三段堆的 used/committed/reserved
jcmd <pid> Compiler.code_heap_memory_usage

# 列出缓存里的 nmethod（输出可能很大，常用 head/tail 或用 grep 看某个方法）
jcmd <pid> Compiler.codecache | head -50

# Native Memory Tracking 里的 Code 分类
jcmd <pid> VM.native_memory summary | grep -A2 "Code"
```

`Compiler.code_heap_memory_usage` 的输出才是分段视角：

```text
CodeHeap 'non-nmethods'          used 1629K, committed 1920K, reserved 5056K
CodeHeap 'profiled nmethods'     used 14318K, committed 15872K, reserved 122880K
CodeHeap 'non-profiled nmethods' used 110754K, committed 112384K, reserved 122880K
```

**看到 `non-profiled` 满了而 `profiled` 还很空，就是典型的分段墙**：三段之间不能互相借空间，`-Xmx` 加多少都没用。

## 四、为什么「总量够、就是编不进去」：三种碎片

1. **分段墙**：C2 产物只能进 `non-profiled`，那一段满了就是满了。
2. **外部碎片**：CodeHeap 按块分配，要求连续空间。几十个中等方法交错装卸之后，空闲块全是 8KB、16KB 的小洞，而新编译的大方法要 200KB 连续块，于是「还剩 30MB 却分配失败」。
3. **僵尸堆积**：deopt 很多但线程一直不从栈帧退出，zombie 只增不减。

外部碎片在 `-XX:+SegmentedCodeCache` 下更容易观察：`jcmd` 显示 committed 长期贴着 reserved，used 却上不去。

## 五、观测的四个层面

| 层面 | 手段 | 看什么 |
| --- | --- | --- |
| 总量/分段 | `jcmd Compiler.code_heap_memory_usage` | 哪一段先满 |
| 事件流 | `-XX:+PrintCompilation`、JFR `jdk.Compilation` / `jdk.Deoptimization` | deopt 是否异常多、是否有 "made not entrant" 风暴 |
| JVM 汇总 | `-Xlog:codecache`（统一日志）、`-XX:+PrintCodeCache`（退出时） | 退出前 snapshot、`compilation: enabled/disabled` |
| 内存归属 | NMT `Code` 分类、`pmap` | CodeCache 与 Metaspace、线程栈的份额划分 |

JFR 里还有 `jdk.CodeCacheStatistics` 一类事件（不同 JDK 版本的事件集合有差异，落地前用 `jfr summary` 确认），适合做周期采样上报。

顺带说一个坑：**通过 MXBean 看 `Code Cache` MemoryPool 只能得到总和**。

```java
MemoryPoolMXBean pool = ManagementFactory.getMemoryPoolMXBeans().stream()
        .filter(p -> p.getName().equals("Code Cache"))
        .findFirst().orElseThrow();
System.out.printf("used=%dMB max=%dMB%n",
        pool.getUsage().getUsed() >> 20, pool.getUsage().getMax() >> 20);
```

总分还有 20MB 就去告警，但实际 `non-profiled` 已经满了 —— 告警永远发不出来。**分段视角只能用 jcmd 或 JFR**，这是很多监控体系漏掉 CodeCache 的原因。

## 六、生产治理模板：从「加缓存」到「减生成」

### 6.1 先定容量

| 服务画像 | ReservedCodeCacheSize 建议 |
| --- | --- |
| 简单 CRUD、无动态类 | 默认 240MB 通常够 |
| 大量 AOP/CGLIB/ByteBuddy、JSON 反射、脚本引擎 | 512MB 起，并显式 `-XX:+SegmentedCodeCache` |
| 金融/规则引擎，运行期加载大量动态类 | 512MB~1GB，配合类卸载验证 |
| CI 短期任务、跑几分钟就退 | 不必调，反而应 `-XX:TieredStopAtLevel=1` 降低编译开销 |

显式写清楚分段，避免不同 JDK 小版本默认值差异导致行为漂移：

```bash
-XX:ReservedCodeCacheSize=512m
-XX:+SegmentedCodeCache
-XX:+UseCodeCacheFlushing
-Xlog:codecache=info
```

### 6.2 再压 deopt 与动态生成

CodeCache 问题的根因往往不在 JVM，而在「一秒钟生成几百个类」的代码：

- 反射 `Method.invoke` 高频调用 → 生成 `GeneratedMethodAccessor`，改成 `MethodHandle`/`VarHandle` 或缓存 `Method` 并预热；
- 每次请求都 `Proxy.newProxyInstance` 或 `CGLIB Enhancer` → 缓存代理类，别每次新建；
- 表达式引擎（SpEL/OGNL/Groovy）、模板引擎在热路径上反复 parse → 缓存编译结果；
- 单测/压测里疯狂 reload 类 → 检查自定义 ClassLoader 是否泄漏。

排查「谁在制造 nmethod」：

```bash
jcmd <pid> Compiler.codecache | awk '{print $NF}' | sort | uniq -c | sort -rn | head
```

或者打开 `-XX:+PrintCompilation` 采 30 秒，统计 `made not entrant` 与 `made zombie` 的条数。正常业务服务这两个数字是稀疏的；如果每秒几十上百条，先修 deopt 而不是调大 CodeCache。

### 6.3 最后才是告警

```bash
# 简单可用：分段 used/reserved 都超过 85% 就告警
jcmd $$ Compiler.code_heap_memory_usage | awk '/CodeHeap/ {
    for (i=1;i<=NF;i++) if ($i ~ /used/) used=$i;
    print
}'
```

生产里更稳的做法是让 JFR 周期快照落到监控，按 `non-profiled` 的 used/reserved 设 85% 预警、95% 严重，并同时看 `compilation: disabled` 的日志关键字。**只加容量不设监控，等于把炸弹留给下一个大促。**

## 七、面试追问

**Q1：CodeCache 满了进程会挂吗？**
不会。JIT 编译器被禁用，热点代码退化为解释执行，RT 上升、CPU 上升，但进程存活。正因为它「不挂」，才更容易被忽略。

**Q2：`not_entrant` 和 `zombie` 的区别？**
前者是「不再接受新调用，但栈上可能还有帧」，后者是「已确认无任何执行中的帧且无引用」，只有后者可以被 Sweeper 释放。

**Q3：为什么加了 `-Xmx` 没用？**
CodeCache 在 Native Memory 里，独立于 Java 堆，由 `ReservedCodeCacheSize` 控制，分三段且不能互相借。

**Q4：怎么判断是碎片还是真不够？**
看 `used` 与 `committed` 的差距：committed≈reserved 而 used 远低于它，且日志频繁出现分配失败/禁用编译器，基本是碎片；`used` 贴着 `reserved` 才是容量不足。

**Q5：ZGC 下 CodeCache 为什么回收变慢？**
ZGC 停顿极少，Sweeper 依赖的 safepoint 和 GC 周期变少，zombie 释放被推迟；同时 ZGC 的类卸载/并发处理路径不同，需要实际压测确认。必要时调小 GC 间隔或直接扩大 `non-profiled` 段。

## 八、总结

- nmethod 走 `in_use → not_entrant → zombie → unloaded`，**deopt 只是打标，回收要等栈帧退出 + Sweeper**。
- 满的时候 `UseCodeCacheFlushing` 会先清冷的 not_entrant，清不动才禁用编译器；分段模式下是分段先满，**不是总量满**。
- 观测三件套：`jcmd Compiler.code_heap_memory_usage`（分段）、`-XX:+PrintCompilation`（deopt 风暴）、JFR（趋势）。
- 治理顺序：**先减动态类/deopt，再调 `ReservedCodeCacheSize` + `SegmentedCodeCache`，最后补监控**。

CodeCache 是一个「不报错但掉性能」的经典陷阱，和 Metaspace 泄漏、线程栈溢出一样，属于面试能答、线上能救的那种知识。
