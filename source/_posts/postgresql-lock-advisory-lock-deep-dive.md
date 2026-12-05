---
title: 【PostgreSQL 深挖】锁体系与 advisory lock 深度解析：从 tuple 行锁、死锁检测到分布式互斥落地
date: 2026-12-04 08:00:00
tags:
  - PostgreSQL
  - 数据库
  - 锁
  - 面试
categories:
  - 数据库
author: 东哥
---

# 【PostgreSQL 深挖】锁体系与 advisory lock 深度解析

## 前言

从 MySQL 转 PostgreSQL 的工程师，第一个被"打脸"的地方往往就是锁。

在 MySQL InnoDB 里，行锁是**锁在索引记录上的内存结构**，我们可以从 `information_schema.innodb_trx`、`performance_schema.data_locks` 里把锁一条条列出来；而在 PostgreSQL 里，你去查 `pg_locks`，会发现一个明明持有 `SELECT ... FOR UPDATE` 行锁的会话，`pg_locks` 里居然只有一条 `relation` 级锁 —— **行锁根本不在锁表里**。

这不是 bug，而是两套存储引擎在 MVCC 实现上的根本差异带来的必然结果。理解这一点，才能理解 PG 的锁等待、死锁、以及 `advisory lock` 到底该怎么用。

这篇文章讲四件事：

1. PG 的锁对象分几层， heavyweight lock 与 tuple 级标记如何分工；
2. 行锁的四种模式（`FOR UPDATE` / `FOR NO KEY UPDATE` / `FOR SHARE` / `FOR KEY SHARE`）分别防什么；
3. 死锁检测的机制、代价与规避手法；
4. `advisory lock` 的正确用法 —— 尤其是连接池场景下的经典陷阱，以及用它实现分布式互斥的完整 Java 代码。

---

## 一、PG 的锁分两层：heavyweight 与 tuple 标记

### 1.1 heavyweight lock（重量级锁）

所有"表级"的东西都走 PostgreSQL 的常规锁管理器（regular lock manager），锁对象记录在共享内存的锁表里，可以通过 `pg_locks` 观察。八种表级锁模式：

| 模式 | 缩写 | 典型语句 | 阻塞谁 |
|---|---|---|---|
| ACCESS SHARE | AccessShareLock | SELECT | 只阻塞 ACCESS EXCLUSIVE |
| ROW SHARE | RowShareLock | SELECT FOR UPDATE/SHARE | 阻塞 EXCLUSIVE / ACCESS EXCLUSIVE |
| ROW EXCLUSIVE | RowExclusiveLock | INSERT / UPDATE / DELETE | 阻塞 SHARE 及以上 |
| SHARE UPDATE EXCLUSIVE | ShareUpdateExclusiveLock | VACUUM、ANALYZE、CREATE INDEX CONCURRENTLY | 阻塞自身与更强 |
| SHARE | ShareLock | CREATE INDEX（非并发） | 阻塞 ROW EXCLUSIVE 及以上 |
| SHARE ROW EXCLUSIVE | ShareRowExclusiveLock | CREATE TRIGGER | 阻塞 ROW EXCLUSIVE 及以上 |
| EXCLUSIVE | ExclusiveLock | 物化视图刷新等 | 阻塞 ROW SHARE 及以上 |
| ACCESS EXCLUSIVE | AccessExclusiveLock | ALTER TABLE、DROP、TRUNCATE、LOCK TABLE | 阻塞一切，含 SELECT |

记忆要点：**DML 之间几乎不冲突**（`ROW EXCLUSIVE` 与自身兼容），因为真正的行间互斥不在这一层；冲突主要发生在 DDL 与 DML 之间。这也解释了线上最常见的一类事故：一个 `ALTER TABLE ... ADD COLUMN DEFAULT` 拿不到 `ACCESS EXCLUSIVE`，排在它后面的所有 `SELECT` 全部排队 —— **PG 的锁队列是严格 FIFO 的，后来的弱锁不能插队**，于是小 DDL 演变成全表不可读。所以 DDL 必须配 `lock_timeout`。

```sql
SET lock_timeout = '3s';
SET statement_timeout = '30s';
ALTER TABLE orders ADD COLUMN channel text;
```

### 1.2 tuple 级标记（行锁）

PG 的行锁**不占锁表内存**，而是写在行版本（tuple）的头部：

- `xmax` 字段：原本用于标记"删除该行的事务"，被行锁复用时表示"持有锁的事务"；
- `infomask` 里的 `HEAP_XMAX_LOCK_ONLY`：区分"这是锁，不是删除"；
- 多事务同时加共享锁时，`xmax` 变成 **MultiXact ID**，指向 `pg_multixact` 里的成员列表。

这就是为什么 `pg_locks` 看不到行锁，也是为什么 PG 的行锁**不占内存、不怕千万行加锁**，但会带来两个副作用：

1. **行锁会写脏页**。加锁要在 tuple 头上改 `xmax`，这是一次真实的页修改，产生 WAL 与脏页。所以"给 100 万行加锁"在 PG 里是重操作。
2. **行锁与 VACUUM 相互影响**。持锁事务如果很长，`xmax` 就一直挂着，该行无法被清理，膨胀加剧。

### 1.3 四种行锁模式

| 语句 | 锁模式 | 阻塞 | 被谁阻塞 |
|---|---|---|---|
| `SELECT ... FOR UPDATE` | 最强行锁 | 其它三种全部 | 全部 |
| `SELECT ... FOR NO KEY UPDATE` | 次强 | `FOR UPDATE`、`FOR NO KEY UPDATE`、`FOR SHARE`、`FOR KEY SHARE` | `FOR UPDATE` |
| `SELECT ... FOR SHARE` | 共享 | `FOR UPDATE`、`FOR NO KEY UPDATE` | 写锁 |
| `SELECT ... FOR KEY SHARE` | 最弱 | 仅 `FOR UPDATE` | `FOR UPDATE` |

`FOR NO KEY UPDATE` 与 `FOR KEY SHARE` 的存在，是为了让**不涉及主键/唯一键的 UPDATE 不与外键检查互相阻塞**：外键检查只需要 `FOR KEY SHARE`，而普通 `UPDATE` 只需要 `FOR NO KEY UPDATE`，二者兼容，于是"改余额"和"插入引用它的子表"可以并发。

这是 PG 比 MySQL 更细的一处设计，面试时很值得讲。

---

## 二、锁等待与死锁检测

### 2.1 锁等待怎么看

```sql
-- 谁在等谁（PG 9.6+ 有 wait_event）
SELECT pid,
       wait_event_type,
       wait_event,
       state,
       now() - query_start AS dur,
       left(query, 80)     AS q
FROM pg_stat_activity
WHERE wait_event_type = 'Lock'
ORDER BY dur DESC;

-- 阻塞树：被谁挡住的
SELECT blocked.pid   AS blocked_pid,
       blocking.pid  AS blocking_pid,
       blocked.query AS blocked_query
FROM pg_stat_activity blocked
JOIN LATERAL unnest(pg_blocking_pids(blocked.pid)) AS b(pid) ON true
JOIN pg_stat_activity blocking ON blocking.pid = b.pid
WHERE cardinality(pg_blocking_pids(blocked.pid)) > 0;
```

`pg_blocking_pids()` 是排查 PG 锁问题的核心函数，比自己 join `pg_locks` 靠谱得多（它内部处理了软阻塞、并行 worker、prepared transaction 等边界）。

打开 `log_lock_waits = on` 后，任何等待超过 `deadlock_timeout`（默认 1s）的锁都会在日志里留下"still waiting for ..."，这是定位"偶发慢查询"最快的开关。

### 2.2 死锁检测

PG 的死锁处理不是"预防"，而是**检测 + 回滚**：

1. 一个会话申请锁超过 `deadlock_timeout`（默认 1s）仍未获得，就触发一次死锁检测；
2. 检测器从该进程出发做深度优先搜索，看是否能回到起点，最多遍历 `MaxBackends × 10` 条边；
3. 找到环 → 选一个牺牲者（通常是触发检测的那个），报 `ERROR: deadlock detected`，回滚其事务。

日志长这样：

```
ERROR:  deadlock detected
DETAIL:  Process 12345 waits for ShareLock on transaction 678; blocked by process 12346.
         Process 12346 waits for ShareLock on transaction 679; blocked by process 12345.
HINT:  See server log for query details.
```

要理解两件事：

- **`deadlock_timeout` 是"检测前的等待时间"，不是死锁判定的超时**。调大它会让真死锁更晚被发现，调小它会增加无谓的检测开销（每次都要遍历等待图）。1s 是很好的默认值。
- **死锁是正常现象，不是故障**。高并发下只要加锁顺序不一致就会发生。真正要做的是：统一加锁顺序、缩短事务、必要时用 `SKIP LOCKED` 把"竞争"变成"分流"。

### 2.3 队列消费的标准写法

```sql
-- 多消费者抢任务的正确姿势：不排队、不互相阻塞
WITH picked AS (
    SELECT id FROM job
    WHERE status = 'PENDING'
    ORDER BY id
    FOR UPDATE SKIP LOCKED
    LIMIT 50
)
UPDATE job j
SET status = 'RUNNING', started_at = now()
FROM picked p
WHERE j.id = p.id
RETURNING j.id, j.payload;
```

`SKIP LOCKED` 会让后来者直接跳过被锁行，实现"无锁竞争"的队列语义。没有它，100 个 worker 会在同一批行上排队，吞吐被锁等待吃掉。

---

## 三、advisory lock：应用层互斥的正确用法

### 3.1 它是什么

`advisory lock` 是 PG 提供的"应用自定义锁"：数据库不知道你锁的是什么，只保证**同一个 key 在同一时刻只被一个会话（或事务）持有**。key 是一个 `bigint`，或者两个 `int4`。

| 函数 | 作用域 | 是否自动释放 |
|---|---|---|
| `pg_advisory_lock(k)` | 会话级 | 连接断开才释放 |
| `pg_advisory_unlock(k)` | 释放会话级 | — |
| `pg_try_advisory_lock(k)` | 会话级，非阻塞 | 连接断开才释放 |
| `pg_advisory_xact_lock(k)` | 事务级 | 事务结束自动释放 ✅ |
| `pg_try_advisory_xact_lock(k)` | 事务级，非阻塞 | 事务结束自动释放 ✅ |

### 3.2 连接池陷阱（必须记住）

会话级 advisory lock **绑定的是物理连接，不是请求**。在 HikariCP 里，如果你写了：

```java
// ❌ 危险写法
jdbcTemplate.execute("SELECT pg_advisory_lock(12345)");
doSomething();
jdbcTemplate.execute("SELECT pg_advisory_unlock(12345)");
```

只要 `doSomething()` 抛异常、或者代码走了 `finally` 之外的路径、或者连接被 `evict`，锁就永远留在那条连接上。更糟的是：连接归还池后**下一个请求拿到这条连接**，它莫名持有一个锁，而其它节点永远抢不到 —— 现象是"服务重启几天后，定时任务突然只在某台机器上不执行"。

正确做法有两条：

**优先用事务级锁**，让事务边界负责释放：

```java
@Transactional
public void runOnce() {
    Boolean got = jdbcTemplate.queryForObject(
        "SELECT pg_try_advisory_xact_lock(?)", Boolean.class, LOCK_KEY);
    if (!Boolean.TRUE.equals(got)) {
        return; // 别人在跑，直接退出
    }
    // ... 业务逻辑，与锁同生共死
}
```

**必须用会话级锁时**，用 `try/finally` 且**确保解锁与加锁走同一条连接**（`Connection` 级别操作，不要用模板方法分别取连接）。同时给锁加"租约"字段，避免进程被 kill -9 后锁挂到连接超时才释放。

### 3.3 分布式互斥的完整实现

很多团队用 Redis 做分布式锁，但**当你的业务数据本来就在 PG 里**时，用 advisory lock 有独特优势：锁和业务数据在同一个事务里提交，天然没有"锁成功但业务失败"的不一致窗口，也少一个中间件依赖。

```java
@Component
public class PgMutex {

    private final JdbcTemplate jdbc;
    /** 锁表：key -> 持有者 + 到期时间，用于处理进程被 kill 的场景 */
    private final Duration lease = Duration.ofMinutes(5);

    public PgMutex(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    /**
     * 尝试获取互斥锁。key 建议用 (业务名, 分片号) 两段式，避免全局热点。
     */
    public boolean tryLock(String biz, long shard, String owner) {
        Long key = lockKey(biz, shard);
        return jdbc.execute((ConnectionCallback<Boolean>) con -> {
            boolean autoCommit = con.getAutoCommit();
            con.setAutoCommit(false);          // 手动控制事务边界
            try (PreparedStatement ps = con.prepareStatement(
                    "SELECT pg_try_advisory_xact_lock(?)")) {
                ps.setLong(1, key);
                try (ResultSet rs = ps.executeQuery()) {
                    rs.next();
                    if (!rs.getBoolean(1)) {
                        con.rollback();
                        return false;
                    }
                }
                // 拿到锁后写入租约记录（同一事务，保证原子）
                try (PreparedStatement up = con.prepareStatement(
                        "INSERT INTO mutex_lease(lock_key, owner, expire_at) " +
                        "VALUES (?,?, now() + ?::interval) " +
                        "ON CONFLICT (lock_key) DO UPDATE " +
                        "SET owner = excluded.owner, expire_at = excluded.expire_at")) {
                    up.setLong(1, key);
                    up.setString(2, owner);
                    up.setString(3, lease.toSeconds() + " seconds");
                    up.executeUpdate();
                }
                con.commit();
                return true;
            } catch (SQLException e) {
                con.rollback();
                throw e;
            } finally {
                con.setAutoCommit(autoCommit);
            }
        });
    }

    /** 把 (biz, shard) 压成一个 bigint：高位放业务哈希，低位放分片 */
    private static long lockKey(String biz, long shard) {
        long h = Integer.toUnsignedLong(biz.hashCode());
        return (h << 20) | (shard & 0xFFFFF);
    }
}
```

三个设计点值得说明：

1. **`pg_try_advisory_xact_lock` 在事务里，事务一提交锁就没了** —— 所以上面这种"只用来做一次性决策"的写法适合"抢到就干活、干完提交"的短任务。如果要覆盖整个业务事务，把 `tryLock` 的 `SELECT` 放进业务事务开头即可。
2. **租约表是给"进程被 kill -9"兜底的**：advisory lock 靠连接断开释放，而 kill -9 后 TCP 要等 keepalive/心跳才发现，可能几十秒到几分钟。租约让下游能判断"这个锁的主人已经死了"。
3. **key 要分片**。单 key 会让所有实例串行；按业务 + 分片号拆成多个 key，才能横向扩展。

### 3.4 advisory lock 不该用来做什么

- **不要拿它做"分布式信号量"**（需要计数）；PG 只有二值锁。
- **不要拿它做"公平队列"**：多个等待者的唤醒顺序没有保证（虽然底层是 FIFO 等待队列，但超时、取消、重试会打乱）。
- **不要在锁持有期间做远程调用**。锁的生命周期应该短于一次 HTTP 调用；否则连接被占住，池会被拖死。
- **不要用会话级锁跨多个连接池操作**。同一逻辑里两次 `jdbcTemplate` 调用可能落到不同物理连接。

---

## 四、观测与调优清单

```sql
-- 当前所有未授予的锁请求，按等待时间排序
SELECT l.pid, l.locktype, l.mode, l.granted,
       l.relation::regclass AS rel,
       a.state, now() - a.query_start AS waited
FROM pg_locks l
JOIN pg_stat_activity a USING (pid)
WHERE NOT l.granted
ORDER BY waited DESC;

-- 表级锁持有情况（找谁挡住了 DDL）
SELECT relation::regclass, mode, count(*)
FROM pg_locks
WHERE locktype = 'relation' AND relation IS NOT NULL
GROUP BY 1, 2
ORDER BY 3 DESC;
```

关键参数：

| 参数 | 默认 | 建议 |
|---|---|---|
| `deadlock_timeout` | 1s | 保持默认；不要为了"更快发现"调到 100ms |
| `log_lock_waits` | off | 生产建议 on，配合 `log_min_duration_statement` |
| `lock_timeout` | 0（无限） | **应用侧对 DDL / 批处理必须显式设置** |
| `idle_in_transaction_session_timeout` | 0 | 建议 60s，专治"开了事务去调外部接口" |
| `max_locks_per_transaction` | 64 | 分区表多、批量 DDL 时需调大，否则 `out of shared memory` |

最后一行值得强调：**分区表上一次性锁几百个分区**会消耗大量锁槽位，报错是 `ERROR: out of shared memory / HINT: You might need to increase max_locks_per_transaction`。这个参数改完需要重启。

---

## 五、PG vs MySQL 锁模型对比

| 维度 | PostgreSQL | MySQL InnoDB |
|---|---|---|
| 行锁存储 | tuple 头 `xmax` + MultiXact | 内存中的锁结构，挂在索引记录上 |
| 行锁内存开销 | 几乎为 0（但写脏页） | 每行锁几十字节，锁多了会锁升级/耗内存 |
| 间隙锁 | 无 | 有（RR 隔离级别下防幻读） |
| 幻读防护 | SSI（可串行化快照隔离，需显式开启） | 间隙锁 + Next-Key Lock |
| 表级意向锁 | 8 种模式，DML 之间不冲突 | 意向共享/排他，较粗 |
| 死锁检测 | 超时触发 DFS 检测，回滚一个事务 | 后台线程定期构建等待图，通常回滚"代价小"的事务 |
| 锁观测 | `pg_locks`（看不到行锁）+ `pg_blocking_pids()` | `performance_schema.data_locks`（能看到每行） |
| 应用自定义锁 | `advisory lock`（原生支持） | `GET_LOCK()`（会话级，语义类似） |
| 队列消费 | `FOR UPDATE SKIP LOCKED` | `SKIP LOCKED`（8.0+） |

---

## 六、生产踩坑

**坑 1：DDL 把整张表锁死。**
`ALTER TABLE` 排在一个长事务后面，后续所有 `SELECT` 因为 FIFO 队列全部阻塞。必须给 DDL 配 `lock_timeout`，失败就重试，不要裸跑。

**坑 2：`idle in transaction` 持有行锁。**
Service 里 `@Transactional` 包住了外部 RPC，RPC 超时 30s，这 30s 内行锁一直挂着，VACUUM 也清不掉。解法是 `idle_in_transaction_session_timeout` + 把外部调用移出事务。

**坑 3：MultiXact 膨胀。**
大量并发 `FOR SHARE` 会让 `xmax` 变成 MultiXact，`pg_multixact` 目录暴涨，极端情况下触发 `multixact offset space exhausted`，只能停机清理。避免"给大批行加共享锁"。

**坑 4：会话级 advisory lock 泄漏到连接池。**
前文已述，是最常见也最难查的一类。表现是"任务偶发不执行"，日志里毫无异常。

**坑 5：`FOR UPDATE` 忘了加 `NOWAIT`/`SKIP LOCKED`。**
用户点了两次按钮，两个事务互等 → 1s 后死锁检测 → 报错。API 场景要么 `NOWAIT` 快速失败，要么用乐观锁（`version` 字段）避免长事务。

**坑 6：跨库分布式锁混用。**
同一个业务既用 Redis 锁又用 advisory lock，两把锁的持有者可以同时进入临界区。要么统一，要么明确分工（advisory lock 只保护 PG 内数据）。

---

## 七、面试追问

**Q1：为什么 `pg_locks` 看不到行锁？**
因为 PG 的行锁不是锁管理器里的对象，而是 tuple 头部的 `xmax` 标记 + `HEAP_XMAX_LOCK_ONLY` 标志位。锁管理器只管表级/对象级。代价是行锁会写脏页、产生 WAL，也会阻止 VACUUM 清理。

**Q2：`FOR NO KEY UPDATE` 解决了什么问题？**
它把"改非键列"与"外键检查"解耦。外键检查只需要 `FOR KEY SHARE`，普通 UPDATE 只需 `FOR NO KEY UPDATE`，两者兼容，于是父表改余额不会阻塞子表插入。若统一用 `FOR UPDATE`，这两类操作会互相阻塞。

**Q3：PG 为什么没有间隙锁还能防幻读？**
RR 级别下 PG 用快照隔离，读到的是一致快照，`SELECT` 本身不会看到新插入的行；但"先读后写"的写偏斜需要 SSI（`SERIALIZABLE`）才能防，SSI 通过跟踪 rw-antidependency 检测危险结构并回滚，而不是加间隙锁。

**Q4：advisory lock 能替代 Redis 分布式锁吗？**
在"锁与被保护数据同在 PG"的场景下更好：同事务提交，无跨系统不一致窗口，少一个依赖。但它不擅长高 QPS 短临界区（每次都要一次 DB 往返），也不擅长需要公平队列/计数的场景。跨系统资源（如调用第三方 API）应放在 Redis 或专门的协调服务。

**Q5：死锁检测为什么要有 `deadlock_timeout` 延迟？**
因为检测本身要遍历等待图、持有锁管理器自旋锁，代价不低。而绝大多数锁等待都是短暂的，1s 后仍未获得才值得检测。把它设为 0 会让每次等待都触发检测，直接把锁管理器打爆。

---

## 总结

- PG 的锁分两层：**表级 heavyweight lock（可见于 `pg_locks`）+ tuple 标记行锁（不可见、写脏页）**。
- 行锁有四种模式，`FOR NO KEY UPDATE` / `FOR KEY SHARE` 的存在是为了减少与外键检查的冲突。
- 死锁靠"超时触发 + DFS 检测 + 回滚牺牲者"，所以**统一加锁顺序、缩短事务、用 `SKIP LOCKED` 分流**才是正解。
- `advisory lock` 很好用，但**连接池 + 会话级锁 = 泄漏**，优先用 `pg_advisory_xact_lock`，并用租约兜底进程被强杀的场景。
- DDL 一定要配 `lock_timeout`，因为 PG 的锁队列严格 FIFO，一个小 DDL 能让整张表不可读。
