---
title: 【AI 体系】LLM 置信度校准与选择性预测：让「不知道」变成可执行的阈值
date: 2026-12-16 08:00:00
tags:
  - AI
  - LLM
  - 评测
  - 校准
  - 工程化
categories:
  - AI 体系
author: 东哥
---

# 【AI 体系】LLM 置信度校准与选择性预测

## 前言

「模型说自己有 95% 把握」——这句话值多少钱？

大多数团队的做法是这样的：先看准确率，觉得「87% 还行」，然后拍一个阈值「置信度低于 0.7 就转人工」。上线两个月后有人发现，模型标 0.9 以上的回答里，实际错误率还有 12%；而标 0.6 的回答，有的比 0.9 的还准。阈值形同虚设。

问题不在于模型「不自信」，而在于：**LLM 输出的分数（logprob 或自然语言置信度）不是校准过的概率**，而阈值又是按业务代价拍出来的。两者之间缺了一层——**校准（calibration）**，以及建立在校准之上的**选择性预测（selective prediction）**：什么时候该答、什么时候该拒答、拒答之后走哪条路。

先划清边界：本篇讲的是「概率与阈值」，不涉及「内容对不对」的验证。引用校验、NLI 检查、幻觉检测是上一层的 grounding 问题（见 `llm-hallucination-mitigation-grounding-deep-dive`），而「反思式」的多轮自我纠错属于 prompt 策略（见 Agent 核心架构篇）。这三件事经常混在一起，但工程上必须分开：**先校准分数，再决定用不用这个分数做路由。**

## 一、校准：说要 90%，就得真的有 90%

一个分类器/回答器，如果它对「置信度为 p」的那一批问题，实际正确率接近 p，就叫**校准良好**。

把预测按置信度分桶，画「置信度 vs 实际准确率」，就是 **reliability diagram（可靠性图）**。理想情况下它是对角线；现实中 LLM 常常表现为：

| 置信度区间 | 样本数 | 实际准确率 |
| --- | --- | --- |
| 0.50–0.60 | 120 | 0.46 |
| 0.60–0.70 | 300 | 0.55 |
| 0.70–0.80 | 420 | 0.64 |
| 0.80–0.90 | 260 | 0.78 |
| 0.90–1.00 | 180 | 0.86 |

整体准确率 0.66，看起来还行；但每一档的置信度都比实际高 10 个百分点左右——**这是典型的过度自信**。如果阈值定在 0.8，你以为会放行「九成把握」的答案，实际放行的是「七成八正确」的答案。

度量指标：

**ECE（Expected Calibration Error）**：

```
ECE = Σ_b (n_b / N) * |acc_b - conf_b|
```

按上面那张表（用各桶置信度中点 0.55/0.65/0.75/0.85/0.95 与准确率对比）算：0.094×0.09 + 0.234×0.10 + 0.328×0.11 + 0.203×0.07 + 0.141×0.09 ≈ **0.095**，约 9 个百分点，已经不小了。ECE 的缺点是依赖分桶方式（等宽 vs 等频）和样本量，通常要配合 bootstrap 置信区间报告。

**Brier score**：`mean((p - y)^2)`，同时惩罚「说错」和「说满」，对单个样本敏感，适合和 ECE 一起看。

**NLL（负对数似然）**：`-mean(y·log p + (1-y)·log(1-p))`，校准训练的目标函数，也是 Platt/Temperature scaling 拟合时的损失。

## 二、置信度信号从哪里来

LLM 不像传统分类器那样直接给你一个 softmax 概率。常见的五种来源，各有各的偏：

| 信号 | 获取方式 | 优点 | 问题 |
| --- | --- | --- | --- |
| token logprob | API 的 `logprobs` | 便宜、连续 | 长度偏置、采样影响、推理模型常不提供 |
| 序列置信度 | 上述按 token 聚合 | 实现简单 | 乘积爆炸、必须取均值或几何平均 |
| 语言化置信度 | 让模型输出 0–100 | 通用、无 API 门槛 | 过度自信、随 prompt 波动大 |
| 自洽投票 | 多次采样取一致率 | 对推理题有效 | 成本 ×k、需采样温度 |
| 外部信号 | 检索分数、引用覆盖、工具成功 | 与正确性强相关 | 需要额外管线，覆盖不全 |

### 1. token logprob 的三个陷阱

**长度偏置**。一条 20 token 的回答，其序列概率是 20 个概率的乘积，几乎注定比 5 token 的回答小。直接比较序列概率，等于惩罚长回答。常见修正：取 mean logprob（或长度归一化）。

**采样温度**。温度 > 0 时，返回的 logprob 是采样分布的 logprob，不是「模型对这个答案的确信程度」。同一问题两次采样，logprob 不同，答案也可能不同。做校准数据时应在低温 / 固定温度下采集，或明确记录温度并在同一温度下校准。

**不是概率**。token 级 logprob 是局部选择，序列级的「正确概率」并不是它自然对应的量。更麻烦的是，很多推理模型（带 thinking 的）压根不返回 logprob，或者只返回中间 token 的。这就是为什么需要下面的语言化置信度。

### 2. 语言化置信度：能自报家门，但不能全信

让模型在答案后追加一个 JSON 字段：

```json
{"answer": "...", "confidence": 85}
```

要注意：

- **置信度必须单独生成**，不要和答案混在一起——否则模型会先写答案、再为答案找理由，一致性偏高；
- prompt 的句式、量表（0–10 / 0–100 / 高·中·低）会系统性改变数值，换 prompt 就要重新校准；
- 经验上语言化置信度**系统性偏高**，且对「看起来熟悉」的题目更过分自信；
- 可以通过「先列不确定点，再给置信度」来略微缓解，但不能根除。

### 3. 自洽投票

同一问题采样 k 次（temperature 0.7 左右），取最终答案的众数比例作为置信度。对事实性问答效果有限（错误可能高度一致），对数学/推理类效果更好。成本是 k 倍，通常只在离线评测或高价值低流量场景用。

### 4. 外部信号

检索场景里，**检索分数 + 引用覆盖率 + 实体一致性**往往比模型自评更可靠：

```java
record ConfidenceFeatures(
        double meanLogprob,     // 0.0 ~ 0.0? 通常是负数
        double citationCoverage,// 被引用句子 / 总句子
        double retrievalTopScore,
        double toolSuccessRate,
        double verbalized) {}
```

把这些特征拼成一个特征向量，在标注集上训练一个一维/低维校准器（见下节），通常比单用某一个信号稳得多。这也是为什么「校准」在工程上是一个**模型**，而不是一个公式。

## 三、校准方法：从温度缩放谈起

### 1. Temperature Scaling

对分类 logits `z`，校准后的概率是 `softmax(z / T)`。`T > 1` 会把分布压平（缓解过度自信），`T < 1` 会锐化。`T` 只有一个参数，在验证集上最小化 NLL 即可，**不改变准确率，只改变置信度**。

```java
public final class TemperatureScaler {
    private double temperature = 1.0;

    public void fit(double[] logits, int[] labels) {
        double best = 1.0, bestLoss = Double.MAX_VALUE;
        for (double t = 0.05; t <= 5.0; t += 0.01) {
            double loss = 0;
            for (int i = 0; i < logits.length; i++) {
                double p = sigmoid(logits[i] / t);
                double y = labels[i];
                loss -= y * Math.log(Math.max(p, 1e-9))
                        + (1 - y) * Math.log(Math.max(1 - p, 1e-9));
            }
            if (loss < bestLoss) { bestLoss = loss; best = t; }
        }
        this.temperature = best;
    }

    public double calibrate(double logit) { return sigmoid(logit / temperature); }

    private static double sigmoid(double x) { return 1 / (1 + Math.exp(-x)); }
}
```

严格来说，多分类用 softmax，二分类/单分数场景用 sigmoid，这种一维形式更常叫 **Platt scaling**。工程上对 LLM 的「答案是否正确」二分类，Platt + mean logprob 特征是最容易落地的基线。

### 2. 直方图分桶（Histogram Binning）

把分数切成 B 个区间，每个区间用校准集上的实际准确率替换原始分数：

```java
public final class HistogramCalibrator {
    private final double[] edges;       // 长度 B+1
    private final double[] binAcc;      // 长度 B

    public HistogramCalibrator(double[] edges, double[] scores, int[] labels) {
        this.edges = edges;
        this.binAcc = new double[edges.length - 1];
        int[] n = new int[binAcc.length];
        double[] pos = new double[binAcc.length];
        for (int i = 0; i < scores.length; i++) {
            int b = binOf(scores[i]);
            n[b]++;
            pos[b] += labels[i];
        }
        for (int b = 0; b < binAcc.length; b++) {
            // 样本太少的桶退回原始均值，避免极端值
            binAcc[b] = n[b] >= 30 ? pos[b] / n[b] : (edges[b] + edges[b + 1]) / 2;
        }
    }

    public double calibrate(double score) { return binAcc[binOf(score)]; }

    private int binOf(double s) {
        for (int i = 0; i < binAcc.length; i++) {
            if (s < edges[i + 1]) return i;
        }
        return binAcc.length - 1;
    }
}
```

分桶法的优点是**不做分布假设**，缺点是不连续、需要足够样本，边界外推会出问题。实践中可以先用等频分桶，桶内样本少于 30 就合并。

### 3. 保序回归（Isotonic Regression）

在分数单调性假设下，找到单调不减的拟合。可以用 PAVA 算法实现，比直方图平滑，但同样需要足够数据，且可能过拟合。sklearn 的 `IsotonicRegression` 就够用；Java 自己写 PAVA 大概三十行。生产上建议：**先用 Platt，简单、可解释、参数只有一个；数据量大了再上 isotonic。**

### 4. 分段校准

全局校准只保证「整体上」对得上。真实的失准往往在子群体上：

- 长上下文（>8K）比短上下文更过度自信；
- 小语种/领域术语更多错误；
- 某个意图（比如「对比价格」）比闲聊更容易错；
- 使用了工具 vs 未使用工具。

所以要在评估时按**意图 × 长度 × 语言**分段算 ECE。如果分段 ECE 差距大，就应该做分段校准（每个 segment 独立的校准器），并保证每段有足够的标注样本。

## 四、选择性预测：把「不确定」变成决策

校准之后，我们有了 `p(correct | x)`。接下来才是业务：

- 回答（answer）
- 追问澄清（clarify）
- 补充检索后再答（retrieve-more）
- 转人工（escalate）
- 拒答（abstain）

这就是**选择性预测**：模型可以选择「不回答」。核心指标有两个：

- **Coverage（覆盖率）**：回答量 / 总量；
- **Risk（风险）**：在已回答的样本里错误率。

用阈值 t 把所有样本按置信度排序，选择前 t 覆盖的部分回答，就得到 **risk–coverage curve**。曲线下的面积叫 **AURC**，越小越好。一个只会在简单题上答、难题全拒答的系统，AURC 会很漂亮，但 coverage 很低——所以这两个指标必须一起看。

### 阈值怎么定：用代价矩阵，不要拍脑袋

假设：

- 答对收益 `C_correct`（可以理解为 1 个单位的业务价值）；
- 答错代价 `C_wrong`（客诉、返工、信任损失，通常远大于 1）；
- 弃答/转人工成本 `C_abstain`（人工工时、体验损失）。

那么对一个置信度为 p 的样本：

```
E[cost | answer]   = (1 - p) * C_wrong
E[cost | abstain]  = C_abstain
```

当 `(1 - p) * C_wrong > C_abstain` 时，弃答更划算。解出阈值：

```
p* = 1 - C_abstain / C_wrong
```

举例：`C_wrong = 10`，`C_abstain = 2`，则 `p* = 0.8`。**这就是阈值公式，而不是「感觉 0.7 差不多」。** 如果答错代价是 100、转人工成本是 2，阈值就到 0.98——这说明在高风险场景，只靠置信度阈值不够，必须叠加内容校验（引用校验、规则校验），因为模型很少能稳定给出 0.98 以上的置信度。

```java
public record DecisionPolicy(double wrongCost, double abstainCost) {
    public double threshold() {
        return 1.0 - abstainCost / wrongCost;
    }

    public Action decide(double calibratedP) {
        if (calibratedP >= threshold()) return Action.ANSWER;
        // 中间地带：低成本动作优先
        if (calibratedP >= threshold() - 0.15) return Action.RETRIEVE_MORE;
        return Action.ESCALATE;
    }
}
```

多档决策比二值阈值更实用：高效率区间直接答，中间区间「再查一次」，低区间转人工。每一档的边界都应该由代价和容量（人工坐席能接多少）共同决定，而不是只看模型。

## 五、Conformal Prediction：分布无关的覆盖保证

上面的校准依赖于「校准集和线上分布一致」。如果分布漂移，阈值的保证就打折。**Conformal prediction** 提供了一种分布无关的有限样本保证。

分类场景（split conformal）：

1. 在 calibration set 上，对每个样本计算非一致性分数 `s(x, y) = 1 - p̂(y | x)`；
2. 取分位数 `q = ⌈(n+1)(1-α)⌉ / n` 位置的分数；
3. 对新样本，预测集合为 `{y : s(x, y) ≤ q}`。

在可交换（exchangeability）假设下，有 `P(y_true ∈ 预测集合) ≥ 1 - α`。**注意这是边际覆盖**：对每个子群不一定成立。

Java 实现（单阈值版）：

```java
public final class ConformalThreshold {
    private final double q;

    public ConformalThreshold(List<Double> calibrationScores, double alpha) {
        List<Double> sorted = new ArrayList<>(calibrationScores);
        Collections.sort(sorted);
        int n = sorted.size();
        int k = (int) Math.ceil((n + 1) * (1 - alpha));   // 1-based
        this.q = k > n ? Double.POSITIVE_INFINITY : sorted.get(k - 1);
    }

    public boolean accept(double score) { return score <= q; }
    public double threshold() { return q; }
}
```

用途有两个：

- **预测集合大小**：集合里只有一个候选（或集合规模 ≤ k）才回答，否则弃答——这就把「不确定性」变成了一个可计算的弃答规则；
- **风险控制**：如果只关心「答案是错的」这个二元风险，可以把 conformal 当作单侧风险控制工具，使校准集上「已回答且错误」的比例不超过 α。这要求校准集足够大（至少几百条），且线上分布与校准集可交换。

**它的假设一定要讲清楚**：可交换性。线上流量随时间漂移、按用户分层、按租户不同，都会破坏这个假设。实践中的折中：按租户/意图分层做 conformal，每周用最近 N 条带标注的样本重新校准，并监控覆盖率是否跌破目标。

## 六、Java 侧的组装

把上面的东西拼起来，一个可用的「校准 + 决策」组件大概是：

```java
public final class ConfidenceGate {
    private final HistogramCalibrator calibrator;   // 或 Platt
    private final DecisionPolicy policy;
    private final MeterRegistry meters;

    public GateResult evaluate(double rawScore, String segment) {
        double p = calibrator.calibrate(rawScore);
        Action action = policy.decide(p);
        meters.counter("llm.decision", "action", action.name(), "segment", segment).increment();
        meters.gauge("llm.confidence", p);           // 生产上按 segment 打 tag
        return new GateResult(p, action);
    }
}
```

生产上还要有几件事：

1. **校准器的版本管理**：校准参数是「模型 + prompt + 温度」的函数，任何一项变了都要重训、重发、灰度；不要和模型版本脱钩。
2. **在线监控**：`ECE` 只能用带标注的抽样计算（比如每天抽 200 条人工标注）；`abstain_rate`、`wrong_but_confident`（高置信度却错）可以全量埋点。
3. **抽样标注**：线上随机抽样 1%~5% 做人工标注，专门用于每周重算 ECE 和阈值。没有标注就没有校准。
4. **降级路径**：转人工不可用时，要有「给答案 + 显式不确定性提示 + 引用」的兜底，而不是直接抛错。

## 七、七个坑

**坑 1：拿 logprob 的平均值当概率。** mean logprob 是 log 空间的分数，不是 [0,1] 的概率。必须经过 sigmoid / Platt / histogram 转换成概率，再谈阈值。直接用 `-0.35` 做 `if (score > -0.5)`，是把超参数当自然常数。

**坑 2：用同一批数据拟合和评估。** 校准器在校准集上一定好看（尤其是量大的 isotonic），必须在独立测试集上算 ECE。正确切分：train / calibration / test 三份，校准集只用于拟合温度或分位数。

**坑 3：只看全局 ECE。** 全局 0.03 可能掩盖某个意图段 0.2 的 ECE。按段统计，发现差距就分段校准。

**坑 4：模型升级后不重校准。** 换模型、换 prompt、换 temperature、换检索策略，置信度分布都会变。校准参数应绑定 `modelSnapshot + promptVersion + temperature`，发布时作为同一个变更单走灰度。

**坑 5：verbalized confidence 直接进阈值。** 语言化置信度对 prompt 格式极其敏感，且普遍虚高。要么用它做特征训练校准器，要么明确规定「同一套 prompt、同一套量表、同一温度」并定期抽检。

**坑 6：阈值只按准确率选，不按代价选。** 选阈值的目标不是「准确率最高」，而是「期望成本最低」或「在人工容量约束下风险最低」。这两个目标解出来的阈值可能完全不同。

**坑 7：把弃答当失败。** 弃答是系统能力的一部分，不是「模型不行」。要监控的是「该答的答了、该拒的拒了」，以及「弃答后有没有给出有用的下一步」，而不是把 abstain rate 当成 KPI 越低越好。

## 八、面试追问

**Q1：ECE 和 Brier score 有什么区别？**
ECE 衡量的是「分桶后的校准误差」，直观、可画图，但依赖分桶和样本量；Brier 是逐样本的平方误差，同时包含校准和区分度（discrimination）两部分。两者一起看：ECE 看系统偏差，Brier 看整体预测质量。

**Q2：Temperature scaling 会改变模型准确率吗？**
不会。它是对 logits 做单调变换，argmax 不变；它改变的是置信度与真实正确率的对齐。所以它是「校准」而不是「提升」——但正确使用能让阈值和路由更可靠。

**Q3：为什么 conformal prediction 需要可交换性？它被破坏了怎么办？**
因为分位数的覆盖保证是在校准集与测试样本可交换的假设下成立的。流量漂移、按租户分层、按时间分布不同都会破坏。实践上用加权 conformal（按时间衰减权重）、分层 conformal、或定期滚动重校准来缓解；如果完全无法保证，就只能退回「经验校准 + 保守阈值」，并明确无法给出覆盖保证。

**Q4：LLM 的置信度和幻觉是什么关系？高置信度的幻觉怎么处理？**
置信度是「模型认为自己对」，幻觉是「事实错误」。两者相关但不相等：高置信度幻觉是常态（模型编得流畅），所以不能只靠阈值。阈值负责「要不要人工介入」，内容校验（引用、NLI、实体核对）负责「内容是否可信」。两道防线要串联，不能互相替代。

**Q5：怎么做 LLM-as-Judge 的校准？**
Judge 本身也是个分类器。用人工标注的样本，统计 judge 的置信度（或分数）与实际一致率，算 ECE/kappa；按分数段做分段校准；对位置偏差、长度偏差做对照实验（交换 A/B 顺序看分数变化）。Judge 的校准集和业务评测集必须分开。

## 总结

- LLM 的置信度分数不是概率，必须先校准：ECE/可靠性图发现问题，Platt/直方图/保序回归修正；
- 置信度有五种来源，各有偏差，生产上常用多特征组合校准，而不是单一信号；
- 阈值应该由代价矩阵推出来（`p* = 1 - C_abstain / C_wrong`），而不是拍脑袋；
- 选择性预测看 coverage 和 risk 两条曲线，弃答要有 downstream 动作；
- conformal 提供分布无关的覆盖保证，但依赖可交换性，必须讲清假设、分层校准、滚动重校准；
- 校准参数和模型/prompt/温度版本绑定，模型一变就重训。

**一个不会说「我不知道」的模型，和一个不会算「该不该信它」的系统，迟早会在同一个客服工单里相遇。**
