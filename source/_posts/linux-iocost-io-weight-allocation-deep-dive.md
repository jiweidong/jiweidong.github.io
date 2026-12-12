---
title: 【性能调优】cgroup v2 iocost 深度解析：从 io.max 硬限流到基于成本模型的比例分配
date: 2026-12-12 08:00:00
tags:
  - Linux
  - 性能调优
  - cgroup
  - IO
  - Java
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】cgroup v2 iocost 深度解析：从 io.max 硬限流到基于成本模型的比例分配

## 前言

一个很典型的线上场景：一台 8C16G 的机器上跑了四个 Java 服务，共用一块 NVMe。其中报表导出服务白天做批量导出，磁盘读带宽能冲到 1.8GB/s，另外三个在线服务的 P99 从 8ms 涨到 400ms。运维第一反应是限流：

```bash
# 给导出服务限死 200MB/s
echo "8:0 rbps=209715200 wbps=104857600" > /sys/fs/cgroup/report/io.max
```

限完 P99 确实回到了 20ms，但马上出现两个新问题：

1. 凌晨导出服务跑任务时，磁盘几乎全空，它还是只能跑 200MB/s，任务从 40 分钟变成 4 小时；
2. 某个在线服务偶尔做一次大文件落盘，被自己没设置的 `io.max` 之外的路径打爆，因为**它压根没被限**。

`io.max` 是**硬上限（hard ceiling）**：它保证「不超过」，但不保证「该用的时候能用」，也不保证「谁更重要」。要解决「按权重分配、空闲时可以让别人吃满」的需求，需要的是 cgroup v2 里的 **iocost（IO Cost Model）**，也就是 `io.cost.qos` + `io.cost.model` + 每 cgroup 的 `io.weight` 这套机制。

这篇文章把 iocost 的模型、配置、与 `io.max`/`io.weight`/`io.latency` 的边界、生产踩坑、以及 Java 侧怎么观测和配合，一次讲清楚。

---

## 一、三种 IO 控制手段，语义完全不同

很多人把 `io.max`、`io.weight`、`io.latency` 混着用，其实它们解决的是三个不同的问题。

| 机制 | 语义 | 是否工作保守（空闲可借用） | 适用场景 | 主要缺陷 |
|---|---|---|---|---|
| `io.max` | 硬上限：rbps/wbps/riops/wiops 不能超过 | ❌ 否 | 防单租户打爆磁盘、保护性隔离 | 空闲时浪费带宽；不管优先级 |
| `io.weight`（配合 iocost） | 比例分配：按权重分「有竞争时的份额」 | ✅ 是 | 多服务共享一块盘，按重要程度分 | 需要启用 iocost；单层 cgroup 无意义 |
| `io.latency` | 保障型：为某 cgroup 保证「延迟不超过 X」 | ✅ 是（通过压制他人） | 延迟敏感型在线服务 | 只保护被声明的 cgroup，模型粗糙 |
| `io.cost.*`（iocost 本身） | 成本模型 + 反馈闭环，把权重翻译成真实带宽份额 | ✅ 是 | 混合读写、SSD/NVMe 共享 | 参数需按设备实测标定 |

关键点：**`io.weight` 只有在 iocost 启用之后才会真正生效**。在只启用 `io.max` 的内核配置里，写 `io.weight` 不会报错，但什么也不会发生——这是最常见的「配了没效果」的原因。

另外一个容易混淆的点：`io.weight` 的权重是**相对值**（默认 100，范围 1~10000），它只决定「有竞争时怎么分」，不决定「能不能超」。所以：

- 想让导出服务「白天最多 200MB/s，晚上不限制」→ 应该用 `io.max` 的**动态调整**（cron 改值），或者用 iocost 把它的权重调低，而不是指望权重当上限；
- 想让「在线服务永远优先，导出服务捡空闲」→ 用 iocost 权重；
- 想让「订单服务的 IO 延迟不超过 5ms，其他随便」→ 用 `io.latency`。

---

## 二、iocost 的核心：把 IO 换算成「成本」

### 2.1 为什么需要成本模型

朴素的按 IOPS 分配是错的：一次 4KB 随机读和一次 1MB 顺序写在设备上的真实开销差几十倍。如果按「次数」分份额，做小随机 IO 的进程会被严重惩罚，做大顺序 IO 的进程反而占便宜。

iocost 的做法是给设备建一个**成本模型**：把每类 IO 折算成一个无量纲的 `cost`，然后按 cost 而不是按次数或字节来分配预算。

设备模型有六个维度：

| 维度 | 含义 | 典型标定方式 |
|---|---|---|
| `rbps` | 顺序读带宽上限 | `fio --rw=read --bs=1M` |
| `rseqiops` | 顺序读 IOPS 上限 | `fio --rw=read --bs=4k`（顺序） |
| `rrandiops` | 随机读 IOPS 上限 | `fio --rw=randread --bs=4k` |
| `wbps` | 顺序写带宽上限 | `fio --rw=write --bs=1M` |
| `wseqiops` | 顺序写 IOPS | `fio --rw=write --bs=4k` |
| `wrandiops` | 随机写 IOPS | `fio --rw=randwrite --bs=4k` |

成本折算的直觉是：

```
cost(一次 IO) ≈ max( size / bps , 1 / iops )
```

也就是「按带宽算要多久」和「按 IOPS 算要多久」取较大者，再归一化成整数成本。顺序大 IO 走带宽项，随机小 IO 走 IOPS 项，这样两类负载才可比。

配置分两个文件：

```bash
# 1) QoS：告诉内核这块设备实际能跑多快（能力上限）
echo "enable=1 ctrl=user rbps=3500000000 rseqiops=180000 rrandiops=90000 \
      wbps=2000000000 wseqiops=120000 wrandiops=70000" \
  > /sys/fs/cgroup/io.cost.qos

# 2) Model：告诉内核各类 IO 的相对成本系数
echo "enable=1 ctrl=user rbps=3500000000 rseqiops=180000 rrandiops=90000 \
      wbps=2000000000 wseqiops=120000 wrandiops=70000" \
  > /sys/fs/cgroup/io.cost.model
```

`ctrl` 有两个取值：

- `ctrl=user`：完全用你写的数值，适合云盘/RAID/虚拟化层（内核探不到真实能力）；
- `ctrl=auto`：让内核根据实际完成的 IO 自适应（部分 NVMe 支持），适合物理盘快速起步。

> 字段名在不同内核版本略有差异（`Documentation/admin-guide/cgroup-v2.rst` 为准），但六个维度的语义是稳定的。生产上建议先用 fio 实测再填，不要抄网上数字——同一块盘在不同队列深度下带宽能差一倍。

### 2.2 vrate：让权重变成真实的带宽份额

有了成本模型，下一个问题是：模型是「静态」的，但设备实际可用速率是「动态」的（缓存命中、GC、其他租户、云盘 burst）。如果死按模型分配，会出现「明明盘很闲，大家却都只跑一半」的情况。

iocost 用一个叫 **vrate（virtual rate）** 的反馈变量解决这个问题：

- 设备**有空闲**（没有 cgroup 在等）→ 提高 vrate，允许大家超额使用；
- 有 cgroup **在等且延迟高于目标** → 降低 vrate，收紧总预算；
- vrate 的调整基于延迟误差的反馈，不是一次性算出来的。

这就是「工作保守（work-conserving）」的来源：**权重只在竞争时起作用，空闲时谁都能吃满**。这也是它和 `io.max` 最本质的区别。

### 2.3 权重怎么落到每个 cgroup

```bash
# 在线服务：高权重
echo 800 > /sys/fs/cgroup/online/io.weight
# 导出服务：低权重
echo 100 > /sys/fs/cgroup/report/io.weight
# 后台归档：最低
echo 10  > /sys/fs/cgroup/archive/io.weight
```

分配是**层级**的：先在父 cgroup 内部按兄弟权重分，再在子 cgroup 内部继续分。这意味着你可以在「业务线」这一层先分 70/30，再在业务线内部给具体服务分权重，不用在叶子节点做全局归一化。

监控状态在 debugfs：

```bash
cat /sys/kernel/debug/iocost/8:0
# 能看到 vrate、各 cgroup 的 inuse/wait、以及当前的 cost 参数
```

`inuse` 是「正在使用」的份额，`wait` 是「在排队」的份额。**如果某个 cgroup 的 `wait` 长期很高而 `inuse` 很低，说明它被权重压住了**——这正是你想要的隔离效果；反过来如果高权重 cgroup 也有大量 `wait`，说明总容量不够，该加盘了。

---

## 三、配置落地：systemd、K8s 与容器

### 3.1 systemd 服务

```ini
[Service]
IOWeight=800
# 硬上限仍然可以叠加，用于防极端突发
IOReadBandwidthMax=/dev/nvme0n1 500M
IOWriteBandwidthMax=/dev/nvme0n1 300M
```

`IOWeight=` 写的就是 `io.weight`。注意 systemd 的 `IOWeight` 是 1~10000，默认 100，和 cgroup 一致。

### 3.2 Kubernetes 里的现实

K8s **没有**原生的 IO 权重字段（`resources.limits` 只有 ephemeral-storage 的容量与 inode 限制）。想在 Pod 上用 iocost，有三条路：

1. **RuntimeClass + 自定义 runc 配置**：在 `config.json` 的 `linux.resources.unified` 里写 `io.weight`；
2. **initContainer 直接写 cgroup**：需要 `privileged` 或挂载 `/sys/fs/cgroup`，安全性差，一般不推荐；
3. **节点级按 cgroup 路径统一配**：用 DaemonSet 把「按 namespace 前缀命名的 cgroup」批量设权重（要求 cgroupfs 路径可预测）。

最常见的现实做法是：**K8s 里只做容量隔离（不同服务不同盘/不同节点），iocost 留给物理机或 VM 上的多服务共存场景**。如果你的服务已经在 K8s 里跑，先确认瓶颈真的是磁盘带宽竞争，再考虑 iocost，否则收益远不如换一块盘。

### 3.3 容器内的观测陷阱

容器里读 `/sys/fs/cgroup/io.stat` 看到的是**整个 cgroup 子树**的累计值，而且 `io.stat` 的字段是：

```
8:0 rbytes=... wbytes=... rios=... wios=... dbytes=... dios=...
```

- `dbytes/dios` 是**丢弃**的字节/次数（discard），不是「脏页」；
- 这些是**累计计数器**，必须做差分才有意义；
- `io.stat` 里不含等待时间，等待要看 `io.pressure` 或 iocost 的 debugfs。

---

## 四、Java 侧怎么配合 iocost

### 4.1 应用层限流治不了 page cache

这是最重要的一条认知：**Java 应用层的限流（Guava RateLimiter、Semaphore、Sentinel）管不住文件写入的真实磁盘压力**。

原因很简单：`FileChannel.write()` 只是把数据写进 page cache 就返回了，真正的磁盘写在脏页回写时发生，由内核 flusher（`kworker`）异步执行。你的应用层限流器看到的是「write 调用次数」，内核看到的是「回写字节数」，两者可以差一个数量级。

所以：

- 想控制**磁盘带宽** → 用 cgroup（iocost / io.max），不要用应用层限流；
- 想控制**磁盘写入速率以保护 page cache** → 用应用层「有界队列 + 批量写入 + `force()` 节流」，同时配 `vm.dirty_ratio`；
- 两者叠加才是完整方案。

### 4.2 采集 io.stat 做成本归因

```java
public record IoStat(long rbytes, long wbytes, long rios, long wios) {}

public final class CgroupIoCollector {
    private final Path ioStat;
    private IoStat last = new IoStat(0, 0, 0, 0);

    public CgroupIoCollector(String cgroupPath) {
        this.ioStat = Path.of("/sys/fs/cgroup", cgroupPath, "io.stat");
    }

    /** 返回自上次调用以来的增量；设备行格式：8:0 rbytes=.. wbytes=.. rios=.. wios=.. dbytes=.. dios=.. */
    public synchronized IoStat delta() {
        long rb = 0, wb = 0, ri = 0, wi = 0;
        try {
            for (String line : Files.readAllLines(ioStat)) {
                for (String kv : line.split("\\s+")) {
                    int eq = kv.indexOf('=');
                    if (eq < 0) continue;
                    String k = kv.substring(0, eq);
                    long v = Long.parseLong(kv.substring(eq + 1));
                    switch (k) {
                        case "rbytes" -> rb += v;
                        case "wbytes" -> wb += v;
                        case "rios"   -> ri += v;
                        case "wios"   -> wi += v;
                        default -> { /* dbytes/dios 丢弃，忽略 */ }
                    }
                }
            }
        } catch (IOException e) {
            return new IoStat(0, 0, 0, 0);
        }
        IoStat now = new IoStat(rb, wb, ri, wi);
        IoStat d = new IoStat(now.rbytes() - last.rbytes(), now.wbytes() - last.wbytes(),
                              now.rios() - last.rios(), now.wios() - last.wios());
        last = now;
        return d;
    }
}
```

配合 Micrometer 每 15 秒打点，就能得到「每个服务的实际读/写带宽」和「平均 IO 大小」：

```java
Gauge.builder("app.io.read.bytes.per.sec", collector,
        c -> c.delta().rbytes() / 15.0).register(meterRegistry);
```

**平均 IO 大小**是个被低估的指标：`wbytes / wios` 如果从 64KB 掉到 4KB，说明写入模式退化成了小随机写（比如日志被逐行 flush、或者 buffer 变小了），这时候提升权重也没用，得改写入模式。

### 4.3 按 IO 类型拆分线程池

```java
// 在线请求：小 IO、低延迟、高权重
@Bean("onlineIoExecutor")
ExecutorService onlineIo() {
    return Executors.newFixedThreadPool(16, Thread.ofPlatform()
        .name("online-io-", 0).factory());
}

// 批量导出：大 IO、可延迟、低权重（由 cgroup 保证不抢）
@Bean("batchIoExecutor")
ExecutorService batchIo() {
    return Executors.newFixedThreadPool(4, Thread.ofPlatform()
        .name("batch-io-", 0).factory());
}
```

线程池分开的意义不是「线程数」，而是**让两类负载落到不同 cgroup**（通过不同的 systemd 服务或不同的 Pod）。如果两类负载在同一个 cgroup 里，iocost 也分不开——它只认 cgroup，不认线程名。

---

## 五、五个生产坑

**坑 1：`io.weight` 写了没效果。**
没启用 iocost。检查 `/sys/fs/cgroup/io.cost.qos` 的 `enable` 是否为 1；另外只有一层 cgroup（所有进程都在 root）时，权重无处可比，自然无效。

**坑 2：把 `io.weight` 当上限用。**
权重 100 对 800，空闲时低权重照样能跑满盘。要上限必须叠加 `io.max`。

**坑 3：buffered write 的成本归属有延迟。**
`write()` 立刻返回，成本在回写时才计入。所以一个突然的 2GB 脏页突发，会在 iocost 反应过来之前就已经写进 page cache 了。对策是同时限制 `memory.max` 和 `vm.dirty_bytes`，让突发在内存层就被挡住；纯靠 iocost 挡不住短时突发。

**坑 4：云盘 burst 让 QoS 参数失真。**
EBS gp3、云盘 ESSD 都有 burst 额度。你按稳态 200MB/s 填 `rbps`，burst 期间设备能跑 1GB/s，iocost 会误判「设备很闲」而放大 vrate，突发结束后又急刹车。对策：按**稳态值**填，并把 `ctrl` 设为 `user`，不要让内核 auto 探测。

**坑 5：分区/overlayfs 不支持。**
iocost 要作用于**块设备**，`/dev/nvme0n1p1` 这种分区通常不生效，必须用整盘（`8:0`）。容器 overlayfs 的写入最终落到下层块设备，归属看的是承载文件系统的那块盘，不要盯错设备号。

---

## 六、面试追问

**Q1：`io.max` 和 `io.weight` 能同时用吗？**
能。`io.max` 是硬上限，先于权重生效；iocost 在剩余容量里按权重分。常见组合是「权重定优先级 + `io.max` 防极端突发」。

**Q2：iocost 为什么要成本模型，不能直接按 IOPS 分？**
因为 IO 的代价不只取决于次数。4KB 随机读和 1MB 顺序写的单次开销差几十倍，按次数分会系统性惩罚小 IO 负载。成本模型把字节和次数折算到同一量纲。

**Q3：vrate 是什么？**
控制器对设备实际可用速率的动态估计。有人等待且延迟超标就降，设备空闲就升，从而在不浪费空闲带宽的前提下实现比例分配。

**Q4：为什么应用层限流挡不住磁盘压力？**
写文件是写 page cache，系统调用立即返回，真实 IO 由内核异步回写，应用层看到的速率和磁盘实际速率不同步。

**Q5：K8s 里怎么给 Pod 设 IO 权重？**
没有原生字段。要么 runtime 层写 `linux.resources.unified`，要么接受「只做容量隔离」。这也是很多团队最终选择「不同服务不同盘」的原因。

**Q6：iocost 和 `io.latency` 怎么选？**
要「按重要性分份额、空闲可借用」→ iocost；要「某个服务延迟绝对不超过 X，其他服务让路」→ `io.latency`。两者也会叠加使用，但语义要清楚，否则排障时很难判断是谁在压谁。

---

## 七、总结

一句话记住三者的分工：

- **`io.max` 管上限**（不能超过多少）；
- **`io.weight`（iocost）管比例**（竞争时谁多谁少，空闲时都能吃满）；
- **`io.latency` 管保障**（关键服务延迟不能破线）。

iocost 的价值在于它把「权重」这个抽象配置，通过成本模型和 vrate 反馈，落到了真实的磁盘带宽份额上，而且不浪费空闲容量。但它也有明确边界：管不住 page cache 突发、管不住云盘 burst 失真、管不住没被 cgroup 归类的进程。

对 Java 工程师来说，需要建立的直觉是：**应用层的限流器和内核的 IO 调度器工作在两个世界**。想让多个服务公平共享一块盘，靠改线程池参数是没用的，得下沉到 cgroup。
