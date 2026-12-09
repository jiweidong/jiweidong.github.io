---
title: 【ES 实战】数据回填与修复深度实战：_update_by_query、ingest pipeline 与并发限流
date: 2026-12-09 08:00:00
tags:
  - Elasticsearch
  - 数据回填
  - painless
  - 运维
categories:
  - 中间件
author: 东哥
---

# 【ES 实战】数据回填与修复深度实战

## 前言

线上搜索集群永远会遇到这几件事：

- 新增了一个字段，历史文档全是 `null`，搜索结果里一半没有高亮。
- 某次写入 bug 把 `price` 写成了"分"，需要把 8000 万条文档除以 100。
- 分词器从 `standard` 换成 `ik_max_word`，需要重建索引。
- 上游补了一批商品类目，需要按 `category_id` 批量 enrich。

这些任务的共同点是：**要动存量数据，且不能停服**。Elasticsearch 给了两把工具——`_reindex` 和 `_update_by_query`，但很多人把它们当"一个按钮"，结果要么把集群打挂，要么改出一批脏数据。

这篇讲清楚三件事：什么时候用哪把工具、`_update_by_query` 的执行模型与坑、以及如何在生产上安全地做批量回填。

## 一、三把工具的分工

| 工具 | 做什么 | 是否读源 | 典型场景 |
|---|---|---|---|
| `_reindex` | 从索引 A 复制到索引 B | 是 | 改 mapping、改分片数、换分词器 |
| `_update_by_query` | 原地按 query 修改文档 | 是（读自身） | 字段补算、脏数据修复、加默认值 |
| `_bulk` | 按 `_id` 精确写 | 否 | 已知 id 的回填、外部数据导入 |
| ingest pipeline | 写入时做预处理 | — | 新数据加工；历史数据需配合上面三者 |

**决策树**：

```
需要改 mapping / 分词器 / 分片数？
├─ 是 → _reindex 到新索引 + alias 切换
└─ 否 → 只是改字段值？
   ├─ 数据量 < 1000 万且逻辑简单 → _update_by_query
   ├─ 数据量巨大 / 需要外部数据源 → 自建 bulk 回填（可断点续跑）
   └─ 只是新字段默认值 → 读时兜底 or _update_by_query
```

**关键认知**：`_reindex` 和 `_update_by_query` 都是**基于 scroll 的读 + bulk 的写**，它们的资源模型和一次全量扫描完全一样。区别只是写回哪里。

## 二、_update_by_query 的执行模型

它的内部流程：

```
1. 对 query 做一次 search（默认 scroll size=1000，受 scroll_size 控制）
2. 取回 _source + _version
3. 在协调节点执行 script，生成新 _source
4. 用 bulk 写回，每条带 if_seq_no/if_primary_term（乐观锁）
5. 版本冲突 → 重试（默认 conflicts=abort，直接失败）
```

注意第 4 步：**它走的是索引（index）操作而不是 update 操作**，也就是"整条文档重写"。这意味着：

- `_source` 必须开启（`_source: false` 的索引无法用）。
- 每次都会生成新的 segment，触发 merge。
- 会消耗完整的 indexing 开销（分析、倒排、doc_values）。

### 基本用法

```json
POST /products/_update_by_query?wait_for_completion=false
{
  "query": { "term": { "status": "legacy" } },
  "script": {
    "source": "ctx._source.price = ctx._source.price / 100.0; ctx._source.currency = 'CNY'",
    "lang": "painless"
  },
  "conflicts": "proceed",
  "max_docs": 1000000,
  "slices": "auto",
  "requests_per_second": 500
}
```

返回一个 `task` id，然后用：

```
GET /_tasks/<task_id>
```

看进度。

### 参数逐个说

| 参数 | 作用 | 生产建议 |
|---|---|---|
| `conflicts` | `abort`（默认）/`proceed` | 有并发写就设 `proceed`，但要统计冲突数 |
| `max_docs` | 最多处理多少条 | 分批跑，别一次全量 |
| `slices` | 并行切片数 | `auto` 或 = 主分片数，别超过 CPU×1.5 |
| `requests_per_second` | 限流（每秒请求数，-1 不限） | 按集群余量给，先压测 |
| `scroll_size` | 每批读取条数 | 默认 1000，大文档调到 500 |
| `wait_for_completion` | 同步/异步 | 生产**必须 false**，避免 HTTP 超时 |
| `pipeline` | 指定 ingest pipeline | 回填时复用写入加工逻辑 |
| `refresh` | 完成后是否 refresh | 大批量建议 `false`，最后手动 refresh |

**`wait_for_completion=false` 是硬要求**。同步模式下，一个几千万文档的任务会跑几十分钟，Nginx/网关早就 504 了，客户端断开后任务还在跑，你却以为失败了，于是再发一次——两个任务并发改同一批文档，冲突爆炸。

## 三、painless 脚本的边界

### 3.1 `ctx._source` vs `ctx.op`

```painless
// 修改字段
ctx._source.tags.add('clearance');

// 删除文档（注意：是 delete，不是 noop）
if (ctx._source.stock == 0) {
  ctx.op = 'delete';
}

// 跳过（不写回，节省 IO）
if (ctx._source.containsKey('price_cents')) {
  ctx.op = 'none';
}
```

`ctx.op='none'` 是性能优化关键：**不满足条件的文档直接跳过，不产生写回**。10 万条里只有 1000 条需要改，用 `none` 能省 99% 的写开销。

### 3.2 数值类型陷阱

```painless
// ❌ 危险：整数除法
ctx._source.price = ctx._source.price / 100;      // 1999 → 19，丢了 0.99

// ✅ 正确
ctx._source.price = ctx._source.price / 100.0;    // double
```

painless 是动态类型，但 `int / int` 依然是整数除法。更隐蔽的是 `float` 字段读出来是 `Float`，参与运算后可能变 `double`，写回时又被截断。

### 3.3 空值与缺失

```painless
// ❌ NPE：字段不存在时 ctx._source.xxx 抛异常
ctx._source.discount = ctx._source.discount * 0.9;

// ✅
if (ctx._source.discount != null) {
  ctx._source.discount = ctx._source.discount * 0.9;
} else {
  ctx._source.discount = 1.0;
}
```

painless 里访问不存在的字段会抛 `NullPointerException`，整个任务会以 `failures` 结束（但已经处理的部分不会回滚）。

### 3.4 不允许的操作

painless 在 `_update_by_query` 上下文里**不能**：

- 访问网络、读写文件（sandbox 限制）
- 调用 `System.*`
- 创建新字段类型冲突（比如把 `long` 写成 `string` → `mapper_parsing_exception`）
- 修改 `_id`（只能删了重写）

## 四、ingest pipeline：把加工逻辑前置

如果回填逻辑比较复杂（grok 解析、enrich、日期格式化），用 script 写会很难维护。更好的方式是把逻辑放进 ingest pipeline，`_update_by_query` 只负责"触发"：

```json
PUT _ingest/pipeline/product-enrich
{
  "processors": [
    { "set": { "field": "currency", "value": "CNY", "if": "ctx.currency == null" } },
    { "convert": { "field": "price", "type": "double", "ignore_failure": true } },
    {
      "script": {
        "source": "ctx.price_cents = Math.round(ctx.price * 100)",
        "if": "ctx.price != null"
      }
    },
    {
      "enrich": {
        "policy_name": "category_policy",
        "field": "category_id",
        "target_field": "category",
        "ignore_missing": true
      }
    },
    {
      "remove": {
        "field": "internal_debug",
        "ignore_missing": true
      }
    }
  ],
  "on_failure": [
    { "set": { "field": "ingest_error", "value": "{{ _ingest.on_failure_message }}" } }
  ]
}
```

配合：

```json
POST /products/_update_by_query?pipeline=product-enrich&wait_for_completion=false
{ "query": { "match_all": {} }, "max_docs": 500000 }
```

**注意**：`on_failure` 一定要配。否则一条文档解析失败，整个 bulk 批次里那条会进 `failures`，虽然不影响其他文档，但你不知道有多少条被跳过了。

调试 pipeline 用 `_simulate`：

```json
POST _ingest/pipeline/product-enrich/_simulate
{
  "docs": [
    { "_source": { "price": "19.99", "category_id": 7 } },
    { "_source": { "price": null } }
  ]
}
```

## 五、并发与限流：别把集群打挂

### 5.1 三个资源维度

| 维度 | 消耗方 | 保护手段 |
|---|---|---|
| CPU | script 执行 + 分析 + merge | `requests_per_second`、`slices` 限制 |
| 堆内存 | scroll 上下文、聚合桶 | `scroll_size` 调小、避免大 doc |
| 磁盘 IO | 新 segment 写入 + merge | 关 refresh、错峰、限速 |
| 版本冲突 | 并发写 | `conflicts=proceed` + 错峰 |

### 5.2 `slices` 怎么设

`slices=auto` 会按主分片数切片。经验值：

```
slices = min(主分片数, 数据节点数 × 1.5)
```

8 数据节点、12 主分片 → `slices=12` 比较合适。设成 100 会让协调节点成为瓶颈（每个 slice 一个线程 + 一个 scroll 上下文）。

### 5.3 `requests_per_second` 怎么定

它是**每秒的批量请求数**，不是文档数。每批 `scroll_size` 条，所以实际吞吐 ≈ `requests_per_second × scroll_size` 文档/秒。

保守起步：先设为 `-1` 跑 1 分钟，看 `_nodes/stats` 的 CPU 和 `indexing_pressure`，再按 50% 余量回退。或者反过来：目标"不超过集群 30% 的写能力"。

### 5.4 冲突处理

```json
{ "conflicts": "proceed" }
```

返回体里会有 `version_conflicts`。这个数字要采集：

- 少量冲突（< 1%）：正常，并发写导致。
- 大量冲突（> 10%）：说明回填期间业务在频繁改同一批文档，应该错峰或缩小 query 范围。

**不要用 `conflicts=abort` 做全量任务**，一条冲突就整个任务失败，前面跑的全白费。

## 六、Java 侧完整实现

用官方 `elasticsearch-java` 8.x 客户端：

```java
@Service
public class BackfillService {

    private final ElasticsearchClient es;

    public String startPriceFix(String index) throws IOException {
        Script script = new Script.Builder()
            .source("if (ctx._source.price != null) { ctx._source.price = ctx._source.price / 100.0; }")
            .lang("painless")
            .build();

        UpdateByQueryRequest req = new UpdateByQueryRequest.Builder()
            .index(index)
            .query(q -> q.range(r -> r.field("price").gt(JsonData.of(1000))))
            .script(script)
            .conflicts(Conflicts.Proceed)
            .maxDocs(2_000_000L)
            .slices(JsonData.of("auto"))
            .requestsPerSecond(500f)
            .waitForCompletion(false)
            .refresh(false)
            .build();

        UpdateByQueryResponse resp = es.updateByQuery(req);
        String taskId = resp.task();
        log.info("backfill started, task={}", taskId);
        return taskId;
    }

    /** 轮询任务，带退避；不要用固定 1s 死循环 */
    public TaskProgress poll(String taskId) throws Exception {
        long sleep = 500;
        while (true) {
            GetTaskResponse t = es.tasks().get(g -> g.taskId(taskId));
            TaskInfo info = t.task();
            if (info == null) {
                return TaskProgress.done();     // 任务已结束且被清理
            }
            TaskProgress p = new TaskProgress(
                info.status().get("total").to(Integer.class),
                info.status().get("created").to(Integer.class),
                info.status().get("updated").to(Integer.class),
                info.status().get("version_conflicts").to(Integer.class),
                info.status().get("failures").to(java.util.List.class).size(),
                info.status().get("deleted").to(Integer.class)
            );
            log.info("progress {}", p);
            if (info.completed()) {
                return p;
            }
            // 指数退避，最长 5s
            Thread.sleep(sleep);
            sleep = Math.min(5000, (long) (sleep * 1.5));
        }
    }
}
```

轮询的三个纪律：

1. **必须退避**。固定 1s 轮询在 20 个并发任务时会打爆 `_tasks` API。
2. **必须处理 task 不存在**。任务完成后 `_tasks` 会保留一段时间后被清理，返回 404 是正常结束，不是失败。
3. **必须看 `failures`**。任务 `completed=true` 不代表成功，可能有几万条失败。

## 七、断点续跑：什么时候不能靠 _update_by_query

`_update_by_query` 有 `max_docs`，但它**没有"从哪里继续"的概念**。如果你用 `max_docs=100万` 跑完了，想跑下一百万，只能改 query 条件（比如按 `_id` range 或时间范围）。

更可靠的做法是自建回填：

```java
public void backfillByRange(String index, long fromId, long toId, int batch) {
    for (long cursor = fromId; cursor < toId; cursor += batch) {
        final long lo = cursor, hi = cursor + batch;
        List<Product> rows = loadFromDb(lo, hi);        // 从 MySQL 读
        if (rows.isEmpty()) continue;

        BulkRequest.Builder br = new BulkRequest.Builder();
        for (Product p : rows) {
            br.operations(op -> op.index(i -> i
                .index(index)
                .id(String.valueOf(p.getId()))
                .document(toDoc(p))));
        }
        BulkResponse resp = es.bulk(br.build());
        if (resp.errors()) {
            handleBulkErrors(resp);                     // 见下节
        }
        checkpoint.save(index, hi);                     // 断点落库
    }
}
```

自建的好处：可控的分批、可断点、可重跑单个区间、可对照源库做行级校验。坏处是要处理 bulk 的部分失败。

## 八、bulk 部分失败：必须逐条看

这是最容易埋雷的地方：

```java
if (resp.errors()) {
    for (BulkResponseItem item : resp.items()) {
        if (item.error() != null) {
            int status = item.status();
            if (status == 429) {
                // 背压：退避重试
                backoff();
                retryQueue.add(item);
            } else if (status >= 500) {
                retryQueue.add(item);               // 可重试
            } else {
                // 4xx：mapping 冲突、文档过大、字段类型错 → 死信
                deadLetter.save(item.id(), item.error().reason());
            }
        }
    }
}
```

分类规则：

| 状态码 | 含义 | 处理 |
|---|---|---|
| 429 | `es_rejected_execution_exception`（队列满） | 指数退避重试，降并发 |
| 400 | `mapper_parsing_exception`、`illegal_argument_exception` | 死信，人工修数据 |
| 404 | 索引不存在 | 立刻失败，别重试 |
| 409 | 版本冲突 | 覆盖重试（如果业务允许） |
| 503 | 主分片不可用 | 退避重试 |

**`resp.errors()` 为 true 时，HTTP 状态码仍是 200**。只判断 HTTP 200 就以为成功，是批量回填最经典的 bug。

## 九、回填期间的保护措施

```json
// 1. 临时降低 refresh 频率（回填期间不需要实时可见）
PUT /products/_settings
{ "index": { "refresh_interval": "-1" } }

// 2. 副本设为 0（回填完再恢复）
PUT /products/_settings
{ "index": { "number_of_replicas": 0 } }

// 3. 回填完成后手动 refresh
POST /products/_refresh
```

⚠️ **副本设 0 期间没有冗余**，节点挂了就丢数据。只在"可重跑的回填"上这么做，并且控制在小时级。

⚠️ **不要设 `translog.durability=async`**。虽然能提速，但崩溃时会丢最多 5s 的写入。回填数据丢了你还得再跑一遍，得不偿失。

## 十、六个生产坑

| 坑 | 现象 | 解法 |
|---|---|---|
| 同步等待任务完成 | 网关 504，任务其实还在跑 | `wait_for_completion=false` + task 轮询 |
| 忽略 `version_conflicts` | 部分文档没改成 | `conflicts=proceed` + 事后按 query 复查 |
| painless 整数除法 | 价格全变成整数 | 用 `100.0` 或显式 `double` |
| 字段类型冲突 | `mapper_parsing_exception`，部分失败 | 先 `_simulate`，确认字段类型 |
| `slices` 过大 | 协调节点 CPU 打满，任务反而更慢 | `min(主分片, 节点×1.5)` |
| `refresh_interval` 没恢复 | 搜索延迟从 1s 变成"不知道" | 回填后必须显式恢复，写进 runbook |
| 没关副本就全量回填 | merge 压力翻倍，集群变黄 | 先降副本，回填后恢复 |
| 用 `_update_by_query` 改 `_id` | 改不了 | 必须 delete + index |

## 十一、验证：回填完怎么确认没漏

三条 SQL/DSL 交叉验证：

```json
// 1. 目标状态应该为 0
GET /products/_count
{ "query": { "bool": { "must_not": { "exists": { "field": "currency" } } } } }

// 2. 抽样对比源库
GET /products/_search
{ "size": 20, "query": { "function_score": { "random_score": {} } } }

// 3. 聚合校验（金额总和应该等于源库总和 / 100）
GET /products/_search
{
  "size": 0,
  "aggs": { "total": { "sum": { "field": "price" } } }
}
```

第 3 条最有用：**总量对账**能发现"漏了一批"或"重复算了一次"。

## 十二、面试追问

**Q1：`_update_by_query` 和 `_reindex` 的本质区别？**
两者都是 scroll + bulk。区别是写入目标：前者写回原索引（原地改），后者写到新索引（可换 mapping/分片）。所以"改 mapping"必须用 `_reindex`，"改字段值"可以用 `_update_by_query`。

**Q2：为什么 `_update_by_query` 会消耗大量磁盘？**
因为它按"整条文档重写"实现，每次都产生新 segment，旧文档标记删除，等待 merge 回收。批量越大，merge 压力越大，磁盘峰值可能是数据量的 1.5~2 倍。

**Q3：`conflicts=abort` 和 `proceed` 的区别？**
`abort` 遇到第一个版本冲突就整个任务失败（已处理的不回滚）；`proceed` 跳过冲突文档继续，最后在响应里报告 `version_conflicts` 数量。

**Q4：怎么保证回填不重复执行导致数据被算两次？**
回填脚本必须**幂等**：用 `ctx._source.x = f(原始值)` 而不是 `x += delta`。或者先判断目标状态是否已达成（`ctx.op='none'`）。绝对不要写"累加"型脚本。

**Q5：回填期间业务还在写，会不会互相覆盖？**
会。`_update_by_query` 基于读到的 `_source` 重写整条文档，如果业务在读取后、写回前修改了别的字段，会被覆盖。缓解：缩小 query 范围、错峰、或改用"只更新指定字段"的 `_update` API（但性能差很多）。

**Q6：`requests_per_second=-1` 是什么含义？**
不限流，全速跑。只建议在空集群或维护窗口使用。

## 结语

批量回填的难点不在 API，而在**资源控制与幂等性**。记住四句话：

1. 改 mapping 用 `_reindex`，改值用 `_update_by_query`。
2. 生产必须 `wait_for_completion=false` + task 轮询 + 退避。
3. 脚本必须幂等，必须处理 null，必须注意整数除法。
4. `bulk` 的 200 不代表成功，必须逐条看 `items[].error`。

把这四条写进 runbook，回填就只是个体力活，而不是事故。
