---
title: 【JVM 前沿】ZGC 弹性堆与内存归还深度解析：SoftMaxHeapSize、ZUncommit 与容器 RSS 台阶
date: 2026-12-13 08:00:00
tags:
  - JVM
  - ZGC
  - 性能调优
  - 容器
  - Java
categories:
  - JVM
author: 东哥
---

# 【JVM 前沿】ZGC 弹性堆与内存归还深度解析

## 前言

一个很典型的生产现场：

- 容器 limit 8GB，JVM 参数 `-Xms4g -Xmx4g`；
- 服务白天高峰期堆用到 3.8GB，夜间流量跌到 5%，堆实际只用了 600MB；
- 但容器 RSS 一直挂在 5GB 以上，节点内存水位不降；
- 某天做了个批量任务，同一个节点上的其他 Pod 被驱逐，运维找上门：「你们 Java 服务内存怎么只涨不降？」

很多人第一反应是「JVM 就是这样，堆内存不会还给操作系统」。这句话在 JDK 8 时代基本成立，但在 ZGC + 容器时代已经不完全对了：**ZGC 支持 uncommit，能把未使用的堆内存还给操作系统**。问题是它默认的行为、触发条件、以及 RSS 观测口径，坑非常多。

这篇文章讲清楚四件事：

1. ZGC 的「预留 / 提交 / 驻留」三层内存到底怎么算；
2. `-XX:SoftMaxHeapSize` 是什么，为什么它不是硬上限；
3. `ZUncommit` 什么时候归还、为什么你看到 RSS 不降；
4. 容器里 `-Xmx` 到底该设多少，怎么用指标验证。

---

## 一、三层内存：reserve / commit / RSS

### 1.1 ZGC 的地址空间预留

ZGC 启动时会**预留**一整块虚拟地址空间，大小约等于最大堆（`-Xmx`）。这是 `mmap(PROT_NONE)`，不占物理内存，只占虚拟地址空间。

```
-Xmx16g
├── reserve 16GB     虚拟地址，不占物理内存
├── commit  N GB     实际 mmap 并提交，占物理内存（按需增长）
└── RSS     M GB     真正驻留在物理页里的部分（可能小于 commit）
```

三个概念的区别：

| 指标 | 含义 | 观测方式 |
|---|---|---|
| reserved | 虚拟地址空间预留 | NMT / `pmap` 的 anon 段 |
| committed | 已向 OS 提交的堆内存 | `MemoryMXBean.getHeapMemoryUsage().getCommitted()` |
| RSS | 实际驻留物理页 | `/proc/self/status` 的 `VmRSS`、`container_memory_working_set_bytes` |

**RSS ≤ committed ≤ reserved**。容器 OOM 看的是 RSS 相关的 `memory.current`，不是 committed。

### 1.2 什么会让 committed 一路涨上去

- 分配速率高，堆需要扩张；
- `-XX:+AlwaysPreTouch`：启动时把所有堆页都摸一遍，committed 直接等于 `-Xmx`，**弹性彻底失效**；
- `-Xms` 设得接近 `-Xmx`：启动即提交；
- 大对象/大数组的瞬时峰值，把堆顶推高后不再回落（如果没有 uncommit）。

很多团队为了「启动快、避免运行时缺页」，习惯性加 `AlwaysPreTouch`。在专用物理机上这是合理的；在容器里、尤其是多租户节点上，它会让你的 Pod 永久占住 `-Xmx` 的物理内存，是最常见的「内存不还」根因。

---

## 二、SoftMaxHeapSize：软上限，不是硬约束

### 2.1 语义

```bash
-XX:SoftMaxHeapSize=3g -Xmx=8g
```

ZGC 会**尽量**把堆控制在 3GB 以内：只要当前堆占用允许，GC 就倾向于更早回收、不继续扩张。但如果分配压力大，它可以突破 3GB，一直用到 8GB。

官方语义可以概括为：

> SoftMaxHeapSize 是一个「GC 努力目标」，`-Xmx` 才是硬上限。它只影响 GC 的决策倾向，不会让分配失败。

这带来两个直接推论：

1. 它**不能防 OOM**，只能降低平均驻留；
2. 它适合「平时低负载、偶发峰值」的服务：平时把内存压到 3GB，峰值时允许冲到 8GB。

### 2.2 什么时候该用

| 场景 | 是否适合 SoftMaxHeapSize |
|---|---|
| 有明显昼夜波峰波谷的在线服务 | 适合 |
| 多租户节点，希望空闲时让出内存 | 适合 |
| 稳定高负载、堆长期接近 Xmx | 无意义（会一直被突破） |
| 延迟极度敏感、不能接受更频繁 GC | 谨慎（可能增加 GC 次数） |
| 批处理/离线任务 | 不适合（直接给足 Xmx） |

### 2.3 和 `-Xms` 的配合

推荐组合：

```bash
-Xms2g -Xmx8g -XX:SoftMaxHeapSize=3g
```

- `Xms2g` 保证启动期不用频繁扩张；
- `Xmx8g` 给峰值兜底；
- `SoftMaxHeapSize=3g` 让常态驻留压在下限附近。

反面教材：

```bash
-Xms8g -Xmx8g -XX:+AlwaysPreTouch -XX:SoftMaxHeapSize=3g
```

前两个参数已经把 8GB 全部提交并触摸，SoftMaxHeapSize 再软也没有物理内存可还。

---

## 三、ZUncommit：归还的机制与条件

### 3.1 两个参数

```bash
-XX:+ZUncommit           # 默认开启
-XX:ZUncommitDelay=300   # 默认 300 秒
```

含义：

- ZGC 在 GC 周期结束时，会检查哪些堆内存已经连续空闲超过 `ZUncommitDelay`；
- 超过阈值的部分，按 `ZGranuleSize`（默认 2MB）粒度 `madvise(MADV_DONTNEED)` 或 `munmap` 归还给 OS；
- 归还后 committed 下降，RSS 理论上随之下降。

### 3.2 为什么"归还了但 RSS 没降"

这是最常被问的问题。原因通常有五类：

**① 归还量太小，被其他内存掩盖**

堆只还了 300MB，但 Metaspace、Code Cache、线程栈、Direct Buffer、glibc arena 同期涨了 400MB，RSS 总量看不出变化。

**② THP 折叠**

如果开启了透明大页（`always`），khugepaged 会把 4KB 页折叠成 2MB 大页。ZGC 归还时需要先拆分大页，拆分本身有成本，也可能被延迟。表现是 committed 降了、RSS 迟迟不降。

**③ 观测口径不对**

```bash
# 容器工作集（推荐，K8s OOM 判定相关）
container_memory_working_set_bytes

# 进程 RSS
grep VmRSS /proc/<pid>/status

# JVM 视角的 committed（不含堆外）
jcmd <pid> GC.heap_info
```

三者不一致是常态。JVM 的 `committed` 只统计堆，RSS 包含堆外所有映射。

**④ 分配压力持续存在**

ZGC 只在「堆确实空闲」时才 uncommit。如果服务一直有零星分配，堆顶没有明显回落，就不会触发归还。

**⑤ 参数被覆盖**

`-XX:-ZUncommit`、`ZUncommitDelay` 设得极大（比如 3600 秒）、或者被 `JAVA_TOOL_OPTIONS` 里的旧参数覆盖。用 `-XX:+PrintFlagsFinal | grep -i uncommit` 确认最终生效值。

### 3.3 和其他收集器对比

| 收集器 | 归还能力 | 关键参数 | 备注 |
|---|---|---|---|
| Serial / Parallel | 基本不归还 | 无 | 堆只增不减 |
| G1 | 支持（JEP 346） | `G1PeriodicGCInterval`、`G1PeriodicGCSystemLoadThreshold` | 并发周期结束时归还；周期 GC 可主动触发 |
| ZGC | 支持 | `ZUncommit`、`ZUncommitDelay` | 按 granule 归还，延迟默认 5 分钟 |
| Shenandoah | 支持 | `ShenandoahUncommit`、`ShenandoahUncommitDelay` | 同样有延迟窗口 |

注意 G1 的归还往往发生在 Full GC 或并发周期末尾，如果服务长期没有触发并发周期，内存也不会还。ZGC 的 uncommit 更连续一些，但同样受延迟窗口约束。

---

## 四、容器里 `-Xmx` 到底设多少

### 4.1 不要 `-Xmx` = limit

容器内存构成：

```
container_memory_usage =
    Java heap
  + Metaspace
  + Code Cache
  + 线程栈（线程数 × 1MB 起）
  + Direct ByteBuffer
  + MappedByteBuffer / mmap 文件
  + GC 自身结构（ZGC 元数据、mark stack 等）
  + JVM 内部 malloc（glibc arena）
  + agent / JNI / native 库
  + 页缓存（file cache，可回收但计入 memory.current）
```

`-Xmx` 等于 limit 时，上面任何一项增长都会触发 cgroup OOM Kill，而且**不会有 Java 层面的 OutOfMemoryError**，只有 K8s 的 `OOMKilled`。

经验比例：

| 堆外占比 | 建议 `-Xmx` |
|---|---|
| 普通 Spring Boot 服务 | limit 的 65%~75% |
| 大量 Direct Buffer / Netty | limit 的 55%~65% |
| 多线程密集（虚拟线程平台线程） | 再留 5%~10% |
| 使用 ZGC | 额外留 10%~20% 给并发 GC |

### 4.2 用 MaxRAMPercentage 还是写死

```bash
# 让 JVM 读 cgroup limit
-XX:MaxRAMPercentage=70 -XX:InitialRAMPercentage=25
```

优点：镜像可移植，不同环境自动适配；缺点：limit 调整时堆也跟着变，容量评估要同步。

写死 `-Xmx` 的优点是可预测，缺点是容易和 limit 脱节。生产上更稳的做法是**写死 `-Xmx` 并在启动时校验**：

```java
public class HeapLimitGuard {
    public static void main(String[] args) {
        long max = Runtime.getRuntime().maxMemory();
        long limit = readCgroupLimitBytes(); // /sys/fs/cgroup/memory.max
        if (limit > 0 && max > limit * 0.80) {
            throw new IllegalStateException(
                "heap " + max / 1024 / 1024 + "MB exceeds 80% of container limit "
                + limit / 1024 / 1024 + "MB, risk of OOMKilled");
        }
    }
}
```

启动即失败，比上线后被 OOMKilled 好排查得多。

### 4.3 ZGC 的额外 headroom

ZGC 的并发标记/转移需要额外空间。如果堆太满，会出现 `Allocation Stall`（分配停顿），延迟反而比 G1 差。

建议：

- 稳态堆占用不超过 `Xmx` 的 70%；
- 如果监控里出现 `Allocation Stall`，优先加堆或降低分配速率，而不是调 GC 参数；
- `-XX:SoftMaxHeapSize` 不要设得离实际工作集太近，否则会频繁触发 GC。

---

## 五、观测：把「内存不还」变成可解释的数字

### 5.1 JVM 侧

```bash
# 堆使用/提交/最大
jcmd <pid> GC.heap_info

# 原生内存分解（需启动时 -XX:NativeMemoryTracking=summary）
jcmd <pid> VM.native_memory summary

# 最终生效的 ZGC 参数
java -XX:+PrintFlagsFinal -version | grep -Ei "ZUncommit|SoftMaxHeap|ZGranule"
```

GC 日志：

```bash
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=50m
```

在日志里搜 `Uncommit`，能看到每次归还的粒度与总量。

### 5.2 进程与容器侧

```bash
# RSS / 峰值
grep -E "VmRSS|VmHWM" /proc/<pid>/status

# 映射明细（看 anon 段和 file 段）
pmap -x <pid> | tail -1
cat /proc/<pid>/smaps_rollup

# cgroup v2
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.stat | grep -E "anon|file|slab"
```

### 5.3 Java 指标采集

```java
@Component
public class MemoryElasticityMetrics {
    private final MeterRegistry registry;
    private final MemoryMXBean memory = ManagementFactory.getMemoryMXBean();

    public MemoryElasticityMetrics(MeterRegistry registry) {
        this.registry = registry;
        Gauge.builder("app.heap.committed.ratio", this, m -> {
            MemoryUsage u = m.memory.getHeapMemoryUsage();
            return u.getMax() > 0 ? (double) u.getCommitted() / u.getMax() : 0;
        }).register(registry);

        Gauge.builder("app.process.rss.bytes", this, m -> rssBytes())
             .register(registry);
    }

    private long rssBytes() {
        try {
            for (String line : Files.readAllLines(Path.of("/proc/self/status"))) {
                if (line.startsWith("VmRSS:")) {
                    return Long.parseLong(line.replaceAll("\\D+", "")) * 1024;
                }
            }
        } catch (IOException ignored) { }
        return -1;
    }
}
```

关键看两条曲线的差：`RSS - heap committed`。这个差值持续上涨，说明问题不在堆，而在堆外（线程、Direct Buffer、Metaspace、native）。

### 5.4 一次真实排查顺序

1. `container_memory_working_set_bytes` 是否随流量下降？
2. `GC.heap_info` 的 committed 是否下降？
3. committed 降了但 RSS 不降 → 查 THP、堆外、page cache；
4. committed 不降 → 查 `ZUncommit` 是否生效、`ZUncommitDelay`、是否有持续分配；
5. 两者都不降 → 看 `AlwaysPreTouch`、`Xms`。

---

## 六、参数模板

### 6.1 在线服务（8GB limit，有明显波峰波谷）

```bash
-Xms2g
-Xmx6g
-XX:SoftMaxHeapSize=3g
-XX:+ZUncommit
-XX:ZUncommitDelay=180
-XX:+UseZGC
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=50m
-XX:NativeMemoryTracking=summary
```

### 6.2 延迟敏感（16GB limit，稳定高负载）

```bash
-Xms8g
-Xmx10g
-XX:+UseZGC
-XX:+ZUncommit
-XX:ZUncommitDelay=600
```

稳定高负载下不要指望归还，重点是留足 headroom、避免 Allocation Stall。

### 6.3 批处理（用完即走）

```bash
-Xms8g -Xmx8g -XX:+UseZGC -XX:+AlwaysPreTouch
```

批处理追求吞吐和确定性，预触摸 + 固定堆是合理的；任务结束容器销毁，不需要弹性。

---

## 七、面试追问

**Q1：`SoftMaxHeapSize` 和 `-Xmx` 有什么区别？**

`-Xmx` 是硬上限，超过就 OOM；`SoftMaxHeapSize` 是 GC 的努力目标，超过它不会失败，只是 GC 会更积极。它只对 ZGC 生效。

**Q2：ZGC 已经把内存还给 OS 了，为什么容器 RSS 不降？**

可能原因：归还量被堆外增长抵消、THP 大页未拆分、观测口径不同（committed vs RSS）、分配压力持续导致没有触发 uncommit、参数未生效。要同时看 `GC.heap_info`、`/proc/pid/status`、`memory.stat`。

**Q3：为什么 `-Xmx` 设成容器 limit 会 OOMKilled 而不是 OOM？**

因为堆外内存（Metaspace、线程栈、Direct Buffer、Code Cache、native）也计入 cgroup。堆还没满，容器总内存先到 `memory.max`，内核直接杀进程，JVM 来不及抛 `OutOfMemoryError`。

**Q4：ZGC 适合所有场景吗？**

不是。ZGC 的弱项是吞吐和内存开销（颜色指针、读屏障、额外元数据）。极致吞吐的批处理用 Parallel，平衡型用 G1，低延迟大堆用 ZGC。分代 ZGC（JDK 21+）已经明显改善了年轻代回收效率，新项目可以优先考虑。

**Q5：`AlwaysPreTouch` 和弹性堆能共存吗？**

不能。PreTouch 在启动时把所有堆页都提交并写入，committed 直接到 `-Xmx`，后续 uncommit 只能还一部分，且会破坏启动期的确定性收益。要弹性就不要 PreTouch。

---

## 八、踩坑清单

| 坑 | 现象 | 处理 |
|---|---|---|
| `-Xmx` = limit | 随机 OOMKilled，无 Java 异常 | 降到 65%~75% |
| `AlwaysPreTouch` + 大 Xmx | RSS 永久高位 | 去掉 PreTouch |
| `ZUncommitDelay` 设太大 | 空闲几小时才还 | 调到 180~300 秒 |
| 只看 committed 判内存 | 堆外泄漏被忽略 | 同时采 RSS 与 NMT |
| THP=always | 归还延迟、RSS 台阶 | 容器内设 `madvise` 或 never |
| SoftMaxHeapSize 当硬限 | 峰值仍然打满 | 它是软目标，需配合限流 |
| 忽略 Allocation Stall | ZGC 延迟反而变差 | 加堆 / 降分配速率 |
| 线程数暴涨 | 每线程 1MB 栈，RSS 飙升 | 虚拟线程 / 限制平台线程数 |

---

## 结语

ZGC 的弹性堆不是「打开就自动省内存」，而是三个开关的配合：

- `SoftMaxHeapSize` 决定**平时想用多少**；
- `ZUncommit` + `ZUncommitDelay` 决定**空闲多久后归还**；
- `-Xmx` 与容器 limit 的比例决定**峰值会不会被 OOMKilled**。

再配上一套「committed / RSS / 堆外」三线观测，你才能回答那个灵魂问题：内存到底去哪了。
