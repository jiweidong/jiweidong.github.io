---
title: 【PostgreSQL 深挖】长任务进度观测：pg_stat_progress_* 视图族、锁等待归因与 Java 采集
date: 2026-12-11 08:00:00
tags:
  - PostgreSQL
  - 可观测性
  - 数据库
  - Java
categories:
  - PostgreSQL 深挖
author: 东哥
---

# 【PostgreSQL 深挖】长任务进度观测

## 前言

线上有个真实场景：一张 2.4 亿行的订单表加索引，`CREATE INDEX CONCURRENTLY` 跑了 47 分钟。DBA 问「还要多久」，运维只能看 `pg_stat_activity` 里那一行 `state = active`、`query = create index concurrently ...`，除此之外一无所知。于是有了下面这段对话：

> 「能不能查进度？」
> 「没有百分比。」
> 「那怎么判断它是不是卡住了？」
> 「看它在等什么 wait_event。」

这不是 PostgreSQL 的缺陷，而是它的设计取向：**PG 是进程模型，一个后端进程干一件事，长任务天然没有中间反馈通道**。MySQL 早在 `performance_schema` 里给了阶段表，PG 则是一步步补齐的——从 9.6 的 VACUUM 进度，到 12 的 CREATE INDEX / CLUSTER，到 13 的 ANALYZE / BASEBACKUP，到 14 的 COPY。

这篇文章把 `pg_stat_progress_*` 这一族视图讲透：**每个视图的字段语义、phase 状态机怎么读、为什么很多任务算不出百分比、怎么把它接进 Java 的指标体系、以及五个线上踩过的坑**。最后给你一张和 MySQL `performance_schema` 的对照表，面试被问到「怎么观测长任务」时不至于只会说「看 slow log」。

---

## 一、先搞清楚：进度视图到底在观测什么

`pg_stat_progress_*` 不是「任务日志」，它是**当前正在运行的后端进程的内部计数器快照**。三个关键性质决定了它的用法：

1. **只有当前值，没有历史**。任务结束，行就消失。想要趋势，必须自己按固定间隔采样。
2. **一个后端进程最多出现在一个视图里**（同一个 pid 不会同时在 vacuum 和 create_index）。
3. **`phase` 是状态机的一个状态，不是百分比**。百分比要自己用 `xxx_done / xxx_total` 算，而且**有些任务压根没有 total**。

先看全家族：

| 视图 | 引入版本 | 观测对象 | 有 total 吗 |
|---|---|---|---|
| `pg_stat_progress_vacuum` | 9.6 | VACUUM / autovacuum | ❌ 只有 `heap_blks_total`，扫描进度不等于完成度 |
| `pg_stat_progress_create_index` | 12 | CREATE INDEX [CONCURRENTLY] / REINDEX | ✅ `blocks_total` / `tuples_total` |
| `pg_stat_progress_cluster` | 12 | CLUSTER / VACUUM FULL | ✅ `heap_blks_total` |
| `pg_stat_progress_basebackup` | 13 | pg_basebackup | ✅ `backup_total`（流式时可能为 0） |
| `pg_stat_progress_analyze` | 13 | ANALYZE | ✅ `sample_blks_total` |
| `pg_stat_progress_copy` | 14 | COPY FROM / COPY TO | ✅ `bytes_total`（管道场景为 0） |

注意第一行的坑：`pg_stat_progress_vacuum` 的 `heap_blks_scanned / heap_blks_total` 看起来像百分比，但它只是「扫到哪了」，后面还有 vacuuming indices、truncating heap、final cleanup 三个阶段，加起来可能比扫描本身还久。**用扫描比例当完成度，会得到一个先冲到 90% 然后卡住不动的假进度条。**

---

## 二、create_index：最需要进度、也最容易误读

`pg_stat_progress_create_index` 的字段：

| 字段 | 含义 |
|---|---|
| `pid` / `datname` | 后端进程与库 |
| `relid` | 被建索引的表 |
| `index_relid` | 索引本身（REINDEX 时有值） |
| `command` | `CREATE INDEX` / `CREATE INDEX CONCURRENTLY` / `REINDEX` / `REINDEX CONCURRENTLY` |
| `phase` | 当前阶段 |
| `lockers_total` / `lockers_done` | 并发建索引时要等的事务数/已完成数 |
| `current_locker_pid` | 当前正在等的那个事务的 pid |
| `blocks_total` / `blocks_done` | 堆表块进度 |
| `tuples_total` / `tuples_done` | 元组进度（部分阶段才有） |
| `partitions_total` / `partitions_done` | 分区表的分区进度 |

`phase` 的取值与含义：

| phase | 在干什么 | 会不会「卡很久」 |
|---|---|---|
| `initializing` | 建索引元数据、拿快照 | 正常很短 |
| `waiting for readers` | 等所有**持有旧快照**的事务结束 | ⚠️ 长事务会把它按在这里 |
| `building index` | 实际扫描堆、构建索引 | 长，但是健康的长 |
| `waiting for writers` | 等可能写入的并发事务 | ⚠️ 长事务同样致命 |
| `loading tuples` | 仅 REINDEX CONCURRENTLY，把增量元组补进新索引 | 通常很短 |

**这就是那句「卡在 waiting for readers」的真实含义**：不是索引建得慢，而是你有一个跑了 40 分钟的只读事务（常见于导出任务、`pg_dump`、一个忘了提交的 REPEATABLE READ 事务）一直握着老快照，CONCURRENTLY 必须等它结束才能继续。这时候正确的动作不是加大 `maintenance_work_mem`，而是：

```sql
-- 谁在挡路
SELECT pid, state, xact_start, now() - xact_start AS age, query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY age DESC
LIMIT 10;
```

`backend_xmin` 非空且 `xact_start` 很老，就是它。要么等，要么 `pg_cancel_backend`（先 cancel，别直接 terminate，terminate 会回滚整个事务，可能更慢）。

进度怎么算才靠谱：

```sql
SELECT
  pid,
  command,
  phase,
  CASE WHEN blocks_total > 0
       THEN round(100.0 * blocks_done / blocks_total, 1) END AS pct_by_blocks,
  CASE WHEN tuples_total > 0
       THEN round(100.0 * tuples_done / tuples_total, 1) END AS pct_by_tuples,
  lockers_total, lockers_done
FROM pg_stat_progress_create_index;
```

**别把两个百分比混着展示**。在 `building index` 阶段用 blocks 算，在 `loading tuples` 阶段用 tuples 算，否则进度条会倒退。

---

## 三、cluster / analyze / copy / basebackup：各自的读法

### 3.1 cluster（CLUSTER、VACUUM FULL）

```sql
SELECT pid, command, phase,
       heap_tuples_scanned, heap_tuples_written,
       heap_blks_total, heap_blks_scanned,
       index_rebuild_count
FROM pg_stat_progress_cluster;
```

phase 序列：`initializing` → `seq scanning heap` → `index scanning heap` → `sorting tuples` → `writing new heap` → `swapping relation files` → `rebuilding index` → `performing final cleanup`。

两个经验：

- **`swapping relation files` 阶段没有计数器在动**，但它没卡，只是在换文件。这时候如果告警规则是「计数器 10 分钟不变就报警」，会误报。规则要按 phase 区分。
- `VACUUM FULL` 也走这个视图（`command = 'VACUUM FULL'`），不是 `pg_stat_progress_vacuum`。这是很多人第一次查不到 VACUUM FULL 进度的原因。

### 3.2 analyze

```sql
SELECT pid, relid::regclass, phase,
       sample_blks_total, sample_blks_scanned,
       ext_stats_total, ext_stats_computed,
       child_tables_total, child_tables_done,
       current_child_table_relid::regclass
FROM pg_stat_progress_analyze;
```

phase：`acquiring sample rows` → `acquiring inherited sample rows` → `computing statistics` → `finalizing acquire`（PG 源码里的拼写就是 `finalizing acquire`，不是 `acquiring`，写监控规则时别手抖改错）。

分区表或继承表多的时候，`child_tables_done / child_tables_total` 是最直观的进度。

### 3.3 copy

```sql
SELECT pid, relid::regclass, command, type,
       bytes_processed, bytes_total,
       tuples_processed, tuples_excluded
FROM pg_stat_progress_copy;
```

`type` 是 `FILE` / `PIPE` / `CALLBACK`。**从管道（`COPY FROM STDIN`）进来的数据没有 `bytes_total`**，只有已处理字节数——因为源头是流，PG 不知道总量。做 UI 时这种情况只能显示「已处理 X MB」，不要硬凑百分比。

### 3.4 basebackup

```sql
SELECT pid, phase, backup_total, backup_streamed,
       tablespaces_total, tablespaces_streamed
FROM pg_stat_progress_basebackup;
```

phase：`initializing` → `starting backup` → `streaming database files` → `transferring wal files`/`waiting for wal archiving` → `finalizing backup`。

**`backup_total` 为 0 是合法状态**，表示服务端在流式发送、事先不知道总量（`--no-estimate-size` 或老版本客户端）。监控里不能把它当除零错误炸掉。

---

## 四、把它接进 Java：一个可用的采样器

生产上我们不会让人盯着 `psql`。做法是：**每 5 秒采样一次，落地为指标 + 保留最近 N 次的 phase 序列**，用「phase 停留时长」而不是「进度百分比」做告警主信号。

### 4.1 统一采样 SQL

把五个视图归一化成同一张结构，方便一个循环处理：

```sql
WITH tasks AS (
  SELECT 'vacuum' AS kind, pid, datname, relid, phase,
         heap_blks_scanned AS done, heap_blks_total AS total, NULL::bigint AS aux
  FROM pg_stat_progress_vacuum
  UNION ALL
  SELECT 'create_index', pid, datname, relid, phase,
         blocks_done, blocks_total, tuples_done
  FROM pg_stat_progress_create_index
  UNION ALL
  SELECT 'cluster', pid, datname, relid, phase,
         heap_blks_scanned, heap_blks_total, heap_tuples_written
  FROM pg_stat_progress_cluster
  UNION ALL
  SELECT 'analyze', pid, datname, relid, phase,
         sample_blks_scanned, sample_blks_total, ext_stats_computed
  FROM pg_stat_progress_analyze
  UNION ALL
  SELECT 'copy', pid, datname, relid, phase,
         bytes_processed, NULLIF(bytes_total, 0), tuples_processed
  FROM pg_stat_progress_copy
)
SELECT t.*, a.query, a.usename, a.wait_event_type, a.wait_event,
       now() - a.xact_start AS xact_age
FROM tasks t
LEFT JOIN pg_stat_activity a USING (pid);
```

### 4.2 Java 采样器

```java
@Component
public class PgProgressSampler {

    private static final Logger log = LoggerFactory.getLogger(PgProgressSampler.class);
    private final JdbcTemplate jdbc;
    private final MeterRegistry meters;
    // pid -> 上一次的 (phase, 时间戳, 计数器)
    private final Map<Integer, PhaseState> states = new ConcurrentHashMap<>();

    public PgProgressSampler(JdbcTemplate jdbc, MeterRegistry meters) {
        this.jdbc = jdbc;
        this.meters = meters;
    }

    @Scheduled(fixedDelay = 5_000)
    public void sample() {
        List<Map<String, Object>> rows;
        try {
            rows = jdbc.queryForList(SAMPLE_SQL);
        } catch (DataAccessException e) {
            // 视图权限不足或版本不支持，降级为一次告警后跳过，不要每 5 秒刷屏
            log.warn("pg progress sample failed: {}", e.getMessage());
            return;
        }
        Set<Integer> alive = new HashSet<>();
        for (Map<String, Object> r : rows) {
            int pid = ((Number) r.get("pid")).intValue();
            alive.add(pid);
            String kind = (String) r.get("kind");
            String phase = (String) r.get("phase");

            PhaseState st = states.computeIfAbsent(pid, k -> new PhaseState(kind, phase));
            if (!st.phase.equals(phase)) {
                log.info("pg task pid={} kind={} phase {} -> {}", pid, kind, st.phase, phase);
                st.phase = phase;
                st.phaseSince = System.currentTimeMillis();
            }
            long stuckMs = System.currentTimeMillis() - st.phaseSince;

            meters.gauge("pg.task.stuck.seconds",
                    Tags.of("kind", kind, "phase", phase), st, s -> stuckMs / 1000.0);
            meters.gauge("pg.task.progress.ratio",
                    Tags.of("kind", kind), st, s -> ratio(r));
        }
        // 任务结束，清理状态并上报一次总时长
        states.keySet().retainAll(alive);
    }

    private double ratio(Map<String, Object> r) {
        Number done = (Number) r.get("done");
        Number total = (Number) r.get("total");
        if (done == null || total == null || total.longValue() <= 0) return -1; // -1 表示不可计算
        return Math.min(1.0, done.doubleValue() / total.doubleValue());
    }

    static final class PhaseState {
        final String kind;
        String phase;
        long phaseSince = System.currentTimeMillis();
        PhaseState(String kind, String phase) { this.kind = kind; this.phase = phase; }
    }
}
```

几个工程细节，都是踩出来的：

- **`ratio` 返回 -1 表示「不可算」**，不要让 Micrometer 里出现 NaN 或除零；看板上把 -1 渲染成「进行中」而不是 0%。
- **`states.keySet().retainAll(alive)` 是必须的**，否则 pid 复用后你会把新任务误认为老任务，phase 停留时长直接错乱。
- **采样本身有成本**：五个视图都是内存结构，开销很小，但如果库上有几十个 autovacuum 同时跑，`LEFT JOIN pg_stat_activity` 会扫全表。5 秒一次、限制在上百行以内是安全的；1 秒一次就没必要了。

### 4.3 告警规则：盯 phase，不盯百分比

| 规则 | 条件 | 说明 |
|---|---|---|
| 阶段停滞 | 同一 `kind + phase` 持续 > 15min 且计数器未变 | 排除 `swapping relation files`、`waiting for wal archiving` 这类「本来就不动」的阶段 |
| 锁等待型停滞 | `phase = waiting for readers/writers` 持续 > 5min | 直接附带 `current_locker_pid` 和它的事务年龄 |
| 长事务共犯 | 存在 `xact_age > 30min` 且 `backend_xmin` 非空 | 这是 CONCURRENTLY 卡死的根因，提前报 |
| 复制/备份场景 | `backup_streamed` 10min 不涨 | 通常是 WAL 堆积或网络问题 |

**不要设置「进度 30 分钟没到 50% 就报警」**。表大小差两个数量级，这种规则只会被静音。

---

## 五、五个线上坑

**坑 1：视图查不到，不代表任务没跑。**
`pg_stat_progress_*` 只反映**当前实例**上**当前后端**的状态。备库上执行的长查询、另一个实例上的任务，都查不到。另外普通用户默认看不到别人的行，需要 `pg_read_all_stats` 角色（PG 10+）：

```sql
GRANT pg_read_all_stats TO monitor_user;
```

**坑 2：把 autovacuum 当手动 VACUUM 处理。**
autovacuum 的进度也在 `pg_stat_progress_vacuum` 里，但它的 pid 对应的 `backend_type = 'autovacuum worker'`。监控里把两者混在一起统计，会得到「VACUUM 数量暴涨」的假警报。用 `pg_stat_activity.backend_type` 区分。

**坑 3：`waiting for readers` 时去调 `maintenance_work_mem`。**
这个阶段根本不建索引，调内存无效。真正要做的是找出老快照事务。反过来，在 `building index` 阶段，`maintenance_work_mem` 不够会导致索引构建落盘（外部排序），这才是该调参数的时机。

**坑 4：以为 `CREATE INDEX CONCURRENTLY` 失败会留下干净现场。**
它会留下一个 `INVALID` 索引。重跑之前必须：

```sql
SELECT indexrelid::regclass, indrelid::regclass, indisvalid
FROM pg_index WHERE NOT indisvalid;

DROP INDEX CONCURRENTLY IF EXISTS idx_xxx;  -- 确认后再删
```

否则第二次 `CREATE INDEX CONCURRENTLY` 会因为同名对象存在直接报错，而你可能以为「上次没建成所以可以直接重跑」。

**坑 5：采样频率与「进度倒退」的错觉。**
`blocks_done` 在某些阶段会重置（比如 REINDEX CONCURRENTLY 进入 `loading tuples`），如果前端直接画折线，用户会看到进度从 100% 掉到 5%。后端要在 phase 变化时打一个「阶段切换」事件，前端按阶段分段展示，而不是拼成一条全局进度条。

---

## 六、和 MySQL 的对照

| 维度 | PostgreSQL | MySQL |
|---|---|---|
| 载体 | `pg_stat_progress_*` 视图，一个任务一个视图 | `performance_schema` 的 stage 表 + `INFORMATION_SCHEMA.PROCESSLIST` |
| 粒度 | 块/元组/字节级计数器 | stage 事件（`stage/sql/...`），部分有 `WORK_COMPLETED/WORK_ESTIMATED` |
| 历史 | 无，需自采 | `events_stages_history_long` 有限保留 |
| 并发任务 | 每个后端一行 | 每个线程多行 stage |
| 长事务阻塞 | 显式 `waiting for readers/writers` + `lockers_*` | 通过 `metadata_locks` / `innodb_trx` 推断 |
| 典型盲区 | VACUUM 无总进度、管道 COPY 无总量 | stage 粒度粗，DDL 进度视版本而定 |

一句话总结差异：**MySQL 是「事件流」，PG 是「状态快照」**。所以 MySQL 侧适合看「这一步花了多久」，PG 侧适合看「现在卡在哪一步、卡了多久」。

---

## 七、面试追问

**Q1：为什么 `pg_stat_progress_vacuum` 没有百分比？**
因为 VACUUM 的工作量在开始前不可知：dead tuple 的分布、索引数量、是否能 truncate 空页、freeze 需求都影响总工作量。`heap_blks_total` 只是堆的块数，扫描完还要清索引、清堆、截断、清理，这些阶段的成本无法预估。给出百分比反而是误导。

**Q2：`CREATE INDEX CONCURRENTLY` 为什么会「卡住」？**
它要经历两次「等所有并发事务」：开始建之前等持有旧快照的读事务（`waiting for readers`），建完之后等可能写入的事务（`waiting for writers`），靠 `SnapshotAny`/`XactLockTableWait` 保证不遗漏。任何一个长事务都会把它按在那里。诊断看 `pg_stat_activity.backend_xmin` 和 `pg_locks`。

**Q3：进度视图能查到历史任务吗？**
不能。它是当前后端进程的内存计数器，任务结束即消失。要历史只能自己按间隔采样落库，或者用 `pg_stat_statements`（但它记的是语句级统计，不含阶段进度）。

**Q4：采样会不会影响性能？**
视图本身是读内存，成本可忽略。真正的成本在 `JOIN pg_stat_activity`（每行要拿锁）和高频轮询。5–15 秒一次、只取前 N 行是安全区间。

**Q5：怎么判断一个长任务是「慢」还是「死」？**
三个信号叠加：① `phase` 是否在变；② 对应计数器是否在涨；③ `wait_event` 是什么。`wait_event_type = Lock` 说明在等锁，`IO` 说明在等磁盘，空且计数器在涨说明在算。三者都不动超过 15 分钟，才叫「疑似死」。

---

## 总结

- `pg_stat_progress_*` 是**状态快照**，不是日志，也不是百分比；`phase` 才是第一手信息。
- 五个视图各有盲区：VACUUM 无总进度、管道 COPY 无总量、streaming basebackup 的 `backup_total` 可能为 0、`swapping relation files` 阶段计数器本来就不动。
- 生产观测的正确姿势：**5 秒采样 + 按 phase 记停留时长 + 盯 `waiting for readers/writers`**，而不是盯一个假的百分比。
- Java 侧只要一个 `@Scheduled` + Micrometer gauge + `pid` 状态清理，就能把 PG 的长任务接进现有监控体系。
- 面试被问「怎么观测长任务」，回答「PG 看 phase 状态机、MySQL 看 stage 事件流、两者都要自己补历史」，比背视图名有用得多。
