---
title: 【PostgreSQL 深挖】可见性映射、hint bits 与 Index-Only Scan：一条查询到底少读了几页
date: 2026-12-16 08:00:00
tags:
  - PostgreSQL
  - 数据库
  - MVCC
  - 索引优化
  - Java
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 深挖】可见性映射、hint bits 与 Index-Only Scan

## 前言

你可能遇到过这种怪事：

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders WHERE created_at > now() - interval '1 day';
```

计划里明明白白写着 `Index Only Scan using idx_orders_created_at`，听起来像「只读索引，不碰表」，但跑出来一看：

```
Heap Fetches: 1843200
Buffers: shared hit=1902340 read=812
```

索引明明覆盖了查询，为什么还回表一百八十万次？

答案不在索引里，而在 **visibility map（可见性映射，简称 VM）** 里。Index-Only Scan 能不能真的「只读索引」，取决于它要读的那个堆页有没有被标记为 **all-visible**。而 all-visible 是由 `VACUUM` 写的，`VACUUM` 又被长事务、复制槽、autovacuum 阈值这些东西牵着走。

这篇把这条链路彻底拆开：堆页上的可见性位、hint bits 的副作用、VM 的物理结构、Index-Only Scan 的判定流程、以及为什么你的 `Heap Fetches` 居高不下。

## 一、堆页上的可见性：MVCC 的代价

PostgreSQL 的 MVCC 是「多版本写在堆里」：一条记录的每个版本都有一个 `xmin`（插入它的事务）和 `xmax`（删除它的事务）。一行是否「对我可见」，不是看一个比特，而是要判断：

- `xmin` 已经提交，并且在我这个快照的 xmin 之前；
- `xmax` 为空，或者 `xmax` 还没提交，或者在我快照之后。

这两个判断每次都要去翻事务状态（clog / CLOG，现在叫 pg_xact），代价不低。于是 PostgreSQL 在元组头里加了几个 **hint bits**：

| 位 | 含义 |
| --- | --- |
| `HEAP_XMIN_COMMITTED` | 插入事务已提交，不用再查 clog |
| `HEAP_XMIN_INVALID` | 插入事务已回滚 |
| `HEAP_XMAX_COMMITTED` | 删除事务已提交 |
| `HEAP_XMAX_INVALID` | 没有有效删除，或删除事务已回滚 |

**hint bits 是「可重算的缓存」**：任何一次读取只要查了一次 clog，就可以顺手把结果写进元组头的 `t_infomask`。于是有一个很多人忽略的副作用：

> 一条纯 `SELECT`，也可能把堆页弄脏，产生写放大。

因为这些位不写 WAL（幂等、可重算），但确实修改了页面，需要经过 shared buffer 标记 dirty、后续 checkpoint 刷盘；只读副本上也会各自重新设置一遍。

**第一次扫描一批冷数据，往往比第二次慢**，一部分原因就是第一次要把 hint bits 补上。这不只是理论：批量导入后立刻做一次全表扫描，`shared hit` 和写入的脏页都会明显高于闲时复扫。

## 二、visibility map 是什么

`VACUUM` 做完一遍之后，如果它确认某个堆页上**所有元组对所有事务都可见**（没有未提交、没有未来快照可见的版本），它就可以给这个页打一个「全员可见」的标签。这个标签不能放在堆页里（堆页本身可能被换出，而且需要一种比页更紧凑的索引），PostgreSQL 把它放在独立的 **VM fork** 里，文件后缀 `_vm`：

```
base/16384/16385       ← 堆表
base/16384/16385_fsm   ← free space map，太空闲空间
base/16384/16385_vm    ← visibility map
```

VM 的结构非常克制：**每个堆页占 2 个 bit**。

- `ALL_VISIBLE`：这个页上的所有元组对所有事务可见；
- `ALL_FROZEN`：这个页上的所有元组都已冻结（frozen），连 anti-wraparound 的 aggressive vacuum 都可以跳过它。

一个 VM 页是 8KB，即 65536 bit，除以 2 正好覆盖 **32768 个堆页**。算一笔账：

| 表大小 | 堆页数 | VM 大小 |
| --- | --- | --- |
| 1GB | 131072 | 4 页 = 32KB |
| 100GB | 13107200 | 400 页 = 3.2MB |
| 1TB | 131072000 | 4000 页 = 32MB |

换句话说，VM 的大小只有表大小的 **1/32768**（每 8KB 堆页只花 2 个 bit），完全可以常驻内存。这也解释了为什么 PostgreSQL 敢于在每次 Index-Only Scan 里检查它，而不是像 MySQL 那样搞覆盖索引加一堆优化器规则。

查看它的入口：

```sql
-- 表级：有多少页被标记为 all-visible
SELECT relname, relpages, relallvisible,
       round(100.0 * relallvisible / NULLIF(relpages, 0), 2) AS visible_pct
FROM pg_class
WHERE relname = 'orders';

-- 扩展视角（更细，需要 CREATE EXTENSION pg_visibility）
CREATE EXTENSION IF NOT EXISTS pg_visibility;
SELECT * FROM pg_visibility_map_summary('orders');   -- (all_visible, all_frozen)
SELECT * FROM pg_visibility_map('orders') LIMIT 5;   -- 每页的 flags
```

`pg_visibility` 还能 `pg_check_visible()`、`pg_check_frozen()` 做一致性校验，排查「VM 说可见、实际还有死元组」这类崩溃恢复后的可疑状态。

## 三、Index-Only Scan 到底怎么判定

执行器拿到一个 Index-Only Scan 计划后，流程是这样的：

```
索引扫描 (返回 TID + 需要的列)
        │
        ├─ 检查该 TID 所在堆页的 VM 位
        │
        ├─ ALL_VISIBLE = 1  ──► 直接相信索引元组，跳过堆
        │
        └─ ALL_VISIBLE = 0  ──► 回表 (heap fetch)，走常规可见性检查
```

注意一个细节：**索引条目本身也有可见性问题**。索引里可能残留已被 DELETE 但还没被 VACUUM 清掉的条目，所以即便索引覆盖了所有列，也要靠 VM 来「担保这一页没有需要重新判断的版本」。这就是 `Heap Fetches` 计数器的来源——它统计的是因为 VM 没有置位而不得不回表的次数，而不是「索引没覆盖列」的次数。

两个前提缺一不可：

1. **索引要覆盖查询需要的所有列**。`SELECT count(*)` 不看列，任何索引都行；`SELECT id, amount` 则需要 `(created_at, id, amount)` 或者 `INCLUDE (id, amount)`。
2. **堆页要被 VACUUM 标记为 all-visible**。插入之后不会自动置位，必须等一次 VACUUM（autovacuum 或手动）。

做个能复现的实验：

```sql
CREATE TABLE orders (
  id bigserial PRIMARY KEY,
  created_at timestamptz NOT NULL,
  amount numeric(12,2) NOT NULL
);
INSERT INTO orders (created_at, amount)
SELECT now() - (g % 86400) * interval '1 second', (g % 1000)
FROM generate_series(1, 1000000) g;
CREATE INDEX idx_orders_created_at ON orders (created_at) INCLUDE (amount);
ANALYZE orders;

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders WHERE created_at > now() - interval '1 hour';
-- Index Only Scan ..., Heap Fetches: 大量

VACUUM orders;

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders WHERE created_at > now() - interval '1 hour';
-- Heap Fetches: 0 (或接近 0)
```

这里还有一个容易困惑的点：**刚插入的数据，`ANALYZE` 不会设置 VM 位，只有 `VACUUM` 会**。很多人跑完 `ANALYZE` 看到统计信息更新了，就以为优化器该选 Index-Only Scan 了——计划是选了，但执行时全部回表。

## 四、谁在阻止 VM 位被设置

VM 位不是「VACUUM 想设就能设」。它必须满足：**页上没有任何元组可能对未来某个仍活跃的快照可见的旧版本**。换句话说，VACUUM 要能确定一个全局的「可见性水位」，而下面这些东西会把水位按死：

### 1. 长事务与老快照

```sql
-- 谁挡着 xmin 水位？
SELECT pid, state, backend_xmin, xact_start, query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY backend_xmin;

-- 复制槽也会保留旧版本
SELECT slot_name, xmin, catalog_xmin, active
FROM pg_replication_slots;
```

一个开了 6 小时没提交的只读事务、一个失活但没删的逻辑复制槽，都会让 VACUUM 无法回收那段时间之后的旧版本，VM 位自然设不上。这跟 `mysql-innodb-purge-history-list` 篇里说的 History List 被长事务拖住是同一个道理，只是 PostgreSQL 的表现是「Index-Only Scan 失效」，MySQL 的表现是「undo 膨胀」。

### 2. autovacuum 阈值不够

默认 `autovacuum_vacuum_scale_factor = 0.2`，意思是表有 20% 的行被更新/删除才触发。一张 1 亿行的表要改 2000 万行才轮到 vacuum——这期间几乎所有页都不是 all-visible。

```sql
ALTER TABLE orders SET (
  autovacuum_vacuum_scale_factor = 0.02,
  autovacuum_vacuum_threshold = 5000,
  autovacuum_vacuum_cost_delay = 2
);
```

对**只插入**的表，PG 13+ 还有一个专门的参数：`autovacuum_vacuum_insert_threshold`（默认 1000）和 `autovacuum_vacuum_insert_scale_factor`（默认 0.2）。如果不设，纯追加表可能很久都不会被 vacuum，导致 Index-Only Scan 一直回表——这就是很多「日志表、事件表」明明没更新却 `Heap Fetches` 爆表的原因。

### 3. 高频更新让 all-visible 无法维持

更新会产生新版本，直到 VACUUM 清理完之前，该页不可能 all-visible。更新越频繁，VM 位的「保鲜期」越短。HOT 更新（更新非索引列）能减少索引膨胀，但同样需要 vacuum 才能重新置位。

### 4. 索引本身没覆盖

`SELECT *` 永远不会是 Index-Only Scan。`SELECT id, amount` 而没有把 `amount` 放进 `INCLUDE`，也一样。看计划时不要只看节点名，要看 `Heap Fetches` 和 `Buffers`。

## 五、运维清单与几个反直觉点

**清单一：看比例，不看绝对值。** `relallvisible / relpages` 低于 90% 就值得查原因；低于 50% 基本可以确定 vacuum 被什么挡住了。

**清单二：`VACUUM (VERBOSE)` 看页数变化。** 不要在生产高峰期手动 `VACUUM FULL`（会拿 `ACCESS EXCLUSIVE` 锁并重写整表），需要回收空间用 `pg_repack` 或 `VACUUM (INDEX_CLEANUP ON)`。

**清单三：只读副本同样吃这套。** 物理复制会把 VM 一起复制过去，但 hint bits 不会通过 WAL 传（因为它们不记 WAL），副本第一次读仍可能补写；VM 位本身是 WAL 记录的（VACUUM 的日志会传播），所以主库 vacuum 完，副本的 Index-Only Scan 也会变好。

**清单四：冻结与可见性是两个位。** `ALL_FROZEN` 是给 anti-wraparound vacuum 加速用的，逻辑上它蕴含 `ALL_VISIBLE`。如果 `pg_check_frozen` 报出不一致，通常意味着崩溃恢复或 `pg_visibility` 层面的异常，需要 `VACUUM (FREEZE)` 修复后复查。

**反直觉点：hint bits 让 SELECT 产生写。** 在只读报表库上跑大规模 `SELECT`，可能带来可观的写流量和 WAL（取决于是否开启 checksum 与页面脏化），如果底层是只读介质（比如某些对象存储挂载），甚至会出现「只读查询报错」。排查时用 `pg_stat_statements` 看不出来，要看 `pg_stat_user_tables.n_tup_hot_upd` 和实际的 dirty buffer 指标。

## 六、面试追问：五个常见问题

**Q1：Index-Only Scan 一定要有 `VACUUM` 吗？**
不一定，但如果没有 VM 置位，它退化成「Index Scan + heap fetch」，性能接近普通索引扫描。理论上优化器仍可能选 Index-Only Scan 节点，但 `Heap Fetches` 会告诉你没省下多少。

**Q2：为什么 `SELECT count(*)` 比 `SELECT count(id)` 更容易走 Index-Only Scan？**
后者需要 `id` 在索引里（主键索引当然有），前者不需要任何列。两者都依赖 VM，区别只在索引是否覆盖。

**Q3：VM 位是精确的还是保守的？**
保守的：VACUUM 宁可漏标也不会错标。所以 `Heap Fetches` 大于 0 只能说明「可能有可见性问题」，不代表一定有死元组。

**Q4：`pg_class.relallvisible` 为 0，但表是只读的，为什么？**
只读表如果从未被 VACUUM（比如从备份恢复后没跑过），VM 就是空的；另外如果有复制槽长时间不消费，主库的 xmin 水位被拖住，也置不上位。

**Q5：为什么我的 `Heap Fetches` 在夜间 vacuum 之后又涨回去了？**
看是否有大批量更新/插入、长事务、或者 `autovacuum_vacuum_insert_threshold` 没配导致插入表永远等不到 vacuum。

## 七、Java 侧怎么观测

DBA 不会天天盯着 `pg_class`，把这条指标接进应用的巡检里更现实：

```java
public record IndexOnlyScanHealth(
        String relname, long relpages, long relallvisible, double visiblePct) {}

public List<IndexOnlyScanHealth> checkVisibility(DataSource ds) throws SQLException {
    String sql = """
        SELECT relname, relpages, relallvisible,
               CASE WHEN relpages = 0 THEN 0
                    ELSE round(100.0 * relallvisible / relpages, 2) END AS visible_pct
        FROM pg_class
        WHERE relkind = 'r' AND relpages > 10000
        ORDER BY relpages DESC
        """;
    List<IndexOnlyScanHealth> list = new ArrayList<>();
    try (Connection c = ds.getConnection(); PreparedStatement ps = c.prepareStatement(sql);
         ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            list.add(new IndexOnlyScanHealth(
                    rs.getString(1), rs.getLong(2), rs.getLong(3), rs.getDouble(4)));
        }
    }
    return list;
}
```

配合 Micrometer 打点，阈值告警（比如低于 80% 且表超过 10 万页），再联动 `pg_stat_activity` 里 `backend_xmin` 最老的事务，基本能在十分钟内定位到是「谁挡住了 vacuum」。

如果是 ShardingSphere 之类的分库分表中间件，注意 `pg_class` 查询要落到每个物理库，不能只查逻辑库——分片表在每个库上的 vacuum 状态是独立的。

## 总结

- Index-Only Scan 的「Only」不是免费的，它靠 **visibility map** 担保堆页全员可见；
- VM 每页 2 bit，一个 8KB 的 VM 页覆盖 32768 个堆页，体积极小；
- VACUUM 才能置位，长事务、复制槽、autovacuum 阈值、纯插入表的 insert 阈值都会让位子失效；
- `Heap Fetches` 是这件事唯一诚实的指标，`EXPLAIN (ANALYZE, BUFFERS)` 必看；
- hint bits 是可见性判断的缓存，纯 SELECT 也可能弄脏页面，排查冷读抖动时要考虑进去。

下次看到 `Index Only Scan` 却慢，先别骂优化器，先问一句：**这张表的 VM 位，上一次是被谁按住的？**
