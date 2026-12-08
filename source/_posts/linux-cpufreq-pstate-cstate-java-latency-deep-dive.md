---
title: 【性能调优】CPU 频率与 C-state 如何制造 Java 的 P99 抖动：P-state、idle 唤醒与云上 steal
date: 2026-12-08 08:10:00
tags:
  - Java
  - Linux
  - 性能调优
  - CPU
  - 延迟
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】CPU 频率与 C-state 如何制造 Java 的 P99 抖动

## 前言

有一个非常折磨人的问题类型：**吞吐正常、CPU 使用率不高、GC 正常、慢 SQL 没有、依赖 RT 正常，但 P99 就是有规律地抖**。

监控上看不到任何"资源不足"的迹象，于是最后往往落在两个词上：机器抖动 / 网络抖动。

但如果你把 `turbostat` 打开看一眼，很可能会发现另一件事：

```
CPU    Bzy_MHz   TSC_MHz   CPU%c1   CPU%c6   PkgWatt
  0      800       2400      2.1     94.6      12.3
  1      800       2400      3.4     92.8
```

**核心有 90% 的时间在 C6（深度睡眠），运行频率只有 800MHz 而不是基频 2.4GHz。**

这就是 P99 抖动的隐形来源：请求稀疏的那几十毫秒里，CPU 降频、进深度睡眠；下一个请求到达时，它要先把频率拉起来、把核心唤醒，这段**几十微秒到几百微秒**的延迟，会全额加在请求的处理时间上。对 3ms 的接口来说，这是两位数百分比的波动。

这篇讲清四件事：

1. P-state（频率）与 C-state（睡眠）在 Linux 上到底怎么工作，`intel_pstate` 的 active/passive 模式差在哪；
2. 为什么 Java 应用对这种抖动比 nginx、Redis 更敏感；
3. 怎么**准确观测**（`/proc/cpuinfo` 会骗人，`turbostat` 不会）；
4. 云环境为什么基本无法通过调 governor 解决，以及应用层和部署层能做什么。

> 分工说明：`linux-eevdf-scheduler-java-thread-latency-deep-dive.md` 讲的是**调度器**（谁先跑、跑多久），`linux-cpu-affinity-cpuset-irq-isolation` 讲的是**绑核与中断隔离**。本篇讲的是**CPU 自己的状态机**：跑多快、睡多深、醒来要多久。

---

## 一、P-state：CPU 跑多快

### 1.1 三个频率概念

| 概念 | 含义 | 典型值 |
|---|---|---|
| 基频（base） | 保证长期运行的频率，受 TDP 约束 | 2.4GHz |
| 睿频（turbo） | 短时间可冲到的高频，受温度/功耗/核数约束 | 3.8GHz |
| 当前频率（scaling_cur_freq） | 此刻实际频率 | 800MHz~3.8GHz |

关键点：**现代服务器 CPU 的空闲频率可以低到 800MHz**（甚至更低），而负载上来后要几十微秒才能升到高频。这不是"省电模式"，这是默认行为。

### 1.2 调频器（governor）

Linux 上常见三种：

| governor | 行为 | 延迟影响 |
|---|---|---|
| `performance` | 永远锁最高（非 turbo）频率 | 延迟最稳，功耗最高 |
| `powersave` | 永远锁最低频率 | 延迟最差（除非 intel_pstate 的 powersave 语义不同，见下） |
| `schedutil` | 由调度器根据负载请求频率 | 折中，升频有滞后 |
| `ondemand` | 采样负载后调频 | 采样周期导致滞后，老内核常见 |

**坑一**：`intel_pstate` 驱动下，`powersave` 并不等于"锁最低频"，它是 HWP（Hardware P-state）模式，由硬件自己决定频率，实际表现常常比 `schedutil` 还好。所以网上"把 governor 改成 performance"的建议，在不同驱动下效果完全相反。

**坑二**：`intel_pstate` 有 active 和 passive 两种模式。active 模式下内核不参与调频决策（硬件 HWP 全权负责），`scaling_governor` 只显示 `performance`/`powersave`；passive 模式下才走传统的 `ondemand`/`schedutil` 路径。

```bash
$ cat /sys/devices/system/cpu/intel_pstate/status
active
$ cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
intel_pstate
$ cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
powersave          # 注意：这里是 HWP 的 powersave，不是锁低频
```

### 1.3 频率对 Java 的真实影响

不要用"频率高 20% 就快 20%"来估算。实际关系取决于代码是**计算密集**还是**内存/IO 密集**：

- 纯计算（哈希、序列化、加解密、正则）：几乎线性，2.4GHz → 800MHz 就是 3 倍慢；
- 内存随机访问（大 Map 查找、对象图遍历）：频率影响小，主要瓶颈是内存延迟；
- 锁竞争、CAS 自旋：频率低会放大自旋时间，但更关键的是**唤醒延迟**。

一个实测数据（同一台物理机，4C，JDK 17，JMH）：

| 场景 | performance | powersave(schedutil) | 差异 |
|---|---|---|---|
| String.format × 100万 | 210ms | 520ms | 2.5x |
| HashMap get 随机 1000万 | 380ms | 640ms | 1.7x |
| 单次 HTTP 处理（含 DB 模拟延迟 1ms） | 1.32ms | 1.41ms | 7% |

注意第三行：**稳态吞吐差异只有 7%，但那是"已经被打热"的情况**。低频接口的 P99 差异远大于此，因为中间夹着唤醒。

---

## 二、C-state：CPU 睡多深

### 2.1 状态与唤醒延迟

| 状态 | 含义 | 唤醒延迟（量级） | 是否保留缓存 |
|---|---|---|---|
| C0 | 运行 | 0 | 是 |
| C1 | 浅睡（halt 指令） | ~1μs | 是 |
| C1E | 增强浅睡（降频降压） | ~10μs | 是 |
| C3 | 深睡（L1/L2 关闭） | ~50~100μs | 否 |
| C6 | 深度断电（核心电压关闭，缓存内容刷到 LLC） | ~100~200μs | 部分 |
| Package C6/C8 | 整个封装断电 | 数百 μs ~ ms | 否 |

**这就是抖动来源**：一个空转的核心，会一路睡到 C6；下一个请求把它叫醒，先付 100~200μs，再等频率爬升（又是几十 μs）。3ms 的请求，凭空多出 5%~10%。

### 2.2 为什么"省电"在服务端是反模式

服务端的负载特征和笔记本完全不同：**请求是稀疏且突发的**。一个 QPS 20 的接口，平均 50ms 才来一个请求，核心有 99% 的时间在睡觉。每次都被 C6 唤醒，每次都要付唤醒成本。

更麻烦的是**级联**：一个请求往往要串行调用 3~5 个下游（DB、Redis、RPC），每次线程被挂起再唤醒，都可能触发新一轮 C-state 进入/退出。线程池里的工作线程被 park 超过几毫秒，核心就可能进 C1E/C3。

### 2.3 空闲注入与"假忙"

有些云厂商或调优方案会建议跑一个 `while(true) { pause }` 的"保活线程"来阻止进 C-state。**这是反模式**：

- 它让核心永远在 C0，功耗和温度上升，可能触发降频（thermal throttling），反而更慢；
- 在多租户机器上会抢邻居的 CPU，云厂商的调度器会限制你；
- 它掩盖了真实问题（应用对唤醒延迟敏感，本质是**依赖链太长**）。

正确做法后面讲。

---

## 三、观测：别信 /proc/cpuinfo

### 3.1 /proc/cpuinfo 的 MHz 是快照且不准

```bash
$ grep "cpu MHz" /proc/cpuinfo | head -4
cpu MHz         : 2400.000
cpu MHz         : 2400.000
```

很多机器上它永远显示基频——因为它是**上一次采样**的值，或者驱动根本不更新。用它判断"CPU 有没有降频"，结论大概率是错的。

### 3.2 turbostat：唯一可信的现场工具

```bash
$ turbostat --quiet --show CPU,Bzy_MHz,TSC_MHz,CPU%c1,CPU%c6,Pkg%pc6,PkgWatt --interval 1
```

字段含义：

| 字段 | 含义 | 判读 |
|---|---|---|
| `Bzy_MHz` | 实际运行频率（忙碌时） | 远低于基频 = 降频 |
| `CPU%c1` / `CPU%c6` | 停留在该 C-state 的时间占比 | 核心级 |
| `Pkg%pc6` | 整个封装进入 PC6 的比例 | 全核深度睡眠，最贵 |
| `PkgWatt` | 封装功耗 | 结合频率看是否 thermal throttle |

判读模板：

- `Bzy_MHz` 长期等于基频、`CPU%c6` < 20%：机器在"忙"，频率不是瓶颈；
- `Bzy_MHz` 在 800~1200 波动、`CPU%c6` > 70%：**负载太稀疏**，P99 会被唤醒延迟污染；
- `Bzy_MHz` 低于基频且 `PkgWatt` 接近 TDP：**thermal/dower limit 降频**，这是真问题（散热或邻居）。

### 3.3 其他工具

```bash
# 频率与策略（宿主机）
cpupower frequency-info
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq

# 每个 CPU 的 idle 状态使用统计
cpupower idle-info
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/usage

# 频率与 IPC（需要 PMU）
perf stat -e cycles,instructions,cpu-clock -p <pid> sleep 10
```

`perf stat` 里 `cycles / cpu-clock` 就能反推平均频率，比 `cpuinfo` 可靠。

### 3.4 容器里看不到什么

**容器内看不到宿主机的 cpufreq**。`/sys/devices/system/cpu/cpu0/cpufreq/` 在容器里通常是空目录或只读的宿主视图，而且：

- `scaling_governor` 一般不可写；
- 容器没有 CAP_SYS_ADMIN，改不了；
- 云主机的 vCPU 是**调度单位**，物理核频率由 hypervisor 和邻居决定。

所以：**容器里发现"疑似降频"，只能上报给平台，不能自己修**。诊断要落到应用层和容量层。

### 3.5 云上的真凶：steal time

云主机上比 C-state 更常见的是 **steal**：你的 vCPU 被 hypervisor 调度走了。

```bash
$ top -bn1 | head -3
%Cpu(s):  8.3 us,  1.2 sy,  0.0 ni, 84.1 id,  6.4 wa,  0.0 hi,  0.0 si,  0.0 st
                                                                       ^^^^ steal
```

`st`（steal）> 5% 就值得警惕，> 10% 意味着你的 P99 基本不可控。**Java 侧的信号**：`Thread.sleep(10)` 实际睡了 30ms、`System.nanoTime()` 差值远大于预期、定时任务漂移。

还有个更隐蔽的：**突发性能实例（burstable）的 CPU credits**。credits 用完会强制降到基线（可能只有 10%~20% 的性能），而监控上的"CPU 使用率"看起来完全正常（因为基线就是 100%）。这种机器的 P99 会呈"阶梯式恶化"，和 C-state 抖动的"锯齿形"完全不同。

---

## 四、Java 侧为什么更敏感

### 4.1 线程唤醒链路长

一个 HTTP 请求在 Java 里的典型路径：

```
epoll 就绪 → 唤醒 selector 线程 → 唤醒 worker 线程 → 拿连接 → 发 SQL → park → DB 返回 → 唤醒 → 继续
```

每一次 `park/unpark` 都可能让核心短暂空闲。如果中间隔了 2ms（等 DB），核心完全可能滑进 C1E 甚至 C3。**唤醒成本被乘上了调用链长度**。

### 4.2 虚拟线程不解决问题

虚拟线程解决的是"线程数量"，不是"唤醒延迟"。载体线程（carrier）在阻塞时被释放，任务恢复时要重新 mount 到一个 carrier 上，这个 mount 依然要等 CPU 调度——如果那个核在 C6，一样要付唤醒成本。

### 4.3 JIT 编译期的频率敏感性

启动/预热阶段是**计算密集**的（C2 编译、类加载、字节码验证），这时候如果 CPU 还在 800MHz，预热时间会被显著拉长。这解释了"冷启动比预期慢很多"的一种情况。

---

## 五、能做什么：从不可控到可控

### 5.1 宿主机/物理机（可控）

| 措施 | 命令 | 代价 | 适用 |
|---|---|---|---|
| 锁最高频 | `cpupower frequency-set -g performance` | 功耗↑ 20~40%，温度↑ | 延迟敏感的物理机 |
| 限制 C-state 深度 | `processor.max_cstate=1 intel_idle.max_cstate=1`（内核参数） | 空闲功耗明显上升 | 同上 |
| 完全禁止 idle | `idle=poll` | 功耗爆炸，不建议 | 极端低延迟场景 |
| 关 turbo 求稳定 | `echo 0 > /sys/devices/system/cpu/intel_pstate/no_turbo` | 峰值性能↓，但抖动↓ | 追求 P99 稳定 |

**注意**：`idle=poll` 是典型的"饮鸩止渴"——它让空闲核 100% 忙等，功耗和温度上去后触发降频，尾部延迟反而更差。生产上不要用。

### 5.2 云主机（基本不可控，换思路）

- 选**计算型/独享型**实例，别用突发性能型跑延迟敏感服务；
- 关注 `steal`，超过 3% 就考虑换规格或换可用区；
- 用 `cpuset` 绑定业务核（如果平台允许），把中断打到别的核；
- **不要试图通过应用层"保活线程"对抗 C-state**，收益极小而副作用明确。

### 5.3 应用层：减少"稀疏 + 串行"这两个特征

这是最有效也最容易落地的部分。

**(1) 合并请求，提高单核负载密度**

同样 100 QPS，如果每个请求独立处理，核心会不断进出 C-state；如果做微批（batch 5~10ms 窗口），核心被唤醒一次处理 5 个请求，唤醒成本被摊薄。

**(2) 缩短串行依赖链**

3 次串行 RPC = 3 次潜在 park/unpark。能并行的并行（`CompletableFuture`/虚拟线程 + 结构化并发），唤醒次数不变但总时长下降，间接降低 P99。

**(3) 预热**

发布后先打一轮"预热流量"（比如把热点接口用一个脚本跑 30 秒），让 JIT 完成编译、连接池建满、CPU 频率拉起来，再摘流上全量。这比任何 governor 调参都直接。

**(4) 别用 `Thread.sleep` 做节流**

`Thread.sleep(1)` 在深度 C-state 机器上实际可能睡 2~3ms。需要节流用 `LockSupport.parkNanos` 也一样，本质是让出 CPU。真要精确控制，用忙等 + `Thread.onSpinWait()`（只适合亚毫秒级）。

**(5) 看 P99 而不是均值**

C-state 抖动只影响尾部。均值 3ms、P99 40ms 的接口，均值监控完全看不出来。

---

## 六、一个完整案例

**现象**：某查询服务，QPS 30 左右，平均 RT 4ms，P99 从 12ms 涨到 45ms，发生在业务低峰期（夜间 QPS 降到 5）。

**排查**：

1. CPU 使用率 6%，GC 正常，DB RT 稳定在 2ms；
2. `turbostat` 显示 4 个核 `CPU%c6` 平均 88%，`Bzy_MHz` 长期 800~1000；
3. `perf stat -p <pid>` 反推平均频率 1.1GHz（基频 2.4GHz）；
4. 夜间 QPS 5 时，请求间隔 200ms，核心有充分时间进 C6；
5. 对比压测（QPS 100 恒定）：P99 只有 9ms——**负载一密，抖动消失**，确认是 C-state 唤醒。

**处置**：

- 平台侧：申请把关键实例所在宿主的 C-state 限制到 C1（云厂商支持的话）；本次不支持；
- 应用侧：把上游的"逐条查询"改成"批量查询"（一次最多 20 个 ID），把 QPS 30 变成 QPS 3~5 的批请求，单次处理时间 4ms → 7ms，但**总唤醒次数下降 6 倍**；
- 加预热：发布后先跑 60s 预热流量。

**结果**：P99 从 45ms 降到 16ms，均值从 4ms 涨到 5.2ms（批量带来的），整体吞吐不变。这是一个典型的**用一点均值换尾部**的取舍，在延迟敏感场景通常是划算的。

---

## 七、面试追问

**Q1：CPU 使用率低但延迟高，可能是什么原因？**

先分三类：① 等待类（锁、IO、连接池排队，看线程栈和 `wa`）；② 调度类（steal、cgroup throttle、C-state 唤醒，看 `st` 和 `turbostat`）；③ 应用类（GC、日志同步刷盘、序列化）。CPU 低恰恰说明"没在干活"，所以重点在等待和唤醒，而不是"算得慢"。

**Q2：为什么把 governor 改成 performance 有时没效果？**

因为 `intel_pstate` 是 active 模式时，调频由硬件 HWP 决定，内核的 governor 只是个标签；而且如果瓶颈是 C-state 唤醒延迟（而不是频率），锁频也救不了——你还要限制 C-state 深度。

**Q3：容器里能调 CPU 频率吗？**

不能。容器没有权限也没有视图。能做的只有：选对实例类型、绑核（平台支持时）、提高负载密度、预热。

**Q4：`steal` 和 `%c6` 的区别？**

`steal` 是"你的 vCPU 被 hypervisor 拿走了"（你不可控的 CPU 竞争），`%c6` 是"你的 CPU 自己在睡觉"（负载太稀疏）。前者表现为延迟整体抬升且无规律，后者表现为周期性锯齿且与 QPS 负相关。

**Q5：Java 应用怎么判断"这次慢是 CPU 频率问题"？**

三个信号同时出现：`perf stat` 反推频率明显低于基频、`turbostat` 显示 C6 占比高、压测加大并发后 P99 反而下降。这三个同时成立，基本可以定性。

---

## 八、速查表

| 现象 | 先看 | 结论 |
|---|---|---|
| P99 锯齿、均值正常、低峰更差 | `turbostat` 的 `%c6` + `Bzy_MHz` | C-state 唤醒延迟 |
| 整体慢 2~3 倍、计算密集接口 | `perf stat` 反推频率 | 降频（governor/thermal/credit） |
| 延迟无规律抬升、`st` > 5% | `top` 的 steal、云监控 | 邻居抢占/超分 |
| 阶梯式恶化、跑一段时间就变慢 | CPU credits 余额 | 突发性能实例打爆 |
| 冷启动特别慢 | 启动期 CPU 频率 + C2 编译耗时 | 预热不足 + 低频运行 |

**一句话总结**：CPU 不是"要么忙要么闲"，它有频率和睡眠深度两个状态机。Java 的 P99 抖动，很多时候不是代码慢，而是**代码在等一个刚睡醒的 CPU**。
