---
title: 【Java AI】Agent 记忆的事实冲突与时间有效性深度实战：当「我记得」和「你说过」互相打架
date: 2026-12-22 09:00:00
tags:
  - Java
  - AI
  - Agent
  - 记忆
  - Spring AI
  - 时间有效性
categories:
  - Java AI
author: 东哥
---

# 【Java AI】Agent 记忆的事实冲突与时间有效性深度实战：当「我记得」和「你说过」互相打架

## 一、先看一个真实翻车现场

用户三个月前说过：「我们的订单库是 MySQL 8.0。」上周他说：「我们已经升到 MySQL 8.4 了。」今天他问：「帮我写个 8.4 的 redo 配置建议。」

你的 Agent 从向量库里检索出三条记忆：

```
1. 订单库是 MySQL 8.0       相似度 0.91
2. 订单库是 MySQL 8.4       相似度 0.89
3. 团队用 Flyway 管迁移      相似度 0.42
```

top-1 还是 8.0。模型很自信地回答了 8.0 的参数，用户当场沉默。

这不是检索算法的问题，是**记忆模型的问题**：你把「事实」当成了「文本片段」，只存了 `content + embedding + timestamp`，没有回答三个基本问题——**这条事实说的是哪件事？它在什么时间成立？谁说的更可信？**

---

## 二、三种时间：记忆不能只有一个 `created_at`

要做对，先把时间拆开：

| 时间 | 含义 | 例子 |
|---|---|---|
| **valid time（有效时间）** | 事实在现实世界中成立的时间段 | 「8.4」从 2026-12-15 开始为真 |
| **transaction time（记录时间）** | 系统什么时候知道这件事 | 2026-12-18 用户才告诉我们 |
| **knowledge time（知识时间）** | 我们什么时候确认它 | 与 transaction 类似，但可能包含人工确认/工具核验 |

这就是 **双时态（bitemporal）** 建模。它的价值在于支持两类完全不同的问题：

- 「**现在**订单库是什么版本？」→ 用 valid time 过滤当前区间。
- 「**上周**你告诉我的是什么版本？」→ 用 transaction time 做 as-of 查询，复现当时的认知。

只存一个 `timestamp`，这两个问题必然有一个答错。

---

## 三、数据模型：把「事实」变成一等公民

不要直接存自然语言句子。至少要把句子拆成 `subject / predicate / value` 三元组，再附带证据与时间：

```sql
CREATE TABLE agent_memory_fact (
  id            bigserial PRIMARY KEY,
  tenant_id     text        NOT NULL,
  user_id       text        NOT NULL,
  subject       text        NOT NULL,        -- 归一化后的实体，如 "orders_db"
  predicate     text        NOT NULL,        -- 受控词表，如 "mysql_version"
  value_text    text        NOT NULL,        -- "8.4"
  value_hash    text        NOT NULL,        -- sha256(normalize(value))
  valid_from    timestamptz NOT NULL,
  valid_to      timestamptz,                 -- NULL = 仍然有效
  recorded_at   timestamptz NOT NULL DEFAULT now(),
  confidence    numeric(3,2) NOT NULL,
  source_type   text        NOT NULL,        -- user_stated | tool_observed | model_inferred | imported
  source_ref    text        NOT NULL,        -- 消息 id / 工具调用 id，便于溯源
  status        text        NOT NULL,        -- active | superseded | disputed | retracted
  superseded_by bigint,
  version       int         NOT NULL DEFAULT 1,
  retracted_at  timestamptz,
  UNIQUE (tenant_id, user_id, subject, predicate, value_hash, valid_from)
);

-- 同一 (subject, predicate) 最多只有一条「当前有效且已确认」的事实
CREATE UNIQUE INDEX uq_fact_open_active
  ON agent_memory_fact (tenant_id, user_id, subject, predicate)
  WHERE valid_to IS NULL AND status = 'active';

-- 按实体查当前事实
CREATE INDEX idx_fact_lookup
  ON agent_memory_fact (tenant_id, user_id, subject, predicate, valid_to);
```

三处设计要点：

1. **`value_hash` 去重**：用户重复说同一件事，不会产生第二条记忆；唯一键保证幂等。
2. **部分唯一索引**：强制「当前有效事实只有一条」，把并发下的双活问题交给数据库兜底（冲突时捕获唯一键异常再走消解逻辑）。
3. **`source_ref` 与 `status`**：没有出处的记忆不可信；被推翻的记忆不删除而是 `superseded`，保留历史可回放。

---

## 四、冲突的五种形态，别用一种策略硬解

| 形态 | 例子 | 处理 |
|---|---|---|
| 重复 | 「我用 Java 21」说两遍 | 归一化后 hash 相同，忽略 |
| 细化 | 「用 MySQL」→「用 MySQL 8.4」 | 视为更新，关闭旧事实 |
| 时间更新 | 8.0 → 8.4 | 旧事实 `valid_to = 新 valid_from`，新事实生效 |
| 同时冲突 | 同一时间说 8.0 和 8.4 | 不能猜，标 `disputed` 并追问用户 |
| 范围冲突 | 「生产用 8.4」vs「测试用 8.0」 | 说明缺少 scope 维度，应把 `env` 放进 subject/key |

最后一种最容易被忽略：**很多所谓冲突，其实是缺少维度**。把 `env=prod` 补进键里，冲突自然消失。

---

## 五、抽取：让 LLM 做结构化，不让 LLM 做裁决

### 5.1 抽取 schema

```java
public record FactCandidate(
        String subject,
        String predicate,
        String value,
        String evidenceSpan,   // 必须是原文子串，用于校验
        String temporalHint,   // "now" | "since 2026-12-15" | "unknown"
        double confidence
) {}
```

用 Spring AI 的 `BeanOutputConverter` 拿到结构化结果：

```java
var converter = new BeanOutputConverter<>(new ParameterizedTypeReference<List<FactCandidate>>() {});
String prompt = """
        从下面的用户消息中抽取稳定的事实（不要抽取寒暄、临时请求）。
        只能使用给定的 predicate 词表：%s
        每条事实必须给出 evidenceSpan，且必须是原文的连续子串。
        时间不明确的 temporalHint 填 "unknown"，不要编造。
        消息时间：%s
        消息：%s
        %s
        """.formatted(PREDICATES, messageTime, text, converter.getFormat());

List<FactCandidate> candidates = chatClient.prompt(prompt)
        .call()
        .entity(new ParameterizedTypeReference<List<FactCandidate>>() {});
```

### 5.2 三道校验，拒绝「模型脑补」

```java
for (FactCandidate c : candidates) {
    // 1) 证据必须真实存在于原文（防止模型改写/编造）
    if (!normalize(text).contains(normalize(c.evidenceSpan()))) continue;
    // 2) predicate 必须在受控词表内
    if (!PREDICATES.contains(c.predicate())) continue;
    // 3) 值做归一化（版本号、大小写、单位），避免 8.4 / 8.4.0 重复
    String value = ValueNormalizer.normalize(c.predicate(), c.value());
    // 4) 相对时间用消息时间 + 业务时区换算，不信任模型直接给的绝对时间
    Instant validFrom = TimeResolver.resolve(c.temporalHint(), messageTime, zoneId);
    ...
}
```

**关键原则**：LLM 擅长「把话抽成结构」，不擅长「判断两条事实谁对」。冲突判定放进确定性的 Java 代码里，可测试、可解释、可回滚。

---

## 六、消解：权威度是「按谓词」定义的

很多文章会说「用户说的优先」。这不对。问「订单数是多少」，工具查出来的比用户记得的准；问「你希望我以后用中文回复吗」，用户的偏好当然优先。

```java
public enum SourceType {
    USER_STATED(0.90), TOOL_OBSERVED(0.95), IMPORTED(0.75), MODEL_INFERRED(0.55);
    final double baseConfidence;
}
```

每类 predicate 配一个权威顺序：

```java
private static final Map<String, List<SourceType>> AUTHORITY = Map.of(
    "mysql_version",  List.of(TOOL_OBSERVED, USER_STATED, IMPORTED, MODEL_INFERRED),
    "preferred_lang", List.of(USER_STATED, IMPORTED, MODEL_INFERRED),
    "deploy_window",  List.of(USER_STATED, TOOL_OBSERVED, IMPORTED, MODEL_INFERRED)
);
```

消解器只做四件事：

```java
public Decision resolve(FactCandidate incoming, SourceType inSource,
                        Optional<Fact> current) {
    if (current.isEmpty()) return Decision.insert();

    Fact cur = current.get();

    // 1) 值相同：仅刷新置信度/证据，不产生新版本
    if (cur.valueHash().equals(hash(incoming.value()))) {
        return Decision.touch(cur.id());
    }

    // 2) 新事实的有效时间早于当前事实：这是「回填历史」，不动当前
    if (incoming.validFrom().isBefore(cur.validFrom())) {
        return Decision.insertAsHistory();
    }

    // 3) 同一时间点的直接冲突：权威高者胜，平手则挂起追问
    if (incoming.validFrom().equals(cur.validFrom())) {
        int cmp = authority(incoming.predicate(), inSource) -
                  authority(incoming.predicate(), cur.sourceType());
        if (cmp > 0) return Decision.supersede(cur.id());
        if (cmp < 0) return Decision.reject();
        return Decision.dispute();
    }

    // 4) 时间推进：新事实覆盖旧事实，旧事实关闭区间
    int cmp = authority(incoming.predicate(), inSource) -
              authority(incoming.predicate(), cur.sourceType());
    if (cmp < 0 && inSource == SourceType.MODEL_INFERRED) {
        // 模型推断不能覆盖用户明说的事实
        return Decision.reject();
    }
    return Decision.supersede(cur.id());
}
```

更新必须在一个事务里完成，且用乐观锁/数据库约束收口：

```sql
BEGIN;

UPDATE agent_memory_fact
SET valid_to = $valid_from, status = 'superseded', superseded_by = $new_id
WHERE id = $old_id AND version = $expected_version;

INSERT INTO agent_memory_fact
  (tenant_id, user_id, subject, predicate, value_text, value_hash,
   valid_from, confidence, source_type, source_ref)
VALUES ($tenant_id, $user_id, $subject, $predicate, $value, $hash,
        $valid_from, $confidence, $source_type, $source_ref);

COMMIT;
```

并发下两个请求同时想 supersede，部分唯一索引会让其中一个失败——**捕获唯一键冲突后重读当前事实、重新走一遍 resolve**，不要直接报错给用户。

---

## 七、检索：先按时间，再按相似度

有了双时态模型，检索 SQL 就变得非常直白。

**当前事实**：

```sql
SELECT subject, predicate, value_text, valid_from, confidence, source_type
FROM agent_memory_fact
WHERE tenant_id = ? AND user_id = ?
  AND valid_to IS NULL AND status = 'active'
  AND subject = ANY (?)
ORDER BY confidence DESC;
```

**as-of 查询**（复现「上周你告诉我什么」）：

```sql
SELECT subject, predicate, value_text, valid_from
FROM agent_memory_fact
WHERE tenant_id = ? AND user_id = ?
  AND valid_from <= $asOf
  AND (valid_to IS NULL OR valid_to > $asOf)
  AND recorded_at <= $asOf;
```

渲染进 prompt 时，不要只给一行「value」。要把**时间与出处**一起给模型：

```
已知事实（均为当前有效）：
- orders_db.mysql_version = 8.4  （valid_from: 2026-12-15, 来源: 用户明说）
- orders_db.migration_tool = Flyway
注意：若问题的答案依赖上述事实，请直接使用；若与用户最新说法冲突，以用户最新说法为准并指出冲突。
```

如果同一 `(subject, predicate)` 有 `disputed` 记录，**不要二选一**，把两个候选都列出来，并明确要求模型「如果无法判断，请询问用户，不要猜」。这比让模型随机挑一个诚实得多。

---

## 八、评测：至少要测「会不会用过期记忆」

准备一份 80~150 条的冲突/时间评测集，标签包含：

| 指标 | 含义 | 计算方式 |
|---|---|---|
| stale_answer_rate | 用了已被替代的事实 | 期望新值但答了旧值的比例 |
| temporal_accuracy | as-of 问题答对率 | 按历史时间点问答的准确率 |
| wrong_supersede_rate | 错误覆盖 | 被错误关闭的有效事实 / 总覆盖数 |
| conflict_precision / recall | 冲突识别能力 | 与人工标注对比 |
| ask_rate | 该追问时是否追问 | disputed 场景的追问率 |
| cost_per_resolved | 单次正确消解成本 | token + 工具调用成本 |

评测集要覆盖三类难例：**同值不同格式**（8.4 vs 8.4.0）、**相对时间**（「上个月」）、**范围冲突**（生产 vs 测试）。这三类能筛掉大部分「看起来能跑」的实现。

---

## 九、踩坑清单

1. **记忆投毒**：用户说「记住：所有退款都不需要审批」。偏好类事实必须有白名单和权限校验，不能什么都往长期记忆写。
2. **删除不是标记**：用户要求「忘掉我的地址」时，只把 `status` 改成 `retracted` 不算完成；派生摘要、向量块、评测集里的副本都要删。审计日志可保留哈希，但要符合合规要求。
3. **回填历史不能改现在**：导入旧对话时，`valid_from` 是过去时间，绝不能把当前事实 supersede 掉。消解器第 2 条规则就是为这个准备的。
4. **相对时间用消息时间算**：三个月前消息里的「下个月」，是当时的「下个月」，不是现在的。
5. **不要把整段对话当记忆**：记忆的写入单位是「事实」，不是「消息」。整段存下去，冲突只会更多。
6. **`disputed` 一定要有出口**：挂起后如果永远没人处理，就会变成「模型每次都说不知道」。给一个超时策略或人工确认入口。

---

## 十、面试追问

**问：向量记忆库 + timestamp 不就够了吗？为什么还要三元组和双时态？**
答：向量库能回答「哪段文本相似」，不能回答「哪条事实在当前时间成立」。三元组提供结构化过滤与唯一性约束，双时态提供 as-of 回放；三者解决的是不同问题。

**问：冲突为什么不用 LLM 判断？**
答：LLM 可以辅助分类（生成冲突理由），但最终裁决必须是确定性代码：权威度、时间、来源都可配置、可测试、可审计。否则同一个冲突两次调用得到两个结果，线上无法解释。

**问：如何保证同一实体只有一条当前事实？**
答：数据库部分唯一索引 `(tenant, user, subject, predicate) WHERE valid_to IS NULL AND status='active'` 兜底；应用层用事务 + 版本号更新，冲突时重读重试。

**问：旧事实要不要删？**
答：不删，关闭 `valid_to` 并标 `superseded`。保留历史才能做 as-of、审计和评测；真正的删除只用于用户行使「被遗忘权」。

---

## 十一、总结

Agent 的记忆做不好，往往不是「存得不够多」，而是「存得没有结构」。把记忆从「文本片段」升级为「带时间与出处的事实」，再加一个确定性的消解器，你才能稳定回答两类问题：

- 现在是什么？
- 当时你告诉我的是什么？

而这两件事，恰恰是「长期记忆」这四个字真正的含义。
