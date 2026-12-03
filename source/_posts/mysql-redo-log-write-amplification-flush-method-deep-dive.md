---
title: 【MySQL 底层】redo 日志写入放大与 innodb_flush_method 深度解析：从 512B 日志块到云盘 fsync 的真实代价
date: 2026-12-03 08:00:00
tags:
  - MySQL
  - InnoDB
  - 性能调优
  - 云原生
  - 面试
categories:
  - MySQL 深挖
author: 东哥
---

# 【MySQL 底层】redo 日志写入放大与 innodb_flush_method 深度解析

## 前言

大部分「MySQL 写入慢」的讨论最后都收敛到两个词：**刷脏**和**组提交**。但真正落到生产环境，还有一个更底层、更容易被忽略的问题：

> 一条 200 字节的 UPDATE，最后在块设备上到底写入了多少字节？为什么 TPS 只有 3000，云盘的 `write_iops` 却打到了 2 万？

这篇文章只讲一件事：**redo log 从内存到磁盘的物理写入路径，以及 `innodb_flush_method` 在这条路径上到底改变了什么**。它和已有的三篇内容分工如下：

| 已有文章 | 关注点 | 本文边界 |
|---|---|---|
| `mysql-innodb-redo-undo-binlog-deep-dive` | 三种日志的逻辑协作与恢复 | 不重复日志语义，只讲物理写入 |
| `mysql-group-commit-redo-binlog-flush-deep-dive` | 两阶段提交与 fsync 次数合并 | 本文讲被合并后的那次 fsync 有多贵 |
| `mysql-innodb-dirty-page-flush-checkpoint` | 脏页刷盘与 checkpoint | 本文只讲 redo，不讲数据页 |
| `mysql-doublewrite-buffer-crash-recovery` | 页断裂与双写 | 不涉及 |

## 一、redo 的物理写入路径

先建立一条完整的链路。一次事务提交，redo 要经过这些层：

```
mtr commit
  └─ 拷贝到 log buffer（innodb_log_buffer_size，默认 16MB）
      └─ log writer 线程写入 redo 文件（write()）
          └─ 内核 page cache（脏页）
              └─ log flusher 线程 fdatasync()
                  └─ 块层 blk-mq 合并/排序
                      └─ 云盘三副本 / 本地 NVMe
```

三个容易搞错的点：

1. **redo 是按 512 字节的逻辑块组织的**，但文件系统按 4KB 页管理，云盘按 16KB/64KB 的物理单元落盘。所以「512B 逻辑块」在小写入时会被放大成 4KB 甚至更大。
2. **`write()` 只是把数据交给 page cache**，不保证持久。真正的持久化点是 `fdatasync()`（InnoDB 用 `fdatasync` 而不是 `fsync`，因为不需要同步 mtime）。
3. **redo 文件是预分配 + 顺序写的**，这一点比数据页友好得多。顺序写在云盘上通常能拿到远高于随机写的吞吐，但仍然要付 fsync 的固定延迟。

InnoDB 8.0.30 之后用 `innodb_redo_log_capacity` 统一管理 redo 空间（替代 `innodb_log_file_size` × `innodb_log_files_in_group`），底层是 `#innodb_redo/` 目录下的一组文件。**容量变大不会让写入变快，只会让 checkpoint 更从容**——这一点后面还会提到。

## 二、写入放大到底来自哪几层

把一次 redo 写入拆开看，放大倍数是这样叠上去的：

| 层级 | 放大来源 | 典型倍数 | 说明 |
|---|---|---|---|
| 逻辑块 → 文件系统页 | 512B 块落在 4KB 页 | 最多 8× | 靠 `innodb_log_write_ahead_size` 缓解 |
| 文件系统 → 块层 | 元数据、日志（ext4 journal / XFS log） | 1.1~2× | 数据模式影响很大 |
| 块层 → 云盘 | 4KB 随机写被 RAID/纠删码放大 | 1.5~4× | 云盘标称 IOPS 通常按 4K 算 |
| 单副本 → 多副本 | 三副本 / 跨 AZ 复制 | 3×（对网络） | 不增加本地 IOPS，但增加尾延迟 |
| 每次提交 → fsync | 每个 group commit 至少一次 | 由并发度决定 | **这是延迟的主要来源** |

关键结论：**redo 的瓶颈通常不是带宽，而是 fsync 的次数与尾延迟**。一个事务写 2KB redo，带宽只有几 MB/s，但每秒几千次 `fdatasync`，每次都排在三副本的队列里，P99 立刻就上去了。

### 2.1 `innodb_log_write_ahead_size` 的作用

redo 是 512B 块，如果每次都只写一个块，文件系统可能要做「读-改-写」：把 4KB 页读上来，改 512B，再写回去。这个读操作在顺序写场景下非常伤。

`innodb_log_write_ahead_size`（默认 8192）让 InnoDB 按这个大小的边界做写前补齐，避免跨页的部分写。经验值：

- 文件系统块大小 4KB → 设为 4KB 或 8KB；
- 设得比文件系统块小 → 仍然可能读-改-写；
- 设得过大 → 每次多写无用字节，浪费带宽。

这个参数在 SSD/云盘上收益不明显，但在「文件系统块较大 + 小事务密集」的场景能明显降低读放大。

## 三、`innodb_flush_method` 全景

这是最容易被误解的参数。先把取值和真实语义摆清楚（Unix/Linux）：

| 取值 | 数据文件打开方式 | 数据文件刷盘 | redo 刷盘 | 适用场景 |
|---|---|---|---|---|
| `fsync`（默认） | buffered | `fsync()` | `fdatasync()` | 通用，最稳 |
| `O_DSYNC` | buffered | `O_SYNC` 打开 | `fdatasync()` | 老式存储，通常更慢 |
| `littlesync` | buffered | 部分同步（实验性） | `fdatasync()` | 不建议生产使用 |
| `nosync` | buffered | 不同步（实验性） | 不同步 | 仅测试 |
| `O_DIRECT` | `O_DIRECT` | 绕过 page cache，写时直接下发 | 仍 `fdatasync()` | 大内存 + 顺序写，减少双份缓存 |
| `O_DIRECT_NO_FSYNC` | `O_DIRECT` | 不额外 `fsync`（依赖 O_DIRECT 语义） | 仍 `fdatasync()` | 8.0.14+，文件系统支持时可用 |

**最重要的一句话：`O_DIRECT` 类只改变数据文件的打开与刷盘方式，redo 的持久化仍然由 log flusher 用 `fdatasync()` 完成。** 网上大量「开了 O_DIRECT 就不用 fsync redo」的说法是错的——如果真是那样，崩溃就会丢已提交事务。

### 3.1 为什么 `O_DIRECT` 常常「开了更慢」

`O_DIRECT` 绕过 page cache，意味着：

- 好处：避免数据页在 page cache 和 buffer pool 各存一份，内存利用率更高；
- 坏处：**每次读写都要对齐 512B/4KB**，未对齐会返回 `EINVAL` 或触发内核 bounce buffer；小随机写在云盘上延迟更高；
- 更坏：如果底层是网络盘，`O_DIRECT` 会让原本可以被 page cache 吸收的写直接打到远端。

所以「要不要开 O_DIRECT」不是信仰问题，而是看你的 IO 形态：

| IO 形态 | 建议 |
|---|---|
| 大 buffer pool + 顺序/大块写 + 本地 NVMe | 可以试 `O_DIRECT`，减少内存双份 |
| 小随机写多 + 网络云盘 | 保持 `fsync`，让 page cache 做合并 |
| 只读从库 / 分析型 | `O_DIRECT` 往往更稳（避免刷脏抖动） |
| 容器内存紧张 | 倾向 `O_DIRECT`，但务必压测 P99 |

### 3.2 `innodb_flush_log_at_trx_commit` 与设备的关系

| 取值 | 行为 | 丢事务风险 | fsync 频率 |
|---|---|---|---|
| `1`（默认） | 每次提交都 write + fdatasync | 不丢（已提交） | 每 group commit 一次 |
| `2` | 每次提交 write，每秒 fdatasync | 宕机丢 1 秒 | 每秒一次 |
| `0` | 每秒 write + fdatasync | 宕机丢 1 秒 | 每秒一次 |

很多人把 `2` 当成「性能开关」，但在云盘上它真正的收益是**把几千次 fsync 压成每秒一次**。代价是主机崩溃会丢最多 1 秒已提交事务——对账系统、支付系统不能接受；对日志、埋点类可以接受。

## 四、算一笔真实的账

假设：

- 业务 TPS = 5000，每个事务 redo 约 2KB；
- 并发连接 200，组提交平均合并 4 个事务；
- 云盘 fsync 延迟 0.8ms（P50）/ 4ms（P99）。

那么：

```
redo 带宽 = 5000 × 2KB = 10MB/s        ← 很小，不是瓶颈
fsync 次数 = 5000 / 4 = 1250 次/s      ← 真正的瓶颈
设备利用率 ≈ 1250 × 0.8ms = 1.0        ← 已经饱和
```

也就是说，**在 5000 TPS 时，一块云盘的 fsync 能力就已经被吃满了**，而带宽只用了 10MB/s。这时候你换更大带宽的盘没用，要做的是：

1. 提高组提交合并度（更多并发、更大 `innodb_log_buffer_size`）；
2. 降低每次提交的 fsync 成本（本地 NVMe、`O_DIRECT_NO_FSYNC` 需谨慎）；
3. 把非核心写入改成批量提交（业务侧合并事务）。

反过来，如果是大事务（比如一次导入 100MB），带宽才会成为瓶颈，这时 `redo log capacity`、网络盘吞吐、`innodb_log_write_ahead_size` 才有意义。

## 五、怎么观测

### 5.1 MySQL 侧

```sql
-- 日志序列号与刷盘进度
SHOW ENGINE INNODB STATUS\G
-- 关注：Log sequence number / Log flushed up to / Pages flushed up to / Last checkpoint at

-- 累计写入量（字节）
SHOW GLOBAL STATUS LIKE 'Innodb_os_log_written';
SHOW GLOBAL STATUS LIKE 'Innodb_log_waits';       -- log buffer 等待次数
SHOW GLOBAL STATUS LIKE 'Innodb_log_write_requests';
SHOW GLOBAL STATUS LIKE 'Innodb_log_writes';

-- 8.0 的指标视图
SELECT NAME, COUNT, COMMENT
FROM information_schema.INNODB_METRICS
WHERE NAME IN ('log_lsn_current','log_lsn_last_flush','os_log_written','log_waits');
```

判读要点：

- `Innodb_log_waits` 持续增长 → `innodb_log_buffer_size` 太小，事务在等 buffer 空间；
- `Log flushed up to` 与 `Log sequence number` 差距持续拉大 → flusher 跟不上，提交延迟会上升；
- `Last checkpoint at` 长期落后 → redo 容量或刷脏能力不足，崩溃恢复时间会变长。

### 5.2 系统侧

```bash
iostat -x 1
# 看：w/s、wkB/s、aqu-sz、await、%util
# 云盘上 %util 常常失真，优先看 await 的 P99 和 aqu-sz

bpftrace -e 'kprobe:vfs_fsync { @[comm] = hist(nsecs); }'
# 直接量出 mysqld 的 fsync 延迟分布
```

一个非常实用的比值：**`Innodb_os_log_written` 的增速 ÷ 业务写入字节数**。如果这个比值大于 3，说明 redo 放大明显，优先查大事务、频繁小提交、`log_write_ahead_size`。

## 六、Java 侧的治理动作

### 6.1 合并事务，而不是加大连接池

最常见的反模式：为了提 TPS 把连接池从 50 加到 500，结果 fsync 次数更多、组提交反而更难合并。正确方向是**在业务层把 N 次小写合并成一次事务**。

```java
@Service
public class PointsService {

    private final JdbcTemplate jdbc;

    // 反例：循环里每次 autocommit 一次，5000 次 fsync
    public void addOneByOne(List<PointEvent> events) {
        for (PointEvent e : events) {
            jdbc.update("INSERT INTO point_log(user_id, delta) VALUES (?,?)",
                    e.userId(), e.delta());
        }
    }

    // 正例：一个事务 + batch，fsync 次数降到 1
    @Transactional
    public void addBatch(List<PointEvent> events) {
        jdbc.batchUpdate(
            "INSERT INTO point_log(user_id, delta) VALUES (?,?)",
            events, 500,
            (ps, e) -> { ps.setLong(1, e.userId()); ps.setInt(2, e.delta()); });
    }
}
```

注意：batch 大小不是越大越好。500~1000 是常见甜点；太大反而让单个事务的 undo/redo 膨胀，长事务会拖住 purge。

### 6.2 把提交延迟做成指标

```java
@Aspect
@Component
public class TxLatencyAspect {

    private final Timer commitTimer;

    public TxLatencyAspect(MeterRegistry registry) {
        this.commitTimer = Timer.builder("db.tx.commit")
                .publishPercentiles(0.5, 0.95, 0.99)
                .register(registry);
    }

    @Around("@annotation(org.springframework.transaction.annotation.Transactional)")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed();
        } finally {
            commitTimer.record(System.nanoTime() - start, TimeUnit.NANOSECONDS);
        }
    }
}
```

当 `db.tx.commit` 的 P99 抬升、而 SQL 执行时间没变时，基本可以判定是 fsync/组提交侧的问题，而不是索引或锁。

### 6.3 长事务是 redo 与 undo 的双重敌人

长事务会：

- 让 undo 无法 purge，history list 变长；
- 让 redo 的 checkpoint 无法推进，崩溃恢复时间变长；
- 让组提交的批次里混入大事务，抬高一整批的延迟。

Java 侧最有效的三件事：

1. `@Transactional` 只包住数据库操作，不要把 RPC、文件 IO、`Thread.sleep` 包进去；
2. 设置事务超时：`@Transactional(timeout = 5)`；
3. 用 `spring.transaction.default-timeout` 兜底，并在监控里对超过 1s 的事务告警。

## 七、生产决策表

| 场景 | flush_method | trx_commit | 备注 |
|---|---|---|---|
| 核心交易库（本地 NVMe） | `fsync` 或 `O_DIRECT` | `1` | 先压测，别盲开 O_DIRECT |
| 核心交易库（网络云盘） | `fsync` | `1` | 重点优化组提交与批量 |
| 日志/埋点库 | `O_DIRECT_NO_FSYNC` | `2` | 可接受秒级丢失 |
| 只读从库 | `O_DIRECT` | — | 减少 page cache 争用 |
| 容器内小内存实例 | `O_DIRECT` | `1` | 必须监控 P99 |

## 八、五个常见面试追问

**Q1：`O_DIRECT` 能让 redo 不经过 page cache 吗？**
不能。`O_DIRECT` 作用于数据文件；redo 仍走 buffered write + `fdatasync`。别把「数据页不双缓存」误解成「日志也不缓存」。

**Q2：`innodb_flush_log_at_trx_commit=2` 一定比 `1` 快吗？**
不一定。如果组提交合并度已经很高（比如每次 fsync 合并 50 个事务），`1` 的额外开销很小，而 `2` 带来的 1 秒丢失风险不划算。要在真实并发下压测。

**Q3：redo 容量调大能提升写入性能吗？**
不直接提升。它减少的是「checkpoint 太频繁导致的刷脏抖动」和「崩溃恢复时间」。写入延迟还是看 fsync。

**Q4：为什么 `Innodb_log_waits` 会涨？**
log buffer 满了，事务线程要等空间。通常是 `innodb_log_buffer_size` 太小，或者有大事务一次性写入大量 redo。

**Q5：云盘 IOPS 标称 2 万，为什么 TPS 上不去？**
标称 IOPS 通常是 4K 随机读的理想值。fsync 是「写 + 等待三副本确认」，延迟由网络 RTT 决定，不是 IOPS 决定的。要看 `await` 和 fsync 直方图。

## 九、总结

- redo 的瓶颈是 **fsync 次数与尾延迟**，不是带宽；
- `innodb_flush_method` 只改变数据文件的打开方式，**redo 永远靠 fdatasync 持久化**；
- 512B 日志块 → 4KB 页 → 16K/64K 物理单元，写入放大是叠乘的；
- Java 侧最有效的优化是**合并事务 + 控制长事务 + 把提交延迟做成指标**，而不是无脑加连接池；
- 所有参数调整都要用 P99 和真实业务压测验证，`%util` 在云盘上会骗人。

把这套链路想清楚，再看到「MySQL 写入慢」时，你就不会一上来就怀疑索引了。
