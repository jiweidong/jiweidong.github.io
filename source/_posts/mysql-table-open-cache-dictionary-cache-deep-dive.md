---
title: 【MySQL 底层】表缓存与字典缓存深度解析：table_open_cache、table_definition_cache 与十万表实例的治理
date: 2026-12-23 08:40:00
tags:
  - MySQL
  - 表缓存
  - 数据字典
  - 性能优化
  - 运维
  - 面试
categories:
  - MySQL
  - 数据库底层
author: 东哥
---

# 【MySQL 底层】表缓存与字典缓存深度解析

## 面试官：一个 10 万张表的实例，`Opened_tables` 一直在涨，你把 `table_open_cache` 调大了，为什么更慢了？

这个问题能同时考四件事：**表缓存的分层结构、8.0 的数据字典改造、文件描述符上限、以及「缓存变大为什么反而更差」**。

多数人只记得一个 `table_open_cache`，然后在参数表里把它从 4000 调到 40000 就交卷了。但在 MySQL 8.0 里，「打开一张表」这件事被拆成了至少四层：**数据字典缓存 → TABLE_SHARE → TABLE 实例 → 存储引擎 handler / 文件描述符**。每一层都有自己的上限、自己的命中率指标，也都有自己的失败模式。

这一篇把四层讲透，再给出一套可落地的诊断 SQL 与 Java 侧巡检方案。

---

## 一、四层结构：从一条 SQL 到 .ibd 文件

```
SQL 解析 ──► 数据字典缓存 (Data Dictionary Cache)
                 │  命中 → 拿到表定义（列、索引、类型…）
                 ▼
            TABLE_SHARE（table_definition_cache 管这里）
                 │  同一张表在实例内只有一份"定义"
                 ▼
            TABLE（table_open_cache 管这里：每个连接/每次查询的实例）
                 │  持有 handler
                 ▼
            handler → 文件描述符（open_files_limit / innodb_open_files）
                 │
                 ▼
              orders.ibd
```

关键区别：

| 层 | 参数 | 是什么 | 冲突/失败表现 |
|---|---|---|---|
| 数据字典缓存 | 无直接参数（8.0 由 `table_definition_cache` 间接约束） | 内存中的 DD 对象，描述表/列/索引/外键 | 10 万表时内存占用高，`information_schema` 查询慢 |
| TABLE_SHARE | `table_definition_cache` | **表定义**，跨会话共享，谁都要用 | 太小时反复 `dict_load_table`，`Opened_table_definitions` 飙升 |
| TABLE 实例 | `table_open_cache` | **一个连接打开一张表的运行时对象**，带 handler | 太小时反复 open/close `.ibd`，`Opened_tables` 飙升 |
| 文件描述符 | `open_files_limit` / `innodb_open_files` | 真实 fd | 打满后 `Too many open files`，连 binlog 都写不了 |

> 5.7 时代还有 `.frm` 文件缓存（`table_definition_cache` 也管 .frm）。**8.0 移除了 .frm，表定义进入数据字典（InnoDB 中的 `mysql.*` 表）**，所以「表定义缓存」的含义从「缓存 .frm 文件」变成了「缓存字典对象」。理解这一点，才能理解为什么 8.0 里 `Opened_table_definitions` 的行为和 5.7 不太一样。

---

## 二、三个状态变量的真实语义

```sql
SHOW GLOBAL STATUS LIKE 'Open%tables%';
```

| 变量 | 含义 | 怎么用 |
|---|---|---|
| `Open_tables` | **当前**已打开的 TABLE 实例数 | 与 `table_open_cache` 比，持续接近上限说明不够用 |
| `Opened_tables` | 累计打开次数（含重新打开） | **单调递增是正常的**，看的是「增速」 |
| `Table_open_cache_hits` | 在 table cache 中直接命中 | 算命中率 |
| `Table_open_cache_misses` | 未命中，需要打开表 | 算命中率 |
| `Table_open_cache_overflows` | 因 cache 满而淘汰 | **> 0 且持续增长 = 缓存太小** |
| `Open_table_definitions` | 当前缓存的 TABLE_SHARE 数 | 与 `table_definition_cache` 比 |
| `Opened_table_definitions` | 累计加载定义次数 | 增速快 = 定义缓存不足 |

命中率公式：

```sql
SELECT
  ROUND(100 * (1 - misses / GREATEST(hits + misses, 1)), 2) AS hit_pct
FROM (
  SELECT
    VARIABLE_VALUE AS hits   FROM performance_schema.global_status WHERE VARIABLE_NAME = 'Table_open_cache_hits'
) h,
(
  SELECT
    VARIABLE_VALUE AS misses FROM performance_schema.global_status WHERE VARIABLE_NAME = 'Table_open_cache_misses'
) m;
```

经验门槛：

- 命中率 **< 95%** 且 `Table_open_cache_overflows` 持续增长 → 优先调大 `table_open_cache`；
- 命中率很高但 `Opened_tables` 依然涨 → 说明是**业务在真的开新表**（分表/按天表），不是缓存问题；
- `Opened_table_definitions` 暴涨但 `Opened_tables` 不涨 → 问题在 `table_definition_cache`（典型是 10 万表 + 默认 2000）。

---

## 三、为什么「调大了反而更慢」

这是那道面试题的正面回答。至少四个原因：

### 1. 内存与 `FLUSH TABLES` 的代价

每打开一张表都要在 table cache 里占一个 TABLE 对象（含 handler、内存缓冲区、锁结构），MySQL 还会为表缓存维护 LRU。10 万表场景下，把 `table_open_cache` 从 4000 调到 40000，意味着**一次 `FLUSH TABLES` 要遍历并关闭 4 万个对象**；`FLUSH TABLES` 在备份、DDL 前后都会被触发，表现为「备份窗口里 DB 抖动」。

### 2. 文件描述符打满

`table_open_cache` 不是孤立的。MySQL 打开每个表通常需要 1 个（MyISAM 2 个）fd：

```
open_files_limit ≈ min(ulimit -n, max(open_files_limit, 10 + max_connections * 5, table_open_cache * 2 + ...))
```

（不同版本公式略有差异，以实际生效值为准。）

如果你只调大了 `table_open_cache`，但系统 `ulimit -n` 还是 65535，MySQL 会在启动时把 `open_files_limit` 压回去，**实际可用的表缓存就被截断了**。更糟的是：达到 fd 上限后，不仅表打不开，**binlog、relay log、redo log 也可能打不开**——故障面瞬间扩大。

### 3. InnoDB 的独立 fd 预算

InnoDB 有自己的 fd 缓存 `innodb_open_files`，它管的是 `.ibd` 文件。老版本默认值偏低（常见 300 量级），**这个参数和 `table_open_cache` 是两条独立的线**：你把 table_open_cache 调大到 2 万，但 `innodb_open_files` 还是 300，InnoDB 层照样疯狂 open/close。生产上建议显式设置，并与 `table_open_cache` 保持同量级（或直接调高到覆盖你的表数）。

### 4. `table_open_cache_instances` 的竞争放大

table cache 在内部被拆成 `table_open_cache_instances` 个实例（默认 16）来降低全局锁竞争。这意味着：**实际每个实例的容量是 `table_open_cache / instances`**。实例数越大，单个实例越小，越容易「局部淘汰」，表现为总缓存看着很大、但 `overflows` 还是涨。高并发 + 小表多的实例，需要把 `table_open_cache` 按实例数乘上去。

---

## 四、十万表实例的正确姿势

### 4.1 先算账

十万张表，假设每张表定义 + 实例占几 KB：

| 项 | 量级 |
|---|---|
| TABLE_SHARE（定义） | 单表约 1~2 KB（含列/索引元数据，宽表更高） |
| TABLE 实例（每次打开） | 单表约 1 KB 上下 + handler |
| 10 万表全部进 `table_definition_cache` | 数百 MB 级 |
| 10 万表全部进 `table_open_cache` | 数百 MB ~ GB 级 |
| fd | 至少 10 万（若全被打开） |

结论：**十万表的实例，不能指望「全缓存」**，要做的是「缓存热表 + 控制冷表冲击」。这是一个容量治理问题，不是参数调优问题。

### 4.2 推荐参数区间（示例，需压测验证）

```ini
# 十万表、连接数 800、热表约 2 万
table_definition_cache   = 60000      # 覆盖全量定义，避免 dict_load 抖动
table_open_cache         = 40000      # 覆盖热表 + 余量，不必等于表数
table_open_cache_instances = 16
open_files_limit         = 200000     # 同时要放开 systemd LimitNOFILE
innodb_open_files        = 40000
max_connections          = 800

# 关键：控制元数据查询的"自动刷新统计"开销
information_schema_stats_expiry = 86400
```

### 4.3 一个必须知道的坑：`information_schema_stats_expiry`

8.0 起 InnoDB 的表统计（`TABLE_ROWS`、`DATA_LENGTH`、`INDEX_LENGTH`）**不再实时计算**，而是缓存在 `mysql.index_stats` / `table_stats` 里，由 `information_schema_stats_expiry`（默认 **86400 秒 = 24 小时**）控制过期。

这意味着：

- 你查 `information_schema.tables` 看到的行数**可能是 24 小时前的**；
- 把它设成 0 可以强制实时，但**每次查询都要重新采样统计信息**，十万表场景下一次元数据查询能跑几分钟，还会打爆 buffer pool。

正确做法：监控、容量类查询接受这个过期时间；需要精确行数的场景走 `SELECT COUNT(*)`（大表用近似）或读 InnoDB 监控，别把 `stats_expiry` 设成 0。

### 4.4 分表/按天表场景的额外建议

- **`Opened_tables` 增长是设计的结果**：按天分表意味着每天有新表，缓存必然 miss。不要为此无限加大 cache；
- 热表（最近 7 天）会被自然留在 LRU 里，冷表被淘汰是**期望行为**；
- 慎用「按天建表 + 全表 union」的查询模式，那会一次打开 N 张表，直接顶穿 `table_open_cache`。

---

## 五、诊断四步法

```sql
-- 1. 看缓存三兄弟
SHOW GLOBAL STATUS WHERE Variable_name IN
 ('Open_tables','Opened_tables','Table_open_cache_hits',
  'Table_open_cache_misses','Table_open_cache_overflows',
  'Open_table_definitions','Opened_table_definitions');

-- 2. 看参数与实例数
SHOW VARIABLES WHERE Variable_name IN
 ('table_open_cache','table_definition_cache','table_open_cache_instances',
  'open_files_limit','innodb_open_files','max_connections');

-- 3. 看当前到底打开了多少表（8.0 可用）
SELECT COUNT(*) FROM information_schema.open_table_definitions;  -- 部分版本/权限受限
SHOW OPEN TABLES WHERE In_use > 0;

-- 4. 看 fd 有没有逼近上限
SELECT COUNT(*) AS mysqld_fds FROM performance_schema.file_instances;
```

> 第 4 步的数据源是 `performance_schema.file_instances`（8.0 可用，不用登宿主机 `lsof`）。如果它接近 `open_files_limit`，就算缓存命中率好看，也已经在悬崖边上。

### 常见的「假象」

| 现象 | 误判 | 真相 |
|---|---|---|
| `Opened_tables` 一直涨 | 缓存太小 | 可能是业务在创建/访问大量新表（按天表），或有人在跑 `SELECT * FROM information_schema.tables` |
| `Table_open_cache_misses` 高但 `overflows` = 0 | 缓存够用 | 说明 miss 的对象没被淘汰，是被 `FLUSH TABLES`/DDL 主动失效的 |
| 调大 cache 后 QPS 反而降 | 参数没用 | 内存/锁竞争/fd 上限；先看 `iostat`、`Innodb_buffer_pool_reads` 与 `overflows` |

---

## 六、Java 侧巡检：把状态变量接进 Micrometer

```java
@Component
public class MysqlTableCacheMetrics {

    private final JdbcTemplate jdbc;

    public MysqlTableCacheMetrics(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @Scheduled(fixedDelay = 30_000)
    public void collect() {
        Map<String, Long> status = new HashMap<>();
        jdbc.query("SHOW GLOBAL STATUS WHERE Variable_name IN ('Open_tables'," +
                   "'Opened_tables','Table_open_cache_hits','Table_open_cache_misses'," +
                   "'Table_open_cache_overflows','Open_table_definitions'," +
                   "'Opened_table_definitions')",
            rs -> {
                status.put(rs.getString(1), rs.getLong(2));
            });

        long hits   = status.getOrDefault("Table_open_cache_hits", 0L);
        long misses = status.getOrDefault("Table_open_cache_misses", 0L);
        double hitRate = (hits + misses) == 0 ? 1.0 : hits * 1.0 / (hits + misses);

        meterRegistry.gauge("mysql.table_open_cache.hit_rate", hitRate);
        meterRegistry.gauge("mysql.table_open_cache.overflows",
            status.getOrDefault("Table_open_cache_overflows", 0L));
        meterRegistry.gauge("mysql.open_tables",
            status.getOrDefault("Open_tables", 0L));
    }
}
```

告警规则建议两条：

1. `hit_rate < 0.90` 持续 5 分钟（低缓存命中率，但不一定是 cache 太小，先看 overflows）；
2. `open_tables / table_open_cache > 0.9` 且 `overflows` 单调增长 → 调大缓存或分流冷表。

**注意**：不要在巡检 SQL 里查 `information_schema.tables` 做行数统计——在十万表实例上，这条查询本身就是故障源。只读 `SHOW GLOBAL STATUS` 这种 O(1) 的数据。

---

## 七、面试追问三连

**Q1：`table_open_cache` 和 `table_definition_cache` 到底差在哪？**
`table_definition_cache` 缓存的是**表定义**（TABLE_SHARE，跨会话共享，一张表一份）；`table_open_cache` 缓存的是**打开的表实例**（TABLE，跟会话/查询相关，一张表可能被多个连接同时持有多个实例）。前者解决「反复读字典」的问题，后者解决「反复 open .ibd」的问题。

**Q2：为什么 `Opened_tables` 一直涨我却不建议你一直加缓存？**
因为增长可能不是缓存不足，而是**表数量本身在增长**（分表/按天表/多租户一模一样的表结构、不同库）。此时加缓存只能推迟淘汰，最终还是要靠 fd/内存预算封顶，甚至引发 `FLUSH TABLES` 变慢和 fd 打满。正确动作是先看 `overflows` 与 `misses` 的比例，再看 `performance_schema.file_instances` 的 fd 水位。

**Q3：`information_schema.tables` 查出来的行数不准，为什么？**
8.0 起 InnoDB 表统计有缓存，`information_schema_stats_expiry` 默认 86400 秒，超过才重新采样。设 0 可以强制实时，但代价是每次都采样，十万表场景下不可接受。准确行数用 `COUNT(*)` 或 InnoDB 统计视图，容量评估接受这个延迟。

---

## 八、小结

- 8.0 的「打开一张表」是四层：**字典缓存 → TABLE_SHARE → TABLE 实例 → fd**，对应 `table_definition_cache`、`table_open_cache`、`open_files_limit`/`innodb_open_files`；
- 判断缓存够不够看 **命中率 + `Table_open_cache_overflows`**，别看 `Opened_tables` 的绝对值；
- 调大缓存的三条硬约束：**fd 上限（含 systemd LimitNOFILE）、内存、`FLUSH TABLES` 成本**；`innodb_open_files` 不能忘；
- 十万表实例的正确答案是**容量治理**：覆盖热表、控制元数据查询、理解 `information_schema_stats_expiry`，而不是把参数顶到天。
