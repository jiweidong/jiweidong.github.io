---
title: 【Kafka 底层】FetchSession 与增量拉取深度解析：一个 FetchRequest 里到底省掉了什么
date: 2026-12-16 08:00:00
tags:
  - Kafka
  - 中间件
  - 源码
  - 网络协议
  - Java
categories:
  - 中间件
author: 东哥
---

# 【Kafka 底层】FetchSession 与增量拉取深度解析

## 前言

先看一个不太直观的现象：一个消费组订阅了 2000 个分区，但绝大多数时间只有 20 个分区有流量，Broker 的 CPU 却不低，抓包一看，Consumer 发往 Broker 的 FetchRequest 每个都有几十 KB，而且大多数内容每次都一样。

原因在于：**Fetch 请求是「无状态」的**。消费端每次拉取，都要把「我要拉哪些分区、每个分区拉到哪个 offset、leader epoch 是多少、每个分区最多给多少字节」全部重发一遍。分区一多，这些元数据本身就成了负担。

Kafka 1.1 引入的 **KIP-227（增量 Fetch）** 就是为解决这个问题：给 Fetch 协议加了会话（session），第一次全量协商，之后只发变化的部分。

这篇拆四件事：请求里到底装了什么、session_id/epoch 的状态机、Broker 端缓存怎么淘汰、以及为什么你的增量拉取会被「打回原形」。

## 一、一个 FetchRequest 有多重

Fetch 请求（v7 以后）的顶层字段大致是：

| 字段 | 作用 |
| --- | --- |
| `replica_id` | 普通消费者是 -1，follower 副本是 broker id |
| `max_wait_ms` | 长轮询等待时间（`fetch.max.wait.ms`） |
| `min_bytes` | 攒够多少字节就返回 |
| `max_bytes` | 整个响应的上限（`fetch.max.bytes`） |
| `isolation_level` | 读已提交 / 未提交 |
| `session_id` | 增量会话 id，0 表示无会话 |
| `session_epoch` | 会话代数，0 表示请求新建，-1 表示关闭 |
| `topics[]` | 每个分区一项：`partition`、`current_leader_epoch`、`fetch_offset`、`log_start_offset`、`partition_max_bytes` |
| `forgotten_topics_data[]` | 通知 Broker 从会话里删掉这些分区 |
| `rack_id` | 机架感知（KIP-392） |

注意 `topics[]` 里**每个分区都重复携带 topic 名字**（早期版本如此），并且每个分区至少十几个字节的 offset/epoch/bytes 字段。算一笔账：

- 500 个分区 × 每分区约 60 字节 = 30KB；
- `fetch.max.wait.ms=500`，有空数据时 2 次/秒，有数据时可能 10 次/秒；
- 单消费者 300KB/s，200 个消费者实例就是 **60MB/s** 的纯协议开销。

更关键的是 Broker 侧：每个请求都要反序列化、遍历 500 个分区、逐个校验 leader epoch、更新 fetch 状态。**数据没多少，元数据把 CPU 吃掉了**。

## 二、session_id 与 session_epoch 的状态机

协议只加了两个字段，但语义要严格对齐：

| `session_id` | `session_epoch` | 含义 |
| --- | --- | --- |
| 0 | 0 | 首次请求 / 要求重建会话（full fetch） |
| 非 0 | ≥ 1 | 增量请求（incremental fetch） |
| 非 0 | -1 | 关闭并删除该会话（`FINAL_EPOCH`） |
| 0 | -1 | 兼容老版本的 legacy 请求，不使用会话 |

源码里的常量很直白（`FetchMetadata`）：

```java
public static final int INVALID_SESSION_ID = 0;
public static final int INITIAL_EPOCH = 0;   // 请求新建会话
public static final int FINAL_EPOCH = -1;    // 请求关闭会话
```

执行流程：

1. Consumer 第一次向某个 Broker 发 Fetch：`session_id=0, epoch=0`，带全部需要拉取的分区；
2. Broker 创建 `FetchSession`，返回一个随机正整数 `session_id`（`ThreadLocalRandom.nextInt(1, Integer.MAX_VALUE)`，并避开已存在的 id），响应头里带回；
3. Consumer 记住 id，下一次请求 `session_id=id, epoch=1`，只带**状态发生变化的分区**（offset 前进、新分配、出错等），外加 `forgotten_topics_data` 声明不再需要的分区；
4. Broker 校验 epoch 是否等于「上次请求的 epoch + 1」，通过后返回**只包含有数据/有错误的分区**的响应；
5. 每次请求 epoch 自增，`Integer.MAX_VALUE` 之后回绕到 1（不是 0，0 是「重建」语义）。

错误码只有两个，但决定了成败：

- `FETCH_SESSION_ID_NOT_FOUND (70)`：会话不存在（被淘汰、Broker 重启）；
- `INVALID_FETCH_SESSION_EPOCH (71)`：epoch 对不上（请求乱序、重试复用旧 epoch）。

这两种情况下，Consumer 的 `FetchSessionHandler` 会把本地状态清空，下一次发 `session_id=0, epoch=0` 的全量请求。**所以增量拉取本质上是「尽力而为的性能优化」，丢了会话不会丢数据，也不会影响正确性**——offset 始终由 Consumer 自己维护。

`forgotten_topics_data` 很容易被忽略：消费者 rebalance 后若某些分区不在自己的分配里了，它必须显式告诉 Broker 把这些分区从会话缓存里删掉，否则 Broker 会继续保留并可能在响应里带回来，既浪费内存也可能让客户端状态错乱。优雅关闭时则会发 `epoch=-1` 主动释放。

## 三、Broker 端：FetchSessionCache 的三棵树

Broker 端的会话缓存在 `FetchSessionCache` 里，默认容量来自：

```properties
max.incremental.fetch.session.cache.slots=1000   # Kafka 默认 1000
```

缓存内部维护三个结构：

- `sessions: HashMap<Int, FetchSession>` —— 主索引；
- `lastUsed: TreeMap<LastUsedKey, FetchSession>` —— 按「最后使用时间」排序，用于找最老的会话；
- `evictableByAll` / `evictableByPrivileged` —— 按 `EvictableKey(privileged, cachedSize, id)` 排序的可淘汰集合。

淘汰规则（源码注释里写得很清楚），新会话 A 可以挤掉已有会话 B，当且仅当：

1. **A 是特权会话，B 不是**（`privileged` 维度，比如内部/副本类拉取的保护位）；
2. **B 已经「stale」**：`now - lastUsed > evictionMs`，即空闲超时；
3. **A 缓存的分区数比 B 多，且 B 不是刚创建**——大客户端的会话比小客户端的更值得保留。

如果缓存满、又没有可淘汰对象，`maybeCreateSession` 返回 `INVALID_SESSION_ID`，**响应里的 `session_id=0` 不是错误**，只是告诉客户端「这次没建会话，你下次继续全量吧」。这个细节在生产里非常容易漏看：客户端不会打 ERROR 日志，但网络流量和 Broker 反序列化开销已经上去了。

三个 JMX 指标（`kafka.server:type=FetchSession`）就是为这件事准备的：

| 指标 | 含义 | 健康状态 |
| --- | --- | --- |
| `NumIncrementalFetchSessions` | 当前缓存会话数 | 应接近「连向本 Broker 的消费者实例数」 |
| `NumIncrementalFetchPartitionsCached` | 缓存的分区条目总数 | ≈ 会话数 × 平均分区数 |
| `IncrementalFetchSessionEvictionsPerSec` | 每秒淘汰数 | 持续 > 0 就要查 |

这里有一个非常实用的容量换算：

> **会话是「每个 Consumer 实例 × 每个 Broker」一个**，不是每个分区一个。

一个 500 分区的 topic，3 个 Broker，200 个 Consumer 实例：每个 Broker 上大约有 200 个会话（因为每个 Consumer 都会向所有 leader 分区所在的 Broker 拉取），总分区条目 = 200 × 500/3 ≈ 3.3 万。1000 个槽位在这个规模下够用；但若 Consumer 扩到 1500 个，每个 Broker 都要建 1500 个会话，**默认 1000 个槽位必然不足**，于是开始淘汰、全量、重建、再淘汰。

## 四、增量到底省了什么

不要以为增量请求「一个分区都不带」。实际是：

- **请求侧**：只带状态变化的分区。活跃分区的 `fetch_offset` 每轮都变，所以它们每次都在；真正省下的是**空闲分区**和不变的分区元数据（leader epoch、log start offset、分区上限字节数）。新版本还会用 topic id 替代 topic 名字（`usesTopicIds`），进一步压缩。
- **响应侧**：只返回有数据或有错误的分区；没变化的分区直接省略，由客户端保留上次状态。

所以收益高度依赖负载形态：

| 场景 | 全量 Fetch | 增量 Fetch | 收益 |
| --- | --- | --- | --- |
| 2000 分区，20 个活跃 | 每轮 2000 项 | 每轮约 20 项 | 99% 元数据省掉 |
| 2000 分区，全部活跃 | 每轮 2000 项 | 每轮 2000 项（offset 都变） | 主要省 topic 名与固定字段 |
| 50 分区，全部活跃 | 每轮 50 项 | 每轮 50 项 | 收益很小，甚至多一层 epoch 校验 |
| 大量消费者频繁建连 | 每轮全量 | 会话建不起来时退化为全量 | 负收益（多一次尝试） |

这也解释了为什么小规模应用体感不到差别，而大规模多分区消费组能明显看到 Broker 的网络出方向和 CPU 下降。

## 五、观测：用 Java 读 FetchSession 指标

Broker 的 JMX 指标可以直接用 Java 抓。下面这个工具用 JMXConnector 连到 Broker，把所有 `type=FetchSession` 的 MBean 打出来：

```java
import javax.management.*;
import javax.management.remote.*;
import java.util.*;

public class FetchSessionMetrics {
    public static void main(String[] args) throws Exception {
        JMXServiceURL url = new JMXServiceURL("service:jmx:rmi:///jndi/rmi://broker1:9999/jmxrmi");
        try (JMXConnector conn = JMXConnectorFactory.connect(url)) {
            MBeanServerConnection mbs = conn.getMBeanServerConnection();
            ObjectName pattern = new ObjectName("kafka.server:type=FetchSession,*");
            for (ObjectName name : mbs.queryNames(pattern, null)) {
                System.out.println("== " + name);
                for (MBeanAttributeInfo attr : mbs.getMBeanInfo(name).getAttributes()) {
                    String n = attr.getName();
                    if (n.startsWith("Num") || n.contains("Eviction")) {
                        System.out.printf("   %s = %s%n", n, mbs.getAttribute(name, n));
                    }
                }
            }
        }
    }
}
```

客户端侧则把日志级别调到 DEBUG 观察 `org.apache.kafka.clients.FetchSessionHandler`，能看到每个节点的 sessionId/epoch 以及「incremental fetch failed, retrying with full fetch」这类记录。Broker 侧对应 `kafka.server.FetchSession` / `FetchManager`。

一个判断技巧：如果 `NumIncrementalFetchSessions` 远小于「Consumer 实例数」，而 `IncrementalFetchSessionEvictionsPerSec` 持续大于 0，基本可以断定是槽位不够或者有大量短生命周期消费者（频繁重启、rebalance 风暴）在冲刷会话。

## 六、五个真实坑

**坑 1：为了「优化」把 slots 调到 100000。** 会话不是零成本的：每个缓存分区是一个 `CachedPartition` 对象，还带着上次响应的状态。10 万会话 × 500 分区 = 5000 万个对象，堆内存可以直接把 Broker 打爆，GC 停顿比省下的 CPU 更贵。合理做法是按「Consumer 实例数 × 1.2」估算，配合分区数看总条目数。

**坑 2：只看 `NumIncrementalFetchSessions`，不看客户端实例数。** 这个指标掉到 0 时很多人以为「没会话就是没问题」，其实可能是所有请求都被降级成了全量。应该用「Broker 侧会话数 / 预期消费者数」做覆盖率监控。

**坑 3：Broker 滚动重启后的全量风暴。** 重启后所有 session 丢失，所有 Consumer 的下一轮请求都是全量。大集群里这会叠加成重启瞬间的 CPU/网络尖峰，甚至触发重新拉取超时。滚动重启要控制节奏，重启窗口别和业务高峰重叠。

**坑 4：把 FetchSession 当成「消费进度服务端存储」。** 不是。会话里存的是「这次要拉哪些分区、上次响应发了什么」的编码状态，不是 committed offset。Consumer 崩溃重启后，offset 依然来自 `__consumer_offsets`，会话丢了最多多一次全量。

**坑 5：和 KIP-848 的 group epoch 搞混。** `session_epoch` 是 **Fetch 协议**的会话代数，跟消费组的 member epoch、`group.instance.id` 完全无关。KIP-848 换的是组协调协议，FetchSession 这一层没变。

## 七、面试追问

**Q1：增量 Fetch 为什么还需要 `current_leader_epoch`？**
因为分区可能换过 leader，旧 leader 上有数据但新 leader 的 log start offset 不同。客户端带上自己知道的 leader epoch，Broker 可以判断是否需要返回 `FENCED_LEADER_EPOCH` / `UNKNOWN_LEADER_EPOCH`，触发元数据刷新。这是 KIP-320 的内容，和增量会话正交。

**Q2：如果增量请求里某个分区的 offset 超出范围会怎样？**
会话仍然有效，Broker 在响应里只返回那个分区的错误码（如 `OFFSET_OUT_OF_RANGE`），其他分区正常。客户端处理错误、重置 offset 后，下一次增量请求会带上修正后的分区状态。

**Q3：既然 `session_id` 是 Broker 随机生成的，会冲突吗？**
生成时会查 `sessions.contains(id)` 并避开 0，是 Broker 进程内唯一的正整数；Broker 重启后全部重新生成，不需要全局唯一。

**Q4：为什么不用 HTTP/2 那种头部压缩（HPACK）思路？**
Kafka 协议是自定义二进制协议，没有通用头部压缩层；增量会话是针对 Fetch 语义定制的「只发 diff」，比通用压缩更省，也更容易做状态一致性校验（epoch）。

**Q5：怎么证明增量拉取真的生效了？**
两个证据链：Broker 侧 `NumIncrementalFetchSessions` 与消费者实例数对齐、`IncrementalFetchSessionEvictionsPerSec` 为 0；客户端 DEBUG 日志里每轮请求都带相同的非零 `session_id` 且 epoch 递增。抓包对比请求字节数只能作为辅助，因为活跃分区本来就要带。

## 总结

- Fetch 请求的固定元数据开销随分区数和消费者数放大，这是 KIP-227 的出发点；
- `session_id` + `session_epoch` 构成一个「可丢弃的编码优化」，用 epoch 严格校验顺序；
- Broker 端默认 1000 个会话槽，按「每 Consumer 每 Broker 一个」消耗，不是按分区；
- 增量省的是空闲分区和固定元数据，全活跃场景收益有限；
- 监控三件套：会话数覆盖率、缓存分区数、淘汰速率；调 slots 前先算内存。

下次看到多分区消费组的 Broker CPU 高，别急着升级机器，先看一眼 `IncrementalFetchSessionEvictionsPerSec`——也许你的增量会话一直在被自己的消费者数量挤掉。
