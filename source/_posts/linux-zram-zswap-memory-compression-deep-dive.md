---
title: 【性能调优】zram 与 zswap 内存压缩深度解析：为什么 Java 堆一旦换页，GC 停顿就会翻十倍
date: 2026-12-03 08:20:00
tags:
  - Linux
  - JVM
  - 性能调优
  - 内存
  - 云原生
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】zram 与 zswap 内存压缩深度解析：为什么 Java 堆一旦换页，GC 停顿就会翻十倍

## 前言

内存不够时，Linux 有两条路：**换出（swap）** 和 **压缩（zram/zswap）**。很多团队的做法是「直接关掉 swap」，但在容器密度高、内存超卖的机器上，关掉 swap 会让 OOM Killer 来得更早。

更麻烦的是 Java：**堆被换出后，一次 Full GC 可能要把几个 GB 的页从 swap 拉回来**，停顿从 50ms 变成 5 秒。这篇文章把 zram、zswap 的原理、参数、与 JVM 的交互讲清楚，并给出一套可落地的决策树。

站内已有 `linux-memory-reclaim-watermark-kswapd-deep-dive`（回收与水位）、`jvm-container-cgroup-memory-deep-dive`（cgroup 内存记账），本文专攻**内存压缩层**，不重复水位与 OOM 记账。

## 一、zram 与 zswap 是两条不同的路

| 维度 | zram | zswap |
|---|---|---|
| 本质 | 内存中的**块设备**，当 swap 用 | swap 的**前端压缩缓存** |
| 位置 | `/dev/zram0`，需要 `swapon` | 内核 frontswap 钩子，无需设备 |
| 数据流向 | 换出页 → 压缩 → zram → （可选）回写后端 swap | 换出页 → 压缩 → zpool → 满/老化后写真实 swap |
| 压缩算法 | lzo-rle / lz4 / zstd / deflate | lzo-rle / lz4 / zstd / deflate |
| 是否必须后端 swap | 否（纯内存） | 是（最终要落到磁盘 swap） |
| 典型用途 | 边缘设备、CI runner、无盘节点 | 有 swap 分区但想减少磁盘 IO 的服务器 |
| 观测 | `/sys/block/zram0/mm_stat` | `/sys/kernel/debug/zswap/*` |

一句话：**zram 是「用内存换内存」，zswap 是「用压缩减少磁盘 swap IO」**。两者可以同时开，但通常只选一个。

### 1.1 zram 的关键参数

```bash
modprobe zram num_devices=1
echo lz4 > /sys/block/zram0/comp_algorithm
echo 4G > /sys/block/zram0/disksize

# 限制 zram 实际占用的内存（较新内核）
echo 2G > /sys/block/zram0/mem_limit

mkswap /dev/zram0
swapon -p 100 /dev/zram0   # 优先级高于磁盘 swap
```

- `disksize` 是「逻辑容量」，不是实际内存占用；实际占用看 `mem_used_total`。
- `mem_limit` 防止 zram 把整机内存吃光。
- 压缩比通常在 2~3.5 倍（文本/零页高，随机二进制低）。

### 1.2 zswap 的关键参数

```bash
# /etc/default/grub 或 modprobe 配置
zswap.enabled=1
zswap.compressor=lz4
zswap.zpool=zsmalloc
zswap.max_pool_percent=20
zswap.accept_threshold_percent=90
```

- `max_pool_percent`：zswap 最多占用多少内存（默认 20%）；
- `accept_threshold_percent`：池使用率超过该值后，新页直接写到后端 swap，避免压缩本身把内存吃满；
- `zpool`：`zbud`（默认，简单）、`zsmalloc`（压缩率高，适合大页）、`z3fold`（已逐渐被淘汰）。

## 二、为什么 Java 堆换页特别致命

### 2.1 GC 需要遍历整个堆

无论是 G1 的并发标记，还是 ZGC 的并发处理，GC 都要**访问对象图**。如果堆里有 30% 的页被换出：

- 第一次访问触发 major page fault；
- 内核从 zram/zswap 解压，或从磁盘 swap 读回；
- 这个过程是**同步**的，GC 线程被阻塞。

G1 的一次 Young GC 本来 30ms，如果恰好扫到被换出的老年代引用，可能变成 800ms；Full GC 更夸张。

### 2.2 换页会把「暂停」变成「雪崩」

更糟的是**换入风暴（swap-in storm）**：

```
GC 开始 → 访问换出页 → major fault → 解压/读盘
      → 内存更紧张 → 内核继续换出其他页
      → 下一轮 GC 又要拉回 → 循环
```

在 zram 上，解压是 CPU 操作，会抢 GC 线程的 CPU；在磁盘 swap 上，是 IO 等待。两种都会把 P99 拉爆。

### 2.3 压缩指针与对象头不受影响，但「页」是单位

Java 对象在堆内是连续的，但 swap 以 4KB 页为单位。一个 200 字节的小对象，可能单独占一个被换出的页。**堆越分散、对象越小，换页的边际成本越高**。

## 三、JVM 侧的关键参数

| 参数 | 作用 | 与 swap 的关系 |
|---|---|---|
| `-XX:MaxRAMPercentage=70` | 按容器 limit 算堆 | 给堆外留 30%，减少整机换页 |
| `-XX:+AlwaysPreTouch` | 启动时把堆页全部摸一遍 | 避免运行期首次访问的 page fault，但启动慢、RSS 立即到位 |
| `-XX:+UseContainerSupport` | 识别 cgroup 限制 | 必开（新版默认） |
| `-XX:+ExitOnOutOfMemoryError` | OOM 直接退出 | 避免「半死不活」被反复换页 |
| `-XX:ZUncommitDelay=300` | ZGC 延迟归还内存 | 归还太快会导致再次分配时 fault |
| `-XX:+UseStringDeduplication` | 字符串去重 | 降低堆占用，间接减少换页 |

### 3.1 `AlwaysPreTouch` 是双刃剑

开 `AlwaysPreTouch` 后，JVM 启动时会把 `-Xmx` 的虚拟内存全部落成物理页：

- 好处：运行期不会因为首次访问触发 page fault，延迟更稳；
- 坏处：启动慢（4G 堆可能要几秒），且 RSS 立刻打满，在内存超卖的节点上更容易触发驱逐。

**建议**：核心低延迟服务开启；弹性扩缩容、批处理任务不要开。

### 3.2 不要用 `-Xmx` 逼近容器 limit

```yaml
resources:
  limits:
    memory: 4Gi
env:
  - name: JAVA_TOOL_OPTIONS
    value: "-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"
```

堆 70% + Metaspace + 线程栈 + 直接内存 + JNI + page cache，剩下 30% 是安全垫。堆设到 90% 的后果是：容器先 OOMKilled，而不是 JVM OOM，堆转储都来不及。

## 四、容器与 Kubernetes 的 swap 现实

### 4.1 cgroup v2 的 `memory.swap.max`

```bash
# 该 cgroup 最多用多少 swap
cat /sys/fs/cgroup/<path>/memory.swap.max
echo 0 > /sys/fs/cgroup/<path>/memory.swap.max   # 禁用 swap
```

Kubernetes 1.28+ 支持 `NodeSwap` feature gate 与 `memorySwap` 配置。默认 kubelet `failSwapOn: true`，节点上有 swap 就拒绝启动。

### 4.2 该不该给 Java Pod 开 swap

| 场景 | 建议 |
|---|---|
| 延迟敏感的在线服务 | `memory.swap.max=0`，宁可 OOM 快速失败 |
| 批处理 / 离线任务 | 可给小量 swap（如 limit 的 10%），换吞吐 |
| 缓存类（Redis/Memcached） | 绝对不开 |
| 构建/CI runner | zram 很合适，压缩比高、无盘 |
| 边缘设备 | zram 首选，避免 SD 卡写坏 |

**结论：Java 在线服务默认不开 swap；需要兜底时，用宿主机 zram + Pod 级 `memory.swap.max` 限制，而不是给每个 Pod 配磁盘 swap。**

## 五、观测：怎么判断「已经在换页」

### 5.1 全局

```bash
vmstat 1
# si/so 持续非 0 → 正在换入/换出

cat /proc/vmstat | grep -E 'pswpin|pswpout|pgmajfault'
# pswpin/pswpout 是页数，持续增长说明 swap 活跃

cat /sys/block/zram0/mm_stat
# orig_data_size compr_data_size mem_used_total
# 压缩比 = orig / compr
```

### 5.2 进程级

```bash
grep -E 'Swap|Rss' /proc/<pid>/smaps_rollup
# Swap: 该进程被换出的量

cat /sys/fs/cgroup/<path>/memory.stat
# pgmajfault 持续增长 → 频繁 major fault
```

### 5.3 JVM 侧

- JFR 的 `jdk.GCPhasePause` 与 `jdk.ExecutionSample`：看 GC 停顿里是否有大量 `page fault` 相关栈；
- `-Xlog:gc*:file=gc.log:time,uptime`：停顿时间与堆占用曲线；
- `jcmd <pid> VM.native_memory summary`：确认堆外内存。

一个实用判据：**GC 停顿时间与堆占用不相关，但与 `pswpin` 速率强相关** → 基本可以确定是换页导致的。

## 六、算一笔账

假设：

- 堆 4GB，GC 需要遍历 60% 的活对象；
- 其中 1.5GB 被换出；
- zram 压缩比 2.5，解压速度 1.5GB/s（单核）；
- 磁盘 swap 随机读 200MB/s。

zram 场景：

```
解压 1.5GB / 1.5GB/s = 1.0s（还没算 CPU 争用）
```

磁盘 swap 场景：

```
读 1.5GB / 200MB/s = 7.5s（还没算寻道与队列）
```

这就是为什么「堆换页后 Full GC 要 5 秒」——不是 GC 算法慢，是在等内存。

## 七、调优决策树

```
内存紧张？
├─ 否 → 不折腾，关 swap，监控 RSS
└─ 是
   ├─ 延迟敏感在线服务？
   │  ├─ 是 → memory.swap.max=0，优化堆占用（去重、对象池、减少缓存）
   │  └─ 否 → 允许少量 swap
   ├─ 有磁盘 swap？
   │  ├─ 是 → 开 zswap（lz4 + zsmalloc，max_pool_percent=20）
   │  └─ 否 → 开 zram（lz4，mem_limit=物理内存 25%）
   └─ 容器？
      ├─ 是 → 宿主机统一 zram + Pod 级 swap.max
      └─ 否 → 按上面选
```

## 八、六个生产踩坑

1. **zram `disksize` 设成物理内存的 2 倍**：逻辑容量够了，但 `mem_used_total` 可能把内存吃光，必须配 `mem_limit`；
2. **zswap 与 zram 叠加**：zswap 压缩后的页又写到 zram，双重压缩，CPU 翻倍，收益很小；
3. **`AlwaysPreTouch` + 小内存节点**：启动就把节点内存打满，触发 kubelet 驱逐；
4. **只看 `free` 不看 `available`**：page cache 可回收，`free` 低不代表内存不足；
5. **`Swap: 0` 就以为没换页**：cgroup v2 的 swap 记账在 `memory.stat`，容器内 `free` 可能看不到；
6. **GC 调优方向错了**：换页导致的停顿，调 `MaxGCPauseMillis` 没用，要先解决内存压力。

## 八点五、一次 8G 堆服务的事故复盘

某推荐服务跑在 16G 的虚拟机上，堆 10G，节点开了 4G zram。某天流量高峰后，接口 P99 从 120ms 涨到 2.3s，但 CPU 只有 40%，GC 日志显示 Young GC 从 25ms 变成 400ms。

排查顺序：

1. `vmstat 1` 显示 `si` 持续 20~40MB/s，确认在换入；
2. `smaps_rollup` 显示该进程 `Swap: 2.1GB`；
3. `zram mm_stat` 压缩比只有 1.7（因为堆里大量是已经压缩过的特征二进制）；
4. JFR 采样发现 GC 线程大量时间在 `page fault`。

根因是「堆太大 + zram 压缩比低」：10G 堆里有 2G 被换出，压缩后仍占 1.2G 内存，GC 时又全部解压回来，等于用 CPU 换了一次「假内存」。

最终处理：

- 堆从 10G 降到 6G，把特征缓存迁到堆外（RocksDB）；
- 容器 `memory.swap.max=0`，节点保留 zram 仅给系统进程兜底；
- 加 `-XX:+ExitOnOutOfMemoryError`，让故障快速暴露。

调整后 P99 回到 150ms，GC 停顿 30ms。教训是：**zram 不是「免费内存」，压缩比低于 2 时，给 Java 堆开 zram 基本是负收益**。

## 九、面试追问

**Q1：zram 和 zswap 能同时用吗？**
技术上可以，但不推荐。zswap 的输出会写回 swap 设备，如果那个设备是 zram，就会压缩两次，CPU 开销翻倍而压缩率提升有限。

**Q2：为什么 Java 堆换页比普通进程更危险？**
因为 GC 需要遍历整个对象图，换出的页会在一次停顿里集中被访问，形成 swap-in storm；普通进程的访问是局部的，fault 可以摊开。

**Q3：`AlwaysPreTouch` 能解决换页吗？**
不能。它只保证启动时页已分配，运行期仍可能被换出。它解决的是「首次访问延迟」，不是「内存不足」。

**Q4：容器里 `free` 显示 swap 为 0，但宿主有 swap，会用到吗？**
会。容器的 swap 记账在 cgroup，`free` 读的是宿主或命名空间视图，可能不准。要看 `memory.swap.current`。

**Q5：什么时候应该直接关 swap？**
延迟敏感的在线服务、数据库、缓存。宁可 OOM 快速失败并由编排层重启，也不要让请求在 swap 上抖动几分钟。

## 十、总结

- zram 是内存块设备，zswap 是 swap 前端压缩缓存，别混用；
- Java 堆换页的代价是**同步 page fault + GC 遍历**，停顿会成倍放大；
- 在线服务优先 `memory.swap.max=0`，批处理/边缘设备才考虑 zram；
- 观测看 `pswpin/pswpout`、`pgmajfault`、`smaps_rollup` 的 `Swap`；
- 所有 JVM 参数的调整，都要以 P99 和 GC 日志为准，不要凭感觉。

内存压缩是「用 CPU 换内存」的交易。想清楚你的瓶颈是 CPU 还是内存，再决定要不要做这笔买卖。
