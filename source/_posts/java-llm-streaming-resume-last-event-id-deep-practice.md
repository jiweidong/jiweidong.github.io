---
title: 【Java AI】可恢复的 LLM 流式输出深度实战：Last-Event-ID、事件日志与「断线不重算」
date: 2027-01-01 08:00:00
tags:
  - Java
  - AI
  - SSE
  - WebFlux
  - 流式输出
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】可恢复的 LLM 流式输出深度实战

## 前言

流式输出上线两个月，一定会遇到这种工单：

> 用户：写完一段就卡住不动了，刷新之后整个回答要重新生成一遍。

现场通常是三种：

1. 用户从 Wi-Fi 切到 4G，TCP 连接断了；
2. 网关 / 反代 60 秒没数据就掐连接，长回答直接腰斩；
3. 浏览器切到后台，EventSource 被挂起，回来时连接已被回收。

第一反应往往是"重连就好了"。可是"重连"对 LLM 流式来说有两个代价：

- **重新计费**：上游已经生成了 3000 token，你重连又生成一遍；
- **重新等待**：首 token 时延（TTFT）再来一次，体验比不流式还差。

能不能"从断掉的那个 token 接着看"？可以 —— 前提是你把**生成**和**连接**这两件事拆开。

> 分工说明：本站 `java-sse-server-sent-events-deep-dive.md` 讲 SSE 协议本身与 Spring 集成；`java-llm-request-cancellation-propagation-deep-practice.md` 讲"客户端断开时怎么把取消传到上游"；`java-llm-streaming-json-partial-parse-deep-practice.md` 讲流式 JSON 增量解析。本篇讲的是**第三种动作**：断开时不取消，而是**分离（detach）**，并在重连时按游标**续传**。

## 一、三种断线语义：cancel、detach、resume

| 语义 | 触发条件 | 服务端动作 | 计费 |
|---|---|---|---|
| `cancel` | 用户点了"停止"、关闭页面且确认不再需要 | 取消上游、释放资源 | 已生成部分照付（成本已发生） |
| `detach` | 网络抖动、连接被代理掐断 | **继续生成**，写入事件日志 | 继续计费，但只有一次 |
| `resume` | 客户端带 `Last-Event-ID` 回来 | 从日志补发 + 接上实时流 | **不重复计费** |

绝大多数系统只实现了 `cancel`（连接关闭就取消），这让"网络抖动"和"用户主动停止"走同一条路径，代价就是不支持 resume。所以第一步不是改代码，而是**在协议上区分这两者**：显式取消走 `POST /generations/{id}/cancel`，连接断开只做 detach。

## 二、最小可行架构：三段解耦

```
     ┌──────────────┐        ┌───────────────┐        ┌───────────┐
     │  generation  │  --->  │  event log    │  --->  │ connection│
     │  (上游调用)   │  写     │ (seq 单调)     │  读     │ (SSE 连接)│
     └──────────────┘        └───────────────┘        └───────────┘
```

- **generation**：一次生成任务，有独立的 `generationId`，有自己的生命周期（运行/完成/失败/取消）；
- **event log**：这次生成产生的有序事件序列，每个事件有单调 `seq`；
- **connection**：可以随时建立/断开，只做"按游标读日志 + 转发"。

关键约束：**connection 的生命周期必须短于 generation**，且不持有生成状态。生成器只往日志里写，不关心有没有人读。

这样一来：

- 断线只是"读者走了"，写者继续；
- 重连是"新读者带着游标回来"，从头补读。

## 三、事件 ID 设计：最容易出错的地方

`Last-Event-ID` 是 SSE 标准里客户端重连时自动带的头（值为最后一次收到的 `id:` 字段）。服务端需要**能从它精确恢复位置**。

| ID 方案 | 例子 | 优点 | 致命问题 |
|---|---|---|---|
| 纯序号 | `12` | 简单、可比较 | 多 generation 混用会串；无法定位是哪个回答 |
| UUID | `a3f2...` | 唯一 | **不可排序**，无法"从这条之后继续" |
| 时间戳 | `1735689600000` | 可读 | 同毫秒多事件冲突；时钟回拨 |
| `generationId:seq` | `gen_7f3a:12` | 可定位、可排序 | 需要解析；长度较长 |
| 单调整数 + 服务端映射 | `100012` | 短 | 需要额外索引，多实例下难保单调 |

结论：**推荐 `generationId:seq`**（或者把 generation 放在路径里、`id` 只放 seq）。本文后面按"路径里带 generationId、`id` 只放全局单调的 `seq`"来讲，实现最简单也最不容易错。

两条细节：

1. `id` 里**不能有 NUL**，且客户端只把它当不透明字符串回传 —— 所以你也可以用 base64 包一下，但没必要；
2. **心跳事件绝不能带 `id`**。如果心跳也带 id，客户端的 `Last-Event-ID` 会被心跳推进到"没有 token 的位置"，重连后你会发现中间少了一段。心跳用 SSE 注释行（`: keep-alive`）最安全 —— 注释不触发事件、不推进游标。

## 四、服务端实现（WebFlux）

### 4.1 事件模型与存储

```java
public record SeqEvent(long seq, String type, String data) { }

@Component
public class GenerationStore {

    // 每代一个可回放的热流；生成结束后按 TTL 回收
    private final Map<String, Generation> generations = new ConcurrentHashMap<>();

    public static final class Generation {
        final Sinks.Many<SeqEvent> sink = Sinks.many().replay().all(); // 回放所有事件
        final AtomicLong seq = new AtomicLong();
        volatile long finishedAt;
        volatile boolean done;

        long nextSeq() { return seq.incrementAndGet(); }
        long lastSeq() { return seq.get(); }
    }

    public Flux<SeqEvent> subscribe(String genId, long cursor) {
        Generation g = generations.get(genId);
        if (g == null) return Flux.error(new GenerationGoneException(genId));
        // replay().all() 意味着订阅者会先收到历史事件，再接上实时事件
        return g.sink.asFlux().filter(e -> e.seq() > cursor);
    }

    public void emit(String genId, String type, String data) {
        Generation g = generations.get(genId);
        if (g == null) return;
        g.sink.tryEmitNext(new SeqEvent(g.nextSeq(), type, data));
    }

    public void complete(String genId) {
        Generation g = generations.get(genId);
        if (g != null && !g.done) {
            g.done = true;
            g.sink.tryEmitComplete();
            g.finishedAt = System.currentTimeMillis();
        }
    }
}
```

这里用 `replay().all()` 有个重要好处：**订阅时不需要"先读快照、再订阅实时"的两步操作**，天然避免了"快照之后、订阅之前"丢事件的问题。代价是内存随事件数增长，所以要有两个上限：

- **事件合并**：把 token 级 delta 合并成"每 8~16 个 token 一个事件"。一次 4k token 的回答从 4000 个事件降到 300 个左右，存储和重放都轻一个量级；
- **TTL 回收**：生成完成后保留 N 分钟（比如 10 分钟），之后 `generations.remove()`。要保证还有订阅者时不会把 sink 直接丢掉。

### 4.2 控制器

```java
@RestController
public class StreamController {

    private final GenerationStore store;

    @PostMapping(value = "/v1/chat/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> start(@RequestBody ChatRequest req) {
        String genId = "gen_" + UUID.randomUUID().toString().substring(0, 8);
        // 启动生成：独立线程/独立 Flux，不随连接取消
        generationService.start(genId, req);

        return store.subscribe(genId, 0)
            .map(e -> ServerSentEvent.builder(e.data()).id(String.valueOf(e.seq())).event(e.type()).build())
            .concatWith(Flux.just(ServerSentEvent.builder("[DONE]").event("done").build()));
    }

    @GetMapping(value = "/v1/chat/stream/{genId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> resume(
            @PathVariable String genId,
            @RequestHeader(value = "Last-Event-ID", required = false) String lastEventId) {

        long cursor = lastEventId == null ? 0 : Long.parseLong(lastEventId);

        return store.subscribe(genId, cursor)
            .map(e -> ServerSentEvent.builder(e.data()).id(String.valueOf(e.seq())).event(e.type()).build())
            .mergeWith(heartbeat())                  // 心跳：注释行，不带 id
            .concatWith(Flux.just(ServerSentEvent.builder("[DONE]").event("done").build()));
    }

    private Flux<ServerSentEvent<String>> heartbeat() {
        return Flux.interval(Duration.ofSeconds(15))
            .map(i -> ServerSentEvent.<String>builder().comment("keep-alive").build());
    }
}
```

几个关键点：

- **`produce = text/event-stream`**，且不能被 gzip 缓冲：Nginx 侧要 `proxy_buffering off;`、`gzip off;`（针对该 location），应用侧返回 `X-Accel-Buffering: no`；
- `POST` 启动生成时用 `genId` 先回一个 `event: meta`（含 genId），客户端记住它，后续重连走 GET 路径；
- **`mergeWith(heartbeat())` 一定要放在过滤之后**：心跳不带 `id`，不会污染游标；
- 生成结束要发一个 `done` 事件，客户端收到后停止重连逻辑（否则浏览器会自动重连，白白建一条连接）。

### 4.3 生成侧的"分离"怎么写

```java
@Service
public class GenerationService {

    private final GenerationStore store;
    private final ChatModel chatModel;
    private final ExecutorService generatorPool = Executors.newVirtualThreadPerTaskExecutor();

    public void start(String genId, ChatRequest req) {
        store.create(genId);
        generatorPool.submit(() -> {
            try {
                // 注意：这里的 Flux 不绑定任何 HTTP 请求的生命周期
                chatModel.stream(req.prompt())
                    .buffer(12)                       // 合并事件，降低事件数
                    .doOnNext(chunk -> store.emit(genId, "delta", toJson(chunk)))
                    .doOnComplete(() -> store.complete(genId))
                    .doOnError(e -> {
                        store.emit(genId, "error", "{\"message\":\"upstream failed\"}");
                        store.complete(genId);
                    })
                    .blockLast();                     // 在虚拟线程上阻塞，属于这个后台任务
            } catch (Exception e) {
                store.complete(genId);
            }
        });
    }
}
```

这里用虚拟线程跑阻塞式 SDK 很合适：一次生成一条虚拟线程，成本几十字节，几十万并发也撑得住（`java-virtual-threads-llm-io-deep-practice.md` 里算过这个账）。**关键是不要用请求线程去跑生成** —— 请求线程一断，生成就没了。

## 五、存储选型：内存 / Redis Stream / Kafka

| 方案 | 单机重连 | 多实例重连 | 持久性 | 复杂度 | 适用 |
|---|---|---|---|---|---|
| 进程内 `replay().all()` | ✅ | ❌ | 无 | 极低 | 单实例、或网关做粘性路由 |
| Redis Stream（`XADD`/`XREAD`） | ✅ | ✅ | 依赖 AOF/RDB | 中 | 主流推荐，天然支持"从 ID 之后读" |
| Redis List + 序号 | ✅ | ✅ | 中 | 中 | 简单场景，裁剪要自己做 |
| Kafka | ✅ | ✅ | 强 | 高 | 已有 Kafka 基建、需要审计回放 |
| MySQL 事件表 | ✅ | ✅ | 强 | 中高 | 需要长期审计、合规 |

如果只能选一个：**Redis Stream**。它的 `XREAD STREAM s LASTID <seq>` 语义和 `Last-Event-ID` 天然对齐，`MAXLEN ~ N` 还能自动裁剪。多实例部署时不需要粘性路由，任何实例都能补发。

```bash
# 写入
XADD gen:7f3a MAXLEN ~ 2000 * seq 12 type delta data "..."

# 重连补发（从客户端给的 seq 之后开始）
XRANGE gen:7f3a (12 +   # min 用 ( 表示不包含
```

## 六、八个边界情形（生产上真正会出问题的地方）

**① 游标指向已被裁剪的位置。** `MAXLEN` 裁剪后，客户端可能拿着很老的 seq 回来。此时不要默默从最早开始发（客户端会以为完整，实际缺了一段）。应当返回一个明确的错误事件：`event: gap`，客户端提示"内容不完整，请重新生成"。

**② 生成已结束，客户端才回来。** 正常情况：日志还在，直接补发剩余事件 + `done`。如果 TTL 已过：返回 404 → 前端引导重新生成。

**③ 多标签页 / 多端订阅同一 generation。** `replay().all()` 天然支持多订阅者广播。但要注意：每个订阅者都从自己的游标读，互不影响。

**④ replay 与 live 重叠导致重复。** 只要用 `filter(seq > cursor)`，重复是天然幂等的；客户端最好也按 seq 做一次去重（防御代理重发）。

**⑤ 心跳把游标推进。** 前面说过：心跳用注释行，别用带 id 的 event。

**⑥ EventSource 只能 GET。** 浏览器原生 `EventSource` 不支持 POST、不支持自定义头。所以：

- 要么"POST 启动 → 返回 genId → GET 订阅"（本文方案）；
- 要么客户端用 `fetch` + `ReadableStream` 自己解析 SSE（这样能自定义 `Last-Event-ID` 头、也能处理 POST）。

**⑦ 反向代理的超时与缓冲。** 需要：`proxy_read_timeout` 大于生成最长耗时、`proxy_buffering off`、`gzip off`、`proxy_http_version 1.1`。Nginx 的缓冲会把 SSE 攒成一大块一次性吐出来，看起来"流式失效"。`nginx-proxy-buffering-streaming-response-deep-practice.md` 有完整配置。

**⑧ 生成失败要能被"续上"。** 上游超时后，如果你直接结束 generation，重连只能拿到 `error`。更好的做法是发 `event: error` 但保留 generation（带 `retryable: true`），由客户端显式发起"重试"（重试会创建新的 generation 并带上原 genId 作为父）。不要在没有用户确认的情况下自动重跑 —— 费用和语义都不可控。

## 七、Java 客户端：自己解析 SSE 时要抓什么

浏览器之外的客户端（Java 服务之间的调用、CLI、桌面端）通常用 OkHttp：

```java
OkHttpClient client = new OkHttpClient.Builder()
    .readTimeout(Duration.ofMinutes(10))   // 长连接，别设 30s
    .build();

Request request = new Request.Builder()
    .url(base + "/v1/chat/stream/" + genId)
    .header("Last-Event-ID", String.valueOf(lastSeq))
    .header("Accept", "text/event-stream")
    .build();

client.newCall(request).enqueue(new Callback() {
    @Override public void onResponse(Call call, Response response) throws IOException {
        try (BufferedSource source = response.body().source()) {
            String line;
            while ((line = source.readUtf8Line()) != null) {
                if (line.startsWith("id:")) lastSeq = Long.parseLong(line.substring(3).trim());
                else if (line.startsWith("data:")) onDelta(line.substring(5).trim());
                else if (line.startsWith("event:") && line.endsWith("done")) finished = true;
                // 空行 = 一个事件结束；注释行（以 ':' 开头）= 心跳，忽略
            }
        }
    }
    @Override public void onFailure(Call call, IOException e) {
        // 指数退避重连，重连时带上 lastSeq
    }
});
```

要点：

- **`readTimeout` 必须调大**：SSE 是长连接，默认 30s 会把长回答掐掉（这也是"网关 60 秒"现象的客户端版本）；
- 断线后**指数退避 + 抖动**，不要立刻重连（服务端正在生成的连接被疯狂重连会放大负载）；
- 收到 `done` 就停，不要靠"连接关闭"来判断结束（连接关闭可能是断线）；
- 重连次数要有上限，超过上限就明确告诉用户"中断，请重试"，别无限重连。

## 八、指标：resume 这件事也得能被看见

```java
// 建议在 GenerationStore 里顺手打点
meterRegistry.counter("llm_stream_resume_total").increment();
meterRegistry.counter("llm_stream_replay_events_total").increment(replayed);
meterRegistry.gauge("llm_stream_orphan_generations", store.activeCount());
```

四个值得看的指标：

| 指标 | 含义 | 异常时说明什么 |
|---|---|---|
| `resume_rate` | resume 请求 / 总请求 | 突然升高 → 网关超时或网络质量差 |
| `replay_events_avg` | 每次 resume 补发的事件数 | 很高 → 客户端频繁断，或心跳/超时配置有问题 |
| `gap_total` | 游标过期导致的缺口次数 | TTl/MAXLEN 太短，需要调大窗口 |
| `orphan_generation` | 无人读取但仍在生成的 generation | 用户走光了还在烧钱，考虑"无人读 N 秒后 cancel" |

最后一条很有意思：**detach 是有成本的**。如果用户已经关掉页面而我们还在生成，就是纯浪费。实践里可以设一条"**无人订阅 + 超过 X 秒（比如 30s）→ 自动 cancel**"的规则，把"网络抖动要续传"（重连通常在几秒内）和"用户真的走了"（几十秒都不回来）分开。这比一刀切"断开即取消"聪明得多。

## 九、面试追问

**Q1：为什么不让客户端从"重新生成"开始，非要搞 resume？**
成本与体验双输：一次 4k token 的回答重复生成要多花一份钱，用户还要再等一个 TTFT。而且"重新生成"的结果和之前不一致，用户会觉得"内容变了"。

**Q2：`Last-Event-ID` 是谁发的？**
SSE 规范里，客户端重连时自动带上最后一次收到的 `id` 字段值作为请求头。浏览器 `EventSource` 自动发；自己实现的客户端（fetch / OkHttp）要手动发。

**Q3：为什么事件 ID 要单调？**
因为服务端的补发逻辑是"`seq > cursor`"，必须可比较、可全序。UUID 和哈希都不行。

**Q4：多实例部署，重连打到另一个实例怎么办？**
两种解法：网关做粘性路由（基于 genId 哈希），或者事件日志放共享存储（Redis Stream）。推荐后者，因为粘性路由在缩容/发布时会失效。

**Q5：resume 会不会重复计费？**
不会 —— 计费挂在 generation 上，一次生成一次账单；resume 只是重放事件。要小心的是"客户端重连失败后自动触发重新生成"，那才会重复计费，所以重试必须显式。

## 小结

把流式输出做成"可恢复"，本质是把一个"长连接 + 边生成边推送"的耦合结构，拆成**生成、日志、连接**三个独立生命周期：

- 生成器只写不读，不关心观众；
- 日志提供单调游标，重放的唯一数据来源；
- 连接可断可续，靠 `Last-Event-ID` 恢复位置。

想清楚四件事，这套设计就稳了：**游标怎么定（单调 seq）、心跳怎么发（注释行不带 id）、日志怎么存（Redis Stream / 有界内存）、孤儿怎么收（无人订阅自动取消）**。

流式体验的上半场是"首 token 快不快"，下半场是"断了能不能接上"。前者靠推理优化，后者靠这套工程。
