---
title: 【PostgreSQL 深挖】pg_stat_statements 与查询性能归因：queryid 归一化、快照差分与计划漂移
date: 2026-12-07 08:10:00
tags:
  - PostgreSQL
  - 数据库
  - 性能优化
  - 可观测性
  - Java
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 深挖】pg_stat_statements 与查询性能归因

## 前言

PostgreSQL 的性能排查有一个绕不开的扩展：`pg_stat_statements`。几乎每篇 PG 调优文章都会写一句 `CREATE EXTENSION pg_stat_statements;` 然后 `ORDER BY total_exec_time DESC LIMIT 10`。

但真正上线之后你会发现，这个视图有几个非常容易踩的坑：

- 排第一的永远是 `COMMIT`，排第二的是 `BEGIN`；
- 一个慢查询被拆成了 5 个 `queryid`，因为 IN 列表长度不同；
- 明明周末跑批很慢，但 `total_exec_time` 排名里找不到它，因为它一天只跑一次；
- 加完索引后 `mean_exec_time` 降了，但业务变慢，因为 **calls 涨了 10 倍**；
- 视图里有个 `queryid` 突然消失，因为 `pg_stat_statements.max` 满了被淘汰。

这篇文章讲清楚 `pg_stat_statements` 的**数据模型、归一化规则、差分采集方法与计划漂移识别**，并给出 Java 侧的采集实现。

---

## 一、数据模型：它到底记了什么

### 1.1 queryid 是"归一化后的指纹"

PG 会先做**常量归一化**：把字面量替换成 `$1`、`$2`，然后对归一化后的文本做 hash，得到 `queryid`。

```sql
SELECT * FROM t WHERE id = 123 AND status = 'paid';
-- 归一化后：
SELECT * FROM t WHERE id = $1 AND status = $2;
```

所以：

| SQL | queryid |
|---|---|
| `WHERE id = 1` / `WHERE id = 2` | **相同** |
| `WHERE id IN (1,2)` / `WHERE id IN (1,2,3)` | **不同**（列表长度影响文本） |
| `WHERE 1=1 AND id = 1` / `WHERE id = 1` | **不同**（语义等价但文本不同） |
| `LIMIT 10` / `LIMIT 20` | **相同**（LIMIT 值被归一化） |
| 大小写/空白不同 | 相同（解析后归一化） |

**IN 列表长度导致 queryid 分裂**是最常见的困扰：MyBatis 的 `<foreach>` 批量查 3 个 ID 和查 8 个 ID，会生成两个统计条目，各自只占总调用的 1/N，排名都很低，但加起来是热点。解决办法是**按 `query` 文本的 `substring` 前缀聚合**，或者统一用 `= ANY($1)` 数组参数（一个 queryid 覆盖所有长度）。

### 1.2 关键字段

```sql
\d pg_stat_statements
```

| 字段 | 含义 | 用途 |
|---|---|---|
| `queryid` | 归一化指纹 | 聚合主键 |
| `query` | 归一化文本（截断 1024 字节） | 人读 |
| `calls` | 执行次数 | 算 QPS |
| `rows` | 返回/影响行数 | 算平均返回行数 |
| `total_exec_time` | 总执行时间（ms，不含解析） | 排热点 |
| `mean_exec_time` | 平均执行时间 | 看单次成本 |
| `min_exec_time` / `max_exec_time` | 最小/最大 | 看长尾（max 极有用） |
| `stddev_exec_time` | 标准差 | 判断是否"抖动型慢" |
| `shared_blks_hit` / `shared_blks_read` | 共享缓冲命中/读盘 | 判断是否缺索引或缓存不足 |
| `shared_blks_dirtied` / `shared_blks_written` | 脏页/写盘 | 判断写放大 |
| `temp_blks_read` / `temp_blks_written` | 临时文件 IO | 排序/哈希落盘 |
| `wal_bytes` | WAL 生成量 | 写放大、复制压力 |
| `plans` / `total_plan_time` | 计划次数与耗时 | 判断是否解析开销高 |
| `blk_read_time` / `blk_write_time` | 真实 IO 时间 | 需 `track_io_timing=on` |

### 1.3 三个容易忽略的事实

**事实一：`total_exec_time` 是累计值，不是瞬时值。**

它从 `pg_stat_statements_reset()` 或实例启动开始累加。直接排序只能看出"历史总冠军"，看不出"现在正在变慢的查询"。

**事实二：只保留 N 条。**

`pg_stat_statements.max` 默认 5000。超出后**新条目进不来、老条目被淘汰**，且淘汰是"最久未执行"优先。所以批量任务、低频管理查询很容易被挤出榜单。

```sql
SELECT * FROM pg_stat_statements_info;
-- dealloc: 2731  ← 被淘汰的条目数
-- stats_reset: 2026-12-01 03:00:00+08
```

`dealloc` 很大就说明 max 设小了，统计不完整。

**事实三：默认不记录 utility 语句和嵌套语句。**

```ini
pg_stat_statements.track = top      # top | all | none
pg_stat_statements.track_utility = on
pg_stat_statements.track_planning = on
```

`track = top` 只记录客户端直接发出的语句；函数/存储过程内部的语句不单独统计（算在函数调用的总时间里）。排查 PL/pgSQL 里的慢 SQL 要设 `all`，代价是开销显著上升。

---

## 二、正确的归因姿势：四个维度

### 2.1 维度一：总耗时（谁消耗了最多数据库时间）

```sql
SELECT queryid,
       left(query, 80) AS q,
       calls,
       round(total_exec_time::numeric, 1) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       round((total_exec_time / sum(total_exec_time) OVER ()) * 100, 1) AS pct
FROM pg_stat_statements
WHERE query NOT IN ('BEGIN', 'COMMIT', 'SELECT 1')
ORDER BY total_exec_time DESC
LIMIT 20;
```

`pct` 这一列是关键：**Top 5 往往占 70%~90%**。如果 Top 20 加起来只有 30%，说明负载非常分散，优化收益有限，应该转而去治理调用次数。

### 2.2 维度二：单次成本（谁最慢）

```sql
SELECT queryid, left(query, 80), calls,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       round(max_exec_time::numeric, 1) AS max_ms,
       round(stddev_exec_time::numeric, 1) AS sd
FROM pg_stat_statements
WHERE calls > 20
ORDER BY mean_exec_time DESC
LIMIT 20;
```

`mean` 高但 `calls` 低的是"重查询"（报表、批处理）；`mean` 低但 `calls` 极高的是"高频轻查询"（反而可能是整体负载主体）。

**只按 mean 排序是最常见的错误**：一个 200ms 的报表查询每天跑 1 次，一个 2ms 的用户查询每秒 1000 次，后者的总耗时是前者的 8640 倍。

### 2.3 维度三：IO 与临时文件（谁在拖垮磁盘）

```sql
SELECT queryid, left(query, 60),
       calls,
       shared_blks_read,
       temp_blks_written * 8 / 1024 AS temp_mb,
       round(blk_read_time::numeric, 0) AS read_ms
FROM pg_stat_statements
ORDER BY temp_blks_written DESC
LIMIT 15;
```

`temp_blks_written` 大 = 排序/哈希落盘 = `work_mem` 不足或缺少合适索引。这条线能抓到"`ORDER BY` 没有索引导致外部排序"的经典问题。

### 2.4 维度四：计划开销（谁在反复解析）

```sql
SELECT queryid, left(query, 60), calls, plans,
       round(total_plan_time::numeric, 1) AS plan_ms
FROM pg_stat_statements
WHERE total_plan_time > 1000
ORDER BY total_plan_time DESC
LIMIT 15;
```

`plans` 接近 `calls` 说明每次都在重新解析/计划 —— 通常是**没有用 Prepared Statement**（比如 JDBC 的 `prepareThreshold=0`，或者 `preferQueryMode=simple`）。这在短查询上能占到 20%~40% 的总时间。

---

## 三、快照差分：把累计值变成瞬时指标

累计值无法回答"过去 5 分钟哪个查询变慢了"。做法是**周期性快照 + 差分**。

### 3.1 差分 SQL（用临时表存上一份快照）

```sql
-- 采集：把当前快照写入历史表
CREATE TABLE IF NOT EXISTS stmt_snapshot (
  ts          timestamptz NOT NULL,
  queryid     bigint      NOT NULL,
  query       text,
  calls       bigint,
  total_exec_time double precision,
  rows        bigint,
  shared_blks_read bigint,
  temp_blks_written bigint,
  PRIMARY KEY (ts, queryid)
);

INSERT INTO stmt_snapshot
SELECT now(), queryid, query, calls, total_exec_time, rows,
       shared_blks_read, temp_blks_written
FROM pg_stat_statements
WHERE query NOT IN ('BEGIN','COMMIT');
```

```sql
-- 差分：最近 5 分钟 vs 上一个 5 分钟
WITH cur AS (
  SELECT * FROM stmt_snapshot
  WHERE ts = (SELECT max(ts) FROM stmt_snapshot)
), prev AS (
  SELECT * FROM stmt_snapshot
  WHERE ts = (SELECT max(ts) FROM stmt_snapshot WHERE ts < (SELECT max(ts) FROM stmt_snapshot))
)
SELECT c.queryid,
       left(c.query, 70) AS q,
       c.calls - coalesce(p.calls, 0)                          AS delta_calls,
       round((c.total_exec_time - coalesce(p.total_exec_time,0))::numeric, 1) AS delta_ms,
       round(((c.total_exec_time - coalesce(p.total_exec_time,0))
              / nullif(c.calls - coalesce(p.calls,0), 0))::numeric, 2)        AS avg_ms,
       round((((c.total_exec_time - coalesce(p.total_exec_time,0))
              / nullif(c.calls - coalesce(p.calls,0),0))
              / nullif((p.total_exec_time / nullif(p.calls,0)),0) * 100 - 100)::numeric, 0)
         AS pct_vs_prev
FROM cur c LEFT JOIN prev p USING (queryid)
WHERE c.calls - coalesce(p.calls, 0) > 0
ORDER BY delta_ms DESC
LIMIT 20;
```

`pct_vs_prev`（单次耗时相对上一窗口的变化率）是**最有价值的列**：它直接回答"哪个查询正在劣化"。绝对值高但一直稳定的查询不是事故，突然从 2ms 变成 20ms 的才是。

### 3.2 计数器回绕与 reset

`calls`、`total_exec_time` 都是 `bigint`/`double`，正常不会回绕，但 `pg_stat_statements_reset()` 或实例重启会让计数归零。差分时出现**负值**就说明发生了 reset，应丢弃该窗口而不是算出"负耗时"。

```sql
WHERE c.calls >= coalesce(p.calls, 0)   -- 过滤 reset 窗口
```

### 3.3 保留策略

快照表会快速膨胀（5000 queryid × 每 5 分钟一次 = 每天 144 万行）。做法：

- 只存 Top 500（按 delta_ms）+ 所有 `delta_calls > 0` 的新出现条目；
- 分区表按天，保留 7 天；
- 或用 `pg_partman` 自动清理。

---

## 四、计划漂移：同一个 queryid，两种计划

### 4.1 为什么同一个 queryid 会变慢

`pg_stat_statements` 的 `mean_exec_time` 突然翻倍，通常是执行计划变了：

| 原因 | 表现 |
|---|---|
| 统计信息过期 | `pg_stat_user_tables.last_analyze` 很久以前 |
| 数据分布变化 | 某状态值从 1% 涨到 40%，索引选择性崩塌 |
| 参数化计划（generic plan） | 前 5 次用 custom plan，之后切 generic plan |
| `work_mem` / `effective_cache_size` 变更 | 计划成本模型变了 |
| 索引被 drop 或失效 | 计划退化为 Seq Scan |
| 表膨胀 | 实际页数远超 `relpages` 估算 |

### 4.2 定位手段：`auto_explain` 抓实际计划

```ini
shared_preload_libraries = 'pg_stat_statements,auto_explain'
auto_explain.log_min_duration = '500ms'
auto_explain.log_analyze = on
auto_explain.log_buffers = on
auto_explain.log_nested_statements = on
```

抓到的是 **实际执行计划 + 实际行数 + 缓冲命中**，可以直接和 `EXPLAIN` 的估算行数对比，定位"估算 vs 实际"偏差。

### 4.3 参数化计划的陷阱

JDBC 默认 `prepareThreshold=5`：前 5 次用 custom plan（按实际参数生成），第 6 次开始用 generic plan（忽略参数值）。对于**数据倾斜**的字段：

```sql
SELECT * FROM orders WHERE status = $1;
-- status='pending' 占 0.1% → 走索引
-- status='done'    占 60%  → 走全表
```

generic plan 只能选一个，必然对某一类参数不利。解决方案：

- `SET plan_cache_mode = force_custom_plan;`（每次都用 custom plan，代价是计划开销）
- 或者拆成两条 SQL（不同 queryid），各自走各自的最优计划
- 或者让应用传 hint（PG 核心无 hint，需 `pg_hint_plan`）

监控方法：对比 `plans` 与 `calls` 的比值，以及 `total_plan_time / total_exec_time`。generic plan 生效后 `plans` 增长会明显慢于 `calls`。

---

## 五、Java 侧采集实现

### 5.1 用 Micrometer 暴露增量指标

```java
@Component
@RequiredArgsConstructor
public class PgStatementMetrics {

    private final JdbcTemplate jdbc;
    private final MeterRegistry registry;
    private final Map<Long, Snapshot> last = new ConcurrentHashMap<>();

    record Snapshot(long calls, double totalMs, long rows) {}

    @Scheduled(fixedDelay = 60_000)
    public void collect() {
        List<Map<String, Object>> rows = jdbc.queryForList("""
            SELECT queryid, left(query, 120) AS q, calls, total_exec_time, rows
            FROM pg_stat_statements
            WHERE query NOT IN ('BEGIN','COMMIT')
              AND queryid IS NOT NULL
            """);

        for (Map<String, Object> r : rows) {
            long id = ((Number) r.get("queryid")).longValue();
            Snapshot cur = new Snapshot(
                ((Number) r.get("calls")).longValue(),
                ((Number) r.get("total_exec_time")).doubleValue(),
                ((Number) r.get("rows")).longValue());

            Snapshot prev = last.put(id, cur);
            if (prev == null || cur.calls() < prev.calls()) {
                continue;   // 首次出现或发生 reset，跳过
            }
            long dCalls = cur.calls() - prev.calls();
            if (dCalls == 0) continue;
            double dMs = cur.totalMs() - prev.totalMs();

            String sql = ((String) r.get("q")).replaceAll("\\s+", " ");
            Tags tags = Tags.of("queryid", Long.toString(id),
                                "sql", truncate(sql, 80));

            registry.counter("pg.stmt.calls", tags).increment(dCalls);
            registry.timer("pg.stmt.exec", tags)
                    .record(Duration.ofNanos((long) (dMs * 1_000_000 / dCalls)));
        }
    }

    private static String truncate(String s, int n) {
        return s.length() <= n ? s : s.substring(0, n) + "...";
    }
}
```

**注意 `sql` 作为 tag 是危险的**：queryid 种类可能上千，每个 queryid 又带一段 SQL 文本，指标基数会爆炸（参见 Prometheus 基数治理那篇）。生产上应该：

- 只用 `queryid` 做 tag，SQL 文本放日志/字典表；
- 或者预先维护一个"Top 100 queryid → 业务名"的白名单映射，只对这些打 tag，其余归到 `other`。

### 5.2 慢查询告警：只报"劣化"，不报"绝对值"

```java
// 单次耗时相对上一窗口涨幅 > 3 倍且绝对增量 > 200ms，才告警
if (prevAvgMs > 1 && curAvgMs > prevAvgMs * 3 && (curAvgMs - prevAvgMs) > 200) {
    alerting.fire("SQL degradation",
        "queryid=%d avg %.1fms → %.1fms (%d calls)", id, prevAvgMs, curAvgMs, dCalls);
}
```

这样可以把"一直很慢的报表"和"突然变慢的线上查询"区分开，避免告警疲劳。

---

## 六、pg_stat_statements vs 其他工具

| 工具 | 回答什么问题 | 局限 |
|---|---|---|
| `pg_stat_statements` | 哪类 SQL 累计耗时最多、单次多慢 | 无执行计划、无时间序列（需自建） |
| `pg_stat_activity` | 现在正在跑什么、卡在哪 | 瞬时快照，看不到历史 |
| `auto_explain` | 这条 SQL 实际用了什么计划 | 只有慢的，日志量大 |
| `EXPLAIN (ANALYZE, BUFFERS)` | 单条 SQL 的详细执行 | 需手动触发，可能重放副作用 |
| `pg_stat_user_tables` | 表级 seq_scan / idx_scan | 表级粒度，不区分 SQL |
| `pg_stat_statements` + Prometheus | 时间序列、告警 | 需自建采集 |
| `pgbadger` / `pgwatch` | 日志聚合报表 | 依赖日志配置 |

正确组合：**`pg_stat_statements` 找热点 → `auto_explain` 拿计划 → `EXPLAIN ANALYZE` 复现验证 → 索引/改写 → 差分监控看回归**。

---

## 七、和 MySQL 的对应关系

站内已有一篇 `mysql-performance-schema-diagnostics-deep-practice`，两者对照看更清楚：

| 能力 | PostgreSQL | MySQL 8.0 |
|---|---|---|
| SQL 级聚合统计 | `pg_stat_statements` | `performance_schema.events_statements_summary_by_digest` |
| 指纹归一化 | 常量 → `$n` | `DIGEST_TEXT`，常量 → `?` |
| 单次最慢 | `max_exec_time` | `MAX_TIMER_WAIT` |
| 计划次数 | `plans` / `total_plan_time` | 无直接对应 |
| 淘汰机制 | `pg_stat_statements.max` | `performance_schema_digests_size` |
| 需要重启 | `shared_preload_libraries` 需重启 | 默认开启，可动态调 |
| 实际计划 | `auto_explain` | `events_statements_history_long` 的 `EXECUTION_ENGINE`/`PLAN` |

一个显著差异：**MySQL 的 digest 表默认就会统计，PG 需要装扩展 + 改 `shared_preload_libraries` 并重启**。这也是很多 PG 实例上线后才发现没开统计的原因。

---

## 八、面试追问

**Q1：`pg_stat_statements` 的 queryid 怎么算出来的？为什么 IN 列表长度不同会变成两条？**

先做词法/语法解析，把常量替换为 `$n` 占位符，再对归一化文本做 hash。IN 列表的元素个数会改变归一化文本的结构（`IN ($1,$2)` vs `IN ($1,$2,$3)`），所以 hash 不同。要避免分裂，用 `= ANY($1::bigint[])` 传数组。

**Q2：`total_exec_time` 排第一的是 COMMIT，说明什么？**

说明统计包含 utility 语句。`COMMIT` 本身极快，但调用次数等于事务数，累计起来就排前面。分析时应过滤 `BEGIN`/`COMMIT`/`SET`/`ROLLBACK`，或关掉 `track_utility`（但会丢失 DDL 统计）。

**Q3：怎么发现"刚刚变慢"的查询？**

累计值排序看不出趋势。要做周期快照差分：存 `(ts, queryid, calls, total_exec_time)`，用相邻两个窗口算 `delta_ms / delta_calls`，再和上一窗口的单次均值比涨幅。

**Q4：`mean_exec_time` 下降了但业务变慢，可能是什么原因？**

三种常见情况：(1) `calls` 暴涨，单次变快但总量翻倍（比如缓存失效导致穿透）；(2) 慢查询被 `pg_stat_statements.max` 淘汰，均值被"幸存者"拉低；(3) 查询被拆分成了多条（queryid 分裂），每条看起来都快。

**Q5：`shared_blks_read` 高但 `shared_blks_hit` 也高，说明什么？**

说明有大量页被反复读入 Buffer Pool，但缓存不足或访问模式随机。典型是索引扫描回表导致随机 IO，或者 `shared_buffers` 相对工作集太小。要看 `blk_read_time`（需 `track_io_timing`）判断真实 IO 延迟，再决定加索引还是加内存。

**Q6：`pg_stat_statements` 有性能开销吗？**

有。开销主要在：解析后计算指纹、每条语句更新共享哈希表（有锁竞争）、以及 `track_planning=on` 时的计划时间统计。高并发短查询场景下实测 3%~8%。所以生产上通常设 `track = top`、关掉 `track_planning`（除非要查解析开销），并把 `max` 控制在 5000~10000 而不是无限大。

---

## 九、小结

| 要点 | 结论 |
|---|---|
| 数据模型 | 累计计数器 + queryid 指纹，不是瞬时指标 |
| 四个分析维度 | 总耗时、单次成本、IO/临时文件、计划开销 |
| 归因核心 | 快照差分，看"劣化率"而不是"绝对值" |
| 常见陷阱 | IN 列表分裂 queryid、max 淘汰、utility 语句霸榜、generic plan 漂移 |
| 配套工具 | `auto_explain` 拿计划，`pg_stat_activity` 看当下 |
| Java 落地 | 定时差分 + Micrometer，注意 tag 基数 |

`pg_stat_statements` 的价值不在于"排个序看看谁最慢"，而在于它是一份**持续累积的 SQL 级账本**。把账本做成时间序列、把绝对值变成变化率，你才能真正回答"这次发布之后，哪个 SQL 变慢了"这个最有价值的问题。
