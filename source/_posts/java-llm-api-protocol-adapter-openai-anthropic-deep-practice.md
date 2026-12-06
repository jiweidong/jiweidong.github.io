---
title: 【Java AI】LLM API 协议适配层深度实战：OpenAI、Anthropic Messages 与 Gemini 的字段级映射
date: 2026-12-06 08:15:00
tags:
  - Java
  - AI
  - LLM
  - 协议适配
  - Spring AI
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】LLM API 协议适配层深度实战：OpenAI、Anthropic Messages 与 Gemini 的字段级映射

## 前言

做 AI 应用绕不开一个现实：**你不可能只接一家模型**。

- 成本要压，得在多家之间比价；
- 稳定性要保，得能故障切换；
- 能力要挑，长上下文、工具调用、多模态各有强弱；
- 合规要过，某些场景必须用境内模型或私有化部署。

但每家 API 的协议都不一样。OpenAI 的 `chat/completions`、Anthropic 的 `messages`、Google 的 `generateContent`，看起来都是“发消息、收回复”，实际上在 **system prompt 位置、工具调用格式、流式事件、stop reason、usage 计量、错误码** 上处处不同。

如果业务代码直接散落着 `if (provider.equals("openai"))`，三个月后就会变成不可维护的泥球。正确做法是**在业务和供应商之间加一层协议适配器**：

```text
业务代码 → 统一模型（Unified Request/Response/Event）
              ↑
        ProtocolAdapter
       ↗       ↑        ↖
  OpenAI   Anthropic   Gemini
```

本文用 Java 实现这一层，重点讲清字段级映射和流式事件的坑。

---

## 一、三家协议的差异全景

### 1.1 请求结构对比

| 维度 | OpenAI Chat Completions | Anthropic Messages | Gemini generateContent |
|---|---|---|---|
| 端点 | `POST /v1/chat/completions` | `POST /v1/messages` | `POST /v1beta/models/{model}:generateContent` |
| system prompt | `messages` 里 `role: system` | 顶层 `system` 字段 | 顶层 `systemInstruction` |
| 消息角色 | `system`/`user`/`assistant`/`tool` | `user`/`assistant` | `user`/`model` |
| 内容格式 | `content: string` 或 parts 数组 | `content: ContentBlock[]` | `parts: Part[]` |
| 工具定义 | `tools[].function.{name,description,parameters}` | `tools[].{name,description,input_schema}` | `tools[].functionDeclarations[]` |
| 工具结果 | `role: tool` + `tool_call_id` | `role: user` + `tool_result` block | `functionResponse` part |
| 最大输出 | `max_tokens` / `max_completion_tokens` | `max_tokens`（**必填**） | `generationConfig.maxOutputTokens` |
| 流式开关 | `stream: true` | `stream: true` | `:streamGenerateContent?alt=sse` |
| 流结束标志 | `data: [DONE]` | `message_stop` 事件 | 最后一个 chunk 的 `finishReason` |
| 用量字段 | `usage.prompt_tokens/completion_tokens` | `usage.input_tokens/output_tokens` | `usageMetadata.promptTokenCount/candidatesTokenCount` |

### 1.2 最容易踩的五个差异

1. **Anthropic 的 `max_tokens` 必填**。不传直接 400，而 OpenAI 可以不传。
2. **Anthropic 的 system 不在 messages 里**。你把 system 塞进 messages，它会报角色非法。
3. **工具调用的 id 机制不同**。OpenAI 每个 `tool_call` 有 `id`；Anthropic 是 `tool_use` block 的 `id`；Gemini 的 `functionCall` 没有 id，需要自己生成关联 id。
4. **流式工具参数是分片的**。OpenAI 的 `function.arguments` 是 JSON 字符串片段，Anthropic 的 `input_json_delta` 也是片段，必须拼完再解析。
5. **usage 在流式里默认不返回**。OpenAI 要加 `stream_options.include_usage=true`；Anthropic 在 `message_delta` 里给；Gemini 每个 chunk 都可能带 `usageMetadata`。

---

## 二、统一模型设计

### 2.1 请求模型

```java
public record UnifiedChatRequest(
        String model,
        List<Message> messages,
        List<ToolDef> tools,
        String toolChoice,          // auto | none | required | 具体工具名
        Double temperature,
        Integer maxOutputTokens,
        boolean stream,
        Map<String, Object> extra   // 供应商特有参数
) {}

public record Message(Role role, List<ContentPart> parts) {}

public enum Role { SYSTEM, USER, ASSISTANT, TOOL }

public sealed interface ContentPart
        permits TextPart, ImagePart, ToolCallPart, ToolResultPart {}

public record TextPart(String text) implements ContentPart {}
public record ImagePart(String mimeType, byte[] data, String url) implements ContentPart {}
public record ToolCallPart(String id, String name, String argumentsJson) implements ContentPart {}
public record ToolResultPart(String toolCallId, String content, boolean error) implements ContentPart {}

public record ToolDef(String name, String description, Map<String, Object> inputSchema) {}
```

这里的关键是 **ContentPart 用 sealed interface**：新增多模态类型时，编译器会强制所有适配器处理，不会漏。

### 2.2 流式事件模型

```java
public sealed interface LlmEvent
        permits Start, TextDelta, ToolCallStart, ToolCallArgsDelta, UsageEvent, Stop, ErrorEvent {}

public record Start(String responseId, String model) implements LlmEvent {}
public record TextDelta(String text) implements LlmEvent {}
public record ToolCallStart(int index, String id, String name) implements LlmEvent {}
public record ToolCallArgsDelta(int index, String fragment) implements LlmEvent {}
public record UsageEvent(long inputTokens, long outputTokens,
                         long cacheReadTokens, long cacheWriteTokens) implements LlmEvent {}
public record Stop(String reason, String rawReason) implements LlmEvent {}
public record ErrorEvent(String code, boolean retryable, String message) implements LlmEvent {}
```

`Stop.reason` 统一成：

| 统一值 | OpenAI | Anthropic | Gemini |
|---|---|---|---|
| `end` | `stop` | `end_turn` | `STOP` |
| `tool_call` | `tool_calls` | `tool_use` | `STOP` + functionCall |
| `length` | `length` | `max_tokens` | `MAX_TOKENS` |
| `content_filter` | `content_filter` | `refusal` | `SAFETY` |
| `error` | 其他 | 其他 | 其他 |

### 2.3 适配器接口

```java
public interface LlmProtocolAdapter {
    String provider();

    Map<String, Object> buildRequestBody(UnifiedChatRequest request);

    LlmResponse parseResponse(JsonNode raw);

    Flux<LlmEvent> parseStream(Flux<String> sseFrames);

    LlmError mapError(int httpStatus, JsonNode body, String retryAfter);
}
```

`parseStream` 接收的是**已经按 SSE 帧切好的字符串**，不是原始字节流。切帧是另一个独立问题，后面讲。

---

## 三、OpenAI 适配器实现

### 3.1 请求映射

```java
public final class OpenAiAdapter implements LlmProtocolAdapter {

    @Override
    public String provider() { return "openai"; }

    @Override
    public Map<String, Object> buildRequestBody(UnifiedChatRequest req) {
        Map<String, Object> body = new LinkedHashMap<>();
        body.put("model", req.model());

        List<Map<String, Object>> messages = new ArrayList<>();
        for (Message m : req.messages()) {
            switch (m.role()) {
                case SYSTEM, USER, ASSISTANT -> messages.add(Map.of(
                        "role", m.role().name().toLowerCase(),
                        "content", toOpenAiContent(m.parts())
                ));
                case TOOL -> {
                    for (ContentPart p : m.parts()) {
                        if (p instanceof ToolResultPart tr) {
                            messages.add(Map.of(
                                    "role", "tool",
                                    "tool_call_id", tr.toolCallId(),
                                    "content", tr.content()
                            ));
                        }
                    }
                }
            }
        }
        body.put("messages", messages);

        if (req.tools() != null && !req.tools().isEmpty()) {
            body.put("tools", req.tools().stream().map(t -> Map.of(
                    "type", "function",
                    "function", Map.of(
                            "name", t.name(),
                            "description", t.description(),
                            "parameters", t.inputSchema()
                    )
            )).toList());
            body.put("tool_choice", req.toolChoice() == null ? "auto" : req.toolChoice());
        }

        if (req.temperature() != null) body.put("temperature", req.temperature());
        if (req.maxOutputTokens() != null) body.put("max_tokens", req.maxOutputTokens());
        if (req.stream()) {
            body.put("stream", true);
            // 关键：不传这个，流式响应没有 usage
            body.put("stream_options", Map.of("include_usage", true));
        }
        if (req.extra() != null) body.putAll(req.extra());
        return body;
    }

    private Object toOpenAiContent(List<ContentPart> parts) {
        if (parts.size() == 1 && parts.get(0) instanceof TextPart t) {
            return t.text();
        }
        return parts.stream().map(p -> {
            if (p instanceof TextPart t) {
                return Map.of("type", "text", "text", t.text());
            }
            if (p instanceof ImagePart i) {
                String url = i.url() != null ? i.url()
                        : "data:" + i.mimeType() + ";base64," + Base64.getEncoder().encodeToString(i.data());
                return Map.of("type", "image_url", "image_url", Map.of("url", url));
            }
            throw new IllegalArgumentException("unsupported part: " + p);
        }).toList();
    }
}
```

### 3.2 流式解析

OpenAI 的 SSE 帧形如：

```text
data: {"id":"chatcmpl-1","choices":[{"index":0,"delta":{"content":"你"},"finish_reason":null}]}

data: {"id":"chatcmpl-1","choices":[{"index":0,"delta":{"tool_calls":[{"index":0,"id":"call_1","function":{"name":"get_weather","arguments":"{\"city\":"}}]},"finish_reason":null}]}

data: {"id":"chatcmpl-1","choices":[{"index":0,"delta":{},"finish_reason":"tool_calls"}]}

data: [DONE]
```

解析代码：

```java
@Override
public Flux<LlmEvent> parseStream(Flux<String> frames) {
    return frames
            .filter(f -> f.startsWith("data:"))
            .map(f -> f.substring(5).trim())
            .takeUntil("[DONE]"::equals)
            .filter(payload -> !payload.isEmpty() && !"[DONE]".equals(payload))
            .concatMap(payload -> {
                JsonNode node = readTree(payload);
                List<LlmEvent> events = new ArrayList<>();

                JsonNode choices = node.path("choices");
                if (choices.isArray() && !choices.isEmpty()) {
                    JsonNode choice = choices.get(0);
                    JsonNode delta = choice.path("delta");

                    if (delta.hasNonNull("content")) {
                        events.add(new TextDelta(delta.get("content").asText()));
                    }
                    if (delta.has("tool_calls")) {
                        for (JsonNode tc : delta.get("tool_calls")) {
                            int index = tc.path("index").asInt();
                            if (tc.hasNonNull("id")) {
                                events.add(new ToolCallStart(index, tc.get("id").asText(),
                                        tc.path("function").path("name").asText()));
                            }
                            if (tc.path("function").hasNonNull("arguments")) {
                                events.add(new ToolCallArgsDelta(index,
                                        tc.path("function").get("arguments").asText()));
                            }
                        }
                    }
                    if (choice.hasNonNull("finish_reason")) {
                        events.add(new Stop(mapStop(choice.get("finish_reason").asText()),
                                choice.get("finish_reason").asText()));
                    }
                }

                if (node.has("usage") && !node.get("usage").isNull()) {
                    JsonNode u = node.get("usage");
                    events.add(new UsageEvent(
                            u.path("prompt_tokens").asLong(),
                            u.path("completion_tokens").asLong(),
                            u.path("prompt_tokens_details").path("cached_tokens").asLong(),
                            0L
                    ));
                }
                return Flux.fromIterable(events);
            });
}
```

### 3.3 非流式响应

```java
@Override
public LlmResponse parseResponse(JsonNode raw) {
    JsonNode choice = raw.path("choices").get(0);
    JsonNode msg = choice.path("message");

    List<ContentPart> parts = new ArrayList<>();
    if (msg.hasNonNull("content")) {
        parts.add(new TextPart(msg.get("content").asText()));
    }
    if (msg.has("tool_calls")) {
        for (JsonNode tc : msg.get("tool_calls")) {
            parts.add(new ToolCallPart(
                    tc.get("id").asText(),
                    tc.path("function").path("name").asText(),
                    tc.path("function").path("arguments").asText()
            ));
        }
    }
    return new LlmResponse(
            raw.path("id").asText(),
            new Message(Role.ASSISTANT, parts),
            mapStop(choice.path("finish_reason").asText()),
            new Usage(
                    raw.path("usage").path("prompt_tokens").asLong(),
                    raw.path("usage").path("completion_tokens").asLong(),
                    raw.path("usage").path("prompt_tokens_details").path("cached_tokens").asLong(),
                    0L
            )
    );
}
```

---

## 四、Anthropic 适配器：差异最大的地方

### 4.1 请求映射

```java
public final class AnthropicAdapter implements LlmProtocolAdapter {

    @Override
    public Map<String, Object> buildRequestBody(UnifiedChatRequest req) {
        Map<String, Object> body = new LinkedHashMap<>();
        body.put("model", req.model());
        // Anthropic 必填，没给默认值就报错
        body.put("max_tokens", req.maxOutputTokens() == null ? 1024 : req.maxOutputTokens());

        // system 必须单独抽出来
        StringBuilder system = new StringBuilder();
        List<Map<String, Object>> messages = new ArrayList<>();

        for (Message m : req.messages()) {
            if (m.role() == Role.SYSTEM) {
                m.parts().stream().filter(p -> p instanceof TextPart)
                        .forEach(p -> system.append(((TextPart) p).text()).append("\n"));
                continue;
            }
            if (m.role() == Role.TOOL) {
                messages.add(Map.of(
                        "role", "user",
                        "content", m.parts().stream()
                                .filter(p -> p instanceof ToolResultPart)
                                .map(p -> {
                                    ToolResultPart tr = (ToolResultPart) p;
                                    Map<String, Object> block = new LinkedHashMap<>();
                                    block.put("type", "tool_result");
                                    block.put("tool_use_id", tr.toolCallId());
                                    block.put("content", tr.content());
                                    if (tr.error()) block.put("is_error", true);
                                    return block;
                                }).toList()
                ));
                continue;
            }

            List<Map<String, Object>> blocks = new ArrayList<>();
            for (ContentPart p : m.parts()) {
                if (p instanceof TextPart t) {
                    blocks.add(Map.of("type", "text", "text", t.text()));
                } else if (p instanceof ImagePart i) {
                    blocks.add(Map.of("type", "image", "source", Map.of(
                            "type", "base64",
                            "media_type", i.mimeType(),
                            "data", Base64.getEncoder().encodeToString(i.data())
                    )));
                } else if (p instanceof ToolCallPart tc) {
                    blocks.add(Map.of(
                            "type", "tool_use",
                            "id", tc.id(),
                            "name", tc.name(),
                            "input", readTree(tc.argumentsJson())
                    ));
                }
            }
            messages.add(Map.of("role", m.role() == Role.ASSISTANT ? "assistant" : "user",
                    "content", blocks));
        }

        if (!system.isEmpty()) body.put("system", system.toString().trim());
        body.put("messages", messages);

        if (req.tools() != null && !req.tools().isEmpty()) {
            body.put("tools", req.tools().stream().map(t -> Map.of(
                    "name", t.name(),
                    "description", t.description(),
                    "input_schema", t.inputSchema()
            )).toList());
            if (req.toolChoice() != null) {
                body.put("tool_choice", Map.of("type", switch (req.toolChoice()) {
                    case "auto" -> "auto";
                    case "required" -> "any";
                    case "none" -> "none";
                    default -> throw new IllegalArgumentException("use tool name map");
                }));
            }
        }

        if (req.temperature() != null) body.put("temperature", req.temperature());
        if (req.stream()) body.put("stream", true);
        return body;
    }
}
```

### 4.2 流式事件映射

Anthropic 的事件序列：

```text
event: message_start
data: {"type":"message_start","message":{"id":"msg_1","model":"claude-...","usage":{"input_tokens":120}}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"你"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":42}}

event: message_stop
data: {"type":"message_stop"}
```

解析：

```java
@Override
public Flux<LlmEvent> parseStream(Flux<String> frames) {
    return frames
            .filter(f -> f.startsWith("data:"))
            .map(f -> f.substring(5).trim())
            .filter(s -> !s.isEmpty())
            .concatMap(payload -> {
                JsonNode n = readTree(payload);
                String type = n.path("type").asText();
                List<LlmEvent> out = new ArrayList<>();

                switch (type) {
                    case "message_start" -> {
                        JsonNode msg = n.path("message");
                        out.add(new Start(msg.path("id").asText(), msg.path("model").asText()));
                        JsonNode u = msg.path("usage");
                        out.add(new UsageEvent(
                                u.path("input_tokens").asLong(), 0,
                                u.path("cache_read_input_tokens").asLong(),
                                u.path("cache_creation_input_tokens").asLong()));
                    }
                    case "content_block_start" -> {
                        JsonNode block = n.path("content_block");
                        int index = n.path("index").asInt();
                        if ("tool_use".equals(block.path("type").asText())) {
                            out.add(new ToolCallStart(index,
                                    block.path("id").asText(),
                                    block.path("name").asText()));
                        }
                    }
                    case "content_block_delta" -> {
                        JsonNode delta = n.path("delta");
                        int index = n.path("index").asInt();
                        if ("text_delta".equals(delta.path("type").asText())) {
                            out.add(new TextDelta(delta.path("text").asText()));
                        } else if ("input_json_delta".equals(delta.path("type").asText())) {
                            out.add(new ToolCallArgsDelta(index,
                                    delta.path("partial_json").asText()));
                        }
                    }
                    case "message_delta" -> {
                        String stop = n.path("delta").path("stop_reason").asText(null);
                        if (stop != null) out.add(new Stop(mapStop(stop), stop));
                        JsonNode u = n.path("usage");
                        if (u.has("output_tokens")) {
                            out.add(new UsageEvent(0, u.path("output_tokens").asLong(), 0, 0));
                        }
                    }
                    case "message_stop" -> { /* 结束，无需额外事件 */ }
                    case "error" -> {
                        JsonNode err = n.path("error");
                        out.add(new ErrorEvent(err.path("type").asText(),
                                isRetryable(err.path("type").asText()),
                                err.path("message").asText()));
                    }
                    default -> { }
                }
                return Flux.fromIterable(out);
            });
}
```

### 4.3 Anthropic 特有的坑

1. **`content_block_start` 里的 `tool_use.input` 是空对象**，真正的参数在后续 `input_json_delta.partial_json` 里分片到达；
2. **`message_delta` 的 usage 只有 `output_tokens`**，input tokens 在 `message_start` 里；
3. **没有 `[DONE]`**，流在 `message_stop` 后自然结束；
4. **`tool_choice` 的 `required` 对应 `any`**，不是 `required`；
5. **`max_tokens` 必填**；
6. **`temperature` 范围 0~1**，OpenAI 是 0~2，跨供应商统一时要夹取。

---

## 五、SSE 切帧：比协议映射更容易出错

Spring WebFlux 里可以直接用 `ServerSentEvent`：

```java
Flux<String> frames = webClient.post()
        .uri(url)
        .bodyValue(body)
        .retrieve()
        .bodyToFlux(new ParameterizedTypeReference<ServerSentEvent<String>>() {})
        .map(ServerSentEvent::data)
        .filter(Objects::nonNull);
```

如果自己读 `Flux<DataBuffer>`，必须注意：

- TCP 是字节流，**一个 SSE 帧可能被拆成多个 chunk**；
- 一个 chunk 可能包含**多个 SSE 帧**；
- 必须按 `\n\n` 切帧，并保留半截 buffer；
- `data:` 行可能有多行，要按规范拼接；
- 注释行 `:` 开头的要忽略。

一个最小切帧器：

```java
public final class SseFrameDecoder {
    private final StringBuilder buffer = new StringBuilder();

    public List<String> decode(String chunk) {
        buffer.append(chunk);
        List<String> frames = new ArrayList<>();
        int idx;
        while ((idx = buffer.indexOf("\n\n")) >= 0) {
            String frame = buffer.substring(0, idx);
            buffer.delete(0, idx + 2);
            String data = frame.lines()
                    .filter(l -> l.startsWith("data:"))
                    .map(l -> l.substring(5).stripLeading())
                    .reduce((a, b) -> a + "\n" + b)
                    .orElse(null);
            if (data != null && !data.isEmpty()) frames.add(data);
        }
        return frames;
    }
}
```

生产环境建议直接用成熟客户端（Spring AI、LangChain4j、官方 SDK），不要自己写 SSE 解析。但如果要做统一网关，这一层绕不开。

---

## 六、错误码与重试语义

| HTTP | OpenAI | Anthropic | 统一处理 |
|---|---|---|---|
| 400 | `invalid_request_error` | `invalid_request_error` | 不重试，修参数 |
| 401 | `authentication_error` | `authentication_error` | 不重试，换 key |
| 403 | `permission_error` | `permission_error` | 不重试 |
| 404 | `not_found_error` | `not_found_error` | 不重试，检查模型名 |
| 429 | `rate_limit_exceeded` | `rate_limit_error` | 读 `Retry-After`，指数退避 |
| 500 | `server_error` | `api_error` | 可重试 |
| 529 | — | `overloaded_error` | 可重试，退避更久 |
| 503 | `server_error` | `overloaded_error` | 可重试 |

注意：

- **流式请求一旦开始返回内容，就不要重试**，否则会重复输出；
- 重试要带幂等键（如果供应商支持）；
- 429 的 `Retry-After` 可能是秒数，也可能是 HTTP date，要都解析；
- 超时要分层：连接超时、首字节超时（TTFT）、整体超时，三者语义不同。

```java
public LlmError mapError(int status, JsonNode body, String retryAfter) {
    String type = body.path("error").path("type").asText("unknown");
    boolean retryable = status == 429 || status == 500 || status == 502
            || status == 503 || status == 529;
    return new LlmError(type, retryable, body.path("error").path("message").asText(),
            parseRetryAfter(retryAfter));
}
```

---

## 七、适配层怎么测：契约测试比单元测试更重要

协议适配层最怕“上线才发现字段映射错了”。单元测试只能覆盖你自己的分支，覆盖不了供应商协议的变化。更有效的做法是三层测试：

**第一层：请求契约测试。** 为每家供应商准备 golden request：给定同一个 `UnifiedChatRequest`，断言序列化后的 JSON 包含必填字段、字段路径正确、工具 schema 结构正确。比如 Anthropic 必须断言 `max_tokens` 存在且 `system` 不在 `messages` 里；OpenAI 流式必须断言 `stream_options.include_usage=true`。

**第二层：流式磁带回放。** 把真实 SSE 响应录成磁带（chunk 级），回放给 `parseStream`，断言事件序列符合预期：`Start` 只出现一次、文本增量拼起来等于完整文本、工具参数片段拼起来是合法 JSON、`Stop` 在最后、usage 不为空。磁带要覆盖正常结束、工具调用、中途报错、半截帧四种情况。

**第三层：故障注入。** 模拟 429/500/529、`Retry-After`、SSE 在帧中间断开、代理层缓冲导致的大延迟，验证重试策略、超时分层和错误映射。流式请求还要验证“已输出内容后不重试”的约束。

这三层测试跑在 CI 里，每次升级 SDK 或新增供应商都必须通过。协议适配层的 bug 往往不是逻辑复杂，而是**字段漏了、默认值错了、边界没覆盖**，契约测试正好治这类问题。

## 八、生产环境的六个坑

### 坑 1：Anthropic 的 `max_tokens` 没默认值

业务方只传了 `temperature`，适配器没补 `max_tokens`，Anthropic 直接 400。统一模型里要么给默认值，要么在适配器里强制校验。

### 坑 2：流式工具参数按 chunk 解析

OpenAI 的 `arguments` 是分片 JSON 字符串：

```text
{"city":
"杭州"
}
```

每个 chunk 单独 `readTree` 一定失败。必须按 `index` 累积，等 `finish_reason` 到了再整体解析。

### 坑 3：OpenAI 流式默认没有 usage

不加 `stream_options.include_usage=true`，最后一个 chunk 的 `usage` 是 null，成本统计全是 0。Anthropic 和 Gemini 的行为又不同，统一层要做“缺失则估算，但有真实值优先用真实值”。

### 坑 4：多模态图片格式不同

- OpenAI：`image_url`，支持 URL 或 `data:` URL；
- Anthropic：`source.type=base64` + `media_type` + `data`；
- Gemini：`inlineData.mimeType` + `data`。

统一层用 `ImagePart(mimeType, bytes, url)`，各适配器自己转换。

### 坑 5：Gemini 的 functionCall 没有 id

OpenAI/Anthropic 都有工具调用 id，Gemini 没有。统一层要生成一个 UUID 作为 `toolCallId`，并在回传 `functionResponse` 时按 `name` 匹配。多工具并行时，name 可能重复，最好在请求侧就保证工具名唯一。

### 坑 6：代理层缓冲 SSE

如果适配层前面还有 Nginx/网关，必须关闭响应缓冲：

```nginx
proxy_buffering off;
proxy_cache off;
proxy_read_timeout 300s;
```

否则流式会变成“攒一波再吐”，TTFT 直接爆炸。

---

## 九、面试追问

**Q1：为什么要做协议适配层，直接每家写一套业务代码不行吗？**

短期可以，长期会失控：重试/降级/计费/审计/可观测这些横切逻辑要在每家重复实现；新增一家供应商要改业务代码；模型切换无法灰度。适配层把“供应商差异”收敛到一处，业务只依赖统一模型，是 LLM 网关的基础。

**Q2：流式工具调用怎么处理？**

按工具调用 index 累积参数片段，收到 `finish_reason=tool_calls`（OpenAI）或 `content_block_stop`（Anthropic）后，把完整 JSON 解析成对象，再执行工具。不能对每个片段单独解析，也不能在参数不完整时执行。

**Q3：OpenAI 和 Anthropic 的 usage 有什么差异？**

OpenAI 在非流式响应的 `usage` 里给 `prompt_tokens/completion_tokens`，流式要显式开 `include_usage`；Anthropic 在 `message_start` 给 input tokens（含 cache 读写），在 `message_delta` 给 output tokens。跨供应商计费要以各自返回的 usage 为准，不要用字符数估算。

**Q4：怎么做多供应商故障切换？**

在适配层之上加路由：按健康度、错误率、延迟、成本选择供应商；失败时按错误类型决定是否切换（400 不切，429/5xx 可切）；流式请求一旦开始输出就不切换，改为返回已生成内容 + 错误事件。切换要记录“降级原因”，否则无法复盘。

**Q5：统一模型会不会丢失供应商特有能力？**

会。所以统一模型要留 `extra` 扩展位，并支持“能力探测”：供应商支持 prompt caching、结构化输出、思考模式等特性时，通过 capability 标记暴露给上层。不要为了统一而把高级能力全部抹平。

---

## 十、小结

- 三家 LLM API 的差异集中在 system 位置、工具格式、流式事件、stop reason、usage 和错误码；
- 适配层的核心是**统一请求/响应/事件模型 + 每家的字段映射**；
- 流式工具参数必须按 index 累积，不能逐片解析；
- SSE 切帧、`include_usage`、`max_tokens` 必填、代理缓冲是最常见的四个生产坑；
- 统一不等于抹平，要留 `extra` 和 capability 标记，保留供应商特有能力。

协议适配层写好了，上层才能安心做路由、降级、计费和灰度。它是 Java 团队做 AI 网关时最值得先投入的一块基础设施。
