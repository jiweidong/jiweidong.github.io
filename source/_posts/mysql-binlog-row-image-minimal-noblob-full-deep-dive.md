---
title: 【MySQL 底层】binlog_row_image 深度解析：MINIMAL、NOBLOB 与 FULL 如何悄悄改变复制与 CDC
date: 2026-12-10 08:00:00
tags:
  - MySQL
  - binlog
  - CDC
  - 复制
  - Java
categories:
  - MySQL 底层
author: 东哥
---

# 【MySQL 底层】binlog_row_image 深度解析

## 前言

大多数团队对 binlog 的认知停在「ROW 格式比 STATEMENT 安全」这一层，于是把 `binlog_format=ROW` 当成终点。但 ROW 格式内部还有一个更细的开关：**`binlog_row_image`**，它决定了一条 ROW event 里到底携带哪些列。

这个参数默认值是 `FULL`，所以很多人从没注意过它。可一旦有人为了「省 binlog 空间、省跨机房带宽」把它改成 `MINIMAL`，事故往往在几周后才浮现：Canal 同步到 Elasticsearch 的文档字段莫名变空、下游缓存被半行数据覆盖、Debezium 抛 `NullPointerException`、从库回放报 `1032 Can't find record`。

这篇文章把 `binlog_row_image` 拆到底：它写什么、为什么这么写、改了会破坏谁、以及 Java 侧怎么防。

---

## 一、先看清楚一条 UPDATE 在 binlog 里长什么样

ROW 格式下，一条 `UPDATE t SET b=2 WHERE id=1` 会写成三个 event（简化）：

```
Table_map: `test`.`t` mapped to number 108
Update_rows: table id 108 flags: STMT_END_F
  ### UPDATE test.t
  ### WHERE
  ###   @1=1        /* INT meta=0 nullable=0 is_null=0 */
  ###   @2=1        /* INT meta=0 nullable=0 is_null=0 */
  ### SET
  ###   @1=1
  ###   @2=2
```

注意 `WHERE` 段和 `SET` 段：

- **WHERE 段 = before image（前像）**：用来在从库/下游定位「要改哪一行」。
- **SET 段 = after image（后像）**：改完之后这一行应该长什么样。

`binlog_row_image` 控制的就是这两段里**包含哪些列**。注意它不是「带不带前像」的开关，而是「前像和后像各自带多少列」的开关——这是最容易误解的地方。

| 取值 | before image（WHERE 段） | after image（SET 段） | INSERT | DELETE |
|---|---|---|---|---|
| `FULL`（默认） | 所有列 | 所有列 | 所有列 | 所有列 |
| `MINIMAL` | 主键 + 被更新列的旧值 | 只有被更新的列 | 所有列 | 主键列 |
| `NOBLOB` | 所有列，但**未变化的** BLOB/TEXT/JSON 列省略 | 所有列，但未变化的 BLOB/TEXT/JSON 列省略 | 所有列 | 主键列 |

（`NOBLOB` 里「未变化的大字段」有一个细节：如果该列被更新成 NULL 或是从 NULL 更新，仍然会记录，因为需要区分「没变」和「变成 NULL」。）

也就是说：`MINIMAL` 不是「不带前像」，而是「前像只带主键 + 变更列」。这个「只带主键」的假设，是所有下游链路的生死线。

---

## 二、为什么有人要改成 MINIMAL：省的是真金白银

先算一笔账。假设一张 120 列的宽表（典型的风控/订单快照表），单行平均 1.5KB，QPS 3000 的 UPDATE，但每次只改 1~2 列。

`FULL` 下每次 UPDATE 的 binlog 体积 ≈ 前像 1.5KB + 后像 1.5KB ≈ 3KB。
`MINIMAL` 下 ≈ 主键 8B + 变更列 20B + 变更列新值 20B ≈ 50B。

差了 **60 倍**。按 3000 QPS 算：

- FULL：3KB × 3000 × 86400 ≈ **777 GB/天**
- MINIMAL：50B × 3000 × 86400 ≈ **13 GB/天**

这还没算 binlog 落到磁盘后的 relay log、跨机房同步带宽、以及备份体积。所以「MINIMAL 很香」是有道理的——**它香在写放大，毒在语义**。

关键结论先说：**`binlog_row_image` 是一个全局语义契约，不是性能参数。** 只要你链路上存在 CDC、存在「按行覆盖」的下游、存在基于 binlog 的审计/回滚，改它就必须做兼容改造。

---

## 三、代价一：从库回放靠前像定位行，MINIMAL 把定位条件压到极限

从库的 SQL 线程（或 MTS 的 worker）执行 `Update_rows` 时的逻辑是：

```
在 before image 给出的列值上做索引查找（优先主键，其次唯一键，最后全表扫）
→ 找到行 → 用 after image 覆盖对应列
```

`FULL` 时前像有全部列，即使表没主键也能全列匹配（慢，但能跑）。
`MINIMAL` 时前像只有主键 + 变更列旧值，于是：

1. **表必须有主键或非空唯一键。** 没有的话，`MINIMAL` 会让回放退化成「用主键定位」——而根本没有主键，结果是回放报错或扫全表。线上真实报错长这样：

```
Last_SQL_Error: Could not execute Update_rows event on table db.t;
Can't find record in 't', Error_code: 1032; handler error HA_ERR_KEY_NOT_FOUND
```

2. **主键被 UPDATE 时，前像必须带旧主键。** MySQL 会保证「被更新列」包含主键变更，所以主键更新在 MINIMAL 下仍可回放。但如果你用的是**业务唯一键**做定位（无主键表），唯一键变更后就可能定位失败。

3. **`REPLACE INTO` / `INSERT ... ON DUPLICATE KEY UPDATE` 的语义会被放大。** 这类语句在 ROW 格式下本来就容易产生「删+插」，MINIMAL 下前像更少，冲突判定更依赖唯一索引。

4. **`slave_rows_search_algorithms` 的影响被放大。** 默认 `INDEX_SCAN,HASH_SCAN`，配合 MINIMAL 时如果前像里连索引列都不全，HASH_SCAN 会退化成全表扫描——大表上从库延迟直接飙升，而且 `SHOW PROCESSLIST` 里看到的只是一条长时间 `Update_rows`。

> 落地建议：改 `MINIMAL` 前先跑一遍「无主键表清单」：
> ```sql
> SELECT t.table_schema, t.table_name
> FROM information_schema.tables t
> LEFT JOIN information_schema.statistics s
>   ON s.table_schema=t.table_schema AND s.table_name=t.table_name AND s.non_unique=0
> WHERE t.table_type='BASE TABLE' AND s.index_name IS NULL;
> ```
> 只要有一条，MINIMAL 就不能上。

---

## 四、代价二（最致命）：CDC 拿到的是一行「残缺快照」

这是生产事故的主力来源。Canal / Debezium / Maxwell 都是解析 ROW event，把 after image 当作「这一行的最新全量状态」，然后 upsert 到下游。

`FULL` 下这个假设成立。
`MINIMAL` 下 after image 只有变更列，于是：

- 下游 ES 文档里，**没出现在 after image 里的字段会被写成 null**（如果按整文档覆盖）；
- 或者保持旧值（如果按部分更新 merge），但**你无法区分「这个字段真的变成了 null」和「这个字段这次没带」**；
- 更糟的是 `DELETE` 在 MINIMAL 下只带主键，你要做「逻辑删除 + 保留最后状态」就必须回查。

一个真实的 Java 侧翻车片段（Canal 客户端）：

```java
// ❌ 事故写法：把 afterColumns 当成完整行
Map<String, Object> doc = new HashMap<>();
for (CanalField column : entry.getRowData().getAfterColumnsList()) {
    doc.put(column.getName(), column.getValue());
}
esClient.index(doc); // 未变更的字段全部丢失
```

`FULL` 时这段代码是对的，`MINIMAL` 时它会把 120 列的表刷成 2 列。而且**不会报错**——这是最恶劣的地方，监控上看 QPS 正常、错误率 0，只有用户投诉「订单金额不见了」。

正确的做法是三条同时上：

### 1. 用 `sqlType` / `updated` 标记判断列完整性

Canal 的 `Column` 有 `isUpdated()`；Debezium 的 `Envelope` 有 `before`/`after` 且只包含变更列。先判断这次 event 是否「完整」：

```java
boolean fullRow = rowData.getAfterColumnsList().stream()
        .allMatch(CanalField::getUpdated); // 全为 true 才是全量
```

### 2. 不完整时回查源库（read-through），并做版本保护

```java
public Map<String, Object> materialize(RowChange change) {
    if (change.isFullRow()) {
        return change.afterAsMap();
    }
    // 回查，但必须带版本/时间戳条件，避免把「更新后又被改」的旧值写回去
    Map<String, Object> row = jdbc.queryForMap(
        "SELECT * FROM t WHERE id = ?", change.pk());
    if (!Objects.equals(row.get("version"), change.expectedVersion())) {
        // 版本不符说明已被更新，交给下一次事件，直接丢弃本次
        return null;
    }
    // 合并：变更列以 binlog 为准，其余以回查为准
    Map<String, Object> merged = new HashMap<>(row);
    merged.putAll(change.afterAsMap());
    return merged;
}
```

### 3. 下游写入用「带条件的部分更新」，不要整文档覆盖

```java
// ES：只更新本次真正变更的字段，并带上版本做乐观并发
UpdateRequest req = new UpdateRequest("orders", id)
    .doc(changedFieldsOnly, XContentType.JSON)
    .setIfSeqNo(seqNo).setIfPrimaryTerm(primaryTerm)
    .retryOnConflict(3);
```

> 一句话原则：**MINIMAL 把「事件即状态」降级成「事件即增量」，所有消费者必须从「覆盖式」改成「增量式 + 回查兜底」。**

---

## 五、代价三：并行复制与 WRITESET 的哈希变了

MySQL 5.7+ 的 `LOGICAL_CLOCK` / `WRITESET` 并行复制，靠的是「事务修改了哪些行」来判断能否并行。`transaction_write_set_extraction=XXHASH64` 会对**被修改的行**做哈希。

MINIMAL 下「被修改的行」的哈希输入只含主键 + 变更列，本身是自洽的（同一条语句在主库算出来是什么，在从库也是什么）。但有两个坑：

1. **`WRITESET_SESSION` 依赖 session 内顺序**，MINIMAL 让事件更小、写入更快，反而更容易出现「同一 session 事务间隔变小」导致的并行度下降——不是正确性问题，是延迟特性变化。
2. **`binlog_transaction_dependency_tracking=WRITESET` 在从库开启时**，从库需要重算哈希，此时若主从的 `binlog_row_image` 不一致（主 FULL、从 MINIMAL 不会不一致，但主从**表结构**不一致会），哈希会不同，并行调度退化。

实践建议：主从、CDC 采集端、灾备端的 `binlog_row_image` **必须一致**，并在上线检查里当成一条硬规则。

---

## 六、代价四：`binlog_row_metadata` 与 `PARTIAL_JSON` 的叠加

这两个参数和 `binlog_row_image` 组合起来，会把坑挖得更深。

### 1. `binlog_row_metadata=MINIMAL`

默认 `FULL` 会带列名、列类型、枚举/字符集等元数据；`MINIMAL` 只带列号。CDC 工具拿不到列名，只能靠「链接库时的表结构」映射。一旦上游做了 `ALTER TABLE ADD COLUMN`（哪怕是加在末尾），列号与下游缓存的 schema 错位，就会出现**把 A 列的值写进 B 列**的静默错乱。

### 2. `binlog_row_value_options=PARTIAL_JSON`

MySQL 8.0.3+ 支持 JSON 的「部分更新」（`JSON_SET`/`JSON_REPLACE`/`JSON_REMOVE` 在满足条件时），binlog 里只记录 diff 而不是整个 JSON 文档。这对大 JSON 是巨大优化，但要求：

- 表上必须有主键；
- 下游能应用 JSON diff（Canal 较新版本支持，老版本直接拿到残缺 JSON）；
- `PARTIAL_JSON` 与 `MINIMAL` 同时开启时，前像里 JSON 列可能只带 diff 所依赖的部分路径。

这三者叠加后的排查难度极高，因为 `mysqlbinlog` 解码出来的内容「看起来是对的」，只有拿真实行去比对才发现少了字段。

---

## 七、观测：怎么确认 binlog 里到底写了什么

```bash
# 关键：-vv 解码行事件，--base64-output=DECODE-ROWS
mysqlbinlog -vv --base64-output=DECODE-ROWS \
  --start-datetime='2026-12-10 08:00:00' \
  mysql-bin.000123 | sed -n '/Update_rows/,/^# at/p' | head -60
```

看 `### WHERE` 与 `### SET` 的列数是否相等：相等基本是 FULL，`SET` 明显少就是 MINIMAL。

参数核对：

```sql
SHOW VARIABLES WHERE Variable_name IN (
  'binlog_format','binlog_row_image','binlog_row_metadata',
  'binlog_row_value_options','transaction_write_set_extraction'
);
```

体积趋势（按库/表统计需要开启 `binlog_rows_query_log_events` 或用 `mysqlbinlog` 抽样，简单做法是看 `Binlog_cache_use`/`Binlog_cache_disk_use` 与 binlog 目录增速）：

```sql
SHOW GLOBAL STATUS LIKE 'Binlog_cache%';
-- 每秒 binlog 字节数（Prometheus: mysql_global_status_bytes_written? 用 node_exporter 看目录增速更直接）
```

Java 侧更实用的是给 CDC 消费者加「列完整性」指标：

```java
meterRegistry.counter("cdc.row.incomplete",
        "table", table, "op", op).increment();
```

这个计数器一旦非 0 且持续增长，就说明有人在某处改了 `binlog_row_image` 或 `binlog_row_metadata`。

---

## 八、决策表：到底该选哪个

| 场景 | 建议 | 理由 |
|---|---|---|
| 默认业务库，无 CDC | `FULL` | 回放安全，运维心智负担最低 |
| 宽表高写入 + 明确只需增量下游 | `MINIMAL` | 省 50~60 倍 binlog；但下游必须支持增量语义 |
| 含大 TEXT/BLOB/JSON，改动集中在少数字段 | `NOBLOB` | 保留全列前像（回放安全），只省大字段，性价比最高 |
| 需要「任意时间点回滚/闪回」 | `FULL` | 闪回工具依赖完整前像重建反向 SQL |
| 需要审计（谁把某列从 A 改成 B） | `FULL` | MINIMAL 拿不到未变更列，也无法证明「没变」 |
| 逻辑订阅/多活双向同步 | `FULL` | 冲突检测需要完整行 |
| 大 JSON 高频局部更新 | `FULL` + `PARTIAL_JSON` | 用 JSON diff 省空间，别动 row image |

我自己的默认建议是：**能用 `NOBLOB` 就不要用 `MINIMAL`**。`NOBLOB` 保留了「前像是完整行」这个语义契约，只砍掉未变化的大字段，风险和收益的比例最好。很多团队一上来就 `MINIMAL`，本质是拿语义换空间，后面要花十倍成本补。

---

## 九、生产踩坑清单

1. **改参数是全局的**：`binlog_row_image` 是 global + session 级，`SET GLOBAL` 只影响新连接，老连接（连接池里的长连接）仍是旧值，于是同一时刻 binlog 里混着两种格式。**必须重启应用或滚动重建连接池**，否则你的 CDC 会间歇性收到不完整行——这种「偶发」最难查。
2. **`NOBLOB` 里「未变化的大字段」判定依赖前像比对**，如果一条 UPDATE 显式把 TEXT 列赋成相同值，MySQL 认为它「变了」，照样记录，体积优势消失。
3. **从库 `1032` 报错后不会自动跳过**，主从延迟会一直涨；MTS 下更麻烦，需要 `STOP REPLICA; SET GLOBAL sql_slave_skip_counter=1; START REPLICA;`（GTID 模式用 `SET GTID_NEXT` 注入空事务）。
4. **闪回工具（my2sql / binlog2sql）在 MINIMAL 下生成的反向 SQL 会缺列**，回滚后数据「看着回来了但字段是 null」。
5. **`binlog_row_metadata=MINIMAL` 与 schema 演进冲突**，加列后 Canal 的 `TableMap` 列数变化会让老版本客户端抛数组越界。
6. **备份恢复 + binlog 回放**：`MINIMAL` 下 `DELETE` 只有主键，如果你的恢复脚本依赖「删除前镜像」做审计，会全部丢失。
7. **双向同步（如异地双写）**：A→B 用 MINIMAL，B 侧拿不到完整行，B→A 回传时会把 B 的旧值覆盖 A 的新值，形成「数据打架」。

---

## 十、面试追问

**Q1：`binlog_row_image=MINIMAL` 时，UPDATE 的前像包含哪些列？**
答：主键列（若有）+ 本次被更新列的旧值。不是「只有主键」。主键本身被更新时也包含旧主键值，用于定位。

**Q2：为什么 MINIMAL 要求表必须有主键？**
答：回放需要在从库定位到唯一一行。没有主键时只能靠唯一索引或全列匹配，而 MINIMAL 的前像列不足以做全列匹配，会退化为全表扫描或直接报 1032。

**Q3：`NOBLOB` 和 `MINIMAL` 的本质区别？**
答：`NOBLOB` 仍然保留「完整行」语义，只是省略**未变化的**大字段；`MINIMAL` 破坏完整行语义，只保留定位键 + 变更列。所以 `NOBLOB` 对 CDC 基本安全（大字段缺失可回查），`MINIMAL` 不安全。

**Q4：CDC 收到不完整行，怎么保证下游正确？**
答：三级防御——(1) 用 `updated` 标记识别不完整事件；(2) 缺失时按主键回查源库并做版本校验，防止旧值覆盖新值；(3) 下游写用部分更新 + 乐观并发（ES `if_seq_no`、MySQL `WHERE version=?`）。

**Q5：`binlog_row_metadata=MINIMAL` 有什么风险？**
答：只记录列号不记录列名/类型，CDC 依赖本地 schema 映射。加列、改列顺序、改类型都会导致列错位，产生「值写错列」的静默错误。

**Q6：为什么说 `binlog_row_image` 更像「契约」而不是「参数」？**
答：它决定了 binlog 的语义层级（全量快照 vs 增量 diff）。所有消费者（从库、CDC、审计、闪回、双活）都基于这个假设实现，改它等于改协议，必须同步改所有消费者。

---

## 小结

- `binlog_row_image` 控制**前像/后像携带哪些列**，三个取值 `FULL` / `NOBLOB` / `MINIMAL` 是三种语义层级，不是三档性能。
- `MINIMAL` 省 50~60 倍 binlog 体积，代价是把「事件即状态」降级成「事件即增量」，从库定位、CDC 完整性、闪回、审计、双活全部受影响。
- 想要空间又不想破坏契约，优先 `NOBLOB` + `PARTIAL_JSON`。
- 改参数后必须重建连接池，否则新老格式混写，故障呈「偶发」形态。
- Java 侧的正确姿势：完整性判定 → 回查 + 版本校验 → 部分更新 + 乐观并发。

下一篇会把视角切到 PostgreSQL 的 TOAST：为什么一行 1MB 的 JSON 不会把 8KB 的页撑爆，以及它如何悄悄吃掉你的 IO。
