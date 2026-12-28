---
title: 【MySQL 运维】SHOW ENGINE INNODB STATUS 深度解析：SEMAPHORES 段、TRANSACTIONS 字段与「到底卡在哪」的判读体系
date: 2026-12-28 08:00:00
tags:
  - MySQL
  - InnoDB
  - SHOW ENGINE INNODB STATUS
  - 锁
  - 信号量
  - 诊断
  - Java
categories:
  - MySQL
author: 东哥
---

# 【MySQL 运维】SHOW ENGINE INNODB STATUS 深度解析

## 前言

线上数据库变慢，第一反应常常是「看一眼 InnoDB 状态」。于是敲下：

```sql
SHOW ENGINE INNODB STATUS\G
```

然后屏幕上滚出几百行英文，看到 `SEMAPHORES` 里 `OS waits` 有个很大的数字，看到 `TRANSACTIONS` 里有一堆 `LOCK WAIT`，看到 `History list length 1,234,567`，心里咯噔一下——但**结论是什么？该动谁？**

这份输出是 InnoDB 的「急诊病历」，不是体检报告。它的问题很明确：

1. **信息是瞬时快照**，绝大多数计数是「自启动以来的累计值」，不做差分就没法判断趋势；
2. **字段语义隐藏得很深**，比如 `reservation count` 和 `signal count` 到底哪个大才叫异常，`RW-shared spins` 的 `rounds` 意味着什么；
3. **它只展示有限条目**（活跃事务、锁结构都有截断），真正的全集在 `information_schema` 与 `performance_schema` 里；
4. **它的段落结构随版本变化**（8.0 加了 `RW-sx`、`UNDO LOGS`），任何把它当稳定 API 解析的监控都会在某次升级后静默失效。

这篇文章做三件事：

- 把输出按段落拆开，讲清每一段**在回答什么问题**；
- 重点拆 `SEMAPHORES` 与 `TRANSACTIONS`：一个是「InnoDB 内部 latch 打架」，一个是「用户事务持锁不放」，**这两件事经常被混为一谈**；
- 给出 Java 侧的采集/差分/告警写法，以及五组「故障信号组合」的判读表。

> 与既有文章的分工：`mysql-performance-schema-diagnostics-deep-practice.md` 讲 `performance_schema` 的表结构与 instrument；`mysql-sys-schema-diagnostic-views-deep-practice.md` 讲 sys 视图层。本篇讲**这一个命令的输出怎么读**，以及它和那两者如何配合。

---

## 一、先看清结构：这份输出到底有几段

`SHOW ENGINE INNODB STATUS` 的每一段都有这样的形态：

```
----------------------
SEMAPHORES
----------------------
```

段落列表（8.0 常见顺序，随版本略有差异）：

| 段落 | 回答什么问题 | 是否适合做监控 |
|---|---|---|
| `BACKGROUND THREAD` | 后台 io 线程、purge 协调线程是否在跑 | 否（几乎恒为 1） |
| `SEMAPHORES` | InnoDB **内部 latch/mutex** 的争用程度 | 可，但需差分 |
| `LATEST DETECTED DEADLOCK` | 最近一次死锁的双方事务、锁与 SQL | 是（事件型，需外部采集） |
| `TRANSACTIONS` | 活跃事务、持锁、等待、History list length | 可，但要注意截断 |
| `FILE I/O` | 异步 IO 的 pending 数量 | 粗看可以 |
| `INSERT BUFFER AND ADAPTIVE HASH INDEX` | 变更缓冲、AHI 命中率 | 粗看可以 |
| `LOG` | LSN / flushed / checkpoint 的差距 | 是，很好用 |
| `BUFFER POOL AND MEMORY` | 缓冲池页数、命中率、`queries inside InnoDB` | 是 |
| `UNDO LOGS` | 各类 undo 段数量与事务数（8.0+） | 可 |

一个常见的误区：**把 `SEMAPHORES` 里的等待当成「行锁等待」**。不是。`SEMAPHORES` 里的等待对象是 InnoDB 自己的 `mutex` 和 `rw-latch`（buffer pool 的 hash 桶、`fil system`、`log system`、`trx system`、索引页的 latch……），是**引擎内部的结构保护**；而行锁（record lock / gap lock）的等待体现在 `TRANSACTIONS` 段的 `LOCK WAIT`、`lock struct(s)`、`row lock(s)`，以及 `performance_schema.data_locks` 里。这两类问题是完全不同的排查方向：

- 内部 latch 争用 → 热点页并发、buffer pool 太小、purge 落后、CPU 核多导致 split 频繁；
- 行锁等待 → 业务事务太长、缺索引导致锁范围放大、间隙锁与插入意向锁冲突。

---

## 二、SEMAPHORES：字段逐个读

典型输出（8.0）：

```
----------
SEMAPHORES
----------
OS WAIT ARRAY INFO: reservation count 4123456, signal count 4123000
Mutex spin waits 8123456, rounds 98765432, OS waits 234567
RW-shared spins 1234567, rounds 4567890, OS waits 123456
RW-excl spins 98765, rounds 1234567, OS waits 7890
RW-sx spins 1234, rounds 5678, OS waits 90
Spin round waits 0, OS wait time 1234567890 us
```

### 1. `reservation count` / `signal count`

- **reservation count**：线程进入等待数组（sync array）预留一个槽位的次数，可以理解为「进入同步等待的次数」；
- **signal count**：被唤醒的次数。

两者正常情况下数量级接近。它们的价值在于**差分**：如果两次采样之间 `reservation` 涨了 200 万而 `signal` 只涨了 20 万，说明大量线程「进去了却没被及时叫出来」——通常是某个持 latch 的线程自己卡住了（比如在做一次很大的写、或者在等待别的 latch），而不是单纯的「锁竞争激烈」。

如果两个都平稳增长，那基本是健康的短临界区。

### 2. `Mutex spin waits` / `rounds` / `OS waits`

InnoDB 的自旋等待逻辑是：先不睡，原地空转若干次（自旋轮次由 `innodb_sync_spin_loops` 控制，默认 30，自旋策略与 `innodb_spin_wait_delay` 相关），自旋不到就交给 OS futex 睡眠。

| 字段 | 含义 | 怎么读 |
|---|---|---|
| `spin waits` | 进入自旋等待的次数 | 越大说明热点争用越多 |
| `rounds` | 实际执行的自旋轮次总和 | `rounds / spin waits` ≈ 平均自旋了几轮 |
| `OS waits` | 自旋失败转入内核等待的次数 | **这是关键指标**：占比高 = 临界区太长，自旋没意义 |

一个实用的判断：`OS waits / spin waits` 如果长期大于 10%~20%，说明**自旋基本没命中**——要么临界区确实长，要么持有者被 CPU 抢占/被调度延迟。此时盲目调大 `innodb_sync_spin_loops` 只会烧 CPU。

### 3. `RW-shared` / `RW-excl` / `RW-sx`

读锁（shared）、写锁（exclusive）、共享排他（shared-exclusive，8.0 引入的 `rw_lock` 第三种模式，用于某些「先读后写」的优化路径）。读多写少的系统上 `RW-shared` 的计数天然大，`OS waits` 才是信号。

`RW-sx` 只有在特定代码路径（如 page 的某些操作）才会出现，数量级应远小于前两者；如果 `RW-sx` 的 `OS waits` 突然飙升，通常意味着某个页面的 latch 被长时间持有——和热页/大事务相关。

### 4. 那个 600 秒的告警

错误日志里会看到：

```
InnoDB: ###### Starts InnoDB Monitor for 15 seconds to print the semaphore info.
InnoDB: Warning: semaphore wait has lasted > 600 seconds.
InnoDB: ###### Ends InnoDB Monitor for 15 seconds to print the semaphore info.
```

这条信息**不是「等待了 600 秒」**，而是「有一个信号量等待超过了阈值（600s 量级）」——它意味着某个线程被卡了非常久，通常已经伴随服务不可用。看到它要立刻配合 `information_schema.INNODB_TRX` 找长事务、看是否有 `KILL` 不掉的会话（可能卡在 IO 或 page latch），或者直接堆栈（`pstack`/`gdb`/`perf`）看持 latch 的线程在干什么。

### 5. 别急着调参

真实案例：某系统 `Mutex spin waits` 极大，DBA 把 `innodb_sync_spin_loops` 从 30 调到 200，CPU 直接翻倍、QPS 下降 30%。根因是 buffer pool 只有 2GB 而热数据 12GB，页面频繁被淘汰再读入，hash 桶竞争只是**症状**。调 latch 参数前，先看 `Buffer pool hit rate` 与 `Free buffers`。

---

## 三、TRANSACTIONS：锁与事务字段

```
------------
TRANSACTIONS
------------
Trx id counter 892314
Purge done for trx's n:o < 892300 undo n:o < 0 state: running but idle
History list length 1287
LIST OF TRANSACTIONS FOR EACH SESSION:
---TRANSACTION 4211234567, not started
0 lock struct(s), heap size 1136, 0 row lock(s)
---TRANSACTION 892313, ACTIVE 12 sec
2 lock struct(s), heap size 1136, 3 row lock(s), undo log entries 5
MySQL thread id 4821, OS thread handle 140234, query id 981723 10.0.1.5 app_user updating
UPDATE orders SET status = 2 WHERE id = 10086
```

### 1. 头部三行

- `Trx id counter`：下一个事务 id；
- `Purge done for trx's n:o`：purge 已推进到哪里——**这个数字与 `Trx id counter` 的差距**能看出 purge 落后程度；
- `History list length`：undo 版本链上未清理的版本数。它是长事务最直观的报警器：正常 OLTP 几百到几千；持续增长到几十万、几百万，一定存在长事务/大查询/未提交的 `REPEATABLE READ` 会话，或者有复制延迟导致 purge 不能推进。注意：**它是全局值，不能定位到具体事务**，定位要看 `information_schema.INNODB_TRX`（按 `trx_started` 排序）和 `data_locks`。

### 2. 事务块

| 字段 | 含义 |
|---|---|
| `ACTIVE 12 sec` | 事务开始至今（或等待至今）的秒数；`LOCK WAIT 5 sec` 表示正在等锁 |
| `starting index read` / `updating` / `deleting` / `inserting` / `fetching rows` | 当前步骤 |
| `mysql tables in use 1, locked 1` | 涉及的表数与加锁的表数 |
| `LOCK WAIT` | 正在等行锁（这时下方会有 `waiting for ... lock` 的描述） |
| `N lock struct(s), heap size ..., M row lock(s)` | 锁结构数量与行锁数量；**锁结构数常常比行锁数更能说明问题**（每张表一个锁结构，几十个 lock struct 往往意味着扫了很多索引） |
| `undo log entries` | 该事务产生的 undo 记录数——大事务的直接证据 |
| `MySQL thread id ... query id ...` | 对应 `processlist`/`performance_schema` 的定位键 |

`waiting for ... lock` 后面的内容会有 `lock_mode X locks rec but not gap waiting` 之类的模式说明。**但默认情况下，行锁的详细列表不会出现在输出里**，需要：

```sql
SET GLOBAL innodb_status_output_locks = ON;
```

打开后输出会包含 `RECORD LOCKS space id ...` 的细粒度信息（同时输出体积会暴涨，记得关掉）。生产定位更快的方式是直接查：

```sql
-- 当前所有锁
SELECT * FROM performance_schema.data_locks\G
-- 当前锁等待关系
SELECT * FROM performance_schema.data_lock_waits\G
-- 阻塞链（谁堵了谁）
SELECT w.REQUESTING_ENGINE_TRANSACTION_ID AS waiting_trx,
       wt.trx_mysql_thread_id              AS waiting_thread,
       wt.trx_query                        AS waiting_query,
       w.BLOCKING_ENGINE_TRANSACTION_ID   AS blocking_trx,
       bt.trx_mysql_thread_id              AS blocking_thread,
       bt.trx_query                        AS blocking_query
FROM performance_schema.data_lock_waits w
JOIN information_schema.INNODB_TRX wt
     ON wt.trx_id = w.REQUESTING_ENGINE_TRANSACTION_ID
JOIN information_schema.INNODB_TRX bt
     ON bt.trx_id = w.BLOCKING_ENGINE_TRANSACTION_ID;
```

`data_lock_waits` 的 `REQUESTING_ENGINE_TRANSACTION_ID` / `BLOCKING_ENGINE_TRANSACTION_ID` 是 8.0 里最稳的关联入口；`INNODB_TRX` 上的 `trx_wait_started` 只能告诉你「等了多久」，不能告诉你「被谁堵」。历史上确实存在过按 `trx_wait_started_trx_id` 之类列去关联的写法，但那些列并不稳定存在，别抄。

### 3. 截断陷阱

`TRANSACTIONS` 段只列出**有限数量**的会话（未启动的会话也会各占一个 `---TRANSACTION` 块，白白占篇幅），真正有几十万活跃事务时不可能靠它看全。**它适合「确认现象」，不适合「枚举全集」**。全集永远走 `information_schema.INNODB_TRX`。

---

## 四、五个段落联合判读

| 现象 | 可能的信号组合 | 优先看什么 |
|---|---|---|
| 服务整体卡顿，接口延迟全线上涨 | `SEMAPHORES`：OS waits 占比高；`BUFFER POOL`：hit rate 下降、`Free buffers` 很低、`queries inside InnoDB` 增加；`LOG`：`Log flushed up to` 与 `Last checkpoint at` 差距大 | buffer pool 是否太小、是否有大量脏页刷盘、是否发生 checkpoint 抖动 |
| 单条 UPDATE 一直不返回 | `TRANSACTIONS`：某个块 `LOCK WAIT`，`lock struct(s)` 很多；`data_lock_waits` 显示阻塞者在跑 SELECT/UPDATE | 阻塞者的 `trx_started`、`trx_query`；检查是否缺索引/隐式转换导致锁范围大 |
| 磁盘 IO 高但 QPS 不高 | `FILE I/O`：pending aio 高；`LOG`：checkpoint 落后；`Buffer pool`：`Modified db pages` 高、`Pending writes` 高 | `innodb_io_capacity`、`innodb_max_dirty_pages_pct`、是否大事务一次性产生海量脏页 |
| undo 表空间膨胀 | `History list length` 持续增长；`Purge done` 停滞 | 长事务、`REPEATABLE READ` 下未提交的只读事务、复制延迟、`innodb_purge_threads` |
| 偶发 1~2 秒尖刺 | `SEMAPHORES`：`RW-sx`/`RW-excl` 的 `OS waits` 突增；`LOG`：`Log sequence number - Log flushed up to` 大 | page latch 热点、大事务 commit 刷盘、redo 刷盘阻塞 |

**注意「queries inside InnoDB」**：它表示正在 InnoDB 内部执行的查询数（含正在排队的 `queries in queue`）。正常情况下接近 CPU 并发度；如果 `queries in queue` 长期 > 0 且增大，说明进入 InnoDB 的请求已经开始排队，这是「引擎处理不过来」的强信号，比 CPU 使用率更直接。

---

## 五、Java 侧采集：解析 + 差分 + 告警

### 1. 解析

不依赖任何第三方库，按「标题行 + 虚线」切段：

```java
import java.sql.*;
import java.util.*;
import java.util.regex.*;

public class InnoDbStatusParser {

    private static final Pattern WAIT_ARRAY =
            Pattern.compile("OS WAIT ARRAY INFO: reservation count (\\d+), signal count (\\d+)");
    private static final Pattern MUTEX =
            Pattern.compile("Mutex spin waits (\\d+), rounds (\\d+), OS waits (\\d+)");
    private static final Pattern RW =
            Pattern.compile("RW-(shared|excl|sx) spins[ =](\\d+), rounds[ =](\\d+), OS waits[ =](\\d+)");
    private static final Pattern HISTORY =
            Pattern.compile("History list length (\\d+)");
    private static final Pattern HIT_RATE =
            Pattern.compile("Buffer pool hit rate (\\d+) / (\\d+)");

    public static Map<String, String> sections(String raw) {
        Map<String, String> map = new LinkedHashMap<>();
        String[] lines = raw.split("\\R");
        for (int i = 0; i + 1 < lines.length; i++) {
            String title = lines[i].trim();
            String next = lines[i + 1].trim();
            // 标题行后面紧跟一行等长/更长的 "-----"
            if (!title.isEmpty() && !title.startsWith("-")
                    && next.matches("-{5,}")) {
                StringBuilder sb = new StringBuilder();
                for (int j = i + 2; j < lines.length; j++) {
                    if (j + 1 < lines.length && lines[j + 1].trim().matches("-{5,}")
                            && !lines[j].trim().isEmpty() && !lines[j].startsWith("-")) {
                        break;
                    }
                    sb.append(lines[j]).append('\n');
                }
                map.put(title, sb.toString());
            }
        }
        return map;
    }

    public static long group1(Pattern p, String text, int group) {
        Matcher m = p.matcher(text);
        return m.find() ? Long.parseLong(m.group(group)) : -1L;
    }
}
```

拿到 `SHOW ENGINE INNODB STATUS` 的原始文本：

```java
public static String fetchStatus(Connection conn) throws SQLException {
    try (Statement st = conn.createStatement();
         ResultSet rs = st.executeQuery("SHOW ENGINE INNODB STATUS")) {
        if (rs.next()) {
            return rs.getString("Status"); // 列名是 Type/Name/Status
        }
        return "";
    }
}
```

### 2. 差分才是重点

因为所有计数都是累计值，直接拿绝对值做阈值告警必然误报（重启归零也会误判）。做法：每 15 秒采一次，缓存上一次的原始计数，计算 `delta`：

```java
public record Snapshot(long ts, long reservation, long signal, long spinWaits,
                       long mutexOsWaits, long historyListLength, int hitRate) {}

public double osWaitRatio(Snapshot prev, Snapshot cur) {
    long dSpin = cur.spinWaits() - prev.spinWaits();
    long dOs = cur.mutexOsWaits() - prev.mutexOsWaits();
    if (dSpin <= 0) return 0;
    return (double) dOs / dSpin;   // > 0.2 就要关注
}
```

### 3. 三条实用的告警规则

| 规则 | 阈值 | 说明 |
|---|---|---|
| `History list length` > 100 万且 10 分钟未下降 | 告警 | 结合 `INNODB_TRX` 给出最老事务的线程 id |
| `OS waits / spin waits` 连续 5 个采样点 > 20% | 告警 | 内部 latch 争用，先看 buffer pool 命中率与热页 |
| `queries in queue` > 0 且连续 3 点 | 告警 | 引擎侧排队 |

**不要在告警里附带整段 `SHOW ENGINE INNODB STATUS`**（通常上百 KB，会把日志/IM 群打爆），只带解析后的关键数字和段落摘要，原始文本落对象存储或本地文件（注意脱敏：`TRANSACTIONS` 段的 `MySQL thread id ... host user query` 含业务 SQL 与主机名）。

### 4. 更稳的替代：优先用 `performance_schema` / `INNODB_METRICS`

`SHOW ENGINE INNODB STATUS` 的错误日志式结构不适合做长期指标。更稳的做法：

```sql
-- 部分指标默认未启用，需先开启
SET GLOBAL innodb_monitor_enable = 'lock_row_lock_current_waits';
SET GLOBAL innodb_monitor_enable = 'module_trx';
SELECT NAME, COUNT, MAX_COUNT, AVG_COUNT FROM information_schema.INNODB_METRICS
WHERE NAME LIKE 'lock_row_lock%';
```

以及 `performance_schema.events_waits_summary_global_by_event_name` 按事件名看 latch 等待（`wait/synch/mutex/innodb/*`、`wait/synch/rwlock/innodb/*`），这才是「按 latch 分类」的观测手段，`SHOW ENGINE INNODB STATUS` 只给了总数。

---

## 六、踩过的坑

1. **权限**：`SHOW ENGINE INNODB STATUS` 需要 `PROCESS` 权限；很多只读账号没有，监控脚本报空。
2. **`Status` 列名固定但格式会变**：MySQL 8.0 与 MariaDB 的段落顺序/字段名都不同，解析器要容错（找不到就用 `-1`，不要 `NullPointerException`）。
3. **`innodb_status_output_locks` 忘了关**：输出放大约 10 倍，且有轻微开销；定位完立刻关。
4. **长输出被截断**：锁详情打开后，状态缓冲区的上限会触发截断，看到一半的锁列表不代表没有别的锁。
5. **统计不是 100% 崩溃安全**：它们存在内存里，且不是原子快照——多段之间可能对不齐；用 `trx_started` 等时间字段交叉验证。
6. **误把 `signal count` 当 QPS**：它是唤醒次数，不是业务指标。
7. **在 Python/Java 监控里直接 `\G`**：`\G` 是 mysql 客户端的排版指令，走 JDBC 时不要带。
8. **在从库排查主从延迟时误用**：复制延迟要看 `SHOW REPLICA STATUS` 与 `performance_schema.replication_applier_status_by_worker`，InnoDB 状态里的 History list length 只是间接现象。

---

## 七、面试追问

**Q1：`SHOW ENGINE INNODB STATUS` 里 `SEMAPHORES` 的 `OS waits` 高，说明什么？怎么处理？**
说明 InnoDB 内部 latch 自旋失败、线程进入内核睡眠的次数多。处理顺序是：先确认是不是「引擎压力大」的表象（buffer pool 太小、热页争用、大事务导致脏页刷盘/checkpoint 抖动），再看 `performance_schema.events_waits_summary_global_by_event_name` 定位具体 latch（`buffer pool`、`log`、`fil`），最后才考虑 `innodb_sync_spin_loops`/`innodb_spin_wait_delay`。直接调自旋参数通常治标不治本。

**Q2：`History list length` 很大，但它只是全局值，怎么定位到具体事务？**
`information_schema.INNODB_TRX` 按 `trx_started` 排序（最老的在最前），结合 `trx_state`、`trx_rows_modified`、`trx_query`；再用 `performance_schema.data_locks` 看它持有哪些锁；也要查 `trx_is_read_only`——很多「只读事务」在 `REPEATABLE READ` 下因为未提交而阻止 purge。

**Q3：`TRANSACTIONS` 段里的 `0 lock struct(s)` 是不是表示没锁？**
不是。`not started` 的会话也会列出（0 个锁结构）；在真正的活跃事务中，`lock struct(s)` 表示锁结构数量（每张表一个），行锁数量在 `row lock(s)`。要拿准确锁集合，必须查 `performance_schema.data_locks`。

**Q4：为什么我打开 `innodb_status_output_locks=ON` 之后输出里仍然没有期望的锁？**
三个可能：事务已经不阻塞了（快照时已释放）；锁在 `SHOW ENGINE INNODB STATUS` 的缓冲区里被截断；或者你看的是「正在等待」的事务而阻塞者属于别的段。用 `data_locks`/`data_lock_waits` 更可靠。

**Q5：`queries inside InnoDB` 为 0 但 CPU 很高，说明什么？**
说明 CPU 不在 InnoDB 内部（可能是 SQL 解析/优化阶段、结果集发送、应用侧序列化、或者大量轻量查询已经返回）。这时应配合 `performance_schema` 的 digest 统计和 Java 侧 profile，而不是继续看 InnoDB 内部。

---

## 结语

`SHOW ENGINE INNODB STATUS` 的价值在于「一个命令同时给出引擎心跳的三个维度」：**内部 latch 的争用、用户事务的持锁、buffer pool/redo 的压力**。它的局限也很明确：快照、截断、非结构化、累计计数。

工程化的用法只有一条路：**把关键段落解析成少量指标（差分后），其余一律交给 `performance_schema` / `information_schema`**；而它的原始文本，只在人排查时当作「现场笔录」看——这时请记得先看 `TRANSACTIONS` 的 `trx_started` 和 `History list length`，再看 `SEMAPHORES` 的 `OS waits` 比例，最后才看 `LOG` 与 `BUFFER POOL` 的数字。
