---
title: 【Java AI】MCP 反向通道深度实战：Sampling、Elicitation、Progress 与 Resources 订阅的 Java 落地
date: 2026-12-05 08:30:00
tags:
  - Java
  - AI
  - MCP
  - Agent
  - Spring AI
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】MCP 反向通道深度实战

## 前言

大多数人对 MCP 的理解停留在"给模型提供 tools"：

```
Client (LLM + Agent)  ──tools/call──▶  Server (你的服务)
                      ◀──result────
```

这个方向是 **Client → Server**。但 MCP 协议里还有一半能力是反过来的：**Server 可以主动向 Client 发请求**。

| 反向能力 | 方向 | 用途 |
|---|---|---|
| `sampling/createMessage` | Server → Client | 让 Client 用自己的模型跑一次补全 |
| `elicitation/create` | Server → Client | 让 Client 弹表单，向用户要结构化输入 |
| `roots/list` | Server → Client | 查询 Client 授权的文件系统根目录 |
| `notifications/progress` | 双向 | 长任务进度 |
| `notifications/message` | Server → Client | 结构化日志 |
| `resources/subscribe` | Client → Server（后由 Server 推送 `resources/updated`） | 资源变更订阅 |

**这半边能力是区分"MCP 玩具"和"MCP 生产系统"的分水岭**：

- 没有 sampling，Server 想用大模型就得自己持有 API Key，成本和权限都卡在服务方；
- 没有 elicitation，工具参数不全时只能返回错误让模型猜，或者用自然语言追问（不可靠）；
- 没有 progress，一个跑 3 分钟的工具在客户端看来就是"卡死"；
- 没有 resources 订阅，知识库更新后客户端只能靠轮询。

站内已有 `mcp-model-context-protocol-java-deep-dive`（协议总览与 tool 落地）、`java-mcp-server-production-deep-practice`（会话、限流、审计）、`java-mcp-tool-supply-chain-security-deep-practice`（工具投毒）、`java-mcp-tool-marketplace-governance-deep-practice`（市场治理）、`java-agent-tool-protocol-mcp-a2a-openapi-deep-practice`（协议选型）。本篇专攻**反向通道与资源订阅**，是前面几篇都没覆盖的一块。

---

## 一、先理清 MCP 的四个原语与能力协商

### 1.1 原语归属

| 原语 | 谁声明 | 谁调用 | 语义 |
|---|---|---|---|
| `tools` | Server | Client | 有副作用的动作 |
| `resources` | Server | Client | 只读数据（文件、记录） |
| `prompts` | Server | Client | 预置提示模板 |
| `sampling` | **Client** | **Server** | 借用客户端模型 |
| `elicitation` | **Client** | **Server** | 向用户要输入 |
| `roots` | **Client** | **Server** | 客户端授权的工作目录 |

注意 `sampling` / `elicitation` / `roots` 是 **Client 在 initialize 时声明自己支持**，Server 才能调用。这就是为什么很多 MCP Server 在 Claude Desktop 上能用 sampling，在自研客户端上不行——**客户端没声明 capability**。

### 1.2 初始化握手

```json
// Client → Server
{
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "roots": { "listChanged": true },
      "sampling": {},
      "elicitation": {}
    },
    "clientInfo": { "name": "my-agent", "version": "1.0.0" }
  }
}
```

如果客户端不声明 `sampling`，Server 调用 `sampling/createMessage` 会得到 `-32601 Method not found`。**Server 必须在启动时检查 `getClientCapabilities()`，而不是假设有**。

---

## 二、Sampling：让 Server 借用客户端的模型

### 2.1 它解决什么问题

典型场景：你写了一个"代码审查 MCP Server"，内部需要一次 LLM 调用来生成审查意见。

- 没有 sampling：Server 自己配 `OPENAI_API_KEY`，成本算你的，模型版本你定，用户的数据也流到你的第三方；
- 有 sampling：Server 发 `sampling/createMessage`，**由客户端用它自己的模型、自己的额度、自己的合规策略**完成调用，结果回传。

对 To B 产品这是刚需：企业客户不愿意把 Key 给你，但愿意让 Agent 调自己的模型网关。

### 2.2 请求结构

```json
{
  "method": "sampling/createMessage",
  "params": {
    "messages": [
      {
        "role": "user",
        "content": { "type": "text", "text": "审查这段代码：..." }
      }
    ],
    "modelPreferences": {
      "hints": [{ "name": "claude-3-5-sonnet" }],
      "costPriority": 0.3,
      "speedPriority": 0.5,
      "intelligencePriority": 0.8
    },
    "systemPrompt": "你是资深 Java 代码审查员",
    "includeContext": "none",
    "maxTokens": 1024,
    "temperature": 0.2,
    "stopSequences": ["</review>"]
  }
}
```

几个容易忽略的点：

1. **`modelPreferences` 是"偏好"不是"指定"**。客户端可以完全忽略，选自己的默认模型。`hints` 里的名字是模糊匹配（子串、别名），不是精确 ID。
2. **`includeContext`** 控制是否把对话上下文带给 Server：`none` / `thisServer` / `allServers`。默认 `none`，因为把别的 Server 的上下文透传给这个 Server 是隐私风险。
3. **`maxTokens` 是硬上限**，客户端必须遵守；但它不保证"一定给你这么多"。
4. **返回结果里带 `model` 字段**，Server 应该记录实际用的模型，用于审计和成本归因——因为客户端可能选了完全不同的模型。

### 2.3 Java 侧：Server 发起 sampling

MCP Java SDK（`io.modelcontextprotocol.sdk:mcp`，0.11+）里，Server 通过 `McpSyncServerExchange` 发起反向请求。

```java
import io.modelcontextprotocol.server.McpServer;
import io.modelcontextprotocol.server.McpSyncServerExchange;
import io.modelcontextprotocol.spec.McpSchema.*;

public class ReviewServer {

    public McpSyncServer build() {
        return McpServer.sync(transportProvider)
            .serverInfo("code-review", "1.0.0")
            .capabilities(ServerCapabilities.builder()
                .tools(true)
                .build())
            .tools(Tool.builder()
                .name("review_java")
                .description("审查一段 Java 代码，返回问题清单")
                .inputSchema("""
                    {"type":"object",
                     "properties":{"code":{"type":"string"}},
                     "required":["code"]}
                    """)
                .build(), (exchange, request) -> {

                    // ① 先确认客户端支持 sampling，否则降级
                    ClientCapabilities caps = exchange.getClientCapabilities();
                    if (caps == null || caps.sampling() == null) {
                        return CallToolResult.builder()
                            .isError(true)
                            .addTextContent("客户端未声明 sampling 能力，无法生成审查意见")
                            .build();
                    }

                    String code = (String) request.arguments().get("code");

                    // ② 组装 sampling 请求
                    CreateMessageRequest msg = CreateMessageRequest.builder()
                        .messages(java.util.List.of(
                            new SamplingMessage(Role.USER,
                                new TextContent("审查以下代码，指出并发与资源泄漏问题：\n" + code))))
                        .systemPrompt("你是资深 Java 代码审查员，只输出问题清单，每条一行")
                        .maxTokens(1024)
                        .temperature(0.2)
                        .modelPreferences(ModelPreferences.builder()
                            .intelligencePriority(0.8)
                            .speedPriority(0.5)
                            .costPriority(0.3)
                            .build())
                        .build();

                    // ③ 阻塞等待客户端返回（同步 API，内部有超时）
                    CreateMessageResult result = exchange.createMessage(msg);

                    // ④ 记录实际使用的模型：审计与成本归因靠它
                    log.info("sampling used model={}, tokens={}/{}",
                        result.model(),
                        result.usage() == null ? -1 : result.usage().inputTokens(),
                        result.usage() == null ? -1 : result.usage().outputTokens());

                    String text = result.content() instanceof TextContent t ? t.text() : "";
                    return CallToolResult.builder().addTextContent(text).build();
                })
            .build();
    }
}
```

### 2.4 客户端侧：处理反向请求

客户端必须实现 handler，否则 Server 会等到超时：

```java
McpClient.sync(transport)
    .clientInfo(new Implementation("my-agent", "1.0.0"))
    .capabilities(ClientCapabilities.builder()
        .sampling()
        .elicitation()
        .roots(true)
        .build())
    .sampling(request -> {
        // 关键决策点：是否要人工审批？
        if (requiresHumanApproval(request)) {
            return CreateMessageResult.builder()
                .role(Role.ASSISTANT)
                .content(new TextContent("用户拒绝本次模型调用"))
                .model("none")
                .stopReason("refusal")
                .build();
        }
        // 转给自己后端的模型网关（带租户配额、内容审核、日志）
        LlmResponse resp = llmGateway.complete(
            toPrompt(request.messages()),
            request.maxTokens(),
            request.temperature());
        return CreateMessageResult.builder()
            .role(Role.ASSISTANT)
            .content(new TextContent(resp.text()))
            .model(resp.model())
            .usage(new Usage(resp.inputTokens(), resp.outputTokens()))
            .stopReason(resp.finishReason())
            .build();
    })
    .build();
```

### 2.5 安全边界（很重要）

Sampling 打开了"Server 消耗 Client 模型额度"的通道，必须防：

| 风险 | 防护 |
|---|---|
| 恶意 Server 无限调用刷爆额度 | 按 Server 维度设 QPS/Token 预算，超限直接拒绝 |
| Server 塞入提示注入内容 | 在 Client 侧对 `messages` 做内容检测，高危直接拒 |
| 数据外泄给第三方 Server | `includeContext: none` 强制；敏感租户直接禁用 sampling |
| 递归：Server 的 sampling 结果又触发 Server | 调用链打标，同一 trace 内 sampling 深度 ≤ 2 |
| 成本不可归因 | 记录 `model` + usage + serverId，进成本账本 |

一句话：**Sampling 等于把模型调用权借出去，必须按"对外付费 API"的规格做治理**。

---

## 三、Elicitation：向用户要结构化输入

### 3.1 为什么不用自然语言追问

工具参数缺失时，两种做法：

```
方案 A（自然语言）：工具返回 "请告诉我订单号"
  → 模型把这句话转述给用户 → 用户回答 → 模型再拼参数 → 重试
  → 3 轮对话，参数格式还可能错
```

```
方案 B（elicitation）：Server 发 elicitation/create，带 JSON Schema
  → 客户端渲染表单 → 用户填写 → 结构化返回
  → 1 轮，类型安全
```

Elicitation 是 **MCP 2025-06-18 引入的**，专门解决"缺参数/需确认"。

### 3.2 请求与响应

```json
// Server → Client
{
  "method": "elicitation/create",
  "params": {
    "message": "执行退款需要确认以下信息",
    "requestedSchema": {
      "type": "object",
      "properties": {
        "orderId":   { "type": "string", "title": "订单号", "pattern": "^[0-9]{12}$" },
        "amount":    { "type": "number", "title": "退款金额", "minimum": 0 },
        "reason":    { "type": "string", "enum": ["质量问题","七天无理由","其他"], "title": "原因" }
      },
      "required": ["orderId", "amount", "reason"]
    }
  }
}
```

```json
// Client → Server
{
  "result": {
    "action": "accept",
    "content": { "orderId": "202612050001", "amount": 199.0, "reason": "质量问题" }
  }
}
```

三个 action：

| action | 含义 | Server 应做什么 |
|---|---|---|
| `accept` | 用户提交了 | 校验 content（**不要信客户端校验**），继续执行 |
| `decline` | 用户明确拒绝 | 终止操作，返回"已取消"给模型 |
| `cancel` | 用户关掉了弹窗 | 同 decline，但可提示"可稍后重试" |

### 3.3 Schema 的限制

`requestedSchema` **只支持扁平对象 + 原始类型**（string / number / integer / boolean / enum），不支持嵌套对象、数组、`$ref`。这是刻意的：客户端要能用简单表单渲染。

如果确实需要复杂结构，做法是**分步 elicitation**：

```
第 1 次：要 orderId
第 2 次：要 amount + reason
```

每步不超过 3~5 个字段，用户体验最好。

### 3.4 Java 实现

```java
.tools(Tool.builder()
    .name("refund")
    .description("发起退款；缺少参数时会向用户确认")
    .inputSchema("""
        {"type":"object","properties":{
          "orderId":{"type":"string"},
          "amount":{"type":"number"},
          "reason":{"type":"string"}}}
        """)
    .build(), (exchange, request) -> {

        Map<String, Object> args = new HashMap<>(request.arguments());

        // 缺参数 → 发起 elicitation
        if (args.get("orderId") == null || args.get("amount") == null) {
            ElicitRequest elicit = ElicitRequest.builder()
                .message("请确认退款信息")
                .requestedSchema(/* 上面的 JSON Schema */)
                .build();

            ElicitResult r = exchange.createElicitation(elicit);

            if (r.action() != ElicitAction.ACCEPT) {
                return CallToolResult.builder()
                    .addTextContent("用户取消了退款操作")
                    .build();
            }
            args.putAll(r.content());

            // 服务端二次校验：金额、订单归属、幂等键
            validateRefund(args);
        }

        RefundResult rr = refundService.refund(
            (String) args.get("orderId"),
            new BigDecimal(args.get("amount").toString()),
            (String) args.get("reason"),
            idempotencyKey(exchange));   // 幂等键来自 session + 参数哈希

        return CallToolResult.builder()
            .addTextContent("退款已受理，流水号 " + rr.txnId())
            .build();
    })
```

### 3.5 三个坑

1. **不要用 elicitation 收集敏感信息**（密码、身份证、卡号）。规范明确说它是给"非敏感结构化输入"用的；敏感信息应走 OAuth/独立授权页。
2. **超时**：用户可能一直不响应。必须设 `timeout`（比如 120s），超时按 `cancel` 处理，**默认拒绝而不是默认通过**。
3. **不能替代权限校验**：用户点了"同意"不代表他有权限退款。`accept` 之后仍要走服务端的 RBAC/额度校验。

---

## 四、Progress：让长任务不再"卡死"

### 4.1 机制

Client 在请求里带 `progressToken`，Server 在执行过程中发 `notifications/progress`：

```json
// Client 请求
{ "method": "tools/call",
  "params": { "name": "index_repo", "arguments": {...}, "_meta": { "progressToken": "p-123" } } }
```

```json
// Server 通知（多次）
{ "method": "notifications/progress",
  "params": { "progressToken": "p-123", "progress": 35, "total": 100, "message": "已索引 350/1000 个文件" } }
```

`progress`/`total` 是**数值**，`message` 可选。`total` 未知时可以省略，只报 `progress` 递增。

### 4.2 Java 侧

```java
.tools(Tool.builder().name("index_repo")...build(), (exchange, request) -> {
    String token = exchange.progressToken();   // 由客户端请求带入，可能为 null
    List<Path> files = walkRepo();
    for (int i = 0; i < files.size(); i++) {
        index(files.get(i));
        if (token != null && i % 10 == 0) {
            exchange.progress(token, i, files.size(),
                "已索引 " + (i + 1) + "/" + files.size());
        }
    }
    return CallToolResult.builder().addTextContent("索引完成").build();
})
```

### 4.3 生产注意

- **进度通知不是确认机制**：客户端可能丢弃、可能不展示，不能把业务逻辑挂在"进度被消费"上；
- **发送频率要控制**：每个文件发一次会把传输层打满，按 1%~5% 或每 100ms 节流；
- **stdio 传输下通知会占用同一条管道**，长任务高频进度会阻塞 tool 结果返回，建议 ≤ 10 次/秒。

---

## 五、Resources 与订阅：从轮询到推送

### 5.1 三种资源形态

| 形态 | 声明 | 例子 |
|---|---|---|
| 具体资源 | `resources/list` 返回固定列表 | `file:///docs/a.md` |
| 资源模板 | `resourceTemplates` + URI Template | `db://orders/{id}` |
| 动态资源 | Server 端按 URI 解析 | `git://repo/HEAD/src/Main.java` |

```java
.resources((exchange, req) -> List.of(
    new Resource("file:///docs/arch.md", "架构文档", "text/markdown", null),
    new Resource("db://schema/public", "表结构", "application/json", null)))
.resourceTemplates(List.of(
    new ResourceTemplate("db://orders/{id}", "订单详情", "application/json")))
.resourceTemplateReadHandler((exchange, req) -> {
    String id = req.uri().getPath().substring(1);   // 解析 {id}
    return new ReadResourceResult(List.of(
        new TextResourceContents(req.uri().toString(), "application/json",
            orderRepo.findAsJson(id))));
})
```

### 5.2 订阅机制

```json
// Client → Server
{ "method": "resources/subscribe", "params": { "uri": "file:///docs/arch.md" } }

// 之后内容变了，Server 主动推
{ "method": "notifications/resources/updated", "params": { "uri": "file:///docs/arch.md" } }
```

**注意：`resources/updated` 只是"变了"的通知，不带内容**。客户端收到后要再发 `resources/read` 拉取。这是刻意设计——避免大文件重复推送。

### 5.3 Java 侧推送

```java
// 变更时（例如文件监听、DB CDC、配置刷新）
public void onDocChanged(String uri) {
    server.loggingNotification(LoggingMessageNotification.builder()
        .level(LoggingLevel.INFO)
        .logger("resource-watcher")
        .data("资源已更新: " + uri)
        .build());

    server.resourceUpdated(uri);   // 推 notifications/resources/updated
}
```

### 5.4 RAG 场景怎么用

把知识库文档暴露成 Resources 比"全靠 tool 检索"更适合：

- **Resources**：Agent 需要"看原文/引用"时用，客户端可以把它放进上下文并显示来源；
- **Tools**：Agent 需要"搜索/过滤"时用；
- **订阅**：文档更新后 Agent 的上下文缓存可以失效，不用重启会话。

三者配合，才能做到"引用可追溯 + 内容可刷新"。

---

## 六、Roots：把 Server 关进笼子

`roots/list` 让 Server 知道"客户端允许我访问哪些目录"：

```json
{ "method": "roots/list" }
→ { "roots": [ { "uri": "file:///workspace/project", "name": "project" } ] }
```

Server 的 `file://` 资源读取**必须校验 URI 是否落在 roots 内**：

```java
private Path resolveSafe(String uri) {
    Path p = Path.of(URI.create(uri)).toRealPath();
    for (Root root : exchange.listRoots().roots()) {
        Path allowed = Path.of(URI.create(root.uri())).toRealPath();
        if (p.startsWith(allowed)) return p;
    }
    throw new SecurityException("路径不在授权 roots 内: " + uri);
}
```

**不做这个校验，等于把整个文件系统交给 Server**。`../` 穿越、符号链接、`file://` 编码绕过都要靠 `toRealPath()` + `startsWith` 兜住。

---

## 七、反向通道的治理清单

| 维度 | 措施 |
|---|---|
| 能力检测 | 启动时读 `clientCapabilities`，缺失则降级而不是报错 |
| 超时 | sampling 60s、elicitation 120s、roots 5s，全部显式设置 |
| 限额 | 每 session 的 sampling 次数/Token 上限；elicitation 次数上限（防弹窗轰炸） |
| 审批 | 高风险工具首次调用、超出金额阈值的 elicitation，强制人工确认 |
| 审计 | 记录 `serverId + method + model + tokens + action + latency`，可回溯 |
| 幂等 | elicitation 后重试的工具必须带幂等键，防用户重复提交 |
| 递归防护 | sampling 深度 ≤ 2，同一 trace 内 elicitation ≤ 3 |
| 敏感信息 | elicitation 禁止收集密码/证件号；sampling 强制 `includeContext: none` |

---

## 八、五个面试追问

**Q1：MCP 的 sampling 和 Server 自己调模型有什么区别？**

Sampling 把"用哪个模型、花谁的额度、走什么合规策略"交给客户端，Server 不持有 Key；代价是 Server 失去对模型的控制，且必须处理客户端不支持/拒绝的情况。适合 To B 多租户产品。

**Q2：elicitation 能不能替代 function calling 的参数校验？**

不能。Function calling 是"模型生成参数"，elicitation 是"向用户要参数"。正确顺序是：模型生成 → 服务端校验 → 缺失/高风险时 elicitation 补充或确认。三者是串联关系。

**Q3：`resources/updated` 为什么不直接带内容？**

避免大资源重复传输和订阅风暴。通知只是失效信号，客户端按需 `read`。这也让 Server 不必为每个订阅者维护内容快照。

**Q4：Client 不声明 sampling capability，Server 怎么办？**

必须降级：返回明确的错误或走备用路径（如服务端自建模型），**不能假设能力存在**。生产上要在 Server 启动时探测并记录指标。

**Q5：roots 能防住路径穿越吗？**

roots 只提供"授权范围"，防穿越要靠 Server 自己：`toRealPath()` 解析符号链接后 `startsWith(allowedRoot)`，并拒绝 `..`、编码变体、Windows 盘符等。

---

## 总结

- MCP 的反向通道（sampling / elicitation / roots）由**客户端声明能力**，Server 必须检测后使用；
- Sampling 是"借模型"，核心是成本归属与内容安全，不是技术难点；
- Elicitation 用扁平 JSON Schema 换结构化输入，**不能收集敏感信息，也不能替代权限校验**；
- Progress / logging 通知要节流，stdio 下尤其注意别堵住结果返回；
- Resources 订阅是"失效通知 + 按需拉取"，和 RAG 的引用溯源天然契合；
- 反向通道把 Server 从"被动工具"变成"主动协作者"，但也把攻击面放大了一倍，治理清单必须前置。
