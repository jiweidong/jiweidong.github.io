---
title: 【MySQL 运维】InnoDB 缓冲池预热与 dump/load 深度实战：重启之后那半小时慢查询从哪来
date: 2026-12-30 08:10:00
tags:
  - MySQL
  - InnoDB
  - buffer pool
  - 预热
  - 重启
  - 运维
  - Java
categories:
  - MySQL
author: 东哥
---

# 【MySQL 运维】InnoDB 缓冲池预热与 dump/load 深度实战：重启之后那半小时慢查询从哪来

## 前言：重启 3 分钟，恢复 3 小时

一条很经典的故障曲线：

```text
T+0     主库重启（升级/改参数/宿主机维护）
T+1m    实例起来了，监控全绿，QPS 正常
T+2m    P99 从 12ms 涨到 380ms，慢日志每分钟几百条
T+40m   P99 慢慢回落
```

监控上唯一明显的变化是：`Innodb_buffer_pool_reads`（物理读）在重启瞬间起了一个陡峭的尖峰，而 `Innodb_buffer_pool_read_requests`（逻辑读）几乎没变。

原因很朴素：**InnoDB 的缓冲池是内存里的，重启就没了**。一个 100GB 的缓冲池，重启后全部是空的，业务要读的每一页都得从表空间文件重新读上来。这就是「冷启动」——不是 JVM 的那种冷启动，而是存储引擎的。

麻烦的是，这件事**监控上不报错、实例也不慢得离谱**，只是 P99 悄悄变差 20 倍、磁盘 IO 打满、从库开始延迟。业务侧体感就是「发版后半小时特别卡」。

InnoDB 其实内置了应对机制：`innodb_buffer_pool_dump_at_shutdown` + `innodb_buffer_pool_load_at_startup`，通过一个叫 `ib_buffer_pool` 的文件把「关机时哪些页最热」记下来，开机时再照着预热。本文把这个机制讲清楚：文件长什么样、为什么只记页号、加载的参数与指标、坑在哪里、以及 Java 侧怎么编排「等库真正热了再放量」。

---

## 一、机制：只记页号，不记内容

两个参数默认就是开的：

```ini
[mysqld]
innodb_buffer_pool_dump_at_shutdown = ON   # 正常关闭时导出热点页列表
innodb_buffer_pool_load_at_startup  = ON   # 启动时按列表预读
innodb_buffer_pool_dump_pct         = 25   # 每个 chunk 只导出最近使用的 25% 的页
```

关闭时（**注意：必须是正常关闭**），InnoDB 遍历缓冲池的 LRU 列表，把最近使用的页的「空间号 + 页号」写进数据目录下的 `ib_buffer_pool` 文件。内容是纯文本，一行一对：

```text
45,1
45,2
45,287
46,15
...
```

也就是说：**它不保存页里的数据，只保存「哪些页值得读」**。启动时 InnoDB 拉起一个后台线程，按这个列表去表空间里把这些页读进内存。

由此可以推出几个重要性质：

| 性质 | 说明 |
|---|---|
| 文件很小 | 一页一行十几字节；100GB 缓冲池 ≈ 650 万页 ≈ 几十 MB，跟数据量完全不是一个量级 |
| 不保证正确性只影响性能 | 页号失效（表被 drop/重建、空间号复用）时，加载的页会被校验丢弃，不会读出脏数据 |
| 有代价 | 启动后一段时间磁盘读会明显偏高，`Innodb_buffer_pool_load_status` 期间是「抢 IO」的状态 |
| 不覆盖全部 | `dump_pct=25` 是**按 chunk** 取 25%，不是全局取 25%，所以每个 chunk 的热页都会被代表到 |

`dump_pct` 这个按 chunk 的设计挺讲究：缓冲池被切成若干 chunk（`innodb_buffer_pool_instances` × chunk 数），如果全局取前 25%，某些实例/某些表可能一个页都不剩。按 chunk 取保证「每个实例的热点都被保留一部分」，代价是文件里会有一些冷页。

---

## 二、算一笔账：预热到底要多久

以 100GB 缓冲池、16KB 页为例：

```text
页数 = 100GB / 16KB ≈ 655 万页
```

- 全量加载需要 655 万次随机读；
- NVMe 随机 16K 读，单盘 8 万~15 万 IOPS（取决于队列深度和读放大），乐观算 10 万 IOPS → **约 65 秒**；
- 但这是理想值。实际加载线程并发有限（`innodb_read_io_threads` 默认 4），又和业务查询抢 IO，加上 `dump_pct=25` 只加载四分之一——**真实体感是 1~10 分钟**；
- 如果是云盘（ESSD PL1 约 5 万 IOPS）或者机械盘，时间直接乘以 3~10。

所以答案不是「重启必然慢半小时」，而是：**预热时间 ≈ 热点页数 ÷ 有效随机读能力**。热点越多、盘越慢，冷启动窗口越长。

一个更贴近生产的估算：业务真正热的数据往往只有几 GB 到十几 GB（比如 500 个热点表的最近一个月数据），这部分在 30 秒内就能读上来；剩下 90GB 冷数据要等业务慢慢访问。所以**「重启后半小时慢」通常不是全量加载慢，而是热页没被 dump 文件覆盖到**（`dump_pct` 太小、或者关机前热点已经漂移）。

---

## 三、加载过程与四个观测点

### 3.1 状态与进度

```sql
-- 触发一次立即 dump（不用等关机）
SET GLOBAL innodb_buffer_pool_dump_now = ON;

-- 触发一次立即加载
SET GLOBAL innodb_buffer_pool_load_now = ON;

-- 看进度（文本，包含 "Loaded N/M" 或 "completed"）
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_load_status';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_dump_status';

-- 中止加载（救急用：加载太抢 IO 时）
SET GLOBAL innodb_buffer_pool_load_abort = ON;
```

`load_status` 的文本要会读，例如：

```text
Buffer pool(s) load completed at 261230 10:22:41
Loaded 128000/6553600
```

前者说明已完成，后者说明正在加载中（可以拿来算进度百分比）。

### 3.2 核心指标

| 指标 | 含义 | 冷启动时的样子 |
|---|---|---|
| `Innodb_buffer_pool_reads` | 无法命中、必须物理读的页数 | 陡增 |
| `Innodb_buffer_pool_read_requests` | 逻辑读请求总数 | 基本不变 |
| 命中率 = `1 - reads/read_requests` | 最直观 | 从 99.9% 掉到 80~95% |
| `Innodb_buffer_pool_wait_free` | 需要等空闲页（说明池子满了还在抢） | 可能上升 |
| `Innodb_buffer_pool_pages_free` | 空闲页 | 启动时很大，逐渐被填满 |
| `Innodb_buffer_pool_load_status` | 预热进度 | 进行中 |

> 排查顺序建议：看到 P99 上涨先看 `Innodb_buffer_pool_reads` 的速率，再看 `load_status`。如果 `reads` 不涨、`load_status` 也没在跑，那慢的原因不是冷启动，别在这里绕。

### 3.3 一个容易被误判的地方

`dump_at_shutdown` 只在**正常关闭**时执行。K8s 里 `SIGKILL`、OOMKill、宿主机断电重启——这些场景**不会 dump**，重启后用的是**上一次**的 `ib_buffer_pool`，可能已经是很久以前的热点分布，预热效果打折。

所以生产上的做法是：**不要只依赖 shutdown dump**，用定时任务在业务高峰后手动 `dump_now`，保证文件是新鲜的：

```bash
# 每天凌晨 3:30 dump 一次（低峰，耗时几秒）
mysql -e "SET GLOBAL innodb_buffer_pool_dump_now = ON;"
```

---

## 四、五个坑

**坑 1：`dump_pct` 调到 100 反而更慢。**
100% 会让加载把整个池子都读一遍，包括大量冷页。冷页读上来会挤掉真正要用的页（LRU 会把它们排到尾部），还白烧 IO。**25~40 是合理区间**，热点越集中越低。

**坑 2：容器里 `ib_buffer_pool` 丢了。**
K8s 把数据目录挂 PVC，一般没问题；但如果用 `emptyDir` 或者每次发布重建数据目录，dump 文件就没了，重启必然冷启动。请在部署清单里确认 `datadir/ib_buffer_pool` 的持久化位置。

**坑 3：加载期和 redo 恢复叠加。**
异常重启后，启动阶段先做 redo 恢复，恢复完才加载缓冲池。两者都吃 IO；如果你在恢复期就把流量打进来，`load_status` 会和查询抢 IO，双双变慢。正确做法是**先探活、再预热、最后放量**（见下一节）。

**坑 4：主从同时重启。**
主库重启后冷，业务读变慢；从库也重启，回放更慢，`Seconds_Behind_Master` 直接飙升。计划内重启要**一台一台做**，并且等 `load_status` 完成再动下一台。

**坑 5：以为「加载完 = 热了」。**
加载完只代表 dump 文件里的页都读上来了。业务真正要的页如果不在 dump 里（新上线功能、热点漂移），还是要物理读。**加载完成只是把「上一次的热点」恢复了，不是把「这一次的热点」预热好了**。

---

## 五、Java 侧：等库真的热了再放量

发布时最需要的不是「数据库端口能连」，而是「数据库能扛住这个 QPS」。把缓冲池预热做成**就绪判定**的一部分，是最便宜的改动。

### 5.1 一个读 `load_status` 的 HealthIndicator

```java
@Component("mysqlWarmup")
public class MysqlWarmupHealthIndicator implements HealthIndicator {

    private final JdbcTemplate jdbc;
    private final long maxWaitMs;
    private final long startAt = System.currentTimeMillis();

    public MysqlWarmupHealthIndicator(JdbcTemplate jdbc,
                                      @Value("${app.db.warmup.max-wait-ms:600000}") long maxWaitMs) {
        this.jdbc = jdbc;
        this.maxWaitMs = maxWaitMs;
    }

    @Override
    public Health health() {
        String status = jdbc.queryForObject(
            "SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_load_status'", String.class);
        // 8.x 返回形如 "Buffer pool(s) load completed at 261230 10:22:41"
        boolean completed = status != null && status.toLowerCase().contains("completed");
        long elapsed = System.currentTimeMillis() - startAt;

        if (completed) {
            return Health.up().withDetail("loadStatus", status).build();
        }
        if (elapsed > maxWaitMs) {
            // 超时不代表不能服务，但要把「没热透」这件事暴露出来
            return Health.status("WARMING_OVERTIME")
                         .withDetail("loadStatus", status)
                         .withDetail("elapsedMs", elapsed).build();
        }
        return Health.outOfService().withDetail("loadStatus", status)
                     .withDetail("elapsedMs", elapsed).build();
    }
}
```

配合 Spring Boot：

```yaml
management:
  health:
    probes:
      enabled: true
  endpoint:
    health:
      show-details: always
  # 让 liveness 不看这个 indicator，避免预热期被误杀
  group:
    liveness:
      include: ping
    readiness:
      include: ping,mysqlWarmup,db
```

要点：

- **liveness 不能包含预热判定**。否则第一次重启 liveness 一直失败 → 容器被反复重启 → 永远热不起来（经典的「重启风暴」）。
- readiness 返回 503，让 Service 摘掉 Pod，流量不进；等 `completed` 后再进。
- `maxWaitMs` 只是兜底：如果 10 分钟还没 loading 完（可能 `dump_pct` 太大或盘太慢），放行但打标，别无限期摘流。

### 5.2 应用侧主动热身（可选）

应用启动后，在自己发出第一波真实请求之前，先跑一小批「热点查询」把最常用的页捞上来：

```java
@Component
@RequiredArgsConstructor
public class HotQueryWarmer implements ApplicationRunner {

    private final JdbcTemplate jdbc;

    @Override
    public void run(ApplicationArguments args) {
        // 从配置/注册中心读取热点 SQL（按表的主键区间扫最近的 N 天）
        for (String sql : hotQueries()) {
            try {
                jdbc.query(sql, rs -> { });   // 只需读，不必处理结果
            } catch (Exception e) {
                log.warn("warmup query failed: {}", sql, e);
            }
        }
    }
}
```

切记：**热身查询要和真实业务使用同一套索引与访问路径**。`SELECT * FROM t LIMIT 1000` 扫的是主键开头，业务用二级索引范围查，热身效果有限。

---

## 六、面试追问

**Q1：`ib_buffer_pool` 里存的是什么？为什么这么小？**
A：只存「空间号 + 页号」的列表，页号约 8 字节、空间号几字节，一行十几字节；它记录的是 LRU 上最近的页，不存页内容。100GB 缓冲池的列表大约几十 MB，重启后再按页号从表空间读。

**Q2：dump 文件里的页号失效了会怎样？**
A：加载时会做校验，失效的页被丢弃；如果表被 drop 后空间号被复用，读上来的页也可能被校验判掉。结果只是预热收益变差，不会产生错误数据。

**Q3：能不能用「跑一遍全表扫描」来预热？**
A：能，但通常更差：全表扫描读的是冷页，会把 LRU 里本来还有用的热页挤掉；而且扫描量远大于热点量。更好的做法是 dump/load + 应用侧热查询。

**Q4：为什么重启后 `Innodb_buffer_pool_reads` 涨了但 `read_requests` 没涨？**
A：逻辑读依赖不变（SQL 没变），但命中率下降导致同样数量的逻辑读里有更多落到物理读。看命中率（`1 - reads/read_requests`）比看单绝对值更直观。

**Q5：`dump_pct` 为什么按 chunk 算？**
A：为了让每个 chunk/实例都能保留一部分热页，避免某个实例的热点整块丢失。代价是会有一些冷页被编入列表。

---

## 小结

- InnoDB 的「冷启动」= 缓冲池为空，重启后所有访问都要重新读盘；周期取决于**热点页数 ÷ 有效随机读能力**；
- 内置机制是 `ib_buffer_pool`（只记页号），关键参数 `dump_at_shutdown` / `load_at_startup` / `dump_pct`（按 chunk 取 25%）；
- 观测看 `Innodb_buffer_pool_load_status` + 命中率，别把「加载完成」当成「热了」；
- 运维要点：**正常关闭才有 dump**、容器里 dump 文件要持久化、主从要逐台重启；
- Java 侧要点：把预热做成 readiness（**不要**放进 liveness），必要时用热点 SQL 主动热身。

下一篇聊 JVM 侧一个同样「看不见但决定性能」的东西：`LambdaForm`——你写的每个 `MethodHandle`、每个 `Lambda` 链接之后，JVM 在背后生成的那些字节码。
