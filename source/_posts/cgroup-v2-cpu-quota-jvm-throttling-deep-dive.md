---
title: 【性能调优】cgroup v2 CPU 配额与 JVM 抖动深度解析：为什么 CPU 只用了 40% 却被限流
date: 2026-12-02 08:00:00
tags:
  - Java
  - JVM
  - cgroup
  - Kubernetes
  - 性能调优
categories:
  - Java 性能
author: 东哥
---

# 【性能调优】cgroup v2 CPU 配额与 JVM 抖动深度解析

## 面试官：CPU 使用率只有 40%，为什么接口 P99 会周期性飙到 300ms？

这是云原生时代最容易被误判的一类线上问题。

监控面板上容器 CPU 使用率长期在 30%~50%，看起来"资源很闲"，但业务侧 P99 每隔一会儿就出现一次尖刺，尖刺间隔还很规律。运维说"加机器"，开发说"代码没问题"，最后谁也没解释清楚。

真正的原因往往只有一行：

```bash
$ cat /sys/fs/cgroup/cpu.stat
nr_periods 148230
nr_throttled 21407
throttled_usec 1843200000
```

`nr_throttled / nr_periods ≈ 14%`，意味着有 14% 的调度周期里，这个 cgroup 里的**所有线程**都被内核强制冻结过。CPU 使用率低，是因为配额被提前打满后线程在"罚站"，而不是因为没活干。

这篇文章把 cgroup v2 的 CPU 控制、JVM 如何读配额、限流为什么会放大成 P99 尖刺、以及怎么治理讲透。

---

## 一、先把两个概念分开：权重和配额

很多人把 K8s 的 `requests` 和 `limits` 混着理解，其实它们落到 cgroup 上是两套完全不同的机制。

| K8s 字段 | cgroup v2 文件 | 语义 | 触发条件 |
|---|---|---|---|
| `requests.cpu` | `cpu.weight`（1~10000） | 相对权重，只在**争抢**时生效 | 节点 CPU 饱和 |
| `limits.cpu` | `cpu.max`（`$QUOTA $PERIOD`） | 硬上限，带宽控制 | 任何时刻超额 |
| `limits.cpu`（突发） | `cpu.max.burst`（5.14+） | 允许透支的额度 | 有 burst 余额 |

关键差异：

- **权重不会让你被限流**。节点空闲时，`requests=0.5` 的 Pod 也能用满 8 核。
- **配额会**。`limits=2` 意味着每 100ms 周期内最多消耗 200ms CPU 时间（即 2 个核跑满 100ms），超了就把整个 cgroup 的线程全部 `throttle`，等到下一个周期开始才解冻。

`cpu.max` 的默认周期是 100ms：

```bash
$ cat /sys/fs/cgroup/cpu.max
200000 100000      # quota=200ms, period=100ms → 相当于 2 核
```

### 1.1 限流的本质：一个周期内的"预算耗尽"

CFS 带宽控制把时间切成 100ms 的周期，每个周期给 cgroup 一笔预算。线程跑得越快，预算耗得越快。

一旦预算耗尽：

1. 该 cgroup 的**运行队列被整体出队**（`throttle_cfs_rq`）；
2. 组内所有线程进入不可运行状态，**包括正在做 GC 的线程**；
3. 直到下一个周期边界（最坏等 100ms）才被解冻（`unthrottle_cfs_rq`）。

所以限流造成的是"**全组冻结**"，不是"某个线程变慢"。这解释了两件事：

- 为什么一次 20ms 的 GC 会被放大成 120ms 的 STW 观感；
- 为什么尖刺总是 100ms 的整数倍附近。

> 记忆点：**CPU 配额是"整组冻结"的粗粒度惩罚，不是"按线程降速"的细粒度限速。**

---

## 二、JVM 怎么"看见"这个配额

JVM 启动时会问操作系统"我有几个 CPU"。在容器里这个答案来自 cgroup，而不是 `nproc`。

现代 JDK（`-XX:+UseContainerSupport` 自 JDK 10 起默认开启，8u191 起回移）会：

1. 读 `cpu.max` 得到 `quota/period`；
2. 向上取整到至少 1，得到 `active_processor_count`；
3. 用这个值推导出一整串**线程池默认值**。

这一步是问题的放大器。

| JVM 内部项 | 默认推导规则（近似） | limit=2 时的值 |
|---|---|---|
| `ParallelGCThreads` | 5/8 × CPU（≤8 核时） | 2 |
| `ConcGCThreads` | 约 1/4 × ParallelGCThreads | 1 |
| `ForkJoinPool.commonPool` 并行度 | CPU − 1 | 1 |
| C1/C2 编译线程 | 随 CPU 增长 | 2~3 |
| Netty EventLoop | 2 × CPU | 4 |

看起来都"按 2 核算了"，很合理。问题在于：**这些线程不是平摊时间的，它们会同时爆发。**

一次 Young GC 会瞬间唤醒 2 个 GC worker；一次批量任务会唤醒 commonPool；编译线程在流量突增时集中编译热点方法。它们共享同一笔 100ms 预算，于是：

```
t=0ms    预算 200ms 到账，GC 2 线程 + 业务线程一起跑
t=60ms   预算耗尽 → 整组冻结
t=100ms  下一个周期，继续
```

业务线程被"连坐"。监控上表现为 CPU 使用率不高（因为大量时间在冻结），但延迟分布出现明显长尾。

### 2.1 老 JDK 的额外陷阱

纯 cgroup v2 环境（比如 cgroup v2 only 的节点）上，**较老的 JDK 可能完全读不到 `cpu.max`**，fallback 到宿主机核数。于是一个 `limits=2` 的 Pod 里，JVM 认为自己有 64 核：

- `ParallelGCThreads = 40`
- commonPool 并行度 63
- Netty EventLoop 128

第一次 Full GC 就能把配额在一个周期内打穿好几次，`throttled_usec` 飙升，延迟直接失控。

**判断方法**：

```bash
$ jcmd 1 VM.info | grep -i "active_processor\|cpu"
# 或
$ java -XX:+PrintFlagsFinal -version | grep ActiveProcessorCount
```

结论很朴素：**cgroup v2 环境请用 JDK 17+**（更好是 21+），老版本要么升级，要么显式 `-XX:ActiveProcessorCount=N`。

---

## 三、为什么"CPU 用不满"却一直在限流

这是最反直觉的一点。原因有三个：

### 3.1 采样口径不同

监控里的"CPU 使用率"通常是 `rate(container_cpu_usage_seconds_total[1m])`，1 分钟平均值。而限流是 100ms 粒度的瞬时行为。

1 分钟内总共用了 0.4 核（40%），但可能集中在 20 个 100ms 周期里各用满 2 核，其余周期闲著。平均值看不出来，`nr_throttled` 看得出来。

### 3.2 突发型负载天然撞配额

GC、定时任务、缓存批量刷新、连接池重建、日志滚动，都是"脉冲"型。脉冲期间瞬时并发远超平均值。

### 3.3 线程数与配额不匹配

JVM 按 `ceil(quota/period)` 算 CPU，`limits=500m` 会被算成 **1 核**。也就是说 0.5 核的配额，JVM 按 1 核的规模去开线程。配额只有 50ms/100ms，一次 GC 就用光了。

**这类"半核"配置是限流重灾区。**

---

## 四、定位：三个必须看的指标

### 4.1 容器内直接看

```bash
#!/bin/sh
# cpu-throttle-check.sh —— 放进容器或 debug 容器执行
STAT=/sys/fs/cgroup/cpu.stat
awk '
  $1=="nr_periods"    {p=$2}
  $1=="nr_throttled"  {t=$2}
  $1=="throttled_usec"{u=$2}
  END {
    printf "periods=%d throttled=%d (%.2f%%) throttled_time=%.1fs\n", p, t, (p?t*100/p:0), u/1e6
  }' $STAT
```

判读标准（经验值）：

| 限流比例 | 结论 |
|---|---|
| < 1% | 基本无感，可忽略 |
| 1%~5% | 偶发尖刺，观察 |
| 5%~20% | 已经影响 P99，需要治理 |
| > 20% | 严重，延迟主要由限流决定 |

### 4.2 Prometheus 侧

```promql
# 每个 Pod 的限流周期占比
sum by (pod) (rate(container_cpu_cfs_throttled_periods_total[5m]))
/
sum by (pod) (rate(container_cpu_cfs_periods_total[5m]))
```

配合 `container_cpu_cfs_throttled_seconds_total` 看被冻结的总时长。

### 4.3 JVM 侧

```bash
# GC 日志里 pause 明显大于实际回收工作量
-Xlog:gc*:file=/var/log/gc.log:time,uptime,level,tags

# 看 GC 线程数是否符合预期
jcmd 1 VM.info | grep -i "ParallelGCThreads\|ConcGCThreads"
```

典型特征：**GC 日志显示 `Pause Young` 只有 15ms，但业务侧观测到的停顿是 110ms**。差额就是被 throttle 的时间。

---

## 五、治理：五条路径，按性价比排序

### 5.1 路径一：延迟敏感服务直接去掉 CPU limit

这是云原生社区近年最主流的建议（K8s SIG Node 也讨论过）。

理由：CPU 是可压缩资源，被限流只会变慢，不会像内存那样 OOMKill。去掉 limit、保留 request（用于调度和权重），让 Pod 在节点空闲时自由使用 CPU，反而更稳。

```yaml
resources:
  requests:
    cpu: "2"        # 保证调度与权重
    # 不写 limits.cpu
```

代价：节点超卖时互相影响（但 `cpu.weight` 会按 request 比例分配，不是完全无序）。适合**在线延迟敏感**服务；不适合批处理、离线计算这类需要硬隔离的场景。

### 5.2 路径二：limits 给足余量

如果必须保留 limit（多租户、成本核算），把 limit 设成 **峰值用量的 1.5~2 倍**，而不是"平均值 + 一点"。

经验公式：

```
limits.cpu ≈ max( P95 峰值核数 × 1.5 , requests.cpu )
```

同时把 `requests` 和 `limits` 设成相等（Guaranteed QoS），避免被邻居挤压。这种配置下"看起来浪费"，但省下的是故障排查成本。

### 5.3 路径三：让 JVM 的线程数低于配额

如果 limit 无法调整，就把 JVM 的并发规模压到配额以内：

```bash
# 显式告诉 JVM 实际可用 CPU（比配额略小，留出余量）
-XX:ActiveProcessorCount=2

# 或者只压 GC 线程
-XX:ParallelGCThreads=2 -XX:ConcGCThreads=1
```

注意 `ActiveProcessorCount` 是"全局口径"，会同时影响 GC、JIT、ForkJoinPool、Netty（如果它读的是 `Runtime.availableProcessors()`）。这通常是好事，但要确认业务线程池是显式配置的，否则会被一起改小。

### 5.4 路径四：换低停顿 GC

限流放大的是**停顿**。G1 的 Young GC 是并行的，线程越多越容易撞配额；ZGC（尤其分代 ZGC）单次停顿与堆大小、线程数关系更弱。

```bash
-XX:+UseZGC -XX:+ZGenerational
```

代价是吞吐略降、内存占用略升。对 P99 敏感、配额又紧的服务，这笔交易通常划算。

### 5.5 路径五：削峰与并发控制

限流的根源是"脉冲"。把脉冲摊平：

- 定时任务加随机抖动（jitter），避免整点齐发；
- 缓存批量刷新改成滑动窗口；
- 用信号量限制同时进行的重活（比如并行的向量检索、批量导出）；
- 启动阶段用 `startupProbe` + CPU burst，避免冷启动期间被限流拖死。

---

## 六、一段可落地的自检代码

下面这段代码在应用启动时自检"JVM 认知的 CPU 数"和"cgroup 实际配额"是否一致，不一致就打 WARN。放到 `ApplicationRunner` 里，能在发布阶段就发现问题。

```java
import java.io.IOException;
import java.nio.file.*;
import java.util.List;

public final class CgroupCpuProbe {

    private static final Path CPU_MAX = Path.of("/sys/fs/cgroup/cpu.max");
    private static final Path CPU_STAT = Path.of("/sys/fs/cgroup/cpu.stat");

    /** 返回 cgroup 配额折算的核数；读不到返回 -1（说明可能不是 v2 或未设限） */
    public static double quotaCores() {
        try {
            String line = Files.readString(CPU_MAX).trim();   // 例: "200000 100000" 或 "max 100000"
            String[] parts = line.split("\\s+");
            if (parts.length < 2 || "max".equals(parts[0])) {
                return -1;
            }
            long quota = Long.parseLong(parts[0]);
            long period = Long.parseLong(parts[1]);
            return period == 0 ? -1 : (double) quota / period;
        } catch (IOException | NumberFormatException e) {
            return -1;
        }
    }

    /** 读取限流计数，返回 [nr_periods, nr_throttled, throttled_usec] */
    public static long[] throttleCounters() {
        long[] r = new long[3];
        try {
            List<String> lines = Files.readAllLines(CPU_STAT);
            for (String l : lines) {
                String[] p = l.trim().split("\\s+");
                if (p.length < 2) continue;
                switch (p[0]) {
                    case "nr_periods"     -> r[0] = Long.parseLong(p[1]);
                    case "nr_throttled"   -> r[1] = Long.parseLong(p[1]);
                    case "throttled_usec" -> r[2] = Long.parseLong(p[1]);
                    default -> { }
                }
            }
        } catch (IOException | NumberFormatException ignored) { }
        return r;
    }

    public static void checkAndWarn() {
        int jvmCpus = Runtime.getRuntime().availableProcessors();
        double quota = quotaCores();
        if (quota < 0) {
            System.out.printf("[cgroup] no cpu.max limit, jvmCpus=%d%n", jvmCpus);
            return;
        }
        long[] c = throttleCounters();
        double pct = c[0] == 0 ? 0 : c[1] * 100.0 / c[0];
        System.out.printf("[cgroup] quota=%.2f cores, jvmCpus=%d, throttled=%.2f%% (throttled_usec=%d)%n",
                quota, jvmCpus, pct, c[2]);

        // JVM 认知明显高于配额 → 线程数会超配，建议显式 ActiveProcessorCount
        if (jvmCpus > Math.ceil(quota) + 1) {
            System.out.printf("[cgroup][WARN] JVM sees %d cpus but quota is %.2f cores. "
                    + "Consider -XX:ActiveProcessorCount=%d%n",
                    jvmCpus, quota, (int) Math.max(1, Math.ceil(quota)));
        }
    }
}
```

再配一个定时打点（Micrometer），把限流比例变成可告警指标：

```java
import io.micrometer.core.instrument.Gauge;
import io.micrometer.core.instrument.MeterRegistry;
import java.util.concurrent.atomic.AtomicReference;

public class CgroupCpuMetrics {

    private static final AtomicReference<double[]> SNAPSHOT = new AtomicReference<>(new double[]{0, 0});

    public static void register(MeterRegistry registry) {
        Gauge.builder("jvm.cgroup.cpu.throttled.ratio", SNAPSHOT,
                        s -> {
                            double[] v = s.get();
                            return v[0] == 0 ? 0 : v[1] / v[0];
                        })
                .description("fraction of CFS periods throttled")
                .register(registry);

        // 每 15s 采样一次，开销可忽略
        java.util.concurrent.Executors.newSingleThreadScheduledExecutor(r -> {
            Thread t = new Thread(r, "cgroup-cpu-probe");
            t.setDaemon(true);
            return t;
        }).scheduleAtFixedRate(() -> {
            long[] c = CgroupCpuProbe.throttleCounters();
            SNAPSHOT.set(new double[]{c[0], c[1]});
        }, 15, 15, java.util.concurrent.TimeUnit.SECONDS);
    }
}
```

告警规则建议：

```yaml
- alert: ContainerCpuThrottling
  expr: |
    sum by (pod) (rate(container_cpu_cfs_throttled_periods_total[5m]))
    / sum by (pod) (rate(container_cpu_cfs_periods_total[5m])) > 0.05
  for: 10m
  annotations:
    summary: "Pod {{ $labels.pod }} CPU 限流比例 > 5%，P99 已受影响"
```

---

## 七、六个真实踩坑

**坑 1：只加 request 不加 limit，以为万事大吉。**
`requests` 只影响调度和权重。节点超卖严重时，没有 limit 的 Pod 也会被 CFS 调度挤压（虽然不会被冻结）。要确认节点 allocatable 与实际负载匹配。

**坑 2：`limits=500m` 被当成"半核"。**
JVM 会算成 1 核，线程数按 1 核开。正确做法是显式 `-XX:ActiveProcessorCount=1`，并且把 GC 线程压到 1。

**坑 3：只看 `container_cpu_usage`，不看 throttled。**
使用率是均值，限流是瞬时。必须两个一起看，否则永远解释不了"资源很闲但很慢"。

**坑 4：Sidecar 共享配额。**
同一个 Pod 里 Istio sidecar、日志采集 agent 和业务容器共享 `cpu.max`。一次日志轮转的 fsync 就可能吃光预算，业务被连坐。要么给 sidecar 单独的资源，要么降低 sidecar CPU 占用。

**坑 5：`cpu.max.burst` 不是万能药。**
burst 只能透支有限额度（默认 0），而且需要 kernel 5.14+ 与 runc 支持。用它缓解 GC 脉冲治标不治本。

**坑 6：扩容触发太晚。**
HPA 基于 CPU 使用率扩容，但限流场景下 CPU 使用率可能都不高，HPA 永远不触发。要改用**限流比例**或**排队延迟**做自定义指标。

---

## 八、面试高频追问

**Q1：cgroup v1 和 v2 在 CPU 控制上的区别？**
v1 是 `cpu.cfs_quota_us` + `cpu.cfs_period_us` 两个文件，`cpu.shares` 表权重；v2 合并为 `cpu.max`（一个文件两个值）与 `cpu.weight`（1~10000），并新增 `cpu.max.burst`、`cpu.stat` 统一计数，且 v2 强制单层级（no internal process 规则），控制更一致。

**Q2：为什么 CPU 是"可压缩资源"，内存不是？**
CPU 超额只会让任务排队变慢，不会导致数据丢失；内存超额无法"排队"，只能 OOMKill 或触发回收。所以 CPU limit 可以放宽甚至去掉，内存 limit 必须谨慎。

**Q3：`nr_throttled` 高但 `throttled_usec` 很低，说明什么？**
说明每个周期只被冻结很短时间（比如刚超一点点就被解冻），通常影响不大；反之 `throttled_usec` 高说明冻结时间长，延迟会被显著放大。

**Q4：G1 的 GC 线程数怎么算？为什么限流时特别吃亏？**
≤8 核时 `ParallelGCThreads ≈ 5/8 × CPU`，>8 核时另有公式（约 `8 + (CPU-8)*5/8`）。GC 是并行任务，一次 Young GC 瞬间唤醒全部 worker，正好撞在配额上，导致整组冻结，STW 被放大。

**Q5：`-XX:ActiveProcessorCount` 和 `-XX:ParallelGCThreads` 该用哪个？**
前者是全局口径，一次性修正 GC/JIT/ForkJoin/Netty；后者只改 GC。容器里 JVM 读不到配额时用前者；只是 GC 线程过多时用后者。两者可以叠加。

**Q6：为什么建议 P99 敏感服务用 Guaranteed QoS？**
Burstable Pod 在节点压力下会被 cgroup 层级挤压（QoS 层级 cgroup 的权重不同），GC 停顿更容易被放大。Guaranteed（requests == limits）能拿到稳定的 CPU 带宽，代价是资源利用率下降。

---

## 总结

一句话概括这篇文章：

> **CPU 使用率是均值，CPU 配额是 100ms 粒度的硬预算；平均值骗人，`cpu.stat` 不骗人。**

落地检查清单：

1. 每个在线服务都接 `container_cpu_cfs_throttled_periods_total` 告警，阈值 5%；
2. 半核配置（`500m`、`1500m`）必须显式设 `ActiveProcessorCount`；
3. cgroup v2 环境统一 JDK 17+，并在启动日志打印配额与 JVM 认知；
4. 延迟敏感服务优先"去 limit 保 request"，或 limits 给到峰值 1.5 倍；
5. 出现"CPU 不高但 P99 尖刺"时，第一件事是看 `nr_throttled`，不是看代码。
