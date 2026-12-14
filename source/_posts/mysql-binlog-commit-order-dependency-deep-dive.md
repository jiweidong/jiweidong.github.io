---
title: 【MySQL 底层】提交顺序与从库回放依赖：last_committed 是怎么决定并行度的
date: 2026-12-14 08:20:00
tags:
  - MySQL
  - 复制
  - binlog
  - 并行回放
  - Java
categories:
  - 数据库
author: 东哥
---

# 【MySQL 底层】提交顺序与从库回放依赖：last_committed 是怎么决定并行度的

## 前言

「从库延迟高，把 `replica_parallel_workers` 从 4 调到 16」——这是最常见的错误优化。很多团队调完之后发现延迟没降，CPU 反而上去了。原因是：**从库的并行度不是由 worker 数量决定的，而是由主库 binlog 里写的依赖关系决定的**。worker 再多，如果每个事务的 `last_committed` 都等于前一个事务的 `sequence_number`，那它们只能串行。

这篇拆开讲：`last_committed` / `sequence_number` 到底是什么、主库用哪种策略算它、`WRITESET` 为什么能提升并行度、以及为什么你的库永远「并行不起来」。

## 一、两个数字：写在 GTID event 里的依赖

MySQL 5.7 之后，每个事务的 `GTID_LOG_EVENT` 里带两个字段：

| 字段 | 含义 |
|---|---|
| `sequence_number` | 该事务在 binlog 中的逻辑序号，单调递增，从 1 开始 |
| `last_committed` | 该事务依赖的「最后一个已提交事务」的 `sequence_number` |

规则很简单：**`last_committed` 相同的一组事务可以并行回放**（它们之间没有冲突），`last_committed = 0` 表示不依赖任何事务。

用 `mysqlbinlog` 直接看：

```bash
mysqlbinlog --base64-output=DECODE-ROWS -vv mysql-bin.000123 | grep -E "GTID|last_committed"
# SET @@SESSION.GTID_NEXT='aaa-...:101'
# last_committed=100  sequence_number=101
# last_committed=100  sequence_number=102   <- 与 101 并行
# last_committed=102  sequence_number=103   <- 必须等 102
```

如果一整段日志都是 `last_committed = 上一个的 sequence_number`，那就是彻底的串行链，加多少 worker 都没用。

## 二、主库怎么算 last_committed：三种策略

由 `binlog_transaction_dependency_tracking` 控制：

| 取值 | 依赖判定 | 并行潜力 | 代价 |
|---|---|---|---|
| `COMMIT_ORDER` | 同一次组提交内的事务互相不依赖 | 中（受组提交质量影响） | 最低 |
| `WRITESET` | 按行级写集合哈希判冲突 | 高 | 主库需算 hash，binlog cache 变大 |
| `WRITESET_SESSION` | WRITESET + 同一会话内强制串行 | 中高 | 同上 |

MySQL 8.0 默认是 `WRITESET`。它依赖 `transaction_write_set_extraction`（默认 `XXHASH64`）为每个被修改的行计算一个 hash：`hash(db, table, PK 值)`。

关键点：**WRITESET 依赖主键或唯一键**。如果表没有主键，MySQL 退化成「整行镜像 hash」或直接退化为 COMMIT_ORDER 行为，并行度瞬间归零。这就是「无主键表拖垮从库」的真实机制。

历史窗口由 `binlog_transaction_dependency_history_size` 控制（默认 25000）：

```sql
SHOW VARIABLES LIKE 'binlog_transaction_dependency%';
-- binlog_transaction_dependency_history_size  25000
-- binlog_transaction_dependency_tracking      WRITESET
```

这个 history 是主库内存里的 hash→最后修改事务 的映射表。窗口越大，越能发现「跨组提交的冲突」；窗口太小会出现**依赖漏判**（本该冲突的两个事务被判定为可并行），从库回放时可能触发唯一键冲突或数据不一致。热点表写入特别密集时，可以适度调大（5万~10万），代价是主库内存。

## 三、组提交如何影响 COMMIT_ORDER 的并行度

`COMMIT_ORDER` 的判定是：同一次组提交（group commit）中的事务，`last_committed` 都相同。所以并行度 ≈ 每次组提交的事务数。

```sql
SHOW VARIABLES LIKE 'binlog_group_commit_sync_delay';   -- 微秒，默认 0
SHOW VARIABLES LIKE 'binlog_group_commit_sync_no_delay_count';
```

把 `sync_delay` 调到 1000（1ms）能让更多事务凑进同一组，提升从库并行度——但这是**用主库提交延迟换从库回放并行**，对延迟敏感的业务要谨慎。这也是为什么很多云数据库在「一主多从 + 从库延迟」场景会建议开小延迟。

而 `WRITESET` 不受组提交边界限制：即使两个事务在不同组提交，只要写集合不冲突，`last_committed` 就可以指向更早的事务，并行度显著更高。这就是 8.0 默认切到 WRITESET 的原因。

## 四、从库侧：worker 只是执行者

```sql
SHOW VARIABLES LIKE 'replica_parallel_workers';        -- 默认 4
SHOW VARIABLES LIKE 'replica_preserve_commit_order';   -- 默认 ON
SHOW VARIABLES LIKE 'replica_parallel_type';           -- LOGICAL_CLOCK
```

- `replica_parallel_type`：`DATABASE` 是按库并行（只有跨库才有并行度，基本淘汰），`LOGICAL_CLOCK` 才是按上面那套依赖关系调度。
- `replica_preserve_commit_order = ON`：保证从库提交顺序与主库一致，这样基于 binlog 的 CDC / 逻辑备份才安全。代价是某些 worker 要等前面的提交，**并行度会被 commit 顺序约束**。关掉它并行度更高，但 `START REPLICA UNTIL`、`mysqlbinlog` 位点语义会变，一般不建议关。

观察实际并行情况：

```sql
SELECT WORKER_ID, SERVICE_STATE, LAST_APPLIED_TRANSACTION, APPLYING_TRANSACTION
FROM performance_schema.replication_applier_status_by_worker;
```

如果只有一个 worker 是 `ON`、其余 `IDLE`，说明依赖链是串行的，先回去看主库 binlog 的 `last_committed`。

还有个容易忽略的点：**协调线程（coordinator）本身是单线程读 relay log 的**。worker 再多，也要等 coordinator 分发。大事务会把分发卡住，这也是「大事务伤复制」的另一层原因。

## 五、为什么你的从库并行不起来：六个真实原因

**1. 单行热点更新。** 账户余额、库存扣减，所有事务都写同一行，写集合必然冲突，`last_committed` 只能是前一个。此时并行度上限 = 1，任何参数都救不了。解法在业务侧：按用户/账户分片、把「多次 +1」合并成一次、或用异步对账替代实时强一致。

**2. 表没有主键。** WRITESET 拿不到稳定行标识，退化。必须补主键（哪怕是自增 ID）。

**3. 大事务。** 一个事务改 50 万行，从库要么单 worker 回放，要么在分发阶段阻塞。规范：单事务行数控制在 1 万以内，批量任务拆批。

**4. DDL。** DDL 在从库是串行执行的（`ALTER TABLE` 无法并行），一张大表加索引期间，后面的所有事务都排队。

**5. 外键与触发器。** 有外键的表，行锁会扩散到父表，写集合冲突概率上升，且从库回放要检查约束。

**6. 从库单线程 IO。** relay log 写入是顺序的，但 `sync_binlog` / `innodb_flush_log_at_trx_commit` 配置不当会让每个事务都等 fsync，worker 全在等磁盘。双 1 配置下从库回放吞吐受限于 IOPS，不是 CPU。

## 六、Java 侧：如何正确等待复制

读写分离后，「写完立刻读」必然读到旧数据。常见三种兜底：

```java
// 1) 关键业务强制走主库（简单可靠）
@Transactional(readOnly = false)
public Order createAndQuery(...) { ... }

// 2) 等待 GTID 追上（MySQL 5.7+）
// SELECT WAIT_FOR_EXECUTED_GTID_SET('aaa-...:101', 1);
// 返回 0 = 已执行，1 = 超时
```

```java
public boolean awaitGtid(Connection conn, String gtidSet, int timeoutSeconds)
        throws SQLException {
    try (PreparedStatement ps = conn.prepareStatement(
            "SELECT WAIT_FOR_EXECUTED_GTID_SET(?, ?)")) {
        ps.setString(1, gtidSet);
        ps.setInt(2, timeoutSeconds);
        try (ResultSet rs = ps.executeQuery()) {
            return rs.next() && rs.getInt(1) == 0;
        }
    }
}
```

注意 `WAIT_FOR_EXECUTED_GTID_SET` 是**阻塞在从库连接上**的，超时时间不要超过接口 SLA 的三分之一，且必须放在只读连接上（部分中间件会把它路由到主库，导致直接返回 0，等于没等）。

第三种是「会话粘滞」：同一用户的写后读在 N 秒内固定走主库。实现简单，但会在主库制造额外读压力，且时间窗是拍脑袋的。

## 七、排查清单

```sql
-- 主库：确认策略与窗口
SHOW VARIABLES LIKE 'binlog_transaction_dependency_tracking';
SHOW VARIABLES LIKE 'transaction_write_set_extraction';

-- 从库：并行配置
SHOW VARIABLES LIKE 'replica_parallel%';
SHOW VARIABLES LIKE 'replica_preserve_commit_order';

-- 从库：谁在干活
SELECT WORKER_ID, SERVICE_STATE, APPLYING_TRANSACTION
FROM performance_schema.replication_applier_status_by_worker;

-- 延迟定位
SHOW REPLICA STATUS\G   -- 看 Retrieved / Executed / Seconds_Behind_Source
```

判读顺序：`Seconds_Behind_Source` 大 → 看 `Executed_Gtid_Set` 是否落后 → 看 worker 是否只有 1 个在跑 → 用 `mysqlbinlog` 抽一段看 `last_committed` 分布 → 回到业务侧找热点行/无主键/大事务。

## 八、面试追问

**Q：`last_committed` 和 `sequence_number` 谁写的？**
主库在写 `GTID_LOG_EVENT` 时算好写入 binlog，从库只是按它调度，自身不重新计算。

**Q：WRITESET 会不会漏判？**
会。它基于 hash 且在有限历史窗口内查冲突，hash 碰撞和窗口溢出都会导致漏判。所以官方仍建议 `replica_preserve_commit_order=ON` 作为安全网，并且不推荐在无主键表上依赖 WRITESET。

**Q：为什么调大 `replica_parallel_workers` 有时反而更慢？**
worker 之间的调度与提交排队会带来上下文切换和锁竞争；在依赖链串行的场景，多出来的 worker 只是空转，还会让 `preserve_commit_order` 的等待更复杂。

## 总结

从库并行回放的瓶颈在主库写 binlog 的那一刻就已经决定了。要提升并行度，顺序是：**保证有主键 → 用 WRITESET → 拆大事务 → 治理热点行 → 再谈 worker 数量**。把 `replica_parallel_workers` 当第一手段，基本等于给塞车的高速公路多画几条车道，入口还是单车道。
