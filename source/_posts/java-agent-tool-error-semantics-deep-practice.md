---
title: 【Java AI】工具错误语义深度实战：把后端异常翻译成 Agent 能恢复的信号
date: 2027-01-02 08:00:00
tags:
  - Java
  - AI
  - Agent
  - Function Calling
  - MCP
categories:
  - Java AI
author: 东哥
---

# 【Java AI】工具错误语义深度实战：把后端异常翻译成 Agent 能恢复的信号

## 前言

Agent 上线第一周，你会发现一个很反直觉的事实：**让 Agent 表现变差的，往往不是模型不够聪明，而是工具失败时「说的话」不对**。

真实案例：订单查询工具上游 429 了，框架把异常 `toString` 塞给了模型：

```
Error: org.springframework.web.client.HttpClientErrorException$TooManyRequests:
429 Too Many Requests: [{"status":429,"error":"Too Many Requests","path":"/api/v1/orders"}]
    at org.springframework.web.client.DefaultResponseErrorHandler.handleError(...)
    at org.springframework.web.client.RestTemplate.handleResponse(...)
    ... 42 more lines
```

模型看完做了什么？它开始**解释限流**，然后礼貌地告诉用户「系统繁忙请稍后再试」，而不是重试；或者更糟——它认为工具坏了，改去调用一个不相关的工具去「绕过」，最后给出错误结论。整个过程里，模型拿到的信息是：一段栈、一个 JSON、一个 HTTP 状态码。它没有拿到「你该做什么」。

反过来，如果工具返回的是：

```json
{
  "ok": false,
  "error": {
    "code": "UPSTREAM_RATE_LIMITED",
    "retryable": true,
    "retryAfterMs": 2000,
    "message": "订单服务当前限流，本次查询未执行",
    "hint": "等待 2 秒后重试一次；若仍失败，告知用户稍后再试，不要换用其他工具",
    "idempotencyKey": "ord-7f3a2c-1"
  }
}
```

Agent 的行为立刻不同：等 2 秒、重试一次、失败就降级说明。**同一套模型、同一个工具，只是错误信息的结构变了，成功率能差出十几个点。**

这篇讲的就是这件事：工具错误不是「异常处理」，是 **Agent 的 API 契约设计**。

## 一、三层语义断层

先定位问题。一次工具调用失败，信息要穿过三层：

| 层 | 形态 | 谁消费 | 典型信息 |
|---|---|---|---|
| 传输层 | HTTP 状态码 / 异常类型 | Java 代码 | 429、504、`SocketTimeoutException` |
| 执行层 | `ToolExecutionException` | 框架 | 哪个工具、什么异常 |
| 模型层 | 一段文本 / JSON（tool result） | LLM | **只有这一层它看得见** |

断层就出在第二层到第三层：**框架默认的转换是「异常 → 字符串」**，而字符串里没有 `retryable`、没有 `hint`、没有「这个失败是我干的还是你干的」。

Spring AI 里这个转换点叫 `ToolExecutionExceptionProcessor`（默认实现 `DefaultToolExecutionExceptionProcessor`），它决定异常怎么变成给模型的消息；`alwaysThrow = true` 时则直接抛给调用方。LangChain4j 侧对应的是 `ToolExecutor` 抛出的 `ToolExecutionException`，包装类名随版本演进，但模式一样：**异常最后都变成一段文本进模型**。

所以在 Java 侧做这件事的正确姿势是：**不要依赖框架的默认转换**，自己定义一个错误契约，在「工具边界」把后端异常翻译成它。

## 二、契约长什么样

先看一个够用的结构：

```java
public sealed interface ToolResult permits ToolResult.Ok, ToolResult.Fail {

    record Ok(Object data, String summary, Map<String, Object> meta) implements ToolResult {}
    record Fail(ToolError error) implements ToolResult {}
}
```

错误对象要回答四个问题：**是什么错（code）／能不能重试（retryable）／现在该干什么（hint）／凭什么这么说（details）**。

```java
public record ToolError(
        String code,                 // 机器可判定：稳定枚举值
        boolean retryable,           // 唯一决定"重试"与否的开关
        String message,              // 给模型看的一句话（也是给用户看的）
        String hint,                 // 下一步动作建议（不写，模型会自己编）
        Long retryAfterMs,           // 仅 rate limited 时用
        Map<String, Object> details, // 结构化补充：哪个字段错、允许值是什么
        String idempotencyKey,       // 重试时复用的幂等键
        PartialData partial          // 部分成功时携带可用的那部分结果
) {}
```

一个错误码表（这是我认为最实用的部分）：

| code | 触发 | retryable | hint 该说什么 |
|---|---|---|---|
| `INVALID_ARGUMENT` | 参数校验失败 | ❌ | 指出字段、期望类型/枚举值，让模型改参数 |
| `NOT_FOUND` | 查不到资源 | ❌ | 让用户确认 ID；**禁止编造** |
| `AMBIGUOUS_MATCH` | 查询命中多条 | ❌ | 列出候选，让模型向用户澄清 |
| `PERMISSION_DENIED` | 无权限 / scope 不足 | ❌ | 说明需要什么权限；不要重试 |
| `CONFLICT` | 幂等冲突 / 版本冲突 | ⚠️ 看情况 | 冲突字段是什么，是否可覆盖 |
| `UPSTREAM_RATE_LIMITED` | 上游 429 | ✅ | 等 `retryAfterMs` 重试一次 |
| `UPSTREAM_TIMEOUT` | 读超时 / 连接超时 | ✅ | 重试一次；幂等键必须复用 |
| `UPSTREAM_UNAVAILABLE` | 5xx / 熔断打开 | ✅ 一次 | 重试一次或降级 |
| `TOOL_BUG` | 工具内部异常（NPE 等） | ❌ | 告诉用户系统异常，**不要换工具硬凑** |
| `TOOL_UNSUPPORTED` | 该工具不支持此场景 | ❌ | 建议换哪个工具/哪种问法 |

这张表的价值不在于全，而在于**每一行的 `retryable` 都是人拍过板的**。让模型自己判断「这个错能不能重试」，等于把重试预算交给概率。

两个容易搞错的地方：

1. **`UPSTREAM_*` 的 5xx 和 429 一定要区分**。429 带 `retryAfterMs`，模型（或外层重试器）才知道等多久；5xx 通常没有可等的时间，重试一次就该放弃。
2. **`NOT_FOUND` 绝不能标成 retryable**。标了，模型就会同参数重试三次，然后告诉你「已经尝试三次仍未找到」——纯烧钱。

## 三、Java 落地：翻译器

工具边界上的翻译器是整件事的核心。它要处理四类来源：HTTP 客户端异常、超时、业务异常、兜底的未知异常。

```java
@Component
public class ToolErrorMapper {

    public ToolError map(String toolName, Throwable t, String idempotencyKey) {

        // 1) 参数校验：自己抛的业务异常，直接给出 details
        if (t instanceof InvalidArgumentException e) {
            return new ToolError("INVALID_ARGUMENT", false,
                    "参数不合法：" + e.getMessage(),
                    "请按 details.allowed 修正参数后重试，不要重复提交相同参数",
                    null, e.details(), idempotencyKey, null);
        }

        // 2) 超时：读超时和连接超时都归一类，但要说清楚
        if (t instanceof SocketTimeoutException
                || t instanceof ResourceAccessException e && hasCause(e, SocketTimeoutException.class)) {
            return new ToolError("UPSTREAM_TIMEOUT", true,
                    "下游服务响应超时，本次调用未完成",
                    "用同一个 idempotencyKey 重试一次；仍超时就告知用户稍后再试",
                    null, Map.of("tool", toolName), idempotencyKey, null);
        }

        // 3) HTTP 状态码
        if (t instanceof HttpStatusCodeException e) {
            int status = e.getStatusCode().value();
            return switch (status) {
                case 429 -> new ToolError("UPSTREAM_RATE_LIMITED", true,
                        "下游限流，本次未执行",
                        "等待 retryAfterMs 后重试一次，不要换用其他工具",
                        retryAfter(e), Map.of("upstream", toolName), idempotencyKey, null);
                case 400, 422 -> new ToolError("INVALID_ARGUMENT", false,
                        "下游拒绝了这个请求：" + brief(e.getResponseBodyAsString()),
                        "检查参数是否符合接口约束，修正后再调用",
                        null, validationDetails(e), idempotencyKey, null);
                case 401, 403 -> new ToolError("PERMISSION_DENIED", false,
                        "当前身份无权执行该操作",
                        "告知用户需要相应权限，不要重试",
                        null, Map.of(), idempotencyKey, null);
                case 404 -> new ToolError("NOT_FOUND", false,
                        "目标资源不存在",
                        "请用户确认标识是否正确；不要猜测或编造结果",
                        null, Map.of(), idempotencyKey, null);
                case 409 -> new ToolError("CONFLICT", false,
                        "与当前状态冲突（可能已被其他请求修改）",
                        "读取最新状态后再决定是否重试",
                        null, conflictDetails(e), idempotencyKey, null);
                default -> status >= 500
                        ? new ToolError("UPSTREAM_UNAVAILABLE", true,
                            "下游服务异常（" + status + "）",
                            "重试一次；仍失败则降级并如实告知用户",
                            null, Map.of("status", status), idempotencyKey, null)
                        : new ToolError("TOOL_BUG", false,
                            "工具调用失败（" + status + "）",
                            "如实告知用户系统异常，不要尝试用其他工具推断结果",
                            null, Map.of("status", status), idempotencyKey, null);
            };
        }

        // 4) 数据库死锁/锁等待：可重试，但要带 idempotencyKey 防止重复写
        if (t instanceof DataAccessException e && isDeadlock(e)) {
            return new ToolError("CONFLICT", true,
                    "数据并发冲突，本次写入未生效",
                    "复用 idempotencyKey 重试一次",
                    null, Map.of("reason", "deadlock"), idempotencyKey, null);
        }

        // 5) 兜底：不把栈给模型
        log.error("tool {} failed unexpectedly, idem={}", toolName, idempotencyKey, t); // 栈只进日志
        return new ToolError("TOOL_BUG", false,
                "工具内部异常",
                "如实告知用户系统异常；不要反复重试，也不要换工具硬凑答案",
                null, Map.of(), idempotencyKey, null);
    }

    private Long retryAfter(HttpStatusCodeException e) {
        String v = e.getResponseHeaders() == null ? null : e.getResponseHeaders().getFirst("Retry-After");
        if (v == null) return 2000L;
        try { return Long.parseLong(v) * 1000L; } catch (NumberFormatException ex) { return 2000L; }
    }
}
```

几个刻意的设计选择：

- **`message` 和 `hint` 分开**。`message` 描述事实，`hint` 描述动作。模型对「动作指令」的遵循度明显高于对「事实描述」的推断。合并成一句「下游 429 了」，模型经常只做前半句（复述事实），不做后半句（重试）。
- **栈只进日志**。日志里保留完整栈和 traceId，给模型的 `details` 只放结构化字段。既省 token，又避免把内部包名、URL、SQL 片段泄露给模型（进而泄露给用户）。
- **`hint` 里明确写「不要换工具」**。这不是玩笑。模型在工具失败后最常见的自愈行为就是「换一个工具再试」，而跨工具的语义不等价，结果往往更糟。必须在系统提示词或 hint 里把这条路堵上。

## 四、幂等键：重试的前提

`retryable = true` 是对**外层**说的「可以再试一次」。但「再试一次」可能导致写操作重复执行。所以幂等键必须在**第一次调用之前**就固化，不能等到失败再生成：

```java
public final class ToolInvocationContext {

    private final String idempotencyKey;

    private ToolInvocationContext(String key) { this.idempotencyKey = key; }

    /** 一次用户请求内，同一个工具调用只生成一次 key；重试复用 */
    public static ToolInvocationContext create(String conversationId, String toolName, String argsHash) {
        return new ToolInvocationContext(
                conversationId + ":" + toolName + ":" + argsHash);  // 或 UUID，但必须落到会话存储
    }
}
```

落地上有两种做法：

- **参数指纹法**：`conversationId + toolName + argsHash` 作为 key，天然幂等，重试不用额外状态；代价是两个「看起来一样」的调用会被当成同一次，需要谨慎用于查询类。
- **第一调用固化法**：首次调用前生成 UUID 存进会话状态（走 Redis 或工具调用表），重试时取出来复用。写操作必须用这个。

服务端要有对应的幂等表：`(idempotency_key, response_body, created_at)`，命中直接返回上次结果；in-flight 时返回 409 + `retryable=false`（或让调用方等）。

**这条和 Agent 的重试预算是配套的**：幂等键解决「重试安全」，重试预算解决「重试多少次」。两者都在，重试才是可用的。

## 五、让模型看得懂：把契约写进工具描述

模型不会读你的 Java record，它读的是工具描述和返回内容。所以两边都要写：

```java
@Tool(name = "queryOrders", description = """
    按租户和时间范围查询订单，最多返回 50 条。

    返回 JSON：
      {"ok":true, "data":[...]}  成功
      {"ok":false, "error":{...}} 失败
    失败时请读取 error.code 与 error.retryable：
      - retryable=true：使用同一个 idempotencyKey 重试，最多 1 次
      - retryable=false：不要重试；按 error.hint 处理，并在回答中如实说明未查到原因
    绝不能因为工具失败就编造订单数据。
    """)
```

再加一条系统提示词级别的约束：

```
当工具返回 ok=false 时：
1. 先看 retryable；true 才允许重试，且重试必须复用 idempotencyKey；
2. 重试最多一次；第二次仍失败，向用户说明"查询失败 + 原因"，不要继续调用其工具推断；
3. 任何情况下都不得编造工具未返回的数据。
```

这两段合起来，比调模型温度有效得多。

## 六、MCP 的 `isError` 只能当信号位，不能当语义

MCP 的 `CallToolResult` 里有 `isError`（boolean）和 `content` 数组，前者只是一个「这算失败」的标记，**没有 code、没有 retryable、没有 hint**。

所以 MCP server 侧的正确做法：

```json
{
  "jsonrpc": "2.0", "id": 1,
  "result": {
    "isError": true,
    "content": [{
      "type": "text",
      "text": "{\"ok\":false,\"error\":{\"code\":\"UPSTREAM_RATE_LIMITED\",\"retryable\":true,\"retryAfterMs\":2000,\"message\":\"下游限流\",\"hint\":\"等待 2 秒后重试一次\"}}"
    }]
  }
}
```

即：**`isError` 给框架做统计/短路，结构化 JSON 承载语义**。客户端解析 content 文本拿 code。

反过来，如果只写 `isError: true` + 一句「服务器错误」，客户端就只剩一个布尔值可用，agent 只能瞎猜，这和本文开头的反例没有本质区别。

另外提醒一个反差：**工具内部调用下游返回 500，不代表「这个工具调用失败了」**。如果工具的语义就是「查询上游状态」，那上游 500 对工具来说是一个**成功的查询结果**（`ok=true`，data 里写 `upstreamStatus: 500`）。区分「工具执行失败」和「工具成功但业务失败」，是这层设计里最需要想清楚的事。

## 七、观测：错误本身要有指标

错误契约的收益必须能被看见，否则没人会坚持写 `hint`。

```java
// 关键指标（Micrometer）
Counter.builder("agent.tool.error")
        .tag("tool", toolName)
        .tag("code", error.code())
        .tag("retryable", String.valueOf(error.retryable()))
        .register(registry).increment();
```

值得盯的四个派生指标：

| 指标 | 定义 | 异常的含义 |
|---|---|---|
| `tool_error_rate` | 失败调用 / 总调用 | 工具本身不稳，或参数约束太紧 |
| `retry_heal_rate` | 重试后成功 / 可重试失败 | **这是契约有效性的核心指标**，低于 30% 说明 retryable 标错了 |
| `invalid_argument_rate` | `INVALID_ARGUMENT` 占比 | 高 → 工具描述/参数 schema 写得不好，模型不会用 |
| `duplicate_call_total` | 同幂等键重复调用次数 | 高 → 模型在无限重试，需要砍重试预算 |

其中 `retry_heal_rate` 最有意思：它能反向校验你的分类表。如果 429 标了 retryable 但重试后仍失败率 90%，那说明不是限流而是配额耗尽了，`retryable` 的*语义*该改（或者说 hint 该改成「配额耗尽，不可重试」）。

## 八、六个反模式

**反模式 1：`e.toString()` 直接返回。** 栈进 prompt，既浪费 token，又诱导模型「分析系统架构」而不是「修正参数」。

**反模式 2：返回 HTML / 裸字符串。** 网关的 502 页面、Nginx 的错误页被截断成 500 字符进 prompt，模型把它当成工具输出的一部分去解释。

**反模式 3：200 + `{"error": "..."}` 但字段名不固定。** 模型不知道成功的形状是什么。`ok` 字段必须显式、布尔、必填。

**反模式 4：所有错误都 `retryable=true`**。模型会重试到预算耗尽，把「一次失败」放大成「一次超时 + 三次重试 + 一个错误的最终答案」。

**反模式 5：`hint` 写成技术黑话。** 「请检查上游连接池状态」——模型做不到，用户看不懂。hint 要写**当前对话里可执行的动作**：「等待 2 秒重试一次」「请用户确认订单号」「告知用户无权查看」。

**反模式 6：把 `details` 当成 dump 字段。** 把整个上游响应体塞进 `details`，包括 `traceId`、内网 URL、SQL、用户 ID。既爆 token 又有泄露风险。details 只留：出错字段、期望值、可选值、约束。

## 九、面试追问

**Q1：为什么不让模型自己判断错误能不能重试？**
因为重试必须带预算和幂等保护，而这两件事模型看不见。`retryable` 是人对「错误性质」的一次性判断，比每次让模型猜更稳定、更便宜。模型的任务是「遵循策略」，不是「制定策略」。

**Q2：`message` 和 `hint` 为什么要分开？**
因为模型对指令的遵循度高于对事实的推断。只给事实（"429"），模型可能只复述；给动作（"等 2 秒重试一次"），它才会真的调工具。

**Q3：工具返回 4xx，和「工具执行失败」是一回事吗？**
不是。取决于工具的语义。面向 Agent 的工具，应该把「下游返回了 400」作为**成功的查询结果**返回（因为它确实查到了这个事实），或者按 `INVALID_ARGUMENT` 归类为「需要模型修正参数」。真正的执行失败是「连接不上」「超时」「工具代码 NPE」。

**Q4：怎么避免工具错误泄露内部信息？**
两条线：给模型的内容只包含 code/message/hint/details（白名单字段），完整异常只进日志和 trace；`details` 用白名单构造，不做原始响应体透传。

**Q5：MCP 的 `isError` 和 HTTP 状态码怎么对应？**
不需要对应。`isError` 是「这次工具调用是否失败」的协议级标记，HTTP 状态码是「上游服务怎么回应」的实现细节。MCP server 把 HTTP 语义翻译成自己的 code，客户端只看 code。

## 小结

工具错误语义这件事，本质上是**把「异常」升级成「协议」**：

- 异常是给程序员看的（栈、类名、状态码）；
- 协议是给消费者看的（code、retryable、hint、details）。

做这件事的顺序也很重要：**先定 code 表**（每一行的 retryable 都要拍板），再写 mapper（把异常翻译过去），最后写进工具描述和系统提示词（让模型知道怎么消费）。三步缺一，模型都只是「看到了一段错误文本」，而不是「拿到了一份可执行的结果」。

最后回到开头的那个 429 案例：同一个工具、同一个模型，把「一段栈」换成「一个带 `retryable` 和 `hint` 的结构」，Agent 的成功率变化远大于调一次温度或者换一版提示词。因为**Agent 的智能不在模型里，在它和世界交互的接口里**。
