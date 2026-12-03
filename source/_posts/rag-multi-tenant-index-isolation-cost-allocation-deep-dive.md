---
title: 【系统设计】RAG 多租户索引隔离与成本分摊深度解析：共享索引、独立索引与分桶策略的取舍
date: 2026-12-03 08:40:00
tags:
  - AI
  - RAG
  - 多租户
  - 向量数据库
  - 系统设计
categories:
  - AI 工程
author: 东哥
---

# 【系统设计】RAG 多租户索引隔离与成本分摊深度解析

## 前言

做企业知识库问答，第一版通常是「一个索引 + `tenant_id` 过滤」，跑得很好。等到第 200 个租户、单租户 500 万文档时，问题开始出现：

- 小租户搜出来的东西越来越差，因为 topK 被大租户的文档挤占；
- 某个租户批量导入，整个集群的 P99 从 80ms 涨到 900ms；
- 财务问「每个租户到底花了多少」，你只能摊手。

这篇文章讲 RAG 多租户在**索引层**的隔离拓扑与成本分摊。站内已有 `java-rag-acl-permission-filter-deep-practice`（逻辑权限过滤）、`enterprise-ai-copilot-platform-system-design`（平台分层与租户模型），本文专攻**物理隔离选型、召回保护、索引生命周期与计费**。

## 一、四种隔离拓扑

| 拓扑 | 数据隔离 | 召回质量 | 单租户成本 | 运维复杂度 | 适用规模 |
|---|---|---|---|---|---|
| T1 共享索引 + 字段过滤 | 逻辑 | 差（互相干扰） | 极低 | 低 | 长尾小租户 |
| T2 共享集群 + 独立 collection/index | 物理（索引级） | 好 | 中 | 中 | 中型租户 |
| T3 共享集群 + 分桶（bucket） | 逻辑+桶内隔离 | 中 | 低 | 中 | 大量小租户 |
| T4 独立集群 / 独立实例 | 物理（实例级） | 最好 | 高 | 高 | 头部/合规租户 |

真实系统很少只用一种，通常是**分层混合**：

```
S 级（头部/金融/合规）→ T4 独立集群
A 级（中大客户）      → T2 独立 index
B 级（成长客户）      → T3 分桶（hash % N）
C 级（长尾/试用）     → T1 共享索引 + 严格过滤
```

分层的依据不是「感觉」，而是三个可量化指标：文档数、查询 QPS、合规要求。

## 二、T1 共享索引的隐性代价

### 2.1 topK 被大租户淹没

向量检索的流程是「先找全局 topK，再按 tenant 过滤」。如果大租户占了 90% 的文档，`topK=10` 里可能 9 条都是它的，过滤后只剩 1 条给小租户。

解决办法不是简单调大 topK（成本线性上涨），而是让**过滤下推到检索内部**：

| 引擎 | 过滤方式 | 注意点 |
|---|---|---|
| Elasticsearch kNN | `knn.filter` 参与检索 | `num_candidates` 要放大（≥ 10×k），否则召回不足 |
| Qdrant | `filter` 前置过滤 | 给 `tenant_id` 建 payload index；官方有 `is_tenant` 优化 |
| pgvector | `WHERE` 后过滤 | **全局 HNSW + 后过滤会导致召回塌陷**，要按租户分区 |
| Milvus | partition key | 分区数上限 1024，超出要分桶 |

pgvector 的坑最典型：HNSW 索引是全局的，`WHERE tenant_id = ?` 是在索引返回之后再过滤。如果该租户只占 1% 数据，`ef_search=40` 返回的 40 条里可能一条都不属于它。正确做法是按租户（或租户桶）做**分区表 + 每分区独立 HNSW 索引**。

### 2.2 写入互相影响

共享索引下，大租户一次 reindex 会：

- 占满 indexing 线程池；
- 触发大量 segment merge；
- 让其他租户的查询命中率下降（page cache 被冲掉）。

这是典型的 noisy neighbor。缓解手段：

- 按租户限速写入（令牌桶）；
- 大租户的批量任务放到独立索引/集群；
- 设置 `refresh_interval` 与副本策略的租户级差异。

## 三、T2 独立索引：成本到底高在哪

很多人以为「一个租户一个 index」很贵是因为存储，其实**固定开销**才是大头：

| 开销项 | 量级 | 说明 |
|---|---|---|
| 每 shard 堆开销 | 20~50MB | segment、doc values、filter cache |
| 每 index 的 mapping/cluster state | KB~MB | 字段多时显著 |
| 每 collection 的 HNSW 图 | 与向量数成正比 | 小 collection 也有最低内存占用 |
| 副本 | ×N | 3 副本就是 3 倍 |

算一笔账：1000 个租户，每租户 2 个 shard、每 shard 30MB 堆开销 → 60GB 堆，还没算数据。**这就是为什么大量小租户必须走分桶，而不是独立索引。**

经验阈值：

- 单租户文档 < 10 万 → 不值得独立索引；
- 10 万 ~ 500 万 → 独立 index 合理；
- > 500 万 或 合规要求 → 独立集群。

## 四、T3 分桶：小租户的性价比方案

分桶的核心是：`bucket = hash(tenantId) % N`，同一桶内多个租户共享索引，查询时 `bucket + tenant_id` 双过滤。

```java
public record TenantRoute(long tenantId, String indexName, String filterField) {}

public final class TenantIndexResolver {

    private final int bucketCount;
    private final Set<Long> dedicatedTenants;

    public TenantRoute resolve(long tenantId) {
        if (dedicatedTenants.contains(tenantId)) {
            return new TenantRoute(tenantId, "rag_tenant_" + tenantId, "tenant_id");
        }
        int bucket = Math.floorMod(Long.hashCode(tenantId), bucketCount);
        return new TenantRoute(tenantId, "rag_bucket_" + bucket, "tenant_id");
    }
}
```

分桶的三个关键决策：

1. **桶数量**：按「单桶文档数 ≤ 200 万」估算，且预留 2~4 倍扩容空间；扩容需要 reindex，代价高。
2. **哈希函数**：必须稳定（不要用 `String.hashCode` 之外的随机盐），否则扩容后路由错乱。
3. **桶内隔离**：查询必须带 `tenant_id` 过滤，且**过滤要下推**，不能查完再滤。

分桶的缺点是「桶内仍有 noisy neighbor」，但比全局共享好一个数量级，成本又远低于独立索引。

## 五、成本分摊模型

多租户 RAG 的成本有四个来源：

| 成本项 | 计算方式 | 分摊维度 |
|---|---|---|
| 存储 | 向量数 × 维度 × 4B × (1 + HNSW 开销) × 副本数 | 文档数 / 向量数 |
| 检索计算 | QPS × 单次 CPU/内存占用 | 查询次数 |
| Embedding | 摄入 token 数 × 单价 | 新增/更新文档 token |
| LLM 生成 | 输入+输出 token × 单价 | 问答 token |

一个可直接落地的分摊公式：

```
租户月成本 =
    存储成本 × (租户向量数 / 总向量数)
  + 检索成本 × (租户查询次数 / 总查询次数)
  + 摄入成本 × (租户 embedding token / 总 token)
  + 生成成本 × (租户 LLM token / 总 token)
  + 固定平台费（按 tier）
```

但纯按量分摊会让小租户「白嫖」固定开销（空闲 shard、副本、控制面）。所以通常加一层**阶梯保底**：

| Tier | 保底费 | 包含额度 | 超出单价 |
|---|---|---|---|
| C | ¥199/月 | 5 万向量、1 万查询 | 按量 |
| B | ¥1,999/月 | 100 万向量、20 万查询 | 按量 |
| A | ¥19,999/月 | 独立索引、1000 万向量 | 按量 |
| S | 定制 | 独立集群 | 合同 |

### 5.1 成本账本的数据结构

```java
public record UsageEvent(
        long tenantId,
        String type,          // INGEST / QUERY / GENERATE
        long tokens,
        long vectors,
        long bytes,
        Instant occurredAt,
        String traceId
) {}
```

写入用异步批量（Kafka → 聚合表），**不要在主链路上同步写账本**。聚合按小时/天两级，保留原始事件 90 天用于对账。

### 5.2 单位成本指标

| 指标 | 公式 | 用途 |
|---|---|---|
| 每万向量月成本 | 存储成本 / (向量数/10000) | 定价参考 |
| 每次查询成本 | (检索+生成) / 查询数 | 发现异常租户 |
| 每答案成本 | 总成本 / 成功答案数 | 业务价值对齐 |
| 索引利用率 | 有查询的租户数 / 总租户数 | 发现僵尸索引 |

## 六、索引生命周期

多租户下，索引的创建、扩容、迁移、删除都要**按租户维度**编排。

### 6.1 开通

```
创建租户 → 分配 tier → 解析路由 → 建索引/加桶 → 初始化 mapping → 写元数据
```

建索引要幂等：用 `tenant_id + version` 做幂等键，失败可重试。

### 6.2 扩容与迁移

租户从 B 升 A 时，需要把数据从桶迁到独立索引：

1. 建新索引（目标 mapping）；
2. 双写（新文档写两边）；
3. 历史数据回填（按 id 分页，带 checkpoint）；
4. 影子读对比（overlap@10）；
5. alias 切换；
6. 观察 7 天后删旧数据。

**alias 是关键**：应用只认 alias，不认物理索引名，切换才能原子。

### 6.3 注销与合规删除

租户注销不是 `DELETE BY tenant_id` 就完事：

- 向量索引、原文、缓存、备份、日志、评测样本都要删；
- 软删除 + tombstone，防止回填任务把数据复活；
- 备份里的数据要能按租户定位删除（这要求备份按租户分片，或者接受「备份保留期内不删」的合规约定）。

## 七、Java 落地：装饰 VectorStore

Spring AI 的 `VectorStore` 是统一抽象，可以在外面包一层做租户路由与配额：

```java
public class TenantAwareVectorStore implements VectorStore {

    private final Map<String, VectorStore> stores;   // indexName -> store
    private final TenantIndexResolver resolver;
    private final TenantQuota quota;

    @Override
    public void add(List<Document> documents) {
        // 按租户分组，分别写入
        documents.stream()
                .collect(Collectors.groupingBy(d -> d.getMetadata().get("tenant_id")))
                .forEach((tenant, docs) -> {
                    TenantRoute route = resolver.resolve(Long.parseLong(tenant.toString()));
                    quota.checkIngest(route.tenantId(), docs.size());
                    stores.get(route.indexName()).add(docs);
                });
    }

    @Override
    public List<Document> similaritySearch(SearchRequest request) {
        long tenantId = TenantContext.required();
        quota.checkQuery(tenantId);

        TenantRoute route = resolver.resolve(tenantId);
        SearchRequest scoped = SearchRequest.from(request)
                .withFilterExpression("tenant_id == " + tenantId)
                .withTopK(request.getTopK());

        return stores.get(route.indexName()).similaritySearch(scoped);
    }
}
```

三个必须注意的点：

1. **过滤表达式不能拼接用户输入**，tenantId 必须是服务端解析出来的 long；
2. **配额检查要在检索前**，否则大租户把集群打挂后再拒绝没意义；
3. **缓存 key 必须带 tenantId + indexName**，否则跨租户串数据。

## 八、观测指标

| 指标 | 说明 | 告警 |
|---|---|---|
| 每租户 Recall@10 | 抽样黄金集 | < 0.8 |
| 空结果率 | 查询无结果占比 | 突增 3 倍 |
| 查询 P99 | 按租户分桶 | > 500ms |
| 索引大小 | 每租户/桶 | 突增 50% |
| 单位查询成本 | 成本/查询数 | 环比 +30% |
| 隔离度 | 大租户压测时小租户 P99 抖动 | > 2 倍 |

隔离度这个指标最容易被忽略，但它直接决定小租户的体验。做法：压测时只打大租户，观察小租户的 P99 变化。

## 九、决策树

```
租户文档数 < 10 万？
├─ 是 → 共享索引 + 严格过滤（T1），配租户级限流
└─ 否
   ├─ 合规要求物理隔离？
   │  ├─ 是 → 独立集群（T4）
   │  └─ 否
   ├─ 文档数 > 500 万 或 QPS > 50？
   │  ├─ 是 → 独立 index（T2）
   │  └─ 否 → 分桶（T3），桶内过滤下推
   └─ 每季度复核，按增长升级 tier
```

## 十、七个踩坑

1. **pgvector 全局 HNSW + 后过滤**：小租户召回塌陷，必须分区；
2. **Qdrant 没建 payload index**：过滤变成全量扫描，P99 爆炸；
3. **分桶数按当前租户数定**：半年后每桶 500 万文档，扩容要全量 reindex；
4. **alias 直接指向物理索引**：迁移时改配置重启，做不到原子切换；
5. **缓存 key 漏了 tenantId**：A 租户的答案被 B 租户看到，安全事故；
6. **删除只删向量不删原文**：合规审计过不了；
7. **成本只算 LLM 不算存储**：向量存储往往才是长期大头。

## 十一、面试追问

**Q1：为什么不能所有租户共用一个索引 + 过滤？**
召回质量与隔离性都不可控。topK 被大租户挤占，写入互相影响，且无法给单租户做独立的参数调优。

**Q2：独立索引的最大成本是什么？**
固定开销：每个 shard 的堆、segment、mapping、副本。数据量小时，固定开销占比极高。

**Q3：分桶扩容为什么麻烦？**
因为 `hash % N` 变了，大部分租户的路由会变，必须迁移数据。解决方法是「逻辑桶 → 物理索引」的映射表，或者一次性规划足够的桶数。

**Q4：成本分摊按查询次数公平吗？**
不完全公平。一次复杂查询可能召回 50 个 chunk、生成 4K token，成本是简单查询的几十倍。更合理的是按「检索次数 + token 数」混合计费。

**Q5：如何验证隔离有效？**
做隔离度压测：只打大租户，观察小租户的 P99、错误率、召回率。如果小租户指标明显劣化，说明隔离不够。

## 十二、总结

- 四种拓扑：共享索引、独立索引、分桶、独立集群，按租户分层混合；
- 共享索引的核心问题是 topK 挤占与 noisy neighbor，过滤必须下推；
- 独立索引贵在固定开销，小租户不划算；
- 分桶是小租户的性价比解，但要提前规划桶数与稳定哈希；
- 成本分摊按「存储 + 检索 + 摄入 + 生成」四维，加阶梯保底；
- Java 侧用 `VectorStore` 装饰器做路由与配额，缓存 key 必须带租户。

多租户 RAG 的难点从来不是「能不能查出来」，而是「在成本可控的前提下，让每个租户都觉得索引是给他一个人建的」。
