---
title: 【Java AI】LLM 流式请求的取消传播与资源回收：客户端断开之后，上游还在生成
date: 2026-12-16 08:00:00
tags:
  - Java
  - AI
  - WebFlux
  - SSE
  - 工程化
  - 虚拟线程
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】LLM 流式请求的取消传播与资源回收

## 前言

一个很常见的场景：用户在聊天界面点了「停止生成」，前端立刻停了，后端日志里那条请求却还在跑：上游模型继续吐 token，直到自然结束；网关的连接池里挂着一个「僵尸流」；月底账单上，这批「用户早就不看了」的请求贡献了不少 token。

**取消（cancellation）不是 UI 的事，是一条贯穿五层链路的信号。** 任何一层把它吃掉，上游就会继续工作。这篇把这条链拆开：Java 的三种编程模型分别怎么表达取消、哪些写法是「取消黑洞」、怎么把取消传到模型供应商、以及取消带来的账单与观测问题。

## 一、取消信号要经过的六跳

```
浏览器 ──► Nginx/网关 ──► Spring 应用 ──► LLM SDK ──► HTTP 连接 ──► 模型服务
   │           │              │             │            │
   │     RST/FIN        Reactor cancel   关闭流      关闭连接
   │                     / Future.cancel
```

每一层的「取消」在技术上是不同的东西：

| 层 | 取消信号 | Java 侧观察到什么 |
| --- | --- | --- |
| 浏览器 → 网关 | 关闭 TCP 连接 / `AbortController.abort()` | 网关读连接得到 EOF/RST |
| 网关 → 应用 | 关闭 upstream 连接（或发 `RST_STREAM`） | Servlet 写失败 / Netty `channelInactive` |
| 应用内部 | Reactor 的 `cancel()` 信号 / 线程 interrupt | `doFinally(CANCEL)` / `InterruptedException` |
| 应用 → SDK | 取消 Future / 调用 SDK 的 cancel / 关闭订阅 | SDK 停掉读流、关连接 |
| SDK → 模型服务 | 关闭 HTTP 连接（HTTP/1.1 close 或 HTTP/2 RST_STREAM） | 服务端读到连接关闭 |
| 模型服务内部 | 停止 decode、释放 KV Cache | 供应商侧调度器回收 slot |

关键认知：**每一跳都需要显式实现，没有「自动透传」。** 特别是中间那一跳——应用收到「客户端断开」这件事，在 Servlet 容器里根本不是事件驱动的，只能通过下一次写失败来发现。

## 二、三种 Java 编程模型下的取消

### 1. WebFlux / Reactor：最自然，但容易被自己堵死

在 WebFlux 里，客户端断开会让下游订阅者 `cancel()`，信号沿 `Flux` 链反向传播：

```java
@PostMapping(value = "/chat", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> chat(@RequestBody ChatRequest req) {
    return chatClient.prompt().user(req.question()).stream().content()
            .map(chunk -> ServerSentEvent.builder(chunk).build())
            .doFinally(signal -> {
                if (signal == SignalType.CANCEL) {
                    metrics.counter("llm.cancel", "reason", "client_disconnect").increment();
                }
            });
}
```

`doFinally` 在 `onComplete`、`onError`、`cancel` 三种情况下都会触发，用 `SignalType` 区分。**注意 `doOnCancel` 只有取消才触发，但不会在完成/异常时触发**，做统一清理用 `doFinally`。

如果这条链中间用了 `Flux.create` + 阻塞调用，取消就断了：

```java
// 反例：取消信号到 sink 就没了，blocking 线程还在读上游
Flux.create(sink -> {
    try (var resp = blockingSdk.stream(req)) {   // 阻塞读
        resp.forEach(chunk -> sink.next(chunk));
    }
    sink.complete();
});
```

`sink.onCancel(...)` 最多只能标记一个标志位，阻塞在 `forEach` 里的线程不会因为 `sink` 被取消而中断。**除非你在 `onCancel` 里主动关闭底层连接 / cancel Future。** 更推荐直接用 WebClient 的流式响应，或者用下面「OkHttp 桥接」的写法。

### 2. Spring MVC 的 `SseEmitter`：靠写失败发现断开

Servlet 3.1 的异步模型没有「客户端断开」回调，`AsyncListener.onError` 在多数容器里只在应用出错时触发，客户端优雅关闭连接往往不会立刻通知。**唯一的可靠信号是：你往 `SseEmitter` 写数据时抛 `IOException`。**

```java
@GetMapping(value = "/chat", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter chat(@RequestParam String q) {
    SseEmitter emitter = new SseEmitter(0L);          // 0 = 不超时，按业务自己控
    var closed = new AtomicBoolean(false);
    var subscription = new AtomicReference<Disposable>();

    Runnable cleanup = () -> {
        if (closed.compareAndSet(false, true)) {
            var d = subscription.get();
            if (d != null) d.dispose();               // 取消上游
        }
    };
    emitter.onCompletion(cleanup);
    emitter.onTimeout(cleanup);
    emitter.onError(e -> cleanup.run());

    subscription.set(chatService.stream(q)
            .subscribe(chunk -> {
                try {
                    emitter.send(SseEmitter.event().data(chunk));
                } catch (IOException e) {
                    // 客户端已断开：Tomcat 里通常是 ClientAbortException
                    metrics.counter("llm.cancel", "reason", "client_disconnect").increment();
                    cleanup.run();
                    emitter.completeWithError(e);
                }
            }, emitter::completeWithError, emitter::complete));

    return emitter;
}
```

两个细节：

- **必须有心跳**。如果模型 10 秒才吐第一个 token，这 10 秒内你发现不了客户端已经走了；心跳（每 15 秒发一个 comment 或 `event: ping`）提供的不仅是防代理超时，也是探测断开的唯一手段。
- **`onCompletion` 也会在正常完成时触发**，所以清理逻辑要幂等；用 `AtomicBoolean` 保证只取消一次。

### 3. 阻塞式 + 虚拟线程：interrupt 不是万能的

虚拟线程让阻塞式 SDK 也能轻松并发，但**取消依赖中断（interrupt）**：

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<Answer> future = executor.submit(() -> blockingSdk.call(req));
    // ... 客户端断开时
    future.cancel(true);   // 发送 interrupt，但能否打断 socket read 取决于实现
}
```

现实是：

- `Thread.sleep`、`Object.wait`、`Lock.lockInterruptibly` 会响应中断；
- 经典 `Socket` 上的阻塞 read，在虚拟线程上由 NIO 实现支撑，中断通常会让操作失败并关闭连接；但这一点依赖 JDK 版本，不能当作契约；
- **第三方 HTTP 客户端未必响应 interrupt**。OkHttp 的 `execute()` 在读到一半时被中断，连接可能仍然挂着，正确做法是 `call.cancel()`；
- JDBC 读大结果集通常不响应 interrupt，要用 `Statement.cancel()` 或设置 `queryTimeout`。

所以阻塞路径的结论是：**优先选有显式 cancel 句柄的客户端（OkHttp `Call`、`HttpClient` 的 `CompletableFuture`/async、gRPC `Context`），interrupt 只当兜底。**

## 三、五个「取消黑洞」

**黑洞 1：`Flux.create` + 阻塞 SDK。** 前面写过，取消到 `sink` 就结束，后台线程不会停。修正办法是 `sink.onCancel(() -> call.cancel())`。

**黑洞 2：`@Async` / 线程池里用 `RestTemplate`。** 调用方返回后 Future 被 cancel，但线程还在跑 `restTemplate`；线程池队列里的任务也不会自动取消。要么换成 WebClient，要么在任务开头检查 `Thread.interrupted()`，并在 IO 客户端层面提供 cancel。

**黑洞 3：取消后 SDK 还在重试。** 很多 SDK 默认对 5xx / 超时重试 2~3 次。取消信号如果发生在「第 1 次请求失败、准备重试」之间，而你的取消只是丢弃了结果，**重试照样发出去**，token 照样花。要在重试回调里检查取消标志，或者使用不自动重试的重试策略。

**黑洞 4：网关超时了，但应用还在算。** Nginx `proxy_read_timeout` 到点后关掉连接，应用侧的写失败要等下一次输出才能发现；如果应用正在等模型的首 token（TTFT 很长），这期间它不知道连接已经断了。**所以服务端自己的 deadline 必须短于网关的超时**，不能反过来依赖网关。

**黑洞 5：Agent 只取消了「当前这一步」。** 多步 Agent 在第 3 步取消，第 1 步的检索结果、第 2 步的工具调用可能还在后台跑；工具如果是「写数据库」这种副作用操作，取消还可能留下半成品。取消要在**步与步之间检查标志**，工具调用要有幂等键和超时。

## 四、把取消传到上游：SDK 与协议细节

### Spring AI / LangChain4j

Spring AI 的 stream 返回 `Flux`，底层是 WebClient 的 SSE 流；下游取消会传播到 WebClient 的订阅，Reactor Netty 会关闭对应的连接。但要注意：

- `ChatClient.call()` 是阻塞的，**没有取消句柄**；
- 某些版本的 `WebClient` 在连接池里复用时，取消后连接可能被标记为不可复用并丢弃——这其实是好事，说明取消确实关闭了连接；
- 如果你自己包了一层 `Flux.create`，就回到了黑洞 1。

LangChain4j 较新版本的 `TokenStream` 接口提供了 `cancel()`；但最终是否真的中止上游 HTTP 流，取决于具体 `StreamingChatModel` 的实现（有的 provider 在 `onError` 后关闭，有的只是丢弃回调）。**不要假设 `cancel()` 一定省下 token，要验证。**

### gRPC

gRPC 是取消语义最清晰的协议：

```java
try (var stub = MyServiceGrpc.newStub(channel)
        .withDeadlineAfter(remaining.toMillis(), TimeUnit.MILLISECONDS)) {
    stub.streamChat(req, new StreamObserver<Chunk>() {
        @Override public void onNext(Chunk c) { /* 下游已取消则 close */ }
        @Override public void onError(Throwable t) {
            if (Status.fromThrowable(t).getCode() == Status.Code.CANCELLED) {
                metrics.counter("llm.cancel", "reason", "grpc_cancelled").increment();
            }
        }
        @Override public void onCompleted() {}
    });
}
```

客户端 `StreamObserver` 收到取消（或者 deadline 到）时，服务端 `Context.current().isCancelled()` 会变为 true，服务端应在 decode 循环里检查并停止。**注意 gRPC 的 deadline 是端到端传播的**，这比 HTTP header 手工传 deadline 可靠得多。

### OpenAI 兼容的 SSE

一个实践里的坑：**usage 在最后一个 chunk 里**。OpenAI 的流式响应只有在 `stream_options: {"include_usage": true}` 时才会在末尾返回 `usage`；如果请求被取消，你拿不到最后的 usage chunk，本地账本就没有准确的 token 数。两种处理：

- 用本地 tokenizer 估算已接收文本 + 已发送的 usage 比例；
- 记录 `cancelled=true`，并把估算值标记为 `estimated`，与供应商账单对账。

## 五、取消的账单：用户停了，钱不一定停

取消能不能省钱，取决于链路各层什么时候真的关上连接：

| 场景 | 上游是否继续生成 | 是否计费 | 说明 |
| --- | --- | --- | --- |
| 客户端断开，应用立刻 cancel 上游 | 供应商检测到连接关闭后停 | 已生成部分可能计 | 检测有延迟，几十毫秒到几秒 |
| 应用没 cancel，只是丢掉结果 | 继续到自然结束 | **全额** | 最糟，纯浪费 |
| 网关超时关连接，应用仍在读 | 上游继续 | 全额 | 空洞 4 |
| 取消后 SDK 自动重试 | 新请求重新生成 | 双份 | 空洞 3 |
| 流式提前 `finish_reason=length` | 停 | 按输出 token | 与取消无关 |

所以正确的成本观是：**取消只是「止损」，省的是「本来还会生成的那部分」；已经生成的部分，供应商很可能照收。** 因此：

- 在网关层就应设置合理的 `proxy_read_timeout`，不要等模型自然跑完；
- 应用层有独立的、比网关更短的 deadline；
- 对取消的请求单独记账，观察「取消请求占比」和「取消后上游仍产生的 token 数」；
- 如果某个提示词会导致长输出且经常被取消，考虑在 prompt 里限制长度、或改用更小的输出上限。

## 六、超时预算与取消树

取消和超时是同一件事的两面：超时是「由时间触发的取消」。推荐的方式是**在入口处算好剩余预算，逐层递减**：

```
网关：            proxy_read_timeout = 60s
应用总预算：      55s（剩余 5s 留给错误处理和响应）
  ├─ 检索：       5s
  ├─ 模型调用：   40s（含 TTFT 和生成）
  └─ 工具调用：   10s
```

实现上用一个 `Deadline` 对象沿调用链传：

```java
public final class Deadline {
    private final long expireAtNanos;
    public Deadline(long budgetMillis) {
        this.expireAtNanos = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(budgetMillis);
    }
    public long remainingMillis() {
        return Math.max(0, TimeUnit.NANOSECONDS.toMillis(expireAtNanos - System.nanoTime()));
    }
    public boolean expired() { return remainingMillis() <= 0; }
}
```

在 Reactor 里可以对应成 `.timeout(Duration.ofMillis(deadline.remainingMillis()))`，在 gRPC 里对应 `withDeadlineAfter`，在 OkHttp/HttpClient 里设置 `callTimeout`。**注意 `timeout` 触发的是 `TimeoutException`，不是 `cancel`**，`doFinally` 里要区分「客户端取消」和「服务端超时」——两者的告警和指标完全不同。

多步 Agent 的取消树可以这样理解：

```
Request(取消)
 ├─ Step 1 检索(可取消) ──► 完成
 ├─ Step 2 模型调用(流式, 可取消) ──► 取消时立即断流
 └─ Step 3 工具调用(可取消, 幂等键)
```

检查点放在每一步之前：`if (deadline.expired() || cancelled) throw new CancelledException()`。工具调用如果是写操作，必须幂等；如果是长任务，透传取消或采用「提交任务 + 轮询取消」模式。

## 七、可观测性：取消本身要能被看见

至少四个指标：

| 指标 | 维度 | 用途 |
| --- | --- | --- |
| `llm_requests_cancelled_total` | reason=`client_disconnect`/`timeout`/`shutdown` | 判断是用户行为还是系统问题 |
| `llm_upstream_calls_active` | model | 当前仍在上游的调用数 |
| `llm_tokens_billed_after_cancel` | model | 取消后的「浪费」 |
| `llm_cancel_detect_latency_ms` | — | 从客户端断开到上游关闭的耗时 |

日志上把 `requestId`、`model`、`sessionId`、`cancelReason`、`tokensBeforeCancel` 打在一起；Trace 上加一个 attribute：

```java
Span.current().setAttribute("llm.cancel.reason", reason);
Span.current().setAttribute("llm.usage.cancelled_tokens", estimatedTokens);
```

这样在 Jaeger/Tempo 里能直接筛出「取消的 span」，再对照供应商账单，就能算出取消带来的实际浪费比例。如果发现 `client_disconnect` 占比很高而单次成本也高，那可能是前端在用户滚动或切换会话时错误地关闭了 `EventSource`——这属于产品问题，不是模型问题。

## 八、面试追问

**Q1：客户端断开后，Servlet 容器怎么通知应用？**
通常没有主动通知，依赖下一次写操作抛 `IOException`（Tomcat 的 `ClientAbortException`）。所以需要心跳来缩短发现延迟；`AsyncListener.onComplete` 只在正常完成时触发。

**Q2：重试和取消冲突吗？**
冲突。取消后仍在重试会造成重复生成与双倍计费。重试策略必须能感知取消状态，并设置重试总预算；对幂等性敏感的写工具，重试要带幂等键。

**Q3：为什么不能在网关层设置很短超时来「省 token」？**
可以省，但会牺牲长回答场景（用户看到的是截断）。正确做法是分层设置预算：网关给上限，应用根据请求类型（简短问答 vs 长文生成）派发不同的 deadline，并在 prompt 里限制输出长度。

**Q4：Spring AI 的 `Flux` 取消一定关闭上游连接吗？**
只要中间没有阻塞式 `Flux.create`、没有把流交给别的线程且不转发取消，Reactor Netty 会在取消时回收连接。建议用「取消后 `llm_upstream_calls_active` 下降」和抓包验证，而不是假设。

**Q5：虚拟线程能不能天然解决取消问题？**
不能。虚拟线程解决的是「阻塞不占内核线程」，不改变阻塞调用是否响应中断。OkHttp/JDBC 这些客户端仍需显式 cancel；虚拟线程只是让「每请求一个线程」的模型更可用，让 interrupt 传播路径稍微清晰一点。

## 总结

- 取消是一条六跳的信号链，每一跳都要显式实现，不存在自动透传；
- WebFlux 用 `doFinally` + `SignalType.CANCEL`；SseEmitter 靠写失败 + 心跳发现；阻塞 SDK 靠 `Call.cancel()`/deadline/interrupt；
- 五个黑洞：`Flux.create` + block、`@Async` 里阻塞 HTTP、取消后重试、网关超时应用不知、Agent 只取消当前步；
- 取消不一定省钱，要单独记账，并把 deadline 做成逐层递减的预算；
- 取消要可观测：取消率、上游残留、取消后 token、发现延迟。

**用户的「停止」按钮，应该一路传到 GPU 的调度器；传不到的那一层，就是你月底账单上的那行数字。**
