---
title: 【Java AI】RAG 索引路由与查询分类深度实战：多知识库检索的准确率与成本平衡
date: 2026-11-30 08:00:00
tags:
  - Java
  - AI
  - RAG
  - Spring AI
  - 检索增强
  - 索引路由
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】RAG 索引路由与查询分类深度实战

## 前言

第一版 RAG 通常是这样的：所有文档塞进一个 `VectorStore`，用户问什么就 `topK=5` 检索，拼进 prompt。

单知识库、几百份文档时，这能跑得不错。但企业场景很快会变成：

- 产品文档 8000 篇、历史工单 20 万条、合同法务 3000 份、内部 Wiki 1.5 万页、代码库索引 40 万个 chunk；
- 每个域有独立的权限边界（工单只有客服能看，合同只有法务能看）；
- 每个域的语料风格完全不同（工单是短对话，合同是长条款，代码是标识符密集）。

塞进一个索引的后果是**召回污染**：用户问"退款多久到账"，top-5 里混进两条合同条款和一段代码注释，因为它们在向量空间里离得很近；同时 topK 被无用的域占满，真正该召回的工单反而排在第 6。

解法不是"加大 topK"（成本线性上涨、噪声更多），而是**先路由，再检索**：判断这个问题属于哪个域，只在相关索引里检索，并且为每个域配置不同的检索参数。

这篇文章讲三层路由的设计、分类器选型、Java 落地代码和评测方法。

## 一、为什么路由比"大索引 + 更大 topK"更划算

假设 5 个索引，每个 20 万 chunk，单索引 topK=5：

| 方案 | 每次检索扫描的候选 | 噪声来源 | 备注 |
|---|---|---|---|
| 单一大索引 topK=5 | 100 万 chunk 的 HNSW 图 | 跨域噪声占满名额 | 图更大，单次查询反而更慢 |
| 单一大索引 topK=25 | 同上 | 噪声更多，重排成本 ×5 | 靠重排"救"，但重排也可能被骗 |
| 路由后单索引 topK=5 | 20 万 chunk 的图 | 仅域内噪声 | 查询更快、更准、更便宜 |
| 路由后 top-2 索引 topK=5 | 40 万 | 可控 | 兜底策略，见第五节 |

三个隐性收益经常被低估：

1. **索引变小 → 查询变快**。HNSW 的搜索复杂度大致随 `log(N)` 增长，但内存局部性与图的分层结构让大图的常数项明显更差；把 100 万拆成 5 个 20 万，单次查询的 P99 通常能降 30%~50%。
2. **参数可以按域调**。合同需要 `topK=8` + 长 chunk（800 token），工单需要 `topK=3` + 短 chunk（200 token）+ 时间衰减。统一索引只能取折中值。
3. **权限天然对齐**。路由到"工单索引"就意味着带上"客服域"的 ACL 过滤条件，比在统一索引里做复杂的 `metadata` 过滤更不容易漏。

## 二、三层路由模型

```
用户 query
   │
   ├─① 查询分类：意图/领域/是否可回答
   │      → domain=refund, confidence=0.86, needClarify=false
   │
   ├─② 索引选择：top-k 索引 + 权重
   │      → [ticket(0.7), product_doc(0.3)]
   │
   └─③ 检索参数：topK / 阈值 / 过滤 / 混合权重
          → ticket: topK=5, hybrid α=0.6, recency=90d
```

### 2.1 第一层：查询分类

分类的目标不是"打标签"，而是回答三个问题：

1. **属于哪个域**（多标签，允许多个）；
2. **置信度多少**（决定是否 fallback 到全库）；
3. **是否根本不该检索**（闲聊、越权请求、需要澄清的模糊问题）。

分类器选型对比：

| 方案 | 延迟 | 成本 | 准确率 | 适用 |
|---|---|---|---|---|
| 关键词/正则规则 | <1ms | 0 | 低（脆） | 兜底、强特征词（"合同编号"） |
| 小模型分类（bge-small 微调 / SetFit） | 5~15ms | 极低 | 高（有标注时） | 域固定、量大 |
| 向量原型匹配（每域若干示例向量） | 10~30ms | 低 | 中高 | 冷启动、域经常新增 |
| LLM zero-shot 分类 | 200~800ms | 高 | 高但抖动 | 长尾、兜底、离线标注 |
| 混合：规则 → 原型 → LLM | 自适应 | 低 | 最高 | 生产推荐 |

生产上我基本都用混合：**规则先拦强特征，原型匹配算相似度，只有 margin 不够时才调 LLM**。这样 80% 的请求在 30ms 内完成路由，只有 20% 付 LLM 的钱。

### 2.2 第二层：索引选择

索引注册表是这一层的核心数据结构：

```java
public record IndexProfile(
        String indexId,
        String domain,
        String description,          // 给 LLM 分类器看的自然语言描述
        List<float[]> exemplars,     // 每域 5~20 条典型问题的向量
        String aclScope,             // 权限域标识
        int defaultTopK,
        double hybridAlpha,          // 0=纯向量, 1=纯 BM25
        Duration freshness          // 语料时效，用于时间衰减
) {}
```

选择逻辑：

```java
public List<Route> route(float[] queryVec, double minScore, int maxIndexes) {
    List<Route> scored = new ArrayList<>();
    for (IndexProfile p : registry.all()) {
        double best = p.exemplars().stream()
                .mapToDouble(e -> cosine(queryVec, e))
                .max().orElse(0);
        if (best >= minScore) {
            scored.add(new Route(p, best));
        }
    }
    scored.sort(Comparator.comparingDouble(Route::score).reversed());
    return scored.stream().limit(maxIndexes).toList();
}
```

三个必须加的工程细节：

- **先验权重**：`product_doc` 的流量占 70%，可以给它一个 `+0.03` 的先验，避免"所有问题都被路由到工单"；
- **最低分门限与 margin**：最高分 < `minScore` 或 top1-top2 差值 < `margin`（比如 0.05）时，说明路由不确定 → 取 top-2 或直接全库；
- **路由结果缓存**：同一 query 的重复率在客服场景能到 30%+，用 `Caffeine` 缓存 `hash(query) → routes`，TTL 5 分钟，能省掉大量分类开销。

### 2.3 第三层：参数选择

| 域 | chunk 长度 | topK | hybrid α | 特殊处理 |
|---|---|---|---|---|
| 产品文档 | 400 | 5 | 0.7 | 标题加成 |
| 历史工单 | 200 | 3 | 0.5 | 时间衰减（90 天半衰） |
| 合同 | 800 | 8 | 0.8 | 条款号精确匹配优先 |
| 代码 | 300 | 6 | 0.4 | 标识符分词（camelCase 拆词） |

"每个域一套参数"是路由最大的实际收益之一。统一 topK=5 时，合同类问题召回不足、工单类问题噪声过多，两个问题同时存在且无法用同一个值解决。

## 三、Java 落地：并行检索 + RRF 融合

Spring AI 的 `VectorStore` 是一个接口，多索引就是多个实现实例（不同集合/不同后端）。核心流程用虚拟线程并行：

```java
@Service
public class RoutedRetriever {

    private final QueryClassifier classifier;
    private final Map<String, VectorStore> stores;   // indexId -> store
    private final Map<String, IndexProfile> profiles;

    public List<Document> retrieve(String query, UserContext ctx) {
        Classification c = classifier.classify(query);
        List<Route> routes = c.confident()
                ? c.routes()
                : List.of(new Route(profiles.get("product_doc"), 0.5),
                          new Route(profiles.get("ticket"), 0.5));   // 兜底

        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            List<StructuredTaskScope.Subtask<List<Document>>> tasks = routes.stream()
                    .map(r -> scope.fork(() -> searchOne(r, query, ctx)))
                    .toList();
            scope.joinUntil(Instant.now().plusMillis(800));
            return rrf(tasks.stream().map(StructuredTaskScope.Subtask::get).toList(), 60);
        } catch (Exception e) {
            return searchOne(new Route(profiles.get("product_doc"), 1.0), query, ctx); // 降级
        }
    }

    private List<Document> searchOne(Route r, String query, UserContext ctx) {
        IndexProfile p = r.profile();
        SearchRequest req = SearchRequest.builder()
                .query(query)
                .topK(p.defaultTopK())
                .similarityThreshold(0.35)
                .filterExpression("acl_scope == '" + p.aclScope() +
                                  "' && tenant_id == '" + ctx.tenantId() + "'")
                .build();
        return stores.get(p.indexId()).similaritySearch(req);
    }

    /** Reciprocal Rank Fusion：只依赖排名，不依赖不同后端的分数尺度 */
    static List<Document> rrf(List<List<Document>> lists, int k) {
        Map<String, Double> score = new HashMap<>();
        Map<String, Document> byId = new HashMap<>();
        for (List<Document> list : lists) {
            for (int i = 0; i < list.size(); i++) {
                Document d = list.get(i);
                byId.putIfAbsent(d.getId(), d);
                score.merge(d.getId(), 1.0 / (k + i + 1), Double::sum);
            }
        }
        return score.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
                .limit(8)
                .map(e -> byId.get(e.getKey()))
                .toList();
    }
}
```

四个设计决策值得展开：

1. **为什么用 RRF 而不是加权平均分数**——不同索引可能是不同后端（ES 的 `_score`、Qdrant 的 cosine、pgvector 的距离），**分数尺度不可比**。RRF 只用排名，天然跨后端。代价是丢掉了"绝对相关性"信息，所以要在最后一层加重排模型补回来。
2. **为什么 `joinUntil` 而不是无限等**——路由的本质是"用更少的检索换更快的响应"，如果某个索引慢到 800ms，它带来的收益远小于拖垮 P99 的损失。超时后取已完成的部分（`ShutdownOnSuccess` 或收集已完成的 subtask）。
3. **为什么过滤条件里带 `tenant_id`**——路由到正确索引 ≠ 有权看。ACL 必须在检索时下推，不能检索完再过滤（后过滤会导致召回不足，甚至"零结果"）。
4. **为什么 `topK=8` 收口**——多路融合后会膨胀（2 路 × 5 = 10 条，去重后 8 条），必须统一收口再进 prompt，否则 token 预算失控。

## 四、分类器实现：向量原型 + LLM 兜底

```java
public class HybridClassifier implements QueryClassifier {

    private final EmbeddingModel embeddingModel;
    private final ChatClient chatClient;
    private final List<IndexProfile> profiles;
    private final double minScore = 0.42;
    private final double margin    = 0.05;

    @Override
    public Classification classify(String query) {
        // 1) 规则层：强特征直接命中，成本 0
        String q = query.toLowerCase();
        if (q.matches(".*(合同|条款|甲方|乙方).*")) {
            return Classification.of("contract", 0.95);
        }
        if (q.contains("报错") || q.contains("异常")) {
            return Classification.of("ticket", 0.9);
        }

        // 2) 原型层：与每个域的示例向量比相似度
        float[] v = embeddingModel.embed(query);
        List<Route> routes = profiles.stream()
                .map(p -> new Route(p, p.exemplars().stream()
                        .mapToDouble(e -> cosine(v, e)).max().orElse(0)))
                .sorted(Comparator.comparingDouble(Route::score).reversed())
                .toList();

        Route top1 = routes.get(0);
        Route top2 = routes.size() > 1 ? routes.get(1) : null;

        // 3) 置信度判定：分数够高且领先明显，直接用
        if (top1.score() >= minScore &&
            (top2 == null || top1.score() - top2.score() >= margin)) {
            return Classification.confident(List.of(top1));
        }

        // 4) 兜底：让 LLM 在候选域里做单选（不是开放式分类）
        String answer = chatClient.prompt()
                .system("""
                        你是知识域路由分类器。只能从给定候选域中选一个，无法判断输出 UNKNOWN。
                        候选域：
                        %s
                        """.formatted(describe(profiles)))
                .user(query)
                .call()
                .content();

        return "UNKNOWN".equals(answer.trim())
                ? Classification.uncertain(routes.stream().limit(2).toList())
                : Classification.confident(List.of(byDomain(answer.trim())));
    }
}
```

两个反直觉的经验：

- **LLM 只做"候选域内单选"，不要让它开放式分类**。开放式分类会幻觉出不存在的域，而且无法约束输出格式；给定 5 个候选 + `UNKNOWN` 选项，准确率显著更高，还能用 `temperature=0` 稳定住。
- **`UNKNOWN` 必须有出口**。没有拒识能力的分类器，会把 100% 的输入硬塞进某个域——这比"走全库"危险得多，因为用户会拿到"看起来有依据但完全无关"的答案。

## 五、路由错了会怎样：代价不对称

这是整个设计里最容易被忽略的一点：**分类错误不是对称的**。

| 情况 | 后果 | 严重度 |
|---|---|---|
| 该路由到 A，路由到 B（B 里有相近内容） | 答案部分相关 | 中 |
| 该路由到 A，路由到 B（B 完全不相关） | 答案胡说或"未找到" | 高 |
| 该路由到 A，路由到 A+B | 少量噪声，重排可救 | 低 |
| 该路由到 A，路由到全库 | 召回可能更差但通常不崩 | 低 |
| 不该检索（闲聊/越权），却检索了 | 幻觉 + 越权风险 | 最高 |

因此策略应该是**偏向"多召回"而不是"精确召回"**：

- 置信度不足 → 取 top-2 或全库；
- top-1 与 top-2 分数接近 → 两个都查（RRF 融合）；
- 高敏域（合同、财务）→ 路由错误代价更高，可考虑直接纳入"必查集合"，不做单点路由。

反过来，**成本控制靠的是"限制索引数上限"而不是"提高路由精度"**：`maxIndexes=2` 就能把最坏情况的成本压住，同时保留兜底能力。

## 六、评测：路由是独立可测的组件

很多人把路由和端到端效果混在一起评，导致"效果不好"时无法归因。正确做法是**分层评**：

| 层 | 指标 | 目标 | 方法 |
|---|---|---|---|
| 路由层 | top-1 准确率 / top-2 覆盖率 | 85% / 96% | 标注 500 条 query → domain |
| 检索层 | Recall@5 / nDCG@10（每域独立） | 域内基线 | 黄金集：query → 相关 chunk |
| 端到端 | 答案正确率 / 引用准确率 | 业务定 | LLM-as-Judge + 人工抽检 |
| 成本 | 平均扫描 chunk 数 / 平均 token | 对比基线 | 埋点 |

三个补充指标（内部常用）：

- **路由后悔率（router regret）**：路由选定的索引里，最终答案的 chunk 排名 vs 全库检索时的排名，差值超阈值即为"后悔"，用来发现路由策略的系统性偏差；
- **域混淆矩阵**：不只看总准确率，要看"A 被误判成 B"的集中方向——通常能直接暴露两个域的描述写得过于相似；
- **空结果率**：路由后检索为空的比例。突然升高往往意味着新域上线但注册表没更新，或者 ACL 过滤条件写错。

评测集构造的一个实用技巧：**从线上日志里按域分层抽样，不要随机抽**。随机抽会导致大域（产品文档）占 80%，小域（合同）的路由质量完全测不出来，而小域恰恰是最容易出错的。

## 七、六个生产踩坑

1. **索引描述写得太抽象**。"产品文档"这种描述对区分度毫无帮助。要写具体内容范围："包含产品功能说明、参数配置、版本变更记录；不包含价格与合同条款"。
2. **新索引上线路由不认识**。冷启动必须带 5~20 条示例问题，并先在影子模式跑一周，观察有多少流量会被路由过去。
3. **ACL 与路由冲突**。路由选中了合同索引，但当前用户无权 → 检索为空 → 用户看到"未找到"，而正确行为是**回退到有权域**并提示"该问题涉及合同，请联系法务"。这需要在路由层就带上权限预判。
4. **多语言 query**。中文 query 与英文示例向量的相似度天然偏低，`minScore` 会把它们全部判为"不确定"，退化成全库检索。解法：**按语言分别建示例集**，或统一用多语言 embedding 模型并重新校准阈值。
5. **query 长度分布差异**。短 query（"怎么退款"，3 个字）的向量方差大，长 query 更稳定。按长度分桶统计准确率，往往会发现短 query 是短板，需要单独用 HyDE 或改写补足。
6. **路由缓存与权限串味**。缓存 key 里忘了带 `tenant_id`/`userId`，导致 A 租户的路由结果被 B 租户复用。路由本身不涉及数据，但如果缓存里带了"可用索引列表"（受权限影响），就会串。

## 八、面试追问

**Q1：为什么不直接用 LLM 做分类器？**
成本和延迟都不划算，而且 LLM 分类有抖动（同一 query 两次可能给出不同域）。规则/小模型的准确率在有标注时并不差，且稳定可测。LLM 适合做"候选域内单选"的兜底，而不是第一道关卡。

**Q2：多路检索结果怎么融合？**
优先 RRF（只用排名，跨后端可比）；如果需要绝对相关性，可在融合后接一个 cross-encoder 重排模型。不要直接对不同后端的原始分数做加权平均。

**Q3：路由和 Query Rewriting 的关系？**
先改写，再路由。多轮对话里的"它/那个"必须被改写成独立 query，否则路由拿到的输入本身就是残缺的，任何分类器都会失效。顺序不能反。

**Q4：怎么衡量"路由带来的收益"？**
做 A/B：同一批 query，一组走路由，一组走全库。比较四个数：Recall@5、端到端正确率、平均检索耗时、平均扫描 chunk 数。如果 Recall 提升但正确率不升，说明瓶颈在生成或重排，不在路由。

**Q5：索引数量到 50 个怎么办？**
两件事：①路由从"多标签分类"变成"两阶段检索"——先检索索引描述本身（把索引做成一个小型向量库），再用 top-k 索引去检索内容；②建分层索引（域 → 子域），避免扁平化爆炸。这是 Agentic RAG 的典型形态。

## 九、总结

- 单一大索引在**多域、多权限、多风格**语料下必然召回污染，路由是比"加大 topK"更划算的解；
- 三层路由：查询分类 → 索引选择 → 参数选择，每层都有独立收益；
- 分类器用混合策略：规则拦强特征、原型匹配算相似度、LLM 只做候选内单选；
- 检索用虚拟线程并行 + RRF 融合 + 超时降级，ACL 必须下推到过滤条件；
- 错误代价不对称，策略要**偏向多召回**，靠 `maxIndexes` 控成本而不是靠提高精度；
- 路由必须独立评测（top-1/top-2、混淆矩阵、空结果率），否则效果问题无法归因。

RAG 的进阶路线，从"把文档塞进去"开始，到"知道该去哪个库找"才算真正入门。
