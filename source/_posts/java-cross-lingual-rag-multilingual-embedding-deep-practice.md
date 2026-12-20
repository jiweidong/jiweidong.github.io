---
title: 【Java AI】跨语言 RAG 深度实战：中文提问检索英文文档的四种方案、RRF 融合与 Java 落地
date: 2026-12-20 08:00:00
tags:
  - Java
  - AI
  - RAG
  - 跨语言检索
  - Embedding
  - Spring AI
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】跨语言 RAG 深度实战

## 场景：中文提问，英文文档

这是国内团队做 RAG 最常遇到的第一个"高级问题"：

- 文档是英文的（Spring、AWS、Kubernetes、PyTorch、各种开源项目的官方文档）；
- 用户用中文提问："Spring Boot 的启动失败有没有什么排查手段？"；
- 知识库里躺着 `spring-boot-startup-failure-diagnosis` 这类英文段落。

直觉上「向量检索是语义的，应该天然跨语言吧」——实测下来，**同一语言的 Recall@5 有 0.85，跨语言可能掉到 0.3~0.5**。原因有三类：

1. **Embedding 空间没有对齐**：很多模型是单语训练（英文语料为主），中文 query 和英文 passage 落在向量空间的不同区域，余弦相似度整体偏低；
2. **BM25 完全失效**：中文分词后的 token 与英文 token 没有任何重叠，词法检索一路 0 分，混合检索退化成纯向量；
3. **重排模型也是单语的**：cross-encoder 在跨语言 pair 上分数分布偏移，阈值和同语言场景不可复用。

这篇给四种方案的对比、Java 落地代码、以及最容易被忽略的**评测分桶**。

> 说明：本篇不重复「Embedding 模型选型」的通用方法论（见《Embedding 与语义检索》），聚焦「跨语言」这一特定约束下的管线设计。

---

## 一、四种方案：先看成本与质量的取舍

| 方案 | 做法 | 一次性成本 | 查询延迟 | 跨语言召回 | 主要风险 |
|---|---|---|---|---|---|
| A. 查询翻译（Query Translation） | 中文 query 翻译成英文，再用英文索引检索 | 近乎 0 | +1 次 LLM 调用（300~800ms） | 中高 | 翻译丢实体、术语漂移、延迟 |
| B. 文档翻译（Corpus Translation） | 离线把英文 chunk 翻成中文，建双语索引 | **高**（全量 token + 存储 ×2） | 0 | 高（受翻译质量制约） | 更新贵、翻译错误固化、术语不一致 |
| C. 多语言 Embedding | 用 bge-m3 / multilingual-e5 / text-embedding-3-large 等对齐过的模型 | 中（换模型 = 全量重刷） | 0 | 中（长尾语言弱） | 阈值随语言对漂移、BM25 仍失效 |
| D. 混合（推荐） | 多语言 embedding + 查询翻译 + 多语言 rerank，RRF 融合 | 中 | +1 次调用（可缓存） | 最高 | 组件多、要按语言对评测 |

**结论先说**：

- 冷启动、文档量 < 10 万 chunk、中文用户为主 → **A + C 起步**，查询翻译做缓存；
- 文档是核心资产、更新不频繁、要求最高召回 → **B + C**（文档翻译后双语索引）；
- 追求最高质量、且有评测体系 → **D**；
- **不建议只用 C（多语言 Embedding）**：多语言模型解决的是"向量空间对齐"，解决不了 BM25 失效、术语精确匹配、长尾语言质量下降这三个问题。

---

## 二、方案 A：查询翻译的工程化（不只是"调一次翻译"）

朴素做法是「把问题丢给 LLM 让它翻成英文」，线上会遇到四个问题：

1. **实体被翻译坏**：`@Transactional`、`17.3.2`、`Spring Boot 3.4`、`ERR_CONNECTION_REFUSED` 被意译或改写；
2. **术语不一致**：同一个概念今天翻成 "startup failure"，明天翻成 "boot failure"，检索词形对不上；
3. **延迟**：每次查询多一跳 LLM，P99 直接 +500ms；
4. **翻译质量不可控**：长句、带代码片段的句子，翻译结果可能语义漂移。

### 2.1 保护实体 + 术语表

```java
public record TranslatedQuery(String original, String translated, String docLang, boolean degraded) {}

public class QueryTranslator {

    // 不该被翻译的 token：代码标识符、版本号、错误码、URL、引号内内容
    private static final Pattern PROTECTED = Pattern.compile(
            "`[^`]+`|\"[^\"]+\"|\\b[A-Z][A-Za-z0-9_]+\\.[A-Za-z0-9_]+\\b"   // Class.method
          + "|\\bv?\\d+(?:\\.\\d+){1,3}\\b"                                  // 17.3.2 / 1.0.2
          + "|\\b[A-Z]{2,}(?:_[A-Z0-9]+)+\\b"                                // ERR_CONNECTION_REFUSED
          + "|https?://\\S+");

    private final ChatClient chatClient;
    private final String glossary;      // 从配置/术语库加载，如 "启动失败=startup failure"

    public TranslatedQuery translate(String query, String docLang) {
        List<String> protectedTokens = new ArrayList<>();
        Matcher m = PROTECTED.matcher(query);
        StringBuffer sb = new StringBuffer();
        int i = 0;
        while (m.find()) {
            protectedTokens.add(m.group());
            m.appendReplacement(sb, "⟦" + (i++) + "⟧");   // 占位符
        }
        m.appendTail(sb);
        String masked = sb.toString();

        String prompt = """
                你是检索查询翻译器。把下面的问题翻译成 %s，只输出译文，不要解释。
                要求：
                1. 占位符 ⟦0⟧、⟦1⟧ 原样保留，不要翻译、不要改动；
                2. 术语必须遵循词表：%s
                3. 保持疑问意图，不要扩写、不要回答。
                问题：%s
                """.formatted(docLang, glossary, masked);

        String translatedMasked = chatClient.prompt().user(prompt).call().content().trim();

        // 占位符还原
        String translated = translatedMasked;
        for (int k = 0; k < protectedTokens.size(); k++) {
            translated = translated.replace("⟦" + k + "⟧", protectedTokens.get(k));
        }

        // 校验：受保护实体是否还在（丢失则视为降级）
        boolean degraded = protectedTokens.stream().anyMatch(t -> !translated.contains(t));
        if (degraded) {
            return new TranslatedQuery(query, query, docLang, true);  // 退化为原文检索
        }
        return new TranslatedQuery(query, translated, docLang, false);
    }
}
```

三个设计点值得强调：

- **占位符**比"提示模型不要翻译"可靠得多。实测提示词约束对模型来说只是软约束，版本号和小数点经常被改写；占位符是硬约束，还原时还能校验。
- **降级**：一旦实体丢失，宁可用原文走多语言 embedding 检索，也不要拿一个"实体错位"的翻译去检索——那种检索结果错得很隐蔽，比召回率低更难查。
- **术语表**：从已有的人工翻译、术语库、历史高质量 query 对里积累，存成 `Map<String,String>`，启动时加载。术语表不需要大，几百条覆盖高频概念就够。

### 2.2 缓存：翻译延迟的解法

FAQ 类场景 query 重复率很高，翻译结果缓存收益极佳：

```
key = sha256(normalizedQuery + "|" + docLang + "|" + translatorModelVersion)
ttl = 7 天
```

注意 **key 里必须带模型版本**：换了翻译模型，旧译文不一定要复用（也可能复用，但那是显式决策）。同时把**原文 query 也一起发一轮检索**——不要只信译文。

---

## 三、多查询召回与 RRF：把"原文 + 译文"都用上

即使翻译准确，译文和原文召回的集合也不完全相同（原文命中 BM25 的英文专有名词，译文命中语义更准的段落）。**两个集合都要**，然后用 RRF 融合。

```java
public record Hit(String chunkId, String lang, String content, double score) {}

public class MultiQueryRetriever {

    private final VectorStore vectorStore;
    private final QueryTranslator translator;

    public List<Hit> retrieve(String query, String docLang, int topK) {
        TranslatedQuery tq = translator.translate(query, docLang);

        // 1) 英文向量检索（译文 query）
        List<Hit> byTranslation = knn(tq.translated(), docLang, topK);
        // 2) 中文原文直接检索（多语言 embedding 空间里，中文 query 也能命中英文文档）
        List<Hit> byOriginal = knn(tq.original(), docLang, topK);
        // 3) 若已建双语索引，再按中文索引检索一次（方案 B 的场景）
        List<Hit> byChineseIndex = tq.original().equals(tq.translated())
                ? List.of()
                : knn(tq.original(), "zh", topK);

        return rrf(60, byTranslation, byOriginal, byChineseIndex).stream()
                .limit(topK)
                .toList();
    }

    private List<Hit> knn(String q, String lang, int topK) {
        SearchRequest request = SearchRequest.builder()
                .query(q)
                .topK(topK)
                .similarityThreshold(0.40)          // 跨语言要下调，见下文
                .filterExpression("lang == '" + lang + "' && model == 'bge-m3'")
                .build();
        return vectorStore.similaritySearch(request).stream()
                .map(d -> new Hit(d.getId(), lang, d.getText(),
                        d.getScore() == null ? 0 : d.getScore()))
                .toList();
    }

    /** Reciprocal Rank Fusion：k 取 60 是论文与业界常用值 */
    static List<Hit> rrf(int k, List<Hit>... lists) {
        Map<String, Double> fused = new HashMap<>();
        Map<String, Hit> index = new HashMap<>();

        for (List<Hit> list : lists) {
            for (int rank = 0; rank < list.size(); rank++) {
                Hit h = list.get(rank);
                fused.merge(h.chunkId(), 1.0 / (k + rank + 1), Double::sum);
                index.putIfAbsent(h.chunkId(), h);
            }
        }

        return fused.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
                .map(e -> {
                    Hit h = index.get(e.getKey());
                    return new Hit(h.chunkId(), h.lang(), h.content(), e.getValue());
                })
                .toList();
    }
}
```

为什么用 RRF 而不是「向量分 × 0.7 + 词法分 × 0.3」：**向量相似度与 BM25 分数不在一个量纲**，跨语言场景下向量分整体下移，固定权重会随语言对漂移；RRF 只用"排名"，天然抗量纲变化。这也是混合检索的默认选择。

### 阈值必须按语言对校准

这是跨语言 RAG 最容易被忽略的一点：

```
zh→zh 0.78 | zh→en 0.62 | en→zh 0.65 | en→en 0.80
```

同一模型，四个语言对的"同义不同语言"相似度分布不一样。**如果你把 0.7 写死成全局阈值，zh→en 会大面积漏召回**。正确做法是：在 golden set 上按 `(queryLang, docLang)` 分桶，画出「正确样本相似度」和「错误样本相似度」的分布，取分位点定阈值，并按桶配置：

```yaml
rag:
  threshold:
    zh-zh: 0.72
    zh-en: 0.55
    en-zh: 0.58
    en-en: 0.75
```

---

## 四、方案 B：文档翻译入库的正确姿势

如果文档量不大、要求高，离线翻译更稳。但有四个工程问题：

**① 翻译粒度**：不要按整篇翻译（上下文太长、成本高、错误传播），按 chunk 翻译，但要在 prompt 里给**前后各 1~2 个 chunk 作为上下文**，否则表格/指代会翻错。

**② 双语对齐**：同一 chunk 存两行向量（`lang=zh` / `lang=en`），共享同一个 `chunk_id` 与 `doc_id`，检索时按语言过滤，去重时按 `chunk_id` 合并：

```sql
CREATE TABLE kb_chunk (
  id            BIGSERIAL PRIMARY KEY,
  chunk_id      TEXT NOT NULL,
  doc_id        TEXT NOT NULL,
  lang          TEXT NOT NULL,
  model         TEXT NOT NULL,
  content       TEXT NOT NULL,
  embedding     vector(1024) NOT NULL,
  translation_of TEXT,                 -- 译文行指向原文 chunk_id
  created_at    TIMESTAMPTZ DEFAULT now(),
  UNIQUE (chunk_id, lang, model)
);
CREATE INDEX ON kb_chunk USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON kb_chunk (lang, model);
```

**③ 增量翻译**：文档更新时只重译「chunk hash 变了」的部分，其余复用；这就要求在 chunk 表里存 `content_hash`，而不是靠 `updated_at` 判断。

**④ 翻译质量抽检**：随机抽 2%~5% 的译文做人工/LLM 评审（术语一致性、数字保留、语义完整），低于阈值就重新生成该文档批次，而不是让噪声入库。

---

## 五、Embedding 侧：多语言模型的三个实操细节

以 bge-m3（1024 维、8192 token、支持稠密/稀疏/多向量）和 multilingual-e5 为例：

1. **前缀**：E5 系列要求 `query: ` / `passage: ` 前缀，漏了掉点非常明显；bge-m3 不需要前缀。这个差异要写进模型注册表的元数据里，**不要靠"调用时记得加"**。
2. **归一化**：统一 L2 归一化，并用 cosine（或内积）。pgvector 里用 `vector_cosine_ops` 时要注意索引与查询操作符一致（`<=>`）。
3. **max token**：中文 token 膨胀 1.4~5 倍，8192 的模型在长中文块上也会截断；chunk 长度按 **token** 而不是字符数切。

```java
// Spring AI：显式构建 EmbeddingRequest，避免"默认模型/默认维度"带来的隐式漂移
EmbeddingResponse resp = embeddingModel.call(
        new EmbeddingRequest(List.of(text), EmbeddingOptions.builder()
                .model("bge-m3")
                .build()));
float[] vec = resp.getResult().getOutput().getVector();
```

### 稀疏向量与 BGE-M3

bge-m3 可以同时输出 dense + sparse + colbert 三种表示。跨语言场景里 **sparse 表示对术语的精确匹配有帮助**，但稀疏向量本身也是多语言的（基于 XLM-R 的词表），可以缓解"BM25 完全失效"的问题。代价是索引存储和检索链更复杂（ES 的 `rank_features` / Lucene 的 `FeatureField`）。有评测数据支撑再上，不要为了"先进"而上。

---

## 六、评测：跨语言必须分桶，否则你会被平均值骗

这是全篇最重要的一节。假设你有 200 条 golden query：

| query 语言 | 文档语言 | 条数 | Recall@5 |
|---|---|---|---|
| zh | zh | 100 | 0.88 |
| zh | en | 60 | **0.52** |
| en | zh | 20 | 0.61 |
| en | en | 20 | 0.90 |
| 合计 | | 200 | **0.76** |

合计 0.76 看着还行，但**真正要服务的中文用户查英文文档只有 0.52**。如果不分桶，你根本发现不了主场景是短板。

评测实现要点：

```java
record GoldenCase(String query, String queryLang, String docLang, String expectedChunkId) {}

// 按语言对分桶计算 Recall@K / MRR
Map<String, Bucket> buckets = cases.stream()
    .collect(groupingBy(c -> c.queryLang() + "-" + c.docLang(),
             collectingAndThen(toList(), Bucket::evaluate)));
```

此外加两个跨语言专属指标：

- **Translation Drop**：同一 query，同一索引，`Recall(译文检索)` 与 `Recall(原文检索)` 的差值。差值大说明翻译在拖后腿；
- **Language Drift**：上线后按周统计各语言对的 Recall 变化，漂移 > 3 个百分点要归因（模型换版、语料更新、query 分布变化）。

---

## 七、成本：翻译 vs 向量，怎么算

设 chunk 数 N=100 万、平均 600 token：

```
方案 B（文档翻译）一次性成本 ≈ N × 600 × (输入单价) + 存储 ×2
  = 6 亿 token × 单价
  例：单价 0.15 元 / 百万 token → 约 90 元（不含重试/评审）
方案 A（查询翻译）成本 ≈ QPS × 86400 × 平均 40 token × 单价 + 缓存未命中重试
  例：10 QPS、命中率 70% → 每天约 10×86400×0.3×40 ≈ 1000 万 token/天
```

看起来 A 便宜，但要注意：**B 的成本是一次性的，A 是永久的**。10 QPS 时 A 每天 1000 万 token，B 只有 6 亿 token 一次性（≈60 天回本）。QPS 高的产品，文档翻译反而更省。

更重要的不是钱，而是**质量**：B 的召回质量更稳定（所有检索都在同一语言空间），A 依赖每次翻译的运气。**高 QPS + 文档稳定 → 选 B；低 QPS + 文档频繁变更 → 选 A。**

---

## 八、上线检查清单

```text
□ 语言对分桶的 golden set（每桶 ≥ 30 条），且包含"代码/版本号/错误码"类 hard case
□ 阈值按 (queryLang, docLang) 分桶配置，不写全局常量
□ 翻译 prompt 含占位符保护 + 术语表；译文回填后校验实体是否保留
□ 翻译缓存 key 含模型版本；TTL 可配置
□ 向量表有 lang / model / content_hash 三列，换模型能按列圈定重刷
□ 检索同时跑译文与原文两路 + RRF
□ rerank 用多语言模型，且阈值同样按语言对校准
□ 监控：翻译降级率、语言对 Recall、翻译延迟 P99、缓存命中率
□ 失败回退：翻译超时/失败 → 原文多语言 embedding 兜底，不阻塞主链路
```

---

## 九、面试追问

**Q1：多语言 Embedding 已经对齐了，为什么还要翻译？**
三者原因：① 对齐是"整体分布"上的，长尾语言与专业术语仍明显偏弱；② BM25/稀疏检索在多语言模型下仍可能失效，而混合检索是召回的主力；③ 跨语言相似度分布与同语言不同，固定阈值会漏召回。翻译能把「跨语言检索」变成「同语言检索」，是最稳的降维手段。

**Q2：查询翻译会不会引入幻觉，把问题改歪？**
会。所以三道防线：占位符保护实体、译文实体校验（丢了就降级）、以及**原文并行召回 + RRF**。最后融合阶段，就算译文歪了，原文路还能兜住一部分。

**Q3：为什么不让 LLM 直接生成英文 query 而不是翻译？**
"改写/扩写"（query rewriting）和"翻译"是两个动作。改写会扩写多个查询，适合召回不足的场景，但会引入更多噪声与成本；翻译的目标是"语义等价、语言切换"。生产上常常两个都要：先翻译，再对译文做轻量改写（加同义词/缩写），但每一路都要能被评测和开关控制。

**Q4：文档翻译后，引用溯源怎么做？**
引用要指向**原文 chunk**，而不是译文。做法：双语行共享 `chunk_id`，展示时用 `translation_of` 找到原文，引用里同时给出原文段落与译文（可选）。这样用户看到的是原文证据，模型的回答语言可以是中文。

**Q5：bge-m3 的 8192 token 能不能一个 chunk 放很长？**
能，但不要。长 chunk 会让向量"语义平均化"，检索精度下降；跨语言时更明显（长段里混了多种主题）。建议 300~800 token/chunk，长文档用父子块（小块检索、大块喂给 LLM）。

---

## 十、结语

跨语言 RAG 不是一个"换个多语言模型就完事"的问题，它是**四个工程的叠加**：

1. 表示层：多语言 embedding 把空间对齐；
2. 词法层：翻译或双语索引，补回 BM25/稀疏检索；
3. 融合层：多路召回 + RRF，抗量纲漂移；
4. 评测层：按语言对分桶，否则你永远不知道主场景有多差。

对 Java 团队来说，好消息是这些组件在 Spring AI 里都能落地：`ChatClient` 做翻译与改写、`EmbeddingModel` 做多语言向量、`VectorStore` 做过滤检索、`Document` 的 metadata 承载 `lang/model/chunk_id`。**真正稀缺的不是 API，而是"按语言对分桶的评测"这个习惯**——这也是面试官判断你是"做过"还是"调过 API"的地方。
