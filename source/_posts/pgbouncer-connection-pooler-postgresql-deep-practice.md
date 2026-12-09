---
title: 【PostgreSQL 中间件】PgBouncer 连接池深度实战：pool_mode 语义、prepared statement 冲突与双层池算式
date: 2026-12-09 08:00:00
tags:
  - PostgreSQL
  - PgBouncer
  - 连接池
  - 中间件
  - 性能调优
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 中间件】PgBouncer 连接池深度实战

## 前言

PostgreSQL 的进程模型决定了它和 MySQL 完全不是一回事：**一个客户端连接 = 一个后端进程**。这个进程即使空闲，也要占几 MB 到十几 MB 的私有内存（`work_mem`、catalog cache、执行器状态），还要占一个 backend slot、一份 `PGPROC` 结构、一个信号量。所以 PG 社区的经典结论是：

> 连接数不是越多越好，超过 CPU 核数的 2~4 倍之后，吞吐不再上升，P99 开始指数恶化。

但 Java 应用这边恰恰相反：HikariCP 默认每实例 10 个连接，50 个 Pod 就是 500 个连接；再叠加定时任务、报表、CDC、运维工具，很容易把 `max_connections=500` 打满，然后开始出现 `FATAL: sorry, too many clients already`。

PgBouncer 就是在这个背景下被引入的：**在应用和数据库之间做一层"连接复用"**，让 5000 个客户端连接共享 50 个真实后端连接。它看起来只是"加个池子"，实际上把一整套**会话语义**给切碎了——这才是所有生产事故的根源。

这篇从协议语义讲到 Java 侧配置，把 PgBouncer 真正讲透。

## 一、为什么 PG 特别需要连接池中间件

先算一笔账。假设 8C16G 的 PG 实例：

| 项目 | 数值 | 说明 |
|---|---|---|
| 每 backend 私有内存 | 3~10MB | 空闲态；执行大查询时 `work_mem` 另算 |
| 200 连接常驻内存 | 0.6~2GB | 还没算 shared_buffers |
| 上下文切换 | 每查询多次 | 200 个活跃进程在 8 核上抢 |
| 锁竞争 | 随连接数上升 | `LWLock`、buffer mapping |
| 连接建立成本 | fork + 认证 | 约 5~20ms，SCRAM 更贵 |

对比连接数从 50 涨到 500 的实测曲线（sysbench/read-write，8C）：

| 连接数 | QPS | P99 |
|---|---|---|
| 50 | 12000 | 8ms |
| 100 | 13500 | 15ms |
| 200 | 12800 | 45ms |
| 500 | 8000 | 220ms |

**QPS 反而下降**。原因不是 PG 弱，而是活跃进程数超过核数后，进程调度 + LWLock 争用 + cache line 抖动把 CPU 全吃掉了。

所以正确姿势是：**应用侧连接数收敛，数据库侧并发度受控**。PgBouncer 干的就是这件事。

## 二、三种 pool_mode 的真实语义

这是 PgBouncer 唯一必须彻底搞懂的东西。

| 模式 | 连接归还时机 | 客户端连接与后端连接的关系 | 适用场景 |
|---|---|---|---|
| `session` | 客户端断开时才归还 | 1:1 绑定整个会话 | 兼容性最好，但几乎没池化收益 |
| `transaction` | 事务结束（COMMIT/ROLLBACK）即归还 | 一个客户端在不同事务用不同后端 | 绝大多数 Web/微服务 |
| `statement` | 每条语句结束即归还 | 极致的复用 | 只允许单语句、无事务、无多语句事务 |

`transaction` 模式是标配，但它有一个必须记住的定理：

> **跨事务的会话状态，在 `transaction` 模式下全部不可靠。**

因为下一个事务可能落到另一个后端进程上，那个进程完全没有你上一次设置的 `SET`、临时表、prepared statement。

具体清单：

| 会话级特性 | transaction 模式下的后果 | 规避方式 |
|---|---|---|
| `SET` / `SET LOCAL` 之外 | 丢失或污染别的客户端 | 用 `SET LOCAL`（事务内有效）或连接参数 |
| Prepared statement（协议级） | `prepared statement "S_1" does not exist` | PgBouncer ≥1.21 开 `max_prepared_statements`；或 JDBC `prepareThreshold=0` |
| `LISTEN/NOTIFY` | 通知收不到 | 单独走 session 模式端口 |
| 会话级 advisory lock | 解锁时可能不在同一连接 → 锁泄漏 | 改成事务级 `pg_advisory_xact_lock` |
| 临时表 | 表不存在 | 改 CTE / unlogged 表 |
| `WITH HOLD` 游标 | 事务后游标失效 | 事务内取完 |
| `SET search_path` | 随机丢失 | 写全限定名，或 `ALTER ROLE ... SET` |
| 序列 `currval` | 可能读不到 | 用 `RETURNING` |
| 大对象 `lo_*` | 跨事务失效 | 事务内完成 |

**这是面试高频题**："为什么用了 PgBouncer 之后报 prepared statement 不存在？" 答不出上面这条定理，基本就废了。

## 三、prepared statement 冲突：三种解法

JDBC 驱动默认 `prepareThreshold=5`：同一条 SQL 执行 5 次后会转成服务端 prepared statement（`Parse/Bind/Execute` 协议）。在 PgBouncer `transaction` 模式下，`Parse` 可能发生在后端 A，`Bind` 落到后端 B，于是：

```
ERROR: prepared statement "S_1" does not exist
```

三种解法，按推荐度排序：

**方案 1：驱动侧关闭服务端预编译（最简单）**

```properties
jdbc:postgresql://pgbouncer:6432/app?prepareThreshold=0
```

代价是每次执行都要解析 + 计划，损失约 5%~15%（简单 SQL 影响小，复杂 SQL 影响大）。

**方案 2：PgBouncer 1.21+ 的 `max_prepared_statements`**

```ini
[pgbouncer]
pool_mode = transaction
max_prepared_statements = 200
```

PgBouncer 会自己跟踪客户端命名语句，在事务开始时把需要的语句 `PREPARE` 到当前后端连接上。这是**最优解**，因为它保留了服务端预编译收益，同时池化不受影响。注意它是 per-connection 的 LRU，设太小会频繁重 prepare。

**方案 3：`session` 模式（不推荐）**

回到 1:1 绑定，池化收益归零，只适合必须用 `LISTEN` 的特殊客户端。

对应的 Java 配置：

```java
HikariConfig cfg = new HikariConfig();
cfg.setJdbcUrl("jdbc:postgresql://pgbouncer.internal:6432/app"
        + "?prepareThreshold=0"          // 方案 1；用方案 2 时去掉
        + "&reWriteBatchedInserts=true"  // 批量插入改写成多 values
        + "&tcpKeepAlive=true"
        + "&socketTimeout=30"
        + "&ApplicationName=order-service");
cfg.setMaximumPoolSize(8);               // 见第五节算式
cfg.setMinimumIdle(2);
cfg.setConnectionTimeout(3_000);
cfg.setValidationTimeout(1_000);
cfg.setKeepaliveTime(60_000);
```

`ApplicationName` 一定要设，否则 PgBouncer 的 `SHOW CLIENTS` 里全是 `unknown`，排障时你会想砸键盘。

## 四、参数怎么配：一份能用的 pgbouncer.ini

```ini
[databases]
app = host=10.0.1.10 port=5432 dbname=app pool_size=32

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

pool_mode = transaction
max_client_conn = 2000
default_pool_size = 32
min_pool_size = 8
reserve_pool_size = 8
reserve_pool_timeout = 3

server_idle_timeout = 60
server_lifetime = 3600
client_idle_timeout = 0
query_wait_timeout = 10

max_prepared_statements = 200
server_reset_query = DISCARD ALL
server_reset_query_always = 0

ignore_startup_parameters = extra_float_digits,options
log_connections = 1
log_disconnections = 1
stats_period = 60
```

关键参数解释：

| 参数 | 含义 | 常见错误 |
|---|---|---|
| `default_pool_size` | 每个 (user,database) 对的后端连接上限 | 按"客户端数"设，设成 200 → 等于没池化 |
| `max_client_conn` | 客户端连接上限 | 设太小 → 客户端 `connection refused` |
| `reserve_pool_size` | 池满后额外借出的连接 | 配 `reserve_pool_timeout` 才有意义 |
| `query_wait_timeout` | 排队等后端连接的最长时间 | 默认 120s，必须调小，否则请求全堆在这 |
| `server_idle_timeout` | 空闲后端连接回收 | 太短 → 频繁 fork；太长 → 占 PG slot |
| `server_lifetime` | 后端连接最大存活 | 建议 30~60min，配合滚动发布 |
| `server_reset_query` | 归还时重置 | `DISCARD ALL` 在 transaction 模式基本无用（因为没跨事务状态），但保留无害 |

**一个重要细节**：`server_reset_query` 只在 `session` 模式有意义。`transaction` 模式下 PgBouncer 不会在每次事务后执行 `DISCARD ALL`（那样开销巨大），它依赖"事务边界即无状态"这个前提。所以前面那张会话状态表才是硬约束。

## 五、双层池的算式：HikariCP × PgBouncer × PG

这是最容易翻车的地方。三层各自有上限，必须满足：

```
Pod 数 × Hikari.maximumPoolSize ≤ PgBouncer.max_client_conn
PgBouncer.default_pool_size × DB 数 ≤ PG.max_connections × 0.8
```

举例：20 个 Pod、每 Pod 8 连接 = 160 客户端连接；PgBouncer `default_pool_size=32` → 32 个真实后端连接；PG `max_connections=200`，留 40 给运维/复制/备份。

如果反过来配：Hikari 每 Pod 30、20 个 Pod = 600 > `max_client_conn=500`，发布时新 Pod 起不来，`Connection is not available, request timed out after 30000ms`。

还有一个隐藏的乘积：**Hikari 的 `minimumIdle` 会在启动时立刻建连**。20 Pod × 8 = 160 个连接同时打向 PgBouncer，如果 PgBouncer 刚重启，会瞬间打满 `max_client_conn`。建议：

```yaml
# 启动预热限速：用 initializationFailTimeout + 小 minimumIdle
minimum-idle: 2
maximum-pool-size: 8
initialization-fail-timeout: 10000
```

再配 K8s 的 `maxSurge: 25%`，别一次性滚 20 个 Pod。

## 六、观测：PgBouncer 到底在说什么

```sql
SHOW POOLS;
SHOW STATS;
SHOW CLIENTS;
SHOW SERVERS;
SHOW CONFIG;
```

`SHOW POOLS` 字段解读：

| 字段 | 含义 | 告警阈值 |
|---|---|---|
| `cl_active` | 正在用后端连接的客户端 | — |
| `cl_waiting` | 排队等连接的客户端 | > 0 持续 30s 就要看 |
| `sv_active` | 正在执行的后端连接 | 接近 pool_size |
| `sv_idle` | 空闲后端连接 | 长期 = pool_size 说明池偏大 |
| `sv_used` | 用过但还没归还 | — |
| `maxwait` | 最长等待秒数 | > 1s 报警 |
| `avg_wait_time` | 平均等待 | 趋势指标 |

再暴露成 Prometheus（`pgbouncer_exporter`）：

```java
// 应用侧同步采集，做"等待放大"归因
@Component
public class PgBouncerGuard {
    private final JdbcTemplate jdbc;

    public void check() {
        Integer waiting = jdbc.queryForObject(
            "SELECT cl_waiting FROM pgbouncer.pools WHERE database='app'", Integer.class);
        if (waiting != null && waiting > 5) {
            // 不是加池子，先看是不是慢查询占住了后端
            log.warn("pgbouncer waiting={}, check pg_stat_activity for long queries", waiting);
        }
    }
}
```

**判读口诀**：`cl_waiting > 0` 且 `sv_active == pool_size` → 后端被慢 SQL 占满，加池子只是把压力转到 PG；`cl_waiting > 0` 且 `sv_idle > 0` → 配置/网络问题（比如 DNS、认证慢）。

## 七、PgBouncer vs PgCat vs Odyssey

| 维度 | PgBouncer | PgCat | Odyssey |
|---|---|---|---|
| 语言 | C | Rust | C |
| 协议级 prepared statement | 1.21+ 支持 | 支持 | 支持 |
| 分片/路由 | 无 | 有（sharding） | 无 |
| 读写分离 | 无 | 有 | 有限 |
| 连接迁移（滚动重启不断连） | `PAUSE/RESUME` 支持 | 支持 | 支持 |
| 生态成熟度 | 最高 | 中 | 中 |
| 内存占用 | 极低（单线程事件循环） | 低 | 低 |

**结论**：绝大多数场景 PgBouncer 够用，且最稳。需要分片/读写分离再考虑 PgCat；Odyssey 在 Yandex 系生态里常见。

**注意 PgBouncer 是单线程**：一个进程一个事件循环，QPS 上限大约 2~5 万（取决于包大小）。超过就多起几个实例 + 前面挂 L4 LB（或用 `SO_REUSEPORT` 多实例共端口）。

## 八、滚动重启不断连

```bash
# 优雅：暂停接受新事务，等在途事务结束，再重启
psql -p 6432 -U admin pgbouncer -c "PAUSE app"
# 观察 SHOW POOLS 直到 sv_active=0
psql -p 6432 -U admin pgbouncer -c "RESUME app"
```

K8s 里对应：

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "psql -c 'PAUSE app'; sleep 15"]
```

配合 `terminationGracePeriodSeconds: 60`。如果不 `PAUSE` 直接杀，在途事务会收到 `server conn crashed?` 或 `query_wait_timeout`，表现为一批 500。

## 九、生产踩坑清单

| 现象 | 根因 | 处理 |
|---|---|---|
| `prepared statement "S_1" does not exist` | transaction 模式下协议级预编译 | `prepareThreshold=0` 或 `max_prepared_statements` |
| 偶发 `search_path` 不对 | 会话级 SET 丢失 | 全限定名 / `ALTER ROLE SET` |
| advisory lock 永不释放 | 会话级锁跨连接 | 改 `pg_advisory_xact_lock` |
| `too many clients already` | `max_client_conn` 不够或连接泄漏 | 查 `SHOW CLIENTS` 的 `connect_time` |
| 大面积 `query_wait_timeout` | 慢 SQL 占满后端 | 先治 SQL，再看 pool_size |
| 发布时连接风暴 | `minimumIdle` × 新 Pod 数 | 降 `minimumIdle` + 分批发布 |
| `LISTEN` 收不到通知 | transaction 模式 | 单独 session 端口 |
| 事务里用 `SET LOCAL` 之后 `SHOW` 看不到 | 正常，`SET LOCAL` 只在本事务 | 不需要处理 |
| PgBouncer CPU 100% | 单线程打满 | 多实例 + LB |
| `server conn crashed?` | 后端被 kill / PG 重启 | 检查 PG 日志与 OOM |

## 十、面试追问

**Q1：PgBouncer 的 `transaction` 模式为什么不能保证会话状态？**
因为连接在事务结束就归还到池里，下一个事务可能被分配到另一个后端进程。会话状态（SET、临时表、prepared statement、会话级锁）属于"后端进程"，不属于"客户端"。

**Q2：`max_fails` 类似的问题——PgBouncer 挂了怎么办？**
PgBouncer 是无状态转发（配置在内存），多实例 + L4 LB 即可；客户端侧 Hikari `connectionTimeout` 设小（3s），快速失败而不是挂死。不要在前面加七层网关做长连接池。

**Q3：`pool_mode=statement` 什么时候能用？**
只有"每个请求就是一条 SQL、无显式事务"的场景（比如某些缓存穿透查询）。JDBC 的 autocommit 单语句理论可行，但任何 `BEGIN`、多语句、`RETURNING` 后的二次查询都会炸，实际生产几乎不用。

**Q4：为什么 `default_pool_size` 不该设成和 `max_connections` 一样大？**
因为 PgBouncer 的价值是**削峰**：客户端并发 500，真实后端只需要 32 个就能跑满 CPU。设成 200 等于放弃池化，把 PG 暴露在 200 并发下，QPS 反而下降、P99 恶化。

**Q5：怎么判断该加 `pool_size` 还是该优化 SQL？**
看 `sv_active` 是否长期等于 `pool_size`，同时看 PG 侧 `pg_stat_activity` 里 `state='active'` 的语句和 `pg_stat_statements` 的 `mean_exec_time`。如果活跃连接都在跑同一条慢 SQL，加池子只是把 32 个慢查询变成 64 个慢查询。

**Q6：PgBouncer 与 HikariCP 的分工是什么？**
Hikari 是**进程内**池，解决"线程到连接"的复用与超时；PgBouncer 是**进程外**池，解决"多实例到数据库"的连接总数收敛。两层都要有，但都要小，并且超时预算要逐层递减（Hikari 3s < PgBouncer 10s < PG `statement_timeout` 30s）。

## 结语

PgBouncer 的复杂度不在部署，而在**它对 SQL 会话语义的假设**。记住三句话就够了：

1. `transaction` 模式 = 事务边界即无状态，任何跨事务的会话状态都不可靠。
2. prepared statement 冲突有解，优先 `max_prepared_statements`（1.21+），退而求其次 `prepareThreshold=0`。
3. 池子大小按"数据库能吃多少并发"算，不按"应用有多少线程"算。

把这三条落到配置和代码里，PgBouncer 就是一把很稳的刀。
