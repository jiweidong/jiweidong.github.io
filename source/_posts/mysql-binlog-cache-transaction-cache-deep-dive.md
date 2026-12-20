---
title: 【MySQL 底层】binlog 事务缓存深度解析：binlog_cache_size、临时文件落盘与 binlog_cache_disk_use 治理
date: 2026-12-20 08:00:00
tags:
  - MySQL
  - binlog
  - 事务
  - 性能优化
  - 面试
categories:
  - MySQL
  - 数据库底层
author: 东哥
---

# 【MySQL 底层】binlog 事务缓存深度解析

## 面试官：一个事务的 binlog 是怎么进到 binlog 文件里的？是边执行边写吗？

很多人答「提交的时候写 binlog」。这句话没错，但漏掉了中间那一层——**binlog cache**。漏掉这一层，就解释不了下面这些线上现象：

- `Binlog_cache_disk_use` 一直在涨，`/tmp` 莫名其妙被写满；
- 一批 5 万行的 `INSERT ... SELECT` 提交特别慢，但 CPU 和磁盘 util 都不高；
- 有人把 `binlog_cache_size` 从 32K 调到 512M，结果内存先炸了；
- 同样的批量任务，在开发环境很快，在从库上更慢。

这篇把 binlog 缓存这条链路拆开：两个缓存、三级存储、一组状态变量、一个真实的大事务治理方案。

---

## 一、binlog 写入路径：cache 是必经的一站

一个事务在 InnoDB 里执行时，redo 是边做边写的（log buffer → redo 文件），但 **binlog 不是**。binlog 是逻辑日志，必须保证「一个事务的 binlog 是一个完整整体」——要么全部写进 binlog 文件，要么一点都不写。所以 MySQL 的做法是：

1. 事务执行期间，产生的 binlog event（Table_map、Write_rows、Update_rows、Xid……）先追加到**当前连接的私有 binlog cache**；
2. 事务提交时，在 binlog 提交路径（ordered commit）里把 cache 内容 flush 到 binlog 文件；
3. 按 `sync_binlog` 的配置决定是否 fsync。

```
事务执行
   │  event 追加
   ▼
[ 连接私有 binlog cache ]  ← binlog_cache_size 控制内存部分
   │  超过阈值就写临时文件
   ▼
[ tmpdir 临时文件 ]        ← binlog_cache_disk_use 计数
   │  commit 时 flush
   ▼
[ binlog 文件 ]  ──sync_binlog──▶ 磁盘
   │  binlog_order_commits=ON 时按提交顺序落盘
   ▼
[ 从库 IO 线程 / CDC / binlog 订阅 ]
```

关键点：**cache 是 per-connection 的**（准确说是 per-THD）。这样做的目的是避免所有事务抢同一块缓冲，但代价是内存按连接数放大，这一点后面会算账。

---

## 二、两个 cache：transaction cache 与 statement cache

`binlog_cache_mngr` 里其实挂着两个 IO_CACHE：

| 缓存 | 控制参数 | 装什么 | 对应状态变量 |
|---|---|---|---|
| transaction cache | `binlog_cache_size` | 事务块内修改**事务型表**（InnoDB）产生的 event | `Binlog_cache_use` / `Binlog_cache_disk_use` |
| statement cache | `binlog_stmt_cache_size` | 非事务型语句（MyISAM 等非事务表）产生的 event | `Binlog_stmt_cache_use` / `Binlog_stmt_cache_disk_use` |

几个容易混淆的点：

- **ROW 格式下，行变更事件进的是 transaction cache**。所以 `binlog_format=ROW` 并不等于"不用 binlog cache"，恰恰相反，大事务产生的行事件体积往往是语句格式的数倍。
- **一个事务里混用 InnoDB 和 MyISAM**，两类事件分别进两个 cache，两边都可能溢出。
- **DDL 走 statement cache**。`ALTER TABLE` 这类隐式提交的语句本身不进事务 cache，但如果它很大（比如带 `INSERT ... SELECT` 的 `CREATE TABLE`），你会在 stmt cache 的计数器里看到它。
- 两个 cache 的默认值都是 **32768（32KB）**，最小值 4096。

---

## 三、溢出：内存装不下就落临时文件

当事务 cache 的字节数超过 `binlog_cache_size`，MySQL 不会报错，而是悄悄做一件事：**把 cache 的存储介质从内存切换成 tmpdir 下的临时文件**。

后续事件继续追加到临时文件；提交时从临时文件读出来，再 flush 到 binlog 文件。也就是说，一个超大事务在提交路径上多了一次「写临时文件 + 读临时文件」的完整 IO 往返。

```bash
# 现象确认：大事务执行期间能看到 8.0 里以 ML 前缀命名的 binlog cache 临时文件
$ ls -l /tmp | grep -i " ML" 
-rw-r----- 1 mysql mysql  1073741824 Dec 20 03:11 ML12ab34
# 同时确认 tmpdir 指向
mysql> SELECT @@tmpdir;
```

监控上，靠的是四个只增不减的全局计数器：

```sql
SHOW GLOBAL STATUS LIKE 'Binlog%cache%';
```

| 变量 | 含义 |
|---|---|
| `Binlog_cache_use` | 使用过 transaction cache 的事务数 |
| `Binlog_cache_disk_use` | 其中**溢出到临时文件**的事务数 |
| `Binlog_stmt_cache_use` | 使用过 statement cache 的语句数 |
| `Binlog_stmt_cache_disk_use` | 其中溢出到临时文件的语句数 |

`Binlog_cache_disk_use / Binlog_cache_use` 就是**事务缓存溢出率**。这个指标是累计值，看**每分钟增量**才有意义：

```sql
-- 两次采样相减，得到统计窗口内的溢出率
SELECT
  (SELECT VARIABLE_VALUE FROM performance_schema.global_status WHERE VARIABLE_NAME='Binlog_cache_disk_use') AS disk_use,
  (SELECT VARIABLE_VALUE FROM performance_schema.global_status WHERE VARIABLE_NAME='Binlog_cache_use')      AS cache_use;
```

经验阈值（不是标准，是排障时的粗略判断）：

- **溢出率 < 0.1%**：正常，偶发大事务，不用管；
- **0.1% ~ 5%**：有批量任务或大事务，建议定位具体 SQL；
- **> 5% 且持续**：缓存明显偏小或业务在跑「单事务几十万行」的任务，必须处理。

---

## 四、为什么不能直接把 binlog_cache_size 调到 1G

这是面试官最爱追的一刀。答案是**内存按连接数放大**。

一个连接只要开始写 binlog（哪怕只写一行），就会按需申请这块缓冲。粗略的上限是：

```
binlog cache 内存上限 ≈ 并发写事务的连接数 × binlog_cache_size
```

一个 500 连接的实例，`binlog_cache_size=512K` 就是理论上限 256MB；调到 512M，理论上是 250GB —— 当然不会真的全部分配（按需、且事务结束释放缓存是"复用"而非归还 OS），但**只要有一批连接同时跑大事务，这台机器就会先 OOM**。

而且这块内存属于连接线程的私有内存，在 `performance_schema.memory_summary_by_thread_by_event_name` 里能看到 `memory/sql/io_cache` 相关账目；8.0 之后 binlog cache 的内存记录得还算清楚，但很多人不看。

正确的调参思路是**先定位事务大小分布，再定值**：

```sql
-- 找出"行影响数"最大的语句，锁定大事务制造者
SELECT THREAD_ID, EVENT_ID, ROWS_AFFECTED, ROWS_SENT,
       LEFT(SQL_TEXT, 200) AS sql_head
FROM performance_schema.events_statements_history_long
ORDER BY ROWS_AFFECTED DESC
LIMIT 10;
```

拿到 SQL 之后再看三件事：

1. `ROWS_AFFECTED` 是不是几万、几十万级别；
2. `ROWS_AFFECTED / ROWS_SENT` 比值，判断是不是 `UPDATE ... WHERE 全表` 这种扫得多改得也多；
3. 是否带 BLOB/TEXT 大字段（`binlog_row_image=FULL` 时每个更新行都要带上旧值和所有列）。

调参经验值：

| 业务形态 | binlog_cache_size 建议 |
|---|---|
| OLTP 小事务（< 100 行） | 默认 32KB 足够 |
| 有批量导入（1000~5000 行/批） | 256KB ~ 1MB |
| 偶发大事务但改不了代码 | 1MB ~ 4MB，同时务必配 `max_binlog_cache_size` 兜底 |
| 单事务百万行 | 别调缓存，去拆事务 |

---

## 五、max_binlog_cache_size：那个"看起来没用"的安全阀

`max_binlog_cache_size` 默认是 `18446744073709547520`（约 16EB），实际上等于不限制——因为 MySQL 历史上把它设成了一个极大值，防止误伤。

它和 `binlog_cache_size` 的语义**完全不同**：

| 参数 | 作用 | 超限行为 |
|---|---|---|
| `binlog_cache_size` | 内存与临时文件的切换点 | 切到临时文件，**事务继续** |
| `max_binlog_cache_size` | 事务 cache 的硬上限（含临时文件） | 直接报错 `ER_TRANS_CACHE_FULL`，**事务失败** |

生产上建议把它设成一个**远大于 binlog_cache_size、但绝不至于打满磁盘**的值，比如 4G。它是一道保险：与其让某个 bug 写出 200G 的临时文件把 `/tmp` 打满导致全实例不可用，不如让那个事务直接失败。

> 注意：`max_binlog_cache_size` 是**硬失败**，会让业务看到错误。上线前一定要先在灰度库验证，并确认业务侧有重试/拆批逻辑，否则它就是一次事故。

---

## 六、几个容易踩的坑

### 坑 1：tmpdir 和数据目录在同一个盘

默认 `tmpdir=/tmp`，很多容器镜像里 `/tmp` 就是根分区或者 overlayfs 的 upper 层。binlog cache 落盘 + 排序临时文件 + 临时表文件全部挤在同一个盘上，大事务一来磁盘直接写满。

**做法**：把 `tmpdir` 指到独立盘；容器里至少挂一个 `emptyDir`/本地卷；对 tmpdir 的磁盘使用配 80% 告警。

### 坑 2：把 binlog 事务压缩当成"能省 cache"

8.0 的 `binlog_transaction_compression` 压缩的是**提交时写入 binlog 文件的 `Transaction_payload`**，能把 binlog 体积和网络传输降下来（详见《binlog 事务压缩》），但它**不改变事务在 cache 阶段的事件体积**，也不能让 `binlog_cache_size` 不够用的溢出消失。两件事要分别治理。

### 坑 3：从库并行回放会放大缓存内存

并行回放时，每个 worker 线程是一个独立的 THD，各自持有 binlog cache；再加上 `log_replica_updates`（从库也写 binlog）时这些 worker 也要写 binlog，内存和临时文件都会放大。主库上算好的 `binlog_cache_size × 连接数`，到从库要再乘一次 worker 数。

### 坑 4：以为 `binlog_row_image=MINIMAL` 能彻底解决

MINIMAL 只记录主键和前镜像，确实能显著减小行事件体积，但它有两个代价：

- 从库只能做"最小镜像"应用，某些场景（如触发器、审计）会缺字段；
- 下游 CDC 消费到的事件字段不全，容易踩坑。

它是**有效的体积优化**，不是免费的。用之前先确认下游依赖。

---

## 七、Java 侧：把溢出率做成可告警的指标

不要只满足于 DBA 看 `SHOW STATUS`。binlog 溢出率应该出现在应用的监控面板上，因为**大事务通常是应用写出来的**，应用侧最清楚是谁写的。

```java
@Component
public class BinlogCacheMonitor {

    private final JdbcTemplate jdbc;
    private final MeterRegistry meters;
    private long lastUse = -1;
    private long lastDiskUse = -1;

    public BinlogCacheMonitor(JdbcTemplate jdbc, MeterRegistry meters) {
        this.jdbc = jdbc;
        this.meters = meters;
    }

    @Scheduled(fixedDelay = 60_000)
    public void sample() {
        Map<String, Long> s = new HashMap<>();
        jdbc.query("SHOW GLOBAL STATUS LIKE 'Binlog_%cache%'", rs -> {
            s.put(rs.getString("Variable_name"), rs.getLong("Value"));
        });

        long use = s.getOrDefault("Binlog_cache_use", 0L);
        long diskUse = s.getOrDefault("Binlog_cache_disk_use", 0L);

        if (lastUse >= 0) {
            long dUse = use - lastUse;
            long dDisk = diskUse - lastDiskUse;
            double ratio = dUse == 0 ? 0 : (double) dDisk / dUse;

            meters.gauge("mysql.binlog.cache.spill.ratio", List.of(),
                    ratio);
            meters.counter("mysql.binlog.cache.spill.count").increment(dDisk);

            if (dUse >= 100 && ratio > 0.05) {
                log.warn("binlog cache spill: tx={} spilled={} ratio={}，请排查大事务",
                        dUse, dDisk, String.format("%.2f%%", ratio * 100));
            }
        }
        lastUse = use;
        lastDiskUse = diskUse;
    }
}
```

两个细节：

- **一定要用增量算比率**，累计值相除只能得到「建库以来的平均」，永远不报警。
- **上报 `ratio` 时带上实例标签**（`instance` / `cluster`），否则多实例聚合后会被平均值掩盖。

### 代码侧防大事务的三个动作

```java
// 1) 批量写入拆批：单批 500~2000 行是常见甜点区
List<Order> batch = ...;
List<List<Order>> chunks = Lists.partition(batch, 1000);
for (List<Order> c : chunks) {
    jdbcTemplate.batchUpdate(INSERT_SQL, c, 1000, (ps, o) -> { ... });
}

// 2) JDBC 打开 rewriteBatchedStatements，避免 N 次网络往返
// jdbc:mysql://host:3306/db?rewriteBatchedStatements=true

// 3) 大范围更新用主键游标切片，不要一条 SQL 改 50 万行
long lastId = 0;
while (true) {
    int rows = jdbcTemplate.update(
        "UPDATE orders SET status='ARCHIVED' WHERE id > ? AND status='DONE' ORDER BY id LIMIT 2000",
        lastId);
    if (rows == 0) break;
    lastId = jdbcTemplate.queryForObject(
        "SELECT MAX(id) FROM orders WHERE status='DONE' AND id > ? LIMIT 1", Long.class, lastId);
}
```

切片更新比一条大 `UPDATE` 慢不了多少（还更省锁、更省 undo），但每个事务的 binlog 体积从 GB 级降到 KB 级，`binlog_cache_disk_use` 直接归零。

---

## 八、面试追问五连

**Q1：binlog cache 为什么不做成全局共享，像 redo log buffer 那样？**

因为 binlog 需要事务级的完整性与顺序性。共享一块缓冲就要为每个事务维护边界、还要处理多种行事件的交错，锁竞争和实现复杂度都高；redo 是物理日志、追加即可、天然可共享，两者语义不同。代价就是内存按连接放大——这是典型的时间/空间、并发/内存权衡。

**Q2：`Binlog_cache_disk_use` 高但业务说没有大事务，可能是什么原因？**

- 单事务不大但**并发很高**，每个连接都申请了一块 cache？这只会增加 `Binlog_cache_use`，不会增加 disk_use（溢不溢出只跟单事务大小有关）。
- 更可能是：单个事务里循环做了很多次 update（行数看着不多，但每行动作多、`binlog_row_image=FULL` 带上大字段）；
- 或者 DDL、大批量 `DELETE`、`INSERT ... SELECT` 这类隐式大事务；
- 还有一种隐蔽情况：**批量接口被上游按 10 万条一次调用**，业务以为自己在"分页处理"，实际全在一个事务里。

**Q3：临时文件名能告诉我是什么事务吗？**

不能。临时文件只有内容，没有事务身份。定位要靠 `events_statements_history_long` 的行影响数、慢 SQL、以及 `information_schema.innodb_trx` 的 `trx_rows_modified` 三者交叉。DBA 常用的做法是"溢出率报警 → 拉当时段的 binlog → 按事务字节数排序找最大的 XID"。

**Q4：主从切换时 binlog cache 有影响吗？**

有。切换前主库上正在跑的大事务如果在 cache 里溢出了，切换瞬间这些 cache 会消失，应用侧表现为连接中断 + 事务回滚。所以大事务不仅慢，还让**切换的代价变高**；这也是"拆小事务"在高可用上的价值。

**Q5：`binlog_cache_size=0` 行不行？**

不行，最小 4096。而且把内存部分关掉意味着所有事务都走临时文件，等于把"缓存"这个设计彻底废弃，纯属给自己加 IO。

---

## 九、一页速查

| 关注点 | 结论 |
|---|---|
| 写在哪 | 每个连接私有的 trx cache / stmt cache |
| 内存参数 | `binlog_cache_size`、`binlog_stmt_cache_size`，默认 32KB |
| 溢出后 | 落 `tmpdir` 临时文件，事务仍成功 |
| 硬上限 | `max_binlog_cache_size`，超了直接失败 |
| 关键指标 | `Binlog_cache_disk_use / Binlog_cache_use` 的**增量比** |
| 内存风险 | 并发事务数 × cache 大小，切忌无脑调大 |
| 根本解法 | 拆事务、批量改写、控制 `binlog_row_image`、避免大范围单 SQL 更新 |
| 附加风险 | tmpdir 盘打满、从库并行回放内存放大、切换回滚成本 |

一句话总结：**`binlog_cache_size` 是"内存换临时文件 IO"的开关，不是"越大越好"的性能旋钮。** 真正该做的是让事务变小，而不是让缓存变大。
