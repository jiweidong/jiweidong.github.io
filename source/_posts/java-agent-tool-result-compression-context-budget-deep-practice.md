---
title: 【Java AI】Agent 工具结果压缩与上下文预算分配深度实战：把 80% 的窗口留给真正有用的信息
date: 2026-12-03 08:30:00
tags:
  - Java
  - AI
  - Agent
  - Spring AI
  - 上下文工程
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】Agent 工具结果压缩与上下文预算分配深度实战

## 前言

Agent 跑着跑着就「变笨」，最常见的原因不是模型不行，而是**上下文被工具返回值塞满了**。

一个典型现场：用户问「帮我分析下昨天订单为什么跌」，Agent 调用订单查询工具，工具很老实地返回了 2000 条明细 JSON，单条 400 字节 —— 800KB，约 20 万 token。模型窗口 128K，直接爆掉；就算没爆，真正有用的信息也被淹没了。

这篇文章讲两件事：

1. **工具结果怎么压**：不是简单截断，而是分层压缩，并且保证可溯源；
2. **上下文预算怎么分**：在系统提示、历史、检索、工具结果、输出之间做分配，超预算时按优先级降级。

站内已有 `java-rag-parent-child-chunk-sentence-window-deep-practice`（讲 RAG 侧的上下文预算）、`java-agent-tool-result-contract-versioning-deep-practice`（讲工具结果契约版本），本文专攻**运行时压缩与预算调度**。

## 一、先算清楚窗口去哪了

设模型上下文窗口为 `W`，一次调用的 token 分布：

```
W = S + T + H + R + O
S: 系统提示 + 工具定义（schema）
T: 工具结果（本轮 + 历史轮）
H: 对话历史
R: 检索注入（RAG / 记忆）
O: 输出预留（max_tokens）
```

一个真实的 128K 窗口分配：

| 部分 | 预算 | 说明 |
|---|---|---|
| 系统提示 + 工具定义 | 4K | 工具多时 schema 很占地方 |
| 输出预留 | 8K | 必须留，否则生成被截断 |
| 对话历史 | 20K | 最近 10 轮 |
| 检索/记忆 | 30K | topK × chunk |
| **工具结果** | **66K** | 实际经常超 |

注意：**工具结果是唯一「不可预测」的部分**。历史、检索、输出都能提前规划，工具返回多少完全取决于外部系统。所以预算管理必须做成**运行时动态调度**。

## 二、工具结果的五种膨胀形态

| 形态 | 典型场景 | 单次大小 | 有效信息占比 |
|---|---|---|---|
| 全量列表 | 订单/日志/用户列表 API | 100KB~2MB | <5% |
| 长文本字段 | 商品描述、邮件正文、HTML | 10~500KB | 10~30% |
| 冗余结构 | 嵌套 JSON、重复 key、null 字段 | 2~10× | 20% |
| 堆栈/日志 | 报错排查工具 | 50KB~5MB | <2% |
| 二进制/base64 | 图片、PDF、附件 | 数百 KB~数 MB | 取决于模型 |

先做一件事：**给每个工具加返回大小埋点**。没有数据，压缩策略就是拍脑袋。

```java
Timer.builder("tool.result.bytes")
     .tag("tool", toolName)
     .publishPercentileHistogram()
     .register(registry)
     .record(bytes);
```

## 三、五层压缩策略

从便宜到贵，依次尝试：

### L0：结构化裁剪（规则，零成本）

- 字段白名单：只保留模型决策需要的字段；
- 投影：列表只返回 `id + 关键字段`，详情让模型再查；
- 去掉 `null`、空数组、调试字段、`_links`、`requestId`；
- 数字/时间统一格式，避免重复的单位字符串。

```java
static final Set<String> KEEP = Set.of("orderId", "status", "amount", "createdAt");

JsonNode prune(JsonNode node) {
    ObjectNode out = Json.createObjectNode();
    KEEP.forEach(k -> { if (node.has(k)) out.set(k, node.get(k)); });
    return out;
}
```

L0 通常能砍掉 50%~80%，而且**不丢语义**，应该作为默认动作。

### L1：语义摘要（小模型，低成本）

对长文本（邮件、工单、网页）用便宜模型做摘要，但**必须保留实体、数字、ID、否定词**。摘要 prompt 要明确：

```
把下面的内容压缩到 200 字以内，必须保留：
1) 所有人名/公司名/单号；2) 所有金额、日期、比例；3) 否定与限制条件；
4) 如果内容为空或无相关信息，输出 NO_RELEVANT_INFO。
不要推测，不要补充原文没有的信息。
```

摘要的 token 成本要用便宜模型（如小参数模型），并且**按内容哈希缓存**，同一份文档只摘一次。

### L2：引用化（大对象外置）

超过阈值（比如 8KB）的结果不直接进上下文，而是：

1. 存到对象存储 / Redis，生成 `handle`；
2. 上下文只放 `handle + 摘要 + 字段清单`；
3. 给模型一个 `fetch_tool_result(handle, path)` 工具，按需取片段。

这样上下文从「全量数据」变成「目录 + 指针」，模型需要细节时再取。**这是最有效的降本手段**，但要求工具体系支持二次读取。

### L3：分页与游标

列表类工具默认返回 `pageSize=20 + nextCursor`，而不是一次全量。prompt 里明确告诉模型「如果还需要更多，用 cursor 继续取」。

很多团队怕模型不会翻页，其实只要在工具描述里写清楚，模型翻页的成功率很高。

### L4：去重与合并

同一个工具在一轮里被调用多次（比如按不同条件查了 5 次），结果可以：

- 按主键去重；
- 合并成一张表；
- 只保留「差异部分」。

## 四、什么不能压

压缩的第一原则是**可逆 + 保真**。以下内容压缩时必须原样保留：

| 类型 | 原因 |
|---|---|
| 金额、数量、比例 | 差一位就是事故 |
| ID、单号、时间戳 | 后续工具调用要用 |
| 否定词、限制条件 | 「不支持退款」压成「支持退款」是灾难 |
| 单位、币种、时区 | 歧义来源 |
| 错误码、HTTP 状态 | 决定重试策略 |

所以摘要 prompt 里要有「禁止改写数字与否定」的硬约束，并且在评测集里专门构造这类样本。

## 五、Java 实现：可插拔的压缩器

### 5.1 压缩器接口

```java
public interface ToolResultCompressor {
    /** 是否能处理该工具的结果 */
    boolean supports(String toolName, String rawResult);

    /** 压缩；必须保证 compress 后的关键信息可被 extract 还原 */
    CompressedResult compress(String toolName, String rawResult, int tokenBudget);
}

public record CompressedResult(
        String content,        // 进上下文的内容
        String handle,         // 外置存储句柄，可为 null
        int originalTokens,
        int compressedTokens,
        boolean truncated      // 是否发生不可逆截断
) {}
```

### 5.2 预算分配器（water-filling）

核心思想：**先保底，再按优先级分配剩余预算**。

```java
public final class ContextBudgetAllocator {

    private final TokenEstimator estimator;

    public Map<String, Integer> allocate(int window, int reservedOutput,
                                         Map<String, Segment> segments) {
        int available = window - reservedOutput;
        Map<String, Integer> result = new HashMap<>();

        // 1) 固定保底
        int used = 0;
        for (var e : segments.entrySet()) {
            int min = Math.min(e.getValue().minTokens(), e.getValue().desiredTokens());
            result.put(e.getKey(), min);
            used += min;
        }
        if (used > available) {
            throw new IllegalStateException("minimum budget exceeds window");
        }

        // 2) 剩余按权重分配（water-filling）
        int remaining = available - used;
        List<Map.Entry<String, Segment>> growable = segments.entrySet().stream()
                .filter(e -> e.getValue().desiredTokens() > result.get(e.getKey()))
                .sorted(Comparator.comparingInt(
                        (Map.Entry<String, Segment> e) -> e.getValue().priority()).reversed())
                .toList();

        for (var e : growable) {
            if (remaining <= 0) break;
            int want = e.getValue().desiredTokens() - result.get(e.getKey());
            int give = Math.min(want, remaining);
            result.merge(e.getKey(), give, Integer::sum);
            remaining -= give;
        }
        return result;
    }

    public record Segment(int minTokens, int desiredTokens, int priority) {}
}
```

调用侧：

```java
var budgets = allocator.allocate(
    128_000, 8_000,
    Map.of(
        "system",  new Segment(2_000, 4_000, 100),
        "history", new Segment(4_000, 20_000, 60),
        "rag",     new Segment(4_000, 30_000, 70),
        "tool",    new Segment(8_000, 60_000, 80)
    ));
```

超预算时的降级顺序（从后往前砍）：

1. 工具结果：先 L0，再 L1，再 L2 外置；
2. 检索：减少 topK、提高相似度阈值；
3. 历史：保留最近 N 轮 + 摘要；
4. 系统提示：压缩示例，保留规则；
5. 仍然超 → 拒绝并告知用户「信息量过大，请缩小范围」。

### 5.3 Spring AI 落地：装饰 ToolCallback

Spring AI 的 `ToolCallback` 是工具执行的入口，可以直接装饰：

```java
public class CompressingToolCallback implements ToolCallback {

    private final ToolCallback delegate;
    private final ToolResultCompressor compressor;
    private final ContextBudget budget;
    private final MeterRegistry registry;

    @Override
    public String call(String toolInput) {
        return call(toolInput, null);
    }

    @Override
    public String call(String toolInput, ToolContext toolContext) {
        long start = System.nanoTime();
        String raw = delegate.call(toolInput, toolContext);
        int rawTokens = TokenEstimator.estimate(raw);

        int allowed = budget.toolResultBudget(toolContext);
        CompressedResult compressed = compressor.compress(
                delegate.getToolDefinition().name(), raw, allowed);

        registry.timer("tool.compress.duration").record(System.nanoTime() - start, NANOSECONDS);
        registry.summary("tool.compress.ratio")
                .record((double) compressed.compressedTokens() / Math.max(1, rawTokens));

        return compressed.content();
    }

    @Override
    public ToolDefinition getToolDefinition() {
        return delegate.getToolDefinition();
    }
}
```

注册时包一层：

```java
@Bean
ToolCallbackProvider compressingProvider(List<ToolCallback> callbacks,
                                         ToolResultCompressor compressor,
                                         ContextBudget budget,
                                         MeterRegistry registry) {
    return () -> callbacks.stream()
            .map(cb -> new CompressingToolCallback(cb, compressor, budget, registry))
            .toArray(ToolCallback[]::new);
}
```

注意：`ToolCallback` 还有 `getToolMetadata()` 等方法，装饰器要全部委托，否则 Spring AI 内部会 NPE。**升级 Spring AI 版本时，接口新增方法会导致编译失败——这其实是好事，逼你处理。**

### 5.4 Token 估算

精确 token 用 jtokkit（OpenAI 系）或各家的 tokenizer；不想引依赖可以用近似：

```java
public final class TokenEstimator {
    // 中文约 1 字 ≈ 1 token；英文约 4 字符 ≈ 1 token
    public static int estimate(String text) {
        if (text == null || text.isEmpty()) return 0;
        int cjk = 0, other = 0;
        for (int i = 0; i < text.length(); i++) {
            if (Character.UnicodeScript.of(text.charAt(i)) == Character.UnicodeScript.HAN) cjk++;
            else other++;
        }
        return cjk + other / 4 + 1;
    }
}
```

近似值用于预算足够，**计费用真实 tokenizer**，两者不要混。

## 六、评测：压缩有没有把答案压没

| 指标 | 定义 | 目标 |
|---|---|---|
| 压缩率 | compressed / original tokens | 20%~40% |
| 关键信息保留率 | golden 集里数字/ID/否定词仍在的比例 | ≥ 98% |
| 任务成功率 | 压缩前后端到端对比 | 下降 ≤ 2% |
| 成本 | 每成功任务 token 成本 | 下降 ≥ 50% |
| 延迟 | 压缩耗时 P99 | ≤ 100ms（规则层） |
| 溯源率 | 引用能定位到原始结果的比例 | 100% |

评测集的构造方式：从真实工具调用日志里采样 100~200 条，人工标注「回答这个问题必须保留哪些字段」，然后自动比对压缩前后这些字段是否还在。

一个反直觉的结论：**压缩率不是越高越好**。把 20 万 token 压到 2 千，任务成功率往往掉 10 个点以上；压到 2 万（10%）通常几乎无损。

## 七、七个生产踩坑

1. **摘要丢否定**：「不支持仅退款」被压成「支持退款」，直接造成资损口径错误；
2. **截断 JSON 导致解析失败**：工具结果被硬截断后不是合法 JSON，下游 `BeanOutputConverter` 直接抛异常；
3. **缓存 key 没带租户**：A 租户的摘要被 B 租户命中，数据泄漏；
4. **外置存储没有 TTL**：handle 越积越多，存储成本反超 token 成本；
5. **压缩本身很贵**：用大模型摘要 20 万 token，成本比直接调用还高。规则优先，小模型兜底；
6. **流式工具结果无法压缩**：流式返回时没有完整结果，只能边收边判断，通常要先落盘再压；
7. **压缩后引用错位**：摘要里保留的「第 3 条」在原文里不是第 3 条，引用编号必须重排。

## 八、面试追问

**Q1：为什么不在 prompt 里让模型「自己忽略无关信息」？**
因为 token 已经花掉了。上下文窗口和计费按输入 token 算，模型忽不忽略都不省钱，而且长上下文本身会降低注意力（Lost in the Middle）。

**Q2：工具结果压缩和 RAG 的 chunk 压缩有什么区别？**
RAG 压缩是「检索前/后筛选文档片段」，工具结果是「外部系统返回值」。前者可以预计算，后者必须运行时处理，且要保证可溯源与可重放。

**Q3：摘要会不会引入幻觉？**
会。所以摘要 prompt 要禁止推测，并且评测集里专门放「原文没有的信息」样本，检查摘要是否编造。关键数字建议用抽取式（正则/结构化字段）而不是生成式。

**Q4：预算分配为什么用 water-filling 而不是固定比例？**
固定比例在工具结果很小的时候浪费预算，在工具结果很大时又不够。water-filling 先保底再按优先级吃剩余，能适应不同轮次的波动。

**Q5：如何保证压缩后可回查？**
每个压缩结果带 `handle + 原始内容的 hash + 字段路径`，需要细节时用工具按 handle 取。审计日志里同时记录原始 token 数与压缩后 token 数。

## 九、总结

- 上下文爆炸的主因是工具结果，不是对话历史；
- 压缩分五层：裁剪 → 摘要 → 外置 → 分页 → 去重，规则优先；
- 数字、ID、否定词、单位不能压，压缩必须可溯源；
- 预算是运行时动态分配，超了就按「工具 → 检索 → 历史 → 系统」顺序降级；
- Java 侧用 `ToolCallback` 装饰器 + 预算分配器落地，指标盯压缩率、保留率、成功率、成本。

把「工具结果」当成一等公民来治理，Agent 的稳定性和成本都会下一个台阶。
