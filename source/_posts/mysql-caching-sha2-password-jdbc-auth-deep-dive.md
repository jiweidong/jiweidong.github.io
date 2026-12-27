---
title: 【MySQL 安全】认证协议与 JDBC 深度解析：caching_sha2_password 的 fast auth、RSA 公钥交换与 8.4 之后怎么配
date: 2026-12-27 08:05:00
tags:
  - MySQL
  - 认证
  - caching_sha2_password
  - JDBC
  - 安全
  - Java
categories:
  - MySQL
author: 东哥
---

# 【MySQL 安全】认证协议与 JDBC 深度解析

## 前言

Java 同学升级驱动/升级 MySQL 时撞过的报错，大概率是这三句之一：

```
java.sql.SQLNonTransientConnectionException: Public Key Retrieval is not allowed
java.sql.SQLException: Authentication plugin 'caching_sha2_password' cannot be loaded
java.sql.SQLException: Client does not support authentication protocol requested by server
```

然后网上搜到的答案通常是「在 JDBC URL 后面加 `allowPublicKeyRetrieval=true`」。加完确实能连上——但**这三个报错的原因完全不同**，而那个参数本身是一个安全开关。

这篇文章把 MySQL 客户端认证协议从头讲一遍：

1. `mysql_native_password` 与 `caching_sha2_password` 的握手差异；
2. fast auth 为什么快、cache 存在哪、什么会失效；
3. 完整认证那一步到底在干什么，为什么需要 RSA 公钥或 TLS；
4. JDBC 的几个参数（`allowPublicKeyRetrieval`、`serverRSAPublicKeyFile`、`sslMode`）各自解决什么问题、代价是什么；
5. 8.4 LTS 弃用 `mysql_native_password` 后的迁移路径与连接池行为。

> 与既有 `mysql-8.4-lts-upgrade-deep-dive.md` 的分工：那篇讲兼容性全景（字符集、连接器版本、默认插件被关）；本篇只钻「认证协议 + JDBC 落地」这一条线。

---

## 一、三种认证插件，先看对比

| 插件 | 密码存法 | 传输 | 服务端缓存 | 现状 |
|---|---|---|---|---|
| `mysql_native_password` | SHA1(SHA1(pw))，20 字节 | 挑战应答，无加密传输密码 | 无（每连接完整握手） | 8.0 默认已不是它，8.4 默认关闭，9.x 移除 |
| `caching_sha2_password` | SHA256(pw)（32 字节） | fast auth 用摘要应答；完整认证用 TLS 或 RSA 加密密码 | 有（内存 SHA2 cache） | 8.0 起默认 |
| `sha256_password` | SHA256(pw) | 必须 TLS 或 RSA | 无 | 8.0 已弃用 |

### 1.1 mysql_native_password 的弱点

```
scramble = SHA1(password) XOR SHA1(nonce || SHA1(SHA1(password)))
```

密码没有明文传输，sunny day 没问题。问题在于**它只有一个 SHA1 轮次，且服务端只要存 20 字节**：

- SHA1 已破，拿到 `mysql.user` 里的哈希后，离线爆破成本极低；
- 无法清晰支持更强的摘要/将来换算法；
- `authentication_string` 里是 `*` 开头的 40 位十六进制，明文暴露在备份里就等于给了一本可暴力破解的字典。

### 1.2 caching_sha2_password 的两个阶段

它的设计目标是：**平时快，必要时安全**。

```
客户端                        服务端
  |  ---- 1. 问候 + nonce ----->  |
  |  <--- 2. cache: fast/full -- |
  |                              |
  |  [fast auth]                 |
  |  ---- 3. SHA256 应答 -------> |  命中 sha2 cache → OK，包结束
  |                              |
  |  [full auth]                 |
  |  ---- 4. 请求公钥/用TLS -----> |
  |  <--- 5. 公钥（RSA） -------- |
  |  ---- 6. RSA(pw XOR nonce) -> |  写入 sha2 cache
```

关键细节：

- **`fast auth` 用的是缓存**：服务端在内存里维护 `sha2_cache`，键是 `用户名@主机 + 密码哈希`；第一次成功认证后才写入；
- **重启、`FLUSH PRIVILEGES`、修改密码、`ALTER USER` 都会清空 cache** → 之后每个新连接都走完整认证；
- **完整认证必须保护密码**：要么走 TLS（`sslMode=REQUIRED` 及以上），要么用服务端 RSA 公钥加密后传输；
- cache 只影响"握手步骤多不多"，**不影响密码哈希本身**（哈希始终是 SHA256）。

### 1.3 所以那三个报错的真正原因

| 报错 | 真正的原因 |
|---|---|
| `Public Key Retrieval is not allowed` | 走了完整认证，需要服务端 RSA 公钥，但 JDBC 默认不允许去服务端取公钥 |
| `Authentication plugin 'caching_sha2_password' cannot be loaded` | 驱动太老（Connector/J 5.1.x 不认识这个插件） |
| `Client does not support authentication protocol` | 驱动/客户端版本过老，连 4.1 之前的握手都认不出来 |

---

## 二、JDBC 参数：每个都对应一个具体动作

### 2.1 参数对照表

| 参数 | 默认 | 何时需要 | 代价 |
|---|---|---|---|
| `allowPublicKeyRetrieval=true` | false | 无 TLS 且走完整认证 | **可被中间人替换公钥**，只在可信内网 + 短切换期使用 |
| `serverRSAPublicKeyFile=/path/key.pub` | 无 | 无 TLS，但想固定公钥 | 需要分发/轮换公钥文件，公钥变了要重启应用 |
| `sslMode=DISABLED` | PREFERRED（8.0 起？见下） | 明确必须明文 | 完整认证只能靠 RSA 公钥，安全性下降 |
| `sslMode=REQUIRED` | 不验证证书 | 绝大多数生产建议起点 | 仍可能被 MITM（只加密不验身份） |
| `sslMode=VERIFY_CA` / `VERIFY_IDENTITY` | 需 `trustCertificateKeyStoreUrl` | 需要真正防 MITM | 证书轮换、主机名匹配要配好 |
| `useSSL` | true | 老参数，和 `sslMode` 混用会打架 | 以 `sslMode` 为准 |

> `sslMode` 的默认值随 Connector/J 版本变化（8.x 是 `PREFERRED`）。**不要依赖默认值**，生产显式写出来。

### 2.2 「加了 `allowPublicKeyRetrieval=true` 就好了」为什么危险

这个参数的含义是：**允许客户端向服务端要 RSA 公钥，并用它加密密码**。但客户端默认不验证这个公钥的身份（除非你给了 `serverRSAPublicKeyFile`）。中间人可以：

```
客户端 --请求公钥--> [中间人] --请求公钥--> 服务端
客户端 <--攻击者公钥-- [中间人] <--服务端公钥--
客户端 --RSA(密码)--> [中间人] --解密，拿到明文密码--  转发给服务端
```

**所以这个参数只适合"内网 + 无 TLS 且短时间内无法上 TLS"的过渡场景**，且要配合最小权限账号。长期方案是 `sslMode=REQUIRED` 起步，能上 `VERIFY_CA` 更好。

### 2.3 一个容易忽略的点：连接建立时认证做几次

HikariCP 建连流程：`DriverManager`/`MySQLDataSource.getConnection()` → TCP 握手 → 认证 → `SET NAMES`/`SET autocommit` 等会话初始化。**认证的 RSA 解密发生在服务端**，成本不高但也不是零，而且**每个物理连接都要一次**。

连接池的意义在这里体现：`maximumPoolSize=20` 时稳态只认证 20 次；但**如果连接泄漏导致频繁新建**（或 `maxLifetime` 太短、`testOnBorrow` 触发重建），认证次数会线性放大。把两个指标放在一起看：

- `HikariPool-1.connections.created` / `connections.acquired` 比值；
- 服务端 `Threads_connected` 曲线与 `Aborted_connects`。

`Aborted_connects` 上涨常见于：认证失败、连接超时、max_connections 满、权限库不可读。

---

## 三、8.4 之后：mysql_native_password 被关掉

8.4 LTS 的变更点（简化）：

- `mysql_native_password` 插件**默认不加载**（`--mysql-native-password=OFF`），需要时显式开启；
- 已有账户若仍用该插件，**服务端不会自动迁移**，连接会失败（错误码 `2061` 前驱的 `Authentication requires secure connection` 或直接认证失败）。

### 3.1 迁移前先盘点

```sql
-- 谁还在用老插件
SELECT user, host, plugin
FROM mysql.user
WHERE plugin <> 'caching_sha2_password';

-- 8.0 里 mysql.user 是视图，不能直接 UPDATE；只能 ALTER USER
```

### 3.2 五种账户的迁移写法

```sql
-- 1) 普通用户：改插件并重置密码（必须带 BY，否则哈希可能失效）
ALTER USER 'app'@'10.0.%' IDENTIFIED WITH caching_sha2_password BY 'StrongPass#2026';

-- 2) 只改插件、保留原哈希（不推荐，很多场景会报错）
-- ALTER USER 'app'@'10.0.%' IDENTIFIED WITH caching_sha2_password;

-- 3) 双协议过渡：同一个用户只允许一个插件，
--    所以过渡期只能新建一个同权限账号，或者先在客户端侧升级
CREATE USER 'app_new'@'10.0.%' IDENTIFIED WITH caching_sha2_password BY 'StrongPass#2026';
GRANT SELECT, INSERT, UPDATE, DELETE ON app_db.* TO 'app_new'@'10.0.%';

-- 4) 复制账号（最好用 caching_sha2_password；如用旧工具需临时开启 native）
ALTER USER 'repl'@'10.0.%' IDENTIFIED WITH caching_sha2_password BY '***';
GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'repl'@'10.0.%';

-- 5) 检查是否有空密码账户（8.4 会告警/失败）
SELECT user, host FROM mysql.user WHERE authentication_string = '';
```

### 3.3 迁移五步

| 步骤 | 动作 | 验收 |
|---|---|---|
| 1 盘点 | 查 `mysql.user.plugin`，查应用侧驱动版本（Connector/J < 8.0.4 必须升级） | 清单无未知账号 |
| 2 建影子账号 | 新建 `caching_sha2_password` 账号同权限 | 应用能用影子账号连上 |
| 3 灰度 | 一个实例/一组 Pod 切影子账号 | `Aborted_connects` 不涨，P99 建连时间不退化 |
| 4 切换 | 改主账号插件（或改连接串） | 连上后 `SELECT plugin FROM mysql.user` 复核 |
| 5 回滚预案 | 临时 `--mysql-native-password=ON` 重启（可回滚窗口很短）+ 保留影子账号 | 回滚演练过一次 |

### 3.4 有个坑：`ALTER USER ... IDENTIFIED WITH ...` 不带 `BY`

8.0 里不带 `BY` 的 `ALTER USER ... IDENTIFIED WITH plugin` 会把 `authentication_string` 置空或保持旧哈希形态，行为在不同小版本里不完全一致。**生产里一律带 `BY` 重设密码**，顺手把弱密码一轮清掉。

---

## 四、Java 落地代码

### 4.1 数据源配置

```java
@Configuration
public class MySqlDataSourceConfig {

    @Bean
    HikariDataSource dataSource(Environment env) {
        HikariConfig cfg = new HikariConfig();
        // 生产: 只写 jdbc:mysql://host:3306/app_db
        // 参数通过 dataSourceProperties 传，避免 URL 拼接转义出错
        cfg.setJdbcUrl("jdbc:mysql://db.prod:3306/app_db");
        cfg.setUsername("app");
        cfg.setPassword(env.getRequiredProperty("db.password"));

        // 显式走 TLS，且校验证书（需要 truststore）
        cfg.addDataSourceProperty("sslMode", "VERIFY_CA");
        cfg.addDataSourceProperty("trustCertificateKeyStoreUrl",
                "file:/etc/app/tls/mysql-truststore.p12");
        cfg.addDataSourceProperty("trustCertificateKeyStoreType", "PKCS12");
        cfg.addDataSourceProperty("trustCertificateKeyStorePassword",
                env.getRequiredProperty("db.truststore.password"));

        cfg.addDataSourceProperty("characterEncoding", "utf8mb4");
        cfg.addDataSourceProperty("connectionTimeZone", "Asia/Shanghai");
        cfg.addDataSourceProperty("forceConnectionTimeZoneToSession", "true");

        cfg.setMaximumPoolSize(20);
        cfg.setMinimumIdle(5);
        cfg.setConnectionTimeout(2_000);
        cfg.setMaxLifetime(1_800_000);
        cfg.setKeepaliveTime(120_000);
        return new HikariDataSource(cfg);
    }
}
```

### 4.2 启动自检：把「连不上」的原因在启动期就说清楚

```java
@Component
@RequiredArgsConstructor
public class DbAuthSelfCheck implements ApplicationRunner {

    private final JdbcTemplate jdbc;
    private static final Logger log = LoggerFactory.getLogger(DbAuthSelfCheck.class);

    @Override
    public void run(ApplicationArguments args) {
        try {
            String tls = jdbc.queryForObject(
                    "SHOW SESSION STATUS LIKE 'Ssl_cipher'", (rs, i) -> rs.getString(2));
            String user = jdbc.queryForObject("SELECT CURRENT_USER()", String.class);

            log.info("mysql connected: user={}, tls_cipher={}", user,
                    tls == null || tls.isEmpty() ? "NONE" : tls);
            if (tls == null || tls.isEmpty()) {
                log.warn("MySQL 连接未加密：caching_sha2_password 的完整认证将依赖 RSA 公钥交换，"
                        + "存在被中间人替换公钥的风险");
            }
        } catch (DataAccessException e) {
            Throwable root = rootCause(e);
            String msg = String.valueOf(root.getMessage());
            if (msg.contains("Public Key Retrieval is not allowed")) {
                log.error("认证需要服务端 RSA 公钥但被禁止：请改用 TLS（sslMode=REQUIRED 起），"
                        + "或仅在可信内网临时加 allowPublicKeyRetrieval=true");
            } else if (msg.contains("cannot be loaded")) {
                log.error("客户端不认识 caching_sha2_password：升级 mysql-connector-j 到 8.x/9.x");
            } else if (root instanceof SQLException sql && sql.getErrorCode() == 1045) {
                log.error("账号或密码错误/来源 host 不在授权范围，检查 'user'@'host' 是否匹配");
            }
            throw e;
        }
    }

    private Throwable rootCause(Throwable t) {
        while (t.getCause() != null && t.getCause() != t) t = t.getCause();
        return t;
    }
}
```

### 4.3 更进一步的：认证后强制校验插件

```java
// 只允许 caching_sha2_password，防止有人偷偷把账号改回 native
List<String> plugins = jdbc.queryForList(
        "SELECT plugin FROM mysql.user WHERE user = SUBSTRING_INDEX(CURRENT_USER(), '@', 1)",
        String.class);
```

> 注意这需要 `SELECT` on `mysql.user` 权限，生产巡检账号可以单独有；**业务账号不建议**。

---

## 五、连接池、代理与复制的连带问题

### 5.1 代理层会放大认证次数

MyCat/ProxySQL/云数据库代理模式下，**代理到后端也要认证**。典型症状：应用侧连接数正常，后端 `Threads_connected` 很高或 `Aborted_connects` 上涨 → 看代理侧的「后端连接池」配置与认证插件。ProxySQL 的后端用户也必须是 `caching_sha2_password` 可用的版本。

### 5.2 `FLUSH PRIVILEGES` 的代价

`FLUSH PRIVILEGES` 会重载权限表并**清空 sha2 cache**，之后一波新连接全部走完整认证（RSA/TLS）。如果此时网络抖动或公钥获取失败，你会看到**批量建连超时**。所以：

- 不要在高流量窗口执行 `FLUSH PRIVILEGES`；
- 改权限用 `GRANT`/`REVOKE`（它们本身会重载权限表，不需要额外 FLUSH）；
- 必须 FLUSH 时先确认 `maximumPoolSize * 实例数` 的建连风暴能承受。

### 5.3 复制与备份工具

- 复制账号、`xtrabackup`/`mysqldump` 用的账号都要迁到 `caching_sha2_password`；
- 老的 MHA/Orchestrator 版本可能内置老 JDBC 驱动，先升级工具；
- 备份里带 `mysql.user`，等于带了 SHA256 哈希，**keyring/加密备份仍然必要**（见 `mysql-innodb-tablespace-encryption-tde-deep-dive.md`）。

---

## 六、面试常见追问

**Q1：`caching_sha2_password` 的 fast auth 到底缓存了什么？**
缓存的是「用户名+主机+密码哈希」到「已通过认证」的标记（服务端内存 cache）。fast auth 不是省掉了校验，而是**省掉了等待客户端发送明文/加密密码**：服务端用缓存里的摘要完成一次挑战应答。cache 是内存态，重启/FLUSH PRIVILEGES/ALTER USER 后失效。

**Q2：为什么完整认证必须 TLS 或 RSA？**
因为 `caching_sha2_password` 在完整认证阶段需要把密码（或等价秘密）安全地传给服务端。非对称加密（RSA 公钥）或 TLS 通道是两种可行方案。明文传 SHA256(pw) 也不安全（可重放/破解字典）。

**Q3：`allowPublicKeyRetrieval=true` 的风险是什么？**
客户端向服务端请求公钥，但不验证公钥身份 → 中间人可替换公钥，解密得到明文密码。安全做法是 TLS，或用 `serverRSAPublicKeyFile` 固定公钥（并配套轮换）。

**Q4：为什么 `sslMode=PREFERRED` 在生产不够？**
PREFERRED 表示「能加密就加密」，不验证服务端身份，也不阻止降级。攻击者可以阻断 TLS 握手让客户端退回明文。生产至少 REQUIRED（保加密），合规场景要 VERIFY_CA/VERIFY_IDENTITY（保身份）。

**Q5：8.4 为什么关掉 `mysql_native_password`？**
SHA1 单轮、20 字节存储、易离线爆破，且无法支持后续算法演进。8.4 默认不加载该插件，9.x 移除。迁移成本主要在客户端驱动与工具链，不在服务端。

**Q6：连接池的 `maxLifetime` 和认证有什么关系？**
`maxLifetime` 到期会关旧连接、建新连接，每个新连接都是一次完整认证。设得太短（如 1 分钟）+ 池很大 → 认证风暴（RSA 解密 CPU + TLS 握手），表现为连接池等待上升但数据库 QPS 不高。常用 30 分钟，配合 `keepaliveTime`。

**Q7：为什么用 `caching_sha2_password` 反而更安全，不是"存了 SHA256 明文"？**
服务端存的是 SHA256(pw) 的摘要（加盐/多轮派生后的形态），不是密码；`mysql_native_password` 存的是 SHA1(SHA1(pw))，抗爆破强度低一个量级。真正的风险点是**传输阶段**，那正是 TLS/RSA 要解决的。

**Q8：从连接池角度，怎么发现认证风暴？**
三个指标交叉看：`HikariCP connections created` 速率、`Aborted_connects`、`Threads_running` 是否出现「握手占满 CPU」的毛刺。再结合 MySQL 的 `Connection_errors_internal` / `Connection_errors_max_connections`。

---

## 六点五、八个生产踩坑清单

| # | 现象 | 根因 | 处置 |
|---|---|---|---|
| 1 | 重启/`FLUSH PRIVILEGES` 后一批连接超时 | sha2 cache 清空，全部走完整认证 | 避开流量高峰做权限变更；预热连接池 |
| 2 | 应用能连，报表工具连不上 | 工具内置老 JDBC/老 libmysqlclient | 升级工具或用影子账号 + 老插件临时开启 |
| 3 | 云 RDS 上 `allowPublicKeyRetrieval` 无效 | 云厂商强制 TLS 或禁用明文 | 直接上 `sslMode=REQUIRED`，下载 CA |
| 4 | 加了 `sslMode=REQUIRED` 仍报证书错 | truststore 路径/密码/别名为空 | 用 `keytool -list` 核对别名，补齐 keystore 参数 |
| 5 | `VERIFY_IDENTITY` 失败 | 连接地址是 IP 而证书 CN 是域名 | 用域名连接，或开 `verifyServerCertificate` 配合 SAN |
| 6 | 报 `Too many connections` 但 QPS 低 | `maxLifetime` 太短 / 连接泄漏 | 看 `connections.created` 速率与 `Connection_errors_internal` |
| 7 | 迁移后 `Aborted_connects` 缓慢上涨 | 定时任务用老账号/老客户端 | 全量 grep 配置与 cron，逐个替换 |
| 8 | 主从切换后从库认证失败 | 复制账号只在主库被 ALTER USER | 用 `CHANGE REPLICATION SOURCE TO` 同步账号，或改用复制用户脚本 |

---

## 七、小结

- 三个报错对应三个不同问题：驱动太老 / 不允许取公钥 / 账号插件与客户端不匹配；
- `caching_sha2_password` = cache 走 fast path，miss 走 full auth（TLS 或 RSA）；
- `allowPublicKeyRetrieval=true` 是临时手段，不是长期方案；长期方案是 `sslMode=REQUIRED` 起步、能验就验；
- 8.4 之后 `mysql_native_password` 默认关闭，迁移要靠「盘点 → 影子账号 → 灰度 → 切换 → 回滚演练」；
- `FLUSH PRIVILEGES`、短 `maxLifetime`、代理层都要放进「认证风暴」的排查视野；
- 生产配置里把 `sslMode` 显式写死，不要依赖驱动默认值。

认证协议是数据库安全里最容易被"能连上就行"糊过去的一层。看懂握手，你在遇到连接问题时能少调两小时参数，在安全评审时也能说清楚"我们为什么不用那个参数"。
