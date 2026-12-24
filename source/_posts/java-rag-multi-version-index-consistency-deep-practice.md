---
title: 【Java AI】RAG 多版本索引一致性深度实战：文档版本、别名切换与「用户改完 3 秒还搜到旧答案」的根治
date: 2026-12-24 08:00:00
tags:
  - Java
  - AI
  - RAG
  - 向量检索
  - 索引一致性
  - 多版本
  - Spring AI
categories:
  - AI 工程
  - RAG
author: 东哥
---

# 【Java AI】RAG 多版本索引一致性深度实战：文档版本、别名切换与「用户改完 3 秒还搜到旧答案」的根治

## 线上事故：文档改完了，AI 还在背旧条款

产品改了一版报销制度，运营在后台点了「更新」，3 秒后有人问「差旅住宿标准是多少」，RAG 答的还是旧标准。更要命的是另一头：一份已经下架的合规文档被删除了，但检索结果里还能召回它，答案里带着旧的政策编号——**这不是体验问题，是合规事故**。

排查往往发现三个「没错」叠在一起：

- 索引确实删了旧 chunk，但向量库的副本还没同步完（近实时 ≠ 实时）；
- 语义缓存（semantic cache）里 key 只跟 query 有关，与索引版本无关，命中即返回旧答案；
- 更隐蔽的：**并发写入乱序**——消息队列重投，v2 的批次晚于 v3 到达，把新内容覆盖回旧版本。

分工说明：`elasticsearch-alias-zero-downtime-reindex-deep-dive.md` 讲的是 ES 侧别名切换与 `_reindex` 的机制；`rag-evaluation-ragas-deep-practice.md` 讲评测指标；`java-llm-cache-semantic-cache-deep-practice.md` 讲缓存命中率治理。本文只讲 RAG 里**三套版本之间的关系**，以及「检索端怎么永远读到当前生效的那一版」。

---

## 一、先把三套「版本」拆开

很多人把这三件事都叫「版本」，所以永远调不对：

| 维度 | 谁维护 | 变了会怎样 | 失效方式 |
|---|---|---|---|
| **文档版本**（doc_version） | 业务系统 | 内容变了，chunk 变了 | 旧 chunk 必须被替换/删除 |
| **索引版本**（index_version） | 检索系统 | 向量表/别名指向的集合变了 | 检索端路由到新集合 |
| **模型版本**（embedding/prompt） | 模型网关 | 向量空间变了，**旧向量与新 query 不可比** | 必须全量重建，不能混查 |

**最容易犯的错：把模型版本变更做成「增量更新」。** embedding 模型从 `bge-m3` 换成 `bge-m3-v2`（或换维度），旧向量与新 query 的相似度没有意义。这类变更必须走「新建集合 + 全量重建 + 别名切换」，也就是下面要讲的影子索引（对应 `llm-model-snapshot-release-governance-deep-dive.md`，那篇讲治理流程，这里讲检索路由）。

---

## 二、四种写入一致性模型：从朴素到工程

### 2.1 原地覆盖（朴素方案）

```java
vectorStore.delete(List.of(docId));          // 先删
vectorStore.add(chunks);                      // 再插
```

三个问题：

1. **中间态可见**：删完还没插完，检索命中不到任何内容（用户看到「未找到」）；
2. **并发乱序无解**：两个 worker 同时处理同一文档的两个版本，谁后写谁赢，与版本号无关；
3. **部分失败**：插入一半挂掉，留下「半篇文档」，而且没有任何标记说明它不完整。

**它只适合「文档从不更新」的场景**，而这类场景其实不存在。

### 2.2 版本化 docId + 读时取最大版本

`docId = "doc-123@v4"`，检索时 by filter `version == max_version`。问题是：**向量检索的 top-k 之后再过滤会掉召回**（post-filter 陷阱，见 ACL 篇），而且「max_version」本身是个分布式读，每查一次都要算。

### 2.3 影子索引 + 别名切换（推荐）

```
物理集合: kb_v20261224_01   kb_v20261224_02
逻辑别名: kb_active  ──────► kb_v20261224_01
```

- 写入只写「下一个物理集合」（shadow）；
- 校验通过（chunk 数、维度、抽样召回）后，**原子地**把别名指过去；
- 旧集合保留 N 天用于回滚。

代价是存储翻倍（可接受，向量存储一般比原文贵，但只保留 2 个版本 + 冷存旧版即可），收益是**所有切换动作都是原子指针**，没有「删一半」的中间态。

### 2.4 同集合版本过滤 + 激活指针（增量场景）

全量重建太重时，在同一个物理集合里用 payload 区分版本，检索时带 `filter: index_version == ACTIVE`。这要求向量库支持高效 filter（Qdrant/Milvus 的标量过滤、ES 的 `term` filter 接 kNN），否则会退化为「先 k 再过滤」。**适合高频小改、不适合大版本重建。**

四方案对比：

| 方案 | 原子性 | 并发乱序 | 存储 | 回滚 | 适用 |
|---|---|---|---|---|---|
| 原地覆盖 | ❌ | ❌ | 1x | 无 | 不会更新的文档 |
| docId 带版本 | ✅ 逻辑上 | ⚠️ 需版本 CAS | 1x | 难 | 低频、小量 |
| 影子索引 + 别名 | ✅ 原子指针 | ✅ 与写入隔离 | 2x | 秒级 | 全量/大版本 |
| 同集合版本过滤 | ✅ 指针 + filter | ⚠️ 需 filter 精确 | 1x | 秒级 | 高频增量 |

---

## 三、并发乱序：版本栅栏怎么写

假设消息队列 at-least-once，同一文档的更新消息可能重复、乱序。**在写入前必须有一个「版本栅栏」**，否则重投就会把新内容盖回旧版。

### 3.1 用「版本号 + CAS」做栅栏

ES 的向量库可以用 `version_type=external`（外部版本号，要求单调递增）或 `if_seq_no/if_primary_term` 做乐观并发；Qdrant 没有 CAS，需要在 payload 里存 `doc_version`，并用「读—比较—写」加分布式锁；Milvus 同理，得自己维护「版本表」。

一个通用的 Java 抽象：

```java
public record DocVersion(String docId, long version, String contentHash, String indexVersion) {}

public interface VersionRegistry {
    /** 仅当 version 大于当前已生效版本时返回 true，并原子推进 */
    boolean tryAdvance(String docId, long version, String contentHash);
    long current(String docId);
}
```

数据库实现（MySQL，利用唯一键 + 条件更新）：

```sql
CREATE TABLE rag_doc_version (
  doc_id        VARCHAR(64)  NOT NULL,
  version       BIGINT       NOT NULL,
  content_hash  CHAR(64)     NOT NULL,
  index_version VARCHAR(64)  NOT NULL,
  updated_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (doc_id),
  UNIQUE KEY uk_doc_ver (doc_id, version)
);

-- 栅栏：只有更大的版本才能推进
UPDATE rag_doc_version
   SET version = :v, content_hash = :h, index_version = :iv
 WHERE doc_id = :docId AND version < :v;
-- 影响行数 0 → 说明是旧消息/重复消息，直接丢弃（注意区分"重复"与"更大的版本"）
```

关键点：**`content_hash` 相同但 version 更大的消息要判为「重复内容」并跳过重建**（否则每次重放都重新 embedding，白烧钱）。

### 3.2 写入侧的幂等键

chunk 的主键用 `chunkKey = sha256(docId + "@" + version + "#" + chunkOrdinal)`。这样：

- 同一版本重复处理 → 覆盖同一个 key，天然幂等；
- 不同版本 → 不同 key，不会互相覆盖；
- 清理旧版本时按 `docId` + `version != active` 删除（或等影子索引切换后整库下线）。

**不要用「序号 + 时间戳」当主键**，时间戳让幂等失效。

### 3.3 一个真实踩坑：先删后插的「空窗」

有人为了「省钱」只保留最新版本，于是流程是「先按 docId 删除所有 chunk → 再插入新 chunk」。如果中间挂了（进程被杀、向量库超时），文档就**整篇消失**。用影子索引方案时不存在这个问题：写入目标集合与生效集合是两个，「删旧」发生在切换之后。

---

## 四、读取侧：让检索永远读到「生效版本」

光写好还不够，读取端必须知道当前哪一版生效，而且**这个判断不能每次都去查数据库**。

### 4.1 索引版本注册表 + 本地快照

```java
public final class IndexVersionRegistry {
    private final JdbcTemplate jdbc;
    private volatile Snapshot snapshot = Snapshot.EMPTY;   // 不可变快照
    private final AtomicLong epoch = new AtomicLong();

    public record Snapshot(String activeIndex, long epoch, long loadedAtMs) {
        static final Snapshot EMPTY = new Snapshot("", 0L, 0L);
    }

    /** 定时刷新（如 2s 一次），靠 epoch 变化判断 */
    public void refresh() {
        List<Map<String, Object>> rows = jdbc.queryForList(
            "SELECT index_name, epoch FROM rag_active_index WHERE scope = 'default'");
        if (rows.isEmpty()) return;
        var r = rows.get(0);
        long newEpoch = ((Number) r.get("epoch")).longValue();
        if (newEpoch > snapshot.epoch()) {
            snapshot = new Snapshot((String) r.get("index_name"), newEpoch, System.currentTimeMillis());
        }
    }

    public Snapshot current() { return snapshot; }
}
```

为什么用 **epoch** 而不是只存一个名字：切换时 `UPDATE ... SET index_name = ?, epoch = epoch + 1`，读取端比较 epoch 才能知道「该换路由了」；只看名字的话，若出现「A → B → A」的回滚，名字等于没变。

### 4.2 路由装饰器（Spring AI）

Spring AI 的 `VectorStore` 是接口，可以套一个按版本路由的装饰器：

```java
public class RoutingVectorStore implements VectorStore {
    private final Map<String, VectorStore> delegates;   // indexName -> store
    private final IndexVersionRegistry registry;

    @Override
    public List<Document> similaritySearch(SearchRequest request) {
        var snap = registry.current();
        VectorStore target = delegates.get(snap.activeIndex());
        if (target == null) {
            throw new IllegalStateException("no store for index " + snap.activeIndex());
        }
        // 把 index 版本写进 filter，便于审计与问题回溯（Spring AI 1.x 的 Builder 风格）
        SearchRequest scoped = SearchRequest.builder()
                .query(request.getQuery())
                .topK(request.getTopK())
                .similarityThreshold(request.getSimilarityThreshold())
                .filterExpression("index_version == '" + snap.activeIndex() + "'")
                .build();
        return target.similaritySearch(scoped);
    }

    @Override
    public void add(List<Document> documents) {
        throw new UnsupportedOperationException("writes go through IngestionPipeline, not the router");
    }
}
```

三个设计细节：

- **写入口不暴露在路由层**。写入必须经过摄取管线（带版本栅栏、校验、切分），否则就绕过了所有一致性检查；
- **filter 里带 `index_version`** 是双保险：即使路由错了，也能在结果里看出是哪一版的数据；
- `delegates` 的 key 来自注册表里的物理集合名，**切版本只是换 map 查找的 key，不需要重建 client**。

### 4.3 检索请求也要带「版本可见性」语义

某些场景要「按时间点查历史版本」（审计、对比评测）——这时不能走 `active` 路由，要支持显式指定 `indexVersion`：

```java
public List<Document> searchAsOf(SearchRequest req, String indexVersion, long asOfEpoch) {
    if (asOfEpoch < registry.current().epoch()) {
        throw new IllegalArgumentException("as-of read is only supported within retention window");
    }
    return delegates.get(indexVersion).similaritySearch(req);
}
```

注意：**as-of 读必须限制在保留窗口内**，否则用户拿到一个已经不存在的索引名，报错信息还会泄露内部命名。

---

## 五、删除与下架：比写入更危险

删除有三层，漏掉任何一层都会出现「删了还能搜到」：

| 层 | 要做什么 | 漏掉的后果 |
|---|---|---|
| 向量库 | 按 `docId` 删所有 chunk（或整个索引切换） | 直接召回旧内容 |
| 缓存 | 语义缓存 key 加入 `index_version`，切换时整体失效 | 命中缓存返回旧答案 |
| 会话/摘要 | 已生成的历史回答、对话摘要里仍引用旧文档 | 「AI 说错了」但检索没错 |

第二层最容易被忽略。语义缓存如果只按 query 相似度命中，那么「差旅标准是多少」这个问题在文档更新后依然会命中 2 小时前的缓存。**解法只有两个：key 里带 `index_version`（推荐），或者切换时清空整个缓存**（简单粗暴，但大促/发布时缓存雪崩会打到 LLM）。

第三层是产品问题不是检索问题，但要在设计时就想清楚：**引用了已下架文档的历史回答，要不要在 UI 上标灰？** 这就是「引用溯源要带 doc_version」的原因（对应幻觉治理篇的引用校验）。

---

## 六、切换流程：一次完整的版本切换长什么样

```
1. 触发：运营点"更新" 或 定时全量重建
2. 创建 shadow index: kb_v20261224_02（维度、相似度、分片配置与当前一致）
3. 摄取：读文档 → 切分（chunk 带 docId/version/chunkOrdinal）→ embedding → 写入 shadow
4. 校验（自动，全部通过才允许切）：
   - chunk 总数 == 预期（±1%）
   - 维度 == 目标模型维度
   - 随机 50 条 query 的 top-5 命中都不为空
   - 抽 20 条命中不存在 tombstone / 下架文档
5. 原子切换：UPDATE rag_active_index SET index_name='kb_...02', epoch=epoch+1
6. 通知：发布 index.changed 事件（清缓存、刷新注册表、打点）
7. 观察：5 分钟内监控空召回率、引用命中率、P99 延迟
8. 回滚条件：空召回率 > 阈值 或 引用率下降 > 10% → 把指针指回旧索引（一条 UPDATE）
9. 清理：T+7 删除旧索引
```

第 4 步的校验不是形式：**没有自动校验的别名切换，等于把上线风险转移给了用户**。校验脚本用 Java 写，跑完返回一个 `SwitchDecision`，不通过直接抛异常，**不要「打日志继续切」**。

---

## 七、灰度与回滚：指针是武器，也是隐患

- **按租户分桶**：`bucket = abs(hash(tenantId)) % 100`，0~4 走新索引，其余走旧，观察差异；
- **按 query 抽样双读**：1% 的流量同时查两版，只返回主版本的结果，差异写进日志（注意隐私，不能把用户 query 原文落盘）；
- **指标对比**：空召回率、平均召回条数、`top1` 相似度分布、引用文档版本分布；
- **回滚**：就是 `UPDATE` 指针 + `epoch+1`，不要删新索引——删了就没法定位问题。

风险点：

1. **切完立刻删旧索引** → 无法回滚，绝对禁止；
2. **双写不一致**：如果同时维护两套物理集合，要明确「谁是唯一写入源」，否则查询两版时会发现内容互相矛盾；
3. **注册表缓存过期**：`refresh()` 间隔太长会导致切完几分钟内仍读旧索引。2s 是实践值；要求更强时用消息通知主动刷新（但要有兜底轮询，否则通知丢了就卡死）。

---

## 八、面试题与踩坑清单

**Q1：为什么不干脆每次更新都「删旧写新」？**
因为删和写不是一个原子操作，中间存在空窗；并发下还会被重投覆盖。影子索引把「写」和「生效」分离，切换是一次原子指针更新。

**Q2：向量库的「近实时」怎么解释？**
ES 有 refresh（默认 1s），Qdrant 写入即查（但有 indexing threshold 触发建图延迟），Milvus 有 segment 刷新。**写成功 ≠ 可检索**。RAG 场景要「写后可读」只能靠「写响应里带上可检索时间」或者「切版本前先冷却 2s 并主动探测」——这就是为什么第 4 步校验要真实查一次。

**Q3：版本号用时间戳行不行？**
容易踩坑：多机时钟漂移、批量生成时间戳相同。用数据库自增或业务版本号（编辑一次 +1）做 CAS 更稳。时钟只适合做「排序参考」，不能当栅栏。

**Q4：更换 embedding 模型时，能不能只重算新增文档？**
不能。query 与 passage 的向量空间必须同源同版本。**混用两个模型的向量，相似度数值没有可比性**，症状是「看起来能用，召回率悄悄掉一半」，而且很难从指标上发现（因为相似度分布不同）。必须全量重建。

**Q5：影子索引双份存储太贵，怎么办？**
三个折中：① 只在「大版本」变更时建影子，小修小补走同集合版本过滤；② 旧版本压缩存储（降副本、降精度，见向量量化篇）；③ 保留期缩短到 24h（回滚窗口换取存储）。

**踩坑清单**：

- 用 `docId` 直接做向量库主键，更新时 `upsert` 覆盖 → 并发下丢版本，且无法审计；
- 语义缓存 key 不含索引版本；
- 删除只删了向量，没清缓存与会话摘要；
- 别名切换后没有清「query embedding 缓存」（换模型时 query 向量也要重算）；
- 校验脚本用「固定 10 条 query 都能查到」当通过条件，样本太少；
- 把 `index_version` 写进 chunk 文本（污染语义），应该放 metadata；
- 影子索引与线上索引的分片数不同 → 召回行为不可比，切换后延迟/召回双变；
- 忘了监控「引用文档版本分布」，事故时无法第一时间确认影响面。

---

## 九、一句话总结

RAG 的一致性不是「把向量库调成强一致」能解决的，它是**三套版本 + 两条链路（写链路、读路由）+ 一层缓存**的协同问题：

> **写入用版本栅栏保证不乱序，切换用原子指针保证无空窗，读取用注册表快照保证不漏旧，删除要用墓碑与缓存版本号堵住后门。**

把这四件事写进 Java 代码里（`VersionRegistry` + `RoutingVectorStore` + `SwitchGuard` + `TombstoneFilter`），「改完 3 秒还搜到旧答案」才不会变成每周的客诉。
