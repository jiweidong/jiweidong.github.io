---
title: 【MySQL 底层】优化器 Trace 与代价模型深度实战：JOIN 顺序、索引取舍与代价常量全解析
date: 2026-11-29 08:05:00
tags:
  - Java
  - MySQL
  - 优化器
  - 执行计划
  - 性能调优
categories:
  - MySQL
author: 东哥
---

# 【MySQL 底层】优化器 Trace 与代价模型深度实战

## 前言

线上慢查询排查到一定程度，一定会遇到这类问题：

- `EXPLAIN` 明明显示 `key: idx_status`，但优化器就是不用，走了全表扫描；
- 同一条 SQL，参数从 `status=1` 换成 `status=2`，执行计划彻底变了；
- 三表 JOIN 的顺序看起来"明显更差"，但优化器坚持这么排；
- 加了一个 `ORDER BY`，索引选择突然从 A 换成了 B。

这时候再盯着 `EXPLAIN` 已经没用了——**`EXPLAIN` 给你的是结论，优化器 trace 给你的是推导过程**。

这篇文章讲清楚三件事：

1. `optimizer_trace` 打开后，那一大坨 JSON 到底该怎么读；
2. 优化器是拿什么"尺子"在比较两个计划的（代价模型常量）；
3. 为什么它的估算会和现实差 10 倍，以及工程上怎么安全地用它。

> 与站内《EXPLAIN ANALYZE 计划偏差》一篇的分工：那篇讲"计划为什么和实际执行不一样"，本篇讲"优化器为什么选出这个计划"——即代价计算与搜索过程本身。

---

## 一、optimizer_trace：结论背后的推导链

### 1.1 打开与读取

```sql
-- 只对当前会话生效，务必不要全局打开
SET optimizer_trace = 'enabled=on';
SET optimizer_trace_max_mem_size = 1048576;   -- 默认 1MB，超出会截断

SELECT * FROM t_order WHERE user_id = 10086 AND status = 1 ORDER BY created_at DESC LIMIT 20;

SELECT TRACE FROM information_schema.OPTIMIZER_TRACE\G
```

`OPTIMIZER_TRACE` 表有四个字段，每一个都有用：

| 字段 | 含义 | 排障价值 |
|---|---|---|
| `QUERY` | 被跟踪的 SQL 原文 | 确认抓到的是哪条（含常量） |
| `TRACE` | JSON 格式的完整推导过程 | 主体 |
| `MISSING_BYTES_BEYOND_MAX_MEM_SIZE` | 因超出上限被丢弃的字节数 | **非 0 说明你看到的是残缺 trace** |
| `INSUFFICIENT_PRIVILEGES` | 权限不足（需要 `PROCESS` 权限） | 为 1 时 TRACE 为空 |

三个使用上的硬约束，先记住：

1. **只保留最后一条语句**。会话里再执行任何 SQL，之前的 trace 就被覆盖了。所以采集时必须"执行 SQL → 立刻读 trace"。
2. **会话级**。`SET GLOBAL` 会影响所有连接，生产上绝对禁止。
3. **有内存上限**。复杂 SQL 的 trace 轻松几 MB，被截断的部分正是最关键的 `considered_execution_plans`。临时调大到 4MB 再采集。

`SET optimizer_trace='features=...'` 还能按需开子模块，默认是：

```
greedy_search=on,range_optimizer=on,dynamic_range=on,repeated_subselect=on
```

排查 `IN (子查询)` 相关问题时，`repeated_subselect` 是必开的；只关心索引选择时关掉 `greedy_search` 能让 JSON 小一个数量级。

### 1.2 JSON 的三段骨架

不管 SQL 多复杂，trace 顶层永远是三段：

```
join_preparation         -- 准备阶段：条件改写
join_optimization        -- 优化阶段：估算 + 搜索（重点）
join_execution           -- 执行阶段：临时表、排序、聚合
```

`join_preparation` 里最值得看的是 `condition_processing`：

```json
{
  "condition_processing": {
    "condition": "WHERE",
    "original_condition": "t1.user_id = 10086 and t1.status = 1",
    "steps": [
      { "transformation": "equality_propagation", "resulting_condition": "..." },
      { "transformation": "constant_propagation",  "resulting_condition": "..." },
      { "transformation": "trivial_condition_removal", "resulting_condition": "..." }
    ]
  }
}
```

很多"索引为什么没用"的答案就在这里：**你的条件被改写了**。

- `equality_propagation`：`a.id = b.a_id AND b.a_id = 5` 会推出 `a.id = 5`；
- `constant_propagation`：`a.x = 5 AND a.x = b.y` 推出 `b.y = 5`；
- `trivial_condition_removal`：`1=1`、恒真条件被删。

如果改写后某个条件变成了 `(t1.status = 1 or t1.status is null)` 这种**不可索引形式**，后面的索引选择自然就没它什么事了。

---

## 二、join_optimization：一行一行读懂它

这是 trace 的主体。结构大致是：

```
join_optimization
├── condition_processing
├── table_dependencies          -- 表之间的依赖（外连接决定顺序）
├── rows_estimation             -- 每张表的行数估算 + 可选访问路径
│   ├── table_scan              -- 全表扫描代价
│   ├── potential_range_indexes -- 哪些索引"理论上"可用
│   ├── best_covering_index_scan
│   └── analyzing_range_alternatives
│       └── range_scan_alternatives[]  -- 每个 range 的 rows/cost/chosen/cause
├── considered_execution_plans[] -- 逐个 JOIN 顺序的枚举与剪枝
└── best_join_execution_plan
```

### 2.1 rows_estimation：行数是怎么"猜"出来的

```json
{
  "table": "`t_order`",
  "table_scan": { "rows": 1_284_503, "cost": 129_530 },
  "potential_range_indexes": [
    { "index": "PRIMARY", "usable": false, "cause": "not_applicable" },
    { "index": "idx_user_status_time", "usable": true,
      "key_parts": ["user_id", "status", "created_at"] }
  ],
  "best_covering_index_scan": { "index": "idx_user_status_time", "cost": 41_233, "chosen": true }
}
```

`table_scan.rows` 来自**统计信息**，不是精确值。InnoDB 的统计信息有两种模式：

| 模式 | 参数 | 默认采样页 | 特点 |
|---|---|---|---|
| 持久化 | `innodb_stats_persistent=ON`（8.0 默认） | `innodb_stats_persistent_sample_pages=20` | 存 `mysql.innodb_index_stats`，重启不变 |
| 临时 | `innodb_stats_transient_sample_pages` | 8 | 每次重算，波动大 |

**20 个页**在几千万行的表上，抽样误差可以轻松到 3~10 倍。这就是"优化器估 200 行、实际返回 200 万行"的物理原因。

补救手段按优先级：

1. **直方图**（8.0）：`ANALYZE TABLE t_order UPDATE HISTOGRAM ON status WITH 1024 BUCKETS;`——解决数据倾斜导致的 `filtered` 估算失真；
2. 提高采样页数：`innodb_stats_persistent_sample_pages=128`（代价是 `ANALYZE TABLE` 变慢、统计信息刷新时 IO 上升）；
3. 用 `EXPLAIN ANALYZE`（8.0.18+）看真实行数，反推估算偏差倍数；
4. 实在不行才用 `FORCE INDEX` / `JOIN_ORDER` hint，且必须写注释说明原因。

> 面试常问：`SHOW TABLE STATUS` 里的 `Rows` 为什么和 `COUNT(*)` 差那么多？答案就是采样 + 估算，它不是精确计数。

### 2.2 analyzing_range_alternatives：索引"落选"的现场

```json
{
  "analyzing_range_alternatives": {
    "range_scan_alternatives": [
      {
        "index": "idx_user_status_time",
        "ranges": ["10086 <= user_id <= 10086 AND 1 <= status <= 1"],
        "index_dives_for_eq_ranges": true,
        "rowid_ordered": false,
        "using_mrr": false,
        "index_only": false,
        "rows": 3_120,
        "cost": 3_812.6,
        "chosen": true
      },
      {
        "index": "idx_status",
        "ranges": ["1 <= status <= 1"],
        "rows": 412_000,
        "cost": 61_940.3,
        "chosen": false,
        "cause": "cost"
      }
    ]
  }
}
```

`cause` 字段是精华，常见值：

| cause | 含义 | 你能做什么 |
|---|---|---|
| `cost` | 代价更高，正常落选 | 看 rows 估算是否离谱 |
| `not_applicable` | 该索引不适用于此条件 | 检查最左前缀、隐式转换 |
| `no_valid_range_for_this_index` | 条件无法转成 range | 函数包列、`OR` 跨列 |
| `too_few_rows` | 行数太少，不如全表 | 通常无需处理 |

`index_dives_for_eq_ranges` 值得单独说：等值条件时，优化器会**真的去索引里跳读**（index dive）来数行数，比采样准得多。但 `eq_range_index_dive_limit` 默认 **200**——`IN` 列表超过 200 个值就退化为估算，行数误差突然放大。这是"IN 列表过长导致计划突变"的经典机制。

### 2.3 considered_execution_plans：JOIN 顺序的枚举现场

```json
{
  "plan_prefix": [],
  "table": "`t_order`",
  "best_access_path": {
    "considered_access_paths": [
      { "access_type": "ref", "index": "idx_user_status_time", "rows": 3_120,
        "cost": 3_812.6, "chosen": true },
      { "access_type": "scan", "rows": 1_284_503, "cost": 129_530, "chosen": false,
        "cause": "cost" }
    ]
  },
  "cost_for_plan": { "rows_for_plan": 3_120, "cost_for_plan": 3_902.1 },
  "chosen": true
}
```

`considered_access_paths[].access_type` 的取值要认识：

- `const` / `eq_ref` / `ref` / `range` / `index` / `scan`：常规路径；
- `ref_or_null`：`col = x OR col IS NULL`；
- `index_merge`：多索引合并（trace 里会出现 `index_merge_of` 子结构）；
- `batched_key_access`（BKA）：需要 MRR，通常默认关闭。

**JOIN 顺序的搜索不是全排列**。n 张表的全排列是 n!，10 张表就是 362 万种。MySQL 的剪枝策略：

| 参数 | 默认 | 作用 |
|---|---|---|
| `optimizer_search_depth` | 62 | 搜索深度；表数超过它时按启发式截断 |
| `optimizer_prune_level` | 1 | 基于"前缀代价已更差"剪枝（启发式，可能剪掉最优解） |
| `optimizer_switch='greedy_search=on'` | on | 表多时用贪心而非穷举 |

所以 trace 里会看到 `pruned_by_heuristic: true` 的计划——**优化器自己承认它没算完**。这时候 `STRAIGHT_JOIN` 或 8.0 的 `/*+ JOIN_ORDER(t1,t2,t3) */` 才是合理手段，而不是瞎猜。

一个实用技巧：`optimizer_prune_level=0` 可以关掉启发式剪枝，让优化器穷举（仅会话级、仅诊断用），对比两次 trace 的 `best_join_execution_plan`，就能确认"是不是剪枝剪错了"。

---

## 三、代价模型：优化器手里的那把尺子

### 3.1 cost 的单位是什么

不是毫秒，不是 CPU 周期，而是**"随机读一个数据页的相对代价"**。所有常量都以它为单位。

```sql
SELECT * FROM mysql.server_cost;
SELECT * FROM mysql.engine_cost;
```

MySQL 8.0 默认值（`default_value` 列）：

| 表 | cost_name | 默认值 | 含义 |
|---|---|---|---|
| server_cost | `row_evaluate_cost` | 0.1 | 每评估一行条件的代价 |
| server_cost | `key_compare_cost` | 0.05 | 每次键比较（排序主力） |
| server_cost | `disk_temptable_create_cost` | 20.0 | 磁盘临时表创建 |
| server_cost | `disk_temptable_row_cost` | 0.5 | 磁盘临时表每行 |
| server_cost | `memory_temptable_create_cost` | 1.0 | 内存临时表创建 |
| server_cost | `memory_temptable_row_cost` | 0.1 | 内存临时表每行 |
| engine_cost | `io_block_read_cost` | 1.0 | 从磁盘读一个页 |
| engine_cost | `memory_block_read_cost` | 0.25 | 从 buffer pool 读一个页 |

几个立刻能用的推论：

- **排序很贵**：`key_compare_cost=0.05`，排序 100 万行 ≈ 5 万代价，相当于读 5 万个页。所以 `ORDER BY` 常把优化器推向"用索引避免排序"；
- **临时表更贵**：`disk_temptable_create_cost=20` 意味着"宁可多扫点数据也别建磁盘临时表"，这解释了 `GROUP BY` 场景下的反直觉选择；
- **buffer pool 命中是磁盘的 1/4**：`memory_block_read_cost` 不是 0，所以全表扫描在大缓冲池下依然有代价。

### 3.2 修改代价常量的正确姿势

```sql
UPDATE mysql.engine_cost
SET cost_value = 4.0
WHERE cost_name = 'io_block_read_cost' AND engine_name = 'innodb' AND device_type = 0;

FLUSH OPTIMIZER_COSTS;   -- 必须刷新，否则已有连接仍用旧值
```

什么时候值得改？只有一个场景：**全闪存 + 大 buffer pool，且确认优化器系统性低估了全表扫描的成本**（表现为总选索引回表，实际回表比全扫还慢）。改之前必须：

1. 记录改前的 `default_value` 与 `cost_value`（`cost_value` 为 NULL 表示用默认）；
2. 只改 `engine_cost`，不要动 `server_cost`（排序/临时表常量更敏感）；
3. 灰度：先在从库改，用真实慢查询集回归；
4. 记住这是**全局**参数，会影响这台实例上所有查询。

大多数团队不该改。代价模型的价值 90% 在"读懂"，10% 在"微调"。

---

## 四、join_execution：执行阶段也不无辜

优化阶段选完计划，执行阶段还可能引入额外开销，trace 里同样有记录：

```json
{
  "join_execution": {
    "select#": 1,
    "steps": [
      { "filesort_information": [{ "direction": "desc", "table": "t_order",
        "field": "created_at" }],
        "filesort_priority_queue_optimization": {
          "limit": 20, "chosen": true, "cause": "limit"
        },
        "filesort_summary": {
          "rows": 3_120, "examined_rows": 3_120,
          "number_of_tmp_files": 0, "sort_buffer_size": 262_144,
          "sort_mode": "<sort_key, additional_fields>"
        }
      }
    ]
  }
}
```

三个高频信号：

- `filesort_priority_queue_optimization.chosen=true`：用了优先队列（堆）排序，只维护 LIMIT 条，`LIMIT` 小的时候很划算；
- `number_of_tmp_files > 0`：**归并排序落盘了**，说明 `sort_buffer_size` 不够，这是 `Using filesort` 真正的代价所在；
- `sort_mode` 里出现 `packed_additional_fields` / `additional_fields`：需要回表取列，说明不是覆盖索引排序。

还有一个常被忽略的：`Creating sort index` 出现在 `GROUP BY` 且无法用索引有序性时，trace 里会有 `temporary_table` 结构，能看到是内存表还是磁盘表（`disk_temptable_create_cost` 是否被计入）。

---

## 五、工程化：把 trace 变成可巡检的能力

### 5.1 采集器的三条纪律

```java
public final class OptimizerTraceCollector {

    private static final String ENABLE  = "SET SESSION optimizer_trace='enabled=on'";
    private static final String DISABLE = "SET SESSION optimizer_trace='enabled=off'";

    /** 单条 SQL 采集：必须在同一连接上，且执行后立刻读，否则被后续语句覆盖 */
    public Optional<JsonNode> trace(Connection conn, String sql, Object... args)
            throws SQLException {
        try (Statement st = conn.createStatement()) {
            st.execute(ENABLE);
            st.execute("SET SESSION optimizer_trace_max_mem_size = 4194304");
        }
        try (PreparedStatement ps = conn.prepareStatement(sql)) {
            bind(ps, args);
            ps.setMaxRows(1);              // 只要计划，不要结果集
            ps.execute();
        }
        try (Statement st = conn.createStatement();
             ResultSet rs = st.executeQuery(
                 "SELECT TRACE, MISSING_BYTES_BEYOND_MAX_MEM_SIZE, INSUFFICIENT_PRIVILEGES "
               + "FROM information_schema.OPTIMIZER_TRACE")) {
            if (!rs.next()) return Optional.empty();
            long truncated = rs.getLong(2);
            boolean noPriv = rs.getBoolean(3);
            if (noPriv || truncated > 0) return Optional.empty();   // 残缺 trace 不采信
            return Optional.of(JSON.readTree(rs.getString(1)));
        } finally {
            try (Statement st = conn.createStatement()) { st.execute(DISABLE); }
        }
    }
}
```

三条纪律：

1. **同一连接**：连接池里 `getConnection()` 后必须绑定到同一个物理连接（`DataSource.getConnection()` 已是，但中间件分库分表可能换连接）；
2. **立刻读取**：中间插一条 `SELECT 1` 都会覆盖；
3. **不采信残缺**：`MISSING_BYTES_BEYOND_MAX_MEM_SIZE > 0` 时直接丢弃，否则你会基于半截 JSON 得出错误结论。

### 5.2 从 trace 里提三个指标

| 指标 | 提取路径 | 阈值建议 |
|---|---|---|
| 行数估算偏差 | `rows_estimation.table_scan.rows` vs `EXPLAIN ANALYZE` 的 actual rows | >10 倍告警 |
| 计划被剪枝 | `considered_execution_plans[].pruned_by_heuristic` | JOIN ≥ 5 表时统计 |
| 临时表落盘 | `join_execution.steps[].filesort_summary.number_of_tmp_files` | >0 即关注 |

把这三项按 `fingerprint` 聚合，就能得到一张"优化器认知偏差排行榜"——比单纯统计慢查询有用得多。

### 5.3 安全红线

- trace 的 `QUERY` 字段含**真实常量**（手机号、订单号），采集落盘前必须脱敏；
- 采集会带来额外 CPU（构造 JSON 是实打实的开销），**只在从库或诊断窗口开**；
- 不要让应用连接池长期 `SET SESSION optimizer_trace='enabled=on'`——每条 SQL 都生成 trace，内存与 CPU 双杀。

---

## 六、五个典型误判案例

**案例 1：`IN` 列表 300 个值，计划从 range 变全表**
`eq_range_index_dive_limit=200`，超过后退化为估算。处理：拆批（每批 ≤200）或确认 `rows` 估算是否可接受。

**案例 2：`status` 只有 3 个值，却建了单列索引**
trace 里 `idx_status` 的 `rows` 是 41 万（占全表 1/3），`cost` 高于全扫，`cause: cost`。这不是 bug，是正确决策。要么删索引，要么建联合索引让选择率提高。

**案例 3：加了 `ORDER BY` 后索引换了**
`key_compare_cost` 让"避免排序"的收益盖过了"过滤性更好"的索引。用 `ORDER BY` 列的联合索引（过滤列在前、排序列在后）可以两者兼得。

**案例 4：`LEFT JOIN` 顺序被"锁死"**
`table_dependencies` 显示外连接语义决定了顺序，`considered_execution_plans` 只有一种前缀。想让优化器自由选，改写为 `INNER JOIN` 或把条件挪到 `WHERE`（注意语义变化）。

**案例 5：子查询被物化，trace 里出现 `materialized_from_subquery`**
8.0 的 `derived_merge` 对含 `GROUP BY`/`LIMIT`/窗口函数的派生表不生效，只能物化。trace 会给出物化后的 `rows`，如果它远大于外表，考虑改写成 `EXISTS` 或拆分查询。

---

## 七、面试高频追问

**Q1：`optimizer_trace` 和 `EXPLAIN` 的本质区别？**
`EXPLAIN` 输出优化器的**决策结果**（选了哪个索引、什么 JOIN 顺序）；`optimizer_trace` 输出**决策过程**（枚举了哪些候选、每个候选的 rows/cost、为什么落选）。前者回答"是什么"，后者回答"为什么"。

**Q2：为什么统计信息准确了，计划还是错的？**
因为代价模型是**相对值近似**：io_block_read_cost 不区分顺序读/随机读、不建模 buffer pool 命中率随并发变化、不感知 SSD/HDD 差异，也不考虑实际数据分布（除直方图外）。统计信息只解决"输入"，代价模型解决"目标函数"，两者都可能失真。

**Q3：`optimizer_search_depth` 调大就能找到更优 JOIN 顺序吗？**
不一定。它只控制搜索深度，`optimizer_prune_level=1` 的启发式剪枝仍可能提前砍掉最优前缀。要验证必须同时把 `optimizer_prune_level=0`，代价是优化耗时随表数指数上升。生产上更实用的是 `JOIN_ORDER` hint 固定已验证的顺序。

**Q4：`io_block_read_cost` 改成 0 会怎样？**
优化器会认为"读磁盘免费"，于是极度偏好全表扫描与小表驱动的大范围扫描，索引回表被严重高估，计划会全面劣化。代价常量之间是**相对关系**，单独把一个改成极端值必然破坏平衡。

**Q5：为什么 `EXPLAIN` 的 `rows` 和 `EXPLAIN ANALYZE` 的 `actual rows` 能差 100 倍？**
三个来源叠加：① 采样统计误差（20 页 vs 千万行）；② 多列条件独立性假设（优化器默认 `status` 与 `city` 独立，实际强相关，`filtered` 被低估）；③ 参数化查询用了"平均选择率"而非具体参数的选择率。直方图解决 ① 和部分 ②，`EXPLAIN ANALYZE` 让你看见差距但不会自动修正。

---

## 八、总结

- `optimizer_trace` 的结构是固定的三段：`join_preparation` → `join_optimization` → `join_execution`，排障时按段定位，不要通读 JSON；
- 索引落选看 `range_scan_alternatives[].cause`，JOIN 顺序看 `considered_execution_plans[]` 与 `pruned_by_heuristic`；
- 代价模型单位是"随机读一页"，8 个常量决定了排序、临时表、回表的相对权重，**读懂远重于修改**；
- 估算失真的两大根源是采样与独立性假设，直方图与 `EXPLAIN ANALYZE` 是主要解药；
- 工程化的价值在于把 trace 转成"估算偏差 / 剪枝 / 临时表落盘"三个可聚合指标，而不是每次手工 `\G`。

会看 `EXPLAIN` 只是入门，能读懂优化器的推理过程，才算真正摸到了 MySQL 的执行计划。
