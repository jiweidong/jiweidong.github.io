---
title: 【Spring 7 实战】API 版本化深度实战：@RequestMapping version、SemanticApiVersionParser 与 Sunset 治理
date: 2026-12-19 08:00:00
tags:
  - Java
  - Spring
  - Spring Boot 4
  - Spring Framework 7
  - API 设计
  - 版本化
categories:
  - Java
  - Spring 实战
author: 东哥
---

# 【Spring 7 实战】API 版本化深度实战

## 面试官：Spring Boot 4 都出了，多版本 API 还要自己写 Header 拦截器吗？

以前做 API 多版本，常见做法是三种：

1. 路径里带 `/v1/orders`、`/v2/orders`；
2. 自定义 `HandlerInterceptor` 读 `X-API-Version`，再在 Controller 里 `if/else`；
3. 每个版本复制一个 Controller 类，靠类名/包名区分。

这些方案都能跑，但有几个通病：**版本匹配规则散落在业务代码里、版本不存在时返回什么全靠手写、版本弃用没有统一信号、测试要自己造上下文**。

Spring Framework 7.0（Spring Boot 4 的底层）把 API 版本化做成了框架的一等能力：声明式 `@RequestMapping(version = ...)`、可插拔的版本解析器、内建的校验与弃用响应头、客户端与 MockMvc 的支持。

> 说明：2026 年 7 月已经有一篇《RESTful API 版本控制策略深度解析》讲四种策略的选型；本篇不重复选型，专注 **Spring 7 原生机制怎么用、匹配规则有哪些坑、怎么和弃用治理接起来**。

---

## 一、开启：一个 `WebMvcConfigurer` 回调

API 版本化不是默认开启的，需要实现 `WebMvcConfigurer` 的 `configureApiVersioning`：

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.ApiVersionConfigurer;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class ApiVersionConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer.useRequestHeader("API-Version");
    }
}
```

`ApiVersionConfigurer` 内置四种解析方式：

| 方式 | 调用 | 请求示例 |
|---|---|---|
| 请求头 | `useRequestHeader("API-Version")` | `API-Version: 1.2` |
| 查询参数 | `useQueryParam("api-version")` | `/orders?api-version=1.2` |
| 路径段 | `usePathSegment(0)` | `/1.2/orders`（需要路径里有 `{version}` 变量） |
| Media Type 参数 | `useMediaTypeParameter(MediaType.APPLICATION_JSON, "version")` | `Accept: application/json; version=1.2` |

也可以自定义 `ApiVersionResolver`，通过 `useVersionResolver(...)` 注册。大多数团队选**请求头**或**路径段**：

- 请求头：URL 干净，但网关、缓存、日志要能透传这个头；
- 路径段：对缓存和网关最友好，但 URL 会变，且要处理公共前缀。

### 路径段的两个细节

```java
// 匹配 /1.2/orders/1，index 0 表示第一个路径段
configurer.usePathSegment(0);
```

```java
@RestController
@RequestMapping("/{version}/orders")
public class OrderController {
    @GetMapping("/{id}")
    public Order get(@PathVariable String version, @PathVariable Long id) { ... }
}
```

- 路径段必须是 URI 变量（如 `/{version}`），变量叫什么不重要，重要的是位置；
- 如果版本在公共前缀里（比如 `/api/{version}/...`），index 要相应改成 1，并且可以用 Path Matching 的公共前缀配置统一处理；
- 文档特别提醒：`usePathSegment(index)` 这个解析器**永远不会返回 null**，因为它认为路径里一定有版本段；如果有些路径不需要版本，要用带 `Predicate<RequestPath>` 的重载来声明"哪些路径才算有版本"。

---

## 二、版本怎么比较：`SemanticApiVersionParser`

默认的解析器是 `SemanticApiVersionParser`，把版本解析成 `major.minor.patch` 三个整数：

```text
"1"     → 1.0.0
"1.2"   → 1.2.0
"1.2.3" → 1.2.3
```

比较是按数值，不是按字符串。所以 `1.10 > 1.2`，不会出现字符串排序里 `"1.10" < "1.2"` 的经典 bug。

如果你们用的是日期版本（`2026-12-19`）或自定义格式，可以实现 `ApiVersionParser` 并配置：

```java
configurer.setVersionParser(new MyDateVersionParser());
```

注意：**解析器的类型必须和版本映射、校验、弃用处理保持一致**。如果自定义了 parser，`StandardApiVersionDeprecationHandler` 也要用同一个 parser 构造，否则比较会出错。

---

## 三、校验：哪些版本算"支持"，缺版本怎么办

### 1. 支持的版本从哪来

默认情况下，Spring 会**从所有 `@RequestMapping` 声明的 version 里自动收集支持的版本**。也就是说，你写了 `version = "1.0"`、`version = "1.1"`、`version = "1.2+"`，这些版本就会被视为支持。

如果不想自动探测（比如想集中管理版本清单），可以关掉再手动加：

```java
configurer
    .detectSupportedVersions(false)
    .addSupportedVersions("1.0", "1.1", "1.2");
```

### 2. 版本不存在：400

请求带了版本，但不在支持列表里 → `InvalidApiVersionException` → **400**。

### 3. 版本缺失：默认也必须 400

默认情况下，开启了版本化之后，**每个请求都必须带版本**，缺失会抛 `MissingApiVersionException` → **400**。

如果旧客户端还没升级，可以设成非必需：

```java
configurer
    .setVersionRequired(false)   // 允许不带版本
    .setDefaultVersion("1.0");   // 不带版本时按 1.0 处理
```

文档说非必需时会"使用最新版本"，如果有 `setDefaultVersion` 则用默认版本。实际迁移时，建议**显式设默认版本**，别依赖"最新"这种会随发布变化的隐式行为——否则某天发了个 1.3，没带版本的旧客户端行为就悄悄变了。

### 4. 也可以自定义支持判断

```java
SemanticApiVersionParser parser = new SemanticApiVersionParser();
configurer.setSupportedVersionPredicate(v ->
        ((SemanticApiVersionParser.Version) v).compareTo(parser.parseVersion("1.0")) >= 0);
```

这个 Predicate 会覆盖 `detectSupportedVersions` 和 `addSupportedVersions` 的检查逻辑，适合"只支持 1.0 及以上"这类规则。

---

## 四、映射规则：`version`、`version = "1.2+"` 和"不带版本"

### 1. 三种写法

```java
@RestController
@RequestMapping("/orders")
public class OrderController {

    // 兼容所有版本，但优先级最低
    @GetMapping("/{id}")
    public Order getAny(@PathVariable Long id) { ... }

    // 只匹配 1.1
    @GetMapping(path = "/{id}", version = "1.1")
    public Order getV11(@PathVariable Long id) { ... }

    // 匹配 1.2 及以上的"基线"实现
    @GetMapping(path = "/{id}", version = "1.2+")
    public Order getV12Plus(@PathVariable Long id) { ... }

    // 只匹配 1.5
    @GetMapping(path = "/{id}", version = "1.5")
    public Order getV15(@PathVariable Long id) { ... }
}
```

三种语义：

| 写法 | 含义 |
|---|---|
| `version = "1.2"` | 固定版本，只匹配 1.2 |
| `version = "1.2+"` | 基线版本，匹配 1.2 及所有更高的受支持版本 |
| 不写 version | 匹配任意版本，但**优先级最低**，会被任何带版本的映射覆盖 |

### 2. 选择规则：最高的、且不超过请求版本的那个

当多个方法都匹配时，Spring 选**版本号最高、且小于等于请求版本**的那个。

用文档里的例子：

| 请求版本 | 结果 |
|---|---|
| `1.3` | `1.2+` 匹配，且高于"不带版本"的兜底；`1.1` 不匹配；`1.5` 太高 → 选 `1.2+` |
| `1.5` | `1.5` 精确匹配，优先于 `1.2+` → 选 `1.5` |
| `1.6` | `1.5` 是最高版本但只允许精确匹配，不匹配；`1.2+` 本可匹配，却被 `1.5` "压住" → **没有任何匹配 → 400** |

第三行是最容易踩的坑：**一个更高版本的严格映射，会遮蔽它下面的基线映射**。你写了 `1.2+` 和 `1.5`，结果请求 `1.6` 反而 400。解决办法：

- 把最高版本也写成基线（比如 `1.5+`），或者
- 不要混用"基线"和"更高版本的严格映射"，或者
- 保留一个不带版本的兜底方法（但要注意兜底方法的优先级最低，是否被遮蔽取决于更高版本是否匹配）。

文档里对无版本方法的描述是：它匹配任意版本，但**实际上优先级最低**，任何带版本的替代方法都会盖过它。它存在的意义是兼容"版本化之前"的客户端，而不是当万能兜底。

### 3. 没有匹配：`NotAcceptableApiVersionException`

当请求版本有支持、但没有任何映射能匹配（如上例的 1.6），会抛 `NotAcceptableApiVersionException`，文档说明**结果也是 400**（不是 406，虽然名字叫 NotAcceptable）。如果你们的前端/网关对状态码有约定，建议用 `@RestControllerAdvice` 统一转换响应体。

---

## 五、弃用治理：`Deprecation`、`Sunset` 与 `Link`

API 版本化最难的不是"怎么加版本"，而是"怎么让旧版本安全下线"。Spring 7 提供了 `StandardApiVersionDeprecationHandler`，需要配合 `ApiVersionConfigurer.setDeprecationHandler` 使用：

```java
import org.springframework.web.accept.StandardApiVersionDeprecationHandler;

import java.net.URI;
import java.time.ZonedDateTime;

@Configuration
public class ApiVersionConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer.useRequestHeader("API-Version");

        StandardApiVersionDeprecationHandler deprecation =
                new StandardApiVersionDeprecationHandler();

        deprecation.configureVersion("1.0")
                .setDeprecationDate(ZonedDateTime.parse("2026-09-01T00:00:00Z"))
                .setSunsetDate(ZonedDateTime.parse("2027-03-01T00:00:00Z"))
                .setDeprecationLink(URI.create("https://api.example.com/docs/deprecations/v1"))
                .setSunsetLink(URI.create("https://api.example.com/docs/sunset/v1"));

        configurer.setDeprecationHandler(deprecation);
    }
}
```

它会按 RFC 9745 和 RFC 8594 设置响应头：

| 响应头 | 作用 |
|---|---|
| `Deprecation` | 标记该版本已弃用（RFC 9745） |
| `Sunset` | 告知计划下线时间（RFC 8594） |
| `Link` | 指向弃用/下线说明文档，带 `rel="deprecation"` / `rel="sunset"` |

还可以给 `VersionSpec` 设置 `setRequestPredicate(...)`，只对特定请求发弃用信息（比如只对内部调用方提示，不对公开流量提示）。

这让"弃用"从**口头约定**变成了**机器可读的响应头**：客户端 SDK 可以据此打日志、告警，网关可以据此统计"还有多少流量在打旧版本"，你就能用数据回答"1.0 到底能不能下线"。

### 和版本校验的配合

弃用处理器只负责"发信号"，不会自动拒绝旧版本。要真正下线，还需要：

1. 在某个时间点把旧版本从 `@RequestMapping` 里移除，或从 `addSupportedVersions` 里去掉；
2. 让旧版本请求落到 400（`InvalidApiVersionException`）；
3. 提前用 `Sunset` 头 + 监控确认旧版本流量已经归零。

这正是"先弃用信号、再拒绝服务"的两阶段下线。

---

## 六、客户端：RestClient 也会自动插版本

Spring 7 在 `RestClient`、`WebClient`、HTTP Service 客户端和 MockMvc/WebTestClient 里都加了版本支持。

### 1. RestClient 配置

```java
import org.springframework.web.client.ApiVersionInserter;
import org.springframework.web.client.RestClient;

ApiVersionInserter inserter = ApiVersionInserter.builder()
        .useHeader("API-Version")
        .build();

RestClient client = RestClient.builder()
        .baseUrl("https://api.example.com")
        .apiVersionInserter(inserter)
        .build();
```

### 2. 每个请求指定版本

```java
Order order = client.get()
        .uri("/orders/{id}", 42L)
        .apiVersion("1.2")
        .retrieve()
        .body(Order.class);
```

如果用的是路径段，把 inserter 改成 `usePathSegment(0)`，请求就会把版本插到路径的第 0 段。也可以直接用快捷工厂：

```java
ApiVersionInserter.useHeader("API-Version");
ApiVersionInserter.useQueryParam("api-version");
```

### 3. MockMvc 测试

```java
mockMvc.perform(get("/orders/42").header("API-Version", "1.2"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.id").value(42));
```

因为版本解析走的是同一套 `ApiVersionStrategy`，测试不需要再手写拦截器逻辑，覆盖"缺版本、非法版本、弃用版本"都很直接：

```java
// 缺版本 → 400
mockMvc.perform(get("/orders/42")).andExpect(status().isBadRequest());

// 非法版本 → 400
mockMvc.perform(get("/orders/42").header("API-Version", "9.9"))
        .andExpect(status().isBadRequest());

// 弃用版本 → 200，但响应头带 Deprecation/Sunset
mockMvc.perform(get("/orders/42").header("API-Version", "1.0"))
        .andExpect(status().isOk())
        .andExpect(header().exists("Deprecation"));
```

---

## 七、迁移实操：从手写拦截器到原生机制

假设你们现在有这么一个拦截器：

```java
// 旧代码
public boolean preHandle(HttpServletRequest req, HttpServletResponse resp, Object handler) {
    String v = req.getHeader("X-API-Version");
    if (v == null) { resp.setStatus(400); return false; }
    if (!SUPPORTED.contains(v)) { resp.setStatus(400); return false; }
    req.setAttribute("apiVersion", v);
    return true;
}
```

迁移步骤：

1. **先统一 header 名字**。Spring 7 的例子用的是 `API-Version`，如果线上是 `X-API-Version`，要么改客户端，要么在网关做一层映射；不要在代码里同时支持两个名字，那会让"缺版本"的判断变得含糊。
2. **把拦截器改成 `configureApiVersioning`**，去掉手写的 400 逻辑，交给框架的 `InvalidApiVersionException`/`MissingApiVersionException`。
3. **Controller 加 `version`**。建议从"每个版本一个方法"开始，不要一上来就用 `+` 基线，先把版本边界跑通。
4. **保留一个不带版本的兜底方法**，用于版本化之前的旧客户端；同时设置 `setDefaultVersion` 和 `setVersionRequired(false)` 过渡。
5. **加弃用处理器**。先用"只发信号不拒绝"的模式跑一个迭代，观察网关/客户端的 `Deprecation` 统计。
6. **测试矩阵**：有效版本、无效版本、缺版本、弃用版本、最高版本的边界（尤其是 `1.6` 这种"高于所有严格映射"的情况）。

### 和网关的关系

如果前面有 Nginx / Spring Cloud Gateway：

- 用请求头方案时，确认网关**透传** `API-Version`，并且不会把它当成 hop-by-hop 头丢掉；
- 用路径段方案时，路径里的版本段会影响缓存 key 和路由规则，要确认缓存不会把 `/1.0/orders` 的响应缓存给 `/1.1/orders`；
- 网关层不要再做一套独立的版本判断，否则两套规则（网关的 vs Spring 的）迟早不一致。版本判断只在 Spring 里做，网关只负责透传/路由。

---

## 八、踩坑清单

### 坑 1：`version` 写了但不生效

版本化没有开启时，`@RequestMapping(version = ...)` 不会按预期工作。检查是否实现了 `configureApiVersioning`，以及 `@EnableWebMvc`/MVC 配置有没有把默认配置覆盖掉。

### 坑 2：`1.2+` 和更高的严格版本混用

前面已经说过：`1.2+` + `1.5`，请求 `1.6` 会 400。要么最高版本也写成 `1.5+`，要么别混用。上线前把"高于最高版本"的用例写进测试。

### 坑 3：不带版本的兜底方法不等于"永远命中"

不带 version 的方法匹配任意版本，但优先级最低。如果某个版本有精确/基线映射，兜底方法会被覆盖；如果没有任何带版本的方法匹配，它才可能被选中。别把它当成"版本不存在时返回默认值"的机制——版本不存在是 400，不是走兜底。

### 坑 4：路径段 index 写错

`usePathSegment(0)` 对应 `/{version}/...`，`usePathSegment(1)` 对应 `/api/{version}/...`。写错了不会报配置错误，只会导致版本解析为 null/异常，表现为 400 或所有请求都匹配不上。路径段模式一定要有集成测试覆盖真实 URL。

### 坑 5：解析器和弃用处理器不一致

自定义了 `ApiVersionParser`，但 `StandardApiVersionDeprecationHandler` 用的是默认的 `SemanticApiVersionParser`，两边比较 `2026-12-19` 和 `1.0` 会直接炸。构造 handler 时传入同一个 parser。

### 坑 6：把版本当字符串排序

自定义排序/路由逻辑时，`"1.10"` 和 `"1.2"` 按字符串比会得到错误结果。用 `SemanticApiVersionParser` 解析成 `Comparable` 再比。Spring 内部的匹配用解析后的对象，不受影响；但你们自己写的日志分析、灰度路由、文档生成脚本可能会踩。

### 坑 7：异常响应体不统一

框架默认的 400 响应体可能不是你们统一的 `Result` 结构。用 `@RestControllerAdvice` 捕获 `InvalidApiVersionException`、`MissingApiVersionException`、`NotAcceptableApiVersionException`，转换成业务错误码；同时记录请求的版本，方便排查是哪条客户端在打错版本。

---

## 九、什么时候不该用这套机制

- **API 完全内部、只有一两个消费者**：直接约定好版本，别为了"框架能力"上版本化，增加认知负担；
- **需要按租户做不同版本**：Spring 的版本解析是请求级策略，租户维度要走自定义 `ApiVersionResolver`，但它仍然只认"版本"，租户路由应该放在网关/租户上下文；
- **GraphQL / gRPC 为主**：GraphQL 有 schema 演进，gRPC 有 proto 版本和 `reserved` 字段，Spring MVC 的 API 版本化主要面向 HTTP/REST 控制器；
- **版本策略还没定**：先定"URL 还是 Header、语义版本还是日期版本、弃用窗口多久"，再上框架能力。工具不能替你决定策略。

---

## 十、面试常见追问

**问：Spring 7 的 API 版本化和自己写拦截器相比，优势在哪？**

不只是少写几行代码。它把"版本解析、版本比较、版本校验、映射选择、弃用信号、客户端/测试支持"收敛成一套框架级策略，规则一致、可测试、可复用；手写拦截器通常只管"读头 + 判断"，映射选择还得在 Controller 里写 if/else，版本一多就会失控。

**问：`version = "1.2+"` 和 `version = "1.2"` 的区别？**

前者是基线，匹配 1.2 及更高的受支持版本；后者是固定版本，只匹配 1.2。基线适合"这个实现从 1.2 开始一直兼容"的场景，但要注意它和更高严格版本的遮蔽关系。

**问：请求 1.6，只有 1.2+ 和 1.5，为什么是 400？**

1.5 是更高的严格版本，虽然它不匹配 1.6，但它"压住"了 1.2+ 的基线匹配；而 1.6 本身不在支持版本里/或没有可匹配的映射，所以最终没有匹配。这是文档中明确描述的优先级行为，生产上要么把最高版本写成 `1.5+`，要么别混用。

**问：弃用版本还能正常调用吗？**

能。弃用处理器只加响应头，不会自动拒绝。要真正下线，需要移除映射或从支持版本里去掉，并提前用 `Sunset` 和监控确认流量迁移完成。

**问：版本缺失时默认用最新版本，会不会有风险？**

会。最新版本会随发布变化，未带版本的旧客户端行为会悄悄漂移。迁移期应该显式 `setDefaultVersion("1.0")`，并且明确这是临时策略，最终要把旧客户端升级或拒绝。

---

## 总结

- Spring Framework 7 原生 API 版本化：`configureApiVersioning` + `ApiVersionConfigurer`；
- 四种解析器：header、query、path segment、media type parameter；路径段要声明 URI 变量并按 index 配置；
- 默认 `SemanticApiVersionParser`（数值语义版本），支持 `1.2` 固定、`1.2+` 基线、无版本兜底（最低优先级）；
- 匹配规则：选最高的、不超过请求版本的映射；更高严格版本会遮蔽低基线，超出最高版本可能 400；
- 校验：不支持 → `InvalidApiVersionException`；缺失 → `MissingApiVersionException`；无匹配 → `NotAcceptableApiVersionException`，均为 400；
- 弃用：`StandardApiVersionDeprecationHandler` 输出 RFC 9745/8594 的 `Deprecation`、`Sunset`、`Link`；
- 客户端：`RestClient.Builder.apiVersionInserter` + `apiVersion("1.2")`；测试 MockMvc 直接传 header；
- 迁移顺序：统一 header → 去掉手写拦截器 → 加版本映射 → 保底兼容 → 弃用信号 → 两阶段下线。
