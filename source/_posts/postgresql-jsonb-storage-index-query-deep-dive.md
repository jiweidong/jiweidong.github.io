---
title: 【PostgreSQL 深挖】JSONB 存储、索引与查询优化深度解析：为什么 GIN 索引没走、为什么 ->> 比 @> 慢 30 倍
date: 2026-12-13 08:00:00
tags:
  - PostgreSQL
  - JSONB
  - 数据库
  - 索引优化
  - Java
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 深挖】JSONB 存储、索引与查询优化深度解析

## 前言

JSONB 是 PostgreSQL 最容易被误用的类型之一。很多人把它当成「schema -free 的万能列」：用户扩展属性、埋点事件、订单快照、配置项，全塞进一个 `jsonb` 字段，再建一个 GIN 索引，觉得万事大吉。

上线三个月后，问题集中爆发：

- 表 800GB，其中 600GB 是 JSONB 和它的 TOAST；
- GIN 索引 120GB，写入延迟周期性尖刺；
- 某个 `data->>'status' = 'PAID'` 的查询死活不走索引，全表扫 40 秒；
- 更新一个字段，整行重写，WAL 打爆从库延迟。

这些问题不是 PostgreSQL 的锅，而是**没有理解 JSONB 的存储格式、操作符语义和索引能力边界**。

这篇文章按「存储 → 操作符 → 索引 → Java 落地 → 治理」拆开讲，重点回答三个面试高频问题：

1. `json` 和 `jsonb` 的区别到底是什么（不要只答「一个存文本一个存二进制」）？
2. 为什么建了 GIN 索引，`->>` 查询还是不走？
3. JSONB 什么时候该拆列，什么时候该继续用？

---

## 一、存储格式：JSONB 到底存了什么

### 1.1 从文本到二进制

`json` 类型就是把原始文本原样存进 varlena，读取时每次都要重新解析；`jsonb` 在写入时做了一次完整的解析和重构：

| 维度 | json | jsonb |
|---|---|---|
| 存储 | 原始文本 | 二进制树（JEntry 数组 + 数据区） |
| 空白/键序 | 保留 | 丢弃，键序不保证 |
| 重复键 | 保留 | 去重，**最后一个生效** |
| 数字 | 文本 | 统一转 `numeric` |
| 写入开销 | 低（几乎不校验） | 高（解析 + 排序 + 去重） |
| 查询开销 | 每次解析 | 直接定位 |
| 索引 | 只能表达式/全文 | GIN / GiST / btree 表达式 |
| 适合 | 审计留痕、原样转发 | 查询、过滤、聚合 |

一个容易踩的坑：**JSONB 会静默丢掉重复键**。

```sql
SELECT '{"a":1,"a":2}'::jsonb;
-- {"a": 2}
```

如果上游把「数组」误写成重复键，你连报错都收不到。跨系统对接时，这类数据损坏极难追溯。

### 1.2 二进制结构

简化来看，一个 JSONB 值的布局是：

```
[ varlena 头 ][ 版本 1 字节 ][ JEntry 数组 ][ 实际数据区 ]
```

- `JEntry` 每个 4 字节，描述对应键/值的类型（string / numeric / bool / null / container）和偏移或长度；
- 容器（object/array）的元素个数存在 JEntry 里，遍历时先读 JEntry 数组再跳数据区，所以取第 N 个键不需要从头扫；
- 键在写入时排序并去重，因此 `?` 存在性判断可以二分。

这意味着：

- **取单个键很快**，与文档大小基本无关；
- **整文档取出仍然要读全部字节**，因为值可能被 TOAST 到行外；
- 大 JSONB 的压缩、TOAST、WAL 成本，都按整个值算。

### 1.3 TOAST：大 JSON 的真实成本

行内元组超过约 2KB 就会触发 TOAST。JSONB 会被压缩（默认 `pglz`，可配 `lz4`），压不下去就切块存到 `pg_toast` 表。

关键结论：

1. **读一个键，可能要把整个 TOAST 链读回来**（除非走索引直接拿到值）；
2. **改一个键 = 重写整个 JSONB + 重写全部 TOAST 块**，不是原地更新；
3. 频繁小更新的 JSONB 列，会产生大量死元组和 TOAST 膨胀，autovacuum 追不上。

这就是「用 JSONB 存计数器/状态机」必然翻车的原因。

---

## 二、操作符：语义决定能不能走索引

### 2.1 常用操作符

| 操作符 | 含义 | 返回 | 可走 GIN |
|---|---|---|---|
| `->` | 取 jsonb 子元素（对象键/数组下标） | jsonb | 否 |
| `->>` | 取文本 | text | 否 |
| `#>` | 按路径取子元素 | jsonb | 否 |
| `#>>` | 按路径取文本 | text | 否 |
| `@>` | 左是否包含右 | bool | **是** |
| `<@` | 右是否包含左 | bool | **是** |
| `?` | 顶层键/数组元素是否存在 | bool | 是（jsonb_ops） |
| `?|` / `?&` | 是否存在任意/全部 | bool | 是（jsonb_ops） |
| `@?` / `@@` | jsonpath 存在/匹配 | bool | 是（需 jsonb_path_ops 或 jsonb_ops） |

### 2.2 为什么 `->>` 不走 GIN

GIN 的 `jsonb_ops` 索引里存的是**键和值的词条**（key terms / value terms），它能回答「文档里是否包含某个键值对」，但回答不了「`data->>'status'` 这个表达式的结果等于什么」。

```sql
-- 走 GIN：包含关系
SELECT * FROM orders WHERE data @> '{"status":"PAID"}';

-- 不走 GIN：表达式结果比较
SELECT * FROM orders WHERE data->>'status' = 'PAID';
```

第二条要加速，必须建**表达式索引**：

```sql
CREATE INDEX idx_orders_status ON orders ((data->>'status'));
-- 或者只索引关心的子集
CREATE INDEX idx_orders_paid ON orders ((data->>'status'))
  WHERE data->>'status' = 'PAID';
```

注意三个「必须完全一致」：

- 表达式必须逐字符一致（`data->>'status'` 和 `(data->'status')::text` 不等价）；
- 类型必须一致：`(data->>'amount')::numeric > 100` 的索引要按 `numeric` 建；
- 查询里不要包函数：`upper(data->>'status')` 会让普通表达式索引失效，需要按 `upper(...)` 建。

### 2.3 `@>` 的隐含陷阱：类型与数组语义

```sql
-- 数字 100 和字符串 "100" 不相等
SELECT '{"amount":100}'::jsonb @> '{"amount":"100"}'::jsonb; -- false

-- 数组包含是「子集」语义，不是「元素相等」
SELECT '{"tags":["a","b","c"]}'::jsonb @> '{"tags":["a"]}'::jsonb; -- true
```

`@>` 对数组做的是「右侧数组的每个元素都在左侧出现」，不去重、不看顺序。用它做「标签精确匹配」时，`["a","a"]` 和 `["a"]` 的判定会让你意外。

另一个高频错误是**参数类型推断**。JDBC 里写：

```java
ps.setString(1, "{\"status\":\"PAID\"}");
// SQL: WHERE data @> ?
```

PG 可能把参数推断成 `text`，报 `operator does not exist: jsonb @> text`。两种修法：

```sql
WHERE data @> ?::jsonb
```

或在 JDBC URL 加 `stringtype=unspecified`（后者影响面更大，慎用）。

---

## 三、索引：GIN 的两种 opclass 与代价

### 3.1 jsonb_ops vs jsonb_path_ops

| 维度 | jsonb_ops | jsonb_path_ops |
|---|---|---|
| 支持 `@>` | 是 | 是 |
| 支持 `?` `?|` `?&` | 是 | **否** |
| 索引体积 | 大（键和值都建词条） | 小（只建路径哈希） |
| 查询速度 | 较慢 | 较快（尤其多条件 `@>`） |
| 适用 | 需要键存在性判断 | 只做包含查询 |

```sql
CREATE INDEX idx_data_gin ON orders USING gin (data jsonb_path_ops);
```

经验值：同一份数据，`jsonb_path_ops` 通常比 `jsonb_ops` 小 30%~50%，`@>` 查询快 1.5~3 倍。代价是失去 `?` 系列能力。如果业务只用 `@>`，无脑选 `jsonb_path_ops`。

### 3.2 fastupdate 与 pending list

GIN 默认 `fastupdate=on`：新词条先写进一个待处理链表（pending list），达到 `gin_pending_list_limit`（默认 4MB）或 vacuum 时才批量合并进主索引。

好处是写入快；坏处是：

- 查询要同时扫主索引和 pending list，**pending list 越长，查询越慢**；
- 合并瞬间产生延迟尖刺，表现为「每隔几分钟一次 P99 抖动」；
- 大批量导入后如果不 `VACUUM`，索引可能长期处于半退化状态。

治理手段：

```sql
-- 查看 pending list
SELECT * FROM gin_pending_list_size('idx_data_gin');

-- 手动清理（会持锁，低峰执行）
SELECT gin_clean_pending_list('idx_data_gin');

-- 写多读少且能接受写放大时，关闭 fastupdate
ALTER INDEX idx_data_gin SET (fastupdate = off);
```

### 3.3 统计信息：JSONB 没有列统计

PG 不会为 JSONB 内部的键收集直方图。`data->>'status'` 的选择率估算经常离谱，导致 planner 选错 Join 方式。

解法：

```sql
-- 表达式索引自带统计（ANALYZE 后生效）
CREATE INDEX idx_orders_status ON orders ((data->>'status'));
ANALYZE orders;

-- 多列相关性用扩展统计
CREATE STATISTICS st_orders_status_city
  ON ((data->>'status')), ((data->>'city')) FROM orders;
ANALYZE orders;
```

如果某个键的过滤选择性极高、又被频繁查询，它其实已经不该待在 JSONB 里了。

### 3.4 GIN 不是银弹

GIN 索引的写放大很明显：插入一行 JSONB，可能产生几十个索引词条。对于写多读少的表，GIN 会让写入吞吐下降 30%~60%。

替代方案：

- **表达式 B-tree**：只查固定几个键时，体积小、写入便宜；
- **部分索引**：只索引热点子集；
- **拆列**：真正高频过滤的字段抽成独立列；
- **BRIN**：按时间范围过滤的日志型 JSONB，配合时间列。

---

## 四、Java 落地：五种写法与它们的坑

### 4.1 JDBC 原生

```java
// 写入：推荐显式 cast，避免类型推断问题
String sql = "INSERT INTO orders(id, data) VALUES (?, ?::jsonb)";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setLong(1, id);
    ps.setString(2, objectMapper.writeValueAsString(payload));
    ps.executeUpdate();
}

// 读取：getString 最稳，PGobject 可保留类型信息
try (ResultSet rs = ps.executeQuery("SELECT data FROM orders WHERE id = ?")) {
    if (rs.next()) {
        String json = rs.getString("data");
        OrderExt ext = objectMapper.readValue(json, OrderExt.class);
    }
}
```

不要用 `setObject(2, json, Types.OTHER)` 之后又忘了 cast——不同驱动版本行为不一致，`?::jsonb` 是最省心的写法。

### 4.2 MyBatis TypeHandler

```java
@MappedTypes(OrderExt.class)
@MappedJdbcTypes(JdbcType.OTHER)
public class JsonbTypeHandler extends BaseTypeHandler<OrderExt> {
    private static final ObjectMapper M = new ObjectMapper();

    @Override
    public void setNonNullParameter(PreparedStatement ps, int i,
                                    OrderExt p, JdbcType t) throws SQLException {
        PGobject obj = new PGobject();
        obj.setType("jsonb");
        try {
            obj.setValue(M.writeValueAsString(p));
        } catch (JsonProcessingException e) {
            throw new SQLException("serialize jsonb failed", e);
        }
        ps.setObject(i, obj);
    }

    @Override
    public OrderExt getNullableResult(ResultSet rs, String col) throws SQLException {
        String v = rs.getString(col);
        return v == null ? null : read(v);
    }
    // getNullableResult(ResultSet,int) / (CallableStatement,int) 同理
}
```

坑：`@MappedJdbcTypes(JdbcType.OTHER)` 在批量插入时可能拿不到类型，导致 `setObject` 走字符串路径。稳妥做法是 SQL 里仍然写 `?::jsonb`。

### 4.3 Hibernate 6

```java
@Entity
public class Order {
    @Id private Long id;

    @JdbcTypeCode(SqlTypes.JSON)
    @Column(columnDefinition = "jsonb")
    private OrderExt ext;
}
```

Hibernate 6 原生支持 JSON 映射，但注意：

- 默认用 Jackson，字段命名策略要与 DB 里已有数据一致；
- 脏检查基于整个对象引用/序列化，**改一个字段也会整列更新**；
- 懒加载不适用，JSONB 列总是全量读写。

### 4.4 批量写入

```java
String sql = "INSERT INTO events(id, data) VALUES (?, ?::jsonb)";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    for (int i = 0; i < batch.size(); i++) {
        ps.setLong(1, batch.get(i).id());
        ps.setString(2, batch.get(i).json());
        ps.addBatch();
        if ((i + 1) % 500 == 0) ps.executeBatch();
    }
    ps.executeBatch();
}
```

注意 `reWriteBatchedInserts=true` 对含 `::jsonb` cast 的语句仍然有效，但驱动会把它改写成多值 VALUES，需要实测。

### 4.5 更新策略

```sql
-- 只改一个键：仍然整行重写，但至少不用应用层读改写
UPDATE orders
SET data = jsonb_set(data, '{status}', '"SHIPPED"', false)
WHERE id = ?;
```

`jsonb_set` 只是省了网络往返，**存储层成本不变**。高频更新的键，抽列才是正解。

---

## 五、治理：什么时候必须拆列

### 5.1 决策清单

| 信号 | 建议 |
|---|---|
| 某键出现在 WHERE / ORDER BY / GROUP BY 的频率 > 20% | 拆成独立列 |
| 需要范围查询（时间、金额） | 拆列 + B-tree/BRIN |
| 需要外键、唯一约束 | 拆列 |
| 单行 JSONB 常驻 > 8KB | 拆分或冷热分离 |
| 每秒更新同一行多次 | 拆列或改事件表 |
| 字段高度稀疏、按租户自定义 | 保留 JSONB |
| 只做整体读取展示 | 保留 JSONB（甚至用 json） |

### 5.2 冷热分离

把「查询要用的键」抽成列，把「原样展示的整包」留在 JSONB：

```sql
ALTER TABLE orders ADD COLUMN status text;
UPDATE orders SET status = data->>'status';
CREATE INDEX idx_orders_status_btree ON orders(status);

-- 双写过渡期
CREATE OR REPLACE FUNCTION sync_order_status() RETURNS trigger AS $$
BEGIN
  NEW.status := NEW.data->>'status';
  RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER trg_sync_status BEFORE INSERT OR UPDATE ON orders
FOR EACH ROW EXECUTE FUNCTION sync_order_status();
```

稳定后由应用只写列，JSONB 降级为「快照/审计」用途。

### 5.3 监控指标

```sql
-- JSONB 列占用（含 TOAST）
SELECT
  pg_size_pretty(pg_total_relation_size('orders')) AS total,
  pg_size_pretty(pg_relation_size('orders')) AS heap,
  pg_size_pretty(pg_indexes_size('orders')) AS indexes;

-- TOAST 表大小
SELECT pg_size_pretty(pg_total_relation_size(reltoastrelid))
FROM pg_class WHERE relname = 'orders';

-- 大 JSONB 占比
SELECT count(*) FILTER (WHERE pg_column_size(data) > 8192) AS big_rows,
       count(*) AS total
FROM orders;
```

Java 侧把这些查询做成定时任务，写进 Micrometer，比出事后再查 `pg_stat_activity` 强得多。

---

## 六、面试追问

**Q1：JSONB 的 GIN 索引为什么能加速 `@>`，却不能加速 `->>`？**

因为 GIN 索引的是「文档里出现过哪些键值词条」，它回答的是集合包含关系；`->>` 是一个表达式求值，索引里没有「表达式结果」这个概念，除非你建表达式索引。

**Q2：`jsonb_ops` 和 `jsonb_path_ops` 怎么选？**

只用 `@>` 就选 `jsonb_path_ops`，体积小、查询快；需要 `?`/`?|`/`?&` 判断键是否存在，只能 `jsonb_ops`。也可以两个都建，但写入成本翻倍，通常不值得。

**Q3：为什么更新 JSONB 的一个键会导致从库延迟？**

整行重写 + TOAST 重写，产生大量 WAL；如果从库是单线程回放或大事务，就会堆积。高频小更新应该拆列，或者改成 append-only 的事件表。

**Q4：JSONB 能不能替代 MongoDB？**

不能。PG 的 JSONB 没有文档级锁、没有内嵌文档的部分更新、没有原生分片（要靠 Citus），GIN 写放大也明显。它适合「关系模型为主 + 少量稀疏扩展字段」，不适合文档为主的数据模型。

**Q5：`jsonb` 和 `json` 在复制/备份上有什么区别？**

存储格式不同，但 WAL 逻辑复制都以文本形式传输（`wal_level=logical` 时按列值输出），所以逻辑复制不会因为 JSONB 二进制格式而不兼容；物理复制则完全一致。真正要注意的是 JSONB 规范化会改变数据（键序、重复键、数字格式），跨系统比对时要先规范化。

---

## 七、踩坑清单

| 坑 | 现象 | 处理 |
|---|---|---|
| 用 JSONB 存状态机 | 更新频繁、表膨胀、autovacuum 追不上 | 拆列 |
| 只建 GIN，查询用 `->>` | 全表扫 | 建表达式索引 |
| `@>` 参数没 cast | `operator does not exist` | `?::jsonb` |
| fastupdate pending list 过长 | 查询 P99 周期性尖刺 | 调小 limit / 关闭 fastupdate / 定期 clean |
| 大 JSONB 存二进制 base64 | 体积膨胀 33%，TOAST 爆炸 | 对象存储 + 存 URL |
| 用 JSONB 做唯一约束 | 无法建唯一索引（除非表达式） | 抽列 + unique |
| 忘了 `ANALYZE` | 选择率估算错误、走错计划 | 建索引后 ANALYZE，必要时扩展统计 |
| 逻辑复制比对新旧值 | 键序/数字格式不同导致误判 | 统一规范化后再比 |

---

## 结语

JSONB 的正确姿势可以浓缩成三句话：

1. **它是「稀疏扩展字段」的容器，不是「万能文档数据库」**；
2. **能走索引的只有 `@>`/`?` 和表达式索引，`->>` 必须配表达式索引**；
3. **高频过滤/更新/范围查询的键，一律拆列**，JSONB 只留展示和审计。

把这三条记住，你的 PG 表就不会长成 800GB 的 JSONB 垃圾场。
