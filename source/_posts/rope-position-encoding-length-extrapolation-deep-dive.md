---
title: 【AI 基础】位置编码与长度外推深度解析：RoPE 的旋转、NTK/YaRN 缩放与长上下文失效的几何解释
date: 2026-12-26 08:00:00
tags:
  - AI
  - 大模型
  - Transformer
  - RoPE
  - 位置编码
  - 长上下文
  - Java
categories:
  - AI 基础
author: 东哥
---

# 【AI 基础】位置编码与长度外推深度解析

## 前言

把一句话打乱顺序，「猫追老鼠」和「老鼠追猫」在 bag-of-words 里一样，但对语言模型是两件事。可是 **Transformer 的 self-attention 本身是置换不变的**：

```
Attention(Q, K, V) = softmax(QKᵀ / √d) V
```

如果没有位置信息，把 token 任意重排，每个 token 的 output 只是「其他 token 的加权和」，权重只由内容决定，与顺序无关。注意力机制天生不知道谁在前谁在后。

所以每个 token 必须额外带一个「位置信号」。这篇文章讲三件事：

1. 位置编码的三种路线（绝对、相对、旋转）在数学上到底在做什么；
2. RoPE 为什么成为主流，`base` 这个参数为什么能决定上下文长度；
3. 长度外推（extrapolation）与位置插值（interpolation）的区别，NTK / YaRN 分别在修什么，以及「为什么模型在 32K 上能跑，到 128K 就开始胡说」。

顺带给出 Java 侧的 RoPE 实现与配置校验代码——不是造一个 LLM，而是在做推理网关/部署时，你需要能看懂 `rope_scaling` 这类配置到底改了什么、为什么改完之后 prefix cache 全部失效。

---

## 一、绝对位置编码：给每个位置一个「身份证」

### 1.1 正弦位置编码（原始 Transformer）

原始论文的做法，对维度 `2i` 和 `2i+1` 分别用不同频率的正弦/余弦：

```
PE(pos, 2i)   = sin(pos / 10000^(2i/d))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d))
```

直觉是：**不同维度对应不同波长**，短波长的维度区分相邻位置，长波长的维度区分远处位置；而且 `PE(pos+k)` 可以表示成 `PE(pos)` 的线性变换，给相对位置留了一个「线性可学」的口子。

### 1.2 学习式绝对位置编码（BERT/GPT）

另一种做法是直接建一个 `[max_position, d]` 的可学习矩阵，位置 `pos` 就查表取一行加到 embedding 上。

问题是**硬上限**：BERT 的 `max_position_embeddings=512`，超过 512 的位置查不到表。你可以「偷」用最后一行的 embedding，但模型从没见过第 513 个位置，行为不可预期。

| 方案 | 是否相对 | 是否可外推 | 问题 |
|---|---|---|---|
| 正弦绝对 | 否（但可线性表达相对） | 理论上可以，实测差 | 表达力有限 |
| 学习式绝对 | 否 | 否 | 训练长度即天花板 |
| T5 相对 bias | 是 | 有限 | 需要桶（bucket）映射，超长桶未训练 |
| ALiBi | 是 | 好 | 表达力不如 RoPE，采用者少 |

### 1.3 ALiBi：用线性惩罚代替位置向量

ALiBi 不往 embedding 里加任何东西，而是直接在 attention logit 上减一个与距离成正比的惩罚：

```
logit(i, j) = q_i · k_j / √d - m_h · (i - j)
```

不同 head 用不同的斜率 `m_h`（几何序列，例如 8 个 head 从 2⁻¹ 到 2⁻⁸ 之类），让一些 head 关注近处、一些 head 关注远处。优点是**训练长度外推时曲线平滑**，不需要位置 embedding 的「未见过的行」。缺点是它把位置信息压缩成「距离越远越不重要」这一种归纳偏置，表达力不如 RoPE 的旋转。

---

## 二、RoPE：把位置变成「旋转角度」

RoPE（Rotary Position Embedding，RoFormer，2021）的思路很优雅：**不做加法，做乘法；把 q/k 向量按位置旋转一个角度，让内积只依赖相对位置。**

### 2.1 数学形式

把 head 维度 `d` 两两配对，第 `i` 对的角度是：

```
θ_i = pos / base^(2i/d)      (base 默认 10000)
```

对每一对 `(x_{2i}, x_{2i+1})` 应用二维旋转：

```
[x'_{2i}  ]   [ cos(pos·θ_i)  -sin(pos·θ_i) ] [x_{2i}  ]
[x'_{2i+1}] = [ sin(pos·θ_i)   cos(pos·θ_i) ] [x_{2i+1}]
```

于是 `q' = R(θ_q) q`、`k' = R(θ_k) k`，内积：

```
q'·k' = qᵀ R(θ_q)ᵀ R(θ_k) k = qᵀ R(θ_k - θ_q) k
```

**只与 `pos_q - pos_k` 有关**，不依赖绝对位置。这就是 RoPE 既能表达相对位置、又保留绝对位置「可寻址性」的原因。

### 2.2 两个容易忽略的性质

**性质 1：远程衰减（long-term decay）。**
RoPE 的内积随相对距离增大整体呈衰减趋势——距离越远，旋转角度越「错开」，点积期望越小。这给模型一个「近处更重要」的偏好。但它是**按频率分层的**：低频维度（大 i）波长大、衰减慢，负责长距离；高频维度（小 i）波长短、衰减快，负责局部。

**性质 2：base 决定「低频维度有多低」。**
`base` 从 10000 调到 500000（Llama 3 用于 128K 上下文），相当于把低维频率压得更小、波长拉得更长。**在相同位置范围内，旋转角度变化更缓慢**，模型就能「区分得更远」。

这就是为什么长上下文模型几乎都动了 `rope_theta`：不是因为训练时见了 128K，而是因为**低维频率被拉长后，位置 100K 与 100.1K 不再「转了好几圈」**。

### 2.3 Java 实现

```java
public final class Rope {
    private final int headDim;
    private final float base;
    private final float[] cos;   // [maxPos, headDim/2]
    private final float[] sin;

    public Rope(int headDim, float base, int maxPos) {
        this.headDim = headDim;
        this.base = base;
        this.cos = new float[maxPos * (headDim / 2)];
        this.sin = new float[maxPos * (headDim / 2)];
        for (int p = 0; p < maxPos; p++) {
            for (int i = 0; i < headDim / 2; i++) {
                double theta = p / Math.pow(base, 2.0 * i / headDim);
                cos[p * (headDim / 2) + i] = (float) Math.cos(theta);
                sin[p * (headDim / 2) + i] = (float) Math.sin(theta);
            }
        }
    }

    /** 原地旋转一个 head 向量（half-split 形式，与 Llama/HF 一致） */
    public void apply(float[] x, int pos, int offset) {
        int half = headDim / 2;
        int c = pos * half;
        for (int i = 0; i < half; i++) {
            float a = x[offset + i];
            float b = x[offset + i + half];
            float c0 = cos[c + i], s0 = sin[c + i];
            x[offset + i]        = a * c0 - b * s0;
            x[offset + i + half] = a * s0 + b * c0;
        }
    }
}
```

> 注意：`half-split`（Llama/HF）和 `interleaved`（GPT-NeoX 早期实现）是两种排布，权重按哪种训练就只能用哪种。把两者搞混，模型不会报错，但输出会直接崩——这类「静默错误」在推理实现里非常常见。

---

## 三、长度外推 vs 位置插值：两种完全不同的思路

假设模型训练长度 `L_train = 4096`，现在要跑 `L = 16384`（`s = L / L_train = 4`）。

### 3.1 直接外推（extrapolation）

不加处理直接让 `pos` 走到 16384。问题是：**位置 `> 4096` 的角度组合，模型在训练时从未见过**。尤其是高频维度，在 4096 之外已经转了很多圈，模型没有学过如何解释这些「新角度」，attention logits 容易变得极大或极小，softmax 变得过度尖锐（熵塌缩），输出开始重复、跑题、忽略中段。

### 3.2 位置插值（Position Interpolation, PI）

把位置「压回训练范围」：`pos' = pos / s`。这样 16384 的输入只用到 0~4096 的位置，全部落在训练分布内。

代价是**分辨率下降**：原本相邻 token 的角度差被压缩 `s` 倍，高频维度丢掉了局部细节，模型对「相邻词序」变迟钝。所以 PI 通常需要**继续训练/微调**几千步，让模型适应压缩后的位置分布；否则短文本质量会下降。

### 3.3 NTK-aware 缩放：只动 base，不动位置

NTK-aware 的洞察：**位置插值把所有频率一视同仁地压缩，但高频维度本该保持分辨率，低频维度才需要拉伸波长。**

做法是放大 `base`：

```
base' = base · s^(d / (d - 2))
```

等价于第 `i` 维频率乘以 `s^(-2i/(d-2))`：`i` 越小（高频）几乎不变，`i` 越大（低频）缩放越多。这样：

- 高频维度保留局部区分能力（短文本质量不崩）；
- 低频维度波长变长，覆盖更长距离（长上下文可外推）。

这就是所谓的 **NTK-Aware Scaled RoPE**（社区常叫「动态 NTK」的是它的变体：根据实际序列长度算 `s`，在推理时动态调整）。

### 3.4 NTK-by-parts 与 YaRN

NTK 还有一个问题：它把所有维度的缩放平滑地混在一起，但「哪些维度该缩放」其实由**波长与上下文长度的比**决定。

- 波长 `λ_i = 2π / θ_i`；
- 若 `λ_i << L_train`（高频，波长短），它本来就能分辨相邻位置，不该缩放；
- 若 `λ_i >> L`（低频，波长比要扩展的长度还长），它几乎不起作用，应该完全按 `1/s` 插值；
- 中间维度线性过渡。

**NTK-by-parts** 用一个 ramp 函数在「不缩放 / 完全插值」之间平滑过渡（`beta_fast`、`beta_slow` 控制过渡带）。

**YaRN** 在 NTK-by-parts 基础上又加了一个关键修正：**attention temperature scaling**。因为改变旋转频率会改变 `q·k` 的数值分布（logits 变大 → softmax 更尖），YaRN 用 `mscale` 缩放 cos/sin（等价于对 attention logits 做温度补偿），常见形式：

```
mscale = 0.1 · ln(s) + 1
```

不补偿会怎样？长上下文时注意力过于集中，模型「只看几个 token」，中段信息被忽略——表现为 needle 测试里关键信息在中间就找不到。

### 3.5 一张表总结

| 方案 | 改什么 | 是否需微调 | 短文本质量 | 长文本外推 | 代表配置 |
|---|---|---|---|---|---|
| PI | `pos / s` | 通常需要 | 下降（分辨率损失） | 好 | `rope_type: linear` |
| 动态 NTK | `base` 随 `s` 变 | 否（可微调） | 较好 | 较好 | `rope_type: dynamic` |
| NTK-by-parts | 分频段缩放 + ramp | 建议 | 好 | 好 | `rope_type: yarn` 的组成 |
| YaRN | NTK-by-parts + mscale | 建议（短上下文可免） | 好 | 很好 | `rope_type: yarn` |
| LongRoPE | 进化搜索每维缩放 | 需要 | 好 | 很好 | `rope_type: longrope` |
| Llama 3 方案 | 分段频率 + 新 base | 需继续训练 | 好 | 好 | `rope_type: llama3` |

---

## 四、为什么「支持 128K」不等于「能用 128K」

厂商参数表里的 `max_position_embeddings = 131072` 只是**位置编码支持到这么长**，不代表模型在这个长度上有同等能力。至少有三层差别：

### 4.1 位置编码层：能不能编码

改 `rope_scaling` / `rope_theta` 只是让位置编码不崩。它解决的是「模型不会因为没见过这个位置而输出乱码」。

### 4.2 训练分布层：见没见过

模型如果在 32K 上继续训练过，128K 只是「外推」出来的，长距离注意力模式没有经过充分训练。表现通常是：

- 开头和结尾记得住，中间找不到（lost in the middle）；
- 多跳推理（跨多个段落）失败；
- 需要「精确引用」的任务退化更明显。

这也是为什么长上下文评测不能只用「针尖找草」（needle-in-a-haystack）——它只测「一段原文能否被引用出来」，不测「多跳、聚合、冲突消解」。RULER 等多任务基准就是补这个缺口。

### 4.3 注意力分布层：注意力给谁

即使能编码，注意力也未必「均匀地看」。有两个现象：

- **Lost in the middle**：内容在上下文中的位置影响召回率，首尾优于中间。这是内容位置效应，不是 RoPE 本身的问题；
- **Attention sink**：模型会把大量注意力放在开头几个 token（常是 BOS）上，长上下文时真正的内容 token 分到的注意力更少。这会加剧「中间丢失」。

工程上的缓解手段：把关键信息放在首尾、用检索把候选缩到中间、给引用编号、在 prompt 里显式要求「先列出证据再回答」。这些是应用层手段，不是「换个 rope_scaling 就能解决」的。

---

## 五、工程落地：推理网关/部署侧要做什么

### 5.1 校验配置一致性

```java
public record RopeScaling(String type, double factor,
                          int originalMaxPos) {}

public void validate(String modelName, int requestedTokens,
                     int maxPositionEmbeddings, RopeScaling scaling) {
    if (requestedTokens > maxPositionEmbeddings) {
        throw new IllegalArgumentException(
            "prompt tokens " + requestedTokens
            + " exceed max_position_embeddings " + maxPositionEmbeddings);
    }
    if (requestedTokens > scaling.originalMaxPos() * scaling.factor()) {
        throw new IllegalArgumentException(
            "rope scaling factor " + scaling.factor()
            + " cannot cover " + requestedTokens + " tokens");
    }
}
```

### 5.2 换缩放参数 = 换模型（KV cache 全部作废）

这是一个特别容易被忽略的运维点：**KV cache 里存的是「旋转后的 key」**。如果你在服务端把 `rope_scaling` 从 `linear factor=2` 改成 `yarn factor=4`：

- 之前所有前缀缓存（prefix cache / prompt cache）里的 K 都是旧角度，**不能复用**；
- 必须清空缓存、重跑 prefill；
- 跨副本如果配置不一致，同一个 prompt 在两个副本上会得到不同结果（而且很难归因）。

所以部署时要把 `rope_theta` / `rope_scaling` / `max_position_embeddings` 作为**模型版本元数据**的一部分，写进发布单和缓存 key。

### 5.3 长上下文的成本控制

位置编码支持 128K，不代表你应该把 128K 都塞进去：

| 输入长度 | Prefill 计算量 | KV cache 显存 | TTFT |
|---|---|---|---|
| 4K | 基准 1× | 1× | 低 |
| 32K | 约 64×（注意力项 O(n²)） | 8× | 明显上升 |
| 128K | 约 1024× | 32× | 很高 |

（粗略量级，实际受模型结构、GQA、chunked prefill 影响。）

所以「长上下文」和「RAG」不是二选一，而是组合：**先用检索把候选缩到 8K~16K，再用长上下文模型做多文档聚合**；只有在「无法预先切分、必须全局理解」的任务（长合同、整本手册）才上满窗口。

### 5.4 Java 侧计算「有效距离衰减」

下面这段不是拿来替代模型，而是用来在调试/面试时量化「base 调大后，不同距离的旋转差异」：

```java
public static double rotaryDot(int posA, int posB, int dim, int i, double base) {
    double theta = 1.0 / Math.pow(base, 2.0 * i / dim);
    double delta = (posA - posB) * theta;
    // 该维度的二维旋转内积 = cos(delta)
    return Math.cos(delta);
}

public static void main(String[] args) {
    int dim = 128;
    for (double base : new double[]{10_000, 500_000}) {
        double sum = 0;
        for (int i = 0; i < dim / 2; i++) {
            sum += rotaryDot(100_000, 90_000, dim, i, base); // 距离 10K
        }
        System.out.printf("base=%.0f  平均 cos=%.4f%n", base, sum / (dim / 2));
    }
}
```

`base=10000` 时，距离 10K 的低频维度已经转了很多圈，平均内积趋近 0（几乎失忆）；`base=500000` 时旋转慢得多，内积保持在较高水平。这就是「**同一个模型，换个 base，长距离可分辨性完全不同**」的直观解释。

---

## 六、常见坑

1. **只改 `max_position_embeddings`，不改 `rope_scaling`**：服务能启动、能收长请求，但输出质量崩。位置编码没扩展，等于让模型读它没学过的位置。
2. **把 `linear` 当成「免费扩容」**：PI 压缩分辨率，短文本任务（尤其是需要精确词序、代码补全）可能变差，需要评估。
3. **忽略 tokenizer 的特殊 token**：位置是从 0 开始按 token 计的，BOS、系统提示、工具 schema 都占位置。你以为 128K 能用 128K，实际可用内容远小于此。
4. **换 `rope_theta` 后不清 prefix cache**：旧 K 与新角度不兼容，结果不一致且难查。
5. **跨副本配置漂移**：A 副本 `base=500000`、B 副本 `base=10000`，负载均衡后同一个请求两种回答。
6. **用 needle 测试给长上下文「发合格证」**：单针召回不代表多跳、聚合、冲突处理能力，必须用多任务评测（RULER 类）。
7. **把「长上下文」当「RAG 替代品」**：128K 的 prefill 成本和延迟、KV 显存，通常比「检索 + 16K」贵一个量级。

---

## 七、面试追问

**Q1：为什么 self-attention 需要位置编码？**
因为 attention 对输入顺序是置换不变的，没有位置信息时「猫追老鼠」和「老鼠追猫」的表示相同（在只看内容权重时）。位置编码给模型提供 token 顺序与距离的信号。

**Q2：RoPE 为什么能表达相对位置？**
把 q/k 按位置旋转，内积变成只依赖角度差 `θ_q - θ_k`，即只依赖 `pos_q - pos_k`。数学上 `R(θ_q)ᵀR(θ_k) = R(θ_k - θ_q)`。

**Q3：把 `base` 从 10000 调到 500000 为什么能扩上下文？**
低频维度的波长被拉长，相同位置范围内旋转角度变化更慢，位置之间的区分度延伸得更远；高频维度基本不变，保留局部词序分辨力。代价是需要匹配的训练/微调。

**Q4：PI 和 NTK 的区别？**
PI 直接把位置除以 `s`，所有频率一起压缩，实现简单但分辨率损失、短文本退化；NTK 改 `base`，让高频维度基本不动、低频维度多缩放，保留局部细节，通常无需微调也表现更好。

**Q5：YaRN 的 `mscale` 是干什么的？**
补偿旋转频率变化带来的 attention logits 数值分布变化（温度），避免 softmax 过于尖锐、注意力集中到少数 token 导致中段信息丢失。

**Q6：为什么长上下文模型还是「记不住中间」？**
三个层面：位置编码外推、训练分布（长距离注意力模式训练不足）、注意力分布（lost in the middle、attention sink）。换 rope_scaling 只解决第一层；后两层要靠训练数据和 prompt/检索工程。

**Q7：长上下文和 RAG 怎么选？**
看任务是否「必须全局理解」。需要跨全文推理、冲突消解、长合同审查→长上下文；大量事实型问答、需要权限过滤、需要引用溯源→RAG。更常见的是组合：检索缩小候选 + 长上下文聚合。

---

## 八、小结

- 位置编码是 Transformer 的「顺序感」来源，绝对/相对/旋转三条路线各有取舍；
- RoPE 用旋转把相对位置写进 q·k 内积，`base` 控制低频波长，从而控制「能分辨多远」；
- 长度外推的本质是「位置分布 OOD」，PI 用压缩位置、NTK 用拉伸低频、YaRN 再加温度补偿；
- 支持 128K 只是「能编码」，能不能「用好」取决于训练分布与注意力行为；
- 工程上把 `rope_scaling` 当模型版本的一部分，换参数就要清 KV cache、做质量回归；
- 长上下文很贵，RAG 与长上下文是组合关系，不是替代关系。

理解了这一层，再看厂商的「上下文长度」宣传语，你会先问三个问题：base 是多少？rope_scaling 是什么？在 128K 上的多跳评测是多少分？
