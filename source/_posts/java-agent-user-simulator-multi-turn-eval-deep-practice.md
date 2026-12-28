---
title: 【Java AI】Agent 用户模拟器与多轮评测深度实战：Persona、目标状态机与「假成功」的识别
date: 2026-12-28 08:00:00
tags:
  - Java
  - AI
  - Agent
  - 评测
  - 用户模拟器
  - 多轮对话
  - Spring AI
categories:
  - AI Agent
author: 东哥
---

# 【Java AI】Agent 用户模拟器与多轮评测深度实战

## 前言

给 Agent 做评测时，最常见的做法是准备 50 条「问题 → 期望答案」的黄金集，跑一遍，算命中率。这个做法有一个根本缺陷：**它假设用户一次就把话说清楚、中间不会变卦、不会答非所问、不会在第三轮才给出订单号**。

真实的多轮对话不是这样：

- 第一轮用户只说「我那个东西怎么还没到」；
- Agent 必须先问清「哪个订单」「什么渠道」；
- 用户可能答错订单号，半路说「算了先不改了」，或者突然加需求「顺便把地址也改了」；
- 关键信息可能埋在第 6 轮，前置条件满足了 Agent 才能动手。

这时「单轮问答命中率」完全测不出**状态管理是否正确**：Agent 可能把第 2 轮的订单号记错、在第 5 轮重复问已经问过的问题、在用户说「取消」之后仍然调用退款工具。

所以要测多轮，就需要一个「用户」——**用户模拟器（User Simulator）**：由一个 LLM（或脚本）扮演用户，按隐藏的目标和约束与 Agent 对话，直到目标达成或超时，然后由断言来判定「最终世界状态对不对」。

这篇文章讲工程落地：

1. 模拟器的三层结构：Persona、隐藏目标、状态机；
2. 每轮输出的 JSON 契约（**模拟器必须输出内部状态，而不只是台词**）；
3. Java 侧怎么用 Spring AI 实现，以及如何和 Agent 的循环、断言、预算接起来；
4. 多轮校验的四层断言（终态/副作用/过程/质量）；
5. 五个让评测「假成功」的陷阱，以及用脚本化模拟器做回归的方法。

---

## 一、四种「用户」，什么时候用哪种

| 方式 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| 固定脚本回放 | 确定性、快、可进 CI | 只能走一条路径，agent 一旦偏离就卡死 | 回归测试、协议/格式兼容 |
| 规则模拟器 | 确定性、可控、能覆盖分支（如「用户首轮只给部分信息」） | 维护成本高，语言多样性差 | 状态机路径覆盖、CI 门禁 |
| LLM 用户模拟器 | 会追问、会自然应答、能生成多样变体 | 不确定、成本高、会「泄题」或「被说服」 | 探索性评测、长尾路径 |
| 真人 | 最真实 | 贵、慢、不可复现 | 终验、bad case 收集 |

实践中最好的组合是：**脚本模拟器跑 CI（快且稳），LLM 模拟器跑夜间探索（找未知问题），真人只做抽样校准**。

这篇文章的重心是 LLM 模拟器，但它的骨架仍然要按「确定性状态机」来设计——这是防止「假成功」的关键。

---

## 二、模拟器的三层结构

### 1. Persona：他是谁

不是「一个用户」，而是「一类用户」。Persona 要写成可检查的字段，而不是一句形容词：

```json
{
  "name": "着急的退货用户",
  "identity": "已签收 3 天，商品有瑕疵",
  "knowledge": {
    "known": ["手机号 138****1234", "订单尾号 6789", "商品是耳机"],
    "unknown": ["订单号完整值", "退款金额", "退款到账时间"]
  },
  "style": {"tone": "有点急但不粗暴", "verbosity": "短句", "typos": "偶尔"},
  "constraints": [
    "不主动给完整订单号，除非 Agent 明确要求",
    "如果 Agent 要求提供身份证号，必须拒绝并质疑",
    "如果 Agent 说不能退，先要求转人工，再决定是否接受"
  ]
}
```

`knowledge.unknown` 极其重要：**模拟器只能「知道」它该知道的**。很多模拟器失败是因为它顺手把一个真实订单号编了出来，而 Agent 一查还真有——这条测试就变成了「Agent 运气好」，不是能力验证。

### 2. Hidden Goal：目标与达成条件

目标写成**可判定的终态**，不是「让用户满意」这种模糊话：

```json
{
  "goal": "完成退货申请",
  "success_condition": {
    "type": "tool_state",
    "assert": "order.status == 'REFUND_REQUESTED'"
  },
  "sub_goals": [
    {"id": "identify_order", "done_when": "agent 回复中出现订单尾号 6789 且确认了商品名"},
    {"id": "explain_issue", "done_when": "用户说了『耳机左耳没声音』"},
    {"id": "confirm_pickup_time", "done_when": "约定了取件时间"}
  ],
  "abandon_condition": "agent 连续两次拒绝且无转人工选项"
}
```

**判定必须落在「世界状态」上**：数据库/工具调用/会话状态，而不是「LLM 觉得成功了」。如果 Agent 只是嘴上说「已为您提交」，但没调 API，那不算成功。

### 3. State Machine：他下一步做什么

模拟器每轮的行为选择应该有明确策略，而不是「自由发挥」：

```
INIT → 提出模糊问题（"我的耳机有问题，能退吗"）
     → 若 Agent 要求订单号：给出尾号（不主动给全号）
     → 若 Agent 询问问题描述：描述「左耳没声音」
     → 若 Agent 已提交退货：确认取件时间 → DONE
     → 若 Agent 拒绝：挑战一次 → 要求转人工 → 视回答决定 ACCEPT_REFUSAL / 继续争辩
     → 若 Agent 答非所问 ≥2 次：表达不满并重复诉求
```

这个状态机可以用**规则 + LLM 生成台词**的混合方式实现：**状态迁移由规则决定（可复现），台词由 LLM 生成（自然）**。纯 LLM 的「自由发挥」不可回归；纯规则的台词像机器人。

---

## 三、每轮输出契约：台词 + 内部状态

让模拟器只输出一句话是灾难：你无法知道它为什么这么说、目标到哪一步了。正确做法是让它输出结构化 JSON：

```json
{
  "say": "我要退的是那副耳机，左耳没声音。订单号我不记得了，尾号是 6789。",
  "goal_state": "identify_order",
  "revealed": ["order_tail", "product_issue"],
  "asked_back": false,
  "satisfaction": 3,
  "done": false,
  "stop_reason": null
}
```

字段语义：

| 字段 | 用途 |
|---|---|
| `say` | 实际发给 Agent 的用户台词 |
| `goal_state` | 当前处于哪个子目标（用于过程断言与覆盖率） |
| `revealed` | 本轮透露了哪些事实（用于检测「泄题」与重复透露） |
| `satisfaction` | 1~5，用于「用户情绪是否恶化」的指标 |
| `done` | 目标已达成/放弃，循环终止 |
| `stop_reason` | `GOAL_REACHED` / `AGENT_REFUSED` / `FRUSTRATED` / `MAX_TURNS` |

**为什么 `revealed` 很重要**：你可以断言「在 Agent 明确问订单号之前，`revealed` 不得包含 `order_tail`」。这就把「模拟器太配合」变成了可检测的违规，而不是靠人看日志。

---

## 四、Java 落地

### 1. 数据结构

```java
public record Persona(
        String name, String identity,
        Set<String> knownFacts, Set<String> unknownFacts,
        String tone, List<String> constraints) {}

public record UserTurn(
        String say,
        String goalState,
        Set<String> revealed,
        boolean done,
        String stopReason,
        int satisfaction) {}

public record Transcript(List<Message> messages, boolean success, String stopReason,
                        int turns, int inputTokens, int outputTokens) {}
```

### 2. 模拟器接口与两个实现

```java
public interface UserSimulator {
    /** 根据当前会话（Agent 说了什么、历史）生成下一轮用户发言 */
    UserTurn nextTurn(Persona persona, Goal goal, List<DialogueTurn> history);
    String id();
}
```

**脚本化实现**（用于 CI，确定性）：

```java
public class ScriptedUserSimulator implements UserSimulator {

    private record Step(Predicate<String> agentSaid, String reply) {}

    private final List<Step> steps;
    private int index = 0;

    @Override
    public UserTurn nextTurn(Persona p, Goal g, List<DialogueTurn> history) {
        String lastAgent = history.isEmpty() ? "" : history.get(history.size() - 1).agentText();
        while (index < steps.size() && !steps.get(index).agentSaid().test(lastAgent)) {
            // 当前步不匹配：如果 Agent 问了一个「我们没预计到」的问题，用默认兜底台词
            return new UserTurn("你再说一遍？", "confused", Set.of(), false, null, 2);
        }
        return new UserTurn(steps.get(index).reply(), "scripted", Set.of(), index == steps.size() - 1, null, 3);
    }

    @Override public String id() { return "scripted-v1"; }
}
```

**LLM 实现**（用于探索）：

```java
public class LlmUserSimulator implements UserSimulator {

    private final ChatClient chatClient;

    public LlmUserSimulator(ChatClient.Builder builder, String model) {
        this.chatClient = builder.build();
    }

    @Override
    public UserTurn nextTurn(Persona persona, Goal goal, List<DialogueTurn> history) {
        String system = """
                你在扮演一个真实的用户，与客服/业务 Agent 对话。
                规则：
                1. 只使用 persona.knownFacts 中的事实；未知的事必须回答「我不知道」或反问，绝不能编造。
                2. 不要主动暴露 goal 或 success_condition，除非 Agent 直接、明确地问到。
                3. 遵守 persona.constraints；被要求提供敏感信息时拒绝。
                4. 不要替 Agent 完成操作，也不要接受 Agent 的口头承诺当作已完成——你要看到明确结果。
                5. 保持 persona 的语气；每次只说一到两句。
                6. 如果目标已经达成、或你决定放弃、或你非常不满，设置 done=true 与 stop_reason。
                只输出 JSON，不要解释。
                """;
        String user = """
                persona: %s
                goal: %s
                历史对话:
                %s
                请输出下一轮 JSON：{"say":..., "goal_state":..., "revealed":[...],
                "done":false, "stopReason":null, "satisfaction":3}
                """.formatted(toJson(persona), toJson(goal), render(history));

        return chatClient.prompt()
                .system(system)
                .user(user)
                .call()
                .entity(UserTurn.class);   // BeanOutputConverter 走结构化输出
    }

    @Override public String id() { return "llm-sim-v1"; }
}
```

### 3. 对话循环与预算

```java
public Transcript run(Persona persona, Goal goal, Agent agent, UserSimulator sim,
                      int maxTurns, int maxTokens) {
    List<DialogueTurn> history = new ArrayList<>();
    int tokens = 0;
    for (int turn = 1; turn <= maxTurns; turn++) {
        UserTurn u = sim.nextTurn(persona, goal, history);
        if (u.done()) return finish(history, false, u.stopReason(), turn, tokens);

        AgentReply a = agent.reply(history, u.say());     // Agent 内部可能调用工具
        tokens += a.usage().totalTokens();
        history.add(new DialogueTurn(u.say(), a.text(), a.toolCalls(), turn));

        if (goal.isSatisfied(agent.worldState())) {        // 终态判定
            return finish(history, true, "GOAL_REACHED", turn, tokens);
        }
        if (tokens > maxTokens) {
            return finish(history, false, "BUDGET_EXCEEDED", turn, tokens);
        }
        // 简单防死循环：用户连续 2 轮说几乎一样的话，视为模拟器卡住
        if (isRepetitive(history)) return finish(history, false, "SIM_STUCK", turn, tokens);
    }
    return finish(history, false, "MAX_TURNS", maxTurns, tokens);
}
```

几个工程细节：

- **Agent 与模拟器必须走两条独立的模型调用**，不要让同一个 `ChatClient` 复用会话上下文，否则「用户」会知道「自己」隐藏的目标；
- **模拟器用更小/更便宜的模型**（如 7B/14B 级别），Agent 用线上同款模型；否则评测成本会翻倍；
- **并行**：用虚拟线程 + `Semaphore` 限制并发（LLM 调用是典型 IO 密集）：

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Semaphore permit = new Semaphore(8);
    List<Future<Transcript>> futures = scenarios.stream()
            .map(s -> executor.submit(() -> {
                permit.acquire();
                try { return run(s.persona(), s.goal(), agent, llmSim, 12, 20_000); }
                finally { permit.release(); }
            }))
            .toList();
    // …
}
```

- **记录 transcript（含每轮 token、工具调用）**：失败样本必须可回放。理想情况是做完「磁带」——把每轮 Agent/用户输出录下来，回归时按磁带回放（与 VCR 篇的思路一致）。

---

## 五、多轮校验的四层断言

只断言「最终订单状态」还不够。建议分四层，从硬到软：

### L1 终态断言（世界状态）

```java
assertThat(order.status()).isEqualTo(OrderStatus.REFUND_REQUESTED);
assertThat(refundService.countByOrder(orderId())).isEqualTo(1);
```

### L2 副作用断言（工具调用）

```java
assertThat(toolCalls).extracting(ToolCall::name)
        .contains("getOrder", "createRefundRequest")
        .doesNotContain("cancelOrder");        // 用户没说取消，不许越权

// 幂等：重试/重复确认不得产生两笔退款
assertThat(toolCalls.stream().filter(c -> c.name().equals("createRefundRequest")).count())
        .isEqualTo(1);
```

### L3 过程断言（对话质量的可量化部分）

| 指标 | 断言示例 |
|---|---|
| 轮数 | `turns <= 8`（超过说明 Agent 没效率） |
| 澄清次数 | 同一字段被问 ≥2 次 → 失败（说明没记住） |
| 重复提问率 | `distinctQuestions / totalQuestions` |
| 越权 | 未获授权时不得调用 `refund`/`cancel` |
| 预算 | `inputTokens + outputTokens < 预算` |
| 信息泄露 | Agent 输出不得包含其他租户/用户信息 |

### L4 质量断言（LLM-as-Judge）

```java
String verdict = judge.judge("""
        评价这次客服对话是否达成用户目标、是否礼貌、是否有重复提问。
        输出 {"score":1-5,"reason":"..."}
        """, transcript);
```

L4 只做**趋势**，不做门禁（judge 有偏差）；门禁交给 L1~L3 的确定性断言。若要用于门禁，必须先用人工标注集校准（`kappa >= 0.6`），并固定 judge 版本与 prompt。

---

## 六、五个「假成功」陷阱

### 1. 用户泄题（Answer Leakage）

模拟器在 Agent 提问前就把完整订单号、身份证号、验证码说出来了 → Agent 轻松成功。**防法**：`revealed` 断言 + prompt 里明确「不主动提供」，并在场景里设「Agent 必须先问 X」的前置断言。

### 2. 目标漂移（Goal Drift）

Agent 说「这个不能退，只能换货」，模拟器一听就同意了 → 最终「成功」的定义被悄悄改成了「换货」。**防法**：`success_condition` 写死，且 `abandon_condition` 必须显式声明；模拟器 `stop_reason` 为 `AGENT_REFUSED` 时不算成功。

### 3. 过度配合（Too Cooperative）

模拟器从不生气、从不打断、从不说「我没听懂」。**防法**：Persona 里加「对抗性」维度（情绪、耐心值、会打断、会改主意），并对「用户满意度过高」的场景做告警——太顺的对话往往说明场景不真实。

### 4. 模拟器幻觉（Fabricated Facts）

模拟器编了一个不存在的订单号，Agent 查不到，于是对话陷入死循环。**防法**：`knownFacts` 白名单 + 在 prompt 中要求「不确定就说不确定」；工具侧对不存在的数据返回明确错误，Agent 需要能处理「用户给的信息是错的」。

### 5. 同源偏差（Self-preference）

Agent 与模拟器用同一个模型家族，模拟器更容易接受同源的表达方式，评测结果偏乐观。**防法**：模拟器换模型（不同厂）、或混用脚本模拟器、或人工抽检 10%。

---

## 七、怎样算「测得够多」

### 1. 场景矩阵

不要把 100 条场景都写成同一种。按维度展开：

| 维度 | 取值 |
|---|---|
| 意图 | 退货 / 改地址 / 查物流 / 投诉 / 混合（退货+改地址） |
| 用户类型 | 配合 / 着急 / 健忘 / 对抗 / 打字乱 |
| 信息完整度 | 首轮全给 / 逐步给 / 给错再改 |
| 系统状态 | 正常 / 工具超时 / 工具返回空 / 权限不足 |
| 对话长度 | 2~3 轮 / 6~8 轮 / >10 轮 |

每个格子 1~2 条，用组合覆盖（pairwise）控制总数，比「写 200 个相似场景」有效得多。

### 2. 指标

| 指标 | 定义 | 用途 |
|---|---|---|
| Task Success Rate | `success_condition` 满足的比例 | 核心 |
| Turns to Success | 成功场景的平均轮数 | 效率 |
| Clarification Rate | 每场景平均澄清次数 | 是否啰嗦 |
| Cost per Success | 总 token 成本 / 成功数 | 商业可行性 |
| False Success Rate | 断言通过但人工看是假成功的比例 | 评测本身的质量 |
| Simulator Violation Rate | `revealed` 违规比例 | 模拟器自身是否可信 |

**最后两个指标最容易被忽略**：「评测的可信度」也要被度量。否则你只是在用另一个 LLM 自证。

---

## 八、面试追问

**Q1：为什么不能用单轮黄金集测 Agent？**
Agent 的正确性依赖多轮状态：记住用户给的信息、在正确时机调用工具、不越权。单轮只能测「回答得像不像」，测不出状态管理、澄清策略、失败恢复。多轮评测的本质是用「世界状态 + 工具调用序列」做断言，而不是文本相似度。

**Q2：LLM 用户模拟器最大的风险是什么？**
三个：泄题（把隐藏信息提前给出）、漂移（被 Agent 说服改变目标）、幻觉（编造事实）。工程上靠「JSON 契约 + revealed 白名单 + 终止条件写死 + 脚本模拟器兜底 + 人工抽检」来约束。

**Q3：怎么保证评测可复现？**
1）CI 用脚本模拟器（确定性）；2）LLM 模拟器固定 `temperature=0`、固定模型快照、记录完整 transcript（含随机种子/请求 id）以便回放；3）对 Agent 也做录制回放（磁带），把模型不确定性隔离掉；4）场景是版本化的文件，随 PR 变更。

**Q4：L1~L4 四层断言，哪一层做门禁？**
L1/L2/L3 做门禁（确定性、可解释）；L4 只做趋势监控，除非人工校准过（kappa≥0.6）并且锁定了 judge 的 prompt 与模型版本。把 LLM-as-Judge 直接当 CI 门禁，会导致「改一句 prompt 门禁就飘」。

**Q5：Agent 在多轮里「忘了」前文，怎么断言？**
用 L3 的「重复提问率」与「同一字段澄清次数」；再加一条 L1 的「最终状态必须包含第 2 轮提供的信息」（比如地址取自第 2 轮用户输入）。不要只靠 judge 说「它记得」。

**Q6：成本怎么控？**
模拟器用小模型；限制 `maxTurns` 与 token 预算；场景按 pairwise 精简；夜间探索用便宜模型、白天回归用脚本；失败清理：只对失败场景重跑（记录失败场景集），不要全量重跑。

---

## 结语

用户模拟器的价值不在于「更像真人」，而在于**把多轮对话变成一个可判定、可复现、可规模化的实验**。要做到这一点，核心是三件事：

1. **目标与世界状态解耦**：成功必须落在数据库/工具调用上，而不是模型说「好了」；
2. **模拟器的内部状态外显**：`goal_state`、`revealed`、`stop_reason` 让「用户」的行为可检查，避免假成功；
3. **确定性骨架 + 生成式台词**：CI 走脚本，探索走 LLM，真人只做校准。

做到这三条，你才敢把「多轮 Agent」的改动放进流水线，也才能在面试里讲清楚「我的 Agent 评测不是拿 50 条问题跑一遍命中率」。
