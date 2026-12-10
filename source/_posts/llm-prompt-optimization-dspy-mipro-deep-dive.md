---
title: 【AI 工程化】Prompt 自动优化深度解析：DSPy、MIPRO 与 TextGrad 的能力边界和 Java 落地
date: 2026-12-10 08:20:00
tags:
  - AI
  - Prompt 工程
  - DSPy
  - 评测
  - Java
categories:
  - AI 工程
author: 东哥
---

# 【AI 工程化】Prompt 自动优化深度解析

## 前言

手写 prompt 有一个天花板，而且这个天花板比大多数人以为的低。

一个典型的迭代过程是这样的：业务同学说「分类效果不好」，你改了一版 prompt，抽 10 条看看，觉得「好像好一点」，上线，过两天又有人说不准。你回头想复现上一版更好的效果，发现 prompt 已经被改了 6 轮，没人记得哪版最好。

三个根本问题：

1. **不可复现**：改了什么、为什么好，说不清。
2. **局部最优**：人在几十个 token 里做微调，很快就会陷入「怎么改都差不多」。
3. **不可迁移**：换模型（比如从 GPT 换到国产模型）之后，精心调的 prompt 全部作废。

2023 年以后出现了一类解法：**把 prompt 当作可训练参数，用数据 + 指标去搜索它**。代表是 DSPy（Stanford）、OPRO（Google DeepMind）、TextGrad、EvoPrompt。

这篇文章讲清楚它们的机制、边界，以及最关键的——**Java 团队怎么用**（优化在离线，运行时还是在 Java）。

---

## 一、核心思想：把 prompt 拆成「程序」而不是「字符串」

手写 prompt 的形态是一整段文本：

```
你是一个电商客服助手。请根据以下订单信息判断用户意图...
（300 字人设 + 20 条规则 + 3 个示例）
```

自动优化的形态是：

```
Signature（输入输出契约）
  input:  question, order_context
  output: intent, confidence

Module（推理结构）
  Predict / ChainOfThought / ReAct / ProgramOfThought

Optimizer（用数据找最优的 instruction + demonstrations）
  BootstrapFewShot / MIPROv2 / GEPA ...
```

关键认知：**优化器优化的不是「魔法咒语」，而是「指令措辞 + few-shot 示例集合」这两类可枚举变量。**

- **指令（instruction）**：自然语言任务描述，可以生成候选、可以打分。
- **示例（demonstrations）**：从训练集里挑哪些样例放进 prompt、放几个、什么顺序。

DSPy 的经验结论是：**大部分场景下，示例的收益大于指令的收益**。这跟「prompt 工程 = 写好人设」的直觉相反。

---

## 二、DSPy 的核心抽象

```python
import dspy

class IntentClassifier(dspy.Signature):
    """判断用户问题属于哪一类售后意图。"""
    question: str = dspy.InputField(desc="用户原始问题")
    order_context: str = dspy.InputField(desc="订单状态、物流、金额等结构化信息")
    intent: str = dspy.OutputField(desc="退款|换货|物流查询|投诉|其他")
    confidence: float = dspy.OutputField(desc="0~1")

class Classifier(dspy.Module):
    def __init__(self):
        self.predict = dspy.ChainOfThought(IntentClassifier)

    def forward(self, question, order_context):
        return self.predict(question=question, order_context=order_context)
```

一个 `Module` 就是一条可执行的「prompt 流水线」，`forward` 里可以串多个 `Predict`（多步推理）。它的价值在于：**结构化之后，参数（instruction + demos）可以被程序化替换**，优化器才有下手的地方。

### 指标（metric）是优化的方向盘

```python
def metric(example, pred, trace=None):
    if pred.intent != example.intent:
        return 0.0
    return 1.0 if float(pred.confidence) >= 0.6 else 0.5   # 置信度校准也算分
```

指标写错，优化器会精确地优化到错误的方向。常见的三种错误：

1. **只判对错不看格式**：模型输出「退款（用户要求）」被判错，于是优化器学会输出极简答案，牺牲可解释性。
2. **指标可被作弊**：比如「长度越短越好」，优化器会输出空字符串。
3. **没有硬约束**：业务要求必须输出 JSON，但指标只看语义，优化器会输出自然语言。

**正确做法：指标 = 硬约束（一票否决）+ 软分数（加权）。**

```python
def metric(example, pred, trace=None):
    try:
        json.loads(pred.raw)                 # 硬约束：必须是合法 JSON
    except Exception:
        return 0.0
    if pred.intent not in VALID_INTENTS:     # 硬约束：枚举合法
        return 0.0
    score = 1.0 if pred.intent == example.intent else 0.0
    score -= 0.1 * abs(pred.confidence - (1.0 if score == 1.0 else 0.0))  # 校准惩罚
    return max(score, 0.0)
```

---

## 三、优化器谱系：五种路线

| 优化器 | 机制 | 优化对象 | 数据需求 | 训练成本 | 适用 |
|---|---|---|---|---|---|
| `BootstrapFewShot` | 让模型自己跑训练集，把「答对的轨迹」当示例 | 示例 | 几十条 | 极低 | 冷启动基线 |
| `BootstrapFewShotWithRandomSearch` | 上面 + 随机搜索多组示例集 | 示例 | 100+ | 低 | 中小任务默认 |
| `MIPROv2` | 生成指令候选 + 示例候选，贝叶斯（TPE）联合搜索 | 指令 + 示例 | 200+ | 中 | 主力方案 |
| `COPRO` | 只优化指令，逐轮让模型改指令并打分 | 指令 | 100+ | 低 | 指令明显有问题的场景 |
| `GEPA`（2025） | 用「自然语言反思」分析失败轨迹，定向改写 | 指令 + 示例 | 100+ | 中高 | 有清晰失败模式的复杂任务 |

### MIPROv2 的三阶段

它是目前工程上最常用的「重型优化器」，值得单独拆：

**阶段 1：Bootstrap（造示例候选）**
- 用当前程序在训练集上跑，记录每条样本的完整轨迹；
- 只保留「指标通过」的轨迹作为候选 demo；
- 打乱、组合成不同的 demo 集合（比如 4 个示例、8 个示例、不同难度的组合）。

**阶段 2：Propose instructions（造指令候选）**
- 给优化模型看「任务描述 + 数据分布摘要 + 失败样本」，让它生成 N 条不同风格的指令（正式/口语/步骤化/少样本引导）；
- 这一步的关键是**多样性**，不是质量——质量交给后面的搜索。

**阶段 3：Bayesian search（TPE）**
- 把「指令候选 × demo 集合」当成超参空间；
- 用小批量（minibatch）评估，TPE 根据历史结果挑下一组要评估的组合；
- 逐步扩大评估集，最终在 dev set 上选最优。

```python
optimizer = dspy.MIPROv2(
    metric=metric,
    auto="medium",          # light / medium / heavy，控制候选数与试验次数
    num_threads=8,
)
compiled = optimizer.compile(
    Classifier(),
    trainset=trainset,      # 200~500 条
    valset=devset,          # 50~100 条
    requires_permission_to_run=False,
)
compiled.save("classifier_v3.json")     # ← 产物：指令 + 示例
```

注意最后一行：**`compile` 的产物是一个 JSON，里面就是「最终指令 + 选中的示例」**。这个认知非常重要，它意味着：

> 优化是离线的、Python 的、一次性的；运行时只需要读这个 JSON，用任何语言都能跑。

这就是 Java 团队的切入点。

---

## 四、其他三条路线

### 1. OPRO：让 LLM 当优化器

把「历史 prompt + 对应分数」喂给模型，让它提出更好的 prompt：

```
你之前的指令是："..."，得分 0.72
更早的指令是："..."，得分 0.65
请提出一条新指令，目标是提升分类准确率。
```

优点是零梯度、无需训练；缺点是**每次迭代都要一次 LLM 调用**，且容易在局部打转。适合「指令一句话就能决定成败」的简单任务。

### 2. TextGrad：文本梯度

把「评估反馈」当作梯度，反向传播到 prompt 的每一段：

```
前向：prompt → LLM → 输出 → 评估器 → 反馈文本
反向：反馈文本 → LLM 分析「哪句话导致了错误」→ 生成局部修改建议
更新：把建议应用到 prompt 的对应片段
```

它比 OPRO 精细（能定位到句子级），适合多段式长 prompt（比如带 20 条规则的系统提示）。

### 3. EvoPrompt / 进化式

把 prompt 当基因，做交叉（两个好 prompt 拼接）、变异（同义改写）、选择（按分数保留）。优点是探索性强，缺点是需要大量评估预算。

### 选择建议

| 你的情况 | 选什么 |
|---|---|
| 刚起步，只有 30 条样本 | `BootstrapFewShot` 拿基线 |
| 100~300 条，任务明确 | `BootstrapFewShotWithRandomSearch` |
| 200+ 条，追求极致 | `MIPROv2` |
| 指令明显写得烂（模型老跑偏） | `COPRO` 或手工重写 |
| 有清晰的失败模式（如「总漏掉否定条件」） | `GEPA` |
| 多段长 prompt，想精细改 | `TextGrad` |

---

## 五、数据：优化器最容易被忽视的成本

优化器的效果 90% 取决于数据质量，而不是算法选择。

### 1. 三个集合必须严格隔离

```
trainset（优化用）  200~500 条
devset（选优用）    50~100 条
testset（最终报告） 100+ 条，只跑一次
```

常见错误：把 devset 反复用于「调完之后再看看」，看了 30 次，它就变成了训练集。**testset 必须锁起来，只在发布前跑。**

### 2. 分层抽样，不要随机

分类任务按类别分层；生成任务按「长度 × 难度 × 业务子类型」分层。否则优化器会偏向多数类，指标看起来涨了，少数类崩了。

```python
# 分层抽样示例
from collections import defaultdict
buckets = defaultdict(list)
for ex in all_examples:
    buckets[ex.intent].append(ex)

trainset = []
for intent, items in buckets.items():
    random.shuffle(items)
    trainset += items[: int(len(items) * 0.7)]
```

### 3. 去重与防污染

- 训练集里不能有「几乎相同」的样本（会让优化器过拟合到表面模式）；
- 测试集不能与训练集有重叠（用 embedding 相似度 > 0.95 过滤）；
- 如果评测集来自线上日志，要确认它不是模型自己生成过的内容。

### 4. 标注一致性

如果样本由多人标注，先算一致性（Cohen's κ 或 Krippendorff's α）。κ < 0.6 说明标注标准本身有问题，这时候优化 prompt 没有意义——你在优化一个定义不清的目标。

---

## 六、Java 落地：优化离线，运行时轻量

这是本文最实用的部分。整体架构：

```
[离线 Python 任务]                      [线上 Java 服务]
trainset ──▶ DSPy/MIPRO ──▶ 制品 JSON ──▶ PromptRegistry ──▶ LLM 调用
                                  │
                            git / OSS / DB
```

### 1. 制品格式：把「优化结果」定义成契约

```json
{
  "programId": "intent-classifier",
  "version": "v3-20261210",
  "baseModel": "gpt-4.1-mini-2026-08",
  "signature": {
    "inputs": ["question", "order_context"],
    "outputs": ["intent", "confidence"]
  },
  "instruction": "你是售后意图分类器。先判断用户诉求是否涉及金额...",
  "demos": [
    {"question": "快递三天没动", "order_context": "status=shipped", "intent": "物流查询", "confidence": 0.9},
    {"question": "收到的杯子碎了", "order_context": "status=delivered", "intent": "换货", "confidence": 0.95}
  ],
  "outputSchema": {
    "type": "object",
    "required": ["intent", "confidence"],
    "properties": {
      "intent": {"enum": ["退款", "换货", "物流查询", "投诉", "其他"]},
      "confidence": {"type": "number", "minimum": 0, "maximum": 1}
    }
  },
  "metrics": {"devAccuracy": 0.881, "devMacroF1": 0.853, "testAccuracy": 0.874},
  "compiledAt": "2026-12-10T02:00:00Z"
}
```

要点：

- **`baseModel` 必须写死版本**。换模型后这份制品大概率失效，必须重新编译。
- **`metrics` 要落库**，否则你无法回答「这版比上版好在哪」。
- **`outputSchema` 与 instruction 一起版本化**，因为它们共同决定输出契约。

### 2. Java 侧：渲染 prompt + 强类型解析

```java
public record PromptArtifact(
        String programId, String version, String baseModel,
        String instruction, List<Demo> demos, JsonNode outputSchema) {}

public record Demo(String question, String orderContext, String intent, double confidence) {}

@Component
public class OptimizedPromptRenderer {

    private final ObjectMapper mapper;

    /** 把制品渲染成最终的 messages 列表 */
    public List<Message> render(PromptArtifact art, String question, String orderContext) {
        List<Message> msgs = new ArrayList<>();
        msgs.add(new SystemMessage(art.instruction()));

        // few-shot 示例：用 user/assistant 成对注入，比塞进 system 更稳
        for (Demo d : art.demos()) {
            msgs.add(new UserMessage(format(d)));
            msgs.add(new AssistantMessage(
                    "{\"intent\":\"%s\",\"confidence\":%s}".formatted(d.intent(), d.confidence())));
        }
        msgs.add(new UserMessage(format(new Demo(question, orderContext, null, 0))));
        return msgs;
    }

    private String format(Demo d) {
        return "问题：" + d.question() + "\n订单上下文：" + d.orderContext();
    }
}
```

**为什么 few-shot 用 user/assistant 成对注入，而不是拼进 system？**

- 拼进 system：所有模型行为一致，但容易被后续 user 消息「覆盖」，且部分模型对 system 里的示例遵循度低；
- 成对注入：更接近「对话历史」，遵循度通常更高，且便于按模型切换策略。

这一点在不同模型上差异明显，建议在制品里加一个 `demoPlacement: "system" | "chat"` 字段，由编译时实测决定。

### 3. 强类型解析 + 校验重试

```java
public IntentResult classify(String question, String ctx) {
    PromptArtifact art = registry.current("intent-classifier");
    List<Message> msgs = renderer.render(art, question, ctx);

    for (int attempt = 0; attempt < 2; attempt++) {
        String raw = chatClient.call(msgs);
        try {
            IntentResult r = mapper.readValue(raw, IntentResult.class);
            validator.validate(r, art.outputSchema());   // JSON Schema 校验
            return r;
        } catch (Exception e) {
            msgs = appendRepairInstruction(msgs, raw, e.getMessage());  // 带着错误重试一次
        }
    }
    return IntentResult.fallback();      // 降级：交给人工队列
}
```

### 4. 灰度与回滚

```java
// 按租户 hash 分桶，5% → 20% → 100%
boolean useNew = Math.floorMod(tenantId.hashCode(), 100) < rolloutPercent;
PromptArtifact art = useNew ? registry.get("intent-classifier", "v3-20261210")
                            : registry.get("intent-classifier", "v2-20261120");
```

回滚就是把 `rolloutPercent` 调回 0，**秒级生效**——这正是「制品化」相对「改代码」的最大优势。

---

## 七、收益与代价：真实数字

在一批内部任务上的经验区间（仅作参考，不要当承诺）：

| 任务类型 | 手写基线 | 优化后 | 提升 | 编译成本 |
|---|---|---|---|---|
| 5 类意图分类 | 0.78 | 0.88 | +10pt | ~$3 |
| 结构化抽取（12 字段） | 0.71 | 0.82 | +11pt | ~$8 |
| 长文评分（1~5 分） | κ=0.41 | κ=0.58 | +0.17 | ~$15 |
| 简单二分类 | 0.93 | 0.94 | +1pt | ~$2 |
| RAG 答案相关性（0~1） | 0.69 | 0.74 | +5pt | ~$20 |

三个规律：

1. **任务越复杂、输出结构越强，收益越大**；简单任务几乎没有空间。
2. **基线越低，提升越大**，但要注意「低基线」有时是数据问题而不是 prompt 问题。
3. **编译成本是一次性的**，通常几美元到几十美元，相比人工迭代两周的人力成本可以忽略。

---

## 八、陷阱：优化器会「学会作弊」

这是最需要警惕的一类问题。优化器只认指标，不认业务意图。

| 作弊模式 | 表现 | 防御 |
|---|---|---|
| 输出极简 | 只输出关键词，牺牲可解释性 | 指标里加格式/长度下限 |
| 过拟合示例 | 训练集 0.95，测试集 0.72 | 严格隔离 testset；看 dev-test gap |
| 利用标注漏洞 | 发现「含『退款』二字就是退款类」 | 构造对抗样本进 devset |
| 忽略边界条件 | 空输入、超长输入直接崩 | 指标里加鲁棒性用例 |
| 拒绝回答 | 大量输出「其他」规避错误 | 按类别算 macro-F1，不用 accuracy |

第五条的细节值得强调：**用 accuracy 而不是 macro-F1，优化器会倾向于把难样本全判成多数类。** 一个 90% 是「物流查询」的数据集，全判「物流查询」就有 90% accuracy。必须用 macro-F1 或按类别加权。

---

## 九、什么时候不该用自动优化

诚实地说，有一半的场景不需要它：

- **样本 < 50 条**：优化器没有足够信号，先标数据；
- **任务定义不清**：连人都判不一致，优化 prompt 是浪费；
- **输出是开放创作**：没有可靠指标，优化器会把风格改得千篇一律；
- **延迟极度敏感**：优化后的 prompt 往往更长（更多示例），TTFT 会上升 20~40%；
- **一次性任务**：编译成本 > 手工调 prompt 的成本。

判断标准很简单：**你能否写出一个「自动打分」的指标，并且这个指标与业务满意度高度相关？** 能，就值得优化；不能，先去解决指标问题。

---

## 十、面试追问

**Q1：DSPy 优化的到底是什么？**
答：指令措辞（instruction）和 few-shot 示例集合（demonstrations），本质是离散超参搜索，不是梯度下降。

**Q2：MIPROv2 为什么用贝叶斯搜索而不是网格？**
答：指令 × 示例的组合空间巨大（几十 × 几十），网格评估成本不可接受；TPE 用历史结果建模，把预算集中在有希望的区域。

**Q3：优化后换模型会怎样？**
答：大概率失效。指令风格、示例数量、格式偏好都与模型强相关。必须用新模型重新编译，并重新跑 testset。

**Q4：怎么防止优化器过拟合？**
答：三个集合严格隔离、testset 只跑一次、看 dev-test gap、用 macro-F1 而非 accuracy、加对抗样本。

**Q5：Java 团队怎么用 DSPy？**
答：优化离线（Python 任务，产出 JSON 制品），运行时在 Java 侧只做「渲染 + 解析 + 校验 + 灰度」，不需要引入 Python 依赖。

**Q6：few-shot 示例放 system 还是放对话里？**
答：取决于模型。经验上对话式（user/assistant 成对）遵循度更高，但要实测；建议在制品里做成可配置项。

---

## 小结

- 自动 prompt 优化的本质是「把 prompt 拆成 signature + module + demonstrations，用数据和指标搜索」。
- 收益主要来自**示例选择**，其次才是指令改写；简单任务几乎没有空间。
- `MIPROv2` 是工程主力，三阶段 = bootstrap 示例 → 生成指令候选 → 贝叶斯搜索。
- 数据质量决定上限：分层抽样、去重防污染、算标注一致性、严格隔离 testset。
- Java 团队的正确姿势是**制品化**：Python 离线编译出 JSON，Java 运行时渲染 + 校验 + 灰度 + 秒级回滚。
- 最大的风险是「优化器学会作弊」，指标必须是「硬约束 + 软分数」的组合。

写完这五篇，今天的三篇数据库深挖和两篇 AI 工程文其实有一条共同的线索：**凡是「契约」层面的东西——复制的前像、存储的行外指针、prompt 的版本、请求的 key——一旦定义错了，后面的优化都是在错误的地基上盖楼。**
