---
title: 【ES 实战】Painless 脚本与 Runtime Fields 深度实战：查时计算、脚本缓存与性能红线
date: 2027-01-02 08:00:00
tags:
  - Elasticsearch
  - Painless
  - Runtime Fields
  - 性能调优
  - Java
categories:
  - Elasticsearch
author: 东哥
---

# 【ES 实战】Painless 脚本与 Runtime Fields 深度实战

## 前言

线上遇到过这样一个需求：订单索引里只有 `created_at`，但运营后台要按「星期几」看单量；另一个需求是价格字段要改成含税价，但索引已经几十亿文档，重建要停服半天。

传统答案都是「改 mapping + reindex」。可如果这个字段只是零星查询、或者只是过渡期兼容，为它重建一个几十亿文档的索引，性价比低到离谱。

Elasticsearch 给了两条「查时计算」的路：

- **Painless**：脚本，能在查询、聚合、排序、更新、ingest 里跑逻辑；
- **Runtime Fields**：把脚本包装成「字段」，让不存在的字段在查询时被算出来，可以搜、可以聚合、可以排序。

这两样东西能救命，但也是 ES 集群里最容易出事故的地方——脚本缓存被打爆、每文档执行一次脚本、深分页时每个 hit 都算一遍。这篇把机制、缓存、沙箱、性能红线、以及 Java 客户端怎么落地讲透。

## 一、Painless 到底是什么

一句话：**Painless 是被 ES 沙箱化的、编译成字节码的 Java 子集**。它是 5.0 之后替换 Groovy 的默认脚本语言（Groovy 时代因为安全问题和性能问题被弃用）。

三个关键事实：

1. **不是解释执行**。Painless 源码在第一次使用时编译成 Java 字节码，之后复用。所以「脚本表达式」不是 PHP eval，它有真实的编译成本。
2. **语法像 Java，但不是 Java**。`def` 是动态类型，可以不写 import（部分类自动可导入），但类库是白名单的。
3. **每个脚本都在一个「上下文」里执行**。上下文决定了你能拿到哪些变量、能调用哪些 API，也决定了它在执行链路的哪个阶段被调用。

上下文是理解 Painless 的钥匙。同一个脚本，放在 `script_fields` 里和放在 `aggregation` 里，可用变量完全不同：

| 上下文 | 典型入口 | 可用的关键变量 | 执行阶段 |
|---|---|---|---|
| `filter` | `script` query | `doc`、`params` | 查询（每个文档） |
| `score` | `function_score` | `doc`、`params`、`_score` | 打分 |
| `script_fields` | 搜索请求 `script_fields` | `doc`、`params`、`params._source` | fetch 阶段 |
| `aggregation` | `scripted_metric` | `state`、`params` | 聚合 |
| `bucket_script` | 管道聚合 | `params.<桶名>` | 聚合后 |
| `update` | `_update` / `_update_by_query` | `ctx._source`、`ctx.op`、`params` | 写入 |
| `ingest` | pipeline `script` processor | `ctx`、`params` | 入库前 |

一个常被问到的细节：**`script_fields` 和 `runtime field` 不一样**。前者是「每次返回 hit 时补一个字段」，只在 fetch 阶段、只对返回的命中做，且**不能用于查询/聚合/排序**；后者是 mapping 级别的「虚拟字段」，能被 query 和 agg 使用。这个区别决定了性能特征，后面会反复用到。

## 二、编译缓存：Painless 最贵的不是执行，是编译

ES 的脚本是缓存编译结果的。相关参数（集群设置）：

| 参数 | 默认值 | 作用 |
|---|---|---|
| `script.cache.max_size` | `100` | 每个节点的脚本缓存条目上限 |
| `script.cache.expire` | `0`（不过期） | 缓存过期时间 |
| `script.max_compilations_rate` | `75/5m` | 编译速率限制，超过抛异常 |

`GET _nodes/stats/script` 能看到每个节点的编译次数与缓存情况（字段名随版本略有差异）。

超限时的报错长这样，见过一次就忘不了：

```
circuit_breaking_exception: Too many dynamic script compilations within, max: [75/5m];
please use indexed, or snippets instead
```

**为什么会被打爆？** 因为缓存 key 是「脚本源码（或 id）+ 语言」。于是：

```java
// ❌ 千万别这么干：把参数拼进源码
String source = "doc['amount'].value > " + threshold;
```

每一次不同的 `threshold` 都会产生一个**新脚本**、一次编译、一个缓存条目。缓存被冲掉之后，老的脚本重新编译，形成「编译风暴」，节点 CPU 打满，然后触发上面的熔断。

正确写法：

```json
{
  "query": {
    "script": {
      "script": {
        "source": "doc['amount'].value > params.threshold",
        "params": { "threshold": 1000 }
      }
    }
  }
}
```

参数化之后源码恒定，只有一份缓存，`params` 每次请求传入即可——这也是为什么 ES 的文档反复强调「**永远用 params，不要拼字符串**」。

另外两条治理手段：

- **用 stored script**（`PUT _scripts/<id>`）把脚本固化成一个 id，调用时用 `"id": "my_script"`。好处是版本化、可审计、缓存 key 稳定；坏处是改脚本要发一次请求、需要权限管理。
- **限制编译速率**往下调（`script.max_compilations_rate`），把「突发编译」变成「请求报错」。**注意：这不是修复，是让你及时发现有人在拼脚本**。生产上我一般会把这条告警和「脚本缓存命中率下降」一起看。

## 三、沙箱：Painless 在限制什么

Painless 的安全性靠 allowlist：

- 不能访问 `System`、文件、网络、线程、反射；
- 只能 `new` 白名单里的类（`ArrayList`、`HashMap`、`HashSet`、`ZonedDateTime` 等）；
- Java API 也是白名单，`getClass()` 这类反射入口被封。

两个容易被忽略的点：

1. **正则默认是关的**。`Pattern` 在 Painless 里需要集群设置 `script.painless.regex.enabled: true` 才能用（默认 `false`）。就算打开了也别用在每文档执行的查询脚本里——正则回溯在十万文档上做，能把查询拖到超时。
2. **循环有计数器**。Painless 在编译期为循环插入计数，超过上限会抛异常终止。所以「死循环把节点挂死」这条风险被降低了，但**它不会救你的超时**——一个合法的百万次循环照样能把查询打爆。这属于「不会 hang，但会很慢」。

还有一个实践问题：**脚本读字段的方式会影响性能**。

```painless
// ✅ 走 doc_values，列式存储，快
doc['amount'].value

// ⚠️ 取全部值，多值字段会有 GC 与分配开销
doc['tags'].values

// ❌ 走 _source 解析，慢一个量级，且只适合 fetch 阶段
params._source.amount
```

`doc['x'].value` 依赖 **doc_values**。`text` 类型默认不生成 doc_values，所以：

```painless
doc['title'].value  // 报错：fielddata is disabled on text fields by default
```

除非给 `title` 建了 `keyword` 子字段，否则不要想着在脚本里读它。

## 四、Runtime Fields：查时的 schema

Runtime Field（7.11 引入）就是「把脚本注册成一个字段」。

在 mapping 里定义：

```json
PUT orders/_mapping
{
  "runtime": {
    "day_of_week": {
      "type": "keyword",
      "script": {
        "source": "emit(doc['created_at'].value.dayOfWeekEnum.getDisplayName(TextStyle.FULL, Locale.ROOT))"
      }
    },
    "net_amount": {
      "type": "double",
      "script": {
        "source": "emit(doc['amount'].value - doc['discount'].value)"
      }
    }
  }
}
```

也可以只在一次查询里临时定义：

```json
POST orders/_search
{
  "runtime_mappings": {
    "net_amount": {
      "type": "double",
      "script": { "source": "emit(doc['amount'].value - doc['discount'].value)" }
    }
  },
  "query": { "range": { "net_amount": { "gte": 100 } } },
  "fields": ["net_amount", "created_at"],
  "size": 10
}
```

要点：

- **`emit()` 每文档调用一次**，产出字段值。多值字段可以多次 `emit()`。
- **`fields` 才返回 runtime 字段**；`_source` 里没有它（`_source` 是原始文档的副本）。如果客户端用 `_source` 取字段，拿不到。
- **可以被查询、聚合、排序**——这是它和 `script_fields` 的根本区别。
- **不写索引，没有倒排、没有 doc_values、没有索引结构**。查询时就是「逐文档算一遍」。所以它不能加速检索，只能「让不存在的东西能被查」。
- 类型必须声明（`boolean`/`date`/`double`/`geo_point`/`ip`/`keyword`/`long`，8.x 还有 `lookup` 等新类型），`type` 决定 `emit` 的值怎么被解释。

### 4.1 `source` 形态的 runtime field：影子覆盖

Runtime field 还有第二种定义方式：`source` 指向 `_source` 里的某个字段，用来**影子覆盖**。

```json
"amount_original": {
  "type": "double",
  "source": { "field": "amount" }
}
```

这个能力在**字段迁移**时非常有用：老的 mapping 里 `amount` 是 `long`（分），新的想按 `double`（元）用，但历史数据是分。可以在过渡期定义 `amount_yuan` 这个 runtime field 做换算，等 reindex 完成再删掉。缺点是它同样走查时计算。

### 4.2 它到底贵在哪

Runtime field 的开销是三段叠加的：

1. **每文档脚本执行**：一次查询命中 N 条，就要算 N 次（如果查询里用了它，还要在 filter/agg 里算）。
2. **聚合/排序会物化**：对 runtime field 做 `terms` 聚合或 `sort`，ES 需要在内存里构造临时结构（不是 doc_values，图省事的地方会直接爆内存）。
3. **深分页放大**：`from/size` 越大，参与排序的行越多，runtime 字段计算次数线性上升。

所以实践原则：**runtime field 只用于「低频、小范围、过渡期」的查询**。高 QPS 的列表页、大范围的聚合、排序字段，一律走 index-time 计算。

## 五、正确的用法：Ingest Pipeline vs Runtime Field

如果这个派生字段要**长期存在且被频繁查询**，正确解法是在入库时算好：

```json
PUT _ingest/pipeline/orders_enrich
{
  "processors": [
    {
      "script": {
        "source": "ctx.day_of_week = ctx.created_at.toZonedDateTime().dayOfWeekEnum.getDisplayName(TextStyle.FULL, Locale.ROOT);"
      }
    }
  ]
}
```

（ingest script 上下文用 `ctx`，不是 `doc`——这是第二个常见混淆点。）

选型上我一般用这张表判断：

| 诉求 | 方案 | 理由 |
|---|---|---|
| 字段长期存在、高频查询/聚合 | ingest pipeline 计算 + 正常字段 | 写入一次，查询零成本 |
| 字段只是临时兼容（改名、单位换算） | runtime field | 免 reindex，可随时删 |
| 只是返回时算一个展示值 | `script_fields` | 不进索引、不落盘 |
| 逻辑要用到多个字段、且每次查询不同 | runtime field（按查询定义） | 同一份脚本，参数化 |
| 需要对字段做全文检索 | **必须写入索引** | runtime field 没有倒排 |

## 六、性能红黑榜

**该用：**

- 过渡期的字段兼容、单位换算；
- 低频的运营分析（几万条以内、非列表页）；
- 一次性回填前的验证（先用 runtime field 看结果，再决定要不要 reindex）；
- 少量文档上的复杂打分（`script_score`），且能接受成本。

**别用：**

- 高频搜索的 filter/sort（查询里带 `sort: net_amount` 的，一天几百万次的）；
- 大基数 `terms` 聚合上的 runtime field；
- `script_fields` 放进列表页（每页 20 条看着没事，但每个 hit 一次脚本，加上深分页和副本放大）；
- 用脚本做「字符串拼接 + 匹配」，这本来该是分词器和倒排索引的活。

一个量化的感觉：**同样一个「价格打折」计算，ingest 时算一次的成本接近 0，查询时算的成本是「每次查询 × 命中数 × 副本数」**。10 万命中、3 个副本、一天 10 万次查询，这个乘法做出来是天文数字——而它本来只要写一次。

## 七、Java 客户端落地

用官方 8.x Java Client。先把 stored script 固化下来（低层 RestClient 最稳）：

```java
RestClient rest = RestClient.builder(HttpHost.create("http://localhost:9200")).build();

Request req = new Request("PUT", "/_scripts/net_amount");
req.setJsonEntity("""
    {
      "script": {
        "lang": "painless",
        "source": "emit(doc['amount'].value - doc['discount'].value)"
      }
    }
    """);
rest.performRequest(req);
```

查询里用 `script` 查询（参数化）：

```java
Query scriptQuery = QueryBuilders.scriptQuery(
    new Script(
        ScriptType.INLINE, "painless",
        "doc['amount'].value - doc['discount'].value >= params.min",
        Map.of("min", 100)
    )
);

SearchResponse<Void> resp = client.search(s -> s
        .index("orders")
        .query(scriptQuery)
        .size(20),
    Void.class);
```

按 runtime field 排序（注意这是「查时计算」，务必控制 `size` 与命中量）：

```java
ScriptSortBuilder sort = new ScriptSortBuilder(
    new Script(ScriptType.INLINE, "painless",
        "doc['amount'].value - doc['discount'].value", Map.of()),
    ScriptSortType.NUMBER
).order(SortOrder.DESC);
```

在搜索里临时声明 runtime mapping（typed client 的 builder 名称会随小版本变化，建议以 IDE 补全为准；核心是 `runtimeMappings` 这个字段）：

```java
SearchRequest request = SearchRequest.of(s -> s
    .index("orders")
    .runtimeMappings("net_amount", rt -> rt
        .long_(l -> l.script(sc -> sc
            .source("emit(doc['amount'].value - doc['discount'].value)")
            .lang("painless"))))
    .query(q -> q.range(r -> r.field("net_amount").gte(JsonData.of(100))))
    .fields(f -> f.field("net_amount"))
    .size(10)
);
```

调用方要记住的边界：**`fields` 才回 runtime 值**，`_source` 不会有；分页/排序时如果 `search_after` 依赖 runtime 字段，每次翻页都会重算。

## 八、七个坑

**坑 1：拼字符串传参。** 触发编译风暴，`Too many dynamic script compilations`。所有外部输入都走 `params`。

**坑 2：以为 `script_fields` 能排序。** 不能。要排序/聚合就上 runtime field，或者老老实实写入索引。

**坑 3：在 `text` 字段上 `doc['x'].value`。** 报 fielddata 错。要么用 `keyword` 子字段，要么 `fielddata=true`（内存炸弹，别开）。

**坑 4：runtime field 上做 `terms` 聚合。** 高基数字段会让节点内存飙升，甚至触发 circuit breaker。先用 `cardinality` 估一下基数，超过几万就不要这么干。

**坑 5：`_update_by_query` 里改 `ctx._source` 后忘了 `ctx.op`。** 默认 `index`，但如果逻辑上没变化可以写 `ctx.op = 'noop'` 省一次写入；想删除就 `ctx.op = 'delete'`。写错方向会让整个 reindex 行为变成灾难。

**坑 6：脚本里用 `params._source` 做过滤。** 只有 fetch 阶段能用，且在 filter 上下文不可用；而且 `_source` 是 JSON 反序列化，比 doc_values 慢得多。

**坑 7：升级后脚本行为变了。** Painless 的 allowlist 随版本收紧/放宽，`doc['x'].value` 的返回类型也可能从 `Number` 变成具体类型。**生产上把关键脚本纳入回归测试**（用同一批文档跑固定查询，断言结果哈希），升级前跑一遍。

## 九、面试追问

**Q1：Painless 和 `script_fields` 是什么关系？**
Painless 是语言；`script_fields` 是一个上下文。你可以用 Painless 写 `script_fields`，也可以写 `script` query、`scripted_metric`。上下文决定变量与可用 API。

**Q2：为什么 ES 不让我随便用脚本？**
两个原因：**安全**（沙箱，防 RCE）和**性能**（编译缓存会被打爆、每文档执行成本高）。`script.max_compilations_rate` 就是这两者的护栏。

**Q3：runtime field 和 `script_fields` 的性能差别？**
`script_fields` 只对**返回的 hit** 计算，发生在 fetch 阶段，不参与 query/agg/sort；runtime field 可以对**命中集**计算，参与 query/agg/sort，代价是「命中多少算多少」+ 排序/聚合时物化。所以「只展示」用 `script_fields`，「要查/要排」才用 runtime field。

**Q4：为什么我改了 mapping 加了 runtime field，`_source` 里还是没有？**
runtime field 不写 `_source`，它是「查时虚拟出来的」。要用 `fields` 参数取，或者让查询里显式 `_source: false` 减少传输。

**Q5：runtime field 能做全文检索吗？**
不能。它没有倒排索引，只有「算出来的值」。全文检索必须 index-time 写入并配置分词器。

**Q6：字段改类型，不想 reindex，怎么办？**
短期：runtime field 做一层转换（`source` 形态或 script 形态），双读兼容；长期：新建索引 + reindex + alias 切换。注意 runtime field 只能解决「读」，写路径还是会被旧 mapping 拒绝。

## 小结

Painless 和 runtime fields 解决了 ES 的一个结构性矛盾：**mapping 不可变，但业务字段一直在变**。它给出的答案是「查时计算」，代价是把成本从「一次写入」挪到了「每次查询」。

所以判断要不要用它，只需要问三个问题：

1. 这个字段是**临时**还是**长期**？长期的，写入时算。
2. 查询**多不多**？高频的，写入时算。
3. 需要**搜**还是只需要**算/排序**？需要搜的，必须写入索引。

剩下的，就是别让脚本变成性能黑洞：参数化（缓存稳定）、只在必要时用（成本可控）、升级前回归（行为不漂）。这三点做到，Painless 就是个好工具；做不到，它就是集群里最难排查的那类故障——因为 `_nodes/stats` 里的 `script.compilations` 曲线，往往要等用户投诉了才会被你看见。
