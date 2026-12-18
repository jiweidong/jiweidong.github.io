---
title: 【Java AI】Agent 工具副作用与补偿事务深度实战：幂等键、Saga 与不可逆操作的兜底
date: 2026-12-18 08:00:00
tags:
  - Java
  - AI
  - Agent
  - 分布式事务
  - 幂等
categories:
  - AI Agent
author: 东哥
---

# 【Java AI】Agent 工具副作用与补偿事务深度实战

## 前言

Agent 计划校验那篇解决的是「计划本身能不能执行」：工具存在、参数合法、依赖无环、预算够。

但真实世界里，Agent 常常是这样一个流程：

1. 查订单（只读）
2. 创建退款单（可补偿）
3. 扣减库存/权益（可补偿或需要回补）
4. 调用支付渠道退款（可补偿，但要拿到渠道流水号）
5. 发短信通知用户（几乎不可逆）

第 4 步超时了，或者模型发现用户其实不符合退款条件，要中止流程。前 3 步已经产生了副作用：退款单已经建了，库存已经扣了，支付渠道可能已经受理了。**你把 Agent 的 plan 标记成失败，不会让现实世界回滚。**

这就是 Agent 工程里最容易被忽略、也最容易出线上事故的一环：**工具副作用的补偿**。

它不是「分布式事务」的简单复用：Agent 的步骤由模型规划、参数由模型生成、执行时间不可预测、还可能中途改计划。这篇讲一套可落地的 Java 方案：工具契约分级、写前日志、幂等键、Saga 补偿、崩溃恢复、不可逆操作的兜底。

## 一、先给工具分级：不是所有工具都能「回滚」

写任何代码之前，先给每个工具声明副作用契约：

```java
public enum SideEffectLevel {
    READ_ONLY,          // 只读，可重试
    IDEMPOTENT_WRITE,   // 写，但同键重试安全（upsert / 幂等接口）
    COMPENSABLE_WRITE,  // 写，可通过另一个工具补偿（撤销/关闭/回补）
    IRREVERSIBLE        // 不可逆（发短信、发邮件、已出票、已发货）
}
```

| 级别 | 例子 | 失败重试 | 中止时需要做的事 |
|---|---|---|---|
| `READ_ONLY` | 查订单、查余额、检索知识库 | 直接重试 | 无需处理 |
| `IDEMPOTENT_WRITE` | 更新草稿、upsert 标签、写日志 | 同幂等键重试 | 通常可覆盖/无需补偿 |
| `COMPENSABLE_WRITE` | 创建退款单、冻结额度、预占库存 | 同幂等键重试 | 调用撤销工具（关闭退款单、解冻、释放库存） |
| `IRREVERSIBLE` | 发送短信/邮件、提交审批、出票、线下发货 | 先查后重试 | 不能回滚，只能人工介入或向前修复 |

写代码之前先问三个问题：

1. 这个工具失败后重试一次，会不会产生第二份副作用？
2. 如果现在要撤销，有没有对应的工具？撤销的参数从哪里来？
3. 一旦执行了，最坏后果是什么？谁需要知道？

没有想清楚第 1 和第 2 个问题，就不要把工具暴露给 Agent。

## 二、为什么不能直接上数据库事务 / 2PC

单库本地事务只能覆盖「同一个 MySQL 实例」内的操作。Agent 调用的工具通常是：

- 经过 HTTP 的独立服务；
- 第三方 API（支付、物流、短信）；
- 可能跨多个系统。

XA/2PC 在这里有几个硬问题：

- 第三方根本不支持 XA；
- 长事务持有锁，Agent 步骤可能相隔几十秒甚至多小时（等人工审批）；
- Agent 的执行顺序是动态的，无法在事务开始前确定要参与的资源；
- 2PC 的协调者故障会造成阻塞。

因此正确的基础模型是 **Saga**：

- 每个步骤 T_i 有一个对应的补偿 C_i（C_i 必须是幂等的）；
- 全部成功 = 业务成功；
- 某一步失败 = 反向调用已成功步骤的补偿；
- **没有隔离性**：补偿期间中间状态对外可见，需要业务上能容忍，或用「状态标记」隔离（比如退款单先置为 `PENDING_CONFIRM` 对业务不可见）。

## 三、核心表结构：Agent 级 Saga 日志

先写日志再执行，是所有事务型系统的铁律。Agent 也一样。

```sql
CREATE TABLE agent_tool_execution (
  id                 BIGINT PRIMARY KEY AUTO_INCREMENT,
  run_id             VARCHAR(64)  NOT NULL,
  step_id            VARCHAR(64)  NOT NULL,
  tool_name          VARCHAR(128) NOT NULL,
  args_hash          VARCHAR(64)  NOT NULL,
  idempotency_key    VARCHAR(128) NOT NULL,
  side_effect        VARCHAR(32)  NOT NULL,
  status             VARCHAR(32)  NOT NULL,  -- PENDING/EXECUTING/SUCCEEDED/FAILED/COMPENSATING/COMPENSATED/COMPENSATION_FAILED
  external_ref       VARCHAR(256) NULL,      -- 下游返回的业务号（退款单号/流水号）
  compensation_tool  VARCHAR(128) NULL,
  result_json        JSON NULL,
  attempt            INT NOT NULL DEFAULT 0,
  lease_owner        VARCHAR(64) NULL,
  lease_until        DATETIME(3) NULL,
  created_at         DATETIME(3) NOT NULL,
  updated_at         DATETIME(3) NOT NULL,
  UNIQUE KEY uk_run_step (run_id, step_id),
  UNIQUE KEY uk_idem (idempotency_key),
  KEY idx_status_lease (status, lease_until)
);
```

几个设计点：

- `UNIQUE(run_id, step_id)`：同一计划步骤只允许一条记录，防止模型重规划时重复建步骤；
- `UNIQUE(idempotency_key)`：这是幂等的第一道保险（数据库层面的去重）；
- `external_ref`：**补偿参数的唯一来源**，不是模型；
- `lease_owner`/`lease_until`：防止多个执行器同时处理同一个步骤；
- `status` 状态机要能覆盖崩溃恢复。

状态机：

```
PENDING ──claim──▶ EXECUTING ──ok──▶ SUCCEEDED
                        │
                        ├──retryable──▶ EXECUTING（attempt+1）
                        ├──fatal─────▶ FAILED ──▶（触发 run 级补偿）
                        └──lease过期──▶ 由恢复 worker 接管

run 级中止：
SUCCEEDED(compensable) ──▶ COMPENSATING ──ok──▶ COMPENSATED
                                   └──fail──▶ COMPENSATION_FAILED（人工/重试）
```

## 四、幂等键：怎么生成、怎么传

### 4.1 生成

幂等键应该由**确定性信息**派生，不能用 UUID：

```java
public static String idempotencyKey(String runId, String stepId, String toolName, JsonNode args) {
    String canonical = canonicalJson(toolName + "|" + args); // key 排序、去空白、统一数字格式
    String hash = sha256Hex(canonical).substring(0, 32);
    return runId + ":" + stepId + ":" + hash;
}
```

为什么不用 UUID？UUID 每次重试都不同，下游无法识别「这是同一次操作」。用 `runId + stepId + argsHash`：

- 同一个 run 的同一个步骤重试 → 同一个键；
- 模型重新规划后步骤 id 变了 → 新键（但 `UNIQUE(run_id, step_id)` 会阻止同 id 覆盖）；
- 参数变了 → 哈希变了 → 新键，等于新操作（这是业务上想要的行为，但会绕过旧的幂等记录，需要确认是否合理）。

更好的做法是：`stepId` 由计划生成后固定，重规划生成新计划时走新的 run 或显式标记 supersede，而不是复用步骤 id。

### 4.2 下游怎么用

下游必须支持其中一个：

- 接收 `Idempotency-Key` 请求头，内部存去重表；
- 业务号由我们生成并传入（如 `refundNo`），下游按业务号唯一；
- 接口本身是 upsert（更新语义）。

如果下游什么都不支持，那这个工具**不能标为可安全重试**。必须在工具适配层自己加去重：例如先查后写、或用一个「本地去重表 + 下游查询」的组合。但这有竞态窗口，要评估。

```java
public interface AgentTool {
    String name();
    ToolContract contract();

    ToolResult execute(ToolContext ctx, JsonNode args);
}

public record ToolContract(
        SideEffectLevel sideEffect,
        boolean retryableOnTimeout,
        String compensationTool,     // null if not compensable
        Duration timeout,
        RiskLevel risk
) {}
```

## 五、Saga 执行器：执行、失败、反向补偿

### 5.1 执行单个步骤

```java
public ToolResult executeStep(PlanStep step, JsonNode args, String runId) {
    String key = IdempotencyKeys.of(runId, step.id(), step.tool(), args);

    // 1. 先落日志（PENDING），唯一键冲突说明已经存在
    ExecutionRecord rec = repo.insertPending(runId, step, args, key);
    if (rec.status() == SUCCEEDED) {
        return rec.result();               // 幂等返回
    }
    if (rec.status() == COMPENSATED || rec.status() == FAILED) {
        throw new IllegalStateException("step already finalized: " + rec.status());
    }

    // 2. 抢租约（CAS），避免多实例并发执行
    if (!repo.tryClaim(rec.id(), workerId, Duration.ofSeconds(30))) {
        throw new LeaseUnavailableException(rec.id());
    }

    // 3. 调用工具，透传幂等键
    try {
        ToolResult result = tool.invoke(ctx.withIdempotencyKey(key), args);
        repo.markSucceeded(rec.id(), result.externalRef(), result.json());
        return result;
    } catch (RetryableToolException e) {
        repo.markRetryable(rec.id(), e.getMessage());
        throw e;
    } catch (Exception e) {
        repo.markFailed(rec.id(), e.getMessage());
        throw new ToolFailedException(e);
    }
}
```

关键点：

- **日志先于副作用**。如果插日志后进程崩了，恢复 worker 会看到 `PENDING/EXECUTING` 并接管；
- 抢租约必须用数据库 CAS（`UPDATE ... WHERE status='PENDING' AND lease_until < NOW()`），不要只用 Redis 锁；
- 成功时一定保存 `externalRef` 和结果，供补偿使用。

### 5.2 补偿

```java
public void compensateRun(String runId) {
    // 逆序，只补偿已成功的、可补偿的步骤
    List<ExecutionRecord> done = repo.findSucceededCompensable(runId);
    done.sort(Comparator.comparing(ExecutionRecord::stepSeq).reversed());

    for (ExecutionRecord rec : done) {
        // 幂等：已经补偿过就跳过
        if (rec.status() == COMPENSATED || rec.status() == COMPENSATING) {
            continue;
        }
        // 不可补偿的步骤单独记录，交给人工
        if (rec.sideEffect() == IRREVERSIBLE) {
            repo.markManualIntervention(rec.id(), "irreversible step on aborted run");
            continue;
        }
        Tool compensation = tools.get(rec.compensationTool());
        JsonNode compArgs = compensationArgsFrom(rec); // 只用日志里的 externalRef，不让模型生成

        repo.tryStartCompensating(rec.id(), compensation.name());
        try {
            compensation.invoke(ctx.withIdempotencyKey("comp:" + rec.idempotencyKey()), compArgs);
            repo.markCompensated(rec.id());
        } catch (Exception e) {
            repo.markCompensationFailed(rec.id(), e.getMessage());
            // 交给补偿重试 worker / 工单
        }
    }
}
```

`compensationArgsFrom(rec)` 是重点：**补偿参数从执行日志里的 `externalRef` 和原始参数派生，而不是让 LLM 重新生成**。让模型生成「要退多少钱/退哪一笔」既不可靠，也有提示注入风险。

### 5.3 补偿的顺序与 pivot

- **逆序补偿**：先补偿最后成功的步骤，再往前；
- **pivot（分界点）**：某些业务里，一旦第 N 步成功，整个流程就不能再回滚（例如已出票、已发货）。pivot 之后的步骤只能「向前修复」：

```
T1 预占 → T2 创建退款单 → T3 支付退款（pivot） → T4 通知
失败点在 T2：逆序补偿 T1
失败点在 T4：T3 已成功，不能退；只需重试 T4 或人工补发
```

把 pivot 显式标在计划里，比失败后再由模型判断「能不能回滚」安全得多。

## 六、崩溃恢复：三种孤儿状态

Agent 执行器可能在任何时刻挂掉。恢复 worker 要能处理：

### 6.1 `PENDING` 但租约已过期

说明还没来得及执行（或刚抢到租约就挂了）。处理：重新抢占执行，使用同一个幂等键。

### 6.2 `EXECUTING` 但租约过期、结果未知

最危险的情况：下游可能已经成功，但我们没收到响应。

- 如果工具支持按幂等键/业务号查询（一定要尽量支持）：先查，查到了就标记 SUCCEEDED 并保存 `externalRef`；没查到再用同一个幂等键重试；
- 如果不支持查询：只能重试同键，依赖下游幂等；这就是为什么「幂等」是硬要求。

```java
public void recoverOrphan(String runId) {
    for (ExecutionRecord rec : repo.findExpiredLeases(runId)) {
        Optional<ToolResult> existing = tools.get(rec.toolName())
                .queryByIdempotencyKey(rec.idempotencyKey());
        if (existing.isPresent()) {
            repo.markSucceeded(rec.id(), existing.get().externalRef(), existing.get().json());
        } else {
            // 重新执行（同键）
            executeStep(rec.toStep(), rec.args(), runId);
        }
    }
}
```

### 6.3 `COMPENSATING` 卡住

补偿调用也可能超时。补偿任务本身要幂等，并允许重复执行；如果多次失败，标记 `COMPENSATION_FAILED` 并创建人工工单，不能静默丢弃。

## 七、不可逆操作：只能前置拦截，不能事后补救

短信、邮件、Push、出票、发货、打款——这些一旦发生就无法「撤回」。对它们只有三个手段：

1. **前置审批/确认**：`risk=HIGH` 的工具要求 HITL 审批（或至少业务规则校验）；
2. **前置校验 + dry-run**：先调校验接口，再真正执行；
3. **事后对账 + 人工处置**：承认不可逆，建立「已发生清单」，人工沟通/补偿（比如发错短信后发更正短信，发错货走退货）。

代码上，把 `IRREVERSIBLE` 工具强制标为 `requiresApproval=true`，并在 run 中止时输出人工工单：

```java
if (step.contract().sideEffect() == IRREVERSIBLE && step.contract().risk() == RiskLevel.HIGH) {
    requireApproval(run, step);   // 记录审批人、时间、理由
}
```

## 八、和「重试预算」如何分工

Agent 失败重试和补偿是两个不同的机制，判断边界要清楚：

| 情况 | 处理 |
|---|---|
| 网络超时、5xx、限流 | 可重试（同幂等键，受重试预算约束） |
| 参数错误、余额不足、业务规则拒绝 | 不重试，触发补偿/中止 |
| 部分成功（批量接口 items 里有成功有失败） | 记录子项状态，只重试失败子项 |
| 结果未知（超时后未确认） | 先查后重试，仍未知则交给恢复 worker |
| 模型决定「换一个工具再试」 | 不自动补偿；先看原步骤状态，避免重复副作用 |

批量接口是常见坑：`batchRefund(ids)` 返回 200 但其中 3 条失败，如果你把整个步骤标成 FAILED，补偿时会把另外 7 条也退掉。正确做法是**按 item 记录**：

```java
for (ItemResult item : result.items()) {
    repo.upsertItem(rec.id(), item.id(), item.success() ? "SUCCEEDED" : "FAILED", item.externalRef());
}
```

run 中止时，只补偿成功的 item。

## 九、反模式清单

1. **让 LLM 决定要不要补偿**。补偿是确定性规则：run 被标记失败/取消、且存在可补偿步骤，就补偿。LLM 可以提议，但不能执行资金类操作。
2. **让 LLM 生成补偿参数**。「把刚才那笔退款撤了」——模型可能编造金额或订单号。必须用日志里的 `externalRef`。
3. **所有工具都标可补偿**。发短信、出票不能补偿，硬标只会掩盖问题；最终补偿失败、用户已经收到错误信息。
4. **没有幂等键就重试**。超时重试可能重复扣款、重复退款。下游不支持幂等时，先在适配层做「查-写」或业务号唯一约束。
5. **只写结果日志，不写执行前日志**。崩溃后无法知道步骤是否执行过。
6. **补偿不设重试/工单**。补偿失败被吞掉，账目永远不平。
7. **忽略中间状态可见性**。补偿期间订单看起来像成功，用户/客服会误判；需要用状态字段隔离（`PENDING_CONFIRM`、`VOIDING`）。
8. **把「补偿成功」当成「业务没发生」**。补偿是另一笔操作，会有手续费、时间差、通知已发等残留影响；对账要能识别。

## 十、可观测：四个指标 + 每日对账

```java
// Micrometer 示例
meterRegistry.counter("agent.compensation.total", "tool", toolName, "result", "ok|failed");
meterRegistry.gauge("agent.saga.orphan", repo.countByStatus("EXECUTING", expiredOnly));
meterRegistry.timer("agent.compensation.latency", "tool", toolName);
meterRegistry.counter("agent.tool.manual_intervention", "reason", reason);
```

建议监控：

| 指标 | 说明 |
|---|---|
| 补偿率 | 补偿次数 / 成功 run 数，突增说明计划质量或下游稳定性下降 |
| 孤儿数 | 过期租约且状态不确定的记录数，应该趋近 0 |
| 补偿失败数 | 需要人工介入；必须告警 |
| 不可逆操作人工工单数 | 每周复盘，看是否本可前置拦截 |

再加一个**每日对账任务**：对每个 run，把 `SUCCEEDED` 的工具执行记录与下游业务系统按 `externalRef` 对一遍，找出「我们以为失败但下游成功」或反过来的情况。Agent 系统的可观测不能只看「run 成功率」，要看**副作用账本是否平**。

## 十一、面试追问

**Q1：为什么不用 2PC/XA？**
外部工具不支持、事务时间长、Agent 步骤动态、协调者单点/阻塞；Saga 更适合长流程和外部系统，代价是没有隔离性。

**Q2：Saga 的补偿一定成功吗？**
不保证。补偿本身可能失败，所以补偿要幂等、可重试、有失败状态和人工工单；不可逆操作只能前置拦截。

**Q3：幂等键怎么生成？为什么不能用 UUID？**
必须确定性、可跨重试复用：`runId + stepId + tool + argsHash`。UUID 每次不同，下游无法识别重复请求。

**Q4：执行器在调用工具后崩溃，怎么知道下游是否成功？**
先按幂等键/业务号查询；查到就标记成功，查不到再用同键重试。这也是要求下游支持幂等或查询的原因。

**Q5：Agent 重新规划了步骤，怎么避免重复副作用？**
步骤 id 与计划版本绑定；重规划生成新版本/新 run 时要显式处理旧步骤。不能简单复用 stepId 或用新幂等键重放旧操作。

**Q6：批量接口部分成功怎么处理？**
按 item 粒度记录成功/失败和 `externalRef`，只重试失败项、只补偿成功项；不能整批标记。

**Q7：补偿参数能不能让模型生成？**
不能用于资金/不可逆操作。必须从执行日志的 `externalRef`、原始参数确定性派生，模型只能建议。

## 十二、小结

- 先给工具分级：只读、幂等写、可补偿写、不可逆；没有补偿工具的工具不能标 `COMPENSABLE`；
- 用数据库事务（本地）保证「写执行日志 + 抢租约」的原子性，用 Saga 处理跨系统副作用；
- 幂等键确定性生成并透传下游；日志先于副作用；`externalRef` 是补偿参数的唯一来源；
- 崩溃恢复处理三类孤儿：`PENDING`、`EXECUTING`、`COMPENSATING`；
- 不可逆操作只能前置审批/校验，事后靠对账和人工；
- 和重试预算的分工：可重试错误才重试，业务拒绝直接进入补偿；批量接口按 item 记账。

Agent 的能力上限由模型决定，但它的**可信上限由副作用治理决定**。一个不能可靠撤销、不能对账、崩溃后会重复扣款的 Agent，能力再强也不能上生产。
