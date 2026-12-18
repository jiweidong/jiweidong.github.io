---
title: 【RAG 进阶】时间维度深度实战：知识有效期、supersede 链与 as-of 检索
date: 2026-12-18 08:00:00
tags:
  - Java
  - AI
  - RAG
  - 知识库
  - 时间语义
categories:
  - RAG
author: 东哥
---

# 【RAG 进阶】时间维度深度实战

## 前言

做企业知识库 RAG，权限、版本、删除、评测这些坑基本都被踩过一遍了：

- 不同部门看到不同文档 → ACL 过滤（后过滤召回不足、下推）；
- 文档更新了 → docId + docVersion、先删后插、CDC 增量；
- 文档被删了 → 墓碑、硬删、对账；
- 回答不准 → 召回评测、引用溯源、幻觉治理。

但还有一个维度经常被忽略：**时间**。

一个很常见的线上问题：

> 用户问「现在 A 产品的企业版报价是多少？」
> 检索召回了两段：2025 年 3 月的报价单（¥199/人/月）和 2026 年 11 月的新报价单（¥239/人/月）。
> 两段语义相似度几乎一样，甚至旧的那段因为标题更规范，排在了前面。
> 模型于是回答：「¥199/人/月」。

看起来像幻觉，其实是**检索没有时间语义**。两份文档都是真的，只是旧的那份在 2026-10-01 就失效了。

再比如：

- 「上个月的退货政策是什么？」——要的是历史版本，不是当前版本；
- 「合同里约定的付款节点是什么时候？」——要按合同生效日解释，不能一律用「现在」；
- 「我们什么时候把最低起订量从 500 改成 1000 的？」——这是沿革问题，需要两个版本都在上下文里。

这些问题都指向同一件事：**知识有生命周期，检索必须知道「在哪个时间点看」。**

这篇讲 RAG 的时间维度：三种时间轴、数据建模、写入与 supersede 链、查询过滤与排序、as-of 检索、时效治理和评测。

## 一、先分清三种时间

很多系统的文档表只有一个 `updated_at`，然后所有时间问题都拿它凑。这不够。至少要区分：

| 时间轴 | 含义 | 例子 |
|---|---|---|
| **valid time（有效时间）** | 知识在现实世界中生效的区间 | 报价单 2026-10-01 起生效，2027-01-01 起被新版本替代 |
| **transaction time（入库时间）** | 这条记录进入我们系统的时刻 | 2026-12-15 才补录的 2025 年报价单 |
| **event time（业务事件时间）** | 业务事件本身发生的时间 | 合同签署日、订单支付日、故障发生时刻 |

只存 `updated_at`（入库时间）会有两个经典错误：

1. **回填数据全部变成「最新」**：12 月补录 2025 年的报价单，`updated_at=2026-12-15`，于是它看起来比 2026-11 的现行版本还新；
2. **无法回答「当时是怎么规定的」**：`updated_at` 是记录被修改的时间，不是规则生效的时间。

**valid time 是回答类问题需要的，transaction time 是审计和 as-of 快照需要的**。两者合起来就是「双时间轴（bitemporal）」，数据仓库里的 SCD Type 2（缓慢变化维）就是这个思路：一行一个版本，用 `valid_from`/`valid_to` 标记生效区间，用版本号/入库时间标记认知时间。

## 二、建模：让每个 chunk 都带时间

### 2.1 文档级（推荐）

建议以「文档版本」为单位建模，chunk 继承父文档的时间属性：

```sql
CREATE TABLE kb_document_version (
  id            BIGINT PRIMARY KEY AUTO_INCREMENT,
  doc_key       VARCHAR(128) NOT NULL,   -- 逻辑文档：product-a-pricing
  version       INT NOT NULL,            -- 1,2,3...
  valid_from    DATETIME(3) NOT NULL,    -- 生效时间（UTC）
  valid_to      DATETIME(3) NOT NULL,    -- 失效时间（开区间），9999-12-31 表示长期有效
  ingested_at   DATETIME(3) NOT NULL,    -- 入库时间（transaction time）
  status        VARCHAR(16) NOT NULL,    -- ACTIVE / SUPERSEDED / RETRACTED
  supersedes    BIGINT NULL,             -- 被它替代的上一版 id
  superseded_by BIGINT NULL,
  authority     TINYINT NOT NULL,        -- 权威级别：法规/合同 > 官方 > 内部 > 会议纪要
  source_uri    VARCHAR(512) NOT NULL,
  content_hash  VARCHAR(64) NOT NULL,
  UNIQUE KEY uk_doc_version (doc_key, version),
  KEY idx_doc_key_valid (doc_key, valid_from, valid_to)
);
```

chunk 表里冗余这几个字段（向量库的 metadata 也一样）：

```
doc_key, doc_version, valid_from, valid_to, ingested_at, authority, status
```

**为什么 chunk 要冗余**：向量检索的过滤发生在向量库侧，如果每次都要回查 MySQL 才能知道有效期，就无法在 ANN 阶段过滤；后过滤会导致召回塌陷（详见权限过滤那篇的讨论，原理相同）。

### 2.2 用半开区间

统一用 `[valid_from, valid_to)`：

- 在 t 时刻有效：`valid_from <= t AND valid_to > t`；
- 新版生效日 = 旧版 `valid_to`，避免出现「两版同时有效」的边界重叠；
- `valid_to` 用 `9999-12-31 23:59:59` 表示长期有效，**不要用 NULL**——NULL 会让 SQL/过滤表达式变复杂，而且很多向量库对 NULL 过滤不友好。

### 2.3 时区

统一用 UTC 存 `DATETIME(3)` / epoch millis。用户说「昨天」时，先在应用层按用户时区换算成 UTC 区间，再进检索。别把本地时间写进库里——夏令时、跨时区会把边界算错。

## 三、写入：新版本来了怎么处理

### 3.1 正常更新：关旧版、开新版，不删除

```sql
-- 事务内
UPDATE kb_document_version
   SET valid_to = :newValidFrom, status = 'SUPERSEDED', superseded_by = :newId
 WHERE doc_key = :docKey AND status = 'ACTIVE' AND valid_to > :newValidFrom;

INSERT INTO kb_document_version (doc_key, version, valid_from, valid_to, ...)
VALUES (:docKey, :version, :newValidFrom, '9999-12-31 23:59:59', ...);
```

然后向量库侧：**新 chunk 插入，旧 chunk 更新 metadata 或删除**。

这里有两种流派：

| 策略 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| 只留当前版 | 旧 chunk 从向量库删掉，只在归档表保留 | 索引小、召回干净 | 无法回答历史问题、无法 as-of |
| 多版本共存 | 每个版本 chunk 都留，靠时间过滤区分 | 支持历史/as-of | 索引变大、过滤必须正确，否则召回旧版 |

更实用的是**混合**：

- 高频访问的「现行版」保留在热搜索引；
- 历史版本放冷索引/归档向量表，按 as-of 查询时才路由过去；
- 到期后（比如 2028 年）再归档。

### 3.2 乱序到达：不能按到达顺序关版本

CDC 延迟、补录、批量导入都会让版本乱序到达。如果按 `ingested_at` 顺序处理：

- 12-15 补录 2025-03 版本，把现行版的 `valid_to` 改成 2026-01-01 → 现行版被错误关闭；
- 正确的做法是按 `valid_from` 排序，重算整条链。

建议写入时做**区间重算**（一个 doc_key 的版本数通常很少）：

```java
@Transactional
public void upsertVersion(DocVersion v) {
    List<DocVersion> chain = repo.findByDocKeyForUpdate(v.docKey()); // SELECT ... FOR UPDATE
    chain.add(v);
    chain.sort(comparing(DocVersion::validFrom).thenComparing(DocVersion::version));

    // 重算 valid_to：每行的 valid_to = 下一行的 valid_from；最后一行为 MAX
    for (int i = 0; i < chain.size(); i++) {
        DocVersion cur = chain.get(i);
        LocalDateTime nextFrom = (i + 1 < chain.size()) ? chain.get(i + 1).validFrom() : MAX_TIME;
        cur.setValidTo(nextFrom);
        cur.setStatus(v.id().equals(cur.id()) ? "ACTIVE" : "SUPERSEDED");
        cur.setSupersededBy(i + 1 < chain.size() ? chain.get(i + 1).id() : null);
        cur.setSupersedes(i > 0 ? chain.get(i - 1).id() : null);
    }
    repo.saveAll(chain);
    indexService.syncChunks(chain);  // 更新向量库 metadata / 删除被覆盖的
}
```

同一 `valid_from` 出现冲突时，用 `authority` + `version` 决定胜者，并记录冲突日志。

### 3.3 撤回与删除

- **撤回（retract）**：不是删除历史，而是把 `valid_to` 设为撤回时刻、`status=RETRACTED`；历史 as-of 查询仍应能看到。
- **删除（erase）**：合规要求（个人信息）下必须硬删，这时历史版本也不能留——这是时间语义的例外，要在合规策略里显式覆盖。
- **legal hold**：法务保留场景不能物理删，只能限制召回。

删除与增量一致性（docId 分区、墓碑、版本双保险）另外有专文，这里只强调：**时间过滤不能代替删除语义**，被撤回的版本在 as-of 查询里也应该不可用（如果撤回是针对当时的知识状态），这要看业务定义——这是最容易被忽略的语义题。

## 四、查询：默认 as-of now，显式 as-of t

### 4.1 两种查询模式

```java
public record TimeContext(Instant asOf, boolean includeHistory) {
    public static TimeContext now(Clock clock) { return new TimeContext(clock.instant(), false); }
}
```

- **current 模式**：`as_of = now`，只取 `[valid_from, valid_to)` 包含现在的版本。绝大多数问答走这里。
- **as-of 模式**：用户问「2026-09 时的政策」，`as_of` 取用户给的时间，取包含该时间的版本。
- **history 模式**：问「政策怎么变的」，需要把整条链或区间内的多个版本都召回，按 `valid_from` 排序给模型。

**关键是默认值**：不要让模型推断「现在是什么时候」，也不要用服务器本地时间随意比较。用注入的 `Clock`，并在 prompt 里明确写上 `当前日期：2026-12-18（UTC）`。

### 4.2 过滤表达式

Elasticsearch（dense_vector）：

```json
{
  "knn": {
    "field": "embedding",
    "query_vector": [ ... ],
    "k": 20,
    "num_candidates": 200,
    "filter": {
      "bool": {
        "filter": [
          { "term": { "status": "ACTIVE" } },
          { "range": { "valid_from": { "lte": "2026-12-18T00:00:00Z" } } },
          { "range": { "valid_to":   { "gt":  "2026-12-18T00:00:00Z" } } }
        ]
      }
    }
  }
}
```

Milvus（expr 字符串）：

```sql
valid_from <= 1797552000 and valid_to > 1797552000 and status == "ACTIVE"
```

PostgreSQL + pgvector：

```sql
SELECT chunk_id, content, embedding <=> :q AS dist
FROM kb_chunk
WHERE valid_from <= :t AND valid_to > :t AND status = 'ACTIVE'
ORDER BY embedding <=> :q
LIMIT 20;
```

Spring AI 的 `FilterExpressionBuilder` 也能拼等价表达式（不同向量库 provider 支持的运算符不同，日期字段建议存 epoch，最稳）。

### 4.3 过滤要在 ANN 之前

这是老问题：**后过滤会塌陷**。如果向量库先搜 top-50 再在应用层滤掉旧版本，而 top-50 里 40 条都是旧版本，最终只剩 10 条，召回率直接崩。

解决：

- 用向量库原生 filter（pre-filter / filter-aware ANN，如 ES 的 `num_candidates`、Milvus 的标量过滤、Qdrant 的 filter）；
- 如果向量库 filter 能力弱，按时间切索引（按月/季度别名），先路由再搜；
- 调大 `num_candidates`/`ef` 补偿过滤带来的候选损失，但要看延迟；
- 评测指标里单独看「过滤后召回率」，不要只看过滤前。

### 4.4 同一事实多版本同时被召回

即使过滤正确，也可能召回多个 `doc_key` 的碎片或同一实体的多个版本（历史模式下）。处理：

1. 按 `(doc_key, attributeKey)` 分组，取 `valid_from` 最接近 as_of 的版本；
2. 去重相同 `content_hash`；
3. history 模式下明确按时间排序，并把时间写进上下文；
4. 给模型时标注「版本 v3，生效 2026-10-01 至 2027-01-01」。

## 五、排序：时间衰减与「以新为准」的边界

有了时间过滤，还要决定排序。常见做法是「语义分 × 时间衰减」：

```java
double ageDays = Duration.between(docValidFrom, asOf).toDays();
double halfLifeDays = 180;
double recency = Math.pow(0.5, ageDays / halfLifeDays); // 每 180 天衰减一半
double finalScore = semScore * (0.5 + 0.5 * recency);
```

或者分档：

| 档位 | 条件 | 系数 |
|---|---|---|
| 现行 | 正在有效期内 | 1.0 |
| 一年内失效 | valid_to 在 1 年内 | 0.85 |
| 1~3 年 | | 0.7 |
| 3 年以上 | | 0.5 |

**但不是所有问题都适合衰减**：

- 「最新报价」→ 要衰减，甚至只取现行版；
- 「政策沿革」「对比去年和今年」→ 不能衰减，要两端都取；
- 「法律/合同条款」→ 「新版优先」要给 `authority` 让路，不能简单按时间；
- 「历史案例」→ 旧的可能是权威来源。

所以先做**查询意图分类**（需要 Java 侧一个轻量分类器或规则）：

```java
enum TemporalIntent {
    CURRENT,          // 只取现行版
    AS_OF,            // 指定时间点
    HISTORY,          // 需要多个版本/沿革
    TIMELESS          // 不涉及时效，正常检索
}
```

再按 intent 选策略，而不是全局开衰减。**让模型决定要不要用旧版本**也可以，但那是第二道闸；第一道闸应该是确定性的规则。

## 六、回答与引用：把时间写进上下文

- prompt 里固定携带 `as_of`（例如「今天是 2026-12-18 UTC」），避免模型用训练截止日期当「现在」；
- 每段上下文带上元信息：`[来源：A产品报价单 v3 | 生效 2026-10-01 至 2027-01-01 | 权威：官方]`；
- 引用里带版本号和有效期，前端可点开看原文；
- 如果 as_of 时间点没有有效版本（例如问 2024 年，但 2024 年之前没有记录）：**不要拿最近版本硬答**，明确说明「该时间没有记录，最早记录是……」，或给出最接近的版本并标注假设；
- 如果检索到的都是已过期版本（`valid_to < now`），走「过期答案」路径：降权、标注「已过期」、或触发回源校验。

## 七、时效治理：TTL 不是删除，是「复验」

知识库最怕「看起来很新，其实早就错了」。建议给每类文档配 **freshness SLA**：

| 文档类型 | 复验周期 | 过期处理 |
|---|---|---|
| 价格/库存 | 1 天 | 自动回源校验，失败则标 stale |
| 政策/流程 | 90 天 | 通知 owner 确认，超期标 stale |
| 合同/法务 | 变更驱动 | 以源系统为准，只读同步 |
| 技术文档 | 180 天 | 定时扫描链接失效/版本号 |

实现上：

```sql
-- 待复验队列
SELECT * FROM kb_document_version
WHERE status = 'ACTIVE'
  AND revalidate_after < NOW()
ORDER BY revalidate_after
LIMIT 100;
```

复验结果三种：

1. **仍有效**：更新 `revalidate_after`，不变；
2. **已更新**：插入新版本（走第三节的 supersede）；
3. **无法确认/源失效**：`status=STALE`（新增状态），检索时默认降权或排除，回答时提示「可能已过期」。

指标：

- `stale_ratio`：被召回的 chunk 中过期/待复验比例；
- `expired_answer_rate`：回答引用了已失效版本的比例；
- `revalidate_lag`：复验队列积压时长；
- `as_of_coverage`：带有效时间元数据的 chunk 比例（应该 100%）。

## 八、评测：时间切片与时间泄漏

普通 RAG 评测集是一条「问题 → 期望文档」。时间维度要多两个字段：

```json
{
  "question": "A 产品企业版报价是多少？",
  "asOf": "2026-09-15T00:00:00Z",
  "expectedDocKey": "product-a-pricing",
  "expectedVersion": 2,
  "expectedAnswerContains": ["199"]
}
```

测什么：

1. **当前问题用 current 模式**：召回是否是现行版本；
2. **历史问题用 as-of**：是否召回当时的版本，而不是现在的；
3. **沿革问题用 history**：是否同时召回 v2/v3 并能说出差异；
4. **无记录的时间点**：是否敢于说「没有」而不是拿错版本；
5. **过期污染**：查询里主动加入已过期但语义更相似的旧 chunk，看系统会不会被它骗。

最重要的陷阱是**时间泄漏（temporal leakage）**：

- 你要评测「2026-09 时系统应该怎么答」，却在今天（2026-12）的语料上跑——那些 2026-10 才入库、但 `valid_from` 写在 2026-09 之前的文档，在当时并不存在；
- 真正的 as-of 需要**双时间过滤**：

```sql
WHERE valid_from <= :t AND valid_to > :t
  AND ingested_at <= :t   -- 只能用当时已经知道的知识
```

如果业务问题是「现在回顾 2026-09 的规定」，那应该只用 valid time（用今天知道的所有版本，取当时生效的那版）；两种语义要在评测集里分开标注，否则指标没有意义。

指标：`as_of_accuracy`（版本是否正确）、`temporal_recall@k`、`stale_in_context_rate`（上下文里混入过期版本的比例）、`history_completeness`（沿革版本覆盖率）。

## 九、常见坑清单

1. **只有 updated_at**：回填数据全变「最新」，历史问题无解；
2. **用 NULL 表示长期有效**：过滤表达式写成 `valid_to IS NULL OR valid_to > t`，忘了后半段就漏召回；
3. **区间边界写反**：`valid_from < t AND valid_to >= t` 会导致边界重叠/漏掉；统一半开区间；
4. **时区混用**：DB 存本地时间、ES 存 UTC，跨时区用户一问就错；
5. **后过滤**：先 top-k 再滤，召回塌陷；
6. **版本链不重算**：乱序到达把现行版关掉，或出现两个 ACTIVE；
7. **撤回当删除**：合规删除要硬删，普通撤回要保留历史（两者语义不同）；
8. **模型自己推断日期**：prompt 里没给 as_of，模型用训练截止日期，答案的时间锚点漂移；
9. **时间衰减全局开启**：沿革/法规类问题被衰减成「只答最新」；
10. **只做 valid time 忽略 transaction time**：评测看似通过，实际用了未来知识。

## 十、面试追问

**Q1：RAG 里为什么要区分 valid time 和 ingestion time？**
valid time 是知识生效区间，回答「当时怎么规定」；ingestion time 是系统何时知道，做审计、回溯、避免时间泄漏。只存一个都会出错。

**Q2：新版本来了，旧版本删不删？**
默认不删，关闭 `valid_to`、标 `SUPERSEDED`，保留历史以支持 as-of/沿革；合规删除或个人数据擦除是例外，要硬删整条链。

**Q3：as-of 查询怎么保证不用到未来的知识？**
双时间过滤：`valid_from <= t < valid_to` 且 `ingested_at <= t`。前者是「当时有效的」，后者是「当时已知的」。

**Q4：为什么时间过滤会导致召回变差？**
后过滤会先取 top-k 再筛，旧版本占满候选；需要在 ANN 阶段过滤（filter-aware search）、增大候选数，或按时间切索引。

**Q5：时间衰减什么时候不能用？**
政策沿革、法规/合同对比、历史案例、需要引用旧版本的场景。应按查询意图分类，而不是全局衰减。

**Q6：过期文档怎么处理？**
不直接删；设 `revalidate_after`，到期待复验，无法确认就标 STALE、降权/排除并在回答里提示，同时监控 `stale_ratio`。

## 十一、小结

- 时间不是 `updated_at` 一个字段：valid time、transaction time、event time 要分开；
- 版本用半开区间 + supersede 链，旧版本默认保留；
- 查询默认 as-of now，显式支持 as-of t 与 history；过滤必须在 ANN 之前；
- 排序用时间衰减只在「要最新」的意图下成立，法规/沿革要让位给 authority 和意图；
- 评测要有时间切片和双时间过滤，避免时间泄漏；
- 过期不是删除，而是复验 + stale 标记 + 降权。

权限决定「谁能看」，版本决定「哪一版是当前」，删除决定「还能不能看」，而**时间决定「在那个时刻，什么是对的」**。把这四件事分开建模，RAG 才能回答那些真正难的问题。
