---
title: 【MySQL 治理】单连接资源上限深度解析：connection_memory_limit、max_execution_time 与资源组
date: 2026-12-15 08:00:00
tags:
  - MySQL
  - 数据库
  - 资源治理
  - Java
  - 性能调优
categories:
  - MySQL
author: 东哥
---

# 【MySQL 治理】单连接资源上限深度解析：connection_memory_limit、max_execution_time 与资源组

## 前言

`max_connections` 这个参数，几乎每个 DBA 都调过，但它的语义是「**允许多少个连接同时存在**」，不是「允许它们消耗多少资源」。一个开了 1000 个连接、每个连接跑一条带 `filesort` 的大查询的实例，和 1000 个空闲连接的实例，看起来 `Threads_connected` 一模一样，实际内存可能差几十倍。

MySQL 在 8.0.28 之后补齐了**连接级内存记账与限额**（`connection_memory_limit`），再加上更早就有的 `max_execution_time` 和 8.0 的资源组，才凑齐了「单连接三个维度的治理」：**内存、时间、CPU**。

这篇把这三个维度拼成一套可以落地的方案，并给出 Java 侧（HikariCP + Connector/J）的执行细节。

## 一、先算账：一个连接到底能吃掉多少内存

MySQL 的内存分两大类，**只有第一类能按连接归属**：

| 类别 | 归属 | 例子 |
| --- | --- | --- |
| 连接私有内存 | 可按 thread 记账 | `sort_buffer_size`、`join_buffer_size`、`read_buffer_size`、`read_rnd_buffer_size`、`net_buffer_length`、解析/优化过程分配、临时表（内存引擎部分）、预处理语句缓存 |
| 全局共享内存 | 不能归属到连接 | InnoDB Buffer Pool、redo log buffer、Lock tables、table cache、Performance Schema 自身内存 |

所以「连接级内存上限」管不到 Buffer Pool —— 它管的是**一条 SQL 的执行期内存**，而这恰恰是最容易把单机打爆的部分。

典型的放大链路：

```sql
-- 每个连接都会申请 sort_buffer_size，并发 500 就是 500 × 2MB = 1GB
SELECT * FROM t WHERE user_id = ? ORDER BY created_at DESC LIMIT 20;
```

如果 `sort_buffer_size` 被设成了 16MB、`join_buffer_size` 也是 16MB，一条多表 join 的 SQL 峰值能到几十 MB；再乘以连接数，就是「内存暴涨但 Buffer Pool 命中率正常」的经典现场。

## 二、connection_memory_limit：连接级内存的硬上限

8.0.28 引入的三个变量：

| 变量 | 作用域 | 语义 |
| --- | --- | --- |
| `connection_memory_limit` | global/session（以版本文档为准） | **单个连接**可用的最大内存，单位字节，0 表示不限 |
| `global_connection_memory_limit` | global | 所有连接可用内存的总和，单位字节，0 表示不限 |
| `connection_memory_chunk_size` | global/session | 记账粒度，把零碎分配向上取整到 chunk，越大开销越小、约束越粗 |

```sql
-- 单连接 256MB，全局 8GB，按 8KB 记账
SET GLOBAL connection_memory_limit = 268435456;
SET GLOBAL global_connection_memory_limit = 8589934592;
SET GLOBAL connection_memory_chunk_size = 8192;

-- 查当前值
SHOW VARIABLES LIKE '%connection_memory%';
```

### 2.1 超限了会发生什么

这是最容易被误解的点：**MySQL 不会杀连接**。超限时行为是「拒绝新的内存分配」，导致当前语句因资源不足而失败（具体错误码与文案随版本，务必在测试环境用真实压测验证），连接本身仍在，后续小语句还能继续跑。

这带来两个运维后果：

1. **对业务是「部分失败」而不是「连接断开」**：应用侧要能识别这类错误并按降级处理，不能当成数据库挂了。
2. **不会自动恢复现场**：一个大查询被拒后，连接池里的连接还是脏的（可能有未提交事务、临时表），需要业务 rollback 后再继续。

### 2.2 它统计什么、不统计什么

- 统计：该连接在 Performance Schema 内存探针下的分配（排序、哈希 join、临时表、解析等）；
- 不统计：InnoDB Buffer Pool、redo log、全局缓存、OS page cache，以及引擎内部线程的分配；
- 精度：`connection_memory_chunk_size` 决定粒度。把 chunk 设得很大（比如 1MB）会让「实际用 3KB、记账算 1MB」的情况变多，多连接场景下会过早触发；设得太小则记账开销增加。

所以这条线要配合 `sort_buffer_size` 这类参数一起治理：**先把 buffer 参数的默认值拉回理性区间，再设连接上限兜底**。只设上限不改 buffer，等于让查询更容易失败，而不是更容易成功。

### 2.3 监控：谁在用内存

```sql
-- 当前每个连接的已用/峰值（sys 视图）
SELECT thread_id, user, current_allocated, current_max_alloc, total_allocated
FROM sys.memory_by_thread_by_current_bytes
ORDER BY current_allocated DESC
LIMIT 10;

-- 按事件类型看某个连接的内存构成
SELECT event_name, current_allocated, current_max_alloc
FROM performance_schema.memory_summary_by_thread_by_event_name
WHERE thread_id = (SELECT thread_id FROM performance_schema.threads WHERE processlist_id = ?)
ORDER BY current_allocated DESC
LIMIT 20;
```

`current_max_alloc` 比 `current_allocated` 更有价值：峰值才是决定 `connection_memory_limit` 该设多少的依据。用它做一周的分位数统计（P95/P99），再留 1.5~2 倍余量定阈值，比拍脑袋靠谱。

## 三、max_execution_time：给只读查询装个闹钟

内存管不住「时间去换空间」的查询 —— 一个不断扫描、不断增长的 `ORDER BY`，内存会慢慢涨到上限。时间维度用 `max_execution_time`：

```sql
-- 会话级：5 秒
SET SESSION max_execution_time = 5000;

-- 语句级：优化器 hint
SELECT /*+ MAX_EXECUTION_TIME(1000) */ count(*)
FROM orders WHERE tenant_id = 42 AND created_at > '2026-01-01';
```

几个必须知道的边界：

1. **只对只读 SELECT 生效**。`INSERT ... SELECT`、`UPDATE`、`DELETE`、DDL 不受它限制 —— 写操作只能用不同手段（`innodb_lock_wait_timeout`、`lock_wait_timeout`、外部 KILL）。
2. **只在执行期检查，不是硬中断**。它依赖执行过程中周期性的检查点，因此「超时」的判定和「实际墙钟时间」会有偏差；锁等待、IO 等待是否计入，不同版本行为不同，生产要用真实慢 SQL 验证。
3. **报错是 3024**：`Query execution was interrupted, maximum statement execution time exceeded`。应用侧要识别并映射成「查询超时」，而不是「未知异常」。
4. **存储程序内的语句可能不生效**，需要单独测试；`max_execution_time` 也不会影响已经进入的存储函数循环。

对比一下三个容易混淆的「超时」：

| 参数 | 限制对象 | 典型场景 |
| --- | --- | --- |
| `max_execution_time` | 只读 SELECT 的执行时间 | 报表、后台查询 |
| `innodb_lock_wait_timeout` | 等行锁的时间 | 高并发更新冲突 |
| `lock_wait_timeout` | 等元数据锁的时间 | DDL 被长事务卡住 |
| `wait_timeout` / `interactive_timeout` | 空闲连接存活时间 | 连接泄漏排查 |

## 四、资源组：给特定会话绑 CPU

内存和时间都有了，剩下的是 CPU。8.0 的资源组（Resource Group）可以做**线程优先级与 CPU 亲和**：

```sql
-- Linux 下按 vCPU 绑定
CREATE RESOURCE GROUP rg_report TYPE = USER
  VCPU = 2-3
  THREAD_PRIORITY = 5;

-- 把某个会话挪进这个组
SET RESOURCE GROUP rg_report FOR 12345;

-- 当前会话
SET RESOURCE GROUP rg_report;
```

注意事项（很容易踩）：

- **只有用户线程**能被归组，InnoDB 内部线程、复制线程等后台线程不受影响；
- CPU 亲和依赖 Linux 的调度能力，容器里要确认 `mysqld` 有设置亲和性的权限（`taskset` 能改才说明可以）；
- 资源组不限制内存、不限制 IO，只是 CPU 亲和 + 优先级，**不要把它当 cgroup 用**；
- 部分小版本才支持 `THREAD_PRIORITY`，升级前查版本矩阵；
- 与 `nice`/cgroup 的 `cpu.max` 叠加时，以更严格者为准，容易出现「明明分了 4 核却只用到 1 核」的错觉。

实际价值：把**报表/导出/备份校验**这类任务放进低优先级组，避免业务高峰时和在线交易抢 CPU。再往外层配合 cgroup v2 的 `cpu.max` 做硬隔离（见《cgroup v2 IO 控制》那篇），就是「数据库内软隔离 + 容器外硬隔离」的双层结构。

## 五、Java 侧落地：把预算写进连接池

### 5.1 连接初始化

HikariCP 每次新建物理连接时执行一次 `connectionInitSql`：

```java
HikariConfig cfg = new HikariConfig();
cfg.setJdbcUrl("jdbc:mysql://db:3306/app?useSSL=false&serverTimezone=Asia/Shanghai");
cfg.setMaximumPoolSize(50);
cfg.setConnectionInitSql(
    "SET SESSION max_execution_time = 5000, " +
    "SESSION connection_memory_limit = 268435456");
```

也可以让 Connector/J 在握手后直接发 `sessionVariables`：

```
jdbc:mysql://db:3306/app?sessionVariables=max_execution_time=5000,connection_memory_limit=268435456
```

⚠️ 这是**会话级变量**，意味着：
- 连接复用期间一直生效，不用每次查询设置；
- 如果某版本允许会话级修改且账号有权限，业务代码可以自行 `SET` 改掉 —— 生产要限制变量权限，或定期断言（`SHOW SESSION VARIABLES`）并告警。

### 5.2 不要只依赖 JDBC 的 queryTimeout

`Statement.setQueryTimeout(5)` 在 Connector/J 里的实现，通常是另开一个连接发 `KILL QUERY <id>`，它和 `max_execution_time` 不是一回事：

| 机制 | 服务端视角 | 优点 | 缺点 |
| --- | --- | --- | --- |
| `max_execution_time` | 服务端自己中断 | 不依赖第二个连接、无额外会话 | 只读 SELECT、检查点语义 |
| JDBC `setQueryTimeout` | 客户端另开连接 KILL | 覆盖所有语句 | 多一个连接、网络抖动会失效、连接标识要拿对 |
| `queryTimeoutKillsConnection=true` | 直接杀连接 | 最彻底 | 连接池要重建连接，代价高 |

生产建议：**服务端 `max_execution_time` 打底 + 客户端 `setQueryTimeout` 兜底**，并确保两个值有层级（比如服务端 5s、客户端 8s），否则客户端的定时器先到，服务端配置形同虚设。

### 5.3 快速止损：按条件 KILL

当告警已经响起来，最直接的是按条件清场：

```sql
-- 找出跑了超过 30s 的只读查询
SELECT id, user, host, db, time, command, state, LEFT(info, 80)
FROM information_schema.processlist
WHERE command = 'Query' AND time > 30
ORDER BY time DESC;

-- 只终止查询，保留连接（推荐）
KILL QUERY 12345;

-- 终止会话（会丢事务，慎用）
KILL 12345;
```

批量处理交给 `pt-kill`（按 `--busy-time`、`--match-command`、`--kill-query` 参数），别自己写脚本乱扫 `processlist`，容易把复制线程或内部连接干掉。

## 六、一套可复制的阈值模板

| 维度 | 参数 | 起步值 | 依据 |
| --- | --- | --- | --- |
| 连接内存 | `connection_memory_limit` | 256MB | P99 峰值 × 2 |
| 全局连接内存 | `global_connection_memory_limit` | 实例内存的 50% | 留 Buffer Pool 与非连接内存 |
| 记账粒度 | `connection_memory_chunk_size` | 8KB~64KB | 连接数多则取大一点 |
| 查询时间 | `max_execution_time` | 5s（在线）/ 60s（报表账号） | 按业务 SLO |
| 锁等待 | `innodb_lock_wait_timeout` | 5~10s | 避免长事务堆积 |
| CPU | 资源组 | 报表组 2 vCPU | 按机器核数与业务占比 |

原则：**阈值必须先有监控基线，再设值**。没有 P99 数据就设 256MB，等于随机数 —— 设在既有峰值之下，只会把正常查询打成失败。

## 七、面试追问

**Q1：`max_connections` 够不够控制内存？**
不够。它是连接数量而非资源量；连接私有 buffer 与查询临时内存与连接数不成正比，且全局缓存不参与。连接级内存需要 `connection_memory_limit` 这类独立机制。

**Q2：为什么 `connection_memory_limit` 管不到 Buffer Pool 爆？**
Buffer Pool 是全局共享结构，无法归属到具体连接（页的访问来自多个线程）。要控 Buffer Pool 得用 `innodb_buffer_pool_size` 和实例内存预算，而不是连接级。

**Q3：超限会杀连接吗？**
不杀，只让后续内存分配失败，当前语句报错。这也是为什么要配合应用侧的错误识别与降级，否则会看到「偶发 SQL 失败但连接正常」的怪现象。

**Q4：`max_execution_time` 为什么对 UPDATE 无效？**
官方只对只读 SELECT 实现；写语句涉及回滚、锁、binlog 一致性，中断语义复杂。写操作的超时用锁等待超时 + 外部 KILL。

**Q5：资源组和 cgroup 的区别？**
资源组是 MySQL 内部对用户线程的 CPU 亲和/优先级，粒度是会话，不改 CPU 配额；cgroup 是内核层对进程组的硬配额（`cpu.max`、`io.max`），粒度是容器，能限制总量。两者叠加，一个软一个硬。

## 八、总结

- 连接级治理 = **内存上限（connection_memory_limit）+ 时间上限（max_execution_time）+ CPU 亲和（resource group）**。
- 三者都只管「用户连接」，管不到 Buffer Pool、后台线程；真正的总量控制交给 cgroup 与实例内存预算。
- Java 侧把阈值写进连接池初始化，并用「服务端 5s / 客户端 8s」的层级设计，避免两边打架。
- 一切阈值来自监控基线，**不要用拍脑袋的数字去限制正常业务**。

MySQL 的资源治理从来不是单个参数的事，把这三层拼起来，才算是把「一条 SQL 拖垮实例」这件事真正关进笼子里。
