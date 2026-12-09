---
title: 【系统设计】AI 写作平台架构设计：长文规划、一致性维护与编辑回环
date: 2026-12-09 08:00:00
tags:
  - AI
  - 系统设计
  - Agent
  - 长文生成
categories:
  - AI 工程
author: 东哥
---

# 【系统设计】AI 写作平台架构设计

## 前言

"让模型写一篇 8000 字的行业分析"——这句话听起来和"让模型回答一个问题"是同一类需求，实际上差了三个数量级。

单轮问答的失败模式是"答错"，可以容忍；长文写作的失败模式是**结构崩、前后矛盾、越写越空、改一处坏三处**，而且用户会真的拿去发。这决定了 AI 写作平台不能是"一个 prompt + 一个输入框"，它必须是一套**带状态、带一致性约束、带编辑回环**的系统。

这篇按系统设计面试的节奏走：需求 → 分层架构 → 核心难点（长文规划、一致性、编辑回环）→ 数据模型 → 成本与评测 → 故障模式。

## 一、需求拆解与边界

先明确"写作"到底包含哪些动作：

| 动作 | 输入 | 输出 | 难点 |
|---|---|---|---|
| 一键成文 | 主题 + 要求 | 全文 | 结构、长度、稳定性 |
| 大纲生成 | 主题 | 章节树 | 覆盖度、层级合理 |
| 逐节扩写 | 大纲节点 | 段落 | 与全局一致 |
| 局部改写 | 选区 + 指令 | 新选区 | 不破坏上下文 |
| 续写 | 光标前文 | 后续内容 | 衔接、不复读 |
| 审校 | 全文 | 批注列表 | 事实、逻辑、风格 |
| 多语言 | 全文 | 译文 | 术语一致 |

**关键边界**：

- 不做"通用聊天"。写作是**任务型**的，需要任务状态、可中断、可回滚。
- 不做"一次生成完美稿"。真实用户是**反复编辑**的，系统的核心价值在第二轮、第三轮。

## 二、分层架构

```
┌──────────────────────────────────────────────┐
│ 接入层：Web / 插件 / OpenAPI / 协作编辑（OT/CRDT）│
├──────────────────────────────────────────────┤
│ 编排层：任务编排（Planner-Writer-Reviewer）      │
│        · 大纲 DAG  · 章节状态机 · 预算守卫        │
├──────────────────────────────────────────────┤
│ 能力层：生成 / 改写 / 审校 / 翻译 / 检索 / 引用   │
├──────────────────────────────────────────────┤
│ 知识层：素材库 · 事实库 · 术语表 · 风格档 · 模板   │
├──────────────────────────────────────────────┤
│ 模型层：多模型路由 · 缓存 · 限流 · 降级          │
├──────────────────────────────────────────────┤
│ 治理层：审核 · 版本 · 成本账本 · 评测 · 审计      │
└──────────────────────────────────────────────┘
```

和"AI 客服"那类系统的最大区别是：**编排层有强状态**。一次写作任务可能持续几十分钟，跨越几十次模型调用，必须可中断、可续跑、可回滚到任意版本。

## 三、核心难点一：长文规划

### 3.1 为什么"一次生成"必然失败

- 上下文窗口有限：8000 字中文 ≈ 1.2 万 token，加上素材、指令，很容易到 3 万以上。
- 长输出质量衰减：模型在后半段容易重复、空洞、偏离主题。
- 不可控：用户想改第二章，你只能重生成全文。

### 3.2 大纲即 DAG

把文章拆成节点，节点之间可以有依赖（比如"结论"依赖"分析"）：

```java
public record OutlineNode(
    String id,
    String title,
    String goal,                 // 这一节要回答什么问题
    List<String> dependsOn,      // 依赖的其他节点 id
    int targetWords,
    List<String> mustMention,    // 必须覆盖的要点
    List<String> mustAvoid       // 禁止出现的内容（合规/竞品名）
) {}

public record Outline(String thesis, List<OutlineNode> nodes) {}
```

**无环校验**必须有（拓扑排序），否则生成顺序会死锁。

### 3.3 章节生成的状态机

```
PENDING → GENERATING → DRAFT → REVIEWING → REVISING → DONE
                ↓                      ↓
             FAILED(可重试)         REJECTED(需人工)
```

每个节点独立生成，好处：

- 失败只重跑一节，不用全文重来。
- 可以并行（无依赖的节点）。
- 可以按节点计费、按节点限流。

### 3.4 全局一致性靠"故事圣经"

写长文最大的问题是"写着写着忘了设定"。解法是维护一份**全局事实表**（story bible），每节生成时都注入：

```java
public record StoryBible(
    String thesis,                       // 中心论点（一句话）
    Map<String, Entity> entities,        // 人物/公司/产品
    List<Assertion> facts,               // 已确认的事实断言
    Map<String, String> terminology,     // 术语统一（"大模型" vs "LLM"）
    String styleProfile,                 // 风格特征
    String globalSummary                 // 已完成章节的滚动摘要
) {}

public record Entity(String name, Map<String, String> attributes, List<String> aliases) {}

public record Assertion(String statement, String sourceId, double confidence) {}
```

**滚动摘要**：每完成一章，用一次便宜模型调用生成 150 字摘要，追加到 `globalSummary`。生成下一章时注入"中心论点 + 全局摘要 + 本章目标 + 相邻章节摘要"，而不是塞全文。

### 3.5 防止"越写越空"

三个具体手段：

1. **每节必须有 `mustMention` 的具体要点**（数据、案例、对比），否则模型会写套话。
2. **审校阶段检查"信息密度"**：句子数 / 独立断言数，比值过高说明在注水。
3. **禁止"首先/其次/最后"式结构**：写作风格约束里显式列出禁用短语。

## 四、核心难点二：一致性维护

### 4.1 四类不一致

| 类型 | 例子 | 检测方式 |
|---|---|---|
| 事实矛盾 | 第 2 节说"增长 30%"，第 5 节说"下滑" | 断言抽取 + 数值比对 |
| 术语漂移 | 一会儿"召回率"，一会儿"查全率" | 术语表 + 别名词典 |
| 指代错乱 | "该公司"指代不清 | 实体链接 |
| 风格突变 | 前半书面、后半口语 | 风格向量 / 规则 |

### 4.2 断言抽取与比对

```java
public record ExtractedClaim(
    String sectionId,
    String subject,      // 实体
    String predicate,    // 关系/属性
    String object,       // 值（可能带数字）
    String quote,        // 原文片段
    double confidence
) {}
```

流程：

```
每节生成 → 抽取 claims（结构化输出）
        → 与 facts 库比对
        → 冲突则标记，进入 REVISING
```

数值类冲突最容易自动化：

```java
public Optional<Conflict> checkNumeric(ExtractedClaim c, List<Assertion> facts) {
    if (c.object() == null || !c.object().matches("-?\\d+(\\.\\d+)?")) return Optional.empty();
    double v = Double.parseDouble(c.object());
    for (Assertion f : facts) {
        if (f.statement().contains(c.subject()) && f.statement().contains(c.predicate())) {
            double fv = extractNumber(f.statement());
            // 相对误差 > 5% 视为冲突
            if (Math.abs(v - fv) / Math.max(1e-9, Math.abs(fv)) > 0.05) {
                return Optional.of(new Conflict(c, f, "numeric mismatch"));
            }
        }
    }
    return Optional.empty();
}
```

### 4.3 引用与溯源

写作平台必须能回答"这句话的依据是什么"：

```java
public record Reference(
    String id,          // [1] [2]
    String title,
    String url,
    String snippet,     // 引用原文，用于核对
    long retrievedAt
) {}
```

规则：

- 引用编号在**全文范围内唯一**，插入新引用时重新编号（不要在章节内局部编号）。
- 生成时要求模型输出 `[ref:3]` 形式，渲染时替换为 `[3]`。
- **校验**：`ref:3` 必须存在于素材库，且 snippet 与生成内容语义相关（可用 embedding 相似度粗筛）。

这条能挡掉大部分"编造引用"。

## 五、核心难点三：编辑回环

### 5.1 用户不满足于"重新生成"

真实交互是：

```
用户选中第 3 段 → "这段太啰嗦" → 系统只改这段 → 用户不满意 → "再短一点"
```

所以需要三个能力：**选区定位、局部重写、版本管理**。

### 5.2 文档模型：Block 化

不要用"一个大字符串"，用块结构：

```java
public record Document(String docId, List<Block> blocks, int version) {}

public record Block(
    String blockId,
    BlockType type,       // HEADING / PARAGRAPH / LIST / TABLE / CODE
    String text,
    Map<String, String> attrs,
    String sectionId
) {}
```

好处：局部改写只替换一个 block；diff 粒度细；协作编辑（CRDT）友好。

### 5.3 局部改写的 prompt 构造

```java
String prompt = """
    你在修改一篇文章的一个段落。

    【全文中心论点】%s
    【本章目标】%s
    【上一段】%s
    【待修改段落】%s
    【下一段】%s

    【修改指令】%s

    要求：
    1. 只输出修改后的段落，不要任何解释、不要 markdown 代码块。
    2. 保持术语一致：%s
    3. 长度控制在 %d~%d 字。
    4. 不要引入原文没有的新事实。
    """;
```

**"上一段/下一段"必须给**，否则改写后衔接断裂——这是最常见的体验问题。

### 5.4 diff 与版本

```java
public record Revision(
    String revId,
    String docId,
    int version,
    List<BlockChange> changes,
    String author,        // user / ai / ai:rewrite
    long createdAt
) {}

public record BlockChange(String blockId, String before, String after, ChangeType type) {}
```

- 每次 AI 修改生成一个 revision，**不要直接覆盖**。
- 前端用 Myers diff 展示，用户可逐块 accept/reject。
- 支持"回滚到任一版本"——这是用户信任的基础。

### 5.5 批注 → 指令

审校输出批注，批注可以一键转成改写指令：

```java
public record Annotation(
    String id,
    String blockId,
    int startOffset,
    int endOffset,
    String issue,        // "fact" / "clarity" / "style" / "compliance"
    String suggestion,
    Severity severity
) {}
```

`issue=fact` 的批注必须带来源，否则用户不敢点"接受"。

## 六、数据模型

| 表 | 关键字段 | 说明 |
|---|---|---|
| `document` | doc_id, tenant_id, title, status, version | 文档主表 |
| `block` | block_id, doc_id, seq, type, text | 块表，按 seq 排序 |
| `revision` | rev_id, doc_id, version, author, diff | 版本，只追加 |
| `outline_node` | node_id, doc_id, parent_id, goal, status | 大纲树 |
| `generation` | gen_id, doc_id, node_id, model, prompt_hash, tokens_in/out, cost, latency_ms | 每次生成留痕 |
| `assertion` | claim_id, doc_id, subject, predicate, object, source_ref | 事实断言 |
| `reference` | ref_id, doc_id, title, url, snippet | 引用 |
| `annotation` | ann_id, block_id, issue, severity, status | 批注 |

**`generation` 表是关键**：它让"同一篇文档为什么这版比上版好"可归因，也是成本分摊的依据。

## 七、成本模型与预算守卫

一篇 8000 字文章的 token 预算分配（经验值）：

| 阶段 | 占比 | 说明 |
|---|---|---|
| 大纲 + 素材检索 | 5% | 一次性 |
| 章节生成 | 65% | 主体，输入含 story bible |
| 审校 | 12% | 全文 + 分批 |
| 改写/重试 | 15% | 用户交互 |
| 摘要/滚动更新 | 3% | 每章一次 |

预算守卫：

```java
public class BudgetGuard {
    private final long maxTokens;
    private final AtomicLong used = new AtomicLong();

    public void reserve(int estimated) {
        long after = used.addAndGet(estimated);
        if (after > maxTokens) {
            throw new BudgetExceededException(maxTokens, after);
        }
    }
}
```

三个必须做的降本手段：

1. **前缀缓存**：story bible + 风格档在所有章节请求里是相同前缀，命中缓存能省 50%~90% 输入成本。
2. **审校用便宜模型**：事实核对可以用小模型 + 规则，只有"逻辑连贯性"才用大模型。
3. **改写只带邻域**：局部改写送"上一段 + 本段 + 下一段"，不要送全文。

## 八、评测体系

| 层级 | 指标 | 方式 |
|---|---|---|
| 结构 | 大纲覆盖率、章节字数偏差 | 规则 |
| 事实 | 断言准确率、引用覆盖率 | 抽样人工 + 自动比对 |
| 一致 | 术语一致率、数值冲突率 | 规则 + 词典 |
| 风格 | 与 style profile 的相似度 | 分类器 / LLM judge |
| 体验 | 一次采纳率、平均改写轮次 | 埋点 |
| 成本 | 每千字成本、每篇成本 | 账本 |

**最重要的线上指标是"一次采纳率"**：用户生成后不做任何修改直接导出/发布的比例。它比任何离线指标都真实。

离线评测集要分层：

```
领域（科技/金融/医疗）× 体裁（分析/教程/文案）× 长度（短/中/长）
```

每层 20~30 篇，人工标注"必须覆盖的要点"和"禁止出现的内容"，用配对比较（A/B 同一 prompt 两个版本）而不是绝对打分。

## 九、故障模式

| 故障 | 表现 | 处理 |
|---|---|---|
| 章节生成超时 | 单个节点卡住 | 节点级超时 + 重试 + 降级到小模型 |
| 大纲跑偏 | 章节与主题无关 | 大纲生成后强制"覆盖度自检" |
| 事实冲突 | 前后数字不一致 | 断言比对 + 阻断导出 |
| 引用编造 | 链接打不开/内容不符 | 引用校验（存在性 + 相似度） |
| 上下文超限 | 400 报错 | 分层摘要 + 动态裁剪 |
| 成本失控 | 单篇 $5+ | 预算守卫 + 提前拒绝 |
| 模型限流 | 429 | 队列 + 退避 + 多模型路由 |
| 用户误删 | 内容丢失 | 版本不可变 + 回收站 |

## 十、面试追问

**Q1：为什么不直接用一个长 prompt 生成全文？**
三个原因：① 超上下文窗口；② 长输出质量衰减（后半段重复/空洞）；③ 不可局部修改。拆成大纲 DAG + 章节生成，才能做到可控、可重试、可编辑。

**Q2：长文一致性怎么保证？**
维护 story bible（中心论点 + 实体表 + 事实断言 + 术语表 + 滚动摘要），每次生成章节都注入；生成后抽取断言与事实库比对，冲突则进入改写。

**Q3：用户改一段，怎么保证不影响其他段？**
文档按 block 存储，局部改写只替换目标 block；prompt 里带"上一段/下一段"保证衔接；每次修改生成 revision，可回滚。

**Q4：怎么防止模型编造引用？**
引用必须来自素材库，生成时用 `[ref:n]` 占位；输出后校验 `n` 是否存在、snippet 与上下文 embedding 相似度是否达标；不达标就删除该断言或降级为"未证实"。

**Q5：成本怎么控？**
预算分配（大纲 5%/生成 65%/审校 12%/改写 15%）+ 前缀缓存（story bible 复用）+ 分级模型（审校用小模型）+ 邻域改写（不送全文）+ 预算守卫提前拒绝。

**Q6：和 Notion AI / 语雀 AI 这类产品的差异点在哪？**
通用助手是"单点补全"，写作平台的核心是**任务状态与版本**：大纲、章节状态机、断言库、revision、批注闭环。差异不在模型，在编排与数据模型。

**Q7：多人协作怎么写？**
块级 CRDT（Yjs/Automerge）做协同，AI 修改作为一个特殊的"协作者"提交 revision。注意 AI 的输出必须**基于最新版本**，否则会和用户输入打架——用 block 版本号做乐观锁。

## 结语

AI 写作平台的复杂度不在"调模型"，而在三件事：

1. **规划**：大纲 DAG + 章节状态机 + story bible，解决"写不长、写不稳"。
2. **一致**：断言库 + 术语表 + 引用校验，解决"前后矛盾、编造事实"。
3. **编辑**：block 化 + revision + 邻域改写，解决"改一处坏三处"。

把这三件事做扎实，产品才从"玩具"变成"工具"。
