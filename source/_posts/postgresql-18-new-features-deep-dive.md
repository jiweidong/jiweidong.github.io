---
title: 【PostgreSQL 18 深挖】异步 IO、Skip Scan、uuidv7 与虚拟生成列：升级前必须算清的六笔账
date: 2026-12-22 08:20:00
tags:
  - PostgreSQL
  - PostgreSQL 18
  - 数据库
  - 异步IO
  - uuidv7
  - Java
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 18 深挖】异步 IO、Skip Scan、uuidv7 与虚拟生成列：升级前必须算清的六笔账

PostgreSQL 18 于 2025-09-25 发布。官方 Overview 里列了七八条「新特性」，但真正会影响你线上系统的，其实集中在六件事上：**AIO 子系统、Skip Scan、uuidv7、虚拟生成列、RETURNING 的 OLD/NEW、时态约束（WITHOUT OVERLAPS）**。这篇文章不做 release notes 翻译，而是按「它改了什么 → 对 Java 应用意味着什么 → 升级时怎么验证」讲清楚。

---

## 一、异步 IO（AIO）：不是「开了就快」，而是「终于能排队了」

PG 18 最重的基础设施改动是 AIO 子系统。以前一个 backend 读表，基本是「发一个 read、等它回来、再发下一个」；现在 backend 可以把多个读请求排进队列，由 worker 或 io_uring 异步完成，再进行后续处理。

相关参数：

| 参数 | 取值 | 说明 |
|---|---|---|
| `io_method` | `worker` / `io_uring` / `sync` | **默认 `worker`**；`io_uring` 需要编译时带 `--with-liburing` |
| `io_workers` | 默认 `3` | 仅 `io_method=worker` 生效 |
| `io_combine_limit` | 控制合并读的大小 | 配合 `io_max_combine_limit` |
| `effective_io_concurrency` | 默认从 1 提到 **16** | 现代硬件更合理的默认值 |

新增视图 `pg_aios` 可以看到正在进行的异步 IO 句柄。受益的操作包括顺序扫描、bitmap heap scan、VACUUM 等。

**对 Java 应用的影响**：

1. 大表顺序扫描、批量导出、`fetchSize` 游标查询可能变快，但**只对那些「IO 等待占比高」的查询有效**。如果你的瓶颈是 CPU 或锁，AIO 不会帮你。
2. 首查 `io_method`：很多发行版默认是 `worker`，`worker` 意味着多出几个 worker 进程，容器里要预留 CPU/内存；把 `io_workers` 调大并不总是更好，超过后端并行度只会增加上下文切换。
3. `io_uring` 在部分容器/沙箱环境会被 seccomp 拦截，**升级前先在目标内核与容器运行时上验证**，别在测试环境用 `io_uring`、生产用 `worker`，最后指标对不上。
4. 观测要看 `pg_stat_io` 的 `read_bytes/write_bytes/extend_bytes`（18 新增按字节统计），以及 `pg_aios`，不要只看 `pg_stat_database.blk_read_time`。

```sql
-- 升级后第一件事：确认 IO 方式与并发度
SHOW io_method;
SHOW io_workers;
SHOW effective_io_concurrency;

-- 看异步 IO 句柄与 IO 字节数
SELECT * FROM pg_aios LIMIT 5;
SELECT backend_type, object, context, reads, read_bytes, writes, write_bytes
FROM pg_stat_io ORDER BY read_bytes DESC LIMIT 10;
```

---

## 二、Skip Scan：多列索引终于能「跳过前导列」了

以前在 `(a, b)` 上建了索引，只查 `WHERE b = ?`，优化器基本用不上（除非走 index-only scan 的极端情况）。PG 18 引入了 **skip scan**：当多列 B-tree 索引的前导列没有等值条件、但后续列有条件时，优化器可以在前导列的不同取值之间「跳」，从而使用该索引。

```sql
CREATE INDEX idx_order_status_created ON orders (status, created_at);

-- 老版本：通常只能全表扫或走其他索引
-- PG 18：可能使用 idx_order_status_created 做 skip scan
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE created_at >= now() - interval '1 day';
```

**边界与误区**：

- 前导列基数越高，skip scan 越像「把索引从头扫到尾」——**不是免费的**。如果 `status` 有上百万个不同值，skip scan 的收益会迅速消失。
- 它替代不了正确的索引设计。真正高频的查询模式，还是应该建 `(b)` 或 `(b, a)` 索引。
- 别用它来「省索引」：跳扫的代价是更多的索引页访问与 CPU，生产上要用 `EXPLAIN (ANALYZE, BUFFERS)` 对比实际读页数，而不是看「有没有走索引」。
- 统计信息仍然关键：前导列的选择性估算错误，skip scan 也可能选得很差。

**Java 侧动作**：升级后重点回归那些「多列索引 + 只查后序列」的慢 SQL；把 MyBatis/JPA 生成的条件列顺序检查一遍，*条件和索引列顺序对齐* 比任何新特性都重要。

---

## 三、uuidv7()：时间有序的 UUID，终于不用在应用层造轮子

PG 18 新增 `uuidv7()`（时间戳在前、随机数在后），并加了 `uuidv4()` 显式生成 v4。对 B-tree 来说，v7 的插入位置更集中，页分裂和索引膨胀显著小于随机 v4。

```sql
CREATE TABLE event_log (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  payload jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

INSERT INTO event_log(payload) VALUES ('{"type":"order_created"}') RETURNING id;
```

**Java 开发者的取舍**：

| 方案 | 优点 | 风险 |
|---|---|---|
| 数据库 `uuidv7()` | 不依赖应用时钟，SQL 层统一 | 应用要先 `INSERT ... RETURNING` 才知道 id，批量插入要多一次交互 |
| 应用侧生成 v7（Java 库） | 可在业务代码里提前拿到 id，便于幂等/日志串联 | 多实例时钟漂移、实现质量参差，需要严格测试 |
| 继续用 uuidv4 | 生态最熟 | 索引局部性差，大表写入放大明显 |

如果选数据库生成，注意 JDBC 取回 `uuid` 的方式：

```java
try (PreparedStatement ps = conn.prepareStatement(
        "INSERT INTO event_log(payload) VALUES (?::jsonb) RETURNING id")) {
    ps.setString(1, payloadJson);
    try (ResultSet rs = ps.executeQuery()) {
        rs.next();
        UUID id = rs.getObject(1, UUID.class); // pgjdbc 支持 UUID 映射
        log.info("eventId={}", id);
    }
}
```

另外提醒：**UUIDv7 会暴露生成时间**，如果 id 会出现在对外 URL 里，要评估信息泄露；它不是「不可猜测」的凭证。

---

## 四、虚拟生成列成为默认：写时计算 → 读时计算

PG 18 之前，`GENERATED ALWAYS AS (...)` 只能是 STORED；18 开始支持 VIRTUAL，并且**不写关键字时默认就是 VIRTUAL**。虚拟列不占存储，读取时计算，行为更像视图。

```sql
CREATE TABLE invoice (
  id bigint PRIMARY KEY,
  amount_cents bigint NOT NULL,
  tax_cents bigint NOT NULL,
  total_cents bigint GENERATED ALWAYS AS (amount_cents + tax_cents) -- 默认 VIRTUAL
);

-- 需要落盘（例如要建索引/参与分区/被频繁读取）时显式声明
CREATE TABLE invoice_stored (
  id bigint PRIMARY KEY,
  amount_cents bigint NOT NULL,
  tax_cents bigint NOT NULL,
  total_cents bigint GENERATED ALWAYS AS (amount_cents + tax_cents) STORED
);
```

**容易踩的点**：

1. **升级后新建的表，默认行为变了**。同一套 DDL 在 17 和 18 上建出来的列，一个占存储一个不占；如果你的监控按表大小做容量规划，会出现「为什么新表小了」的错觉。
2. 虚拟列的生成表达式只能使用 immutable 内置函数，不能引用其他生成列、不能有子查询；不能作为分区键；不能有默认值/identity。
3. **不要往生成列里写值**。JDBC 批量插入时如果 ORM 把生成列也放进 `INSERT` 列表，会直接报错；Hibernate/JPA 需要用 `insertable=false, updatable=false` 或 `@Generated` 标注。
4. 需要索引、需要参与约束、需要被高频读取的列，仍然优先 **STORED**，别为了省存储把每次查询变成一次计算。

**Java 侧动作**：检查实体映射与 `INSERT` 语句；检查 Flyway/Liquibase 脚本里是否有依赖 `GENERATED ALWAYS AS` 默认存储行为的逻辑；对读多写少的报表表，评估 VIRTUAL 省下的磁盘与增加的 CPU 是否划算。

---

## 五、RETURNING OLD / NEW：审计与变更捕获可以少写触发器

PG 18 允许在 `INSERT/UPDATE/DELETE/MERGE` 的 `RETURNING` 中显式引用 `OLD` 与 `NEW`。以前想拿到「更新前与更新后」的值，要么写触发器存表，要么应用层先查再改（并发下还容易错）。

```sql
UPDATE accounts
SET balance = balance - 100
WHERE id = 42
RETURNING OLD.balance AS before_balance,
          NEW.balance AS after_balance,
          OLD.updated_at AS before_updated_at,
          NEW.updated_at AS after_updated_at;
```

一条语句就能拿到前后值，应用层可以直接写审计日志，或者据此做缓存失效。

**Java 侧注意**：

- `RETURNING` 是多行结果集，必须用 `executeQuery()`，不要用 `executeUpdate()`。
- `Statement.RETURN_GENERATED_KEYS` 不会返回 `OLD/NEW` 的全部列，要显式写 `RETURNING ...`。
- 如果用了 `MERGE`，`OLD`/`NEW` 的语义要按语句分支确认；做审计时建议每个分支都显式列出需要的列，别依赖 `RETURNING *`。
- 大批量更新时，`RETURNING` 会把所有变更行传回客户端，**注意网络与内存**；大批量场景可以分批（每批 1000 行）并配合 `fetchSize`。

---

## 六、时态约束（WITHOUT OVERLAPS）与 NOT ENFORCED

PG 18 支持对范围类型的 **非重叠约束**：`PRIMARY KEY (... , range_col WITHOUT OVERLAPS)`、`UNIQUE`，以及配合 `PERIOD` 的外键。典型场景是「同一资源在同一时间只能有一条有效记录」。

```sql
CREATE TABLE room_booking (
  room_id bigint NOT NULL,
  during tstzrange NOT NULL,
  booked_by text NOT NULL,
  PRIMARY KEY (room_id, during WITHOUT OVERLAPS)
);
```

以前这种约束要么靠触发器 + `EXCLUDE` 索引（需要 `btree_gist`），要么靠应用层加锁，性能和正确性都难保证。现在可以下沉到数据库。

同时新增了 `CHECK ... NOT ENFORCED` / 外键 `NOT ENFORCED`，便于把「逻辑约束」先声明出来、逐步补齐数据后再启用。

**对 Java 应用**：

- 实体建模里，时间段字段建议用 `tstzrange`，JDBC 侧可用 `PGobject` 或字符串传入，读取时 `getString` 再解析；ORM 不一定原生支持 range 类型，别硬套。
- 约束冲突会以 SQLException 抛出，应用侧要识别 `23P01`（exclusion/唯一类冲突）与 `23514`（check violation）等 SQLState，做友好提示而不是 500。
- 时间范围使用 `[)` 半开区间，边界闭合规则要在团队内统一，否则「整点开始的会议」会出现无法解释的冲突。

---

## 七、升级路径：Java 团队最该做的五件事

1. **确认驱动版本**：升级 PostgreSQL 18 前先升级 pgjdbc 到支持 18 的版本，回归 `uuid`、`jsonb`、`range`、`RETURNING` 的类型映射。
2. **检查排序规则**：18 对主外键关系的 collation 一致性有更严格要求（确定性排序规则或相同的非确定性排序规则），不一致会导致 `pg_upgrade`/`pg_dump` 恢复失败，先在预发跑一遍。
3. **保留统计信息**：`pg_upgrade` 现在会保留优化器统计，升级后计划漂移会比以前少，但仍建议对核心 SQL 做一次 `EXPLAIN (ANALYZE, BUFFERS)` 基线对比（skip scan、AIO 可能改变计划）。
4. **验证 AIO 环境**：确认容器 seccomp/内核支持哪种 `io_method`，把 `io_workers`、`effective_io_concurrency` 写入基线配置，并监控 `pg_stat_io`。
5. **回归 DDL 与 ORM**：虚拟生成列默认值变化、`RETURNING OLD/NEW`、`NOT ENFORCED` 约束，都可能影响 Flyway 脚本与实体映射；用 Testcontainers 跑一遍完整迁移最省心。

```java
// Testcontainers 里直接跑 PG 18 做回归
@Testcontainers
class Pg18UpgradeIT {
    @Container
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:18")
            .withDatabaseName("demo").withUsername("demo").withPassword("demo");

    @Test
    void uuid_v7_and_virtual_column() throws Exception {
        try (Connection c = DriverManager.getConnection(pg.getJdbcUrl(), "demo", "demo");
             Statement s = c.createStatement()) {
            s.execute("CREATE TABLE t (id uuid PRIMARY KEY DEFAULT uuidv7(), " +
                      "a int, b int, sum int GENERATED ALWAYS AS (a + b))");
            s.execute("INSERT INTO t(a,b) VALUES (1,2)");
            try (ResultSet rs = s.executeQuery("SELECT id, sum FROM t")) {
                assertTrue(rs.next());
                assertNotNull(rs.getObject(1, UUID.class));
                assertEquals(3, rs.getInt(2));
            }
        }
    }
}
```

---

## 八、面试追问

**问：PG 18 的 AIO 能让所有查询变快吗？**
答：不能。它优化的是可并发的读 IO，顺序扫描、bitmap heap scan、VACUUM 等受益；CPU 密集、锁等待、网络往返不是它的战场。而且默认是 `worker` 不是 `io_uring`，要看发行版编译选项与容器限制。

**问：Skip Scan 是不是意味着可以少建索引？**
答：不是。它只是让「前导列没条件」的查询多一条路，代价是可能扫过很多前导列值。高频查询仍应按真实条件建索引，且用 `EXPLAIN (ANALYZE, BUFFERS)` 验证。

**问：uuidv7 一定比 uuidv4 好吗？**
答：对 B-tree 索引局部性更好，但它暴露时间、且需要应用/数据库正确实现。用数据库默认值可以避免多实例时钟问题；用应用生成则要处理时钟漂移和单调性。

**问：虚拟生成列适合建索引、做高频查询吗？**
答：虚拟列不占存储、读时计算，定位是「省空间的计算列」。如果这一列要参与索引、约束或高频访问，直接选 `STORED` 更可控，避免每次读都重复计算；是否可索引以所用版本的行为为准，但选型上不要为了省磁盘牺牲读路径。

---

## 九、总结

PG 18 的升级价值不在「某个参数调一下快 20%」，而在于几个长期痛点的工程化：AIO 让 IO 等待可排队、Skip Scan 让索引少一点浪费、uuidv7 让主键写入更有序、虚拟生成列把计算搬到读侧、`RETURNING OLD/NEW` 省掉一半审计触发器、时态约束把「不能重叠」交给数据库。

对 Java 团队，升级前最贵的不是安装包，而是**回归**：驱动、ORM、迁移脚本、连接池、监控指标。把这五件事列成清单，用 Testcontainers 固化，才算真正把版本升级变成了可控的工程动作。
