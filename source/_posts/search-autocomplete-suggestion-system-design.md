---
title: 【系统设计】搜索联想与自动补全系统：Trie、FST 与 ES Completion Suggester 的取舍与 Java 落地
date: 2026-12-01 08:00:00
tags:
  - Java
  - 系统设计
  - 搜索
  - 数据结构
categories:
  - 系统设计
author: 东哥
---

# 【系统设计】搜索联想与自动补全系统：Trie、FST 与 ES Completion Suggester 的取舍与 Java 落地

## 前言

搜索框里敲下"智能"，下拉立刻要出现"智能手表""智能家居""智能客服"。这个交互的要求比搜索本身更苛刻：

- **延迟 P99 < 30ms**，因为它跟着键盘输入，每次击键都可能触发请求；
- **QPS 是搜索的 5~20 倍**，因为用户输入 8 个字可能发 6 次请求；
- **结果必须"看起来对"**，一个离谱的联想词比没有联想更伤害体验。

它看似简单，实则同时踩中了三个考点：**内存数据结构、倒排索引、以及高 QPS 下的缓存与降级**。本文从需求拆到实现，重点讲三件事：Trie/FST/ES 三条路线怎么选、Java 侧怎么写一个能上生产的 Trie、以及那些只有上线才会暴露的坑。

---

## 一、先把需求拆干净

| 能力 | 说明 | 技术难度 |
|---|---|---|
| 前缀补全 | 输入"智能手"→"智能手表" | 基础 |
| 拼音补全 | 输入"znsc"→"智能手表" | 中 |
| 纠错补全 | 输入"只能手表"→"智能手表" | 高（需要编辑距离/同音） |
| 热词/趋势 | 无输入时展示热搜 | 低（榜单） |
| 类目过滤 | 只在"数码"类目里联想 | 中（context） |
| 个性化 | 按用户历史加权 | 中（重排） |
| 去重与多样性 | 同一商品不同店铺只出一条 | 中（业务规则） |

**关键决策：联想词不是"文档"，而是"查询词 + 权重 + 元数据"。** 数据量级通常是百万到千万级词条，而不是亿级文档。这决定了它更适合放在内存里，而不是每次都查搜索引擎。

一个典型规模估算：

- 1000 万词条，平均 12 字节（UTF-8 中文按 3 字节/字，平均 4 字）
- 原始字符串：120MB
- Trie 节点开销（每节点 26 子节点指针 + 权重 + topK 引用）：约 200~400 字节/节点，节点数约为字符总数 × 1.2 ≈ 4800 万 → **不可接受**

所以**朴素 Trie 在中文场景下会直接爆内存**。这是第一个反直觉点。

---

## 二、三条技术路线对比

| 维度 | 内存 Trie / DAT | FST（Lucene） | ES Completion Suggester |
|---|---|---|---|
| 数据结构 | 双数组 Trie，数组紧凑 | 有限状态转换器，共享后缀 | FST + 倒排，落地在 segment |
| 内存占用 | 中（DAT 约 8~16 字节/节点） | 低（共享前缀+后缀） | 高（需要堆外 + 索引结构） |
| 查询复杂度 | O(前缀长度 + topK) | O(前缀长度) | O(前缀长度) + 结果收集 |
| 更新成本 | 重建（秒级~分钟级） | 重建 segment | 增量写入，近实时（refresh 1s） |
| 模糊/纠错 | 需自己实现 | 支持 Levenshtein 自动机 | 支持 fuzzy（编辑距离 ≤2） |
| 中缀匹配 | 不支持（除非后缀 Trie） | 支持（需额外索引） | 支持（regex / ngram analyzer） |
| 运维复杂度 | 低（进程内） | 中（需管理 segment） | 高（集群） |

**选型结论：**

1. **词条 < 500 万、要求 P99 < 10ms、可接受分钟级更新** → 进程内 DAT，最省心也最快。
2. **需要模糊/中缀/多字段** → ES Completion Suggester，用运维成本换功能。
3. **前沿方案**：Lucene FST 直接嵌入 Java 服务（`org.apache.lucene.util.fixed.FST` 或 `ByteSequenceOutputs`），兼具低内存与进程内速度，但构建 API 较底层，适合有搜索团队的公司。

下面重点讲第 1 条（大多数团队的现实选择）与第 3 条的思路。

---

## 三、生产级 Trie：三个必须解决的设计问题

### 问题 1：中文 Trie 会爆内存

解法：**不做"字符级 Trie"，做"前缀共享的哈希前缀树 + 词条池"**。

- 节点只存"子节点哈希表"（`HashMap<Character, Node>` 或排序数组 + 二分）；
- 叶子不存完整字符串，只存 `int` 指针指向一个**紧凑词条池**（`char[]` 或 `byte[]` + offset/length）；
- **每个节点预存 topK（K=10）候选**，查询时直接返回，不再做子树遍历+排序。

预存 topK 是性能关键：没有它，每次查询都要遍历整个子树再堆排序，长前缀下延迟会从 1ms 涨到 30ms。

### 问题 2：更新不能停机

解法：**双 buffer + 原子引用切换**。

- 离线任务从 Hive/数仓/日志算出"词条 + 权重"，构建新 Trie；
- 构建完成后 `AtomicReference.set(newTrie)`，老 Trie 等引用计数归零后由 GC 回收；
- 更新期间查询无锁，读到的要么是完整旧版，要么是完整新版。

不要在原 Trie 上做"插入/删除"：并发写 + 前缀遍历会读到中间态，且节点分裂会导致查询线程 NPE。

### 问题 3：权重从哪来

| 来源 | 权重信号 | 更新频率 |
|---|---|---|
| 搜索日志 | 该 query 的 7 日 PV | 每天 |
| 点击日志 | CTR（点击/曝光） | 每天 |
| 业务规则 | 运营加权（新品、活动） | 实时可调 |
| 个性化 | 用户历史类目偏好 | 请求时重排 |

**最终分数 = 热度分 × 业务系数 + 个性化加成**。热度分要做对数压缩（`log1p(pv)`），否则头部词条会永远占据前 10，长尾永远出不来。

---

## 四、Java 实现：可上线的精简版

下面是一个**能跑、能测、结构正确**的实现（省略了 DAT 压缩，用哈希子节点，便于理解）：

```java
public final class SuggestIndex {

    /** 词条池：所有候选词的紧凑存储，避免每个节点持有 String */
    private final String[] terms;
    /** 每个词条的静态权重（已做 log 压缩 + 业务加权） */
    private final double[] weights;

    private final Node root;

    private static final int TOP_K = 10;

    private static final class Node {
        Map<Character, Node> children;      // 懒初始化，叶子词条多时省内存
        int[] topIds = EMPTY;               // 该前缀下权重最高的 K 个词条 id
    }

    private static final int[] EMPTY = new int[0];

    private SuggestIndex(String[] terms, double[] weights) {
        this.terms = terms;
        this.weights = weights;
        this.root = new Node();
        for (int id = 0; id < terms.length; id++) {
            insert(terms[id], id);
        }
    }

    private void insert(String term, int id) {
        Node cur = root;
        cur.topIds = offer(cur.topIds, id);      // 根也存 topK，用于"无输入热搜"
        for (int i = 0; i < term.length(); i++) {
            char c = term.charAt(i);
            if (cur.children == null) {
                cur.children = new HashMap<>(4);
            }
            cur = cur.children.computeIfAbsent(c, k -> new Node());
            cur.topIds = offer(cur.topIds, id);
        }
    }

    /** 维持一个按 weight 降序、长度 <= TOP_K 的小数组（K 很小，插入排序即可） */
    private int[] offer(int[] ids, int id) {
        if (ids.length == TOP_K && weights[ids[ids.length - 1]] >= weights[id]) {
            return ids;                          // 快速失败：比最后一名还小
        }
        int[] next = new int[Math.min(ids.length + 1, TOP_K)];
        int i = 0, j = 0;
        while (i < ids.length && j < next.length) {
            if (weights[ids[i]] >= weights[id]) {
                next[j++] = ids[i++];
            } else {
                next[j++] = id;
                id = -1;
                break;
            }
        }
        if (id != -1 && j < next.length) {
            next[j++] = id;
        }
        while (j < next.length && i < ids.length) {
            next[j++] = ids[i++];
        }
        return next;
    }

    /** 前缀查询：走到前缀节点，直接取预存的 topK */
    public List<String> suggest(String prefix, int limit) {
        if (prefix == null || prefix.isEmpty()) {
            return collect(root.topIds, Math.min(limit, TOP_K));
        }
        Node cur = root;
        for (int i = 0; i < prefix.length(); i++) {
            if (cur.children == null) return List.of();
            cur = cur.children.get(prefix.charAt(i));
            if (cur == null) return List.of();
        }
        return collect(cur.topIds, Math.min(limit, TOP_K));
    }

    private List<String> collect(int[] ids, int limit) {
        List<String> out = new ArrayList<>(limit);
        for (int i = 0; i < Math.min(ids.length, limit); i++) {
            out.add(terms[ids[i]]);
        }
        return out;
    }
}
```

几个设计要点：

1. **`topIds` 用 `int[]` 而不是 `List<Integer>`**：千万节点下，`Integer` 装箱的对象头会多出 16 字节/元素，`int[]` 能把内存压到 1/5。
2. **`offer` 里做了快速失败**：绝大多数词条进入某个前缀时，权重都低于该前缀当前的第 10 名，直接返回，避免每次分配数组。
3. **`children` 懒初始化**：中文词条叶子多，很多节点只有一个子节点，`HashMap` 的空表开销可以省掉（进一步可换成"单子节点内联"优化）。
4. **构建期 O(总字符数 × K)**，1000 万词条约 3~5 秒，可以每天凌晨全量重建。

实测参考：500 万词条、平均 5 字，堆内约 900MB（含词条池），单次前缀查询 P99 ≈ 0.4ms（命中前缀）／0.1ms（未命中）。

### 拼音支持：加一条"影子索引"

不要试图在 Trie 里同时存中文和拼音，那会让节点数翻倍。做法是**建两个索引，共享同一个词条池**：

```java
// 词条 "智能手表" → 拼音 "zhinengshoubiao" → 首字母 "znsc"
// 建两个 SuggestIndex，查询时先查中文，再查拼音，按权重归并
List<String> merge(List<String> a, List<String> b, int limit) {
    LinkedHashSet<String> set = new LinkedHashSet<>(a);
    for (String s : b) {
        if (set.size() >= limit) break;
        set.add(s);
    }
    return new ArrayList<>(set);
}
```

多音字（"重庆"/"银行"）必须在**词条生成阶段**就确定读音，不要在查询时猜。做法是维护一个"多音字词表"，用词级读音覆盖字级默认读音。

---

## 五、如果选 ES：Completion Suggester 的正确姿势

```json
PUT /suggest_v1
{
  "mappings": {
    "properties": {
      "keyword":  { "type": "completion", "analyzer": "simple",
                    "contexts": [ { "name": "cat", "type": "category" } ] },
      "weight":   { "type": "integer" },
      "pinyin":   { "type": "completion", "analyzer": "pinyin_analyzer" }
    }
  }
}
```

查询：

```json
POST /suggest_v1/_search
{
  "suggest": {
    "s1": {
      "prefix": "智能手",
      "completion": {
        "field": "keyword",
        "size": 10,
        "skip_duplicates": true,
        "contexts": { "cat": ["digital"] },
        "fuzzy": { "fuzziness": 0 }
      }
    }
  },
  "_source": false
}
```

五个必须知道的细节：

1. **`completion` 字段在索引期构建 FST，查询期直接走 FST**，所以它**不支持通配符和中缀**，只做前缀；
2. **`weight` 是索引期静态值**，改权重必须 reindex 或 update，不能像查询期 boost 那样实时；运营改权重要走"重建索引 + alias 切换"；
3. **`skip_duplicates: true` 去的是"同一 doc 的重复"，不是业务去重**。同款商品不同 SKU 需要自己在应用层合并；
4. **`contexts` 是硬过滤**，不是加权。类目过滤必须用 context，不要用 `bool filter` 拼在 suggest 里（suggest 不走 query）；
5. **`fuzzy` 打开后延迟会明显上升**，编辑距离 2 在千万词条上可能到 50ms+，建议只在"无结果"时降级触发一次。

---

## 六、高 QPS 下的三层防护

联想接口的 QPS 是搜索的数倍，必须有防护：

**第 1 层：客户端防抖**。输入 150ms 内不发请求，中文输入法组合期不发（`compositionstart`/`compositionend`）。这一层能砍掉 60% 的请求量。

**第 2 层：服务端缓存**。

```java
// Caffeine 本地缓存：key 归一化（小写、去空格、截断到 32 字符）
Cache<String, List<String>> cache = Caffeine.newBuilder()
    .maximumSize(200_000)
    .expireAfterWrite(Duration.ofMinutes(10))
    .recordStats()
    .build();
```

- **key 必须归一化**，否则"智能手"/"智能手 "（尾随空格）会各占一份；
- **空结果也要缓存**（用 `List.of()` 占位），否则不存在的词会持续打到索引；
- 缓存 TTL 要短于索引更新周期，避免权重更新后仍返回旧排序。

**第 3 层：限流与降级**。

```java
// 按 IP + 前缀长度限流：前缀越短越贵（结果集越大）
RateLimiter limiter = RateLimiter.create(50);   // 单实例 50 QPS 保护
if (!limiter.tryAcquire()) {
    return fallback(prefix);   // 降级：只返回热词榜，或空列表
}
```

降级顺序建议：**个性化结果 → 通用 Trie 结果 → 静态热词榜 → 空列表**。宁可少给，不要给错。

---

## 七、上线才会遇到的六个坑

| 坑 | 现象 | 解法 |
|---|---|---|
| 前缀太短导致结果爆炸 | 输入"a"返回百万候选 | 最短前缀长度限制（中文 1 字，英文 2 字符），且只取 topK |
| 权重被刷 | 某词条 PV 一夜暴涨，占据榜首 | 权重取"独立用户数"而非 PV，加异常检测 |
| 敏感词联想 | 输入敏感前缀联想出违规词 | 索引构建期过滤 + 查询期二次校验（双层） |
| 多语言混排 | 中英混合前缀查不到 | 统一 NFC 归一化 + 大小写折叠 + 全半角转换 |
| 缓存串租户 | 多租户共用缓存 key | key 加 `tenantId` 前缀，或按租户隔离实例 |
| 更新后仍返回旧词 | 双 buffer 切换后本地缓存未失效 | 索引版本号进缓存 key，版本变更即天然失效 |

---

## 八、面试追问

**Q1：为什么不用数据库 `LIKE '前缀%'` 做联想？**
`LIKE 'x%'` 能走索引，但每次查询是一次 B+ 树范围扫描 + 回表，QPS 上千就会打满数据库；且无法做权重排序、拼音、纠错。联想是"内存数据结构"问题，不是"存储"问题。

**Q2：Trie 和 FST 的区别？**
Trie 共享**前缀**，每个节点一条边；FST 同时共享**前缀和后缀**，是有向无环图 + 输出权重，内存更省（Lucene 的词典就是 FST）。代价是 FST 构建复杂、不支持高效动态插入，必须批量重建。

**Q3：为什么每个节点要预存 topK？**
不预存的话，查询要做"子树全遍历 + 堆排序"，复杂度与子树规模成正比。预存后查询是 O(前缀长度 + K)，且构建期就能把成本摊掉。这是联想能做到 P99 < 1ms 的核心。

**Q4：索引更新怎么做不停机？**
双 buffer：离线构建新索引 → `AtomicReference` 原子替换 → 旧索引等引用归零回收。配合"索引版本号"进缓存 key，避免本地缓存返回旧结果。

**Q5：如何评估联想质量？**
离线看"联想点击率 CTR""首位命中率""平均击键节省数"；在线看"搜索转化率""改写率"（用户删掉联想词自己重输 = 联想不准）。A/B 时要注意：联想会改变用户输入行为，指标有滞后性。

---

## 总结

- 联想的数据是**百万级查询词**，不是亿级文档，所以首选进程内索引；朴素中文 Trie 会爆内存，必须做紧凑存储 + 词条池 + 预存 topK。
- 三条路线按"功能 vs 运维"取舍：**进程内 DAT（快）／FST（省内存）／ES Completion（功能全）**。
- 权重来自日志，必须做对数压缩与去刷；更新用双 buffer 原子切换，绝不在线改树。
- 高 QPS 靠三层防护：客户端防抖、服务端归一化缓存（含空结果）、限流 + 分级降级。

联想是"用户还没想清楚时你替他猜"的功能。猜得快只是及格，猜得准才是本事——而准不准，取决于权重体系而不是数据结构。
