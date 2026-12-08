---
title: 【JVM 底层】JIT 编译日志分析实战：PrintCompilation 字段读法、LogCompilation 与编译线程归因
date: 2026-12-08 08:00:00
tags:
  - Java
  - JVM
  - JIT
  - 性能调优
  - 编译日志
categories:
  - JVM
author: 东哥
---

# 【JVM 底层】JIT 编译日志分析实战

## 前言

线上有一个很典型的场景：服务刚发布时 P99 是 80ms，跑了十分钟变成 25ms；或者反过来，一个接口平时 3ms，业务低峰期偶尔飙到 60ms。看 CPU 不高、GC 正常、慢 SQL 没有，最后只能归因为「机器抖动」。

这类问题的答案，很多时候就藏在 JIT 的编译日志里。

JIT 相关的文章不少，但大多在讲**原理**（内联、逃逸分析、分层编译）和**参数**（Code Cache 大小、编译阈值）。真正做线上归因时，缺的是第三块：**日志怎么开、每一列什么意思、看到某种模式该怀疑什么**。

这篇就专门讲这块：

- `-XX:+PrintCompilation` 的输出到底怎么逐字段读，`%`、`s`、`!`、`b`、`n`、`made not entrant`、`made zombie` 分别意味着什么；
- `LogCompilation` 的 XML 结构、`<task>` / `<nmethod>` / `<inline_success>` / `<uncommon_trap>` 怎么用，以及为什么它不能长期开着；
- 编译线程（C1/C2）、编译队列、Code Cache 三者在**日志上的表现**，以及 2 核容器里编译线程和业务线程抢 CPU 的真实后果；
- 四种高频模式（预热慢、反复去优化、编译停摆、编译抢 CPU）的判读与处置；
- JFR 的 `jdk.Compilation` / `jdk.CompilerInlining` 事件，作为线上低开销的替代方案。

> 分工说明：`jvm-code-cache-jit-tuning-deep-dive.md` 讲的是 Code Cache 的容量结构与参数调优，`jit-compilation-optimization-deep-dive.md` 讲内联/逃逸分析/锁消除的优化原理，`jvm-compiler-control-directives-deep-dive.md` 讲运行时的编译指令控制。本文只讲一件事：**把编译行为从日志里读出来，并归因到具体的性能现象**。

---

## 一、先搞清楚：JIT 一共有几套"日志"

很多人一上来就开 `-XX:+PrintCompilation`，结果被几万行输出劝退。其实 HotSpot 给了四套互补的观测手段，用途完全不同：

| 手段 | 开关 | 输出形态 | 开销 | 适用场景 |
|---|---|---|---|---|
| PrintCompilation | `-XX:+PrintCompilation` | 文本，一行一次编译事件 | 低（<1%） | 现场快速看"在编译什么、有没有反复去优化" |
| LogCompilation | `-XX:+UnlockDiagnosticVMOptions -XX:+LogCompilation -XX:LogFile=jit.xml` | XML，含内联决策树、编译阶段耗时 | 中（压测下 2%~5%，文件可达数百 MB） | 离线分析、JITWatch 可视化、内联失败归因 |
| JFR Compiler 事件 | `-XX:StartFlightRecording` | 二进制，可流式消费 | 低（0.5%~2%） | 线上长时间观测、CI 性能门禁 |
| jcmd 查询 | `jcmd <pid> Compiler.codecache` / `Compiler.queue` | 瞬时快照 | 极低 | 看 Code Cache 分段占用、编译队列积压 |

一个实用原则：**线上永远只开 JFR 和 jcmd 快照，PrintCompilation 只在灰度实例或压测环境开，LogCompilation 只在一次性归因时开**。

原因很简单：PrintCompilation 是同步写 stdout 的，QPS 高的应用一秒钟能打出上千行，日志量和 IO 抖动本身就是干扰项。而且它默认写到标准输出，和业务日志混在一起，最后谁也读不了。

---

## 二、PrintCompilation 逐字段读法

### 2.1 一行日志的解剖

开 `-XX:+PrintCompilation` 后，典型输出长这样（JDK 17+）：

```
    123   45       3       com.example.OrderService::calculate (256 bytes)
    124   46 %     4       com.example.OrderService::calculate @ 42 (256 bytes)   made not entrant
    130   47 s     3       com.example.LockService::refresh (88 bytes)
    131   48 !     4       com.example.Parser::parse (1024 bytes)
    140   49 b     4       com.example.Repo::load (512 bytes)
    201   45       3       com.example.OrderService::calculate (256 bytes)   made zombie
```

从左到右：

1. **时间戳（ms）**：JVM 启动后的毫秒数。看"多久之后才编译完成"，直接对应预热曲线。
2. **编译 ID**：单调递增。**同一个 ID 出现在多行，说明是同一个编译产物的后续事件**（去优化、变僵尸），这是读日志最关键的一条规则。
3. **属性标记**：单个字符，见下表。没有标记就是普通方法编译。
4. **编译层级（tier）**：1=C1 无 profiling，2=C1 有限 profiling，3=C1 全 profiling，4=C2。空白表示未开启分层编译（`-XX:-TieredCompilation`）。
5. **方法**：`类全名::方法名`，OSR 编译会带 `@ 字节码偏移`。
6. **大小**：字节码长度，不是机器码长度。
7. **尾部事件**：`made not entrant`（该编译产物不再被新调用进入）、`made zombie`（已无栈帧引用，可回收）。

### 2.2 属性标记速查

| 标记 | 含义 | 排查价值 |
|---|---|---|
| `%` | OSR（On-Stack Replacement）编译 | 出现在长循环方法上，说明方法还没编译完就被循环"逼着"编译了；大量 `%` 往往意味着方法太大或循环太热 |
| `s` | synchronized 方法 | 同步方法编译；结合锁竞争看 |
| `!` | 方法含异常处理器 | try-catch 多的方法；注意"异常当流程控制"的代码会反复走 uncommon trap |
| `b` | 编译发生在阻塞模式下 | 编译线程被阻塞时仍完成了编译，通常说明编译器压力大 |
| `n` | native wrapper 包装 | 一般无需关注 |
| `made not entrant` | 旧编译产物作废 | **去优化的直接证据** |
| `made zombie` | 编译产物已可回收 | 说明方法不再被使用（热更新、类卸载、代码变更） |

### 2.3 分层编译的"爬坡"过程

开启分层编译（默认）后，一个热点方法的典型生命周期是：

```
3  (C1 + 全 profiling)  →  4  (C2 编译)  →  旧 tier3 产物 made not entrant
```

所以你经常会看到**同一个方法名，两个不同编译 ID，一个 tier3 一个 tier4，紧接着一行 made not entrant**。这不是 bug，是正常的替换。

真正要警惕的是**同一个方法名在几分钟内出现十几个编译 ID，且反复 `made not entrant`**。这意味着编译器和解释器在打架：C2 基于某个假设做了激进优化（比如"这个接口只有一种实现"），运行中发现假设不成立，触发 uncommon trap 去优化回解释执行，然后再次变热、再次编译、再次去优化——这就是所谓的**去优化风暴**（deoptimization storm）。

### 2.4 一个快速判读脚本

日志几万行时，先做三个聚合，比逐行看有效得多：

```bash
# 1. 去优化次数 Top 20（谁在反复失效）
grep "made not entrant" jit.log \
  | awk '{for(i=1;i<=NF;i++) if($i ~ /::/) {print $i; break}}' \
  | sort | uniq -c | sort -rn | head -20

# 2. tier4 编译完成的时间分布（预热到底要多久）
awk '$3==4 {print $1}' jit.log | awk '{print int($1/1000)"s"}' | sort -n | uniq -c | tail -20

# 3. OSR 编译数量（方法是否过大）
grep -c "%" jit.log
```

如果第 1 步里某个方法出现几十次，直接去看它的代码：多半是**接口多实现 + 类型轮换**、**反射/动态代理生成新类**，或者**集合类型在运行时反复变化**（比如某处 List 有时是 ArrayList 有时是 LinkedList）。

---

## 三、LogCompilation：把内联决策摊开看

### 3.1 怎么开，开多久

```bash
java -XX:+UnlockDiagnosticVMOptions \
     -XX:+LogCompilation \
     -XX:LogFile=/tmp/jit-%p.log \
     -XX:+PrintCompilation \
     -jar app.jar
```

几个必须注意的点：

- `-XX:LogFile` 支持 `%p` 占位（PID），多实例部署时别写到同一个文件；
- 文件大小和**编译事件数**成正比，不是和时间成正比。C2 编译一个巨型方法能写出几 MB 的 XML；
- 它**不会自动滚动**。生产上开之前先确认磁盘余量，最好配合 `-XX:LogFile` 指向独立分区；
- 分析完立刻关掉，重启用 JFR 接续观测。

### 3.2 XML 里到底有什么

一个精简过的片段：

```xml
<top_done compiler="C2" phase="tier4" method="com.example.OrderService::calculate"
          bytes="256" count="15234" stamp="0.412" type="server" compile_id="46">
  <task compile_id="46" method="com.example.OrderService::calculate (256 bytes)" count="15234">
    <phase name="parse" nodes="120" stamp="0.412" duration="0.012"/>
    <phase name="inline" nodes="98"  stamp="0.424" duration="0.031"/>
    <phase name="escapeAnalysis" nodes="98" stamp="0.455" duration="0.008"/>
    <phase name="registerAllocation" nodes="98" stamp="0.512" duration="0.019"/>
    <phase name="emit" nodes="98" stamp="0.531" duration="0.041"/>
    <inline_success reason="inline (hot)" method="com.example.Price::discount (12 bytes)"/>
    <inline_fail reason="call site not monomorphic" method="com.example.Rule::apply (31 bytes)"/>
    <nmethod compile_id="46" compiler="C2" level="4" name="com.example.OrderService::calculate"
            bytes="1120" address="0x00007f..." />
  </task>
</top_done>
```

能读出来的信息，比 PrintCompilation 多一个数量级：

1. **`<phase>` 的 duration**：哪个编译阶段慢。如果 `registerAllocation` 或 `emit` 占比高，通常是方法太大（生成代码量爆炸），这时候应该拆方法而不是加编译线程。
2. **`<inline_success reason="...">`**：内联成功的原因，`inline (hot)` 是热路径，`inline (accessor)` 是 getter/setter。
3. **`<inline_fail reason="...">`**：内联失败的**确切原因**。生产上最高频的几种：
   - `call site not monomorphic`：调用点类型不唯一，虚调用无法内联——这是"接口用了三种实现"的直接证据；
   - `already compiled into a big method`：调用方已经太大了；
   - `hot method too big`：被调用方法超过 `InlineSmallCode` / `MaxInlineSize`；
   - `recursive inlining`：递归调用。
4. **`<uncommon_trap>`**：去优化的具体原因（`class_check`、`null_check`、`unloaded` 等），对应 `-XX:+TraceDeoptimization`。
5. **`level` 与 `compiler`**：确认是 C1 还是 C2 产物。

### 3.3 JITWatch 值不值得用

值得，但只在**单次归因**时用。它能把上面的 XML 变成"源码 → 字节码 → 机器码 → 内联树"四栏对照，看内联失败特别直观。

局限也很明显：

- 需要同时提供源码和 class 文件路径，容器里往往没有源码；
- 大文件（>500MB）打开很慢；
- 它读的是**过去某一次**的编译行为，不能在线。

所以我的实际流程是：**JFR 发现异常 → 灰度实例开 LogCompilation 复现 → 拉回本地用 JITWatch 看内联树 → 改代码 → 用同一份压测脚本对比 `made not entrant` 数量**。

---

## 四、编译线程、编译队列与 Code Cache 的联动

### 4.1 编译线程数量是怎么定的

分层编译下，编译器线程分为 C1 和 C2 两组，总数由 `CICompilerCount` 决定，默认值随 CPU 核数变化：

```bash
java -XX:+PrintFlagsFinal -version | grep -E "CICompilerCount|ReservedCodeCacheSize"
```

规则大致是：核数越多，编译线程越多（2 核机器通常 2~3 个，32 核可能到十几个）。**但容器里的 CPU 限额并不改变这个默认值**——JVM 只认 `availableProcessors()`，而它只认 cpuset/CPU quota。

于是就出现了经典问题：容器 limit 是 2 核，JVM 看到 `cpu.max = 200000/100000` 算出 2，编译线程 2~3 个；发布瞬间几百个类同时变热，编译线程占满 2 个核，业务线程只能排队。表现是**发布后前 30 秒 P99 飙升，之后自然恢复**。

### 4.2 编译队列积压的表现

编译队列（`CompileQueue`）积压时，日志上不会直接告诉你"队列满了"，但会看到：

- 大量方法停留在 tier3（C1 profiling），迟迟没有 tier4 记录；
- `jcmd <pid> Compiler.queue` 输出里 `Q` 长度持续 > 0；
- `<task>` 的 `stamp` 和实际编译开始时间差拉大（排队时间）。

```bash
$ jcmd 12345 Compiler.queue
CompileQueue: C1
  NMethods: 12
  Methods: ...
CompileQueue: C2
  NMethods: 87     # 持续几十上百，说明 C2 追不上
```

处置顺序（重要，别一上来加线程）：

1. **先减工作量**：缩短预热期热点方法的数量（大方法拆分、减少启动期反射/动态代理、延迟初始化）；
2. **再调线程**：`-XX:CICompilerCount=n`（最小 2，且必须是 2 的倍数附近，具体受 JVM 校验限制）；
3. **最后才考虑 `-XX:-TieredCompilation`**：单层 C2，编译次数少但单次编译慢，只适合"长生命周期 + 稳态性能优先"的服务，短任务反而更慢。

### 4.3 Code Cache 满的日志特征

Code Cache 满了之后，日志会出现：

```
CodeCache is full. Compiler has been disabled.
Try to increase the size of code cache: -XX:ReservedCodeCacheSize=
```

之后 JIT 不再编译新方法，应用**继续运行但性能台阶式下降**（不是崩溃）。这是"性能突然掉一档、重启就好"的经典原因。

细节（分段结构、`-XX:+PrintCodeCache`、何时该调 `ReservedCodeCacheSize`）在 Code Cache 专篇里，这里只记一点：**看到这行日志，先看是不是动态类生成过多**（Groovy/SpEL/大量 lambda/字节码增强 agent），加内存只是把时间往后推。

---

## 五、四种高频模式的判读表

| 现象 | 日志特征 | 常见根因 | 处置 |
|---|---|---|---|
| 预热慢，发布后几分钟才恢复 | tier4 记录集中在启动后 60s 之后；大量方法只到 tier3 | 类加载量大、方法太大、编译线程被抢 | 类数据共享（AppCDS）、拆分巨型方法、启动期预热（`-XX:CompileCommand` 或流量预热） |
| P99 周期性抖动 | 同一方法反复 `made not entrant` + `<uncommon_trap>` | 类型轮换、集合实现变化、反射生成新类 | 固定实现类型、避免 `instanceof` 分支爆炸、减少动态代理 |
| 性能"掉一档"且不恢复 | `CodeCache is full. Compiler has been disabled.` | 动态类过多、Code Cache 太小 | 查动态类来源；再调 `ReservedCodeCacheSize` |
| 发布瞬间 CPU 打满 | 启动后 0~30s 内 C2 任务密集，`Compiler.queue` 积压 | 编译线程与业务线程抢 2 个核 | 减编译工作量、限制启动流量、必要时预热实例再摘流 |

### 一个真实案例

某订单服务，2C4G 容器，Spring Boot 3 + 大量 `@Validated` 和 MapStruct 生成的 mapper。

现象：每次发布后 40 秒内 P99 从 30ms 涨到 300ms，之后完全恢复；重启也复现。

排查：

1. JFR 里 `jdk.Compilation` 事件在发布后 0~35s 密集出现，共 4800+ 次编译；
2. `jdk.CompilerStatistics` 显示 C2 `compileTime` 累计 28s，而容器只有 2 核；
3. `Compiler.queue` 在 10s 时刻 C2 队列长度 132。

结论：不是"编译慢"，是**发布初期热点方法数量太多，2 个核要同时跑业务流量和 C2 编译**。

处置（按收益排序）：

- 打开 AppCDS（类加载不变的部分共享，减少首次解析/验证）；
- 把两个 800 行的"巨型 Service"拆成 4 个，单方法字节码从 2000+ 降到 400 以下（C2 编译时间近似与字节码规模超线性）；
- 发布时先摘流 → 用 5% 流量预热 60 秒 → 再全量；
- 保留 `-XX:CICompilerCount` 默认，没有加线程（加了只会让业务线程更饿）。

改完 P99 峰值从 300ms 降到 90ms。

---

## 六、线上低开销替代：JFR 的编译器事件

不能长期开 PrintCompilation，但可以长期开 JFR（`settings=profile`，开销约 1%）。

关键事件：

| 事件 | 用途 |
|---|---|
| `jdk.Compilation` | 单次编译：方法、层级、耗时、是否 OSR、是否成功 |
| `jdk.CompilerStatistics` | 周期性汇总：编译次数、累计耗时、排队时间、Code Cache 大小 |
| `jdk.CompilerInlining` | 内联成功/失败及原因（需要 `-XX:+UnlockDiagnosticVMOptions`） |
| `jdk.CodeCacheStatistics` | Code Cache 各段使用量（JDK 17+ 部分版本提供） |

一条实用查询（`jfr print`）：

```bash
jfr print --events jdk.Compilation --stack-depth 0 recording.jfr \
  | grep -E "method|compileLevel|succeeded" | head -50
```

更好的做法是用 JFR Event Streaming 在线消费，把"每分钟去优化次数"做成指标：

```java
try (var es = EventStream.openRepository(Path.of("/tmp/rec"))) {
    es.onEvent("jdk.Compilation", e -> {
        String method = e.getString("method");
        boolean osr = e.getBoolean("isOsr");
        int level = e.getInt("compileLevel");
        Metrics.compilation(level, osr).increment();
        if (level == 4) Metrics.c2Duration.record(e.getDuration("duration"));
    });
    es.start();
}
```

把"去优化次数"接进告警，比等业务方反馈"服务变慢了"要早至少半小时。

---

## 七、几个容易被问住的细节

**Q1：`-XX:+PrintCompilation` 会影响性能吗？**

会影响，但方式不是"变慢 20%"，而是**同步 stdout 写 + 日志量**。压测中实测 1%~3%，QPS 高、方法多时更高。它的真实风险是日志把磁盘打满、把日志采集链路压垮。

**Q2：为什么 `-Xint` 下日志全没了？**

因为 `-Xint` 关闭了 JIT，只剩解释器。它常被用来做"排除 JIT 因素"的对照实验，但代价是 10~50 倍性能下降，只能用于定位，不能上生产。

**Q3：`made not entrant` 和 `uncommon trap` 是什么关系？**

`uncommon trap` 是去优化的**触发原因**（某个假设失败），`made not entrant` 是去优化的**结果**（旧 nmethod 不再被新调用进入）。日志里通常先有 trap 再有 not entrant，但 PrintCompilation 默认不打印 trap，需要 `-XX:+TraceDeoptimization`（诊断选项）。

**Q4：编译层级 3 长时间不升 4，是问题吗？**

不一定。tier3 是 C1 全 profiling，用于收集类型信息给 C2 用。如果方法调用量一直没到 C2 阈值，就会停在 tier3——这对"中等热度"方法反而是最优解（C1 代码质量够用，编译快）。只有**明确的热点方法**卡在 tier3 才需要查（通常是 C2 队列积压或 Code Cache 满）。

**Q5：虚拟线程会影响编译日志吗？**

不会改变 JIT 行为（虚拟线程是 Java 层调度），但会改变**热点分布**：大量短生命周期的虚拟线程任务可能让某些方法快速达到编译阈值，也可能因为载体线程切换导致 profiling 数据被打散。诊断时看方法维度，不要看线程维度。

---

## 八、速查清单

发布前：

- [ ] 压测环境开 `LogCompilation` 跑一轮，统计 `inline_fail` Top 10；
- [ ] 确认 C2 编译总耗时 < 单核可支配时间的 30%（否则发布期必然抢 CPU）；
- [ ] 检查是否有方法字节码 > 1000（拆分）；
- [ ] `CICompilerCount` 与容器 CPU limit 匹配，CPU limit < 2 时考虑预热而非加线程。

线上：

- [ ] 常开 JFR（profile），采集 `jdk.Compilation` / `jdk.CompilerStatistics`；
- [ ] 告警项：每分钟去优化次数、C2 队列长度、Code Cache 使用率；
- [ ] 看到 `CodeCache is full` 立即查动态类来源，不要只加大 `ReservedCodeCacheSize`。

排查顺序：

**现象 → JFR 确认编译行为异常 → jcmd 看队列/CodeCache 快照 → 灰度开 PrintCompilation 聚合 → 必要时 LogCompilation + JITWatch 看内联树 → 改代码 → 同脚本对比。**

---

## 总结

1. JIT 日志不是"给 JVM 工程师看的"，它是**应用性能归因的第一手证据**：预热曲线、去优化风暴、编译停摆、编译抢 CPU，四种现象的日志特征完全不同。
2. 读 PrintCompilation 的核心规则只有一条：**同一个编译 ID 的多行是同一产物的生命周期**。看懂这一点，`made not entrant` 就不再是噪音。
3. LogCompilation 的价值在 `<inline_fail reason>` 和 `<phase duration>`，它回答的是"为什么没内联"和"编译时间花在哪"，这两件事参数调不出来，只能改代码。
4. 2 核容器是 JIT 最难受的环境：编译线程数和业务线程数在同一块 CPU 上抢。此时**减少编译工作量**（拆方法、AppCDS、预热）比**增加编译资源**有效得多。
5. 线上长期观测用 JFR，一次性归因用 LogCompilation，现场快照用 jcmd。三者不要混用，也不要长期开高开销的那个。
