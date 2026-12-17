---
title: 【Java AI】RAG 增量索引与删除一致性深度实战：CDC 到向量库、墓碑传播与最终一致对账
date: 2026-12-17 08:00:00
tags:
  - Java
  - AI
  - RAG
  - CDC
  - 向量库
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】RAG 增量索引与删除一致性深度实战

## 前言

RAG 的第一版往往是「每天凌晨全量重建」：把知识库 dump 出来，切块、embedding、写进向量库，查的永远是昨天的数据。业务跑起来之后，三个问题立刻出现：

1. **新鲜度**：客服改了话术，一小时后用户还在听到旧答案。
2. **删除不生效**：文档下架了，但向量库里还有它的 chunk，模型照样引用——这是合规事故，不是体验问题。
3. **成本**：全量重建的 embedding 费用和耗时随文档量线性增长，几十万篇就不现实了。

于是要做增量。增量听起来简单——「变更事件来了就更新对应的 chunk」，但真正写起来每个环节都在出问题：CDC 事件顺序乱、重复消费、删除和更新的竞态、chunk 数量变化导致残留、权限变更只改元数据、批量重建时查询打在新旧两个索引上……

这篇把「CDC → 向量库」的增量索引链路拆开，重点讲**顺序、幂等、删除传播与对账**。

## 一、先定边界：RAG 索引和普通 CRUD 索引的区别

| 维度 | 普通业务表 | 向量库索引 |
|---|---|---|
| 主键 | 业务 id | chunk id（`docId#chunkNo`） |
| 一条源记录对应 | 1 行 | N 行（N 随切块变化） |
| 更新语义 | 整行覆盖 | 「先删旧 chunk 再插新 chunk」，不是整行覆盖 |
| 删除语义 | 物理删行 | 需要墓碑 + 级联删除所有 chunk |
| 顺序要求 | 同主键有序 | 同 docId 必须有序（否则旧版本回写） |
| 可见性 | 事务提交即见 | 异步，最终一致（refresh 间隔/合并） |

**最重要的一条**：向量库没有「事务性多文档替换」。你没法原子地「删掉 docId 的 40 个旧 chunk 并插入新的 35 个」。所以必须用**版本号 + 状态机**在应用层保证。

## 二、链路设计：从 binlog 到向量库

```
MySQL binlog
   ↓ (Canal / Debezium)
Kafka topic: kb.doc.change   (key = docId)
   ↓
Java 索引器 (单消费者组，按 docId 分区有序)
   ↓
┌──────────────┐     ┌──────────────┐
│ 文档元数据表  │ ←→  │ Embedding 服务│
│ (MySQL/ES)   │     └──────────────┘
└──────────────┘
   ↓
向量库 (ES dense_vector / Qdrant / Milvus / pgvector)
   ↓
查询服务（读 alias）
```

### 2.1 事件模型

```java
public record DocChangeEvent(
        String eventId,          // UUID，幂等用
        String docId,
        long docVersion,         // 业务版本：UPDATE_TIME 的毫秒值 + 递增序号
        ChangeType type,         // UPSERT / DELETE / ACL_ONLY
        String tenantId,
        String aclFingerprint,   // 权限指纹，变则需重刷元数据
        String source,           // 哪个系统推来的
        Instant occurredAt
) {}

enum ChangeType { UPSERT, DELETE, ACL_ONLY }
```

三个字段是后面所有正确性的基础：

- `docVersion`：**单调递增且唯一**。可以用「`updated_at` + `update_seq`」或者源表的自增版本列。没有它，乱序更新必然发生。
- `eventId`：消费幂等用（`docId + docVersion` 也能起到类似作用）。
- `aclFingerprint`：权限变了但正文没变时，避免重新 embedding，只更新 payload/filter 字段。

### 2.2 分区键必须是 docId

Kafka 的 key 用 `docId`，保证同一个文档的所有事件进同一分区、同一消费者按顺序处理。如果 key 用 `tenantId`，并发度不够；用随机 key，顺序就没了。

要注意：**Kafka 的「有序」只在分区内**。如果你的 CDC 有多个来源（MySQL、Mongo、外部 API），要么统一到一个 topic 并保证 docId 的路由一致，要么在索引器里用「docId 级分布式锁」兜底。

### 2.3 幂等与顺序：版本号守卫

无论 Kafka 怎么保证，都建议在写入前做一次**版本检查**：

```java
// 在向量库里为每个 docId 存一条「文档状态文档」
// 索引：rag_doc_state, _id = docId
public boolean shouldApply(DocChangeEvent e, DocState current) {
    if (current == null) return true;
    if (e.docVersion() < current.version()) return false;        // 旧事件，丢弃
    if (e.docVersion() == current.version()) return false;       // 重复，丢弃
    return true;
}
```

状态文档：

```json
{
  "docId": "kb-123",
  "version": 1734393600000,
  "status": "ACTIVE",
  "chunkCount": 35,
  "chunkIds": ["kb-123#0", "..."],
  "aclFingerprint": "h:9f2c...",
  "indexedAt": "2026-12-17T08:00:00Z"
}
```

用 ES 存状态时，可以用 `version_type=external_gte` 让 ES 自己拒绝旧版本：

```java
IndexRequest req = new IndexRequest("rag_doc_state")
        .id(docId)
        .source(json, XContentType.JSON)
        .version(docVersion)
        .versionType(VersionType.EXTERNAL_GTE);
```

这样即使应用层的检查被并发绕过，ES 也会拒绝低版本写入（返回 409）。**双保险**。

## 三、删除传播：别让「僵尸 chunk」活着

这是最容易出事的部分。常见三种删除：

### 3.1 硬删除（源行被 DELETE）

CDC 会给出 delete 事件，但 binlog 里可能只有主键（`binlog_row_image=MINIMAL`）。所以索引器需要保留 `docId → chunkIds` 的映射（上面状态文档里的 `chunkIds`），否则删不干净。

删除流程：

```java
public void handleDelete(DocChangeEvent e) {
    DocState state = loadState(e.docId());
    if (state != null && state.version() > e.docVersion()) {
        return; // 已经是更新的状态
    }
    // 1. 写墓碑（状态文档标记 DELETED，版本推进）
    markDeleted(e.docId(), e.docVersion());
    // 2. 删 chunk
    deleteChunks(e.docId());
    // 3. 记录审计
    auditDelete(e);
}
```

**先写墓碑再删 chunk**，不能反过来。原因：如果先删了 chunk、进程挂了，状态文档还是 ACTIVE，后续的「旧版本 UPSERT」事件就会把 chunk 写回来，而你已经不知道这是一篇被删除的文档了。

### 3.2 软删除（业务字段 `is_deleted=1`）

CDC 看到的是 UPDATE。索引器要按状态分流：

```java
if (event.type() == UPSERT && isDeletedFlag(row)) {
    handleDelete(event);
    return;
}
```

**切忌**「软删除时只更新 payload 的 `deleted=true`，查询时再过滤」。原因有两个：过滤会消耗向量库的过滤性能（尤其是后过滤场景）；一旦某个查询忘了带这个过滤条件，就会出现「已下架文档被引用」。硬删更安全，审计记录留在状态文档里。

### 3.3 删除与更新的竞态：僵尸复活

设想事件顺序：

```
t1: UPDATE (version 100)  → 产生 upsert 事件
t2: DELETE (version 101)  → 产生 delete 事件
消费端乱序处理：delete(101) 先到，upsert(100) 后到
```

如果 delete 只是「删 chunk」，没有墓碑和版本记录，后面的 upsert(100) 会把 chunk 写回来——**死而复生**。

有墓碑 + 版本守卫就安全：delete 后状态文档 `version=101, status=DELETED`；upsert(100) 到达时 `100 < 101`，直接丢弃。

### 3.4 chunk 数量变化残留

老文档切了 40 段，新文档只切 35 段。如果「删除旧 chunk」的步骤失败或漏了一部分，剩下 5 个孤儿 chunk 会继续被检索到，而且内容是旧的。

三种处理方式：

1. **确定性 chunk id** + 先批量按 docId 删除（`delete_by_query` / filter delete），再插入。简单但要确认删除是同步可见的（ES 里 `delete_by_query` 不即时刷新）。
2. **新旧 id 并集差集**：`delete = oldIds - newIds`，`insert = newIds`。减少删除量，但依赖状态文档里 chunkIds 的准确性。
3. **版本化 chunk id**：`docId#v{version}#{n}`，查询时按 docId 取最新版本（需要额外过滤或 alias）。写放大更小，但查询侧复杂。

生产建议用方案 1 做兜底、方案 2 做优化，并在状态文档里记录 `chunkCount`，用于对账。

## 四、ACL 变更：只改元数据的路径

权限变更（组织调整、文档密级变化）非常频繁，但正文没变。如果每次都重新 embedding，成本浪费巨大。

`ACL_ONLY` 事件的流程：

```java
public void handleAclOnly(DocChangeEvent e) {
    DocState state = loadState(e.docId());
    if (state == null || e.docVersion() < state.version()) return;
    if (e.aclFingerprint().equals(state.aclFingerprint())) {
        // 指纹没变，可能只是事件重复
        return;
    }
    // 只更新筛选项，不动向量
    vectorStore.updatePayloadByDocId(e.docId(),
            Map.of("acl", e.aclFingerprint(), "tenantId", e.tenantId(),
                   "version", e.docVersion()));
    updateStateVersion(e);
}
```

ES 里的批量更新可以按 docId 过滤后 `_update_by_query`，Qdrant 用 payload set。注意**更新元数据同样要过版本守卫**，否则会出现「新版本的正文 + 旧版本的 ACL」这种最危险的组合。

## 五、对账：最终一致的最后一道防线

异步链路一定有丢事件、重复、失败重试的情况。必须有**离线对账**，否则「向量库和源库到底差多少」永远是个谜。

### 5.1 对账的三个维度

| 维度 | 采样方式 | 指标 |
|---|---|---|
| 数量 | 按 tenant 统计源库 ACTIVE 文档数 vs 向量库 distinct docId 数 | 差额 |
| 版本 | 取最近 1% 的文档，比对 `row.version` 与 `state.version` | 落后率 |
| chunk | 随机 500 篇，比对 `state.chunkCount` 与向量库实际 chunk 数 | 孤儿率 |
| 内容 | 抽样 100 篇，比对 chunk 的 content hash | 内容漂移 |

### 5.2 Java 侧实现

```java
@Component
public class IndexReconciler {

    private final JdbcTemplate jdbc;
    private final VectorStoreClient vs;

    @Scheduled(cron = "0 30 3 * * ?")
    public void reconcile() {
        // 1. 源库按租户统计
        Map<String, Long> src = jdbc.query(
            "SELECT tenant_id, COUNT(*) FROM kb_doc WHERE status='ACTIVE' " +
            "AND updated_at > NOW() - INTERVAL 1 DAY GROUP BY tenant_id",
            rs -> { /* map */ });
        // 2. 向量库按租户统计 distinct docId
        Map<String, Long> vec = vs.countDistinctDocIdByTenant();

        // 3. 差集告警
        src.forEach((tenant, count) -> {
            long diff = count - vec.getOrDefault(tenant, 0L);
            if (diff != 0) {
                alarm(tenant, diff);
            }
        });

        // 4. 抽样版本对账
        List<DocRow> sample = jdbc.query(
            "SELECT id, version FROM kb_doc WHERE status='ACTIVE' " +
            "ORDER BY RAND() LIMIT 200", rowMapper);
        sample.forEach(this::checkVersion);
    }
}
```

`ORDER BY RAND()` 在大表上很慢，生产上改用「按 id 取模 + 偏移」或者直接比较 `MAX(updated_at)` 与向量库的 `maxIndexedAt`。

### 5.3 断链检测：CDC 位点

比文档级对账更早的信号是 **CDC 位点滞后**：

```java
// 每 30 秒记录一次：源库 binlog 位点 vs 索引器消费位点
long sourcePos = queryMasterBinlogPos();
long consumedPos = readConsumerOffset();
long lagMills = estimateLag(sourcePos, consumedPos);
registry.gauge("rag.index.cdc_lag_seconds", lagMills / 1000.0);
```

如果 lag 持续增长（不是波动），说明消费卡住了或事件风暴。这比「等半夜对账发现少 3000 篇」早十几个小时。

## 六、重建：增量之外的长尾问题

增量链路跑久了，会积累三类「账平不了」的问题：孤儿 chunk、版本漂移、embedding 模型升级。这时必须能**重建**。

### 6.1 蓝绿索引 + alias 切换

```
rag_chunks_v1  ← 当前查询
rag_chunks_v2  ← 重建中（新 embedding 模型/新切块策略）
```

步骤：

1. 建 `v2` 索引（相同 mapping，新模型维度可能不同）。
2. 全量灌 `v2`，记录每个 docId 的 `docVersion`。
3. 增量事件**双写** `v1` 和 `v2`（切换前保证 v2 不落后）。
4. 校验：数量、抽样内容、黄金集召回。
5. alias 原子切换（ES 的 `_aliases` 一次请求完成）。
6. 保留 `v1` 一段时间（回滚用），观察期后删。

⚠️ 切换瞬间要处理「in-flight 请求」：旧请求可能带着旧 alias 解析结果。ES 的 alias 切换是原子的，但查询侧有缓存。可以在切换后让客户端刷新连接，或者接受「秒级双读」。

### 6.2 重建期间的删除

这是最容易漏的：全量灌数据时，源库已经删了，但全量快照里还有。

做法：全量快照带 `snapshot_ts`，灌完后回放 `snapshot_ts` 之后的**所有**事件（包括 delete），并且用版本守卫；同时把全量期间的状态写成「`rebuilding`」，查询侧在切换前不能读 v2。

## 七、常见坑清单

| 坑 | 现象 | 处理 |
|---|---|---|
| key 不是 docId | 同文档事件乱序 | 改分区 key，或加 docId 级锁 |
| 没有版本号 | 旧数据回写 | 加 `docVersion` + 状态文档 |
| 先删 chunk 后写状态 | 重启后僵尸复活 | 先墓碑后删 |
| 软删除只改 filter | 漏带过滤就泄漏 | 硬删，状态留审计 |
| 用 `delete_by_query` 后立刻查 | 还能查到 | ES 需要 refresh；改用按 id 批量删或 `refresh=wait_for` |
| ACL 变更重算 embedding | 成本爆炸 | `ACL_ONLY` 分支 + 指纹 |
| 重建不回放删除 | 已删文档复活 | 快照 + 位点回放 |
| 不看 CDC 位点 | 故障延迟发现 | `cdc_lag` 指标 |

## 八、面试追问

**Q1：为什么不让向量库自己保证「先删后插」？**

A：大多数向量库的事务模型极弱（ES 是近实时、Qdrant 是 per-operation、Milvus 的 delete 是标记删除）。跨多个 chunk 的原子替换要么不支持，要么需要复杂的 transaction API 且性能很差。所以正确性要落在应用层的「版本号 + 墓碑 + 幂等」上，向量库只负责存储和检索。

**Q2：Kafka 已经保证分区有序，为什么还要版本号？**

A：分区有序保证「同一分区内按写入顺序消费」，但解决不了三类问题：生产者重试导致重复消息、消费失败后重试导致乱序（如果开了多线程处理）、还有「CDC 之外的手工补偿」写入了更老的数据。版本号是**业务层**的最后防线，也是排查问题时唯一能说清「谁更新」的依据。

**Q3：删除文档时为什么不能直接 `delete_by_query`？**

A：能，但要注意可见性：ES 的 `delete_by_query` 是异步的，返回时未必 refresh；如果紧接着查，可能还查得到。另外 `delete_by_query` 在大文档上会占用大量资源（按版本冲突重试）。更稳的是：先按 id 批量删（用状态文档里存的 chunkIds），返回后等 refresh，再更新状态文档。

**Q4：ACL 变更只更新元数据，会不会出现「正文是新的、ACL 是旧的」？**

A：会，如果 ACL_ONLY 事件和 UPSERT 事件乱序，且没用版本守卫。做法是把「元数据更新」也纳入同一个 docVersion 序列：任何事件只要 `version < state.version` 就丢弃。这样「新正文 + 旧 ACL」不可能出现——因为旧 ACL 的事件版本一定小于新正文的版本。

**Q5：全量重建和增量同时跑，怎么保证不打架？**

A：三个约束。第一，重建目标写新索引（v2），与线上 v1 物理隔离。第二，切换前双写：增量同时写 v1/v2，保证 v2 不落后。第三，切换用 alias 原子切，切完后老索引保留一个观察期。切换后增量只写 v2，删除 v1。

**Q6：对账为什么不用全量比对？**

A：成本。全量比对要读两边全量数据做 diff，几百万文档不可接受。生产上是「分层对账」：数量级（聚合，便宜）→ 抽样版本（少量点查）→ 黄金集内容（更少）→ 人工抽检。异常时再对异常租户做全量。

## 总结

增量索引的难点从来不是「调用 embedding 接口」，而是**在异步、乱序、部分失败的条件下，让「删除」也能最终一致**。

- 顺序：docId 分区 + docVersion 单调版本。
- 幂等：eventId / version 双保险，向量库层用外部版本兜底。
- 删除：先墓碑后删 chunk，状态文档记录 chunkIds。
- 元数据：ACL 走独立分支，指纹判重，版本仍统一。
- 对账：CDC 位点看滞后、数量对账看缺口、抽样比对看内容。
- 重建：蓝绿 + alias + 双写 + 位点回放。

一个 RAG 系统的可信度，往往不取决于它答得多好，而取决于它**能不能保证「不该答的绝对不答」**。删除传播做不好，前面所有工作都会被一次事故归零。
