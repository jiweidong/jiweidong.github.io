---
title: 【Java 前沿】Jackson 3 迁移深度实战：包名迁移、JsonMapper 不可变与 Spring Boot 4 适配
date: 2026-12-17 08:00:00
tags:
  - Java
  - Jackson
  - Spring Boot
  - 序列化
  - 迁移
categories:
  - Java 前沿
author: 东哥
---

# 【Java 前沿】Jackson 3 迁移深度实战

## 前言

Spring Boot 4 落地之后，最先被「炸」到的往往不是 Spring Security 的 DSL，也不是 `@MockBean` 变成 `@MockitoBean`，而是**编译期一片红的 Jackson 相关代码**。

原因很直接：Jackson 3 做了一次「必须破坏兼容」的重构，`com.fasterxml.jackson.databind` 这个用了十五年的包名整体迁到了 `tools.jackson.databind`。这不是重命名那么简单，它背后是整个「可变配置 + 全局单例」时代的结束：`ObjectMapper` 不能就地 `configure()` 了，配置全部走 Builder，对象不可变；异常体系从受检异常改成非受检；若干默认值也翻转了。

很多同学的第一反应是「那我加个 `jackson-databind:2.19.x` 继续用 2.x 不就行了」。短期可以，长期是死路：Spring Boot 4 的自动配置、`JacksonJsonHttpMessageConverter`、Spring WebFlux 的编解码器，全部面向 `JsonMapper`（Jackson 3）。你留着 2.x，最后会变成两套 Jackson 在 classpath 上共存、两套自定义序列化器、两套 `spring.jackson.*` 配置的维护泥潭。

这篇文章把 Jackson 3 的变更、迁移步骤、Spring Boot 4 的集成方式、以及线上最容易踩的坑讲清楚。

## 一、Jackson 3 到底变了什么

### 1.1 坐标与包名

| 维度 | Jackson 2.x | Jackson 3.x |
|---|---|---|
| Maven 坐标 | `com.fasterxml.jackson.core:jackson-databind` | `tools.jackson.core:jackson-databind` |
| 核心包 | `com.fasterxml.jackson.databind` | `tools.jackson.databind` |
| 注解包 | `com.fasterxml.jackson.annotation` | **不变**（仍是 `com.fasterxml.jackson.annotation`） |
| Java 基线 | Java 8 | Java 17 |
| 配置对象 | `ObjectMapper`（可变） | `JsonMapper`（不可变，Builder 构建） |
| 异常 | `JsonProcessingException`（受检） | `JacksonException`（非受检） |

注解包不变这一点非常关键：**`@JsonProperty`、`@JsonIgnore`、`@JsonCreator`、`@JsonFormat` 这些注解可以原样保留**。也就是说，你的 DTO 层几乎不用改，真正要改的是「使用 databind API 的代码」和「自定义序列化器」。

也正因为注解包相同，2.x 与 3.x 可以在同一个 JVM 里共存——这在渐进迁移期是有用的特性，但**不要把它当成长期架构**。

### 1.2 不可变的 JsonMapper

2.x 时代我们习惯这样写：

```java
ObjectMapper mapper = new ObjectMapper();
mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
mapper.registerModule(new JavaTimeModule());
mapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);
```

3.x 里 `configure()`、`registerModule()`、`setSerializationInclusion()` 这些「改自身状态」的方法被移除，取而代之的是 Builder：

```java
JsonMapper mapper = JsonMapper.builder()
        .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
        .addModule(new JavaTimeModule())
        .changeDefaultPropertyInclusion(incl -> incl.withValueInclusion(JsonInclude.Include.NON_NULL))
        .build();
```

`JsonMapper` 线程安全且**不可变**，`ObjectReader` / `ObjectWriter` 同样是不可变对象，可以放心做字段缓存、按用途复用。

不可变带来的最大好处是可预测性：你在某个请求里「顺手改了一下 mapper 的配置」导致全站行为漂移这种事，在 3.x 里直接编译不过。对于 Spring 应用来说，这意味着配置必须在启动期定型，运行期只读。

### 1.3 默认值翻转（最容易静默出事的地方）

Jackson 3 改了三个「历史包袱」级别的默认值：

| 配置项 | Jackson 2.x 默认 | Jackson 3.x 默认 | 影响 |
|---|---|---|---|
| `FAIL_ON_UNKNOWN_PROPERTIES` | true | **false** | 上游多返回字段不再报错 |
| `WRITE_DATES_AS_TIMESTAMPS` | true | **false** | 日期默认输出 ISO-8601 字符串而非时间戳 |
| 空值 / 属性包含策略 | 全量输出 | 部分场景默认收紧 | 输出体积与契约可能变化 |

`FAIL_ON_UNKNOWN_PROPERTIES` 翻成 false，听起来「更宽容了」，但代价是**拼写错误的字段会被静默忽略**。比如前端传 `userNmae`，后端拿到 `null`，一路走到 DB 才报非空约束——排障链被拉长。生产上建议：对外部回调、webhook 这类不可控输入保持宽松，对内部服务间调用建议**显式打开**校验，或者用 `@JsonIgnoreProperties(ignoreUnknown = false)` 在关键 DTO 上单独收紧。

日期默认改 ISO-8601 也会打懵老客户端：原来拿到的 `1734393600000` 变成 `2026-12-17T08:00:00Z`。如果前端或下游有硬解析，要么改客户端，要么在 `JsonMapper` 上显式恢复时间戳。

### 1.4 异常体系：从受检到非受检

```java
// Jackson 2.x：必须 try/catch 或 throws
try {
    User u = mapper.readValue(json, User.class);
} catch (JsonProcessingException e) {
    throw new IllegalArgumentException(e);
}

// Jackson 3.x：JacksonException extends RuntimeException
User u = mapper.readValue(json, User.class); // 不强制捕获
```

注意两个细节：

1. **不要直接吞掉**。异常变成非受检，不等于可以不管。解析失败应当被显式捕获，转换成业务错误码或 `400 Bad Request`。
2. `JacksonException` 下分了 `StreamReadException`（语法层）、`DatabindException`（绑定层）、`MismatchedInputException` 等子类，处理时按类型分流比按 message 字符串匹配靠谱得多。

## 二、Spring Boot 4 里的 Jackson 3 集成

### 2.1 自动配置面向 JsonMapper

Spring Boot 4 的 JSON 自动配置注入的是 `JsonMapper`，`spring-boot-starter-json` 默认带的就是 Jackson 3。也就是说：

```java
@Bean
public JsonMapper jsonMapper() {
    return JsonMapper.builder()
            .addModule(new JavaTimeModule())
            .enable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
            .build();
}
```

自定义 `JsonMapper` Bean 会直接接管 MVC / WebFlux 的编解码。**别再去定义 `ObjectMapper` Bean**——它和 `JsonMapper` 不是同一个类型，Spring Boot 4 的自动配置不会用你的 `ObjectMapper`。

对 `spring.jackson.*` 配置项，Boot 4 通过 builder customizer 应用：

```java
@Bean
JsonMapperBuilderCustomizer myCustomizer() {
    return builder -> builder.configure(SerializationFeature.INDENT_OUTPUT, false);
}
```

如果代码里还引用了 `Jackson2ObjectMapperBuilderCustomizer`，那是 3.x 的名字，迁移时需要替换。

### 2.2 HTTP Message Converter 的行为差异

Spring Framework 7 的 `JacksonJsonHttpMessageConverter` 直接使用 `JsonMapper`。带来两个可观察的变化：

- **Content-Type 协商更严格**：`application/json` 家族匹配走 Jackson 3 的媒体类型判定。
- **`ProblemDetail` 输出**：`application/problem+json` 走同一套 mapper。如果之前通过自定义 `ObjectMapper` 改了序列化策略，现在要改 `JsonMapper`，否则「错误响应和成功响应风格不一致」会重现。

### 2.3 与 WebClient / RestClient 的联动

WebFlux 的 `Jackson2JsonDecoder` / `Jackson2JsonEncoder` 在 Boot 4 里默认换成 Jackson 3 的编解码器，内部的 `JsonMapper` 同样来自自动配置。所以在 `WebClient` 里 `bodyToMono(User.class)` 的默认值（比如时间戳 vs ISO 字符串）会跟着上面说的默认值一起变。**微服务之间的契约，迁移时要专门测一遍**。

## 三、迁移步骤：从 2.x 到 3.x 的可执行清单

### 3.1 第一步：依赖收敛

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>tools.jackson</groupId>
      <artifactId>jackson-bom</artifactId>
      <version>3.0.3</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

然后全局排查 2.x 的传递依赖：

```bash
mvn dependency:tree -Dincludes=com.fasterxml.jackson.core
```

常见残余来源：老版本的 Swagger/springdoc、Elasticsearch 的 Java 客户端、Kafka 客户端、邮件库、第三方 SDK。处理方式只有两种：升级到兼容 Jackson 3 的版本，或者用 `exclusions` 排除并确认它真的不依赖 databind API。

⚠️ 注意 `jackson-annotations` 在 3.x 仍然是 `com.fasterxml.jackson.core:jackson-annotations`，不要把它也排除掉，否则注解会找不到（2.x 和 3.x 的 BOM 对它的版本管理不同，容易出现版本冲突）。

### 3.2 第二步：代码级替换

批量替换的规则很固定，用 IDE 的 Structural Replace 或简单的正则就能完成：

| 2.x 写法 | 3.x 写法 |
|---|---|
| `com.fasterxml.jackson.databind.*` | `tools.jackson.databind.*` |
| `new ObjectMapper()` | `JsonMapper.builder().build()` |
| `mapper.configure(feature, bool)` | `JsonMapper.builder().configure(...)` |
| `mapper.registerModule(m)` | `builder.addModule(m)` |
| `JsonProcessingException` | `JacksonException` |
| `DatabindException` | 同包，但改为非受检 |

`ObjectMapper` 类在 3.x 中仍然存在（`tools.jackson.databind.ObjectMapper`，是 `JsonMapper` 的父类/兼容实现），但**构造注入时优先用 `JsonMapper`**，这是 Spring Boot 4 的约定类型。

### 3.3 第三步：自定义序列化器

2.x 的写法：

```java
public class MoneySerializer extends JsonSerializer<BigDecimal> {
    @Override
    public void serialize(BigDecimal value, JsonGenerator gen, SerializerProvider sp)
            throws IOException {
        gen.writeString(value.setScale(2, RoundingMode.HALF_UP).toPlainString());
    }
}
```

3.x 的 `JsonGenerator` 在 `tools.jackson.core` 包，方法签名大体一致，`throws IOException` 依旧成立。真正要注意的是：

- 序列化器的注册不再走 `SimpleModule` 的 `addSerializer` 链式（`SimpleModule` 在 3.x 仍在 `tools.jackson.databind.module`），但**模块注册必须在 Builder 阶段完成**。
- 如果自定义序列化器内部用了 `sp.findValueSerializer(...)` 之类的递归调用，3.x 的 `SerializerProvider` 行为有调整，要做回归测试。
- Bean Validation 与序列化的交互不变，`@JsonFormat` 仍然是优先的格式化入口。

### 3.4 第四步：测试

迁移不是「编译过就完事」，至少要有三类测试：

```java
class JacksonMigrationTest {

    private final JsonMapper mapper = JsonMapper.builder().build();

    @Test
    void unknownPropertyIsIgnoredByDefault() {
        User u = mapper.readValue("{\"name\":\"a\",\"typo\":1}", User.class);
        assertEquals("a", u.getName());
    }

    @Test
    void datesDefaultToIso8601() throws Exception {
        String json = mapper.writeValueAsString(Map.of("t", Instant.parse("2026-12-17T00:00:00Z")));
        assertTrue(json.contains("2026-12-17T00:00:00Z"));
    }

    @Test
    void malformedJsonThrowsUnchecked() {
        assertThrows(JacksonException.class, () -> mapper.readValue("{", User.class));
    }
}
```

第一类（默认值）用于锁定契约；第二类（日期/空值）用于防止下游解析炸裂；第三类（异常类型）用于确认全局异常处理器还接得住。

## 四、生产踩坑清单

**坑 1：以为注解包变了，把 `@JsonProperty` 也改了**

注解包没变。改错会出现「编译不过，但 IDE 自动导入到 `tools.jackson.annotation`（不存在）」。这类错误 90% 是手写替换造成的。

**坑 2：两个 ObjectMapper 并存导致配置两套**

老代码里 `new ObjectMapper()` 的静态单例还在用，新的 `JsonMapper` 又走 Boot 自动配置，结果「日期格式不一致」「空值策略不一致」。迁移时统一收口到注入 `JsonMapper`，静态单例全部删掉。

**坑 3：`FAIL_ON_UNKNOWN_PROPERTIES=false` 掩盖了契约问题**

生产建议在网关/上游契约层做校验，或者在 DTO 上加 `@JsonIgnoreProperties(ignoreUnknown = false)`。别让「拼错的字段」变成静默的 null。

**坑 4：自定义模块的顺序**

`JsonMapper.builder().addModule(A).addModule(B)` 的顺序会影响同类型序列化器的覆盖关系。迁移后用「序列化结果快照测试」锁住输出，而不是靠人肉对比。

**坑 5：Spring Security / OAuth2 的 JSON 处理**

Spring Security 7 内部同样换到了 Jackson 3。如果你自定义了 `AuthenticationEntryPoint` 或 `AccessDeniedHandler`，里面的 `ObjectMapper` 引用要一起换；否则会出现「错误响应序列化失败 → 500 而不是 401」。

**坑 6：Elasticsearch / Kafka 客户端自带的 2.x**

这些客户端往往**不暴露** databind API 给业务，但会把它打进 fat jar。用 `dependency:tree` 确认其 scope，能排除就排除；不能排除时接受共存，但要确保「业务代码只 import `tools.jackson`」，避免出现两个包同时被 import 的混乱。

## 五、面试高频追问

**Q1：Jackson 3 为什么要把包名改掉？**

A：Java 没有「版本化包名」机制。2.x 到 3.x 有大量不兼容变更（默认值、异常体系、可变性），如果沿用 `com.fasterxml.jackson.databind`，同一个 classpath 上无法区分两个大版本，用户就没法渐进迁移。换包名（`tools.jackson`）本质上是用「命名空间隔离」换「可共存的演进空间」。注解包保留，是因为注解是契约、不是实现，保留它能显著降低业务 DTO 的迁移成本。

**Q2：为什么 JsonMapper 要设计成不可变？**

A：三个原因。第一，`ObjectMapper` 是线程安全但「可变」的，运行期任何一处 `configure()` 都会影响所有线程，是典型的隐蔽全局状态。第二，不可变对象可以安全地被缓存、被共享为 `ObjectReader`/`ObjectWriter`。第三，Spring 的配置模型是「启动期定型、运行期只读」，不可变与之一致。代价是动态改配置变难了，但生产上本来就该用「重启/刷新上下文」而不是运行期改 mapper。

**Q3：异常改成非受检，是不是就不用处理了？**

A：恰恰相反。受检异常是编译器逼你处理，非受检是你必须靠规范处理。Jackson 3 的理由是：JSON 解析失败在 Web 场景 99% 属于「客户端输入问题」，应该走统一的 `@ControllerAdvice` 转 400，而不是每个 service 方法签名上挂 `throws`。但对**内部数据**（比如解析消息队列里的 payload）必须显式捕获并进死信队列，否则一个坏消息会让消费线程直接抛出到容器层。

**Q4：怎么在迁移期保证「行为不变」？**

A：两步。第一步做「契约快照」：把现有 `ObjectMapper` 的配置（feature、module、inclusion、date format）完整列出来，在 3.x 的 Builder 上一条条显式设置，不依赖新默认值。第二步做「黄金样本回归」：拿生产脱敏后的 200~500 条代表性 JSON，分别用旧 mapper 和新 mapper 序列化/反序列化，逐字节 diff。差异必须能解释，不能「看着差不多」。

**Q5：Spring Boot 4 里我还需要自己定义 ObjectMapper 吗？**

A：大多数情况不需要。定义 `JsonMapper` Bean 是为了「定制」，不是为了「替换」。只在需要额外 module、需要改默认值、需要自定义 `JsonMapperBuilderCustomizer` 时才定义。切记不要在 `@Configuration` 里 `new ObjectMapper()`，那会绕过自动配置。

## 六、一页速查

```text
包名：tools.jackson.databind / tools.jackson.core
注解：com.fasterxml.jackson.annotation（不变）
基线：Java 17
配置：JsonMapper.builder()...build()（不可变）
异常：JacksonException（非受检）
默认：FAIL_ON_UNKNOWN_PROPERTIES=false，日期 ISO-8601
Spring Boot 4：注入 JsonMapper，自定义用 JsonMapperBuilderCustomizer
```

## 总结

Jackson 3 的迁移，工作量不在「改 import」，而在「确认契约」。包名、Builder、非受检异常是体力活；默认值翻转、日期格式、异常处理路径才是真正会在灰度时出问题的地方。

对 Java 后端来说，这波迁移还有一个隐含收益：它逼你把「散落在各处的 `new ObjectMapper()`」收口成一个受管的、不可变的 `JsonMapper`。这件事本来就是该做的。

下一篇我们聊 MySQL 的 undo 表空间截断——同样是一个「平时没人管、出事就是几个 GB」的角落。
