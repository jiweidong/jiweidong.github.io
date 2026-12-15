---
title: 【Java AI】Agent 失败复盘与知识沉淀深度实战：从失败轨迹到可复用经验卡
date: 2026-12-15 08:00:00
tags:
  - Java
  - AI
  - Agent
  - 知识库
  - 复盘
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】Agent 失败复盘与知识沉淀深度实战：从失败轨迹到可复用经验卡

## 前言

Agent 上线第一周，你会看到一个非常反常识的现象：**同一个错误，换个用户、换个时间，它能一模一样地再犯一次**。

比如「查订单金额时先调了 `getOrder`，发现金额字段为空，又调了一次同样参数的 `getOrder`」，或者「用户说『上个季度』被理解成本季度」。这些都不是模型知识的缺失，而是**任务级操作经验**的缺失。模型预训练里没有「你们公司 `getOrder` 在退款单上返回空」这种事实。

把这类失败变成可检索的知识，就是 Agent 的「事故复盘写回」。它和 memory 是两种东西，先划清边界：

| 资产 | 作用域 | 内容 | 生命周期 |
| --- | --- | --- | --- |
| 会话记忆（ChatMemory） | 单会话 | 用户说过什么 | 小时级 |
| 结构化事实记忆 | 单用户/租户 | 偏好、画像、已确认事实 | 周~月 |
| 文档知识库（RAG） | 组织 | 产品文档、SOP、FAQ | 长，人工维护 |
| **经验卡（本篇）** | 组织 + 工具/场景 | **失败原因、错误动作、修复动作、验证方式** | 中，自动衰减 |
| 提示词/系统规则 | 组织 | 稳定约束 | 长，人工评审 |

经验卡的特点：**来源是 agent 自己的失败轨迹，格式是「症状 → 根因 → 修复 → 验证」，目标是下次不犯**。

## 一、数据模型：先有轨迹，才有复盘

没有轨迹就没有证据，没有证据的复盘就是模型编故事。

```java
public record ToolCall(String name, String argsJson, String resultDigest,
                       boolean success, long costTokens) {}

public record RunTrace(
        String runId, String tenantId, String userId,
        String modelSnapshot, String promptVersion,
        String outcome,            // SUCCESS / PARTIAL / FAILED / USER_ABORT
        String errorClass,         // 见下节失败分类
        List<Step> steps,          // 每步: 模型输出 / 工具调用 / 观察
        String userGoal,
        String finalAnswer,
        int totalTokens, long latencyMs) {}
```

采集要解决三件事：

1. **采样**：不是每次失败都要生成经验卡。全量存 trace（冷存储），但只对「高频错误类 + 有明确修复」的失败进入复盘流水线，比如按 `errorClass` 每小时取 Top N 聚类。
2. **脱敏**：手机号、地址、订单号、token 在入库前就要哈希或删除；复用审计篇的做法（逐 chunk 正则 + 字段白名单 + 信封加密），不要指望事后清理。
3. **关联**：至少要有 `modelSnapshot` 和 `promptVersion`。否则你会得出「同一个 prompt 有时好有时坏」的伪结论 —— 其实是模型版本变了。

## 二、失败分类：复盘的输入必须是结构化的

先定义 **errorClass**，让「同类失败」可以聚合：

| errorClass | 含义 | 典型修复 |
| --- | --- | --- |
| `TOOL_ARGS_INVALID` | 参数 schema/枚举/格式错 | 加 schema 描述、加参数校验提示 |
| `TOOL_SELECTION_WRONG` | 选错工具 | 补 `whenNotToUse`、调整工具描述 |
| `EMPTY_RESULT_MISHANDLED` | 空结果当成功/重复调用 | 加空结果处理规则 |
| `INTENT_AMBIGUOUS` | 指代、时间、多意图 | 增加澄清前置、补改写规则 |
| `POLICY_BLOCKED` | 权限/风控拦截 | 走审批或换工具 |
| `LOOP_OR_BUDGET` | 步数/token 超限 | 调整预算、拆分任务 |
| `OUTPUT_FORMAT` | 结构化输出解析失败 | 修 schema、加重试 |
| `TOOL_OUTAGE` | 下游不可用 | 降级链，不属于知识问题 |

只有前五类是「经验卡」该管的；`TOOL_OUTAGE` 记到运维，不要污染知识库。

## 三、流水线：从 trace 到一张卡

```text
Trace 采样
   ↓
聚类（fingerprint）
   ↓
LLM 生成复盘草稿（结构化输出）
   ↓
校验器（引用/白名单/权限/成本）
   ↓
人工审批（按风险分级）
   ↓
写入（去重 + upsert + 向量化）
   ↓
检索注入（带阈值与预算）
   ↓
效果回收（命中率 / 注入后成功率 / 复发率）
```

### 3.1 经验卡模型

```java
public record ExperienceCard(
        String cardId,
        String tenantId,
        String fingerprint,       // 去重键
        String title,
        String symptom,           // 用户视角现象
        String preconditions,     // 适用条件，避免过度泛化
        String rootCause,
        String wrongAction,       // 模型当时做了什么
        String fixAction,         // 下次应该做什么（可执行）
        String verification,      // 怎么确认修好了
        List<String> toolScope,   // 适用的工具名
        List<String> evidenceRefs,// traceId#stepIndex，必须有
        String errorClass,
        double confidence,        // 0~1
        Instant createdAt,
        Instant lastVerifiedAt,
        int hitCount,
        int successAfterInjection) {}
```

`evidenceRefs` 是防幻觉的锚点：**每条结论都必须能指回某个 trace 的某个 step**。校验器只要检查「引用存在且该 step 确实包含对应工具调用/错误文本」，就能挡掉相当一部分编造。

`preconditions` 是防止「过度泛化」的关键。比如「退款单查金额为空」如果写成「`getOrder` 不返回金额」，下次普通订单也会绕过它 —— 经验卡就变成了负资产。

### 3.2 指纹与去重

```java
String fingerprint = sha256(
    errorClass + "|" + sorted(toolScope) + "|" +
    normalize(intent) + "|" + rootCauseCategory);
```

- `intent` 用 LLM 归一化成短标签（「退单金额查询」「退款进度」），不要用原始用户句子；
- 近重复用 **simhash(symptom)** 做二次合并（汉明距离 ≤ 3 视为同一张卡）；
- 合并时不是覆盖，而是 **累加证据**：`occurrenceCount++`、`lastSeen=now`、`confidence = f(成功次数, 总次数)`；
- 同一指纹但修复方式冲突 → 建 `variant` 子卡，标记 `conflict`，交给人工裁决。

### 3.3 置信度与时效

```java
// 简化的贝叶斯平滑：成功次数 / 总次数，加先验避免 0 次就 0 分
double conf = (success + 2.0) / (total + 4.0);

// 时间衰减：90 天半衰期，超过 TTL 的卡降权但不删除
double decay = Math.pow(0.5, daysSinceLastVerified / 90.0);
double effective = conf * (0.5 + 0.5 * decay);
```

经验会过期：工具升级、字段改名、业务规则变了，旧卡就是毒。**衰减 + 定期验证 + 人工复核**三件事必须有一件，否则知识库会腐烂成噪音。

## 四、生成复盘：结构化输出 + 严格校验

### 4.1 生成草稿

```java
@Service
public class PostmortemService {
    private final ChatClient client;

    public ExperienceDraft draft(RunTrace trace) {
        return client.prompt()
            .system("""
                你是故障复盘助手。只根据给定轨迹作答，禁止推测轨迹中没有的事实。
                输出必须包含 evidenceRefs（traceId#stepIndex），每条结论都要有引用。
                如果轨迹信息不足以定位根因，返回 rootCause="INSUFFICIENT_EVIDENCE"。
                """)
            .user(u -> u.text("""
                失败类别: {errorClass}
                用户目标: {goal}
                轨迹: {steps}
                """)
                .param("errorClass", trace.errorClass())
                .param("goal", trace.userGoal())
                .param("steps", trace.renderStepsForModel()))
            .call()
            .entity(ExperienceDraft.class);   // Spring AI 会按 JSON Schema 约束输出
    }
}
```

两个设计点：

- **"信息不足以定位根因就返回 INSUFFICIENT_EVIDENCE"**：给模型一条「拒答」出口，比逼它硬编要好得多；这类草稿直接丢弃，不进审批。
- **只喂必要字段**：不要把完整 trace 原样扔进去（token 爆炸、噪声多）。`renderStepsForModel()` 只保留「工具名 + 参数摘要 + 结果摘要 + 错误信息」，并把长结果截断（保留头尾）。

### 4.2 校验器（比 prompt 更可靠）

```java
public class CardVerifier {
    public List<String> verify(ExperienceDraft d, RunTrace t, ToolRegistry tools) {
        List<String> errors = new ArrayList<>();
        if (d.evidenceRefs().isEmpty()) errors.add("NO_EVIDENCE");
        for (String ref : d.evidenceRefs()) {
            if (!t.containsRef(ref)) errors.add("BAD_REF:" + ref);
        }
        for (String tool : d.toolsUsedInFix()) {
            if (!tools.exists(tool)) errors.add("UNKNOWN_TOOL:" + tool);
        }
        if (!d.fixAction().contains("verify") && d.verification().isBlank()) {
            errors.add("NO_VERIFICATION");
        }
        return errors;
    }
}
```

如果条件允许，**最强的一层校验是回放**：用录制好的 SSE 磁带（见《LLM 录制回放》那篇）重跑问题，在注入经验卡后看是否成功。回放通过才允许 `confidence=0.8` 以上，否则只能进「待验证」队列。

### 4.3 人工分级

| 卡片类型 | 审批要求 |
| --- | --- |
| 只影响只读查询/提示措辞 | 自动通过，仅记录 |
| 涉及工具选择与参数 | 1 人复核 |
| 涉及写操作、金额、权限绕过 | 2 人复核 + 回放验证 |
| 与既有卡冲突 | 必须人工裁决 |

审批不是流程官僚，而是**防止错误的「经验」被大规模注入**。一张错的卡被注入 10 万次，比没有卡更糟。

## 五、检索与注入：有阈值，有预算，可回滚

### 5.1 检索

```java
List<ExperienceCard> cards = store.search(
    SearchRequest.builder()
        .query(symptom + "\n" + userGoal)
        .topK(5)
        .similarityThreshold(0.72)                 // 低于阈值宁可不注入
        .filterExpression("tenantId == 't1' && toolScope.contains('getOrder')")
        .build());
```

硬过滤 `tenant` 与 `toolScope` 比纯相似度更重要：**跨租户的经验是数据泄漏，跨工具的经验是误导**。

### 5.2 注入模板

```java
String experience = cards.stream()
    .map(c -> "- 症状: %s\n  条件: %s\n  正确做法: %s\n  验证: %s"
        .formatted(c.symptom(), c.preconditions(), c.fixAction(), c.verification()))
    .collect(joining("\n"));

String system = baseSystem + """

    ## 既往同类失败经验（仅作参考，优先级低于当前用户指令与工具返回）
    %s
    """.formatted(experience);
```

三个硬约束：

1. **预算**：最多 3 张卡、总 token ≤ 300；超出就按 `effectiveConfidence` 截断；
2. **优先级声明**：明确「经验低于当前用户指令与工具实时返回」，否则旧经验会压过实时数据；
3. **可回滚**：注入开关是配置项（可按租户/场景灰度），出问题 1 分钟内关掉。

### 5.3 效果回收

| 指标 | 计算 | 用途 |
| --- | --- | --- |
| 注入后成功率 uplift | (注入组成功 − 对照组成功) / 对照组 | 卡是否有用 |
| 复发率 | 同类 fingerprint 的失败次数 / 万次调用 | 问题是否真被解决 |
| 误注入率 | 注入但被判定无关的比例 | 阈值是否过低 |
| 命中率 | 卡片被检索到的次数 / 该场景调用量 | 覆盖面 |
| 新鲜度 | `now - lastVerifiedAt` 分布 | 是否需要复核 |

**没有对照组就没有结论**。用租户级或流量分桶做 A/B，配合录制回放做离线回归，才能说「这张卡有价值」。

## 六、踩坑清单

1. **把系统故障写成经验卡**：下游 503 不需要「经验」，需要重试与降级；写进来只会让模型学会错误因果。
2. **用原始用户句子当 query**：口语表述多变，检索召回差；先归一化成「意图 + 实体」。
3. **不设 preconditions**：经验泛化到不适用场景，变成新的错误来源。
4. **只增量不合并**：同一个问题 30 张卡，检索时互相稀释。
5. **没有衰减**：半年前的工具行为，今天已经变了。
6. **模型把「修复建议」编成不存在的工具**：校验器必须校验工具白名单。
7. **注入到 system 顶部**：经验被当成最高优先级规则；应放在独立段落并声明优先级。
8. **忽略 `successAfterInjection`**：只有「注入后成功」才算有效证据，`hitCount` 只是曝光量。
9. **跨租户共享**：除非明确做了脱敏与授权，否则就是数据合规事故。

## 七、面试追问

**Q1：这和 RAG 知识库有什么不同？**
RAG 是「人写的文档」，经验卡是「Agent 自己失败产生的结构化操作经验」，粒度更小（一次具体失败）、更新更快、带置信度与证据链，且需要衰减与验证。

**Q2：怎么防止 LLM 编造根因？**
三道防线：证据引用必须可校验、工具/动作必须在白名单、条件允许时用录制回放做端到端验证；都没过的只能进待验证队列。

**Q3：为什么需要 human-in-the-loop？**
错误经验会被规模化注入，影响面远大于单次错误。按风险分级审批，把人工放在「写操作、金额、权限」这类高风险卡片上，其余自动化。

**Q4：怎么判断一张卡「该退役」？**
过期未验证、注入后成功率不升、与新高频卡冲突、对应工具下线。退役做 soft delete + tombstone，保留审计追溯。

## 八、总结

- 经验卡是 **Agent 组织级学习**的最小单元：症状、条件、根因、修复、验证、证据。
- 流水线五步：**采样 → 聚类 → 结构化复盘 → 校验/审批 → 写入与注入**，每一步都要能拒绝脏数据。
- 三个数字盯住：**注入后成功率、复发率、误注入率**；没有对照组的「提升」都是自我安慰。
- 和记忆系统分工明确：记忆记「用户是谁」，经验卡记「这件事怎么做才不会错」。

一个会复盘的 Agent，和一个只会重试的 Agent，差距不在模型，而在**有没有把每一次失败变成下一次的检索结果**。
