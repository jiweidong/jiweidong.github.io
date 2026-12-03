---
title: 【PostgreSQL 深挖】索引类型选型全解析：B-tree、GIN、GiST、BRIN 与部分/表达式索引的 Java 落地
date: 2026-12-03 08:10:00
tags:
  - PostgreSQL
  - 数据库
  - 索引
  - Java
  - 面试
categories:
  - 数据库深挖
author: 东哥
---

# 【PostgreSQL 深挖】索引类型选型全解析：B-tree、GIN、GiST、BRIN 与部分/表达式索引的 Java 落地

## 前言

MySQL 的索引世界基本围绕 B+ 树展开，而 PostgreSQL 把索引做成了**可插拔的访问方法（Access Method）**：B-tree 只是其中一种，此外还有 Hash、GIN、GiST、BRIN、SP-GiST。选错索引类型，轻则慢查询，重则写入放大十倍。

这篇文章解决三个问题：

1. 五种索引各自适合什么数据与什么查询；
2. 部分索引、表达式索引、`INCLUDE` 覆盖索引怎么用；
3. Java（JPA / MyBatis / Flyway）落地时有哪些坑。

站内已有 `postgresql-mvcc-autovacuum-bloat-deep-dive`（MVCC 与膨胀）和 `postgresql-performance-ha`（高可用），本文专攻索引层，不重复。

## 一、五种索引访问方法对比

| 类型 | 结构 | 支持操作符 | 选择性 | 写入代价 | 典型场景 |
|---|---|---|---|---|---|
| B-tree | 平衡多路树 | `=` `<` `>` `BETWEEN` `IN`、前缀 `LIKE 'x%'` | 高 | 低 | 主键、时间范围、排序列 |
| Hash | 哈希表 | 仅 `=` | 高 | 很低 | 超长等值键（少用） |
| GIN | 倒排索引（key → posting list） | `@>` `<@` `&&`、`@@`、`%` | 中 | 高 | jsonb、数组、全文检索、模糊匹配 |
| GiST | 平衡树 + 可扩展谓词 | `&&` `@>` `<@`、KNN `<->` | 中 | 中 | 几何、范围、排除约束 |
| BRIN | 块范围摘要（min/max） | `=` `<` `>` | 低 | 极低 | 天然有序的大表（时间序列） |

一句话记忆：

- **B-tree 是默认答案**，80% 的场景用它；
- **GIN 解决「一个字段里有很多值」**（数组、jsonb、全文）；
- **GiST 解决「两个东西是否相交/相邻」**（几何、时间范围）；
- **BRIN 解决「表很大但物理有序」**（日志、时序）；
- Hash 基本被 B-tree 取代，除非键特别长。

## 二、B-tree：不只是等值

### 2.1 最左前缀与多列顺序

```sql
-- 联合索引 (tenant_id, status, created_at)
CREATE INDEX idx_order_tenant_status_time
  ON orders (tenant_id, status, created_at DESC);
```

能用的查询：

- `WHERE tenant_id = ?`
- `WHERE tenant_id = ? AND status = ?`
- `WHERE tenant_id = ? AND status = ? ORDER BY created_at DESC`
- `WHERE tenant_id = ? AND status IN (...) AND created_at > ?`

不能高效用的：

- `WHERE status = ?`（跳过最左列）
- `WHERE tenant_id = ? AND created_at > ?`（中间列缺失，只能用 tenant_id 部分）

多列索引的顺序原则：**等值列在前，范围列在后，排序列跟随范围列**。

### 2.2 `INCLUDE` 覆盖索引

```sql
CREATE INDEX idx_order_cover
  ON orders (tenant_id, status, created_at DESC)
  INCLUDE (amount, user_id);
```

`INCLUDE` 的列只存在叶子节点，不参与排序与唯一性判断。好处是能做成 **index-only scan**，避免回表。

但注意：PostgreSQL 的 index-only scan 依赖 **visibility map**。如果表刚大批量更新、autovacuum 还没跑，visibility map 不完整，优化器仍会回表。所以「建了覆盖索引却没变快」的第一反应应该是看 `pg_stat_user_tables.n_dead_tup` 和 `VACUUM` 进度。

### 2.3 排序与 NULL

```sql
-- NULLS LAST 需要与索引排序一致
CREATE INDEX idx_task_due ON tasks (due_at ASC NULLS LAST);
```

B-tree 默认 `NULLS LAST`（升序）。如果查询写 `ORDER BY due_at DESC NULLS FIRST`，索引方向与 NULL 位置都要匹配，否则会多一次 Sort。

## 三、GIN：jsonb、数组与全文检索

GIN 是「Generalized Inverted Index」，本质是 **key → 文档 ID 列表** 的倒排表。它适合「一个字段包含多个值」的场景。

### 3.1 jsonb 包含查询

```sql
CREATE TABLE product (
  id          bigserial PRIMARY KEY,
  tenant_id   bigint NOT NULL,
  attrs       jsonb NOT NULL
);

-- 默认 jsonb_ops，支持 @> ? ?& ?|
CREATE INDEX idx_product_attrs ON product USING gin (attrs);

-- 只想索引 key 是否存在，用 jsonb_path_ops，索引更小更快
CREATE INDEX idx_product_attrs_path ON product USING gin (attrs jsonb_path_ops);

SELECT id FROM product
WHERE tenant_id = 1 AND attrs @> '{"brand":"acme","color":"red"}';
```

`jsonb_ops` vs `jsonb_path_ops`：

| 操作符类 | 支持操作符 | 索引大小 | 适用 |
|---|---|---|---|
| `jsonb_ops` | `@>` `?` `?&` `?|` | 较大 | 需要判断 key 是否存在 |
| `jsonb_path_ops` | 仅 `@>` | 小 30%~50% | 只做包含查询（推荐） |

### 3.2 数组与全文

```sql
CREATE INDEX idx_article_tags ON article USING gin (tags);
SELECT * FROM article WHERE tags && ARRAY['java','ai'];

CREATE INDEX idx_article_fts ON article USING gin (to_tsvector('simple', title || ' ' || body));
SELECT * FROM article
WHERE to_tsvector('simple', title || ' ' || body) @@ plainto_tsquery('simple', '向量检索');
```

中文全文检索需要分词扩展（`zhparser` / `pg_jieba`），否则 `simple` 配置会把整句当一个词。

### 3.3 GIN 的写入代价与 `fastupdate`

GIN 的写入比 B-tree 贵得多，因为要拆 key、写 posting list。PostgreSQL 默认开启 `fastupdate`：新条目先进入 **pending list**，等达到 `gin_pending_list_limit`（默认 4MB）或 VACUUM 时再批量合并。

这带来两个现象：

- 写入快，但**刚写入的数据查不到**（要等 pending list 合并）；
- pending list 过大时，第一次查询会触发一次昂贵的合并，造成毛刺。

```sql
-- 查看 pending list
SELECT * FROM gin_pending_list_limit; -- 参数
-- 手动清理（会持锁，谨慎）
SELECT gin_clean_pending_list('idx_article_fts');
```

对实时性要求高的检索，可以关闭 `fastupdate`，用写入延迟换查询稳定性。

## 四、GiST：范围与「相交」

GiST 适合「多维空间里的相交/包含/最近邻」。最实用的例子不是几何，而是**时间范围排除约束**。

### 4.1 会议室预订：不允许时间重叠

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE booking (
  id        bigserial PRIMARY KEY,
  room_id   bigint NOT NULL,
  period    tstzrange NOT NULL,
  EXCLUDE USING gist (
    room_id WITH =,
    period  WITH &&
  )
);
```

这条约束的含义是：同一个 `room_id` 下，`period` 不允许相交。数据库层面直接杜绝了「并发预订同一会议室」的问题，比应用层加锁可靠得多。

`btree_gist` 扩展让 `bigint` 这类标量类型也能参与 GiST 索引，否则 `room_id WITH =` 无法建索引。

### 4.2 KNN 最近邻

```sql
CREATE INDEX idx_place_geo ON place USING gist (location);
SELECT id, name FROM place
ORDER BY location <-> point(116.4, 39.9)
LIMIT 10;
```

`<->` 是距离操作符，GiST 支持 KNN 扫描，能直接走索引取 Top-N。

## 五、BRIN：大表 + 物理有序

BRIN 不存每一行，只存**每个数据块范围的 min/max**。所以索引极小：10GB 的表，BRIN 索引可能只有几十 KB。

```sql
CREATE INDEX idx_log_created_brin ON access_log
USING brin (created_at) WITH (pages_per_range = 32);
```

适用条件（缺一不可）：

1. 表非常大（至少几 GB）；
2. 列值与物理存储顺序强相关（自增 ID、时间戳）；
3. 查询是范围扫描，且能排除大量块。

反例：在随机分布的 `user_id` 上建 BRIN，几乎每个块范围都包含目标值，扫描时要把所有块都读一遍，还不如全表扫描。

`pages_per_range` 的权衡：

- 越小 → 摘要越精细，索引越大，过滤越准；
- 越大 → 索引越小，但每个范围覆盖的块多，可能读很多无用块。

经验值 32~128，按表的大小和查询范围调。

## 六、部分索引与表达式索引

### 6.1 部分索引：只索引「热」数据

```sql
-- 订单表 1 亿行，但只有 PENDING 的 5 万行需要频繁查
CREATE INDEX idx_order_pending
  ON orders (created_at)
  WHERE status = 'PENDING';
```

索引从 GB 级降到 MB 级，写入也只维护这一小部分。

**关键限制**：查询的 `WHERE` 必须能「蕴含」索引条件，优化器才会用。比如 `WHERE status = 'PENDING' AND created_at > now() - interval '1 day'` 可以；`WHERE status IN ('PENDING','PAID')` 不行。

### 6.2 表达式索引：大小写不敏感的唯一约束

```sql
-- 邮箱不区分大小写
CREATE UNIQUE INDEX uk_user_email_lower ON users (lower(email));

-- 查询必须写同样的表达式
SELECT * FROM users WHERE lower(email) = lower(?);
```

Java 侧常见坑：JPA 的 `findByEmail` 生成 `WHERE email = ?`，用不上表达式索引。要么在 Repository 里写原生查询，要么在实体上做归一化（统一存小写）。

### 6.3 索引条件与类型转换

PostgreSQL 对类型转换很严格。`varchar` 列与 `bigint` 参数比较时，可能发生隐式转换导致索引失效。Java 侧用 `PreparedStatement` 时，确保参数类型与列类型一致（`setLong` 对 `bigint`，不要对 `varchar`）。

## 七、执行计划怎么读

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT id, amount FROM orders
WHERE tenant_id = 1 AND status = 'PAID' AND created_at > now() - interval '7 days';
```

关注四件事：

1. **用了哪个索引**：`Index Scan` / `Bitmap Index Scan` / `Index Only Scan`；
2. **估算行数 vs 实际行数**：差距超过 10 倍，说明统计信息不准，跑 `ANALYZE`；
3. **Buffers**：`shared hit` 高是好事，`read` 高说明缓存没命中；
4. **Rows Removed by Filter**：过滤掉太多，说明索引选择性不够。

一个典型误判：`Bitmap Index Scan` 不一定是坏事。它在「返回行数较多」时能把随机读变成顺序读，常常比 `Index Scan` 更快。不要看到 Bitmap 就以为走错了。

## 八、Java 落地

### 8.1 Flyway 管理索引变更

```sql
-- V20261203_01__add_gin_index_on_product_attrs.sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_product_attrs_path
  ON product USING gin (attrs jsonb_path_ops);
```

两个关键点：

- **`CREATE INDEX CONCURRENTLY` 不能放在事务里**。Flyway 默认每个 migration 在一个事务中执行，需要配置：

```properties
spring.flyway.mixed=true
# 或在脚本里显式控制，Flyway 对 PostgreSQL 的 CONCURRENTLY 需要 script 配置
```

更稳妥的做法是把并发建索引拆成单独的 migration，并在 Flyway 配置中关闭该脚本的事务（Flyway Teams 支持；社区版可用 `executeInTransaction=false` 的 Java migration）。

- 并发建索引期间如果失败，会留下 `INVALID` 索引，必须 `DROP INDEX` 后重建。

### 8.2 JPA 与 GIN/GiST

Hibernate 不会自动生成 GIN/GiST 索引。`ddl-auto=update` 只会建 B-tree。生产环境应该：

- `ddl-auto=validate` 或 `none`；
- 索引全部由 Flyway/Liquibase 管理；
- 用 `@JdbcTypeCode(SqlTypes.JSON)` 映射 jsonb：

```java
@Entity
public class Product {
    @Id private Long id;

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(columnDefinition = "jsonb")
    private Map<String, Object> attrs;
}
```

### 8.3 MyBatis 动态查询与索引

```xml
<select id="search" resultType="Product">
  SELECT id, name FROM product
  <where>
    <if test="tenantId != null">AND tenant_id = #{tenantId}</if>
    <if test="brand != null">AND attrs @> jsonb_build_object('brand', #{brand})</if>
  </where>
</select>
```

注意 `jsonb_build_object` 的参数类型。如果 `brand` 传的是字符串，生成的是 JSON 字符串，与 `{"brand":"acme"}` 匹配没问题；但如果传数字却当成字符串，`@>` 会匹配失败。

### 8.4 清理无用索引

```sql
SELECT schemaname, relname, indexrelname, idx_scan, pg_size_pretty(pg_relation_size(indexrelid))
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

`idx_scan = 0` 不代表一定没用（可能是刚建的，或者只服务约束）。结合 `pg_stat_user_indexes` 的统计重置时间判断。**每个多余索引都在给写入放大做贡献**，尤其是 GIN。

## 九、踩坑清单

1. **在随机列上建 BRIN**：几乎等于全表扫描，还多了维护成本；
2. **GIN 的 pending list 导致「写完查不到」**：实时检索要评估 `fastupdate`；
3. **表达式索引与查询表达式不一致**：`lower(email)` 必须两边都写；
4. **`CREATE INDEX CONCURRENTLY` 放进事务**：直接报错，或留下 INVALID 索引；
5. **索引太多**：一张表 10 个索引，写入要维护 10 棵 B-tree + 可能的 GIN；
6. **忘记 `ANALYZE`**：统计信息过期，优化器选错索引；
7. **`INCLUDE` 覆盖索引但 visibility map 不完整**：仍然回表；
8. **GiST 排除约束忘了 `btree_gist`**：标量列无法参与。

## 十、面试追问

**Q1：为什么 PostgreSQL 的索引是可插拔的？**
因为它把「索引访问方法」抽象成接口（`amhandler`），每种索引实现自己的 `build`、`insert`、`beginscan`、`gettuple`。优化器根据操作符族（operator family）判断某个索引能否服务某个谓词。

**Q2：GIN 和 B-tree 的写入代价差多少？**
取决于 key 的数量。单个标量列 B-tree 写入是 O(log n)；GIN 要把每个 key 拆开写 posting list，通常贵 3~10 倍。所以不要给低选择性的列建 GIN。

**Q3：BRIN 为什么能这么小？**
它只存每个 block range 的摘要（min/max、null 标记），不存行指针。索引大小 ≈ 表块数 / `pages_per_range` × 摘要大小。

**Q4：部分索引什么时候不会被使用？**
当查询条件不能逻辑蕴含索引的 `WHERE` 条件时。优化器不会为了用部分索引去改查询语义。

**Q5：`Index Only Scan` 为什么还会读表？**
因为需要 visibility map 确认行可见。`VACUUM` 之后 visibility map 才完整。大批量更新后立刻查，常见 `Heap Fetches` 很高。

## 十一、总结

- 默认用 B-tree，多列顺序遵循「等值 → 范围 → 排序」；
- jsonb/数组/全文用 GIN，注意 `jsonb_path_ops` 与 `fastupdate`；
- 范围相交、几何、KNN 用 GiST，排除约束是杀器；
- 大表 + 物理有序用 BRIN，随机列别碰；
- 部分索引和表达式索引能把索引缩小一个数量级，但查询必须匹配；
- Java 侧记住三件事：索引交给 Flyway、`ddl-auto` 关掉、参数类型要对齐。

索引不是越多越好，而是**每一种索引都要为某类查询付租金**。想清楚查询形态，再决定建什么。
