---
title: 【MySQL 诊断】Handler_* 状态计数器深度解析：读懂访问路径，算出扫描放大倍数
date: 2027-01-01 08:00:00
tags:
  - MySQL
  - 诊断
  - 性能调优
  - Java
categories:
  - MySQL
author: 东哥
---

# 【MySQL 诊断】Handler_* 状态计数器深度解析

## 前言

有个经典的排查困局：

> DBA：这条 SQL 走索引了啊，`EXPLAIN` 里 `type=ref`、`key=idx_user_id`。
> 开发：那它为什么扫了 200 万行？

`EXPLAIN` 告诉你的是**计划**：走哪个索引、预计扫多少行。它不告诉你**实际**读了多少次、按什么方式读的、回表回了多少次。要回答"实际发生了什么"，最便宜的一手数据就是 `Handler_*` 计数器。

很多团队天天看 `QPS`、`TPS`、`Innodb_rows_read`，却忽略了 `Handler_*`。可恰恰是这组计数器，能把"访问路径"讲清楚：

- 是**全表扫描**（`Handler_read_rnd_next`）还是**索引范围扫描**（`Handler_read_next`）？
- 是**点查**（`Handler_read_key`）还是**排序后按位置读行**（`Handler_read_rnd`）？
- 回表次数是不是被嵌套循环放大了？扫描放大率到底是多少倍？

> 分工说明：`mysql-sys-schema-diagnostic-views-deep-practice.md` 讲的是 `sys` 库那些格式化视图（`statement_analysis` 等）；`mysql-show-engine-innodb-status-semaphore-deep-dive.md` 讲的是 InnoDB 内部分段（信号量、事务段）。本篇只讲**服务层（handler API）的访问路径计数器**，以及怎么用它算账。

## 一、它究竟在统计什么

MySQL 的存储引擎接口叫 `handler`。Server 层要读一行，就要么 `ha_index_read_map()`（按索引键读），要么 `ha_rnd_next()`（按数据文件顺序读）。**每一个这样的 API 调用，都会给对应的全局计数器 +1**。

所以：

| 计数器 | 统计的是 | 单位 |
|---|---|---|
| `Handler_read_key` | 按**键**读一行的请求数 | 次（≈ 行） |
| `Handler_read_rnd_next` | 顺序读**数据文件**下一行的请求数 | 次（≈ 行） |
| `Handler_read_next` | 按**索引顺序**读下一行的请求数 | 次（≈ 行） |
| `Handler_read_rnd` | 按**固定位置**读一行的请求数 | 次（≈ 行） |

它不是：**耗时**（不是 ms）、**IO 次数**（不是页）、**SQL 次数**（不是 query 计数）。它是**"读行方式 × 读行次数"的直方图**。

## 二、四个口径的对照：别把它们搞混

一次全表扫描，四个指标都在涨，但含义完全不同：

| 指标 | 口径 | 100 万行、每页 100 行的全表扫描 |
|---|---|---|
| `Handler_read_rnd_next` | Server 层向引擎要行的次数 | ≈ 1,000,000 |
| `Innodb_rows_read` | InnoDB 读出的行数 | ≈ 1,000,000 |
| `Innodb_buffer_pool_read_requests` | 逻辑读页次数 | ≈ 10,000 |
| 慢日志 `Rows_examined` | 优化器统计的检查行数 | ≈ 1,000,000 |

于是有一个很实用的推导：

```
平均每页行数 ≈ Innodb_rows_read / Innodb_buffer_pool_read_requests
```

聚簇索引这个比值通常在 50~200 之间（和行宽、页填充率有关）。如果某段时间这个比值掉到 5 以下，往往意味着**大量随机回表**（每页只取一两行就走），或者页分裂严重的插入模式。

再一个推导：**扫描放大率**

```
扫描放大率 = Handler 读行总数 / 返回给客户端的行数(Sent_rows)
```

`Sent_rows` 在慢日志里（`Rows_sent`），在性能库里是 `events_statements_summary_by_digest.SUM_ROWS_SENT`。放大率 1 说明精准；放大率 1000 说明为了取 100 行扫了 10 万行 —— 这时候优化器统计信息、索引顺序、`ORDER BY LIMIT` 的下推就都值得怀疑了。

## 三、逐项语义（按重要性排序）

```sql
SHOW GLOBAL STATUS LIKE 'Handler%';
```

| 变量 | 含义 | 高值说明什么 |
|---|---|---|
| `Handler_read_rnd_next` | 顺序读数据文件下一行 | **全表扫描**。最大的一类"坏信号" |
| `Handler_read_next` | 按索引顺序读下一行 | 索引范围扫描 / 覆盖索引扫描，通常是**正常**的 |
| `Handler_read_key` | 按键读一行 | 点查、嵌套循环内层的每次探测。过高 = 连接放大 |
| `Handler_read_first` | 读索引第一个条目 | 全索引扫描（如覆盖索引 `SELECT COUNT(*)`） |
| `Handler_read_prev` | 按索引逆序读上一行 | `ORDER BY ... DESC` 的逆序扫描 |
| `Handler_read_last` | 读索引最后一个条目 | `ORDER BY ... DESC LIMIT` / 取最大值的捷径 |
| `Handler_read_rnd` | 按固定位置读行 | **filesort 之后按位置回读**、无索引 JOIN |
| `Handler_read_rnd_deleted` | 读已被删除的固定位置行 | MyISAM 删除标记；InnoDB 基本为 0 |
| `Handler_update` / `Handler_write` | 更新 / 插入一行 | 写入路径计数，写入量与 `Innodb_rows_inserted` 可对照 |
| `Handler_delete` | 删除一行 | 删除量 |
| `Handler_commit` / `Handler_rollback` | 提交 / 回滚 | 事务数；`rollback` 突然升高要查应用异常路径 |
| `Handler_prepare` | 两阶段提交的 prepare 次数 | binlog 开启后 ≈ 提交数 |
| `Handler_mrr_init` | MRR（多范围读）初始化次数 | 出现即说明用了 MRR 优化（回表排序） |
| `Handler_mrr_key_refills` / `Handler_mrr_rowid_refills` | MRR 缓冲区填充次数 | 值越大说明 MRR 缓冲越小、排序段越多 |
| `Handler_external_lock` | 表级外部锁的请求（打开表时） | 表打开次数相关，通常跟着 `Table_open_cache` 看 |
| `Handler_savepoint` / `Handler_savepoint_rollback` | 保存点操作 | 存过断点回滚的写法（框架常干） |

几条读表经验：

1. **`read_next` 高不是坏事**，它代表"顺着索引读"，这是索引该有的样子；要担心的是 `read_rnd_next` 和 `read_rnd`。
2. **`read_key` 高要结合 QPS 看**：一条 3 表 JOIN 的 SQL 可能产生几十次 `read_key`。所以算 `read_key / Com_select` 的均值，比看绝对值有意义。
3. **`read_rnd` 是 filesort 的指纹**：`ORDER BY` 没命中索引时，先扫一遍拿到行、排序、再按位置回读 —— 每次回读都是 `read_rnd`。
4. **`Handler_commit` 与 `Handler_prepare` 的差值**能侧面反映事务形态（差值大说明有提交没走 2PC，比如只读事务或非事务引擎操作）。

## 四、五种"指纹"，一眼判断访问路径

| 现象（窗口内增量） | 最可能的访问路径 | 下一步查什么 |
|---|---|---|
| `read_rnd_next` 暴涨，`read_key` 几乎不变 | 全表扫描（或大范围分区扫描） | 慢日志 `Rows_examined`、`EXPLAIN` 的 `type=ALL` |
| `read_next` 暴涨，`read_key` 同步涨 | 索引范围扫描 + 回表 | 回表是否可避免（覆盖索引、延迟关联） |
| `read_key` 是 `Com_select` 的几十倍 | 嵌套循环 join 放大 | 驱动表选择、被驱动表的索引、`join_buffer` |
| `read_rnd` 高，`read_first` 低 | filesort 后回读 | `extra: Using filesort`、能否用索引满足排序 |
| `read_first` 高、`read_rnd_next` 低 | 全索引扫描（覆盖索引） | 是否真的需要扫全索引，能否用计数表/汇总表 |

实战里最常见的组合是"`read_rnd_next` 涨 + `read_rnd` 涨"：先全表扫，再排序。这就是典型的"导出报表 SQL 没走索引"。

## 五、怎么测：窗口差分，而不是看绝对值

关键限制：**`Handler_*` 是全局（Global）作用域**，MySQL 8.0 里没有可靠的会话级归因。所以"这条 SQL 扫了多少行"没法直接按会话读出来。两种可行手段：

### 手段一：窗口差分（推荐）

```sql
-- 1) 记录基线（不要在窗口内做别的诊断查询）
SHOW GLOBAL STATUS LIKE 'Handler_read%';

-- 2) 让业务跑一段时间，或单独跑目标 SQL（此时最好没有别的流量）

-- 3) 再取一次，做差值
SHOW GLOBAL STATUS LIKE 'Handler_read%';
```

`FLUSH STATUS` 能把大部分计数器清零（老派做法），但它是**全局动作**，会把实例上其他监控依赖的计数器一起清掉，生产环境不要随手执行。**用差分，不用清零**。

### 手段二：单 SQL 前后差分（低流量环境）

在压测/预发环境，跑一条 SQL 前后各取一次快照，差值几乎就是这条 SQL 的访问路径画像。这在做"索引优化前后对比"时非常有效：

```sql
-- 优化前
SHOW GLOBAL STATUS LIKE 'Handler_read%';
SELECT ... ;   -- 目标 SQL
SHOW GLOBAL STATUS LIKE 'Handler_read%';
-- 优化后再来一遍，对比 read_rnd_next / read_rnd 的下降幅度
```

### 手段三：与 digest 对齐

`performance_schema.events_statements_summary_by_digest` 有 `SUM_ROWS_EXAMINED`、`SUM_ROWS_SENT`、`SUM_NO_INDEX_USED`、`SUM_NO_GOOD_INDEX_USED`、`SUM_SORT_ROWS`，这些是**按 SQL 指纹**给的，虽然不含 Handler 明细，但能告诉你"哪条 SQL 在制造 `read_rnd_next`"：

```sql
SELECT DIGEST_TEXT, COUNT_STAR, SUM_ROWS_EXAMINED, SUM_ROWS_SENT,
       SUM_NO_INDEX_USED, SUM_SORT_ROWS
FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_ROWS_EXAMINED DESC
LIMIT 10;
```

工作流就是：**digest 找凶手 → Handler 差分定性 → EXPLAIN 找原因 → 改索引/改 SQL → 再差分验证**。

## 六、Java 侧：把差分做成指标

生产环境最有价值的做法不是手工查，而是**周期性采样 + 派生指标**。要点：

1. 采样周期要固定（比如 15s），并且**只做一次 `SHOW GLOBAL STATUS LIKE 'Handler%'`**，别顺手查一堆别的（会污染计数器）；
2. 保存上一次快照，算出增量；
3. 暴露**速率**（次/秒）和**派生比率**（放大率），而不是裸计数器；
4. 采样本身也会产生极少量 handler 调用 —— 用"自己的采样量"做个基线修正其实不必要，量级太小，忽略即可。

```java
@Slf4j
@Component
public class MysqlHandlerMetrics {

    private static final List<String> KEYS = List.of(
        "Handler_read_first", "Handler_read_key", "Handler_read_next",
        "Handler_read_prev", "Handler_read_last", "Handler_read_rnd",
        "Handler_read_rnd_next", "Handler_read_rnd_deleted",
        "Handler_update", "Handler_write", "Handler_delete",
        "Handler_commit", "Handler_rollback", "Handler_prepare");

    private final JdbcTemplate jdbc;
    private final MeterRegistry registry;
    private Map<String, Long> last = Collections.emptyMap();
    private long lastAtMs = System.currentTimeMillis();

    public MysqlHandlerMetrics(JdbcTemplate jdbc, MeterRegistry registry) {
        this.jdbc = jdbc;
        this.registry = registry;
    }

    @Scheduled(fixedDelay = 15_000)
    public void sample() {
        Map<String, Long> now = new HashMap<>();
        jdbc.query("SHOW GLOBAL STATUS LIKE 'Handler%'", rs -> {
            String k = rs.getString(1);
            if (KEYS.contains(k)) now.put(k, rs.getLong(2));
        });

        long nowMs = System.currentTimeMillis();
        double seconds = Math.max(1.0, (nowMs - lastAtMs) / 1000.0);

        if (!last.isEmpty()) {
            for (String k : KEYS) {
                long cur = now.getOrDefault(k, 0L);
                long prev = last.getOrDefault(k, 0L);
                long delta = cur - prev;          // 注意：计数器回绕或 FLUSH STATUS 后会为负
                if (delta < 0) {                  // 清零/重启，丢弃本次增量
                    log.warn("Handler counter reset detected: {} {} -> {}", k, prev, cur);
                    continue;
                }
                registry.gauge("mysql_handler_read_per_sec",
                    Tags.of("type", k.replace("Handler_read_", "")),
                    delta / seconds);
            }
            // 派生：全表扫描占读行总量的比例
            long scan = now.getOrDefault("Handler_read_rnd_next", 0L) - last.getOrDefault("Handler_read_rnd_next", 0L);
            long total = 0;
            for (String k : KEYS) {
                if (k.startsWith("Handler_read_")) {
                    total += Math.max(0, now.getOrDefault(k, 0L) - last.getOrDefault(k, 0L));
                }
            }
            if (total > 0) {
                registry.gauge("mysql_handler_full_scan_ratio", (double) Math.max(0, scan) / total);
            }
        }
        last = now;
        lastAtMs = nowMs;
    }
}
```

配套的告警建议（阈值因业务差异大，给的是思路）：

- `mysql_handler_full_scan_ratio` 环比突增 > 2 倍且持续 5 分钟 → 大概率上线了一条没走索引的 SQL；
- `read_rnd` 速率突增 → filesort 变多，查 `SUM_SORT_ROWS`；
- `read_key` 速率 / `Com_select` 速率 > 50 且持续 → JOIN 或回表放大，去查 `SUM_NO_GOOD_INDEX_USED`。

再补一个"指标不是原因"的提醒：`Handler_*` 只有全局维度，所以**它只能定位到"实例级的访问路径变化"**，最终还是要靠 digest + 慢日志定位到 SQL。它的价值在于"**早发现**"——比慢查询阈值触发更早，比 `EXPLAIN` 更贴近事实。

## 七、六个容易读错的场景

**1）诊断查询自己在涨计数器。** 查 `information_schema.TABLES`、`performance_schema` 的某些视图会大量读元数据，直接把 `read_rnd_next` 推上去。做测量窗口时，把这些查询挪到窗口之外。

**2）`SELECT COUNT(*)` ≠ 全表扫描。** InnoDB 选了二级索引做全索引扫描时，涨的是 `read_next`、`read_first`，而不是 `read_rnd_next`。看到 `read_first` 高、`read_rnd_next` 低，不要误判成"没扫表"。

**3）临时表也会计数。** 排序、`GROUP BY`、`DISTINCT` 产生的内部临时表，如果落成 MyISAM/InnoDB 临时表，读写同样计入 handler。所以 `read_rnd_next` 高不一定是"扫了大表"，也可能是**临时表被反复扫描**（经典场景：派生表没有索引 + 大结果集）。

**4）分区表按分区扫。** 分区裁剪没生效时，你看到的是"多个分区各自的全表扫描"，`read_rnd_next` 会高于按总行数的直觉。

**5）并行扫描口径不同。** 8.0 之后 InnoDB 支持并行扫描（`innodb_parallel_read_threads`）。并行路径的计数器口径与单线程不完全一致，**趋势可用，绝对值别当真理**。

**6）`Handler_*` 只覆盖 handler 层。** InnoDB 内部的 page cleaner、change buffer merge、purge 都不经过 handler 接口，它们的开销要在 `Innodb_*` 和 `SHOW ENGINE INNODB STATUS` 里看。两套指标不是替代关系。

## 八、面试追问

**Q1：`Handler_read_rnd_next` 和 `Innodb_rows_read` 有什么区别？**
前者是 Server 层向引擎"要下一行"的次数，覆盖所有存储引擎；后者是 InnoDB 读出的行数。全表扫描时两者接近但不相等（引擎内部另有一些读取不经过 handler；分区/并行也造成差异）。判断"是否全表扫描"看前者更直接，判断"引擎读了多少行"看后者更准。

**Q2：能否判断某条 SQL 具体贡献了多少 `Handler_read_next`？**
8.0 里这些计数器是全局的，不能按会话/语句精确归因。可行路径：低流量环境前后差分；用 digest 的 `SUM_ROWS_EXAMINED` 找嫌疑人；或打开 `slow_query_log` 按 `Rows_examined / Rows_sent` 排序。

**Q3：`Handler_read_key` 特别高，但慢查询里没有明显慢 SQL，为什么？**
高 QPS 的简单点查、或者嵌套循环 join 的内层探测，都会让 `read_key` 线性增长，而单条 SQL 很快，不会进慢日志。这时候要看"单查询平均 read_key"，以及 `Com_select` 的 QPS —— 往往意味着**可以合并的 N+1 查询**。

**Q4：`Handler_read_rnd` 为什么和 filesort 相关？**
filesort 的过程是：扫表/扫索引取出排序键与行指针 → 排序 → 按指针回表读行。最后这一步是"按固定位置读"，正是 `read_rnd`。所以 `read_rnd` 高就是"排序 + 回读"在发生，优化方向是把排序交给索引（`ORDER BY` 走索引顺序）或减少回读（覆盖索引、延迟关联）。

**Q5：`FLUSH STATUS` 后计数器归零，对监控有什么影响？**
所有依赖"单调递增计数器做速率计算"的采集器都会算出负增量或巨大跳变。所以生产上不要用清零来做测量；要用窗口差分，并像上面的代码那样对负增量做丢弃 + 打日志。

## 小结

`Handler_*` 是一组"不性感但极其实用"的计数器：

- **它回答"怎么读的"**：`read_key`（点查）/ `read_next`（索引顺扫）/ `read_rnd_next`（全表扫）/ `read_rnd`（排序回读）；
- **它给得出算式**：扫描放大率、每页行数、单查询平均点查数；
- **它的边界很清楚**：全局维度、不含引擎内部、会被诊断查询污染。

把它和 `Innodb_rows_read`、digest、慢日志四样东西拼起来，你就有了一条完整的诊断链：**指标发现异常 → 指纹判断路径 → digest 定位 SQL → EXPLAIN 找原因 → 改完再差分验证**。这条链跑顺了，比背一百条"索引优化口诀"都管用。
