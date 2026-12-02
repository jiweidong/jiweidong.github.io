---
title: 【Java AI】Embedding 模型升级与向量迁移深度实战：双索引、影子检索与不停机换模型
date: 2026-12-02 08:30:00
tags:
  - Java
  - AI
  - RAG
  - Embedding
  - 向量检索
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】Embedding 模型升级与向量迁移深度实战

## 面试官：线上跑了 500 万条向量，现在要换 Embedding 模型，你怎么做？

这是 RAG 系统上线一年后必然遇到的问题：老模型效果不够了、新模型便宜一半、或者供应商要下线旧版本。

很多人回答"改个配置重新灌一遍"，然后面试官追问：

- 重灌期间线上查询怎么办？
- 新旧向量混在一个索引里会怎样？
- 怎么证明新模型真的更好，而不是"感觉更好"？
- 切过去之后发现效果变差，怎么在 5 分钟内回滚？

这道题的本质不是"调 API"，而是**一次带状态的数据迁移**，和数据库换引擎、搜索换分词器是同一类问题：**存量数据要重算、读写要兼容、切换要可回滚、效果要可验证**。

> 与站内 `java-embedding-search-deep-practice` 的分工：那篇讲 Embedding 的基本原理、相似度度量、HNSW 参数与增量更新；本文只讲**模型版本迁移**这一件事。

---

## 一、为什么 Embedding 迁移比"改配置"难十倍

### 1.1 向量空间不可比

Embedding 模型输出的不是"文本的某种客观表示"，而是**该模型训练目标下的一个坐标**。两个模型的向量空间之间没有线性映射（除非专门做过对齐训练）。

后果：

```java
// 灾难现场：query 用新模型，文档用旧模型
float[] q = newModel.embed("退货政策是什么");
// q 与所有旧向量计算余弦相似度
// 结果：完全随机，因为两个空间的基不同
```

**这不是"效果差一点"，是"结果无意义"。** 最典型的线上事故是：灰度发布时只把查询侧切到新模型，文档侧没重灌，召回率瞬间从 0.8 掉到 0.1，而日志里没有任何报错。

### 1.2 维度可能变化

| 模型 | 维度 | 归一化 | 备注 |
|---|---|---|---|
| `text-embedding-3-small` | 1536（可截断到更小） | 是 | 支持 `dimensions` 参数 |
| `text-embedding-3-large` | 3072（可截断） | 是 | Matryoshka 训练 |
| BGE-M3 | 1024 | 是 | 多语言 |
| 某自研模型 | 768 | **否** | 需要手动 L2 归一化 |

维度变化直接导致**索引 schema 不兼容**：

- pgvector 的列类型是 `vector(1536)`，改维度要建新列/新表；
- Elasticsearch 的 `dense_vector` 的 `dims` 不可变，必须 reindex；
- Milvus/Qdrant 的 collection schema 固定，必须新建 collection；
- Lucene HNSW 段文件与维度绑定，必须重建。

### 1.3 相似度分布会漂移

即使维度相同、都做了归一化，**分数的绝对分布也会变**。旧模型"相关"可能是 0.78，新模型可能是 0.62。

如果代码里硬编码了阈值：

```java
if (score < 0.75) return "没有找到相关资料";   // 换模型后全部拒答
```

那么换模型当天，用户会看到"知识库空了"。**阈值必须跟着模型重新标定。**

### 1.4 成本与时间不是线性的

一次全量重灌的成本：

```
tokens = chunk 数 × 平均 chunk token 数
成本   = tokens / 1e6 × 单价
耗时   = tokens / 供应商 TPM（还要受 RPM 限制）
```

举例：500 万 chunk × 400 token = **20 亿 token**。

- 单价 $0.02/1M → **$40**（不贵）；
- TPM 1M → 2000 分钟 ≈ **33 小时**（很久）；
- 如果 chunk 平均 1200 token → 60 亿 token，33 小时变 100 小时。

所以真正的约束通常不是钱，是**时间和限流**。

---

## 二、三条迁移路线，只有一条适合线上

| 路线 | 做法 | 停机 | 可回滚 | 适用 |
|---|---|---|---|---|
| A. 原地重建 | 清空索引 → 全量重灌 | **数小时~数天** | 否（旧数据没了） | 内部测试环境 |
| B. 双索引蓝绿 | 新建 collection → 回填 → 切别名 | 秒级 | 是（切回别名） | **生产标准做法** |
| C. 增量混跑 | 新文档用新模型，旧文档慢慢迁 | 无 | 部分 | 不推荐（见下） |

### 2.1 为什么路线 C 是陷阱

"新文档用新模型、旧文档慢慢迁"听起来很平滑，但它制造了**同一索引内两种向量空间共存**的状态：

- 查询只能用一个模型编码，另一半文档必然不可比；
- 或者查询要发两次、结果融合，但两边的分数不可比，融合权重无法标定；
- 迁移完成前，召回率一直是"部分失效"，且失效范围随文档新增而扩大。

**结论：向量空间是索引的全局属性，不能按文档混。** 混版本只有在"物理隔离的两个索引 + 查询侧双发 + 分数归一化"时才成立，成本远高于蓝绿。

---

## 三、蓝绿迁移的完整流程

```
Phase 0  准备：确定新模型、维度、归一化策略、评测集
Phase 1  建新索引：kb_v2（空），schema 按新维度
Phase 2  回填：从真相源批量重嵌入，写入 kb_v2，带 checkpoint
Phase 3  校验：数量、抽样一致性、分布对比
Phase 4  影子检索：线上查询同时打 kb_v1 与 kb_v2，只返回 v1，记录对比
Phase 5  灰度切换：别名 kb_live 指向 v2，按租户/流量比例放量
Phase 6  观察与回滚窗口：保留 v1 N 天，异常时切回
Phase 7  清理：删除 v1，更新配置与文档
```

### 3.1 索引与别名设计

以 Elasticsearch 为例：

```json
PUT /kb_v2
{
  "mappings": {
    "properties": {
      "chunk_id":   { "type": "keyword" },
      "doc_id":     { "type": "keyword" },
      "tenant_id":  { "type": "keyword" },
      "content":    { "type": "text" },
      "embedding":  { "type": "dense_vector", "dims": 1024, "index": true,
                      "similarity": "cosine" },
      "model_id":   { "type": "keyword" },
      "chunk_hash": { "type": "keyword" }
    }
  }
}
```

别名：

```json
POST /_aliases
{ "actions": [
  { "add": { "index": "kb_v2", "alias": "kb_live" } }
] }
```

应用只认 `kb_live`，切换就是一次原子别名操作。**这是整个方案能做到"秒级切换 + 秒级回滚"的关键。**

### 3.2 回填任务：可断点、可限流、可幂等

回填是一个长任务，必须假设它会失败、会被重启、会打爆供应商配额。

```java
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicLong;

public class EmbeddingBackfillJob {

    private final ChunkRepository chunkRepo;          // 真相源：分页读
    private final EmbeddingModel newModel;            // @Qualifier("newEmbeddingModel")
    private final VectorStore targetStore;            // 指向 kb_v2
    private final CheckpointStore checkpoint;         // 记录 last processed doc version
    private final Semaphore inflight;                 // 控制并发，保护供应商配额

    public void run() {
        String cursor = checkpoint.load("kb_v2");
        AtomicLong done = new AtomicLong();

        while (true) {
            List<Chunk> batch = chunkRepo.pageAfter(cursor, 500);
            if (batch.isEmpty()) break;

            // 虚拟线程跑 IO，但用信号量限制真实并发
            try (ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {
                List<Future<?>> futures = batch.stream()
                        .map(c -> pool.submit(() -> embedOne(c)))
                        .toList();
                for (Future<?> f : futures) {
                    try {
                        f.get(60, TimeUnit.SECONDS);
                    } catch (Exception e) {
                        // 单条失败不阻塞整批，记录后由补偿任务重试
                        log.warn("embed failed, will retry later", e);
                    }
                }
            }

            cursor = batch.get(batch.size() - 1).docId();
            checkpoint.save("kb_v2", cursor);            // 每批提交，最多重做一批
            log.info("backfill progress: {} chunks", done.addAndGet(batch.size()));
        }
    }

    private void embedOne(Chunk c) throws Exception {
        inflight.acquire();
        try {
            // 幂等键：chunk_hash = sha256(content + model_id)
            if (targetStore.existsById(c.chunkId() + ":" + newModel.modelId())) {
                return;
            }
            float[] vec = newModel.embed(c.content());
            // 归一化：即使模型声称已归一化，也自己做一次（成本极低）
            normalize(vec);
            targetStore.add(List.of(Document.builder()
                    .id(c.chunkId() + ":" + newModel.modelId())
                    .text(c.content())
                    .metadata(Map.of(
                            "doc_id", c.docId(),
                            "tenant_id", c.tenantId(),
                            "model_id", newModel.modelId(),
                            "chunk_hash", sha256(c.content())))
                    .embedding(vec)
                    .build()));
        } finally {
            inflight.release();
        }
    }

    private static void normalize(float[] v) {
        double sum = 0;
        for (float x : v) sum += x * x;
        double norm = Math.sqrt(sum);
        if (norm > 1e-8) {
            for (int i = 0; i < v.length; i++) v[i] = (float) (v[i] / norm);
        }
    }
}
```

四个设计点值得强调：

1. **`id = chunkId + ":" + modelId`**：同一 chunk 在两个模型下是两条独立记录，天然幂等，也方便回滚后共存；
2. **checkpoint 按批提交**：崩溃后最多重做一批 500 条，而不是全部；
3. **虚拟线程 + Semaphore**：虚拟线程解决"等 IO 不占线程"，Semaphore 解决"供应商 TPM 配额"——两者缺一不可；
4. **单条失败不 fail-fast**：回填是长任务，一条脏数据不该让整个任务停在 99%。

### 3.3 校验：三类检查

| 检查 | 方法 | 不通过说明 |
|---|---|---|
| 数量 | `count(kb_v2) == count(有效 chunk)` | 有遗漏或重复 |
| 内容一致性 | 随机抽 1000 条，`sha256(content)` 与真相源比对 | 回填期间文档变更未处理 |
| 分布 | 抽样 query 的 top-1 分数直方图，与 v1 对比 | 归一化/度量配置错了 |

第三项经常能抓到"忘了归一化"或"`similarity` 配成了 `dot_product`"这类低级但致命的错误。

---

## 四、影子检索：让数据说话

切换之前，必须有一段"双跑"期。做法是：**线上仍然返回 v1 的结果，但同时用 v2 检索一遍，只记录不返回**。

```java
public SearchResult search(String query, String tenantId) {
    float[] qv1 = oldModel.embed(query);
    SearchResult primary = v1Store.search(qv1, tenantId);

    if (shadowEnabled) {
        // 异步影子，绝不阻塞主链路
        shadowExecutor.submit(() -> {
            try {
                float[] qv2 = newModel.embed(query);
                SearchResult shadow = v2Store.search(qv2, tenantId);
                shadowRecorder.record(query, primary, shadow);   // 落 Kafka / 日志
            } catch (Exception e) {
                shadowErrors.increment();
            }
        });
    }
    return primary;
}
```

### 4.1 对比哪些指标

| 指标 | 定义 | 关注点 |
|---|---|---|
| `overlap@10` | 两版 top-10 的重合比例 | 太低说明行为剧变，要查原因 |
| `recall@k` | golden set 中 gold chunk 是否被召回 | **核心指标** |
| `nDCG@10` | 排序质量 | 区分"召回到了"和"排得好" |
| 分数分布 | p50/p90/top1 均值 | 用于重标定阈值 |
| 延迟 | 编码 + 检索 P95 | 新模型可能更慢/更大 |

`overlap@10` 在 0.3~0.7 之间通常是正常的（模型换了，排序必然变）；低于 0.2 要怀疑配置错误，高于 0.95 要怀疑"根本没换模型"。

### 4.2 阈值重标定

用 golden set 扫一遍，画出两个模型的"相关/不相关"分数分布，取 F1 最大的点作为新阈值：

```java
// 离线脚本：为每个模型单独标定
double best = 0, bestTh = 0;
for (double th = 0.30; th <= 0.95; th += 0.01) {
    double f1 = evaluate(goldenSet, model, th);
    if (f1 > best) { best = f1; bestTh = th; }
}
```

**阈值是模型属性，不是系统常量。** 这一点必须在代码里体现：`threshold` 和 `model_id` 一起存配置，切换模型时一起切。

---

## 五、灰度与回滚

### 5.1 灰度维度

| 维度 | 优点 | 风险 |
|---|---|---|
| 按租户 | 影响面可控，可找友好客户 | 大租户切换时压力集中 |
| 按流量比例 | 平滑 | 同一用户可能看到不一致结果 |
| 按查询类型 | 可先切低风险场景（如 FAQ） | 实现复杂 |

推荐**按租户 + 内部账号先行**：内部先用一周，再切 5% 外部租户，再 20%、50%、100%。

### 5.2 回滚必须是一行操作

```java
public void switchAlias(String targetIndex) {
    // POST /_aliases { actions: [ {remove: {index: "*", alias: "kb_live"}},
    //                            {add: {index: targetIndex, alias: "kb_live"}} ] }
    esAliasClient.atomicSwitch("kb_live", targetIndex);
    config.setEmbeddingModelId(indexModelMapping.get(targetIndex));
}
```

两个必须同时切的点：**索引别名** 和 **查询侧模型 id**。只切一个就是前面说的"跨空间检索"事故。

回滚窗口建议 7~14 天，期间 v1 索引保持只读但不删。存储成本远低于事故成本。

### 5.3 双写期的增量一致性

回填 33 小时期间，业务还在产生新文档。三种处理：

1. **回填 + 增量双写**：新文档同时写 v1 与 v2（v2 用新模型），最稳；
2. **回填后补差**：记录回填开始时间 `T0`，结束后把 `updated_at > T0` 的文档再灌一遍；
3. **暂停写入**：不可接受。

推荐 1 + 2 组合：双写保证实时性，补差兜住回填期间的更新与删除（删除要写 tombstone，否则 v2 会"复活"已删文档）。

---

## 六、维度与存储优化：能省但要付利息

### 6.1 Matryoshka 截断

支持 MRL 的模型（如 `text-embedding-3-*`）可以截断维度：

```java
// OpenAI 兼容接口：dimensions=512
// 截断后必须重新归一化
float[] truncated = Arrays.copyOf(full, 512);
normalize(truncated);
```

收益：存储降 3 倍、检索更快。
代价：召回下降。必须在 golden set 上验证，经验是 **1536 → 512 通常掉 1~3 个点 recall@10**，能否接受取决于业务。

### 6.2 量化存储

| 方式 | 存储 | 召回影响 | 适用 |
|---|---|---|---|
| float32 | 4 字节/维 | 基线 | 默认 |
| float16 | 2 字节/维 | < 0.5% | 几乎无损，优先 |
| int8 | 1 字节/维 | 0.5~2% | 大规模候选召回 |
| binary | 1 bit/维 | 5~15% | 只做粗筛 + 精排重算 |

注意：**量化的召回损失要在切换前测**，不能"先上线再看看"。

### 6.3 不要为了省存储牺牲可回滚性

删掉 v1 索引能省一半存储，但在回滚窗口内这是不可逆操作。**存储成本 << 一次召回事故的成本**，这个账要算清楚。

---

## 七、七个真实踩坑

**坑 1：只切查询侧模型。**
最致命。表现为"没有任何报错，但答非所问"。防护：在检索入口断言 `queryModelId == indexModelId`，不一致直接抛异常而不是静默降级。

**坑 2：忘了归一化。**
旧模型输出已归一化，新模型没有。`cosine` 与 `dot_product` 在未归一化时结果完全不同。防护：无论模型是否归一化，写入前统一 L2 归一化，并把 `similarity` 固定为 `cosine`。

**坑 3：缓存 key 没带模型版本。**
`emb:sha256(text)` 这种 key 在换模型后会命中旧向量，导致"部分查询用新模型、部分用旧模型"。防护：`emb:{model_id}:{sha256(text)}`。

**坑 4：回填期间文档被删除。**
v2 索引里"复活"了已删除的文档，用户搜到不该看的内容。防护：删除写 tombstone，回填时校验 `doc.deleted == false`。

**坑 5：阈值硬编码。**
换模型后全部拒答或全部低分。防护：阈值与 `model_id` 绑定存储，切换时同步更新。

**坑 6：忽略 tokenizer 差异导致的成本误算。**
不同模型的 tokenizer 不同，同样文本的 token 数可能差 20%。预算按旧模型算，账单会超。防护：用新模型的 tokenizer 重新统计，再乘 1.2 安全系数。

**坑 7：混合检索权重没重调。**
BM25 分数与向量分数融合时，RRF 对分数不敏感（安全），但加权求和对方差敏感。换模型后向量分数分布变了，旧权重失效。防护：优先用 RRF；用加权时必须重新标定。

---

## 八、面试高频追问

**Q1：为什么不直接原地重建，选个低峰期？**
因为重建期间查询不可用，而 RAG 往往是 7×24 的在线服务；且重建失败没有退路（旧数据已删）。蓝绿的成本只是双倍存储，收益是零停机 + 可回滚。

**Q2：新旧向量能不能放同一个 collection，用 model_id 过滤？**
技术上可以，但查询时必须保证 `model_id` 过滤条件与查询向量模型一致，否则跨空间比较。一旦有人漏加过滤条件就是事故。物理隔离（两个 collection）能从根上消除这个风险。

**Q3：怎么证明新模型更好？**
三层：离线 golden set（recall@k、nDCG）+ 影子检索对比（overlap、分数分布）+ 灰度期业务指标（答案采纳率、点踩率、人工抽检通过率）。只有第一层不够，因为 golden set 可能不代表线上分布。

**Q4：迁移需要多久，怎么估？**
`总 token / 有效 TPM`。有效 TPM 要打折（并发竞争、重试、限流），经验按标称的 60% 估。再加 20% 缓冲。500 万 chunk × 400 token / 0.6M TPM ≈ 55 小时。

**Q5：灰度期用户看到的结果不一致怎么办？**
按租户切而不是按请求切，保证同一租户内一致；同一租户内的会话缓存也要在切换时清空，避免新旧结果混排。

**Q6：如果新模型维度更小，能复用旧索引吗？**
不能。向量维度是 schema 的一部分，必须新建索引。可以复用"文档解析与切分"的产物（chunk 文本），只重算向量。

**Q7：怎么处理多语言/多模态模型迁移？**
按语言/模态分别评测。多语言模型在中文长尾上的表现可能与英文差异很大，整体 recall 提升不代表每个语言都提升。必要时按语言路由到不同模型（索引也要分开）。

---

## 总结

Embedding 迁移的本质是**一次带状态、带读流量、带效果验证的数据迁移**。把它当成发布流程而不是配置变更，就不会翻车。

四句话记住：

1. **向量空间不可混**——一个索引只能有一个模型，隔离靠物理，不靠过滤条件；
2. **别名是切换开关**——索引别名 + 模型 id 必须原子地一起切；
3. **回填要可断点**——checkpoint、幂等键、单条失败不阻塞；
4. **阈值是模型属性**——换模型必须重标定，不能沿用旧常量。

最后一条工程建议：**把 `model_id` 写进每一个向量、每一条缓存、每一份配置**。当所有地方都能回答"这条向量是哪个模型产的"，迁移就只是一次普通的发布。
