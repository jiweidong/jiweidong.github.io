---
title: 【Java AI】Agent Handoff 控制权移交深度实战：上下文打包、权限降级与防循环
date: 2026-12-21 08:15:00
tags:
  - Java
  - AI
  - Agent
  - Handoff
  - 多智能体
  - Spring AI
categories:
  - AI Agent
author: 东哥
---

# 【Java AI】Agent Handoff 控制权移交深度实战

## 面试官：多 Agent 系统里，路由 Agent 把问题转给专业 Agent，为什么越转越贵、越转越错？

因为很多人把 handoff 实现成了"把整个对话历史丢过去，让下一个 Agent 自己看着办"。结果：

- 上下文越转越长，token 成本线性上涨；
- 旧 Agent 的中间推理、失败尝试污染新 Agent；
- 权限没有随 Agent 切换，专业 Agent 拿着不该有的工具；
- A→B→A 来回踢皮球，直到步数耗尽；
- 用户看到的是"正在转接"，实际已经转了 4 次。

**Handoff 不是"换个 prompt 继续聊"，而是一次有协议的控制权转移。** 这篇用 Java 把协议落地：移交什么、不移交什么、怎么防循环、怎么审计。

---

## 一、先把四个概念分清

| 模式 | 控制权 | 上下文 | 典型实现 |
|---|---|---|---|
| Supervisor / Router | 始终在编排者 | 编排者持有 | 路由后子 Agent 返回结果 |
| Handoff | **转移给目标 Agent** | 需要显式打包 | OpenAI Agents SDK / Swarm |
| Workflow（DAG） | 由编排器按图推进 | 节点间传结构化状态 | 工作流引擎 |
| A2A（跨进程） | 跨服务委托 | 通过协议消息交换 | Agent2Agent 协议 |

Handoff 的核心特征是：**当前 Agent 结束自己的回合，目标 Agent 成为新的"当前 Agent"**，后续用户消息也由目标 Agent 处理（除非再转回来）。它适合"客服→退款专员→风控专员"这种职责边界清晰的场景；不适合"查个天气再回来"——那是工具调用，不是 handoff。

---

## 二、一次 Handoff 必须携带的六样东西

```
From Agent ──► Handoff Brief ──► To Agent
                 │
   ┌─────────────┼──────────────┬─────────────┬──────────────┐
   │             │              │             │              │
 目标与约束    已确认事实      产物引用      未决问题       权限与预算
```

### 2.1 目标与约束（Goal & Constraints）

- 用户到底要什么（一句话，不要抄原始对话）；
- 硬约束：金额上限、时限、不能承诺的事、合规要求；
- 已确认 vs 未确认：防止下一个 Agent 把"用户猜测"当"事实"。

### 2.2 已确认事实（Verified Facts）

只带**有证据**的事实，每条带来源：`fact + source`。没有来源的推测放在"open questions"，不要混进事实区。这是防止幻觉在 Agent 之间传播的关键。

### 2.3 产物引用（Artifacts by Reference）

订单号、工单 ID、文件 URL、检索到的文档 ID——**传引用，不传全文**。全文留在外部存储（数据库/对象存储/会话存储），需要时按 ID 取。否则一次 handoff 就把上下文翻倍。

### 2.4 未决问题（Open Questions）

明确列出"还需要确认什么"，让目标 Agent 知道下一步该问什么，避免重复提问惹恼用户。

### 2.5 权限与工具集（Scope）

目标 Agent 能用的工具是它的**子集或不同集合**，不是继承。移交时必须显式声明：

```java
record HandoffScope(Set<String> tools, Set<String> dataScopes, int maxSteps, long tokenBudget) {}
```

### 2.6 预算（Budget）

剩余步数、剩余 token、截止时间。**预算随 handoff 递减，不重置**——否则每个 Agent 都觉得自己有完整的预算，总成本失控。

---

## 三、上下文怎么打包：Brief 而不是 Transcript

最省事也最贵的做法是传全量 `List<Message>`。更好的做法是让源 Agent 生成结构化 Brief：

```java
public record HandoffBrief(
        String goal,
        List<String> constraints,
        List<Fact> facts,              // record Fact(String claim, String evidenceRef)
        List<String> artifactRefs,
        List<String> openQuestions,
        String doNotRepeat,
        HandoffScope scope) {

    public String render(int maxChars) {
        String s = """
                [GOAL] %s
                [CONSTRAINTS] %s
                [FACTS] %s
                [ARTIFACT_REFS] %s
                [OPEN_QUESTIONS] %s
                [DO_NOT_REPEAT] %s
                """.formatted(goal, constraints, facts, artifactRefs,
                              openQuestions, doNotRepeat);
        return s.length() <= maxChars ? s : s.substring(0, maxChars);
    }
}
```

生产上要注意：

1. **Brief 由模型生成、程序校验**：字段必须是非空、事实必须有 `evidenceRef`，否则拒绝移交并让源 Agent 重试；
2. **敏感信息脱敏**：手机号、身份证、卡号在进入 Brief 前做掩码，原文留在受控存储；
3. **原始对话不丢**：`runId + transcriptRef` 存入审计库，排查时可回放，但不进入模型上下文；
4. **数值不能摘要**："订单金额 12,345.67" 不能被总结成"约一万二"。

一个常见的折中是「Brief + 最近 N 条原文」：Brief 保语义，最近几条保语气与指代。N 建议 2~4，且总 token 设上限。

---

## 四、权限：Handoff 最容易出安全事故的地方

Handoff 意味着"另一个 Agent 拿着另一套工具继续干"。如果没有约束，会出现三类问题：

| 风险 | 例子 | 防护 |
|---|---|---|
| 权限放大 | 普通客服 Agent 转给"退款 Agent"，后者有 `refund(anyAmount)` | 移交时工具集取交集/白名单，敏感工具需审批 |
| 混淆代理 | 目标 Agent 相信源 Agent 的结论，跳过校验直接退款 | 目标 Agent 对关键事实二次校验（查库/查单） |
| 越权数据 | 转接时把用户 A 的订单带给用户 B 的会话 | 会话/租户 ID 绑定，Brief 只允许引用当前会话的 artifact |

实现上建议有一张**静态 Handoff 矩阵**，代码里校验而不是靠 prompt：

```java
public record HandoffPolicy(Map<String, Set<String>> allowedTargets,
                            Map<String, Set<String>> targetTools,
                            Set<String> approvalRequiredTargets) {

    public void validate(String from, String to, Set<String> requestedTools) {
        if (!allowedTargets.getOrDefault(from, Set.of()).contains(to)) {
            throw new IllegalStateException("handoff not allowed: " + from + " -> " + to);
        }
        Set<String> permitted = targetTools.getOrDefault(to, Set.of());
        if (!permitted.containsAll(requestedTools)) {
            throw new IllegalStateException("tool scope escalation: " + requestedTools);
        }
    }
}
```

**关键原则：prompt 里写"你不能退款"没有用；工具注册表里没有 `refund` 才有用。** 权限必须落在代码与工具网关，而不是落在自然语言指令。

---

## 五、防循环：Handoff 的"死循环"比 Agent 步数耗尽更隐蔽

典型循环：

```
用户：我要退款
客服 Agent → 退款 Agent（缺订单号）
退款 Agent → 客服 Agent（请提供订单号）
客服 Agent → 退款 Agent（用户已提供）
退款 Agent → 客服 Agent（还是缺）
...
```

每次转接都"有理有据"，但总步数烧光。防护要做四层：

1. **最大 handoff 次数**（如 4 次），按 run 计数；
2. **路径检测**：同一个 `(from, to, briefHash)` 出现两次即判定循环；
3. **进展检测**：每次 handoff 必须新增至少一个 fact 或 artifact；没有新增 → 拒绝转接；
4. **终止责任**：每个 Agent 必须能输出"我不能处理，原因是 X"，而不是无限转交。

```java
public final class HandoffGuard {
    private static final int MAX_HANDOFFS = 4;
    private final Deque<String> path = new ArrayDeque<>();
    private final Set<String> briefHashes = new HashSet<>();

    public void beforeHandoff(String from, String to, HandoffBrief brief) {
        if (path.size() >= MAX_HANDOFFS) {
            throw new HandoffAbortException("handoff budget exhausted");
        }
        String hash = sha256(from + "|" + to + "|" + brief.goal() + "|" + brief.facts());
        if (!briefHashes.add(hash)) {
            throw new HandoffAbortException("duplicate handoff detected: " + from + " -> " + to);
        }
        path.addLast(from + "->" + to);
    }
}
```

---

## 六、Java 编排循环：把移交做成事件

下面是一个简化但可落地的编排器。核心是：**每次 handoff 都写事件（审计），并由编排器统一扣预算、校验权限、决定是否继续。**

```java
public sealed interface AgentReply permits AgentReply.Final, AgentReply.Transfer {
    record Final(String text) implements AgentReply {}
    record Transfer(String to, HandoffBrief brief) implements AgentReply {}
}

public interface Agent {
    String name();
    AgentReply handle(AgentContext ctx, String input);
}

public final class HandoffOrchestrator {
    private final Map<String, Agent> agents;
    private final HandoffPolicy policy;
    private final HandoffGuard guard;
    private final HandoffEventStore eventStore;
    private final Summarizer summarizer;   // 模型/规则实现均可

    public String run(String runId, String entry, String userInput) {
        String current = entry;
        String input = userInput;
        Budget budget = Budget.start(/* maxSteps */ 20, /* maxTokens */ 40_000);

        for (int step = 0; step < budget.maxSteps(); step++) {
            Agent agent = agents.get(current);
            AgentReply reply = agent.handle(new AgentContext(runId, budget), input);

            if (reply instanceof AgentReply.Final f) {
                eventStore.append(runId, "agent.finish", Map.of("agent", agent.name()));
                return f.text();
            }

            AgentReply.Transfer t = (AgentReply.Transfer) reply;
            policy.validate(current, t.to(), t.brief().scope().tools());
            guard.beforeHandoff(current, t.to(), t.brief());

            // 关键：预算递减、不重置
            budget = budget.consume(1, estimateTokens(t.brief()));

            eventStore.append(runId, "agent.handoff", Map.of(
                    "from", current, "to", t.to(),
                    "briefHash", sha256(t.brief().toString()),
                    "remainingSteps", budget.maxSteps()));

            current = t.to();
            input = t.brief().render(/* maxChars */ 4000);
        }
        throw new HandoffAbortException("max steps exceeded in run " + runId);
    }
}
```

这段代码有几个刻意的设计：

- `AgentReply` 是 `sealed`，只有"结束"和"移交"两种结果，避免 Agent 返回模糊状态；
- `policy.validate` 在进入下一个 Agent **之前**校验工具范围，失败直接中止；
- `eventStore.append` 记录 `from/to/briefHash`，支持回放与统计；
- 预算在编排器里统一管理，Agent 不能自己"续命"；
- `summarizer` 可插拔：规则摘要（省 token）或模型摘要（质量高，但多一次调用）。

如果要在 Spring AI 里用工具调用触发 handoff，可以把 `transfer_to_xxx` 注册成 `@Tool`，让模型在需要时调用；但**不要让它直接改状态**——工具只返回"建议移交 + Brief"，由编排器校验后执行。这样模型有提议权，程序有决定权。

---

## 七、可观测性：Handoff 也要有 SLO

最少记这几个指标：

| 指标 | 说明 | 告警思路 |
|---|---|---|
| `agent.handoffs_per_run` | 平均转接次数 | 突然上升 → 路由/职责设计有问题 |
| `agent.handoff_loop_abort` | 循环中止次数 | >0 就要看是哪个 pair |
| `agent.handoff_tokens` | 每次转接的 Brief token | 超过预算阈值说明 Brief 膨胀 |
| `agent.handoff_constraint_drop` | 约束丢失率（评测项） | 流失关键约束是最严重的错误 |
| `agent.success_per_1k_tokens` | 成本效率 | 转接多但成功率不涨 = 负优化 |

链路追踪上，把 handoff 做成 span 的 link/edge：`from.agent → handoff(brief_hash) → to.agent`，这样一条 trace 里能直接看到"转了几次、每次带了多少 token、在哪一步失败"。

---

## 八、常见踩坑

| 坑 | 现象 | 修复 |
|---|---|---|
| 传全量历史 | 第二次转接就爆上下文 | Brief + 最近 N 条 + 引用 |
| 摘要丢数值 | 金额/日期被"约"掉 | 结构化字段白名单，数字原样拷贝 |
| 目标 Agent 没工具 | 转过去还是答不了 | 路由前校验 target 工具集是否覆盖需求 |
| 平行移交 | 两个 Agent 同时被触发 | 单写者：编排器串行化，handoff 加 runId 锁 |
| 流式输出中途移交 | 用户看到半句话 + 突然换人 | 先结束当前流（发 handoff 事件），再开新流 |
| 用户可见"transfer_to_refund" | 暴露内部工具名 | 事件与用户文案分离 |
| 转接后重复问 | 用户已经给过订单号 | Brief 里写"已确认事实"，明确 do not ask |
| 没有超时 | 子 Agent 卡死，整个 run 挂着 | 每个 Agent 调用设 deadline，预算含时间 |

---

## 九、面试追问

**Q1：Handoff 和工具调用怎么区分？**
工具调用是"我做，调用一个函数"；handoff 是"你做，我把控制权交给你"。工具调用返回结果后当前 Agent 继续；handoff 后当前 Agent 结束回合。判断标准：**后续用户消息由谁处理**。

**Q2：为什么不在一个 Agent 里用不同 system prompt 切换？**
可以，但职责、工具、权限、审计边界会混在一起。Handoff 的价值是把"角色切换"显式化，便于权限收敛和观测；代价是上下文移交成本。角色少（2~3 个）时单 Agent + 工具也许更简单。

**Q3：A→B→A 一定坏吗？**
不一定，有些场景需要回到原 Agent 继续（例如退款专员查完再回客服）。关键是**每次回来要有新信息**，且总次数受限。没有新增事实的往返就是循环。

**Q4：Brief 用模型摘要还是规则模板？**
事实/金额/ID 用规则模板（不能错）；"用户情绪/偏好/未决问题"可以用模型摘要（可接受模糊）。混合方案最稳：结构化字段 + 一段自由文本摘要。

**Q5：跨进程 A2A 怎么保证和进程内 handoff 一样？**
进程内靠对象/引用，跨进程要靠协议：消息里带 `runId`、`brief`、`scope`、`budget`、`traceId`，接收方按同样规则校验权限与幂等。A2A 的 Agent Card 解决"能力发现"，但**权限与预算仍需业务层自己实现**。

---

## 结语

Handoff 是 Agent 系统里"看起来最简单、做起来最容易失控"的机制。把它做成协议，只需要记住四句话：

1. **传 Brief，不传 Transcript**；
2. **权限跟着 Agent 走，不跟着 prompt 走**；
3. **预算递减，路径可查，无进展就中止**；
4. **每次移交都留事件，才能回放与计费**。

做到这四点，多 Agent 才不是"多个 prompt 互相甩锅"，而是真正可运维的系统。
