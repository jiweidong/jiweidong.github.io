---
title: 【PostgreSQL 深挖】逻辑复制深度解析：publication、slot 与 WAL 堆积的真实边界
date: 2026-12-10 08:10:00
tags:
  - PostgreSQL
  - 逻辑复制
  - WAL
  - CDC
  - Java
categories:
  - PostgreSQL 深挖
author: 东哥
---

# 【PostgreSQL 深挖】逻辑复制深度解析

## 前言

物理复制（streaming replication）复制的是「页的字节流」，从库是主库的逐字节镜像；逻辑复制复制的是「行的变化」，订阅端可以把数据落到结构不同的表里。

这个差别听起来只是实现细节，实际上决定了三件大事：

1. **大版本升级**：物理复制要求主从同版本同架构，逻辑复制可以 15 → 17 平滑切；
2. **拆库/合库**：逻辑复制可以只订阅部分表，甚至只订阅部分列/部分行（PG 15+）；
3. **CDC 与异构同步**：逻辑解码输出可以喂给 Kafka、ES、数仓。

但代价是：**逻辑复制不做 DDL、不做序列、不做大对象，而且一个不消费的 slot 会把 WAL 攒到磁盘爆掉。**

这篇文章把这条链路拆开：从 `wal_level`、output plugin，到 slot 的 `restart_lsn` 语义，再到 Java 侧自研消费者的代码。

---

## 一、物理复制 vs 逻辑复制

| 维度 | 物理复制 | 逻辑复制 |
|---|---|---|
| 传输内容 | WAL 页/记录（物理块地址） | 逻辑行变更（INSERT/UPDATE/DELETE/TRUNCATE） |
| 版本要求 | 主从同大版本、同架构 | 可跨大版本（受类型兼容限制） |
| 粒度 | 整个实例 | 库 → 表 → 列 → 行（PG15+） |
| DDL | 自动跟随 | **不复制**，需手工/工具同步 |
| 序列 | 跟随 | **不复制**，需手工 `setval` |
| 大对象（lo） | 跟随 | **不复制** |
| 只读从库 | 是 | 否（订阅端可写，容易冲突） |
| 典型用途 | HA、读写分离 | 升级、拆库、CDC、多活 |
| 延迟 | 毫秒级 | 十毫秒~秒级（apply 单/并行 worker） |

一句话：**物理复制保命，逻辑复制搬家。**

---

## 二、链路组成：四个角色

```
主库                                         订阅端
┌──────────────┐    walsender + 逻辑解码    ┌──────────────┐
│ WAL ──▶ slot │ ────────────────────────▶ │ apply worker │
│ publication  │      (pgoutput 协议)       │ subscription │
└──────────────┘                            └──────────────┘
```

| 角色 | 作用 | 关键参数 |
|---|---|---|
| `wal_level` | 决定 WAL 里有多少信息 | 必须 `logical` |
| replication slot（逻辑） | 记录「消费到哪」，防止 WAL 被回收 | `max_replication_slots` |
| publication | 声明「发布哪些表/哪些操作/哪些列/哪些行」 | — |
| subscription | 声明「从哪个库订阅哪个 publication」 | `max_logical_replication_workers`、`max_worker_processes` |

必要配置（主库）：

```ini
wal_level = logical
max_replication_slots = 20
max_wal_senders = 20
```

订阅端：

```ini
max_logical_replication_workers = 8   # 每个订阅至少 1 个 apply worker
max_worker_processes = 16             # 要大于上面
max_sync_workers_per_subscription = 4 # 初始同步并行度
```

改 `wal_level` 需要重启；改 slot 数量需要重启。上线前确认好，别在生产上临时改。

---

## 三、publication：发布什么

```sql
-- 最小形态
CREATE PUBLICATION pub_orders FOR TABLE orders;

-- 全部表（新增表会自动纳入，危险的便利）
CREATE PUBLICATION pub_all FOR ALL TABLES;

-- 指定操作（默认全开）
CREATE PUBLICATION pub_orders FOR TABLE orders
  WITH (publish = 'insert, update, delete');   -- 去掉 truncate

-- PG 15+：列过滤 + 行过滤
CREATE PUBLICATION pub_orders FOR TABLE orders (id, status, amount, updated_at)
  WHERE (status <> 'archived');

-- PG 15+：schema 级
CREATE PUBLICATION pub_sales FOR TABLES IN SCHEMA sales;
```

三个容易踩的点：

1. **`FOR ALL TABLES` 会自动纳入新表**，包括你不想同步的内部表（审计、临时表）。要用显式列表。
2. **行过滤要求表上有主键或 `REPLICA IDENTITY`**，且过滤条件里不能用非 immutable 函数（`now()` 不行）。
3. **`publish='insert'` 只发 INSERT**，但订阅端表如果有唯一约束，后续 UPDATE 不来会导致数据永久不一致。过滤要成体系，不是随手删一项。

### REPLICA IDENTITY：UPDATE/DELETE 的定位依据

这是逻辑复制版的「前像」问题，和 MySQL 的 `binlog_row_image` 是同一类问题：

```sql
-- 默认：用主键（若有）
ALTER TABLE orders REPLICA IDENTITY DEFAULT;

-- 用唯一索引（无主键表）
ALTER TABLE orders REPLICA IDENTITY USING INDEX uk_order_no;

-- 全列作为前像（无主键且无唯一索引，最贵）
ALTER TABLE orders REPLICA IDENTITY FULL;

-- 什么都不带（只能 INSERT，不能 UPDATE/DELETE）
ALTER TABLE orders REPLICA IDENTITY NOTHING;
```

`REPLICA IDENTITY FULL` 会把整行旧值写进 WAL，宽表上写放大非常可观——和 `binlog_row_image=FULL` 完全同构。**这是两个数据库共同的真理：复制语义的成本，最终都落在「前像要多完整」上。**

---

## 四、slot：最容易被忽视的磁盘杀手

逻辑 slot 的核心字段：

```sql
SELECT slot_name, plugin, slot_type, active,
       restart_lsn, confirmed_flush_lsn,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots;
```

语义要点：

- `restart_lsn`：**最老还需要保留的 WAL 位置**。checkpoint 时 PG 不会回收这个位置之后的 WAL。
- `confirmed_flush_lsn`：订阅端确认消费到的位置。
- `retained`：这个 slot 攒了多少 WAL。

后果非常直接：**订阅端挂掉 3 天，主库就会为它保留 3 天的 WAL。** 一个 500GB 的库每天 200GB WAL，三天就是 600GB——磁盘写满，主库进入只读甚至崩溃。

必须设一道保险：

```sql
-- 单个 slot 最多允许攒 50GB，超过就强制失效（订阅端需要重建）
ALTER SYSTEM SET max_slot_wal_keep_size = '50GB';
SELECT pg_reload_conf();
```

失效后 `pg_replication_slots` 里 `wal_status` 变成 `lost`，订阅端报：

```
ERROR: replication slot "sub_orders" has been invalidated
```

这时只能重建订阅（重新全量同步）——**所以这是一道「宁可断同步，不可炸主库」的保险，必须配。**

监控 SQL（接 Prometheus）：

```sql
SELECT slot_name,
       active,
       pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS retained_bytes
FROM pg_replication_slots
WHERE slot_type = 'logical';
```

告警阈值：`retained_bytes > 10GB` 或 `active = false` 超过 10 分钟。

---

## 五、逻辑复制「不复制」的东西

这是最容易在迁移项目里翻车的地方。列表如下：

| 对象 | 是否复制 | 应对 |
|---|---|---|
| DML（INSERT/UPDATE/DELETE/TRUNCATE） | ✅ | — |
| DDL（CREATE/ALTER/DROP） | ❌ | 迁移窗口内双写 schema 变更脚本；或用 `pg_ddl_trigger` 类工具 |
| 序列（sequence） | ❌ | 切换前 `setval` 到当前最大值 + 安全余量 |
| 大对象（`lo`） | ❌ | 改用 `bytea`/对象存储 |
| 权限、角色 | ❌ | 单独脚本同步 |
| 索引、约束 | 部分（订阅端自己建） | 订阅前先建好表结构与索引 |
| `TRUNCATE` | ✅（可关） | 注意会清空订阅端整表 |
| 两阶段提交 | PG15+ 需显式 `two_phase = true` | 否则 prepared transaction 内容丢失 |

**序列是最阴的**：迁移切流后，新主库的 `orders_id_seq` 还停在旧值，第一批 INSERT 直接主键冲突。标准做法：

```sql
-- 切换前在目标库执行
SELECT setval('orders_id_seq', (SELECT max(id) FROM orders) + 10000);
```

留 1 万的余量给「切换窗口内旧库还在写入」的情况。

---

## 六、初始同步：大表期间 slot 会攒多少 WAL

```sql
CREATE SUBSCRIPTION sub_orders
CONNECTION 'host=pg-primary dbname=shop user=repl password=***'
PUBLICATION pub_orders
WITH (
  copy_data = true,                  -- 初始全量
  create_slot = true,                -- 自动建 slot
  slot_name = 'sub_orders',
  streaming = 'parallel',            -- PG16+
  binary = false                     -- 文本协议更兼容，二进制更快
);
```

关键认知：**`copy_data=true` 时，slot 从「创建那一刻」就开始保留 WAL，而全量 COPY 可能要跑几小时。** 这期间的 WAL 全部攒着，等 COPY 完成后才追平。

两个优化：

1. **提前建 slot + 手工 `pg_dump` 预置数据**，让 slot 的起点尽量贴近切换点；
2. **大表分批**：先订阅小表，大表单独一个 publication，在业务低峰做。

```sql
-- 手工预置后，从指定 LSN 开始订阅
CREATE SUBSCRIPTION sub_big
CONNECTION '...' PUBLICATION pub_big
WITH (copy_data = false, create_slot = false, slot_name = 'sub_big');
-- 需要先把 slot 建在 dump 时的 LSN 上
```

---

## 七、冲突：订阅端可写带来的报错

逻辑复制的订阅端是**可写**的，所以一定会遇到冲突：

```
ERROR: duplicate key value violates unique constraint "orders_pkey"
DETAIL: Key (id)=(12345) already exists.
```

发生后 apply worker 直接退出，`pg_stat_subscription` 里 `pid` 变空，延迟无限增长。

处理步骤：

```sql
-- 1. 看状态
SELECT subname, pid, relid, received_lsn, latest_end_lsn, last_msg_send_time
FROM pg_stat_subscription;

-- 2. 找到冲突行，人工裁决（删除订阅端脏数据 or 跳过该事务）
-- 3. 跳过：把 origin 推进到出错事务之后（危险，会丢这个事务）
SELECT pg_replication_origin_advance('pg_16385', '0/1A2B3C4');
```

生产建议：

- 订阅端**只读**（撤销写权限），从根上避免冲突；
- 或给订阅加 `disable_on_error = false`（PG16+），让 worker 记录错误继续跑，把冲突行落到死信表；
- 监控 `pg_stat_subscription_stats`（PG15+）的 `apply_error_count`。

---

## 八、性能：单 worker 是默认瓶颈

PG 15 之前，一个订阅只有**一个 apply worker**，串行应用所有变更。这意味着单表高写入时，逻辑复制延迟可以到分钟级。

PG 16 引入并行 apply：

```ini
max_parallel_apply_workers_per_subscription = 4
```

```sql
ALTER SUBSCRIPTION sub_orders SET (streaming = 'parallel');
```

注意并行 apply 只对**没有冲突依赖**的事务并行，且要求 `streaming = parallel|on` 的协议支持。实际加速比通常 1.5~3 倍，不要期待线性。

和 MySQL 对比：

| 能力 | PostgreSQL | MySQL |
|---|---|---|
| 并行回放单位 | 事务（streaming 模式按 LSN 分块） | 事务（LOGICAL_CLOCK / WRITESET） |
| 依赖判定 | 提交顺序 + 冲突检测 | 行哈希 / 组提交时间戳 |
| 并行度参数 | `max_parallel_apply_workers_per_subscription` | `replica_parallel_workers` |
| 冲突后果 | worker 退出，需人工 | 报 1032/1062，`sql_slave_skip_counter` |

两者的共同瓶颈都是「**热点行/热点表无法并行**」。如果你的写入集中在一张表的少数行上，加并行度没有任何用。

---

## 九、Java 侧：不用 Debezium，自研逻辑解码消费者

Debezium 很好用，但有时你只需要「拿变更 + 写 ES」，这时用 `pgjdbc` 的复制流更轻。

```java
String url = "jdbc:postgresql://pg-primary:5432/shop"
        + "?replication=database"       // 必须是 replication 模式
        + "&user=repl&password=***";

PGConnection conn = (PGConnection) DriverManager.getConnection(url);

// 创建 slot（幂等：已存在会抛异常，捕获即可）
try (Statement st = conn.createStatement()) {
    st.execute("SELECT pg_create_logical_replication_slot('app_orders', 'pgoutput')");
} catch (SQLException ignore) { /* 已存在 */ }

// 从上次确认的 LSN 开始（持久化在业务库里）
LogSequenceNumber startLsn = loadCheckpoint();  // 或用 pg_current_wal_lsn()

PGReplicationStream stream = conn.getReplicationAPI()
        .replicationStream()
        .logical()
        .withSlotName("app_orders")
        .withSlotOption("proto_version", 1)
        .withSlotOption("publication_names", "pub_orders")
        .withSlotOption("messages", true)
        .withStartPosition(startLsn)
        .withStatusInterval(10, TimeUnit.SECONDS)
        .start();

while (running) {
    ByteBuffer buffer = stream.readPending();   // 非阻塞
    if (buffer == null) {
        // 必须定期回传状态，否则主库不知道你消费到哪，WAL 会一直攒
        stream.setAppliedLSN(stream.getLastReceiveLSN());
        stream.setFlushedLSN(stream.getLastReceiveLSN());
        Thread.sleep(10);
        continue;
    }
    PgOutputMessage msg = PgOutputParser.parse(buffer);  // 自行解析或引 pgoutput 解码库
    handle(msg);                                          // 业务处理
    stream.setAppliedLSN(msg.lsn());
    stream.setFlushedLSN(msg.lsn());
}
```

三个必须注意的点：

1. **`setAppliedLSN` / `setFlushedLSN` 不回传 = WAL 永远不释放。** 这是自研消费者第一大事故原因，比业务 bug 更常见。
2. **checkpoint 要自己持久化**，且必须是「业务处理成功之后」的 LSN（at-least-once）。想做到幂等，就在目标端用主键 upsert + 版本号。
3. **`readPending` 是非阻塞**，要自己控制循环节奏；用 `read()` 会阻塞，无法优雅停机。

一个幂等 upsert 的落地：

```java
// 目标端 MySQL：用主键 + 更新时间做条件更新，防止乱序覆盖
String sql = """
    INSERT INTO order_view (id, status, amount, src_updated_at)
    VALUES (?, ?, ?, ?)
    ON DUPLICATE KEY UPDATE
      status = IF(VALUES(src_updated_at) >= src_updated_at, VALUES(status), status),
      amount = IF(VALUES(src_updated_at) >= src_updated_at, VALUES(amount), amount),
      src_updated_at = GREATEST(src_updated_at, VALUES(src_updated_at))
    """;
```

---

## 十、三种真实架构用法

### 1. 大版本升级（15 → 17）零停机

```
PG15(主) ──逻辑复制──▶ PG17(新主，只读)
                         │
     切换：停写 → 追平 LSN → 序列 setval → 改 DNS/连接串 → 恢复写
```

关键：切换前确认 `pg_stat_subscription` 的 `received_lsn = latest_end_lsn`，并用 `pg_current_wal_lsn()` 比对；序列一定要 `setval`。

### 2. 拆库（单库 → 按业务分库）

每个目标库订阅一个 publication（只含自己的表）。行过滤可以把「共用表」按 `tenant_id` 拆开——这是 PG15+ 行过滤最实用的场景。

### 3. CDC 到搜索/数仓

逻辑解码 → Kafka → Flink/Java 消费者 → ES。相比 Debezium 的优势是少一个组件，劣势是没有 schema 历史管理、没有 snapshot 协调。

---

## 十一、踩坑清单

1. **slot 不消费导致主库磁盘满**：必须配 `max_slot_wal_keep_size`。
2. **`wal_level` 改了没重启**：`SHOW wal_level` 不是 `logical` 就建不了 slot。
3. **订阅端表结构与主库不一致**（列顺序/类型），apply 时报类型转换错误。
4. **`copy_data=true` 期间 WAL 暴涨**：大表提前 dump + `copy_data=false`。
5. **切换后序列没 `setval`**，主键冲突。
6. **DDL 不同步**：加列后订阅端报 `column "xxx" of relation does not exist`，worker 退出。
7. **`REPLICA IDENTITY FULL` 在宽表上写放大**：无主键表先补主键。
8. **订阅端被业务写入产生唯一键冲突**，worker 静默退出，延迟指标才报警。
9. **`binary=true` 跨版本不兼容**：类型 OID 变了会解码失败，升级场景用文本协议。
10. **一个 publication 里表太多**：单个 apply worker 串行，延迟被最慢的表拖死，按业务拆分订阅。

---

## 十二、面试追问

**Q1：逻辑复制为什么不能跨版本物理复制那样「直接可用」？**
答：物理复制传的是页字节，页格式/系统目录在版本间会变；逻辑复制传的是行变更的逻辑表示，只要类型兼容就能跨版本。

**Q2：`restart_lsn` 和 `confirmed_flush_lsn` 的区别？**
答：`restart_lsn` 是「最老必须保留的 WAL」，决定磁盘占用；`confirmed_flush_lsn` 是「订阅端已确认消费到哪」。前者 <= 后者，差额就是可能重复投递的窗口（at-least-once）。

**Q3：为什么逻辑复制不复制序列？**
答：序列的 `nextval` 不进 WAL 的逻辑解码输出（它不是行变更）。所以切换后必须手工 `setval`。

**Q4：订阅端出现主键冲突怎么办？**
答：先确认冲突来源（订阅端被写脏 / 双写 / 重放）。人工裁决后用 `pg_replication_origin_advance` 跳过，或重建订阅。根治办法是订阅端只读。

**Q5：逻辑复制延迟大，怎么优化？**
答：先看是不是单 apply worker 串行（PG<16 无解，只能拆订阅）；再确认是不是大事务（一个 100 万行的 DELETE 会阻塞后续）；最后看订阅端写入是否是瓶颈（索引太多、触发器、外键）。

**Q6：`REPLICA IDENTITY FULL` 和 MySQL 的 `binlog_row_image=FULL` 有什么共性？**
答：都是「为了让下游能定位/重建行，必须携带完整前像」，代价都是写放大。本质是复制语义决定成本。

---

## 小结

- 逻辑复制 = WAL 逻辑解码 + slot 位点 + publication 声明 + apply worker；它复制行变更，不复制 DDL/序列/大对象。
- **slot 是磁盘杀手**，必须配 `max_slot_wal_keep_size` 并监控 `retained_bytes`。
- `REPLICA IDENTITY` 决定 UPDATE/DELETE 能否定位，和 MySQL 的 row image 是同一类取舍。
- 大版本升级/拆库/CDC 是三大正解场景；切换前必须 `setval` 序列、对齐 schema。
- Java 自研消费者最容易犯的错是**不回传 LSN**，其次是没做幂等。

到这里，今天的三篇「深挖」——MySQL 的 row image、PG 的 TOAST、PG 的逻辑复制——都是同一个主题的不同侧面：**存储与复制的语义契约，决定了你在应用层要付多少代价。**
