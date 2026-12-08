---
title: 【ES 实战】Elasticsearch Java Client 8.x 深度实战：从 RestHighLevelClient 迁移、Bulk 部分失败到 PIT 深分页
date: 2026-12-08 08:20:00
tags:
  - Java
  - Elasticsearch
  - 客户端
  - 检索
  - 实战
categories:
  - 中间件
author: 东哥
---

# 【ES 实战】Elasticsearch Java Client 8.x 深度实战

## 前言

2023 年之后新建的 ES 项目，如果还在用 `RestHighLevelClient`，基本等于给自己挖了一个坑：它在 7.15 就被标记为 deprecated，8.x 官方主推的是 `co.elastic.clients:elasticsearch-java`。但迁移的人普遍会撞上三件事：

1. **API 风格完全变了**——从"构造 Request 对象"变成"lambda DSL"，`SearchRequest` 不见了，取而代之的是 `SearchRequest.of(s -> s.index(...).query(...))`；
2. **序列化层换了**——不再用 Jackson 直接绑定，而是 `JsonpMapper` + Jakarta JSON-P，自定义 `ObjectMapper` 的用法也跟着变；
3. **文档里都是片段，没有生产实践**——Bulk 部分失败怎么判、429 怎么退避、深分页怎么写、连接怎么配、版本兼容怎么做，都得自己踩。

这篇按"能直接抄进项目"的标准写：

- 两代客户端的差异表与迁移决策；
- 最小可运行骨架（含超时、连接池、优雅关闭）；
- lambda DSL 的强类型用法与字段名治理；
- Bulk 的三种写法（手写 / `BulkIngester` / 带部分失败处理），以及 429 与 400 的区分处理；
- `search_after` + PIT 的正确深分页姿势；
- 序列化、错误映射、版本兼容、测试这四类生产坑。

> 分工说明：`spring-data-elasticsearch-deep-practice.md` 讲的是 Spring Data 的 Repository / Template 抽象层，`elasticsearch-vector-search-knn-deep-practice.md` 讲向量检索。本篇只讲**官方 Java Client 这一层**：传输、序列化、DSL、批处理、分页、错误。

---

## 一、两代客户端到底差在哪

| 维度 | RestHighLevelClient（7.x） | ElasticsearchClient（8.x） |
|---|---|---|
| 状态 | 7.15 起 deprecated | 官方主推 |
| 包名 | `org.elasticsearch.client` | `co.elastic.clients.elasticsearch` |
| API 风格 | `new SearchRequest("idx")` + `SearchSourceBuilder` | lambda DSL：`SearchRequest.of(s -> s...)` |
| 序列化 | 内部 XContent | `JsonpMapper`（默认 Jackson 实现） |
| 依赖 | 自带一套 JSON | 需要 `jakarta.json-api` + Jackson |
| 异步 | 有限 | 完整 `ElasticsearchAsyncClient` |
| 类型安全 | 弱（大量字符串） | 强（枚举、`FieldValue`、`Query` 联合类型） |
| 版本兼容 | 与 server 强绑定 | client 8.x 可对 8.x；对 7.17 需 compatible 模式 |
| 扩展性 | 低 | 高（`JsonpMapper`、`TransportOptions` 可替换） |

### 迁移决策

- **新项目**：直接用 8.x client，没有理由用旧的。
- **已有 Spring Data ES 项目**：Spring Data Elasticsearch 5.x 底层已经切到新 client，跟着升即可；4.x 还在旧 client 上，要一起升。
- **server 还是 7.17**：可以用 8.x client，但要开 compatible 模式（见第七节），且部分新 API 不可用。
- **重度依赖 `RestHighLevelClient` 的自定义扩展**（比如自己拼 XContent、用 `Request` 子类）：迁移成本高，先评估是否值得，必要时保留旧 client 做过渡。

---

## 二、最小可运行骨架

### 2.1 依赖

```xml
<dependency>
  <groupId>co.elastic.clients</groupId>
  <artifactId>elasticsearch-java</artifactId>
  <version>8.15.3</version>
</dependency>
<dependency>
  <groupId>com.fasterxml.jackson.core</groupId>
  <artifactId>jackson-databind</artifactId>
</dependency>
<!-- 必须显式引入 JSON-P API，8.x client 不再传递依赖它 -->
<dependency>
  <groupId>jakarta.json</groupId>
  <artifactId>jakarta.json-api</artifactId>
  <version>2.1.3</version>
</dependency>
```

`jakarta.json-api` 缺失是新手最常见的 `NoClassDefFoundError: jakarta/json/JsonValue`。

### 2.2 配置类

```java
@Configuration
public class EsConfig {

    @Bean(destroyMethod = "close")
    public RestClient restClient(EsProperties props) {
        return RestClient.builder(HttpHost.create(props.getUris()))
            .setRequestConfigCallback(rc -> rc
                .setConnectTimeout(props.getConnectTimeoutMs())      // 建连超时
                .setSocketTimeout(props.getSocketTimeoutMs())        // 读超时
                .setConnectionRequestTimeout(props.getPoolTimeoutMs()))
            .setHttpClientConfigCallback(hc -> hc
                .setMaxConnTotal(props.getMaxConnTotal())            // 总连接数
                .setMaxConnPerRoute(props.getMaxConnPerRoute())      // 单节点连接数
                .setKeepAliveStrategy((resp, ctx) -> Duration.ofSeconds(30)))
            .build();
    }

    @Bean(destroyMethod = "close")
    public ElasticsearchTransport transport(RestClient restClient, ObjectMapper objectMapper) {
        // 关键：把业务 ObjectMapper 交给 JsonpMapper，避免日期/枚举序列化不一致
        return new RestClientTransport(restClient, new JacksonJsonpMapper(objectMapper));
    }

    @Bean
    public ElasticsearchClient elasticsearchClient(ElasticsearchTransport transport) {
        return new ElasticsearchClient(transport);
    }
}
```

三个容易忽略的点：

1. **`RestClient` 是线程安全的**，全局一个即可，不要每次请求 new。
2. **`RestClientTransport` 与 `ElasticsearchClient` 也要单例**，它们内部持有序列化器和连接引用。
3. **销毁顺序**：先 `transport.close()` 再 `restClient.close()`。Spring 的 `destroyMethod` 按 bean 依赖逆序执行，所以上面这样声明是安全的；如果手动管理，注意顺序。

### 2.3 连接数怎么估

`maxConnPerRoute` 不是越大越好。ES 的瓶颈通常在服务端搜索线程池，不在连接数。经验值：

```
单节点连接数 ≈ 目标 QPS × 平均 RT(s) × 1.5（余量）
总连接数   ≈ 单节点 × 节点数
```

比如 200 QPS、平均 30ms，单节点约 9 条，取 16；3 节点总 48。设成 500 只会让 ES 的 `search` 队列堆积得更快。

---

## 三、lambda DSL：从"拼对象"到"写表达式"

### 3.1 基本形态

```java
SearchResponse<Product> resp = client.search(s -> s
        .index("products")
        .query(q -> q
            .bool(b -> b
                .must(m -> m.match(t -> t.field("title").query(keyword)))
                .filter(f -> f.term(t -> t.field("status").value("ON_SALE")))
                .filter(f -> f.range(r -> r.field("price").gte(JsonData.of(100)).lt(JsonData.of(500))))
            ))
        .sort(so -> so.field(f -> f.field("created_at").order(SortOrder.Desc)))
        .from(0).size(20),
    Product.class);

List<Product> hits = resp.hits().hits().stream()
    .map(Hit::source)
    .toList();
```

### 3.2 必须理解的三个类型

| 类型 | 作用 | 什么时候用 |
|---|---|---|
| `Query` | 查询的联合类型（term/match/bool/...） | 需要把查询当参数传递时 |
| `Query.Builder` 的 lambda | 链式构建 | 就地写查询 |
| `FieldValue` / `JsonData` | 弱类型值的包装 | 传数字、日期、任意 JSON 时 |

跨方法复用的查询要显式构造 `Query`：

```java
public Query statusFilter(String status) {
    return Query.of(q -> q.term(t -> t.field("status").value(status)));
}

// 使用
client.search(s -> s.index("products").query(q -> q.bool(b -> b.filter(statusFilter("ON_SALE")))), Product.class);
```

### 3.3 字段名治理（重要）

lambda DSL 是"强类型的壳，字符串的芯"——字段名依然是字符串。拼错了不会编译报错，只会在运行时得到 0 条结果或 `unmapped_type` 异常。

治理方案（按成本排序）：

1. **常量类**：`ProductFields.TITLE = "title"`，配合 IDE 跳转；
2. **注解 + 反射生成常量**：给实体加 `@EsField("title")`，构建期生成常量类（APT），彻底消除手写字符串；
3. **集成测试断言 mapping**：启动时拉一次 `client.indices().getMapping(...)`，校验实体字段与索引 mapping 的差集，差集非空就 fail fast。

第 3 条最值钱，因为它能抓到"代码改了字段名、索引 mapping 没改"这种事故。

```java
GetMappingResponse mapping = client.indices().getMapping(m -> m.index("products"));
Map<String, Property> props = mapping.result().get("products").mappings().properties();
Set<String> indexFields = props.keySet();
Set<String> entityFields = EsFieldScanner.scan(Product.class);
Set<String> missing = Sets.difference(entityFields, indexFields);
if (!missing.isEmpty()) {
    throw new IllegalStateException("实体字段未在索引中定义: " + missing);
}
```

---

## 四、Bulk 写入：三种写法与部分失败

### 4.1 手写 BulkRequest（可控性最高）

```java
BulkRequest.Builder br = new BulkRequest.Builder();
for (Product p : batch) {
    br.operations(op -> op.index(idx -> idx
        .index("products")
        .id(p.getId())          // 显式 _id 才有幂等性
        .document(p)));
}
BulkResponse resp = client.bulk(br.build());

if (resp.errors()) {
    for (BulkResponseItem item : resp.items()) {
        if (item.error() != null) {
            // 关键：区分可重试与不可重试
            int status = item.status();
            if (status == 429 || status >= 500) {
                retryQueue.add(batch.get(itemIndex(item)));   // 需要自己维护 id → 原始文档的映射
            } else {
                deadLetter.add(item.id() + ": " + item.error().reason());
            }
        }
    }
}
```

四个必须记住的点：

1. **`resp.errors()` 是全局标记**，为 true 不代表整批失败，必须逐条看 `item.error()`；
2. **`item.status()` 才是判据**：429（限流）/ 503（队列满）可退避重试；400（mapping 冲突、字段类型错）重试一万次也没用，直接进死信；
3. **`item.id()` 可用于反查原始文档**，但顺序不保证与请求一致，最稳妥的是用 `_id` 做 Map 映射，不要用下标；
4. **不加 `_id` 就没有幂等性**，重试会产生重复文档。

### 4.2 BulkIngester（8.x 官方助手，推荐）

手写批处理要管"攒批、定时 flush、并发、异常"四件事，`BulkIngester` 直接给你：

```java
BulkListener<Void> listener = new BulkListener<>() {
    @Override
    public void beforeBulk(long executionId, BulkRequest request, List<Void> contexts) { }

    @Override
    public void afterBulk(long executionId, BulkRequest request, List<Void> contexts, BulkResponse response) {
        if (response.errors()) {
            for (BulkResponseItem item : response.items()) {
                if (item.error() != null) {
                    log.error("bulk item failed id={} status={} reason={}",
                        item.id(), item.status(), item.error().reason());
                }
            }
        }
    }

    @Override
    public void afterBulk(long executionId, BulkRequest request, List<Void> contexts, Throwable failure) {
        log.error("bulk failed, size={}", request.operations().size(), failure);
    }
};

try (BulkIngester<Void> ingester = BulkIngester.of(b -> b
        .client(client)
        .maxOperations(1000)                  // 条数阈值
        .maxSize(5 * 1024 * 1024)             // 字节阈值（更合理的主控项）
        .flushInterval(5, TimeUnit.SECONDS)   // 定时兜底
        .listener(listener))) {

    for (Product p : products) {
        ingester.add(op -> op.index(idx -> idx.index("products").id(p.getId()).document(p)));
    }
}   // close() 会 flush 剩余数据，必须在关闭前处理完
```

注意：`BulkIngester` 的 `add` 是**非阻塞**的（内部有队列），所以 `close()` 必须调用，否则尾部数据丢失；同时要监控内部队列长度，避免 OOM。

### 4.3 批大小怎么定

| 维度 | 建议 | 原因 |
|---|---|---|
| 条数 | 500~2000 | 太少网络往返多，太多单请求超时 |
| 字节 | 5~15MB | ES 的 `http.max_content_length` 默认 100MB，但大请求会长时间占用线程 |
| 并发 | 2~4 | 再多只会把 `write` 线程池打满，429 变多 |
| 重试 | 指数退避 + 抖动，最多 3 次 | 避免重试风暴 |

**用字节做主控项比条数更靠谱**，因为文档大小差异可能上百倍（日志 vs 商品详情）。

---

## 五、深分页：PIT + search_after

### 5.1 为什么不能 from/size

`from + size > index.max_result_window`（默认 10000）会直接报错。即使没超，`from=9000, size=100` 也意味着每个分片都要取出 9100 条再丢弃，越翻越慢。

### 5.2 正确姿势

```java
// 1. 打开 PIT（Point In Time），固定一个索引视图
OpenPointInTimeResponse pit = client.openPointInTime(o -> o
    .index("products")
    .keepAlive(Time.of(t -> t.time("2m"))));
String pitId = pit.id();

List<String> lastSort = null;
try {
    while (true) {
        final List<String> after = lastSort;
        SearchResponse<Product> resp = client.search(s -> {
            s.pit(p -> p.id(pitId).keepAlive(Time.of(t -> t.time("2m"))))
             .size(1000)
             .sort(so -> so.field(f -> f.field("created_at").order(SortOrder.Asc)))
             .sort(so -> so.field(f -> f.field("_id").order(SortOrder.Asc)))   // 兜底唯一排序
             .trackTotalHits(t -> t.enabled(false));                            // 不要精确总数
            if (after != null) s.searchAfter(after.stream().map(JsonData::of).toList());
            return s;
        }, Product.class);

        List<Hit<Product>> hits = resp.hits().hits();
        if (hits.isEmpty()) break;

        hits.forEach(h -> process(h.source()));

        // 取最后一条的 sort 值作为下一页游标
        lastSort = hits.get(hits.size() - 1).sort().stream()
            .map(JsonData::toString)
            .toList();
    }
} finally {
    client.closePointInTime(c -> c.id(pitId));
}
```

### 5.3 四个细节

1. **排序字段必须唯一**，否则翻页会漏/重。用业务时间 + `_id` 双字段兜底是标准做法。
2. **PIT 有 keepAlive**，超时后查询会失败（`search_context_missing_exception`）。大导出要定期续期（每次查询带上新的 keepAlive 即可）。
3. **PIT 会占用堆外资源**，并发导出要限流，导出完必须 `closePointInTime`（放 finally）。
4. **`trackTotalHits(false)`** 能省掉一次全量计数，导出场景基本不需要总数。

### 5.4 什么时候该用 scroll

`scroll` 仍然可用，但它是为"一次性全量导出"设计的，会长时间占用搜索上下文，且不支持排序外的灵活查询。**新代码一律用 PIT + search_after**，scroll 只用于兼容老系统。

---

## 六、错误处理与重试

### 6.1 异常类型

```java
try {
    client.index(i -> i.index("products").id(id).document(doc));
} catch (ElasticsearchException e) {
    int status = e.response().status();
    String type = e.error() != null ? e.error().type() : "unknown";
    // 404: index_not_found_exception / document_missing_exception
    // 400: mapper_parsing_exception / illegal_argument_exception
    // 409: version_conflict_engine_exception
    // 429: es_rejected_execution_exception
    // 503: cluster_block_exception（只读块）
} catch (IOException e) {
    // 网络层：连接超时、读超时
}
```

| 状态码 | 典型 type | 处理 |
|---|---|---|
| 400 | `mapper_parsing_exception` | 数据/映射问题，不重试，进死信 |
| 404 | `index_not_found_exception` | 索引没建，检查初始化流程 |
| 409 | `version_conflict_engine_exception` | 乐观锁冲突，可重读重试 |
| 429 | `es_rejected_execution_exception` | 退避重试（指数 + 抖动） |
| 503 | `cluster_block_exception` | 磁盘水位/只读块，重试无用，告警 |

### 6.2 客户端自带的重试边界

`RestClient` 会在**连接失败 / 节点不可达**时自动切换到下一个节点重试，受 `maxRetryTimeout` 限制。但它**不会**重试业务层的 429/503——那是服务端明确拒绝，需要应用自己退避。

### 6.3 一个可用的重试模板

```java
public <T> T withRetry(Supplier<T> action, int maxAttempts) {
    for (int i = 0; i < maxAttempts; i++) {
        try {
            return action.get();
        } catch (ElasticsearchException e) {
            if (!isRetryable(e.response().status()) || i == maxAttempts - 1) throw e;
            sleepBackoff(i);          // 100ms * 2^i + random(0~50ms)
        }
    }
    throw new IllegalStateException("unreachable");
}

private boolean isRetryable(int status) {
    return status == 429 || status == 502 || status == 503 || status == 504;
}
```

---

## 七、生产坑清单

### 7.1 序列化的五个坑

1. **日期格式**：`JacksonJsonpMapper` 用你传入的 `ObjectMapper`。如果业务 `ObjectMapper` 配了 `WRITE_DATES_AS_TIMESTAMPS`，写入 ES 的会是数字时间戳，和你 mapping 里的 `date` 格式可能冲突。**ES 专用 mapper 建议独立配置**，显式指定 `yyyy-MM-dd'T'HH:mm:ss.SSSZ`。
2. **`BigDecimal`**：默认序列化成数字，精度丢失风险低，但 `doubleValue` 反序列化会丢精度。金额字段建议存字符串或 `scaled_float`。
3. **未知字段**：`FAIL_ON_UNKNOWN_PROPERTIES` 若为 true，索引里多一个字段就抛异常。ES 场景应设为 false。
4. **`null` 值**：默认会写入 `null`，占用 `_source` 空间。用 `@JsonInclude(NON_NULL)` 或 ES 的 `null_value`。
5. **枚举**：建议用 `@JsonValue` 明确字符串值，别依赖 `name()`，否则改枚举名就是破坏性变更。

### 7.2 版本兼容

server 是 7.17，client 是 8.x 时：

```bash
export ELASTIC_CLIENT_APIVERSIONING=true
```

或者在低层 `RestClient` 上设置请求头：

```java
new BasicHeader("Accept", "application/vnd.elasticsearch+json; compatible-with=7")
new BasicHeader("Content-Type", "application/vnd.elasticsearch+json; compatible-with=7")
```

不开 compatible 模式，8.x client 会发送 8.x 特有的请求体/响应解析，7.17 会返回 400 或解析失败。

### 7.3 日志泄露

`ElasticsearchException.getMessage()` 里可能带上完整请求体（含用户数据）。**不要直接 `log.error("es failed", e)` 打到业务日志**，要么脱敏，要么只打 `status + error.type + index`。

### 7.4 索引不存在

`client.search(...)` 对不存在的索引默认抛 404。如果索引是按天建的（`logs-2026.12.08`），要先确认索引存在，或者用通配 + `allow_no_indices`。

### 7.5 `_source` 过滤

只查需要的字段，能显著降低网络和反序列化开销：

```java
client.search(s -> s.index("products")
    .source(src -> src.filter(f -> f.includes("id", "title", "price")))
    .query(...), Product.class);
```

但注意：**过滤掉的字段在实体里是 null**，如果你的实体有 `@NonNull` 校验，会在业务层炸。用一个专用的轻量 DTO 接。

### 7.6 异步客户端的线程模型

`ElasticsearchAsyncClient` 返回 `CompletableFuture`，默认在 Netty 的 IO 线程上完成回调。**回调里不要做阻塞操作**（查库、发 RPC），否则会阻塞 IO 线程。要么 `thenApplyAsync(..., executor)`，要么在虚拟线程里 `.get()`。

---

## 八、测试

### 8.1 Testcontainers

```java
@Testcontainers
class ProductSearchIT {
    @Container
    static ElasticsearchContainer es = new ElasticsearchContainer(
        DockerImageName.parse("docker.elastic.co/elasticsearch/elasticsearch:8.15.3"))
        .withEnv("xpack.security.enabled", "false");

    static ElasticsearchClient client;

    @BeforeAll
    static void init() {
        RestClient rc = RestClient.builder(HttpHost.create("http://" + es.getHttpHostAddress())).build();
        client = new ElasticsearchClient(new RestClientTransport(rc, new JacksonJsonpMapper()));
    }

    @BeforeEach
    void setUp() throws Exception {
        client.indices().create(c -> c.index("products")
            .mappings(m -> m.properties("title", p -> p.text(t -> t.analyzer("standard")))
                            .properties("price", p -> p.double_(d -> d))));
    }
}
```

ES 容器启动要 20~40 秒，**建议做成 JUnit 的 `@Container static` 复用**，不要每个测试类起一个。CI 上可以给 ES 容器加 `discovery.type=single-node` 和 `ES_JAVA_OPTS=-Xms512m -Xmx512m`。

### 8.2 契约测试

对"查询语义"做断言，而不是对"HTTP 请求体"做断言。因为 DSL 生成的 JSON 细节（字段顺序、默认值）会随版本变，但"给这个查询返回这几条"是稳定的。

---

## 九、面试追问

**Q1：为什么 8.x 要换客户端？**

三个原因：① 旧客户端与 server 版本强绑定，升级困难；② 旧 API 大量字符串拼接，类型不安全；③ 新客户端把传输层（`RestClient`）、序列化（`JsonpMapper`）、API（DSL）解耦，可替换、可测试。另外 7.15 之后旧客户端不再加新 API。

**Q2：Bulk 返回 `errors=true`，你怎么处理？**

先逐条看 `items[].status`：429/5xx 进重试队列（指数退避），4xx 进死信并告警。重试必须依赖显式 `_id` 保证幂等。同时统计失败率，超过阈值就熔断写入，避免把 ES 打挂。

**Q3：深分页为什么用 PIT 而不是 scroll？**

PIT 是"固定视图 + 游标"，支持任意排序和 `search_after`，资源占用可控（可设 keepAlive），适合用户翻页和批量导出；scroll 是为一次性全量遍历设计的，上下文存活时间长、不支持灵活排序，且 8.x 已不推荐。

**Q4：客户端连接数开多大？**

按 `QPS × RT × 余量` 估算单节点连接数，通常 16~32 足够。开太大只会让服务端队列堆积，429 更多。真正的瓶颈是 ES 的 search/write 线程池和分片数，不是客户端连接。

**Q5：`JsonpMapper` 和 `ObjectMapper` 是什么关系？**

`JacksonJsonpMapper` 是 `JsonpMapper` 的 Jackson 实现，内部持有一个 `ObjectMapper`。你传进去的 `ObjectMapper` 决定日期、枚举、null 的序列化行为。**ES 场景建议独立一个 mapper**，别复用 Web 层那个（Web 层通常为前端友好做了很多定制）。

---

## 总结

1. 8.x 客户端的迁移成本主要在**API 风格**和**序列化**，不在功能；先跑通骨架，再逐接口替换。
2. lambda DSL 让查询可读性大幅提升，但**字段名仍是字符串**，必须用常量 + mapping 断言双重治理。
3. Bulk 的核心不是"批量"，是**部分失败的分类处理**：429 退避、4xx 死信、显式 `_id` 保幂等。
4. 深分页一律 PIT + `search_after` + 唯一排序，`from/size` 只用于前 10000 条。
5. 生产上最容易出事的不是查询写错，是**日期序列化、版本兼容、日志泄露请求体**这三件小事。

把这些固化到项目模板里，比每次 review 时提醒有效得多。
