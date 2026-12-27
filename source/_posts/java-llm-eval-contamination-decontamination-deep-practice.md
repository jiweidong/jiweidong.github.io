---
title: 【Java AI】评测数据污染与去污染深度实战：n-gram 重叠、MinHash/LSH 与 RAG「答案在库里」的识别
date: 2026-12-27 08:15:00
tags:
  - Java
  - AI
  - 评测
  - 数据污染
  - MinHash
  - LSH
  - RAG
categories:
  - AI 工程化
author: 东哥
---

# 【Java AI】评测数据污染与去污染深度实战

## 前言

你做了一套 200 条的评测集，模型在旧版本上 72 分，换了个新模型 89 分，你高兴地写进了周报。一周后老板问：「这个提升，模型真强了，还是它见过题？」

这个问题就是**评测数据污染（contamination）**。它的后果不是「分数不好看」，而是**分数系统性地骗你自己**：你会基于虚高的指标做错误的选型、错误的 prompt 决策、错误的预算分配。

污染不只有「预训练偷看了 benchmark」一种。工程上至少有四类：

| 类型 | 来源 | 典型症状 |
|---|---|---|
| 预训练泄漏 | 公开 benchmark（MMLU/GSM8K/HumanEval）被爬进预训练语料 | 公开榜单分数异常高，换成同分布的私有题就掉 20 分 |
| 微调泄漏 | 评测题干/答案被混进 SFT 数据 | 训练集内评测涨得离谱，线上不涨 |
| Prompt 泄漏 | few-shot 示例来自评测集；或 eval prompt 进了版本库/缓存/日志 | 某几条题永远答得特别好 |
| RAG 语料泄漏 | 知识库里躺着「标准答案.md」，检索直接命中答案 | 检索命中率与正确率同时很高，但把那个文档删掉就崩 |

另外还有一类不算污染但同样致命：**评测集参与选型（selection bias）**——你用测试集挑 prompt/模型/参数，等价于在测试集上训练。

本文讲工程上怎么防与怎么测，重点在 Java 侧可落地的实现：

1. 四种检测方法（精确 n-gram、MinHash/LSH、canary、时间切分）的适用场景；
2. MinHash + LSH 的 Java 实现（shingle → 签名 → 分带）；
3. 去污染流程：阈值怎么定、删谁、删多少会伤到评测集；
4. RAG 场景的特殊污染检测；
5. CI 门禁与私有 holdout 的管理规范。

---

## 一、先想清楚：什么叫「重复」

评测污染检测本质是**近似重复检测**。三个判断维度：

1. **粒度**：整题重复 / 段落重复 / 答案重复 / 仅数字改了；
2. **变换**：只换空格标点（容易） → 换名字数字（中等） → 改写句子（难） → 翻译（很难）；
3. **规模**：评测集 200 条 × 语料 1000 万条，需要索引化。

对应地，方法有梯度：

| 方法 | 抓什么 | 复杂度 | 漏什么 |
|---|---|---|---|
| 精确子串 / n-gram 倒排 | 逐字重复 | 建索引 O(N)，查询快 | 改写、换词、换序 |
| MinHash + LSH | 近似集合重复（换词、换序） | O(k·S) 预处理 + 桶查 | 语义相同但用词差异大的 |
| SimHash | 近似文本（局部改动敏感度低） | O(S) | 短文本区分度差 |
| Embedding 相似度 | 语义重复 | 需向量库 | 误报（同主题不同题） |
| Canary 字符串 | 训练集是否混入 | 无 | 只能测「你有没有把评测集放进去」 |
| 时间切分 | 训练截止后数据 | 无 | 依赖数据时间元信息 |

**没有一种能全覆盖，生产要用组合**：n-gram + MinHash 做主要过滤，Embedding 做人工复核候选，canary + 时间切分做流程约束。

---

## 二、n-gram：最便宜也最有效的第一层

### 2.1 做法

把文本归一化（小写、去标点、压缩空白、数字统一成 `#`）后切成 token 序列，取 n-gram（英文单词 n=13 是文献常用，中文按字 n=13~20 或按 5~8 词的 shingle），做精确匹配。

```java
static List<String> tokenize(String text) {
    // 简单分词：字母数字连续串 + 中文单字
    List<String> tokens = new ArrayList<>();
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < text.length(); ) {
        int cp = text.codePointAt(i);
        i += Character.charCount(cp);
        if (Character.isLetterOrDigit(cp)) {
            sb.appendCodePoint(Character.toLowerCase(cp));
        } else {
            if (sb.length() > 0) { tokens.add(sb.toString()); sb.setLength(0); }
            if (Character.UnicodeScript.of(cp) == Character.UnicodeScript.HAN) {
                tokens.add(String.valueOf((char) cp));
            }
        }
    }
    if (sb.length() > 0) tokens.add(sb.toString());
    return tokens;
}
```

### 2.2 命中率与误判

13-gram 精确命中，几乎可以断定是抄的（13 个连续词相同的概率在自然文本里极低）。中文按字切的话 13 个字太短，**容易误报**（「在这个项目中我们需要实现一个」「请根据以下信息回答问题」这类模板话术），建议：

- 中文用 **16~20 字**，并**剔除高频 n-gram**（出现超过 N 次的视为模板）；
- 英文用 **8~13 词**；
- **扣掉 prompt 模板本身**（system prompt、格式说明）之后再比对，否则每道题都"命中"。

一个常见的工程做法：`whiteListShingles`——把出现次数 top 1% 的 shingle 丢掉，它们没有判别力。

---

## 三、MinHash + LSH：用 Java 自己写一遍

### 3.1 原理（两句话）

- **MinHash**：把集合的 shingle 哈希成 64 位数，取 k 个随机哈希函数下的最小值组成签名；**两个集合签名对应位置相等的概率 ≈ 它们的 Jaccard 相似度**。
- **LSH**：把 k 维签名切成 b 个 band、每个 band r 行（k=b·r）。任意一个 band 完全相同，就进入同一个桶成为候选对。候选对的召回概率是 `1 - (1 - J^r)^b`。

参数：`b=32, r=5`（k=160）时，J=0.5 的召回率约 0.99，J=0.3 约 0.35，J=0.8 几乎 1.0。**阈值 ≈ (1/b)^(1/r)**，对 b=32,r=5 是 0.5。想抓「改写」就把阈值压到 0.5 左右；只想抓「明显复制」把阈值提到 0.7（b=64,r=4 → 0.42；b=32,r=8 → 0.65）。

### 3.2 Java 实现

```java
public final class MinHashLsh {

    private static final long MOD = (1L << 61) - 1;   // 梅森素数
    private final int k;          // 签名长度
    private final int bands;
    private final int rows;
    private final long[] a;
    private final long[] b;

    public MinHashLsh(int bands, int rows, long seed) {
        this.bands = bands;
        this.rows = rows;
        this.k = bands * rows;
        SplittableRandom rnd = new SplittableRandom(seed);
        this.a = new long[k];
        this.b = new long[k];
        for (int i = 0; i < k; i++) {
            a[i] = 1 + rnd.nextLong(MOD - 1);
            b[i] = rnd.nextLong(MOD);
        }
    }

    /** 64 位 shingle 哈希（FNV-1a，够用且稳定） */
    static long hash64(String s) {
        long h = 0xcbf29ce484222325L;
        for (int i = 0; i < s.length(); i++) {
            h ^= s.charAt(i);
            h *= 0x100000001b3L;
        }
        return h;
    }

    /** 文本 -> 签名 */
    public long[] signature(String text, int shingleSize) {
        List<String> tokens = tokenize(text);
        long[] sig = new long[k];
        Arrays.fill(sig, Long.MAX_VALUE);
        for (int i = 0; i + shingleSize <= tokens.size(); i++) {
            String sh = String.join(" ", tokens.subList(i, i + shingleSize));
            long x = hash64(sh);
            for (int j = 0; j < k; j++) {
                long v = (mulMod(a[j], x, MOD) + b[j]) % MOD;
                if (v < sig[j]) sig[j] = v;
            }
        }
        return sig;
    }

    /** 128 位乘法取模，避免 long 溢出 */
    private static long mulMod(long x, long y, long mod) {
        return BigInteger.valueOf(x).multiply(BigInteger.valueOf(y)).mod(BigInteger.valueOf(mod)).longValue();
    }

    /** 每条 band 的桶键 */
    public List<String> bandKeys(long[] sig) {
        List<String> keys = new ArrayList<>(bands);
        for (int b = 0; b < bands; b++) {
            long h = 1125899906842597L;
            for (int r = 0; r < rows; r++) {
                h = 31 * h + sig[b * rows + r];
            }
            keys.add(b + ":" + Long.toHexString(h));
        }
        return keys;
    }
}
```

> `mulMod` 用 `BigInteger` 在 10 万条文本上也能接受（k=160、shingle 数 500 → 8000 万次，会偏慢）。生产建议换成 `Math.multiplyHigh` + 手工取模，或者直接把 shingle 哈希控制在 32 位、用 `int` 乘法。**单机离线去污染，BigInteger 用虚拟线程并发跑完全可以接受**；在线/大语料请换实现。

### 3.3 索引与查询

```java
public final class LshIndex {

    private final Map<String, List<String>> buckets = new HashMap<>();
    private final MinHashLsh lsh;

    public LshIndex(MinHashLsh lsh) { this.lsh = lsh; }

    public void add(String docId, long[] sig) {
        for (String key : lsh.bandKeys(sig)) {
            buckets.computeIfAbsent(key, x -> new ArrayList<>()).add(docId);
        }
    }

    public Set<String> candidates(long[] sig) {
        Set<String> out = new HashSet<>();
        for (String key : lsh.bandKeys(sig)) {
            List<String> ids = buckets.get(key);
            if (ids != null) out.addAll(ids);
        }
        return out;
    }
}
```

`candidates` 之后要做**精确 Jaccard 复核**（用原始 shingle 集合），因为 LSH 只是召回候选，误报率高。复核这一步必须有，否则你会把大量「同主题不同题」当污染删掉。

### 3.4 精确 Jaccard

```java
static double jaccard(Set<Long> a, Set<Long> b) {
    if (a.isEmpty() && b.isEmpty()) return 1.0;
    Set<Long> small = a.size() <= b.size() ? a : b;
    Set<Long> large = small == a ? b : a;
    int inter = 0;
    for (Long x : small) if (large.contains(x)) inter++;
    return inter / (double) (a.size() + b.size() - inter);
}
```

---

## 四、阈值怎么定：不要拍脑袋

野路子是「Jaccard > 0.8 就算污染」，然后删掉一批。正确做法是**用标注集校准**：

1. 抽 200 对已知关系（人工标：同一题改写 / 同主题不同题 / 无关）；
2. 对每对算 Jaccard，画出三类的分布；
3. 选阈值使「误报（把同主题不同题判成污染）」代价可控——**误报的代价是把好题删了，评测集变小；漏报的代价是分数虚高**；
4. 报告：污染率 = 命中条数 / 总条数；虚高幅度 = 去污染前后分数差。

经验值（英文文本，13-gram shingle）：Jaccard ≥ 0.7 几乎一定是同一题；0.5~0.7 是「改写」区间，值得人工复核；< 0.4 基本是不同题。

---

## 五、去污染流程：删谁？

### 5.1 两个方向

| 方向 | 做法 | 适用 |
|---|---|---|
| 从评测集删 | 删掉被污染的评测题 | **评测集小、污染条目少** |
| 从训练/语料删 | 从 SFT 数据/RAG 语料里剔除 | **语料可控，评测集是长期资产** |

真实工程里绝大多数是第二种：评测集是资产（人写的、带标注），训练数据是流水线产物。**但如果污染来自「模型预训练」，你删不了**——只能换私有题或换时间切分。

### 5.2 流水线

```
eval_set.jsonl ──┐
                 ├─► n-gram 倒排命中 ──► 候选
corpus/*.jsonl ──┘        │
                          ├─► MinHash LSH 补齐 ──► 候选对
                          └─► 精确 Jaccard 复核 ──► 命中
                                   │
                     ┌─────────────┴────────────┐
                删语料中的文档              标记评测题（保留但打标）
```

**标记而不是直接删**是个好习惯：给每条评测题加 `contaminated: true` 字段，报告时分别统计「全量分」与「干净子集分」。这样既保留了评测集的历史可比性，又能在汇报时给出诚实数字。

### 5.3 一个常被忽略的数字：**评测集自身的去重**

评测集内部如果有 20% 的题互为改写，你的 200 条实际只有 160 条独立样本，**置信区间会算错**。去污染流程顺便做一次评测集内部去重，是一举两得。

---

## 六、RAG 场景：答案就躺在知识库里

这是企业知识库最容易翻车的地方。你的 RAG 评测集是「问题 + 标准答案」，而知识库里有一份《常见问题解答.md》，里面写着一问一答。结果：

- 检索命中这份文档 → 模型抄答案 → 准确率 100%；
- 你以为「RAG 效果很好」，实际上模型什么都没做；
- 换成线上真实问题（知识库里没有）→ 崩。

### 6.1 检测方法

对每条评测样本：

```java
record RagSample(String question, String goldAnswer, List<String> retrievedChunkIds,
                 List<String> retrievedTexts) {}

record LeakReport(String sampleId, double maxOverlap, String chunkId, boolean leaked) {}

LeakReport checkLeak(RagSample s, MinHashLsh lsh, LshIndex chunkIndex) {
    // 用"答案"去检索知识库，而不是用"问题"
    long[] sig = lsh.signature(s.goldAnswer(), 8);
    Set<String> cand = chunkIndex.candidates(sig);
    double max = 0; String worst = null;
    for (String cid : cand) {
        double j = jaccard(shingles(s.goldAnswer(), 8), shingles(chunkText.get(cid), 8));
        if (j > max) { max = j; worst = cid; }
    }
    return new LeakReport(s.sampleId(), max, worst, max >= 0.6);
}
```

关键点：**用答案去查知识库**，而不是用问题。用问题查只能发现「题目相关」，用答案查才能发现「答案在库里」。

### 6.2 更狠的一招：答案泄漏的「可删性测试」

抽 20 条样本，**人工把候选泄漏文档从知识库副本里删掉**，重跑一遍评测。如果分数从 95 掉到 62，说明这 33 分是「抄」来的。这个测试比任何统计都直白，适合写进季度复盘。

### 6.3 处理

| 手段 | 说明 |
|---|---|
| 删除泄漏文档 | 最彻底，但知识库往往有业务用途 |
| 加权限/过滤 | 评测时用「不带答案的语料」跑，线上用完整语料——两套配置 |
| 换评测集 | 让出题人重新出「库里没有」的题 |
| 限制检索来源 | 把 FAQ 类文档标注为 `no-eval`，评测检索器过滤掉 |

---

## 七、Canary 与时间切分：流程约束比检测更可靠

### 7.1 Canary 字符串

在一份评测集里插入几个**永远不会自然出现**的标记串：

```
CANARY-9f3c2a7b-eval-2026-12
```

然后，如果你在微调数据/预训练语料里检测到这个串，就说明评测集泄漏了。**做法**：

1. 生成 GUID 级 canary，写进评测集每条样本的隐藏字段（或作为无害后缀）；
2. 在语料侧用一次 `grep -F`（亿级规模用内存哈希）；
3. 命中即告警。

局限：只能发现「直接把评测集放进了语料」，改写了就抓不到；但它成本近零，是**最便宜的一道保险**。

### 7.2 时间切分

如果评测集是「2026-06 之后的新知识」，就只在这个时间点之后的数据上评测；模型训练截止 2025-12，理论上不可能见过。**但注意**：模型可能通过检索/工具看到当前网页，所以 RAG/工具评测里要关网或限制检索范围。

---

## 八、Java 工程化：把去污染做成 CI 门禁

### 8.1 数据流向约束

| 约束 | 实现 |
|---|---|
| 评测集不进公开仓库 | 私有 repo / 对象存储 + KMS，CI 用临时 token |
| 评测集不进 prompt 版本库 | prompt 只放模板，不放样本 |
| 评测集不进日志 | 评测请求的 `prompt`/`completion` 打码或只留 hash |
| 训练数据构建时自动扫描 | 构建流水线里跑 `Decontaminator`，命中则 fail |

### 8.2 一个 CI 检查的例子

```java
@SpringBootTest
class EvalSetContaminationTest {

    @Test
    void evalSetMustNotOverlapTrainingCorpus() {
        List<EvalItem> eval = evalRepo.load("golden-v3");
        MinHashLsh lsh = new MinHashLsh(32, 5, 42L);
        LshIndex index = new LshIndex(lsh);
        try (Stream<CorpusDoc> docs = corpusRepo.stream("sft-2026-12")) {
            docs.parallel().forEach(d ->
                    index.add(d.id(), lsh.signature(d.text(), 13)));
        }

        List<String> leaked = new ArrayList<>();
        for (EvalItem item : eval) {
            long[] sig = lsh.signature(item.text(), 13);
            for (String cid : index.candidates(sig)) {
                if (jaccard(shingles(item.text(), 13), shingles(corpusRepo.text(cid), 13)) >= 0.7) {
                    leaked.add(item.id() + " <- " + cid);
                    break;
                }
            }
        }

        double rate = leaked.size() / (double) eval.size();
        System.out.printf("contamination rate = %.2f%% (%d/%d)%n", rate * 100, leaked.size(), eval.size());
        assertTrue(rate < 0.02, "评测集污染率超过 2%: " + leaked);
    }
}
```

注意两个工程细节：

- **指纹（fingerprint）**：把评测集内容算 `SHA-256`，写进 CI 报告。这样你能证明「跑的是 v3，不是被人改过的 v3」；
- **构建缓存**：CI 缓存里可能存了上一版评测集；加 `--no-cache` 或给缓存 key 带上 fingerprint，避免"缓存即泄漏"。

### 8.3 报告格式（建议）

```json
{
  "eval_set": "golden-v3",
  "fingerprint": "sha256:9f3c...",
  "n_items": 212,
  "internal_duplicates": 11,
  "n_gram_hits": 7,
  "minhash_hits": 9,
  "contamination_rate": 0.042,
  "score_all": 0.89,
  "score_clean": 0.81,
  "delta": 0.08,
  "rag_answer_in_corpus_rate": 0.16,
  "canary_found": false
}
```

**`delta` 是给老板看的那个数**：0.08 意味着「如果不做去污染，我们会高估 8 个百分点」。

---

## 九、面试追问

**Q1：怎么判断模型是不是「背过」评测集？**
三条路：① 换私有/新时间的数据看分数是否崩塌；② 做扰动（改数字、改名字）看是否仍答对——改一个数字就错说明是模式匹配/记忆，不是推理；③ canary 检查数据流向。公开榜单分数异常高本身也是信号。

**Q2：MinHash 为什么能估计 Jaccard？**
k 个随机 min-hash 下两个集合最小值相同的概率等于 Jaccard 相似度（min-wise independence）。签名对应位置相等的比例就是估计值，k 越大方差越小（误差 ~1/√k）。

**Q3：LSH 的 b 和 r 怎么选？**
`1-(1-J^r)^b` 决定召回曲线。阈值约 `(1/b)^(1/r)`。想要高召回（宁可错杀）用大 b、小 r；想要低误报用大 r。通常先定阈值再解 b、r。

**Q4：为什么不能只用 Embedding 相似度做去污染？**
语义相似度高不一定是同一题（同主题不同问法很常见），而且 embedding 模型本身可能见过评测集。Embedding 适合做「人工复核的候选排序」，不适合做唯一的判定器。

**Q5：去污染会不会把评测集删到太小？**
所以建议「标记不删」+ 报告里同时给「全量分」和「干净子集分」。另外评测集本身要有冗余（比如 500 条起点），删掉 5% 仍可用。

**Q6：RAG 的污染和普通污染有什么不同？**
答案在检索语料里，而不是在模型参数里。检测要用「答案」去查语料（不是用问题），处理方式可以是删文档、加过滤、或把评测配置改成不含答案的语料。

**Q7：时间切分就能保证没污染吗？**
不能。模型可能通过检索工具/网页看到新数据，训练数据也可能被标注者泄漏（人工标注时看到过答案）。时间切分降低概率，不消除。

**Q8：CI 门禁怎么做才不误伤？**
阈值用标注集校准，命中先告警（warn）再阻断（fail）；每个命中给出 `evalItemId + corpusDocId + jaccard`，让人能抽查；给白名单机制（已知的合理重复，比如同一道题的两种语言版本）。

---

## 十、小结

- 评测污染有四类：预训练、微调、prompt、RAG 语料；对策不同，不能只查一处；
- 工程上以 **n-gram 精确匹配 + MinHash/LSH 近似匹配** 为主，Embedding 只做候选排序；
- MinHash 的签名相等比例 ≈ Jaccard，LSH 用 band 做召回，**候选必须再做精确 Jaccard 复核**；
- 阈值要校准，不要拍脑袋；报告里一定要有「去污染前后分数差」；
- RAG 用「答案」查语料，必要时做「删掉文档看分数掉多少」的可删性测试；
- canary 与时间切分是流程保险，成本极低；
- 把去污染放进 CI，并给评测集打指纹，才能防止「今天测的和昨天测的不是同一套题」。

评测集的可信度，和模型的效果一样重要。一个被污染的 89 分，比一个干净的 72 分危险得多——因为它会让你在错误的方向上继续投入。
