---
title: 【性能调优】PMU 硬件性能计数器与 Java：IPC、分支预测失败和 Top-Down 分析
date: 2026-12-16 08:00:00
tags:
  - Java
  - 性能调优
  - Linux
  - CPU
  - 微架构
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】PMU 硬件性能计数器与 Java

## 前言

性能排查到最后，总会遇到这种局面：JFR 没有长停顿，async-profiler 的热点方法排序正常，GC 日志干净，CPU 使用率却死死顶在 90%，QPS 上不去。

这时候你需要的不是「哪些方法耗时」，而是「CPU 在干什么」。同样是 100% 的 CPU，可能是：

- 指令执行效率低（IPC 只有 0.3，后端访存打满）；
- 分支预测频繁失败（大量不可预测的条件跳转）；
- 前端取指跟不上（JIT 生成的代码体积大、i-cache 打满）；
- 已经被 JIT 优化得很好了，只是活确实多（IPC 2.5，retire 指令数就是多）。

这些信息不在 JVM 里，而在 CPU 的 **PMU（Performance Monitoring Unit，性能监控单元）** 里。Linux 的 `perf` 把它抽象成 `perf_event_open` 系统调用，Java 本身没有公开 API，但完全可以采集、接入监控，并用它解释「为什么 JIT 优化完了还慢」。

这篇讲清四件事：PMU 能数什么、Top-Down 怎么把数字变成归因、Java 应用怎么采、以及七个最常见的坑。

## 一、PMU 到底在数什么

现代 x86 CPU 里有两类硬件计数器：

**固定计数器（Fixed）**：位置固定、永远可用的几个（Intel 通常 3 个：`instructions`、`cycles`、`ref-cycles`；Ice Lake 之后增加 `topdown.slots`）。ARM64 上是 `cycles`、`instructions` 等。

**通用计数器（Programmable）**：通常 4 个（Intel）或 6 个（AMD Zen），可以编程选择事件。事件用 `event=0x..,umask=0x..` 编码，Linux 已经预定义了一大批别名：

```bash
# 查看本机可用的预定义事件
ls /sys/bus/event_source/devices/cpu/events/
# branch-misses  cache-misses  cycles  instructions  ref-cycles  topdown.slots ...

cat /sys/bus/event_source/devices/cpu/events/branch-misses
# event=0xc4,umask=0x00
```

常用事件的含义：

| 事件 | 含义 | 用途 |
| --- | --- | --- |
| `cycles` | CPU 核心时钟周期（受频率影响） | 算 CPI、IPC |
| `ref-cycles` | 参考时钟周期（不受 turbo 影响） | 跨机器比较周期数 |
| `instructions` | 退休（retire）的指令数 | 算 IPC |
| `branch-misses` | 分支预测失败次数 | 数据结构/分支结构问题 |
| `cache-references` / `cache-misses` | 末级缓存访问 / miss | 访存局部性 |
| `LLC-load-misses` | LLC 读 miss | 内存带宽/随机访存 |
| `dtlb_load_misses.walk_pages` | 页表遍历 | 大内存随机访问、THP |

两个派生指标最常用：

```
CPI = cycles / instructions
IPC = instructions / cycles
```

**IPC 不是一个「越高越好」的绝对指标**，但它的量级非常能说明问题：现代 cores 上 IPC 2~4 很常见，0.2~0.5 基本意味着大量停顿（stall），1 左右说明流水线利用一般，而 IPC 高于 3 往往说明循环被 SIMD 化、分支高度可预测。

权限先看这个：

```bash
cat /proc/sys/kernel/perf_event_paranoid
```

| 值 | 行为 |
| --- | --- |
| -1 | 几乎全放开 |
| 0 | 禁止非特权用户使用 raw tracepoint / ftrace |
| 1 | 再禁止 CPU 事件访问 |
| 2 | 再禁止内核态采样（**默认值**，用户态 `:u` 可用） |
| 3 | 完全禁止非特权 `perf_event_open` |

容器里默认通常还是继承宿主机的 2，所以 `perf record` 不加 `:u` 会报 `Permission denied`。需要内核态采样时给容器加 `CAP_PERFMON`（Linux 5.8+，或老的 `CAP_SYS_ADMIN`），或者宿主机把 `perf_event_paranoid` 调到 1。云厂商的部分实例类型（尤其是嵌套虚拟化规格）不暴露 PMU，`perf stat true` 会直接报 `No such file or directory`，这时候只能换实例规格。

## 二、Top-Down：把计数器变成归因

光有 IPC 和 branch-misses 还不够。Intel 提出的 **Top-Down Microarchitecture Analysis（TMA）** 把每个流水线「槽位（slot）」的归属分成四类：

| L1 分类 | 含义 | 典型根因 |
| --- | --- | --- |
| **Retiring** | 槽位被最终退休的有用指令占用 | 真的是指令多（GC、循环、序列化） |
| **Bad Speculation** | 猜错分支、机器清空白白浪费 | 分支预测失败、数据依赖的间接跳转 |
| **Frontend Bound** | 指令取不进来 | i-cache miss、指令解码宽度不足、JIT 代码膨胀、itlb miss |
| **Backend Bound** | 后端执行/访存阻塞 | 内存延迟、LLC miss、DTLB miss、除法的执行端口 |

L2 还会继续细分，比如 Backend → Memory Bound / Core Bound，Memory Bound → L1/L2/L3/DRAM Bound，Frontend → Fetch Latency / ICache，Bad Speculation → Branch Mispredicts / Machine Clears。

命令层面：

```bash
# 需要支持 topdown 的 Intel CPU（Ice Lake 及之后有 topdown.slots）
perf stat --topdown -a -- sleep 1

# 指定进程
perf stat --topdown -p 12345 -- sleep 1
```

输出大意：

```
#           retiring      bad speculation     frontend bound   backend bound
#            SMT 0  SMT 1   SMT 0  SMT 1   SMT 0  SMT 1   SMT 0  SMT 1
  1.23%      52.1    49.0    3.2     2.9     8.4     9.1    36.3    39.0
```

**读法的关键是「占比最大的那一类」**。一个典型 Java 服务的数字：

| 场景 | Retiring | Bad Speculation | Frontend | Backend |
| --- | --- | --- | --- | --- |
| 健康 | 55% | 5% | 10% | 30% |
| 随机链表遍历 | 20% | 10% | 8% | 62% |
| megamorphic 虚调用 | 40% | 22% | 14% | 24% |
| 大 JSON 序列化 | 60% | 4% | 12% | 24% |
| JIT 代码膨胀 / 大量内联 | 45% | 6% | 30% | 19% |

需要强调：**TMA 是自顶向下 100% 归因的**，四个 L1 加起来等于 100%（含 SMT 的划分）。如果 sum 不为 100，通常是计数器被多路复用（multiplexed）导致的缩放误差。

## 三、采样命令与 Java 符号化

计数只能告诉你「什么样的问题」，要定位到代码还得采样：

```bash
# 每 1ms 采一次，带调用栈，用户态精确事件
perf record -e cycles:u -F 1000 -g -p 12345 -- sleep 10
perf report

# 分支栈（LBR）：看是哪个跳转在失败
perf record -e cycles:u -j any,u -F 999 -p 12345 -- sleep 5

# 单线程（找出 TID：jstack 或 ps -L）
perf stat -t 12346 -e cycles,instructions,branch-misses -- sleep 5
```

`:p` / `:pp` 表示使用 PEBS 精确采样（Precise Event Based Sampling），能把事件精确到引起它的那条指令；`cycles:pp` 在支持的平台上比 `cycles` 好用得多，尤其是在出现大量 `[unknown]` 符号时。

Java 的老问题是 JIT 代码的符号：

```
  45.21%  [unknown]  [.] 0x00007f9c2c3a1e40
```

三种解决方式：

1. **部署 perf-map-agent**：`-agentpath:/opt/perf-map-agent/libperfmap.so`，它在 `/tmp/perf-<pid>.map` 里写 JIT 方法的地址范围，perf 就能解析；
2. **保留帧指针**：`-XX:+PreserveFramePointer`，perf 用 `--call-graph fp` 展开；代价是占用一个寄存器、略微影响性能（有争议，但现代 JIT 损失通常 <2%）；
3. **`perf inject --jit`**：用 JIT dump（`-XX:+DumpPerfMapAtExit` 或 JVMTI 的 `CompiledMethodLoad` 回调）把符号注入采样结果。

如果是容器里的 Java，别忘了 `perf` 也需要 `ptrace` 权限（或者 `CAP_SYS_PTRACE`），`perf record -p` 在内核里用的是 ptrace 式的 attach。

还有一个被很多人误会的选项：`-XX:+UsePerfData` 是 **hsperfdata**（JVM 自己的监控共享内存，`/tmp/hsperfdata_root/<pid>`），和 CPU 的 PMU 没有关系。看到 `perf` 就在 JVM 参数里加 `-XX:+UsePerfData` 的，十有八九搞混了。

## 四、Java 侧怎么采集

JDK 没有 PMU 的公开 API，但有三条路：

### 1. JMH 的 `perfnorm` / `perfasm`

基准测试阶段用起来最省事：

```bash
mvn -q clean package
java -jar target/benchmarks.jar -prof perfnorm   # IPC / cycle 归一到 op
java -jar target/benchmarks.jar -prof perfasm    # 采样到汇编级别
```

`perfnorm` 会把 `cycles`、`instructions`、`branch-misses` 按每个操作归一化，直接看「这个实现比那个实现多花了多少周期、多失败了多少分支」。`perfasm` 输出的是热点汇编，适合确认 JIT 是否把虚调用去虚化、是否生成了预期外的屏障。

### 2. async-profiler 的 perf 事件

async-profiler 的事件不一定非得是 `cpu`（time-based），也可以直接指定 perf 事件：

```bash
asprof -e cycles -f out.html 12345
asprof -e branch-misses -d 30 -f br.html 12345
asprof -e cache-misses -f cache.html 12345
```

在容器里使用时同样取决于 `perf_event_paranoid`；没有权限时会回退到 `itimer`，日志里会有一句提示，别以为自己在采硬件事件。

### 3. 自己用 Java 采集（调 perf 命令）

不想引入 native agent，就定时跑 `perf stat -x,` 解析输出，打进 Micrometer：

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.*;

public final class PmcSampler {

    public record Pmc(long cycles, long instructions, long branchMisses, long llcMisses) {
        public double ipc() {
            return cycles == 0 ? 0 : (double) instructions / cycles;
        }
    }

    private static final List<String> EVENTS =
            List.of("cycles", "instructions", "branch-misses", "LLC-load-misses");

    public static Pmc sample(long pid, int seconds) throws IOException, InterruptedException {
        List<String> cmd = new ArrayList<>(List.of("perf", "stat", "-x,", "-p",
                String.valueOf(pid), "-e", String.join(",", EVENTS), "--", "sleep",
                String.valueOf(seconds)));
        Process p = new ProcessBuilder(cmd).redirectErrorStream(true).start();
        String out = new String(p.getInputStream().readAllBytes(), StandardCharsets.UTF_8);
        p.waitFor();

        Map<String, Long> values = new HashMap<>();
        for (String line : out.split("\\R")) {
            String[] f = line.split(",");
            if (f.length >= 3 && !f[0].isBlank()) {
                try {
                    values.put(f[2], Long.parseLong(f[0].replace(",", "").trim()));
                } catch (NumberFormatException ignore) {
                    // perf 的提示行、空行
                }
            }
        }
        return new Pmc(values.getOrDefault("cycles", 0L),
                values.getOrDefault("instructions", 0L),
                values.getOrDefault("branch-misses", 0L),
                values.getOrDefault("LLC-load-misses", 0L));
    }

    public static void main(String[] args) throws Exception {
        long pid = ProcessHandle.current().pid();
        while (true) {
            Pmc p = sample(pid, 2);
            System.out.printf("IPC=%.2f branch-miss=%.2f%% llc-miss/kinst=%.1f%n",
                    p.ipc(),
                    p.cycles() == 0 ? 0 : 100.0 * p.branchMisses() / p.cycles(),
                    1000.0 * p.llcMisses() / Math.max(1, p.instructions() / 1000.0));
            Thread.sleep(8000);
        }
    }
}
```

注意这里的 `perf stat` 会把进程内所有线程汇总（GC 线程、JIT 编译线程也在里面），所以**不要拿它做「单请求」的归因**，它只适合做**趋势与异常检测**：IPC 从 2.1 掉到 0.4、branch-miss 从 3% 涨到 15%，这些变化比绝对值有意义得多。真要按线程，用 `jstack` 拿到 TID 再 `perf stat -t`。

## 五、三种典型 Java 负载的归因

### 1. 随机访存：后端 Memory Bound

```java
// 链表节点在堆上随机分布，每次 next 都可能是一次 LLC miss
for (Node n = head; n != null; n = n.next) {
    sum += n.value;
}
```

特征：`Backend Bound` 60%+，`LLC-load-misses` 高，IPC 0.3~0.5，代码看似很简单。改法不是换算法，而是换数据布局：`ArrayList` / 基本类型数组 / 按访问顺序排列的结构，甚至 `@Contended` 和对象字段重排。JIT 的逃逸分析对此无能为力——对象已经逃逸了。

### 2. 虚调用与分支：Bad Speculation

特征：`Bad Speculation` 20%+，`branch-misses` 率高。常见原因是 **megamorphic call site**（调用点收到 3 种以上实现，JIT 放弃单态/双态内联），以及 switch/条件链在数据上不可预测。JIT 日志里可以看到：

```
java.lang.invoke.MutableCallSite
  ...
  made not entrant (reason: ...)
```

或者用 `-XX:+PrintInlining` 看到 `virtual call (megamorphic)`。处理方式包括：按类型拆分循环、用 sealed interface + pattern matching、把策略对象在循环外分派、减少接口层次。

### 3. i-cache：Frontend Bound

特征：`Frontend Bound` 25%+，`iTLB-load-misses` 高，方法巨大（几千字节的编译代码）。这在 Java 里并不罕见：大量 getter/setter 被内联进一个巨型方法、lambda 嵌套、宏式的流式 API。改法：拆小方法（反而有利于 i-cache）、减少不必要的内联、避免在热点路径上生成海量 lambda 类。

## 六、`perf c2c`：不用猜的伪共享

如果怀疑**伪共享（false sharing）**，PMU 还能给出直接证据：`perf c2c` 利用 HITM（HIT Modified）事件找出「同一个 cache line 被多个核争用」的地址。

```bash
perf c2c record -F 1000 -a -- sleep 10
perf c2c report --stdio | head -50
```

报告里 `HITM` 次数高的 cache line 基本就是伪共享点。比起自己对着内存布局猜，这个工具直接给出堆地址，再结合 `jcmd GC.class_histogram` 或 `-XX:+PrintFieldLayout` 定位字段。Java 里的经典解法是 `@Contended`（需要 `-XX:-RestrictContended` 才能作用于用户类）或者按 cache line 对齐把热点字段隔离。

## 七、七个坑

**坑 1：多路复用（multiplexing）没注意。** 可编程计数器只有 4 个，你要数 8 个事件，内核就在时间上分时复用，并在 `perf stat` 输出里标 `(25.00%)`。百分比越低，误差越大；这种数字只能看量级，不能当精确值。要么减少事件，要么多次运行。

**坑 2：SMT 超线程。** 两个逻辑核共享物理核心的计数器，`-a` 系统级统计会把两者混在一起；单线程进程跑在哪个核上还会漂移。做严格对比时用 `taskset` 绑核，并关闭调度迁移。

**坑 3：频率。** `cycles` 随 turbo 变化，`ref-cycles` 才是稳定时间基准。跨机器对比周期数时先用 `ref-cycles` 归一化，再用 `/proc/cpuinfo` 的 `cpu MHz` 看当前频率。容器里的 CPU quota 导致 throttling 时，`cycles` 也会下降——这不是程序变快了，是被限速了。

**坑 4：容器权限与云平台。** 默认 `perf_event_paranoid=2` 只能采用户态，不加 `:u` 就会报错；加了 `:u` 又采不到内核路径（syscall、page fault 处理）。K8s 里要给 Pod 加 `CAP_PERFMON` + `CAP_SYS_PTRACE`，很多安全基线是不允许的，这时只能用宿主机的 `perf` 挂 namespace 或者降级到 `itimer` 采样。

**坑 5：`perf stat -p` 包含所有线程。** GC、JIT 编译、日志后台线程都会计入，一个 8 核的 JVM 有 20+ 线程，统计值描述的是「整个进程」而不是「业务线程」。要做单请求分析，请用 JMH 的 `perfnorm`，或者在压测时用 `-t TID` 绑定到业务线程。

**坑 6：JIT 符号缺失导致「热点全在 unknown」。** 没有 perf-map-agent 时，所有采样点都是地址，`perf report` 只能告诉你有热点，告诉不了你是谁。`-XX:+PreserveFramePointer` 是成本最低的补救，但要注意它只解决栈展开，不解决符号；两者组合才完整。

**坑 7：把 PMU 数字当基准测试结论。** PMU 采样是统计性的，`perf record -F 99` 只有 99 次/秒，短时间测试可能只采到几十个样本。至少跑几十秒、看多个事件的一致性，再用 JMH 的吞吐指标交叉验证。

## 八、面试追问

**Q1：CPU 使用率高，但 IPC 也很高，说明什么？**
说明流水线效率不错，是真的在干活。这时候要查的是「指令数是否合理」——是不是在跑低效的业务逻辑（大量 JSON 序列化、重复计算、GC 冲刺），或者被 CPU quota 卡住、`cycles` 被限速后显得「效率高」。

**Q2：`branch-misses` 高就一定要优化分支吗？**
不一定。分支失败有的是数据相关不可预测（日志级别判断、hash 冲突探测），有的是算法结构（排序、二分查找），前者可以通过分支消除/查表改善，后者是固有成本。要看失败率相对 `instructions` 的比例，以及是否落在热点调用栈上。

**Q3：为什么 `perf stat` 的 IPC 和 `top` 的 CPU% 对不上？**
`top` 的 CPU% 是「CPU 时间 / 墙钟时间」，包含用户态和内核态、所有线程；IPC 是「指令数 / 周期数」，只描述已执行指令在流水线上的效率。两者衡量的维度不同。CPU 100% 且 IPC 0.3，说明核心一直在等，不是在算。

**Q4：PMU 计数器和 JFR 的 `jdk.CPULoad`/`jdk.ThreadCPULoad` 有什么区别？**
JFR 给的是操作系统层面的 CPU 时间（线程执行了多久），PMU 给的是硬件事件（退休指令、周期、miss）。JFR 回答「谁花的时间多」，PMU 回答「时间花在流水线的哪个阶段」。两者是互补的：先用 JFR/async-profiler 找方法，再用 PMU 解释方法内部的瓶颈。

**Q5：在 Kubernetes 里怎么给 Java 服务开 PMU？**
三件事：Pod 加 `CAP_PERFMON`（或 `CAP_SYS_ADMIN`）与 `CAP_SYS_PTRACE`；确认节点的 `perf_event_paranoid` 允许用户态采样（默认 2 即可）；如果是多租户集群，用 `perf` 的 `cgroup` 过滤或 `--pid` 限定范围。多数托管 K8s 不允许改节点 sysctl，这时应当在节点级 DaemonSet 里采集，或者接受只能用 `itimer` 降级。

## 总结

- PMU 把「CPU 在干什么」变成可数的事件：cycles、instructions、branch-misses、LLC-miss；
- IPC 是入口，Top-Down 四分类才是归因，后端 bound 优先查访存局部性，bad speculation 查虚调用与分支，frontend 查代码体积；
- Java 没有 PMU API，但 JMH `perfnorm`/`perfasm`、async-profiler 的 `-e`、以及解析 `perf stat -x,` 都能落地；
- JIT 符号、多路复用、SMT、容器权限是四个最常见的读数陷阱；
- 用趋势而非绝对值，用 `perf c2c` 定位伪共享，用 JFR 定位方法，用 PMU 解释方法内部。

当你下次对着 100% CPU 无从下手时，先看 IPC：**0.4 的 CPU 满，和 3.2 的 CPU 满，是两个完全不同的故事。**
