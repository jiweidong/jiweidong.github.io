---
title: 【AI 基础】LLM 采样参数深度解析：temperature、top-p、min-p 与 Agent 场景的确定性治理
date: 2026-12-19 08:00:00
tags:
  - AI
  - LLM
  - 采样
  - temperature
  - Agent
  - 工程化
categories:
  - AI 基础
author: 东哥
---

# 【AI 基础】LLM 采样参数深度解析

## 面试官：`temperature=0` 就一定能复现吗？

这是 LLM 应用里最容易被"想当然"的一个问题。

很多团队上线 Agent 时会把 `temperature` 设成 0，理由很朴素："要稳定、要可复现"。但你会发现：

- 同样的 prompt，今天和明天跑出来不一样；
- 同样的请求，单条跑和批量跑结果不同；
- 开了 `seed` 也不一定稳定；
- 换了模型版本/推理框架/GPU 数量，结果又变了。

要回答"为什么"，得从**采样（sampling）**本身讲起：模型输出的不是一个确定的 token，而是一个**概率分布**；`temperature`、`top_p`、`top_k`、`min_p` 这些参数，是在"从这个分布里挑哪个 token"上做文章。它们和"模型能力"是两件事，但会显著影响 Agent 的稳定性、多样性和成本。

---

## 一、从 logits 到 token：采样到底在采什么

大模型每一步的输出是一个 `vocab_size` 维的 logits 向量 `z`，经过 softmax 变成概率：

```text
p_i = exp(z_i / T) / Σ_j exp(z_j / T)
```

`T` 就是 temperature。它不改变 logits 的相对大小，只改变分布的"尖锐程度"：

- `T → 0`：分布越来越尖，几乎只剩概率最高的那个 token → 退化成贪心（greedy）；
- `T = 1`：原始分布；
- `T > 1`：分布变平，长尾 token 更容易被选中 → 更有"创意"，也更容易跑偏；
- `T < 1`：分布变尖，更保守、更可预测。

注意 temperature 的允许范围**因厂商而异**：OpenAI 常见 0~2，Anthropic 是 0~1，Gemini 是 0~2。看到一个"0.7"就照搬到别家，效果可能完全不同。

### 1. 常用截断策略

只调 temperature 不够，因为长尾 token 永远有概率被抽中。实际系统会再做一层"截断"：

| 策略 | 规则 | 特点 |
|---|---|---|
| top-k | 只保留概率最高的 k 个 token，再归一化 | 简单，但 k 固定，遇到"分布很尖"时仍会保留很多低概率 token |
| top-p（nucleus） | 按概率降序累加，保留累计概率达到 p 的最小集合 | 自适应：分布尖的时候候选少，分布平的时候候选多 |
| min-p | 保留概率不低于 `min_p × 最大概率` 的 token | 相对阈值，避免 top-p 在低温/高温下的漂移 |
| typical sampling | 保留"信息量接近预期"的 token | 更偏信息论，产品里不如 top-p/min-p 常见 |

### 2. 顺序很重要，但各家不一样

一个常见的实现顺序是：先应用 temperature 缩放 logits，再做 top-k、top-p、min-p 截断，最后归一化采样。但**不同推理框架（HuggingFace Transformers、vLLM、各家闭源 API）的应用顺序和边界处理并不完全一致**，尤其是同时设置 `temperature` 和 `top_p` 时。

这也是为什么很多团队的调参经验无法复现：**你在 A 框架里"temperature 0.7 + top_p 0.9"调出来的手感，换到 B 框架可能不是同一回事**。生产上建议：

- 明确一个"主参数"（通常是 temperature），另一个设成宽松值（如 top_p=1.0）或不用；
- 或者直接用厂商推荐的单参数组合，不要自己发明公式；
- 记录具体参数和模型版本，评测时固定。

---

## 二、逐个参数：语义、边界与常见误解

### 1. `temperature`

- 控制随机性/平滑度，不控制长度、不控制事实性；
- `T=0` 不是"去掉采样"，而是"取 argmax"（贪心）；
- 低温不等于"更正确"，只是"更保守、更可能重复训练数据里的常见表达"；
- 高温适合创意草稿、头脑风暴、同义改写；不适合结构化输出、工具调用、SQL、代码补丁。

### 2. `top_p`

- 核采样，保留累计概率 `p` 的最小 token 集合；
- `top_p=1.0` 表示不截断；
- 和 temperature 同时调会产生耦合：低温 + 低 top_p 会让分布过于集中，输出重复、呆板；高温 + 低 top_p 会保留很多低概率 token，可能跑偏；
- OpenAI 的文档建议**不要同时大幅修改 temperature 和 top_p**，优先调一个。

### 3. `top_k`

- 固定候选数量；k 太大就失去意义，太小会丢多样性；
- 不适合"分布形态差异很大"的任务，因为 k 不随分布自适应；
- 一些厂商（如 OpenAI Chat Completions）没有暴露 top_k；Anthropic、Gemini、vLLM 支持。

### 4. `min_p`

- 相对阈值：`p_i >= min_p × p_max`；
- 好处是对 temperature 的变化更鲁棒：高温时分布变平，但阈值也按最大值缩放；
- 常见取值 0.01~0.1；`min_p=0` 等价于关闭；
- 不是所有厂商都支持，vLLM 支持较好；闭源 API 多以 top_p 为主。

### 5. 重复/频率惩罚

两类机制经常被混淆：

| 参数 | 机制 | 典型归属 |
|---|---|---|
| `frequency_penalty` | 按 token 已出现的**次数**线性惩罚 | OpenAI、vLLM |
| `presence_penalty` | token 只要出现过就惩罚一次 | OpenAI、vLLM |
| `repetition_penalty` | 乘性惩罚（>1 惩罚重复） | HuggingFace、vLLM |
| `no_repeat_ngram_size` | 禁止重复的 n-gram | HuggingFace 生成配置 |

这些参数对**代码、JSON、SQL 很危险**：语法里的 `{`、`}`、`"`、`,`、`SELECT` 都可能成为被惩罚的 token，导致模型为了"避免重复"而写出非法结构。结构化输出场景建议**不加或只加很小的 frequency penalty**，把格式约束交给 JSON Schema/语法约束解码。

### 6. `seed`

- 只是初始化随机数生成器，**不保证跨批次、跨框架、跨版本可复现**；
- OpenAI 的 `seed` 是"best effort"，响应里会带 `system_fingerprint`，后端配置变化时 fingerprint 会变，可用于检测"为什么昨天和今天不一样"；
- 换 GPU 数量、换推理精度（FP16/FP8/INT4）、换 batch 大小，浮点归约顺序变化，贪心也可能挑出不同的 token。

### 7. `logprobs` / `top_logprobs`

- 返回每个位置的候选 token 及对数概率，适合做置信度分析、分类、拒答、评测；
- **logprob 不是校准后的概率**，模型"很自信"不等于"正确"；要做阈值决策需要单独校准（见置信度校准那篇）；
- 一些推理模型不返回 logprobs，或只对部分 token 返回。

---

## 三、厂商支持矩阵（以官方文档为准）

| 能力 | OpenAI Chat Completions | Anthropic Messages | Gemini | vLLM |
|---|---|---|---|---|
| `temperature` | 支持（0~2） | 支持（0~1） | 支持（0~2） | 支持 |
| `top_p` | 支持 | 支持 | 支持 | 支持 |
| `top_k` | 未暴露 | 支持 | 支持 | 支持 |
| `min_p` | 未暴露 | 未暴露 | 未暴露 | 支持 |
| `frequency/presence_penalty` | 支持 | 未暴露 | 未暴露 | 支持 |
| `repetition_penalty` | 未暴露 | 未暴露 | 未暴露 | 支持 |
| `seed` | 支持（best effort） | 未暴露 | 支持 | 支持 |
| `logprobs` | 支持 | 未暴露 | 支持 | 支持 |

这张表的重点是：**同一套 Spring AI `ChatOptions` 传给不同 provider，不代表每个参数都会被真正执行**。有的 provider 会忽略不支持的参数，有的会直接报错。接入多模型网关时，必须做"参数能力适配"：按 provider 过滤掉不支持的字段，或者在启动时做一次最小请求探测，别等到线上才发现 `top_k` 被静默丢弃。

### 推理模型的特殊性

OpenAI 的 reasoning 系列、Anthropic 开启 extended thinking、Gemini 的 thinking 模式，采样行为往往和普通对话模型不同：

- 不少推理模型只接受默认 `temperature`，修改会报错或被忽略；
- `top_p`/`top_k` 可能被限制；
- "思考"部分的 token 不计入可见输出，但会影响延迟和成本；
- 同一个 prompt 在推理模式下的输出方差，可能比普通模式更大或更小，不能沿用普通模型的参数经验。

**不要直接把普通模型的采样参数复制给推理模型**。接入时先确认：参数是否被接受、默认值是什么、是否有独立的 `reasoning_effort` 一类控制项。网关层应当能识别"这是推理模型"，走单独的参数适配分支。

---

## 四、为什么 `temperature=0` 仍然不稳定

把贪心解码当成"确定性"是一种误解。至少有三层不确定性：

### 1. 浮点计算本身不满足结合律

矩阵乘法的累加顺序会影响最后几位浮点数。GPU 的 kernel 选择、tensor core 的分块、batch 大小、tensor parallel 的归约顺序，都会改变 logits 的末位。两个 token 的 logit 很接近时，末位差异就可能让 argmax 翻转。

### 2. 批处理与连续批处理

推理服务会做 continuous batching：你的请求和别人的请求拼在同一个 batch 里。batch 大小变化 → 矩阵乘法形状变化 → kernel 选择变化 → 数值结果微变。这就是为什么"单条跑"和"并发跑"可能不一样。

### 3. 推理栈版本与量化

模型权重版本、推理框架版本、量化方式（FP16/FP8/INT4）、投机解码配置，都会影响输出。即使 `temperature=0`，换一个 vLLM 版本也可能变。

### 4. 怎么得到"可复现"？

- **固定模型快照/版本**（不要用 `latest` 这类浮动别名）；
- **固定推理参数**（temperature/seed/ max_tokens 全部显式设置）；
- **固定推理栈版本与并行配置**（GPU 数、TP、量化）；
- **评测用多次运行 + 统计指标**，不要假设单次输出代表稳定行为；
- 记录 `system_fingerprint`/模型版本/参数，出问题时能定位是"模型变了"还是"采样变了"。

一个实用的判断：**如果业务要求"完全相同输入必须 bit-for-bit 相同输出"，那不是采样参数能保证的，需要缓存/固定结果的工程手段**（比如对确定性请求做结果缓存，或使用确定性更强的专用推理配置）。对大多数 Agent 场景，正确的目标不是"完全复现"，而是"方差可控 + 可评测"。

---

## 五、Agent 场景的参数矩阵

Agent 不是一个模型调用，而是一条链：规划、选工具、填参数、执工具、观察、总结。不同环节对随机性的要求完全不同。

| 环节 | 建议 temperature | 理由 |
|---|---|---|
| 意图分类/路由 | 0 ~ 0.1 | 分类边界要稳定，避免同一句话今天走 A 工具明天走 B |
| 工具选择（Function Calling） | 0 ~ 0.2 | 选错工具代价高；参数名/JSON 结构要稳定 |
| 参数抽取（JSON Schema） | 0 | 结构化抽取，配合约束解码 |
| Planner（多步计划） | 0.2 ~ 0.5 | 需要一定探索，但计划结构要可校验 |
| SQL/代码生成 | 0 ~ 0.2 | 语法和逻辑错误代价高；用 SQL 校验/沙箱兜底 |
| 总结/摘要 | 0.1 ~ 0.3 | 允许少量改写，但要忠于原文 |
| 创意草稿/文案 | 0.7 ~ 1.0 | 需要多样性，后续可人工筛选 |
| LLM-as-Judge | 0（并固定版本） | 判分要可重复；但仍需处理位置/冗长偏差 |
| 多轮对话改写/指代消解 | 0 ~ 0.2 | 改写结果要稳定，否则检索召回漂移 |

工程上建议把参数做成**可配置的 profile**，而不是散落在各个调用点：

```java
import org.springframework.ai.chat.prompt.ChatOptions;

public enum SamplingProfile {
    EXTRACTION(0.0, 1.0, null, 0.0, 0.0, 42),
    TOOL_SELECTION(0.1, 0.95, 40, 0.0, 0.0, 42),
    PLANNING(0.3, 0.95, null, 0.0, 0.0, 42),
    SUMMARIZE(0.2, 0.95, null, 0.0, 0.0, 42),
    CREATIVE(0.9, 0.95, null, 0.0, 0.2, 42);

    private final double temperature;
    private final double topP;
    private final Integer topK;
    private final double frequencyPenalty;
    private final double presencePenalty;
    private final int seed;

    SamplingProfile(double temperature, double topP, Integer topK,
                    double frequencyPenalty, double presencePenalty, int seed) {
        this.temperature = temperature;
        this.topP = topP;
        this.topK = topK;
        this.frequencyPenalty = frequencyPenalty;
        this.presencePenalty = presencePenalty;
        this.seed = seed;
    }

    public ChatOptions toOptions() {
        ChatOptions.Builder builder = ChatOptions.builder()
                .temperature(temperature)
                .topP(topP)
                .frequencyPenalty(frequencyPenalty)
                .presencePenalty(presencePenalty)
                .seed(seed);
        if (topK != null) {
            builder.topK(topK);
        }
        return builder.build();
    }
}
```

使用：

```java
ChatOptions options = SamplingProfile.TOOL_SELECTION.toOptions();
String answer = chatClient.prompt()
        .system("你是一个订单助手，只能调用提供的工具。")
        .user(userMessage)
        .options(options)
        .call()
        .content();
```

注意：`ChatOptions` 是 Spring AI 的通用抽象，**provider 不一定全部支持**（例如 Anthropic 不支持 seed/frequencyPenalty）。生产上要在 provider 适配层做过滤/降级，不要让"通用 options"变成"通用但不生效"。

### 一个更稳的做法：按环节拆模型/拆 profile

- 用一个小模型 + `T=0` 做意图分类和参数抽取；
- 用大模型 + `T=0.3` 做规划；
- 用创意模型 + `T=0.9` 做文案草稿；
- 评测/判分用**固定版本** + `T=0`，并对 judge 做去偏。

这样每个环节的随机性和成本都是可控的，而不是"整个 Agent 一个 temperature 打天下"。

---

## 六、结构化输出与约束解码

现在很多框架支持 JSON Schema / grammar 约束解码：在采样前把不符合语法的 token mask 掉。它和采样参数的关系是：

```text
logits → [语法 mask] → temperature/top-k/top-p → 采样 → token
```

也就是说，**约束解码只保证"格式合法"，不保证"内容正确"**；而 temperature 仍然在合法 token 之间做选择，所以：

- 抽取任务用 `T=0` + JSON Schema，减少"边界情况下的随机选词"；
- 不要用高 temperature + 强约束，模型会在合法但语义奇怪的分支里跳；
- 不要给 JSON/代码加强重复惩罚（见第二节），否则容易出现语法合法但字段莫名缺失；
- 约束解码不是"万能格式化"，schema 设计、字段描述、few-shot 示例仍然决定准确率。

---

## 七、怎么评测采样参数：别用"感觉"调参

### 1. 固定评测集 + 多次运行

同一批样本、同一 profile，跑 N 次（N=3~5 通常够用），看：

- 任务指标（准确率/召回/F1/通过率）的**均值和方差**；
- 完全一致的输出比例（用于判断稳定性）；
- 失败样本的分布（是格式错、工具选错、还是事实错）。

```java
Set<String> unique = new HashSet<>();
for (int i = 0; i < 20; i++) {
    String out = chatClient.prompt()
            .user("把下面这段话抽取成 JSON：...")
            .options(SamplingProfile.EXTRACTION.toOptions())
            .call()
            .content();
    unique.add(out);
}
System.out.println("20 次运行的不同输出数 = " + unique.size());
```

`unique.size() = 1` 不代表"完全确定"，只代表这 20 次没碰到边界；但它是一个有用的信号。如果 `unique.size()` 很大，说明这个任务的采样方差已经影响可评测性，要么降温度，要么换更稳的模型/约束。

### 2. pass@k 与 pass^k

如果任务是"生成一个能通过测试的代码/答案"：

- `pass@k`：k 次尝试里至少一次成功（适合"多试几次总能成"的场景）；
- `pass^k`：k 次尝试全部成功（适合"每次都必须对"的场景，比如 Agent 的自动执行）。

同一个模型，`pass@1` 高不代表 `pass^k` 高。Agent 生产更关心 **pass^k / 一致率**，因为用户不会接受"重试三次有一次对"。评测报告里两个指标都写，避免被 `pass@k` 的表面数字误导。

### 3. 别忽略"采样参数"之外的方差

- Prompt 模板的空白/顺序；
- 工具返回的顺序；
- 检索结果 Top-K 的微小变化；
- 系统时间/时区；
- 多轮上下文的长度。

这些都会让输出变化。把采样参数调成 0 只是消除了其中一小部分方差。

---

## 八、生产配置建议

### 1. 配置化，不要硬编码

```yaml
llm:
  defaults:
    temperature: 0.2
    top-p: 0.95
  profiles:
    extraction:
      temperature: 0.0
      top-p: 1.0
    planning:
      temperature: 0.3
      top-p: 0.95
```

- 参数变更要走配置中心和灰度，不要改代码重新发版；
- 记录每次请求使用的 profile 名称、实际参数、模型版本、响应 id；
- 评测时用同一套 profile，避免"线上/评测参数不一致"。

### 2. 参数校验与降级

- `temperature` 超出 provider 范围 → 启动时校验，别等请求报 400；
- provider 不支持 `top_k`/`seed` → 网关适配层剔除并记录一次警告（避免静默）；
- 推理模型 → 走独立参数分支，不要套普通模型默认值。

### 3. 监控

- 每个 profile 的输出长度分布、失败率、重试率；
- 工具调用错误率（参数解析失败、工具选择错误）；
- 同一请求多次运行的一致率（离线）；
- `system_fingerprint`/模型版本变化告警。

---

## 九、常见误区

### 误区一：`temperature=0` 就是确定性

不是。批处理、浮点归约、推理栈版本、量化都会带来差异。要可复现，需要固定模型快照 + 推理配置 + 多次评测，而不是只设一个 0。

### 误区二：temperature 越低越准确

低温只是更保守，不等于更正确。有些任务（创意、召回多样性、探索）需要高温；有些任务低温会陷入重复/模板化。准确率要靠评测说话。

### 误区三：同时调 temperature 和 top_p 更精细

两个参数耦合，调参空间变大但可解释性变差。优先调一个，另一个设宽松；除非你有明确的评测支撑。

### 误区四：给 JSON/代码加 repetition_penalty 防止重复

语法 token 被惩罚会导致结构损坏。结构化输出用约束解码 + 低温度；重复问题用 prompt/上下文治理，不要用惩罚硬压。

### 误区五：`seed` 能保证跨环境复现

seed 只是 RNG 初始化。跨 batch、跨 GPU 数、跨框架版本都不保证。把 seed 当作"减少方差"的手段，不是"确定性保证"。

### 误区六：推理模型也能照搬 `temperature=0.7`

推理模型的采样行为不同，部分只接受默认参数。接入前做最小请求探测；不要假设参数会被接受。

---

## 十、面试常见追问

**问：temperature 和 top_p 的区别？**

temperature 是"缩放 logits 改变分布形状"，top_p 是"按累计概率截断候选集"。一个调"平坦度"，一个调"候选范围"。二者都可以控制随机性，但机制不同；同时调会耦合。

**问：top_p=0.9 和 top_k=40 哪个好？**

top_p 自适应分布，通常更稳；top_k 固定候选数，简单但遇到尖分布会保留过多低概率 token。很多模型默认用 top_p；有 min_p 的框架可以用 min_p 做相对阈值。没有绝对好坏，看评测。

**问：为什么我设了 temperature=0 还是每次不一样？**

batch/continuous batching 改变矩阵形状、GPU 归约顺序、kernel 选择；模型/框架版本、量化、TP 配置也会变。seed 不解决这些。要稳定就固定推理栈和模型快照，并用统计评测而不是单次对比。

**问：Agent 应该用多少 temperature？**

按环节拆：分类/工具选择/参数抽取 0~0.2，规划 0.2~0.5，总结 0.1~0.3，创意 0.7~1.0。不要整个 Agent 一个值；用 profile 配置化，并做多次运行评测。

**问：reasoning 模型为什么不接受 temperature？**

推理模型内部有独立的采样/搜索策略，厂商通常把温度固定或限制在默认值，避免用户参数干扰推理稳定性。具体支持情况看官方文档；网关要识别模型类型并走单独适配。

**问：怎么判断一个采样参数变更是否有效？**

固定评测集，跑多次，比较均值、方差、pass@k/pass^k、一致率、失败类型分布；同时看延迟和成本。只看一两个 case 的"感觉"很容易被随机性骗。

---

## 总结

- 采样是在 logits 分布上做选择：temperature 调分布形状，top-k/top-p/min-p 做候选截断，penalty 调重复，seed 初始化 RNG；
- `temperature=0` 是贪心，不是 bit-for-bit 确定性；批处理、浮点归约、推理栈都会带来方差；
- 厂商对参数的支持和范围不同，通用 `ChatOptions` 不等于通用生效，网关要做能力适配；
- Agent 按环节拆 profile：抽取/工具/分类低温，规划中温，创意高温，judge 低温固定版本；
- 结构化输出用约束解码 + 低温度，别用重复惩罚破坏语法；
- 评测看多次运行的均值/方差/pass@k/pass^k/一致率，不要用单次输出下结论。
