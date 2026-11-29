---
title: 【Java AI】Agent 工具结果契约演进深度实战：Schema 版本、向后兼容与灰度迁移
date: 2026-11-29 08:20:00
tags:
  - Java
  - AI
  - Agent
  - Function Calling
  - Spring AI
  - MCP
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】Agent 工具结果契约演进深度实战

## 前言

给 Agent 加一个工具很容易：

```java
@Tool(description = "查询订单状态")
public OrderStatus queryOrder(@ToolParam(description = "订单号") String orderNo) { ... }
```

难的是三个月后：业务要给订单加"是否拆包"、`status` 枚举从 5 个变成 8 个、金额从 `double` 改成带币种的 `Money`、错误时不再返回 `null` 而是抛异常。

你改完代码，单测全绿，上线。然后发现：

- 模型开始把 `status=SHIPPED_PARTIAL` 当成未知状态，回答"您的订单状态异常"；
- 有些租户的旧客户端还在传 `orderId`，新 schema 里叫 `orderNo`，调用直接失败；
- 灰度期间一半请求走旧工具、一半走新工具，评测分数掉了 12 个点，但没人知道是哪一半掉的。

**根因：Agent 的工具契约有三个"客户端"，而其中一个是不会读 changelog 的大模型。**

这篇讲清楚：工具契约到底包含什么、怎么版本化、哪些改动是破坏性的、Java 侧怎么落地兼容层、灰度与评测怎么做。

---

## 一、为什么工具契约比 REST 契约更脆

REST API 的消费者是代码：编译期检查、类型系统、集成测试、SDK 版本号，四道防线。

Agent 工具的消费者有三个：

| 消费者 | 怎么"理解"契约 | 出错表现 |
|---|---|---|
| 大模型 | 每次调用时**现场读** `description` + `inputSchema`，然后自由生成参数 | 不报错，只是"理解偏了"，输出看起来还挺合理 |
| Agent 编排代码 | 强类型绑定（`@Tool` 方法签名） | 编译失败或运行时反序列化失败 |
| 下游系统 | 真实的业务接口 | 参数错误、状态机不匹配 |

第二、三个消费者都好办，问题全在第一个：**模型没有版本概念**。它看到的永远是"当前这一版 schema"，然后用语言先验去填补空白。你改一个字段名，它不会报错，它会按旧语义猜。

更麻烦的是**工具结果会进入上下文被反复引用**。一次格式变化，可能在后续五轮对话里持续污染推理。

---

## 二、工具契约到底包含哪五个面

很多人以为契约就是 `inputSchema`。实际上有五个面，任何一面变化都可能破坏兼容：

| 面 | 内容 | 变化敏感度 |
|---|---|---|
| 工具名 `name` | 模型用它选择工具 | **极高**（改名≈新工具） |
| 描述 `description` | 模型判断"什么时候用我" | 高（软破坏，评测才能发现） |
| 入参 `inputSchema` | 类型、必填、枚举、约束 | 极高 |
| 出参 `outputSchema` | 结构化结果（MCP 2025-06 起支持） | 中（影响后续推理） |
| 错误契约 | 失败怎么表达（`isError`、错误码、可否重试） | 高（决定 Agent 能否自愈） |

大部分团队只维护前三个，出参和错误契约靠"约定"——这正是线上事故的来源。

---

## 三、兼容性规则表（先定规则，再谈版本）

这张表建议直接写进团队规范，Code Review 时逐条对照：

| 变更 | 兼容性 | 说明 |
|---|---|---|
| 新增**可选**参数（有默认值） | ✅ 兼容 | 模型可能不传，服务端必须给默认 |
| 新增**必填**参数 | ❌ 破坏 | 模型不知道要传，必然失败 |
| 参数改名 | ❌ 破坏 | 模型按旧名生成，宽容模式会静默丢参 |
| 类型放宽（int → number/string） | ⚠️ 半兼容 | 模型可能传出奇怪格式，需服务端归一 |
| 类型收窄（string → enum） | ❌ 破坏 | 旧值不再合法 |
| 枚举**新增**取值 | ✅ 兼容（服务端）/ ⚠️ 模型侧 | 模型可能不认识新值，需在 description 里解释 |
| 枚举**删除**取值 | ❌ 破坏 | 历史数据/旧调用会失败 |
| 新增**可选**出参字段 | ✅ 兼容 | 消费方必须忽略未知字段 |
| 出参字段改名/删除 | ❌ 破坏 | 模型引用旧字段名会失效 |
| 修改 `description` 语义 | ⚠️ 软破坏 | 无法静态检测，只能靠评测集回归 |
| 修改错误码含义 | ❌ 破坏 | Agent 的重试策略会错 |
| 工具改名 | ❌ 破坏 | 等价于下线旧工具 + 上线新工具 |

一条经验法则：**只增不改不删**。所有"改"都要拆成"新增 + 灰度 + 下线旧"。

---

## 四、三种版本化策略，怎么选

| 策略 | 做法 | 优点 | 缺点 | 适用 |
|---|---|---|---|---|
| 工具名带版本 | `query_order_v2` | 隔离彻底，可并行灰度 | 工具列表膨胀，模型选择困难 | 破坏性变更、大版本 |
| 字段只增不删 | 同一工具内演进 | 工具列表稳定 | 历史包袱越积越厚 | 绝大多数场景 |
| 能力协商 | MCP `initialize` capabilities + `_meta` | 按客户端能力下发不同 schema | 实现复杂 | 平台型 MCP Server |

推荐组合：

- **默认走"只增不删"**：加字段、加可选参数、扩枚举，永远不删；
- **破坏性变更才起新名字**：`query_order_v2`，旧工具保留 ≥ 2 个发布周期；
- **平台型服务用能力协商**：MCP Server 按客户端声明的版本返回不同 `tools/list`。

---

## 五、Java 落地：把契约变成代码

### 5.1 入参：宽容读取 + 显式别名

模型经常传旧字段名，或者在 JSON 里塞多余字段。**默认不要报错**，而是归一化并打点：

```java
public record QueryOrderArgs(
        @JsonProperty("order_no") String orderNo,
        @JsonProperty("order_id") String legacyOrderId,   // 兼容旧名
        @JsonProperty("include_items") Boolean includeItems
) {
    public String resolvedOrderNo() {
        return orderNo != null ? orderNo : legacyOrderId;
    }
}
```

Jackson 侧配置：

```java
ObjectMapper om = JsonMapper.builder()
        .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)
        .build();
```

同时**必须打指标**：`tool.args.legacy_field_used{tool="query_order"}`。宽容是为了不中断服务，指标是为了让旧调用方限期迁移——没有指标的宽容等于永久背债。

### 5.2 用 Spring AI 注册带版本的工具体

```java
@Component
public class OrderTools {

    @Tool(name = "query_order",
          description = """
              查询订单当前状态与金额。
              适用：用户询问"我的订单到哪了""订单金额多少"。
              不适用：修改地址、申请退款（请用对应工具）。
              注意：status 可能返回 SHIPPED_PARTIAL（部分发货），需向用户说明拆包情况。
              """)
    public OrderView queryOrder(
            @ToolParam(description = "订单号，形如 SO202611290001") String orderNo,
            @ToolParam(description = "是否返回商品明细，默认 false", required = false)
            Boolean includeItems,
            ToolContext ctx) {

        String tenantId = (String) ctx.getContext().get("tenantId");
        return orderService.view(tenantId, orderNo, Boolean.TRUE.equals(includeItems));
    }
}
```

三个细节：

1. **`description` 要写"什么时候用 + 什么时候不用 + 边界值语义"**。模型选错工具，80% 是描述没写清楚，不是模型笨。
2. `@ToolParam(required = false)` 必须与 schema 一致，否则模型会以为必填。
3. `ToolContext` 用来传租户/用户等**不该由模型生成**的参数——这是防越权的第一道闸。

注册：

```java
@Bean
ToolCallbackProvider orderToolProvider(OrderTools tools) {
    return MethodToolCallbackProvider.builder().toolObjects(tools).build();
}
```

### 5.3 出参：结构化 + 稳定字段名

```java
public record OrderView(
        @JsonProperty("order_no") String orderNo,
        @JsonProperty("status") String status,          // 枚举值用字符串，不用 ordinal
        @JsonProperty("status_text") String statusText, // 给模型看的中文
        @JsonProperty("amount") MoneyView amount,
        @JsonProperty("items") List<ItemView> items,    // 可能为 null，schema 标 optional
        @JsonProperty("updated_at") String updatedAt    // ISO-8601 字符串
) {}
```

四条规则：

- **枚举传字符串**，不传序号（模型对 `3` 完全无感）；
- **附一个人类可读的 `status_text`**，让模型不用猜；
- **时间统一 ISO-8601 字符串**，不要时间戳（模型算不明白）；
- **金额别用 `double`**，用 `{amount: "12.30", currency: "CNY"}`。

### 5.4 错误契约：让 Agent 能自愈

工具失败时最糟的做法是抛异常让框架包一层 `"Error: java.lang.NullPointerException"`。模型看到这个只会道歉。

```java
public record ToolError(
        String code,          // ORDER_NOT_FOUND / PERMISSION_DENIED / UPSTREAM_TIMEOUT
        boolean retryable,    // 模型/编排层据此决定是否重试
        String message,       // 给模型看的可操作提示
        Map<String, Object> details
) {
    public static ToolError notFound(String orderNo) {
        return new ToolError("ORDER_NOT_FOUND", false,
                "未找到订单 " + orderNo + "。请向用户确认订单号是否正确，不要重试。",
                Map.of("orderNo", orderNo));
    }

    public static ToolError timeout(String upstream) {
        return new ToolError("UPSTREAM_TIMEOUT", true,
                "查询" + upstream + "超时。可以重试一次；若仍失败，请告知用户稍后再试。",
                Map.of("upstream", upstream));
    }
}
```

关键点：`message` 是**写给模型的操作指令**，不是写给人的错误描述。它要明确"下一步该干什么"（重试 / 换参数 / 直接告知用户）。

Spring AI 侧可以统一包装：

```java
@Around("execution(@Tool * *(..))")
public Object wrapToolError(ProceedingJoinPoint pjp) {
    try {
        return pjp.proceed();
    } catch (ToolBusinessException e) {
        return e.toToolError();          // 返回结构化错误，而不是抛异常
    } catch (Exception e) {
        log.error("tool failed: {}", pjp.getSignature(), e);
        return new ToolError("INTERNAL_ERROR", false,
                "工具内部错误，请不要重试，直接告知用户联系人工。", Map.of());
    }
}
```

---

## 六、MCP 场景：协议层的版本与能力协商

MCP（Model Context Protocol）在 2025-06-18 版本里补上了结构化输出：

```json
{
  "name": "query_order",
  "description": "查询订单状态与金额",
  "inputSchema": {
    "type": "object",
    "properties": {
      "order_no": { "type": "string", "description": "订单号" },
      "include_items": { "type": "boolean", "default": false }
    },
    "required": ["order_no"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "order_no": { "type": "string" },
      "status": { "type": "string", "enum": ["CREATED","PAID","SHIPPED","SHIPPED_PARTIAL","DONE","CANCELLED"] },
      "amount": { "type": "object" }
    },
    "required": ["order_no", "status"]
  }
}
```

调用结果可以带 `structuredContent`（机器消费）与 `content`（模型消费）双份：

```json
{
  "content": [{ "type": "text", "text": "订单 SO202611290001 已部分发货（2/3 件）" }],
  "structuredContent": { "order_no": "SO202611290001", "status": "SHIPPED_PARTIAL" },
  "isError": false
}
```

四个工程要点：

1. **`outputSchema` 是契约的一部分**，客户端应校验 `structuredContent`；不校验就等于没有；
2. **`isError: true` 表示工具执行失败**（业务错误），协议错误用 JSON-RPC error，两者不要混；
3. **`notifications/tools/list_changed`**：工具列表变化时通知客户端刷新缓存。不实现这条，客户端会一直用旧 schema；
4. **能力协商**：`initialize` 时客户端声明 `capabilities.tools.listChanged`，服务端据此决定是否发通知、是否下发 `outputSchema`。

服务端灰度可以用 `_meta` 带版本：

```json
{ "name": "query_order", "_meta": { "version": "2.3.0", "deprecated": false } }
```

客户端据此打点，平台侧就能知道"还有多少调用方在用 2.x"。

---

## 七、CI 里做契约检查（最容易被跳过，但最值钱）

工具 schema 是 JSON Schema，可以做**机器化的兼容性检查**。思路：

1. 把上一发布版本的 `tools/list` 快照存进仓库（`contract/tools-baseline.json`）；
2. CI 里生成本次 schema，跑 diff；
3. 命中"破坏性规则"直接失败。

```java
public final class ToolContractChecker {

    /** 返回破坏性变更列表；空表示兼容 */
    public static List<String> check(JsonNode baseline, JsonNode current) {
        List<String> breaking = new ArrayList<>();
        Set<String> baseNames = names(baseline);
        Set<String> currNames = names(current);

        for (String removed : difference(baseNames, currNames)) {
            breaking.add("工具被删除: " + removed);
        }
        for (String name : intersection(baseNames, currNames)) {
            JsonNode b = find(baseline, name).path("inputSchema");
            JsonNode c = find(current, name).path("inputSchema");

            Set<String> bReq = required(b), cReq = required(c);
            for (String added : difference(bReq, cReq)) {
                breaking.add(name + ": 新增必填参数 " + added);
            }
            for (String field : difference(properties(b), properties(c))) {
                breaking.add(name + ": 删除参数 " + field);
            }
            for (String field : intersection(properties(b), properties(c))) {
                String bt = properties(b).get(field).path("type").asText();
                String ct = properties(c).get(field).path("type").asText();
                if (!bt.equals(ct)) {
                    breaking.add(name + ": 参数 " + field + " 类型 " + bt + " -> " + ct);
                }
                Set<String> bEnum = enumValues(properties(b).get(field));
                Set<String> cEnum = enumValues(properties(c).get(field));
                for (String removed : difference(bEnum, cEnum)) {
                    breaking.add(name + ": 参数 " + field + " 删除枚举值 " + removed);
                }
            }
        }
        return breaking;
    }
}
```

配套两个门禁：

- **破坏性变更必须走"新工具名 + 双跑"流程**，PR 里必须贴迁移计划；
- **`description` 变化必须附评测结果**（工具选择准确率不掉超过阈值）。

第二道门禁是很多人忽略的：description 改动不触发任何编译错误，但会让模型行为漂移。只有评测集能拦住。

---

## 八、灰度与回滚：让新旧契约并存

### 8.1 按租户灰度

```java
public ToolCallback resolve(String tenantId, String toolName) {
    int bucket = Math.floorMod(tenantId.hashCode(), 100);
    boolean useV2 = bucket < rolloutPercent(toolName);   // 配置中心动态调整
    return useV2 ? registry.get(toolName + "_v2") : registry.get(toolName);
}
```

注意：**同一会话内必须粘住版本**。如果第一轮用 v1、第三轮用 v2，模型会看到两套结果结构，推理直接乱。用会话 ID 做哈希，而不是每轮重算。

### 8.2 影子调用

新工具先"只记录不生效"：

```java
if (shadowEnabled(toolName)) {
    CompletableFuture.runAsync(() -> {
        try {
            ToolResult r = v2.invoke(args);
            metrics.compare(toolName, currentResult, r);   // 记录差异
        } catch (Exception e) {
            metrics.shadowFailure(toolName, e);
        }
    }, shadowExecutor);   // 独立线程池 + 严格超时，绝不影响主链路
}
```

影子调用的三个纪律：独立线程池、严格超时、异常绝不外抛。否则"影子"会把主链路拖死。

### 8.3 评测回归（真正的验收标准）

工具契约变更要看四个指标，缺一不可：

| 指标 | 定义 | 阈值建议 |
|---|---|---|
| 工具选择准确率 | 该调用 A 工具时选中 A 的比例 | 不低于基线 -1% |
| 参数正确率 | 必填参数齐全且值合法的比例 | 不低于基线 -2% |
| 无效调用率 | schema 校验失败 / 下游 4xx 的比例 | 不高于基线 +0.5% |
| 任务完成率 | 端到端 golden set 通过率 | 不低于基线 -2% |

golden set 怎么造：从生产 trace 里采样 200~500 条真实请求，人工标注"应该调哪个工具、关键参数是什么"，然后固化成回归集。**没有 golden set 的契约变更就是裸奔。**

---

## 九、六个真实踩坑

1. **枚举加值，模型不认识**：`SHIPPED_PARTIAL` 加进去了，模型在总结时说"状态未知"。修法：在 `description` 里显式列出所有枚举值及中文含义，或在出参里带 `status_text`。
2. **`required=false` 但代码里没给默认值**：模型不传 → 拆箱 NPE → 工具报错。所有可选参数必须有默认值，且用包装类型。
3. **`additionalProperties: true` 导致模型乱塞字段**：schema 越松，模型越"自由发挥"。入参 schema 一律 `additionalProperties: false`（同时服务端宽容读取，两者不矛盾：schema 约束模型，解析兼容旧客户端）。
4. **工具返回超大 JSON**：一个订单返回 300 个字段，直接把上下文吃满。出参要裁剪：只给模型决策需要的字段，明细走二次调用。
5. **错误信息写成技术栈语言**：`"NullPointerException at OrderService.java:88"` 对模型毫无意义。错误 message 必须写成"下一步该做什么"。
6. **改了 description 没跑评测**：这是最隐蔽的。工具选择准确率从 94% 掉到 86%，线上表现是"Agent 变笨了"，但没有任何报警。

---

## 十、面试追问

**Q1：工具契约和 REST API 契约最大的区别？**
REST 的消费者是编译器，契约破坏会在编译/测试期暴露；Agent 工具的消费者是大模型，契约破坏表现为"行为漂移"，不报错、不掉可用性，只掉准确率。所以工具契约必须配**评测集**，而不是只配单测。

**Q2：为什么推荐"工具名不带版本 + 只增不删"？**
工具名是模型选择工具的主要信号，名字带版本会让列表膨胀、语义重复（`query_order` 和 `query_order_v2` 描述几乎一样），模型选择准确率反而下降。只有破坏性变更才值得起新名，并且必须让旧名在过渡期内继续可用。

**Q3：`outputSchema` 有了，还需要 `content` 文本吗？**
需要。`structuredContent` 给客户端代码做校验与渲染，`content` 文本给模型读。两者受众不同：模型对纯 JSON 的理解不如对自然语言 + 关键字段的组合。实践里是"结构化为主、文本为辅"，文本里点出最关键的结论。

**Q4：灰度时怎么保证同一会话不串版本？**
按会话 ID（而不是请求 ID）做哈希分桶，并在会话状态里记录已使用的工具版本；一旦确定就不再变更。跨版本混用会让模型看到不一致的结果结构，是比"全量用旧版"更糟的状态。

**Q5：模型传了不存在的参数，应该报错还是忽略？**
默认忽略并打点。报错会让整轮对话失败，用户体验断崖；忽略 + 指标能让你量化"还有多少调用方在用旧契约"，从而推动迁移。但对**安全相关字段**（租户、用户、权限）必须严格：这些不允许模型生成，只能从 `ToolContext` 注入。

---

## 十一、总结

- 工具契约有五个面：名字、描述、入参、出参、错误；只维护前三个是事故之源；
- 兼容规则一句话：**只增不改不删**，破坏性变更靠"新工具名 + 双跑 + 下线旧版"；
- 错误契约要写给模型看——`code` + `retryable` + 可操作的 `message`，让 Agent 能自愈；
- MCP 侧用 `outputSchema`/`structuredContent` 做机器校验，用 `list_changed` 通知刷新缓存；
- CI 里跑 schema diff 挡住破坏性变更，评测集挡住 description 引起的软破坏；
- 灰度按会话粘版本，影子调用用独立线程池，验收看四个指标。

工具写出来只是开始。**能安全地改工具，才说明这套 Agent 真的上了生产。**
