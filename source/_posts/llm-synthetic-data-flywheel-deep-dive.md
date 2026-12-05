---
title: 【AI 工程化】合成数据与数据飞轮深度实战：从 badcase 到评测集扩容的质量治理流水线
date: 2026-12-04 08:40:00
tags:
  - AI
  - 合成数据
  - 评测
  - 数据工程
categories:
  - AI 工程
author: 东哥
---

# 【AI 工程化】合成数据与数据飞轮深度实战

## 前言

做 AI 应用做到一定阶段，一定会撞上同一堵墙：

> 模型效果不够好，想微调 —— 没有标注数据；
> 想扩评测集 —— 人工写题一天 30 条，覆盖不了长尾；
> 想验证某个改动 —— 现有评测集已经被"调参调熟"了，指标不再有区分度。

这时候所有人都会想到"用大模型造数据"。但真正做过的人知道，**合成数据的坑比收益多**：

- 造出来的题千篇一律，模型一学就过拟合；
- 用 GPT 造数据再用 GPT 评测，指标虚高 20 个点；
- 合成题里混进了训练集原文，所谓"提升"其实是记忆；
- 数量上去了，质量崩了，微调后线上效果反而下降。

这篇文章讲一套可落地的流水线：**怎么造、怎么筛、怎么防污染、怎么验证有效**，以及用 Java 把它工程化。

先明确分工：站内已有 `llm-online-evaluation-feedback-loop-deep-dive` 讲**线上信号采集与反馈闭环**（L1~L4 信号、badcase 归因、数据飞轮的上半场），`llm-fine-tuning-lora-deep-practice` 讲**微调本身**（LoRA 原理、训练配置）。本篇专攻中间的**数据生产环节**：如何把少量真实样本放大成高质量数据集。

---

## 一、合成数据到底解决什么问题

| 问题 | 真实数据 | 合成数据 |
|---|---|---|
| 长尾意图覆盖 | 靠线上流量，可能几个月都等不到 | 可按 taxonomy 定向生成 |
| 隐私合规 | 含 PII，脱敏成本高 | 天然脱敏（可控） |
| 标注成本 | ¥3~20/条 | ¥0.01~0.1/条（推理成本） |
| 难度分层 | 天然分布，难例稀少 | 可精确控制难度 |
| 分布真实性 | **高** | **低（最大风险）** |
| 时效性 | 慢 | 快（新政策当天可造题） |

结论：**合成数据用来"补长尾、扩评测、造难例"，不用来"替代真实分布"**。任何"全部用合成数据微调"的方案，都要用真实 holdout 验证，否则就是自欺欺人。

---

## 二、三条生产技术路线

### 2.1 Self-Instruct：从种子扩写

最经典的做法：给模型几个真实样本作为 seed，让它"照着造更多"。

```
你是数据生成器。下面是 3 条真实用户问题样例：
1. {seed_1}
2. {seed_2}
3. {seed_3}

请生成 20 条**新的**用户问题，要求：
- 覆盖不同表达风格（口语/书面/带错别字）
- 不重复上述样例的语义
- 每条附上 intent 标签与难度（easy/medium/hard）
输出 JSON 数组。
```

优点是简单，缺点是**多样性衰减极快**：第 3 轮扩写出来的东西已经和第 1 轮高度同质。必须配合"去重 + 意图配额 + 温度扰动"。

### 2.2 反向生成：从答案造问题

对知识库场景特别好用：拿一段文档 chunk，让模型生成"这段能回答的问题"。

```
给定文档片段：
---
{chunk}
---
请生成 5 个**只能**由该片段回答的问题，要求：
- 至少 2 个需要跨句推理
- 至少 1 个包含具体数值/条件
- 不得出现片段中未提及的实体
同时给出答案与引用句（必须逐字摘自片段）。
```

优点是**天然带 ground truth 与引用**（答案就在片段里，可校验），缺点是问题会偏向"文档写得清楚的部分"，覆盖不到"文档没写但用户会问"的空白。

### 2.3 蒸馏：强模型造弱模型的数据

用更强/更贵的模型（或更强的 prompt + 更多采样）生成答案，蒸馏给小模型。

关键不是"抄答案"，而是**保留推理过程**：

```
请先在 <thinking> 中分析，再在 <answer> 中给出结论。
```

只保留最终答案的数据，训练出来的是"猜答案"的模型；保留推理链的数据，才能教会过程。但要注意：**推理链的风格会强绑定教师模型**，学生模型可能学出"形似神不似"的长篇废话。实践中常做"推理链裁剪"——只保留关键步骤，去掉冗长铺垫。

### 2.4 三路线对比

| 维度 | Self-Instruct | 反向生成 | 蒸馏 |
|---|---|---|---|
| 适用场景 | 意图分类、对话 | RAG 问答、文档 QA | 能力迁移 |
| ground truth 可得性 | 需人工/规则校验 | **自带（片段内）** | 教师输出即标签 |
| 多样性 | 中（易衰减） | 低（受文档限制） | 高（可跨领域） |
| 主要风险 | 同质化 | 覆盖偏斜 | 风格绑定、错误继承 |
| 成本 | 低 | 低 | 中高 |

---

## 三、质量治理：五道闸门

合成数据的价值不在"生成"，在"筛选"。一条不过闸的数据，比没有数据更糟。

### 3.1 闸门 1：精确/近似去重

```java
/** 归一化后 SHA-256 指纹，抓完全重复 */
static String fingerprint(String text) {
    String norm = text.toLowerCase(Locale.ROOT)
            .replaceAll("\\s+", "")
            .replaceAll("[\\p{Punct}，。！？；：、]", "");
    return DigestUtils.sha256Hex(norm);
}

/** SimHash 64 位，抓近似重复（改几个字、换语序） */
static long simHash(String text, int shingleSize) {
    int[] vector = new int[64];
    List<String> tokens = tokenize(text);
    for (int i = 0; i + shingleSize <= tokens.size(); i++) {
        long h = MurmurHash3.hash64(String.join(" ", tokens.subList(i, i + shingleSize)));
        for (int b = 0; b < 64; b++) {
            vector[b] += ((h >>> b) & 1L) == 1L ? 1 : -1;
        }
    }
    long out = 0L;
    for (int b = 0; b < 64; b++) {
        if (vector[b] > 0) out |= (1L << b);
    }
    return out;
}

static boolean nearDuplicate(long a, long b, int maxHamming) {
    return Long.bitCount(a ^ b) <= maxHamming;   // 经验值 3
}
```

规模大了要用 LSH 分桶（banding），否则 O(n²)。**去重阈值不要拍脑袋**：拿 200 对标注样本扫一遍，看 F1 拐点。

### 3.2 闸门 2：去污染（decontamination）

这是最容易被忽略、后果最严重的一环。**如果合成题来自训练语料，模型等于开卷考试。**

三种检测：

| 方法 | 抓什么 | 阈值经验 |
|---|---|---|
| n-gram 重叠（13-gram） | 原文照搬 | 命中率 > 50% 判污染 |
| 子串包含 | 长片段复制 | 最长公共子串 > 100 字符 |
| 语义相似度 | 换皮改写 | 余弦 > 0.95 |

```java
/** 13-gram 重叠率：合成样本与训练语料的 n-gram 交集占比 */
static double overlapRatio(String sample, Set<String> trainNgrams, int n) {
    List<String> toks = tokenize(sample);
    if (toks.size() < n) return 0;
    int hit = 0, total = 0;
    for (int i = 0; i + n <= toks.size(); i++) {
        total++;
        if (trainNgrams.contains(String.join(" ", toks.subList(i, i + n)))) hit++;
    }
    return total == 0 ? 0 : (double) hit / total;
}
```

注意：**去污染要双向做**。既要保证"评测集不含训练语料"，也要保证"微调数据不含评测集"——后者更常见，因为很多人拿评测集当种子去扩写。

### 3.3 闸门 3：正确性校验

分层校验，成本从低到高：

| 层级 | 手段 | 覆盖 |
|---|---|---|
| L1 结构 | JSON Schema、必填字段、枚举值 | 100% |
| L2 规则 | 正则、数值范围、引用句必须在原文中 | 100% |
| L3 可执行 | 代码跑单测、SQL 跑一遍、数学题用计算器 | 适用子集 |
| L4 交叉验证 | 两个不同模型分别作答，一致才留 | 抽样 20% |
| L5 人工 | 分层抽检 1~5% | 抽样 |

```java
record Candidate(String question, String answer, String evidence,
                 String intent, String difficulty) {}

/** L2：答案里的引用句必须逐字出现在证据里，否则丢弃 */
boolean evidenceGrounded(Candidate c) {
    if (c.evidence() == null || c.evidence().isBlank()) return false;
    String normalizedEvidence = normalize(c.evidence());
    return Arrays.stream(splitSentences(c.answer()))
            .filter(s -> s.contains("根据") || s.contains("文档"))
            .allMatch(s -> normalizedEvidence.contains(normalize(s)));
}
```

**L4 交叉验证的坑**：如果两个模型同源（同一个 base），错误高度相关，一致率高但不代表正确。要用**不同厂商/不同规模**的模型，并且只在"两者一致且都能给出证据"时才判正。

### 3.4 闸门 4：难度与多样性配额

不要生成 10000 条 easy 题。按配额分配：

```yaml
quota:
  easy: 20%      # 保证基础能力不回退
  medium: 50%
  hard: 25%
  adversarial: 5% # 边界、否定、多条件冲突
```

难度判定不要靠模型自评（它总是说"中等"），用**可测量代理**：

- 生成时的采样次数（`n` 次里对几次）—— 一致率高 = 简单；
- 教师模型的 token 熵 / 置信度；
- 参与模型的规模（小模型也能答对 = 简单）。

多样性用**意图簇覆盖率**衡量：把生成数据聚类（embedding + HDBSCAN），看有多少簇没有任何**真实**样本。那些簇才是合成数据真正该补的地方。

### 3.5 闸门 5：分布对齐检查

最后一步，用统计量对比"合成集"与"真实集"：

| 指标 | 计算 | 告警 |
|---|---|---|
| 长度分布 | 问题/答案 token 数的 P50/P95 | 偏移 > 30% |
| 意图分布 | 各 intent 占比的 JS 散度 | > 0.2 |
| 实体密度 | 每条样本的实体数 | 合成明显更高/更低 |
| 拒答率 | 应拒答样本占比 | 合成集过低（模型爱答） |

如果合成集的"拒答率"是 0，而真实集是 8%，那这个评测集上线后一定会高估模型能力 —— 因为它从来没有"该拒答"的题。

---

## 四、Java 工程化：一条可跑的流水线

### 4.1 整体结构

```
Seeder（种子池）
   ↓
Generator（虚拟线程并发调 LLM，带预算与限流）
   ↓
Filter Chain（去重 → 去污染 → 结构校验 → 规则校验 → 交叉验证）
   ↓
QuotaBalancer（难度/意图配额）
   ↓
Store（PG 表 + 状态机：CANDIDATE → VERIFIED → REJECTED）
   ↓
Human Review（抽样队列）
```

### 4.2 核心实现

```java
@Service
public class SyntheticDataPipeline {

    private final ChatClient generator;      // 造数据的模型
    private final ChatClient verifierA;      // 交叉验证模型 A
    private final ChatClient verifierB;      // 交叉验证模型 B（不同厂商）
    private final JdbcTemplate jdbc;
    private final Semaphore llmPermits;      // 控制并发，保护配额
    private final DedupIndex dedup;         // SimHash + LSH
    private final NgramIndex trainNgrams;    // 训练语料 13-gram

    /** 单个种子的扩写任务 */
    public List<Long> expand(Seed seed, int n) throws Exception {
        String prompt = """
                你是数据生成器。基于下面的种子样本，生成 %d 条新的用户问题。
                要求：
                1) 不得与种子语义重复；
                2) 覆盖 easy/medium/hard 三档难度，比例 2:5:3；
                3) 每条给出 intent、difficulty、答案、以及答案所依据的原文句子（evidence）；
                4) 如果该问题在给定知识下无法回答，把 answer 设为 "INSUFFICIENT"。
                输出严格的 JSON 数组，不要任何解释。

                种子：
                %s
                """.formatted(n, seed.text());

        List<Candidate> candidates;
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            Supplier<List<Candidate>> task = scope.fork(() -> callAndParse(prompt));
            scope.join().throwIfFailed();
            candidates = task.get();
        }

        List<Long> accepted = new ArrayList<>();
        for (Candidate c : candidates) {
            long id = evaluateAndStore(c, seed);
            if (id > 0) accepted.add(id);
        }
        return accepted;
    }

    /** 五道闸门；返回 -1 表示拒绝 */
    private long evaluateAndStore(Candidate c, Seed seed) {
        // 闸门 1：去重
        long fp = Fingerprint.sha256(normalize(c.question()));
        if (dedup.seen(fp)) return reject(c, "duplicate_exact");
        long sh = Fingerprint.simHash(c.question(), 3);
        if (dedup.nearDuplicate(sh, 3)) return reject(c, "duplicate_near");

        // 闸门 2：去污染（与训练语料 13-gram 重叠）
        double overlap = Ngram.overlapRatio(c.question() + " " + c.answer(), trainNgrams.set(), 13);
        if (overlap > 0.5) return reject(c, "contaminated_train");
        if (dedup.overlapsEvalSet(c.question())) return reject(c, "contaminated_eval");

        // 闸门 3：结构 + 规则
        if (!Schema.valid(c)) return reject(c, "schema");
        if (!"INSUFFICIENT".equals(c.answer()) && !evidenceGrounded(c)) {
            return reject(c, "ungrounded");
        }

        // 闸门 4：交叉验证（抽样 20%，成本控制）
        if (ThreadLocalRandom.current().nextDouble() < 0.2) {
            Verdict va = ask(verifierA, c);
            Verdict vb = ask(verifierB, c);
            if (!va.consistent(vb)) return reject(c, "verifier_disagree");
            if (va.wrong()) return reject(c, "verifier_wrong");
        }

        // 落库，状态 CANDIDATE，等待配额与人审
        Long id = jdbc.queryForObject("""
                INSERT INTO synth_sample(question, answer, evidence, intent, difficulty,
                                         source_seed, model, status, created_at)
                VALUES (?,?,?,?,?,?,?,'CANDIDATE', now())
                RETURNING id
                """, Long.class,
                c.question(), c.answer(), c.evidence(), c.intent(), c.difficulty(),
                seed.id(), generatorModelName());
        dedup.add(fp, sh);
        return id == null ? -1 : id;
    }

    private long reject(Candidate c, String reason) {
        Metrics.counter("synth.rejected", "reason", reason).increment();
        return -1;
    }
}
```

### 4.3 三个工程细节

**1）预算硬闸。** 生成任务很容易跑飞（一个 bug 循环造 10 万条，账单四位数）。必须在 pipeline 入口做 token 预算：

```java
public final class TokenBudget {
    private final AtomicLong remaining;
    public boolean tryConsume(long tokens) {
        return remaining.addAndGet(-tokens) >= 0;
    }
    public void refund(long tokens) { remaining.addAndGet(tokens); }
}
```

**2）幂等 key。** 重跑任务时不能重复入库：`(source_seed, fingerprint)` 建唯一索引，冲突则跳过。

**3）状态机而不是布尔值。** `CANDIDATE → VERIFIED → REJECTED → USED_IN_TRAIN`。一旦某条数据进了训练集，就不能再进评测集 —— 这个约束必须由数据库约束保证，不能靠文档约定。

```sql
-- 用 check + 分区/视图隔离训练集与评测集
CREATE UNIQUE INDEX ux_synth_fp ON synth_sample (fingerprint);
ALTER TABLE synth_sample ADD CONSTRAINT ck_split
  CHECK (split IN ('train','eval','holdout'));
-- 同一条数据只能有一个 split，从源头杜绝"既训练又评测"
```

---

## 五、验证：合成数据到底有没有用

这是最关键、也最容易被跳过的一步。三个实验设计：

### 5.1 消融实验

| 组 | 训练数据 | 期望 |
|---|---|---|
| A（基线） | 真实数据 1000 条 | — |
| B | 真实 1000 + 合成 2000（**未过滤**） | 可能下降 ← 关键对照 |
| C | 真实 1000 + 合成 2000（**过闸门**） | 应提升 |
| D | 仅合成 2000 | 通常下降 |

如果 B ≥ C，说明你的过滤没起作用；如果 D ≥ A，说明真实数据太少了，或者评测集被污染了。

### 5.2 真实 holdout 是唯一裁判

所有指标必须在**从未参与任何环节的真实数据**上算。这个 holdout 要：

- 物理隔离（单独的表/目录，CI 禁止读取）；
- 定期补充（每月新增 200 条），防止"用久了也变训练集"；
- 版本化（`holdout_v2026_12`），指标必须标注版本。

### 5.3 分层看，不要只看总分

合成数据通常在 hard 集上收益大、easy 集上收益为零甚至负。只报总分会把"用 easy 题刷分"的错误方案包装成成功。

```
              easy    medium   hard    adversarial
baseline      94.0    82.1     61.3    45.0
+synthetic    94.2    85.7     70.1    52.4     ← 收益集中在 hard/adversarial
```

如果收益均匀分布在各档，反而要怀疑：是不是引入了一个"通用提示"式的偏差（比如合成答案都更长、更啰嗦，恰好对上了评测的偏好）。

---

## 六、生产踩坑

**坑 1：用同一个模型造题 + 评题。**
模型的偏好会闭环：它喜欢生成"自己擅长答"的题，再用自己评，指标虚高。必须**造题模型 ≠ 评题模型**，最好跨厂商。

**坑 2：合成答案风格单一。**
所有答案都是"首先…其次…最后…综上所述"，长度 300 字。用这种数据微调，模型会变成复读机。要在 prompt 里显式要求风格多样性，并在过滤时统计长度/句式分布。

**坑 3：把评测集当种子扩写。**
这是最隐蔽的污染：扩写出来的题与评测集语义相近，模型在评测集上"看起来"提升了。**种子池必须与评测集物理隔离**，扩写前先跑语义去重（余弦 > 0.9 丢弃）。

**坑 4：难度全靠模型自评。**
模型说自己出的题是 hard，实际是 medium。用"多次采样一致率"或"小模型能否答对"做客观代理。

**坑 5：只造"能答"的题，不造"该拒"的题。**
线上大量请求是知识库覆盖不到的，模型必须学会说"不知道"。合成集里要有 5%~10% 的 `INSUFFICIENT` 样本，否则微调后幻觉率会上升。

**坑 6：忽略成本核算。**
造 10 万条数据的推理成本可能超过雇人标注 500 条。要先算"每条有效数据的成本 = 总 token 成本 / 过闸条数"，过闸率 10% 意味着单价 ×10。

**坑 7：没有版本与血缘。**
半年后没人知道某批数据是哪个模型、哪个 prompt、哪版种子造的。表里必须有 `model`、`prompt_version`、`source_seed`、`created_at`、`pipeline_version`。

---

## 七、面试追问

**Q1：合成数据能替代人工标注吗？**
不能替代，只能放大。人工标注负责"定义标准"和"覆盖真实分布"，合成数据负责"在标准之下扩量"。正确比例通常是 1:3 到 1:10（真实:合成），且真实数据要覆盖所有意图簇。

**Q2：怎么防止合成数据导致的分布漂移？**
三道措施：① 用真实数据做种子，而不是凭空生成；② 生成后做分布对齐检查（长度、意图、实体密度、拒答率）；③ 训练时给合成样本更低的采样权重（如 0.5），并在真实 holdout 上验证。

**Q3：去污染的 13-gram 阈值怎么定？**
13-gram 是 GPT-3 论文以来的经验值：短到能抓改写，长到不会误伤常见表达。阈值 50% 重叠判污染偏严，实际可用"最长公共子串 > 100 字符"或"重叠率 > 30% 且长度 > 200"组合判断。最终要靠人工检查 50 对样本校准。

**Q4：为什么交叉验证要用不同厂商的模型？**
同源模型的错误高度相关（同样的训练数据、同样的偏见），一致率高但可能是"一起错"。跨厂商能提供独立性，一致时才更有把握。代价是成本翻倍，所以只抽样 20%。

**Q5：合成数据越多越好吗？**
不是。存在"数据量-质量"拐点：过闸率低于 10% 时，边际收益已经很低；超过某个量后，同质数据会让模型过拟合合成分布。经验上，合成:真实 超过 5:1 就要警惕。

**Q6：怎么衡量一条合成数据的"价值"？**
用"边际贡献"：把该条加入训练集后，在 holdout 上的指标变化。实操中用代理指标 —— 它覆盖的意图簇是否稀有、难度是否落在模型的"最近发展区"（当前答错但可学会）、是否带来新的推理模式。全量算边际贡献成本太高，通常按簇抽样估算。

---

## 总结

- 合成数据用来**补长尾、扩评测、造难例**，不能替代真实分布。
- 三条路线：Self-Instruct（易同质）、反向生成（自带 ground truth）、蒸馏（保留推理链）。
- 五道闸门：**去重 → 去污染 → 正确性校验 → 难度/多样性配额 → 分布对齐**。价值在筛选，不在生成。
- 工程化的三个关键：预算硬闸、幂等 key、状态机（`CANDIDATE/VERIFIED/USED` + split 约束）。
- 验证只认**真实 holdout**，并且要分层看（hard/adversarial 才是收益所在）。
- 最容易犯的错：造题与评题同源、种子污染评测集、只造"能答"的题。
