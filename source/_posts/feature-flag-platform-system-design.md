---
title: 【系统设计】特性开关（Feature Flag）平台架构设计：请求级评估、分桶一致性与开关腐烂治理
date: 2026-12-12 08:20:00
tags:
  - 系统设计
  - Java
  - 架构
  - 灰度
categories:
  - 系统设计
author: 东哥
---

# 【系统设计】特性开关（Feature Flag）平台架构设计

## 前言

先说一个常见误解：**「我们已经有 Apollo/Nacos 配置中心了，为什么还要特性开关平台？」**

因为配置中心和特性开关解决的不是同一个问题：

| 维度 | 配置中心（Apollo/Nacos） | 特性开关（Feature Flag） |
|---|---|---|
| 变更对象 | 全局参数（超时、线程数、开关值） | 单个请求是否走某条代码路径 |
| 读取位置 | 应用启动/定时刷新，读一次用很久 | 在**请求链路上**评估，每次请求都可能不同 |
| 评估依据 | 无（就是值本身） | 用户 ID、租户、设备、地域、版本、百分比 |
| 性能要求 | 毫秒级读本地缓存即可 | 亚毫秒，且不能有网络调用 |
| 生命周期 | 长期存在 | **本质是临时的**，上线后必须清理 |
| 失败语义 | 用旧值 | 必须有默认值，绝不能「拉不到就全关」 |

如果只是「加个 if 判断」，用配置中心也能凑合。但当你有 200 个开关、要给 5% 的租户灰度、要在 3 秒内全网关闭一个有问题的功能、要回答「这个开关现在能不能删」，就需要一个专门的平台。

这篇文章从**评估引擎、数据模型、SDK 设计、生命周期治理**四个角度，讲清楚一个能上生产的特性开关平台该怎么设计。

---

## 一、先分类：四种开关，四种生命周期

很多开关平台失败的原因是「用一个模型套所有场景」。实际上开关至少有四类：

| 类型 | 目的 | 典型生命周期 | 例子 |
|---|---|---|---|
| Release（发布开关） | 让未完成的代码先进主干 | 天~周 | `new-checkout-flow` |
| Experiment（实验开关） | A/B 测试，按指标决策 | 周~月 | `price-display-v2` |
| Ops（运维开关） | 故障时快速降级/关闭 | 长期（少量） | `enable-recommend-fallback` |
| Permission（授权开关） | 按租户/套餐开放功能 | 长期（与商业模型绑定） | `feature.export.pdf` |

生命周期不同，治理策略就不同：

- Release 开关**必须**在功能全量后删除，否则代码里会永久留着一个恒为 true 的分支；
- Experiment 开关要在实验结束后清理变体代码；
- Ops 开关要保留，但要有「最后一次验证时间」，半年没动过的要演练或删除；
- Permission 开关是产品能力的一部分，不删，但要和计费/套餐系统对齐。

**把类型作为一等字段存下来**，是后面所有治理报表的基础。

---

## 二、数据模型

最小可用的模型是五张表：

```sql
-- 开关定义
CREATE TABLE flag (
  id            BIGINT PRIMARY KEY,
  flag_key      VARCHAR(128) NOT NULL,      -- 全局唯一，如 checkout.new_flow
  flag_type     VARCHAR(16)  NOT NULL,      -- RELEASE/EXPERIMENT/OPS/PERMISSION
  description   VARCHAR(512) NOT NULL,
  default_value JSON         NOT NULL,      -- 评估不到时的兜底
  variants      JSON         NOT NULL,      -- 变体集：on/off 或 A/B/C
  created_at    DATETIME     NOT NULL,
  owner         VARCHAR(64)  NOT NULL,
  UNIQUE KEY uk_flag_key (flag_key)
);

-- 环境维度的状态（dev/staging/prod 独立）
CREATE TABLE flag_env (
  flag_id     BIGINT NOT NULL,
  env         VARCHAR(16) NOT NULL,
  status      VARCHAR(16) NOT NULL,         -- DRAFT/ACTIVE/ARCHIVED
  version     BIGINT NOT NULL,              -- 单调递增，用于 SDK 增量同步
  updated_at  DATETIME NOT NULL,
  PRIMARY KEY (flag_id, env)
);

-- 规则（按顺序匹配，命中即返回）
CREATE TABLE flag_rule (
  id          BIGINT PRIMARY KEY,
  flag_id     BIGINT NOT NULL,
  env         VARCHAR(16) NOT NULL,
  priority    INT NOT NULL,                 -- 小者优先
  conditions  JSON NOT NULL,                -- 条件表达式树
  percentage  INT NOT NULL,                 -- 0~100000（万分位）
  variant     VARCHAR(32) NOT NULL,
  description VARCHAR(256)
);

-- 用户分群（可复用）
CREATE TABLE segment (
  id         BIGINT PRIMARY KEY,
  seg_key    VARCHAR(64) NOT NULL,
  env        VARCHAR(16) NOT NULL,
  conditions JSON NOT NULL
);

-- 审计（谁在什么时候把哪个开关从什么改成什么）
CREATE TABLE flag_audit (
  id         BIGINT PRIMARY KEY,
  flag_key   VARCHAR(128) NOT NULL,
  env        VARCHAR(16) NOT NULL,
  actor      VARCHAR(64) NOT NULL,
  before_val JSON,
  after_val  JSON,
  reason     VARCHAR(512),
  created_at DATETIME NOT NULL
);
```

三个设计决策值得说明：

1. **百分比用万分位整数**（0~100000），不用浮点。浮点比较在不同语言/SDK 上会有边界差异，两个 SDK 对同一个用户可能给出不同结果。
2. **规则有序**（`priority`），命中即返回。这比「规则集合求交并」简单得多，也更容易解释「为什么这个用户看到了新功能」。
3. **`flag_env.version` 单调递增**，SDK 用它做增量拉取：`GET /flags?since=1234` 只返回 version > 1234 的变更。这比全量拉取省 90% 流量。

---

## 三、评估引擎：三个必须做对的地方

### 3.1 分桶必须稳定且均匀

```java
public final class Bucket {
    /** 稳定分桶：同一 (flagKey, entityId) 永远落在同一桶 */
    public static int of(String flagKey, String entityId) {
        long h = Hashing.murmur3_128()
                .hashString(flagKey + ":" + entityId, StandardCharsets.UTF_8)
                .asLong();
        return (int) Math.floorMod(h, 100_000L);   // 0 ~ 99999
    }
}
```

三个要点：

- **必须混入 `flagKey`**：否则同一个用户在 A 开关的 10% 和 B 开关的 10% 永远是同一批人，实验之间相互污染。
- **必须用稳定哈希**：`String.hashCode()` 在不同 JVM 上虽然稳定，但 32 位空间在百万用户下碰撞明显；Murmur3/xxHash 更均匀。
- **必须 `floorMod` 而不是 `%`**：`asLong()` 可能为负，`%` 会返回负数，导致分桶区间错乱（这是线上真实出现过的事故）。

### 3.2 条件表达式要可解释、可校验

不要用脚本（Groovy/JS）做条件——性能不可控、安全不可控、跨语言 SDK 无法一致实现。用**受限的声明式条件树**：

```json
{
  "all": [
    { "attr": "tenantId", "op": "IN", "values": ["acme", "globex"] },
    { "any": [
        { "attr": "appVersion", "op": "GTE", "value": "3.2.0" },
        { "attr": "betaTester", "op": "EQ", "value": true }
    ]}
  ]
}
```

只支持 `EQ/NE/IN/NOT_IN/GT/GTE/LT/LTE/MATCH/EXISTS` 这些算子，属性来自请求上下文（`tenantId`、`userId`、`appVersion`、`region`、`device`…）。

好处是：

- 可以在服务端做静态校验（类型、属性名白名单），避免上线后大面积评估异常；
- 每个 SDK 用同样的语义实现，结果一致；
- 出问题能打印「哪一条条件不满足」，可解释。

### 3.3 评估顺序与默认值

```
1. 若开关不存在 / 该环境未启用      → 返回 default_value
2. 若 kill switch 打开（OPS 开关）   → 返回预设的降级值
3. 按 priority 顺序匹配规则
   - 命中 → 若规则含 percentage，再做分桶判断；否则直接返回该规则变体
   - 未命中 → 下一条
4. 所有规则未命中                   → 返回 default_value
```

注意第 1 步：**开关不存在时必须返回 `default_value`，而不是抛异常**。这条看似废话，实际上是「SDK 版本比平台旧」时的唯一保命机制——新增开关在旧 SDK 里查不到，必须走默认值而不是崩。

---

## 四、架构：SDK 本地评估 + 推送同步

```
┌──────────────┐   长轮询/SSE    ┌─────────────────┐
│  App (SDK)   │ ◀────────────── │  Flag Service   │
│              │                 │  (Config API)   │
│ ┌──────────┐ │                 └────────┬────────┘
│ │ 内存快照  │ │                          │
│ │ (不可变)  │ │                 ┌────────▼────────┐
│ └──────────┘ │                 │  MySQL + Redis  │
└──────────────┘                 └─────────────────┘
        ▲
        │ 兜底：本地文件 / 启动参数
```

### 4.1 为什么必须本地评估

如果每次 `isOn()` 都走 HTTP，一个 5000 QPS 的服务会额外增加 5000 QPS 的开关查询，P99 直接翻倍。更重要的是：**开关服务挂了不能导致业务挂**。

所以评估必须发生在进程内，数据来自一个**不可变快照（immutable snapshot）**：

```java
public interface FeatureClient {
    boolean isOn(String key, EvalContext ctx, boolean defaultValue);
    String variant(String key, EvalContext ctx, String defaultVariant);
}

public final class DefaultFeatureClient implements FeatureClient {
    private final AtomicReference<FlagSnapshot> snapshot;   // 整体替换，不做增量修改
    private final ScheduledExecutorService poller;

    @Override
    public boolean isOn(String key, EvalContext ctx, boolean defaultValue) {
        FlagSnapshot snap = snapshot.get();                 // 一次 volatile 读，无锁
        Flag flag = snap.get(key);
        if (flag == null) return defaultValue;              // 未知开关 → 默认值
        try {
            return "on".equals(evaluate(flag, ctx));
        } catch (RuntimeException e) {
            metrics.counter("flag.eval.error", "key", key).increment();
            return flag.defaultOn();                        // 评估异常 → 开关自带默认值
        }
    }

    /** 长轮询：带 since=version，返回 304 或增量 */
    private void pollOnce() {
        try {
            FlagUpdate upd = api.fetchSince(snapshot.get().version());
            if (upd.hasChanges()) {
                snapshot.set(snapshot.get().apply(upd));    // 产出新快照，原子替换
            }
        } catch (Exception e) {
            // 失败不抛：继续用旧快照，下次再试
            metrics.counter("flag.sync.error").increment();
        }
    }
}
```

设计要点：

- **快照整体替换**：读路径完全无锁，也不会出现「读到一半规则变了」的中间态；
- **同步失败不降级到空**：继续用 last-known-good，这是最重要的容错设计；
- **本地文件兜底**：启动时如果拉不到远端配置，从磁盘加载上次持久化的快照；
- **评估异常不抛给业务**：`isOn` 永远返回布尔值。

### 4.2 推送还是轮询

| 方案 | 延迟 | 复杂度 | 适用 |
|---|---|---|---|
| 定时轮询（30s） | 30s | 低 | 大部分业务 |
| 长轮询（hold 30s） | ~1s | 中 | 需要较快生效 |
| SSE / WebSocket 推送 | ~100ms | 高（连接管理） | 大型平台 |
| 消息广播（Kafka） | ~1s | 中 | 已有 MQ 基础设施 |

实践中「长轮询 + 版本号」性价比最高：实现简单（一个 HTTP 请求挂住 30 秒），延迟可接受，服务端压力可控。**只有在「秒级关闭故障功能」是硬需求时才上推送**，而这种情况通常也有 Ops 开关的兜底路径（见下）。

### 4.3 服务端评估 API 的定位

有些场景没法用 SDK：脚本、第三方系统、服务端渲染的模板。这时候需要一个 HTTP 评估接口：

```
POST /api/v1/evaluate
{ "flagKey": "checkout.new_flow", "context": { "tenantId": "acme", "userId": "u123" } }
→ { "value": true, "variant": "on", "reason": "RULE_MATCH:rule-17" }
```

但要有明确约束：

- **只用于低频调用**，并在网关上单独限流；
- **必须返回 `reason`**，否则没法排查「为什么这个用户看到的是旧版」；
- **不要把它放进核心链路**，它是降级方案，不是主路径。

---

## 五、生命周期治理：开关腐烂是最大的技术债

一个跑了三年的系统里，通常有 60% 的开关是「恒为 true 且没人敢删」的。它们带来三个实际成本：

1. 代码里到处是 `if (flag)` 分支，测试组合爆炸；
2. 新人不敢删，因为不知道删了会怎样；
3. 老开关的默认值和当前业务语义已经不一致，出故障时按它降级反而更糟。

### 5.1 自动识别「可下线开关」

平台要能自动算出候选列表：

```sql
-- 1) 连续 30 天评估结果 100% 为同一变体
SELECT flag_key FROM flag_eval_daily
WHERE day >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
GROUP BY flag_key
HAVING COUNT(DISTINCT variant) = 1 AND SUM(eval_count) > 1000;

-- 2) 30 天内完全没有评估记录（代码里已经不用了）
SELECT f.flag_key FROM flag f
LEFT JOIN flag_eval_daily e ON e.flag_key = f.flag_key
  AND e.day >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
WHERE f.flag_type = 'RELEASE' AND e.flag_key IS NULL;
```

第一类叫「已固化」，可以提 PR 把分支删掉；第二类叫「已死」，直接从平台归档。

### 5.2 下线流程要机械化

```
标记 STALE（自动，30 天无变化）
  → 通知 owner（企微/邮件，带代码引用位置）
  → 7 天无异议 → 自动创建「移除开关」的 PR（只删分支，不改行为）
  → 合并并全量发布 → 平台 ARCHIVED
```

关键是**「只删分支，不改行为」**：如果恒为 true，就把 `if (flag) { A } else { B }` 改成 `A`，`B` 分支删掉。这样 PR 的行为是等价的，评审成本极低，才推得动。

### 5.3 评估埋点

每次评估都要打点（聚合后上报，不要逐条）：

```java
// 采样上报：key + variant + reason + 桶号
metrics.counter("flag.eval",
    "key", key,
    "variant", variant,
    "reason", reason,      // DEFAULT / RULE_MATCH / KILL_SWITCH / ERROR
    "bucket", bucket / 1000 + "k");   // 降基数：0k~99k
```

注意 **`bucket` 要降基数**，否则一个开关 10 万个取值直接把 Prometheus 打爆。

---

## 六、五个必须考虑的失败模式

**失败 1：开关服务不可用。**
SDK 继续用旧快照 → 业务无感。这是最重要的一条，也是「本地评估」架构的最大收益。

**失败 2：配置推错（比如把灰度 5% 写成 100%）。**
必须有：
- 变更二次确认（输入开关名确认）；
- 单次变更影响面提示（「当前有 3 个服务引用，预计影响 100% 流量」）；
- 一键回滚（保留最近 20 个版本，回滚是新建版本而不是改历史）。

**失败 3：kill switch 依赖了不可用的东西。**
Ops 开关的降级路径必须是**纯本地、无依赖**的。如果「关闭推荐」这个开关本身要先查数据库才能读到，那它在数据库故障时就没用了。

**失败 4：多环境串了。**
`prod` 的 SDK 绝对不能读到 `staging` 的开关。用**环境隔离的凭据 + 启动时强校验**（SDK 启动时拉一次 `/whoami`，环境不匹配直接启动失败）。

**失败 5：分桶不一致。**
同一个用户，Web 端和服务端算出不同结果。原因是两边的哈希实现/编码不同（比如一边用了 `UTF-16`）。解决方式是**把分桶算法固定成规范**（Murmur3-128 + UTF-8 + floorMod），并在 SDK 里内置一致性测试向量：

```java
@Test
void bucket_must_match_spec() {
    // 规范里的固定向量，所有语言 SDK 都必须通过这些用例
    assertEquals(41237, Bucket.of("checkout.new_flow", "u-10086"));
    assertEquals(8891,  Bucket.of("price.v2", "tenant-acme"));
}
```

---

## 七、和灰度发布、A/B 实验平台的边界

这三个东西经常被混为一谈：

| 能力 | 特性开关平台 | 灰度发布（Nginx/K8s） | A/B 实验平台 |
|---|---|---|---|
| 分流维度 | 请求上下文（用户/租户/属性） | 流量比例、实例、Header | 用户 + 实验分组 |
| 生效位置 | 代码内分支 | 网关/负载均衡 | 代码内 + 指标分析 |
| 关注点 | 功能开关、降级 | 版本发布安全 | 统计显著性与决策 |
| 是否含分析 | 否（只提供曝光埋点） | 否 | 是（核心） |

实践中三者是叠加的：K8s 灰度决定「新版本实例占多少」，特性开关决定「新版本里新功能对谁打开」，实验平台决定「这个功能到底有没有用」。

**不要把实验平台的统计逻辑塞进开关平台**：开关平台只负责「一致分流 + 曝光埋点」，分析交给数仓。否则平台会变成一个臃肿的怪物。

---

## 八、面试追问

**Q1：为什么不用配置中心做开关？**
配置中心没有「请求级评估」能力（无上下文、无分桶）、没有生命周期治理（不知道哪些开关该删）、失败语义也不同（配置是全量的，开关必须逐 key 兜底）。小规模能用，规模化必然要拆。

**Q2：开关评估怎么保证性能？**
本地不可变快照 + 无锁读 + 预编译条件树。单次评估是几次字符串比较和一次哈希，纳秒级。真正的成本在「快照更新时的对象创建」，用整体替换避免读写竞争。

**Q3：怎么保证同一用户在不同服务上结果一致？**
固定分桶规范（哈希算法、编码、取模方式），所有 SDK 共享一致性测试向量；上下文属性名做全局字典，不允许各自命名。

**Q4：开关太多怎么办？**
按类型治理：Release 类自动识别 STALE 并提 PR 删除；Experiment 类绑实验生命周期；Ops 类限制总数并要求演练记录。平台要出「开关债务报表」给技术负责人。

**Q5：kill switch 怎么做才可靠？**
纯本地、无外部依赖、默认值就是「安全值」。定期演练（真的关一次看业务是否按预期降级），不演练的 kill switch 等于没有。

**Q6：灰度 5% 的流量，怎么保证不会突然变成 50%？**
分桶是确定性的（同一用户永远同桶），所以比例只取决于「阈值」这个配置。变更阈值要通过平台审计 + 二次确认 + 影响面提示，且支持一键回滚到上一个版本。

---

## 九、总结

一个能上生产的特性开关平台，核心不是「增删改查 + if 判断」，而是四件事：

1. **稳定的分桶**（混入 flagKey、稳定哈希、floorMod）；
2. **本地不可变快照 + 失败用旧值**（开关服务挂了业务不能挂）；
3. **可解释的评估**（返回 reason，能回答「为什么是他」）；
4. **生命周期治理**（自动识别腐烂开关，机械化下线）。

最后一条最容易被忽略，但它决定了这个平台三年后是资产还是负债。
