---
title: 【MySQL 治理】undo 表空间截断与临时表空间深度解析：innodb_undo_log_truncate 与 ibtmp1 膨胀
date: 2026-12-17 08:00:00
tags:
  - MySQL
  - InnoDB
  - undo
  - 临时表空间
  - 容量治理
categories:
  - MySQL
author: 东哥
---

# 【MySQL 治理】undo 表空间截断与临时表空间深度解析

## 前言

线上磁盘告警，进去一看：

```
-rw-r----- 1 mysql mysql  12G  ibtmp1
-rw-r----- 1 mysql mysql 1.1G  undo_001
-rw-r----- 1 mysql mysql 1.1G  undo_002
```

`ibtmp1` 12G——但业务说「我们没建临时表」。`undo_001` 两个文件刚好卡在 1G 左右——「不是说 8.0 会自动截断吗？」

这两个问题几乎是 InnoDB 空间治理里最常见的两个误解：

1. **`ibtmp1` 不自动缩容，只有重启实例才会重建**；而且它撑大的原因往往不是 `CREATE TEMPORARY TABLE`，而是**内部临时表**（排序、分组、大 JOIN）。
2. **undo 表空间能截断，但有前提**：purge 必须把它「吃干净」，且需要至少两个 undo 表空间交替。长事务、长查询、复制延迟会把 History List 拖住，截断永远等不到时机。

这篇把 undo 截断机制、`ibtmp1` 膨胀链路、以及 Java 侧怎么提前发现讲清楚。

## 一、undo 表空间：为什么它不会「自己变小」

### 1.1 undo 的生命周期

InnoDB 的 undo 不是「事务结束就删」，而是「purge 线程确认没有任何读视图还需要它，才能回收」。一条 MVCC 链条：

```
trx1 开始 → 修改行 → 产生 undo 版本 V1 → 提交
trx2（RR 隔离级别）开始读 → 读取快照，需要 V1
trx1 的 undo 不能回收（purge 被 trx2 的 read view 挡住）
```

所以 undo 表空间文件的大小取决于两件事：**写入峰值**和**最老读视图的位置**。

8.0 的默认配置：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `innodb_undo_tablespaces` | 2 | 8.0 起已废弃，最小/固定 2 |
| `innodb_undo_log_truncate` | ON | 自动截断开关 |
| `innodb_max_undo_log_size` | 1G（1073741824） | 超过该值才触发截断 |
| `innodb_purge_threads` | 4 | purge 并发度 |
| `innodb_rollback_segments` | 128 | 回滚段数量 |

注意：8.0 里 undo 表空间的位置由 `innodb_undo_directory` 控制，默认在数据目录，文件名 `undo_001`、`undo_002`。8.0.14 之后还支持 `CREATE UNDO TABLESPACE` 动态新增。

### 1.2 截断是怎么发生的

触发条件：undo 表空间大小 > `innodb_max_undo_log_size`，且 `innodb_undo_log_truncate=ON`。

流程（简化）：

1. InnoDB 选中一个超限的 undo 表空间，将其标记为 **inactive**（不再分配新 undo）。
2. 等待该表空间上所有 undo 段被 purge 消费完（这里就是「卡住」的地方）。
3. 把该表空间文件 **truncate** 回初始大小（10MB 左右），重新标记为 active。
4. 期间其他 undo 表空间承担写入。

**必须至少有两个 undo 表空间**，就是因为它需要「一边下线截断、一边继续写」。只有 1 个的话，截断无处可去。

### 1.3 为什么你的 undo 一直不缩

四种典型原因：

**原因一：长事务 / 长读视图**

```sql
-- 看一眼最老的活跃事务
SELECT trx_id, trx_started, trx_state, trx_rows_modified,
       LEFT(trx_query, 80) AS query
FROM information_schema.innodb_trx
ORDER BY trx_started ASC
LIMIT 5;

-- History List 长度（重点指标）
SHOW GLOBAL STATUS LIKE 'Innodb_purge%';
SELECT NAME, COUNT FROM information_schema.INNODB_METRICS
WHERE NAME IN ('trx_rseg_history_len','trx_undo_total_pages');
```

`trx_rseg_history_len` 持续增长，说明 purge 追不上。一个开了 `REPEATABLE READ`、又忘了提交的连接，能让整个库的 undo 无上限增长。

**原因二：从库延迟**

主库的 purge 依赖最老读视图，从库的 `Seconds_Behind_Source` 大时，主库不一定直接受影响——但如果有「逻辑复制/备份/CDC」持有长快照，就会。备份工具（`mysqldump --single-transaction`）跑几个小时，期间 undo 一路涨。

**原因三：`innodb_undo_log_truncate` 被关掉**

有些旧运维手册建议「关掉截断避免抖动」，这是用空间换稳定，代价是几 GB 起步。除非你真的在压测 IO 抖动，否则保持 ON。

**原因四：undo 表空间数太少 + 单个表空间被长期占用**

两个 undo 表空间时，如果其中一个被一个长事务钉住，另一个独自承担写入并持续增长，也会触发截断失败（因为 inactive 的那个 purge 不完）。

### 1.4 怎么「救」一个已经 30G 的 undo

**不要直接 `rm`**。undo 表空间是 InnoDB 的核心文件，删了实例起不来（报 missing undo tablespace）。

正确路径：

1. `SHOW PROCESSLIST` 找出长事务，`KILL` 掉。
2. 确认 `innodb_undo_log_truncate=ON`，把 `innodb_max_undo_log_size` 调到当前大小以下（比如 8G 的库设 2G），等 purge 消费。
3. 观察 `trx_rseg_history_len` 下降到接近 0，然后再看文件大小。
4. 如果 purge 线程吃不过来，临时调大 `innodb_purge_threads`（4 → 8，注意 CPU 与 IO）。
5. 实在不行，**在主从切换窗口重启实例**：重启会把 undo 表空间标记为可回收，代价是恢复时间（undo 越大，崩溃恢复越慢，这是另一个坑）。

⚠️ 有一个反直觉点：`innodb_fast_shutdown=0` 才会在关闭时做完整的 purge 与变更缓冲合并；`innodb_fast_shutdown=1`（默认）快速关闭，不会清理 undo。所以「重启就好」不总是成立，要看 shutdown 模式。

## 二、临时表空间：`ibtmp1` 的膨胀机制

### 2.1 两个不同的「临时」

很多人把这两件事混在一起：

| 类型 | 存储引擎 | 落盘位置 | 由什么触发 |
|---|---|---|---|
| 用户临时表 `CREATE TEMPORARY TABLE` | TempTable（8.0 默认） | 内存 → `tmpdir` 下的 mmap 文件 | 业务显式建表 |
| 内部临时表 | TempTable / InnoDB | 内存 → `tmpdir` 或 `ibtmp1` | 排序、分组、去重、物化子查询、`ALTER TABLE` 重建 |

TempTable 引擎用 `temptable_max_ram`（默认 1G）控制内存上限，超了落盘到 `tmpdir`（`temptable_max_mmap`，默认 1G）。**这些文件在会话结束时释放**，所以通常不会看到磁盘长期涨。

而 `ibtmp1` 是**InnoDB 内部临时表空间**，它承载的是「需要事务语义/大字段/溢出」的内部临时表（比如 `ALGORITHM=INPLACE` 的在线 DDL 排序、failing 的 `GROUP BY` 溢出、`SELECT ... FOR UPDATE` 产生的中间结果等）。

### 2.2 为什么 `ibtmp1` 只涨不缩

`ibtmp1` 的 autoextend 只有「加」没有「减」。MySQL 8.0 里临时表空间在**启动时创建，关闭时删除**——所以它是唯一一个「重启就归零」的表空间。

这意味着：

- **不用重启来治理，就治不了**。
- 一旦被某个大 DDL 撑到 12G，之后所有写入复用这 12G 的空间，不会再缩，但也不会再涨（除非又更大的）。
- 对磁盘监控来说，这 12G 是「永久占用」，需要单独纳入容量预算。

### 2.3 常见撑大场景

```sql
-- 1. 在线 DDL 重建表：需要排序列
ALTER TABLE t ADD COLUMN c INT, ALGORITHM=INPLACE, LOCK=NONE;
-- 如果表 1 亿行、行宽大，排序溢出就会用 ibtmp1

-- 2. 隐式转换导致的排序
SELECT * FROM t WHERE varchar_col = 12345 ORDER BY text_col;

-- 3. 大 GROUP BY / DISTINCT，且无法用索引
SELECT a, b, COUNT(*) FROM big GROUP BY a, b;

-- 4. 物化子查询（8.0 的 derived table 默认物化）
SELECT * FROM (SELECT ... FROM huge GROUP BY ...) x JOIN y ON x.id = y.id;
```

**易被忽略的是 `ORDER BY` 的 `max_length_for_sort_data`**。排序时如果「行宽 > 阈值」会用「双次扫描 + 临时文件」，否则用「单次扫描 + 排序缓冲区」，两者都可能溢出到临时表空间。

### 2.4 观测手段

```sql
-- 内部临时表空间文件
SELECT FILE_NAME, FILE_TYPE, TABLESPACE_NAME,
       TABLE_SCHEMA, TABLE_NAME, ENGINE, STATUS, EXTENT_SIZE
FROM information_schema.FILES
WHERE TABLESPACE_NAME = 'innodb_temporary';

-- 每个会话的临时表空间文件（8.0.13+）
SELECT * FROM information_schema.INNODB_SESSION_TEMP_TABLESPACES;

-- 临时表数量（内存 + 磁盘）
SHOW GLOBAL STATUS LIKE 'Created_tmp%';

-- 排序/临时表溢出的计数
SHOW GLOBAL STATUS LIKE 'Sort_merge_passes';
SHOW GLOBAL STATUS LIKE 'Created_tmp_disk_tables';
```

判读要点：

- `Created_tmp_disk_tables / Created_tmp_tables` 比例高 → 内部临时表在落盘，需要查 `tmp_table_size` / `max_heap_table_size`（这两个只影响 MEMORY 引擎的内部临时表）。
- `Sort_merge_passes` 持续增长 → 排序缓冲区不足（`sort_buffer_size`），或索引缺失。
- `Innodb_temp_data_file_path` 显示的是初始 12M、autoextend，**实际大小只能看文件系统**。

### 2.5 治理动作

| 场景 | 动作 |
|---|---|
| 单个大 DDL 撑爆 | 用 `pt-online-schema-change` / `gh-ost` 分块；避开业务高峰；DDL 前评估行宽 |
| `GROUP BY` 溢出 | 补联合索引；只取需要的列；拆成先聚合再关联 |
| `ORDER BY` 溢出 | 覆盖索引消除排序；`LIMIT` 下推；调整 `sort_buffer_size`（谨慎，per-session） |
| `ibtmp1` 已巨大 | 业务低峰**重启**；或主从切换时轮换主库 |
| 长期容量 | 磁盘预算里给 `ibtmp1` 留 20% 余量；监控 `information_schema.FILES` 里的 `EXTENT_SIZE`/文件系统大小 |

## 三、Java 侧的巡检与治理

### 3.1 用 Micrometer 暴露关键指标

```java
@Component
public class InnodbSpaceMetrics {

    private final JdbcTemplate jdbc;

    public InnodbSpaceMetrics(JdbcTemplate jdbc, MeterRegistry registry) {
        this.jdbc = jdbc;
        registry.gauge("mysql.innodb.history_list_len", this, m -> m.historyListLen());
        registry.gauge("mysql.innodb.tmp_disk_table_ratio", this, m -> m.tmpDiskRatio());
        registry.gauge("mysql.innodb.session_tmp_bytes", this, m -> m.sessionTempBytes());
    }

    Long historyListLen() {
        return jdbc.queryForObject(
            "SELECT COUNT FROM information_schema.INNODB_METRICS WHERE NAME='trx_rseg_history_len'",
            Long.class);
    }

    double tmpDiskRatio() {
        Map<String, Object> v = jdbc.queryForMap(
            "SHOW GLOBAL STATUS WHERE Variable_name IN " +
            "('Created_tmp_tables','Created_tmp_disk_tables')");
        double total = toLong(v.get("Created_tmp_tables"));
        double disk = toLong(v.get("Created_tmp_disk_tables"));
        return total == 0 ? 0 : disk / total;
    }

    long sessionTempBytes() {
        Long bytes = jdbc.queryForObject(
            "SELECT COALESCE(SUM(FILE_SIZE),0) FROM information_schema.INNODB_SESSION_TEMP_TABLESPACES",
            Long.class);
        return bytes == null ? 0 : bytes;
    }

    private long toLong(Object o) { return Long.parseLong(String.valueOf(o)); }
}
```

三个指标对应三条告警线：

- `mysql.innodb.history_list_len` > 100 万 → 有长事务或 purge 异常，先查 `innodb_trx`。
- `tmp_disk_table_ratio` > 0.3 → 内部临时表落盘，排查排序/分组 SQL。
- `session_tmp_bytes` 突增 → 有大 DDL 或报表查询在跑。

### 3.2 别让 Java 制造长事务

```java
@Transactional(rollbackFor = Exception.class)
public void report() {
    // ❌ 事务里调用远程接口，一个超时就把 undo 钉住
    List<Order> orders = orderRepo.findAll();       // 千万行
    thirdPartyClient.push(orders);                  // 三分钟
}
```

修法：

- 事务内**只做 DB 写操作**，远程调用挪到事务外（事务同步回调或 outbox）。
- 报表类查询用 `@Transactional(readOnly = true)` 仍然会开 read view，**并不豁免 undo**。真要跑大查询，用独立从库 + 只读账号，并限制 `max_execution_time`。
- 分页别用深偏移：

```java
// ❌ 越翻越慢，事务越拉越长
SELECT * FROM t ORDER BY id LIMIT 100000, 20;
// ✅ 游标分页
SELECT * FROM t WHERE id > ? ORDER BY id LIMIT 20;
```

### 3.3 用 SQL 拦截器抓「临时表杀手」

```java
@Aspect
@Component
public class TempSpaceWatchdog {
    private static final Logger log = LoggerFactory.getLogger(TempSpaceWatchdog.class);

    private final JdbcTemplate jdbc;

    @AfterReturning("@annotation(org.springframework.web.bind.annotation.GetMapping) " +
                    "&& args(..)")
    public Object afterRequest(JoinPoint jp) {
        Long tmpDisk = jdbc.queryForObject(
            "SELECT CAST(VARIABLE_VALUE AS UNSIGNED) FROM performance_schema.global_status " +
            "WHERE VARIABLE_NAME='Created_tmp_disk_tables'", Long.class);
        log.info("tmp_disk_tables={} at {}", tmpDisk, jp.getSignature().toShortString());
        return null;
    }
}
```

这个例子只是演示思路：**用 `performance_schema.global_status` 追踪每类接口的临时表增量**，比事后查慢日志更早发现问题。

## 四、面试高频追问

**Q1：`innodb_undo_log_truncate` 打开就一定能截断吗？**

A：不一定。截断有两个硬条件：文件超过 `innodb_max_undo_log_size`，且被选中的表空间上没有「未 purge 完」的 undo。最老的读视图（长事务、长查询、复制/备份持快照）会让 purging 停滞，此时无论怎么挑都截不动。所以生产上要看 `trx_rseg_history_len` 和 `innodb_trx`，而不是只看那个开关。

**Q2：为什么需要至少两个 undo 表空间？**

A：因为截断是「下线一个文件，重建它」，下线期间必须有另一个表空间接收新 undo。只有一个的话，要么不能截（空间继续涨），要么得停业务，违背在线可用性目标。

**Q3：`ibtmp1` 和 `tmpdir` 下的临时文件怎么区分？**

A：`tmpdir` 下的是 TempTable 引擎的 mmap 文件，随会话结束释放，由 `temptable_max_ram` / `temptable_max_mmap` 控制；`ibtmp1` 是 InnoDB 内部临时表空间，承载需要 InnoDB 语义的内部临时表（DDL 排序、溢出等），只在实例重启时重建。看 `information_schema.FILES` 能确认 `ibtmp1` 的当前大小。

**Q4：重启能解决所有 undo 问题吗？**

A：不能。`innodb_fast_shutdown=1` 时重启不做完整 purge，undo 不会清；`=0` 时关闭快但恢复慢。而且重启会中断业务。更稳的是「杀掉长事务 → 等 purge → 看 History List 归零」，重启只是最后手段。另外，主从架构下主库重启会引发切换，代价更高。

**Q5：既然 `ibtmp1` 只涨不缩，怎么设计容量告警？**

A：不看百分比，看「绝对值 + 增长速率」双阈值。比如单实例 `ibtmp1` > 30G 或 1 小时增长 > 5G 就告警。同时要区分「业务临时表」和「DDL 导致」，前者可以靠索引优化，后者只能排期。

## 五、一个真实案例的复盘

某报表服务在月初跑月结，`ibtmp1` 从 1G 涨到 28G，磁盘使用率 100%，MySQL 写失败。复盘链路：

1. 月结 SQL 里有一个 `GROUP BY` + `ORDER BY` 的大查询，走不到索引。
2. `tmp_table_size` 只有 16M，`sort_buffer_size` 256K，排序直接落盘。
3. InnoDB 内部临时表被撑大，`ibtmp1` autoextend 到 28G。
4. 磁盘满 → binlog 写失败 → 主库不可写。
5. 应急：`KILL` 查询 + 重启实例（`ibtmp1` 重建，回到 12M）。

治理：给该查询加了覆盖索引，拆成两步聚合；`sort_buffer_size` 调到 2M（仅对该会话）；月结任务改到从库；监控加「临时表落盘比例 + `ibtmp1` 增速」。之后三个月 `ibtmp1` 稳定在 200M 以内。

## 总结

- undo 表空间的敌人是**最老读视图**，不是开关；看 `trx_rseg_history_len` 比看文件大小更早。
- `ibtmp1` 的敌人是**内部临时表**（排序/分组/DDL），且它**不会自动缩**，重启才重建。
- Java 侧能做的不是「事后救」，而是「不让它长大」：事务里不做远程调用、不要深分页、给报表查询加索引、把长查询赶到从库。

下一阶段会写 Kafka 的 Fetch 会话和 Redis 的空间治理，都是「不看不知道，一看吓一跳」的典型。
