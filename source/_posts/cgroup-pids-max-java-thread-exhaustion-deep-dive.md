---
title: 【性能调优】cgroup pids.max 与 Java 线程数治理：从 unable to create native thread 到线程预算
date: 2026-12-07 08:00:00
tags:
  - Java
  - cgroup
  - 容器
  - 线程池
  - 性能调优
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】cgroup pids.max 与 Java 线程数治理

## 前言

`OutOfMemoryError: unable to create native thread: possibly out of memory or process/resource limits reached` —— 这条异常大概是 Java 在容器里最容易被误判的错误。

- 看到 `OutOfMemoryError`，很多人第一反应是堆不够，于是去调 `-Xmx`；
- 看到 "native thread"，第二反应是 `-Xss` 太大，于是去调小栈；
- 结果改完照样复现，因为真正的原因是 **cgroup 的 `pids.max` 被打满了**。

这条异常消息之所以把 "out of memory" 和 "process/resource limits" 并列，是因为 `pthread_create` catch 到的错误码在三种情况下完全一样：`EAGAIN`。而 `EAGAIN` 可能来自：

1. 线程数超过 `RLIMIT_NPROC`（`ulimit -u`）；
2. cgroup `pids.max` 用尽（Kubernetes 的 pod pids limit）；
3. 内核内存不足，无法为栈和 task_struct 分配内存（真正的 native OOM）。

这三种原因的表现几乎一样，排查路径却完全不同。这篇文章讲清三件事：**pids 控制器到底怎么记账、一个 Java 进程到底要多少线程、以及怎么把线程数量做成可管可控的预算。**

---

## 一、Linux 视角：线程就是进程，记账单位是 task

### 1.1 pids 控制器数的是 task，不是"进程"

Linux 内核里没有独立的"线程"概念，线程是共享地址空间的 task（用 `clone()` 带 `CLONE_THREAD` 创建）。所以：

- `ps -eLf | wc -l`、`/proc/<pid>/task` 目录项数、cgroup `pids.current` —— **数的是同一类东西：task**。
- 一个 Java 进程有 200 个线程，在 pids 控制器眼里就是 **200 个 task**，占 200 个配额。

```bash
# 容器内查看当前 pid 配额与用量
cat /sys/fs/cgroup/pids.max        # 例如 4096，或 max（无限制）
cat /sys/fs/cgroup/pids.current    # 当前 task 数
cat /sys/fs/cgroup/pids.events     # max 234 —— 累计因超限而被拒绝 fork 的次数
```

`pids.events` 里的 `max` 计数是最关键的证据：**只要这个值不为 0，就说明确实撞过上限**，而不是内存不够。

### 1.2 三层限制，谁先到谁生效

| 层级 | 来源 | 典型值 | 超限表现 |
|---|---|---|---|
| 内核全局 | `kernel.pid_max`、`kernel.threads-max` | 32768 / 数万 | 全局 fork 失败 |
| 用户级 | `RLIMIT_NPROC`（`ulimit -u`） | 无限制或 4096 | `EAGAIN` |
| cgroup v2 | `pids.max`（pod 级） | 4096 / 1024 / 512 | `EAGAIN`，`pids.events` 记录 |

Kubernetes 里 `pids.max` 有两种来源：

- **kubelet 的 `--pod-max-pids`**：为每个 pod 的 cgroup 设置 `pids.max`，pod 内所有容器**共享**这一个配额；
- **容器运行时默认值**：containerd / Docker 在某些发行版上有默认 `pids-limit`（如 4096）。

注意一个极容易被忽略的点：**`pids.max` 是 pod 级共享的**。如果 pod 里有 sidecar（日志采集、服务网格代理、监控 agent），它们也吃同一份配额。Istio 的 Envoy + pilot-agent 大约占 20~40 个线程，看着不多，但在小配额（比如 512）下就是 8% 的预算。

---

## 二、一个 Java 进程到底要多少线程

### 2.1 基线：JVM 自带的线程清单

一个"什么都没做"的 Spring Boot 应用（JDK 21，G1，4 核容器）大概长这样：

| 线程组 | 数量 | 说明 |
|---|---|---|
| main / DestroyJavaVM | 2 | 主线程 |
| VM Thread / VM Periodic Task | 2 | JVM 内部 |
| GC 线程 | `ParallelGCThreads` ≈ 核数 | G1 的 `ConcGCThreads` ≈ 核数/4 |
| JIT 编译线程 | `CICompilerCount`，通常 3~4 | C1+C2 |
| G1 Refinement / Conc Mark | 2~8 | 写屏障与并发标记 |
| Reference Handler / Finalizer / Signal Dispatcher | 3 | 基础服务线程 |
| Common-Cleaner | 1 | Cleaner 机制 |
| Notification Thread / Service Thread | 2 | JMX、JVM 服务 |
| Common ForkJoinPool | `核数-1` | parallelStream 的默认池 |
| **小计** | **≈ 25 ~ 40** | 4 核机器实测 34 个 |

这还只是"空跑"。加上框架：

| 组件 | 默认线程数 | 备注 |
|---|---|---|
| Tomcat（内嵌） | `maxThreads=200` + acceptor/poller | 只在有请求时创建到峰值 |
| Netty（WebClient/网关） | `2 × 核数`（worker）+ boss | 事件循环常驻 |
| HikariCP | `minimumIdle` + 少量 helper | 通常 10~20 |
| Kafka Consumer | 每 consumer 1 个 poll 线程 + 心跳 | 自建线程池另算 |
| `@Scheduled` | `spring.task.scheduling.pool.size`，默认 1 | 常被调大 |
| `@Async` / 业务线程池 | 自定义，常见 50~200 | **最常见的失控点** |
| Lettuce / Redis | 1 个 event loop 组（默认 `核数`） | 共享连接 |
| OkHttp / HttpClient | 连接池 + dispatcher | 通常个位数 |

保守估算：**一个中等复杂度的 Spring Boot 服务，稳态 80~150 个 task，峰值 250~400 个**（Tomcat 200 + 业务池 + 框架）。

### 2.2 数量账的估算模板

```
pids.max 需求 ≈ JVM 基线(40)
              + Web 容器峰值(maxThreads)
              + 业务线程池总和 × 1.2
              + 中间件客户端线程
              + sidecar 线程
              + 20% 余量
```

4 核 / 2C4G 的服务，`maxThreads=200` + 一个 64 线程业务池，算下来约 380，给 512 的 `pids.max` 是合理下限；给 256 就必然在流量高峰炸。

**反过来说：如果你把 `pids.max` 设成 4096 就再也不管，那这次不会炸，但下一次会以别的方式炸** —— 线程泄漏、无界队列、每个请求 `new Thread()`，都会先撞内存或 CPU，再撞 pids。

### 2.3 虚拟线程改变了这笔账

这是 2026 年最重要的一条：**虚拟线程不占 `pids.max`**。

- 虚拟线程是 JVM 在堆里管理的数据结构，挂载到 `ForkJoinPool` 的 **carrier 线程**上执行；
- carrier 线程数默认等于 `availableProcessors()`，即 4 核容器就是 4 个（`jdk.virtualThreadScheduler.parallelism`）；
- 所以把 `new Thread(...)` / `Executors.newFixedThreadPool(500)` 换成 `Executors.newVirtualThreadPerTaskExecutor()`，**pids 占用从 500 降到 4**。

| 方案 | pids 占用 | 阻塞 IO 友好 | 适用 |
|---|---|---|---|
| 平台线程池 500 | 500 | 是（但很贵） | 遗留代码 |
| 虚拟线程 10 万任务 | ≈ 核数 | 是 | IO 密集型、LLM 调用、HTTP 扇出 |
| 固定池 32 | 32 | 是 | CPU 密集、需要限流 |

但虚拟线程有个**反向陷阱**：它把"pids 限制"换成了"内存限制"。每个虚拟线程栈在堆上按需增长，10 万个并发虚拟线程 + 每个几十 KB 的栈帧，堆会被吃掉几个 G。所以用虚拟线程时必须配 **信号量限流**（`Semaphore`）而不是靠 pids 兜底。

---

## 三、排障：五步定位到底是哪种 OOM

### 3.1 第一步：确认异常文本的完整形态

```text
java.lang.OutOfMemoryError: unable to create native thread: possibly out of memory or process/resource limits reached
    at java.base/java.lang.Thread.start0(Native Method)
    at java.base/java.lang.Thread.start(Thread.java:1575)
```

对比另外两种：

| 异常 | 根因 | 判别 |
|---|---|---|
| `unable to create native thread` | task 数或 native 内存 | 看 `pids.events` 与 `VmRSS` |
| `Java heap space` | 堆不足 | 看 GC 日志、堆转储 |
| `Metaspace` | 类元数据不足 | 看 `jcmd VM.metaspace` |
| `Direct buffer memory` | 堆外直接内存 | 看 NMT 的 `Internal`/`Other` |

### 3.2 第二步：查 pids 证据

```bash
cat /sys/fs/cgroup/pids.current   # 已用
cat /sys/fs/cgroup/pids.max       # 上限
cat /sys/fs/cgroup/pids.events    # max 次数
```

如果 `current` 已经贴近 `max`、`events` 里的 `max` 在涨，**结案**：线程数超配额。

### 3.3 第三步：数线程，并按名字分类

```bash
# 进程内 task 总数（等价于线程数）
ls /proc/1/task | wc -l

# 按线程名前缀聚合，一眼看出是谁在膨胀
jstack 1 | grep '^"' | sed 's/^"\([^"]*\)".*/\1/' \
  | sed 's/[0-9]\+/N/g' | sort | uniq -c | sort -rn | head -20
```

输出形如：

```text
    198 http-nio-8080-exec-1..198
     64 pool-3-thread-1..64
     34 C2 CompilerThread / G1 Conc
      8 lettuce-nioEventLoop-4-1..8
```

`http-nio` 198 个说明 Tomcat 打满了（下游慢导致的堆积），`pool-3` 64 个说明业务线程池满。**这两个数字比任何日志都直接。**

### 3.4 第四步：区分"泄漏"与"打满"

- **打满**：线程数到了上限但会回落（流量高峰），`jstack` 里线程状态多为 `WAITING`/`TIMED_WAITING` 在等下游；
- **泄漏**：线程数单调上升不回落，且线程名前缀带递增序号（`pool-17-thread-1`），说明**每次请求都创建了新线程池**。

最常见的泄漏写法：

```java
// 错误：每个请求创建一个线程池，且不 shutdown
public void handle(Request r) {
    ExecutorService pool = Executors.newFixedThreadPool(8);
    pool.submit(() -> doWork(r));
    // 忘了 pool.shutdown()
}
```

一个 QPS 10 的接口，一天就是 86 万个池、几百万个线程 —— 但通常几小时就撞死 pids 了。

### 3.5 第五步：确认不是 native 内存

如果 `pids.current` 远低于 `pids.max`，那才是真的内存不足。此时看：

```bash
grep -E 'VmRSS|VmSize|Threads' /proc/1/status
jcmd 1 VM.native_memory summary   # 需 -XX:NativeMemoryTracking=summary
```

线程栈本身也要内存：默认 `-Xss1m`（Linux x64），200 个线程就是 200MB **虚拟地址空间**（实际 RSS 远小于此，因为栈是惰性分配的）。所以"线程多 → native OOM"通常不是栈，而是每个线程的 guard page + 内核 `task_struct`（约 8~16KB）+ 线程本地缓冲。

---

## 四、治理：把线程数做成预算，而不是事故

### 4.1 统一线程池注册表

不要让每个 Service 自己 `new ThreadPoolExecutor`。做一个集中注册表，启动时打印预算：

```java
@Component
public class ExecutorRegistry {
    private final Map<String, ThreadPoolExecutor> pools = new ConcurrentHashMap<>();

    public ThreadPoolExecutor register(String name, int core, int max, int queue) {
        ThreadPoolExecutor pool = new ThreadPoolExecutor(
            core, max, 60, TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(queue),
            r -> {
                Thread t = new Thread(r, name + "-" + r.hashCode() % 1000);
                t.setDaemon(true);
                return t;
            },
            new ThreadPoolExecutor.AbortPolicy());   // 有界队列 + 快速失败
        pools.put(name, pool);
        return pool;
    }

    @EventListener(ApplicationReadyEvent.class)
    public void reportBudget() {
        int total = pools.values().stream().mapToInt(ThreadPoolExecutor::getMaximumPoolSize).sum();
        int jvmBase = ManagementFactory.getThreadMXBean().getThreadCount();
        log.info("thread budget: jvmBase={} pools={} estimatedPeak={}",
                 jvmBase, total, jvmBase + total);
    }
}
```

启动日志里出现一行"我预计峰值 380 个线程"，你在设 `pids.max` 时就有依据了，而不是拍 4096。

### 4.2 有界队列 + 拒绝策略

线程数失控的根源几乎总是**无界队列 + 无上限线程**。`newFixedThreadPool` 和 `newCachedThreadPool` 都是危险品：

- `newFixedThreadPool`：`LinkedBlockingQueue` 无界 → 队列堆积到 OOM，线程数倒是稳定；
- `newCachedThreadPool`：`maximumPoolSize = Integer.MAX_VALUE` → 直接撞 pids。

正确姿势：

```java
new ThreadPoolExecutor(
    core, core,                       // 核心=最大，避免抖动
    0L, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(1000),   // 有界
    namedFactory,
    new ThreadPoolExecutor.CallerRunsPolicy());  // 或 AbortPolicy + 上层降级
```

### 4.3 启动自检：主动发现配额不匹配

```java
@Component
@RequiredArgsConstructor
public class PidsGuard implements ApplicationRunner {
    private final ThreadPoolProperties props;

    @Override
    public void run(ApplicationArguments args) {
        long max = readLong("/sys/fs/cgroup/pids.max", Long.MAX_VALUE);
        long cur = readLong("/sys/fs/cgroup/pids.current", 0);
        long expect = 40L + props.getMaxThreads() + props.getWorkerPoolSize() + 64;
        if (max < expect) {
            log.warn("[pids] cgroup pids.max={} 小于估算峰值 {}，高并发时会 unable to create native thread",
                     max, expect);
        }
        log.info("[pids] current={} max={} headroom={}", cur, max, max - cur);
    }

    private long readLong(String path, long def) {
        try {
            String s = Files.readString(Path.of(path)).trim();
            return "max".equals(s) ? Long.MAX_VALUE : Long.parseLong(s);
        } catch (Exception e) { return def; }
    }
}
```

这几十行代码能在**上线前**把"配额不够"这个隐患暴露出来，比线上炸一次便宜太多。

### 4.4 监控：三个指标足够

| 指标 | 来源 | 告警阈值 |
|---|---|---|
| `pids.current / pids.max` | cgroup 文件 + Micrometer Gauge | > 0.8 持续 5 分钟 |
| `pids.events.max` 增量 | 同上 | > 0 立即 |
| `jvm_threads_live_threads` | Micrometer 内置 | 相对基线翻倍 |

`jvm_threads_live_threads` 是 Micrometer 自动注册的，配上"周同比"（和上周同一时刻比）能极早发现线程泄漏 —— 泄漏的特征是**周一 100，周二 130，周三 170**，而 CPU 和内存都还正常，只有线程数在爬。

---

## 五、生产案例：两个真实事故

### 案例一：512 的 pids.max 与一个 200 线程的池

某服务在 K8s 里配了 `--pod-max-pids=512`（集群默认）。发布新版本时加了一个"批量导出"功能，`ThreadPoolExecutor(200, 200, ...)`。平时没问题，大促当天：

- Tomcat 打满 200；
- 导出池涨到 200；
- 加上 JVM 基线 40、sidecar 30 —— 470，还没到 512；
- 但 Tomcat 的 `NioBlockingSelector` 在阻塞写时会额外起线程（`X-NioBlockingSelector.BlockPoller`），加上一瞬间的临时线程，**突破 512**；
- 结果：`unable to create native thread`，整个服务 500。

修复不是调大 pids，而是：导出改成虚拟线程 + 信号量（20 并发），Tomcat 从 200 降到 100，业务池从 200 降到 32 + 有界队列。峰值线程数从 470 降到 120。

**教训：pids.max 是被动防线，线程预算才是主动设计。**

### 案例二：`ulimit -u` 而不是 pids

另一个服务不在 K8s 里，跑在物理机的 systemd 下。`LimitNPROC` 默认 4096，而该机器上跑了 3 个 JVM，每个 1500 线程 —— 加起来超过 4096，第三个 JVM 起不来。

`systemd` 的 `LimitNPROC` 是**按用户**统计的（`root` 用户的所有进程共享），不是按 service。所以要么每服务用独立 `User=`，要么显式调大 `LimitNPROC`。这个坑和 cgroup 完全无关，但错误消息一模一样。

---

## 六、面试追问

**Q1：`OutOfMemoryError: unable to create native thread` 有几种根因？怎么区分？**

三种：task 数超 `RLIMIT_NPROC`、cgroup `pids.max` 用尽、native 内存不足。区分看 `pids.events` 的 `max` 计数和 `pids.current/max` 比值 —— 有计数就是配额问题；`current` 远低于 `max` 才是真内存问题，此时用 NMT 看 `Thread` 分类占用。

**Q2：为什么线程数多了会 OOM？每个线程占多少内存？**

线程栈默认 1MB 虚拟地址（`-Xss`），但真正吃 RSS 的是已触碰的栈页（通常 8~64KB/线程）+ 内核 `task_struct`（约 8~16KB，不可 swap）+ glibc 每线程的 TLS/guard。所以 1000 线程大概 100~300MB 实际内存，但虚拟地址占 1GB。容器里 `VmSize` 会吓人，`VmRSS` 才是关键。

**Q3：虚拟线程会不会撞 pids.max？**

不会。虚拟线程是 JVM 堆内对象，只有 carrier 线程（默认 = CPU 核数）是 OS 线程。但虚拟线程会撞**堆内存**和**下游连接池**，所以仍然需要 `Semaphore` 限流，不能无限创建。

**Q4：`pids.max` 该设多少？**

按预算算：JVM 基线 40 + Web 容器 maxThreads + 业务池上限 + 中间件客户端 + sidecar + 20% 余量。经验值：2C4G 服务 512，4C8G 服务 1024，8C 以上 2048。设成 4096 等于没设 —— 真出问题时你希望它早失败（fail fast），而不是先耗尽内存再被内核 OOM kill。

**Q5：Tomcat 线程打满和 pids 打满怎么区分？**

Tomcat 打满时 `jstack` 里 `http-nio-*-exec-*` 数量 = `maxThreads`，且线程都在 `WAITING` 等下游；此时 pids 可能还有余量。pids 打满时是**新线程创建失败**，异常直接抛在 `Thread.start0`，已有的线程可能都还正常。前者是容量问题，后者是配额问题。

---

## 七、小结

| 认知 | 结论 |
|---|---|
| pids 记账单位 | task（进程 + 线程），不是"进程数" |
| 最可靠证据 | `/sys/fs/cgroup/pids.events` 的 `max` 计数 |
| Java 进程线程基线 | 25~40（空跑），中等服务峰值 250~400 |
| 虚拟线程 | 不占 pids，但占堆，需要信号量限流 |
| 治理核心 | 统一注册表 + 有界队列 + 启动自检 + 三个监控指标 |
| 配额设定 | 按预算算，留 20% 余量，不要用 4096 兜底 |

线程数是一个**被长期忽视的资源维度**：CPU 有配额、内存有配额、连接数有配额，唯独线程数常常没有预算。而它恰恰是最容易在流量高峰被击穿、报错信息又最容易误导人的那一个。把线程数纳入容量规划，比事后调 `-Xss` 有用得多。
