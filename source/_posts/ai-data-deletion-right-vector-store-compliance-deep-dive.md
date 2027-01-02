---
title: 【AI 安全】删除权落地深度实战：向量库、记忆、缓存与备份里「真的删掉了」吗
date: 2027-01-02 08:00:00
tags:
  - AI
  - 安全
  - 合规
  - RAG
  - Java
categories:
  - AI 安全
author: 东哥
---

# 【AI 安全】删除权落地深度实战：向量库、记忆、缓存与备份里「真的删掉了」吗

## 前言

用户注销账号，客服答复「您的数据已删除」。这是最危险的一句话。

在传统 CRUD 系统里，「删除」通常是明确的：几行 `DELETE`，一个 `deleted_at`，完事。但在 AI 应用里，同一个用户的数据可能同时躺在至少八个地方：

关系库里的会话、向量库里的 chunk 与 embedding、Agent 的长期记忆、语义缓存、Prompt 与响应日志、Trace、评测/微调数据集、备份，以及——最容易被忘的——**第三方模型供应商的滥用监控日志**。

而其中至少三个地方**没有真正的「删除」操作**：

- 向量库是逻辑删 + 后台 compaction，删掉不等于立刻不可读，也不等于磁盘回收；
- 语义缓存命中的是「相似问题的旧答案」，用户数据删了，答案还能被「复活」出来；
- Kafka 这类事件流按时间切段，**无法定址删除单条记录**。

这不是理论问题。GDPR 第 17 条的删除权（Right to erasure）、国内《个人信息保护法》的删除请求权，都要求「可证明地、在合理时限内」让个人数据不可再被处理。而「我记得我删了」不构成证明。

这篇从工程角度讲清楚：数据在哪里、每处的删除语义是什么、怎么编排、怎么证明、以及怎么用合成探针验证。

> 说明：以下只谈工程实现，不构成法律意见；响应时限、留存期、例外情形（如法定保留、争议处理）请以合规口径为准。

## 一、先画数据资产地图

删除权落地的第一步不是写代码，是**列清单**。没有地图，删除永远是不完整的。

| 存储 | 典型内容 | 删除语义 | 物理清除时延 | 验证方式 |
|---|---|---|---|---|
| 关系库（MySQL） | 用户、会话、消息 | `DELETE` / 分区 `DROP` | 立即（行删）；空间不回收 | 精确查询 `count(*)` |
| 向量库（ES / Qdrant / Milvus / pgvector） | chunk、embedding、metadata | 逻辑删 + segment compaction | 分钟~小时 | filter 查询 count |
| Agent 记忆（摘要/画像） | 自然语言画像、偏好 | **需要重写**，不是删一行 | 分钟 | 读回并检查 |
| 语义缓存 | query embedding → response | 失效 / 按 subject 打标删除 | 立即（若按租户打标） | 故意命中测试 |
| Prompt / 响应日志 | 原文、tool calls | 分区 `DROP` / 加密擦除 | 小时~天 | 采样检查 |
| Trace（OTel） | 内容可能被 opt-in 捕获 | TTL + 重写历史 | 天 | 字段抽样 |
| Kafka 事件流 | 领域事件 | **无法逐条删**；靠保留期或墓碑+compaction | 取决于 retention | 分区扫描 |
| 备份 | 全量快照 | **不能追溯删除** | 取决于备份保留期 | 恢复演练 |
| 评测/微调数据集 | 对话样本 | 从数据集中剔除 + 记录版本 | 天~周 | 数据集 diff |
| 第三方模型 API | prompt / 滥用监控 | 厂商零保留 + 删除协议 | 30 天~不可控 | 合同/日志审计 |

看这张表就能明白为什么「一个 `DELETE` 搞定」是幻觉：**每一列的语义都不一样，没有任何事务能覆盖它们**。

## 二、三个最难的存储

### 2.1 向量库：为什么「删了还在」

以 ES 为例，`delete_by_query` 本质是：给命中的文档打一个 `_deleted` 标记，然后等 segment merge 时物理丢弃。这期间：

- 带 `refresh=true` 之后，普通 `term` 查询看不到它了 → 应用层「看起来删了」；
- 但磁盘上的原始向量还在，直到段合并；
- HNSW 图里的节点是在 merge/重建时才会真正摘除，所以**指标可能显示已删，但检索图里仍残留边**，极端情况下影响召回质量；
- `_id` 路由的文档如果指定了 routing，而你的删除条件没带 routing，会用错误的 shard 去找一圈——`delete_by_query` 不依赖 routing，但自己写的心跳脚本常常依赖。

pgvector 的问题另一头：HNSW 索引里被删的 tuple 靠 `VACUUM` 回收，大量删除后会看到「索引变大而表变小」的现象，需要 `REINDEX` 或重建。

Qdrant/Milvus 有显式的 compaction 触发，但也需要等优化器跑完。

工程结论：

1. **删除必须带 `refresh=true`（至少一次）然后立刻做 count 校验**，否则验证查询会因为 refresh 延迟而漏报。
2. **验证要带真实 filter**：`tenant_id + subject_id` 的 metadata 过滤必须在索引里可下推，否则 count 是「扫全表」——慢，但能查。
3. **记录 compaction 水位**：把「逻辑删时间」「物理清理时间」分开统计。前者是 SLA，后者是运维指标。

```java
// ES 侧：删除 + 立刻校验（8.x Java client 形态示意）
DeleteByQueryRequest req = DeleteByQueryRequest.of(d -> d
        .index("rag_chunks")
        .query(q -> q.bool(b -> b
                .filter(f -> f.term(t -> t.field("subject_id").value(subjectId)))
                .filter(f -> f.term(t -> t.field("tenant_id").value(tenantId)))))
        .conflicts(Conflicts.Proceed)      // 版本冲突不中断整体删除
        .refresh(true)
        .slices(2)                         // 大索引分批并行，注意 throttling
);

BulkByScrollResponse resp = client.deleteByQuery(req);
long remaining = client.count(c -> c
        .index("rag_chunks")
        .query(q -> q.term(t -> t.field("subject_id").value(subjectId)))).count();
if (remaining != 0) {
    metrics.increment("deletion.vector.residual", remaining);
}
```

注意 `conflicts(Proceed)`：删除期间有写入并发时，不加这个会抛 `VersionConflictException` 中断整个请求，然后你的删除任务就永远停在半路。

### 2.2 记忆：要重写，不是删除

Agent 的「长期记忆」本质是**模型生成的总结**，比如：

> 用户叫张三，身份证号 11xxx，是一家医疗公司 HR，预算 50 万，偏好按季度签约。

用户要求删除自己的数据。但这条记忆里同时包含他本人、公司、以及其他人的信息。删除整条会丢掉业务上下文；只删「张三」两个字，摘要就散了。

工程解法是**溯源重建**：

- 每条记忆保存 `source_message_ids`（哪些消息生成的）和 `generator_version`；
- 删除时把被删消息从来源集合里剔除，然后**用同一个 prompt 版本重新生成摘要**；
- 生成失败就退化为「删除整条记忆」，并记录 `memory_degraded=true`；
- 千万不要让「摘要」成为无法追溯的黑盒——它一手数据一份、不可审计、无法删除。

```java
public record MemoryEntry(
        String memoryId, String subjectId,
        List<String> sourceMessageIds,   // 溯源：这份记忆由哪些消息生成
        String content,
        int generatorVersion,
        Instant updatedAt) {}
```

对应 `DELETE` 流程：删除消息 → 查 `source_message_ids` 命中该消息的记忆 → 过滤来源 → 有剩余则重生成 → 没有剩余则删除。这些都是异步的，但**必须在一个可重放的 job 里**，不能散在业务代码里。

### 2.3 事件流：Kafka 里无法逐条删

Kafka 的段（log segment）是只追加、按时间保留的，**没有「按 key 删一条」的操作**。可选方案：

| 方案 | 做法 | 适用 |
|---|---|---|
| 不落个人数据 | 事件里只放 `subject_id` 引用，PII 留在受控库里 | **首选** |
| 加密擦除 | 事件体用 per-subject DEK 加密，删密钥即不可读 | 已落盘、无法改设计 |
| 保留期 | 缩短 retention，等它自然过期 | 分钟级场景（retention=1 天） |
| 墓碑 + compaction | `compact` topic 写 tombstone | 仅 KV 快照型 topic，且必须 compaction 已开 |

这里没有技巧，只有设计：**个人数据不要进不可变流**。这是唯一稳定的答案。

## 三、加密擦除：唯一能覆盖备份的武器

备份是最难的部分：全量快照的保留期通常是 7~30 天，你不可能为了删一个用户去重写所有快照。行业通用解法是**加密擦除（crypto-shredding）**：

- 每个 subject 一个数据密钥（DEK），由 KMS 的主密钥（KEK）包装；
- 敏感字段用 DEK 加密落盘（应用层字段级加密，不是磁盘加密）；
- 删除时**销毁 DEK**——数据仍然在备份里，但没有任何人（包括运维）能解密；
- 备份恢复后，因为 KEK 层记录了「此 DEK 已销毁」，解密会失败 → 数据天然是「不可处理的」。

```java
public interface SubjectKeyService {

    /** 首次写入前创建并缓存 DEK；同一个 subject 永远拿到同一个 */
    SubjectKey getOrCreate(String tenantId, String subjectId);

    /** 删除：销毁 DEK。之后所有解密必须失败，且不可逆 */
    void destroy(String tenantId, String subjectId);

    byte[] encrypt(SubjectKey key, byte[] plaintext);
    byte[] decrypt(SubjectKey key, byte[] ciphertext); // 已销毁 → 抛 KeyDestroyedException
}
```

几个关键点，踩错一个就白做：

1. **销毁的必须是 DEK，不是 KEK**；销毁 KEK 会连带整个租户，甚至全站。
2. **KMS 的 key version 要一起删**。只删「当前版本」，旧版本仍可解密历史备份。
3. **性能**：字段级加密 + KMS 调用是热点。做法是按 subject 缓存 DEK（Caffeine + 短 TTL），KMS 调用只在 cache miss；DEK 本身用 KEK 加密后存库，避免每次 RPC。
4. **不要用同一把 DEK 覆盖多个 subject**——那删除就变成连坐。
5. **密钥销毁要有审计与双人复核**，因为不可逆。这属于「高危操作」，和删库一个级别。

加密擦除的局限也要诚实说明：它只保护「落盘的静态数据」；已经解密到内存/缓存里的，得靠缓存失效和 TTL；已经发给第三方的，得靠对方的删除流程。

## 四、删除编排：状态机，不是 try-catch

删除不是一个操作，是一组跨系统动作。它具备分布式事务的所有特征，但没有分布式事务可用。所以用**状态机 + 幂等 + 补偿**。

```sql
CREATE TABLE deletion_request (
  id            BIGINT PRIMARY KEY AUTO_INCREMENT,
  tenant_id     VARCHAR(64)  NOT NULL,
  subject_id    VARCHAR(128) NOT NULL,
  status        VARCHAR(16)  NOT NULL,  -- PENDING / RUNNING / PARTIAL / DONE / FAILED
  requested_at  DATETIME(3)  NOT NULL,
  deadline_at   DATETIME(3)  NOT NULL,  -- SLA 截止
  finished_at   DATETIME(3)  NULL,
  version       INT          NOT NULL DEFAULT 0,
  UNIQUE KEY uk_subject(tenant_id, subject_id, status)
) ENGINE=InnoDB;

CREATE TABLE deletion_step (
  request_id   BIGINT      NOT NULL,
  step_name    VARCHAR(64) NOT NULL,     -- mysql / vector / memory / cache / kafka / backup
  status       VARCHAR(16) NOT NULL,     -- PENDING / DONE / FAILED / SKIPPED
  attempts     INT         NOT NULL DEFAULT 0,
  detail       JSON        NULL,          -- 删除条数、残留数、耗时
  updated_at   DATETIME(3) NOT NULL,
  PRIMARY KEY (request_id, step_name)
) ENGINE=InnoDB;
```

编排器长这样（用虚拟线程是因为每个 step 都是 IO 密集）：

```java
@Component
public class DeletionOrchestrator {

    private final Map<String, DeletionStep> steps;   // 按名称注入，顺序即执行顺序
    private final DeletionStepRepository repo;
    private final DeletionLedger ledger;

    public void execute(DeletionRequest request) {
        for (DeletionStep step : orderedSteps()) {
            if (step.isNoop(request)) { continue; }
            StepStatus st = repo.lockAndLoad(request.id(), step.name());   // SELECT ... FOR UPDATE
            if (st.isDone()) { continue; }                                 // 幂等：重跑不重做

            try {
                StepResult result = step.delete(request);                  // 必须幂等
                repo.markDone(request.id(), step.name(), result.detail());
            } catch (Exception e) {
                repo.markFailed(request.id(), step.name(), e);
                // 不中断：部分失败也要把其他系统删掉，最后统一判定 PARTIAL
                log.warn("deletion step failed, request={} step={}", request.id(), step.name(), e);
            }
        }
        request.finish(repo.allDone(request.id()) ? Status.DONE : Status.PARTIAL);
        ledger.append(request);                                            // 只追加，带哈希链
    }
}
```

设计要点：

- **步骤幂等**。重跑一次整个流程不能多删/报错。删除操作天然幂等（不存在就更成功），但「重置摘要」不是，所以要在 step 内部记录 `generator_version`。
- **不中断**。一个 store 挂了，其他 store 也要删完，最后状态是 `PARTIAL`，进重试队列。
- **原子性靠幂等 + 重放**，不靠事务。`status` 用乐观锁防并发重入。
- **deadline 与告警**：`PARTIAL` 超过 24 小时未收敛就告警，因为那是真正无法证明合规的状态。

## 五、证明：删除收据与哈希链

「我们删了」需要证据。最小可用方案：

```java
public record DeletionReceipt(
        String requestId,
        String tenantId,
        String subjectIdHash,        // 不存明文 subject，防收据本身成为数据源
        List<StepEvidence> steps,    // 每个存储：标识、计划删除数、实际删除数、校验残留、时间
        Instant completedAt,
        String prevHash,             // 上一条收据的哈希 → 链
        String thisHash) {}
```

`thisHash = sha256(prevHash + canonicalJson(receiptWithoutHash))`。每日把最后一条的哈希外部锚定（对象存储 WORM 桶、或者写进只追加表并单独授权），就能证明「哪些删除在什么时候确实验证过」，且事后无法悄悄改。

另外，**审计日志本身要脱敏**：审计只记录「删了什么类型的对象、多少条」，不记录被删内容——否则审计表成了新的 PII 仓库。

## 六、验证：不要相信自己的代码，要用探针

这套东西最怕「以为删了」。所以我推荐**合成探针（ghost probe）**：

1. 准备一批测试租户，写入带有唯一可搜索 token 的合成 PII（例如 `DELETEME-7f3a2c`），token 在向量、摘要、日志里都能被搜到；
2. 触发删除流程；
3. 用这个 token 去搜每一个 store：向量库 count、关系库、缓存（故意问一个会命中缓存的问题）、trace 后端；
4. 任何一处 count > 0 → 告警，并说明是哪一层漏了。

这套探针每月跑一次，比任何文档都可信。它还能顺带发现第 4 个坑：**语义缓存**。

举个真实的失败形态：用户数据删了，但三天前另一个用户问了几乎一样的问题，语义缓存里存着带这个用户姓名的答案，相似度 0.94 命中了 → 答案「复活」。解法是把缓存条目标上 `subject_ids`，删除时按 subject 打掉；或者更彻底：**缓存内容里不允许出现个人数据**（生成时就脱敏）。前者需要缓存支持按标签删，后者需要生成侧配合。两者都做不到，就别用跨用户的语义缓存。

## 七、合规之外的真正收益

做这套东西之前，我心里也觉得「这是法务的需求」。做完之后发现，它顺手解决了几件很实在的事：

- **数据资产可见**：那张地图逼出了三个没人知道的日志副本；
- **缓存与记忆可控**：能按 subject 删除，就能按 subject 失效——脏数据污染时你能一分钟恢复；
- **成本下降**：日志/向量的留存期明确之后，三个月前的 chunk 该清就清，存储账单肉眼可见地掉。

删除能力本质上是**数据的可治理性**。你不能删的数据，你也不能信任它。

## 八、面试追问

**Q1：为什么向量库删了还能被搜到？**
因为删除是逻辑删（打标记），物理清在 segment merge / compaction 之后。`refresh` 之后普通查询看不到，但磁盘与索引图里的残留要到合并才消失；如果删除条件没带 tenant/subject filter，或者验证查询没 refresh，就会表现为「残留」。

**Q2：备份里的数据怎么删？**
做不到「追溯删除」，所以用加密擦除：per-subject DEK，删除即销毁密钥。备份还在，但不可解密。要求是字段级加密，并且 key version 一起销毁。

**Q3：Kafka 里怎么删一个用户的消息？**
基本做不到。段是追加的，按时间切。只能缩短 retention、或者用 crypto-shredding、或者一开始就不要把 PII 放进事件流。

**Q4：删除和「匿名化」的区别？**
删除是数据不可再用；匿名化是让数据不再可识别到个人。工程上匿名化更危险——**伪匿名不是匿名**，把 `subject_id` 换成哈希，只要还能和别的表 join 回去，就还是个人数据。真正的匿名化要求不可逆、不可关联、不可推断。

**Q5：为什么不干脆全部物理删，别搞加密擦除？**
因为备份、WORM 日志、不可变事件流这三类存储不支持定址删除。要么重写历史（成本极高，而且破坏审计完整性），要么在写入时就按 subject 加密。

**Q6：怎么向审计证明删干净了？**
三层：一是删除收据（每个 store 的计划数/实际数/残留校验/时间），二是哈希链 + 外部锚定，三是独立的合成探针定期扫。收据证明「过程做过」，探针证明「结果成立」。

## 小结

删除权在 AI 应用里之所以难，是因为数据被**复制、派生、缓存、加密、归档**了太多次，而每一次复制都带走了「可删除性」。

所以正确的顺序是反过来设计：

1. **能不能不存**（Kafka 里不放 PII、缓存里不放个人数据、评测集用合成数据）；
2. **必须存的话，能不能按 subject 加密**（为加密擦除留后路）；
3. **再不行，才做删除编排**（状态机 + 幂等 + 分区 drop）；
4. **最后才是证明层**（收据、哈希链、探针）。

这套东西的投入不小，但它换来的不只是合规——是「我能随时、完整、可验证地让某一份数据消失」这个能力。在 Agent 会长期记住用户的世界里，这个能力比多一个功能更接近底线。
