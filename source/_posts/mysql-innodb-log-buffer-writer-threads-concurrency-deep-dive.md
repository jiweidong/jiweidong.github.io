---
title: 【MySQL 底层】redo log buffer 并发写入深度解析：环形缓冲、无锁登记与 innodb_log_writer_threads
date: 2026-12-19 08:00:00
tags:
  - MySQL
  - InnoDB
  - redo log
  - 并发
  - 性能优化
  - 面试
categories:
  - MySQL
  - 数据库底层
author: 东哥
---

# 【MySQL 底层】redo log buffer 并发写入深度解析

## 面试官：log buffer 默认才 64MB，几千个并发事务同时写，为什么不是瓶颈？

很多人对 redo log 的印象停留在三句话：WAL、顺序写、提交时 fsync。再往下问一层就卡住了：

1. redo 是先写内存里的 log buffer，再落到磁盘上的 redo 文件。**那多个事务同时写 log buffer，要不要加锁？**
2. 如果 log buffer 满了，事务会怎么样？等待的指标叫什么？
3. `innodb_log_writer_threads` 是干什么的？为什么官方说高并发开着好、低并发关了反而好？
4. `innodb_log_buffer_size` 调大，提交是不是就快了？

这四个问题串起来，就是 InnoDB redo 写入路径的核心。先说结论：**log buffer 解决的是"攒"的问题，不解决"刷"的问题**。提交延迟的大头通常是 fsync 和 checkpoint 推进，而不是把日志拷进内存。把这两件事混在一起，参数就会调反。

> 边界说明：redo 文件的磁盘布局、32 个文件、`innodb_redo_log_capacity` 的扩缩容，在另一篇 redo 空间治理里已经拆过；组提交与两阶段提交在组提交那篇里也讲过。本篇只盯住**内存里的 log buffer 如何被并发写入、如何被写出、以及卡住时该看什么**。

---

## 一、先把三个"名字很像"的东西分开

| 名称 | 在哪里 | 作用 | 典型参数/指标 |
|---|---|---|---|
| log buffer | 内存（mysqld 进程堆） | 暂存还没写进 redo 文件的日志 | `innodb_log_buffer_size`、`Innodb_log_waits` |
| redo log files | 磁盘（`#innodb_redo`） | 持久化 redo，崩溃恢复的依据 | `innodb_redo_log_capacity`、`Innodb_os_log_written` |
| OS page cache | 操作系统 | 承接 write，再由 fsync 落盘 | `Innodb_os_log_fsyncs`、`Innodb_os_log_pending_fsyncs` |

一次提交的路径大致是：

```
事务修改数据
  → 生成 redo 记录（mtr）
  → 拷进 log buffer（内存，快）
  → 由用户线程或专用 writer 线程 write 到 redo 文件（进 OS cache）
  → 按 innodb_flush_log_at_trx_commit 的语义 fsync（慢）
  → 返回客户端
```

关键点：**log buffer 不是 redo 文件的缓存副本，它只是"还没写出"的那一段**。一旦写到文件，这块 buffer 空间就可以复用。所以 log buffer 的容量决定的是"多大规模的事务/多高的写入速率，能攒多久不被迫写出"，而不是"提交要不要落盘"。

---

## 二、log buffer 长什么样：512 字节的块，加一条 LSN 流水线

InnoDB 的 redo 日志按 **512 字节的 log block** 组织。每个 block 有一个 12 字节的块头和 4 字节的块尾，真正的日志记录被切成片段填进去。为什么要按块切？因为 redo 是流式的，一条记录可能跨多个块，块头里要记录这条记录在本块内的起始偏移、以及这个块的编号、epoch 等信息，crash recovery 才能从任意一个块边界重新对齐。

逻辑上，log buffer 是一个**环形缓冲**，LSN（Log Sequence Number）就是"日志流里的字节偏移"。所有写入者都在一条单调递增的 LSN 上排队：

- 线程要写 redo，先根据自己的记录长度，**在环形缓冲里申请一段 LSN 区间**；
- 申请成功后有了一块属于自己的位置，把日志拷贝进去；
- 拷贝完成后，把"我已经写到哪个 LSN"登记下来；
- 负责写盘的线程根据登记信息，把连续完成的区间 write 到文件；
- 写出去之后，这段 buffer 空间才能被后续写入复用。

8.0 之后这条路径的一个重要变化是：**不再由一把大锁把"申请空间 + 拷贝 + 推进进度"全部串行化**，而是用 LSN 区间登记来解耦。源码里能看到两个关键的 link_buf（一种用数组记录区间完成情况的锁无关结构）：

- `recent_written`：记录哪些 LSN 区间已经**拷进 buffer**，写盘线程据此判断"连续可写"的边界；
- `recent_closed`：记录哪些区间已经**写出到文件**，申请空间的线程据此判断"这块 buffer 能不能复用"。

这样多个事务可以并行往不同区间拷贝，只有推进全局 LSN、判断连续区间时才需要做原子操作。高并发下，这比"所有线程抢同一把 log_sys 大锁"扩展性好得多。

> 面试里如果被追问"无锁是不是完全不用同步"，答案是：**不是无锁队列，而是区间登记 + 原子推进**。写入者之间大部分工作并行，但在"申请区间"和"推进连续完成位点"上仍然有原子操作和等待；这不等于无锁编程里的 lock-free 语义。

---

## 三、什么时候会等？两种等待要分清楚

log buffer 相关的等待至少有两种，指标和处置完全不同。

### 1. buffer 满了：`Innodb_log_waits`

`Innodb_log_waits` 的官方定义很直接：**log buffer 太小，写入前必须等它被刷出去**。环形缓冲不能覆盖还没写出的区间；如果申请空间时发现剩余空间不够，线程就必须等 `recent_closed` 往前推进。

典型场景：

- 一个大事务（一次更新几十万行）在提交前产生了大量 redo，buffer 很快填满；
- 写入速率太高，writer 线程/磁盘写出的速度跟不上产生速度；
- `innodb_log_writer_threads=OFF` 且并发很高，写出的推进本身就不够快。

注意：**大事务填满 buffer 是正常的**。一个事务的 redo 不可能被"提交"分批，事务没提交之前它的日志也得先落到某个地方；buffer 满了就只能先写文件（此时写的是 OS cache，不等于已经 fsync）。所以 `Innodb_log_waits` 高，第一反应不该是"把 buffer 加到 1GB"，而是先看是不是有大事务、以及写出链路是不是被 fsync 拖住了。

### 2. 等 fsync：不叫 log wait

当 `innodb_flush_log_at_trx_commit=1` 时，提交线程要等到自己的 LSN 已经 **fsync 到磁盘** 才能返回。这个等待发生在"等 flush"而不是"等 buffer 空间"，不会记到 `Innodb_log_waits` 里。它体现在：

- `SHOW ENGINE INNODB STATUS` 里的 `Log flushed up to` 与 `Log sequence number` 的差距；
- 提交延迟 P99、`Innodb_os_log_fsyncs` 的增量、`Innodb_os_log_pending_fsyncs`；
- 组提交的合并效果（同一批 fsync 合并多个事务）。

很多"提交慢"的故障，log buffer 根本没满，`Innodb_log_waits` 是 0，但磁盘 fsync 延迟高或者 checkpoint age 逼着频繁刷脏，提交照样慢。把这两种等待混为一谈，就会得出"加 buffer"这种无效结论。

---

## 四、`innodb_log_writer_threads`：把写盘从用户线程手里接过去

### 它解决什么问题

在关闭专用写线程时，提交线程除了拷贝日志，还要参与"把 buffer 写到文件""触发 flush"这些工作。高并发下，很多用户线程会同时去争抢写盘推进的职责，CPU 上下文切换和同步开销都不小。

`innodb_log_writer_threads=ON`（8.0.22 起默认 ON）时，InnoDB 使用**专用线程**负责：

- 把 log buffer 里的日志 write 到 redo 文件（进入 OS page cache）；
- 按照提交/刷盘请求，把 OS cache 里的数据 fsync 到磁盘。

用户线程主要做"申请区间 → 拷贝 → 登记 → 等自己的 LSN 被刷到"。工作被拆成"生产者（事务线程）"和"消费者（writer 线程）"，在高并发下减少了用户线程之间的争抢。

### 为什么低并发反而更慢

低并发时，专用线程带来的收益很小，但多了一次线程唤醒和上下文切换：事务线程把活交给 writer 线程，再等它做完，延迟反而比"自己顺手写了"更长。所以官方文档明确写了：**高并发开启，低并发关闭**。

实际判断可以看两个信号：

| 信号 | 倾向 |
|---|---|
| 并发写事务多、`Innodb_log_write_requests` 增长快、CPU 上下文切换高 | 保持 ON |
| 写入 TPS 不高（几十~几百）、延迟敏感、writer 线程经常空闲 | 可以试 OFF，观察 P99 |
| buffer 经常满、`Innodb_log_waits` 增长 | 先查大事务和磁盘，不要只盯着这个开关 |

这个参数是**全局动态**的，可以在线改，改完观察一段时间的提交延迟和 `Innodb_log_waits` 再决定。

### 和组提交的关系

组提交解决的是"多个事务的 fsync 合并成一次"，writer 线程解决的是"谁来推进 write/flush"。两者是上下游关系：writer 线程把待刷的 LSN 推进，组提交的 leader 线程决定这一批能合并多少事务。**writer 线程不是组提交的替代品**，它也不会改变 `innodb_flush_log_at_trx_commit` 的持久性语义。

---

## 五、自旋等待：等 flush 时，线程在干什么？

提交线程等自己的 LSN 被刷到，不一定要立刻睡眠。InnoDB 会让用户线程**自旋一小段时间**，因为 fsync 经常很快，睡眠再唤醒的成本可能比等几十微秒还高。但自旋不能无限持续，否则高并发下会把 CPU 烧光。

三个相关参数：

| 参数 | 默认 | 含义 |
|---|---|---|
| `innodb_log_wait_for_flush_spin_hwm` | 400 微秒 | 平均 flush 时间超过这个值，用户线程就不再自旋 |
| `innodb_log_spin_cpu_abs_lwm` | 80（单核百分比） | 进程 CPU 使用低于该值，不再自旋 |
| `innodb_log_spin_cpu_pct_hwm` | 50（总核数百分比） | 进程 CPU 使用高于该值，不再自旋 |

这几个值的意义是"**只在 flush 快且 CPU 有余量时自旋**"。在容器里要注意：`innodb_log_spin_cpu_pct_hwm` 的百分比是按进程可用的 CPU 亲和性计算的，容器 CPU quota 和宿主机核数的差异会让这个判断失真。CPU 已经被限流（cgroup throttling）时，自旋只会让事情更糟，此时应适当降低 hwm 或关闭自旋。

---

## 六、`innodb_log_buffer_size` 到底该设多大

较新版本默认 64MB（更早的版本是 16MB），动态可调，最小 1MB。

### 调大的收益

- 大事务在提交前不需要因为 buffer 满而提前写出，减少中间 write；
- 高写入速率下，写出可以按更长的批次推进，减少 `Innodb_log_waits`；
- 减少"buffer 满 → 等写出 → 事务线程被挂起"的抖动。

### 调大的代价和误区

1. **不减少 fsync 次数**。`innodb_flush_log_at_trx_commit=1` 时每个提交仍然要等一次持久化（组提交只合并同一时间窗口的提交）。buffer 变大不会让提交变成"每秒一次 fsync"。
2. **不解决 checkpoint 压力**。脏页刷不动、checkpoint age 逼近 redo 容量时，InnoDB 会主动推进 flush 和刷脏，这时瓶颈在 buffer pool 和磁盘，不在 log buffer。
3. **内存是全局一份**。它不是 per-connection，64MB 加到 256MB 对现代机器通常不是问题，但也不是"越大越好"——超大的 buffer 只会让掉电时（`innodb_flush_log_at_trx_commit=0/2`）丢失的未刷日志更多。
4. **大事务本身要治**。如果一个大事务产生几 GB redo，buffer 调到 1GB 也只是把"提前写出"推迟一点，事务仍然会长时间持锁、撑大 undo、拖慢复制。正确做法是拆批提交。

一个经验判断：**先看 `Innodb_log_waits` 的增量和事务大小分布，再看磁盘 fsync 延迟**。如果 waits 为 0，加 buffer 没有意义；如果 waits 高且伴随大事务，先拆事务；如果 waits 高、磁盘 fsync 也很慢，加 buffer 只能缓解症状，根因在 IO。

---

## 七、两个容易被忽略的写放大点

### 1. `innodb_log_write_ahead_size` 与 read-on-write

redo 是按 512 字节块写的，但操作系统/文件系统的 cache block 往往是 4KB。如果一次 write 只覆盖了某个 4KB 页的一部分，文件系统需要先把整页读进来、改一部分、再写回去，这就是 **read-on-write**。

`innodb_log_write_ahead_size` 的默认值是 8192 字节，目的就是让写入按更大的对齐块进行，避免半页写。它必须是 512 的倍数，最大不超过 `innodb_page_size`。如果底层文件系统块是 4KB，而这个值被改成了 512，就可能出现明显的写放大；反过来设得太大，也会让每次 fsync 刷更多块。

### 2. `innodb_flush_method` 与 redo 的交互

`innodb_flush_method` 影响的是**数据文件**的打开/刷盘方式（例如 `O_DIRECT` 绕过 page cache）。redo 日志的写入路径有自己的一套逻辑，不要想当然地认为"数据文件用了 O_DIRECT，redo 就一定也绕过 cache"。判断有没有 read-on-write，要看 redo 写入是否按 `innodb_log_write_ahead_size` 对齐，以及 `Innodb_os_log_written` 与 `Innodb_os_log_fsyncs` 的比例是否符合预期。

---

## 八、线上怎么观测：三条命令 + 一段 Java

### 1. 状态变量

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_log%';
SHOW GLOBAL STATUS LIKE 'Innodb_os_log%';
```

重点看：

- `Innodb_log_waits`：buffer 满等待次数（重点看**每秒增量**，不是总量）；
- `Innodb_log_write_requests`：写请求数；
- `Innodb_log_writes`：物理写次数；
- `Innodb_os_log_fsyncs`：fsync 次数；
- `Innodb_os_log_pending_fsyncs`：挂起的 fsync 数；
- `Innodb_os_log_written`：写入字节数。

### 2. `SHOW ENGINE INNODB STATUS` 的 LOG 段

```text
Log sequence number          123456789
Log buffer assigned up to    123456789
Log buffer completed up to   123456789
Log written up to            123456789
Log flushed up to            123456789
Added dirty pages up to      ...
Pages flushed up to          ...
Last checkpoint at           120000000
```

这里最有价值的是 **`Log sequence number - Last checkpoint at`**，也就是 checkpoint age（单位是字节）。它接近 `innodb_redo_log_capacity` 时，InnoDB 会被迫更积极地刷脏和推进 checkpoint，表现为提交抖动、写入变慢。这是"log buffer 看起来没满，但写入就是慢"的常见原因。

### 3. Java 侧采集

用 JDBC 定期抓状态变量，算增量，而不是直接把累计值丢给监控：

```java
@Component
public class RedoLogMetrics {
    private final DataSource dataSource;
    private final MeterRegistry meterRegistry;
    private final AtomicReference<Map<String, Long>> last = new AtomicReference<>(Map.of());

    public RedoLogMetrics(DataSource dataSource, MeterRegistry meterRegistry) {
        this.dataSource = dataSource;
        this.meterRegistry = meterRegistry;
    }

    @Scheduled(fixedDelay = 15_000)
    public void collect() {
        Map<String, Long> now = new HashMap<>();
        String sql = "SHOW GLOBAL STATUS WHERE Variable_name IN "
                + "('Innodb_log_waits','Innodb_log_write_requests','Innodb_log_writes',"
                + "'Innodb_os_log_fsyncs','Innodb_os_log_written')";
        try (Connection c = dataSource.getConnection();
             Statement st = c.createStatement();
             ResultSet rs = st.executeQuery(sql)) {
            while (rs.next()) {
                now.put(rs.getString(1), Long.parseLong(rs.getString(2)));
            }
        } catch (SQLException e) {
            // 采集失败不要影响业务，打点即可
            return;
        }

        Map<String, Long> prev = last.getAndSet(now);
        if (prev.isEmpty()) return;

        long waitsDelta = now.getOrDefault("Innodb_log_waits", 0L)
                        - prev.getOrDefault("Innodb_log_waits", 0L);
        long writeDelta = now.getOrDefault("Innodb_log_writes", 0L)
                        - prev.getOrDefault("Innodb_log_writes", 0L);
        long fsyncDelta = now.getOrDefault("Innodb_os_log_fsyncs", 0L)
                        - prev.getOrDefault("Innodb_os_log_fsyncs", 0L);

        meterRegistry.gauge("mysql.innodb.log_waits_per_sec", waitsDelta / 15.0);
        meterRegistry.gauge("mysql.innodb.log_writes_per_sec", writeDelta / 15.0);
        meterRegistry.gauge("mysql.innodb.log_fsyncs_per_sec", fsyncDelta / 15.0);
    }
}
```

采集的注意点：

- `SHOW GLOBAL STATUS` 的字符串值在某些驱动里是 `String`，要显式解析；
- 采集频率不要太高（15s~30s 足够），否则高频 `SHOW STATUS` 本身会制造噪声；
- 只对**增量**告警，累计值在重启后会归零；
- `Innodb_log_waits` 的告警阈值要结合业务写入量，不能定一个绝对值。

### 4. 一个可执行的排查顺序

```text
提交变慢 / TPS 下降
  ├─ Innodb_log_waits 每秒增量高？
  │    ├─ 是：看大事务（binlog/redo 体积）、看 writer 线程与磁盘写出
  │    └─ 否：进入下一步
  ├─ Log sequence number - Last checkpoint at 是否接近 redo capacity？
  │    ├─ 是：刷脏/checkpoint 压力，查 innodb_io_capacity、脏页比例、慢查询
  │    └─ 否：进入下一步
  ├─ fsync 延迟高？（Innodb_os_log_pending_fsyncs、磁盘指标、云盘 IOPS）
  │    ├─ 是：看组提交是否合并、磁盘是否被其他 IO 抢占
  │    └─ 否：看锁等待、MDL、行锁，不要继续在 redo 上找原因
  └─ 最后才考虑 log_buffer_size / writer_threads 的调参
```

---

## 九、几个常见误区

### 误区一：`innodb_log_buffer_size` 越大，提交越快

不成立。提交快慢取决于 fsync 延迟、组提交合并程度、checkpoint 推进和锁。buffer 只影响"写日志时要不要因为空间不足而等"。

### 误区二：`Innodb_log_waits` 高就是 buffer 太小

它只说明"申请空间时等过"。可能是大事务、可能是写出太慢、可能是 writer 线程被 fsync 卡住。先看事务大小和磁盘，再决定是否加 buffer。

### 误区三：`innodb_log_writer_threads=ON` 一定更好

低并发时专用线程的唤醒成本大于收益，官方也建议低并发关闭。要不要开，用提交延迟 P99 和 CPU 上下文切换来验证。

### 误区四：redo 文件都 O_DIRECT 了，所以 redo 写入没有 page cache

`innodb_flush_method` 主要影响数据文件；redo 的写路径、`innodb_log_write_ahead_size`、OS cache 的行为要单独看。不要用数据文件的配置推断 redo。

---

## 十、面试常见追问

**问：redo log buffer 和 binlog cache 有什么区别？**

redo log buffer 是 InnoDB 层的，用于崩溃恢复，环形、按 LSN 推进、全局共享；binlog cache 是 Server 层的，每个事务/会话在事务执行期间暂存 binlog 事件，提交时写 binlog 文件，超过 `binlog_cache_size` 会落临时文件。两者是不同层的内存缓冲，不能互相替代。binlog cache 的事务级语义和 `binlog_cache_use`/`binlog_cache_disk_use` 指标可以单独写一篇，这里不展开。

**问：为什么 log buffer 满了不直接丢掉旧日志？**

因为 redo 是 WAL 的基础：日志必须先于数据页落盘，崩溃恢复才能重放。环形缓冲覆盖的是"已经写出到文件"的区间，没写出的区间不能被覆盖，否则就丢日志了。

**问：`innodb_flush_log_at_trx_commit=2` 是不是就不需要 log buffer 了？**

不是。它只是把 fsync 的频率从"每次提交"降到"每秒"，写文件仍然要经过 log buffer。它牺牲的是掉电时最近约 1 秒的持久性，不是把内存缓冲取消。

**问：8.0 的无锁写入是不是意味着没有竞争了？**

不是。申请区间、推进连续完成位点仍然有原子操作和等待；只是把"整段拷贝"从全局锁里拿出来了。高并发下依然要关注 `Innodb_log_waits`、writer 线程和 fsync。

---

## 总结

- log buffer 是**环形内存缓冲**，按 512 字节 log block 组织，LSN 是字节偏移；
- 8.0 用 LSN 区间登记（`recent_written` / `recent_closed`）把并发写入和写出解耦，不是"一把大锁"；
- `Innodb_log_waits` 是 **buffer 满等待**，等 fsync 是另一回事；
- `innodb_log_writer_threads`：高并发开、低并发关，动态可调；
- `innodb_log_buffer_size` 解决的是"攒不下"的问题，不解决 fsync 和 checkpoint；
- 线上排查顺序：log waits → checkpoint age → fsync 延迟 → 锁等待，最后才调 buffer。
