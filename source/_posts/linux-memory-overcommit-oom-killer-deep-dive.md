---
title: 【性能调优】Linux 内存超售与 OOM 裁决深度解析：Commit 记账、oom_score_adj 与 JVM 为何被杀
date: 2026-12-04 08:20:00
tags:
  - Linux
  - JVM
  - 内存
  - OOM
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】Linux 内存超售与 OOM 裁决深度解析

## 前言

凌晨三点，告警响了：服务 `exit code 137`，容器 `OOMKilled`，但 JVM 的 `hs_err_pid.log` 一个都没有，堆 dump 也没生成，应用日志最后一行是正常的业务请求。

这是最让人抓狂的一类"OOM"：**不是 Java 堆溢出，而是操作系统把进程杀了。**

JVM 的 `OutOfMemoryError` 和内核的 OOM Killer 是两件完全不同的事：

| 现象 | 触发者 | 有无 Java 堆栈 | 典型日志 |
|---|---|---|---|
| `java.lang.OutOfMemoryError: Java heap space` | JVM | 有，能 dump | `java_pid.hprof` |
| `OutOfMemoryError: Metaspace` | JVM | 有 | `-XX:+HeapDumpOnOutOfMemoryError` 可能不生效 |
| 进程被 `SIGKILL`（137） | 内核 OOM Killer | **无** | `dmesg` / `kubectl describe` 的 `OOMKilled` |
| 容器被 cgroup OOM 杀 | 内核 memcg | **无** | `memory.events` 的 `oom_kill` |

本文讲清楚三件事：**Linux 为什么会"允许"内存超售、内核在内存真的不够时按什么规则挑人杀、以及 Java 应用怎么把这场博弈打好。**

---

## 一、Commit 记账：内核的"账本"和"钱包"是分开的

### 1.1 虚拟内存不等于物理内存

`malloc(1GB)` 在 Linux 上通常**立即成功**，但一个字节的物理页都不会分配。真正分配发生在**第一次写**（缺页异常 → 分配物理页）。这个"延迟分配"（lazy allocation）是超售的基础。

内核维护两个概念：

- **CommitLimit**：账本上允诺出去的总量上限；
- **Committed_AS**：已经允诺出去的总量（Address Space）。

```bash
grep -E "CommitLimit|Committed_AS" /proc/meminfo
# CommitLimit:    3931548 kB
# Committed_AS:   6812340 kB   ← 已经超过限额，因为 overcommit_memory=0
```

### 1.2 `vm.overcommit_memory` 三档

| 值 | 语义 | 行为 |
|---|---|---|
| 0 | 启发式（默认） | 明显不合理的请求才拒绝；允许 Committed_AS 超限 |
| 1 | 总是允许 | 从不拒绝，直到物理内存+swap 真的耗尽 → OOM |
| 2 | 严格记账 | 拒绝任何让 Committed_AS 超过 `CommitLimit` 的请求 |

`CommitLimit = swap + RAM × overcommit_ratio%`（`overcommit_kbytes` 优先于 ratio）。

三档的实际区别：

- `0`：`malloc` 基本都能成功，风险是"记账时没问题，真用时 OOM"。大多数发行版默认。
- `1`：适合 Redis 这类会 fork 子进程做 RDB 快照的场景（fork 需要复制页表，严格记账会失败），但把风险完全推给运行时。
- `2`：最安全，但要注意 **JVM 的 `-Xmx` 在启动时不一定 commit**（除非 `AlwaysPreTouch`），所以它拦不住"启动时正常、运行中 OOM"。

### 1.3 RSS 里到底有什么

```bash
grep -E "VmRSS|RssAnon|RssFile|RssShmem" /proc/<pid>/status
```

| 字段 | 含义 | 可回收性 |
|---|---|---|
| `RssAnon` | 匿名页（堆、栈、DirectByteBuffer） | 只能 swap，不能丢 |
| `RssFile` | 文件映射页（jar、mmap 文件、page cache） | **可直接丢弃，需要时重读** |
| `RssShmem` | 共享内存（tmpfs、shm） | 依赖 backing |

这解释了一个常见困惑：**Java 进程 RSS 远大于 `-Xmx`，但不一定是泄漏**。堆外有：

- Metaspace / CodeCache / 线程栈（`-Xss × 线程数`）；
- `DirectByteBuffer`（Netty 的 pooled direct buffer 常占几百 MB）；
- GC 自身的元数据（G1 的 card table、ZGC 的 forwarding table）；
- glibc malloc arena（多线程下每个线程可能有一个 64MB 的 arena，`MALLOC_ARENA_MAX` 可限制）；
- JNI/native 库（压缩库、加解密、ONNX Runtime）。

---

## 二、OOM 裁决：内核怎么挑人

### 2.1 badness 打分

当内存回收（直接回收 + kswapd）都无法满足分配时，内核调用 `out_of_memory()`，对每个进程算一个 **badness 分数（0~1000）**：

```
badness ≈ (进程 RSS + swap + page_table) / 总可用内存 × 1000
          × oom_score_adj 调整
```

实际公式（`oom_badness`）：

```
points = get_mm_rss(mm) + get_mm_counter(mm, MM_SWAPENTS) + mm_pgtables_bytes(mm)/PAGE_SIZE
points = points * 1000 / totalpages
points += oom_score_adj * totalpages / 1000
若进程有 CAP_SYS_ADMIN 或为 root，points 打 3% 折扣（历史行为，现已弱化）
```

关键结论：

1. **谁占得多，谁先死**；
2. **`oom_score_adj` 可以强行干预**，范围 `-1000`（永不被杀）到 `1000`（优先被杀）；
3. 打分为 0 的进程（几乎不占内存）不会优先被杀，但**如果所有进程都是 0，内核只能按顺序杀**，此时"杀谁"是随机的。

### 2.2 一个真实的反例

线上常见配置：

```bash
# 有人抄来的"优化"
echo -1000 > /proc/$(pgrep -f myapp)/oom_score_adj
```

结果是：Java 进程永不被杀，**内核转而去杀 sshd、监控 agent、甚至 systemd**，机器彻底失联。`-1000` 只应该给"绝对不能死、且不会泄漏"的关键进程（比如 kubelet 的某些组件），绝不能给业务 JVM。

正确姿势是**相对调整**：

```bash
# 业务 JVM 略高，让它在同等条件下优先被牺牲
echo 200 > /proc/$(pgrep -f myapp)/oom_score_adj
```

### 2.3 cgroup v2 的 memcg OOM

容器里有两套 OOM：

| 类型 | 触发条件 | 影响范围 | 观测 |
|---|---|---|---|
| **memcg OOM** | cgroup 的 `memory.max` 被打满且回收失败 | 只杀本 cgroup 内的进程 | `memory.events` 的 `oom`/`oom_kill` |
| **global OOM** | 整机内存耗尽 | 可能杀任何进程 | `dmesg` 的 `Out of memory: Killed process` |

容器里最常见的是 memcg OOM，表现是 `exit 137`（128 + SIGKILL 9），`kubectl describe pod` 显示 `Last State: Terminated, Reason: OOMKilled`。

```bash
# 容器内确认
cat /sys/fs/cgroup/memory.events
# low 0
# high 12
# max 340
# oom 3
# oom_kill 3      ← 被杀了 3 次
```

`memory.high` 是"软限"，超过后进程被限流（throttle）而不是杀；`memory.max` 是硬限，超过就 OOM。**`high` 大量增长说明已经贴边运行**，是比 `oom_kill` 更早的预警信号。

### 2.4 `memory.oom.group`：整组一起死

cgroup v2 新增 `memory.oom.group=1`：OOM 时杀掉 cgroup 内**所有**进程，而不是挑一个。这对"多进程协作"的容器（sidecar + 主进程）很重要 —— 否则主进程被杀、sidecar 还在，会不断重启、不断失败。

---

## 三、JVM 与内核的博弈

### 3.1 堆大小怎么定

容器的资源限制和 JVM 的认知经常对不上：

```bash
# K8s
resources:
  requests: { memory: "2Gi" }
  limits:   { memory: "2Gi" }
```

在 JDK 10+ 的 `UseContainerSupport` 下，JVM 读 `memory.max`，默认 `MaxHeapSize = 容器内存 × 1/4`。2Gi 容器 → 堆 512MB。这通常**太小**，因为堆外还要几百 MB。

推荐显式设定：

```bash
-XX:MaxRAMPercentage=65.0     # 堆占容器内存 65%
-XX:InitialRAMPercentage=65.0
-XX:+AlwaysPreTouch           # 启动时预触，把 commit 落到实处
-XX:MaxDirectMemorySize=256m  # 显式限制堆外
-XX:+ExitOnOutOfMemoryError   # 堆溢出时主动退出，别留半死不活的进程
```

为什么是 65% 而不是 80%？因为剩下 35% 要装：Metaspace（100~300MB）、CodeCache（240MB 上限）、线程栈（500 线程 × 1MB = 500MB）、DirectBuffer、GC 元数据、glibc arena、JNI。

### 3.2 `AlwaysPreTouch` 是双刃剑

`-XX:+AlwaysPreTouch` 在启动时把整个堆的每一页都写一遍，好处是：

- 运行期不再有缺页中断，延迟更稳；
- commit 落到实处，`overcommit_memory=2` 时能在启动阶段就暴露配置问题。

坏处是：

- **启动变慢**（8GB 堆要写 8GB，云盘上可能几十秒）；
- **RSS 立刻等于 Xmx**，容器内存瞬时打满，滚动发布时容易触发驱逐；
- 与 `zram/zswap` 配合时，会提前把大量页压进 swap，得不偿失。

建议：延迟敏感的核心服务开，批处理/弹性伸缩的服务不开。

### 3.3 堆外内存才是真凶

一个典型的"堆很健康但容器一直 OOM"的案例：

```bash
# 容器 4Gi，堆 2.5Gi，RSS 3.9Gi 且持续上涨
jcmd 1 VM.native_memory summary
# Total: reserved=4100MB, committed=3800MB
#   Java Heap: 2560MB
#   Class:      180MB
#   Thread:     320MB   ← 640 个线程
#   Code:       240MB
#   GC:         210MB
#   Internal:   290MB   ← DirectByteBuffer 池
```

定位手段：

```bash
# 1. 打开 NMT（需重启）
-XX:NativeMemoryTracking=summary
# 2. 对比基线
jcmd 1 VM.native_memory baseline
jcmd 1 VM.native_memory summary.diff
# 3. 看 DirectBuffer
jcmd 1 VM.native_memory detail | grep -A3 "Other"
```

Netty 的 `PlatformDependent.maxDirectMemory()` 默认等于 `-Xmx`，也就是说**堆外可能再吃一份和堆一样大的内存**。生产必须显式 `-Dio.netty.maxDirectMemory` 或 `-XX:MaxDirectMemorySize`。

---

## 四、治理：从"被杀"到"提前预警"

### 4.1 用 PSI 做早期预警

`/proc/pressure/memory` 给出"因为内存压力而 stall 的时间占比"：

```bash
cat /proc/pressure/memory
# some avg10=12.34 avg60=8.21 avg300=4.02 total=12345678
# full avg10=3.11  avg60=1.92 avg300=0.88 total=3456789
```

`full` 表示**所有任务都被阻塞**（真的没内存了），比 RSS 更能反映"用户感知到的卡顿"。基于 PSI 的守护进程（`systemd-oomd`、`earlyoom`）会在真正 OOM 前主动杀进程，避免内核在"最坏时刻"随机挑人。

```bash
# earlyoom：可用内存低于 10% 且 swap 低于 10% 时，杀 oom_score 最高的进程
earlyoom -m 10 -s 10 --avoid '(^|/)(sshd|systemd)$' --prefer '(^|/)java$'
```

这比内核 OOM 好在：**它有时间选，而且可以配置偏好**。

### 4.2 分层设限

```
节点层：systemd-oomd 保底，防止整机失联
  └─ Pod 层：requests=limits（Guaranteed QoS，最后被驱逐）
       └─ 容器层：memory.max 硬限 + memory.high 软限（提前限流）
            └─ JVM 层：MaxRAMPercentage 65% + MaxDirectMemorySize
                 └─ 应用层：有界队列、连接池上限、缓存容量上限
```

任何一层缺失，压力都会穿透到下一层，最后以"进程被杀"的形式爆发。

### 4.3 一个可复现的实验

```bash
# 1. 起一个 512Mi 限制的容器
docker run -d --name oomtest --memory=512m --memory-swap=512m \
  eclipse-temurin:21-jre sleep infinity

# 2. 里面跑一个不断分配堆外内存的 Java 程序（不受 -Xmx 限制）
docker exec oomtest sh -c 'cat > /tmp/Hog.java <<EOF
public class Hog {
  public static void main(String[] a) throws Exception {
    var list = new java.util.ArrayList<byte[]>();
    while (true) { list.add(new byte[1024*1024]); Thread.sleep(50); }
  }
}
EOF
java /tmp/Hog.java'

# 3. 观察
docker inspect oomtest --format '{{.State.OOMKilled}}'
cat /sys/fs/cgroup/system.slice/docker-*.scope/memory.events
dmesg | tail -5
```

你会看到：**没有 `OutOfMemoryError`，没有堆栈，进程直接消失，退出码 137**。这就是"内核 OOM"和"JVM OOM"的区别。

---

## 五、与内存回收机制的边界

站内已有三篇相邻文章，此处明确分工，避免混淆：

| 文章 | 关注点 |
|---|---|
| `linux-memory-reclaim-watermark-kswapd-deep-dive` | 水位线、kswapd、直接回收 —— **"内存怎么被回收"** |
| `jvm-container-cgroup-memory-deep-dive` | cgroup 限制、`UseContainerSupport`、K8s OOMKilled 排查 —— **"JVM 怎么看容器"** |
| `k8s-pod-eviction-jvm-memory-governance` | QoS、驱逐、`memory.high` —— **"K8s 怎么赶人"** |
| **本篇** | commit 记账、overcommit 三档、badness 打分 —— **"内核按什么规则挑人杀"** |

四篇连起来才是完整链路：**回收失败 → 触发 OOM → 打分裁决 → 进程消失**。

---

## 六、生产踩坑

**坑 1：以为 `-Xmx` 就是内存上限。**
容器 4Gi、堆 3.5Gi，看起来"还有 500MB"，实际 Metaspace + 线程栈 + DirectBuffer 轻松超 800MB。堆占比别超过 70%。

**坑 2：`oom_score_adj=-1000` 给业务进程。**
结果内核去杀 sshd/监控 agent，机器失联、指标断掉，故障持续时间翻倍。

**坑 3：`overcommit_memory=2` 后 Redis fork 失败。**
RDB 快照时 `fork` 需要复制页表，严格记账下 `Committed_AS` 已经贴顶，fork 直接失败。要么给足 swap，要么保持 0。

**坑 4：`requests` 远小于 `limits`，QoS 是 Burstable。**
节点压力大时，这类 Pod 是第一批被驱逐的。核心服务用 Guaranteed（requests == limits），并且 `memory.max` 要留出堆外余量。

**坑 5：`AlwaysPreTouch` + 滚动发布。**
新 Pod 启动瞬间 RSS 打满，节点来不及驱逐，直接触发整机 OOM。要么预触期间放宽限制，要么用 `-XX:+UseTransparentHugePages` + 分批发布。

**坑 6：没有 `hs_err` 就等于"没有线索"。**
内核 OOM 不会留 Java 日志，必须靠 `dmesg`、`memory.events`、`kubectl describe`、以及应用侧的 RSS/堆外指标。**没有监控就等于没有现场**。

---

## 七、面试追问

**Q1：为什么 `malloc` 成功了还会 OOM？**
因为 `malloc` 只分配虚拟地址空间（记账），物理页在第一次写时才分配。`overcommit_memory=0/1` 下内核允许"允诺超过实际"，等到真的不够时只能杀进程。这是设计取舍：让"申请大内存但只用一点"的程序能跑。

**Q2：RSS 比 `-Xmx` 大很多，是内存泄漏吗？**
不一定。堆外有 Metaspace、CodeCache、线程栈、DirectBuffer、GC 元数据、glibc arena、JNI。要看 NMT 的 `committed` 分布，以及 `RssAnon` 是否随时间单调上涨。**稳定在高位是正常，持续上涨才是泄漏**。

**Q3：`memory.high` 和 `memory.max` 的区别？**
`high` 是软限：超过后内核会限流（让分配变慢）并积极回收，但不杀进程；`max` 是硬限：超过且回收失败就 OOM。生产建议设 `high = max × 0.9`，让限流先发生。

**Q4：为什么 OOM Killer 有时会杀"最无辜"的进程？**
badness 打分只在"有内存"的进程间比较；如果候选进程的分数都接近（比如都是刚启动的小进程），内核按遍历顺序杀，表现为随机。`oom_score_adj` 是唯一能稳定干预的手段。

**Q5：`-XX:+ExitOnOutOfMemoryError` 有什么用？**
JVM 堆 OOM 后，进程往往"半死不活"（线程死掉、连接不断、健康检查还通过），流量继续打进来。这个参数让 JVM 立即退出，交给编排系统重启，缩短故障窗口。注意它**对内核 OOM 无效** —— 那种情况进程已经被 SIGKILL 了。

**Q6：容器里 `free` 显示内存充足，为什么还被 OOMKilled？**
`free` 看的是宿主或 netns 的全局内存，不看 cgroup 限额。容器要读 `/sys/fs/cgroup/memory.current` 与 `memory.max`。这是最常见的误判来源。

---

## 总结

- Linux 的"虚拟内存"和"物理内存"是两本账，`overcommit_memory` 决定允许多大缺口。
- 内核 OOM 按 badness 打分挑人，`oom_score_adj` 是唯一稳定的干预手段，但**别给业务进程 -1000**。
- 容器里 memcg OOM 与全局 OOM 要分开看；`memory.high` 是比 `oom_kill` 更早的预警。
- JVM 侧要把堆控制在容器内存的 65% 左右，显式限制 DirectMemory，用 NMT 定位堆外增长。
- 治理的关键不是"调大内存"，而是**分层设限 + PSI 预警 + 有界队列**，让压力在变成 SIGKILL 之前被消化掉。
