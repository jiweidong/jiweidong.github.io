---
title: 【MySQL 优化】降序索引与索引扫描方向深度解析：DESC、Backward Index Scan 与 filesort 的边界
date: 2027-01-02 08:00:00
tags:
  - MySQL
  - 索引
  - 优化器
  - SQL优化
  - 面试
categories:
  - MySQL 深挖
author: 东哥
---

# 【MySQL 优化】降序索引与索引扫描方向深度解析

## 前言

一个很典型的线上场景：报表页按「创建时间升序 + 金额降序」排序，SQL 不复杂，索引也建了，但每次都是 `Using filesort`，几十万行的 `Sort_rows` 直接把这个接口拖到三秒。

```sql
SELECT id, order_no, amount, created_at
FROM t_order
WHERE tenant_id = 1001
ORDER BY created_at ASC, amount DESC
LIMIT 20;
```

索引是：

```sql
KEY idx_tenant_created_amount (tenant_id, created_at, amount)
```

看起来「字段顺序一模一样」，为什么还是 filesort？

因为**索引能提供的是「顺序」，不是「字段顺序」**。`(tenant_id, created_at, amount)` 这个索引，正着读是 `created_at ASC, amount ASC`，反着读是 `created_at DESC, amount DESC`。你可以把整条索引反过来，但你不能只把其中一列反过来——而查询要的是 `created_at ASC, amount DESC`，这是一个**混合方向**，两边都不沾。

于是优化器只能乖乖 filesort。要治它，就得用 MySQL 8.0.1 引入的**降序索引**：

```sql
ALTER TABLE t_order
  ADD INDEX idx_tenant_created_asc_amount_desc (tenant_id, created_at ASC, amount DESC);
```

这篇把「索引方向」这件事拆到底：InnoDB 里索引方向到底存了什么、`Backward index scan` 是什么、8.0 之前为什么做不到、降序索引到底什么时候有用（答案比想象中窄）、以及升级和运维上的坑。

## 一、B+ 树的叶子链表是双向的，那为什么还需要降序索引

先把一个常见的误解拆掉。

InnoDB 的 B+ 树，叶子节点之间是**双向链表**（每个页有 `prev_page_no` / `next_page_no`），页内的记录是通过页目录（page directory）做二分查找的。既然能顺着往下找，也能逆着往上找，那「反向扫描」天然就该支持——事实也是如此，MySQL 很早就能反向读索引。

关键在于：**反向扫描只能把整条索引的字典序整体倒过来**。

用 `(a ASC, b ASC)` 举例：

| 扫描方向 | 得到的顺序 |
|---|---|
| 正向 | `a ASC, b ASC` |
| 反向 | `a DESC, b DESC` |

而索引 `(a ASC, b DESC)`：

| 扫描方向 | 得到的顺序 |
|---|---|
| 正向 | `a ASC, b DESC` |
| 反向 | `a DESC, b ASC` |

所以一个「混合方向」的查询，只有在索引里**逐列拼出对应的方向**才能被索引顺序满足。这就是降序索引的全部意义：它把「某一列按逆序存放」写进了索引的物理布局，而不是靠扫描方向来倒。

> 注意一个推论：一个 `(a ASC, b DESC)` 的索引，能同时服务 `a ASC, b DESC`（正向）和 `a DESC, b ASC`（反向）。所以混合排序的两个「互为反向」的 pattern，一个索引就够了。而 `(a, b)` 全升序的索引只能服务同向的两种排序。

## 二、8.0 之前：DESC 是被吃掉的

MySQL 8.0.1 之前的完整历史是这样的：

```sql
-- MySQL 5.7
CREATE TABLE t (a INT, b INT, KEY idx (a ASC, b DESC));
SHOW CREATE TABLE t;
-- 输出里 KEY idx (a,b) —— DESC 没了
```

`DESC` 会被解析、被接受、然后被忽略。所以 5.7 时代想做混合排序优化，只能靠**伪造方向**：

```sql
-- 5.7 的土办法：用生成列把方向"折"成正序
ALTER TABLE t_order
  ADD COLUMN amount_neg BIGINT AS (-amount) STORED,
  ADD INDEX idx (tenant_id, created_at, amount_neg);
```

这个办法的问题一大堆：

- 只能用于数值列，字符串、日期、`JSON`、`DECIMAL` 的高精度场景很难折；
- 生成列要占空间，写入有额外计算；
- 查询必须写成 `ORDER BY created_at ASC, amount_neg ASC`，业务 SQL 被污染；
- 还要保证 `-amount` 对负值、`NULL`、溢出都正确（`BIGINT_MIN` 取负会溢出）。

所以 8.0 的降序索引是真需求，不是「语法糖」。

## 三、怎么确认索引真的是降序的

不要相信 `SHOW CREATE TABLE` 的直觉，要会看 `information_schema`：

```sql
SELECT INDEX_NAME, SEQ_IN_INDEX, COLUMN_NAME, COLLATION
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = 'shop' AND TABLE_NAME = 't_order';
```

`COLLATION` 这一列：

| 值 | 含义 |
|---|---|
| `A` | 升序（Ascending） |
| `D` | 降序（Descending） |
| `NULL` | 该列不参与排序（如 HASH 索引、函数索引的表达式） |

在 5.7 里这一列永远是 `A`。在 8.0 里，真正建了降序索引之后，你会看到 `D`。

⚠️ **升级场景必查这一项。** 从 5.7 升级到 8.0 的表，索引的历史定义里那个被忽略的 `DESC` 不会凭空变成真正的降序存储。上线后先跑上面的查询：如果 `COLLATION` 还是 `A`，说明索引没重建，需要 `ALTER TABLE ... DROP INDEX ... , ADD INDEX (... DESC)` 重来一遍。别在压测里对着一个「定义上有 DESC、物理上还是 ASC」的索引调半天。

重建索引的代价要提前评估：`ADD INDEX` 走 in-place rebuild，大表要么在低峰做，要么走 `pt-online-schema-change` / `gh-ost` 这类无损变更工具（注意它们对 `DESC` 子句的透传能力，务必在影子表上验证最终 `COLLATION`）。

## 四、EXPLAIN 里到底看什么

8.0 在 `Extra` 里给了三个关键词，读懂这三个就不会猜了：

| Extra | 含义 | 补充 |
|---|---|---|
| `Using index` | 覆盖索引，不回表 | 与排序方向无关 |
| `Backward index scan` | 优化器在**反向读索引** | 反向读本身是有开销的，但通常远小于 filesort |
| `Using filesort` | 排序没有用到索引，走了外部排序 | 真正的性能杀手 |

把四个查询和两个索引对照着看（`EXTRA` 为 8.0 下的预期形态，实际还取决于统计信息和成本模型，务必在自己实例上用 `EXPLAIN` 验证）：

索引 A：`(tenant_id, created_at, amount)`
索引 B：`(tenant_id, created_at ASC, amount DESC)`

| 查询排序 | 索引 A | 索引 B |
|---|---|---|
| `created_at ASC, amount ASC` | 正向扫描 | filesort |
| `created_at DESC, amount DESC` | `Backward index scan` | filesort |
| `created_at ASC, amount DESC` | filesort | 正向扫描 |
| `created_at DESC, amount ASC` | filesort | `Backward index scan` |

注意第一行和第三行：**同一个索引 B，对「全升序」的排序反而退化成 filesort**。这是降序索引最容易被忽视的副作用——如果你把原有索引「升级」成混合方向，那些原来能走索引的同向排序就废了。

所以生产上更稳的做法是：**保留原索引，新增一个混合方向索引**，让优化器按查询形态自己选；两个索引并存磁盘成本翻一倍，但换来的是任意排序方向都能走索引。如果写多读少、或者表极大，这个取舍要算清楚——`SHOW TABLE STATUS` 的 `Data_length`/`Index_length` 和写入放大都要一并评估。

还有一点：**单列索引不需要建降序索引**。`ORDER BY created_at DESC` 用一个普通的 `(created_at)` 索引反向扫描就满足了，建 `(created_at DESC)` 不会带来任何收益（多占一份索引空间反而是负收益）。降序索引的价值只在**复合索引的混合方向**。

## 五、优化器为什么有时「不选」你的降序索引

建了索引但 `EXPLAIN` 还是 `Using filesort`，通常是这几个原因：

1. **前导列没打上。** 排序必须从索引的最左列开始，且中间不能跳过列。`WHERE tenant_id = ?` 是等值条件，能固定前导列；如果 `tenant_id` 是 `IN (1,2,3)` 或者范围条件，索引就提供不了全局有序，优化器只能排序。
2. **统计信息过期。** 8.0 的 `information_schema_stats_expiry` 默认 86400 秒（`information_schema` 里的表统计可能是缓存的），`ANALYZE TABLE` 之后成本评估会变。注意区分 `information_schema` 缓存与实际优化器用的统计。
3. **成本模型觉得排序更便宜。** 如果排序集很小（比如 `WHERE` 命中的行只有几十行），filesort 的开销低于多扫索引页，优化器选 filesort 是理性行为。这时别急着 `FORCE INDEX`，先看 `SELECT COUNT(*)` 的行数分布。
4. **混合方向里有表达式/函数。** `ORDER BY DATE(created_at) DESC, amount DESC` 这类写法，索引列上套了函数，方向匹配无从谈起。
5. **隐式类型转换。** `amount` 是 `VARCHAR` 却写 `ORDER BY amount DESC`（字符串按字典序），或者 `created_at` 上发生 `created_at + 0`，都会让索引用不上。

排查工具：`EXPLAIN FORMAT=JSON` 看 `cost_info` 与 `possible_keys`/`key` 的取舍，或者 `optimizer_trace` 看 `considered_execution_plans`。真要验证「索引到底能不能提供这个顺序」，用 `FORCE INDEX` 对比一次即可：

```sql
EXPLAIN SELECT ... FROM t_order FORCE INDEX (idx_tenant_created_asc_amount_desc)
WHERE tenant_id = 1001 ORDER BY created_at ASC, amount DESC LIMIT 20;
```

如果 `FORCE INDEX` 下依然是 `Using filesort`，说明是方向匹配问题（而不是成本问题），检查索引定义和 `COLLATION`；如果变成 `Using index` / 无 filesort，那就是成本模型的选择问题，回去看统计信息和 `WHERE` 选择率。

## 六、filesort 这边也不能放松

降序索引解决的是「能不能不排」，但排序依然会发生的时候，要读懂排序本身：

```sql
SHOW GLOBAL STATUS LIKE 'Sort_%';
```

| 状态 | 含义 | 关注点 |
|---|---|---|
| `Sort_rows` | 参与排序的行数 | 应与返回行数对比，差一个量级说明被放大 |
| `Sort_scan` | 走顺序扫描的排序次数 | 大量出现说明索引用错了 |
| `Sort_range` | 走范围扫描的排序次数 | — |
| `Sort_merge_passes` | 归并轮数 | > 0 说明内存 buffer 不够，落盘了 |

`Sort_merge_passes` 大于 0，通常意味着 `sort_buffer_size` 不够或者排序集太大。8.0.20 之后 filesort 的实现升级过（packed addon fields，`max_length_for_sort_data` 的作用被弱化/移除），所以**别在网上抄「调 max_length_for_sort_data 强制走 two-pass」这种老偏方**，版本行为已经不一样了。

另外，MySQL 8.0 起 `GROUP BY` 不再隐式排序了（5.7 会隐式 `ORDER BY` 分组列）。这意味着 5.7 升级到 8.0 之后，原来「碰巧有序」的 `GROUP BY` 结果变得无序，必须显式写 `ORDER BY`。这条经常和降序索引一起出现在迁移复盘的列表里。

## 七、Java / MyBatis 侧的落地

排序方向写死在 Mapper XML 里，是这类问题最常见的来源。几个实践建议：

```xml
<!-- 方案一：把方向作为参数，但必须在 Java 侧白名单校验，禁止字符串拼接 -->
<select id="pageOrders" resultType="OrderVO">
  SELECT id, order_no, amount, created_at
  FROM t_order
  WHERE tenant_id = #{tenantId}
    AND created_at &gt;= #{from}
  ORDER BY created_at
    <choose>
      <when test="createdDesc">DESC</when>
      <otherwise>ASC</otherwise>
    </choose>
    , amount DESC
  LIMIT #{offset}, #{size}
</select>
```

要点：

- **`ORDER BY` 的列名和方向都不能来自未校验的请求参数**，否则就是注入面（排序注入比 WHERE 注入更隐蔽，很多团队只防了 SQL 注入测试点）。用枚举/白名单把 `sortField` 映射成固定的列与方向。
- **组合排序的方向矩阵要显式建模**。如果接口同时支持「时间正/倒序」×「金额正/倒序」，那是 4 种组合、2 个索引（`(created_at ASC, amount ASC)` 和 `(created_at ASC, amount DESC)`）就能覆盖，别建 4 个。上表那张矩阵可以直接写成单元测试断言。
- **分页插件的 count 查询**：PageHelper / MyBatis-Plus 的 `count` 语句是否会带上 `ORDER BY` 会影响优化器计划，通常建议 count 时去掉排序（`pagehelper.count` 的 `orderByOnly` 之类配置要确认）。
- **JPA 的 `Sort`**：`Sort.by(Order.asc("createdAt"), Order.desc("amount"))` 生成的就是混合 `order by`，与索引方向一一对应，这层没有问题；但 `@Query` 里手写的 JPQL 排序、以及 `Specification` 里动态拼的 `CriteriaQuery.orderBy` 也要一起审。
- **回归测试**：建好索引后，把关键 SQL 的 `EXPLAIN` 输出做断言（比如断言 `Extra` 不含 `Using filesort`），跑在 CI 里。Schema 变更、统计信息变化、索引被误删，这三件事都能被这条断言挡住。

## 八、面试高频追问

**Q1：MySQL 5.7 有没有「反向扫描索引」？**
有，反向读索引是很早就有的能力。8.0 的差别是：一是把「反向扫描」显式标在 `Extra` 里（`Backward index scan`），可观测了；二是在物理存储上支持了真正的降序索引（`DESC` 不再被忽略）。**不要把「Backward index scan」当成 8.0 才具备的能力。**

**Q2：为什么单列索引加 DESC 没用？**
因为单列只需要「整体倒过来」，反向扫描就能做到；DESC 只对复合并合排序的**混合方向**有意义。多建一个 `(col DESC)` 索引是纯浪费。

**Q3：`(a, b DESC)` 和 `(a DESC, b ASC)` 是同一个东西吗？**
不是物理上同一个，但在「能服务哪些排序」这件事上等价（`(a, b DESC)` 反向扫描得到 `a DESC, b ASC`）。所以建一个就够。

**Q4：建了降序索引，为什么原来走的同向排序反而 filesort 了？**
因为索引的物理顺序变了。`(a `ASC`, b `ASC`)` 能覆盖 `a ASC, b ASC`，换成 `(a ASC, b DESC)` 之后这个顺序就没了（反向是 `a DESC, b ASC`）。所以要么保留旧索引，要么接受这个代价。

**Q5：`EXPLAIN` 里 `Backward index scan` 会不会比正向慢很多？**
会有差值（页内记录反向遍历、预读方向相反），但量级上远小于 filesort。真正要警惕的是「反向扫描 + 大范围 + 排序」叠加后可能触发的 buffer 抖动，这属于微优化范畴，先解决「有没有 filesort」这个主要矛盾。

**Q6：为什么 `WHERE tenant_id IN (1,2)` 之后排序就走不了索引？**
`IN` 是多段等值，优化器会把每一段单独取出再合并（range 优化），合并后的结果不再保证全局有序，排序只能外部完成。这也是为什么多租户表上「按时间倒序的分页」经常要靠 `(tenant_id, created_at)` 之外的策略（比如分区、或者按租户分片）。

## 小结

关于索引方向，记住四句话就够了：

1. **索引提供的是顺序，不是字段集合**；混合方向必须靠逐列方向拼出来。
2. **8.0 的降序索引 = 物理上逆序存放**，用 `information_schema.STATISTICS.COLLATION` 判断真假，用 `Backward index scan` 确认优化器在反向读。
3. **单列不需要 DESC，复合索引才有意义**；一个混合方向索引能覆盖互为反向的两种排序，但会失去原先同向排序的能力。
4. **先看有没有 filesort，再看成本模型**；`FORCE INDEX` 是区分「能力问题」和「成本问题」最快的分诊手段。

索引方向看着是个语法细节，实际上它把「存储布局 → 扫描方向 → 优化器成本 → 业务 SQL 写法」这条链完整串起来了。面试官问它，问的不是你记不记得 `DESC`，而是你知不知道优化器脑子里那张顺序表。
