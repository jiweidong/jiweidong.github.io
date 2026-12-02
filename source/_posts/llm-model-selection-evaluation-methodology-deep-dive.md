---
title: 【AI 体系】大模型选型评测方法论：golden set、统计显著性与成本-延迟帕累托
date: 2026-12-02 08:40:00
tags:
  - AI
  - 大模型
  - 评测
  - 模型选型
  - 工程化
categories:
  - AI 体系
author: 东哥
---

# 【AI 体系】大模型选型评测方法论

## 面试官：你怎么给一个业务选大模型？

这道题 90% 的人会答成"看榜单"或者"用最强的那个"。但真实项目里，选型是一个**多目标约束下的决策问题**：

- 榜单第一的模型，可能不支持你要的私有化部署；
- 便宜的模型，可能在你这个领域的长尾问题上错得离谱；
- 平均分更高的模型，可能 P95 延迟翻倍，把首字时间拖到 3 秒；
- 你测出来 A 比 B 高 2 分，但样本只有 50 条——这个"高 2 分"很可能只是噪声。

这篇文章给一套可复用的选型方法论：**硬约束筛选 → 评测集构建 → 多维测量 → 统计检验 → 帕累托决策 → 线上验证**。附 Java 实现。

> 说明：本文不推荐任何具体模型。模型三个月一换，方法论三年不变。

---

## 一、先做减法：硬约束筛选

在比较"谁更聪明"之前，先把不满足硬约束的候选直接淘汰。这一步通常能从 20 个模型砍到 5 个。

| 约束类别 | 具体问题 | 淘汰方式 |
|---|---|---|
| 合规 | 数据能否出境？能否私有化？ | 法务/安全一票否决 |
| 上下文 | 你的最长输入是多少 token？ | 低于需求的直接出局 |
| 输出形态 | 必须支持 JSON Schema / 严格结构化？ | 实测 100 次，格式合规率 < 99% 出局 |
| 工具调用 | 是否支持并行 tool calls、流式参数？ | 看协议能力，不只看文档 |
| 语言 | 中文长尾、方言、专业术语表现 | golden set 分语言统计 |
| 生态 | SDK 是否成熟（Java 侧尤其）、是否有 Java 客户端 | 影响交付速度 |
| 商务 | 单价、配额、SLA、是否有最低消费 | 商务前置 |

**关键原则：硬约束用"通过/不通过"，不要折算成分数。** 一旦把"不支持私有化"折成 -10 分，就会出现"总分最高的模型不能用"的荒谬结论。

```java
public record ModelSpec(
        String id,
        int maxContextTokens,
        boolean supportsJsonSchema,
        boolean supportsParallelTools,
        boolean onPremise,
        boolean dataResidencyOk,
        double priceInPerMillion,
        double priceOutPerMillion) {

    public boolean passes(HardRequirements req) {
        return maxContextTokens >= req.minContext()
                && (!req.requireJsonSchema() || supportsJsonSchema)
                && (!req.requireParallelTools() || supportsParallelTools)
                && (!req.requireOnPremise() || onPremise)
                && (!req.requireDataResidency() || dataResidencyOk);
    }
}
```

---

## 二、评测集：选型的地基

### 2.1 为什么不能用公开榜单

| 偏差 | 表现 | 后果 |
|---|---|---|
| 数据污染 | 训练集见过测试题 | 分数虚高，线上崩 |
| 风格偏好 | 裁判偏爱长答案、Markdown、列表 | "话多"的模型赢，不是因为对 |
| 任务错配 | 榜单考数学/代码，你做客服问答 | 相关性低 |
| 版本漂移 | 供应商静默更新模型 | 你测的和上线的不一样 |
| 聚合掩盖 | 只看平均分 | 长尾/少数语言崩了看不出来 |

公开榜单（包括 Arena 类 Elo）适合**建立候选池**，不适合**做最终决策**。Elo 还有一个额外问题：它是相对排名，且对"对局分布"敏感——你的业务分布和 Arena 的用户分布大概率不同。

### 2.2 构建自己的 golden set

**规模**：100~300 条起步。不要一上来做 2000 条，先用小集快速迭代评测脚本，再扩充。

**分层抽样**（按业务真实分布加权）：

```
意图维度：售前咨询 30% / 售后问题 40% / 投诉 10% / 闲聊 10% / 边界外 10%
难度维度：简单 50% / 中等 30% / 困难 20%
长度维度：短(<100字) 40% / 中 40% / 长(>2000字) 20%
语言维度：中文 80% / 英文 15% / 混合 5%
```

**每条样本要有**：

- `input`：真实用户输入（脱敏）；
- `context`（RAG 场景）：应被检索到的证据；
- `reference`：参考答案或**评分要点**（rubric），不是唯一标准答案；
- `must_include` / `must_not_include`：硬性事实与禁止内容；
- `slice` 标签：用于分维度统计。

**去污染检查**：把 golden set 的 input 与训练语料（如果能拿到）做 n-gram 重叠检测。做不到就至少检查"模型是否在没见过的情况下答对"——用改写版本再测一遍。

### 2.3 样本量：先算清楚再开跑

要检测"两个模型差 5 个百分点"，需要多少样本？

```
n ≈ z² × p(1-p) / e²
```

- 置信水平 95% → `z = 1.96`
- 取最坏情况 `p = 0.5` → `p(1-p) = 0.25`
- 误差 `e = 0.05`

```
n ≈ 3.8416 × 0.25 / 0.0025 ≈ 384
```

也就是说：**单模型准确率的 95% 置信区间宽度 ±5%，需要约 384 条**。

但选型通常是**配对比较**（同样样本跑两个模型），配对设计能大幅降低方差——因为样本难度被抵消了。配对场景下，检测 5 个点的差异，往往 150~200 条就够（取决于不一致样本比例）。

**这是很多人忽略的一点：先算样本量，再决定评测集大小。** 用 50 条测出"B 比 A 高 4 分"然后拍板上线，是在赌运气。

---

## 三、测量：三类指标，各有各的坑

### 3.1 自动指标（客观、可复现）

| 任务 | 指标 | 坑 |
|---|---|---|
| 分类/意图 | Accuracy、Macro-F1 | 类别不平衡时 Accuracy 骗人 |
| 抽取 | 字段级 Precision/Recall | 边界与格式归一化要先做 |
| 检索 | recall@k、nDCG@10、MRR | k 要与业务实际使用一致 |
| 生成（有参考答案） | ROUGE/BLEU | 与人类判断相关性弱，别当主指标 |
| 结构化输出 | 格式合规率、Schema 校验通过率 | **必须单列，不能混进质量分** |
| 工具调用 | 工具选择准确率、参数正确率、调用轮次 | 要看"该调没调"和"不该调却调" |

### 3.2 LLM-as-Judge（可扩展，但要校准）

做法：用强模型按 rubric 打分（1~5）或做 pairwise 比较。

四个必须处理的偏差：

1. **位置偏差**：pairwise 时交换 A/B 顺序各跑一次，不一致的样本记为 tie；
2. **长度偏差**：rubric 里明确"简洁性"要求，或对长度做回归后比较；
3. **自我偏好**：不要用候选模型自己当裁判；
4. **评分漂移**：固定 judge 模型版本 + temperature=0 + 固定 prompt。

**校准门槛**：judge 与人工标注的一致率（Cohen's κ）≥ 0.7 才能用于决策。低于这个值，judge 只能用来"筛掉明显差的"，不能用来"选最好的"。

```java
// 位置偏差消除：双向评估
public JudgeResult judgePairwise(String question, String a, String b, Judge judge) {
    Verdict v1 = judge.compare(question, a, b);   // A 在前
    Verdict v2 = judge.compare(question, b, a);   // B 在前
    if (v1.winner() == v2.winner()) return v1;    // 一致
    return JudgeResult.tie();                     // 顺序敏感 → 记平局
}
```

### 3.3 人工抽检（昂贵，但不可省）

按**分层配额**抽 5%~10%：每个意图、每个难度都要覆盖，不要随机抽（随机抽会全是简单样本）。

标注规范要写清楚：

- 什么算"正确"（事实正确 vs 表达流畅，分开打）；
- 部分正确怎么给分；
- 引用不存在/编造事实 = 0 分（幻觉零容忍场景）；
- 两人独立标注，`κ < 0.7` 要仲裁并修规范。

---

## 四、统计检验：别把噪声当提升

### 4.1 比例指标的置信区间：用 Wilson，不用正态近似

小样本或接近 0/1 的比例，正态近似会给出越界区间。Wilson 区间更稳：

```java
public static double[] wilsonInterval(int successes, int n, double z) {
    double p = (double) successes / n;
    double denom = 1 + z * z / n;
    double center = (p + z * z / (2.0 * n)) / denom;
    double margin = z * Math.sqrt(p * (1 - p) / n + z * z / (4.0 * n * n)) / denom;
    return new double[]{Math.max(0, center - margin), Math.min(1, center + margin)};
}
```

判读：**两个模型的置信区间大面积重叠时，不要宣称"谁更好"。**

### 4.2 配对比较：McNemar 检验

同一批样本跑 A、B，统计四种结果：

|  | B 对 | B 错 |
|---|---|---|
| **A 对** | a | b |
| **A 错** | c | d |

只有 `b` 和 `c`（不一致对）携带信息。检验统计量：

```
χ² = (|b − c| − 1)² / (b + c)      （连续性校正）
```

`b + c < 25` 时改用精确二项检验。

```java
public static double mcnemarP(int b, int c) {
    int n = b + c;
    if (n == 0) return 1.0;
    if (n < 25) {
        // 精确二项：H0 下 b ~ Binomial(n, 0.5)，双尾
        int k = Math.min(b, c);
        double p = 0;
        for (int i = 0; i <= k; i++) p += binomPmf(n, i, 0.5);
        return Math.min(1.0, 2 * p);
    }
    double chi2 = Math.pow(Math.abs(b - c) - 1, 2) / (double) n;
    return 1 - chiSquareCdf(chi2, 1);   // df=1
}
```

### 4.3 Bootstrap：不依赖分布假设

对召回率、nDCG 这类非比例指标，bootstrap 最省事：

```java
public static double[] bootstrapCi(double[] perSampleScores, int iterations, double alpha) {
    int n = perSampleScores.length;
    double[] means = new double[iterations];
    ThreadLocalRandom rnd = ThreadLocalRandom.current();
    for (int i = 0; i < iterations; i++) {
        double sum = 0;
        for (int j = 0; j < n; j++) sum += perSampleScores[rnd.nextInt(n)];
        means[i] = sum / n;
    }
    Arrays.sort(means);
    return new double[]{
            means[(int) (alpha / 2 * iterations)],
            means[(int) ((1 - alpha / 2) * iterations) - 1]
    };
}
```

**1000 次起步，要求高就 10000 次。** 注意：bootstrap 假设样本独立同分布，分层抽样时要**分层重采样**，否则区间会偏窄。

### 4.4 多重比较：测 10 个模型，总有一个"显著"

同时比较 10 个模型会产生 45 个两两比较。按 α=0.05，即使全都一样，也期望有 2 个"显著"。

修正方式：

- **Holm-Bonferroni**（简单、保守）：把 p 值排序后与 `α/(m-i+1)` 比较；
- 或者干脆**减少比较次数**：先按硬约束和帕累托筛到 2~3 个候选，再做检验。

---

## 五、成本与延迟：把"体验"折成钱

### 5.1 单请求成本

```
cost = in_tokens × price_in / 1e6 + out_tokens × price_out / 1e6 + cached_tokens × price_cached / 1e6
```

**三个容易算错的地方**：

1. **tokenizer 不同**：同样 1000 字中文，不同模型可能是 700~1400 token。必须用目标模型的 tokenizer 统计，不能拿一个模型的数字套所有模型。
2. **输出长度是模型行为**：话多的模型输出 token 多，即使单价相同，实际成本更高。要用**同一批 prompt 的实测输出长度**，不要假设。
3. **重试与失败**：格式不合规要重试，超时要重发。有效成本 = 单价成本 × (1 + 重试率)。

月度估算：

```
月成本 ≈ 日请求数 × 30 × 单请求成本 × (1 + 重试率)
```

### 5.2 延迟要拆成三段

| 指标 | 含义 | 用户感知 |
|---|---|---|
| TTFT | 首 token 时间 | "点了之后多久有反应" |
| TPOT | 每 token 时间 | "读起来流不流畅" |
| Total | 总时长 | 长答案的完成时间 |

**只看平均值会骗人。** 决策要看 P95：平均 800ms、P95 4s 的模型，体验比"平均 1.2s、P95 1.6s"差得多。

### 5.3 成本-延迟帕累托

把每个候选画在"质量（y）× 成本（x）"和"质量 × P95 延迟"两张图上，只保留**帕累托前沿**上的模型：

```
质量
 ↑
 │   C（贵但最好）
 │      B（中等）
 │  A（便宜够用）      D（又贵又差）← 直接淘汰
 └──────────────→ 成本
```

D 被 A 支配（更贵且更差），永远不选。真正要决策的是 A/B/C 之间"多花的钱值不值那点质量"。

---

## 六、稳定性：上线后才暴露的维度

这一维度在离线评测里最容易被忽略，但它决定线上事故率。

| 指标 | 测法 | 红线（示例） |
|---|---|---|
| 429 率 | 按目标 QPS 压 30 分钟 | > 1% 不可接受 |
| 超时率 | P99 延迟 + 超时设置 | > 0.5% 要评估 |
| 格式合规率 | 1000 次结构化输出 | < 99% 不可接受 |
| 长上下文衰减 | 在 4k/8k/16k/32k 处插入关键信息 | 32k 处召回 < 80% 要标注 |
| 输出长度稳定性 | 同一 prompt 跑 50 次 | 方差过大影响成本 |
| 版本漂移 | pin 版本 + 每周回归 | 分数掉 3 点告警 |

**长上下文衰减**特别值得测：很多模型标称 128k，但"能放进去"和"能用上"是两件事。做法是 needle-in-a-haystack：在长文档不同位置放一个关键事实，看模型能否答出。

---

## 七、决策：加权矩阵 + 敏感性分析

### 7.1 加权评分表

| 维度 | 权重 | 模型 A | 模型 B | 模型 C |
|---|---|---|---|---|
| 质量（recall/准确率） | 40% | 0.82 | 0.86 | 0.88 |
| 成本（归一化，越低越好） | 25% | 0.90 | 0.60 | 0.30 |
| 延迟 P95（归一化） | 20% | 0.85 | 0.70 | 0.55 |
| 稳定性（合规率/错误率） | 10% | 0.95 | 0.92 | 0.90 |
| 生态与交付（Java SDK 等） | 5% | 0.90 | 0.80 | 0.70 |
| **加权总分** | | **0.855** | **0.782** | **0.700** |

这类表格的价值不在"算出最高分"，而在**暴露权衡**：C 质量最好但成本只有 0.3 分，说明它贵得多。

### 7.2 敏感性分析：权重变了结论还成立吗？

把质量权重从 40% 调到 55%，看排名是否翻转。如果"质量权重 45% 时 B 反超 A"，那这个决策就是脆弱的，需要更多数据或更明确的业务优先级。

**这一步比加权本身重要。** 很多"选型结论"经不起权重 ±10% 的扰动，本质是在噪声上做决策。

### 7.3 组合策略：不一定只选一个

生产上常见的更优解是**路由 + 级联**：

- 简单请求走便宜模型（占比 70%），复杂请求走强模型（30%）；
- 先用小模型试，置信度低再升级（cascade）；
- 用缓存/语义缓存吃掉重复请求。

组合后的"加权成本"往往低于单一强模型，质量接近。选型时要把这种组合也作为一个"候选方案"参与比较。

---

## 八、Java 实现：一个最小可用的选型 harness

```java
public record EvalSample(String id, String input, String reference,
                         Set<String> mustInclude, String slice) { }

public record ModelOutput(String sampleId, String text, long ttftMs,
                          long totalMs, int inTokens, int outTokens,
                          boolean schemaValid, Throwable error) { }

public class SelectionHarness {

    private final Map<String, ChatClient> models;      // Spring AI ChatClient
    private final Grader grader;                       // 自动 + judge + 人工结果合并
    private final Semaphore inflight = new Semaphore(16);

    public Map<String, EvalReport> run(List<EvalSample> samples) throws Exception {
        Map<String, EvalReport> reports = new LinkedHashMap<>();
        for (var entry : models.entrySet()) {
            String modelId = entry.getKey();
            ChatClient client = entry.getValue();
            List<ModelOutput> outputs = new ArrayList<>();

            // 固定 temperature=0，减少随机性；每条样本跑 1 次，配对比较
            try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
                List<Future<ModelOutput>> fs = samples.stream()
                        .map(s -> pool.submit(() -> invoke(client, modelId, s)))
                        .toList();
                for (Future<ModelOutput> f : fs) {
                    try { outputs.add(f.get()); }
                    catch (Exception e) { /* 记为失败样本，不丢弃 */ }
                }
            }

            double[] scores = grader.scoreAll(samples, outputs);      // 每条 0/1 或连续分
            double[] ci = Stats.bootstrapCi(scores, 2000, 0.05);
            reports.put(modelId, new EvalReport(
                    modelId,
                    mean(scores),
                    ci[0], ci[1],
                    schemaValidRate(outputs),
                    p95(outputs.stream().map(ModelOutput::ttftMs).toList()),
                    p95(outputs.stream().map(ModelOutput::totalMs).toList()),
                    costPerCall(outputs, modelId),
                    failureRate(outputs)));
        }
        return reports;
    }

    private ModelOutput invoke(ChatClient client, String modelId, EvalSample s) {
        inflight.acquireUninterruptibly();
        long t0 = System.nanoTime();
        try {
            var resp = client.prompt()
                    .user(s.input())
                    .options(ChatOptions.builder().temperature(0.0).build())
                    .call();
            long total = (System.nanoTime() - t0) / 1_000_000;
            return new ModelOutput(s.id(), resp.content(), total, total,
                    resp.metadata().getUsage().getPromptTokens(),
                    resp.metadata().getUsage().getCompletionTokens(),
                    SchemaValidator.isValid(resp.content()), null);
        } catch (Exception e) {
            return new ModelOutput(s.id(), null, -1, -1, 0, 0, false, e);
        } finally {
            inflight.release();
        }
    }
}
```

三个工程要点：

1. **失败样本不能丢**。丢了会把"经常超时"的模型算成"高分"，因为它只在成功的请求上被评分。失败应记为 0 分并计入失败率。
2. **配对**：同一批 samples、同一顺序、同样 temperature=0，才能做 McNemar。
3. **结果落库**（模型 id、版本、时间、样本 id、分数、token、延迟），否则三个月后无法复现结论。

报告输出建议：

```
model            acc    95%CI           schema  TTFT-p95  P95     cost/1k  fail
model-a          0.821  [0.781,0.857]   0.998   620ms     1.9s    $1.10    0.2%
model-b          0.864  [0.827,0.895]   1.000   910ms     2.8s    $3.40    0.1%
model-c          0.881  [0.845,0.910]   0.994   1180ms    3.6s    $7.90    0.4%
```

配合 McNemar：A vs B，`b=38, c=71` → χ²=(33-1)²/109≈10.3 → p≈0.001，差异显著。

---

## 九、七个常见错误

**坑 1：用 50 条样本下结论。**
置信区间宽到 ±14 个点，任何排名都不可信。先算样本量。

**坑 2：测试集被污染。**
直接用网上公开题，模型可能见过。至少做改写版本对照。

**坑 3：只测平均，不测尾部和分片。**
平均分掩盖"某个意图全错"。必须按 slice 出报表。

**坑 4：忽略 tokenizer 差异。**
用 A 的 token 数乘 B 的单价，成本能差 40%。

**坑 5：让被测模型当裁判。**
自我偏好会系统性抬高自己。用第三方强模型，且固定版本。

**坑 6：忽略版本漂移。**
供应商静默升级，你 pin 的是别名不是快照。要固定具体版本号，并做每周回归。

**坑 7：离线赢了就直接全量。**
必须影子 + 灰度。离线评测集再真，也替代不了线上分布。

---

## 十、面试高频追问

**Q1：榜单和自建评测集，怎么取舍？**
榜单用来"发现候选"，自建集用来"做决策"。榜单的价值是省去从 0 到 1 的筛选成本，但它测的任务分布、评分方式、数据新鲜度都不可控。

**Q2：没有标注数据怎么办？**
三步走：先用 LLM-as-Judge 在 50 条上跑，人工校准 κ；κ 达标后扩到 300 条；同时把线上真实 badcase 持续回流成新样本。没有标注就从"小规模人工 + judge 扩展"开始，不要等。

**Q3：Elo 分数能直接用吗？**
不能。Elo 是相对排名，依赖对局分布；它测的是"人类偏好"，而你的业务可能需要"事实准确性"，两者不一致是常态。可以把 Elo 当先验，不能当结论。

**Q4：怎么比较两个模型的成本？**
统一口径：同一批 prompt、各自 tokenizer 统计 token、实测输出长度、加上重试率。然后算"每 1000 次请求成本"或"每万次会话成本"，不要只比单价。

**Q5：A 比 B 高 3 分，怎么判断是不是噪声？**
配对 McNemar 检验 + bootstrap CI。若 p > 0.05 或 CI 重叠，就不能宣称更优，只能说"未观察到显著差异"。

**Q6：为什么强调 P95 而不是平均延迟？**
用户感知由尾部决定。流式场景下 TTFT 的 P95 直接决定"卡不卡"的第一印象，平均值会被大量快速请求稀释。

**Q7：选型之后怎么防止效果退化？**
三道防线：模型版本 pin + 每周固定 golden set 回归；线上守护指标（格式合规率、拒答率、点踩率）告警；每季度重跑一次选型（模型迭代很快，去年的结论今年可能反转）。

---

## 总结

选型方法论可以压成六步：

1. **硬约束一票否决**——不满足的不进比较；
2. **自建 golden set**——分层、去污染、先算样本量；
3. **多维测量**——质量、格式、成本、TTFT/P95、稳定性分开测；
4. **统计检验**——Wilson 区间、McNemar、bootstrap、多重比较校正；
5. **帕累托 + 敏感性**——只在前沿上选，并验证结论对权重是否稳健；
6. **线上验证**——影子、灰度、守护指标、定期复评。

最后一句：**选型不是"选出最强模型"，而是"在约束下选出最合适的权衡，并能证明这个权衡是对的"。** 前者靠感觉，后者靠数据。
