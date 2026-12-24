---
title: 【MySQL 运维】逻辑备份深度实战：mysqldump 一致性快照、mydumper 并行与「备份能不能恢复」的验收闭环
date: 2026-12-24 08:00:00
tags:
  - MySQL
  - 备份
  - mysqldump
  - mydumper
  - GTID
  - 运维
  - 面试
categories:
  - MySQL
  - 运维实战
author: 东哥
---

# 【MySQL 运维】逻辑备份深度实战：mysqldump 一致性快照、mydumper 并行与「备份能不能恢复」的验收闭环

## 面试官：物理备份又快又小，为什么还要用 mysqldump？

上一轮我们聊了 Clone 插件（`mysql-clone-plugin-physical-clone-deep-practice.md`），那是**整实例、同版本、物理复制**的最短路径。但下面这些场景，Clone 和 Xtrabackup 都办不了：

- 要把 8.0.28 的表迁到 8.4 的实例，或迁到另一个云厂商；
- 只捞一张表 / 一张表的部分数据（`--where`）；
- 要一份人眼可读、可进 Git 做 schema 变更审计的 DDL；
- 要给测试环境造一份脱敏后的数据（`--ignore-table` + 导出后替换字段）；
- 客户要求「单表导出 SQL 文件」交付。

**逻辑备份的不可替代性在「可读、可选择性、可跨版本」，代价是慢、占空间、恢复要重放 SQL。**今天把它的三条主线讲透：一致性怎么保证、恢复为什么慢、怎么验收。

---

## 一、mysqldump 的一致性：三层保证，三个陷阱

### 1.1 `--single-transaction` 到底做了什么

它做的其实只有两步（简化版）：

```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION WITH CONSISTENT SNAPSHOT;
-- 之后所有 SELECT 都读同一个 MVCC 快照
```

然后逐表 `SHOW CREATE TABLE` + `SELECT *`。因为在一个事务里，**所有表的读视图来自同一个时间点**，所以 dump 出来的数据是时间一致的。

关键前提写在这里，面试要答全：

| 前提 | 不满足时的后果 |
|---|---|
| 表必须是 InnoDB | MyISAM 无 MVCC，dump 出来是「逐表当前值」，跨表不一致 |
| 没有 DDL 发生 | DDL 隐式提交并改变表结构，dump 中途表结构可能前后不一（甚至 `SHOW CREATE TABLE` 与 `SELECT` 对不上） |
| 事务隔离级别 RR 及以上 | 若是 RC，`WITH CONSISTENT SNAPSHOT` 行为仍按 RR 生效，但连接层的设置要确认 |
| 长事务不撑爆 undo | 快照会让 undo 无法 purge，dump 3 小时 = 3 小时的版本链，详见 `mysql-innodb-purge-history-list-deep-dive.md` |

还要补一句容易被忽略的：**`--single-transaction` 会自动关闭 `--lock-tables`**（默认是开的，会 `LOCK TABLES` 逐表）。所以只要带上它，通常不需要再手写 `--skip-lock-tables`。但 MyISAM 表要另说——用 `--lock-all-tables` 或 `LOCK TABLES` 才能一致，代价是全局阻塞写。

### 1.2 陷阱一：`--source-data`（老的 `--master-data`）会短暂拿全局读锁

`--source-data=2` 会让 dump 文件开头带上「dump 时的 binlog 位点」注释，用于后续做增量（PITR）或搭建从库。

它的实现方式：

```sql
FLUSH TABLES WITH READ LOCK;   -- 全局读锁：所有写事务被阻塞
SHOW MASTER STATUS;            -- 记位点
START TRANSACTION WITH CONSISTENT SNAPSHOT;
UNLOCK TABLES;                 -- 立刻释放
```

**窗口很短，但拿的是全局读锁。** 如果此刻有一只 30 分钟的长查询占着表，`FTWRL` 会等它结束，期间**整个实例的写全部被阻塞**。线上的表现是：备份任务一启动，写入接口的超时线开始抖，你还以为是自己服务的问题。

规避：

- 在从库/备份专库上做（最常见）；
- 用 GTID 时优先 `--set-gtid-purged` 的方式，不依赖位点；
- 用 `--source-data=2` 时，选业务低峰，并监控 `SHOW PROCESSLIST` 里的 `Waiting for global read lock`；
- 别把备份和发布窗口叠在一起。

### 1.3 陷阱二：`--set-gtid-purged` 选错，导入直接失败

| 取值 | 行为 | 适用 |
|---|---|---|
| `AUTO`（默认） | 源实例开了 GTID 且 `GTID_EXECUTED` 非空时，写入 `SET @@GLOBAL.GTID_PURGED=...` | 导出到一个**空**实例 |
| `OFF` | 不写 GTID 相关语句 | 导入到已有数据的实例（会重新生成本地 GTID） |
| `ON` | 强制写入 | 明确要重建 GTID 集 |

最常见的报错是导入时报：

```
ERROR 1840 (HY000): @@GLOBAL.GTID_PURGED can only be set when @@GLOBAL.GTID_EXECUTED is empty.
```

不是 dump 坏了，是**目标实例已经有 GTID 记录**。要么用 `--set-gtid-purged=OFF` 重导，要么在空实例上导。注意 `OFF` 的代价：目标实例不会认识源实例的 GTID 历史，**后续无法从源库复制**（GTID 集合不一致），做 PITR 时也要重新规划位点。

### 1.4 陷阱三：`SELECT *` 的代价与大字段

- `--quick`：不把结果集缓存在客户端内存里，逐行流式写出。**大表必带**，否则客户端 OOM。
- `--extended-insert`（默认开）：一条 INSERT 拼多行，恢复快、文件小。但 `--max-allowed-packet` 太小时会被拆成多条；拼得过大反而让从库 `binlog` 事件巨大，影响并行复制。
- `--net-buffer-length`：控制拼语句的边界（默认 1MB 左右）。想控制事务粒度就调小它。
- 有 `BLOB`/`JSON` 大字段时，`max_allowed_packet` 不够会直接 `Sending data` 中途断掉，日志里是 `mysqldump: Error 2020`。
- `--skip-extended-insert` 一条一行：适合 diff 和行级恢复，但文件爆炸式变大、恢复慢一个数量级。

### 1.5 为什么 dump 期间从库延迟会飙

dump 是「一致性快照 + 全表扫描」：大表全扫会让 buffer pool 里的热页被冲掉（取决于访问模式），从库延迟会上升；备份源如果是主库，还会抢 IO。所以生产规范通常是：**备份在专用从库执行，备份完事用 `STOP REPLICA` 的语义考虑并不需要，但需要监控复制延迟。**

---

## 二、mydumper / myloader：为什么快，以及一致性换来了什么

### 2.1 多线程导出

mysqldump 是单线程（除 `--dump-slave` 之类）；mydumper 默认多线程按表并行导出，每个表一个文件，边界清楚，方便单表恢复。

```bash
mydumper \
  --host=127.0.0.1 --user=backup --password=*** \
  --threads=8 \
  --trx-consistency-only \
  --compress \
  --rows=1000000 \
  --outputdir=/backup/2026-12-24 \
  --logfile=/backup/2026-12-24/mydumper.log
```

参数含义要点：

- `--trx-consistency-only`：只用事务快照，**不锁全局读锁**（InnoDB 专用）。这是云上 RDS 无 `RELOAD`/`SUPER` 权限时的常规选择，代价是没有 MyISAM 一致性保证；
- `--no-locks`：连表锁都不要，一致性最弱，只在明确知道没有写入时用；
- `--rows=N`：把大表切成 N 行的分片文件，恢复可以并行，也便于失败后重试单个分片；
- `--compress`：导出文件级压缩（gzip），CPU 换 IO，云上带宽就是钱；
- `--build-empty-files`：空表也生成文件，便于统一校验；
- 权限上需要 `SELECT`、`LOCK TABLES`、`RELOAD`（如用 `--lock-all-tables`）、`PROCESS`（看快照）、`REPLICATION CLIENT`（要位点时）。

**一致性怎么来的**：mydumper 默认会先 `FLUSH TABLES WITH READ LOCK` 拿一个短窗口，然后建立事务快照、读位点、释放锁；如果加了 `--trx-consistency-only`，它就只依赖 `START TRANSACTION WITH CONSISTENT SNAPSHOT`（每线程一个事务？实际是主线程快照，子线程继承快照——细节随版本实现变化，**验收时以「跨表关联是否对得上」为准**，不要只信参数）。

对比速查：

| 维度 | mysqldump | mydumper |
|---|---|---|
| 并行度 | 单线程 | 多线程按表/分片 |
| 单表恢复 | 好（一个 .sql） | 需要 `myloader --tables-list` 或手工 |
| 一致性方式 | 事务快照 + 可选 FTWRL | 事务快照 + 短 FTWRL 或 `--trx-consistency-only` |
| 大表 | `--quick` 流式 | 分片文件，可断点重导 |
| 云上受限实例 | 可用（注意权限） | 用 `--no-locks`/`--trx-consistency-only` |
| 安装 | 自带 | 需额外安装（Percona/myodumper 发行包） |

### 2.2 恢复：为什么「先建表后灌数据」快得多

这是面试里的工程题。mysqldump/myloader 恢复慢的三个原因，按影响排序：

1. **二级索引逐行维护**。表上每个二级索引，每插一行都要做一次 B+ 树定位 + 可能的页分裂。若先按主键顺序插入（逻辑备份本身就是按主键顺序），索引维护的开销相对小，但仍然存在。
2. **`UNIQUE`/外键校验**。`foreign_key_checks=0` 只是关校验，不减少维护。
3. **单条大事务的 redo/undo**。默认 `--extended-insert` 拼出的事务越大，undo 和 redo 越多，恢复时若中途失败重来成本高。

常见加速手法（生产/测试环境皆可用，主库慎用）：

```sql
-- 会话级，导入前
SET SESSION unique_checks=0;
SET SESSION foreign_key_checks=0;
SET SESSION sql_log_bin=0;      -- 不写 binlog，仅本地恢复；从库不要这么干
```

导完记得改回来，`sql_log_bin=0` 只适合独立的恢复流程（否则主从直接断）。

真正的大头是**二级索引后建**：

```bash
# 1) 导出时排除索引：只导 CREATE TABLE 的主键部分，或导 schema 后手工去掉二级索引
# 2) 先灌数据
# 3) 再 ALTER TABLE ... ADD INDEX (并行 + 排序后建树，比逐行维护快数倍)
```

`ALTER TABLE ADD INDEX` 是「排序 + 建 B+ 树」，属于批量构建；而边插边维护是「逐行随机访问」，性能差距在百万行级别非常明显。同理，`innodb_primary_key` 最好在 schema 里就定好，恢复时按主键顺序灌。

另一个常被忽略的点：**恢复前把 `innodb_redo_log_capacity` 适当放大**（8.0.30+）。大量写入时 redo 太小会频繁触发 checkpoint 甚至 `Lag` 告警；恢复完成后调回。`innodb_flush_log_at_trx_commit` 恢复期间设 2 能明显加速，但**这是用崩溃安全性换速度**，只允许在可重来的测试环境。

### 2.3 恢复的分阶段验收

逻辑备份最大的风险不是「备份失败」，而是「备份看起来成功但恢复不出来」。建议把恢复拆成三段验收：

```bash
# 阶段 1：只导 schema，检查能不能建表（DDL 兼容性、字符集、row_format）
mysql -uroot < schema.sql

# 阶段 2：导数据（大表分片并行）
myloader --threads=8 --database=myapp --directory=/backup/2026-12-24

# 阶段 3：对账（行数 + 校验和 + 抽样业务查询）
```

对账 SQL 模板：

```sql
SELECT 'article' AS tbl, COUNT(*) AS cnt FROM article
UNION ALL SELECT 'user', COUNT(*) FROM user;

-- 源端/目标端都跑，比差值；差值应为 0
-- 关键表再跑 CHECKSUM TABLE（注意它依赖行格式与排序，跨版本可能不一致）
CHECKSUM TABLE article;
```

`CHECKSUM TABLE` 在跨大版本时**可能不同**（行格式/字符集/列类型实现变化），所以更稳的是「主键范围抽样 + 关键聚合值」：

```sql
SELECT MIN(id), MAX(id), COUNT(*), SUM(CRC32(CONCAT_WS('#', id, title, status))) FROM article;
```

---

## 三、备份体系的工程化：别把脚本当系统

### 3.1 时间线与 RPO/RTO 要对得上

- **RPO**：逻辑全量 + binlog 增量的链路。要保证备份文件里的「位点/GTID」与 binlog 保留区间能接上，否则无法 PITR。`SHOW BINARY LOGS` 的最老文件时间必须早于备份完成时间；
- **RTO**：恢复时间。逻辑备份 2TB 的恢复可能是小时级，RPO 达标 RTO 不达标也没意义；
- **保留策略**：全量保留 N 天 + binlog 保留 M 天，二者要满足「最老全量 + binlog 能覆盖到最老全量」。

### 3.2 调度与互斥：别让两个备份打架

要用分布式锁/或调度系统的互斥（ShedLock 类似机制），保证同一实例的备份与 DDL、备份与备份之间不重叠；备份任务的租约超时必须大于历史最长耗时，否则会出现「僵尸备份」或「双跑」；租约过期要有告警，不能静默重入。

### 3.3 Java 侧做备份治理：四个观测点

```java
// 1) 备份期间的长事务/长查询（防止 FTWRL 被拖住）
String sql = """
  SELECT trx_id, trx_started, trx_mysql_thread_id, trx_query
  FROM information_schema.innodb_trx
  WHERE trx_started < NOW() - INTERVAL 60 SECOND
  ORDER BY trx_started
""";

// 2) 备份期间的元数据锁等待（DDL 与备份互搏）
// sys.schema_table_lock_waits 更直观，但依赖 performance_schema 的 metadata_locks 采样
"SELECT * FROM sys.schema_table_lock_waits LIMIT 20"

// 3) 复制延迟（如果备份在从库）
"SHOW REPLICA STATUS"  // Seconds_Behind_Source / Replica_SQL_Running_State

// 4) 备份产物校验
// 文件大小、行数、表数量在 7 天基线内的漂移
```

第 4 点特别值得做：**备份文件突然变小/变大都要告警**。变小可能是漏表（新表被加入 ignore-table），变大可能是某个 JSON 列失控。这比「备份任务成功」有用一百倍。

### 3.4 备份失败的最常见五个原因

| 原因 | 现象 | 处理 |
|---|---|---|
| 权限不足 | `mysqldump: Got error: 1044` / `LOCK TABLES` 被拒 | 用 `--no-tablespaces` 跳过 tablespace 导出；给对 `SELECT`/`RELOAD`/`REPLICATION CLIENT` |
| `max_allowed_packet` | `Error 2020` 中途断 | 调大（服务端 + 客户端都调） |
| 长查询阻塞 FTWRL | 备份卡住、写入超时 | 改从库备份、错峰、`--set-gtid-purged` 替代位点 |
| 表结构变更 | dump 中途 DDL，恢复报错 | 备份窗口冻结 DDL（发布门禁） |
| 磁盘满 | 写到一半 ENOSPC | 备份前预检空间（预估 = 数据量 × 压缩比 × 安全系数） |

---

## 四、现场面试题

**Q1：`--single-transaction` 和 `--lock-all-tables` 怎么选？**
全 InnoDB → `--single-transaction`，不阻塞写，但长事务要管；存在 MyISAM 或需要位点强一致 → 必须锁。云上 RDS 往往只能用 `--single-transaction`，且要注意 `--lock-tables` 默认行为会锁表（所以务必显式带 `--single-transaction`）。

**Q2：为什么 mysqldump 要 `--quick`？不加会怎样？**
不加时，客户端会把整个 `SELECT` 的结果集缓存在内存里（按表），再写出。大表直接 OOM；加了之后逐行读、逐行写。

**Q3：`--set-gtid-purged=OFF` 之后，这个 dump 还能用来搭从库吗？**
可以导进空实例，但它不会写入 `GTID_PURGED`，所以目标实例的 `GTID_EXECUTED` 从空开始。之后若想让它成为从库，需要 `RESET MASTER` 或用 `CHANGE REPLICATION SOURCE TO ... SOURCE_AUTO_POSITION=1` 时谨慎处理 GTID 集。**结论：OFF 适合「独立导入/测试环境」，不适合「接续复制链」**，搭从库优先 Clone/Xtrabackup/或 `--source-data` + 正确 GTID 处理。

**Q4：为什么备份完了要 `--flush-logs`？**
它会在备份前/后切一个 binlog 文件，让「全量 + 增量」的边界清晰。没有它时，PITR 要处理「全量开始时间点」与 binlog 文件中间的交叉，容易多回放或少回放。

**Q5：逻辑备份能保证 PITR 吗？**
能，但要满足三件事：dump 里有可信位点（`--source-data` 或 GTID）、binlog 保留覆盖、恢复时按位点重放。缺一件就只是「能恢复到某天的全量」，不是 PITR。**很多人把「每天全量」当作「能恢复到秒级」，这是典型的误判。**

---

## 五、速查表

| 需求 | 命令要点 |
|---|---|
| 全库一致、不阻塞写 | `--single-transaction --quick --routines --triggers --events` |
| 只要位点 | `--source-data=2`（注意 FTWRL 窗口，尽量从库做） |
| 跨实例导入 | `--set-gtid-purged=OFF`（目标已有 GTID 时） |
| 只导表结构 | `--no-data` |
| 只导部分行 | `--where="created_at >= '2026-01-01'"` |
| 排除大表 | `--ignore-table=db.big_log` |
| 并行 + 压缩 | `mydumper --threads=8 --compress --rows=1000000` |
| 只保证 InnoDB 快照 | `mydumper --trx-consistency-only` |
| 恢复加速 | `unique_checks=0`、`foreign_key_checks=0`、索引后建、redo 放大 |
| 验收 | 行数 + 主键范围 + CRC/抽样 + 业务查询 + 定时演练 |

一句话总结：**逻辑备份的核心不是「能导出」，而是三件事——一致性边界说得清、恢复时长算得出、对账脚本跑得过。** 这三件做到了，备份才算资产，否则只是磁盘上的心理安慰。
