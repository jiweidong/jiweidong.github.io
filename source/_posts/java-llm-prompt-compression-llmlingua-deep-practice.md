---
title: 【Java AI】Prompt 压缩深度实战：LLMLingua 类 token 级压缩、信息损失评测与 Java 落地
date: 2026-12-30 08:30:00
tags:
  - Java
  - AI
  - RAG
  - Prompt 压缩
  - LLMLingua
  - Token
  - 成本
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】Prompt 压缩深度实战：LLMLingua 类 token 级压缩、信息损失评测与 Java 落地

## 前言：上下文窗口越来越长，账单也越来越长

两年前我们在纠结「4K 上下文怎么塞」，现在是「128K 够不够用」。窗口大了，但**成本没有变便宜**：

- 输入 token 是要钱的，长上下文场景下输入常常占账单的 70% 以上；
- prefill 是要时间的，TTFT 与输入长度线性相关；
- 长上下文有「lost in the middle」问题，塞得越多，中间的召回越差。

RAG 是最典型的受害者：召回 8 个 chunk，每个 600 token，加上 system prompt、few-shot、工具定义，一次调用 10K token 起步。其中大量内容是**冗余的**——重复的页眉页脚、礼貌用语、无关的段落、对回答问题没有贡献的修饰。

前面我们在《上下文窗口与 Token 管理》里讲过**截断、滑窗、摘要压缩、计费核算**；今天讲第四条路：**算法级的 token 压缩**，代表工作就是微软的 LLMLingua 系列。本文的重点是：

1. 压缩的四种路线分别在压什么、代价是什么；
2. LLMLingua / LLMLingua-2 / LongLLMLingua 的原理与边界；
3. 怎么评测「压完还能不能用」（这是最容易糊弄过去的一步）；
4. Java 侧两种可落地实现：**模型打分（ONNX Runtime + DJL）** 和 **零依赖的句子级抽取**；
5. 生产上的三个反直觉结论，其中一个是：**压缩会打坏 prompt cache**。

---

## 一、四条路线：你到底在压什么

| 路线 | 做法 | 压缩比 | 信息损失 | 可溯源 | 延迟 |
|---|---|---|---|---|---|
| 截断/滑窗 | 留最近的 N 个 chunk、掐头去尾 | 1~2× | 高（整块丢） | 可（丢的块知道） | 0 |
| 抽取式（句子级） | 按 query 相关性挑句子（BM25/向量/MMR） | 2~3× | 中（丢句子） | 可（保留句子边界） | 低 |
| 摘要式（LLM 改写） | 小模型把段落压成摘要 | 3~5× | 中高（改写会编） | 难（引用定位丢失） | 高（要额外调用） |
| token 级压缩 | 按信息量删 token（LLMLingua 类） | 2~20×（论文口径） | 中（语法破坏、细节丢失） | 难（span 被切碎） | 低~中 |

注意最后一行的「可溯源」：**token 级压缩会把句子切碎，你原来 chunk 里的 `[docId#chunk]` 锚点和引用偏移都对不上**。在 RAG 里这是致命的——你不能给用户一个「引用」，然后那段引用文本在压缩后已经不存在了。

所以工程上的常见做法是：

> **压缩只作用于「给模型看的上下文」，不作用于「给用户看的引用」。**
> 引用锚点、docId、原文快照单独保存；压缩产物只用于让模型理解，答案里的引用由答案自己带回去，再回到原文校验。

---

## 二、LLMLingua 的直觉：用小模型当「信息量裁判」

### 2.1 核心思想

一个 token 对理解上下文有多重要？最朴素的近似是**它有多不可预测**：

```text
informativeness(x_i) = -log p(x_i | x_<i)
```

如果一个小语言模型（论文用 GPT-2 small / LLaMA-7B）在看到前文后，对这个 token 的预测概率很高（比如「的」「了」「因此」、重复的页眉），那它的信息量就低，可以删；反之，概率很低说明这个词是「意料之外的实词、数字、专有名词」，必须保留。

论文的做法是：

1. **粗粒度**：先按句/段分配预算（budget controller），决定每段能留多少 token；
2. **细粒度**：在段内用上面的 informativeness 做 token 级筛选；
3. **迭代压缩**：压一轮之后重新评估（压缩后的上下文分布变了），再压一轮，逐步逼近目标压缩比。

这个「用一个小模型给 token 打分」的思路，好处是**不需要训练**，坏处是要跑一个小模型（CPU 上也能跑，但 10K token 的上下文，每次请求都跑一遍打分并不便宜）。

### 2.2 LLMLingua-2：把生成式打分换成分类器

LLMLingua-2 的改进很工程化：既然目标是「保留/删除」，那就别用语言模型绕一圈，直接训练一个**token 二分类器**：

- 用更大的模型（GPT-4）蒸馏出标注数据：对每个 token 标注 keep/drop；
- 训练一个基于多语言 encoder（XLM-RoBERTa 一类）的分类器，输出每个 token 的保留概率；
- 推理时一次前向，取每个 token 的 keep 概率，按目标压缩比选阈值；
- 优点：**不吃「前向生成」，一次 encoder 前向（可批处理）**，比 LLMLingua 的小模型打分快一个量级；多语言支持也更好。

这也是 Java 侧最容易落地的形态：**它就是一个 encoder 分类模型，ONNX 导出后可以直接用 ONNX Runtime / DJL 跑，不需要 GPU，也不需要调外部 API**。

### 2.3 LongLLMLingua：问题感知与位置偏置

LongLLMLingua 针对长文档问答补了两个细节：

- **问题感知的对比困惑度**：打分时不只看「这段上下文内部的概率」，还看「给定问题后，这段内容能否帮助预测答案」——保留和问题相关的 token；
- **文档重排**：把与问题最相关的文档放到上下文的头尾（绕开 lost in the middle）；
- 还做了「子句级」而不是 token 级的保留，减少语法破碎。

### 2.4 论文数字要打折看

论文里「20× 压缩、性能几乎不掉」是在**特定任务、特定数据集（如 GSM8K、BBH 的 few-shot 示例压缩）**上测的。生产中你会遇到：

- 中文/多语言：token 粒度、分词差异，压缩比与英文不一致；
- 代码块、表格：token 级删除会直接把 JSON 破坏掉；
- 数字与单位：`100mg` 删掉 `mg` 就变成致命错误；
- 引用与锚点：删掉 `[doc#3]` 之后，模型无法再定位来源。

所以生产上的合理目标不是 20×，而是 **2~4×、并且质量差距在评测误差内**。

---

## 三、评测：压缩比只是分子，分母是「答案质量」

压缩最容易犯的错是：只看 token 省了多少，不看答案掉了多少。一个能自欺欺人的例子：

```text
压缩比 5.0×，token 成本降 80%，
但 20% 的问题答案变成「信息不足」——
而你的评测集只有 30 条，你以为是噪声。
```

评测要四层：

| 层 | 指标 | 说明 |
|---|---|---|
| 保留层 | 实体保留率、数字保留率、引用锚点保留率 | 正则/词表检查：问题里的关键实体（产品名、时间、金额）是否还在 |
| 端到端 | 任务指标（EM / F1 / ROUGE / 业务成功率） | 同一评测集，压缩前后各跑一次 |
| 忠实度 | Faithfulness（答案是否有据）、引用正确率 | LLM-as-Judge 或人工抽检；注意 Judge 本身的偏差要校准 |
| 成本 | prompt token、completion token、P99 延迟、成本/成功任务 | 压缩本身也有成本：模型推理或额外调用 |

**关键：必须做「压缩前 vs 压缩后」的同题对照，并且用配对检验**（同一批样本，McNemar 或 bootstrap 置信区间），否则 30 条样本的差异说明不了任何事。

还有一个很实用的「便宜检查」：

```text
数字保留率 < 99%  → 直接禁止上线（压缩把金额/剂量删了）
引用锚点保留率 < 100% → 必须先修重建逻辑
```

---

## 四、Java 落地（一）：零依赖的句子级压缩

不是所有团队都愿意为压缩引入一个 encoder 模型。如果只想要「压掉 40% 的废话」，**句子级抽取**性价比最高，而且完全可解释、可溯源。

思路：

1. 按句切分（中文按 `。！？；\n`，英文按 `. ! ?`，注意小数点和缩写）；
2. 每句打分：与 query 的词项重叠（BM25/IDF 简化）+ 位置（首尾句加权）+ 实体密度（数字/大写/引号内内容加权）；
3. 用 MMR 去冗余，按预算选句；
4. 保留句子的原顺序重建，锚点行原样保留。

```java
public final class SentenceCompressor {

    private static final Pattern SENT = Pattern.compile("[^。！？；\\n]+[。！？；\\n]?");
    private static final Pattern PROTECT = Pattern.compile("(\\[doc#\\d+[^\\]]*]|\\d+(?:\\.\\d+)?\\s?(?:%|mg|ml|GB|MB|元|万元)?)");

    /** 句子级压缩：保留比例 ratio ∈ (0,1] */
    public static String compress(String text, String query, double ratio) {
        List<String> sentences = SENT.matcher(text).results()
                .map(m -> m.group().trim()).filter(s -> !s.isEmpty()).toList();
        if (sentences.size() <= 2 || ratio >= 1.0) return text;

        Set<String> qTerms = terms(query);
        List<Scored> scored = new ArrayList<>();
        for (int i = 0; i < sentences.size(); i++) {
            String s = sentences.get(i);
            double score = 0.0;
            for (String t : terms(s)) if (qTerms.contains(t)) score += 1.0;
            score /= Math.max(1, terms(s).size());                 // 归一化，避免长句占便宜
            score *= 1.0 + (i == 0 || i == sentences.size() - 1 ? 0.3 : 0.0); // 首尾句加权
            if (PROTECT.matcher(s).find()) score *= 1.5;           // 数字/锚点句加权
            scored.add(new Scored(i, s, score));
        }

        int keep = (int) Math.max(1, Math.round(sentences.size() * ratio));
        Set<Integer> chosen = scored.stream()
                .sorted(Comparator.comparingDouble(Scored::score).reversed())
                .limit(keep).map(Scored::idx).collect(Collectors.toCollection(TreeSet::new));

        StringBuilder sb = new StringBuilder();
        for (int i : chosen) sb.append(sentences.get(i)).append('\n');
        return sb.toString();
    }

    private static Set<String> terms(String s) {
        // 生产建议：中文用两字切分/分词器，英文按词 + 小写 + 去停用词
        return Arrays.stream(s.toLowerCase().split("[^\\p{IsHan}a-z0-9]+"))
                .filter(w -> !w.isBlank()).collect(Collectors.toSet());
    }

    private record Scored(int idx, String text, double score) {}
}
```

这种实现的特点是：

- **确定性**：同样的输入同样的输出，便于回归测试与缓存；
- **句子完整**：不会把 `100mg` 切成 `100`；
- **可溯源**：句子里原本的 `[doc#3]` 锚点还在；
- **压缩比有物理上限**：句子级最多也就 2~3×，想再高就得上 token 级。

---

## 五、Java 落地（二）：ONNX Runtime 跑 token 分类器

要压到 4× 以上，就得用模型。Java 侧最省事的组合是 **DJL（Deep Java Library）+ ONNX Runtime**（或直接用 ONNX Runtime Java API + HuggingFace Tokenizer）。

### 5.1 依赖

```xml
<dependency>
  <groupId>ai.djl.huggingface</groupId>
  <artifactId>tokenizers</artifactId>
  <version>0.30.0</version>
</dependency>
<dependency>
  <groupId>com.microsoft.onnxruntime</groupId>
  <artifactId>onnxruntime</artifactId>
  <version>1.19.2</version>
</dependency>
```

### 5.2 处理流程

```text
原文
  → tokenizer（得到 token + offset）
  → 模型前向（每个 token 的 keep logit）
  → 保留概率 = sigmoid(logit)
  → 预算控制：按目标压缩比取阈值
  → 用 offset 回拼原文（不是用 token 拼，避免子词碎片与空格丢失）
  → 保护规则（数字/锚点/代码块）二次校验
  → 输出
```

注意第 4、5 步是两个关键工程点：

- **按 offset 回拼原文**：不要拿 token 文本拼回去。BPE 的子词边界会吃掉空格、中文会被拆成字节碎片，拼出来会变样。用 offset 从原字符串里切片，**保留原始空白与标点**，压缩只体现为「某些 span 被删」。
- **保护规则**：在选 keep 之前先把「不可删」的 span 标出来（数字、时间、URL、`[doc#x]`、``` 代码块 ```、引号内的短引用），这些 token 的 keep 概率强制设为 1，然后按剩余预算在其他 token 里取。

```java
public final class OnnxPromptCompressor implements AutoCloseable {

    private final OrtEnvironment env;
    private final OrtSession session;
    private final HuggingFaceTokenizer tokenizer;

    public OnnxPromptCompressor(Path model, Path vocab) throws Exception {
        this.env = OrtEnvironment.getEnvironment();
        this.session = env.createSession(model.toString(), new OrtSession.SessionOptions());
        this.tokenizer = HuggingFaceTokenizer.newInstance(vocab);
    }

    public String compress(String text, double ratio) {
        Encoding enc = tokenizer.encode(text);
        long[] ids = enc.getIds();
        int[][] offsets = enc.getOffsets();     // [start, end) in original string

        Map<String, OnnxTensor> inputs = new HashMap<>();
        inputs.put("input_ids", OnnxTensor.createTensor(env, LongBuffer.wrap(ids), new long[]{1, ids.length}));
        inputs.put("attention_mask", OnnxTensor.createTensor(env,
                LongBuffer.wrap(enc.getAttentionMask()), new long[]{1, ids.length}));

        float[] logits = run(inputs);           // shape [1, seq]
        int budget = (int) Math.max(1, Math.round(ids.length * ratio));

        boolean[] keep = new boolean[ids.length];
        Arrays.fill(keep, true);                // 特殊 token 默认保留
        // 1) 保护 span（数字/锚点/代码块）—— 实际实现中先算 protectedMask
        // 2) 在可删 token 里按 logits 排序，保留前 budget 个
        // 3) 用 offsets 回拼：
        StringBuilder sb = new StringBuilder(text.length());
        int cursor = 0;
        for (int i = 0; i < ids.length; i++) {
            int start = offsets[i][0], end = offsets[i][1];
            if (start < 0 || end <= start) continue;
            if (start < cursor) continue;       // 子词重叠，跳过
            if (keep[i]) {
                sb.append(text, cursor, end);   // 原样带上之间的空白
                cursor = end;
            }
        }
        sb.append(text, cursor, text.length());
        return sb.toString();
    }
}
```

（`Encoding#getOffsets()` / `getAttentionMask()` 的 API 名不同 DJL 版本会略有差异；`run()` 是 `session.run(inputs)` 取 logits 的封装，这里省略。）

### 5.3 后端工程要注意的四件事

1. **批量**：encoder 可以 batch，别一个 chunk 一调用；把 8 个 chunk 拼成 batch 一次前向，CPU 上 10~30ms 级。
2. **内存**：模型加载后常驻，别每次请求 `createSession`；用单例 + `AutoCloseable` 在容器关闭时释放。
3. **线程**：ONNX Runtime 的 intra-op 线程池与虚拟线程不冲突，但要注意 `OrtSession` 是线程安全的、`OnnxTensor` 不是——每个请求单独建 tensor 并关闭。
4. **版本化**：压缩模型版本 + 阈值 + 保护规则（正则）都要入版本号，进 prompt 的元数据，评测时能回溯「这版答案用的是哪个压缩配置」。

---

## 六、三个反直觉的生产结论

### 6.1 压缩会打坏 prompt cache

这是最容易被忽略的。Prompt caching（无论是 Anthropic 的显式断点，还是 OpenAI 的自动前缀缓存）依赖**前缀字节稳定**。而 token 级压缩是**按内容动态决定删哪些 token** 的：

```text
请求 1：system + [chunkA 压缩后 412 token] + [chunkB 压缩后 388 token] + question1
请求 2：system + [chunkA 压缩后 401 token] + [chunkB 压缩后 395 token] + question2
                        ↑ 长度不同 → 从这里开始前缀就"位移"了 → cache miss
```

结果：你省了 60% 的输入 token，但失去了 prefix cache 的 90% 折扣，**总成本可能反而上升**，TTFT 也更差。

缓解办法：

- **把稳定的部分放前面**：system、工具定义、few-shot、历史对话；易变的压缩内容放后面；
- **压缩结果按内容哈希缓存**：`key = sha256(chunkText) + modelVersion + ratio`，同一 chunk 多次请求复用同一压缩产物（这样前缀至少在同一 chunk 内稳定）；
- **更激进**：对「同一个知识库 + 同一个问题模板」的请求，把压缩后的上下文本身当成一个「预编译 prompt」缓存起来（但要配合作答新鲜度治理）；
- **实测对比**：压缩 + cache miss vs 不压缩 + cache hit，算清楚哪个更便宜再加。

### 6.2 压缩不是「压得越狠越省钱」

单位成本是 `token 数 × 单价`，但**总成本是 `成本 / 成功任务数`**。压缩率上去后失败率上升，重试和人工兜底的成本会把省下的 token 全吃掉。经验区间：

| 压缩比 | 适用场景 |
|---|---|
| ≤ 2× | 默认；几乎无损，可以与生产并存 |
| 2~4× | RAG 长上下文、批量离线任务；需要评测门禁 |
| > 4× | 只建议 few-shot 示例压缩、日志/对话历史压缩；不要用于引用型回答 |

### 6.3 别压代码和表格

`{ "amount": 100 }` 删一个 token 就是语法错误；表格删一列就语义错位。做法：**按段落类型打标**，代码块/表格/JSON 的段落设置 `compressible=false`，原样透传。这个判断放在摄取阶段（Tika/PDF 解析时）比放在压缩阶段更可靠。

---

## 七、面试追问

**Q1：LLMLingua 为什么能删 token 还不掉效果？**
A：它用一个小模型估计每个 token 的条件概率，认为高概率 token（可预测的、功能性的、重复的）信息量低可删；直观上，删掉的是模型本来就能「猜出来」的部分。论文在 few-shot/长文档任务上做了验证，但结论依赖任务与语言。

**Q2：token 级压缩和摘要压缩的区别？**
A：摘要是「改写」，生成新文本，可能引入幻觉、丢引用；token 压缩是「删」，不引入新内容，但会破坏语法、切碎实体。前者压缩比高、可读性好；后者保真、但不可读、不可溯源。

**Q3：压缩后引用怎么处理？**
A：引用锚点（docId、chunk id、quoteSpan）必须作为受保护 span 保留，或者干脆不参与压缩；答案里的引用回到原文校验，不用压缩后的文本。

**Q4：为什么压缩会伤害 prompt caching？**
A：缓存按前缀字节匹配，压缩让前缀长度和内容漂移，命中位置之后全部失效。要把压缩放在稳定前缀之后，并对压缩结果做内容寻址缓存。

**Q5：怎么证明压缩上线是安全的？**
A：黄金集同题对照（压缩前/后），配对检验；实体/数字/锚点保留率作为硬门禁；忠实度指标 + 人工抽检；灰度按租户分桶，观察 `cost_per_success` 与失败率，设自动回滚。

---

## 小结

- 四条压缩路线：截断、抽取式、摘要式、token 级；**可溯源性**是 RAG 场景的硬约束；
- LLMLingua 用「小模型估计信息量」删 token，LLMLingua-2 换成 token 分类器（更适合 Java 侧 ONNX 落地），LongLLMLingua 加了问题感知和位置重排；
- 评测要看**答案质量 + 实体/数字保留率**，不是只看压缩比；论文的 20× 别直接搬；
- Java 落地两条路：零依赖的句子级抽取（可解释、可溯源、确定性）和 ONNX 分类器（能压到 4×，需要 offset 回拼 + 保护规则）；
- 三个反直觉结论：**压缩会影响 prompt cache 命中、压缩比有收益上限、代码和表格不能压**。

下一篇回到推理侧：模型服务的**冷启动与弹性扩缩容**——权重加载、GPU 预热、scale-to-zero 的成本账，以及 Java 网关怎么和「还没热透」的后端相处。
