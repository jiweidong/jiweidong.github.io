---
title: 【PostgreSQL 实战】LISTEN/NOTIFY 异步通知与 Java 落地：为什么你的连接池听不到消息
date: 2026-12-22 08:40:00
tags:
  - PostgreSQL
  - LISTEN
  - NOTIFY
  - JDBC
  - Java
  - 架构
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 实战】LISTEN/NOTIFY 异步通知与 Java 落地：为什么你的连接池听不到消息

## 一、一个很常见的需求

「配置表改了，所有实例要立刻感知」「订单状态变更，下游要马上处理」「缓存要失效，但不想每秒轮询数据库」。很多团队第一反应是：

```sql
LISTEN config_changed;
NOTIFY config_changed, '{"table":"config","version":42}';
```

然后发现：**本地测试能收到，一上生产就时有时无，放进连接池干脆一条都收不到。**

这不是 PostgreSQL 的 bug，而是 LISTEN/NOTIFY 的语义和连接池、JDBC 的用法之间有几处非常容易忽略的错位。这篇文章把机制讲清楚，再给一套可靠的 Java 落地方式。

---

## 二、机制：它到底保证了什么

### 2.1 通知是「事务提交后才发」的

`NOTIFY` 不是立刻发送，而是**在事务提交时**才真正投递。由此推出：

- 事务回滚 → 通知不会发出。
- 同一个事务里 `NOTIFY` 之后又修改数据，监听方收到通知时，看到的是**提交后的数据**。
- 如果 `LISTEN` 本身在一个事务里执行，它也要等该事务提交后才生效。

### 2.2 通知不持久化，断线就丢

通知只在内存队列里排队，**不会写 WAL，也不会落盘**。监听连接断开期间产生的通知，重连后不会补发。这是它和消息队列最本质的区别。

所以 LISTEN/NOTIFY 只能当「**提示**」，不能当「**账本**」。正确姿势是：通知里带版本号或主键，监听方收到后**回查数据库**；重连后主动对账一次。

### 2.3 同一个事务里的重复通知会被折叠

同一事务内、同一 channel、**payload 完全相同**的多次 `NOTIFY`，只会投递一次。这通常是有益的（避免重复），但如果你的业务依赖「通知次数」，就会出错——不要用它做计数。

### 2.4 payload 有上限，且 channel 不能参数化

- payload 必须是字符串，**上限 8000 字节**（超过直接报错）。要传大对象就传 id，让接收方回查。
- `NOTIFY channel, 'payload'` 里的 channel 是标识符，不能用 `?` 占位；`pg_notify('channel', ?)` 的 channel 是字符串参数，但 payload 仍是文本。channel 名建议固定常量 + 白名单校验，避免 SQL 拼接。
- channel 名区分大小写与引号：`LISTEN Foo` 和 `LISTEN "foo"` 不是一回事，团队里统一用小写蛇形。

### 2.5 通知队列也有水位

服务器端有一个异步通知队列，可以通过 `pg_notification_queue_usage()` 查看使用比例。如果监听方长期不读、通知大量堆积，队列水位会升高。**监听端处理慢，本身就会变成数据库的问题**，所以消费逻辑一定要快，重活丢给线程池。

---

## 三、为什么连接池里收不到

关键点在 pgjdbc 的实现：**通知是在驱动读 socket 时被顺带处理的**，然后由 `PGConnection.getNotifications(timeout)` 取走。

于是出现了两种典型翻车：

1. **监听连接是池里借的**：业务查询结束后连接归还池中，驱动读到通知并放进连接的内部队列，但没人调用 `getNotifications`；下一次这个连接被别的请求借走，通知被覆盖或丢失。
2. **`autoCommit=false`**：`LISTEN` 在事务里执行但没提交，监听根本没生效；或者连接长期处于事务中，通知要等事务结束才交付。

结论：**监听必须使用一条独立、专用、长期持有的连接**，不要从 HikariCP 之类的业务池里借。而且这条连接上不要跑业务 SQL（除了 `SELECT 1` 保活），更不要被 PgBouncer 的 **transaction pooling** 接管——事务级池化不保留会话状态，LISTEN 会失效，需要 session pooling 或直连。

---

## 四、Java 落地：一条专用连接 + 阻塞轮询

### 4.1 最小可用版本

```java
import org.postgresql.PGConnection;
import org.postgresql.PGNotification;
import java.sql.*;
import java.util.function.Consumer;

public final class PgNotifyListener implements AutoCloseable {
    private final String url, user, password;
    private final String channel;
    private final Consumer<String> handler;
    private final java.util.concurrent.atomic.AtomicBoolean running =
            new java.util.concurrent.atomic.AtomicBoolean(true);
    private volatile Connection conn;
    private Thread thread;

    public PgNotifyListener(String url, String user, String password,
                            String channel, Consumer<String> handler) {
        this.url = url; this.user = user; this.password = password;
        this.channel = channel; this.handler = handler;
    }

    public void start() {
        thread = new Thread(this::runLoop, "pg-notify-listener");
        thread.setDaemon(true);
        thread.start();
    }

    private void runLoop() {
        long backoff = 200;
        while (running.get()) {
            try {
                conn = DriverManager.getConnection(url, user, password);
                conn.setAutoCommit(true); // 关键：不要包在未提交事务里
                try (Statement st = conn.createStatement()) {
                    // channel 来自白名单常量，不能直接拼接用户输入
                    st.execute("LISTEN " + channel);
                }
                backoff = 200;
                PGConnection pg = conn.unwrap(PGConnection.class);

                while (running.get()) {
                    PGNotification[] ns = pg.getNotifications(1000);
                    if (ns == null) continue;
                    for (PGNotification n : ns) {
                        try {
                            handler.accept(n.getParameter());
                        } catch (Exception e) {
                            // 单条消息处理失败不能拖垮监听循环
                            // 记录 + 落库/重试，视业务而定
                        }
                    }
                }
            } catch (Exception e) {
                // 连接断开：退避重连
            } finally {
                closeQuietly(conn);
            }
            try { Thread.sleep(backoff); } catch (InterruptedException ie) {
                Thread.currentThread().interrupt();
                return;
            }
            backoff = Math.min(backoff * 2, 5000);
        }
    }

    @Override public void close() {
        running.set(false);
        if (thread != null) thread.interrupt();
        closeQuietly(conn);
    }

    private static void closeQuietly(Connection c) {
        if (c != null) try { c.close(); } catch (Exception ignored) {}
    }
}
```

几个细节：

- `getNotifications(1000)` 会阻塞等待最多 1 秒，**不会占着 CPU 自旋**。它本质上是驱动在读 socket，因此这条连接不能同时被业务使用。
- `n.getParameter()` 可能为 null（`NOTIFY channel;` 不带 payload）。
- 单条消息处理异常必须吞掉并记录，否则一次坏消息就会把监听线程干掉。
- 用 `conn.unwrap(PGConnection.class)` 而不是强转，驱动版本升级时更稳。

### 4.2 发送端：把 NOTIFY 放进业务事务

```java
public void updateConfig(Connection conn, String key, String value) throws SQLException {
    try (PreparedStatement upsert = conn.prepareStatement("""
            INSERT INTO config(key, value, version)
            VALUES (?, ?, nextval('config_version_seq'))
            ON CONFLICT (key) DO UPDATE
            SET value = EXCLUDED.value, version = nextval('config_version_seq')
            """);
         PreparedStatement notify = conn.prepareStatement(
                 "SELECT pg_notify('config_changed', ?)")) {
        upsert.setString(1, key);
        upsert.setString(2, value);
        upsert.executeUpdate();

        notify.setString(1, "{\"key\":\"" + key + "\",\"ts\":" + System.currentTimeMillis() + "}");
        notify.execute();

        conn.commit(); // 数据和通知一起生效
    }
}
```

**为什么用 `pg_notify` 而不是拼 `NOTIFY`**：`pg_notify` 的 channel 和 payload 都可以走参数，避免 SQL 注入与转义问题；channel 名用常量即可。

注意：上面的 JSON 是手拼的，生产建议用 Jackson 序列化后再 `setString`，避免 `key` 里有引号导致 payload 非法。

### 4.3 接收端：通知只是提示，必须回查

```java
public void onNotify(String payload) {
    // 1) 解析得到 key/version（失败就触发一次全量对账）
    // 2) 读取本地缓存版本，若已 >= 通知版本则忽略（幂等）
    // 3) 从数据库读取最新值，更新本地缓存
    // 4) 版本落盘/落内存，更新指标
}
```

如果通知里只有「变了」而没有版本号，也没关系：**收到后回查一次当前版本**，与本地版本比较即可。关键是**本地要有版本**，否则每次通知都要全量刷新。

---

## 五、可靠性：三个必须补的口子

### 5.1 重连后的对账

断线期间的通知不会补发，所以监听启动/重连后必须做一次「全量对账」：

```sql
-- 启动时拿当前版本
SELECT max(version) FROM config;
```

把本地缓存版本与数据库版本比较，落后就刷新。这一步也顺便覆盖了「通知处理失败」的场景。

### 5.2 用 Outbox 保证「业务写成功、通知不丢」

如果业务要求「状态变更后必须触发下游」，单靠 `NOTIFY` 不够（进程可能刚好在提交后崩溃，或通知在队列里被丢弃）。标准做法是 **事务性 Outbox**：业务数据和「待发消息」写进同一张表，再由投递器（轮询或 CDC）发送。LISTEN/NOTIFY 在这里可以当「加速器」：投递器有未发送记录时，`NOTIFY` 让消费方立刻来拉，但**最终一致性由 outbox 表兜底**。

### 5.3 消费端要有背压与隔离

监听线程只做「解析 → 放队列」，重活丢给有界线程池；队列满时记录丢弃计数并触发对账，而不是无限堆积。否则大量通知会把堆打满，或让监听线程卡在慢处理上，进一步推高服务器通知队列水位。

---

## 六、LISTEN/NOTIFY 与替代方案怎么选

| 方案 | 延迟 | 可靠性 | 吞吐 | 适用场景 |
|---|---|---|---|---|
| LISTEN/NOTIFY | 毫秒级 | 不持久化，断线丢失 | 中等（单连接串行交付） | 配置变更、缓存失效、轻量唤醒 |
| 轮询 | 取决于间隔 | 高（靠表） | 浪费查询 | 变更不频繁、可接受延迟 |
| Redis Pub/Sub | 毫秒级 | 不持久化 | 高 | 跨服务广播（但要额外运维） |
| Redis Streams / Kafka | 毫秒~秒级 | 持久化、可重放 | 高 | 业务事件、需要消费位点 |
| CDC（Debezium/pgoutput） | 秒级 | 高、可重放 | 高 | 数据同步、审计、跨库 |

**结论**：LISTEN/NOTIFY 最适合「低频、轻量、可丢、可回查」的唤醒型场景。要它承担业务消息的可靠性，是选型错误，不是配置问题。

---

## 七、面试追问

**问：LISTEN/NOTIFY 能保证消息不丢吗？**
答：不能。通知不落盘、断线不补发、同事务同 payload 会折叠。它只能当提示，可靠性要靠数据库状态 + outbox/对账。

**问：为什么连接池里收不到通知？**
答：通知由驱动在读取 socket 时接收，存在连接内部队列，需要 `getNotifications()` 取走；连接归还池后无人消费，通知会丢。另外事务级池化（PgBouncer transaction pooling）不保留 LISTEN 的会话状态。

**问：`NOTIFY` 在事务里执行，什么时候发？**
答：事务提交时。回滚则不发。`LISTEN` 若在事务内执行，也要等提交后生效。

**问：payload 太大怎么办？**
答：上限 8000 字节；传主键或版本号，接收方回查。不要试图压缩大对象塞进去。

**问：监听连接要不要开启 keepalive？**
答：要。长时间无数据的连接容易被中间设备静默断开；开启 TCP keepalive，并在应用层用 `SELECT 1` 做周期性保活与断线检测。

---

## 八、总结

LISTEN/NOTIFY 是一个被低估的轻量机制：语法简单、零额外组件、延迟低。它翻车的根源几乎都不是数据库，而是**把会话级机制塞进了连接池**、**把不可靠通知当成了可靠消息**、**收到通知不回查状态**。

记住三句话：

1. **专用连接**：监听连接不进业务池，不被事务级池化接管。
2. **通知是提示**：收到后回查数据库，带版本号做幂等。
3. **可靠性靠表**：outbox + 重连对账，通知只是让延迟更低的那一下。
