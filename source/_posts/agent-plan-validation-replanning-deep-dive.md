---
title: 【AI Agent】Agent 计划校验与重规划深度解析：Planner 输出 DAG、预算约束与失败恢复
date: 2026-12-17 08:00:00
tags:
  - Java
  - AI
  - Agent
  - Planner
  - 重规划
categories:
  - AI Agent
author: 东哥
---

# 【AI Agent】Agent 计划校验与重规划深度解析

## 前言

Agent 的核心架构文章里讲过 ReAct、Plan-and-Execute、Reflection 三种范式。真正落到生产，Plan-and-Execute 最难的部分不是「怎么让模型写出计划」，而是**拿到计划之后，你敢不敢直接执行**。

模型会输出什么？大概是这样的：

```json
{
  "steps": [
    {"id": "s1", "tool": "search_orders", "args": {"userId": "u1"}},
    {"id": "s2", "tool": "calculate_refund", "args": {"orderIds": "$s1.orderIds"}},
    {"id": "s3", "tool": "issue_refund", "args": {"amount": "$s2.amount"}}
  ]
}
```

看起来挺好。但生产上你会遇到：

- 工具名编造（`search_orders_v2` 根本不存在）；
- 字段名错（`order_id` vs `orderId`）；
- 参数类型错（把 JSON 数组传成字符串）；
- 步骤依赖成环（`s2` 依赖 `s3`，`s3` 依赖 `s2`）；
- 引用不存在的节点（`$s9`）；
- 绕过了审批（直接 `issue_refund`，跳过了 `check_policy`）；
- 无限循环（`s1` 失败就重新规划出同样的 `s1`）；
- 预算失控（拆出 40 步，每步一次 LLM 调用）。

这些错误如果不在执行前拦住，后果是「工具调用失败 → 模型看到错误 → 重新规划 → 又失败」的死循环，每次循环都在烧钱。

**计划校验（Plan Validation）** 和 **重规划（Replanning）** 就是给 Agent 加的两道闸门：前者保证「这一步能执行」，后者保证「走不通时能收敛」。

## 一、计划的结构：先把「计划」定义清楚

不要用自然语言当计划。计划必须是一个**结构化的、可校验的图**。

### 1.1 推荐的计划模型

```java
public record Plan(
        String planId,
        int schemaVersion,
        String goal,
        List<PlanNode> nodes,
        Budget budget,
        Instant createdAt,
        String plannerModel,
        String planHash
) {}

public record PlanNode(
        String id,                         // s1, s2...
        String tool,                       // 工具名
        Map<String, Object> args,          // 参数模板，可含 ${s1.xxx}
        List<String> dependsOn,            // 前置节点 id
        String successCriteria,            // 自然语言，供 Evaluator 用
        RiskLevel risk                     // LOW / MEDIUM / HIGH
) {}

public record Budget(
        int maxSteps,
        int maxLlmCalls,
        int maxToolCalls,
        long maxTokens,
        Duration maxWallClock
) {}
```

两个设计要点：

1. **`args` 允许引用前面节点的输出**，用 `${s1.orderId}` 这种占位符。这样 Planner 只表达「依赖关系」，不负责算值。
2. **`risk` 由工具注册表决定，不由模型决定**。模型说「这个工具是低风险」不算数——风险等级应该从 `ToolManifest` 里读出来，避免模型给自己降级。

### 1.2 为什么是 DAG 而不是线性列表

线性列表没法表达并行（查三个订单可以并发），也没法表达「同一节点被多个后续节点复用」。DAG 让执行器能做：

- 拓扑排序，按层并发；
- 节点级重试与缓存（同一个 `(tool, args)` 只执行一次）；
- 部分失败时只重跑子图。

## 二、校验的六层：从语法到语义

校验要**分层**，每层失败的错误信息要能指到具体节点和字段，方便模型修复（是的，校验失败的错误信息要回灌给模型让它重写，所以错误必须是「结构化、可定位」的）。

### 2.1 第一层：JSON Schema / 反序列化

最低要求：结构合法、字段齐全、类型正确。

```java
private static final ObjectMapper MAPPER = new ObjectMapper();
private static final JsonSchema PLAN_SCHEMA = loadSchema("plan.schema.json");

public ValidationResult validateSchema(String rawJson) {
    try {
        JsonNode node = MAPPER.readTree(rawJson);
        // 用 networknt/json-schema-validator 之类做 schema 校验
        Set<ValidationMessage> errors = schemaValidator.validate(node);
        if (!errors.isEmpty()) {
            return ValidationResult.fail(errors.stream()
                    .map(ValidationMessage::getMessage).toList());
        }
        return ValidationResult.ok(MAPPER.treeToValue(node, Plan.class));
    } catch (JacksonException e) {
        return ValidationResult.fail("plan 不是合法 JSON: " + e.getOriginalMessage());
    }
}
```

Schema 里要用 `additionalProperties: false` 卡死字段，否则模型会塞一堆自定义字段（`"notes"`, `"reasoning"`），把它们带进后续节点解析时出问题。

### 2.2 第二层：图结构

- **无环**：Kahn 拓扑排序，若输出节点数 < 输入节点数，说明有环。
- **引用存在**：每个 `dependsOn` 的 id 必须在节点集合里。
- **id 唯一**：重复 id 会让引用产生歧义。
- **可达**：从入度为 0 的节点出发能遍历所有节点（防止「孤岛节点」永远不执行但占了预算）。
- **占位符合法**：`${s1.orderId}` 里的 `s1` 必须是本节点的祖先（不能引用「未来的节点」，那会形成隐式环）。

```java
public List<String> validateGraph(Plan plan) {
    Map<String, PlanNode> byId = plan.nodes().stream()
            .collect(Collectors.toMap(PlanNode::id, n -> n));

    // 1. 重复 id
    if (byId.size() != plan.nodes().size()) return List.of("节点 id 重复");

    // 2. 依赖存在
    for (PlanNode n : plan.nodes()) {
        for (String d : n.dependsOn()) {
            if (!byId.containsKey(d)) {
                return List.of("节点 " + n.id() + " 依赖不存在的 " + d);
            }
            if (d.equals(n.id())) {
                return List.of("节点 " + n.id() + " 依赖自己");
            }
        }
    }

    // 3. 拓扑排序检测环
    List<String> order = topoSort(plan.nodes(), byId);
    if (order.size() != plan.nodes().size()) {
        return List.of("计划存在环，无法拓扑排序");
    }

    // 4. 占位符必须引用祖先
    Map<String, Set<String>> ancestors = computeAncestors(plan.nodes(), byId);
    for (PlanNode n : plan.nodes()) {
        for (String ref : extractRefs(n.args())) {
            if (!ancestors.get(n.id()).contains(ref)) {
                return List.of("节点 " + n.id() + " 引用了非祖先节点 " + ref);
            }
        }
    }
    return List.of();
}
```

### 2.3 第三层：工具可用性与权限

```java
for (PlanNode n : plan.nodes()) {
    ToolSpec spec = toolRegistry.find(n.tool());
    if (spec == null) {
        return List.of("工具不存在: " + n.tool() + "，可用工具: " +
                toolRegistry.names().stream().limit(20).toList());
    }
    if (!spec.requiredScopes().stream().allMatch(ctx::hasScope)) {
        return List.of("缺少权限: " + spec.requiredScopes());
    }
}
```

注意错误信息里要**给出可用工具列表**（或前 20 个）——这是给模型看的，它需要知道「应该用哪个名字」。这比只说「不存在」有效得多。

### 2.4 第四层：参数静态校验

对每个节点的 `args`，用工具自己的 JSON Schema 校验。这里有个细节：**参数可能是模板**（`${s1.orderId}`），在校验时要先把模板替换成一个「占位值」或跳过该字段的校验，等运行期再校验真实值。做法：

```java
Map<String, Object> resolvedForCheck = args.entrySet().stream()
    .collect(toMap(Entry::getKey, e -> isTemplate(e.getValue())
            ? PLACEHOLDER : e.getValue()));
```

对类型敏感的参数（数字、日期、枚举），建议在工具定义里声明 `type`、`format`、`enum`，这样即使值是占位符，也能校验「这里应该是个整数」。

### 2.5 第五层：业务规则与护栏

这一层是「校验」和「安全」的交界：

| 规则 | 例子 |
|---|---|
| 高风险工具必须前置审批 | `issue_refund` 前必须有 `check_policy` 且在计划里 |
| 禁止工具 | 生产环境不允许 `drop_table`、`exec_shell` |
| 数量上限 | `refund` 类工具单计划最多 1 次 |
| 金额上限 | `args.amount <= 5000` |
| 数据范围 | `args.tenantId` 必须等于当前 token 的租户 |
| 禁止跨越审批节点 | 高风险节点不能依赖「未审批」节点 |

规则最好写成**可配置的策略**，而不是 if-else 散落在代码里：

```java
public record GuardrailRule(
        String id,
        Predicate<PlanContext> condition,
        String message
) {}
```

### 2.6 第六层：预算

计划本身要检查：节点数 ≤ `maxSteps`、预计 LLM 调用数（每个节点可能 0~1 次）≤ `maxLlmCalls`、预计 token（按 prompt 长度估算）≤ `maxTokens`。超了就拒绝，让模型「精简计划」。

## 三、重规划：什么时候触发，怎么收敛

校验通过只是开始。执行中的失败才是常态。

### 3.1 触发条件

| 触发 | 判断依据 | 常见处理 |
|---|---|---|
| 工具执行失败 | 返回 `ERROR`（非业务错误） | 本节点重试 → 仍失败则重规划 |
| 业务失败 | 返回 `SUCCESS` 但结果不满足 `successCriteria` | 重规划 |
| 前置条件不满足 | 参数校验失败、资源不存在 | 换路径（重规划） |
| 预算将耗尽 | 剩余步数 < 2 或 token 超 80% | 降级（收敛答案） |
| 用户打断 | 新输入改变了目标 | 重新生成计划 |
| 世界状态变化 | 工具返回「订单已关闭」等 | 局部修复 |
| 输出格式不符 | 结构化输出解析失败 | 重试一次 → 重规划 |

关键区别：**工具报错 ≠ 业务失败**。工具超时、限流是「可重试」，业务返回「余额不足」是「不可重试但可能换路径」。把它们混在一起，模型会对着一个必然失败的动作反复重试。

### 3.2 三种重规划策略

```java
public enum ReplanStrategy {
    LOCAL_REPAIR,   // 只替换失败节点及其后继
    SUFFIX_REPLAN,  // 保留已完成部分，重写后半段
    FULL_REPLAN,    // 整个计划重来（最贵，最后手段）
    ESCALATE        // 转人工
}
```

选择逻辑：

```java
public ReplanStrategy decide(ExecutionState state, Failure failure) {
    if (state.replanCount() >= state.maxReplans()) return ESCALATE;
    if (failure.retryable() && failure.attempts() < 3) return LOCAL_REPAIR;
    if (failure.type() == FailureType.BUSINESS_CONSTRAINT
            && state.hasIrreversibleSideEffects()) return ESCALATE;
    if (state.completedSteps() > state.plan().nodes().size() * 0.6) return SUFFIX_REPLAN;
    return FULL_REPLAN;
}
```

几个原则：

- **不允许无限重规划**。`maxReplans` 一般 2~3，并且每次重规划要消耗更多预算（递进式）。
- **已执行的副作用不能重放**。`issue_refund` 成功之后才发现后续步骤错了，不能「整个计划重来」——那会退两次款。所以每个有副作用的节点必须有**幂等键**，并且状态里记录「已执行的副作用」。
- **升级到人工是合法出口**，不是失败。与其烧 10 次 LLM，不如停下来问。

### 3.3 让重规划「有信息可依」

重规划不是「把失败信息再喂给模型让它再猜一次」。要把三类信息一起给它：

1. **失败的节点 id、工具、参数、错误码、错误信息**；
2. **已完成的节点列表及关键产出**（避免重复劳动）；
3. **剩余预算**（步数、token）。

```java
String replanPrompt = """
    原计划的目标：%s
    已完成步骤：%s
    失败步骤：%s
    错误：%s
    剩余预算：步数 %d，token %d
    可用工具：%s
    
    请只输出「需要调整的部分」，不要重写已完成的步骤。
    如果无法在预算内完成，输出 {"steps":[], "reason":"..."} 表示放弃。
    """.formatted(...);
```

最后那句「可以放弃」很重要。没有放弃出口，模型会拼命凑步骤，最后给你一个「为了完成任务而编造」的计划。

### 3.4 计划漂移与防抖

**计划漂移**是指每次重规划都变一点，越变越远，最后和用户目标无关。防法：

- 重规划时**固定 `goal` 和 `successCriteria`**，不重写；
- 每次新计划计算 `planHash`，如果连续两次 planHash 相同 → 判定为「循环」，直接降级；
- 记录「已尝试过的方案」，在 prompt 里显式说「不要重复以下方案」；
- 对工具调用做**调用指纹去重**：同一个 `(tool, args)` 在一个会话内失败 2 次，第三次直接拒绝。

```java
public boolean isLooping(Plan newPlan, List<Plan> history) {
    String h = newPlan.planHash();
    long count = history.stream().filter(p -> p.planHash().equals(h)).count();
    return count >= 1;
}
```

### 3.5 重规划的成本控制

重规划的成本是**叠加**的：原计划执行了一半的 token + 新计划的生成 token + 新计划执行的 token。所以要有「摊销」思维：

- 预算按「总 token」而不是「每步 token」设；
- 每次重规划后，`maxSteps` 递减 30%；
- 如果任务属于「必须完成」（如支付），可以放宽；属于「尽力而为」（如摘要），超预算就返回部分结果。

## 四、Java 落地：一个最小可用的执行器

```java
public class PlanExecutor {

    private final ToolRegistry registry;
    private final PlanValidator validator;
    private final LlmClient llm;
    private final StateStore stateStore;

    public ExecutionResult run(String goal, Budget budget) {
        Plan plan = llm.plan(goal, budget);
        ValidationResult vr = validator.validate(plan);
        if (!vr.ok()) {
            // 校验失败 → 让模型重写一次（只重写，不执行）
            plan = llm.repair(plan, vr.errors());
            vr = validator.validate(plan);
            if (!vr.ok()) return ExecutionResult.failed("计划校验失败: " + vr.errors());
        }

        ExecutionState state = new ExecutionState(plan, budget, 0);
        while (!state.isDone() && !state.isAborted()) {
            PlanNode node = state.nextReadyNode();   // 拓扑排序取可执行的
            NodeResult r = executeNode(node, state);

            if (r.success()) {
                state.markDone(node, r);
                continue;
            }

            ReplanStrategy s = decide(state, r.failure());
            if (s == ReplanStrategy.ESCALATE) {
                return ExecutionResult.escalated(state.snapshot(), r.failure());
            }
            Plan newPlan = llm.replan(goal, state, r.failure(), s);
            ValidationResult vr2 = validator.validate(newPlan);
            if (!vr2.ok()) {
                return ExecutionResult.escalated(state.snapshot(), r.failure());
            }
            if (isLooping(newPlan, state.planHistory())) {
                return ExecutionResult.failed("重规划循环");
            }
            state.apply(newPlan, s);   // 保留已完成节点，替换子图
            state.incrementReplan();
            state.shrinkBudget();
        }
        return state.result();
    }
}
```

注意 `state.apply(newPlan, s)` 的实现细节：它要保证**已完成节点的结果不被丢弃**，新计划里同 id 的节点直接复用结果；`LOCAL_REPAIR` 只替换失败节点的子图；`SUFFIX_REPLAN` 保留已完成层，重写剩下的。

## 五、指标与评测

Agent 的评测文章讲过轨迹判分，这里只列和「计划」直接相关的四个指标：

| 指标 | 定义 | 目标 |
|---|---|---|
| `plan_valid_rate` | 首次生成即通过校验的比例 | > 85%（工具少时可到 95%） |
| `replan_rate` | 需要重规划的任务比例 | < 20% |
| `replan_success_rate` | 重规划后完成的比例 | > 60% |
| `steps_per_success` | 成功任务的平均步数 | 接近理论最优 |
| `cost_per_success` | 成功任务的平均成本 | 有基线、有告警 |
| `loop_rate` | 检测到循环的比例 | < 2% |

`plan_valid_rate` 低，说明 Planner prompt 的工具描述不够清晰，或者工具太多导致混淆（工具检索那篇讲过怎么收敛）；`replan_rate` 高，多半是工具本身不稳定，或者计划里缺少前置校验。

## 六、面试追问

**Q1：为什么不在 prompt 里写死「不要编造工具名」？**

A：因为 prompt 是「概率性约束」，不是「确定性约束」。模型在任何一次采样中都可能编。工程上的做法是：prompt 里说清楚（提高概率）+ 运行时用 `ToolRegistry` 做硬校验（保证概率为 0）。**模型负责建议，代码负责约束。**

**Q2：计划里的参数引用了后续节点的输出，为什么必须拒绝？**

A：这会形成隐式依赖环。DAG 的拓扑排序只检查显式 `dependsOn`，如果参数引用不在 `dependsOn` 里，就会出现「执行 s2 时需要 s3 的结果，但 s3 依赖 s2」——运行期死锁。所以在校验阶段就把「引用必须是祖先」当成硬约束。

**Q3：重规划时如何避免重复执行已经成功的写操作？**

A：两个机制。第一，每个有副作用的工具必须传 `idempotencyKey`（由 `planId + nodeId` 派生），下游按 key 去重。第二，状态机记录「已执行的副作用节点」，新计划里如果包含等价操作（相同 `tool + 相同业务主键`），直接复用结果，不再调用。

**Q4：为什么要有「放弃」这个出口？**

A：模型的默认行为是「尽力完成」。如果不给它放弃的出口，在信息不足、权限不足、资源不存在的情况下，它会编造参数或选择更激进的工具来「达成目标」——这是 Agent 最危险的行为模式。工程上要显式定义：什么情况下停下来、返回什么（部分结果 + 原因 + 需要的补充信息）。

**Q5：怎么判断一个失败该重试还是该重规划？**

A：看「换一个动作有没有可能成功」。
- 网络超时、限流、5xx → 同一个动作重试（backoff）。
- 404 / 参数非法 / 业务规则拒绝 → 同一个动作重试 100 次也没用，必须换路径（重规划）。
- 结果不满足 `successCriteria` → 动作本身成功了，但目标没达成，需要换方法（重规划）。
这个分类要写进 `FailureClassifier`，不能靠模型自己判断。

## 七、一页速查

```text
计划 = DAG（节点 + 依赖 + 参数模板 + 风险 + 成功标准）
校验六层：Schema → 图 → 工具/权限 → 参数 → 业务护栏 → 预算
重规划四种：LOCAL_REPAIR / SUFFIX_REPLAN / FULL_REPLAN / ESCALATE
三个必须：版本化 planHash、幂等键、放弃出口
四个指标：plan_valid_rate / replan_rate / cost_per_success / loop_rate
```

## 总结

Agent 的可靠性，不在于模型多聪明，而在于**工程层给它套了多少约束**。

- 计划必须是结构化的 DAG，能校验、能拓扑排序、能算预算。
- 校验要在执行前做完，错误信息要结构化、可回灌。
- 重规划要有策略、有预算、有上限、有放弃出口。
- 副作用节点必须幂等，否则重规划会变成灾难。

把这四件事做好，Plan-and-Execute 才从「demo 级」变成「生产级」。下一篇会讲多 Agent 协作里的计划冲突与交接协议——那是另一个层面的复杂度了。
