---
title: 【MySQL 深挖】JSON 列与多值索引深度实战：二进制 JSON 存储、JSON_TABLE 与「在数组里建索引」的实现真相
date: 2026-12-24 08:00:00
tags:
  - MySQL
  - JSON
  - 多值索引
  - 索引
  - 生成列
  - 面试
categories:
  - MySQL
  - 数据库
author: 东哥
---

# 【MySQL 深挖】JSON 列与多值索引深度实战

## 场景：一个「标签数组」把查询拖垮了

产品要按标签筛内容，表结构长这样：

```sql
CREATE TABLE article (
  id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  title       VARCHAR(200) NOT NULL,
  attrs       JSON NOT NULL,          -- {"author":"东哥","tags":["mysql","json","index"],"lang":"zh"}
  created_at  DATETIME NOT NULL,
  PRIMARY KEY (id)
) ENGINE=InnoDB;
```

上线初期数据少，`WHERE JSON_CONTAINS(attrs->'$.tags', '"mysql"')` 扫全表没人有意见。半年后 300 万行，这个查询 4.8 秒，DBA 丢过来一句：**「JSON 里怎么建索引？」**

这道题有三个层次的答案，答到第三层才算过关：

1. 抽成生成列，单值字段建普通索引；
2. 数组用**多值索引**（MySQL 8.0.17+）；
3. 说清它的底层表示、能命中哪些谓词、以及**为什么多值索引不能覆盖查询**。

---

## 一、JSON 列在磁盘上到底是什么

### 1.1 二进制 JSON，不是文本

MySQL 的 `JSON` 列存的不是 `{"a":1}` 这串字符，而是一种**二进制表示**：

- 对象是排序后的 key-value 对（key 按长度再按字节序排序，方便二分查找）；
- 数组是连续的元素区，元素带类型标记；
- 数字、字符串、`true/false/null` 都有独立类型标签，`"1"` 和 `1` 是两种东西；
- 每个值头部带 offset/size 信息，可以按路径定位而不用全文扫描。

所以 `JSON` 列比 `TEXT` 存同样的文本通常略大，但**解析是 O(路径深度)** 而不是 O(文本长度)。代价是：

- 不能直接建索引（没有「JSON 类型 B+ 树索引」这回事）；
- 不能有普通的列默认值（8.0.13 之后只允许**表达式默认值**，如 `DEFAULT (JSON_OBJECT())`）；
- 每次 `JSON_SET` 都是「读—改—写」整行，除非触发部分更新。

### 1.2 部分更新：能省 binlog，但别抱太大期望

8.0 支持 **JSON 部分更新**（partial update）：当 `UPDATE` 里只对 JSON 列做 `JSON_SET`/`JSON_REPLACE`/`JSON_REMOVE` 且条件满足时，InnoDB 只重写变动的部分，binlog 里也只记录变更片段。

前置条件是 `binlog_row_value_options=PARTIAL_JSON`（默认 `''`），且 `binlog_row_image=FULL`、行事件可用等。**不满足时会静默退化成整列记录**，所以：

- 你不能因为「反正有部分更新」就把大 JSON 塞进热点行；
- 从库/CDC 消费方要能解析 `PARTIAL_UPDATE_ROWS_EVENT`，老版本 Canal 或自研解析器可能直接乱码——这一点在 CDC 文章里有对应坑位。

### 1.3 什么时候别用 JSON

先给结论表，面试里很加分：

| 场景 | 推荐 | 理由 |
|---|---|---|
| 属性固定、需要范围查询 | 普通列 + 索引 | 最省心，优化器统计也准 |
| 属性稀疏、按租户差异大 | JSON | 避免宽表几百列 |
| 数组需要「包含」查询 | JSON + 多值索引 | 不用拆表 |
| 数组需要 join、聚合、排序 | 关联表（子表） | 索引与统计完整，`COUNT/SUM` 直接走 |
| 全文检索、相关性打分 | 外部搜索（ES/Lucene） | MySQL 不做 BM25 |
| 只是整块读写、从不按内部字段查 | JSON | 当半结构化 blob 用最合适 |

**「JSON 列当表用」是灾难的开始**：一旦要按数组元素分组统计，你迟早要写 `JSON_TABLE`，而 `JSON_TABLE` 的性能远不如正统子表。

---

## 二、从 `->` 到 `JSON_TABLE`：路径语义先搞对

### 2.1 `->` 与 `->>` 的区别

```sql
SELECT attrs->'$.tags'      FROM article;   -- 返回 JSON 类型，字符串带引号
SELECT attrs->>'$.tags[0]'  FROM article;   -- 返回 utf8mb4 文本，不带引号
```

`->` 等价于 `JSON_EXTRACT(col, path)`，`->>` 等价于 `JSON_UNQUOTE(JSON_EXTRACT(...))`。**在 `WHERE` 里用 `->>` 做等值比较，用 `->` 配合 `JSON_CONTAINS` 做结构判断。**

### 2.2 三种「包含」写法，能力完全不同

```sql
-- ① JSON_CONTAINS：判断数组里是否含某元素
SELECT id FROM article WHERE JSON_CONTAINS(attrs->'$.tags', '"mysql"');

-- ② MEMBER OF：8.0.17+，语法糖，写法更像自然语言
SELECT id FROM article WHERE '"mysql"' MEMBER OF (attrs->'$.tags');

-- ③ JSON_OVERLAPS：8.0.17+，判断两个 JSON 是否有交集
SELECT id FROM article
WHERE JSON_OVERLAPS(attrs->'$.tags', '["mysql","redis"]');
```

**这三个谓词是多值索引唯一能命中的入口。** 写成 `attrs->>'$.tags[0]' = 'mysql'`、或 `JSON_EXTRACT(...) LIKE '%mysql%'`，索引一定用不上，因为它们表达的是「某个固定位置」或「文本包含」，不是「数组元素包含」。

### 2.3 一个容易踩的语义坑

```sql
SELECT JSON_CONTAINS('null', 'null');        -- 1
SELECT JSON_CONTAINS('{"a":null}', 'null');  -- 0：路径不存在 ≠ 值为 null
SELECT JSON_EXTRACT('{"a":null}', '$.a');    -- null（JSON null）
SELECT JSON_EXTRACT('{"b":1}', '$.a');       -- NULL（SQL NULL）
```

SQL `NULL`（路径不存在）和 JSON `null`（值就是 null）是两回事，在应用层 `Objects.equals` 里经常被混。做过滤时用 `JSON_CONTAINS_PATH(col, 'one', '$.a')` 先判存在性，再判值。

### 2.4 `JSON_TABLE`：把数组展开成行

8.0.4 引入，典型用法：

```sql
SELECT a.id, jt.tag
FROM article a,
     JSON_TABLE(a.attrs->'$.tags', '$[*]' COLUMNS (
        tag VARCHAR(64) PATH '$'
     )) AS jt
WHERE jt.tag = 'mysql';
```

它在优化器里是**横向派生的表函数**，能出现在 `FROM` 里，也可以配合 `LATERAL`。但它没有索引：通常是「先按别的条件缩行，再展开」。从 8.0.17 起优化器支持「把对 JSON_TABLE 的谓词下推/延迟物化」，但对 300 万行做全展开依然贵。

结论：**`JSON_TABLE` 适合报表与少量行展开，不适合高频按元素过滤。** 高频过滤请走多值索引。

---

## 三、多值索引：语法、语义与底层

### 3.1 怎么建

```sql
ALTER TABLE article
  ADD INDEX idx_tags ((CAST(attrs->'$.tags' AS CHAR(32) ARRAY)));
```

语法要点（很容易写错）：

- 必须写成 `CAST(json_path AS type ARRAY)`，**外面再套一层括号**；
- 路径只允许 `$.a.b` 这类指向数组的路径，不能用 `$**`、通配符；
- 支持的类型：`UNSIGNED`、`SIGNED`、`DATE`、`DATETIME`、`CHAR(n)`（**`TIME`/`DECIMAL` 之类不可用**）；
- `CHAR(n)` 的长度要够，元素超长会被**截断比较**（带尾随空格语义），这会导致「明明存在却查不到」；
- 多值索引 **不能是主键、不能是唯一索引、不能做外键**；
- 一张表可以建多个多值索引，但每个 `CAST` 只能覆盖一个路径。

### 3.2 底层：一个「隐藏的展开」

它并不是什么新型索引结构，B+ 树还是那棵 B+ 树，只是**存储引擎把数组的每个元素展开成一条索引记录**：

```
主键 id=10, tags=["mysql","json","index"]
  -> 索引项: ("index", 10), ("json", 10), ("mysql", 10)   # 按类型统一编码排序
```

由此推出四个必考结论：

1. **一个数组有 n 个元素，就产生 n 条索引项**，索引体积按平均数组长度膨胀，不是按行数；
2. **同一数组内的重复元素只保留一条**，所以 `COUNT(DISTINCT variants)` 类的统计会失真；
3. **`null` 元素被忽略**，`["a", null]` 只索引 `a`；
4. **索引项里只有「元素值 + 主键」，没有整行**，所以多值索引**只能用来定位，不能覆盖查询**——这不是优化器偷懒，是存储格式决定的，改不了。

### 3.3 能命中哪些谓词，命中长什么样

只有三种：`JSON_CONTAINS`、`MEMBER OF`、`JSON_OVERLAPS`。执行计划里会出现索引名，但**注意 `EXPLAIN` 的 `Extra` 文案在小版本之间有差异**，不要只盯文案，要看三件事：

```sql
ANALYZE TABLE article;   -- 多值索引的统计需要先收集，否则可能不选
EXPLAIN FORMAT=JSON
SELECT id FROM article WHERE JSON_CONTAINS(attrs->'$.tags', '"mysql"');
```

看 `used_key_parts` 是否指向多值索引、`rows` 是否下降、以及 `key` 是否被选中。如果 `ANALYZE` 之后仍不走，多半是：

- 谓词不是那三个；
- `JSON_CONTAINS` 的第二个参数不是**标量**而是数组（`["a","b"]` 语义是「全部包含」，优化器处理方式不同，易退化成扫描）；
- 类型不匹配（`CAST(... AS UNSIGNED ARRAY)` 而查询传字符串）；
- 表统计过期或虚拟列统计没开。

### 3.4 生成列 + 索引：另一个常用解法

单值场景（比如 `$.author`）不需要多值索引，生成列更省：

```sql
ALTER TABLE article
  ADD COLUMN author VARCHAR(64)
      GENERATED ALWAYS AS (attrs->>'$.author') STORED,
  ADD INDEX idx_author (author);
```

对比：

| 维度 | 生成列（单值） | 多值索引 |
|---|---|---|
| 支持路径 | 任意标量路径 | 只能指向数组 |
| 查询谓词 | 任意比较/范围 | 仅 3 种 JSON 谓词 |
| 覆盖查询 | 支持（`STORED` 且在同表） | **不支持** |
| 统计信息 | 完整（但 8.0 需要显式 ANALYZE） | 有，但需 ANALYZE |
| 存储放大 | 1 份 | n 份（按数组长度） |
| 语法错误率 | 低 | 高（括号/类型） |

---

## 四、Java 侧落地：别在 ORM 里把它搞丢

### 4.1 映射：TypeHandler 怎么写

MyBatis 里最常见的是 `List<String>` ↔ JSON 列：

```java
@MappedTypes(List.class)
public class StringListJsonTypeHandler extends BaseTypeHandler<List<String>> {
    private static final ObjectMapper M = new ObjectMapper();

    @Override
    public void setNonNullParameter(PreparedStatement ps, int i,
                                    List<String> parameter, JdbcType jdbcType) throws SQLException {
        try {
            ps.setString(i, M.writeValueAsString(parameter));   // 直接给 JSON 字符串
        } catch (JsonProcessingException e) {
            throw new SQLException("serialize tags failed", e);
        }
    }

    @Override
    public List<String> getNullableResult(ResultSet rs, String columnName) throws SQLException {
        return parse(rs.getString(columnName));
    }

    private List<String> parse(String json) throws SQLException {
        if (json == null) return null;
        try {
            return M.readValue(json, new TypeReference<List<String>>() {});
        } catch (Exception e) {
            throw new SQLException("parse tags failed", e);
        }
    }
    // 其余重载省略
}
```

两个细节：

- **不要用 `ps.setObject(i, list)` 让驱动猜**。MySQL 驱动对 `List` 没有默认类型映射，会退化成 `toString`，写进去的是 `[mysql, json]` 这种非法 JSON。
- 8.0.17+ 支持直接 `setBytes` 存二进制 JSON，但 ORM 层用字符串最省事，服务端会校验合法性；非法 JSON 直接报 `3140 Invalid JSON text`，这是好事——**让数据库当最后一道防线**。

### 4.2 查询：把谓词写对，别写「智能封装」

```java
// ✅ 能走多值索引
@Select("SELECT id, title FROM article " +
        "WHERE JSON_CONTAINS(attrs->'$.tags', JSON_QUOTE(#{tag}))")
List<ArticleRow> findByTag(@Param("tag") String tag);
```

注意必须 `JSON_QUOTE`：`JSON_CONTAINS` 的第二参数是 **JSON 文档**，传 `mysql` 会解析失败，必须传 `"mysql"`（含引号）。这是一个 90% 的人第一次都会踩的坑。或者用 `MEMBER OF`：

```sql
WHERE #{tag} MEMBER OF (attrs->'$.tags')
```

`MEMBER OF` 的好处是参数直接当标量用，不需要 `JSON_QUOTE`。

- 不要 `LIKE CONCAT('%', #{tag}, '%')` 包一层——索引必失效；
- 不要 `${}` 拼 JSON 路径——注入风险（对应 Prompt 注入不是一回事，但 SQL 注入同样致命）；
- 多值索引不能覆盖查询，如果只查 `id`，索引能当覆盖索引吗？**不能**，因为索引项只存「元素 + 主键」，要拿 `id` 仍需回表（主键本来就在索引项里，所以只查主键理论上可只读索引；但只查 `id` 时优化器一般会走主键扫描或直接回表，不要指望）。上代码时用 `EXPLAIN` 确认，不要靠推理。

### 4.3 批量写入与 binlog

批量插入 500 行、每行 10 个 tag → 5000 条索引项 + 500 条聚簇记录。要关注：

- `rewriteBatchedStatements=true` 让驱动拼多值 INSERT，否则 500 次往返；
- 事务别太大：JSON 列 + 多值索引会让单行 binlog 体积放大数倍，`max_binlog_cache_size`/`binlog_row_image` 要复核；
- 有 CDC 时注意部分更新事件，解析端要跟上（见 `mysql-binlog-transaction-compression-deep-dive.md` 的对账思路）。

---

## 五、生产治理：四个会真出事的地方

### 5.1 数组长度失控

多值索引体积 ≈ 行数 × 平均数组长度 × 索引项大小。有人把「用户看过商品 ID」塞进 JSON 数组，几万条之后索引比表还大。治理手段：**数组字段加长度上限的业务约束**，生成侧就截断（`JSON_MERGE` 前先判断长度），监控 `information_schema.TABLES.DATA_LENGTH` 与索引大小的增长斜率。

### 5.2 类型与截断

`CAST(... AS CHAR(32) ARRAY)` 遇到 40 字符的 tag 会被截断，于是 `WHERE tag = 'xxxxxxxx...40'` 永远查不到，而 `JSON_CONTAINS` 走的是同一索引也就查不到。**建索引前先 `SELECT MAX(CHAR_LENGTH(jt.tag))` 把长度查出来**，留 20% 余量。

### 5.3 schema 演进

JSON 的优势是不用改表，代价是**没有 schema 就没有校验**。8.0.17 之后可以用 `CHECK` 约束把 schema 钉住：

```sql
ALTER TABLE article
  ADD CONSTRAINT chk_attrs
  CHECK (JSON_SCHEMA_VALID('{
     "type":"object",
     "required":["tags"],
     "properties":{"tags":{"type":"array","items":{"type":"string","maxLength":32}}}
  }', attrs));
```

**注意**：`CHECK` 约束在已有数据上做校验时可能长时间持锁（要扫描全表），大表要用 `ALGORITHM=INPLACE` 不可行，只能走在线 DDL 工具（gh-ost/pt-osc，见 `mysql-online-ddl-comparison.md`）。schema 版本化建议：在 JSON 里放 `"schemaVersion": 2`，应用层按版本双读，新老并存，别指望数据库帮你迁移。

### 5.4 统计与执行计划漂移

多值索引依赖统计信息选路，而 JSON 列的统计信息**默认不一定收集**（8.0 的 `information_schema_stats_expiry` 还有 24 小时缓存，见 `mysql-table-open-cache-dictionary-cache-deep-dive.md` 里那一段）。表现为：昨天还走索引，今天全表扫。

处理：

- 变更数据后用 `ANALYZE TABLE` 触发采集；
- 关键 SQL 在 CI 里做 `EXPLAIN` 断言（检查 `key` 与 `rows` 上限），不要靠人工 review；
- 必要时用 `/*+ INDEX(article idx_tags) */` 固定，但只在验证过确实更快时才用——强行 hint 最怕索引变大后选择变差。

---

## 六、和「拆表」正面对比

面试官最爱追一句：「为什么不干脆建一张 `article_tag(article_id, tag)`？」

| 维度 | 多值索引 | 关联子表 |
|---|---|---|
| 写放大 | 索引项 n 条 + JSON 整列 | n 行 + 二级索引 |
| 查询表达 | 3 种 JSON 谓词 | 任意 SQL，可 join、可聚合 |
| 覆盖查询 | 不支持 | 支持（联合索引） |
| 统计 | 需 ANALYZE，精度一般 | 完整 |
| 唯一性 | 不能建唯一索引 | 可建 `(article_id, tag)` 唯一 |
| 运维 | 改表结构成本低 | 需要维护两张表的一致性 |
| 适用 | 读多、数组短、只做包含过滤 | 需要复杂查询/统计 |

**结论要说得直白**：多值索引是「不想拆表时的妥协」，不是「更好的设计」。真正复杂的标签体系，最终都会演化成子表（或者 ES）。多值索引最适合的是「数组不超过几十个元素、只需要包含过滤」的场景。

---

## 七、面试追问

**Q1：`JSON_CONTAINS(attrs->'$.tags', '["mysql","redis"]')` 能用多值索引吗？**
语义是「数组同时包含两个元素」。优化器在做「全部包含」时需要对同一个数组做多条件判定，通常无法用单次索引定位完成，容易退化为扫描。**需要多标签 AND 时，要么改写成两次 `JSON_CONTAINS`（各自能走索引）再 `INTERSECT`/子查询，要么就承认这个查询不该用 JSON。** 实际执行请以 8.0 最新小版本 `EXPLAIN` 为准，别背结论。

**Q2：为什么多值索引不能唯一？**
因为唯一约束要求「整个键值唯一」，而多值索引的键是「(元素, 主键)」，天然一对多；即便你只想约束「同一数组内不重复」，它也不做这个语义（重复元素会被去重存储，反而无从判断）。要保证唯一性只能在应用层或子表。

**Q3：`JSON` 和 `VARCHAR` 存 JSON 字符串怎么选？**
`JSON` 会校验合法性、用二进制格式解析更快、支持部分更新和 `JSON_TABLE`；代价是写入时的校验开销和大文本的 off-page 溢出。只做整块存取、从不内部查询时，`VARCHAR`/`TEXT` 有时更快，因为省了校验和编码转换。**但一旦要查询或建多值索引，就必须是 `JSON`。**

**Q4：数组里元素顺序会影响索引吗？**
索引按值排序，与数组顺序无关；`JSON_OVERLAPS` 也不关心顺序。但 `attrs->'$.tags[0]'` 这种取位置的查询依赖顺序，且不可索引。**顺序在存储里是保留的，但你的查询最好别依赖它。**

**Q5：MySQL 9 的 VECTOR 和多值索引有关吗？**
无关。`VECTOR` 是新的列类型（见 `mysql-9-vector-type-deep-dive.md`），有自己的距离函数与索引讨论；多值索引解决的是 JSON 数组的包含查询。两者经常被混在一起问，答清边界即可。

---

## 八、速查表

| 需求 | 写法 | 是否走索引 |
|---|---|---|
| 数组中含某值 | `JSON_CONTAINS(col->'$.arr', JSON_QUOTE(?))` | ✅ 多值索引 |
| 同上 | `? MEMBER OF (col->'$.arr')` | ✅ |
| 两数组有交集 | `JSON_OVERLAPS(col->'$.arr', CAST(? AS JSON))` | ✅ |
| 同时包含 a、b | 两个 `JSON_CONTAINS` 分开写 | ⚠️ 单次写法易退化 |
| 取数组第 n 个 | `col->>'$.arr[n]' = ?` | ❌ |
| 文本包含 | `col->>'$.arr' LIKE '%x%'` | ❌ |
| 单值字段 | 生成列 + 普通索引 | ✅ |
| 展开成行 | `JSON_TABLE` | ❌（配合其他条件下推） |
| 数组长度 | `JSON_LENGTH(col, '$.arr')` | ❌（除非建生成列索引） |
| 校验 schema | `CHECK (JSON_SCHEMA_VALID(...))` | — |

一句话：**JSON 列解决的是「结构灵活」，多值索引解决的是「数组包含」；它俩都不能替你解决「关系建模」。一旦查询开始变复杂，就该动手拆表了。**
