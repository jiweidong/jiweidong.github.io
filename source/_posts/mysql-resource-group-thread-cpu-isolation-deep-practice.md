---
title: 【MySQL 治理】资源组（Resource Group）深度实战：线程级 CPU 隔离、优先级语义与 cgroup 的边界
date: 2027-01-01 08:00:00
tags:
  - MySQL
  - 运维
  - CPU 隔离
  - Java
categories:
  - MySQL
author: 东哥
---

# 【MySQL 治理】资源组（Resource Group）深度实战

## 前言

线上常见这样一个场景：凌晨两点跑批，报表 SQL 把 32 核跑满，白天正常交易的 RT 从 8ms 涨到 300ms。想解决它，你大概有三条路：

1. 把报表库拆出去（成本最高，最彻底）；
2. 用 cgroup 给 mysqld 整体限 CPU（**但一个 mysqld 进程里，报表和交易是同一个进程下的两条线程**，cgroup 分不开）；
3. 用 MySQL 8.0 自带的**资源组（Resource Group）**，把某条会话绑到指定 CPU 上、压低它的调度优先级。

第三条最便宜，也最容易被误用 —— 因为它**不是配额，是亲和 + 优先级**。很多人配了 `VCPU = 0-3` 以后发现 CPU 照样打满，于是得出结论"这功能没用"，其实是语义理解错了。

> 分工说明：本站 `mysql-connection-memory-limit-per-thread-governance-deep-dive.md` 讲的是**单连接的三个维度**（内存 `connection_memory_limit`、时间 `max_execution_time`、CPU 资源组），资源组在里面只占 20 行配置示例。本篇专攻**线程级 CPU 隔离**这一层：类型语义、亲和 vs 配额、权限、生效时机、连接池落地，以及它和 cgroup / `opt_sched` 的真实边界。

## 一、资源组到底管什么

先看它有哪些属性，一张表看清能力边界：

| 属性 | 取值 | 作用 | 不做什么 |
|---|---|---|---|
| `TYPE` | `SYSTEM` / `USER` | 线程归属类别，决定能不能绑定 | 不是性能等级 |
| `VCPU` | CPU 编号列表，如 `0-3`、`0,2-3` | 用 `pthread_setaffinity_np` 把线程**钉**在指定核上 | **不限制使用率**，钉在 4 个核上照样能跑满 4 个核 |
| `THREAD_PRIORITY` | `-20` ~ `19`（USER），`-20` ~ `0`（SYSTEM） | 映射为 Linux 的 nice 值，越低优先级越高 | 不改变锁等待、不改变 IO 优先级 |
| `ENABLED` | `Y` / `N` | 停用后组内线程回落到默认组 | 不释放 CPU 亲和 |

所以它能做的事情，一句话总结：**在同一个 mysqld 进程内，把不同的线程钉到不同的核上，并给它们不同的调度权重**。

它做不到的事情同样要记住：

- 不能限制 **IOPS / 带宽**（那要靠 cgroup `io.max` 或 ArkControl 之类外挂）；
- 不能限制**内存**（`connection_memory_limit` 或 cgroup `memory.max`）；
- 不能限制**并发数**（那是连接池 / 线程池的事）；
- 不能"提高"性能 —— 优先级只影响争抢时的调度，机器不忙的时候绑核没有收益，反而可能因为 NUMA 距离产生副作用。

## 二、两种类型：SYSTEM 与 USER

```sql
-- 用户会话用的组
CREATE RESOURCE GROUP rg_report TYPE = USER
  VCPU = 4-7
  THREAD_PRIORITY = 10;

-- 内部线程用的组（复制、后台、插件）
CREATE RESOURCE GROUP rg_repl TYPE = SYSTEM
  VCPU = 0-1
  THREAD_PRIORITY = -5;
```

- `USER` 组只能接收**用户会话线程**（`performance_schema.threads.TYPE = 'FOREGROUND'`）。
- `SYSTEM` 组只能接收**内部线程**（`BACKGROUND`，比如 binlog dump 线程、page cleaner、purge、复制 IO/SQL 线程）。
- 两者**不能交叉绑定**，绑错会直接报错，这是设计上的硬约束。

系统自带两个默认组：`USR_default` 和 `SYS_default`。它们不能被 `DROP`，`USR_default` 的属性也不能随意改（避免把全局默认行为改歪）。新建线程默认落入对应类型的 default 组；组被删除或 `ENABLED = N` 时，组内线程会**回落**到 default 组。

这个回落行为在生产上很有用：出问题时 `ALTER RESOURCE GROUP rg_report ENABLED = 0;` 就是一条"秒级撤销"。

## 三、VCPU 不是配额，是亲和

这是最核心的认知点。

```sql
ALTER RESOURCE GROUP rg_report VCPU = 8-11;
```

它的实现是给组内每条线程调用 `pthread_setaffinity_np()`，把线程的 CPU mask 设为 `{8,9,10,11}`。效果是：

- 这几条线程**只能**在 8~11 号核上被调度；
- 它们**可以**把这 4 个核跑到 100%；
- 其他线程如果没被绑核，可以在包含 8~11 的任意核上跑，于是会和报表抢这 4 个核 —— 所以**绑核要想生效，最好同时给"被保护的一方"也绑核**，否则保护是单向的。

这一点和 cgroup 的 `cpu.max` 完全不同：`cpu.max = 400000 100000` 是"每 100ms 最多用 400ms CPU 时间"，超额会被 **throttle**；资源组只是选址，不设闸门。

由此得出几条实用结论：

1. **核数要按"独占"来算**：给报表 4 核，就等于从总容量里切走 4 核，交易侧要用剩余核，或者也显式绑到其余核上；
2. **绑核在超线程上是"逻辑核"**：`0-3` 很可能落在同一个物理核的两个 HT 上，性能账要按物理核算；
3. **NUMA 距离要留意**：绑到远端内存节点的核上，内存访问延迟会上升。MySQL 自身不做 NUMA 感知的线程迁移，`numactl --cpunodebind` + `--interleave` 是另一层的事。

## 四、THREAD_PRIORITY：一个在 MySQL 里收益有限、但值得理解的开关

Linux 侧它映射成 nice 值：`THREAD_PRIORITY = 10` → nice 10（权重约 1/4），`-10` → nice -10（权重约 4 倍）。

两个容易踩的点：

**1）降 nice 需要权限。** 提高优先级（负值）需要 `CAP_SYS_NICE`。mysqld 以 root 启动后通常会降权到 `mysql` 用户，此时如果没有保留该 capability，设置高优先级会失败。验证方式：

```bash
# 看 mysqld 线程的 nice 值（TID 从 information_schema 或 P_S 拿）
ps -Lo pid,tid,ni,psr,comm -p $(pgrep -x mysqld) | head -20
# 看某条线程的 CPU 亲和
taskset -pc <tid>
# 看 capability
grep -E 'CapEff|CapPrm' /proc/$(pgrep -x mysqld)/status
```

如果 `ni` 一直是 0，说明优先级没生效 —— 此时不要怀疑 SQL，先怀疑权限。

**2）优先级解决不了锁，也解决不了 IO。** 一条低优先级线程拿到行锁，高优先级线程照样排队等它。所以"给报表降优先级"只能缓解 CPU 争抢，遇到 `metadata lock`、`innodb_row_lock` 阻塞时，必须靠 `max_execution_time`、`lock_wait_timeout`、DDL 窗口这些手段。

实战上，`THREAD_PRIORITY` 的价值排序通常是：**VCPU 绑核 > 限流/超时 > 优先级**。优先级是锦上添花，别把它当主手段。

## 五、生效时机与绑定方式

三种写法，语义完全不同：

```sql
-- 1) 绑"当前会话"，对后续语句生效
SET RESOURCE GROUP rg_report;

-- 2) 绑指定线程（可以是别会话的），立即生效
SET RESOURCE GROUP rg_report FOR 12345;

-- 3) 一次绑多条
SET RESOURCE GROUP rg_report FOR 12345, 12346;
```

`FOR` 后面的数字是**线程 ID**，来自 `performance_schema.threads.THREAD_ID`，**不是** `information_schema.processlist.ID`（后者是连接 ID）。这是最常见的绑定失败原因：拿着 PROCESSLIST 的 ID 去绑，要么报错，要么绑到了错误的线程。

```sql
-- 正确的对应关系
SELECT t.THREAD_ID, t.PROCESSLIST_ID, t.TYPE, t.PROCESSLIST_USER,
       t.RESOURCE_GROUP
FROM performance_schema.threads t
WHERE t.PROCESSLIST_USER IS NOT NULL
ORDER BY t.THREAD_ID DESC
LIMIT 20;
```

`RESOURCE_GROUP` 列直接能看到线程当前属于哪个组，这是排查"为什么没生效"的第一现场。

还要理解**生命周期**：

- 绑定是会话级状态，连接断开即消失；
- 连接池的连接是**长期存活**的，所以"绑一次"能持续很久 —— 这正是它能用于业务路由的前提；
- 反过来，如果连接被 `RESET CONNECTION`（连接池探活、`testOnBorrow` 类行为）或重建，会话状态会被重置回默认组。**这一点务必在自己的版本上实测确认**，因为它决定你的连接池策略是否可靠。

## 六、Java 侧落地：把"报表走低优先级组"做成基础设施

### 6.1 方案一：连接池初始化 SQL（推荐）

HikariCP 的 `connectionInitSql` 在建连后执行，天然适配"一池一组"的架构：

```java
@Configuration
public class ReportDataSourceConfig {

    @Bean
    public HikariDataSource reportDataSource(DataSourceProperties props) {
        HikariConfig cfg = new HikariConfig();
        cfg.setJdbcUrl(props.getUrl());
        cfg.setUsername(props.getUsername());
        cfg.setPassword(props.getPassword());
        cfg.setMaximumPoolSize(4);
        // 建连后立刻绑定资源组；连接被重置后重新绑定
        cfg.setConnectionInitSql("SET RESOURCE GROUP rg_report");
        cfg.setConnectionTestQuery("SELECT 1");
        return new HikariDataSource(cfg);
    }
}
```

注意 `connectionInitSql` 生效的时机是**建连时**。如果连接被 reset，HikariCP 在 `isValid` 里只做探活、不会重放 initSql（不同版本行为略有差异），所以更稳的做法是再加一层兜底：在 `getConnection()` 的包装里检查 `SELECT @@resource_group`（如果有该变量）或查 `performance_schema.threads`，发现丢了就重新 `SET`。

### 6.2 方案二：启动时校验组是否存在

资源组不存在时，`SET RESOURCE GROUP` 会直接报错，`connectionInitSql` 失败会导致**整个连接池初始化失败**，业务在启动阶段就崩 —— 听起来吓人，但比运行期随机失败好。为了避免"上线前 DBA 忘了建组"导致全站起不来，加一个快速失败 + 明确提示的校验：

```java
@Component
public class ResourceGroupGuard implements ApplicationRunner {

    private final JdbcTemplate jdbc;

    public ResourceGroupGuard(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    @Override
    public void run(ApplicationArguments args) {
        List<String> groups = jdbc.queryForList(
            "SELECT RESOURCE_GROUP_NAME FROM information_schema.RESOURCE_GROUPS", String.class);
        if (!groups.contains("rg_report")) {
            throw new IllegalStateException(
                "缺少资源组 rg_report，请先执行 DDL（建组脚本见 db/resource-group.sql）: " + groups);
        }
    }
}
```

### 6.3 方案三：按请求动态切换（慎用）

有些团队想做"同一连接池里，重查询临时降级"。技术上可行：

```java
public <T> T runInGroup(String group, String threadId, Supplier<T> action) { ... }
```

但要注意：切换组之后如果不切回来，这条连接在池里就是"脏状态"，下一个请求会莫名变慢。正确姿势是 `try/finally` 切回 `USR_default`，并且只对**独占连接**的短生命周期任务使用（比如批处理 job），不要在 Web 请求链路里对池连接做这种操作。

### 6.4 观测

```java
// 每 30s 采样一次，交给 Micrometer / Prometheus
@Scheduled(fixedDelay = 30_000)
public void sample() {
    List<Map<String, Object>> rows = jdbc.queryForList("""
        SELECT RESOURCE_GROUP, COUNT(*) AS threads
        FROM performance_schema.threads
        WHERE RESOURCE_GROUP IS NOT NULL AND TYPE = 'FOREGROUND'
        GROUP BY RESOURCE_GROUP
        """);
    rows.forEach(r -> meterRegistry.gauge(
        "mysql_resource_group_threads",
        Tags.of("group", String.valueOf(r.get("RESOURCE_GROUP"))),
        ((Number) r.get("threads")).doubleValue()));
}
```

有了这个指标，"报表组到底有几条连接在跑"从玄学变成事实。

## 七、四个典型方案

### 7.1 报表 / 跑批隔离

```sql
CREATE RESOURCE GROUP rg_batch TYPE = USER VCPU = 8-15 THREAD_PRIORITY = 15;
CREATE RESOURCE GROUP rg_olap  TYPE = USER VCPU = 16-23 THREAD_PRIORITY = 10;
```

再配合 `SET SESSION max_execution_time = 600000;`（只对 SELECT 生效）与 `SET SESSION transaction_read_only = ON;`，构成"核隔离 + 超时 + 只读"三件套。这三件套是社区版能拿到的最便宜的 OLTP/OLAP 隔离方案。

### 7.2 保护复制线程

`binlog dump`、`slave_io`、`slave_sql` 都是 SYSTEM 线程。主库有大事务时，dump 线程抢不到 CPU 会导致备库延迟。可以：

```sql
CREATE RESOURCE GROUP rg_repl TYPE = SYSTEM VCPU = 0-1 THREAD_PRIORITY = -5;
-- 找到复制线程
SELECT THREAD_ID, NAME FROM performance_schema.threads WHERE NAME LIKE '%dump%' OR NAME LIKE '%slave%';
SET RESOURCE GROUP rg_repl FOR <tid>;
```

注意：复制线程名称随版本变化（8.0.26 之后是多线程 replica 命名），且**重启后线程会重建**，需要把绑定逻辑做成定时对账的脚本，或者干脆靠部署时的 systemd ExecStartPost 执行。

### 7.3 在线 DDL / 备份隔离

物理备份（clone、xtrabackup）是外部进程，资源组管不到；但 `mysqldump --single-transaction`、`ALTER TABLE`、`OPTIMIZE TABLE` 都是 mysqld 内部线程，可以绑。把 DBA 的操作会话统一走一个"管理通道"，通道连接初始化时绑到 `rg_admin`，是很多团队的常规做法。

### 7.4 大查询的事前拦截

资源组是"事后隔离"，不能阻止一条 SQL 把内存打爆。配合 `max_execution_time` 与 `max_join_size` 才完整。另外注意：`max_execution_time` 只统计 CPU 时间（不含锁等待、IO 等待），所以"跑了很久但 CPU 很少"的 SQL 它拦不住，那种要用 `lock_wait_timeout` 或应用侧超时。

## 八、和 cgroup / 云上参数的边界

| 维度 | MySQL 资源组 | cgroup v2 | 云托管参数 |
|---|---|---|---|
| 粒度 | 线程 | 进程 / 容器 | 会话 / 用户 |
| CPU 限制方式 | 亲和（选址） | `cpu.max` 配额（闸门）或 `cpuset.cpus` | 依赖资源组或内置隔离 |
| 内存 | ❌ | `memory.max` | 参数/规格 |
| IO | ❌ | `io.max` | 规格（IOPS 上限） |
| 生效对象 | 用户会话 / 内部线程 | 整个 mysqld | 会话 / 账号 |
| 撤销 | `ENABLED=0` 秒级 | 改 cgroup 文件 / 重启 | 改参数 |

两者**不是替代关系，是叠加关系**：cgroup 给整个实例定"天花板"，资源组在实例内部做"内部分配"。云上 RDS 通常把资源组暴露给你（有的还包装成"SQL 隔离""HTAP 隔离"增值功能），但底层机制就是这一套。

一个真实注意点：如果容器用了 `cpuset.cpus = 2-9`（只允许 8 个核），你再 `VCPU = 0-3` 绑到核 0-3，线程会被调度器拒到允许集合之外 —— 表现为绑核"看起来成功但 PSR 全在 2-9"。**绑核编号必须落在容器 cpuset 允许范围内**，并且要按容器内的视角核对（`taskset -pc <pid>` 看实际 mask）。

## 九、七个坑（按踩坑频率排序）

1. **VCPU 当成配额**：`VCPU = 0-3` 不等于"最多用 4 核的 100%"，它就是 4 个核，能跑满。
2. **拿 PROCESSLIST.ID 当 THREAD_ID**：绑错线程，日志里还没报错。
3. **只绑一侧**：只绑报表，不绑交易，结果报表被绑到 4 核后抢不到那 4 核，交易还在到处跑 —— 隔离效果取决于"谁被限制在什么范围内"，不是取决于"谁被绑了"。
4. **在 Windows / macOS 上做 CPU 亲和**：VCPU 只在支持的平台（主要是 Linux）上生效，其他平台会被忽略，别在 Mac 上做性能验证。
5. **重连后组丢了**：连接池 reset / 探活导致会话状态清空，需 initSql + 兜底校验。
6. **高优先级不生效**：缺 `CAP_SYS_NICE`，`ni` 恒为 0。
7. **删组/禁用组造成静默回落**：`DROP RESOURCE GROUP` 之后线程回 `USR_default`，所有隔离瞬间失效，且没有错误日志。变更要留痕、要巡检。

## 十、面试追问

**Q1：资源组能限制一条 SQL 用多少 CPU 吗？**
不能。它只能把线程钉在指定核并设置优先级，不能设配额上限。要控制"用了多少"，外挂方案是 cgroup（进程级）、或云上供应商能力；SQL 级只能用 `max_execution_time` 控时间。

**Q2：为什么绑核反而可能变慢？**
三种可能：绑到 HT 同核上，实际算力减半；绑到远 NUMA 节点，内存延迟更高；绑核后线程无法"借"空闲核，在负载倾斜时丧失弹性。

**Q3：资源组和 `innodb_thread_concurrency` 什么关系？**
没关系。后者是 InnoDB 内部的并发线程数准入（限制同时进入 InnoDB 的线程数），资源组是操作系统调度层面的选址 + 优先级。

**Q4：为什么 `SYSTEM` 组不能绑用户会话？**
因为系统线程（复制、后台 IO）和用户会话的生命周期、权限、可观测性模型都不同，混绑会让复制保障和业务隔离相互污染。设计上直接禁止。

**Q5：主从延迟大，能用资源组解决吗？**
只有在"延迟原因是主库 CPU 抢占导致 dump 线程拿不到 CPU"时有用。如果延迟来自大事务、单线程回放、备库 IO 能力，绑核没用 —— 要去看并行复制（`replica_parallel_workers`）和 `binlog_transaction_dependency_tracking`。

## 小结

资源组是 MySQL 在**进程内做线程级调度隔离**的唯一原生手段，能力边界非常清晰：

- 能做的：绑核、调优先级、秒级撤销；
- 不能做的：限配额、限内存、限 IO、限并发。

把它放在正确的位置上：**cgroup 定天花板，资源组做内部划分，`max_execution_time` 兜住失控 SQL，连接池把策略固化到基础设施里**。四层各司其职，才是社区版 MySQL 能做出来的隔离方案。

下一篇可以接着看 `mysql-handler-status-counters-access-path-deep-practice.md` —— 隔离做完之后，你得有办法证明"报表 SQL 的打满 CPU 是因为它在做全表扫描"，`Handler_*` 计数器就是干这个的。
