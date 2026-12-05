---
title: 【AI 工程化】Few-shot 示例选择深度解析：动态检索、顺序偏差与 Token 预算分配
date: 2026-12-05 08:40:00
tags:
  - AI
  - Prompt 工程
  - 评测
  - Java
categories:
  - AI 工程
author: 东哥
---

# 【AI 工程化】Few-shot 示例选择深度解析

## 前言

做分类、抽取、格式转换这类任务时，最常见的动作是往 prompt 里塞几个示例：

```
请把用户消息分类为：咨询 / 投诉 / 退款 / 其他。

示例：
用户：我要退货        → 退款
用户：这个怎么用      → 咨询
用户：太差了，投诉你们 → 投诉

用户：{{input}}
→
```

这段 prompt 在 demo 里效果不错，上线后却发现三个问题：

1. **示例固定，长尾输入全错**——示例都是"退货"类，遇到"发票怎么开"照样懵；
2. **示例越多越慢越贵**——从 3 个加到 20 个，准确率只涨 1.5 个点，Token 翻了 5 倍；
3. **调整示例顺序，指标就变**——同一批示例换个排列，F1 波动 3~8 个点，实验不可复现。

这篇文章讲 **few-shot 示例选择**这件"小事"背后的工程：示例到底在起什么作用、选几个、怎么选、按什么顺序放、怎么控预算、怎么评测。

站内已有 `java-prompt-version-management-gray-release-deep-practice`（版本与灰度）、`java-llm-context-window-token-management-deep-practice`（截断与压缩）、`llm-model-selection-evaluation-methodology-deep-dive`（模型选型）。本篇专攻**上下文里那几个示例的构造**，是 prompt 工程里最容易被低估的一环。

---

## 一、示例到底在做什么

In-Context Learning（ICL）不是"教模型新知识"，它做的是四件事：

| 作用 | 说明 | 示例应该长什么样 |
|---|---|---|
| **任务定义** | 让模型知道"要做什么"，比自然语言描述更精确 | 覆盖每个标签各一个 |
| **格式锚定** | 输出结构（JSON/标签/缩写）靠示例对齐 | 严格符合目标格式 |
| **边界演示** | 展示易混淆类别的分界 | 成对的"相似但不同"样例 |
| **去偏** | 抵消模型的先验偏好（如总爱答"其他"） | 标签均衡 + 反例 |

**推论**：示例的价值不在"多"，而在"信息覆盖"。10 个高度相似的示例，信息量可能不如 3 个互补的示例。

---

## 二、数量：边际收益在哪里拐弯

经验曲线（分类任务，中等难度）：

| 示例数 k | 相对零样本提升 | 每千次调用 Token 成本 | 延迟增量 |
|---|---|---|---|
| 0 | 基线 | 1× | 0 |
| 1 | +6~10 pt | 1.4× | +8% |
| 3 | +12~18 pt | 2.2× | +20% |
| 5 | +14~20 pt | 3.0× | +32% |
| 10 | +15~21 pt | 5.2× | +60% |
| 20 | +15~21 pt | 9.5× | +110% |

拐点通常在 **3~8 个**之间，取决于：

- 类别数：N 类至少 N 个（每类一个），N > 10 时考虑"每类 1 个 + 边界对"；
- 任务复杂度：抽取任务比分类更吃示例（格式字段多）；
- 模型能力：强模型对示例数量不敏感，弱模型更依赖示例；
- 上下文长度：示例挤占检索/工具结果的空间，**这是最容易被忽略的成本**。

**工程结论**：默认 k=5，按类别数取 `max(类别数, 3)` 且不超过 8；用评测集验证 k 的拐点，不要拍脑袋。

---

## 三、选择策略谱系

| 策略 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| 固定示例 | 人工挑几条写死 | 稳定、可解释 | 覆盖不了长尾 |
| 随机采样 | 每次从池里随机抽 k 条 | 简单、天然去偏 | 方差大，效果不可复现 |
| 相似度检索（kNN） | 用 embedding 找与输入最像的 k 条 | 长尾友好 | 容易召回到"同质重复"，且相似≠有信息量 |
| 多样性选择（MMR） | 相似度 + 相互差异 | 覆盖面广 | 可能引入不相关示例 |
| 标签均衡 + 检索 | 每类先各取 1，再按相似度补 | 兼顾覆盖与相关 | 类别多时示例数爆炸 |
| 难度分层 | 简单/边界/困难各取 | 提升边界判断 | 需要难度标注 |
| 学习式选择 | 训练一个 selector（如 EPR、kNN-Prompt） | 效果最好 | 工程成本高、需维护 |
| 聚类代表 | 先聚类，每簇取中心 | 覆盖全局分布 | 中心样本往往"太典型"，缺边界 |

### 3.1 相似度检索的三个陷阱

**陷阱 1：相似 ≠ 有信息量。**

输入"退款申请被拒绝了怎么办"，kNN 会召回一堆"退款"示例，但模型需要的是"投诉/售后"边界的示例。**相似度只保证话题一致，不保证决策边界被澄清。**

解法：检索时做**标签打散**——召回的 k 条里，与输入同类的最多占一半，其余留给相邻易混类。

**陷阱 2：示例池本身不均衡。**

池子里 80% 是"咨询"，随机/kNN 都会偏向多数类。必须按类别分层采样，或对多数类降权。

**陷阱 3：embedding 模型换了，示例选择结果全变。**

示例选择依赖 embedding 空间，换 embedding 模型等于换了一套示例。**必须把 embedding 版本纳入 prompt 版本号**，否则灰度时无法归因。

### 3.2 一个可落地的混合策略

```
1. 硬过滤：按业务域/语言/租户过滤候选池（避免跨域示例）
2. 每类保底：每个标签取 1 条（用聚类中心或最典型样本）
3. 相似补充：按 embedding 相似度补 2~4 条，同类不超过 50%
4. 边界对：若存在混淆矩阵里高频的 (A→B) 混淆，强制加入 1 组 A/B 对照示例
5. 去重：SimHash/余弦 > 0.95 的示例只留一条
6. 排序：按"与输入的相关度"交错排列，标签交替
```

---

## 四、顺序与位置偏差

### 4.1 三个已被验证的偏差

1. **Recency bias**：最后一个示例对输出的影响最大（尤其小模型）；
2. **标签顺序偏差**：如果示例的标签总是按 A→B→C 排列，模型会学到"位置即标签"的伪模式；
3. **多数标签偏差**：示例里某标签出现次数多，输出倾向它。

### 4.2 排列规则

```
✅ 推荐：
  - 标签交错（A, B, A, C, B），不要 AAABBB
  - 最相关/最难的示例放在最后（利用 recency）
  - 每个标签出现次数尽量相等
  - 同一标签的示例不要连续超过 2 条

❌ 避免：
  - 按标签分组排列
  - 把"其他/默认类"放最后（模型会把它当兜底）
  - 示例顺序随机但每次请求都变（不可复现）
```

### 4.3 可复现的随机

如果必须随机（比如为避免过拟合某几条示例），用**输入哈希做种子**：

```java
int seed = Math.abs(Objects.hash(tenantId, inputHash, promptVersion)) % 1000;
Random rnd = new Random(seed);
```

这样同一输入 + 同一版本永远得到同一组示例，实验可复现，同时不同输入看到不同组合。

---

## 五、Token 预算：示例是"最贵的上下文"

一个反直觉的事实：**示例的边际成本高于检索结果**。

| 上下文成分 | 典型占比 | 可压缩性 |
|---|---|---|
| System prompt | 10% | 低（指令必须完整） |
| Few-shot 示例 | 20~40% | 中（可减数量、可压缩） |
| 检索证据（RAG） | 30~50% | 高（可截断、可摘要） |
| 对话历史 | 10~30% | 高（可总结） |
| 输出预留 | 10~20% | 不可压 |

示例挤占的是**检索证据**的空间。一个 RAG 问答如果为了"格式对齐"塞 8 个长示例，可能把真正能回答问题的文档挤掉——**准确率反而下降**。

### 5.1 预算分配器

```java
public record PromptBudget(int total, int system, int outputReserve,
                           int history, int evidence, int examples) {
    public static PromptBudget of(int contextWindow, int outputTokens) {
        int usable = contextWindow - outputTokens;
        return new PromptBudget(
            usable,
            (int) (usable * 0.10),
            outputTokens,
            (int) (usable * 0.20),
            (int) (usable * 0.45),
            (int) (usable * 0.25)   // 示例最多 25%
        );
    }
}
```

### 5.2 动态 k

```java
public int chooseK(PromptBudget b, int avgExampleTokens) {
    int maxByBudget = b.examples() / Math.max(1, avgExampleTokens);
    int maxByQuality = 8;          // 评测得出的拐点
    int minByCoverage = labelCount; // 每类至少一个
    return Math.max(1, Math.min(Math.min(maxByBudget, maxByQuality), 
                                Math.max(minByCoverage, 3)));
}
```

**先算预算，再算质量拐点，取小值**。类别数超过预算时，降级为"每类一个 + 说明性文字"，而不是硬塞。

### 5.3 示例压缩

- 去掉示例里的冗长前缀，只保留"输入 → 输出"的核心；
- 长文档类示例改成"摘要 + 关键片段"；
- 用统一缩写（如 `U:` / `A:`）减少 token；
- 不要把示例做成"教学长文"，模型的格式对齐不需要解释。

---

## 六、污染、漂移与版本

### 6.1 示例污染

最隐蔽的指标虚高来源：**示例来自评测集**。

```
评测集 500 条 → 抽 50 条当示例 → 在这 500 条上评测
→ 模型"见过"其中 10%，F1 虚高 3~8 个点
```

防护：

- 示例池与评测集做**内容指纹去重**（SimHash + 编辑距离）；
- 示例池来源打标（人工 / 线上日志 / 合成），评测时按来源分层看；
- 上线后定期用新样本刷新示例池，避免"示例池 = 三年前的分布"。

### 6.2 分布漂移

示例池需要跟着线上分布走。监控两个指标：

| 指标 | 含义 | 告警 |
|---|---|---|
| 示例召回相似度均值 | 线上输入与示例池的平均相似度 | 连续下降 → 池子过时 |
| 示例覆盖率 | 被至少一个示例"覆盖"（相似度 > 阈值）的请求占比 | < 60% → 补池子 |

### 6.3 版本化

一个完整的 prompt 版本号应该包含：

```
promptVersion = v7
  ├─ instructionHash: a3f2...
  ├─ exampleSetVersion: ex-2026-12-01
  ├─ embeddingModel: bge-m3@1.0
  ├─ selectorStrategy: hybrid-v2
  └─ k: 5
```

少任何一项，灰度出问题时都无法归因。**示例集是 prompt 的一部分，不是"配置"**。

---

## 七、Java 实现：一个预算感知的示例选择器

### 7.1 数据模型

```java
public record Example(
    String id,
    String input,
    String output,
    String label,
    String domain,
    String language,
    int    tokenCount,
    float[] embedding,
    String source,          // human / log / synthetic
    Instant updatedAt
) {}
```

### 7.2 检索 + 分层 + MMR

```java
@Component
public class ExampleSelector {

    private final VectorStore vectorStore;
    private final Tokenizer tokenizer;

    public List<Example> select(String input, String tenantDomain,
                                String lang, int k, int budgetTokens) {

        // 1. 硬过滤：域 + 语言（metadata filter 下推到向量库）
        Filter.Expression filter = new Filter.Expression(AND, List.of(
            new Filter.Expression(EQ, new Key("domain"), new Value(tenantDomain)),
            new Filter.Expression(EQ, new Key("language"), new Value(lang))
        ));

        // 2. 召回放大 4 倍，给后续筛选留空间
        List<Document> hits = vectorStore.similaritySearch(
            SearchRequest.builder()
                .query(input).topK(k * 4).filterExpression(filter).build());

        List<Example> candidates = hits.stream().map(this::toExample).toList();

        // 3. 每类保底 1 条
        Map<String, Example> perLabel = new LinkedHashMap<>();
        for (Example e : candidates) {
            perLabel.putIfAbsent(e.label(), e);
        }
        List<Example> picked = new ArrayList<>(perLabel.values());

        // 4. 相似度补充，同类占比不超过 50%
        Map<String, Integer> labelCount = new HashMap<>();
        picked.forEach(e -> labelCount.merge(e.label(), 1, Integer::sum));
        for (Example e : candidates) {
            if (picked.size() >= k) break;
            if (picked.contains(e)) continue;
            int same = labelCount.getOrDefault(e.label(), 0);
            if (same > Math.max(1, k / 2)) continue;   // 防同质化
            picked.add(e);
            labelCount.merge(e.label(), 1, Integer::sum);
        }

        // 5. MMR 去冗余（在已选集合内做二次筛选）
        picked = mmr(picked, input, k);

        // 6. 预算裁剪：超预算就丢"最不相关"的，保留每类至少 1 条
        return trimToBudget(picked, budgetTokens);
    }

    private List<Example> mmr(List<Example> pool, String query, int k) {
        // λ=0.7：相关性优先，兼顾多样性
        List<Example> selected = new ArrayList<>();
        List<Example> rest = new ArrayList<>(pool);
        while (selected.size() < k && !rest.isEmpty()) {
            Example best = null; double bestScore = -1;
            for (Example c : rest) {
                double rel = cosine(c.embedding(), embed(query));
                double div = selected.stream()
                    .mapToDouble(s -> cosine(c.embedding(), s.embedding()))
                    .max().orElse(0);
                double score = 0.7 * rel - 0.3 * div;
                if (score > bestScore) { bestScore = score; best = c; }
            }
            selected.add(best);
            rest.remove(best);
        }
        return selected;
    }

    private List<Example> trimToBudget(List<Example> list, int budget) {
        List<Example> sorted = new ArrayList<>(list);
        // 保留每类第一条，其余按 token 从小到大补
        sorted.sort(Comparator.comparingInt(Example::tokenCount));
        List<Example> out = new ArrayList<>();
        Set<String> labels = new HashSet<>();
        int used = 0;
        for (Example e : sorted) {
            boolean needed = labels.add(e.label());
            if (used + e.tokenCount() <= budget || needed) {
                out.add(e); used += e.tokenCount();
            }
        }
        return out;
    }
}
```

### 7.3 装配与排序

```java
public String assemble(String systemPrompt, List<Example> examples, String input) {
    // 按"与输入相关度"升序排，最相关的放最后（利用 recency）
    List<Example> ordered = new ArrayList<>(examples);
    ordered.sort(Comparator.comparingDouble(e -> cosine(e.embedding(), embed(input))));

    StringBuilder sb = new StringBuilder(systemPrompt).append("\n\n");
    for (Example e : ordered) {
        sb.append("输入：").append(e.input())
          .append("\n输出：").append(e.output()).append("\n\n");
    }
    sb.append("输入：").append(input).append("\n输出：");
    return sb.toString();
}
```

**注意**：`assemble` 里重新算了一次 embedding，生产上应该把输入向量缓存下来复用（`select` 里已经算过一次）。

### 7.4 缓存

示例选择是 CPU/网络开销，同一个 `(inputHash, exampleSetVersion, k)` 可以直接缓存：

```java
@Cacheable(value = "exampleSelection",
           key = "#inputHash + ':' + #exampleSetVersion + ':' + #k")
public List<Example> selectCached(...) { ... }
```

TTL 不要超过示例集刷新周期（比如示例每天更新，TTL 设 1 小时即可）。

---

## 八、怎么评测示例策略

### 8.1 必须有的基线

| 基线 | 用途 |
|---|---|
| 零样本 | 证明示例确实有用（有时没用） |
| 固定 5 条 | 对比动态选择是否值得 |
| 随机 5 条 | 看方差 |
| kNN 5 条 | 看相似度检索的净收益 |
| 本文混合策略 | 候选方案 |

**没有零样本基线，你无法判断"提升"是不是示例本身带来的。**

### 8.2 指标

- 主指标：任务准确率 / F1（按类别分层看，别只看总体）；
- 稳定性：同一评测集跑 5 次（换随机种子）的标准差——**动态策略如果方差大，线上会抖**；
- 成本：平均 prompt token、P95 延迟；
- 覆盖率：长尾类别的召回提升（示例选择的主要卖点）。

### 8.3 显著性

500 条样本上提升 2 个点，可能是噪声。用配对检验（McNemar）或 bootstrap 置信区间；**别拿 50 条样本的 +4pt 当结论**。

---

## 九、八个生产踩坑

1. **示例全是同一类**：长尾输入直接崩，且模型学会了"永远答咨询"。
2. **示例与评测集重叠**：指标虚高，上线打回原形。
3. **示例顺序按标签分组**：模型学到位置伪模式，换个排列就失效。
4. **示例太长挤掉检索证据**：RAG 场景准确率反而下降。
5. **换 embedding 模型没换示例集**：检索结果全变，效果漂移且无法归因。
6. **随机选择但没固定种子**：同一个 case 两次结果不同，客服投诉"你们的 AI 一会一个说法"。
7. **示例里有敏感数据**：把真实用户手机号、身份证当示例，直接违规。
8. **示例集多年不更新**：线上分布早变了，示例还在讲三年前的业务。

---

## 十、五个面试追问

**Q1：few-shot 示例越多越好吗？**

不是。收益在 3~8 个之间拐弯，之后边际收益接近 0，但 token 成本和延迟线性上升，还会挤占检索/工具结果的空间。**示例数量应该由评测拐点和上下文预算共同决定**。

**Q2：为什么 kNN 选出的示例效果不一定好？**

相似度只保证"话题一致"，不保证"决策边界被澄清"。如果召回的示例全是同一类，模型学不到区分；正确做法是分层 + 标签打散 + 边界对。

**Q3：示例顺序真的会影响结果吗？**

会。存在 recency bias、标签顺序偏差、多数标签偏差。工程上要标签交错、最相关放最后、固定随机种子保证可复现。

**Q4：怎么防止示例污染评测？**

示例池与评测集做内容指纹去重（SimHash/编辑距离），示例来源打标，评测时按来源分层；并定期轮换示例池。

**Q5：动态示例选择增加了延迟，值得吗？**

看收益/成本比。如果准确率提升 > 3pt 且 P99 延迟增加 < 30ms，通常值得；如果只是 1pt，优先用固定示例 + 更好的指令。**选择器本身也要进预算**。

---

## 总结

- 示例的作用是**任务定义、格式锚定、边界演示、去偏**，不是灌知识；
- 数量取 3~8，按类别数与预算动态决定，别默认 10+；
- 选择策略用"硬过滤 → 每类保底 → 相似补充 → 边界对 → 去重 → 排序"的混合管线；
- 顺序要交错、最相关放最后、随机必须可复现；
- 示例集是 prompt 的一部分，必须版本化并纳入评测与污染检查；
- 最后一条：**先跑零样本基线**，很多任务根本不需要 few-shot。
