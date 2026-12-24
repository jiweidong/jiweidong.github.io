---
title: 【AI 工程化】LLM-as-Judge 工程化实战：裁判服务、Rubric 版本与「评测成本砍到 1/10」的抽样账
date: 2026-12-24 08:00:00
tags:
  - Java
  - AI
  - LLM-as-Judge
  - 评测
  - 成本治理
  - Spring AI
  - CI
categories:
  - AI 工程
  - AI 工程化
author: 东哥
---

# 【AI 工程化】LLM-as-Judge 工程化实战：裁判服务、Rubric 版本与「评测成本砍到 1/10」的抽样账

## 算一笔账：你的评测预算其实比推理预算贵

一个中等规模的 RAG 应用，评测集 2 万条。每次全量跑 LLM-as-Judge：

- 每条样本：输入 1800 token（问题 + 检索片段 + 答案 + rubric），输出 220 token（分数 + 理由 + 证据）；
- 用小模型（输入 $0.15/M、输出 $0.60/M）：单条 ≈ 0.0004 美元，全量 ≈ **8 美元/次**；
- 用强模型（输入 $2.5/M、输出 $10/M）：单条 ≈ 0.0067 美元，全量 ≈ **134 美元/次**；
- 一天跑 20 次 CI + 夜间全量 → **月账单 2000～8000 美元**。

这还没算因为「judge 不稳定」导致的重跑。绝大多数团队的评测成本，最后都死在两个地方：**每次全量、每次用最强模型**。

本文讲的是工程账：怎么把裁判做成服务、怎么抽样、怎么级联、怎么让缓存与增量生效，以及 judge 自身要怎么被验收。

分工说明：`llm-judge-position-verbosity-self-preference-deep-dive.md` 讲偏差机理与消偏；`ai-agent-evaluation-benchmark-deep-dive.md` 讲评测维度与基准；`llm-batch-api-offline-inference-cost-deep-dive.md` 讲 Batch API 本身的机制。本文只讲**裁判服务的工程集成与成本控制**。

---

## 一、先把 Judge 做成服务，而不是散落在脚本里的 prompt

### 1.1 一个必须的数据模型

```java
public record JudgeRequest(
        String sampleId,
        String rubricId,
        String rubricVersion,
        String answer,
        List<String> evidence,      // 只给判定必要的证据，不是整篇文档
        String judgeProfile          // "small" | "strong" | "pairwise"
) {}

public record JudgeResult(
        String sampleId,
        double score,                // 0~1
        String label,                // pass | fail | borderline
        List<String> citedEvidence,  // 判定引用的证据片段 ID
        String rationale,
        String rubricVersion,
        String judgeModelSnapshot,   // 例如 deepseek-v3.1@2026-11-02
        boolean cached,
        int inputTokens,
        int outputTokens,
        long latencyMs
) {}
```

这四个字段是**审计与复现**的底线，缺一个都会在半年后踩坑：

- `rubricVersion`：评分标准改了，分数就不可比。新版 rubric 上线必须重跑基线，不能和旧分混在一起画趋势图；
- `judgeModelSnapshot`：供应商的模型是「同名不同版」，`deepseek-chat` 今天和上个月不是同一个模型。**必须把快照写进结果**，否则回归结论无从解释；
- `citedEvidence`：强制的「证据引用」，防止裁判凭感觉打分（也方便做幻觉检测）；
- `inputTokens/outputTokens`：没有 token 明细就无法做成本归因，也不会有预算控制。

### 1.2 结构化输出：不要解析自然语言

```java
public JudgeResult judge(JudgeRequest req) {
    String prompt = templateRenderer.render(req.rubricId(), req.rubricVersion(),
            Map.of("answer", req.answer(), "evidence", String.join("\n", req.evidence())));

    ChatResponse resp = judgeClient.prompt()
            .system(SYSTEM_PROMPT)
            .user(prompt)
            .call();                       // 温度固定 0，关闭随机性

    // BeanOutputConverter 走 JSON Schema 约束，解析失败即视为 judge 故障
    var converter = new BeanOutputConverter<>(JudgeResult.class);
    JudgeResult parsed = converter.convert(resp.getResult().getOutput().getText());
    return parsed;
}
```

要点：

- **温度 0**，但别指望「绝对确定」——同一条样本重复判 3 次仍有 5%~15% 的分数抖动（尤其用 0~100 连续分）。**用 3 档/5 档离散分比连续分稳得多**，或者用 pairwise；
- **JSON Schema 约束**（结构化输出）比「请输出 JSON」的 prompt 可靠一个数量级，但解析失败仍要兜底重试一次，**重试要记账**（成本上升）；
- 评分理由里要求「引用证据 ID」，可以用程序校验「引用是否存在于输入」，这是最便宜的 judge 幻觉检测。

### 1.3 Rubric 也要版本管理，当配置不当初

```sql
CREATE TABLE judge_rubric (
  rubric_id     VARCHAR(64) NOT NULL,
  version       VARCHAR(32) NOT NULL,
  checksum      CHAR(64)    NOT NULL,     -- 内容哈希
  definition    JSON        NOT NULL,     -- 维度、权重、判据、反例
  status        VARCHAR(16) NOT NULL DEFAULT 'draft',  -- draft|active|retired
  activated_at  TIMESTAMP   NULL,
  PRIMARY KEY (rubric_id, version)
);
```

- 只有 `active` 能被线上使用，同一时刻**至多一个 active**（用唯一索引或 CAS 保证）；
- `checksum` 用于缓存 key（见第三节）：rubric 改了，缓存自动失效；
- `definition` 里必须写**反例**（「什么情况要扣分」）和**边界规则**（「有引用但引用不支持结论 → 半分」）。只写正向标准的 rubric 会让小模型倾向于给高分。

---

## 二、成本结构：钱花在哪里

单样本成本：

```
cost ≈ (prompt_tokens/1e6 × P_in + completion_tokens/1e6 × P_out) × (1 + retryRate)
```

以「小模型 + 1 次重试」为例：

| 方案 | 单条成本 | 2 万条全量 | 适用 |
|---|---|---|---|
| 小模型 | $0.0004 | $8 | 初筛、回归 |
| 强模型 | $0.0067 | $134 | 复杂语义判定、仲裁 |
| 强模型 + 3 次采样取中 | $0.020 | $402 | 争议样本 |
| 人工（$1/条，30 秒） | — | $20,000 | 黄金集校准 |

结论很明确：**judge 比人工便宜 3 个数量级，所以不要为了省钱去砍掉 judge；要省的是「不该 judge 的部分」**。

---

## 三、降本的六种手段，按性价比排序

### 3.1 抽样：不是「跑一部分」，而是「统计上能说话的一部分」

这是最大的降本杠杆，但必须做对统计，否则从「省钱」变成「不敢上线」。

- **分层抽样**：按「任务类型 × 风险等级 × 长度桶」分层，每层独立估计；不能只抽短的、简单的；
- **样本量**：估计通过率 p 时，n ≈ z²·p(1−p)/e²。p=0.9、e=±0.03、95% 置信 → n ≈ 384；总体只有 300 条时用有限总体校正，n ≈ 170 就能达到同样精度；
- **门禁应该判「有没有变坏」，不是「分有没有提高」**：用非劣性检验（新版本的通过率不低于旧版本 − 2 个百分点），否则每次改 1 个字都可能让门禁红；
- **小样本不要做结论**：n=50 时 p 估计的置信区间宽度约 ±0.14，你看到的「掉了 5 个点」大概率是噪声。

把抽样写进配置，而不是硬编码：

```java
public record SamplingPlan(int total, double confidence, double margin,
                           Map<String, Integer> strataQuota) {}

static int sampleSize(double p, double margin, double z) {
    double n0 = z * z * p * (1 - p) / (margin * margin);
    return (int) Math.ceil(n0);
}
```

### 3.2 级联：小模型初筛，强模型只看「难」的

```
        ┌─────────────┐   分数>=0.85   ┌────────┐
sample →│ small judge │──────────────→ │  pass  │
        └──────┬──────┘                └────────┘
               │ 0.85>score>=0.55 或 parse 失败
               ▼
        ┌─────────────┐
        │ strong judge │ → pass / fail / 人工队列
        └─────────────┘
```

关键指标：**升级率（escalation rate）**。经验上，清晰的 rubric + 离散分档，升级率可以做到 10%~20%。若升级率 60%，说明要么 rubric 写得太模糊，要么小模型选得太弱，此时省不了钱。

阈值不能拍脑袋：用 200 条人工标注的黄金集，画 small judge 分数 vs 人工标签的分布，**把「两边都同意」的区间作为免检区**，争议区交给强模型。这样阈值才是用数据定的。

### 3.3 缓存：按「内容指纹」而不是「样本 ID」

```java
String cacheKey = sha256(rubricChecksum + "|" + answerHash + "|" + evidenceHashes + "|" + judgeModelSnapshot);
```

- 必须包含 `judgeModelSnapshot`：模型升级后旧缓存的分数不可复用；
- 必须包含 `evidenceHashes`（不是整篇文档 hash）：同一个答案但检索到的证据不同，判定会不同；
- 必须包含 rubric checksum；
- 缓存命中率通常能到 60%~90%（回归评测里，大量样本没变），**这是最省事的一笔钱**。

不要用「样本 ID」做 key——ID 是稳定的，内容却可能被改了，会返回错误的历史分数。

### 3.4 增量：只跑「改动影响面」

- 代码/Prompt 变更：先用 diff 工具找出受影响的 prompt 模板与样本（按模板 ID 标记样本归属）；
- 索引/文档变更：按 `docId` 找引用它的样本（chunk 与 sample 的引用关系表）；
- 模型变更：全量，没商量（且要先跑黄金集确认 judge 行为没漂）。

**「只跑 10 条抽样冒烟 + 变更面全量」是 CI 能接受的组合**：冒烟 30 秒内出结果，把「明显坏了」挡在 PR 阶段；夜跑做全量。

### 3.5 输入瘦身：给证据，不给全文

judge 的输入里，`answer` 动辄 1500 token，但判定往往只需要「答案 + 3 条被引用的证据」。把检索到的 10 条片段全部塞进去，token 翻倍、准确率还下降（干扰项导致「冗长偏好」，见偏差篇）。

做法：**由答案里抽取引用（[1][2] 或 citation id），只把这些证据的文本送进去**；没有引用的答案直接把「是否引用」作为一个独立维度判定。这一招通常能砍掉 30%~50% 输入 token。

### 3.6 批量与离线：Batch API 的 5 折

判定任务天生离线、无状态、可延迟——非常适合 Batch API（50% 折扣，24h 内完成）。夜跑全量评测用 Batch，PR 门禁用小样本实时。**注意 Batch 的失败要单独对账**（error_file 逐行看，别用「成功数」代替「全部成功」）。

---

## 四、Judge 自身的可靠性工程

成本降到 1/10 后，下一个问题是：**便宜的 judge 还准吗？**

### 4.1 校准集：200 条人工标注，永远保留

| 指标 | 含义 | 门槛 |
|---|---|---|
| 与人工的 Cohen's κ | 一致性（扣除随机符合） | ≥ 0.6 可用，≥ 0.8 好 |
| 假阳性率（坏答案判成好） | 门禁漏放 | 按业务定，通常 < 5% |
| 假阴性率（好答案判成坏） | 误杀，导致团队不信任评测 | < 10% |
| 分数稳定性（重复 3 次标准差） | 随机性 | < 0.1（0~1 标度） |

**校准集不能只在立项时跑一次**。judge 模型升级、rubric 修改、Prompt 模板修改，都要回归校准集；一旦 κ 掉下 0.6，评测结论整体作废（这也是为什么 `judgeModelSnapshot` 必须进结果）。

### 4.2 位置与冗长偏差的处理（工程侧）

- Pairwise 判定必须**交换位置判两次**，不一致就记为 tie（成本 ×2，但只对争议样本做）；
- 同一模型族自评会偏向自家风格：**裁判模型与生成模型不同族**是最便宜的缓解；
- 「长度惩罚」不要写在 prompt 里当道德劝说，写成显式规则：「若答案包含与问题无关的背景介绍，扣 0.1」；
- 需要连续分时，用 5 档离散分 + 档位锚点描述，别用 0~100。

### 4.3 门禁策略：阻断 + 非劣性 + 人工队列

```java
public record GateDecision(boolean blocked, String reason, double scoreDrop,
                           int sampledSize, boolean nonInferior) {}

// 伪代码：三层判断
// 1) 硬规则：安全/格式类失败 → 直接阻断（不给 judge 打分机会）
// 2) 统计：sampled 通过率低于基线 - margin 且置信区间不重叠 → 阻断
// 3) 灰区：进入人工复核队列，同时允许合并但打标（"degraded"）
```

**灰区必须存在**。只有 pass/fail 的门禁，一定会遇到「差 0.5 个点」的争论；有灰区就能把这类 PR 转人工，而不是让开发去改 prompt 骗指标。

### 4.4 抖动（flaky）治理

judge 抖动导致 PR 随机红，是团队弃用评测的最主要原因。三个手段：

1. **温度 0 + 离散分**（成本最低）；
2. **对有争议的样本判 2~3 次取多数**（只对灰区样本做，成本可控）；
3. **quarantine 机制**：连续 3 次结果不一致的样本打上 `flaky`，从门禁里剔除但记录在案，由人工判定后回填黄金集。

---

## 五、把成本看板做出来

没有成本看板的评测系统，三个月后一定失控。至少要四个指标：

```java
// Micrometer 风格
meterRegistry.counter("judge.calls.total",
        "profile", profile, "rubric", rubricId, "cached", String.valueOf(cached)).increment();
meterRegistry.counter("judge.tokens.total",
        "profile", profile, "type", "input").increment(inputTokens);
meterRegistry.counter("judge.retry.total", "reason", reason).increment();
meterRegistry.timer("judge.latency", "profile", profile).record(Duration.ofMillis(ms));
```

派生看板：

| 指标 | 公式 | 用途 |
|---|---|---|
| 单样本成本 | (tokens × 单价) / 样本数 | 预算 |
| 升级率 | strong / (small + strong) | 级联有效性 |
| 缓存命中率 | cached / total | 增量有效性 |
| 单位「有效发现」成本 | 总成本 / 被拦下的坏 PR 数 | 衡量评测是否值得 |
| judge-人工 κ | 校准集 | 评测是否可信 |

最后一行最有价值：**如果一个月花了 500 美元却一个坏 PR 都没挡住，那不是「评测很稳」，很可能是「阈值太松」或「样本太少」。**

---

## 六、面试题

**Q1：为什么不用连续分（0~100）？**
LLM 对「差 3 分」没有稳定语义，重复判定方差大；离散 5 档 + 锚点描述的一致性显著更好。工程上还能把「档位」映射业务动作（阻断/灰区/通过），不需要解释数字。

**Q2：小模型初筛会不会把真问题漏掉？**
会，所以阈值要按「宁可多升级，不可漏」的方向定：把灰区阈值设得宽，让疑似样本都进强模型；然后用黄金集反推「漏放率」。级联的目标是省钱，不是省到极致。

**Q3：缓存会不会让评测结果「看起来变好」？**
会，如果 key 里漏了 rubric 或模型快照。正确做法是 key 必须含三者（rubric checksum、答案与证据 hash、模型快照），且缓存命中数要单独打点。**缓存命中率突然从 70% 涨到 99%，要先怀疑 key 变宽了。**

**Q4：评测成本怎么和业务方沟通？**
给「单位发现成本」和「线上事故成本」的对比：一次错误政策回答导致的客诉/合规成本，往往远超全年评测预算。用 dollar/year 说，不要用 token 说。

**Q5：为什么人工校准集要 200 条而不是 50 条？**
κ 的估计本身有方差，50 条时 κ 的置信区间宽到无法判断「是否能用于上线」。200 条是「既不贵、又能看出 κ 是否达标」的经验下限；关键场景用分层抽样把高危类型覆盖足。

---

## 七、速查表

| 场景 | 方案 | 成本控制要点 |
|---|---|---|
| PR 门禁 | 小模型 + 200 条分层抽样 + 硬规则 | 冒烟 30s，失败样本才升级 |
| 夜跑全量 | Batch API + 缓存 + 增量 | 缓存 key 含 rubric/模型快照 |
| 争议样本 | 强模型 2~3 次多数票 | 只对灰区做，避免全量 ×3 |
| 模型升级 | 黄金集先跑校准，再全量 | 全量不可省，但要先挡明显坏的 |
| 指标体系 | 分层看通过率与置信区间 | 非劣性检验，不做点比较 |
| 成本看板 | tokens、升级率、命中率、κ | 单位发现成本 |

一句话总结：**LLM-as-Judge 的工程化，不是「把 prompt 写好」，而是把它当成一个有版本、有预算、有缓存、有校准、有监控的在线服务来运营。** 成本能降到 1/10，前提是你在做抽样与缓存；可信度能保住，前提是你在做校准与快照。
