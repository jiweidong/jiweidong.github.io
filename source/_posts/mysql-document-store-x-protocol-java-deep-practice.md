---
title: 【MySQL 9】Document Store 与 X Protocol 深度实战：文档模型、X DevAPI Java 与 33060 端口治理
date: 2026-12-29 08:00:00
tags:
  - MySQL
  - Document Store
  - X Protocol
  - X DevAPI
  - Java
  - MySQL Shell
categories:
  - MySQL 实战
author: 东哥
---

# 【MySQL 9】Document Store 与 X Protocol 深度实战

## 前言

如果你在 MySQL 上做「半结构化数据」的存储，大概率会面临同一个选择：

1. 用 `JSON` 列 + 应用层拼 SQL；
2. 引入 MongoDB；
3. 用 MySQL 8 之后自带的 **Document Store**（文档存储），通过 **X Protocol（33060 端口）** 读写。

第三条路经常被忽略，原因很实在：`mysqlsh` 用得少、X Protocol 的资料少、网上教程全是 `db.collection.find()` 三行 demo。但它在两种场景下确实有价值：

- **不想为一个模块引入 MongoDB**，希望 JSON 文档和现有关系表在同一个实例、同一个备份、同一套权限体系里；
- 已经装了 MySQL Shell（很多 DBA 用它做 `util.checkForServerUpgrade()`、`dba.createCluster()`），那么 33060 端口其实已经开着了——只是没人管。

本文讲清楚四件事：

1. Document Store 的**存储真相**（它就是表，而且是特定的表结构）；
2. X Protocol 与 `mysqlsh` 的用法（JS/Python/SQL 三模式）；
3. Java 侧怎么落地——**Connector/J X DevAPI 与 JDBC + JSON 两条路**的取舍；
4. 33060 端口的**运维与安全**，以及它和 SQL 的边界在哪里。

> 与前文的分工：`mysql-json-multi-valued-index-deep-practice.md` 讲「关系表里的 JSON 列怎么建索引」，本文讲「文档存储这一整套 API 与协议」，两者有交集的部分（生成列索引、多值索引）这里只讲它在 Document Store 里的形态。

---

## 一、33060 到底是什么

### 1. X Plugin 与 X Protocol

MySQL 8.0 起内置了 **X Plugin**，它监听 33060（默认），提供 **X Protocol**。和 3306 的文本协议对比：

| 维度 | 3306（经典协议） | 33060（X Protocol） |
|---|---|---|
| 编码 | 二进制协议 + 文本 command phase | protobuf 消息 |
| 语义 | SQL 文本 | CRUD 操作 + SQL（可混用） |
| 结果集 | 按列返回行 | 文档（JSON）+ 关系行 |
| 认证 | `mysql_native_password` / `caching_sha2_password` | 同名认证插件，但握手在 capability 阶段协商 |
| 事务 | `BEGIN`/`COMMIT` | `session.startTransaction()`，同连接内可与 SQL 混用 |
| 复用 | 通常短连接/连接池 | 长连接，多路复用（multiplexing） |
| 默认端口 | 3306 | 33060（socket: `/tmp/mysqlx.sock`） |
| 典型客户端 | JDBC/ODBC/各类 ORM | MySQL Shell、Connector/J 的 X DevAPI、Connector/Node.js 等 |

几个关键参数（`SHOW VARIABLES LIKE 'mysqlx%'` 可以确认）：

```text
mysqlx                      = ON
mysqlx_port                 = 33060
mysqlx_bind_address         = *
mysqlx_socket               = /tmp/mysqlx.sock
mysqlx_max_connections      = 100
mysqlx_min_worker_threads   = 1
mysqlx_connect_timeout      = 30
```

> 命名上容易误解：`mysqlx` 是「开关」，`mysqlx_port` 是端口。要彻底关闭 X Plugin，用 `mysqlx=OFF`（或启动参数 `--mysqlx=0`）。容器/托管数据库（RDS、MGR 集群）常常默认关闭或只开 3306，这一点在排查「连不上 33060」时先确认。

### 2. 握手：capability 协商

X Protocol 的连接分两段：

1. **Capabilities negotiation**：客户端与插件协商能力（认证方式、TLS、连接属性、协议压缩等）；
2. **Authenticate**：按协商结果执行认证。

这带来几个实践结论：

- **TLS 是协议级能力**，而不是「连上之后再升级」，所以 `ssl-mode` 必须在连接 URI 里给出，服务端证书不对时是握手阶段就失败；
- 老客户端不一定支持新能力，升级服务端后要验证老 Driver 的兼容性；
- 客户端可以上报连接属性（application name、client library 等），服务端可通过 `performance_schema` 的会话属性看到——这点比 3306 好做审计。

---

## 二、Document Store 的存储真相

### 1. 每个 collection 就是一张表

执行 `db.createCollection('products')` 之后，MySQL 里真实发生的事情类似：

```sql
CREATE TABLE shop.products (
  `doc` JSON DEFAULT NULL,
  `_id` VARCHAR(32) GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(`doc`, '$._id'))) STORED,
  PRIMARY KEY (`_id`)
) ENGINE=InnoDB;
```

（不同版本的生成列类型/是否 `NOT NULL` 略有差异，以 `SHOW CREATE TABLE shop.products` 为准，但结构一定长这样：**一个 `doc` JSON 列 + 一个从 `doc->_id` 计算出来的 `_id` 主键**。）

由此可以推出几个非常重要的结论：

| 结论 | 说明 |
|---|---|
| 它**不是**新的存储引擎 | 就是 InnoDB 表，备份、复制、Clone、TDE、审计全部照常生效 |
| `_id` 是**主键**，且是**随机字符串** | 默认 id 类似 UUID/十六进制串，写入是随机顺序 → 页分裂、写放大（和「UUID 主键」的老问题一样） |
| 文档的更新是**行级**的 | 改一个字段也要写整行的 JSON（是否触发「部分更新」优化见下） |
| 可以用 SQL 直接查 | `SELECT doc->>'$.name' FROM shop.products;` 完全合法 |
| 可以在同一事务里混用 SQL 与 CRUD | 同一 session 内 `session.sql("...")` 与 collection 操作可共享事务 |

### 2. `_id` 的语义

- 不指定 `_id` 时，客户端/服务端会生成一个 32 位十六进制串（Shell/Connector 默认在客户端补）；
- 显式指定 `_id` 时，它就写进 `doc->'$._id'`，并落到主键；
- `_id` 一旦写入不可修改（要改只能删+插）；
- 因为它是主键，**`_id` 的设计直接决定写入性能**。如果想顺序写，可以自己生成有序 id（例如时间戳前缀 + 序列），代价是暴露了 id 的单调性。

### 3. 文档的部分更新

MySQL 的 JSON 二进制格式支持**部分更新**（partial update）：只把被修改的字段写回、只写对应的 binlog（行格式 `MINIMAL`/`NOBLOB` 时）。但要注意：

- 这个优化主要对 SQL 的 `JSON_SET` / `JSON_REPLACE` 一类原地函数生效；
- X DevAPI 的 `collection.modify(...).set(...).patch(...)` 语义上是「服务端对文档做合并再写回」，能否吃到部分更新优化，要看版本与具体写法；
- **要验证**：用 `performance_schema`/`binlog` 的 row event 大小对比「改一个字段」与「整文档替换」的写入量。

实践建议：**单个文档不要写太大**（几十 KB 以内），大文档的更新代价与 binlog 放大都很明显。

### 4. 索引：Document Store 的索引就是「生成列 + 索引」

`collection.createIndex('idx_name', { fields: [{ field: '$.name', type: 'TEXT', required: true }] })` 的本质是：

```sql
ALTER TABLE shop.products
  ADD COLUMN `_name` VARCHAR(255) GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(doc, '$.name'))) STORED,
  ADD INDEX `idx_name` (`_name`);
```

（具体生成列的列名/类型由 Shell 决定，`SHOW CREATE TABLE` 可以看到，通常是 `_` 前缀。）

几个要点：

- **字段类型**决定索引效率：字符串用 `TEXT`（映射到带前缀的 `VARCHAR`）、数值用 `INT`/`UINT`/`DOUBLE`/`DECIMAL`、时间用 `DATE`/`DATETIME`；
- **数组字段**会映射到**多值索引**（MySQL 8.0.17+），一个文档可以产出多条索引记录；
- `required: true` 表示「该字段必须存在且类型正确」，否则建索引失败——这是文档模型里少有的「schema 约束」手段；
- **索引不会自动创建**，JSON 里的字段如果没有对应生成列，查询就是全表扫（和「JSON 列直接查」一样）。

### 5. 什么时候不该用

| 场景 | 建议 |
|---|---|
| 需要多字段 JOIN、复杂聚合 | 回 SQL（`JSON_TABLE` 或直接建关系表） |
| 需要严格的 schema 约束、外键 | 关系表 |
| 需要分片、副本集语义、聚合管道 | MongoDB（MySQL 的分片要自己上 Cluster/ShardingSphere） |
| 写入热点是「同一个文档高频改一个字段」 | 拆表/拆列，避免大 JSON 行反复写 |
| 团队没有 Shell 运维经验、只允许开 3306 | 别引入 |

**一句话选型**：如果你的文档和关系数据要在同一个事务、同一个备份、同一套权限里，且查询模式以「按 `_id` 或少量字段取整文档」为主，Document Store 是合理的；如果查询模式是分析型的，别用。

---

## 三、mysqlsh 实操：三模式与常用 API

### 1. 连接

```bash
# X Protocol（33060）
mysqlsh --mysqlx -h 127.0.0.1 -P 33060 -u app -p --ssl-mode=REQUIRED

# 或者 URI 形式
mysqlsh "mysqlx://app@127.0.0.1:33060/shop?ssl-mode=REQUIRED"

# 经典协议（3306），用 SQL 模式跑 SQL
mysqlsh --sql -h 127.0.0.1 -P 3306 -u app -p
```

进入之后可以在三种语言模式间切换：

```text
MySQL > \js    切到 JavaScript
MySQL > \py    切到 Python
MySQL > \sql   切到 SQL
MySQL > \?     帮助
```

### 2. JS 模式下的 CRUD

```javascript
const db = session.getSchema('shop');

// 建集合（幂等：已存在会报错，需要先存在性判断）
if (!db.getCollectionAsTable) { /* 略 */ }
const products = db.createCollection('products');

products.add({
  _id: 'p-1001',
  name: '机械键盘',
  price: 399.00,
  tags: ['electronics', 'keyboard'],
  attrs: { switch: 'red', layout: '87' }
}).execute();

products.find('name like :kw and price < :max')
        .bind('kw', '%键盘%')
        .bind('max', 500)
        .sort('price desc')
        .limit(10)
        .execute();

products.modify('_id = :id')
        .set('$.price', 429.00)
        .execute();

products.remove('_id = :id').bind('id', 'p-1001').execute();
```

### 3. 建索引

```javascript
products.createIndex('idx_price', {
  fields: [{ field: '$.price', type: 'DOUBLE', required: true }]
});

products.createIndex('idx_tags', {
  fields: [{ field: '$.tags[*]', type: 'TEXT' }]
});
```

第二段是**数组字段的多值索引**。注意 `$.tags[*]` 这种写法是 Document Store 专用语法，落到 SQL 上就是 `CAST(... AS CHAR(n) ARRAY)` 的多值索引。

### 4. 用 SQL 看文档

```sql
-- 文档就是 JSON 列，直接查
SELECT _id, doc->>'$.name' AS name, doc->'$.tags' AS tags
FROM shop.products
WHERE doc->>'$.price' < 500
LIMIT 5;

-- 文档转关系行（JSON_TABLE）
SELECT jt.*
FROM shop.products p,
     JSON_TABLE(p.doc, '$.tags[*]' COLUMNS (tag VARCHAR(64) PATH '$')) jt
WHERE p._id = 'p-1001';
```

### 5. Shell 里还有别的

`mysqlsh` 不只是文档客户端，它还有：

- `util.checkForServerUpgrade()`：升级前检查（8.0 → 8.4/9.x 的必做项）；
- `dba.createCluster()` / `dba.addInstance()`：InnoDB Cluster（AdminAPI）——**这是 33060 被大规模使用的另一个原因**，集群管理 API 走的就是 X Protocol；
- `util.importJson()` / `util.exportTable()`：数据导入导出。

> 也就是说：**即使你不用 Document Store，只要用了 MySQL Shell 的 AdminAPI 管集群，33060 就是生产关键端口**，必须纳入监控/白名单/安全评估。

---

## 四、Java 侧落地：两条路，别混着走

### 路线 A：Connector/J 的 X DevAPI（`com.mysql.cj.xdevapi`）

```java
// Gradle: implementation 'com.mysql:mysql-connector-j:8.4.0'
import com.mysql.cj.xdevapi.*;

public class DocStoreDemo {
    public static void main(String[] args) {
        String uri = "mysqlx://app:secret@127.0.0.1:33060/shop?ssl-mode=REQUIRED";
        try (Session session = new SessionFactory().getSession(uri)) {
            Schema schema = session.getSchema();
            Collection products = schema.getCollection("products");

            DbDoc doc = new DbDocImpl()
                    .add("_id", "p-1002")
                    .add("name", "人体工学椅")
                    .add("price", 1299.00)
                    .add("tags", new JsonArray().add("furniture"));
            products.add(doc).execute();

            products.find("price < :max")
                    .bind("max", 2000)
                    .sort("price desc")
                    .limit(5)
                    .execute()
                    .forEach(r -> System.out.println(r.toString()));

            // 事务
            session.startTransaction();
            products.modify("_id = :id").bind("id", "p-1002")
                    .set("$.price", 1199.00).execute();
            session.commit();
        }
    }
}
```

必须知道的几个坑：

| 坑 | 说明 |
|---|---|
| **没有内置连接池** | JDK 里的 `SessionFactory` 是「建会话」，X DevAPI 在 Connector/J 里不像 JDBC 那样有 `DataSource` 池；高并发必须自己池化（或用 `SessionFactory` 复用 + 每请求一个 session） |
| Session **不是线程安全** | 一个 session 一个线程用；`DbDoc`/`Collection` 也别跨线程共享 |
| 连接数上限 | 服务端 `mysqlx_max_connections` 默认 100，几百个并发的应用一压就爆；要调参数 + 池化 |
| URI 参数 | `ssl-mode`、`connect-timeout`、`socket` 等都在 URI query 里；写错不会报错，会「静默降级」 |
| 版本风险 | 8.0 系列的 `xdevapi` 包是确定可用的；如果你已升级到 Connector/J 9.x，**先确认依赖里 `com.mysql.cj.xdevapi` 这个包还在、API 没变**，再决定是否采用 |
| API 风格 | 链式 + `bind`，和 JDBC 的 `PreparedStatement` 完全不同，团队要培训 |

**适合**：应用就是「文档 CRUD」、需要 `DbDoc` 对象模型、团队接受 X DevAPI 风格。

### 路线 B：JDBC + JSON 列（推荐大多数 Java 团队）

先用 SQL 把 collection 建出来（或直接建表），然后用熟悉的 `JdbcTemplate` 读写 JSON：

```sql
CREATE TABLE shop.products (
  doc JSON NOT NULL,
  _id VARCHAR(32) GENERATED ALWAYS AS (doc->>'$._id') STORED PRIMARY KEY,
  _price DOUBLE GENERATED ALWAYS AS (doc->>'$.price') STORED,
  KEY idx_price (_price)
);
```

```java
@Repository
@RequiredArgsConstructor
public class ProductRepository {

    private final JdbcTemplate jdbc;
    private final ObjectMapper mapper;

    public void upsert(Product p) {
        String json;
        try {
            json = mapper.writeValueAsString(p);
        } catch (JsonProcessingException e) {
            throw new IllegalArgumentException(e);
        }
        jdbc.update("""
            INSERT INTO shop.products(doc) VALUES (CAST(? AS JSON))
            ON DUPLICATE KEY UPDATE doc = VALUES(doc)
            """, json);
    }

    public Optional<Product> findById(String id) {
        return jdbc.query("SELECT doc FROM shop.products WHERE _id = ?",
                (rs, i) -> {
                    try {
                        return mapper.readValue(rs.getString(1), Product.class);
                    } catch (Exception e) {
                        throw new IllegalStateException(e);
                    }
                }, id).stream().findFirst();
    }

    public List<Product> findCheap(double maxPrice, int limit) {
        return jdbc.query("""
            SELECT doc FROM shop.products
            WHERE _price < ? ORDER BY _price ASC LIMIT ?
            """, (rs, i) -> {
                try {
                    return mapper.readValue(rs.getString(1), Product.class);
                } catch (Exception e) {
                    throw new IllegalStateException(e);
                }
            }, maxPrice, limit);
    }
}
```

**为什么我更推荐路线 B 给传统 Java 团队**：

| 维度 | X DevAPI | JDBC + JSON |
|---|---|---|
| 连接池 | 无（自己池化） | HikariCP 直接可用 |
| 事务/审计/慢日志 | X 协议链路，观测手段少 | 3006 全链路，慢日志/审计/`performance_schema` 全覆盖 |
| SQL 能力 | CRUD + 少量 SQL 混用 | 任意 SQL、`JSON_TABLE`、窗口函数、JOIN |
| MyBatis/JPA 生态 | 无 | 完整 |
| 团队熟悉度 | 低 | 高 |
| 文档 API | 原生 `DbDoc`、`Collection` | 自己封装 |
| 迁移成本 | 一旦用了要改代码 | 可回退到普通关系表 |
| 版本风险 | 9.x 需确认包 | 无 |

**结论**：把 Document Store 当作「JSON 列的语法糖」，用 JDBC 落地，是成本最低、可观测性最好、未来可回退的选择。只有当你确实需要 `mysqlsh`/X Protocol 的 CRUD 语义（例如多个语言共享一套客户端、或需要与 AdminAPI 共处）时，才上 X DevAPI。

### 路线 C：自建 HTTP 网关？不推荐

有团队会在 Java 服务里封装一层「文档 API」给其它语言用。这样做会引入一个瓶颈和一层运维成本，除非有成百上千个客户端要统一接入，否则没必要。

---

## 五、33060 端口的治理清单

这是本文最想强调的部分：**大多数团队开了 33060，但完全没管它。**

### 1. 网络暴露

- 安全组/防火墙/NetworkPolicy 是否也放行了 33060？
- 生产实例只应在内网开放；不要把 33060 暴露到公网「因为客户端要连」；
- 多租户/多应用共用实例时，用 `mysqlx_bind_address` 绑定到指定网卡（而不是默认 `*`）。

### 2. 认证与 TLS

- 账号体系复用，但要注意 `caching_sha2_password` 在 X 协议下的认证路径；老 Driver 可能只支持 `mysql_native_password`，要评估弱认证风险；
- **强制 TLS**：`ssl-mode=REQUIRED`（如果要校验服务端证书，用 `VERIFY_CA` / `VERIFY_IDENTITY` 并配 `ssl-ca`）；
- 证书轮换：X Plugin 用 `mysqlx_ssl_*` 参数，和 3306 的证书是两套配置，别只换一套。

### 3. 连接数与线程

```text
mysqlx_max_connections = 100      # 默认偏小，高并发应用要调
mysqlx_min_worker_threads = 1      # 低配实例别调太大
```

监控（X Plugin 有自己的状态变量，`SHOW GLOBAL STATUS LIKE 'Mysqlx%'`）：

```sql
SHOW GLOBAL STATUS LIKE 'Mysqlx%';
-- 关注连接接受/拒绝、字节收发、CRUD 操作数等
```

Java 侧的连接池 sizing：

```text
X DevAPI 单连接成本 ≈ (socket buffer + protobuf 解码缓冲 + 会话内存)
并发 session 数 ≈ QPS × 平均 RT(秒)
例：QPS 200，RT 50ms → 约 10 个并发会话（留 2x 余量 = 20）
```

但注意 **multiplexing**：X Protocol 支持在单连接上复用多个逻辑会话/请求，所以「连接数」和「会话数」不是 1:1，具体取决于客户端实现；实际压测为准。

### 4. 备份与复制

- Document Store 的表是普通 InnoDB 表：`mysqldump`、Clone、XtraBackup、TDE 全部适用；
- 但 **binlog 行事件是整行 JSON**：更新一个字段可能产生「整份文档」的 binlog，写放大要考虑进去；
- `_id` 是随机主键 → 复制到从库后同样有页分裂问题，备库写入压力可能比主库更集中（尤其是并行复制时）。

### 5. 监控与排查

```sql
-- 1) 谁在用 X 协议
SELECT * FROM performance_schema.socket_instances WHERE PORT = 33060;

-- 2) 一般连接状态
SHOW PROCESSLIST;  -- X 会话一般能看到，但协议信息以状态变量为准

-- 3) 错误日志里的 X Plugin 报错关键字
--   "X Plugin"、mysqlx、33060
```

**排查顺序**：端口是否监听（`ss -ltnp | grep 33060`）→ 防火墙/安全组 → 账号是否允许从该 host 登录 → TLS 配置 → 连接数是否打满。

---

## 六、事务与 SQL 的边界

很多人以为「Document Store 是独立的存储」，其实它和 SQL 共享同一套 InnoDB：

```javascript
session.startTransaction();
session.sql("UPDATE shop.orders SET status='paid' WHERE id=1").execute();
session.getSchema('shop').getCollection('events')
       .add({ _id: 'e-1', type: 'ORDER_PAID' }).execute();
session.commit();
```

**同一 session 内 SQL 与 CRUD 可以在同一个事务里提交/回滚**，这是 Document Store 相比 MongoDB 的一个优势（与关系数据强一致）。

但要注意：

- **跨连接**（JDBC 的另一个连接）不共享事务；
- X Protocol 的 CRUD 没有 `SELECT ... FOR UPDATE` 这种锁语义，也没有复杂的 JOIN 下推；
- 事务隔离级别、锁等待、死锁排查，全部回到 InnoDB 那套（这也是它比 MongoDB 更「可诊断」的地方）。

---

## 七、性能与容量：几个必须算的账

### 1. `_id` 随机主键的代价

假设文档 2KB，每天写入 500 万条：

```text
随机主键（UUID 风格）
  → InnoDB 聚簇索引随机插入
  → 页分裂导致平均填充率 60%~70%
  → 同样的数据量，索引体积约多 1.5 倍
  → 写入 IOPS 高于顺序主键（但比自增主键稳定）
```

**对策**：如果写入量很大，用「时间前缀 + 序列」的有序 `_id`，或者把 `_id` 之外的业务主键单独建唯一索引（但主键仍然是随机 `_id`，收益有限）。真正要做的时候，建议先做基准测试，不要凭感觉换主键。

### 2. 单文档大小

- 大文档（> 100KB）的更新 = 整行 JSON 重写 + binlog 放大；
- 读取时整文档反序列化，网络与 CPU 都要钱；
- 建议：**文档控制在 10~50KB**，超大的拆成「主文档 + 子集合」。

### 3. 索引与查询

- 没有生成列索引的字段 → 全表扫；
- `doc->>'$.x'` 这类表达式在 `WHERE` 里，如果 `$.x` 没有生成列索引，优化器没法用索引；
- `$` 里的路径要固定，别用「名称动态」的 key（那会变成 schema 漂移）。

### 4. 基准测试建议

```sql
-- 对比：整文档替换 vs JSON_SET 局部更新
UPDATE shop.products SET doc = JSON_SET(doc, '$.price', 429.0) WHERE _id = 'p-1001';
UPDATE shop.products SET doc = '{"_id":"p-1001", ... }' WHERE _id = 'p-1001';
```

对比 `binlog` 的 Row_event 大小、`performance_schema` 的写 IO、以及 `innodb_metrics` 的 `compress_pages_*` 变化，才能知道你的版本是否真的吃到了部分更新。

---

## 八、面试追问

**Q1：Document Store 的 collection 在底层是什么？**
答：是一张 InnoDB 表：`doc JSON` 列 + 从 `doc->>'$._id'` 计算出来的 `_id` 生成列（主键）。所以备份/复制/TDE/审计都按普通表处理，但 `_id` 是随机字符串主键，写入有页分裂代价。

**Q2：X Protocol 和 JDBC 的 3306 协议有什么区别？**
答：3306 是经典的文本 command phase 协议，以 SQL 为中心；33060 是 X Plugin 提供的 protobuf 协议，原生支持 CRUD（文档模型），也支持 SQL 混用，握手阶段做 capability 协商（认证、TLS、属性、压缩等）。

**Q3：为什么给文档字段建索引之后，查询还是不走索引？**
答：Document Store 的索引本质是「生成列 + 索引」，索引列是 `JSON_UNQUOTE(JSON_EXTRACT(doc, '$.field'))`。如果你的查询写法/路径和生成列表达式不一致（大小写、路径不同、类型转换），或者字段是数组但没建多值索引，就用不上。

**Q4：33060 端口为什么容易被忽略？**
答：因为它不是 JDBC 的默认端口，应用连的是 3306；但 `mysqlsh` 的 AdminAPI（InnoDB Cluster）和 Document Store 都走 33060。很多团队在用 Shell 管集群，却忘了它同时暴露了一个协议端点，安全组/监控/连接数都没覆盖。

**Q5：Java 团队应该用 X DevAPI 还是 JDBC + JSON？**
答：绝大多数用 JDBC + JSON：连接池、事务、慢日志、审计、`performance_schema` 全都现成，可回退、可观测。X DevAPI 适合「文档 CRUD 为主 + 需要多语言共享客户端」的场景，但要自己解决连接池和 9.x 版本兼容问题。

**Q6：Document Store 和 MongoDB 怎么选？**
答：如果数据要和关系表在同一事务、同一备份、同一权限体系里，且查询以取整文档为主 → Document Store；如果需要分片、聚合管道、副本集语义、丰富的二级索引 → MongoDB。MySQL 的优势是「一致性与运维统一」，劣势是「文档模型能力与水平扩展」。

---

## 结语

Document Store 的价值，不在于「MySQL 也能存 JSON」，而在于**它把文档模型映射回了 InnoDB**：事务、备份、复制、审计、TDE 一条都不少。代价也很清楚：`_id` 随机主键、JSON 大字段写入放大、缺少文档数据库的聚合能力。

工程上的正确姿势是：**把它当成「JSON 列的封装」，用 JDBC 落地，索引显式建，`_id` 别乱用，33060 端口当成生产资产来管**。`mysqlsh` 的 AdminAPI 才是 33060 真正不可替代的地方——这一点，很多 Java 团队是在集群出故障、需要切主时才发现的。

下一篇回到 AI：评测集与人工标注平台——**没有可用的评测集，一切「模型升级」都是玄学。**
