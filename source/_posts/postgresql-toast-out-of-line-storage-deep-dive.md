---
title: 【PostgreSQL 深挖】TOAST 行外存储深度解析：一行 1MB 的 JSON 为什么没把 8KB 的页撑爆
date: 2026-12-10 08:05:00
tags:
  - PostgreSQL
  - TOAST
  - 存储
  - JPA
  - Java
categories:
  - PostgreSQL 深挖
author: 东哥
---

# 【PostgreSQL 深挖】TOAST 行外存储深度解析

## 前言

PostgreSQL 的页是 8KB。这是它从 1990 年代继承下来的物理约束，也是很多性能现象的根因。

但现实里，一张表存着 `jsonb` 大字段、`text` 长文、`bytea` 附件，单行轻松到几 MB——它并没有报错，也没有把页撑爆。救场的就是 **TOAST**（The Oversized-Attribute Storage Technique）。

TOAST 是 PG 里最「隐形」的子系统：平时你感觉不到它，一旦出问题就是三类典型症状——`SELECT *` 慢得离谱、表不大但磁盘炸了、更新一个字段却产生十倍写放大、`VACUUM` 永远追不上。

这篇文章把 TOAST 从页结构讲到 Java 侧的 JPA 落地。

---

## 一、问题的起点：元组不能跨页

PG 的存储单位是页（block），默认 8KB：

```
+--------------------------------------------------+
| PageHeader (24B) | ItemId 数组 | 空闲空间 | 元组... |
+--------------------------------------------------+
```

关键约束：**一个元组（tuple）必须完整地放在一个页里，不能跨页**。因为 `ItemId` 只记录 `(offset, length)`，如果允许跨页，每次访问都要链式跳转，随机 IO 会失控。

于是元组最大只能到约 8160 字节（8KB 减页头、ItemId、行头、对齐）。当一行的实际数据超过这个数，PG 只有三条路：

1. 压缩（把行压到能放下）；
2. 把大字段「搬出去」存到另一张表（行外存储）；
3. 两者结合。

这就是 TOAST 的全部设计。

---

## 二、触发条件：2KB 与 2KB

具体阈值（源码 `heaptoast.c`）：

| 常量 | 值 | 含义 |
|---|---|---|
| `TOAST_TUPLE_THRESHOLD` | 约 2032B | 行超过它就**尝试** TOAST |
| `TOAST_TUPLE_TARGET` | 约 2032B | 压缩/搬出后**目标**压到这个值以下 |
| `TOAST_MAX_CHUNK_SIZE` | 约 1996B | 每个 chunk 的数据上限 |

注意两个细节：

1. **阈值不是 8KB，而是 2KB。** 也就是说一行 3KB 的记录已经会触发 TOAST 处理（先尝试压缩）。这让 PG 的页内能放下更多行，缓存命中率更高——TOAST 不只是「超大字段的补丁」，它其实是**行宽控制机制**。
2. **`toast_tuple_target` 可以按表调整**（PG 11+），范围 128B ~ 8160B：

```sql
ALTER TABLE articles SET (toast_tuple_target = 4096);
```

调大它 = 允许更多数据留在主表行内 = 少一次 TOAST 表的随机读，但主表页能放的行数变少。这是个明确的 trade-off，高频点查的宽表值得调。

---

## 三、四种存储策略：什么时候压、什么时候搬

每个「可变长」列都有自己的 `attstorage` 属性：

| 策略 | 压缩 | 行外存储 | 典型用途 |
|---|---|---|---|
| `PLAIN` | 否 | 否 | 定长类型（int、timestamp）、`name` 等；**不能用于大字段** |
| `EXTENDED` | 是 | 是 | 默认值，`text`/`bytea`/`jsonb`/`varchar` 的默认策略 |
| `EXTERNAL` | 否 | 是 | 已经被压缩过的数据（如 gzip 后的 bytea），再压没意义还费 CPU |
| `MAIN` | 是 | 尽量不 | 优先压缩留在行内，实在放不下才搬出去 |

查看与修改：

```sql
SELECT attname, atttypid::regtype, attstorage, attcompression
FROM pg_attribute
WHERE attrelid = 'articles'::regclass AND attnum > 0;

-- 已经存了压缩数据（比如图片 zip）的列，关掉二次压缩
ALTER TABLE articles ALTER COLUMN payload SET STORAGE EXTERNAL;
```

`EXTERNAL` 是最容易被忽略的优化：对 `bytea` 存 gzip/zip 的场景，`EXTENDED` 会先尝试 pglz 压缩，而 pglz 对已压缩数据几乎无效，纯烧 CPU（大字段上能吃掉 10~20% 的写入 CPU）。改成 `EXTERNAL` 收益立竿见影。

---

## 四、TOAST 表长什么样

每张有 TOAST 列的表，都有一张配套的 TOAST 表：

```sql
SELECT c.relname AS toast_table, pg_size_pretty(pg_total_relation_size(c.oid))
FROM pg_class c
JOIN pg_class m ON m.reltoastrelid = c.oid
WHERE m.relname = 'articles';
```

结构大致是：

```
chunk_id (oid)  | chunk_seq (int4) | chunk_data (bytea, ≤1996B)
----------------+------------------+---------------------------
   16385        |        0         |  ...1996 bytes...
   16385        |        1         |  ...1996 bytes...
```

主表行里存的是一个 **18 字节的 varattrib_pointer**（含 varlena 头、总长度、是否压缩、TOAST 表的 relid、chunk_id、chunk 数量）。读的时候：

```
主表元组 → 看到 pointer → 去 TOAST 表按 chunk_id 顺序取 N 个 chunk → 拼接 → 解压 → 得到值
```

由此得出一条重要的性能事实：**TOAST 值不是一次顺序读，而是 N 次按 `(chunk_id, chunk_seq)` 的索引/顺序扫描。** 一个 1MB 的字段 ≈ 500 个 chunk，等于 500 次页内元组访问——如果这些 chunk 不在 shared_buffers 里，就是 500 次随机 IO（实际会更少，因为 chunk 通常物理连续，但**逻辑上不保证连续**）。

---

## 五、压缩：pglz 还是 lz4

PG 14 起支持 `lz4`：

```sql
SHOW default_toast_compression;         -- pglz | lz4
ALTER TABLE articles ALTER COLUMN body SET COMPRESSION lz4;
```

| 维度 | pglz | lz4 |
|---|---|---|
| 压缩率 | 略高（文本类约高 3~8%） | 略低 |
| 压缩速度 | 慢（约为 lz4 的 1/3~1/5） | 快 |
| 解压速度 | 慢 | 快（GB/s 级） |
| 适用 | 冷数据、存储敏感 | 热数据、CPU 敏感 |

判断「到底压没压」：

```sql
SELECT pg_column_size(body) AS stored_size,   -- 压缩后（行外则是指针大小）
       length(body) AS logical_size,          -- 解压后逻辑长度
       octet_length(body)
FROM articles WHERE id = 1;
```

`pg_column_size` 对一个被 TOAST 的列返回的是**指针大小（约 18B）**，不是原始大小——这点非常容易误判，很多人拿它算「字段占多少空间」，得到 18 字节后一脸懵。要看真实占用得看 TOAST 表大小。

---

## 六、五类真实症状与归因

### 症状 1：`SELECT *` 慢，但 `SELECT id, title` 很快

原因：`SELECT *` 会 detoast 所有大字段（500 次 chunk 读 + 解压），而 `SELECT id, title` 只需要主表页，TOAST 表完全不碰。

这就是「**列裁剪比索引更重要**」在 PG 里的具体形态。一个 `SELECT *` 的 ORM 查询，可能比手写投影慢 20 倍。

### 症状 2：表只有 200MB，磁盘占了 12GB

TOAST 表是独立的 relation，不算在主表大小里：

```sql
SELECT pg_size_pretty(pg_relation_size('articles'))        AS main,
       pg_size_pretty(pg_relation_size(reltoastrelid))     AS toast,
       pg_size_pretty(pg_indexes_size('articles'))         AS idx,
       pg_size_pretty(pg_total_relation_size('articles'))  AS total
FROM pg_class WHERE relname = 'articles';
```

`pg_total_relation_size` 才包含 TOAST 和索引。做容量规划时用错函数，会得出「磁盘用量对不上」的结论。

### 症状 3：更新一个小字段，却产生巨大写放大

这是 TOAST 最贵的坑。TOAST 表**不支持原地更新**（MVCC 语义），每次值变化都会写一整套新 chunk：

```sql
UPDATE articles SET body = body || '追加一段' WHERE id = 1;
```

1MB 的 body → 500 个 chunk 全部重写（不是只写变化的尾部），旧 chunk 变成 dead tuple；
主表也要写一个新版本（HOT update 失效，因为 pointer 变了）；
等于 **2 倍以上** 的写放大，加上 WAL（`full_page_writes` 下更狠）。

一个「每秒更新文章阅读数」的写法如果是 `UPDATE articles SET views=views+1` 而 articles 表带 1MB body——即使只改 `views`，只要该行有 TOAST 列且触发了行迁移，代价都很可观。真正的高频计数器必须**拆表**。

### 症状 4：`VACUUM` 追不上，TOAST 表膨胀

`pg_stat_all_tables` 里 `n_dead_tup` 高但 `last_autovacuum` 很新，要看是不是 TOAST 表：

```sql
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_all_tables
WHERE relname LIKE 'pg_toast_%'
ORDER BY n_dead_tup DESC LIMIT 10;
```

TOAST 表的 autovacuum 阈值跟随主表设置，但**扫描成本远高于主表**（chunk 多）。大字段表要单独调：

```sql
ALTER TABLE articles SET (
  autovacuum_vacuum_scale_factor = 0.02,
  autovacuum_vacuum_cost_limit = 2000
);
```

### 症状 5：逻辑复制/CDC 传输量爆炸

逻辑复制会把 detoast 后的**完整值**放进 WAL 逻辑解码输出。一张 100 万行、平均 50KB jsonb 的表，一次全量快照就是 50GB 的逻辑流；而且每次更新哪怕只改一个 key，也是整值重传（除非用 `PARTIAL_JSON` 那套思路，PG 侧对应的是不做整列替换）。

---

## 七、索引与 TOAST 的关系

关键结论：**普通 B-tree 索引不存 TOAST 值。**

- 索引里存的是「被索引列的值的副本」——但如果该列是 TOAST 的，索引会存 detoast 后的**前缀**（受 `INDEX_SIZE` 限制，约 2712 字节），超长部分会被截断（对 `text` 的 `text_ops` 会报错 `index row size exceeds maximum`）。
- 所以「给 1MB 的 text 建普通索引」根本建不上；要用 `md5(body)` 表达式索引或 `GIN` 全文索引。

```sql
-- ❌ 会失败：index row size 2712 exceeds maximum
CREATE INDEX ON articles (body);

-- ✅ 方案一：哈希表达式索引（等值查询）
CREATE INDEX ON articles (md5(body));

-- ✅ 方案二：全文检索
CREATE INDEX ON articles USING gin (to_tsvector('simple', body));
```

---

## 八、Java / JPA 侧落地

### 1. `@Basic(fetch = LAZY)` 对基本类型**无效**

这是 JPA 里最经典的误解。规范允许对 basic 属性标 LAZY，但 Hibernate 默认**忽略**它，除非开启字节码增强：

```java
@Entity
public class Article {
    @Id Long id;
    String title;

    @Lob
    @Basic(fetch = FetchType.LAZY)   // 不加增强就是摆设
    @Column(columnDefinition = "text")
    String body;
}
```

开启方式（Maven 插件）：

```xml
<plugin>
  <groupId>org.hibernate.orm</groupId>
  <artifactId>hibernate-enhance-maven-plugin</artifactId>
  <executions><execution>
    <goals><goal>enhance</goal></goals>
  </execution></executions>
</plugin>
```

### 2. 最可靠的做法：投影 / DTO，不要查实体

```java
public interface ArticleSummary {
    Long getId();
    String getTitle();
    Instant getPublishedAt();
}

// 生成的 SQL 只 select 三列，完全不触 TOAST
List<ArticleSummary> findByStatus(String status);
```

Native 投影同理：

```java
@Query(value = """
    SELECT id, title, published_at
    FROM articles WHERE status = :status ORDER BY published_at DESC LIMIT 20
    """, nativeQuery = true)
List<Object[]> findRecentRows(@Param("status") String status);
```

### 3. 需要读大字段时，用流式/分段

```java
// JDBC：设置 fetchSize，避免一次性把 1MB × N 行拉进堆
stmt.setFetchSize(50);

// Hibernate：@Lob + java.sql.Blob 可以按流读
@Lob @Column(name = "payload")
private Blob payload;

try (InputStream in = payload.getBinaryStream()) { ... }
```

### 4. 高频小字段更新，必须拆表

```java
// ❌ 每次 +1 都在重写 1MB TOAST
article.setViews(article.getViews() + 1);

// ✅ 计数拆到窄表 / Redis，异步落库
counterRepository.increment(articleId);
```

### 5. 监控：把 TOAST 大小做进指标

```java
@Scheduled(fixedDelay = 60_000)
public void reportToastSize() {
    jdbc.query("""
        SELECT c.relname, pg_total_relation_size(c.oid) AS total,
               pg_relation_size(c.reltoastrelid) AS toast
        FROM pg_class c
        WHERE c.relname IN ('articles','attachments')
        """, rs -> {
            gauge("pg.table.total", rs.getLong("total"), rs.getString("relname"));
            gauge("pg.table.toast", rs.getLong("toast"), rs.getString("relname"));
        });
}
```

TOAST 占比 > 70% 且持续增长，就是「该拆表/该换成对象存储」的信号。

---

## 九、与 MySQL 行溢出对比

| 维度 | PostgreSQL TOAST | MySQL InnoDB 行溢出 |
|---|---|---|
| 触发阈值 | 约 2KB（可调 `toast_tuple_target`） | 行 > 半页（约 8KB） |
| 存储位置 | 独立 TOAST 表，chunk 化 | 溢出页（`DYNAMIC`/`COMPRESSED`），20 字节指针 |
| 压缩 | pglz / lz4，可按列指定 | `COMPRESSED` 行格式（zlib），整行压 |
| 索引大字段 | 需表达式/GIN 索引 | 前缀索引（767/3072 字节） |
| 更新代价 | 全量 chunk 重写 | 溢出页重写 |
| 可观测性 | `pg_relation_size(reltoastrelid)` | `information_schema.tables.data_length` 已含溢出 |

核心差异：PG 的 TOAST 是**按列**的、**独立表**的、**阈值低（2KB）**；InnoDB 是**按行**的、**同表溢出页**的、**阈值高（8KB）**。所以 PG 更容易出现「TOAST 表比主表大 50 倍」的形态。

---

## 十、踩坑清单

1. **`pg_column_size` 对 TOAST 列返回 18B**，误以为是「字段很小」。
2. **`SELECT *` 的代价被严重低估**，在带大字段的表上它等于「全表 detoast」。
3. **`UPDATE` 一个小字段也重写整个 TOAST 值**，高频计数器必须拆表。
4. **`EXTERNAL` 忘了设**，对已压缩数据做二次 pglz 压缩，白烧 CPU。
5. **`ALTER TABLE ... ALTER COLUMN ... TYPE` 在大字段表上会重写整表 + TOAST**，锁表几十分钟；用新列 + 双写迁移。
6. **逻辑复制/`pg_dump` 传输量按 detoast 后计算**，1TB 主表可能导出 5TB。
7. **`toast_tuple_target` 调大后主表页能放的行变少**，点查变快但范围扫描变慢，要按访问模式选。
8. **`VACUUM FULL` 会重写 TOAST 表**，需要 2 倍磁盘，且持 `ACCESS EXCLUSIVE` 锁。

---

## 十一、面试追问

**Q1：一行数据最大能有多大？**
答：理论上 1GB（varlena 的 30 位长度限制），单字段最大 1GB。但实际受 TOAST 表 chunk 数量与 `max_stack_depth`、内存限制影响。

**Q2：TOAST 的触发阈值为什么是 2KB 而不是 8KB？**
答：目的不只是「放不下」，更是控制行宽以提高页内元组密度和缓存命中率。超过 2KB 就尝试压缩/外置，让一行尽量小。

**Q3：TOAST 值更新时会原地修改吗？**
答：不会。MVCC 下整值重写为一组新 chunk，旧 chunk 成为 dead tuple，产生显著的写放大与 vacuum 压力。

**Q4：为什么给大 text 列建普通 B-tree 索引会失败？**
答：索引条目有约 2712 字节上限，TOAST 列 detoast 后会超限（`index row size exceeds maximum`）。要用 md5 表达式索引、GIN 全文索引，或前缀索引（`left(body, 100)`）。

**Q5：`@Basic(fetch=LAZY)` 为什么没用？**
答：JPA 规范允许，但 Hibernate 对 basic 类型默认不做代理，除非构建期字节码增强。正确做法是投影查询。

**Q6：怎么判断该拆表还是该换存储？**
答：看三个指标——TOAST 占 `pg_total_relation_size` 比例、单行平均 TOAST 大小、以及该字段的更新频率。占比高 + 更新频繁 → 拆表；单值大且只读 → 对象存储 + 存 key。

---

## 小结

- PG 的页是 8KB，元组不能跨页；TOAST 用「压缩 + 行外 chunk 存储」解决超宽行。
- 阈值只有约 2KB，所以 TOAST 本质是**行宽控制机制**，不只是超大字段补丁。
- 四种策略 `PLAIN/EXTENDED/EXTERNAL/MAIN` 要按数据特性选，已压缩数据务必 `EXTERNAL`。
- 五个典型症状：`SELECT *` 慢、磁盘对不上、写放大、vacuum 追不上、逻辑复制流量爆炸。
- Java 侧唯一可靠的解是**投影查询 + 拆表 + 监控 TOAST 占比**，不要指望 `@Basic(fetch=LAZY)`。

下一篇换到 PG 的另一条链路：逻辑复制。讲讲 publication/subscription 与 replication slot 如何在「不复制 DDL」的前提下做大版本升级与拆库。
