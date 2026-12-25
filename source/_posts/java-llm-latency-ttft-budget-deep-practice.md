---
title: 【Java AI】LLM 应用延迟预算与 TTFT 治理深度实战：把「用户等多久」拆成六个可测的段落
date: 2026-12-25 08:00:00
tags:
  - Java
  - AI
  - 性能优化
  - TTFT
  - Spring AI
  - Reactor
  - 可观测
categories:
  - AI 工程
  - 性能调优
author: 东哥
---

# 【Java AI】LLM 应用延迟预算与 TTFT 治理深度实战

## 一、先说结论：LLM 应用的延迟不是一个数

传统 HTTP 接口的延迟是 **P50/P95/P99 一个数**。LLM 应用不是，因为它是**流式**的：

```
用户感知总时长 = TTFT（首个有效 token） + (n - 1) × TPOT
```

- **TTFT**（Time To First Token）：从客户端发出请求，到收到**第一个有内容 token** 的时间；
- **TPOT**（Time Per Output Token）：两个 token 之间的间隔，决定了"上屏速度"。

一个 3 秒的问答，可能 TTFT = 1.2s、TPOT = 18ms × 100 个 token。用户的主观体验其实是「等 1.2 秒开口，然后噼里啪啦说完」。如果 TTFT = 2.8s、TPOT = 2ms，总时长同样是 3 秒，但用户会说「系统很卡」。

**所以第一个工程结论：任何 LLM 服务的 SLO，必须至少拆成三个指标——TTFT p95、TPOT p95、端到端 p95。** 给一个合成指标就会被平均值骗。

这篇讲四件事：

1. TTFT 由什么构成，每一段大概多少毫秒；
2. Java 侧怎么测、怎么设超时、怎么取消；
3. 六个可以立刻做的优化，以及各自的收益边界；
4. 怎么用延迟预算反过来推每个阶段的超时。

## 二、TTFT 的六段拆解

一次带 RAG 的流式问答，从上到下：

```
用户请求
  │
  ├─ ① 入口网关 / 鉴权 / 限流              ── 5~20ms
  ├─ ② 排队（线程池、信号量、模型并发位）    ── 0~500ms（高负载时是主因）
  ├─ ③ 检索（向量 + BM25 + rerank）         ── 50~600ms
  ├─ ④ Prompt 组装 / Token 估算            ── 5~30ms
  ├─ ⑤ Prefill（模型读完提示词）           ── 200ms~数秒
  ├─ ⑥ 首字节回传（网络 / 代理 / 序列化）    ── 5~100ms
  └─ 第一个内容 token
```

### 2.1 ② 排队：最容易被忽略、也最容易治理

模型侧的并发位是有限的。假设你的推理服务或上游 API 限 64 并发，而业务侧有 200 个线程同时在调，那么第 65 个请求就在排队。

**排队的特征**：TTFT 上升、TPOT 不变、检索耗时不变。如果你看到 TTFT 劣化但检索和模型都没有变化，**先看队列深度**。

Java 侧最常见的错误是「无界线程池」：`Executors.newCachedThreadPool()` 或者虚拟线程 + 无信号量。虚拟线程解决了阻塞 I/O 的线程成本，但**不会增加模型的并发能力**，无限制地起只会把上游打爆、把队列从本地挪到上游，然后在 429/超时里打转。

### 2.2 ③ 检索：最容易并行化、也最容易串行化错

一个典型 RAG 请求在 Java 里被写成：

```java
// 反例：串行执行
List<Chunk> vec = vectorStore.search(query);        // 180ms
List<Chunk> bm25 = ks.search(query);                // 120ms
List<Chunk> reranked = reranker.rerank(query, merge(vec, bm25)); // 250ms
```

TTFT 里直接吃掉 550ms。而向量检索和 BM25 之间**没有任何依赖**，rerank 依赖前两者：

```java
// 正例：两路召回并行，rerank 等两者
CompletableFuture<List<Chunk>> f1 = CompletableFuture.supplyAsync(() -> vectorStore.search(query), io);
CompletableFuture<List<Chunk>> f2 = CompletableFuture.supplyAsync(() -> ks.search(query), io);
List<Chunk> merged = merge(f1.join(), f2.join());
List<Chunk> reranked = reranker.rerank(query, merged);
```

这一步通常能省 150~300ms，**是性价比最高的优化**。

再进一步，如果检索不是必须读最新数据，可以用「预取 + 缓存」：把用户输入的前缀做一次轻量检索（类似搜索的 type-ahead），等用户按下回车时命中缓存。这属于产品级优化，收益更大但要处理缓存失效。

### 2.3 ⑤ Prefill：TTFT 的主体，且与提示词长度成正比

Transformer 的前向计算里，Prefill 阶段要处理**所有输入 token**。粗略地说：

```
prefill 计算量 ≈ 2 × 参数量 × 输入 token 数
```

对注意力部分，还有随序列长度平方增长的项。落到体验上：

- 200 token 的提示词，TTFT 可能是 200ms；
- 8K token 的提示词，TTFT 可能是 1.5~3s；
- 32K token 的提示词，TTFT 可能直接 6~10s。

**这就是"上下文窗口大 ≠ 可以随便用"的原因。** 每次请求都塞 20K token 的 RAG 上下文，TTFT 一定难看。

三个有效手段：

1. **控制上下文长度**：top-k 从 8 降到 4、把 rerank 阈值提上来、把「历史对话」做摘要压缩；
2. **前缀缓存（prompt caching）**：把系统提示词、工具定义、稳定知识放在**最前面且保持字节级一致**，让厂商的 prefix cache 命中，跳过这部分 prefill。命中后 TTFT 能降到原来的 1/3 甚至更低；
3. **模型路由**：简单问题走小模型，TTFT 和 TPOT 都更优（这一步和"质量"强耦合，需要评测兜底）。

前缀缓存有一个非常实际的**排序原则**：

```
[ system prompt ]  ← 稳定
[ 工具定义 JSON ]  ← 稳定（工具集不要每次重新排序！）
[ 领域知识 / 固定文档 ] ← 较稳定
[ 对话历史 ]        ← 会增长，但前缀仍可复用
[ 本次用户问题 ]     ← 唯一变化的部分
[ 当前时间 / 用户 ID ] ← 绝不能放前面
```

如果 system prompt 里塞了 `当前时间：2026-12-25 10:23:41`，**每个请求的前缀都不同，缓存命中率直接归零**。把动态信息挪到 prompt 末尾或作为 user 消息的一部分，是很小但很赚的改动。

### 2.4 ⑥ 首字节：HTTP 层与代理层的坑

这一段经常被忽略，但线上经常出问题：

- **SSE 被反向代理缓冲**：Nginx 默认 `proxy_buffering on`，会攒够一个 buffer 再往下发。必须 `proxy_buffering off;` 或者响应头 `X-Accel-Buffering: no`。注意：**Nginx 会自动关闭 `text/event-stream` 的缓冲**，但如果你的响应头写成 `text/plain` 或者经过了两层代理（外层没关），还是会中招；
- **gzip 压缩**：gzip 会攒数据，`gzip on` 对 SSE 是负优化。可以在 location 上 `gzip off`，或者让 nginx 对 `text/event-stream` 不压缩；
- **连接复用**：每次重新建 TLS 就是 50~100ms。Java 侧必须用带连接池的客户端（JDK HttpClient / OkHttp / Reactor Netty），并把 keep-alive 配好；
- **DNS 解析**：如果客户端没有缓存，`ndots` 配置会让一次解析变成 4 次查询（见 DNS 那篇）。

## 三、Java 侧怎么测：三个时间戳

### 3.1 埋点代码

```java
@RequiredArgsConstructor
public class LatencyRecorder {
    private final MeterRegistry registry;

    public void record(long startNanos, long firstTokenNanos, int tokens, String outcome) {
        long ttftMs = firstTokenNanos == 0 ? -1 : (firstTokenNanos - startNanos) / 1_000_000;
        long totalMs = (System.nanoTime() - startNanos) / 1_000_000;

        if (ttftMs >= 0) {
            Timer.builder("llm.ttft")
                 .tag("outcome", outcome)
                 .publishPercentileHistogram()
                 .register(registry)
                 .record(ttftMs, TimeUnit.MILLISECONDS);
        }
        Timer.builder("llm.e2e")
             .tag("outcome", outcome)
             .publishPercentileHistogram()
             .register(registry)
             .record(totalMs, TimeUnit.MILLISECONDS);

        if (tokens > 1) {
            double tpot = (double) (totalMs - ttftMs) / (tokens - 1);
            DistributionSummary.builder("llm.tpot")
                 .tag("outcome", outcome)
                 .publishPercentileHistogram()
                 .register(registry)
                 .record((long) tpot * 1000); // 微秒级
        }
    }
}
```

配合 Spring AI 的流式接口：

```java
public Flux<String> stream(String question) {
    long start = System.nanoTime();
    AtomicLong firstToken = new AtomicLong(0);
    AtomicInteger count = new AtomicInteger();

    return chatClient.prompt()
            .user(question)
            .stream()
            .content()
            .doOnNext(delta -> {
                if (!delta.isEmpty() && firstToken.compareAndSet(0, System.nanoTime())) {
                    count.incrementAndGet();
                } else if (!delta.isEmpty()) {
                    count.incrementAndGet();
                }
            })
            .doFinally(sig -> recorder.record(start, firstToken.get(), count.get(), sig.name()))
            .timeout(Duration.ofSeconds(3)); // 见 3.3：这只约束"间隔"
}
```

### 3.2 口径的三个陷阱

**陷阱 1：第一个 SSE event 只有 role，没有内容。** OpenAI 兼容协议里，首个 chunk 常常是 `{"delta":{"role":"assistant"}}`。如果你把「收到第一个 chunk」当作 TTFT，会**少算几十到几百毫秒**，线上指标好看、用户体感不一致。

**陷阱 2：服务端日志 vs 客户端测量。** 服务端记录的 TTFT 不包含网络与代理；客户端测的不包含你的网关。两个都要看，差值是网络/代理的锅。

**陷阱 3：把「重试」算进一次请求。** 一次升级重试的请求，TTFT 是两次之和；如果不打标，看板会出现莫名其妙的尖刺。**必须把 `attempt` 打成一个 tag**，或者重试前重置 start（但要单独记重试次数）。

### 3.3 超时语义：Flux.timeout 不是总超时

这是一个 Reactor 常见误解：

```java
flux.timeout(Duration.ofSeconds(3))
```

它约束的是**从订阅到第一个元素、以及元素与元素之间**的间隔。也就是说：

- 如果模型每隔 2.9 秒吐一个 token，这个 Flux **永远不会超时**，但总耗时可以是几分钟；
- 如果上游在 3 秒内没有返回任何东西（包括心跳），它会以 `TimeoutException` 结束。

所以超时必须**分层设置**：

| 超时 | 作用点 | 建议值（示例） |
|---|---|---|
| 排队等待 | 本地信号量 / 线程池 | 500ms，超时直接快速失败 |
| 连接超时 | HTTP 客户端 | 1s |
| 首 token | `Flux.timeout(...)` | 3~5s（按模型与提示长度） |
| 元素间间隔 | `Flux.timeout(...)`（同上） | 10~15s |
| 总时长 | 外层调度器 / `takeUntil` + 计时 | 30~60s |
| 网关读超时 | Nginx `proxy_read_timeout` | 大于元素间隔，小于总时长 |

总时长在 Reactor 里没有直接的 operator，常用的写法是用 `Mono.delay`/`Schedulers` 起一个「看门狗」：

```java
Flux<String> bounded = flux.timeout(Duration.ofSeconds(4))
    .takeUntilOther(Mono.delay(Duration.ofSeconds(30)));
```

`takeUntilOther` 的语义是「另一个流一旦发出元素就终止」——用 `Mono.delay(...)` 在 30s 后发出一个元素来截断。注意它触发的是**正常完成**（complete），不是 error，到客户端就是「回答被截断了」。如果你希望区分「被截断」和「正常结束」，就改成 `Flux.error(new DeadlineExceededException())` 的写法：

```java
Flux<String> bounded = flux.timeout(Duration.ofSeconds(4))
    .mergeWith(Mono.<String>error(new DeadlineExceededException("total"))
                   .delaySubscription(Duration.ofSeconds(30)));
```

### 3.4 取消：客户端一走，上游要能停

流式场景下，「用户关掉页面」并不意味着上游会停。如果上游是按 token 计费的，**这一段就是纯浪费**，而且会占用并发位，进一步抬高别人的 TTFT。

在 Spring MVC 的 `SseEmitter` 里：

```java
SseEmitter emitter = new SseEmitter(0L);
AtomicBoolean cancelled = new AtomicBoolean(false);
emitter.onCompletion(() -> cancelled.set(true));
emitter.onTimeout(() -> cancelled.set(true));
emitter.onError(e -> cancelled.set(true));

virtualThreads.submit(() -> {
    try (var it = client.stream(...)) {           // 阻塞式 SDK 的流
        while (it.hasNext() && !cancelled.get()) {
            emitter.send(SseEmitter.event().data(it.next()));
        }
    } finally {
        emitter.complete();
    }
});
```

关键点：**阻塞式 SDK 的迭代循环必须自己检查取消标志**。光调用 `emitter.complete()` 不会让阻塞在 `read()` 上的虚拟线程醒来。可以用 `it.close()` 从另一个线程打断（多数 SDK 的 close 会抛异常退出），或者用带超时的读。

WebFlux 场景更自然：订阅被取消时 `doFinally` 会收到 `CANCEL` 信号，但**上游 HTTP 请求是否真的被取消，取决于客户端实现**——Reactor Netty 会发 RST_STREAM，JDK HttpClient/OkHttp 也能取消，但要确认你在 `doFinally` 里调用了 `dispose`，而不是只取消了自己的那个 Flux。

## 四、延迟预算：从 SLO 反推每个阶段

给定产品目标：「RAG 问答首字 1.5s、总时长 4s（p95）」。反推：

| 阶段 | 预算 | 超过怎么办 |
|---|---|---|
| 网关 + 鉴权 | 20ms | 加缓存；鉴权结果本地缓存 |
| 准入排队 | 100ms | 超时快速失败 + 提示「当前繁忙」 |
| 检索（并行两路） | 400ms | 降 top-k / 跳过 rerank / 走缓存 |
| Prompt 组装 | 10ms | 模板预编译 |
| Prefill | 900ms | 降上下文、开前缀缓存、路由小模型 |
| 首字节回传 | 70ms | 关代理缓冲、关 gzip、复用连接 |
| **TTFT 合计** | **1500ms** | |
| Decode | 2500ms | 限 `max_tokens`、早停、流式输出 |

注意每行都要有「超过怎么办」，否则预算只是纸面数字。这就是「降级链」的落地方式：

```
检索超时 400ms → 退化到只用向量（跳过 BM25）
检索超时 800ms → 退化到只用缓存
rerank 超时 250ms → 跳过 rerank，直接用 RRF 结果
首 token 超时 3s → 切备用模型（同时必须给出提示）
```

## 五、六个立刻能做的优化（按性价比排序）

| # | 优化 | 预期收益 | 代价 |
|---|---|---|---|
| 1 | 两路召回并行 + rerank 超时降级 | TTFT −150~300ms | 低 |
| 2 | 关掉代理缓冲 / gzip、启用连接复用 | TTFT −50~200ms | 极低 |
| 3 | 稳定前缀 + 前缀缓存命中 | TTFT −30%~70% | 需要重构 prompt 顺序 |
| 4 | 上下文裁剪（top-k、摘要、去重） | TTFT −100~500ms | 需要评测确认召回不降 |
| 5 | 准入控制 + 快速失败 | 高负载时避免"一起慢" | 产品上需要「繁忙」有提示 |
| 6 | 模型路由（小模型处理简单问题） | TTFT 与成本双降 | 需要分类器 + 质量门禁 |

第 4 条特别值得强调：**"上下文越长效果越好"是错觉**。Lost-in-the-middle 和上下文腐坏（context rot）都说明过长的上下文反而降低质量。所以裁剪不只是性能优化，通常也是质量优化——前提是你有评测集来验证。

## 六、一个容易忽略的联动：TPOT 与并发

Prefill 和 Decode 是两种迥异的负载：

- **Prefill 是计算密集型**，吞吐由 GPU 的 FLOPs 决定；
- **Decode 是访存密集型**，吞吐由显存带宽和 KV Cache 容量决定。

推理引擎的批处理会同时影响两者。**Chunked Prefill** 把长提示词切成块，和 decode 混排，可以显著平滑 TPOT、减少抖动，代价是长提示词的 TTFT 会略微上升。这也解释了一个常见现象：

> 上量之后 TPOT 变好、TTFT 变差。

因为在连续批处理下，新来的请求要等当前 batch 的 step，而且长 prompt 被切成 chunk 后，首 token 必须等所有 chunk 处理完。

做容量规划时，你要问的是「**在目标 TTFT 和 TPOT 下，单卡能承载多少 QPS**」，而不是「单卡 TPS 多少」。这两个数差了 4~6 倍都很正常（这也是压测文章里那个"JMeter 压出来的 QPS 一点用都没有"的原因）。

## 七、面试追问

**Q1：TTFT 和 TPOT，哪个更值得优化？**
看场景。对话类产品 TTFT 决定"开口速度"，是第一体验门槛；长文生成类产品 TPOT 决定"读起来顺不顺"。如果只能选一个，先优化 TTFT——**因为用户对"沉默"的忍耐远低于对"慢速输出"的忍耐**。但要注意，为了 TTFT 而把上下文砍得太狠，会带来召回率和质量的下降，必须有评测兜底。

**Q2：为什么加了机器，TTFT 反而变差？**
两类原因：一是负载上升后触发排队（队列深度增加），prefill 排队是最直接的 TTFT 杀手；二是 continuous batching 让请求互相干扰——你的 prefill 要和别人的 decode 抢 step。解决：准入控制、max_num_batched_tokens 调优、把高优先级业务做池隔离、甚至 prefill/decode 分离部署。

**Q3：`Flux.timeout` 超时了，上游请求会不会被取消？**
不一定。`timeout` 会让下游收到 `TimeoutException` 并取消订阅；上游是否真正停止，取决于它的取消实现。Reactor Netty 会发 RST_STREAM 并关闭连接，但很多自定义 Publisher（比如包了一层阻塞流）并不会响应 cancel，导致"客户端已经放弃、服务端还在跑"。这是成本泄漏的高发点，必须显式治理。

**Q4：如何衡量「prompt 缓存」是否生效？**
看两处：厂商侧返回的 `cached_tokens`（如果有），以及你自己打的 TTFT 分布是否出现"双峰"——命中缓存的请求 TTFT 明显更低，通常会形成两个簇。监控上建议把 `cache_hit`（基于返回字段推断）作为一个 tag 分桶看 TTFT。

**Q5：能不能用队列 metrics 直接判断瓶颈？**
可以但要小心：队列深度是**瞬时**的，而 TTFT 是一段时间的**分布**。最可靠的判断方式是「按阶段打点」——把排队时间、检索时间、首 token 时间分别记录（用 Micrometer Timer 分 tag），哪个 p95 在劣化一目了然。没有分阶段打点，你的排障就只能猜。

## 小结

- LLM 的延迟是 `TTFT + (n-1) × TPOT`，三个指标必须分开看；合成一个数会被平均值骗；
- TTFT 的六段里，**排队和检索是最容易被 Java 侧治理的**，prompt 长度和前缀缓存是最大的杠杆；
- Reactor 的 `timeout` 是"间隔语义"，总时长必须自己加看门狗；超时要分层，且每层都要有降级；
- 取消链路要打通：客户端断开 → Web 层 → 上游 → 推理侧，否则成本和白占的并发位会反过来抬高别人的 TTFT；
- 延迟预算要落到「每段的毫秒数 + 超时后做什么」两列，才有意义。
