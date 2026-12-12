---
title: 【AI 工程化】RAG 租户级评测与回归深度解析：全局指标为什么会骗人
date: 2026-12-12 08:40:00
tags:
  - AI
  - RAG
  - 评测
  - 多租户
  - Java
categories:
  - AI 工程
author: 东哥
---

# 【AI 工程化】RAG 租户级评测与回归深度解析：全局指标为什么会骗人

## 前言

一个 SaaS 知识库产品上线三个月，整体 Faithfulness 0.89、Recall@5 0.82，看板上一切正常。某天最大的客户（占 35% 流量）续约谈判时丢出一句：「你们的答案经常引用到别的公司的文档。」

一查才发现：这家客户的文档里有大量 2019 年的旧版制度，切分策略把「新旧两版」混在同一个 chunk 里；而全局指标里它的样本只占 2%，被另外 98% 的干净数据完全稀释了。

**这就是 RAG 评测最常见的陷阱：用一个全局平均数，管理一个高度异质的多租户系统。**

这篇文章讲清楚三件事：

1. 为什么必须做租户级评测，以及「租户画像分层」怎么做；
2. 小样本下怎么算才不是自欺欺人（Wilson 区间、配对 bootstrap）；
3. 回归门禁怎么设计，才能在「每个租户都跑一遍」和「成本可控」之间取得平衡。

> 与已有文章的分工：《RAG 评测深度实战（RAGAS）》讲指标定义与黄金集构建，《RAG 多租户索引隔离与成本分摊》讲拓扑与计费。本篇专攻**按租户维度的评测、漂移检测与回归门禁**。

---

## 一、全局指标为什么会骗人

### 1.1 三个具体的失真机制

**失真一：流量加权掩盖长尾。**
80/20 甚至 95/5 的分布很常见。头部租户文档规范、术语统一，指标天然高；长尾租户 PDF 扫描件多、表格多、更新频繁，指标很低。全局平均会被头部拉高。

**失真二：租户异质性被平均掉。**
不同租户的文档类型（合同/工单/手册/网页）、语言（中/英/日）、查询意图（找条款/找流程/找数值）完全不同。用同一套样本测「平均召回率」，等于测了一个不存在的「平均租户」。

**失真三：变更影响是局部的，指标是全局的。**
你把 chunk size 从 800 改成 500，全局 Recall 只掉了 0.3 个点，看起来可以接受。但某几个用长条款合同的租户，Recall 掉了 18 个点——因为条款被切断了。全局指标根本看不见。

### 1.2 正确的问题不是「系统好不好」

而是「**哪一类租户，在哪一类问题上，变差了多少**」。

所以评测的维度必须是三维的：

```
指标 = f(租户/租户画像, 查询类型, 流水线版本)
```

少任何一维，结论都会失真。

---

## 二、租户画像：把 N 个租户压成 K 个桶

逐个租户建评测集，成本随租户数线性增长，不可持续。正确做法是**按画像分桶**，桶内共享评测集，桶间分别设阈值。

### 2.1 画像维度

| 维度 | 取值示例 | 为什么重要 |
|---|---|---|
| 文档类型 | PDF 扫描件 / Word / 网页 / Confluence / 工单 | 决定解析质量与切分策略 |
| 文档结构 | 强结构（条款/编号）/ 弱结构（会议纪要） | 决定 chunk 边界是否可靠 |
| 语言 | zh / en / ja / 混合 | 决定 embedding 与 tokenizer 表现 |
| 规模 | <1k 文档 / 1k~50k / >50k | 决定索引拓扑与召回难度 |
| 更新频率 | 静态 / 月度 / 日更 | 决定缓存与增量索引策略 |
| 查询类型 | 事实查找 / 流程问答 / 数值计算 / 对比 | 决定指标定义（数值类要单独算） |

一个租户可以落在多个桶里（多标签），比如「中文 + 扫描件 PDF + 月度更新 + 事实查找」。

### 2.2 分桶后的评测矩阵

```java
public record TenantProfile(
        String tenantId,
        Set<String> docTypes,       // PDF_SCAN, DOCX, HTML, TICKET
        String language,            // zh, en, mixed
        String scale,               // SMALL, MEDIUM, LARGE
        String updateFreq,          // STATIC, MONTHLY, DAILY
        Set<String> queryIntents    // FACT, PROCESS, NUMERIC, COMPARE
) {}

public record EvalBucket(String bucketKey, List<String> tenantIds, int sampleSize) {}
```

评测集按「桶 × 查询意图」组织，每个格子至少 **30 条**样本（对应下面要讲的置信区间问题）。

```
                 FACT   PROCESS   NUMERIC   COMPARE
zh/PDF_SCAN       30      30        30        30
zh/DOCX           30      30        30        30
en/HTML           30      30        30        30
...
```

一个 4×4 的矩阵就是 480 条样本，可以覆盖大部分场景，而且新增租户只要归桶即可，不用重新造数据。

---

## 三、小样本统计：别看小数点后两位

### 3.1 n=30 时，0.80 和 0.83 没有区别

用 Wilson 区间估算比例的置信区间：

```java
public record WilsonInterval(double low, double high) {

    public static WilsonInterval of(int successes, int n, double z) {
        double p = (double) successes / n;
        double denom = 1 + z * z / n;
        double center = (p + z * z / (2.0 * n)) / denom;
        double margin = z * Math.sqrt(p * (1 - p) / n + z * z / (4.0 * n * n)) / denom;
        return new WilsonInterval(
                Math.max(0, center - margin),
                Math.min(1, center + margin));
    }
}
```

`n=30, 24 次命中`（0.80），95% 置信区间是 **[0.63, 0.90]**。这意味着：

- 你无法断言它比「0.75 的基线」更好；
- 一次版本迭代让指标从 0.80 变 0.77，完全在噪声范围内。

所以租户级评测的**第一原则**：样本量不足时，只做「是否跌破阈值」的判断，不做「是否提升」的判断。

| 样本量 | 可分辨的最小差异（约） |
|---|---|
| 30 | ±12 个点 |
| 100 | ±7 个点 |
| 400 | ±3.5 个点 |
| 1000 | ±2 个点 |

### 3.2 配对比较：用同一个问题集比两个版本

如果 A/B 两个版本用同一批问题（配对设计），方差会显著下降，因为题目难度被消掉了：

```java
public record PairedResult(int aw, int bw, int both, int neither) {}

/** McNemar 检验：只看「不一致」的格子 */
public static double mcnemarP(int aWinOnly, int bWinOnly) {
    int n = aWinOnly + bWinOnly;
    if (n == 0) return 1.0;
    // 精确二项检验（双尾）
    double p = 0;
    int k = Math.min(aWinOnly, bWinOnly);
    for (int i = 0; i <= k; i++) {
        p += binom(n, i) * Math.pow(0.5, n);
    }
    return Math.min(1.0, 2 * p);
}
```

配对设计的实际效果：同样 100 条样本，配对比较能分辨出 3~4 个点的差异，而非配对要 400 条。**租户级评测样本本来就少，必须用配对设计。**

### 3.3 多租户同时比较要校正

如果你同时看 20 个租户的指标，即使系统没变，也会有 1 个租户因为随机波动「显著变差」（多重比较问题）。用 Holm 校正：

```java
/** 输入已排序的 p 值，返回校正后的显著性判断 */
public static boolean[] holm(double[] sortedP, double alpha) {
    boolean[] reject = new boolean[sortedP.length];
    for (int i = 0; i < sortedP.length; i++) {
        if (sortedP[i] <= alpha / (sortedP.length - i)) {
            reject[i] = true;
        } else {
            break;   // Holm 是逐步法，一旦不显著，后面都不显著
        }
    }
    return reject;
}
```

不做校正的后果：每周都会「发现」一个新租户出问题，团队疲于奔命，最后所有人都不信这个看板了。

---

## 四、租户级指标：不只是 Recall

全局评测常用的 RAGAS 四件套（Faithfulness / Answer Relevancy / Context Precision / Context Recall）在租户维度要加三个：

| 指标 | 定义 | 为什么租户维度必须有 |
|---|---|---|
| **引用准确率** | 答案里的引用是否真的支持该句 | 跨租户串文档是最高危故障 |
| **拒答正确率** | 无答案时是否正确说「不知道」 | 不同租户的知识边界不同，硬答比不答更危险 |
| **P95 延迟 / 单次成本** | 按租户统计 | SLA 与计费都按租户算 |

再加一个**业务侧指标**：负反馈率（点踩 / 转人工 / 重复提问）。技术指标和业务指标的相关性要定期验证，否则会出现「指标很好但客户在流失」。

```java
public record TenantMetrics(
        String tenantId, String bucketKey,
        double recallAt5, double mrr,
        double faithfulness, double citationAccuracy,
        double refuseCorrectness,
        long p95LatencyMs, double costPerQueryUsd,
        int sampleSize
) {}
```

---

## 五、漂移检测：什么变更会影响哪些租户

租户级指标的最大价值，是把「变更」和「受影响租户」对应起来。

| 变更类型 | 影响面 | 检测方式 |
|---|---|---|
| 文档新增/删除 | 单租户（有时多租户共享库） | 文档数变化 >10% 触发该租户回归 |
| 文档结构变化（换模板/换扫描件） | 单租户 | 解析失败率、平均 chunk 长度突变 |
| chunk 策略调整 | **全租户**，但结构弱的租户受影响更大 | 全量回归 + 按 docType 分组看 |
| embedding 模型切换 | 全租户 | 双索引影子检索 + overlap@10 |
| 重排模型/参数调整 | 全租户 | 全量回归，重点看长尾 |
| prompt 版本变更 | 全租户 | 全量回归 + 引用准确率专项 |
| 单个租户的术语表/同义词更新 | 单租户 | 该租户回归子集 |

### 5.1 变更影响面分析（Impact Analysis）

```java
public Set<String> affectedTenants(Change change) {
    return switch (change.type()) {
        case CHUNK_STRATEGY, EMBEDDING_MODEL, RERANKER, PROMPT_VERSION ->
                allTenants();                       // 全局变更 → 全量
        case DOCUMENT_INGESTED ->
                Set.of(change.tenantId());          // 单租户
        case GLOSSARY_UPDATED ->
                Set.of(change.tenantId());
        case INDEX_TOPO_CHANGED ->
                tenantsOnIndex(change.indexName()); // 拓扑变更 → 该索引上的租户
    };
}
```

**只跑受影响的租户**，是让租户级回归在 CI 里跑得起的关键。全局变更跑全量（可能几百个租户），单租户变更只跑一个。

### 5.2 影子检索做 embedding 迁移

embedding 换模型时，新旧向量空间不可比，不能直接比较分数。做法是**双索引 + 同查询对比**：

```java
public record ShadowResult(
        List<String> oldTopK, List<String> newTopK,
        double overlapAt10, double recallDelta, double ndcgDelta
) {}
```

`overlap@10 < 0.7` 就要人工看一眼：是「新模型更好所以排序变了」，还是「新模型不适合这个租户的语言」。这一步不能只看全局 overlap——中日文租户和英文租户的表现经常相反。

---

## 六、回归门禁：三层结构

```
L1 全量门禁（每个 PR / 每日）
    - 全局黄金集 400 条
    - 门槛：Faithfulness ≥ 0.85，Recall@5 ≥ 0.80，引用准确率 ≥ 0.95
    - 任何一项跌破 → 阻断发布

L2 分桶门禁（每个 PR）
    - 每个画像桶 30 条
    - 门槛：相对基线的退化 ≤ 3 个点（配对 McNemar，p<0.05）
    - 允许「提升的桶」抵消失败？不允许——不同桶的失败原因不同

L3 租户门禁（每日定时 / 大版本前）
    - Top 20 租户（按流量或合同 SLA）逐个跑
    - 门槛：合同约定的 SLA（如引用准确率 100%、拒答正确率 ≥ 0.9）
    - 失败 → 通知客户成功团队，不阻断发布但必须有人看
```

### 6.1 JUnit 5 动态测试落地

```java
@TestFactory
Stream<DynamicTest> tenantRegression() {
    return tenantEvalRepo.activeTenants().stream()
            .filter(t -> t.tier() == Tier.PAID)
            .map(t -> dynamicTest("tenant:" + t.id(), () -> {
                TenantMetrics m = evalService.run(t.id(), currentPipelineVersion());
                assertAll(
                    () -> assertTrue(m.citationAccuracy() >= 0.98,
                            "引用准确率跌破：" + m.citationAccuracy()),
                    () -> assertTrue(m.refuseCorrectness() >= 0.85,
                            "拒答正确率跌破：" + m.refuseCorrectness()),
                    () -> assertTrue(m.sampleSize() >= 30,
                            "样本不足，结论不可信：" + m.sampleSize())
                );
                reportRepo.save(m);
            }));
}
```

注意最后一个断言：**样本不足也要失败**。否则某天采集管道挂了，评测「全部通过」，实际上什么都没测。

### 6.2 成本控制四招

租户级评测很贵（每个租户 30+ 条 × LLM judge），必须控制：

1. **便宜模型预筛**：用小模型判断「答案是否明显不相关」，只有可疑样本才送强模型打分；
2. **judge 结果缓存**：以 `(question, answer, context, judgePromptVersion)` 为 key 缓存，同一 pipeline 版本内不重复判；
3. **抽样**：L3 每日只跑 Top 20 租户轮转（20 天覆盖全部付费租户）；
4. **只在变更后跑**：文档没变、pipeline 没变的租户，跳过（用 docVersion + pipelineVersion 做指纹）。

一个参考量级：单租户 40 条样本、judge 用便宜模型，单次成本约 $0.02~0.05；100 个租户全量约 $2~5，每日跑一次完全可接受。

---

## 七、数据隔离与隐私

租户级评测集里是**客户的真实文档和问题**，这是最敏感的数据之一。

三条硬规则：

1. **评测集存储按租户隔离**，访问需要显式授权（不能一个 `SELECT *` 全捞出来）；
2. **送外部 API 前脱敏**：人名、电话、金额可以替换成占位符，只要保持结构一致，指标仍然有效；
3. **租户退出时删除评测集**，与业务数据同等级别的删除流程（这是合规要求，不是可选项）。

```java
public record EvalSample(
        String sampleId,
        String tenantId,
        String question,        // 已脱敏
        String expectedAnswer,  // 已脱敏
        List<String> goldDocIds,
        String intent,
        Sensitivity sensitivity  // PUBLIC / INTERNAL / CONFIDENTIAL
) {}
```

`CONFIDENTIAL` 样本只能走私有化模型评测，不能出网。

---

## 八、五个坑

**坑 1：用全局指标做发布决策。**
如前言所述，头部租户会掩盖长尾。必须至少做到分桶门禁。

**坑 2：样本量不足还比小数。**
n=20 时 0.75 vs 0.80 是噪声。先算 Wilson 区间，再决定要不要下结论。

**坑 3：只测「有答案」的问题。**
拒答能力不测，上线就会硬答。每个桶至少 20% 的样本是「知识库里没有答案」的。

**坑 4：评测集被污染。**
同一批问题反复用于调 prompt，等于在测试集上训练。评测集要分「开发集（可看）」和「保留集（季度才看一次）」。

**坑 5：指标不落到租户维度。**
所有指标都聚合到全局，出问题时无法回答「是哪个租户、哪类问题、哪个版本」。打点时就必须带 `tenant_id` 和 `pipeline_version`，否则事后无法归因。

---

## 九、面试追问

**Q1：为什么不能只看全局 RAGAS 分数？**
多租户系统高度异质，全局平均会被头部租户稀释，且无法定位「哪类租户变差」。评测必须至少三维：租户画像、查询类型、流水线版本。

**Q2：租户很多，评测成本怎么控？**
画像分桶（K 个桶代替 N 个租户）+ 变更影响面分析（只跑受影响租户）+ 便宜模型预筛 + judge 缓存 + 轮转抽样。

**Q3：小样本怎么判断「真的变差了」？**
Wilson 区间看绝对水平，配对 McNemar 看版本差异，多租户同时比较要 Holm 校正。n<30 时不做提升判断。

**Q4：embedding 换模型怎么验证不掉点？**
双索引影子检索，比 overlap@10、recall、nDCG 的 delta，并按租户语言/文档类型分组看，不能只看全局。

**Q5：怎么发现「某租户文档更新导致效果变差」？**
文档指纹（数量、平均长度、解析失败率）变化触发该租户回归；同时监控该租户的负反馈率与重复提问率。

**Q6：租户级评测的数据合规怎么处理？**
按租户隔离存储、出网前脱敏、敏感级别决定能否用外部模型、租户退出时同步删除。

---

## 十、总结

租户级评测的核心不是「多跑几组数据」，而是三个认知转变：

1. **从「系统好不好」到「哪类租户、哪类问题、哪个版本变差了多少」**；
2. **从小数点比较到统计判断**（Wilson + 配对 + 多重比较校正）；
3. **从「每次全量跑」到「按变更影响面精准跑」**（否则成本不可持续）。

做到这三点，你才能在客户投诉之前，自己先发现那个「被平均掉的 2%」。
