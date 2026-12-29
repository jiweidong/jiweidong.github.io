---
title: 【AI 体系】偏好优化深度解析：RLHF、DPO 与 GRPO 的损失函数、数据构造与工程取舍
date: 2026-12-29 08:00:00
tags:
  - AI
  - RLHF
  - DPO
  - GRPO
  - 对齐
  - 偏好数据
  - 大模型
categories:
  - AI 工程
author: 东哥
---

# 【AI 体系】偏好优化深度解析

## 前言

模型的训练链路，粗略分三段：

```text
预训练（Pre-training）→ 监督微调（SFT）→ 偏好对齐（Preference Optimization）
```

前两段大家比较熟：预训练学「世界知识 + 语言能力」，SFT 学「按指令、按格式回答」。但 SFT 有个根本问题：**它只告诉模型「什么是好答案」，没告诉模型「什么答案是更差的」**。于是模型会：

- 啰嗦、堆砌、不敢下结论；
- 对错误前提照单全收（sycophancy）；
- 该拒答时硬答，该简洁时写成小作文；
- 格式对但内容平庸。

偏好对齐就是解决这个的：用「A 比 B 好」这类比较数据，把模型往人类偏好的方向推。工业界三条主线：

1. **RLHF**（PPO + 奖励模型）：最经典，也最贵；
2. **DPO**：把 RL 变成分类，省掉奖励模型，工程上最受欢迎；
3. **GRPO**：把 PPO 的 critic 去掉，用「组内相对」做优势，在可验证奖励（数学、代码）上大杀四方。

本文的重点不是背公式，而是回答三个工程问题：

- **三者的目标、数据和算力差在哪？**
- **DPO 为什么能「不用 RL」就完成 RL 的目标？它的代价是什么？**
- **GRPO 什么时候能用、什么时候不能用？**

> 与前文分工：`llm-fine-tuning-lora-deep-practice.md` 讲 LoRA/QLoRA 的参数高效微调与数据构造；本文讲的是「微调之后的对齐阶段」。`java-agent-tool-protocol...` 之类与本文无关。文中会给出 Java 侧的**偏好数据质量校验器**与 **DPO loss 的离线计算**——这两块是 Java 工程师在真实项目里最可能碰到的部分（数据生产、评测、巡检），而不是训练本身。

---

## 一、先看清三阶段各自在优化什么

| 阶段 | 数据形态 | 目标 | 主要风险 |
|---|---|---|---|
| 预训练 | 海量文本 | 下一个 token 的似然 | 学的是「平均文本」，不是「有用」 |
| SFT | (instruction, response) 配对 | 给定输入的极大似然 | 只学正例，无法表达「不要什么」；过拟合格式 |
| RLHF/DPO | (prompt, chosen, rejected) 三元组 | 让策略相对参考模型更偏向 chosen | 偏好数据噪声、长度/风格偏差、奖励黑客 |
| GRPO | (prompt, 多个采样, 奖励) | 提高期望奖励（组内相对优势） | 需要有可验证奖励；组内全对/全错无梯度 |

一个直觉：**SFT 是「模仿」，对齐是「比较」。** 模仿解决「会不会」，比较解决「好不好」。

---

## 二、RLHF：四个模型同时在场

### 1. 流程

```text
Step 1: SFT 得到一个基础策略 π_SFT
Step 2: 用 π_SFT 对每个 prompt 采多个回答，人工排序 → 偏好对 (y_w, y_l)
Step 3: 用偏好对训练奖励模型 r_φ（Bradley-Terry）
Step 4: 用 PPO 优化 π_θ，奖励 = r_φ(x,y) - β·KL(π_θ || π_ref)
```

### 2. 奖励模型的损失

Bradley-Terry 假设：

```text
P(y_w ≻ y_l | x) = σ( r(x, y_w) - r(x, y_l) )
```

损失：

```text
L_RM = -E[ log σ( r(x, y_w) - r(x, y_l) ) ]
```

注意：奖励模型**只学到「相对排序」**，绝对值没有意义；所以 RL 阶段 `r` 的尺度会漂移，需要归一化/白化。

### 3. PPO 的目标

```text
J(θ) = E_{x ~ D, y ~ π_θ} [ r(x, y) - β · KL(π_θ(·|x) || π_ref(·|x)) ]
```

用 PPO 的 clipped 替代目标优化：

```text
ratio = π_θ(y|x) / π_old(y|x)
L_clip = -E[ min( ratio·A, clip(ratio, 1-ε, 1+ε)·A ) ]
```

其中 `A` 是优势（advantage），通常用 GAE 从 reward + value 估计。

**KL 项的作用**：防止策略跑太远，去「骗」奖励模型（reward hacking）。没有 KL，PPO 会找到奖励模型的漏洞：堆长度、堆奉承话、堆格式模板，奖励上去了，人看着更差。

### 4. 为什么 RLHF 贵

一个 7B 模型的 RLHF，至少同时要放：

| 组件 | 作用 | 显存（7B, bf16 近似） |
|---|---|---|
| Policy π_θ | 被训练 | 14GB 权重 + 激活 + 优化器状态 |
| Reference π_ref | 算 KL | 14GB（可 offload） |
| Reward model r_φ | 打分 | 14GB（可 offload，批量算） |
| Value model V | 估 advantage | 14GB |

四个模型 + 激活 + KV cache，单卡放不下；工程上要 ZeRO/FSDP、LoRA、offload、vLLM 式 rollout。**这是 RLHF 最劝退的地方：不是算法难，是系统复杂。**

### 5. RLHF 的坑（真实生产里最常见的）

| 坑 | 表现 | 原因 |
|---|---|---|
| 奖励黑客 | reward 涨，人评不变/变差 | 奖励模型有偏（长度、奉承、格式） |
| KL 崩塌 | 输出变短/复读/退化 | β 太小或 KL 估计器不稳 |
| 训练不稳定 | 奖励突然崩 | lr 过大、batch 太小、优势归一化没做 |
| 标注噪声 | 偏好对本身有错 | 标注员疲劳、位置偏差、题目歧义 |
| 分布漂移 | 线上表现差 | 采样温度/长度与训练不一致 |

---

## 三、DPO：把 RL 折叠成分类

### 1. 核心推导（三行）

RL 目标的最优策略有闭式解：

```text
π*(y|x) ∝ π_ref(y|x) · exp( r(x,y) / β )
```

反解奖励：

```text
r(x,y) = β · log( π*(y|x) / π_ref(y|x) ) + β · log Z(x)
```

把 `r` 代入 Bradley-Terry，`Z(x)` 只依赖 x、在比较中抵消，得到：

```text
P(y_w ≻ y_l | x) = σ( β·log(π(y_w)/π_ref(y_w)) - β·log(π(y_l)/π_ref(y_l)) )
```

损失：

```text
L_DPO = -E[ log σ( β·log(π_θ(y_w|x)/π_ref(y_w|x)) - β·log(π_θ(y_l|x)/π_ref(y_l|x)) ) ]
```

**这就是 DPO 的全部。** 没有奖励模型、没有采样、没有 value model，一个二分类式的损失，只用 policy 和 ref 的前向。

### 2. 怎么理解这个损失

定义「隐式奖励」：

```text
r̂(x,y) = β · log( π_θ(y|x) / π_ref(y|x) )
```

DPO 就是在最大化 `r̂(x,y_w) - r̂(x,y_l)` 的 logistic 似然。展开看：

- 对 chosen：**提高**它在 π_θ 下相对 π_ref 的概率；
- 对 rejected：**降低**它相对 π_ref 的概率；
- β 控制「偏离参考模型」的惩罚强度：β 越小，越贴近 ref；β 越大，越激进（也越容易过拟合偏好数据）；
- 参考模型 π_ref 提供了一个「锚」：没有它，模型会通过无脑降低 rejected 的概率来「作弊」。

### 3. DPO 的优点与代价

| 优点 | 代价 |
|---|---|
| 不需要训练 RM，省一个模型、省显存 | 离线（off-policy）：数据分布由 π_ref 决定，无法探索新回答 |
| 不需要在线采样，训练像 SFT 一样简单 | 偏好数据质量直接决定上限（无法「用 RM 泛化」） |
| 稳定、复现性好、调参少 | `π_ref` 不能太弱也不能太强：太弱（接近随机）信号小，太强（等于 π_θ）梯度小 |
| 单阶段、单损失 | 容易学到长度/风格捷径（chosen 平均更长） |
| 可以在消费级 GPU 上跑 7B | 可能降低多样性（熵塌缩），需要监控 |

**DPO 不是「RLHF 的等价替代」，而是「RLHF 目标的一种离线近似」。** 这句话在面试里说出来，基本能区分「看过论文」和「理解原理」。

### 4. DPO 的变体地图

| 变体 | 解决什么 | 一句话 |
|---|---|---|
| **IPO** | DPO 在确定性偏好（p=1）时过拟合 | 用平方损失替代 logistic，加正则 |
| **cDPO** | 标注有噪声（label noise） | 对标签做平滑（confidence） |
| **RPO** | chosen 可能本身是模型生成的、分布不匹配 | 加 NLL 正则（在 chosen 上做 SFT） |
| **ORPO** | 不想维护 ref 模型 | 把 SFT 与偏好合并成一个损失，无 ref |
| **SimPO** | 长度偏差 | 用序列平均 log prob + 目标 margin，无 ref |
| **KTO** | 只有「好/坏」二元反馈，没有配对 | 用 Kahneman-Tversky 效用，单条样本也能训 |

工程建议：**默认先用 DPO（β 0.1 量级，先跑小规模）**；如果发现 chosen 明显更长导致模型「变啰嗦」，再考虑 SimPO；如果只有线上点赞/点踩（没有配对），考虑 KTO；如果有噪声标注，考虑 cDPO。

---

## 四、GRPO：把 critic 去掉

### 1. 动机

PPO 需要 value model 来估 baseline，成本高。GRPO 的想法是：**用同一个 prompt 采样的一组回答的均值作为 baseline**，不需要额外的 critic。

### 2. 做法

对每个 prompt `x`，从旧策略采样 `G` 个回答 `y_1..y_G`，得到奖励 `r_1..r_G`，组内归一化：

```text
A_i = ( r_i - mean(r_1..r_G) ) / std(r_1..r_G)
```

然后优化（类似 PPO 的 clipped 目标）：

```text
L_GRPO = -E[ Σ_i min( ρ_i·A_i, clip(ρ_i, 1-ε, 1+ε)·A_i ) ] + β·KL
其中 ρ_i = π_θ(y_i|x) / π_old(y_i|x)
```

关键点：

- **没有 value model**，省显存；
- **优势是组内相对**：同一题里比平均好就是正，比平均差就是负；
- 适合**有可验证奖励**的任务：数学（答案匹配）、代码（单测通过）、指令格式（规则校验）。

### 3. GRPO 的几个「真问题」

| 问题 | 说明 | 处理 |
|---|---|---|
| 全对/全错 | 组内 std = 0，优势全 0，没有梯度 | 只保留 pass rate 在 (0,1) 的 prompt；难度过滤 |
| 长度偏差 | 优势归一化 + 长度惩罚不当，会鼓励写长 | 加长度惩罚/归一化；参考 Dr. GRPO 的分析 |
| 组大小敏感 | G 太小，均值/方差噪声大 | G 通常 4~16，视采样成本 |
| 奖励不可验证 | 主观任务没有 ground truth | 用 RM 或 LLM judge 当奖励（此时 GRPO 退化为「无 critic 的 PPO」） |
| 熵塌缩 | 长期训练输出变单调 | 监控熵/多样性，加熵奖励 |

后续工作（DAPO、GSPO 等）主要就是在修这些：clip-higher、动态采样（只留有效 prompt）、token-level loss、序列级重要性比等。**面试里能说清「GRPO 为什么需要可验证奖励」比背公式重要。**

---

## 五、数据构造：真正的瓶颈

算法都差不多，差距全在数据。

### 1. 偏好对的五种来源

| 来源 | 成本 | 噪声 | 适用 |
|---|---|---|---|
| 人工标注（A/B 比较） | 高 | 低（可控） | 最高质量，用于核心集 |
| 模型间对比（强 vs 弱） | 中 | 中（模型偏好） | 大规模扩展，注意同源模型自我偏好 |
| 规则构造（长度/格式/拒答） | 低 | 低但偏 | 冷启动、格式对齐 |
| 线上反馈（赞/踩） | 极低 | 高 | 量大的补充，需要去噪 |
| 合成（self-play / critIQue） | 低 | 高 | 需人工抽检，防止自举偏差 |

### 2. 五个必须处理的偏差

1. **长度偏差**：chosen 往往更长。模型会学「写长」，成本上涨、可读性下降。处理：长度匹配采样、长度惩罚、SimPO 式归一化；
2. **位置偏差**：A/B 顺序影响标注。处理：顺序随机、双盲；
3. **自我偏好**：模型给自家输出打分更高。处理：交叉模型标注、多模型投票；
4. **谄媚偏差**：标注员（或 judge）偏好「同意用户」的回答。处理：专门构造「用户前提错误」的样本，要求模型纠正；
5. **重复/泄漏**：偏好对和评测集重复 → 评测虚高。处理：n-gram/MinHash 去重 + canary。

### 3. 数据量级（经验值，非定律）

| 方法 | 规模 | 说明 |
|---|---|---|
| DPO（风格/格式对齐） | 5k~50k 对 | 小数据就能显著改变风格；更多数据提升有限 |
| DPO（能力提升） | 10 万对以上 | 需要高质量、多样化的偏好对 |
| RM 训练 | 10 万~百万对 | 奖励模型要泛化，数据量要求更高 |
| GRPO | prompt 数万级 + 每 prompt 多次采样 | 采样成本是主要开销 |

**质量 > 数量**：1 万对高质量偏好数据，通常胜过 10 万对带噪数据。

### 4. Java 侧：偏好数据质量校验器

训练是 Python 的事，但**数据生产/质检/入库**往往是 Java 服务（和本文上一篇标注平台衔接）。下面是几个必查项：

```java
public record PreferencePair(
        String id, String prompt, String chosen, String rejected,
        String source, String modelChosen, String modelRejected,
        Integer labelerA, Integer labelerB, Boolean labelerAgreed) {}

public final class PreferenceDataValidator {

    private static final int MAX_LEN_DIFF_RATIO = 4;   // chosen 最多是 rejected 的 4 倍
    private static final Set<String> BAD_MARKERS = Set.of("<|endoftext|>", "\\u0000");

    public List<String> validate(PreferencePair p) {
        List<String> errors = new ArrayList<>();

        // 1) 基本完整性
        if (isBlank(p.prompt()) || isBlank(p.chosen()) || isBlank(p.rejected())) {
            errors.add("empty field");
            return errors;
        }
        // 2) chosen == rejected（最常见的脏数据）
        if (p.chosen().strip().equals(p.rejected().strip())) {
            errors.add("chosen equals rejected");
        }
        // 3) 长度比（防止学「越长越好」）
        int lc = p.chosen().length(), lr = p.rejected().length();
        if (Math.max(lc, lr) > Math.min(lc, lr) * MAX_LEN_DIFF_RATIO) {
            errors.add("length ratio too high: " + lc + "/" + lr);
        }
        // 4) 截断/特殊 token 残留
        for (String bad : BAD_MARKERS) {
            if (p.chosen().contains(bad) || p.rejected().contains(bad)) {
                errors.add("bad marker: " + bad);
            }
        }
        // 5) 标注一致性（双标时）
        if (Boolean.FALSE.equals(p.labelerAgreed())) {
            errors.add("labelers disagreed (needs adjudication)");
        }
        // 6) 同源模型自我偏好标记（只告警，不阻断）
        if (p.modelChosen() != null && p.modelChosen().equals(p.modelRejected())) {
            errors.add("warning: same model both sides");
        }
        return errors;
    }
}
```

再加一条**去重 + 泄漏检查**（在入库时做，而不是训练时）：

```java
// 简化版：对 chosen 做 13-gram 指纹，和评测集比对
Set<String> evalFingerprints = loadEvalFingerprints(); // 预先算好

boolean isLeaked(String chosen) {
    List<String> tokens = tokenize(chosen);
    for (int i = 0; i + 13 <= tokens.size(); i++) {
        String fp = String.join(" ", tokens.subList(i, i + 13));
        if (evalFingerprints.contains(fp)) return true;
    }
    return false;
}
```

### 5. Java 侧：DPO loss 的离线计算（用于体检/教学）

不训练也能算 loss，用来判断「这批数据是否真的有区分度」：

```java
/**
 * 给定一个样本的 4 个 logprob：
 *  chosen 在 π_θ / π_ref 下的 logprob，rejected 在 π_θ / π_ref 下的 logprob
 */
public static double dpoLoss(double logpThetaChosen, double logpRefChosen,
                             double logpThetaRejected, double logpRefRejected,
                             double beta) {
    double margin = beta * ((logpThetaChosen - logpRefChosen)
                          - (logpThetaRejected - logpRefRejected));
    // -log σ(margin) = log(1 + exp(-margin))，数值稳定写法
    return softplus(-margin);
}

private static double softplus(double x) {
    // log(1 + e^x)，对 x 很大/很小都稳定
    if (x > 20) return x;
    if (x < -20) return Math.exp(x);
    return Math.log1p(Math.exp(x));
}
```

用法：若某批数据的 `margin` 大量接近 0（loss ≈ 0.693），说明模型对 chosen/rejected 根本没区分（可能标签噪声、或者 chosen/rejected 太像）；若 `margin` 极大（loss ≈ 0），说明数据太容易，训练收益有限。**这比看训练 loss 曲线更能判断数据质量。**

---

## 六、评测：对齐之后看什么

对齐的评测是个坑：**奖励涨 ≠ 变好**。

| 指标 | 能发现 | 不能发现 |
|---|---|---|
| 奖励模型分数 | 是否迎合了 RM | 是否真的对人更好 |
| LLM Judge win rate | 相对基线的好坏 | judge 自身的偏差（位置/冗长/自我偏好） |
| 人工 pairwise | 真实偏好 | 成本高、样本少 |
| 长度/格式合规 | 是否变啰嗦、格式是否稳定 | 内容质量 |
| 拒答率 | 是否过度保守 | 拒答是否正确 |
| 安全性（越狱/注入） | 护栏是否退化 | 正常场景质量 |
| 回归集通过率 | 是否改坏已有能力 | 边界能力 |
| 熵/多样性 | 是否塌缩 | 塌缩是否可接受 |

**推荐组合**：

```text
win rate（LLM Judge + 人工抽检校准）
  + 长度/token 成本
  + 回归集非劣性
  + 对抗集拦截率
  + 抽检 100 条人工 pairwise
```

**奖励黑客的早期信号**：

- 奖励/胜率涨，但**平均长度也涨**（最常见）；
- 输出开头出现固定套话（「这是一个很好的问题」）；
- 大量「结尾总结段落」——模型学会了「总结=加分」；
- 拒答率异常上升（模型学会了「不确定就拒答」拿安全分）；
- 同一 prompt 多次采样结果高度相似（熵塌缩）。

这些信号都应该做成评测报表的固定项，而不是靠人看。

---

## 七、工程路径：一个 Java 团队要不要自己训？

### 1. 三条路

| 路径 | 成本 | 效果 | 适用 |
|---|---|---|---|
| 用现成模型 + Prompt/RAG | 最低 | 受限于基座 | 大多数业务 |
| 开源模型 + LoRA SFT + DPO | 中（几张卡） | 风格/格式/领域适配明显 | 有数据、有推理资源 |
| 从零/全参 RLHF | 高 | 能力级提升 | 模型厂商/大团队 |

**先问：你的问题真的是「对齐」问题吗？** 很多团队一上来就想 DPO，其实是 Prompt 没写好、RAG 召回不准、或者输出格式没约束。这些用 Prompt + 结构化输出就能解决。

### 2. 一个现实的 DPO 流水线（Java 团队版）

```text
1. 数据：从线上日志/标注平台导出偏好对（KTO 的话是单条反馈）
2. 质检：Java 服务跑上面的 Validator + 去重 + 泄漏检查 → 产出 parquet/jsonl
3. 训练：Python + TRL/PEFT 跑 LoRA SFT（可选）→ LoRA DPO
4. 评测：Java 评测服务跑 golden/challenge/adversarial + LLM Judge
5. 发布：模型快照 + 评测报告 + 灰度
```

Java 团队负责 1、2、4、5，训练那步交给算法/平台团队，或者用托管服务。**不要**让 Java 团队从零搭 RLHF 训练框架——投入产出比极低。

### 3. 推理侧的影响

- 对齐后的模型可能**输出更长** → token 成本上涨，要在评测门禁里卡「平均长度」；
- DPO 后的模型可能**更保守**（拒答率上升）→ 要监控「拒答是否正确」；
- Prompt 里的 few-shot 可能需要重调（对齐后模型的行为变了）；
- 温度/长度上限要重新扫一遍（对齐改变了分布的形状）。

---

## 八、面试追问

**Q1：SFT 之后为什么还要 RLHF/DPO？**
答：SFT 只最大化正例似然，没有负例信号，模型学不到「相对更好」。对齐阶段用「比较」提供梯度，能让模型在有用性、安全性、简洁性上更符合人类偏好。本质上 SFT 是模仿，对齐是偏好优化。

**Q2：DPO 为什么不需要奖励模型？**
答：因为 RL 目标在 KL 约束下有闭式最优解，可以把「奖励」用 `β·log(π/π_ref)` 表示，再代入 Bradley-Terry，`Z(x)` 抵消，得到只依赖 policy/ref 的损失。它把「先训 RM 再 RL」两阶段折叠成单阶段分类。

**Q3：DPO 的 β 是什么，调大调小会怎样？**
答：β 是相对参考模型的 KL 惩罚强度（也可以理解为「允许偏离 π_ref 多少」）。β 小 → 更贴近参考模型，保守；β 大 → 更激进地拉开 chosen/rejected，但容易过拟合偏好数据、输出变极端。实践常从 0.1 左右开始。

**Q4：DPO 和 PPO 的本质区别？**
答：PPO 是**在线**的：策略采样 → 奖励模型打分 → 更新，会探索新回答；DPO 是**离线**的：只用固定的偏好对，数据分布由 π_ref 决定。DPO 更稳更便宜，但没有在线探索，也无法利用 RM 的泛化；PPO 更贵但上限可能更高（前提是 RM 好）。

**Q5：GRPO 解决了什么问题？为什么需要「可验证奖励」？**
答：GRPO 去掉了 PPO 的 value model，用同 prompt 的一组采样奖励的均值/标准差做优势估计，省显存、适合大规模 rollout。优势是组内相对量，因此要求奖励能区分好坏——数学答案/单元测试/格式校验这类可验证奖励最合适。主观任务没有可靠 ground truth 时，组内相对就不可靠。

**Q6：GRPO 中某一组所有回答都正确（或都错误），会怎样？**
答：`std = 0`，优势全为 0，梯度为 0，这次采样白跑。所以要做难度过滤（只保留 pass rate 在 0 与 1 之间的 prompt），或动态采样补充样本。

**Q7：线上只有点赞/点踩，能做什么对齐？**
答：点赞/点踩是「单条反馈」而不是配对偏好。可以用 KTO 类方法，或者把同一 prompt 的正负反馈构造伪偏好对（要小心噪声和选择偏差）。更稳的做法是先用它做 badcase 挖掘，再人工标注成对数据。

**Q8：怎么判断对齐之后模型「真的变好了」？**
答：看多指标：LLM Judge 的 win rate（并经人工抽检校准）+ 回归集非劣性 + 对抗集拦截率 + 平均输出长度/成本 + 拒答率 + 多样性。单看奖励或单看胜率都会被 reward hacking 骗。

---

## 结语

三句话总结：

- **RLHF**：目标最清晰、上限可能最高，但四个模型同时在场，工程复杂度和成本最高；
- **DPO**：把 RL 折叠成分类，用一个损失换来 80% 的收益，是绝大多数 Java/业务团队的现实选择；
- **GRPO**：去掉 critic，用组内相对优势，在「有验证器」的任务上性价比极高。

但无论用哪种方法，**瓶颈永远不在算法，而在数据**：偏好对的质量、偏差（长度/位置/自我偏好/谄媚）、以及评测集的独立性。数据这一层做扎实了，DPO 这种「简单方法」就能打出很好的效果；数据是脏的，RLHF 也救不回来。

下一篇回到 Java：把这三篇（预热、JAR 签名、Document Store、标注平台、偏好优化）串起来看，会发现一个共同点——**工程上的「可信」，从来不是某个单点技术，而是「可验证 + 可审计 + 可回滚」三件事的组合。**
