---
title: 【Java AI】有状态对话服务的会话亲和与路由深度实战：粘性、前缀缓存局部性与优雅摘流
date: 2026-12-04 08:30:00
tags:
  - Java
  - AI
  - 架构
  - 网关
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】有状态对话服务的会话亲和与路由深度实战

## 前言

所有"AI 应用是无状态的"这句话，在流量上来之后都会被打脸。

一个典型的 LLM 对话服务，看起来只是"收请求 → 拼 prompt → 调模型 → 流式返回"，无状态、可随意扩缩容。但真跑起来你会发现三个东西把它变成了**事实上的有状态服务**：

1. **会话历史**：多轮对话要带上下文，历史存在哪、谁能读到；
2. **前缀缓存（Prompt Caching）**：模型侧对相同前缀有缓存，请求落到不同副本，命中率断崖式下跌；
3. **流式长连接**：一次 SSE 可能持续 30~120 秒，扩缩容时不能说断就断。

本文讲怎么在 Java 侧把这三点处理好：用一致性哈希 + 会话路由表实现亲和，用优雅摘流保护长连接，并用指标证明"亲和确实带来了收益"。

---

## 一、先分清：哪些状态必须亲和，哪些不必

不要一上来就做"全站粘性"。粘性是负载不均的温床。先按状态的性质分四层：

| 层 | 状态 | 存放位置 | 是否需要亲和 |
|---|---|---|---|
| L1 会话历史 | 消息列表、工具调用记录 | Redis / PG（共享） | **不需要**，任何副本都能读 |
| L2 会话运行态 | 正在生成的流、取消信号、临时 plan | 进程内存 | **需要**，或做成可恢复 |
| L3 前缀缓存 | 模型侧的 KV / prompt cache | 供应商侧或推理集群侧 | **需要**（亲和 = 命中率） |
| L4 连接 | SSE / WebSocket | 进程内存（连接对象） | **天然需要**，断线即断流 |

结论：

- L1 必须外置，否则副本一换、上下文全丢；
- L2 要么亲和、要么持久化（把 plan 和中间结果写 Redis，允许接管）；
- L3 是"软亲和"：不亲和只损失成本与首 token 延迟，不影响正确性；
- L4 是"硬约束"：只能在连接存活期内保证，扩缩容必须等它结束。

**很多团队的错误是把 L1 也做成亲和**，于是副本一旦挂掉，用户正在进行的对话直接 500。正确做法是 L1 外置 + L2/L3/L4 亲和。

---

## 二、路由策略：从轮询到 cache-aware

### 2.1 四种策略对比

| 策略 | 缓存命中率 | 负载均衡 | 故障影响 | 实现复杂度 |
|---|---|---|---|---|
| 轮询 / 随机 | 1/N（N=副本数） | 最好 | 无 | 极低 |
| IP / Header 哈希 | 取决于分布 | 一般（热点会倾斜） | 会话丢失 | 低 |
| sessionId 一致性哈希 | 高（同会话稳定） | 好（虚拟节点） | 会话需重建 | 中 |
| cache-aware（按前缀哈希） | 最高 | 需配合容量水位 | 缓存失效 | 高 |

### 2.2 为什么"轮询 + 前缀缓存"是浪费钱

假设系统 prompt 有 3000 token，供应商的前缀缓存能省 90% 的输入成本，但缓存是**按副本/节点**的。N=8 个副本轮询，同一会话的第二次请求落到另一个副本 → 缓存未命中。

粗算：每天 100 万次请求，平均输入 4000 token，命中时单价 $0.3/M，未命中 $3/M。

```
不亲和： 100万 × 4000 × $3/M   = $12,000/天
亲和后 80% 命中：
         100万 × 4000 × (0.8×$0.3 + 0.2×$3)/M = $3,360/天
```

一天省 8600 美元 —— 这就是"亲和"在 LLM 应用里的真实价值。它不是为了"会话不丢"，而是为了**钱和首 token 延迟**。

### 2.3 一致性哈希的实现

```java
public final class HashRing<T> {

    private final TreeMap<Long, T> ring = new TreeMap<>();
    private final int virtualNodes;
    private final HashFunction hash;

    public HashRing(Collection<T> nodes, int virtualNodes, HashFunction hash) {
        this.virtualNodes = virtualNodes;
        this.hash = hash;
        for (T node : nodes) {
            addNode(node);
        }
    }

    public void addNode(T node) {
        for (int i = 0; i < virtualNodes; i++) {
            ring.put(hash.hash(node.toString() + "#" + i), node);
        }
    }

    public void removeNode(T node) {
        for (int i = 0; i < virtualNodes; i++) {
            ring.remove(hash.hash(node.toString() + "#" + i));
        }
    }

    /** 返回顺时针第一个节点；空的环返回 null */
    public T route(String key) {
        if (ring.isEmpty()) {
            return null;
        }
        Map.Entry<Long, T> e = ring.ceilingEntry(hash.hash(key));
        return (e != null ? e : ring.firstEntry()).getValue();
    }
}
```

三个参数很关键：

- **虚拟节点数**：100~200。太少（如 10）在副本数变化时倾斜严重；太多则内存与重建成本上升。
- **哈希函数**：用 `MurmurHash3` 或 `xxHash`，不要用 `String.hashCode()` —— 它的分布对短字符串（如 UUID 前缀）不够均匀，且容易被构造热点。
- **key 的选择**：`sessionId` 稳定但会让"超长会话"钉死在一个副本；`tenantId + sessionId` 能让同一租户的请求更集中（对租户级配额友好）；`promptPrefixHash` 能让"同一系统 prompt 的不同用户"共享缓存。

实践中常用**两级 key**：

```java
// 一级：租户级缓存（系统 prompt 相同）走前缀哈希
// 二级：会话级状态走 sessionId
String routingKey = tenant.getCacheScope() == SHARED
        ? "pfx:" + sha256(systemPrompt)
        : "ses:" + sessionId;
```

### 2.4 路由表：一致性哈希解决不了"迁移"

一致性哈希只保证"尽量不变"，副本增减时仍有 1/N 的 key 会漂移。对 L2（运行态）来说，漂移意味着"正在生成的回答丢了"。所以还需要一张**显式路由表**：

```java
@Component
public class SessionRouter {

    private final StringRedisTemplate redis;
    private final HashRing<String> ring;
    private static final Duration TTL = Duration.ofMinutes(30);

    /** 查询会话所在副本；不存在则按环分配并落表 */
    public String locate(String sessionId) {
        String key = "route:ses:" + sessionId;
        String bound = redis.opsForValue().get(key);
        if (bound != null && ring.contains(bound)) {
            redis.expire(key, TTL);          // 活跃会话续期
            return bound;
        }
        String target = ring.route(sessionId);
        // SET NX：并发下只允许一个写者，避免两个副本都认为自己拥有会话
        redis.opsForValue().setIfAbsent(key, target, TTL);
        return redis.opsForValue().get(key);
    }

    /** 副本下线时，把归属它的会话标记为"可迁走" */
    public void drain(String node) {
        ring.removeNode(node);
        // 不清 key，让它自然过期；新请求会因 contains() 为 false 而重新分配
    }
}
```

`setIfAbsent` 这一步是必须的：两个并发请求同时发现"表里没有"，会各自算出同一个 target（一致性哈希是确定的），但如果不加 NX，后写的可能覆盖前写的（在副本列表恰好变化的窗口内）。

---

## 三、Spring Cloud Gateway 落地

### 3.1 自定义路由 Filter

```java
@Component
public class SessionAffinityFilter extends GlobalFilter implements Ordered {

    private final SessionRouter router;
    private final LoadBalancerClientFactory lbFactory;

    public SessionAffinityFilter(SessionRouter router, LoadBalancerClientFactory lbFactory) {
        this.router = router;
        this.lbFactory = lbFactory;
    }

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String sessionId = exchange.getRequest().getHeaders().getFirst("X-Session-Id");
        if (sessionId == null || sessionId.isBlank()) {
            return chain.filter(exchange);   // 新会话：走默认负载均衡
        }
        String target = router.locate(sessionId);
        if (target == null) {
            return chain.filter(exchange);
        }
        ServerWebExchange mutated = exchange.mutate()
                .request(r -> r.headers(h -> h.set("X-Affinity-Target", target)))
                .build();
        return chain.filter(mutated);
    }

    @Override
    public int getOrder() {
        return -100;   // 必须在 LoadBalancerClientFilter(-10100?) 之前改写目标
    }
}
```

然后在 `application.yml` 里用一个自定义 `ReactorServiceInstanceLoadBalancer`，优先返回 `X-Affinity-Target` 指定的实例，找不到再回退到轮询：

```java
public class AffinityLoadBalancer implements ReactorServiceInstanceLoadBalancer {

    private final ObjectProvider<ServiceInstanceListSupplier> supplier;
    private final AtomicInteger cursor = new AtomicInteger();

    @Override
    public Mono<Response<ServiceInstance>> choose(Request request) {
        return supplier.getIfAvailable().get(request).next().map(instances -> {
            String target = extractTarget(request);
            if (target != null) {
                for (ServiceInstance i : instances) {
                    if (i.getInstanceId().equals(target)) {
                        return new DefaultResponse(i);   // 命中亲和
                    }
                }
                // 目标已下线：降级为轮询，并打点（这是"会话迁移"信号）
                Metrics.counter("affinity.miss", "reason", "target_gone").increment();
            }
            if (instances.isEmpty()) {
                return new EmptyResponse();
            }
            int idx = Math.floorMod(cursor.getAndIncrement(), instances.size());
            return new DefaultResponse(instances.get(idx));
        });
    }
}
```

### 3.2 SSE 的坑：Filter 里不能缓冲

`GlobalFilter` 拿到的 `DataBuffer` 是流式的。如果你在 filter 里读了 body 去算 hash，就必须 `join` 整个流 —— 对 SSE 来说等于把流变成非流，首 token 延迟直接爆炸。

**正确做法：从 header 或 query 取会话标识，绝不读 body。** 这也是为什么很多 AI 网关要求客户端带 `X-Session-Id` / `X-Conversation-Id`。

---

## 四、长连接的优雅摘流

### 4.1 为什么不能直接摘

滚动发布时，K8s 默认 `SIGTERM` 后等 `terminationGracePeriodSeconds`（默认 30s）就 `SIGKILL`。而一次 LLM 流式回答可能跑 120 秒 —— 用户看到的是"回答到一半突然断了"。

### 4.2 三阶段摘流

```
阶段 1（0s）      ：从注册中心摘除，不再接收新会话
阶段 2（0 ~ T1）  ：已有会话继续；拒绝新会话（返回 503 + Retry-After）
阶段 3（T1 ~ T2） ：等在途流结束；超过 T2 强制中断并记录"被截断会话数"
```

对应配置：

```yaml
# Deployment
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "curl -X POST localhost:8080/admin/drain && sleep 5"]
terminationGracePeriodSeconds: 180   # 必须 > 最长流时长
```

`/admin/drain` 做两件事：把健康检查置为 `OUT_OF_SERVICE`，并让 LB 停止分配。

```java
@PostMapping("/admin/drain")
public ResponseEntity<Void> drain() {
    draining.set(true);
    // 从 Nacos/Eureka 摘除
    registration.setStatus(OUT_OF_SERVICE);
    // 等待在途流结束，最多 150s
    long deadline = System.currentTimeMillis() + 150_000;
    while (activeStreams.get() > 0 && System.currentTimeMillis() < deadline) {
        LockSupport.parkNanos(Duration.ofMillis(200).toNanos());
    }
    log.info("drain finished, activeStreams={}, truncated={}",
             activeStreams.get(), truncated.get());
    return ResponseEntity.ok().build();
}
```

### 4.3 用虚拟线程计数器而不是 AtomicInteger 猜

流式接口的"在途数"要精确。用 `LongAdder` 包裹 `SseEmitter` 的生命周期：

```java
public SseEmitter stream(String sessionId, ChatRequest req) {
    SseEmitter emitter = new SseEmitter(180_000L);
    activeStreams.increment();
    AtomicBoolean closed = new AtomicBoolean(false);
    Runnable release = () -> {
        if (closed.compareAndSet(false, true)) {
            activeStreams.decrement();
        }
    };
    emitter.onCompletion(release);
    emitter.onTimeout(release);
    emitter.onError(e -> release.run());

    executor.execute(() -> {
        try {
            chatClient.prompt(req).stream().content()
                      .doOnNext(chunk -> { try { emitter.send(chunk); } catch (IOException e) { emitter.completeWithError(e); } })
                      .blockLast();
            emitter.complete();
        } catch (Exception e) {
            emitter.completeWithError(e);
        } finally {
            release.run();
        }
    });
    return emitter;
}
```

注意 `onCompletion/onTimeout/onError` 三个回调都要挂 —— 只挂 `onCompletion` 在客户端断开时不会触发，`activeStreams` 永远不归零，摘流会一直等到超时。

---

## 五、指标：证明亲和"值这个钱"

没有指标的亲和就是玄学。四个必看：

| 指标 | 定义 | 目标 |
|---|---|---|
| `prompt_cache_hit_ratio` | 命中缓存的输入 token / 总输入 token | > 60%（有系统 prompt 的场景） |
| `affinity_hit_ratio` | 命中目标副本的请求 / 带 sessionId 的请求 | > 95% |
| `replica_qps_skew` | max(QPS) / avg(QPS) | < 1.3 |
| `session_migration_rate` | 因副本下线而重分配的次数 / 分钟 | 发布期允许尖峰，平时 < 5 |

再加两个体验指标：`ttft_p99`（首 token）与 `stream_truncated_total`（被截断的流数）。

如果 `affinity_hit_ratio` 高但 `prompt_cache_hit_ratio` 没涨，说明**你的 key 选错了**：会话稳定了，但前缀不一致（比如 system prompt 里带了时间戳、用户名、随机 ID），缓存永远不命中。

---

## 六、生产踩坑

**坑 1：system prompt 里带动态内容。**
`"你是助手，当前时间 2026-12-04 08:30:12"` —— 每秒都变，前缀缓存 0 命中。**所有动态内容必须放在 system prompt 之后**，前缀部分保持字节级稳定。

**坑 2：粘性 + 滚动发布 = 雪崩。**
发布时所有会话瞬间涌向剩余副本，剩余副本因连接数暴涨而拒绝服务。解法：分批发布（每次 ≤ 25%）+ 发布期临时提高单副本上限 + 提前预热。

**坑 3：会话表 TTL 太短。**
TTL 30 分钟，用户去开个会回来，会话被重新分配到另一个副本，历史还在（L1 外置）但前缀缓存全冷。要么 TTL 跟"用户活跃窗口"对齐，要么在路由表里记录"最后活跃时间"做滑动续期。

**坑 4：一致性哈希的节点标识用了 IP。**
Pod 重建后 IP 变化 → 环上节点全变 → 所有会话漂移。**节点标识必须用稳定的 `instanceId`（StatefulSet 的 ordinal 或注册中心分配的逻辑 ID）**。

**坑 5：跨可用区亲和与容灾矛盾。**
为了缓存命中把所有会话钉在同可用区，那个 AZ 挂了就全挂。正确做法：**同 AZ 优先，跨 AZ 兜底**（亲和失败时降级轮询，并接受缓存冷启动）。

**坑 6：网关层做了亲和，服务层又做了一次。**
两层各自维护路由表，副本列表不一致时会出现"网关说在 A，服务说在 B"的循环跳转。**只在一层做亲和**，另一层透传。

**坑 7：把 `SseEmitter` 的超时设成 0（永不超时）。**
客户端断网后连接永远不释放，线程/连接泄漏，最后 OOM。必须有有限超时 + 心跳注释帧（`: ping\n\n`）。

---

## 七、面试追问

**Q1：LLM 应用为什么需要会话亲和？无状态不是更好吗？**
因为前缀缓存与流式连接都有局部性。无状态会牺牲缓存命中率（成本 × N 倍）与首 token 延迟；流式连接更是物理上绑在某个进程上。所以是"业务状态外置 + 运行态亲和"的混合模型，而不是纯粹的无状态。

**Q2：一致性哈希能保证会话不迁移吗？**
不能。它只保证"节点变化时尽量少迁移"（约 1/N 的 key 受影响）。要绝对不迁移，得用固定分片 + 显式路由表，代价是扩缩容时必须做数据/状态迁移。

**Q3：前缀缓存命中的前提是什么？**
请求的**前缀字节完全一致**（模型供应商通常按 token 序列的前 N 个 token 做匹配），且落在同一个缓存域。任何动态内容（时间、用户名、随机 ID）出现在前缀里都会破坏命中。此外缓存有 TTL（通常几分钟到几小时），长时间不活跃会失效。

**Q4：滚动发布时怎么保证用户不中断？**
三阶段摘流：先从注册中心摘除 → 拒绝新会话但保留已有连接 → 等在途流结束（有上限）→ 才允许进程退出。`terminationGracePeriodSeconds` 必须大于最长流时长，`preStop` 要真的等到 drain 完成。

**Q5：怎么衡量亲和策略的收益？**
看三个数：缓存命中率带来的**成本下降**（token 计费差）、**TTFT P99 下降**、以及**负载倾斜度**（max/avg QPS）。如果倾斜度超过 1.3，说明亲和过头了，需要引入"热点会话拆分"或"容量水位感知路由"。

**Q6：会话历史放 Redis，怎么保证多轮一致？**
用"追加 + 版本号"：每次写入 `RPUSH` 并 `INCR` 版本，读取时带版本；生成回复前先 `SETNX` 一个"生成中"标记，避免同一会话并发两次生成导致历史错乱。超长会话要做摘要压缩（丢中间、留头尾 + 摘要）。

---

## 总结

- LLM 对话服务的"状态"分四层：历史（外置）、运行态（亲和或可恢复）、前缀缓存（软亲和）、连接（硬亲和）。
- 亲和的真正收益是**成本与首 token 延迟**，不只是"会话不丢"；用一致性哈希 + 显式路由表实现，key 的选择决定成败。
- 前缀缓存要求**前缀字节稳定**，所有动态内容必须后置。
- 长连接必须三阶段摘流，`terminationGracePeriodSeconds` 要覆盖最长流时长。
- 用 `prompt_cache_hit_ratio` / `affinity_hit_ratio` / `qps_skew` / `migration_rate` 四个指标证明收益，别靠感觉。
