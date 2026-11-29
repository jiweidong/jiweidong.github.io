---
title: 【Spring 实战】统一错误响应契约深度实战：RFC 9457 ProblemDetail、错误码体系与跨端兼容
date: 2026-11-29 08:10:00
tags:
  - Java
  - Spring Boot
  - RFC 9457
  - API 设计
  - 错误处理
categories:
  - Spring
author: 东哥
---

# 【Spring 实战】统一错误响应契约深度实战

## 前言

几乎每个 Java 团队都写过这样的类：

```java
public class Result<T> {
    private int code;
    private String message;
    private T data;
    private long timestamp;
}
```

然后围绕它长出一整套土规范：`code=0` 成功、`code=1001` 参数错误、`code=5000` 系统异常……三年后回头看，这套"标准"带来的是：

- 网关、SDK、前端各维护一份错误码字典，永远对不齐；
- HTTP 状态码全是 200，监控、告警、链路追踪全部失效；
- 第三方接入方问你"错误响应的 schema 在哪"，你只能发一份 Word；
- 国际化（i18n）无处安放，中文 message 直接写死在代码里。

2023 年 7 月，IETF 发布 **RFC 9457（Problem Details for HTTP APIs）**，正式取代 RFC 7807，给了错误响应一个标准结构。Spring Framework 6.0 起内置 `ProblemDetail`，Spring Boot 3 只需一行配置即可启用。

这篇讲清楚：标准长什么样、Spring 里怎么落地、错误码体系怎么和它结合、跨端与版本演进怎么不翻车。

> 与站内《Spring Boot 全局异常处理：从 @ControllerAdvice 到源码原理》一篇的分工：那篇讲**异常如何被捕获与分派**，本篇讲**捕获之后返回什么**——响应契约本身。

---

## 一、RFC 9457 到底规定了什么

### 1.1 五个标准成员

```json
{
  "type": "https://errors.example.com/order/stock-insufficient",
  "title": "库存不足",
  "status": 409,
  "detail": "商品 SKU-10086 当前可售 2 件，请求 5 件",
  "instance": "/orders/8f3c2a1e",
  "code": "ORDER_STOCK_INSUFFICIENT",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "errors": [
    { "field": "quantity", "rejectedValue": 5, "reason": "maxAvailable=2" }
  ]
}
```

| 成员 | 类型 | 语义 | 常见误用 |
|---|---|---|---|
| `type` | URI 引用 | **机器可读**的错误类型标识，稳定的"错误码" | 写成 `about:blank` 却指望它能区分错误 |
| `title` | string | 该类型错误的**简短人类可读摘要**，同类错误应相同 | 把具体参数塞进 title |
| `status` | number | 建议的 HTTP 状态码，仅作提示 | 与真实响应状态不一致 |
| `detail` | string | **本次**发生的具体说明，面向能看懂的人 | 直接输出堆栈/SQL |
| `instance` | URI 引用 | 本次问题的实例标识（常放 traceId 或资源路径） | 放一个自增 ID 却无法回溯 |

关键点：**`type` 是契约的核心**。RFC 明确建议它是个能解析出文档的 URI（dereferenceable），但不强制；缺省时视为 `about:blank`，含义是"没有更具体的类型，看 status 就够了"。

其余字段都是**扩展成员（extension members）**，可以自由加，但不要和标准成员重名。这就是 `code`、`traceId`、`errors` 的合法位置——不用再 invent 一层 `Result` 包裹。

### 1.2 媒体类型

```
Content-Type: application/problem+json
```

这是 RFC 的硬要求之一。它的价值在于**可协商**：客户端可以 `Accept: application/problem+json, application/json`，网关可以只对 problem+json 做统一改写，监控可以按 Content-Type 单独统计错误率。

### 1.3 RFC 9457 相对 7807 改了什么

| 变化 | 说明 |
|---|---|
| 明确 `type` 为 URI **reference** | 7807 时代很多人以为必须是可访问 URL，9457 澄清了 |
| 明确缺省语义 | 无 `type` 等价于 `about:blank`，且此时 `title` 应等于状态码的 reason phrase |
| 扩展成员规则更清晰 | 允许任意扩展，但不得与标准成员冲突 |
| 注册表与安全考量 | 新增 IANA 注册表说明；强调**不要把敏感信息放进 detail** |

对我们最有用的其实是最后一条：**detail 是给外部看的**，内部细节必须留在日志里。

---

## 二、Spring 6 / Boot 3 的原生支持

### 2.1 最小可用：一个 @ExceptionHandler

```java
@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(OrderStockException.class)
    public ProblemDetail handleStock(OrderStockException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.CONFLICT, ex.getMessage());
        pd.setTitle("库存不足");
        pd.setType(URI.create("https://errors.example.com/order/stock-insufficient"));
        pd.setInstance(URI.create("/orders/" + ex.getOrderId()));
        pd.setProperty("code", "ORDER_STOCK_INSUFFICIENT");
        pd.setProperty("traceId", MDC.get("traceId"));
        return pd;
    }
}
```

`ProblemDetail.forStatusAndDetail(status, detail)` 会顺带把 `title` 设为该状态的 reason phrase（英文），所以中文场景要显式 `setTitle`。

返回值是 `ProblemDetail` 时，Spring MVC 会自动设置 `Content-Type: application/problem+json`。**不需要**再包 `ResponseEntity`——除非你要自定义 header。

### 2.2 一行配置接管框架内置异常

Spring MVC 自己会抛一堆异常：`MethodArgumentNotValidException`、`HttpRequestMethodNotSupportedException`、`NoResourceFoundException`……默认它们返回的是空 body + 状态码，或者 Boot 的 `/error` 白页。

```yaml
spring:
  mvc:
    problemdetails:
      enabled: true
  webflux:
    problemdetails:
      enabled: true
```

开启后，Boot 注册 `ProblemDetailsExceptionHandler`（继承 `ResponseEntityExceptionHandler`），把这些内置异常统一转成 `ProblemDetail`。此时你的 `@RestControllerAdvice` 只需要处理**业务异常**，不用再逐个 override 框架异常。

一个常见坑：`problemdetails.enabled=true` 与自定义 `@ExceptionHandler(Exception.class)` 同时存在时，**你的 handler 优先级更高**（`@ControllerAdvice` 先于 `HandlerExceptionResolver` 的内置实现），一不小心就把标准结构又盖回 `Result` 了。要么别写兜底 `Exception.class`，要么在兜底里也返回 `ProblemDetail`。

### 2.3 参数校验错误的正确形态

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
    ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST, "请求参数校验失败");
    pd.setTitle("参数错误");
    pd.setType(URI.create("https://errors.example.com/common/validation-failed"));
    pd.setProperty("code", "COMMON_VALIDATION_FAILED");

    List<Map<String, Object>> errors = ex.getBindingResult().getFieldErrors().stream()
            .map(fe -> Map.<String, Object>of(
                    "field", fe.getField(),
                    "rejectedValue", fe.getRejectedValue() == null ? "" : fe.getRejectedValue(),
                    "reason", fe.getDefaultMessage()))
            .toList();
    pd.setProperty("errors", errors);
    return pd;
}
```

三个细节：

1. `@RequestBody` 校验失败抛 `MethodArgumentNotValidException`；`@Validated` 在类上校验方法参数抛 `ConstraintViolationException`；表单绑定失败抛 `BindException`。三者要分别处理，别只写一个。
2. `getRejectedValue()` 可能为 `null`，直接 `Map.of` 会 NPE。
3. **不要**把 `BindingResult` 的 `toString()` 塞进 detail——里面可能带内部类名。

### 2.4 状态码与业务码的双轨制

这是最容易吵起来的设计。我的建议：

| 层 | 载体 | 谁消费 | 稳定性要求 |
|---|---|---|---|
| HTTP 状态码 | 响应行 | 网关、监控、通用 HTTP 客户端、重试逻辑 | 极高（语义不能变） |
| 错误类型 `type` | URI | 服务端/客户端代码分支 | 高（改了就是不兼容） |
| 短码 `code` | 扩展成员 | 前端提示映射、埋点、客服知识库 | 高 |
| `detail` | 扩展成员 | 人 | 低（随时可改） |

`status` 的分配原则（不要自创）：

- `400` 请求本身有问题（格式、校验、缺参）；
- `401` 未认证；`403` 已认证但无权限；
- `404` 资源不存在（**也用于"无权访问且不想暴露存在性"**）；
- `409` 状态冲突（库存不足、幂等键冲突、版本冲突）；
- `422` 语义校验失败（格式对但业务规则不满足）；
- `429` 限流；
- `500` 服务端 bug；`503` 依赖不可用/过载；`504` 上游超时。

业务错误**不要**一律 200 + `code`。那会让所有中间件失去判断能力：Nginx 的 `proxy_next_upstream`、客户端的重试、Prometheus 的 5xx 率、链路追踪的错误标记，全部失效。

---

## 三、国际化与文案分层

`title` 和 `detail` 是给人看的，就必须支持多语言。做法：

```java
@ExceptionHandler(OrderStockException.class)
public ProblemDetail handleStock(OrderStockException ex, Locale locale) {
    String title  = messages.getMessage("error.stock.title", null, locale);
    String detail = messages.getMessage("error.stock.detail",
            new Object[]{ex.getSku(), ex.getAvailable(), ex.getRequested()}, locale);

    ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, detail);
    pd.setTitle(title);
    pd.setType(URI.create("https://errors.example.com/order/stock-insufficient"));
    pd.setProperty("code", "ORDER_STOCK_INSUFFICIENT");
    return pd;
}
```

`messages` 是 `MessageSource`。配套的 `messages_zh_CN.properties` / `messages_en.properties`：

```properties
error.stock.title=库存不足
error.stock.detail=商品 {0} 当前可售 {1} 件，请求 {2} 件
```

三个原则：

1. **`type` 和 `code` 不翻译**，它们是机器标识；
2. `detail` 里可以带参数，但不要带内部标识（数据库主键、内部服务名）；
3. 面向终端用户的文案与面向开发者的文案分开：用户看 `title`，开发者看 `detail` + `traceId` 查日志。

---

## 四、安全：错误响应是最容易被忽视的泄露面

一份错误的错误响应能泄露什么？

| 泄露内容 | 典型来源 | 后果 |
|---|---|---|
| 堆栈 + 类名 + 框架版本 | `e.printStackTrace()` 塞进 message | 攻击者据此找已知漏洞 |
| SQL 片段 | MyBatis/JPA 异常 message | 表结构、字段名泄露 |
| 内网地址 | 连接超时异常 message（含 IP:port） | 内网拓扑泄露 |
| 是否存在 | 登录/查手机号返回不同错误 | 用户枚举 |
| 业务规则细节 | 风控拒绝原因写太细 | 被逆向刷单 |

落地规则：

```java
@ExceptionHandler(Exception.class)
public ProblemDetail handleUnknown(Exception ex, HttpServletRequest req) {
    String traceId = MDC.get("traceId");
    // 完整堆栈只进日志，且带上 traceId 便于关联
    log.error("unhandled exception, traceId={}, uri={}", traceId, req.getRequestURI(), ex);

    ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR,
            "服务暂时不可用，请稍后重试（traceId: " + traceId + "）");
    pd.setTitle("服务器内部错误");
    pd.setType(URI.create("https://errors.example.com/common/internal-error"));
    pd.setProperty("code", "COMMON_INTERNAL_ERROR");
    pd.setProperty("traceId", traceId);
    return pd;
}
```

注意 `detail` 里只放 `traceId`，不放异常类名。用户拿 traceId 找客服，工程师拿 traceId 查日志——**响应与日志通过 ID 关联，而不是通过内容泄露**。

---

## 五、WebFlux 场景的差异

WebFlux 里 `@RestControllerAdvice` 依然有效，但有几个不同：

1. `ProblemDetail` 同样支持，`Content-Type` 一样是 `application/problem+json`；
2. 响应式签名要返回 `Mono<ProblemDetail>` 或 `Mono<ResponseEntity<ProblemDetail>>`；
3. **过滤器里抛的异常不会进 `@ControllerAdvice`**（它在 WebHandler 之外），需要 `ErrorWebExceptionHandler`；
4. `ResponseStatusException` 在 Spring 6 里默认就渲染成 `ProblemDetail`，不需要额外处理；
5. 校验失败是 `WebExchangeBindException`（`MethodArgumentNotValidException` 的 WebFlux 版本）。

```java
@Component
@Order(-2)   // 高于 DefaultErrorWebExceptionHandler
public class GlobalWebExceptionHandler implements ErrorWebExceptionHandler {

    @Override
    public Mono<Void> handle(ServerWebExchange exchange, Throwable ex) {
        ProblemDetail pd = (ex instanceof ResponseStatusException rse)
                ? ProblemDetail.forStatusAndDetail(rse.getStatusCode(), rse.getReason())
                : ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "服务异常");
        pd.setProperty("traceId", exchange.getAttribute("traceId"));

        exchange.getResponse().setStatusCode(HttpStatus.valueOf(pd.getStatus()));
        exchange.getResponse().getHeaders().setContentType(MediaType.APPLICATION_PROBLEM_JSON);
        return exchange.getResponse().writeWith(Mono.just(
                exchange.getResponse().bufferFactory()
                        .wrap(objectMapper.writeValueAsBytes(pd))));
    }
}
```

`@Order(-2)` 这个值是关键：`DefaultErrorWebExceptionHandler` 是 `-1`，必须比它更靠前才能接管。

---

## 六、跨端：网关、客户端、前端怎么消费

### 6.1 网关层

- Nginx / Spring Cloud Gateway 要**透传** `Content-Type: application/problem+json`，不要在错误页里改写 body；
- 网关自身的错误（上游连不上、超时）也应返回同结构，否则客户端要处理两套格式；
- 注意 `proxy_intercept_errors` 会把后端 4xx/5xx 替换成 Nginx 错误页，**关掉它**或让错误页也输出 problem+json。

### 6.2 Java 客户端

```java
// Spring 6.1+：RestClient 的 onStatus 里直接反序列化
ProblemDetail pd = restClient.get()
        .uri("/orders/{id}", id)
        .retrieve()
        .onStatus(HttpStatusCode::isError, (req, res) -> {
            ProblemDetail problem = res.getBody().readValue(ProblemDetail.class);
            throw new DownstreamException(problem.getStatus(),
                    String.valueOf(problem.getProperties().get("code")),
                    problem.getDetail(),
                    String.valueOf(problem.getProperties().get("traceId")));
        })
        .body(Order.class);
```

Feign 侧用 `ErrorDecoder`：

```java
public class ProblemDetailErrorDecoder implements ErrorDecoder {
    private final ObjectMapper mapper = new ObjectMapper();

    @Override
    public Exception decode(String methodKey, Response response) {
        try (InputStream is = response.body().asInputStream()) {
            ProblemDetail pd = mapper.readValue(is, ProblemDetail.class);
            return new DownstreamException(response.status(),
                    (String) pd.getProperties().get("code"), pd.getDetail(),
                    (String) pd.getProperties().get("traceId"));
        } catch (IOException e) {
            return new DownstreamException(response.status(), "DOWNSTREAM_UNKNOWN",
                    "下游返回了非标准错误响应", null);
        }
    }
}
```

注意：必须**宽容解析**。下游可能是旧版本、可能是网关返回的 HTML，`readValue` 失败时要降级，而不是让整个调用链抛 `JsonParseException`。

### 6.3 前端

```javascript
async function request(url, options) {
  const res = await fetch(url, options);
  if (res.ok) return res.json();

  const ct = res.headers.get('content-type') || '';
  const body = ct.includes('application/problem+json')
      ? await res.json()
      : { title: '请求失败', detail: `HTTP ${res.status}`, code: 'UNKNOWN' };

  // 1) 优先用 code 做提示映射（可翻译、可埋点）
  // 2) 没有映射时退回 detail
  // 3) traceId 展示在"复制错误信息"按钮里，便于报障
  throw new ApiError(body.code, body.detail || body.title, body.traceId, res.status);
}
```

关键点：**用 `Content-Type` 判断而不是猜 body 结构**。这正是标准媒体类型的价值。

---

## 七、兼容与演进：老接口怎么迁

现实中不可能一次性把所有接口改成 problem+json。三步走：

**阶段 1：双写不双改**
在 `Accept` 含 `application/problem+json` 时返回新格式，否则返回老的 `Result`。用 `ContentNegotiation` 或一个 `ResponseBodyAdvice` 实现，业务代码不动。

**阶段 2：新接口只用新格式**
新增的 `/v2/**` 全部标准格式，老接口冻结。文档标注弃用时间。

**阶段 3：老接口切换 + 观察**
按客户端 UA/版本灰度，监控两件事：JSON 解析失败率、前端错误提示兜底率。都平稳后下线旧格式。

契约演进的兼容规则表（写进团队规范）：

| 变更 | 兼容性 | 说明 |
|---|---|---|
| 新增扩展成员 | ✅ 兼容 | 客户端必须忽略未知字段 |
| 新增 `type` 取值 | ✅ 兼容 | 客户端要有 default 分支 |
| 修改 `detail` 文案 | ⚠️ 软兼容 | 有 UI 直接展示 detail 的会变 |
| 修改 `type` URI | ❌ 不兼容 | 等价于改错误码 |
| 修改 `status` | ❌ 不兼容 | 重试/熔断逻辑会错 |
| 删除扩展成员 | ❌ 不兼容 | 需先标记 deprecated 并观察调用 |
| 收窄 `code` 取值范围 | ❌ 不兼容 | 等价于删除 |

---

## 八、OpenAPI 与测试

```java
@Operation(summary = "创建订单")
@ApiResponses({
    @ApiResponse(responseCode = "201", description = "创建成功"),
    @ApiResponse(responseCode = "409", description = "库存不足",
        content = @Content(mediaType = "application/problem+json",
                           schema = @Schema(implementation = ProblemDetail.class)))
})
```

springdoc 会生成对应 schema。但 `ProblemDetail` 的扩展成员（`code`、`traceId`）不会被自动描述，建议自定义一个 `OrderProblemDetail extends ProblemDetail` 或直接在文档里挂 example。

测试用 MockMvc：

```java
mockMvc.perform(post("/orders").contentType(APPLICATION_JSON).content(body))
       .andExpect(status().isConflict())
       .andExpect(content().contentTypeCompatibleWith("application/problem+json"))
       .andExpect(jsonPath("$.type").value("https://errors.example.com/order/stock-insufficient"))
       .andExpect(jsonPath("$.code").value("ORDER_STOCK_INSUFFICIENT"))
       .andExpect(jsonPath("$.instance").exists())
       .andExpect(jsonPath("$.traceId").isNotEmpty());
```

再加一条**契约测试**：把所有 `@ExceptionHandler` 的返回值序列化一遍，断言必填成员齐全、`type` 是合法 URI、`detail` 不含 `Exception`/`java.`/`SQL` 等关键词。这条测试能在 CI 阶段拦掉 90% 的泄露事故。

---

## 九、踩坑清单

1. **`Content-Type` 被覆盖**：返回 `ResponseEntity.ok(pd)` 会变成 `application/json`，标准媒体类型丢失，客户端判断失效。
2. **`@RestControllerAdvice` 顺序**：多个 advice 时用 `@Order` 明确优先级，否则兜底 handler 可能抢先。
3. **Security 过滤器先返回**：401/403 在 `FilterChain` 里就返回了，进不了 `@ControllerAdvice`。要在 `AuthenticationEntryPoint` / `AccessDeniedHandler` 里也输出 problem+json。
4. **Boot 默认 `/error`**：没开 `problemdetails.enabled` 也没自定义 handler 时，`/error` 返回的是 `{timestamp,status,error,path}`，又是一套格式。
5. **`instance` 用了中文**：URI 里带未编码中文会导致部分客户端解析失败，用 ID 或 URL 编码。
6. **`pd.setStatus()` 与响应状态不一致**：`ProblemDetail.status` 只是 body 里的提示，真正状态码由返回值/`ResponseEntity` 决定，两者必须手动保持一致（建议封装工具方法）。
7. **日志与响应混用**：把 `ex.getMessage()` 直接放进 `detail`，等于把内部错误文案暴露给外部。
8. **国际化漏了 `Accept-Language` 解析**：`Locale` 参数在 MVC 里可用，但异步/线程池场景会丢，需要显式从请求头取。

---

## 十、面试追问

**Q1：为什么不直接用自定义 `Result`？**
因为它是"私有标准"：没有媒体类型、没有语义化的状态码、没有跨语言约定、没有文档可引用。RFC 9457 是 IETF 标准，任何 HTTP 客户端都能理解，网关/监控/第三方接入零成本。自定义结构的隐性成本在于每接入一个系统就要翻译一次。

**Q2：`type` 和 `code` 有必要都留吗？**
有。`type` 是 URI，适合做文档入口与长期契约；`code` 是短字符串，适合埋点、前端 switch、客服知识库检索。两者是"文档地址"与"枚举值"的关系，不是重复。

**Q3：错误响应里能不能放堆栈？**
永远不能。堆栈只进日志，响应里放 `traceId` 做关联。这是 OWASP 明确列出的信息泄露项。

**Q4：`status` 字段和 HTTP 状态码冲突怎么办？**
以 HTTP 状态码为准，`status` 只作冗余提示（RFC 允许，但要求一致）。实现上建议在统一出口处用响应状态覆盖 `pd.setStatus()`，避免两处维护。

**Q5：`problemdetails.enabled=true` 有什么副作用？**
它会把框架内置异常（405、415、404 等）的响应体从空/默认改为 `ProblemDetail`。如果有前端依赖了旧的空 body 或 `/error` 结构，会感知到变化。另外它注册的 handler 与自定义 advice 存在优先级关系，需要测试确认最终输出。

---

## 十一、总结

- RFC 9457 给了错误响应一个**可被机器消费**的标准：`type` 定类型、`status` 定语义、`detail` 给人看、扩展成员放业务码与 traceId；
- Spring 6 的 `ProblemDetail` + Boot 3 的 `spring.mvc.problemdetails.enabled=true` 让落地成本降到十几行代码；
- 真正的设计工作量在**错误码体系**：HTTP 状态码、`type` URI、`code` 短码三者的职责边界必须先定清楚；
- 安全上守住一条线：**响应给 traceId，日志给堆栈**；
- 演进上用"双写 → 新接口只用新格式 → 灰度切换"三步走，并用契约测试守住 `type` 与媒体类型。

统一错误响应不是"格式统一"这么简单，它是**服务对外承诺的一部分**。把它当成 API 契约来设计，才配得上"标准"两个字。
