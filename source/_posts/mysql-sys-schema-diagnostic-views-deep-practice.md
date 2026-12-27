---
title: 【MySQL 运维】sys schema 诊断视图体系深度实战：把 performance_schema 的原始计数变成能直接看的报告
date: 2026-12-27 08:00:00
tags:
  - MySQL
  - sys schema
  - performance_schema
  - 诊断
  - 监控
  - Java
categories:
  - MySQL
author: 东哥
---

# 【MySQL 运维】sys schema 诊断视图体系深度实战

## 前言

打开 `performance_schema`，你会看到一张 `events_statements_summary_by_digest`：`SUM_TIMER_WAIT=3812345678900000`（皮秒）、`SUM_ROWS_EXAMINED=9823411`、`SUM_NO_INDEX_USED=17`。三个值都对，但你没法一眼看出「哪条 SQL 最拖后腿、是不是全表扫描、有没有用临时表排序」。

`sys` schema 就是为解决这件事而生的：**它是官方维护的一组视图 + 存储过程，把 `performance_schema` 的原始计数器翻译成人类可读的报告**。DBA 日常说的「看一下 `statements_with_full_table_scans`」「用 `schema_unused_indexes` 清理索引」，指的都是 `sys` 里的对象。

这篇文章讲清楚三层东西：

1. `sys` 的定位与实现：为什么很多视图有 `x$` 前缀，格式化版多做了什么；
2. 十个真正好用的诊断视图 + `statement_performance_analyzer` 的 delta 快照玩法（含一个绝大多数人踩过的坑：`history_long` 默认是关的）；
3. 在 Java 侧把它接成指标的逻辑：权限、窗口、开销、以及「采集系统自己别成为慢 SQL 来源」。

> 与既有 `mysql-performance-schema-diagnostics-deep-practice.md` 的分工：那篇讲的是 `performance_schema` 表本身的分类、instrument 开关与原始字段语义；本篇讲它上面的**视图层**，以及怎么把视图输出变成巡检与告警。

---

## 一、sys schema 到底是什么

### 1.1 三层结构

```
performance_schema  →  底层计数器（实例级、线程级、语句摘要级）
        ↓
   sys 视图          →  人类可读的视图（格式化 + 聚合 + 排序）
        ↓
   sys 存储过程/函数  →  如 statement_performance_analyzer、extract_schema_from_file_name
        ↓
   你的监控 / Java 巡检
```

`sys` 里有两类同名视图：

| 视图 | 含义 | 用途 |
|---|---|---|
| `statements_with_full_table_scans` | 格式化视图 | 人看，已做单位换算、已做 `LIMIT` 之外的排序 |
| `x$statements_with_full_table_scans` | 原始视图 | 程序用，不做单位换算、不做格式化，字段更"硬" |

格式化版内部就是 `SELECT ... FROM x$视图` 再套一层 `FORMAT_BYTES()`、`FORMAT_PICO_TIME()`、`ROUND(..., n)`。**所以写监控应该查 `x$` 版**：避免字符串格式化、避免字段被截断成 "12.34 MiB"，直接拿到数值做差和阈值比较。

### 1.2 一个格式化视图的真身

```sql
-- 简化后的 definitions 片段，以 statement_analysis 为例
SELECT
    query,
    exec_count,
    sys.format_pico_time(total_latency) AS total_latency,
    sys.format_pico_time(avg_latency)   AS avg_latency,
    rows_sent,
    rows_examined
FROM sys.x$statement_analysis
ORDER BY total_latency DESC;
```

三个符号含义先记住：

- `FORMAT_PICO_TIME(190000000000)` → `3.53 μs`？不，是 `190 s` 级别，具体按数量级换算成 `μs/ms/s`；
- `FORMAT_BYTES(1073741824)` → `1.00 GiB`；
- 时间单位来自 `performance_schema` 的 `TIMER`：**皮秒**（`performance_schema` 的 `timer` 单位即皮秒）。

### 1.3 sys_config：视图的行为是用一行配置控制的

`sys_config` 里能改的典型项：

| 配置键 | 默认 | 作用 |
|---|---|---|
| `statements_percentile` | `95` | `*_with_*` 视图里"高延迟" percentile 的取值 |
| `statement_truncate_len` | `64` | `statement_analysis.query` 截断长度（超过就 `...`） |
| `diagnostics.allow_i_s_tables` | `OFF` | 诊断函数是否允许扫 `information_schema` |
| `ps_thread_trx_info.max_length` | `65535` | 线程事务信息长度 |

```sql
UPDATE sys.sys_config SET value = '95' WHERE variable = 'statements_percentile';
```

> 注意：`sys_config` 的更新会触发触发器记录 `set_user`/`set_time`，而且**默认每次实例重启/`sys` 被重装时会回到默认值**（部分参数不持久化到 mysqld-auto.cnf）。把它纳入你的初始化脚本或 `mysql-oid` 式配置管理。

---

## 二、十个真正会用的诊断视图

### 2.1 语句侧

```sql
-- 1) 最贵的 20 条（按总延迟）
SELECT query, exec_count, total_latency, avg_latency,
       rows_sent, rows_examined
FROM sys.statement_analysis
ORDER BY total_latency DESC LIMIT 20;

-- 2) 全表扫描 TOP（rows_examined/rows_sent 比例 > 1000 的）
SELECT query, exec_count, rows_sent, rows_examined,
       ROUND(rows_examined / GREATEST(rows_sent, 1), 1) AS exam_ratio
FROM sys.statements_with_full_table_scans
ORDER BY exec_count DESC LIMIT 20;

-- 3) 临时表 + 磁盘临时表
SELECT query, exec_count, tmp_tables, tmp_disk_tables
FROM sys.statements_with_temp_tables
ORDER BY tmp_disk_tables DESC LIMIT 20;

-- 4) 排序
SELECT query, exec_count, sort_merge_passes, avg_sort_rows
FROM sys.statements_with_sorting
ORDER BY sort_merge_passes DESC LIMIT 20;

-- 5) 有错误/警告的语句
SELECT query, exec_count, sum_errors, sum_warnings
FROM sys.statements_with_errors_or_warnings
ORDER BY sum_errors DESC LIMIT 20;
```

面试常被问的判断题：`rows_examined / rows_sent` 高就一定是索引问题？——不是。三个反例：

1. 分页 `LIMIT 10 OFFSET 100000`：`rows_examined` 大是语义决定的（要跳过 10 万行）；
2. 大表 `COUNT(*)`、`GROUP BY` 聚合：行数本来就多；
3. `rows_sent` 为 0 的 `USE INDEX` 空扫码 → `GREATEST(...,1)` 让比例虚高。

**正确的判据是「同一 query digest 的历史基线偏离」**，或者配合 `EXPLAIN ANALYZE` 看实际扫描行数（见 `mysql-explain-analyze-plan-deviation-deep-dive.md`）。

### 2.2 锁与阻塞

`sys.innodb_lock_waits` 大概是 DBA 最爱的视图，因为它**已经帮你把 blocker 找出来了**，还给了 KILL 语句：

```sql
SELECT
    wait_age, waiting_pid, waiting_query, waiting_lock_mode,
    blocking_pid, blocking_query, blocking_lock_mode,
    sql_kill_blocking_query
FROM sys.innodb_lock_waits
ORDER BY wait_age DESC;
```

字段关系（都是 InnoDB 事务视角）：

| 列 | 来源 | 注意 |
|---|---|---|
| `waiting_trx_id` / `blocking_trx_id` | `information_schema.innodb_trx` | 8.0 后 `trx_id` 是自增伪列 |
| `waiting_lock_id` / `blocking_lock_id` | `performance_schema.data_lock_waits` | 8.0 起 `INNODB_LOCKS` 已移除 |
| `sql_kill_blocking_query` | 生成的 `KILL <trx_id>` 还是 `KILL <pid>` | **`kill <trx_id>` 是 8.0 支持的，它杀事务不杀连接** |

Java 侧的常见误用：拿到 `blocking_pid` 就直接执行 `KILL CONNECTION`，把连接池健康连接杀掉 → Hikari 报 `CommunicationsException` 一屏。**优先 `KILL QUERY`，其次 `KILL <trx_id>`，最后才是 `KILL CONNECTION`。**

### 2.3 索引治理

```sql
-- 完全没用过的索引（自上次统计重置起）
SELECT * FROM sys.schema_unused_indexes LIMIT 50;

-- 冗余索引（A(a,b) 与 A(a) 同时存在）
SELECT table_schema, table_name, redundant_index_name, redundant_index_columns,
       dominant_index_name, sql_drop_index
FROM sys.schema_redundant_indexes LIMIT 50;

-- 每个索引的读/写代价
SELECT table_name, index_name, rows_selected, rows_inserted,
       rows_updated, rows_deleted, rows_read
FROM sys.schema_index_statistics
ORDER BY rows_read DESC LIMIT 30;
```

三个坑，必须说清楚：

1. **`schema_unused_indexes` 的"未使用"只覆盖实例启动（或统计被重置）以来的观测**，冷备库、月度报表、季度对账用的索引都会误判为无用；
2. 主键与唯一约束不会被列入，但**"看起来冗余"的唯一索引可能承载业务约束**（`UNIQUE` 的语义检查），删前看 `non_unique` 与 `CHECK_CONSTRAINT` 类逻辑；
3. `sys.schema_index_statistics` 的数据来自 `performance_schema.table_io_waits_summary_by_index_usage`，**它记录的是 InnoDB 页 IO 行为，不是"索引是否被使用"**；`rows_selected` 是行级计数，别把它当执行次数。

### 2.4 IO 与内存

```sql
-- 哪个文件 IO 最多
SELECT file, count_read, count_write, total_read, total_write
FROM sys.io_global_by_file_by_bytes
ORDER BY total_read + total_write DESC LIMIT 20;

-- InnoDB 缓冲池里谁占得最多
SELECT table_schema, table_name, allocated, data_size, pages,
       pages_hashed, pages_old
FROM sys.innodb_buffer_stats_by_table
ORDER BY allocated DESC LIMIT 20;
```

`innodb_buffer_stats_by_table` 的 `allocated` 是**该表在 buffer pool 中的占用**，不是表的数据大小。用它做"大表清理"是错的，但用它做"发布后某张临时大表顶爆 buffer pool"是对的。

---

## 三、statement_performance_analyzer：会做差值才叫分析

`sys.statement_performance_analyzer` 是 `sys` 里最有价值的存储过程，用它可以拿出**一段时间的增量报告**，而不是实例启动以来的累计值。

### 3.1 标准三步法

```sql
-- 第 1 步：建快照（把当前 history_long 的语句快照到临时/持久表）
CALL sys.statement_performance_analyzer('snapshot', 'tmp_snapshot_1', SYSDATE(), NULL, NULL, NULL);

-- ... 等待 1~5 分钟，或者让业务跑一个完整周期 ...

-- 第 2 步：再建一个
CALL sys.statement_performance_analyzer('snapshot', 'tmp_snapshot_2', SYSDATE(), NULL, NULL, NULL);

-- 第 3 步：算差值并输出报告
CALL sys.statement_performance_analyzer('delta', 'tmp_snapshot_2', 'tmp_snapshot_1', NULL, 'TEXT', @report);
SELECT @report;
```

### 3.2 那个必踩的坑：history_long 默认关闭

```sql
SELECT NAME, ENABLED FROM performance_schema.setup_consumers
WHERE NAME LIKE '%statements%';
```

默认情况下：

| consumer | 默认 | 说明 |
|---|---|---|
| `events_statements_current` | ON | 当前语句 |
| `events_statements_history` | ON | 每线程 10 条 |
| `events_statements_history_long` | **OFF** | 全局 2048 行，**analyzer 的 snapshot 依赖它** |
| `events_statements_summary_by_digest` | 常开（表始终存在） | 摘要，`statement_analysis` 用的就是它 |

**所以默认配置下跑 `statement_performance_analyzer('snapshot')` 你会发现快照是空的或数量极少。** 要先开：

```sql
UPDATE performance_schema.setup_consumers
SET ENABLED = 'YES'
WHERE NAME = 'events_statements_history_long';

-- 或者在 my.cnf 里持久化
-- performance_schema_consumer_events_statements_history_long = ON
```

代价：`events_statements_history_long` 的行数由 `performance_schema_events_statements_history_long_size` 控制（默认 2048，8.0），多开它会吃一些内存；而且**它是个环形缓冲**，一旦写入速度超过环形容量，你会发现两次快照的数量对不上——这是"增量不准"的第一个原因。

### 3.3 更稳的替代：直接对 digest 摘要做差分

`events_statements_summary_by_digest` 是常开的，字段都是累计值（`COUNT_STAR`、`SUM_TIMER_WAIT`、`SUM_ROWS_EXAMINED`...）。自己存两次快照做差，比依赖环形缓冲可靠得多：

```sql
-- 写入快照表
INSERT INTO anops.stmt_digest_snapshot (
    snapshot_ts, digest, schema_name, digest_text,
    count_star, sum_timer_wait, sum_rows_examined, sum_rows_sent,
    sum_no_index_used, sum_select_scan, sum_sort_rows, sum_created_tmp_tables
)
SELECT NOW(), DIGEST, SCHEMA_NAME, DIGEST_TEXT,
       COUNT_STAR, SUM_TIMER_WAIT, SUM_ROWS_EXAMINED, SUM_ROWS_SENT,
       SUM_NO_INDEX_USED, SUM_SELECT_SCAN, SUM_SORT_ROWS, SUM_CREATED_TMP_TABLES
FROM performance_schema.events_statements_summary_by_digest;
```

Java 侧就是这么做的（见第六节）。

### 3.4 format 参数

```sql
CALL sys.statement_performance_analyzer('overall', NULL, NULL, NULL, 'JSON', @r);
SELECT JSON_PRETTY(@r);
```

`in_format` 支持 `RAW`、`TEXT`、`JSON`（8.0 支持 JSON 输出）。**生产里做自动化，直接要 JSON 比解析 `TEXT` 表格靠谱**，`TEXT` 的列宽会随着数值长度错位。

---

## 四、性能开销与七个真实的坑

### 4.1 P_S 的四个内存参数

| 参数 | 默认（8.0） | 影响 |
|---|---|---|
| `performance_schema_max_digest_length` | 1024 | **归一化 SQL 后保留的长度，超过被截断** |
| `performance_schema_max_sql_text_length` | 1024（8.0.24+） | 摘要表里保存原始 SQL 的长度 |
| `performance_schema_events_statements_history_size` | 10 | 每线程历史条数 |
| `performance_schema_events_statements_history_long_size` | 2048 | 全局环形条数 |

**坑 1：digest 截断导致"明明是两条 SQL 却合并成一条"**。1000 个 IN 元素的 SQL，归一化后前 1024 字符的 `?` 都一样，后半段的表名/列名被截掉 → 两条不同的 SQL 同一 digest。诊断时要看 `DIGEST_TEXT` 是否以 `...` 结尾。

**坑 2：`digest_text` 里全是 `?`，看不到参数值**。要看具体值去 `events_statements_history` / `history_long` 的 `SQL_TEXT`，或者慢日志。

**坑 3：`statements_with_full_table_scans` 会漏**。它基于 `SUM_NO_INDEX_USED` 与 `SUM_SELECT_SCAN`，一张 3 行的配置表全表扫描完全正常，但它也会出现在列表里；反过来，`WHERE id BETWEEN` 命中索引但扫描了大量行，不算 full scan，却可能才是最贵的。

**坑 4：`FORMAT_BYTES` 单位换算在监控里要原值**。所以用 `x$` 视图。

**坑 5：别在业务高峰跑 `innodb_buffer_stats_by_table`**。它要遍历 buffer pool 的页，百万级页的表上会有明显延迟（有报告在千万页规模下秒级）。放到低峰，或者只查 `ORDER BY allocated DESC LIMIT 10`（视图内部仍然全量聚合，`LIMIT` 不帮它）。

**坑 6：权限**。普通 Java 业务账号通常只有业务库权限，读 `sys.*` 与 `performance_schema.*` 会报 `SELECT command denied`。**给巡检账号单独授权，不要给业务账号开 P_S 权限**：

```sql
CREATE USER 'inspect_rw'@'10.0.%' IDENTIFIED WITH caching_sha2_password BY '***';
GRANT SELECT ON sys.* TO 'inspect_rw'@'10.0.%';
GRANT SELECT ON performance_schema.* TO 'inspect_rw'@'10.0.%';
GRANT SELECT ON anops.* TO 'inspect_rw'@'10.0.%';
```

**坑 7：`sys` 视图之间的 JOIN 有成本**。它们每次查询都在聚合 P_S 表（部分有内部临时表），别搞"一个页面刷新 40 次 sys 查询"。把结果缓存到自己的指标表，或者只在 1 分钟级采集。

---

## 五、从「看视图」到「能定位」：三个真实案例

### 案例 1：晚高峰 3 个原因不明的 lock wait

```sql
SELECT wait_age, waiting_pid, waiting_query, blocking_pid,
       blocking_query, sql_kill_blocking_connection
FROM sys.innodb_lock_waits
ORDER BY wait_age DESC LIMIT 3;
```

结果 blocker 是 `UPDATE order SET status = 1 WHERE user_id = 123`，但它**没走索引**（`key = NULL`），锁住了全表扫描过的行 → 所有下单卡住。`sys` 视图一秒给出 blocker，剩下的 `EXPLAIN` 是第二步。这个案例的教训是：`innodb_lock_waits` 是"发现"，不是"根因"，根因要落到执行计划。

### 案例 2：临时表磁盘落盘

```sql
SELECT query, exec_count, tmp_tables, tmp_disk_tables,
       tmp_table_size / 1024 / 1024 AS avg_tmp_mb
FROM sys.statements_with_temp_tables
ORDER BY tmp_disk_tables DESC LIMIT 10;
```

`tmp_disk_tables > 0` 且 `avg_tmp_mb` 接近 `tmp_table_size` → 除了调参数，优先看是不是 `GROUP BY` 大字段、`SELECT *` 带 TEXT/BLOB 列。**调大 `tmp_table_size` 是最贵的解法**（内存放大到每个连接）。

### 案例 3：「索引没使用」但删了就慢

`schema_unused_indexes` 列出 `idx_create_time`。运维删了，结果每个月 1 号的报表 SQL 开始全表扫。所以：

- 删索引前必须**跨一个完整业务周期**（至少一个月）观察；
- 更稳的做法是 `ALTER TABLE ... ALTER INDEX ... INVISIBLE`（8.0 支持），观察一个周期再决定删，8.0 的优化器会忽略不可见索引但**仍然维护它**，回滚成本是一次 `VISIBLE`。

---

## 六、Java 侧：把 sys 视图接成指标

### 6.1 采集设计

| 项 | 建议 |
|---|---|
| 采集频率 | 30~60s（P_S 聚合是同步快照，别太频繁） |
| 单次行数 | TOP 20（`ORDER BY total_latency DESC LIMIT 20`） |
| 连接 | 独立数据源，池大小 1，`connectionTimeout=2s` |
| 超时 | 每条查询 `SET SESSION max_execution_time=2000`（MySQL 5.7.8+/8.0 支持 SELECT 超时） |
| 出口 | Micrometer `Gauge`/`Timer` + 只带 digest 前 80 字符的 tag |
| 权限 | 只读巡检账号 |

### 6.2 代码

```java
@Repository
public class SysStatementCollector {

    private final JdbcTemplate jdbc;               // 独立数据源，1 条连接
    private final MeterRegistry meters;

    private static final String SQL = """
        SELECT DIGEST,
               LEFT(DIGEST_TEXT, 120)                        AS query_head,
               COUNT_STAR                                    AS exec_count,
               SUM_TIMER_WAIT                                AS total_ps,
               AVG_TIMER_WAIT                                AS avg_ps,
               SUM_ROWS_EXAMINED                             AS rows_examined,
               SUM_ROWS_SENT                                 AS rows_sent,
               SUM_NO_INDEX_USED                             AS no_index,
               SUM_CREATED_TMP_DISK_TABLES                   AS tmp_disk
        FROM performance_schema.events_statements_summary_by_digest
        WHERE SCHEMA_NAME IS NOT NULL
          AND DIGEST IS NOT NULL
        ORDER BY SUM_TIMER_WAIT DESC
        LIMIT 20
        """;

    public void collect() {
        // 避免长查询拖垮采集线程
        jdbc.execute("SET SESSION max_execution_time = 2000");

        List<StatementDigest> top = jdbc.query(SQL, (rs, i) -> new StatementDigest(
                rs.getString("DIGEST"),
                rs.getString("query_head"),
                rs.getLong("exec_count"),
                rs.getLong("total_ps"),
                rs.getLong("avg_ps"),
                rs.getLong("rows_examined"),
                rs.getLong("rows_sent"),
                rs.getLong("no_index"),
                rs.getLong("tmp_disk")));

        for (StatementDigest d : top) {
            Tags tags = Tags.of(
                    "digest", d.digest().substring(0, Math.min(12, d.digest().length())),
                    "q", d.queryHead().replaceAll("\\s+", " "));

            // 皮秒 → 秒（Timer 用秒）
            meters.gauge("mysql.stmt.total_seconds", tags,
                    d, x -> x.totalPs() / 1_000_000_000_000d);
            meters.gauge("mysql.stmt.avg_seconds", tags,
                    d, x -> x.avgPs() / 1_000_000_000_000d);
            meters.gauge("mysql.stmt.rows_examined", tags, d, StatementDigest::rowsExamined);
            meters.gauge("mysql.stmt.no_index_used", tags, d, StatementDigest::noIndex);

            double ratio = d.rowsExamined() / (double) Math.max(1, d.rowsSent());
            if (ratio > 500 && d.rowsExamined() > 10_000) {
                log.warn("possible full scan digest={} ratio={} execcnt={} q={}",
                        d.digest().substring(0, 12), ratio, d.execCount(), d.queryHead());
            }
        }
    }

    public record StatementDigest(String digest, String queryHead, long execCount,
                                  long totalPs, long avgPs, long rowsExamined,
                                  long rowsSent, long noIndex, long tmpDisk) {}
}
```

### 6.3 增量（delta）而不是累计值

累计值的问题：一条 SQL 从周一跑到周日，累计时间只增不减，你永远看不出"现在慢了"。用同一张摘要表做两次采集，差值得出**窗口内的平均延迟**：

```java
public record Snapshot(long ts, Map<String, long[]> byDigest) {}

public Map<String, Delta> diff(Snapshot before, Snapshot after) {
    Map<String, Delta> out = new HashMap<>();
    after.byDigest().forEach((digest, now) -> {
        long[] prev = before.byDigest().getOrDefault(digest, new long[4]);
        long execs = now[0] - prev[0];
        if (execs <= 0) return;
        long ps = now[1] - prev[1];
        out.put(digest, new Delta(
                execs,
                ps / 1_000_000_000_000d,            // 窗口内总秒数
                ps / 1_000_000_000_000d / execs,     // 窗口内平均秒/次
                now[2] - prev[2]                     // 窗口内扫描行
        ));
    });
    return out;
}

public record Delta(long execs, double totalSeconds, double avgSeconds, long rowsExamined) {}
```

这样你能得到两个重要告警：

- `窗口平均延迟 / 历史 7 天同窗口 P95` 的偏离倍数；
- `窗口扫描行 / 窗口返回行` 比值的突变（索引失效的典型信号）。

### 6.4 DTO 落库 vs 直接指标

两种都可，取舍：

| 方式 | 好处 | 代价 |
|---|---|---|
| 直接 Micrometer | 简单、接 Prometheus 即用 | 高基数风险（digest tag）；历史保留由 TSDB 决定 |
| 落快照表 + 离线分析 | 能算 7 日基线、能回放 | 需要自己建表、清理、聚合 |

推荐：**指标只放聚合维度（实例、schema、ratio 分桶），明细落快照表**，digest 不直接进 tag。

---

## 七、面试常见追问

**Q1：sys 和 performance_schema 的关系？**
`sys` 是建在 `performance_schema`（与 `information_schema`）之上的视图/存储过程集合，本身不存数据。`performance_schema` 是原始 instrumentation，`sys` 负责聚合、格式化、给出"可读的结论"。

**Q2：为什么有 `x$` 前缀的视图？**
`x$` 版是不做格式化的原始数据，供程序/其他视图使用；非 `x$` 版套了 `FORMAT_BYTES`/`FORMAT_PICO_TIME`/`ROUND`，给人看。监控取数应该用 `x$`。

**Q3：`statement_analysis` 的数据从哪来？**
`performance_schema.events_statements_summary_by_digest`，按 digest 归一化聚合。`digest` 相同意味着"结构相同、参数不同"，所以它是"哪类 SQL"的维度，不是"某次执行"。

**Q4：为什么开启 `statement_performance_analyzer('snapshot')` 没数据？**
`events_statements_history_long` consumer 默认 OFF，而 snapshot 依赖它。要么开 consumer（注意环形缓冲 2048 行会覆盖），要么自己用 digest 摘要表做差分。

**Q5：`schema_unused_indexes` 能直接用来删索引吗？**
不能。它的观测窗口是实例启动/统计重置以来，覆盖不了冷查询和周期报表；且只看 InnoDB 索引使用统计。流程应该是：观察 ≥1 个完整业务周期 → `INVISIBLE` 灰度 → 再看一个周期 → 才删。

**Q6：`innodb_lock_waits` 为什么比查 `innodb_trx` 好用？**
它把"谁等谁"从 `data_lock_waits` 里做了解析，直接给出 blocker 和生成的 KILL 语句，还能看 `waiting_lock_mode`/`blocking_lock_mode`。但注意它给的是"当前瞬间"，锁等待是毫秒级的，采样可能看不到——要长期看就用 `events_waits_summary_global_by_event_name` 里的锁事件聚合。

**Q7：`digest` 截断的后果是什么？**
`performance_schema_max_digest_length`（默认 1024）不够长时，长 SQL 的 digest_text 会被截断，不同 SQL 可能归一化成同一个 digest → 多条 SQL 的数据被合并，看起来"这条 SQL 执行次数特别多、平均延迟特别低"。上线前要评估最长 SQL 长度。

**Q8：sys 视图有性能开销吗？**
有。它是查询时动态聚合 P_S 表，部分视图有内部临时表与排序。大的聚合（如 `innodb_buffer_stats_by_table`）在页数多的实例上会拖慢。别在高峰跑，别高频跑，别做成页面实时查。

---

## 八、小结

- `sys` = `performance_schema` 的**可读视图层**，诊断应该从这里开始，而不是从 P_S 原始表开始；
- 程序取数用 `x$` 视图（原始数值），人看用普通视图（格式化）；
- `statement_performance_analyzer` 是增量分析的正确姿势，但**默认 `history_long` 是关的**，这是最常见的"为什么没数据"；
- 更可控的方案是自己定时快照 `events_statements_summary_by_digest` 做差分，Java 侧 20 行代码就能拿到窗口平均延迟；
- `schema_unused_indexes` / `schema_redundant_indexes` 是**候选清单**，不是决策；删前必须用 `INVISIBLE` 灰度一个完整业务周期；
- 采集侧要控制频率、行数、超时与权限，别让巡检本身变成慢 SQL 源头。

把 `sys` 的这套视图用起来，你对 MySQL 的问题定位就从"感觉慢"变成"窗口内平均延迟涨了 4 倍、扫描/返回比 1200、索引名对得上"——这才是能写进复盘报告的结论。
