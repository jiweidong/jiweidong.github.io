---
title: 【MySQL 底层】MySQL 的四种「并行」深度解析：并行复制、并行扫描、并行 DDL，以及它没有的并行查询
date: 2026-12-26 08:00:00
tags:
  - Java
  - MySQL
  - 并行
  - 复制
  - DDL
  - 性能优化
  - 面试
categories:
  - 数据库
  - MySQL
author: 东哥
---

# 【MySQL 底层】MySQL 的四种「并行」深度解析

## 前言

面试里问「MySQL 支持并行查询吗？」，答案经常在两个极端之间摇摆：有人说「8.0 支持并行」，有人说「MySQL 单线程，没有并行」。两种说法都不完整。

MySQL 社区版的「并行」是**按场景切开的四块，能力边界各不相同**：

| 并行形态 | 相关参数 | 并行对象 | 社区版是否有 |
|---|---|---|---|
| 并行复制 | `replica_parallel_workers`、`replica_parallel_type` | 从库回放 binlog 事务 | ✅ |
| 并行扫描 | `innodb_parallel_read_threads` | `COUNT(*)`（无 WHERE）、`CHECK TABLE` | ✅ |
| 并行 DDL | `innodb_ddl_threads`、`innodb_ddl_buffer_size` | 二级索引构建的扫描/排序阶段 | ✅（8.0.27+） |
| 并行查询执行 | `max_parallel_workers_per_gather` 之类 | 单条 SQL 的算子级并行 | ❌ |

最后一行是关键：PostgreSQL 有 `Gather` 节点、有并行哈希连接、并行聚合；MySQL 社区版的**单条复杂查询仍然是单线程火山模型**（handler API 一次一行、单执行上下文）。HeatWave 的并行查询是另一个产品能力，不在社区版里。

这篇文章把前三种并行的真实边界、参数、内部流程、观测方式和踩坑讲清楚，顺便回答「为什么 MySQL 不做并行查询」和「应用侧怎么补」。

---

## 一、并行扫描：只对 `COUNT(*)` 和 `CHECK TABLE` 微笑

### 1.1 参数与语义

```sql
SHOW VARIABLES LIKE 'innodb_parallel_read_threads';
-- 默认 4，最大 256，0 = 关闭并行读
```

它的官方语义是「**并行聚簇索引读**使用的线程数」，而真正会走这条通路的语句很有限：

- `SELECT COUNT(*) FROM t`（**没有 WHERE 条件**）；
- `CHECK TABLE t`；
- 一些内部一致性检查。

也就是说，它**不是**「所有 SELECT 都能并行」。你写 `SELECT COUNT(*) FROM t WHERE status = 1`，或者 `SELECT SUM(amount) FROM t`，都不会因为调大这个参数而变成并行。

```sql
-- 会（可能）走并行读：无 WHERE 的 COUNT(*)
SELECT COUNT(*) FROM orders;

-- 不会走并行读：有 WHERE、有聚合、有 JOIN
SELECT COUNT(*) FROM orders WHERE created_at >= '2026-01-01';
SELECT SUM(amount) FROM orders;
```

> 注意「可能」：是否真正并行还取决于版本、表是否有聚簇索引、优化器最终选择的索引、以及是否被其他条件（如事务隔离、锁）限制。8.0 的这条通路更多是给「无过滤条件的全表计数」这类运维/统计场景用的。

### 1.2 为什么 `COUNT(*)` 需要它

InnoDB 没有像 MyISAM 那样在元数据里存行数——因为 MVCC 下「有多少行可见」依赖事务快照，不同事务看到的行数可能不同。所以 `COUNT(*)` 必须**真的扫一遍索引**。InnoDB 会选择**最小的二级索引**来扫描（二级索引比聚簇索引窄，IO 更少）。

单线程扫一个几亿行的表，即使全部命中 buffer pool，也要几十秒。并行读的价值就在这：把索引的物理区间切给多个线程，各自计数后汇总。

### 1.3 怎么确认它真的并行了

`EXPLAIN` 不会显示并行度（社区版没有对应字段），可用的观测手段：

1. **看 CPU 与线程**：`pidstat -t -p $(pidof mysqld) 1`，执行期间出现多个 `thread/innodb/...` 线程的 CPU 拉高；
2. **对比关闭前后的耗时**：
   ```sql
   SET GLOBAL innodb_parallel_read_threads = 0;
   -- 执行 COUNT(*)，记录 duration
   SET GLOBAL innodb_parallel_read_threads = 4;
   -- 再执行，记录 duration
   ```
3. **performance_schema**：`events_statements_history_long` 看 `TIMER_WAIT`，同时观察 `threads` 表里短时出现的读线程；
4. **buffer pool 命中率**：并行读会带来短时的 `Innodb_buffer_pool_read_requests` 峰值，如果表不在缓存里，还会带来随机 IO 峰值。

### 1.4 什么情况下不该调大

- **CPU 已经吃满**：并行只是把同一个 CPU 份额分给更多线程，不会创造算力；
- **小表**：线程创建/协调的开销大于收益，几万行的表用 4 线程反而更慢；
- **高并发 OLTP 实例**：一条运维 `COUNT(*)` 开了 32 个线程，会把在线业务的 CPU 抢走。**建议限制在核数的 1/4 以内，并且只让运维账号/只读实例使用**；
- **磁盘吞吐瓶颈**：表不在 buffer pool 时，并行会放大随机读 IOPS，可能拖垮其他查询。

### 1.5 一个真实踩坑

一个 16C 的从库上，监控脚本每 5 分钟对 12 张日志表做 `SELECT COUNT(*)`，`innodb_parallel_read_threads` 被设成 16。某次大促期间从库 CPU 长期 100%，复制延迟从 2 秒涨到 40 秒——原因是并行扫描把 `thread/innodb` 线程铺满了，**复制回放线程抢不到 CPU**。

后来改成：监控改读 `information_schema.tables.TABLE_ROWS` 估算 + 每天低峰做一次精确计数；并行读线程降到 2。这个案例的教训是：**并行读是「用 CPU 换延迟」，在从库上它和复制回放是竞争关系**。

---

## 二、并行 DDL：8.0.27 之后才有的「建索引加速」

### 2.1 参数

```sql
SHOW VARIABLES LIKE 'innodb_ddl_threads';       -- 默认 4，最大 64
SHOW VARIABLES LIKE 'innodb_ddl_buffer_size';   -- 默认 1MB
```

- `innodb_ddl_threads`：在线 DDL 创建二级索引时，扫描 + 排序阶段可用的最大线程数；
- `innodb_ddl_buffer_size`：DDL 排序缓冲的预算，调大减少归并轮次与临时文件，但会占用更多内存。

典型用法：

```sql
ALTER TABLE orders
  ADD INDEX idx_user_created (user_id, created_at),
  ALGORITHM = INPLACE, LOCK = NONE;
```

### 2.2 内部流程：并行到底并行在哪

单线程建二级索引大致是：

1. 扫描聚簇索引，按二级索引键抽取记录；
2. 写入排序缓冲 `row_merge_buf`；
3. 缓冲满 → 排序 → 落成临时文件（run）；
4. 多个 run 归并 → 写入新的二级索引 B+ 树。

并行化发生在第 1~3 步：**多个线程并行扫描聚簇索引的不同区间，各自生成有序 run，最后归并**。多个索引的 `ALTER` 时，也可以在不同索引之间并行（受线程数上限约束）。

所以它的收益取决于：

| 因素 | 影响 |
|---|---|
| 表大小 | 越大越明显（扫描与排序是主要成本） |
| 二级索引数量 | 多个索引可分摊线程 |
| 排序键宽度 | 宽键排序更耗 CPU/内存 |
| CPU 空闲核数 | 没核就白搭 |
| 磁盘临时文件 | run 溢出到磁盘时 IO 是瓶颈，并行收益被 IO 吃掉 |

### 2.3 踩坑清单

**坑 1：把 `innodb_ddl_threads` 当万能加速。**
这个参数只影响**索引构建**。`ADD COLUMN`、`MODIFY COLUMN`、`DROP INDEX`、`TRUNCATE` 等并不会因此变快。`ALGORITHM=INSTANT` 的操作本来就是改元数据，也不走这条通路。

**坑 2：buffer 太小。**
`innodb_ddl_buffer_size` 默认只有 1MB，大表建索引会产生大量临时 run，归并次数变多。建议按 `innodb_ddl_threads × 8~16MB` 估，同时确认 `tmpdir` 所在磁盘有空间——临时文件写满 `tmpdir` 是生产常见事故。

**坑 3：以为并行 DDL 不锁。**
`ALGORITHM=INPLACE, LOCK=NONE` 也需要在**开始和结束**时拿 MDL（metadata lock）。如果此时有长事务持有该表的 MDL，DDL 会排队，并且**阻塞后续所有对该表的查询**（MDL 队列的经典雪崩）。先查 `performance_schema.metadata_locks` 与 `information_schema.innodb_trx` 的长事务，再做 DDL。

**坑 4：主从延迟。**
大表建索引在从库同样执行（除非并行复制能拆开，但 DDL 是一个大事务，通常不能拆），从库复制延迟会飙升。常见做法是先在从库加索引、再切换主库，或者用 gh-ost/pt-osc 这类工具把 DDL 拆成小批。

**坑 5：`innodb_online_alter_log_max_size` 不够。**
在线 DDL 期间并发的 DML 会记入 online alter log，超过该值 DDL 直接失败回滚。表越忙、DDL 越久，越容易撞。

---

## 三、并行复制：和「并行扫描」完全不是一回事

并行复制解决的是「从库回放慢」。三个关键点：

```sql
replica_parallel_workers = 8;
replica_parallel_type = LOGICAL_CLOCK;
replica_preserve_commit_order = ON;
binlog_transaction_dependency_tracking = WRITESET;
```

- **`LOGICAL_CLOCK`**：按主库的 commit 顺序依赖（`last_committed` / `sequence_number`）判断哪些事务可以并行回放；
- **`WRITESET`**：用行级写集合判断冲突，比组提交粒度更细，能拆开更多事务；
- **`replica_preserve_commit_order`**：保证从库最终提交顺序与主库一致（避免并行回放导致的顺序可见性问题）。

它的收益上限取决于**主库组提交的质量**：主库如果是一个接一个提交（`sync_binlog=1` 且无并发），`last_committed` 间距大，并行度就上不去。所以「从库并行」的问题，根子经常在主库的并发模型上。

这部分之前有专篇讲 relay log 与并行回放，这里只强调一个结论：**并行复制是「从库回放」的并行，和 `SELECT` 的执行无关**。看到 `replica_parallel_workers` 就想当然认为「MySQL 有并行查询」，是常见误解。

---

## 四、社区版为什么没有并行查询执行

一句话：**执行器是单线程火山模型，存储引擎的 handler 接口是「一次一行」的拉取协议**。

展开说有三层原因：

1. **执行模型**：`SELECT` 走优化器 → 执行器 → `handler::index_read` 逐行拉取。算子没有「并行实例」的概念，`Exchange`/`Gather` 这种并行执行框架不存在；
2. **存储引擎接口**：InnoDB 的 `ha_innobase` 是单线程上下文，`mtr`、事务、锁都在当前线程；要并行就得改造整个 handler 契约与事务可见性；
3. **优化器代价模型**：并行执行需要为「并行度」建模（启动代价、分区代价、网络/内存），MySQL 的代价模型是基于单线程 IO/CPU 的。

所以 MySQL 8.0 只做了「**特定场景的并行**」：复制（回放）、扫描（只给 COUNT）、DDL（建索引）。**没有**并行 JOIN、并行聚合、并行排序。PostgreSQL 的 `parallel seq scan`/`parallel hash join` 是另一条路。

---

## 五、应用侧怎么补：分片并行 COUNT 的正确姿势

既然不能指望数据库并行，只能在应用层拆。以「大表计数/统计报表」为例：

### 5.1 按主键区间分片并行

```java
public long parallelCount(DataSource ds, long minId, long maxId, int shards, int threads)
        throws Exception {
    ExecutorService pool = Executors.newFixedThreadPool(threads);
    List<Future<Long>> futures = new ArrayList<>();
    long step = (maxId - minId) / shards + 1;
    for (int i = 0; i < shards; i++) {
        long from = minId + i * step;
        long to = Math.min(minId + (i + 1) * step, maxId + 1);
        futures.add(pool.submit(() -> {
            try (Connection c = ds.getConnection();
                 PreparedStatement ps = c.prepareStatement(
                         "SELECT COUNT(*) FROM orders WHERE id >= ? AND id < ?")) {
                ps.setLong(1, from);
                ps.setLong(2, to);
                try (ResultSet rs = ps.executeQuery()) {
                    rs.next();
                    return rs.getLong(1);
                }
            }
        }));
    }
    long total = 0;
    for (Future<Long> f : futures) {
        total += f.get();
    }
    pool.shutdown();
    return total;
}
```

### 5.2 四个必须知道的坑

**坑 1：不是一个事务快照。**
多个连接各自开启 `REPEATABLE READ` 快照，**快照时间点不同**。扫描期间有插入/删除，结果会有偏差。要强一致只能：
- 在单个事务里用一条 SQL（那就不并行）；
- 或接受「近似值」，并在结果里标注误差；
- 或先做一致性快照（如备份库、`SET TRANSACTION ... WITH CONSISTENT SNAPSHOT` 在同一时刻开启所有连接——但跨连接无法共享同一个 read view）。

**坑 2：WHERE 条件让它享受不到 8.0 的并行读，但能享受索引。**
分片查询必须落在主键/索引区间上，否则每个分片都是全表扫描，越并行越慢。分片边界要按数据分布切，不能按「id 均分」然后发现数据全在最后一段（常见于自增 ID 被批量回填过的表）。

**坑 3：连接池被打满。**
`threads` 个连接是从同一个 HikariCP 里拿的。如果业务连接池最大 20，报表拿了 16 个，在线请求就会超时。**报表用独立的数据源/只读实例**，这是硬要求，不是优化。

**坑 4：大结果集与超时。**
`COUNT(*)` 本身不返回大结果集，但如果分片后是 `SUM`/`GROUP BY`，要注意 JDBC `fetchSize`、`max_execution_time`（MySQL 侧 `max_execution_time` 只对 SELECT 生效，单位毫秒）以及应用侧的超时。

### 5.3 更靠谱的替代方案

| 方案 | 一致性 | 成本 | 适用 |
|---|---|---|---|
| `information_schema.TABLES.TABLE_ROWS` | 估算（误差可达 10%~50%） | 极低 | 监控、趋势 |
| 计数表 / 汇总表（写入时维护） | 可做到准实时 | 写放大 | 订单数、库存数等核心指标 |
| 分片并行 SELECT | 最终一致（非同一快照） | 中 | 日报、对账、离线 |
| 只读实例 + 大超时 | 一致（单语句） | 高 | 精确值 |
| 数仓/OLAP | 取决于同步 | 高 | 大规模分析 |

---

## 六、参数速查表

| 参数 | 默认 | 动态 | 作用 | 建议 |
|---|---|---|---|---|
| `innodb_parallel_read_threads` | 4 | 是 | COUNT/CHECK 并行读 | 2~4，从库更保守 |
| `innodb_ddl_threads` | 4 | 是 | 并行建索引 | 核数/2，且 ≤ 8 |
| `innodb_ddl_buffer_size` | 1MB | 是 | DDL 排序缓冲 | 线程数 × 8~16MB |
| `innodb_online_alter_log_max_size` | 128MB | 是 | 在线 DDL 并发 DML 日志 | 大表提前调大 |
| `replica_parallel_workers` | 4 | 是 | 从库回放线程 | 4~8，配合 WRITESET |
| `replica_parallel_type` | LOGICAL_CLOCK | 是 | 并行判定方式 | 保持 LOGICAL_CLOCK |
| `replica_preserve_commit_order` | ON | 是 | 提交顺序 | 保持 ON |

---

## 七、面试追问

**Q1：`innodb_parallel_read_threads` 能让普通 SELECT 变快吗？**
基本不能。它只服务于无 WHERE 的 `SELECT COUNT(*)`、`CHECK TABLE` 这类并行聚簇索引读。普通查询仍然单线程执行。

**Q2：MySQL 为什么不做并行查询？**
执行器是单线程火山模型，handler 接口一次一行；并行执行需要算子级并行框架、并行优化器代价模型、并行事务可见性，改造成本极高。社区版只在复制/扫描/DDL 三个点做了局部并行。

**Q3：并行 DDL 会不会锁表？**
`ALGORITHM=INPLACE, LOCK=NONE` 允许并发 DML，但 DDL 开始和结束需要 MDL，长事务会导致 MDL 等待并阻塞后续查询；因此 DDL 前必须确认没有长事务。

**Q4：`innodb_ddl_threads` 调大一定更快吗？**
不一定。收益受 CPU 空闲核数、排序缓冲、临时文件 IO 限制。buffer 太小会产生大量 run 和归并；磁盘慢时并行只会加剧 IO 竞争。

**Q5：从库并行复制 `LOGICAL_CLOCK` 的并行度由什么决定？**
由主库的组提交质量与事务冲突决定：`last_committed` 相同的一组事务才可能并行；`WRITESET` 能按行级冲突进一步拆分。主库串行提交时，从库并行度上不去。

**Q6：应用层并行 COUNT 有什么一致性风险？**
多个连接各自开启独立快照，扫描期间的数据变更会导致各分片看到的时间点不同，结果不是全局一致快照。需要精确值就单语句执行或查只读快照；否则只能接受近似并标注误差。

**Q7：`SELECT COUNT(*)` 走哪个索引？**
InnoDB 会选择最小的二级索引来扫（如果存在），因为扫描代价更低。并行读的线程数上限由 `innodb_parallel_read_threads` 决定，但实际并行度还受优化器与执行环境限制。

---

## 八、小结

- MySQL 的「并行」要分四类看：复制、扫描、DDL、查询；前三类有，最后一类没有；
- 并行扫描只服务 `COUNT(*)`（无 WHERE）与 `CHECK TABLE`，是「用 CPU 换延迟」，从库上要慎用；
- 并行 DDL 只在 8.0.27+ 的索引构建上生效，注意 buffer、临时文件、MDL 与主从延迟；
- 并行复制是回放层面的事，别和查询执行混为一谈；
- 应用层并行要处理快照一致性、连接池隔离、分片键分布和数据倾斜。

面试时如果被问「MySQL 并行」，能把这四类边界说清楚，比背「支持/不支持」有价值得多。
