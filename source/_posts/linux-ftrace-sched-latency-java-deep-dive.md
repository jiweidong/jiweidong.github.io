---
title: 【性能调优】ftrace 调度延迟追踪与 Java 线程归因深度实战：sched_switch、wakeup 与 perf sched
date: 2026-12-17 08:00:00
tags:
  - Java
  - Linux
  - ftrace
  - 性能调优
  - 调度延迟
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】ftrace 调度延迟追踪与 Java 线程归因

## 前言

线上接口 P99 从 30ms 涨到 300ms，CPU 只有 40%，GC 日志很干净，下游 RT 也正常。你怀疑是「线程没排上 CPU」，但 `top` 看不出来，`async-profiler` 的 CPU 火焰图只看到 `park`。

这种时候要回答的问题不是「CPU 忙不忙」，而是三个更细的问题：

1. 线程**被唤醒后**，等了多久才真正上 CPU？（run queue latency / scheduling delay）
2. 这段时间里，CPU 是被谁占了？是业务线程、GC 线程，还是别的容器？
3. 有没有发生**跨核迁移**、被 `cpu.max` 限流（throttling），或者中断把核抢走？

硬件计数器（IPM、branch miss、LLC）回答不了这类问题，因为它是「指令级」的；`async-profiler` 的 CPU 模式回答「谁在跑」，回答不了「谁在等」。要回答「等」，得用**软件追踪**：`ftrace` 的 `sched_*` 事件，以及建立在它之上的 `perf sched`。

这篇文章讲：ftrace 的最小可用集、`sched_switch`/`sched_wakeup` 怎么算延迟、`perf sched latency` 怎么读、Java 线程名如何对上内核 `comm`、以及容器里的三个陷阱。

## 一、ftrace 是什么：不写代码的内核可观测性

ftrace 是内核内置的函数/事件追踪框架，通过 `tracefs`（通常挂在 `/sys/kernel/tracing`，兼容 `/sys/kernel/debug/tracing`）暴露。核心概念只有几个：

| 概念 | 位置 | 作用 |
|---|---|---|
| tracer | `available_tracers` | `function`、`function_graph`、`irqsoff`、`wakeup`、`nop` 等 |
| event | `events/**/enable` | tracepoint，`sched_switch`、`sched_wakeup` 在这 |
| filter | `events/.../filter` | 事件字段过滤，例如只抓 pid=123 |
| buffer | `buffer_size_kb`、`per_cpu` | 每 CPU 环形缓冲 |
| instance | `instances/<name>/` | 多套独立 tracer 配置（互不干扰） |
| trace 输出 | `trace`、`trace_pipe`、`snapshot` | 读取 |

最小可用流程：

```bash
mount -t tracefs nodev /sys/kernel/tracing   # 一般已自动挂载
cd /sys/kernel/tracing

# 0. 清场
echo 0 > tracing_on
echo nop > current_tracer
: > trace
: > set_event

# 1. 只抓调度事件
echo 0 > events/enable
echo 1 > events/sched/sched_switch/enable
echo 1 > events/sched/sched_wakeup/enable

# 2. 记录 10 秒
echo 1 > tracing_on
sleep 10
echo 0 > tracing_on

# 3. 读
head -50 trace
```

输出长这样（字段顺序固定，但别用 awk 按空白切分，用 `=` 解析更稳）：

```
java-1234  [002] d..2.  1234.567890: sched_switch: prev_comm=java prev_pid=1234 prev_prio=120 prev_state=S ==> next_comm=nginx next_pid=5678 next_prio=120
java-1234  [002] d..2.  1234.567912: sched_wakeup: comm=java pid=1234 prio=120 target_cpu=002
```

### 1.1 `sched_switch` 的字段怎么读

- `prev_*`：被换下去的线程（`prev_state=S` 表示它主动睡了，`R` 表示被抢占后还在 runnable 队列里）。
- `next_*`：即将上 CPU 的线程。
- `[002]`：CPU 号。
- `d..2.`：`preempt-depth` / irq 上下文等 flags，`2.` 说明在软中断上下文附近，用于判断是否在中断里发生。

### 1.2 `trace_clock` 选全局时钟

跨核比较必须用同一个时钟源：

```bash
echo global > trace_clock
# 或者用 TSC（x86，精度/开销最好，但要注意多核一致性）
echo x86-tsc > trace_clock
```

默认是 `local`（每核时钟），多核时无法直接相减。

## 二、算「调度延迟」：从 wakeup 到 switch

调度延迟（也叫 run queue latency）的定义是：

```
latency = (线程真正上 CPU 的时间) - (线程被唤醒的时间)
```

即 `sched_wakeup` 到 `sched_switch` 里 `next_pid == 该线程` 的时间差。

用 ftrace 的 `wakeup` tracer 可以直接得到「超过阈值才打印」的结果，开销更低：

```bash
cd /sys/kernel/tracing
echo 0 > tracing_on
echo wakeup > current_tracer
echo 50 > tracing_thresh          # 只记录延迟 > 50us 的唤醒
echo 1 > tracing_on
sleep 30
echo 0 > tracing_on
cat trace | head -40
```

`wakeup` tracer 的输出会显式给出延迟，例如：

```
java-1234  [002] d..2.  1234.567890: wakeup: comm=java pid=1234 prio=120
  => CPU 2, latency: 1200 us
```

### 2.1 `preemptirqsoff` 抓「中断/关抢占」

如果延迟集中在某个核、且 `sched_switch` 显示一段时间内根本没有切换，多半是**中断关闭时间过长**或**软中断爆了**：

```bash
echo 0 > tracing_on
echo preemptirqsoff > current_tracer
echo 1 > tracing_on
sleep 30
echo 0 > tracing_on
cat trace_pipe | head
```

这个 tracer 会记录「关中断/关抢占的最长路径」，对网络收包（NAPI）、块设备 IO 完成中断这类场景特别有效。

### 2.2 `function_graph` 定位到函数

知道「在 `irq` 上下文里卡了 2ms」，下一步要看卡在哪个函数：

```bash
echo function_graph > current_tracer
echo 'handle_softirqs' > set_graph_function   # 只跟这个函数
echo 1 > tracing_on
sleep 5
echo 0 > tracing_on
cat trace | head -100
```

`set_graph_function` 比全量 `function_graph` 安全得多——全量会让系统直接卡死（每个函数进出都记录）。

## 三、perf sched：把「等」变成统计量

ftrace 适合「看现场」，`perf sched` 适合「看分布」。它也是基于 `sched_switch`/`sched_wakeup` 事件，但做了聚合。

```bash
# 记录 30 秒
perf sched record -C 0-7 -- sleep 30

# 1) 延迟排行
perf sched latency -s max
```

输出示例：

```
 -------------------------------------------------
  Task                  |   Runtime | Switches | Average delay |  Maximum delay
  java (1234)           |   120.345 ms |     1200 |   1.234 ms    |   152.345 ms
  jbd2/nvme0n1-8 (123)  |    ...
```

读法：

- `Runtime`：该任务在 CPU 上真正运行的时间。
- `Switches`：上下文切换次数。
- `Average delay`：**每次被唤醒到上 CPU 的平均等待**。
- `Maximum delay`：最大等待。**这个值才是 P99 的线索**。

再看「谁在你等的时候占着 CPU」：

```bash
perf sched timehist -w -s
# -w 显示 wakeup 延迟，-s 显示 summary
```

`timehist` 每一行是一个调度区间，带 `wait time`（wakeup → 上 CPU），能按时间轴看到「从 10:00:05 开始 java 的 wait time 突然从 0.1ms 跳到 100ms」——这时去对日志、对发布、对 GC。

按单个进程过滤：

```bash
perf sched record -p $(pgrep -f 'myapp.jar') -- sleep 30
perf sched latency -p $(pgrep -f 'myapp.jar') -s max
```

⚠️ 注意 `perf sched` 的 `-p` 只能跟一个 pid 格式时，用 `-p 1234`；容器里 pid 是宿主机 pid，别用容器内 pid。

## 四、Java 线程名怎么对上内核 `comm`

这是 Java 场景最容易卡住的一步。内核 tracepoint 的 `comm` 来自 `task->comm`（15 字节），默认是 `java`。

### 4.1 平台线程：`Thread.setName` 会同步

JDK 里 `Thread.setName()` 对平台线程会调用 `pthread_setname_np`，所以你会看到：

```
myapp-worker-1-... - 线程名会被截断为 15 字符
```

因此**给线程起个短名字**是低成本的高收益动作：

```java
Thread.ofPlatform()
      .name("llm-io-", 0)     // 会变成 llm-io-0, llm-io-1...
      .factory()
      .newThread(task)
      .start();
```

但注意：`Thread.ofPlatform().name(prefix, start)` 生成的名字长度要控制在 15 字节内，否则会被截断且难以辨认。

### 4.2 虚拟线程：carrier 是 `ForkJoinPool`

虚拟线程本身不在内核里独立调度，调度单位是 carrier thread（`ForkJoinPool-1-worker-N`）。所以：

- 在 `sched_switch` 里你看到的是 `ForkJoinPool-1-worker-` 的延迟；
- 虚拟线程的「阻塞」是 `park`/`unpark`，它的等待时间要用 JFR 的 `jdk.VirtualThreadPinned`、`jdk.VirtualThreadScheduled` 事件看；
- 如果 carrier 线程被 pin 住（`synchronized` 块里做 IO），`sched_switch` 会显示 carrier 长时间 `R` 状态，这是 pinning 的信号。

### 4.3 JIT 符号：`perf` 看 Java 需要 perfmap

如果要用 `perf record` 做 `-g` 栈采样，JVM 需要生成 `/tmp/perf-<pid>.map`：

```bash
java -XX:+PreserveFramePointer -XX:+UnlockDiagnosticVMOptions -XX:+DumpPerfMapAtExit ...
```

或者用 `perf-map-agent` 在运行期 dump。`async-profiler` 自己实现了符号化，不依赖 perfmap；但 `perf sched` 只看调度事件，不需要符号。

## 五、容器里的三个陷阱

### 5.1 cgroup CPU 限流：延迟的另一种来源

如果容器设置了 `cpu.max`（比如 `200000 100000`），配额用完时，整个 cgroup 会被 throttled，线程在 runnable 队列里等着——**这在内核 tracepoint 里表现为普通的调度延迟**，看起来像「CPU 被别的线程占了」，其实是配额墙。

先看限流统计：

```bash
cat /sys/fs/cgroup/cpu.stat
# nr_periods 10000
# nr_throttled 4321      ← 限流次数
# throttled_usec 12345678
```

如果 `nr_throttled` 占比高，加大 quota 或降低并发，比继续调线程池有意义。

### 5.2 追踪只覆盖当前 netns/pidns？

tracefs 是内核全局的，但**容器里通常没有挂载 tracefs**，需要特权或 `CAP_SYS_ADMIN`。可以：

- 在宿主机上抓，然后用 `pid` 对应到容器（`/proc/<pid>/cgroup` 看归属）；
- 或给容器挂载 tracefs 并授权（生产不建议）；
- 或者用 `bpftrace`（需 `CAP_BPF`/`CAP_PERFMON`，内核 ≥5.8）。

### 5.3 `perf` 的 `-C` 与 CPU 亲和性

`perf sched record -C 0-3` 只抓这 4 个核。如果 JVM 被 `cpuset` 绑到 4-7，你就抓不到任何东西——还以为是「没有延迟」。先确认：

```bash
cat /sys/fs/cgroup/cpuset.cpus.effective   # cgroup v2
taskset -cp $(pgrep -f 'myapp.jar')
```

## 六、一次真实排查：P99 的 100ms 尖刺

背景：支付网关，Java 21，虚拟线程，K8s，P99 偶发 300ms。

**第 1 步：确认不是 GC**

```bash
jstat -gcutil <pid> 1000 | tail
# 老年代 40%，YGC 0.1s，没有 Full GC
```

**第 2 步：看 CPU 限流**

```bash
cat /sys/fs/cgroup/cpu.stat
# nr_throttled 占比 0.3%，排除
```

**第 3 步：perf sched**

```bash
perf sched record -C 0-7 -- sleep 60
perf sched latency -s max | head -20
```

发现 `ForkJoinPool-1-wo` 的 maximum delay 180ms，average delay 只有 0.4ms——**长尾偶发**。

**第 4 步：timehist 定位时间点**

```bash
perf sched timehist -w --sort wait | tail -50
```

发现尖刺集中在每秒的同一时刻，间隔 1 秒。

**第 5 步：抓 ftrace**

```bash
echo 1 > events/sched/sched_switch/enable
echo 1 > events/irq/irq_handler_entry/enable
echo 1 > events/irq/irq_handler_exit/enable
```

在尖刺窗口附近看到：`irq_handler_entry` 里 `eth0` 的中断处理耗时 90ms，其间 CPU 上没有切换——**网卡中断处理占了核**。

**第 6 步：定位中断来源**

```bash
cat /proc/interrupts | sort -k2 -nr | head
# 或者用 mpstat -I SUM -P ALL 1
```

发现某队列的 CPU 上软中断 `NET_RX` 飙升，`softnet_stat` 的第 2 列（dropped）也在涨。

**第 7 步：处理**

- 给网卡开启 RPS/RFS，把软中断分散到多核；
- JVM 的 `cpuset` 避开中断最密集的核；
- 业务侧给虚拟线程的阻塞 IO 加超时预算，避免被单次中断放大成 300ms。

最终 P99 回到 40ms 以内。这个案例里，如果只盯 `async-profiler` 的 CPU 图，你会看到 `ForkJoinPool` 在跑、`epoll_wait` 在等，永远看不到「中断把核吃了」。

## 七、面试追问

**Q1：`sched_switch` 和 `sched_wakeup` 的区别？**

A：`sched_wakeup` 是「把一个睡眠任务唤醒、放进 runnable 队列」，`sched_switch` 是「CPU 从 A 切到 B」。延迟 = wakeup 到该任务作为 next 上 CPU 的时间差。`wakeup` tracer 就是基于这两个事件算的。

**Q2：`perf sched latency` 的 `Average delay` 很低，但 P99 高，说明什么？**

A：说明延迟是**偶发**的，不是持续的。这种情况要看 `Maximum delay` 和时间分布（`timehist`），而不是平均值。偶发尖刺常见原因：中断处理、软中断、cgroup 限流、内存回收（direct reclaim）、GC 停顿后的「补偿性唤醒」。

**Q3：为什么 CPU 使用率 40% 还会有调度延迟？**

A：CPU 使用率是「时间占比」，不等于「随时可用」。可能出现：某个核 100%（中断/单线程热点）而其他核空闲；或者 cgroup 配额被用完（整体限流）；或者线程在等锁/等 IO 而不是等 CPU。先确认「等的是什么」，再谈调度。

**Q4：虚拟线程的调度延迟怎么测？**

A：内核侧看 carrier thread 的 `sched_switch` 延迟。虚拟线程自身在 JVM 内调度，`park` 后由 `ForkJoinPool` 的 worker 执行，所以「虚拟线程等了多久」要用 JFR（`jdk.VirtualThreadScheduled`、`jdk.VirtualThreadParked`）或 Micrometer 的 virtual thread 指标。两者要结合起来看：carrier 延迟高 → 内核/CPU 层问题；carrier 不忙但虚拟线程等很久 → pinning 或 `ForkJoinPool` 并行度不足。

**Q5：`function_graph` 能不能在生产用？**

A：不建议全量开。`set_graph_function` 限定到单个函数、配合小 buffer 和短时间（秒级）可以用于定位；但任何 ftrace tracing 都会带来开销（µs 级每事件），QPS 高的服务要谨慎，最好在预发或灰度实例上做。生产优先用 `perf sched` 和专业工具（async-profiler、JFR）。

## 八、工具选择速查表

| 要回答的问题 | 工具 | 开销 |
|---|---|---|
| 谁在被唤醒后等 CPU | `perf sched latency` | 低 |
| 具体哪个时间点延迟高 | `perf sched timehist -w` | 低 |
| 关中断/关抢占最长多久 | `preemptirqsoff` tracer | 中 |
| 延迟发生在哪个函数 | `function_graph` + `set_graph_function` | 中高 |
| 是不是 cgroup 限流 | `cpu.stat` 的 `nr_throttled` | 无 |
| 中断是不是元凶 | `/proc/interrupts`、`softnet_stat`、`mpstat -I` | 无 |
| Java 内部谁在等 | JFR / async-profiler `-e wall` | 低中 |

## 总结

- 调度延迟是「wakeup → switch」的时间差，不是 CPU 使用率。
- `perf sched` 看分布和长尾，`ftrace` 看现场和函数级归因，两者配合。
- Java 线程名要短、虚拟线程要看 carrier，`perf` 看栈需要 perfmap。
- 40% CPU 仍高延迟，先查中断、cgroup 限流、direct reclaim。

下一轮我会写「Agent 的计划校验与重规划」，把这种「先看现场、再谈归因」的思路搬到 AI 编排上。
