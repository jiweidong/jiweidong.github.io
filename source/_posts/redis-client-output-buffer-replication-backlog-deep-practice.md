---
title: 【Redis 实战】客户端输出缓冲区与复制积压深度实战：一个慢消费者如何打爆整个实例
date: 2026-12-26 08:00:00
tags:
  - Java
  - Redis
  - 运维
  - 复制
  - 输出缓冲区
  - 背压
  - 面试
categories:
  - 缓存
  - 生产实践
author: 东哥
---

# 【Redis 实战】客户端输出缓冲区与复制积压深度实战

## 前言

Redis 的内存问题，大家第一反应是 key 太多、bigkey、没设过期。但线上还有一类更隐蔽的内存暴涨：**key 一个没多，内存却几分钟涨到几个 G，最后被 OOM killer 干掉**。查 `INFO memory`，`used_memory` 里 `mem_clients_normal` 或 `mem_clients_slaves` 占了绝大部分；再查 `CLIENT LIST`，某个连接的 `omem` 是几百 MB。

这就是**客户端输出缓冲区**（client output buffer）。它的本质是：Redis 是单线程的，命令执行完必须先把响应写进内存里的缓冲区，再交给 socket 慢慢发。**只要消费端读得慢，缓冲区就会无上限地长**——直到撞上 `client-output-buffer-limit` 的硬限被踢掉，或者先一步把实例内存打满。

另一条经常同时出问题的线是**复制积压缓冲区**（repl-backlog）。从库闪断 30 秒，主库写得很猛，backlog 环被覆盖，从库重连只能全量同步；全量同步期间从库的输出缓冲区又堆积，触发 replica 类硬限，从库再次断开——于是出现经典的「**全量同步死循环**」：主库反复 fork、内存翻倍、磁盘 IO 打满。

这篇把这两块内存讲透：三类输出缓冲区怎么分类、三个参数什么语义、backlog 怎么算容量、Java 侧怎么观测和治理，以及一个把 pub/sub 换成 Stream 的真实改造。

---

## 一、先搞清楚：Redis 有三类输出缓冲区

`client-output-buffer-limit` 不是一组参数，而是**三组**，按客户端类型分别生效：

```
client-output-buffer-limit normal 0 0 0
client-output-buffer-limit replica 256mb 64mb 60
client-output-buffer-limit pubsub 32mb 8mb 60
```

对应三个类别，判定顺序大概是：

| 类别 | 判定条件 | 默认值（hard soft soft-seconds） | 典型场景 |
|---|---|---|---|
| replica | 连接带 `CLIENT_SLAVE` 标志（从库复制连接） | 256mb / 64mb / 60s | 全量同步、增量传播 |
| pubsub | 处于订阅状态的客户端（有 channel/pattern 订阅） | 32mb / 8mb / 60s | 频道广播、配置推送 |
| normal | 其余所有普通连接 | 0 / 0 / 0（不限制） | 业务读写、Lua、管道 |

三个数字的语义要逐字理解：

- **hard limit**：缓冲区一旦超过，**立即** `CLIENT KILL`，不等；
- **soft limit**：缓冲区超过它，**并且持续超过 soft-seconds 秒**，才断开。它是一个「允许短时冲高」的宽限；
- **0**：表示该类不限制。normal 默认不限，是因为普通请求的响应大小通常由请求自身决定，Redis 认为「客户端发多大请求，就该收回多大响应」；
- 硬限优先于软限；如果 hard 设成 0 而 soft 非 0，则只按软限判定。

> 一个容易忽略的点：`MONITOR` 的客户端属于 normal 类。如果你在线上开了 `MONITOR`，每一条命令的文本都会写进它的输出缓冲区，而 normal 默认不限——**这是能把主库内存打满的操作之一**。生产排障请用 `CLIENT LIST`/`CLIENT INFO` 或审计代理，不要长时间挂 `MONITOR`。

---

## 二、缓冲区到底长什么样

Redis 客户端结构里与输出相关的核心字段只有几个，理解它们就能读懂 `CLIENT LIST`：

| 字段 | 含义 |
|---|---|
| `omem` | 输出缓冲区占用的内存字节数（含固定缓冲与 reply list） |
| `obl` | 输出缓冲区的总长度（字节） |
| `oll` | reply list 的节点数量（链表对象数） |
| `qbuf` | 输入查询缓冲区长度 |
| `qbuf-free` | 输入缓冲区剩余空间 |

实现上是「**固定 16KB 的静态回复缓冲** + **不定长的 reply list 链表**」：小响应直接写进 `buf[16KB]`，写不下就转成链表节点挂到 `reply` 链表上，每个节点带一个 16KB 左右的缓冲块。所以 `omem` 会以「块」为单位跳变，`oll` 就是链路长度——`oll` 涨到几万说明消费者的 socket 基本没在读取。

内存记账方面：

- `INFO memory` 的 `mem_clients_normal` / `mem_clients_slaves` 是这两类客户端的输入输出缓冲总和；
- `mem_replication_backlog` 单独统计复制积压环；
- 这些都属于 `used_memory`，也就是**会被 `maxmemory` 计入**。所以输出缓冲区膨胀不仅会 OOM，还可能触发淘汰逻辑把正常业务 key 淘汰掉——明明是客户端慢，死的是缓存命中率，这类故障很迷惑人。

---

## 三、为什么会堆积：背压缺失的四种典型场景

### 1. pub/sub 的慢消费者

pub/sub 是「**推模型**」，Redis 不会等消费者确认，也不会为每个消费者做流控。消费者只要卡一下（GC 停顿、网络抖动、下游阻塞），订阅端缓冲区就会持续吸收广播消息。

更危险的是**扇出**：1000 个订阅者，每条消息广播 1000 次，生产者 QPS 1000 就相当于 100 万次写缓冲。某个订阅者掉线前，可能已经堆了几十 MB。

### 2. 从库复制连接

主库把写命令传播给从库，走的是同一套输出缓冲机制。从库如果正在做：

- 全量同步的 RDB 传输（磁盘/网络慢）；
- 加载 RDB（`loading` 期间无法处理主库命令，但主库仍在发）；
- `SLOW` 的 apply（大事务、`WAIT` 阻塞、`fsync` 慢盘）；

主库侧 replica 缓冲区就会涨。一旦触发 `256mb` 硬限，主库会主动断开这个从库。从库重连后，如果 offset 还在 backlog 覆盖范围内，可以 `PSYNC` 增量；否则只能 `sync_full` 全量。

### 3. 大响应 + 慢网卡

`KEYS *`、`HGETALL` 一个百万字段的 hash、`LRANGE` 全量、`ZRANGE` 大范围，这些命令本身就会生成一个大响应。命令执行阶段就把响应一次性拼进缓冲区，如果客户端 TCP 窗口很小，缓冲区就长时间占着。

**这类问题在命令执行时就已经发生**，限流和超时都救不了——只能从源头避免大响应，或者用 `SCAN`/`HSCAN` 分批。

### 4. 管道积压

客户端一次塞十万条命令（pipeline），Redis 依次执行并写回响应。如果客户端不读 socket，只发请求，`qbuf` 会涨，输出缓冲区也会涨。Java 侧 `Jedis` 的 `pipeline` 如果忘记 `sync()`，就属于这一类。

---

## 四、复制积压缓冲区：决定「闪断后是增量还是全量」

`repl-backlog-size` 默认 1MB，是一个**环形字节数组**，主库把最近的写命令流写进去。从库记录自己「已经收到并应用到的偏移」（`master_repl_offset` / `slave_repl_offset`）。重连时：

- 从库上报 offset 仍在 backlog 覆盖范围内 → `PSYNC` 返回 `CONTINUE`，只补差值；
- 已被覆盖 → `PSYNC` 返回 `FULLRESYNC`，进入全量同步。

容量怎么算？给一个能直接套的公式：

```
backlog >= 写入速率(byte/s) × 可容忍断连时长(s) × 2 (安全系数)
```

比如主库写入 20MB/s（含协议开销，一般按 `instantaneous_input_kbps`/`total_net_input_bytes` 的斜率估），希望容忍 60 秒断连：

```
20MB/s × 60s × 2 = 2.4GB
```

这时 `repl-backlog-size` 1MB 完全是摆设——**任何一次超过几十毫秒的网络抖动都会退化成全量同步**。

但 backlog 不是越大越好：它是常驻内存（`mem_replication_backlog`），2.4GB 的 backlog 就是 2.4GB 的内存成本。工程上更推荐的做法是：

1. 先量清楚「真实断连分布」（P99 断连时长），不要拍脑袋；
2. 先降低断连时长（排除慢盘、慢 apply、网络抖动、GC 停顿）；
3. 把 backlog 设到「覆盖 P99 断连」，而不是覆盖最坏情况；
4. 用 `repl-backlog-ttl`（默认 3600 秒）在无从库时回收——但注意：无从库时 backlog 释放，从库回来必然全量。

相关观测字段在 `INFO replication`：

| 字段 | 用途 |
|---|---|
| `master_link_status` | 从库视角，`up`/`down` |
| `master_sync_in_progress` | 是否正在全量同步 |
| `slave_repl_offset` / `master_repl_offset` | 差多少字节 |
| `repl_backlog_active` / `repl_backlog_first_byte_offset` / `repl_backlog_histlen` | backlog 是否生效、覆盖区间 |
| `sync_full` / `sync_partial_ok` / `sync_partial_err` | **`INFO stats` 里的三个累计计数器，最关键** |

`sync_full` 持续增长、`sync_partial_ok` 不涨，就说明「全量同步死循环」正在发生。

---

## 五、一个真实案例：pub/sub 消费者被 GC 卡住，主库内存 6GB

某消息中心用 Redis pub/sub 做配置广播，30 个消费端订阅。某天下午主库内存从 800MB 涨到 6GB，业务开始出现 `OOM command not allowed when used memory > 'maxmemory'`。

排查过程：

1. `INFO memory`：`used_memory` 6.1GB，`mem_clients_normal` 4.8GB、`mem_clients_slaves` 200MB——罪魁是 normal 类，不是从库；
2. `CLIENT LIST` 排序 `omem`：一个连接 `omem=3.9GB`、`oll=28万`，`cmd=subscribe`（注意：**订阅客户端的 `cmd` 字段仍显示 subscribe，但分类标志是 pubsub**）；
3. 问业务：该消费端是 Java 服务，刚上线一个批量配置解析逻辑，Full GC 8~12 秒；
4. 结论：**广播消息在 GC 停顿期间堆积**；由于该订阅连接被标记为 pubsub 类，硬限 32MB 早该踢掉它——但他们的配置被改成了 `pubsub 0 0 0`（有人为了「避免订阅被断开」把限制关了）；
5. 于是缓冲区无上限增长，直到打满 `maxmemory`。

处置：

- 先 `CLIENT KILL ID <id>` 踢掉该连接，内存立刻回落；
- 把 `pubsub` 限制恢复为 `64mb 16mb 30`——**限流的目的不是保护消费者，而是保护 Redis 自己**；
- 更根本的：把「配置广播」改成 **Redis Streams + consumer group**，消费端用 `XREADGROUP` 拉模式，配合 `XAUTOCLAIM` 处理失败重投。推变拉，Redis 侧不再为慢消费者缓冲。

改造后的关键配置（Stream 侧）：

```
XADD config:events MAXLEN ~ 10000 * type update payload ...
XGROUP CREATE config:events cfg-consumers $ MKSTREAM
```

Java（Lettuce）侧用 `XREADGROUP GROUP cfg-consumers c1 COUNT 100 BLOCK 2000 STREAMS config:events >`，处理完 `XACK`。这样即使消费端挂 5 分钟，Redis 也只保留 `MAXLEN` 条，不会为每个消费者单独堆内存。

> 注意：Streams 也不是「默认安全」。`XPENDING` 无限增长同样会占内存，必须有 `XAUTOCLAIM` + 死信策略 + `MAXLEN`。

---

## 六、Java 侧观测与治理

### 6.1 采集三个 INFO 段

```java
public record RedisBufferSnapshot(
        long usedMemory, long clientsNormal, long clientsSlaves, long replBacklog,
        long connectedSlaves, long replBacklogHistlen,
        long syncFull, long syncPartialOk, long syncPartialErr,
        long blockedClients) {}

public RedisBufferSnapshot collect(LettuceConnectionFactory factory) {
    try (RedisConnection c = factory.getConnection()) {
        Properties mem = c.serverCommands().info("memory");
        Properties repl = c.serverCommands().info("replication");
        Properties stats = c.serverCommands().info("stats");
        return new RedisBufferSnapshot(
            num(mem, "used_memory"),
            num(mem, "mem_clients_normal"),
            num(mem, "mem_clients_slaves"),
            num(mem, "mem_replication_backlog"),
            num(repl, "connected_slaves"),
            num(repl, "repl_backlog_histlen"),
            num(stats, "sync_full"),
            num(stats, "sync_partial_ok"),
            num(stats, "sync_partial_err"),
            num(repl, "blocked_clients"));
    }
}

private static long num(Properties p, String k) {
    String v = p.getProperty(k);
    return v == null ? 0L : Long.parseLong(v.trim());
}
```

### 6.2 指标怎么设阈值

| 指标 | 建议 | 说明 |
|---|---|---|
| `mem_clients_normal / used_memory` | > 30% 告警 | 先看 `CLIENT LIST omem` 排序 |
| `mem_clients_slaves / used_memory` | > 20% 告警 | 结合 `master_sync_in_progress` |
| `mem_replication_backlog` | 与容量规划对齐 | 别让它偷偷吃掉一半内存 |
| `sync_full` 增量 | > 0 且 `sync_partial_ok` 不涨 | 全量同步死循环信号 |
| `blocked_clients` 突增 | 排查 `BLPOP`/`WAIT`/`XREAD BLOCK` | 阻塞客户端也会占连接 |

### 6.3 别用「关闭限制」解决问题

最常见的错误处置是「把 limit 改成 0，先别断」。这等于把「可控的连接级故障」升级成「实例级 OOM」。正确顺序永远是：

1. **定位是哪个客户端**：`CLIENT LIST` 按 `omem` 排序；
2. **确认它慢在哪**：GC、网络、下游、还是自己就是个大响应；
3. **该断就断**：让客户端重连/退避，而不是让 Redis 内存无上限；
4. **推模型改拉模型**：pub/sub → Streams；广播 → 主动拉取；
5. **复制侧**：调 backlog、调 replica buffer、查慢盘，而不是无限放大 256mb。

---

## 七、参数速查与生产配置建议

```conf
# 缓冲区上限：宁可断连接，不可撑爆实例
client-output-buffer-limit normal 256mb 64mb 60
client-output-buffer-limit replica 512mb 128mb 60
client-output-buffer-limit pubsub 64mb 16mb 30

# 复制积压：按「P99 断连时长 × 写入速率 × 2」估
repl-backlog-size 512mb
repl-backlog-ttl 3600

# 全量同步期间的超时与无盘同步
repl-timeout 60
repl-diskless-sync yes
repl-diskless-sync-delay 5
```

几个注意点：

- `normal` 线上建议设 soft/hard：不是业务响应不该有大对象，而是**你一定会有**（大 key、`KEYS`、误操作）；
- `replica` 的 hard 要比「单个 RDB 文件大小 + 期间增量」留余量，但不要超过实例内存的 30%；
- `repl-diskless-sync yes` 省掉了「子进程写 RDB → 从库读磁盘」，但会占网络带宽，且延迟 5 秒是有意的（等更多从库一起同步，避免重复 fork）；
- 改 `repl-backlog-size` 是**动态生效**的（`CONFIG SET`），但已有从库的 offset 逻辑不变，按新下限重新计算即可；缩小时要小心当前 histlen。

---

## 八、面试追问

**Q1：`client-output-buffer-limit` 三个数字分别是什么？软限和硬限同时存在时怎么判定？**
硬限（字节）、软限（字节）、软限持续秒数。硬限触发立即断开；软限要连续超限达到秒数才断开；0 表示不限制。判断顺序是先硬后软。

**Q2：为什么 normal 默认是 0/0/0？这样不会 OOM 吗？**
默认假设普通客户端的响应大小由请求决定，且有请求就有响应消费；但这是历史默认，现实中有 `MONITOR`、大 key、慢客户端。生产上建议显式设置，靠硬限保底。

**Q3：`omem` 和 `mem_clients_normal` 是什么关系？**
`omem` 是单个连接的输出缓冲；`mem_clients_normal` 是所有 normal 类客户端**输入+输出**缓冲的总和（含结构体开销），不是 simple sum，但量级对应。

**Q4：从库一直全量同步，怎么排查？**
看 `INFO stats` 的 `sync_full` 是否在涨、`sync_partial_err` 是否在涨；看 `INFO replication` 的 `master_repl_offset - slave_repl_offset` 与 `repl_backlog_histlen` 比较——差值超过覆盖区间就只能全量。再看 replica 输出缓冲区是否触限、主库是否 fork 频繁、从库 `loading` 耗时、网络往返。

**Q5：pub/sub 和 Streams 背压上的本质区别？**
pub/sub 是 fire-and-forget 推模型，Redis 为每个订阅者的 socket 缓冲，慢消费者只能被断开；Streams 是拉模型，数据存一份，消费进度由 consumer group 维护，服务端不按消费者复制缓冲（但 PEL 会累积）。

**Q6：输出缓冲区爆了会导致数据丢失吗？**
会丢「响应」，不会丢「已执行的写」。比如写命令已经执行成功，但响应回到客户端前连接被踢，客户端会以为失败——所以**写操作必须幂等**（业务幂等键），这是缓冲区别限失败后的必然要求。

---

## 九、小结

- 输出缓冲区是「Redis 替慢客户端背的债」，三类（normal/replica/pubsub）三套限额；
- 复制积压环决定「断连后是增量还是全量」，容量按写入速率 × P99 断连 × 2 估；
- 线上一定要给 normal/pubsub 设限，`MONITOR` 不能长时间挂；
- 慢消费者要从推模型改拉模型（Streams），而不是把限制关掉；
- 观测三件套：`INFO memory` 的三个 mem 字段、`CLIENT LIST` 的 `omem/oll`、`INFO stats` 的 `sync_full`。

下一次遇到「key 没涨、内存涨」，先别怀疑大 key，看看是不是有个客户端正在默默地把你的 Redis 当成它的缓冲区。
