---
title: 【Java AI】LLM 请求合并（Single-Flight）深度实战：同一 Prompt 并发 200 次，只打一次上游
date: 2026-12-10 08:15:00
tags:
  - Java
  - AI
  - Spring AI
  - 缓存
  - 虚拟线程
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】LLM 请求合并（Single-Flight）深度实战

## 前言

先看一个真实账单。

某电商的「商品卖点总结」接口，首页一次渲染会请求 40 个商品的总结，而首页 QPS 峰值 300。同一时刻，同一个商品的总结请求会被不同用户、不同实例重复打到 LLM 上——因为缓存还没写回。

结果：单商品总结的 LLM 调用量是理论值的 **18 倍**，月账单 4700 美元，其中约 4200 美元是重复计算。

这不是缓存没做好，而是缓存有一个天然的窗口期：**第一次请求还没返回时，缓存里什么都没有**。这个窗口期在高并发下会被放大成「缓存击穿」，在 LLM 场景里比在数据库场景里贵得多——数据库一次击穿是一个查询，LLM 一次击穿是一次几万 token 的生成。

解法是 **single-flight / 请求合并**：同一个 key 的并发请求，只有一个真正打到上游，其余全部挂在这个请求的结果上。

听起来简单，但落到 LLM 上有一堆坑：流式怎么共享、失败怎么传播、超时怎么算、租户怎么隔离。这篇文章把工程实现拆完。

---

## 一、先定位：单飞在缓存体系里的位置

LLM 侧的四层防线，职责完全不同：

| 层 | 机制 | 命中条件 | 典型命中率 | 省的是 |
|---|---|---|---|---|
| L1 精确缓存 | 请求指纹完全一致（含 prompt 版本、模型、参数） | 完全相同 | 20~40% | 重复调用 |
| L2 语义缓存 | 向量相似度 > 阈值 | 语义近似 | 5~20% | 近似调用 |
| L3 单飞合并 | 同一 key **正在飞行中** | 时间窗口内并发 | 高并发时 30~70% | 并发重复 |
| L4 降级 | 缓存空 + 上游超时 → 兜底内容 | — | — | 可用性 |

关键区别：**L1/L2 是「时间维度的复用」，L3 是「并发维度的复用」。** 语义缓存做得再好，也治不了「冷启动那一秒 200 个并发」。

所以单飞不是缓存的替代，是缓存的**前置**：先合并并发，合并后的结果再写缓存。

---

## 二、原理：`ConcurrentHashMap` + `CompletableFuture`

最小实现只有十几行：

```java
public final class SimpleSingleFlight<K, V> {
    private final ConcurrentHashMap<K, CompletableFuture<V>> inFlight = new ConcurrentHashMap<>();

    public V execute(K key, Supplier<V> loader) throws Exception {
        CompletableFuture<V> mine = new CompletableFuture<>();
        CompletableFuture<V> existing = inFlight.putIfAbsent(key, mine);
        if (existing != null) {
            return existing.get();          // 搭车
        }
        try {
            V value = loader.get();         // 只有第一个线程真正执行
            mine.complete(value);
            return value;
        } catch (Throwable t) {
            mine.completeExceptionally(t);
            throw t;
        } finally {
            inFlight.remove(key, mine);     // 只删自己那一个
        }
    }
}
```

三个细节决定正确性：

1. **`putIfAbsent` 而不是 `computeIfAbsent`**。`computeIfAbsent` 在 mapping function 里做阻塞操作会锁住整个 bin，且 JDK 有「递归更新」检测，容易死锁。单飞的 loader 是网络调用，绝不能在 `computeIfAbsent` 里跑。
2. **`inFlight.remove(key, mine)` 要带 value 比对**，否则可能误删后来者刚放进去的新 future。
3. **移除必须在 `complete` 之后**。反过来会出现「结果已好但 remove 前有人搭上了已完成的 future」——这其实没问题；真正的问题是 remove 在 complete 之前，会让后来的请求开启第二次上游调用。

上面这版能解决 80% 的场景。但 LLM 不是普通 RPC，剩下 20% 才是要命的部分。

---

## 三、LLM 特有的四个难题

### 难题 1：流式（SSE）无法「返回一个值」

LLM 的核心体验是流式首字延迟（TTFT）。如果单飞只支持「等全部生成完再返回」，那所有搭车者的 TTFT 都变成了「第一个请求的完整生成时间」——用户体验倒退。

所以需要**共享流**：一个上游 SSE 流，广播给 N 个下游订阅者，并且要给「中途加入」的订阅者回放已收到的内容。

### 难题 2：失败不能缓存

普通缓存会把失败结果丢掉；单飞不一样，失败必须**广播给所有等待者**（他们等了这么久，必须知道失败了），但**绝不能写进 L1 缓存**。否则一次网络抖动会让这个 key 在缓存 TTL 内永久失败。

### 难题 3：取消语义

10 个订阅者，9 个因为用户关闭页面断开了，剩下 1 个还在等。这时候上游该取消吗？不该。但如果 10 个全断了，上游必须取消——否则你在为一个没人要的结果付 token 钱。

这叫**引用计数取消**：`refCount == 0` 才 cancel 上游。

### 难题 4：超时预算不对称

第一个请求的 deadline 是 30s，第 25 秒来的搭车者只剩 5s 预算。他不能等满 30s，否则他的调用方早就超时了。所以每个订阅者要有**独立的等待超时**，超时后自己降级返回，但不影响上游继续跑（上游的结果仍会写缓存，供后续请求命中）。

---

## 四、完整实现：支持流式、引用计数与独立超时

先定义事件模型（对齐 OpenAI/Anthropic 的流式语义）：

```java
public sealed interface LlmEvent permits Delta, Done, Failed {
    record Delta(String text) implements LlmEvent {}
    record Done(String finishReason, int promptTokens, int completionTokens) implements LlmEvent {}
    record Failed(String code, String message, boolean retryable) implements LlmEvent {}
}
```

### 1. 共享流的核心：环形缓冲 + 订阅者列表

```java
final class SharedLlmStream {
    private final List<LlmEvent> history = new ArrayList<>();   // 已产生的事件（用于回放）
    private final List<Consumer<LlmEvent>> subscribers = new CopyOnWriteArrayList<>();
    private final AtomicInteger refCount = new AtomicInteger();
    private volatile boolean finished = false;
    private volatile LlmEvent terminal;                          // Done 或 Failed

    /** 订阅：先回放历史，再挂到实时通道 */
    synchronized void subscribe(Consumer<LlmEvent> sink) {
        refCount.incrementAndGet();
        for (LlmEvent e : history) {
            sink.accept(e);          // 回放：保证中途加入者拿到完整前缀
        }
        if (terminal != null) {
            sink.accept(terminal);
        } else {
            subscribers.add(sink);
        }
    }

    synchronized void publish(LlmEvent e) {
        if (finished) return;
        history.add(e);
        if (e instanceof Done || e instanceof Failed) {
            finished = true;
            terminal = e;
        }
        for (Consumer<LlmEvent> s : subscribers) {
            try {
                s.accept(e);
            } catch (Exception ex) {
                subscribers.remove(s);   // 慢/坏订阅者剔除，不能拖累全场
            }
        }
        if (finished) subscribers.clear();
    }

    int release() { return refCount.decrementAndGet(); }
}
```

三个设计决策要说清楚：

- **history 只存事件，不存拼接后的字符串**。存字符串会导致中途加入者拿到一个巨大的首包，破坏流式体验。
- **history 要有上限**（比如 2000 个事件或 512KB），超出后停止回放，改发一个「请重新请求」的终止事件。否则一个 100K token 的生成会把内存吃光。
- **慢订阅者直接剔除**，不阻塞 `publish`。LLM 流是单向广播，为一个卡住的客户端拖慢所有人是灾难。

### 2. 合并器

```java
@Component
public class LlmCoalescer {

    private final ConcurrentHashMap<String, Flight> flights = new ConcurrentHashMap<>();
    private final ChatModel chatModel;     // Spring AI 的 ChatModel / StreamingChatModel
    private final MeterRegistry meters;

    public SharedLlmStream joinOrStart(String key, LlmRequest req) {
        SharedLlmStream stream = new SharedLlmStream();
        Flight mine = new Flight(stream, req);
        Flight existing = flights.putIfAbsent(key, mine);

        if (existing != null) {
            meters.counter("llm.coalesce.hit").increment();
            existing.stream.subscribe(noop -> {});   // 仅计数用（真实场景由调用方订阅）
            return existing.stream;
        }

        meters.counter("llm.coalesce.start").increment();
        startUpstream(key, mine);
        return stream;
    }

    private void startUpstream(String key, Flight flight) {
        Thread.ofVirtual().name("llm-flight-", 0).start(() -> {
            try {
                Flux<LlmEvent> upstream = streamingChatModel.stream(flight.req.toPrompt());
                upstream.subscribe(
                    chunk -> flight.stream.publish(new Delta(chunk.getText())),
                    err  -> finish(key, flight, new Failed("UPSTREAM", err.getMessage(), true)),
                    ()   -> finish(key, flight, new Done("stop", 0, 0))
                );
            } catch (Throwable t) {
                finish(key, flight, new Failed("START", t.getMessage(), false));
            }
        });
    }

    private void finish(String key, Flight flight, LlmEvent terminal) {
        flight.stream.publish(terminal);
        flights.remove(key, flight);      // 先 publish 再 remove：保证不会漏掉搭车者
        if (terminal instanceof Done done) {
            cache.put(key, flight.accumulated(), Duration.ofMinutes(30));  // 只缓存成功
        }
    }
}
```

注意 `finish` 里的顺序：**先 publish 终止事件，再 remove。** 如果先 remove，会有一个窗口期让新请求创建第二个 flight，而旧 flight 的结果刚好写进缓存——两次调用，白花钱。

### 3. 调用方：独立超时 + 自己降级

```java
public SseEmitter stream(String productId, Duration myBudget) {
    String key = keyOf(productId);
    SharedLlmStream stream = coalescer.joinOrStart(key, requestFor(productId));

    SseEmitter emitter = new SseEmitter(myBudget.toMillis());
    AtomicBoolean closed = new AtomicBoolean();

    stream.subscribe(event -> {
        if (closed.get()) return;
        try {
            switch (event) {
                case LlmEvent.Delta d -> emitter.send(SseEmitter.event().data(d.text()));
                case LlmEvent.Done done -> { emitter.complete(); closed.set(true); }
                case LlmEvent.Failed f -> { emitter.completeWithError(new RuntimeException(f.message())); closed.set(true); }
            }
        } catch (IOException e) {
            closed.set(true);
            emitter.completeWithError(e);
        }
    });

    // 引用计数：客户端断开 → 减引用；归零才取消上游
    emitter.onCompletion(() -> release(key, stream));
    emitter.onTimeout(() -> { 
        closed.set(true);
        emitter.complete();
        release(key, stream);
    });
    return emitter;
}
```

`myBudget` 就是「我这个请求还能等多久」。它小于上游的生成时间时，调用方会先拿到超时，但上游继续跑完并写缓存——下一个请求直接命中。

---

## 五、key 设计：这里错了会出数据泄露

LLM 单飞的 key 必须是「**结果可互换**」的充分条件。少一个维度会串数据，多一个维度会降低命中率。

```java
String keyOf(LlmRequest r) {
    return sha256(String.join("\u0001",
        r.tenantId(),            // ① 必须：跨租户绝不能合并
        r.modelId(),             // ② 必须：不同模型结果不同
        r.modelVersion(),        // ③ 建议：同模型不同快照结果会漂移
        r.promptTemplateId() + ":" + r.promptVersion(),  // ④ 必须
        r.temperature() == 0 ? "t0" : "tn",              // ⑤ 建议：只区分是否确定性
        String.valueOf(r.maxTokens()),
        normalize(r.variables()),        // ⑥ 必须：变量排序后序列化
        r.toolsHash(),                   // ⑦ 有工具调用时
        r.responseFormat()               // ⑧ JSON schema 影响输出
    ));
}
```

几个容易漏的：

- **`temperature > 0` 的请求原则上不该单飞**，因为每次结果本来就不同，合并等于「把随机性抹掉」。实务上可以合并（省钱的收益大于随机性损失），但要在产品层确认可接受。
- **`tenantId` 必须在 key 里**，哪怕上游 prompt 完全一样。否则 A 租户的私有文档摘要会被 B 租户拿到——这是 PII 级别的安全事故。
- **用户相关的上下文（如用户画像、权限范围）** 要么进 key，要么不进 prompt。半进半出最危险。
- **`variables` 必须排序后序列化**（用 TreeMap 或规范 JSON），否则字段顺序不同会算出不同 key，命中率归零。

---

## 六、与限流的联动：单飞是「免费的限流器」

假设上游 RPM 限制 600，单实例 QPS 50，平均 3 个并发请求同一个 key：

- 不合并：50 QPS × 60 = 3000 RPM，**5 倍超限**，触发 429。
- 合并后：50 / 3 ≈ 17 QPS → 1020 RPM，接近上限。
- 再把 TTL 缓存接上：可能降到 600 以下。

所以顺序应该是：**单飞 → 令牌预扣 → 上游调用**。先合并再扣令牌，能显著降低配额消耗：

```java
if (flightCreated) {                      // 只有真正发起的请求才扣配额
    tokenBucket.tryAcquire(estimatedTokens);
}
```

---

## 七、观测：五个必须有单飞的指标

| 指标 | 含义 | 健康值 |
|---|---|---|
| `llm.coalesce.ratio` | 搭车数 / 总请求数 | 高并发下 0.3~0.7 |
| `llm.coalesce.wait.p99` | 搭车者等待时长 | 应接近上游 p99，不能更高 |
| `llm.coalesce.abandoned` | 搭车者超时/断开数 | < 5% |
| `llm.coalesce.flight.size` | 单个 flight 的订阅者数 | 观察热点 key |
| `llm.coalesce.orphan` | 无人订阅但仍在跑的 flight | 应为 0（有就是引用计数漏了） |

`llm.coalesce.orphan` 尤其重要：它意味着你在为没人要的结果付钱。用定时任务扫一遍：

```java
@Scheduled(fixedDelay = 10_000)
void reapOrphans() {
    flights.forEach((k, f) -> {
        if (f.stream.refCount() == 0 && f.ageMillis() > 5_000) {
            f.cancel();
            flights.remove(k, f);
            meters.counter("llm.coalesce.orphan").increment();
        }
    });
}
```

---

## 八、踩坑清单

1. **在 `computeIfAbsent` 里做网络调用** → 锁 bin、可能死锁。用 `putIfAbsent`。
2. **失败结果写进缓存** → 一次抖动导致该 key 在 TTL 内永久失败。只缓存 `Done`。
3. **key 不含租户** → 跨租户数据泄露。这是最严重的一类。
4. **`variables` 未规范化** → 字段顺序不同，key 不同，命中率接近 0。
5. **搭车者超时后没减引用** → `refCount` 永远大于 0，上游为空气烧 token。
6. **回放无上限** → 长生成把堆吃满。history 要有字节上限。
7. **`publish` 里同步调用订阅者** → 一个慢客户端拖慢整个流。要么剔除，要么异步投递。
8. **`remove` 早于 `publish`** → 双 flight 窗口，重复计费。
9. **对 `temperature>0` 的创作类请求强行合并** → 用户发现「每次刷新文案都一样」，产品投诉。
10. **多实例部署时误以为单飞跨实例生效** → 本地 map 只合并本实例。跨实例要么上 Redis 分布式锁 + 结果广播（代价高，通常不值得），要么靠入口一致性哈希把同 key 打到同实例。

第 10 条值得展开：**单飞是进程内的，别指望它跨节点。** 真正跨节点需要「分布式协调 + 结果扇出」，延迟和复杂度都不划算。更现实的做法是：入口按 key 做一致性哈希（Nginx `hash $arg_product_id consistent`），让同 key 落到同一实例，再叠加本地单飞。

---

## 九、面试追问

**Q1：单飞和缓存有什么区别？**
答：缓存解决「已经算过的复用」，单飞解决「正在算的复用」。前者是时间维度，后者是并发维度，两者互补。

**Q2：单飞的 key 里为什么要放租户 ID？**
答：因为单飞的本质是「结果共享」，共享的前提是「结果可互换」。跨租户的数据不可互换，放进去就是数据泄露。

**Q3：流式场景怎么共享？**
答：维护一个「已产生事件」的有界缓冲，新订阅者先回放缓冲再接实时流；终止事件要能被后加入者立刻收到。

**Q4：如何处理取消？**
答：引用计数。最后一个订阅者离开才取消上游，否则取消会让还在等的人拿不到结果。

**Q5：单飞会不会放大尾延迟？**
答：会。第一个请求的耗时变成所有人的耗时。所以要有「独立等待预算」：搭车者超时后自己降级，而不是陪着等。

**Q6：跨实例单飞怎么做？**
答：一般不做。用入口一致性哈希把同 key 打到同实例 + 本地单飞；跨实例需要分布式协调与结果广播，收益通常不抵复杂度。

---

## 小结

- 单飞治的是「缓存击穿窗口内的并发重复」，是缓存的**前置**而不是替代。
- 最小实现是 `putIfAbsent` + `CompletableFuture`，但 LLM 场景必须解决流式共享、失败不缓存、引用计数取消、独立超时预算四件事。
- key 必须包含租户、模型版本、prompt 版本、规范化的变量；`temperature>0` 慎合并。
- 单飞天然是限流器：先合并再扣令牌，能省下大量配额。
- 监控里最关键的是 `orphan`（为空气烧钱）和 `ratio`（合并效率）。

如果这套做下来，前面那个电商的例子通常能把 LLM 调用量压到原来的 1/5~1/10，而且首字延迟几乎不变——因为搭车者等的是同一个流，不是排队。
