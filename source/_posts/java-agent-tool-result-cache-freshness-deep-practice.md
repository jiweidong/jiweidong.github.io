---
title: 【Java AI】Agent 工具结果缓存与新鲜度治理深度实战：哪些能缓存、什么时候必须重取、怎么让模型知道数据几点的
date: 2026-12-23 09:00:00
tags:
  - Java
  - AI
  - Agent
  - 工具调用
  - 缓存
  - Spring AI
categories:
  - Java AI
author: 东哥
---

# 【Java AI】Agent 工具结果缓存与新鲜度治理深度实战

## 一、先看一个「省钱省出事故」的缓存

一个客服 Agent 有 12 个工具：查订单、查库存、查物流、查优惠券、查用户画像、查发票……上线后账单很漂亮：工具调用 P95 从 1.2s 降到 180ms，日均调用量降了 62%。

然后出事了。用户问「我昨天买的这台机器还有货吗」，Agent 返回了「有货，还剩 3 台」，实际库存 0，已经卖完两天——因为「库存查询」这个工具的结果被缓存了 **72 小时**。

事后复盘发现三件事，全都指向同一个根因：

1. **缓存的粒度错了**：按「工具名 + 参数 JSON 字符串」做 key，但参数里带了 `user_id` 之外的会话上下文，命中率虚高；
2. **缓存的对象错了**：库存这种「价格/数量」类数据，天生是**高波动**的，被当成了「用户画像」类的慢变数据；
3. **缓存对模型不可见**：模型拿到的是和实时数据完全一样的 JSON，根本不知道自己看到的是 2 天前的快照，于是它用「确定」的语气回答了一个不确定的事实。

所以这一篇要解决的问题不是「怎么加缓存」，而是三家事：**哪些工具能缓存、key 怎么设计才不越权、缓存结果怎么让模型「看见新鲜度」**。

---

## 二、先分类：哪些工具「能」缓存

Agent 工具不能像普通 HTTP 接口那样一刀切。先按**副作用**分四级：

| 级别 | 特征 | 例子 | 能否缓存结果 |
|---|---|---|---|
| L0 纯读、静态 | 结果几乎不变 | 汇率表、城市编码、国家列表 | ✅ 长 TTL（小时~天） |
| L1 纯读、慢变 | 分钟/小时级变化 | 商品详情、用户画像、组织架构 | ✅ 短 TTL（分钟级）+ 条件校验 |
| L2 纯读、快变 | 秒/分钟级变化 | 库存、价格、物流轨迹、余额 | ⚠️ 极短 TTL（5~60s）或必须 `as-of` 标注 |
| L3 有副作用 | 写/发/扣款/发消息 | 下单、退款、发短信、建工单 | ❌ 绝不做结果缓存 |

**L3 永远不缓存**——不是「缓存会过期」，而是「重复执行本身就是错的」。L3 需要的是**幂等键**（idempotency key），不是缓存：

```java
// L3 的正确做法：幂等记录，而不是结果缓存
String idemKey = idemKey(toolName, tenantId, args);
if (idemStore.exists(idemKey)) {
    return idemStore.getResult(idemKey);   // 同一次请求的重放，返回首次结果
}
```

注意区别：

- **缓存**：不同请求、相同参数 → 复用结果（业务上允许「不新鲜」）。
- **幂等**：同一次逻辑操作的重试 → 复用结果（业务上必须「只有一次」）。

把这两件事混在一起，就会出现「用户点了两次退款，第二次被缓存挡住说成功，实际没退」或者「重试被当成新请求，退了两笔」。

### L2 的判定标准

我一般用一句话判断：**如果用户看到这个数据后做一个决策，这个决策错了会不会造成损失？**

- 查物流 → 知道「到哪了」→ 不会立刻造成损失 → 可短缓存；
- 查余额 → 决定「能不能下单」→ 会 → 必须实时或强提示；
- 查优惠券可不可用 → 决定「付多少钱」→ 会 → 实时。

---

## 三、Key 设计：代理缓存 90% 的事故都在这里

### 3.1 key 必须包含的维度

```java
public record ToolCacheKey(
    String tenantId,        // 租户隔离：必须
    String principalScope,  // 用户/角色，涉及权限过滤的数据必须
    String toolName,        // 工具名
    String toolVersion,     // 工具版本（发布后旧结果不能用）
    String canonicalArgs    // 规范化后的参数
) {}
```

少一个就出事，逐个说：

- **`tenantId`**：多租户 SaaS 里，A 租户的用户画像缓存被 B 租户命中，属于数据泄露事故；
- **`principalScope`**：同一个租户内不同角色可见的数据范围不同（比如客服只能查自己负责的客户），只按 tenant 做 key 会把「管理员能看到」的结果给到「客服」；
- **`toolVersion`**：工具换了实现（比如从「查订单 v1」改成「查订单 v2，多了金额明细字段」），旧缓存的结果结构不兼容，会让模型解析失败或误读。

### 3.2 参数必须规范化（canonicalization）

```java
public final class CanonicalArgs {

    private static final ObjectMapper MAPPER = new ObjectMapper()
        .configure(SerializationFeature.ORDER_MAP_ENTRIES_BY_KEYS, true)
        .configure(MapperFeature.SORT_PROPERTIES_ALPHABETICALLY, true);

    public static String of(String rawJson) {
        JsonNode node = readTree(rawJson);
        JsonNode normalized = normalize(node);
        return writeValueAsString(normalized); // key 排序 + 数字/布尔归一
    }

    private static JsonNode normalize(JsonNode node) {
        if (node.isObject()) {
            ObjectNode out = JsonNodeFactory.instance.objectNode();
            List<String> names = new ArrayList<>();
            node.fieldNames().forEachRemaining(names::add);
            Collections.sort(names);
            for (String n : names) {
                out.set(n, normalize(node.get(n)));
            }
            return out;
        }
        if (node.isArray()) {
            ArrayNode arr = JsonNodeFactory.instance.arrayNode();
            node.forEach(e -> arr.add(normalize(e)));
            return arr;
        }
        if (node.isNumber()) {
            return JsonNodeFactory.instance.numberNode(node.decimalValue().stripTrailingZeros());
        }
        return node;
    }
}
```

不规范化就会产生「同一语义、不同字符串」：

| 模型输出的参数 | 不规范化 | 规范化后 |
|---|---|---|
| `{"a":1,"b":2}` vs `{"b":2,"a":1}` | 两个 key，命中率腰斩 | 相同 |
| `1` vs `1.0` vs `"1"` | 三个 key | 相同 |
| `" 北京 "` vs `"北京"` | 两个 key | trim 后相同 |
| `null` 字段省略 vs 显式 null | 两个 key | 统一省略/保留 |

### 3.3 绝对不要用「语义相似」做工具结果缓存

LLM 的回答缓存可以做语义匹配（问法不同、意思相同 → 复用答案），**工具结果缓存不行**。

原因很简单：工具参数是**精确语义**的。`{"orderId":"1001"}` 和 `{"orderId":"1002"}` 语义上相似度 0.99，但结果完全不同；`{"date":"2026-12-23"}` 和 `{"date":"2026-12-24"}` 也一样。如果用一个 embedding 相似度阈值去命中，就会把「别人的订单」返回给你。

**工具缓存必须 exact match**，只做规范化，不做相似度。

---

## 四、新鲜度：三种机制，从弱到强

### 4.1 TTL：最简单，也最容易拍脑袋

按工具语义分档：

```java
public enum Freshness {
    STATIC(Duration.ofHours(24)),      // 国家/城市/汇率表
    SLOW(Duration.ofMinutes(30)),      // 商品详情、用户画像
    FAST(Duration.ofSeconds(30)),      // 库存、价格
    VOLATILE(Duration.ofSeconds(5)),   // 余额、券状态
    NONE(Duration.ZERO)                // 不缓存
}
```

TTL 不是拍脑袋，要有一个算式：`TTL ≤ 业务可接受的最大陈旧时间`。比如「库存显示」业务能接受 30 秒陈旧，那 TTL 就设 30 秒，不是 30 分钟。

### 4.2 条件请求（ETag / 版本号）

对支持条件请求的上游，缓存里存 `ETag`/`Last-Modified`，下次带 `If-None-Match` 去问：

- `304 Not Modified` → 刷新 TTL，**复用旧 body**；
- `200` → 更新缓存。

这样既能保证「每次都能拿到最新」，又能省掉 body 传输和解析。前提是上游支持；很多内部 RPC 没有 ETag，可以用上游返回的 `version`/`updateTime` 字段自制。

### 4.3 写入失效（write-through invalidation）

只读缓存 + TTL 的死穴是：**数据变更后，TTL 内仍然读到旧值**。例如用户刚改了收货地址，30 分钟内查地址都返回旧值。

做法是把「写操作」和「缓存失效」绑在一起：任何写路径（不管是不是 Agent 触发的）都需要发一条失效事件。

```java
// 写成功后发失效事件（本地事件总线 / MQ 都可以）
eventBus.publish(new CacheInvalidation("user_profile", "user:" + userId));

// 消费端按 tag 删除
cache.invalidateByTag("user:" + userId);
```

Redis 侧可以用 tag set 维护「tag → keys」映射：

```
SADD tag:user:1001 tool:user_profile:tenant1:user:1001
SADD tag:user:1001 tool:user_coupon:tenant1:user:1001
# 失效时
SMEMBERS tag:user:1001 → DEL 所有 key → DEL tag:user:1001
```

注意：**tag 集合本身要有 TTL**，否则会无限长。

---

## 五、让模型「看见新鲜度」：信封模式

这是最容易被忽略、但收益最大的一步。

不要在缓存命中时直接返回原始 JSON。返回一个**信封**：

```json
{
  "data": { "sku": "A123", "stock": 3 },
  "meta": {
    "cached": true,
    "asOf": "2026-12-23T07:52:11Z",
    "ageSeconds": 478,
    "freshness": "FAST",
    "source": "inventory-service"
  }
}
```

然后在系统提示里加一条规则：

> 工具结果包含 `meta.asOf` 与 `meta.ageSeconds`。如果 `freshness` 为 `FAST`/`VOLATILE` 且 `ageSeconds` 超过对应阈值，你必须在回答中说明「该数据为 X 分钟前的快照，建议重新查询」，或调用工具重取（带 `fresh=true`）。

这样做的三个好处：

1. **模型不会把陈旧数据说成「现在」**，避免幻觉式断言；
2. 模型可以自主决定要不要重取（比如用户明确问「现在还有吗」）；
3. 出了问题可追溯——回答里自带数据时间。

> 注意：`meta` 字段不要喂给下游工具做参数。有些团队会把整个工具结果再塞进下一次调用的参数里，结果 `meta` 被当成业务字段，越滚越大。工具返回结构应该由 schema 固定，`meta` 是**模型可见、程序不消费**的部分。

---

## 六、Spring AI 落地：给 ToolCallback 套一层装饰器

Spring AI 的 `ToolCallback` 是一个很干净的抽象（`getToolDefinition()` + `call(...)`），非常适合用**装饰器**加缓存，不用动原有工具实现：

```java
public class CachingToolCallback implements ToolCallback {

    private final ToolCallback delegate;
    private final ToolResultCache cache;
    private final ToolPolicy policy;

    public CachingToolCallback(ToolCallback delegate, ToolResultCache cache, ToolPolicy policy) {
        this.delegate = delegate;
        this.cache = cache;
        this.policy = policy;
    }

    @Override
    public ToolDefinition getToolDefinition() {
        return delegate.getToolDefinition();
    }

    @Override
    public String call(String toolInput) {
        return call(toolInput, null);
    }

    @Override
    public String call(String toolInput, ToolContext toolContext) {
        ToolDefinition def = delegate.getToolDefinition();
        String name = def.name();

        if (!policy.cacheable(name)) {
            return delegate.call(toolInput, toolContext);
        }

        String key = cache.key(
            tenantOf(toolContext),
            scopeOf(toolContext),
            name,
            policy.version(name),
            CanonicalArgs.of(toolInput)
        );

        // Caffeine 的 get(key, loader) 对同一个 key 是原子的，
        // 天然做 single-flight：并发 100 个相同请求只会真正调用一次工具
        CachedResult result = cache.get(key, policy.ttl(name), () -> {
            String raw = delegate.call(toolInput, toolContext);
            return new CachedResult(raw, Instant.now());
        });

        return envelope(result, policy.freshness(name));
    }
}
```

`ToolResultCache` 用 Caffeine 做 L1，按 value 里的 `ttl` 做 per-entry 过期：

```java
public class ToolResultCache {

    private final Cache<String, CachedResult> local = Caffeine.newBuilder()
        .maximumSize(20_000)
        .expireAfter(new Expiry<String, CachedResult>() {
            @Override
            public long expireAfterCreate(String key, CachedResult value, long currentTime) {
                return value.ttlNanos();
            }
            @Override
            public long expireAfterUpdate(String key, CachedResult value,
                                          long currentTime, long currentDuration) {
                return value.ttlNanos();
            }
            @Override
            public long expireAfterRead(String key, CachedResult value,
                                        long currentTime, long currentDuration) {
                return currentDuration; // 读不续期，避免"越读越新"
            }
        })
        .recordStats()
        .build();

    public CachedResult get(String key, Duration ttl, Supplier<CachedResult> loader) {
        return local.get(key, k -> loader.get().withTtl(ttl));
    }

    public void invalidateByTag(String tag) {
        // 生产环境还需要一层 Redis 的 tag 索引，见上文
    }
}
```

几个必须注意的工程细节：

1. **`get(key, loader)` 的异常不会缓存**，这是好事（错误结果不能当缓存）；但会导致「上游挂了 → 每次重试都打上游」的惊群，需要配合熔断/负缓存；
2. **`Expiry.expireAfterRead` 不要返回完整 TTL**，否则每次命中都续期，缓存永远不会淘汰（这是「缓存永不失效」的经典 bug）；
3. **L1 的 `maximumSize` 要配得比工具种类大**：工具缓存 key 是租户×用户×参数组合，天然高基数，`maximumSize` 太小会导致频繁 evict，命中率虚高但成本高；
4. **不要缓存超长结果**：一个「查日志」工具返回 2MB 文本，缓存它会把内存吃光；按结果字节数设上限（比如 > 64KB 不缓存），并截断后再返回给模型。

---

## 七、指标：怎么证明缓存「有用且没害人」

只看 `cache.hitRate()` 是不够的。我建议至少五个指标：

| 指标 | 定义 | 用途 |
|---|---|---|
| `tool_cache.hit_ratio` | 命中 / 总调用 | 基础健康度 |
| `tool_cache.stale_hit_ratio` | age > 业务阈值 的命中占比 | **发现「陈旧但仍被命中」** |
| `tool_cache.avoided_calls` | 命中数（估算省钱/省时） | 收益量化 |
| `tool_cache.wrong_ratio` | 通过回放/人工标注判定的「错缓存」 | **唯一能证明没害人的指标** |
| `tool_cache.load_latency_p95` | 未命中的加载耗时 | 判断缓存是否把慢调用变了快调用 |

`stale_hit_ratio` 是最容易被忽略的：TTL 设 30 分钟，但业务只接受 5 分钟陈旧——命中率 99% 又怎样？这个指标会直接把问题暴露出来。

### 评测怎么做

用**回放**：把一周的真实 tool call 轨迹录下来（工具名、参数、时间），分别用「开缓存」和「关缓存」跑一遍，比较：

- 答案正确率（用 LLM-as-Judge 或人工标注）；
- 是否有「因为缓存陈旧导致的错误断言」；
- 平均延迟与调用量。

这个评测能回答一个尖锐问题：**缓存到底省了钱，还是买了事故？**

---

## 八、踩坑清单

| 坑 | 后果 | 正确做法 |
|---|---|---|
| key 里没有 tenant/user | 越权返回别人的数据 | key 必含 tenant + scope |
| key 里没有工具 version | 发布后结构不兼容 | version 进入 key 或整体失效 |
| 缓存 L3 写工具 | 重复下单、重复退款 | 只对 L0~L2 缓存；写工具用幂等 |
| 用语义相似匹配工具参数 | 张冠李戴 | 只做规范化 + exact match |
| `expireAfterRead` 返回完整 TTL | 缓存永不淘汰 | 读不续期，或续期上限封顶 |
| 负缓存不设短 TTL | 一次空结果，长时间查不到 | 负缓存单独 10~30s |
| 不区分「空结果」和「调用失败」 | 失败被缓存，永久错误 | 异常不写缓存；空结果单独标记 |
| 缓存超大结果 | 内存爆炸、context 爆炸 | 字节上限 + 截断 |
| 不告诉模型 `asOf` | 模型把旧数据说成当前 | 信封 + 提示词约束 |
| L1/L2 不一致 | 命中旧值 | 失效广播 + 版本号前缀；或只读 L2 |

---

## 九、面试追问

**Q1：Agent 的工具缓存和普通接口缓存有什么区别？**
三个区别：① **副作用语义**——工具可能是写操作，不能缓存结果；② **隔离维度更多**——不仅要按 URL 参数，还要按租户、用户权限范围、工具版本；③ **结果要暴露新鲜度**——普通缓存命中就行，Agent 缓存必须把 `asOf` 告诉模型，否则模型会做确定性断言。

**Q2：TTL 怎么定？**
从业务可接受的最大陈旧时间倒推，不是从「命中率好看」倒推。库存/价格这类快变数据 5~60 秒，画像类 30 分钟，静态表 24 小时。同时用 `stale_hit_ratio` 监控「命中但已经超业务容忍度」的比例。

**Q3：缓存和幂等键怎么区分？**
缓存解决「相同参数的不同请求能不能复用结果」；幂等键解决「同一个逻辑操作的重试怎么确保只执行一次」。前者允许时间上的陈旧，后者必须保证语义上只做一次。写工具两者都不能省：**幂等键是必须的，缓存是禁止的**。

**Q4：并发 100 个请求同一 key，怎么保证只打一次上游？**
本地用 Caffeine 的 `get(key, loader)`（原子加载，单 JVM 内 single-flight）；跨实例则用 Redis 分布式锁,或接受少量重复调用（配合幂等）。分布式锁要设租约和续期，别用 `SETNX` 死锁。

---

## 十、小结

- **先分类再缓存**：L0~L2 可缓存，L3 绝不缓存（用幂等）；
- **key 是生命线**：tenant + scope + tool + version + canonical args，少一个就是事故；
- **新鲜度要可见**：TTL、ETag、写失效三条路，最终都要让模型看到 `asOf`；
- **缓存必须可证明没害人**：命中率只是入口，`stale_hit_ratio` 和回放评测才是真凭据。
