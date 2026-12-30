---
title: 【MySQL 底层】binlog_stmt_cache 深度解析：非事务语句的语句级缓存、临时文件落盘与大语句拆批
date: 2026-12-30 08:00:00
tags:
  - MySQL
  - binlog
  - binlog_stmt_cache
  - 复制
  - 大事务
  - Java
categories:
  - MySQL
author: 东哥
---

# 【MySQL 底层】binlog_stmt_cache 深度解析：非事务语句的语句级缓存、临时文件落盘与大语句拆批

## 前言：一台从库延迟 40 分钟，最后查到了一张 MyISAM 表

去年帮一个团队查主从延迟，现象很怪：

- 主库 QPS 不高，写入量也不大；
- 从库 `Seconds_Behind_Master` 却持续爬到 2000 秒以上；
- 主库 `iostat` 上 `data` 盘正常，反而 `tmp` 所在盘一直在写；
- `SHOW GLOBAL STATUS LIKE 'Binlog%cache%'` 出来两个数字很扎眼：

```text
Binlog_cache_use            182391
Binlog_cache_disk_use          112
Binlog_stmt_cache_use       992014
Binlog_stmt_cache_disk_use  887311
```

`Binlog_stmt_cache_disk_use` 和 `Binlog_stmt_cache_use` 几乎 1:1。也就是说：**几乎每一条走「语句缓存」的语句，都因为装不下而落盘了**。

最后定位到：有个老业务模块还在用 MyISAM（历史遗留的日志表），每条 `INSERT ... SELECT` 一次写几万行，又在同一个「看起来像事务」的连接里执行。MySQL 的 binlog 缓存其实有**两套**，很多人只知道 `binlog_cache_size`，不知道旁边还有一个 `binlog_stmt_cache_size`——而后者才是这类问题的现场。

这篇文章把这件事讲透：两套缓存各自的边界、非事务语句为什么必须「立刻写」、临时文件怎么落盘、怎么观测、Java 侧怎么从根上拆批。

---

## 一、先分清：binlog 的两套缓存

MySQL 在写 binlog 之前，不会每条事件都直接写文件，而是先在**每连接**的内存缓存里攒着，等事务提交时再整体刷出去（这就是常说的「binlog 先写缓存，提交时落盘」）。这个缓存实际上有两套，按「语句是否能回滚」分流：

| | 事务缓存 | 语句缓存 |
|---|---|---|
| 参数 | `binlog_cache_size` | `binlog_stmt_cache_size` |
| 默认值 | 32KB | 32KB |
| 存什么 | 事务内所有可回滚语句的 binlog 事件（InnoDB 的 DML/DDL…） | 事务内**非事务性语句**的 binlog 事件 |
| 典型语句 | `INSERT/UPDATE/DELETE`（InnoDB） | 对 MyISAM、MEMORY、ARCHIVE、CSV 表的写入；某些 `CREATE/DROP TEMPORARY TABLE` 语义 |
| 写入时机 | 事务 **COMMIT** 时一次写出 | **语句结束就写**（不等提交） |
| 上限参数 | `max_binlog_cache_size` | `max_binlog_stmt_cache_size` |
| 相关计数 | `Binlog_cache_use` / `Binlog_cache_disk_use` | `Binlog_stmt_cache_use` / `Binlog_stmt_cache_disk_use` |

两者都是**按连接懒分配**：会话第一次产生对应类型的 binlog 事件时才去申请这块内存，所以 `max_connections=2000` 的实例，理论上可以把 2000 × (32KB + 32KB) 都吃进去——这是「缓存参数不能乱调大」的第一个原因。

还有一个容易忽略的点：**同一个事务里两类缓存可以同时存在**。一个事务里既更新了 InnoDB 表，又写了 MyISAM 表，那么 InnoDB 部分在事务缓存里等到 COMMIT，MyISAM 部分在语句缓存里**语句一结束就已经写出去了**。

---

## 二、为什么非事务语句必须「立刻写」

这是这个机制最核心、也是面试最爱问的一点。

假设一个事务是这样：

```sql
BEGIN;
INSERT INTO t_innodb(id, v) VALUES (1, 'a');   -- InnoDB
INSERT INTO t_myisam(id, v) VALUES (1, 'a');   -- MyISAM
ROLLBACK;
```

如果 MyISAM 这条也攒到 COMMIT/ROLLBACK 时才处理，会发生什么？

1. 语句执行完，MyISAM 表上的数据**已经物理落盘**了，它没有 undo，回滚不了；
2. 此时如果实例 crash，或者事务最后 `ROLLBACK`；
3. 事务缓存里的 InnoDB 事件被丢弃（正确），但 MyISAM 的写入**已经在主库生效**；
4. 如果 binlog 里也没有这条 MyISAM 事件，从库里就缺了这条数据——主从**永久不一致**，而且没有任何报错。

所以 MySQL 的规则是：**非事务语句的 binlog 事件，语句结束就必须写进 binlog 文件**（严格说：写进 binlog 的写入路径，不再等提交决定去留）。这样即使事务回滚，主库上 MyISAM 的改动也已经在 binlog 里、会被复制到从库，与主库保持一致。

代价也很直接：

> binlog 里会出现「半截事务」——事务部分回滚掉了，但其中的非事务语句仍在。从库回放时看到的就是「一个事务块里混着若干非事务事件」，顺序由主库写入顺序保证。

这解释了两类线上怪现象：

- 明明事务 `ROLLBACK` 了，从库里怎么多了一条数据？（去查是不是有非事务表被混写了）
- 从库延迟上不来也下不去，`tmp` 盘疯狂写？（语句缓存装不下，每次都在往临时文件里倒）

---

## 三、装不下会怎样：临时文件与四个计数器

缓存装不下时，MySQL 会把缓存内容**溢写到临时文件**（在 `tmpdir` 下，名字与 binlog 文件序列相近，容易和真正的 binlog 混淆），等提交/语句结束时再从临时文件搬运到真正的 binlog。

这就是 `Binlog_cache_disk_use` / `Binlog_stmt_cache_disk_use` 的含义：**因为缓存溢出而不得不使用临时文件的事务/语句次数**。注意它们是**累计值**（自实例启动），不是当前值。

一个很实用的判读方式：

```sql
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Binlog_cache_use','Binlog_cache_disk_use',
  'Binlog_stmt_cache_use','Binlog_stmt_cache_disk_use');
```

- `disk_use / use` 接近 0：缓存够用；
- 比值 > 10%：说明有持续的、超过 `binlog_*_cache_size` 的语句/事务在跑；
- 比值接近 1：几乎每条都落盘，说明 `binlog_stmt_cache_size`（或 `binlog_cache_size`）远小于典型语句体积，或者存在「单条语句就是几万行」的写法。

⚠️ 这里有个反直觉的点：**这两个计数器变大，并不代表 binlog 整体变大**。临时文件只是中转，最终 binlog 里的事件总量不变。它代表的是 **IO 放大与延迟**：一次写入变成「写临时文件 → 读出来 → 写 binlog」，而且临时文件通常是 buffered write + fsync，量大时直接打满 `tmpdir` 所在盘。

还有两个常被忽视的边界：

- `max_binlog_cache_size` / `max_binlog_stmt_cache_size` 是**单个连接**的上限。超过会报 `Multi-statement transaction required more than 'max_binlog_cache_size' bytes of storage`（错误 1197），事务直接失败。它是保护机制，别为了「不落盘」把它调到几百 G。
- 8.0 之后默认 `binlog_format=ROW`，行事件本身比语句事件大得多，一条 `UPDATE` 改 10 万行，行事件的体积可能是几十 MB —— 这恰好解释了为什么 ROW 格式下 `Binlog_cache_disk_use` 更容易涨。

---

## 四、五个常见误解与坑

**误解 1：「把 `binlog_stmt_cache_size` 调到 1G 就不落盘了」。**
错在两点：一是每连接懒分配，`max_connections` 大时内存不可控；二是语句本身不会因为缓存变大而变小，一条 200MB 的行事件照样超。正确方向是**限制单条语句改行数**，而不是喂大缓存。

**误解 2：「开了事务，MyISAM 那部分也能回滚」。**
不能。事务只是让 InnoDB 部分可回滚；非事务表的改动已经生效，这也正是它必须立刻写 binlog 的原因。

**误解 3：「临时表（MEMORY 引擎）在事务里也是事务性的」。**
`CREATE TEMPORARY TABLE` 本身有特殊复制语义；MEMORY 引擎表的写入属于非事务路径，会走语句缓存。如果你的业务在大事务里反复写 MEMORY 表（缓存表、中间结果表），语句缓存会持续溢出，`tmp` 盘压力明显。

**误解 4：「`Binlog_stmt_cache_disk_use` 高只影响性能，不影响正确性」。**
影响正确性的地方在**溢出文件写满磁盘**：`tmpdir` 满了会让事务失败、从库 SQL 线程中断。另外，如果溢出文件依赖 `tmpdir` 而 `tmpdir` 在 tmpfs 上，还会占用内存。

**误解 5：「主库开了 `binlog_row_image=FULL`，就没有语句缓存的事了」。**
`binlog_row_image` 只影响行事件的列数，不影响「非事务语句要先写」这条规则。混合引擎场景下语句缓存照旧工作。

---

## 五、观测：SQL + Micrometer

除了上面四个计数器，最有用的是**按会话/按语句定位**。MySQL 没有「每个连接用了多少 binlog cache」的现成视图，但可以从两个方向逼近：

1. **`performance_schema` 的等待事件**：溢出写临时文件时，会话会落在 `wait/io/file/sql/binlog` 或 `wait/io/file/sql/tmp` 上；用 `events_waits_history_long` 按线程聚合，能抓到「哪个会话在大量写 binlog 临时文件」。
2. **`SHOW PROCESSLIST` + 慢日志**：把 `long_query_time` 调低到 1 秒，溢出的大语句基本都会进慢日志（`Rows_examined`/`Rows_sent` 很大）。

把四个计数器做成 Micrometer gauge 的写法（Spring Boot）：

```java
@Component
public class BinlogCacheMetrics {

    private final JdbcTemplate jdbc;
    private final Map<String, AtomicLong> gauges = new ConcurrentHashMap<>();

    public BinlogCacheMetrics(JdbcTemplate jdbc, MeterRegistry registry) {
        this.jdbc = jdbc;
        for (String name : List.of("Binlog_cache_use", "Binlog_cache_disk_use",
                                   "Binlog_stmt_cache_use", "Binlog_stmt_cache_disk_use")) {
            AtomicLong holder = new AtomicLong();
            gauges.put(name, holder);
            Gauge.builder("mysql.binlog.cache", holder, AtomicLong::get)
                 .tag("metric", name)
                 .description("SHOW GLOBAL STATUS 的 binlog cache 计数（累计值）")
                 .register(registry);
        }
    }

    @Scheduled(fixedDelay = 30_000)
    public void poll() {
        jdbc.query("SHOW GLOBAL STATUS", rs -> {
            String name = rs.getString(1);
            AtomicLong holder = gauges.get(name);
            if (holder != null) {
                holder.set(rs.getLong(2));
            }
        });
        // 告警建议用「5 分钟增量」做分母，避免累计值把绝对值看糊涂
    }
}
```

> 实践建议：累计值适合画趋势，告警要基于**窗口增量**。`disk_use` 在 5 分钟内增长超过 N 次、且 `stmt_cache_disk/use > 0.1`，才值得叫人。

---

## 六、Java 侧治理：把大语句拆开

根因既然在「单条语句改太多行」，Java 侧最有效的动作就是**拆批**，并且尽量把非事务表迁到 InnoDB（治本）。

### 6.1 按估算字节拆批

ROW 格式下，一条 `UPDATE` 改 N 行，行事件大小 ≈ N × (行数据字节数 × (1 + 位图与头开销))，再加 `TABLE_MAP` 和事务头。工程上不必抠精确值，用保守估算即可：

```java
public final class BinlogBatchSplitter {
    /** 单批目标字节数：留足余量，避免顶到 binlog_stmt_cache_size（默认 32KB） */
    private static final long TARGET_BYTES = 4 * 1024 * 1024;
    private static final long ROW_OVERHEAD = 64; // 事件头、行头、位图等

    /** 估算单行 binlog 行事件体积：所有列长度之和 + 固定开销，再乘一个保守系数 */
    public static long estimateRowBytes(int columnBytesSum) {
        return (long) ((columnBytesSum + ROW_OVERHEAD) * 1.2);
    }

    public static <T> List<List<T>> split(List<T> rows, int columnBytesSum) {
        long per = estimateRowBytes(columnBytesSum);
        int batch = (int) Math.max(1, TARGET_BYTES / per);
        List<List<T>> out = new ArrayList<>();
        for (int i = 0; i < rows.size(); i += batch) {
            out.add(rows.subList(i, Math.min(rows.size(), i + batch)));
        }
        return out;
    }
}
```

注意 `TARGET_BYTES` 取 4MB 不是因为 4MB 是硬限制，而是：**拆得足够小，才能让 `Binlog_cache_disk_use` 掉下来，同时把主从复制延迟的尖峰削平**。如果你把 `binlog_cache_size` 设在 32KB（默认），任何超过 32KB 的事务都会落盘——这时要么接受「每事务一次临时文件」，要么把缓存调到 4~8MB 并接受内存账，两者取其一，别装作不存在。

### 6.2 别把「非事务」混进大事务

```java
@Transactional
public void importAll(List<Row> rows) {
    jdbc.batchUpdate("INSERT INTO t_innodb ...", rows);   // 可回滚，走事务缓存
    myisamDao.insert(rows);                               // 非事务，走语句缓存且立刻写
}
```

这种写法在混合引擎下是「双缓存同时膨胀」。治理顺序：

1. **先治本**：MyISAM/MEMORY 表迁 InnoDB，或者把临时中间结果放 Redis/本地内存，不进 SQL；
2. **再拆批**：即使都是 InnoDB，也把 10 万行的批量操作拆成 500~2000 行一批，用循环 + 独立事务；
3. **最后才考虑调缓存**：把 `binlog_cache_size`/`binlog_stmt_cache_size` 调到 4~8MB，并同步核算 `max_connections × 单连接缓存` 的内存上限；
4. **监控兜底**：`Binlog_stmt_cache_disk_use` 窗口增量告警。

### 6.3 一个必须知道的「不可回滚」语义

Java 侧如果用 `@Transactional` 包着一个「InnoDB + MyISAM」的混合写，一旦后面抛异常回滚：

- InnoDB 的改动回滚了；
- MyISAM 的改动**不会回滚**，且 binlog 里已经有它。

所以**混合引擎的写操作绝对不要放在同一个业务事务里**，哪怕「看起来都在一个 `@Transactional` 方法里」。这条在代码评审里比任何缓存参数都值钱。

---

## 七、面试追问

**Q1：binlog 为什么要两个缓存，一个不行吗？**
A：因为语句是否可回滚决定了事件何时必须写。可回滚的事务可以等 COMMIT 统一写；不可回滚的必须语句结束就写，否则 crash/回滚会造成主从不一致。两套缓存对应两条写入时机，也对应两组上限与计数。

**Q2：`Binlog_stmt_cache_disk_use` 很大，说明什么？**
A：说明非事务语句的 binlog 事件经常超过 `binlog_stmt_cache_size` 而溢写到临时文件。表现为 tmpdir 写放大、复制延迟尖峰，但不改变 binlog 总量。根因通常是单条语句改行数太多，或大事务里混写非事务表。

**Q3：能不能直接把 `binlog_stmt_cache_size` 调成 1G？**
A：不能这么干。缓存是按连接懒分配的，1G × 几千连接的潜在内存不可接受；而且单条语句可能远超 1G。正确做法是限制单条语句的体量，把缓存当缓冲而不是当仓库。

**Q4：临时文件会不会影响从库？**
A：临时文件本身只在主库，用于中转；影响从库的是两件事：一是主库因为临时文件 IO 慢导致 binlog 输出慢、从库延迟；二是溢出把 `tmpdir` 写满会让主库事务失败，从库随即断流。

**Q5：ROW 格式下还会有语句缓存问题吗？**
A：会。是否走语句缓存取决于**表的引擎是否支持事务**，与 binlog_format 无关。只是 ROW 格式下行事件更大，更容易触发溢出。

---

## 小结

- binlog 有**两套**按连接懒分配的缓存：事务缓存 `binlog_cache_size`、语句缓存 `binlog_stmt_cache_size`；
- 非事务语句（MyISAM/MEMORY 等）的 binlog 事件**语句结束即写**，因为不可回滚，必须保证主从一致——代价是 binlog 里可能出现「半截事务」；
- 溢出会写 `tmpdir` 临时文件，四个 `Binlog_*cache*` 计数器 + `performance_schema` 等待事件是主要观测手段；
- Java 侧治理顺序：**混合引擎根治 → 按字节拆批 → 缓存参数核算 → 增量告警**；
- 记住一句话：**`binlog_stmt_cache` 的容量问题，永远是「语句太大」而不是「缓存太小」**。

下一篇我们聊 InnoDB 缓冲池的重启预热（`ib_buffer_pool` dump/load）——同一个「重启之后慢半小时」的现象，那里是另一套账。
