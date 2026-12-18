---
title: 【MySQL 治理】redo 日志空间治理深度实战：innodb_redo_log_capacity、32 个文件与在线扩缩容
date: 2026-12-18 08:00:00
tags:
  - MySQL
  - InnoDB
  - redo log
  - 运维
  - 容量规划
categories:
  - MySQL
author: 东哥
---

# 【MySQL 治理】redo 日志空间治理深度实战

## 前言

MySQL 8.0.30 做了一个不太起眼但很实用的改动：用 `innodb_redo_log_capacity` 一个参数，取代了 `innodb_log_file_size` + `innodb_log_files_in_group` 两个参数。

如果你去 8.0.30+ 的实例上看数据目录，会看到：

```
/data/mysql/#innodb_redo/
├── #ib_redo0
├── #ib_redo1
├── ...
├── #ib_redo31
└── #ib_redo32_tmp
```

32 个文件，不用手动配数量；改容量只要 `SET GLOBAL innodb_redo_log_capacity = ...`，**不需要重启、不需要停库**。而老版本改 `innodb_log_file_size` 要干净停库、备份、重启让 InnoDB 重建 redo 文件，线上很痛苦。

但「可以动态改」不等于「可以随便改」。很多人以为 redo 越大越好，结果磁盘被吃满；也有人缩容发现 status 一直卡在 `Resizing down` 动不了。这篇把 redo 文件的空间模型、32 个文件的布局、扩缩容的实际行为、监控 SQL 和常见坑讲清楚。

（本文讲的是**空间治理**；redo 的写入放大、组提交、checkpoint 机制分别有别的文章展开。）

## 一、先建立模型：redo 是环形日志，不是普通文件

InnoDB 的 redo 是「顺序写、循环用」的：

- 写入 LSN（Log Sequence Number）单调递增；
- 每个 redo 文件覆盖一段 LSN 区间，写完最后一个文件回到第一个；
- 但**不能覆盖还没被 checkpoint 推进到的位置**——那些日志还可能用于崩溃恢复。

所以 redo 空间的有效容量不是「磁盘给了多少」，而是：

> 可用回旋空间 = 总容量 − 当前未被 checkpoint 覆盖的日志量（checkpoint age）

当写入太快、checkpoint 追不上，日志写满，InnoDB 必须**同步推进 checkpoint 并刷脏页**，这时会出现「周期性卡顿」——redo 太小、checkpoint age 逼近容量，写请求就得等刷脏。

这就是 redo 容量的意义：**给 checkpoint 足够的回旋时间，把同步等待变成后台异步刷脏**。

### 1.1 老版本的模型

8.0.29 及之前：

```
innodb_log_files_in_group = 4
innodb_log_file_size = 1G
→ 总容量 4G，文件 ib_logfile0..ib_logfile3
```

- 两个参数相乘才是总大小；
- 数量和大小一旦定了，**改大小必须停库**：InnoDB 在启动时会检查文件大小，不匹配会报错，旧流程是干净 shutdown → 删除/重命名 ib_logfile* → 启动重建（或者改配置后正常重启让 InnoDB 处理）；
- 文件数一般 2~4 个，单文件不能太大。

这套模型的问题是「两个参数联动」「扩容要停机」。

### 1.2 8.0.30+ 的模型

```ini
innodb_redo_log_capacity = 2G
```

- 总容量就是这个参数；
- InnoDB 固定维护 **32 个** redo 文件，每个文件的容量是 `capacity / 32`；
- 文件放在数据目录的 `#innodb_redo` 子目录；
- 未使用的文件带 `_tmp` 后缀（spare files），用于在线扩容/轮转；
- `innodb_log_file_size`、`innodb_log_files_in_group` 被标为 deprecated；**当 `innodb_redo_log_capacity` 被显式设置时，前两个参数不再起作用**。

为什么是 32 个？从工程角度看：

1. **扩缩容的粒度**：只增删文件，不用重建一个巨型文件；
2. **轮转和重用**：文件顺序使用，回收粒度小，不必等一整块 4GB 写完；
3. **并行/IO 分散**：多个文件让刷盘、回收的元数据操作更简单；
4. **避免单文件过大**：某些文件系统/备份工具对超大单文件不友好。

32 这个数字是固定实现的，不能通过参数改成 16 或 64。

## 二、文件布局与命名规则

### 2.1 目录

```sql
SHOW VARIABLES LIKE 'innodb_log_group_home_dir';
SHOW VARIABLES LIKE 'datadir';
```

默认 `innodb_log_group_home_dir` 与数据目录一致，redo 在 `<datadir>/#innodb_redo/` 下。可以单独放到另一块盘（例如把 redo 放在 NVMe 上），此时该目录需要正确权限（`mysql:mysql`）。

### 2.2 文件名

```
#ib_redo0    #ib_redo1    ...    #ib_redo31   #ib_redo32_tmp
```

- `#ib_redoN` 是正在使用或即将使用的文件；
- 后缀 `_tmp` 的是**空闲文件**（spare），不是临时垃圾，删了会影响在线扩容；
- 文件编号会随着轮转递增，所以你看到的编号不一定正好 0~31，也可能出现 `#ib_redo33` 这种——**不要用「目录里必须正好 32 个文件」来判断健康**。

一个实例在运行一段时间后，目录里通常能看到：32 个活跃/备用文件 + 若干 `_tmp`，总数可能略多于 32，这是正常的。

### 2.3 每个文件里存什么

每个 redo 文件有文件头（含格式版本、LSN 等元信息）和一段日志数据区。文件大小约等于 `capacity / 32`，但文件头、对齐会导致「实际大小」与理论值有几百字节差异，所以 `du` 看到的总量与 `innodb_redo_log_capacity` 不完全相等是正常的。

在 MySQL 8.0.30+，`performance_schema.innodb_redo_log_files` 把每个文件的 LSN 区间暴露出来了：

```sql
SELECT LOG_FILE_NAME,
       START_LSN,
       END_LSN,
       SIZE_IN_BYTES,
       IS_FULL,
       CONSUMED_SPACE_IN_BYTES
FROM performance_schema.innodb_redo_log_files
ORDER BY START_LSN;
```

（不同小版本的列可能略有差异，以当前实例的 `DESC` 为准。）

几个读法：

- `START_LSN` / `END_LSN`：该文件覆盖的 LSN 范围；
- `IS_FULL`：该文件是否已经写满；
- `CONSUMED_SPACE_IN_BYTES`：文件内实际已写入的字节数；
- 最后一个未写满的文件通常是当前写入位置。

这比看文件 mtime 可靠得多。

## 三、在线扩缩容：到底发生了什么

### 3.1 修改方式

```sql
-- 扩容到 4G
SET GLOBAL innodb_redo_log_capacity = 4 * 1024 * 1024 * 1024;

-- 查看当前值
SELECT @@innodb_redo_log_capacity / 1024 / 1024 AS capacity_mb;
```

注意：

- 这是 `SET GLOBAL`，**不会写进 my.cnf**，重启后回到配置文件里的值。生产上要同步改配置文件；
- 也有 `SET PERSIST`（8.0 支持 `SET PERSIST innodb_redo_log_capacity = ...`，会写入 `mysqld-auto.cnf`），但很多公司有配置管理，建议按团队的配置流程来；
- 修改本身是**异步**的，命令返回不代表已经完成。

### 3.2 扩容

容量变大时，InnoDB 会：

1. 计算需要增加的文件数/大小；
2. 使用 spare 文件（`_tmp`）或新建文件；
3. 让后续写入逐渐使用新文件；
4. 目录里活跃文件数增加，最终总容量接近新值。

扩容通常很快，对写入影响很小。但要注意磁盘空间：从 2G 扩到 8G 需要额外 6G 可用空间，而 redo 目录所在盘可能同时承载 binlog、数据文件、临时文件，**扩之前先看 `df`**。

### 3.3 缩容

缩容是更容易出问题的方向：

```sql
SET GLOBAL innodb_redo_log_capacity = 512 * 1024 * 1024;
```

InnoDB 不能立即删除「仍然包含有效日志」的文件，必须等 checkpoint 推进、这些文件的 LSN 区间不再需要。因此：

- 如果当前 checkpoint age 很小、写入平稳，缩容可能很快完成；
- 如果有长事务、长只读视图、备份、复制延迟，需要的日志不能回收，缩容会停在 `Resizing down`；
- 极端情况下，如果「当前日志量 > 目标容量」，缩容永远无法完成，直到那些日志被 checkpoint 覆盖。

观察状态：

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_redo_log_resize_status';
-- Idle / Resizing down

SHOW GLOBAL STATUS LIKE 'Innodb_redo_log_capacity_resized';
```

`Innodb_redo_log_capacity_resized` 是「已经实际生效的容量」，对比 `@@innodb_redo_log_capacity` 就能看出还在不在迁移中。

### 3.4 缩容卡住的排查

如果 `Resizing down` 持续很久：

```sql
-- 1. 是否有长事务/长读视图
SELECT trx_id, trx_state, trx_started, trx_mysql_thread_id, trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started
LIMIT 10;

-- 2. 复制是否卡住（从库）
SHOW REPLICA STATUS\G
-- 关注 SQL 线程、Last_SQL_Error、Seconds_Behind_Source

-- 3. checkpoint 与当前 LSN 的差距
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Innodb_redo_log_current_lsn',
  'Innodb_redo_log_checkpoint_lsn',
  'Innodb_redo_log_flushed_to_disk_lsn'
);
```

如果 `current_lsn - checkpoint_lsn` 远大于目标容量，那说明**必须等这些日志被刷脏、checkpoint 推进**。处理方向是：

- 杀掉明确的长事务（谨慎）；
- 等待大备份/大查询结束；
- 解决复制延迟；
- 如果实在等不了，先接受当前容量，改时间窗口再缩。

**不要**为了缩容去删除 `#innodb_redo` 下的文件，也不要在实例运行时手动 rename——InnoDB 会报错甚至损坏。

### 3.5 容量变更的边界

- 最小容量：8MB（官方 lower bound，按版本可能变化）；
- 最大容量：受平台和文件系统限制，实际建议控制在几十 GB 内；
- 目标容量必须是 32 的倍数？文档没有要求用户对齐，InnoDB 会按自己的规则分配，但你**不要**手工去凑文件大小。

## 四、容量该定多大

这不是拍脑袋，可以按写入峰值算。

### 4.1 估算公式

```
目标容量 ≈ 峰值 redo 写入速率 × 期望的回旋时间 × 安全系数
```

- 峰值写入速率：`Innodb_redo_log_current_lsn` 的增量 / 时间；
- 期望回旋时间：业务能接受的「checkpoint 落后多久」；
- 安全系数：1.2~1.5。

举例：峰值 10MB/s，希望有 30 分钟回旋：

```
10 MB/s × 1800 s = 18GB → 容量 24GB
```

但注意：**redo 容量大不等于 checkpoint age 一定大**。checkpoint age 还受 `innodb_io_capacity`、`innodb_max_dirty_pages_pct`、脏页产生速度约束。如果刷脏能力足够，checkpoint 会跟上，redo 不会用到满。容量是「上限」，是给突发写入的缓冲，不是「越大越好」。

### 4.2 经验区间

| 场景 | 写入特征 | 建议容量 |
|---|---|---|
| 小型业务库 | 峰值 < 1MB/s | 1~2GB |
| 中型 OLTP | 峰值 5~20MB/s | 4~8GB |
| 高写入 | 峰值 50MB/s+ | 16~32GB，配合 `innodb_io_capacity` 调整 |
| 批量导入/大事务 | 瞬时很高 | 临时增大 + 降低单事务大小 |

但还有几个反向约束：

- **崩溃恢复时间**：实例崩溃后要从 checkpoint 重放到 LSN 末尾，日志越多，恢复越久（还要回放未刷脏的页）；
- **磁盘成本**：redo 是双份/多份存储预算的一部分；云盘上容量也是钱；
- **备份/克隆**：物理备份包含 redo，体积会变大；
- **误配置风险**：从 100MB 直接设 100GB 可能撑爆磁盘，且缩回来很慢。

### 4.3 不要忽略的配套参数

```ini
innodb_redo_log_capacity = 8G
innodb_buffer_pool_size = 32G
innodb_io_capacity = 2000          # 刷脏能力，按盘调整
innodb_io_capacity_max = 4000
innodb_max_dirty_pages_pct = 90
innodb_max_dirty_pages_pct_lwm = 10
innodb_flush_log_at_trx_commit = 1  # 持久性优先
innodb_log_writer_threads = ON      # 8.0.22+
innodb_log_buffer_size = 64M
```

如果 `innodb_io_capacity` 只有 200 而磁盘能跑 5000 IOPS，刷脏跟不上，redo 再大也会周期性写满。另一方面，`innodb_flush_log_at_trx_commit=1` 下每次提交都刷 redo，刷盘延迟会直接体现为事务延迟，这时需要看的是 `Innodb_redo_log_flushed_to_disk_lsn` 与 `current_lsn` 的差。

## 五、监控：把「redo 健康度」做成指标

### 5.1 基础状态

```sql
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Innodb_redo_log_current_lsn',
  'Innodb_redo_log_flushed_to_disk_lsn',
  'Innodb_redo_log_checkpoint_lsn',
  'Innodb_redo_log_logical_size',
  'Innodb_redo_log_physical_size',
  'Innodb_redo_log_resize_status',
  'Innodb_redo_log_capacity_resized'
);
```

派生指标：

```
checkpoint_age = current_lsn - checkpoint_lsn
flush_lag      = current_lsn - flushed_to_disk_lsn
age_ratio      = checkpoint_age / innodb_redo_log_capacity
```

告警建议：

| 指标 | 阈值 | 含义 |
|---|---|---|
| `age_ratio` | > 0.75 持续 1 分钟 | checkpoint 落后，接近 redo 满 |
| `age_ratio` | > 0.9 | 即将触发同步刷脏，写入可能抖动 |
| `flush_lag` | 持续升高 | 刷盘跟不上（设备慢/提交太多） |
| `resize_status` | 长时间 `Resizing down` | 缩容卡住，检查长事务 |
| `Innodb_redo_log_resize_status` 长期非 Idle | 频繁告警 | 变更未完成 |

### 5.2 Java 侧采集

用 Micrometer + JDBC 定时拉：

```java
@Component
public class RedoLogMetrics {

    private final JdbcTemplate jdbc;
    private final MeterRegistry registry;

    public RedoLogMetrics(JdbcTemplate jdbc, MeterRegistry registry) {
        this.jdbc = jdbc;
        this.registry = registry;
    }

    @Scheduled(fixedDelay = 5000)
    public void scrape() {
        Map<String, Long> s = jdbc.query(
            "SELECT VARIABLE_NAME, VARIABLE_VALUE FROM performance_schema.global_status " +
            "WHERE VARIABLE_NAME LIKE 'Innodb_redo_log_%'",
            rs -> {
                Map<String, Long> m = new HashMap<>();
                while (rs.next()) {
                    try {
                        m.put(rs.getString(1).toLowerCase(), Long.parseLong(rs.getString(2)));
                    } catch (NumberFormatException ignore) { }
                }
                return m;
            });

        long current = s.getOrDefault("innodb_redo_log_current_lsn", 0L);
        long checkpoint = s.getOrDefault("innodb_redo_log_checkpoint_lsn", 0L);
        long flushed = s.getOrDefault("innodb_redo_log_flushed_to_disk_lsn", 0L);
        long capacity = s.getOrDefault("innodb_redo_log_capacity_resized", 1L);

        registry.gauge("mysql.redo.checkpoint.age.bytes",
                (double) (current - checkpoint));
        registry.gauge("mysql.redo.flush.lag.bytes",
                (double) (current - flushed));
        registry.gauge("mysql.redo.age.ratio",
                (double) (current - checkpoint) / Math.max(capacity, 1));
    }
}
```

注意 `global_status` 里这些值都是字符串，且低版本可能不存在某些变量，要做空值兼容。采集间隔不必太密，5~10 秒足够；不要把这个查询放进每个请求链路。

### 5.3 `SHOW ENGINE INNODB STATUS`

```sql
SHOW ENGINE INNODB STATUS\G
```

在 `LOG` 段落里能看到 `Log sequence number`、`Log flushed up to`、`Last checkpoint at` 等。它能快速看一眼「checkpoint 落后多少」，但不如 status 变量适合做监控。

## 六、六个常见坑

### 6.1 改了参数没改配置文件

`SET GLOBAL` 之后实例重启，容量回到原值。如果扩容是为了扛大促，结果大促前机器重启，容量又变回 100MB——这类事故很常见。生产变更必须走配置管理，`SET GLOBAL` 只是临时验证。

### 6.2 磁盘文件系统与目录权限

`#innodb_redo` 目录如果被备份/清理脚本按 `ib_logfile*` 老名字处理，可能误删或漏备；监控要按目录而不是文件名前缀。移动目录后要让 `innodb_log_group_home_dir` 指向正确路径并确保权限。

### 6.3 把 redo 和 binlog 放同一块慢盘

两者都是顺序写+fsync，叠加后 IO 互相争抢。预算允许时分盘或至少确保云盘 IOPS 足够；同时留意 `innodb_flush_method=O_DIRECT` 与文件系统缓存的关系。

### 6.4 用「删文件」解决磁盘满

磁盘满时，`#innodb_redo` 里的 `_tmp` 文件看起来是「没用的」。但它们承担在线扩缩容的备用角色；运行中删除会导致 InnoDB 报错，甚至实例退出。正确处理：扩磁盘/清 binlog/清理临时文件，然后按流程处理 redo。

### 6.5 缩容不考虑长事务

只要有一个长读视图，最老的 LSN 就推进不了，缩容就会一直 `Resizing down`。在缩容前先确认没有长事务、复制正常、备份已结束。实际做法是挑业务低峰，或先接受容量、等长事务自然结束。

### 6.6 误以为扩容能解决所有写入抖动

写入抖动可能来自：

- 刷脏能力不足（`innodb_io_capacity`）；
- 设备 fsync 延迟高（云盘抖动、`%util` 失真）；
- 大事务导致 redo 突增；
- 组提交/`innodb_flush_log_at_trx_commit` 配置；
- `innodb_log_buffer_size` 太小导致频繁小写。

扩容只是增大「缓冲窗口」，不提升设备的写入能力，也不解决大事务本身。治理顺序应是：先定位原因，再决定扩容量。

## 七、容量规划示例（贴一张可复制的表）

| 项 | 数值 | 说明 |
|---|---|---|
| 峰值 redo 速率 | 12 MB/s | 从 LSN 增量算 |
| 期望回旋 | 20 分钟 | 业务可接受 |
| 计算容量 | 12 × 1200 = 14.4GB | |
| 安全系数 | 1.3 | |
| 取值 | 20GB | 向下取到 32 文件可整除即可，不必手工对齐 |
| 磁盘余量 | 至少 1.5× | 扩缩容 + 备份空间 |
| 崩溃恢复评估 | 14.4GB 重放 | 需在压测环境验证恢复时间 |

注意最后一行：**redo 容量直接影响最坏情况恢复时间**，要在预发环境演练「kill -9 后重启」的实际恢复时长，而不是只看参数。

## 八、面试追问

**Q1：8.0.30 之后 redo 为什么是 32 个文件？**
固定实现，便于按文件粒度轮转、回收和在线扩缩容；每个文件大小 = 总容量 / 32，未使用文件以 `_tmp` 后缀存在。

**Q2：`innodb_redo_log_capacity` 和 `innodb_log_file_size` 谁能生效？**
当 `innodb_redo_log_capacity` 被显式设置时以它为准，后者被弃用；如果只设置老参数，InnoDB 会按老参数的乘积换算容量（并可能有上下限约束）。

**Q3：扩容要不要重启？缩容呢？**
都是动态参数，`SET GLOBAL` 即可；但缩容必须等 checkpoint 推进、相关日志不再被需要，可能长时间停在 `Resizing down`。

**Q4：redo 越大恢复越久，为什么还建议调大？**
大 redo 是为了给突发写入和刷脏留出回旋空间，避免写入被同步刷脏卡住；代价是极端崩溃后的重放量可能更大。要根据恢复时间要求和写入特征权衡，不能盲目设大。

**Q5：checkpoint age 很大怎么办？**
先看 `innodb_io_capacity` 是否和磁盘能力匹配、脏页比例是否过高、是否有长事务/长复制延迟；`age_ratio` 接近 1 时会触发同步刷脏，表现为写入周期性抖动。

**Q6：为什么我 `SET GLOBAL` 改了容量，`Innodb_redo_log_capacity_resized` 没变？**
修改是异步的，实际生效要看 `resized` 状态；如果一直在调整中，检查是否在缩容且被长事务阻塞。

**Q7：`#innodb_redo` 里的 `_tmp` 能删吗？**
不能，它们是 spare 文件，参与在线扩容与轮转。清理目录会导致 InnoDB 错误甚至无法启动。

## 九、小结

- 8.0.30+ redo 模型：一个 `innodb_redo_log_capacity`，32 个文件，`#innodb_redo` 目录，`_tmp` 为备用；
- 扩容快、缩容慢，缩容受最老 LSN（长事务/只读视图/复制/备份）约束；
- 容量按「峰值写入 × 回旋时间 × 安全系数」估，配合 `innodb_io_capacity` 和脏页参数看；
- 监控看三个 LSN 的差值与 `age_ratio`，以及 `Innodb_redo_log_resize_status`；
- 最常见的坑是 `SET GLOBAL` 没落配置、磁盘剩余不足、误删 `_tmp`、缩容被长事务卡住。

redo 是 InnoDB 写入路径上最不能出错的一环。把它当成一个需要容量规划和监控的「子系统」，而不是一个可以随手改的数字，很多写入抖动问题会好理解得多。
