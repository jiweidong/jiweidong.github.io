---
title: 【性能调优】sched_ext 深度解析：用 BPF 重写 Linux 调度器，Java 应用的延迟能改善多少
date: 2026-12-22 08:00:00
tags:
  - Linux
  - sched_ext
  - BPF
  - 调度器
  - 性能优化
  - Java
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】sched_ext 深度解析：用 BPF 重写 Linux 调度器，Java 应用的延迟能改善多少

## 面试官：Linux 已经有 EEVDF 了，为什么还要一个「可插拔调度器」？

因为**没有一个调度器能同时讨好所有负载**。

EEVDF（6.6 起替代 CFS）解决的是「公平」与「延迟敏感任务的 lag 控制」，它仍然是一个**通用**调度器：它不知道哪个任务是 Java 的 GC 线程，不知道哪个是 Netty 的 IO 线程，更不知道哪个 pod 是延迟敏感的在线服务。内核开发者改一次调度策略，要跑几个季度的基准，还要担心回归。于是从 6.12 开始，主线合入了 **sched_ext**：一个用 BPF 写的「调度器类」，允许把调度策略从内核里搬出来，在运行时加载、卸载、替换。

一句话概括：**sched_ext 把「怎么选线程去跑」这件事，变成了一个可以热插拔的 BPF 程序**。对 Java 工程师来说，这意味着你终于可以按 `comm`（线程名）、cgroup、CPU 集合去区别对待 GC 线程、JIT 编译线程、业务线程和虚拟线程的 carrier。

---

## 一、sched_ext 的架构：一个插在 RT 与 fair 之间的调度类

Linux 的调度类是有优先级的：`stop > dl > rt > fair (CFS/EEVDF) > idle`。sched_ext 新增了 `ext_sched_class`，位置在 **RT 之下、fair 之上**。当没有加载 BPF 调度器时，它什么都不做，系统行为与原生完全一致；一旦加载成功，**原本走 fair 类的普通任务**就会被交给 BPF 程序管理，而 RT/DL 任务仍由内核原样处理。

这意味着两件事：

1. **它不是玩具**：普通进程、线程、虚拟线程的 carrier，全都是 fair 类任务，都会被接管。
2. **它管不了硬实时**：`SCHED_FIFO/SCHED_RR` 线程依然优先于它，所以别指望用它给 RT 线程排序。

核心数据结构是 **DSQ（Dispatch Queue，分发队列）**：

| 概念 | 说明 |
|---|---|
| per-CPU DSQ | 每个 CPU 一个本地队列，`SCX_DSQ_LOCAL`，必须由本 CPU 自己消费 |
| 全局 DSQ | `SCX_DSQ_GLOBAL`，所有 CPU 都能从里面取任务 |
| 自定义 DSQ | `scx_bpf_create_dsq(id, node)` 创建，配合 `scx_bpf_dispatch()` 投递 |
| dispatch | 把任务放进某个 DSQ；进本地 DSQ 才会被调度 |
| kick | `scx_bpf_kick_cpu(cpu, SCX_KICK_PREEMPT)` 让目标 CPU 重新决策 |

一个任务被唤醒后的典型路径是：

```
try_to_wake_up()
  └─ ext_sched_class.select_cpu()      // BPF: 选一个 CPU，或直接投到某 DSQ
  └─ ext_sched_class.enqueue()         // BPF: 任务入队（或放进自定义 DSQ）
        │
        ├─ 放 per-CPU DSQ / global DSQ / custom DSQ
        └─ 需要时 scx_bpf_kick_cpu()
              └─ 目标 CPU 的调度点
                    └─ ext_sched_class.dispatch()  // BPF: 从 DSQ 取任务
                          └─ 运行
```

BPF 侧通过 `struct sched_ext_ops` 注册回调，常用的有 `select_cpu`、`enqueue`、`dispatch`、`running`、`stopping`、`runnable`、`tick`、`init`、`exit`、`cpu_online`、`cpu_offline`。这套接口是 `BPF_PROG_TYPE_STRUCT_OPS`，不是普通的 kprobe/tracepoint，性能路径上不该出现的开销要自己控制。

---

## 二、安全网：为什么它敢进主线

可插拔调度器最可怕的事是「BPF 程序写错把机器卡死」。sched_ext 交出的答案是**多重逃生机制**：

- **watchdog**：内核定期检查调度器是否在推进；超时未推进则判定失败。
- **`scx_bpf_error()` / `scx_bpf_exit()`**：调度器主动声明失败或退出。
- **失败兜底**：调度器失败或被卸载后，任务被归还给 fair 类，系统回到 CFS/EEVDF 行为。
- **`SCX_OPS_*` 标志位**：如 `SCX_OPS_ENQ_LAST`、`SCX_OPS_KEEP_BUILDING_SCHED_CTX` 等，用来约束/提示行为，具体语义随版本演进，写调度器前务必读对应内核版本的 `include/linux/sched/ext.h`。

即便如此，**「能回退」不等于「可以随便上生产」**：调度器一旦在高峰期出现大量 `scx_bpf_error`，回退瞬间的抖动、任务迁移和指标断档，都是事故。正确做法是先在灰度节点跑，观察 watchdog 计数与调度延迟分位。

---

## 三、常用的现成 BPF 调度器

仓库 `sched-ext/scx` 提供了一批可直接运行的实现，选型时可以先把它们当成「模板」：

| 调度器 | 思路 | 适合场景 | 注意 |
|---|---|---|---|
| `scx_simple` | 单全局 DSQ 的极简实现 | 学习、验证环境 | 基本等同 FIFO，不看权重 |
| `scx_qmap` | 按 BPF map 里的优先级分 5 档 | 教学演示优先级 | 不适合真实业务 |
| `scx_flatcg` | 按 cgroup 层级公平 | 多租户、容器化 | 关注 cgroup 层级开销 |
| `scx_rusty` | 按 NUMA/缓存域划分 DSQ，贪心负载均衡 | 多核服务器通用加速 | Rust 实现，可调参数多 |
| `scx_lavd` | 以「延迟关键度」为核心，偏好快任务 | 游戏、交互式、低尾延迟 | 吞吐不是第一目标 |
| `scx_layered` | 显式分层，按 comm/cgroup/uid 匹配 | 混合负载、在线+离线隔离 | 配置复杂，需实测 |
| `scx_bpfland` | 基于优先级的轻量调度 | 桌面/延迟敏感 | 同样需要版本对齐 |

**选型建议**：不要一上来就追求「最优化」，先回答三个问题——你的瓶颈是 run queue 延迟、CPU 争抢、还是跨 NUMA 访存？是租户隔离还是单个服务的 GC 抖动？你能接受内核升级、BPF 权限和回滚演练的成本吗？回答不了，就先别上。

---

## 四、怎么跑起来：从内核配置到观测

前置条件：

```
CONFIG_SCHED_CLASS_EXT=y
CONFIG_BPF_SYSCALL=y
CONFIG_DEBUG_INFO_BTF=y     # 加载 struct_ops 需要 BTF
# Linux >= 6.12
```

确认系统暴露了接口：

```bash
ls /sys/kernel/sched_ext/
# enable  state  （不同版本文件略有差异）

cat /sys/kernel/sched_ext/state
# disabled / enabled
```

加载一个 BPF 调度器（以仓库编译出的二进制为例）：

```bash
# 加载后会接管 fair 类任务
sudo ./scx_rusty

# 另一个终端检查 struct_ops 是否挂上
sudo bpftool struct_ops list | grep sched_ext
```

回滚：结束加载进程，或按接口关闭。

```bash
echo 0 | sudo tee /sys/kernel/sched_ext/enable
cat /sys/kernel/sched_ext/state
```

**观测三件套**：

```bash
# 1) run queue 等待时间（最有代表性的「调度延迟」）
sudo bpftrace -e 'tracepoint:sched:sched_wakeup { @[comm] = hist(nsecs - @start[tid]); }'

# 2) 调度器是否还活着、有没有触发 watchdog（看 dmesg 与 struct_ops）
sudo dmesg -T | grep -i sched_ext | tail
sudo bpftool struct_ops list | grep sched_ext

# 3) 线程实际拿到的 CPU 时间与迁移次数
cat /proc/<pid>/sched
```

注意：`/proc/<pid>/sched` 里的 `nr_switches`、`se.sum_exec_runtime`、`nr_migrations` 要和业务 P99 一起看。**调度延迟降了，但吞吐掉了 30%，这不是优化，是换了个瓶颈。**

---

## 五、Java 应用怎么「吃到」sched_ext 的红利

### 5.1 先给线程起对名字

Linux 的 `comm` 只有 **15 个字符**（`TASK_COMM_LEN=16`，含结尾 NUL）。BPF 调度器按名字匹配时，看到的也是这个截断后的名字。所以 Java 侧第一件事是把名字起得短且可区分：

```java
// JVM 内部线程名示例
// "GC Thread#0"、"G1 Conc#0"、"C1 CompilerThre"、"VM Thread"
// 业务线程建议：前缀 + 短编号
Thread.ofPlatform().name("gc-mon-1").start(...);   // 8+ 字符，安全
```

虚拟线程的 carrier 线程默认叫 `ForkJoinPool-1-worker-N`，长度刚好卡在边界，按 `comm` 精确匹配经常翻车——**按前缀匹配，不要按完整名字匹配**。

### 5.2 在 Java 里观测「当前是谁在调度我」

```java
import java.nio.file.*;
import java.util.concurrent.atomic.AtomicBoolean;

public final class SchedExtProbe {
    private static final Path SYS = Path.of("/sys/kernel/sched_ext");
    private static final AtomicBoolean ENABLED = new AtomicBoolean(false);

    public static boolean refresh() {
        try {
            String state = Files.readString(SYS.resolve("state")).trim();
            boolean on = "enabled".equalsIgnoreCase(state);
            ENABLED.set(on);
            return on;
        } catch (Exception e) {
            // 6.12 之前的内核、或容器内看不到 sysfs：视为不可用
            ENABLED.set(false);
            return false;
        }
    }

    /** 读 /proc/self/sched 判断本进程是否被迁移/抢占得厉害 */
    public static long migrations() throws Exception {
        for (String line : Files.readAllLines(Path.of("/proc/self/sched"))) {
            if (line.startsWith("nr_migrations")) {
                return Long.parseLong(line.substring(line.indexOf(':') + 1).trim());
            }
        }
        return -1;
    }
}
```

把它注册成 Micrometer gauge，和 P99、run queue 延迟放同一张看板：

```java
Gauge.builder("jvm.sched_ext.enabled", SchedExtProbe::refresh)
     .register(meterRegistry);
```

### 5.3 哪些线程值得被区别对待

- **GC 线程**（`GC Thread#`、`G1 Conc#`、`G1 Refine#`、`VM Thread`）：STW 的 VM Thread 优先级高一点，能缩短尾延迟；但给 GC 过量 CPU 会挤压业务线程，必须配合 GC 日志看。
- **JIT 编译线程**（`C1 CompilerThre`、`C2 CompilerThre`）：启动期给它优先级能缩短预热，稳态下反而是噪声。
- **Netty event loop / Tomcat worker**：真正决定 P99 的是它们，值得单独一层。
- **虚拟线程 carrier**：别把整个 ForkJoinPool 抬到最高，会饿死平台线程；用分层 + CPU 配额更稳。

### 5.4 `scx_layered` 的思路

`scx_layered` 允许你定义若干层，每层匹配一类任务并分配 CPU 数量/利用率范围。配置字段随版本变化较大，这里只给结构示意，**上线前请以所用版本的 README 为准**：

```yaml
# 示意：把 GC/JIT 与业务线程分层，避免离线任务挤占
slice_us: 20000
layers:
  - name: gc
    cpus: 1
    matches: [ "CommPrefix:GC", "CommPrefix:G1 " ]
  - name: app
    cpus: 6
    matches: [ "CommPrefix:http-nio", "CommPrefix:ForkJoinPool" ]
  - name: batch
    cpus: 1
    matches: [ "CommPrefix:batch-" ]
```

关键不是配置本身，而是**你必须先有一份「线程 → 业务重要性」的清单**。这份清单在 Java 侧其实就在你的线程工厂和 `ThreadFactory` 命名规范里：如果线上线程还叫 `pool-1-thread-3`，任何调度器都救不了你。

---

## 六、踩坑清单

1. **它是节点级全局的**。在 K8s 节点上加载一个调度器，会影响该节点所有 pod。多租户节点必须用 `scx_layered` 做隔离，或者干脆用独立节点池。不要在共享节点上做「只优化我这个服务」的梦。
2. **容器内看不到 `/sys/kernel/sched_ext`**，也不该由业务容器去加载调度器。加载应在宿主机/节点初始化阶段完成，且需要 `CAP_BPF`/`CAP_SYS_ADMIN` 级别的权限。
3. **内核版本与 scx 版本要匹配**。`sched_ext_ops` 的字段在 6.12 → 6.13 → 6.14 之间有增补，用旧二进制配新内核可能直接加载失败。
4. **虚拟线程不是银弹**。sched_ext 让 carrier 更「听话」，但 carrier 数量默认等于 CPU 核数，阻塞型 IO 依然要换虚拟线程，不能指望调度器把阻塞变成非阻塞。
5. **不要用 `Thread.setPriority`**。Linux 上 Java 线程优先级基本是装饰品；要影响调度得靠 cgroup 权重、`nice`、RT 策略或 sched_ext 分层。
6. **回滚要有演练**。提前写好「关闭 sched_ext → 观察 10 分钟 → 对比 P99/CPU」的 runbook，别等出事才查 `enable` 文件在哪。
7. **指标先于优化**。上线前至少记录：run queue 延迟 P50/P99、CPU 使用率、上下文切换、`nr_migrations`、GC 停顿、业务 P99。没有基线，所有「优化」都是玄学。

---

## 七、面试追问

**问：sched_ext 和 eBPF 观测是什么关系？**
答：观测是只读的 tracepoint/kprobe；sched_ext 是 `BPF_PROG_TYPE_STRUCT_OPS`，直接实现调度决策。一个看，一个管，完全不同的风险等级。观测程序挂了顶多丢数据，调度器挂了要靠 watchdog 兜底。

**问：为什么 sched_ext 不能调度 RT 线程？**
答：它插在 RT 与 fair 之间，只接管原本属于 fair 类的任务。RT/DL 有自己的调度类和优先级语义，让 BPF 接管会破坏实时性保证。

**问：Java 应用上 sched_ext，最先该改什么？**
答：线程命名和分层清单。没有稳定的 `comm` 命名，BPF 程序无法区分 GC、JIT、业务线程；其次是把「延迟敏感」与「吞吐优先」的负载分到不同层，最后才是调参数。

**问：怎么判断收益是真的？**
答：固定负载（相同 QPS、相同数据量、相同 JVM 参数）做 A/B，看业务 P99 与 run queue 延迟的配对差值，用 bootstrap 置信区间判断；同时看吞吐有没有掉。只报「P99 降了 20%」而不报吞吐和 CPU，是不合格的结论。

---

## 八、总结

sched_ext 的意义不是「又一个更快的调度器」，而是把调度策略变成了**可实验、可回滚、可按业务定制**的工程对象。对 Java 团队，它最有价值的地方在于：终于能把「GC 线程别和业务线程抢 CPU」「在线服务别被离线批处理拖尾」这类经验，写成代码而不是写成会议纪要。

但请记住顺序：**先把线程命名、指标基线、cgroup 分层做好，再考虑 sched_ext**。否则你只是给一个没有观测的系统，换了一套更复杂的调度规则。
