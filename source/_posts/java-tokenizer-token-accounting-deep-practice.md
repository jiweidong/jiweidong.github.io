---
title: 【Java AI】Tokenizer 与 Token 计量深度实战：BPE 原理、中文膨胀、预算分配与 jtokkit 落地
date: 2026-12-08 08:30:00
tags:
  - Java
  - AI
  - Tokenizer
  - LLM
  - 成本治理
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】Tokenizer 与 Token 计量深度实战

## 前言

做 LLM 应用，有一个数字你必须能精确算出来：**这次请求要花多少 token**。

因为它是三件事的共同分母：

- **成本**：输入按 token 计费，输出按 token 计费（且贵 3~5 倍）；
- **上下文**：超了就 400 `context_length_exceeded`，或者被静默截断；
- **延迟**：TTFT 与输入长度正相关，TPOT 与输出长度线性相关。

但绝大多数团队的 token 估算方式是——**用字符数除以 2**。这个近似在英文里勉强能用，在你真正关心的场景里全是错的：

- 一段中文，不同模型算出来的 token 数能差 40%；
- 一段 JSON Schema（工具定义），token 数比正文还多；
- 一串数字 `1234567890`，会被切成 `123` `456` `789` `0`；
- 同一段文本换了个模型版本，token 数变了 15%，你的 prompt cache 全部失效。

这篇从 BPE 的原理讲到 Java 侧落地：

- BPE / byte-level BPE 到底在做什么，为什么 token 不等于"词"；
- 中文、代码、JSON、数字的**膨胀系数**实测表；
- tokenizer 版本漂移为什么会让缓存和评测失真；
- 用 `jtokkit` / DJL 在 Java 里精确计数（含并发与大文本）；
- 一套"预算分配器"：system + tools + 历史 + 检索 + 输出预留怎么分；
- 12 个生产坑（工具定义计费、图片 token、思考预算、缓存前缀必须逐 token 一致）。

> 分工说明：`java-llm-context-window-token-management-deep-practice.md` 讲的是**超长上下文怎么处理**（截断、摘要、压缩），`java-llm-observability-tracing-cost-deep-practice.md` 讲的是**成本观测与账本**。本篇讲最底层的一件事：**token 本身是怎么被切出来的、怎么算准**。

---

## 一、Tokenizer 到底在做什么

### 1.1 从字符到 token

模型不认识字符串，只认识整数 ID。Tokenizer 的工作是把文本映射成 ID 序列：

```
"你好，世界"  →  [57668, 30396, 34885, 10839]   （示意）
```

然后再由 embedding 层把 ID 变成向量。所以 **tokenizer 是模型的"字母表"**，它决定了模型看到的世界粒度。

### 1.2 BPE 算法：从字节开始，反复合并

Byte-Pair Encoding 的训练过程非常朴素：

1. 把所有文本拆成**最小单位**（byte-level BPE 是 256 个字节值）；
2. 统计所有相邻 pair 的出现频率；
3. 把频率最高的 pair 合并成一个新 token，加入词表；
4. 重复 2~3，直到词表达到目标大小（如 100k）。

一个简化例子：

```
语料: low low low low lower lower newest newest newest newest widest widest
初始: l o w _ l o w e r ...
# 第 1 轮: (l,o) 出现最多 → 合并成 lo
# 第 2 轮: (lo,w) 最多 → 合并成 low
# 第 3 轮: (e,r) → er, (w,e) → we ...
```

最终词表里既有单字节，也有 `low`、`er`、`est` 这种高频片段。**编码时按"最长匹配"（合并优先级）贪心切分**。

关键推论：

- **高频词/短语是 1 个 token**：`the`、`function`、`public` 多半是 1 token；
- **低频词被拆成碎片**：生僻字、专业术语、随机 ID 会变成 3~8 个 token；
- **空格通常挂在词首**：`" hello"` 和 `"hello"` 是不同 token；
- **大小写不同**：`Hello` 和 `hello` 可能不同。

### 1.3 byte-level BPE 与中文

GPT-2 之后主流用 **byte-level BPE**：先把文本转成 UTF-8 字节，再在字节上做 BPE。好处是**任何字符都能表示**（不会出现 UNK），坏处是中文这种"3 字节一个字"的文字，在字节层面天然吃亏。

中文的处理取决于词表里有没有足够的中文 merge：

- 词表里中文覆盖好（如 Qwen、GLM 的中文词表）：常见汉字 1 token，双字词 1 token；
- 词表里中文覆盖差（如早期的 cl100k_base）：**一个汉字常被拆成 2~3 个 byte token**。

一个实测（同一段 100 字中文技术描述）：

| Tokenizer | token 数 | 汉字/token |
|---|---|---|
| cl100k_base（GPT-4 系） | 118 | 0.85 |
| o200k_base（GPT-4o 系） | 92 | 1.09 |
| Qwen 系中文词表 | 78 | 1.28 |
| SentencePiece（多语言，32k 词表） | 165 | 0.61 |

**最差和最好差 2 倍**。你用"字符数 / 2"估算中文，可能低估 100%，也可能高估 40%。

---

## 二、膨胀系数实测：哪些内容最"贵"

### 2.1 不同内容类型的 token 密度

用 cl100k_base 实测（每 1000 字符的 token 数）：

| 内容类型 | token/1000 字符 | 说明 |
|---|---|---|
| 英文散文 | 240~280 | 约 4 字符/token |
| 中文散文 | 850~1100 | 约 1 汉字/token |
| 中文技术文档（含术语） | 1000~1300 | 术语被拆碎 |
| Java 代码 | 300~400 | 关键字/符号高频，效率高 |
| JSON（紧凑） | 500~700 | 引号、冒号、逗号各占 token |
| JSON（带缩进） | 700~1000 | **缩进也是 token** |
| Markdown 表格 | 900~1400 | `|` 和空格极不划算 |
| 长数字串 | 400~600 | 每 3 位一个 token |
| Base64 | 700~900 | 随机字符，几乎无法合并 |
| emoji | 3000+（按字符算） | 一个 emoji 常 2~4 token |

### 2.2 三个反直觉的结论

**结论一：Markdown 表格比 CSV 贵 2~3 倍。**

```
| 名称 | 价格 | 库存 |
|------|------|------|
| A    | 10   | 100  |
```

每个 `|`、每组空格都是 token。同样的数据用 CSV：

```
名称,价格,库存
A,10,100
```

token 数能降 50% 以上。**给模型喂表格数据，CSV 通常比 Markdown 表格省一半。**

**结论二：JSON 缩进是纯浪费。**

```json
{
  "name": "A",
  "price": 10
}
```

vs `{"name":"A","price":10}` —— 前者多出的换行和两个空格，每个都是 token。工具定义、few-shot 示例里的 JSON，**永远用紧凑格式**。

**结论三：数字会被按 3 位切分。**

`1234567890` 在 cl100k 里是 `123` `456` `789` `0` 四个 token。所以：

- 大数字（订单号、时间戳、ID）非常贵；
- **不要用数字做 ID 喂给模型**，改成短字符串或哈希前缀；
- 让模型做算术时，数字切分方式会影响准确率（这也是"模型算术差"的部分原因）。

### 2.3 工具定义（tools schema）的 token 账

这是最容易被低估的部分。一个中等复杂度的工具定义：

```json
{
  "name": "query_order",
  "description": "根据订单号查询订单详情，支持按时间范围过滤",
  "parameters": {
    "type": "object",
    "properties": {
      "orderId": {"type": "string", "description": "订单号，18 位"},
      "startTime": {"type": "string", "format": "date-time"},
      "endTime": {"type": "string", "format": "date-time"}
    },
    "required": ["orderId"]
  }
}
```

约 **180~220 token**。10 个工具就是 2000 token，**每一轮对话都要重发一次**。

这就是为什么"工具超过 20~30 个，准确率和成本同时崩"——不是模型笨，是上下文被 schema 占满了。

优化手段（按收益排序）：

1. **按意图过滤工具**（工具检索），别全量塞；
2. **精简 description**，去掉客套话，只留"什么时候用/什么时候别用"；
3. **砍掉冗余字段描述**，`format: date-time` 这种模型能推断的可以省；
4. **紧凑 JSON**，不要缩进。

---

## 三、Tokenizer 版本漂移：最隐蔽的坑

### 3.1 同一段文本，不同版本不同 token 数

OpenAI 从 `cl100k_base`（GPT-4）换到 `o200k_base`（GPT-4o），词表从 10 万扩到 20 万。同一段中文，token 数下降约 20%。

后果：

- **预算估算失真**：你按老模型算的 8000 token，新模型只要 6500，预留过多浪费上下文；
- **prompt cache 全失效**：缓存 key 是 token 序列，tokenizer 一换，前缀完全对不上；
- **评测不可比**：上一版 3.2 分、这一版 3.5 分，可能只是 tokenizer 变了导致截断位置不同。

### 3.2 应对：把 tokenizer 版本纳入配置

```java
public record ModelProfile(
    String modelId,
    String tokenizerId,        // 如 "cl100k_base" / "o200k_base" / "qwen2"
    String tokenizerVersion,   // tokenizer 自身的版本号
    int contextWindow,
    int maxOutputTokens,
    BigDecimal inputPricePerMillion,
    BigDecimal outputPricePerMillion
) {}
```

**规则：预算计算、缓存 key、评测报告都必须带上 `tokenizerVersion`。** 换模型 = 换 tokenizer = 所有历史指标重新基线。

### 3.3 一个真实的翻车

某团队做 RAG，把 `gpt-4` 换成 `gpt-4o`（更便宜更快），上线后发现：

- 成本没降反而涨了 8%；
- 检索片段被截断的比例从 2% 涨到 11%。

原因：他们用**固定的字符数**做片段截断（每片 800 字符），换模型后每个片段 token 数变了，拼 5 个片段就超了 budget，触发截断逻辑把最后一个片段砍掉——而最后一个片段往往是答案所在。

**修法**：截断按 token 算，不按字符算。这一条应该是硬规范。

---

## 四、Java 落地：精确计数

### 4.1 jtokkit（纯 Java，推荐用于 OpenAI 系）

```xml
<dependency>
  <groupId>com.knuddels</groupId>
  <artifactId>jtokkit</artifactId>
  <version>1.1.0</version>
</dependency>
```

```java
public final class TokenCounter {

    private static final EncodingRegistry REGISTRY = Encodings.newLazyEncodingRegistry();

    private final Encoding encoding;

    public TokenCounter(String encodingName) {
        this.encoding = REGISTRY.getEncoding(encodingName);   // "cl100k_base" / "o200k_base"
    }

    public int count(String text) {
        return encoding.countTokens(text);
    }

    public int countMessages(List<ChatMessage> messages) {
        int total = 0;
        for (ChatMessage m : messages) {
            total += 4;                          // 每条消息的固定开销（role/分隔符）
            total += encoding.countTokens(m.role());
            total += encoding.countTokens(m.content());
            if (m.name() != null) total += encoding.countTokens(m.name()) + 1;
        }
        return total + 3;                        // 回复引导
    }
}
```

注意几点：

- `Encodings.newLazyEncodingRegistry()` 是懒加载，第一次 `getEncoding` 会下载/加载词表（几百毫秒），**要在启动时预热**；
- `Encoding` 是**线程安全**的，可以全局单例；
- 每百万次 `countTokens` 的耗时在百毫秒级，QPS 高时建议加 Caffeine 缓存（按文本 hash）。

### 4.2 并发与大文本

```java
private final Cache<String, Integer> cache = Caffeine.newBuilder()
    .maximumSize(100_000)
    .expireAfterAccess(Duration.ofMinutes(10))
    .build();

public int countCached(String text) {
    return cache.get(text, encoding::countTokens);
}
```

超长文本（>100KB，比如整篇文档）不要在主线程同步算，用虚拟线程并行分段再求和（分段边界要在字符边界上切，避免把一个汉字劈成两半导致 token 数偏差）：

```java
public int countLarge(String text) {
    if (text.length() < 20_000) return encoding.countTokens(text);
    List<String> chunks = splitOnCharBoundary(text, 10_000);
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        List<StructuredTaskScope.Subtask<Integer>> tasks = chunks.stream()
            .map(c -> scope.fork(() -> encoding.countTokens(c)))
            .toList();
        scope.join().throwIfFailed();
        return tasks.stream().mapToInt(StructuredTaskScope.Subtask::get).sum();
    } catch (Exception e) {
        throw new IllegalStateException(e);
    }
}
```

**注意**：分段求和的 token 数会略大于整体编码（边界处的 token 被拆开了），误差通常 <1%。预算场景可接受，计费对账场景不能用这个方法。

### 4.3 非 OpenAI 模型怎么办

| 模型 | 方案 |
|---|---|
| Qwen / GLM / DeepSeek | 用 HuggingFace tokenizer（`tokenizer.json`）+ DJL 或 `huggingface-tokenizers` Java binding |
| Anthropic Claude | 官方提供 `count_tokens` API，或本地近似（误差 5%~15%） |
| Gemini | 官方 `countTokens` API |
| 自建模型 | 直接用训练时的 tokenizer（SentencePiece） |

DJL 方式：

```java
try (HuggingFaceTokenizer tokenizer = HuggingFaceTokenizer.newInstance("Qwen/Qwen2.5-7B-Instruct")) {
    long[] ids = tokenizer.encode("你好，世界").toArray();
    int n = ids.length;
}
```

DJL 的 tokenizer 依赖 native 库，容器镜像要带上对应平台的 `.so`，**别在 Alpine（musl）上直接跑 glibc 版本**。

### 4.4 一个统一的 TokenService 接口

```java
public interface TokenService {
    int count(String text);
    int countChat(List<ChatMessage> messages, List<ToolSpec> tools);
    int remainingBudget(String model, int contextWindow, int reservedOutput);
}
```

上层业务只依赖这个接口，底层换 jtokkit / DJL / 远程 API 对业务透明。**这是 LLM 应用里最值得抽象的一层**，因为模型会换、tokenizer 会变，但这个接口不会变。

---

## 五、预算分配器：把 context window 切成块

### 5.1 一个可用的分配模型

假设 context = 128k，输出预留 4k，那么"输入"只有 124k。这 124k 怎么分？

| 区块 | 建议占比 | 说明 |
|---|---|---|
| system prompt | 2%~5% | 固定的角色/规则，越短越好 |
| tools schema | 5%~15% | 超了就做工具检索 |
| 对话历史 | 20%~30% | 超出走摘要压缩 |
| 检索上下文（RAG） | 40%~55% | 核心信息 |
| 用户当前输入 | 2%~5% | |
| 安全余量 | 5% | tokenizer 误差 + 模板拼接 |

```java
public record TokenBudget(int total, int system, int tools, int history,
                          int retrieval, int userInput, int safety) {

    public static TokenBudget forModel(ModelProfile p, int reservedOutput) {
        int input = p.contextWindow() - reservedOutput;
        return new TokenBudget(
            input,
            (int) (input * 0.04),
            (int) (input * 0.12),
            (int) (input * 0.25),
            (int) (input * 0.49),
            (int) (input * 0.05),
            (int) (input * 0.05)
        );
    }

    public void assertNotExceeded(int actual) {
        if (actual > total) {
            throw new TokenBudgetExceededException(actual, total);
        }
    }
}
```

### 5.2 裁剪顺序（重要）

超预算时，**不要从尾部截断**，按这个顺序砍：

1. 先砍低分检索片段（按 rerank 分数）；
2. 再砍最早的对话历史（保留最近 3 轮 + 摘要）；
3. 再砍 tools（按当前意图过滤）；
4. 最后才砍 system（几乎不该砍）；
5. **永远不砍用户当前输入**（砍了就是答非所问）。

### 5.3 输出预算别只留 1k

很多人只留 `max_tokens = 1024`，结果：

- 长回答被截断（`finish_reason = length`），前端显示半句话；
- 推理模型（带 thinking）**思考 token 也算在输出预算里**，1024 可能连思考都没结束。

经验值：

| 场景 | 输出预留 |
|---|---|
| 分类/抽取（短） | 512 |
| 问答/客服 | 2048 |
| 长文写作 | 8192 |
| 推理模型 + 复杂任务 | 16384~32768（含 thinking） |

---

## 六、12 个生产坑

1. **工具定义也计费**。每轮都重发 tools schema，10 个工具 = 每轮 2000 token 白花。
2. **系统消息有多条**。有的 API 把多条 system 合并计费，有的不允许，算预算要按实际发送的结构算。
3. **图片另算**。OpenAI 系按 tile 计费（低清固定 85 token，高清按 512×512 分块），不是按字节。
4. **思考 token 计入输出**。`max_tokens` / `max_completion_tokens` 的语义在不同厂商不同，要按厂商文档设。
5. **流式默认不返回 usage**。OpenAI 需 `stream_options: {"include_usage": true}`，否则你只能估算。
6. **prompt cache 命中要求前缀逐 token 一致**。你改了 system 里一个空格，缓存就 miss。
7. **缓存 key 用字符串 hash 不够**。要用"模型 + tokenizer 版本 + token 序列 hash"，否则换模型会误命中。
8. **特殊 token 会被用户注入**。用户输入里出现 `<|im_end|>` 这类字符串，某些实现会被当成控制符。要在编码前做转义或过滤。
9. **tokenizer 与模型不匹配**。用 cl100k 给 Qwen 算 token，误差可能 30%+，预算全错。
10. **截断按字符不按 token**。中文场景下这是最常见的超限原因。
11. **`content` 为 null 的 assistant 消息**（纯 tool_calls）也要算 4 token 开销，别漏。
12. **多语言混排**。中英混排的 token 密度不是两者平均，实测常常更差（语言切换处切分变碎）。

---

## 七、监控与对账

### 7.1 三个必看指标

```java
// 1. 估算 vs 实际偏差（每周看）
double errorRate = Math.abs(estimated - actual) / (double) actual;

// 2. 上下文利用率（输入 token / 可用输入预算）
double utilization = inputTokens / (double) budget.total();

// 3. 因超限被截断的比例
double truncationRate = truncatedRequests / totalRequests;
```

阈值建议：偏差 > 5% 说明 tokenizer 不匹配；利用率长期 < 30% 说明预算给多了（浪费上下文，也可能是检索没做好）；截断率 > 1% 就要查。

### 7.2 按租户/接口的 token 分布

不要只看总量。按租户看 P99 输入 token，能发现"某个客户总是传超长文档"；按接口看，能发现"某个接口的 tools schema 特别肥"。

---

## 八、面试追问

**Q1：一个汉字大概几个 token？**

没有固定答案，取决于 tokenizer。cl100k_base 约 1.2 token/汉字（常见字 1 个，生僻字 2~3 个），o200k_base 约 0.9，中文优化词表（Qwen 系）约 0.8。回答时一定要加"取决于模型词表"，这是区分背题和实操的关键。

**Q2：为什么 GPT 做算术不擅长？**

一部分原因是 tokenizer：数字被按 3 位切分，`1234567` 变成 `123` `456` `7`，模型看到的不是"一百二十三万四千五百六十七"，而是三个无意义片段。这也是为什么让模型"一步步算"有效——它把数字拆成可对齐的位。

**Q3：怎么降低 token 成本？**

四条路：① 减少输入（工具过滤、检索精排、紧凑 JSON、去掉 Markdown 表格）；② 减少输出（结构化输出、限制长度、用更小的模型）；③ 提高缓存命中（前缀稳定、system 不动、按 token 前缀组织上下文）；④ 批处理（离线场景用 Batch API，通常五折）。

**Q4：prompt cache 为什么老是命中不了？**

三个原因：前缀有动态内容（时间戳、用户 ID、随机 ID 放在最前面）；tokenizer 换了；上下文顺序不稳定（检索结果顺序随机）。**缓存友好的上下文 = 稳定前缀 + 变化内容放最后**。

**Q5：流式场景怎么算成本？**

两个来源：输入 token 在发送前就能精确算；输出 token 靠流式返回的 usage（需要显式开启），如果不支持，就只能按 chunk 数估算，误差较大。工程上建议**预扣 + 结算**：请求前按估算预扣配额，响应后按实际 usage 修正。

---

## 九、速查表

| 需求 | 做法 |
|---|---|
| 精确算 OpenAI 系 token | jtokkit + `Encodings.newLazyEncodingRegistry()` |
| 算国产模型 token | DJL HuggingFaceTokenizer，注意 native 库与镜像 |
| 节约输入 token | 紧凑 JSON、CSV 替代表格、工具过滤、去掉缩进 |
| 防超限 | 按 token 截断，预留 5% 安全余量 |
| 缓存命中 | 稳定前缀、动态内容后置、tokenizer 版本固定 |
| 成本对账 | 估算 vs 实际偏差监控，>5% 报警 |

**一句话**：token 不是字符，也不是词，它是**模型词表里的一个片段**。你对它的切分方式理解到什么程度，你的成本、上下文和延迟控制就到什么程度。
