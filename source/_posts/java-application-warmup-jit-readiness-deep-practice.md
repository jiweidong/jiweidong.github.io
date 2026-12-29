---
title: 【Java 生产】JVM 预热与流量接入深度实战：分层编译、去优化与就绪探针
date: 2026-12-29 08:00:00
tags:
  - Java
  - JVM
  - JIT
  - 分层编译
  - 预热
  - Kubernetes
  - 性能调优
categories:
  - 性能调优
author: 东哥
---

# 【Java 生产】JVM 预热与流量接入深度实战

## 前言

先看一个几乎所有 Java 团队都经历过的场景。

晚上十点发布，滚动更新开始，新 Pod 一个个起来。`readinessProbe` 通过，流量打进来，然后监控上出现一条很漂亮的曲线：**P99 在 3 分钟内从 90ms 爬到 1.2s，再慢慢回落到 80ms**。`5xx` 不多，但超时告警响了几次。值班同学看一眼：CPU 没满、GC 正常、数据库正常、下游正常。第二天复盘，结论是四个字——「冷启动慢」。

这里有个很容易混淆的概念：**启动慢**和**预热慢**是两件相反的事。

- 启动优化（CDS/AppCDS、AOT、Leyden、减少 Bean、延迟初始化）追求的是「进程多久能开始接流量」；
- 预热（warmup）追求的是「开始接流量之后，多久能达到稳定性能」。

本文只讲第二件事，也就是**从第一个请求到第一万个请求之间发生了什么**，以及 Kubernetes/Spring Boot 侧该怎么把流量接入的时机卡对。文中会区分清楚它和 Code Cache、JIT 调优、启动优化那几篇文章的边界：那些文章讲「编译器怎么工作」，本文讲「一个真实的上线流程怎么用」。

---

## 一、为什么「刚启动」和「跑热了」能差 3~5 倍

### 1. 分层编译的五个层级

HotSpot 默认开启分层编译（Tiered Compilation），一个方法从第一次被调用到被 C2 编译，要经过：

| 层级 | 编译器 | 特点 | 代价 |
|---|---|---|---|
| Level 0 | 解释器 | 逐条字节码执行，带完整 profile 采集 | 慢 10~50 倍 |
| Level 3 | C1（profiling） | 生成带计数器的代码，不激进内联 | 快，但保留 profile |
| Level 4 | C2（optimizing） | 基于 profile 做内联、逃逸分析、循环优化 | 编译贵，产出快 |
| Level 1/2 | C1（no profile / limited profile） | 给「不值得上 C2」的方法用 | 介于中间 |

JDK 8 之后的默认路径大体是 `0 → 3 → 4`；方法调用次数和循环回边次数（back edge）达到阈值才升级。JDK 17/21 的默认值（以 `-XX:+PrintFlagsFinal` 输出为准）：

```text
Tier3InvocationThreshold      = 200
Tier3MinInvocationThreshold   = 100
Tier3CompileThreshold         = 2000
Tier3BackEdgeThreshold        = 60000
Tier4InvocationThreshold      = 5000
Tier4MinInvocationThreshold   = 600
Tier4CompileThreshold         = 15000
Tier4BackEdgeThreshold        = 40000
```

翻译成人话：**一个接口要被调到几千次，它内部的热点路径才可能上 C2**。如果你的服务 QPS 是 50，一个接口在 3 分钟内只被打 9000 次，那它有很长一段时间跑在解释执行 + C1 上。

这就是为什么「低 QPS 的服务，冷启动慢得更久」——不是 JVM 慢，是**样本攒不够**。

### 2. 除了编译，还有一堆「一次性」成本

真正让前几分钟难看的，往往不是分层编译本身，而是一串「第一次」：

| 第一次 | 触发时机 | 单次成本 | 现象 |
|---|---|---|---|
| 类加载 + 验证 + 解析 | 首次 `new`/首次 `invokevirtual` 解析 | 毫秒级抖动 | 首批请求 RT 毛刺 |
| 常量池解析（符号引用→直接引用） | 首次执行到该指令 | 微秒~毫秒 | 首次调用明显慢 |
| Jackson 序列化器生成 | 首次序列化某个 DTO | 毫秒~几十毫秒 | 新接口首次 RT 高 |
| 动态代理类生成 | 首次 `Proxy.newProxyInstance` / CGLIB | 毫秒级 | 首个 Spring Bean 调用慢 |
| 正则 `Pattern.compile` | 首次使用 | 微秒~毫秒 | 偶发毛刺 |
| Lambda 类的隐藏类定义 | 首次执行 `invokedynamic` | 微秒级 | 首次链路慢 |
| DNS 解析 | 首次访问下游域名 | 几十毫秒（还可能 5s 超时） | 首批请求超时 |
| TLS 握手 | 首次访问 HTTPS 下游 | 几毫秒~几十毫秒 | 首批请求 RT 高 |
| 连接池建连 | 首次借用 | 毫秒~百毫秒 | 尖峰 |
| 本地缓存未命中 | 首次查询 | 取决于回源 | 回源打爆下游 |

**结论：预热不是「打几个请求」那么简单，而是一份清单。** 只打首页，业务接口、消费入口、定时任务、异步线程池仍然是冷的。

### 3. 还有第三种敌人：去优化（Deoptimization）

即使你已经把方法编译到了 C2，它也可能被打回解释器。C2 的很多优化是**基于 profile 的投机**：

- `uncommon trap`：某个分支在预热期从没走过，C2 认为它不会走，直接按「不会发生」编译；一旦真走到，触发 trap，整段代码失效；
- 类层次分析（CHA）失效：预热时只加载了一个实现类，C2 按单态内联；上线后新实现类被加载，内联假设失效，方法 `made not entrant`；
- 分支频率极化：预热期 99% 走 A 分支，C2 按 A 分支重排；真实流量里 B 分支占 30%，代码退化；
- 多次重编译后 C2 放弃（`-XX:PerMethodRecompilationCutoff`），方法永久停在较低层级。

这就解释了一个反直觉的现象：**有些服务在压测环境（流量"干净"）预热得很好，一上生产反而抖动**。因为生产流量的参数分布更宽，预热期建立的 profile 是错的。

所以一个「合格」的预热，必须覆盖**多态分支、多种参数形态、多个实现类**，而不只是把调用计数器刷上去。

---

## 二、预热清单：到底要预热什么

我一般把预热对象分成四层，按「性价比」排序。

### 1. 代码层（必须有）

- 所有 HTTP 入口（Controller 的全部 `@RequestMapping`，包括不常被访问的管理接口）；
- 消息消费入口（`@KafkaListener`、RabbitMQ `@RabbitListener`、RocketMQ `@RocketMQMessageListener`）；
- 定时任务（`@Scheduled`、XXL-Job handler）——它们往往在启动后 1 分钟才第一次执行，第一次执行的 RT 会很难看；
- 异步线程池里的任务路径（`CompletableFuture` 里的 lambda、`@Async` 方法）；
- 校验器、序列化器（拿几种最典型的 DTO 走一遍 Jackson）；
- 数据库访问路径（MyBatis Mapper 的每个 statement、JDBC 的每种参数形态）。

### 2. 资源层（强烈建议）

- **数据库连接池**：HikariCP 默认 `minimumIdle = maximumPoolSize`，会在启动时建连（除非 `initializationFailTimeout` / 懒初始化），但**连接里的会话状态**（时区、字符集、`SET` 语句）要第一次用才建立；建议 `connectionTestQuery` 或 health check 提前跑一遍；
- **Redis / 下游 HTTP 客户端**：预热一次 `GET`，把 DNS、TLS、TCP、HTTP/2 设置全部走通；
- **本地缓存**：Caffeine 的 `LoadingCache` 在第一个请求时同步回源，最坏情况是第一个请求承担全量加载；在预热阶段主动 `getAll` 或 `refreshAfterWrite` 一次；
- **证书/密钥**：JWT 验签的 JWKS 拉取、`SSLContext` 初始化；
- **模板引擎/脚本引擎**：Thymeleaf、Groovy、SpEL 的首次编译。

### 3. JVM 层（按需）

- `-XX:+AlwaysPreTouch`：启动时把堆的每一页都触碰一遍，避免运行期缺页中断。代价是**启动时间变长、RSS 立即上升**，容器环境要确认内存 limit 够用，否则会被 OOMKill；
- `-XX:CICompilerCount`：默认值是 `log2(核数)` 级别的 2~4 个编译线程。CPU quota 很小的容器里，编译线程抢不到 CPU，会拖慢预热；
- **不建议** `-Xcomp`：强制全部方法走 C2，编译开销爆炸，启动极慢，还可能因为缺少 profile 而生成更差的代码。生产禁用；
- `-XX:CompileThresholdScaling` / `TieredStopAtLevel`：调参是「用性能换启动速度」，属于启动优化，不属于预热，谨慎。

### 4. 数据层（容易被忽略）

- 字典/配置缓存（`@PostConstruct` 里加载的那种）；
- 分片路由表、路由规则（ShardingSphere 的规则加载）；
- 特征/规则引擎的规则集。

---

## 三、四种预热实现方式，以及什么时候用哪种

### 方式 1：真实流量回放（效果最好）

把生产（或预发）的真实请求录下来，打给新实例。常见做法：

- 网关/入口 Nginx 的 access log 里存了 URI + query + header，写脚本重放；
- 用 GoReplay / goreplay 做流量复制（注意去重与幂等）；
- 公司内部的影子流量平台。

**优点**：覆盖度最真实，profile 与生产一致。
**风险**：会触发写操作、会消耗下游资源。必须满足：

1. 只回放 `GET` 或幂等接口；
2. 打上 `X-Warmup: true`，服务端识别后走「只读 + 缓存 + 不打外部」的分支；
3. **绝对不要**把回放请求打到支付、下单、发券、发短信这类接口。

### 方式 2：合成请求（最通用）

维护一份「代表性请求清单」（每种 Controller 3~5 个样例，覆盖不同参数形态），启动后并发打一遍。清单要放在配置中心或资源文件里，随接口变更一起维护——**这是一份需要 code review 的资产，不是随手写的脚本**。

### 方式 3：应用内 `ApplicationRunner` 预热（推荐和方式 2 搭配）

Spring Boot 里最好的挂载点是 `ApplicationRunner` / `CommandLineRunner`：

- 它执行时机在容器刷新完成之后、`ApplicationReadyEvent` 之前；
- Spring Boot 的 `ReadinessState` 在 `ApplicationReadyEvent` 时才变为 `ACCEPTING_TRAFFIC`；
- 也就是说：**在 Runner 里做的预热，天然发生在「就绪探针开始返回 200」之前**，不需要自己造一套状态机。

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class WarmupRunner implements ApplicationRunner {

    private final WarmupProperties props;
    private final WarmupClient client;
    private final MeterRegistry meterRegistry;

    @Override
    public void run(ApplicationArguments args) {
        if (!props.isEnabled()) {
            return;
        }
        Timer.Sample sample = Timer.start(meterRegistry);
        // 1) 资源层：连接池 / 下游 / 本地缓存，串行做，失败不抛出
        props.getResources().forEach(r -> {
            try {
                client.warm(r);
            } catch (Exception e) {
                log.warn("resource warmup failed: {}", r, e);
            }
        });

        // 2) 代码层：并发打代表性请求，设置总超时
        List<CompletableFuture<Void>> futures = props.getRequests().stream()
                .map(req -> CompletableFuture.runAsync(() -> {
                    try {
                        client.call(req);
                    } catch (Exception e) {
                        log.warn("request warmup failed: {}", req, e);
                    }
                }, warmupExecutor()))
                .toList();

        try {
            CompletableFuture.allOf(futures.toArray(CompletableFuture[]::new))
                    .orTimeout(props.getTimeout().toMillis(), TimeUnit.MILLISECONDS)
                    .join();
        } catch (Exception e) {
            // 预热超时不应该阻止启动，但一定要打点告警
            log.warn("warmup not finished in {}ms", props.getTimeout().toMillis(), e);
        }
        sample.stop(meterRegistry.timer("app.warmup.duration"));
        log.info("warmup finished, requests={}, resources={}",
                props.getRequests().size(), props.getResources().size());
    }

    private ExecutorService warmupExecutor() {
        return Executors.newFixedThreadPool(
                Math.max(1, Math.min(8, Runtime.getRuntime().availableProcessors())),
                r -> {
                    Thread t = new Thread(r, "warmup");
                    t.setDaemon(true);
                    return t;
                });
    }
}
```

几个必须注意的点：

| 注意点 | 原因 |
|---|---|
| 预热要**幂等** | Runner 可能被重跑（重启、上下文刷新） |
| 预热要**能关闭** | 本地开发、单测里不该跑 |
| 预热要**有超时** | 下游挂了你不能起不来 |
| 预热**失败不阻塞启动**（但要告警） | 否则一次下游抖动会导致全量 Pod 起不来，比冷启动更糟 |
| 预热线程数**不能超过 CPU** | 否则编译线程和业务线程互相抢，反而更慢 |
| 预热请求要**走完整链路** | 直接调 Service 只预热了业务代码，没预热 HTTP 序列化/拦截器/网关 |

### 方式 4：JVM 层预热（补充手段）

- `-XX:+AlwaysPreTouch`；
- CDS/AppCDS（这属于启动优化，但对首次类加载延迟也有帮助）；
- 用 `Class.forName` 主动加载一批「已知会被懒加载」的类（比如 SPI 实现、JDBC Driver、加密 Provider）。这招在「首次调用慢得离谱」的场景下很有效，但要维护清单，不能乱来。

---

## 四、怎么判断「预热好了」

不能靠 sleep 30 秒拍脑袋。至少看三类信号。

### 1. 编译侧信号

```bash
# 统一日志：看编译任务数量随时间的变化
java -Xlog:jit+compilation=info:file=/tmp/jit-%p.log ...

# 运行时查看编译器队列
jcmd <pid> Compiler.queue
# 查看 Code Cache 使用
jcmd <pid> Compiler.codecache

# 老版本参数（仍可用）
-XX:+PrintCompilation
```

`-Xlog:jit+compilation=info` 的输出里，方法编译是一个「由密到疏」的过程。**当每分钟的编译任务数降到个位数，基本说明 JIT 预热进入平台期**。

### 2. JFR 信号

JFR 里有 `jdk.Compilation`（编译耗时、层级、方法）和 `jdk.Deoptimization`（反优化原因、动作）事件：

```bash
jcmd <pid> JFR.start name=warmup settings=profile duration=120s filename=/tmp/warmup.jfr
jfr summary /tmp/warmup.jfr
jfr print --events jdk.Deoptimization /tmp/warmup.jfr | head -50
```

**重点关注 `jdk.Deoptimization`**。如果预热结束后反优化还在大量发生，说明你的 profile 建立错了（或者上线后加载了新类），预热等于白做。

### 3. 业务侧信号

| 指标 | 说明 |
|---|---|
| 接口 P99 的「时间序列形态」 | 理想是启动后 60~120s 内收敛到基线，之后平稳 |
| 单接口首次 RT | 用 Micrometer 记录「首个请求 RT」，与稳态对比 |
| 缓存命中率 | 预热后应直接到高位，而不是缓慢爬升 |
| 连接池 active/idle | 预热后 idle 应有值，不是 0 |
| 反优化次数 | 见上 |
| Code Cache 使用率 | 接近 `ReservedCodeCacheSize` 会触发 flush，前功尽弃 |

---

## 五、把去优化考虑进预热

真正做过生产预热的人，最后都会回到「profile 质量」这个问题上。几个实操建议：

### 1. 预热要覆盖多态

如果一个接口有 3 种参数形态（正常、边界、异常），预热清单里就要有 3 条。只打「正常路径」，C2 会把异常分支当 uncommon trap；线上一旦出现异常流量，直接退化。

### 2. 预热要覆盖多个实现类

典型场景：策略模式、SPI、多个 `MessageConverter`、多个 `HttpMessageConverter`。预热时如果只加载了 `Jackson`，上线后走 `Protobuf` 就会触发 CHA 失效。做法：**预热清单里为每种实现各准备 1 条请求**。

### 3. 不要在滚动发布时「一次性全量放开」

滚动发布本身就有 `maxSurge/maxUnavailable` 控制节奏。但 `readiness` 一通过，Service 就会把**全量新流量**平均分给所有就绪 Pod——如果 20 个新 Pod 同时就绪，每个都还没热，等于把冷启动的抖动放大 20 倍。

三个缓解手段：

- `minReadySeconds: 60`（Pod 就绪后先在 Service 里「观察 60 秒」才算 available，配合反优化观察）；
- 分批发布（先 1 个 Pod，观察 5 分钟，再放量）；
- 预热放在 readiness 之前（本文方式 3），并且把预热时长控制在 `startupProbe` 的预算内。

### 4. 警惕「预热污染」

预热请求会写入本地缓存、会填充连接池、会拨动负载均衡的权重。如果预热请求和真实请求参数差异很大（比如预热只查 ID=1 的热点数据），那么：

- 缓存里全是热点 key，真实长尾请求依然冷；
- 数据库连接被预热请求占用，真实请求排队。

因此预热清单要**按线上流量的分位数抽样**：热点接口打 20 次，长尾接口各打 1 次；不要一个接口打 1000 次。

---

## 六、Kubernetes 侧：探针的时序才是真正的开关

这是最容易写错的地方。三个探针职责不同：

| 探针 | 作用 | 失败后果 | 建议 |
|---|---|---|---|
| `startupProbe` | 判断容器「启动完成」 | 重启容器 | 给足预算（比如 120s），期间 liveness/readiness 不生效 |
| `readinessProbe` | 判断「能不能接流量」 | 从 EndpointSlice 摘除 | 与预热完成时机对齐 |
| `livenessProbe` | 判断「进程是不是死了」 | 重启容器 | 不要用它判断「热没热」 |

对应 Spring Boot：

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true     # 暴露 /actuator/health/liveness 和 /readiness
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

```yaml
# k8s deployment 片段
spec:
  minReadySeconds: 60            # 就绪后先观察 60s 再算 available
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 0
  template:
    spec:
      containers:
        - name: app
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            periodSeconds: 5
            failureThreshold: 24          # 最多等 120s
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8080 }
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            periodSeconds: 10
            failureThreshold: 6
```

时序上是这样一条线：

```text
容器启动
  → Spring 容器刷新
  → ApplicationRunner（预热在这里执行）
  → ApplicationReadyEvent → ReadinessState = ACCEPTING_TRAFFIC
  → readinessProbe 返回 200 → 进入 EndpointSlice
  → minReadySeconds 计时
  → 被负载均衡视为 available
```

**关键点**：`minReadySeconds` 是很多人不知道的开关。它和 readiness 的区别是——readiness 通过只是「可以被选中」，`minReadySeconds` 是「必须持续 ready 这么久才进入 available 集合」。在滚动发布（`maxUnavailable: 0`）时，它能让新 Pod 先自己跑一会儿，再接全量流量。

另外：**readiness 只影响新连接，不影响已有长连接**。如果服务端用 gRPC/WebSocket/长轮询，摘除 Pod 后老连接还在，流量并没有真正切走。这时候需要的是 `preStop` + 连接排空（graceful shutdown），这是另一个话题，此处只提醒一句：**预热解决「进得快」，排空解决「死得慢」，两者对称，都要配**。

---

## 七、真实案例与踩坑清单

### 案例：扩容 40 个 Pod，前 3 分钟 P99 从 80ms 到 900ms

- 现象：大促扩容，新 Pod readiness 通过即接流量，P99 曲线呈「尖峰后回落」，持续约 3 分钟；
- 排查：
  - CPU 不到 40%，GC 正常（Young GC 5ms），下游正常；
  - `-Xlog:jit+compilation=info` 显示前 90 秒编译任务密集，之后骤降；
  - JFR 中 `jdk.Deoptimization` 在 90~150 秒之间有一个小高峰（新参数形态触发）；
  - 连接池 active 在首分钟打满，idle=0（建连慢）；
  - 缓存命中率前 2 分钟只有 40%；
- 处理：
  1. 预热 Runner 覆盖 3 种参数形态 + 2 个消费者入口；
  2. `minReadySeconds: 60`，`maxSurge: 25%`，`maxUnavailable: 0`；
  3. 连接池 `minimumIdle` 与预热 `connectionTestQuery`；
  4. 本地缓存预热改成「分片异步加载」，避免首请求阻塞；
  5. 扩容前先用 1 个 Pod 做「金丝雀」，确认指标稳定后再全量扩。
- 结果：同样的扩容，P99 峰值降到 180ms，3 分钟内收敛。

### 踩坑清单

| 坑 | 现象 | 修法 |
|---|---|---|
| 预热请求打到了真实写接口 | 发了重复短信/重复下单 | 预热白名单 + `X-Warmup` header + 服务端拦截 |
| 预热把下游打满 | 下游限流，真实请求失败 | 控制并发数、按分位数抽样、错峰 |
| 预热超时卡死启动 | 下游抖动 → Pod 全部起不来 | 预热总超时 + 失败不阻塞 + 告警 |
| 用 `sleep` 当预热 | 看起来「等」了，其实什么都没热 | 真实请求 + 指标验证 |
| 只预热 HTTP 忘了消费者 | MQ 消费首次 RT 极差，堆积 | 把 Listener 的典型消息也走一遍 |
| `AlwaysPreTouch` 导致 OOMKill | 启动时 RSS 已接近 limit | 确认 `-Xmx` + 堆外 + 容器 limit 的关系 |
| `startupProbe` 预算不够 | 启动慢被误杀，反复重启 | 按 P99 启动时间 × 2 设 `failureThreshold` |
| 预热清单没人维护 | 新接口上线后天然冷 | 放进 PR 模板：新接口必须附 warmup 样例 |
| 预热后完全靠 C2 | 低 QPS 服务永远热不起来 | 用 `TieredStopAtLevel`/提高预热次数/接受现实并优化算法 |

---

## 八、面试/复盘追问

**Q1：JVM 预热到底在预热什么？**
答：三样东西——① 编译产物（方法从解释/C1 到 C2）；② 一次性初始化（类加载、序列化器、代理类、连接、DNS/TLS）；③ profile（分支频率、类型分布、单态/多态），而 profile 决定了 C2 的投机优化能不能成立。

**Q2：为什么新 Pod 的首批请求会慢，但压测环境不明显？**
答：压测环境的流量分布窄，profile 容易「一次到位」；生产流量分布宽，预热期建立的单态假设会被打破，触发去优化。所以预热要覆盖多态和边界。

**Q3：`-Xcomp` 能不能用来做预热？**
答：不能。`-Xcomp` 强制 C2 编译所有方法，① 启动极慢；② 没有 profile，C2 只能做保守优化，产出代码可能比 C1 还差；③ Code Cache 压力大。它只用于编译器测试。

**Q4：readiness 通过和「服务真正可用」是一回事吗？**
答：不是。readiness 只表达「我愿意接流量」，不代表「我已经热了」。要区分「可接流量」（readiness）和「性能达标」（预热完成 + minReadySeconds 观察）。很多人把 `readiness` 当成「热好了」的信号，这是最常见的误解。

**Q5：`minReadySeconds` 和 `readinessProbe` 有什么区别？**
答：readiness 是「能不能进 EndpointSlice」；`minReadySeconds` 是「进 available 集合前必须先 ready 多久」。前者是二值开关，后者是时间窗口。滚动发布时 `minReadySeconds` 能显著降低「就绪即接满」的抖动。

**Q6：预热会不会和「优雅停机」冲突？**
答：不冲突，但要对偶设计。预热是「新实例慢慢加流量」，优雅停机是「老实例慢慢减流量」。两者都要配合 Service 摘除时序与 `preStop`，否则会出现「新实例还没热、老实例已经被摘」的容量空窗。

**Q7：怎么用数据证明预热有效？**
答：看三条曲线——① 接口 P99 随启动时间的收敛曲线（预热前 vs 预热后）；② 每分钟编译任务数（`-Xlog:jit+compilation` 或 JFR `jdk.Compilation`）；③ 反优化次数（JFR `jdk.Deoptimization`）与 Code Cache 使用率。三条同时改善才算真的有效，只看 P99 可能是流量小造成的假象。

---

## 结语

预热这件事，本质上是在回答一个问题：**你的服务，是从「进程存在」开始算可用，还是从「性能达标」开始算可用？**

大部分线上抖动，不是代码写得差，而是把「进程活着」误当成了「服务就绪」。把预热清单产品化（代码 Review 的一部分）、把预热时机挂在 `ApplicationRunner` 上、把「就绪」和「热了」用 `minReadySeconds` 分开、把反优化监控起来——这四件事做完，冷启动的尖峰基本就消失了。

下一篇会讲 JAR 签名与代码签名校验，那是交付链路的另一头：**你发出去的包，怎么证明没被人改过。**
