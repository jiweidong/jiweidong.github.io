---
title: 【PostgreSQL 深挖】声明式分区深度解析：分区裁剪、分区数爆炸与 DETACH 的锁真相
date: 2026-12-14 08:00:00
tags:
  - PostgreSQL
  - 分区表
  - 数据库
  - 执行计划
  - Java
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 深挖】声明式分区深度解析：分区裁剪、分区数爆炸与 DETACH 的锁真相

## 前言

单表到十亿行之后，问题从来不是「查询慢」这么简单：`VACUUM` 扫不完、索引深度从 3 层涨到 5 层、按时间归档只能 `DELETE` 出巨大的 WAL、`count(*)` 变成灾难。分区是标准解法，但 PostgreSQL 的分区和 MySQL 的分区在实现上几乎是两套东西——MySQL 是「一个表内部的路由」，PostgreSQL 是「父表 + 一堆真实子表的继承式路由」，理解差异才不会踩坑。

这篇文章只讲声明式分区（`PARTITION BY`），不展开继承式分区的历史包袱，重点回答四个生产中真正会痛的问题：

1. 分区裁剪在什么情况下会**失效**（尤其是预编译语句）；
2. 分区数量涨到几百上千之后，**计划时间**为什么会先崩；
3. `DETACH PARTITION` 到底拿什么锁，为什么「加个分区」会把业务卡住；
4. Java / JPA 侧需要注意什么。

## 一、先看物理结构：父表是空的

声明式分区在 PostgreSQL 里是「父表 + 子表」，父表本身**不存任何行**：

```sql
CREATE TABLE orders (
    id          bigint      NOT NULL,
    tenant_id   bigint      NOT NULL,
    created_at  timestamptz NOT NULL,
    amount      numeric(12,2),
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2026_12 PARTITION OF orders
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```

三个必须记住的约束：

- **分区键必须进主键/唯一约束**。上面 `PRIMARY KEY (id, created_at)` 是必须的，因为唯一索引只能在单个分区内成立。想「按 id 唯一、按时间分区」在 PG 里做不到（PG 17 也没有全局索引），只能靠应用层或额外的去重表。
- **边界是左闭右开**，`FROM ('2026-12-01') TO ('2027-01-01')` 包含 12-01，不包含 1-1。写错成 `TO ('2026-12-31')` 会丢掉 12-31 当天的数据。
- **没有匹配分区就直接报错**，不会自动建、也不会落到某个「兜底表」，除非你显式建了 `DEFAULT` 分区。

`DEFAULT` 分区看起来很香，实际是个坑：一旦存在默认分区，`ATTACH` 新分区和 `DETACH` 默认分区都要扫全表校验约束，而且默认分区会变成一个越滚越大的热点表。生产上建议**不建 DEFAULT，用预建任务 + 告警**兜住。

## 二、分区裁剪：三种失效场景

裁剪（partition pruning）分两个阶段：

| 阶段 | 时机 | 依赖 |
|---|---|---|
| 计划期裁剪 | `EXPLAIN` 时 | 常量条件、`enable_partition_pruning=on` |
| 执行期裁剪 | `ExecutorStart` / 参数化重扫描 | 绑定参数（`$1`）、`Append` 节点的子计划 |

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT sum(amount) FROM orders
WHERE created_at >= '2026-12-01' AND created_at < '2026-12-08';
-- Append 下只会出现 orders_2026_12
```

### 2.1 场景一：函数包裹分区键

```sql
-- 不能裁剪
WHERE date_trunc('day', created_at) = '2026-12-01'
-- 能裁剪
WHERE created_at >= '2026-12-01' AND created_at < '2026-12-02'
```

只要分区键被函数包住，优化器就拿不到区间。这条和索引失效是同一个道理，但分区的代价更大——扫描的是全部分区。

### 2.2 场景二：预编译语句走了通用计划

这是最隐蔽的一个。JDBC 默认 `prepareThreshold=5`，第 5 次执行后服务端可能切换到 **generic plan**，此时参数是 `$1`，计划期无法裁剪，只能靠执行期裁剪。执行期裁剪本身没问题，但注意：

- 执行期裁剪发生在**执行器初始化**阶段，`EXPLAIN`（不 analyze）看不到真实裁剪结果，你会误判；
- 如果查询里同时有 `ORDER BY ... LIMIT`，执行期裁剪 + 排序可能让计划选择变差；
- `plan_cache_mode = force_custom_plan` 可以强制每次重规划，代价是 CPU。

排查手法：

```sql
PREPARE p(timestamptz, timestamptz) AS
  SELECT count(*) FROM orders WHERE created_at >= $1 AND created_at < $2;
EXPLAIN (ANALYZE) EXECUTE p('2026-12-01','2026-12-08');
-- 看 "Subplans Removed: N"，N > 0 说明执行期裁剪生效
```

### 2.3 场景三：分区键类型不匹配

`created_at` 是 `timestamptz`，你传 `'2026-12-01'` 字符串，PG 会按字面量转换；但如果列是 `date` 而参数是 `timestamp`，或者用了 `::text` 比较，裁剪就退化。**分区键和查询条件必须是同一个类型**，Java 侧尤其要注意 `LocalDateTime` / `OffsetDateTime` / `java.util.Date` 映射到 `timestamp` / `timestamptz` 的差异。

## 三、分区数爆炸：先崩的不是 IO，是计划时间

分区表的规划成本近似是 `O(分区数)`：每个分区都要做一次约束匹配。1000 个分区、单条 SQL 计划耗时 5~20ms 是常态，高 QPS 下这部分 CPU 非常可观。

```sql
-- 看计划时间
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
-- Planning Time: 12.431 ms   <-- 超过 5ms 就要警惕
-- Execution Time: 0.8 ms
```

治理手段按性价比排序：

1. **减少分区数**：按周不按天、按季度不按月。归档粒度用 `DETACH` 解决，不需要靠分区粒度。
2. **保证裁剪**：裁剪后子计划数从 1000 降到 1，计划时间同步下降。`EXPLAIN` 里看 `Append` 的子节点数量。
3. **`enable_partitionwise_join` / `enable_partitionwise_aggregate`**：让 join 和聚合下推到分区级并行，但只在分区数适中时有收益，分区很多时反而放大计划时间。
4. **避免在父表上做 `count(*)` 分页**：`SELECT count(*)` 必须扫全部子分区，前端「总共 N 条」的需求建议改成「是否有下一页」的 `limit+1` 判断。

### 3.1 索引也是「每个分区一份」

```sql
CREATE INDEX idx_orders_tenant ON orders (tenant_id, created_at);
-- 实际会在每个分区上各建一个索引，父表上的那个是"空壳"
```

这带来两个后果：

- 建索引的耗时会随分区数线性增长，`CREATE INDEX` 会持有每个分区的锁，务必用 `CONCURRENTLY`（注意 `CONCURRENTLY` 不支持在事务块里执行，Flyway 需要单独拆 migration）；
- 索引膨胀也要按分区治理，`REINDEX` 要逐个分区做。

## 四、DETACH 的锁真相

这是最容易引发线上事故的地方。

```sql
ALTER TABLE orders DETACH PARTITION orders_2025_01;          -- ACCESS EXCLUSIVE
ALTER TABLE orders DETACH PARTITION orders_2025_01 CONCURRENTLY; -- SHARE UPDATE EXCLUSIVE
```

- 不带 `CONCURRENTLY`：拿父表的 **ACCESS EXCLUSIVE**，所有对父表的读写全部阻塞。在 PG 里这等于短暂停服。
- 带 `CONCURRENTLY`：只拿 `SHARE UPDATE EXCLUSIVE`，不阻塞 DML，但要求**没有其它事务持有该分区的锁**，否则会等待，且失败后要手工清理（`pg_stat_progress_cluster` 看不到，得看 `pg_locks`）。

`ATTACH` 也一样：

```sql
ALTER TABLE orders ATTACH PARTITION orders_2027_01
  FOR VALUES FROM ('2027-01-01') TO ('2027-02-01');
```

如果新表没有 `CHECK` 约束证明数据都在范围内，PG 会**全表扫描校验**，期间持 `SHARE UPDATE EXCLUSIVE`。正确做法是先加约束，再 attach，再删约束：

```sql
ALTER TABLE orders_2027_01
  ADD CONSTRAINT ck_range CHECK (created_at >= '2027-01-01' AND created_at < '2027-02-01');
ALTER TABLE orders ATTACH PARTITION orders_2027_01 FOR VALUES FROM ('2027-01-01') TO ('2027-02-01');
ALTER TABLE orders_2027_01 DROP CONSTRAINT ck_range;
```

生产规范：**归档用 `DETACH CONCURRENTLY` + 独立事务 + 重试**，预建分区提前 3 个月做，绝不在业务高峰 attach。

## 五、Java / JPA 侧的四个坑

**坑 1：批量插入打爆路由**。JDBC batch 对分区表是逐行路由的（tuple routing），`rewriteBatchedInserts=true` 在多分区场景下会退化成单条插入。按分区键排序后再批量提交，能显著提高每批命中的分区局部性。

**坑 2：JPA 映射不要映射子表**。实体映射父表 `orders` 即可，查询自动裁剪；如果为了「查历史表更快」映射到子表，后续分区滚动就要改代码。

**坑 3：`saveAll` 触发 `INSERT ... RETURNING id`**，在分区表上没问题，但如果你用的是「先查再插」的 upsert，父表上的 `ON CONFLICT` 必须包含分区键，否则直接报错 `there is no unique or exclusion constraint matching the ON CONFLICT specification`。

**坑 4：`count` 与分页**。`Pageable` 的 count 查询会扫全部分区，接口 RT 随分区数增长。用 `Slice`（不查 count）或游标分页（`WHERE created_at < ? ORDER BY created_at DESC LIMIT ?`），后者在分区表上还能配合裁剪。

## 六、一张决策表

| 场景 | 建议 |
|---|---|
| 按时间归档、数据只增不改 | RANGE 按天/周分区，`DETACH CONCURRENTLY` 归档 |
| 多租户、按 tenant 隔离 | LIST 分区（租户数可控时）或 HASH 分区（租户多且均匀） |
| 分区数 > 500 | 先降粒度，再谈优化 |
| 需要全局唯一 | 改用应用层发号或独立去重表 |
| 频繁跨分区 join | 谨慎，`partitionwise_join` 只在分区对齐时有效 |
| 分区键会更新 | 不允许（更新分区键 = 跨分区搬迁，PG 会报错） |

## 七、面试高频追问

**Q：分区表和分库分表什么关系？**
分区在单实例内解决「单表过大」的运维问题（vacuum、归档、索引深度），不解决写入吞吐和连接数；分库分表解决的是容量与并发的水平扩展。两者可以叠加：先分库，再在每个库内按时间分区。

**Q：为什么分区表的主键必须包含分区键？**
因为唯一性只能在单个物理表（分区）内由索引保证，PG 没有全局索引。要让「全局唯一」成立，唯一键必须能推出分区键，从而保证同一唯一键的所有行落在同一分区。

**Q：`DETACH CONCURRENTLY` 会不会阻塞写入？**
不会阻塞 DML，但会等该分区上的长事务结束，且不能在事务块里执行。如果业务有长事务（比如跑批），DETACH 会一直排队，最终可能超时失败——所以归档窗口要避开长事务时段。

## 总结

PostgreSQL 声明式分区的核心心智模型只有一句话：**父表是路由表，分区是真实表，一切优化都围绕「能不能裁剪」和「分区数能不能控住」**。裁剪失效查函数包裹与通用计划，计划时间飙升查分区数，运维事故基本都出在 `ATTACH` / `DETACH` 的锁和默认分区上。把这些边界想清楚，分区表才真的是把「大表」变成「小表集合」，而不是把一个问题变成三个问题。
