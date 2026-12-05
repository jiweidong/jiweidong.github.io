---
title: 【PostgreSQL 深挖】WAL、Checkpoint 与全页写深度解析：一条 UPDATE 为什么写了 5 倍的数据
date: 2026-12-05 08:00:00
tags:
  - PostgreSQL
  - 数据库
  - WAL
  - 性能调优
  - 面试
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 深挖】WAL、Checkpoint 与全页写深度解析

## 前言

很多人第一次看 PostgreSQL 的磁盘写入量都会怀疑监控坏了：

> 业务侧明明只 UPDATE 了一行 200 字节的记录，
> `pg_stat_wal.wal_bytes` 却涨了 1KB 以上；
> 再一看云盘 IO，写放大到了 4~6 倍。

这不是 bug，是 PostgreSQL 用**磁盘写放大换崩溃一致性**的结果。它由三件事叠加而成：

1. **WAL 先写日志**（Write-Ahead Logging）——数据页不能先落盘，日志必须先落盘；
2. **全页写**（full_page_writes）——checkpoint 之后每个数据页的第一次修改，要把整个 8KB 页写进 WAL，防止半写页（torn page）；
3. **checkpoint 刷脏 + WAL 回收**——周期性地把共享缓冲区里的脏页刷到磁盘，并推进可回收的 WAL 位置。

这三件事互相耦合：checkpoint 越稀疏，崩溃恢复越慢、WAL 越多；checkpoint 越频繁，全页写越多、IO 尖刺越明显。**调 PostgreSQL 的写性能，本质就是在"恢复时间 / WAL 体积 / IO 尖刺"三角里选一个点。**

站内已有 `postgresql-mvcc-autovacuum-bloat-deep-dive` 讲 MVCC 与膨胀治理、`postgresql-index-types-gin-gist-brin-deep-dive` 讲索引选型、`postgresql-lock-advisory-lock-deep-dive` 讲锁。本篇专攻**存储写入链路**：WAL 结构、全页写放大、checkpoint 机制，以及 Java 侧怎么观测和治理。

---

## 一、WAL 的物理结构：LSN 不是一个数字，是地址

### 1.1 段文件与页

WAL 在磁盘上是 `$PGDATA/pg_wal/` 下的一堆 16MB 段文件（`wal_segment_size` 编译期决定，PG 11+ 可用 `initdb --wal-segsize` 改，范围 1MB~1GB，改完必须重新 initdb 或用 `pg_resetwal`）。

```
pg_wal/
├── 000000010000000000000001   ← 16MB
├── 000000010000000000000002
└── 000000010000000000000003
```

文件名由三部分组成：时间线 ID（8 位十六进制）+ 逻辑段号高位 + 逻辑段号低位。段内再按 8KB 分页，页头 24 字节（`long header`），页内是一条条 WAL record。

**LSN（Log Sequence Number）就是"段号 × 16MB + 页偏移 + 页内偏移"拼出来的 64 位地址**，不是自增计数器。所以：

- `pg_current_wal_lsn()` 返回的是位置，两个 LSN 相减得到的是**字节数**；
- `pg_wal_lsn_diff(a, b)` 才是正确的差值函数；
- LSN 不连续（中间有页头、对齐填充），所以"WAL 字节数"永远略大于"记录净荷"。

### 1.2 一条 WAL record 长什么样

```c
typedef struct XLogRecord {
    uint32  xl_tot_len;   /* 整条记录总长 */
    TransactionId xl_xid; /* 事务 ID */
    XLogRecPtr xl_prev;   /* 上一条记录的 LSN，用于反向遍历 */
    uint8   xl_info;      /* 低 4 位：操作类型；高 4 位：标志 */
    RmgrId  xl_rmid;      /* 资源管理器：Heap / Btree / Xact / ... */
    /* 后面是 block references 与 main data */
} XLogRecord;
```

关键字段是 `xl_prev`：**每条记录都指向上一条**，所以崩溃恢复可以从任意 checkpoint 点开始顺着链表重放；`xl_rmid + xl_info` 决定用哪个 redo 函数。

### 1.3 wal_level 决定记什么

| wal_level | 记录内容 | 用途 | WAL 体积 |
|---|---|---|---|
| `minimal` | 只记崩溃恢复必需（部分操作可跳过） | 单机、无复制 | 最小 |
| `replica`（默认） | 足够支持物理复制 | 主从、PITR | 中 |
| `logical` | 额外记录逻辑解码需要的信息 | 逻辑复制、CDC | 最大（+20%~40%） |

`minimal` 有一个著名副作用：`CREATE TABLE AS`、`CREATE INDEX`、批量 `COPY` 可以只写最终结果不写过程，但**期间如果发生了 base backup 或开启了归档，行为会退化**。生产环境基本不该用 `minimal`。

---

## 二、一条 UPDATE 的完整路径

```sql
UPDATE orders SET status = 'PAID' WHERE id = 10086;
```

### 2.1 内存阶段

1. 通过索引找到行，把堆页读进 **shared_buffers**（若不在）；
2. 在页里定位 tuple，标记旧版本 `xmax`，写入新版本（MVCC）；
3. 页被标记为脏（`BM_DIRTY`），加入脏页链表；
4. 生成 WAL record：`XLOG_HEAP_UPDATE` + 旧 tuple 头 + 新 tuple；
5. WAL record 先进 **WAL buffer**（`wal_buffers`，默认 `shared_buffers/32`，上限 16MB）。

注意：**数据页此时还没落盘，脏页由 background writer / checkpointer 异步刷**。真正保证不丢的是 WAL。

### 2.2 提交阶段

```
COMMIT
  ├─ 写 XLOG_XACT_COMMIT 记录
  ├─ XLogFlush(commit_lsn)     ← 关键：fsync 到 WAL 段文件
  └─ 返回客户端成功
```

`synchronous_commit = on` 时，提交必须等到 WAL 落盘才返回。这是 PostgreSQL 延迟的最大来源之一，也是它能做到"提交即持久"的原因。

### 2.3 组提交

高并发下如果每个事务都 fsync 一次，云盘 1ms 的 fsync 延迟直接把 TPS 钉死在 1000。PostgreSQL 的做法是**组提交**：

- `commit_delay`（微秒）：提交前主动等一会儿，攒更多事务；
- `commit_siblings`：只有当前活跃事务数 ≥ 该值才启用 delay。

```sql
-- 典型 OLTP 配置
synchronous_commit = on
commit_delay = 100          -- 100us，够攒几十个事务
commit_siblings = 5
```

代价是**每个事务多等最多 100us**，换来一次 fsync 摊薄几十个事务。判断标准：如果 `pg_stat_bgwriter`（PG 17 拆成 `pg_stat_io`）显示 fsync 次数 ≈ 事务数，说明组提交没生效。

---

## 三、全页写：崩溃一致性的代价

### 3.1 为什么需要

磁盘的原子写单位是**扇区（512B/4KB）**，不是 8KB 页。如果断电时一个 8KB 页只写了一半：

- 页头可能已更新，页内数据是旧的；
- 校验和（`page_checksum`）能发现，但**WAL 里只有"增量修改"，无法修复半写页**。

PostgreSQL 的解法：**checkpoint 之后，每个数据页的第一次修改，把整页 8KB 原样写进 WAL**（`XLOG_FPI` / full page image）。恢复时先用整页覆盖，再重放后续增量，半写页就被修好了。

### 3.2 放大算例

假设：表 100GB，`shared_buffers` 8GB，一天内所有页都被改过一次，checkpoint 每 30 分钟一次。

```
每个 checkpoint 周期内被修改的页数 ≈ 100GB / 8KB = 1310 万页
每页全页写 8KB → 每个周期 105GB WAL
一天 48 个周期 → 仅全页写就 5TB WAL
```

现实中不会这么极端（不是所有页每天都被改），但**全页写占总 WAL 的 50%~80% 是常态**。这就是 `wal_bytes` 远超业务修改量的主因。

### 3.3 关掉行不行

```sql
full_page_writes = off
```

- 官方文档明确：只有**文件系统能保证 8KB 原子写**时才安全；
- 现代云盘、本地 SSD 都**不保证**；
- 关掉后一旦断电，可能得到永久损坏的页，`SELECT` 直接报 `invalid page`；
- **不要关**。PG 13+ 的 `data_checksums` 只能检测不能修复。

真正有效的优化是**减少 checkpoint 频率**（让全页写摊薄在更长周期），而不是关掉它。

---

## 四、Checkpoint：三种触发与一次完整流程

### 4.1 触发条件

| 触发方式 | 参数 | 说明 |
|---|---|---|
| 时间 | `checkpoint_timeout`（默认 5min，最大 1d） | 到点必做 |
| WAL 量 | `max_wal_size`（默认 1GB） | 自上次 checkpoint 以来 WAL 超过阈值 |
| 手动 | `CHECKPOINT` 命令 | 维护、迁移前 |

还有一个隐含触发：**WAL 目录快满时**，checkpointer 会被强制拉起来，日志里出现 `checkpoints are occurring too frequently`。

### 4.2 流程

```
1. 记录 redo point（本次 checkpoint 的起始 LSN）
2. 遍历 shared_buffers，把所有脏页刷盘（可能持续很久）
3. fsync 数据文件（确保落盘）
4. 写入 XLOG_CHECKPOINT 记录
5. 更新 pg_control（记录 redo point）
6. 回收 redo point 之前的 WAL 段
```

关键点：**第 2 步是"分散完成"的**。`checkpoint_completion_target`（默认 0.9）表示"把刷脏摊到 `checkpoint_timeout × 0.9` 的时间内完成"，避免一次性 IO 洪峰。

```
checkpoint_timeout = 15min
checkpoint_completion_target = 0.9
→ 刷脏窗口 ≈ 13.5 分钟，均匀摊开
```

如果 `checkpoint_completion_target` 太小（比如 0.5），刷脏集中在半个周期，IO 尖刺明显，P99 抖动。

### 4.3 崩溃恢复时间由什么决定

恢复时从最后一个 checkpoint 的 redo point 开始重放 WAL，**恢复时间 ≈ (当前 LSN − redo point) / 重放速度**。

所以：

- `max_wal_size` 越大 → checkpoint 越稀疏 → WAL 越多 → 恢复越慢；
- 恢复慢意味着故障切换时间长，这对高可用是硬约束；
- 经验值：**恢复时间控制在 1~3 分钟内**，对应的 `max_wal_size` 通常取 `shared_buffers` 的 2~4 倍，或按写入速率 × 目标恢复时间估算。

---

## 五、参数速查与推荐

| 参数 | 默认 | 建议 | 说明 |
|---|---|---|---|
| `shared_buffers` | 128MB | 内存的 25%（≤8GB 时） | 越大脏页越多，刷脏压力越大 |
| `wal_buffers` | -1（自动） | 16MB | 高并发小事务时够用 |
| `max_wal_size` | 1GB | 4~16GB | 按恢复时间目标反推 |
| `min_wal_size` | 80MB | 1~2GB | 避免频繁创建段文件 |
| `checkpoint_timeout` | 5min | 15~30min | 与 max_wal_size 配合 |
| `checkpoint_completion_target` | 0.9 | 0.9 | 不要调低 |
| `wal_compression` | off | `zstd`（PG 15+） | 压缩全页写，省 40%~70% WAL |
| `full_page_writes` | on | on | 别关 |
| `synchronous_commit` | on | on（金融）/ off（可容忍丢秒级） | 关掉会丢最近事务 |

`wal_compression = zstd` 是**性价比最高的一个开关**：全页写本身高度可压缩，CPU 代价远小于省下的 IO 和复制带宽。

---

## 六、Java 侧观测：三个必须盯的指标

### 6.1 WAL 生成速率

```sql
SELECT
  pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')) AS total_wal,
  pg_size_pretty(
    pg_wal_lsn_diff(pg_current_wal_lsn(), checkpoint_lsn)
  ) AS since_checkpoint
FROM pg_control_checkpoint();
```

`pg_control_checkpoint()` 返回 `checkpoint_lsn`、`redo_lsn`、`timeline_id`，可以直接算出"距上次 checkpoint 积累了多少 WAL"。

### 6.2 Java 采集器

```java
@Component
public class PgWalMetrics {

    private final JdbcTemplate jdbc;
    private final MeterRegistry meters;

    public PgWalMetrics(JdbcTemplate jdbc, MeterRegistry meters) {
        this.jdbc = jdbc;
        this.meters = meters;
    }

    @Scheduled(fixedDelay = 15_000)
    public void collect() {
        jdbc.query("""
            SELECT
              pg_wal_lsn_diff(pg_current_wal_lsn(), redo_lsn)   AS since_redo,
              pg_wal_lsn_diff(pg_current_wal_lsn(), checkpoint_lsn) AS since_ckpt,
              extract(epoch FROM now() - checkpoint_time)        AS ckpt_age_s
            FROM pg_control_checkpoint()
            """, rs -> {
            double sinceRedo = rs.getDouble("since_redo");
            double sinceCkpt = rs.getDouble("since_ckpt");
            double age = rs.getDouble("ckpt_age_s");

            meters.gauge("pg.wal.since_redo_bytes", sinceRedo);
            meters.gauge("pg.wal.since_checkpoint_bytes", sinceCkpt);
            meters.gauge("pg.checkpoint.age_seconds", age);

            // 经验阈值：checkpoint 年龄接近 timeout 的 80%，或 WAL 超过 max_wal_size 的 75%
            if (age > 900) {
                log.warn("checkpoint 已 {}s 未发生，WAL={}MB", age, sinceCkpt / 1024 / 1024);
            }
        });
    }
}
```

### 6.3 三个告警规则

| 指标 | 阈值 | 含义 |
|---|---|---|
| `pg.wal.since_checkpoint_bytes` | > `max_wal_size × 0.75` | checkpoint 即将被强制触发，IO 尖刺风险 |
| `pg.checkpoint.age_seconds` | > `checkpoint_timeout × 0.8` | 同上 |
| `rate(pg.wal.bytes[5m])` | 突增 3 倍 | 大事务 / 批量更新 / 索引重建 |

---

## 七、真实案例：checkpoint 尖刺把 P99 从 20ms 打到 400ms

**现象**：PostgreSQL 16，云盘 3000 IOPS，业务侧 P99 每 5 分钟出现一次 300~500ms 的尖刺，与 checkpoint 周期完全吻合。

**排查**：

```bash
# 1. 看 checkpoint 频率
grep "checkpoint" /var/log/postgresql/postgresql-16-main.log | tail
#  LOG: checkpoint starting: time
#  LOG: checkpoint complete: wrote 128403 buffers (6.1%); 0 WAL file(s) added...
#  每 5 分钟一次，每次写 100 万+ 缓冲区
```

**根因**：

- `checkpoint_timeout = 5min`，`max_wal_size = 1GB`，写入速率 3GB/h → **每 5 分钟就被 WAL 量触发**；
- `checkpoint_completion_target = 0.5` → 刷脏集中在 2.5 分钟内；
- 100 万脏页 × 8KB = 8GB，要在 150 秒内刷完 = 53MB/s，超过云盘随机写能力。

**治理**：

```ini
checkpoint_timeout = 20min
max_wal_size = 12GB
checkpoint_completion_target = 0.9
wal_compression = zstd
```

结果：checkpoint 间隔从 5 分钟拉到 18 分钟，单次刷脏摊到 16 分钟，写入速率降到 8MB/s，P99 回到 25ms。**代价是崩溃恢复时间从 40 秒变成 4 分钟**——这正是那个三角权衡。

---

## 八、五个面试追问

**Q1：为什么 PostgreSQL 不能像 MySQL 那样只写增量，非要全页写？**

MySQL 的 doublewrite buffer 是**独立的一块磁盘区域**：脏页先顺序写到 doublewrite，再写到真实位置，崩溃时从 doublewrite 恢复完整页。PostgreSQL 没有 doublewrite，选择把整页塞进 WAL——省了一块磁盘区域和一次额外写，代价是 WAL 体积大。两者本质是同一问题的两种解法。

**Q2：`synchronous_commit = off` 会丢什么？**

只丢"最近若干毫秒内已提交但 WAL 未 fsync"的事务，**不会导致数据库损坏**（因为 WAL 记录本身是完整的，只是可能没落盘）。适合日志、埋点、可重建数据；不适合订单、支付。

**Q3：`wal_compression` 压缩的是什么？**

压缩的是 WAL 里的 **full page image**，不是整条 WAL 流。默认 `pglz`（PG 15 前唯一选项），PG 15+ 支持 `lz4` / `zstd`。全页写压缩比通常 3~5 倍。

**Q4：checkpoint 期间业务会卡吗？**

刷脏本身不阻塞读写，但会**抢占 IO 带宽**；另外 checkpoint 结束时要短暂持有 `CheckpointerCommLock`，极端情况下会造成微秒级抖动。真正会卡的是 `CHECKPOINT` 命令手动执行（默认 `fast` 模式会一次性刷完）。

**Q5：WAL 目录被写满会怎样？**

`max_wal_size` 是软限制，WAL 可以超；但磁盘真的满了，PostgreSQL 会 PANIC 并进入恢复模式。**必须有 WAL 目录磁盘监控**，归档失败（`archive_command` 返回非 0）也会导致 WAL 堆积。

---

## 九、七个生产踩坑

1. **`max_wal_size` 调大后忘了归档**：WAL 堆积把磁盘写满，主库直接 PANIC。归档槽（`pg_stat_archiver`）必须配告警。
2. **长事务阻塞 checkpoint 回收**：`pg_stat_activity` 里跑了几小时的事务，会让 `redo point` 无法推进，WAL 无限增长。必须设 `idle_in_transaction_session_timeout`。
3. **复制槽不消费**：逻辑复制槽的 `restart_lsn` 不前进，WAL 永远不回收。监控 `pg_replication_slots.wal_status = 'unreserved'`。
4. **批量 UPDATE 不分批**：一次更新 1000 万行，产生几十 GB WAL，checkpoint 疯狂触发。必须按主键分批（每批 5000~10000 行）+ 提交。
5. **`full_page_writes` 被"优化"关掉**：某云厂商参数模板默认 off，断电后表损坏。上线前必须核对。
6. **`checkpoint_completion_target` 设成 0.5**：老教程的推荐值，在云盘上必然尖刺。0.9 是现在的正确值。
7. **只看 `pg_stat_wal.wal_records` 不看字节数**：记录数正常但字节数暴涨，通常是全页写或大 tuple（TOAST）导致的，要分开看。

---

## 总结

- WAL 是**地址空间**不是计数器，LSN 相减要用 `pg_wal_lsn_diff`；
- 写放大主要来自**全页写**，关不掉，只能靠 `wal_compression` 和拉长 checkpoint 周期摊薄；
- checkpoint 是三角权衡：**恢复时间 / WAL 体积 / IO 尖刺**，三个不能同时最优；
- Java 侧只要盯住"距 checkpoint 的 WAL 字节数"和"checkpoint 年龄"两个指标，就能提前发现 90% 的写入问题。
