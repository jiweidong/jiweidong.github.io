---
title: 【AI 工程化】LLM 应用多租户公平调度深度解析：WFQ、DRF 与配额下的延迟公平
date: 2026-11-30 08:00:00
tags:
  - Java
  - AI
  - 多租户
  - 调度
  - WFQ
  - 配额
categories:
  - AI 工程
author: 东哥
---

# 【AI 工程化】LLM 应用多租户公平调度深度解析

## 前言

一个 AI 平台上线三个月，通常会出现这样的工单：

> "我们部门的 AI 助手今天下午特别慢，P99 从 1.2s 涨到 25s，但看板显示模型服务成功率 100%、GPU 利用率 60%。"

排查下来往往发现：某个租户在下午 2 点跑了一批离线批处理（几千条文档摘要），把平台的并发槽位占满了。GPU 利用率 60% 是因为批处理的 prompt 长、prefill 阶段算力利用率不均；成功率 100% 是因为请求都在排队，没有失败——**它们只是等了 25 秒**。

这就是**没有调度器**的典型症状：系统有准入控制（限流），但没有**排队与公平分配**。所有请求进同一个 FIFO 队列，先到先服务，于是：

- 一个大租户的长请求把队列塞满，小租户的短请求排在后面（convoy effect）；
- 交互式请求和批量请求混在一起，交互式 P99 被批处理彻底毁掉；
- 想加机器解决，但加机器只提高了吞吐，没有改变"谁先被服务"。

这篇文章讲 LLM 场景下的多租户调度：为什么要 WFQ 而不是优先级队列、cost 该按什么算、单机与跨实例怎么实现、以及怎么用指标证明"公平"。

> **与限流篇的分工**：`java-llm-token-rate-limiting-quota-deep-practice` 讲的是**准入**（RPM/TPM 双维、预扣-结算、Redis Lua 原子扣减），回答"这个请求能不能进来"；本文讲**调度**（排队顺序与份额分配），回答"进来的请求谁先被执行"。两者是串联关系：限流控制入口速率，调度控制在途竞争。

## 一、先看清楚：FIFO 为什么必然会崩

### 1.1 用排队论算一笔账

把 LLM 网关当成一个 `M/G/1` 队列（到达泊松、服务时间一般分布、单服务台），平均等待时间由 Pollaczek–Khinchine 公式给出：

```
E[W] = (ρ / (1 - ρ)) · ((1 + Cs²) / 2) · E[S]
```

其中 `ρ` 是利用率，`Cs` 是服务时间的变异系数（标准差/均值），`E[S]` 是平均服务时间。

代入 LLM 的真实数字：`E[S] = 1.5s`，输出长度差异大导致 `Cs ≈ 1.2`（长尾很重）。

| 利用率 ρ | 平均等待 | P99 等待（经验约 8~15 倍均值） |
|---|---|---|
| 0.5 | 1.6s | 15~25s |
| 0.7 | 4.2s | 40~60s |
| 0.85 | 11.9s | 100s+ |

两个结论：

1. **高利用率是延迟的天敌**。ρ 从 0.7 到 0.85，等待时间涨 3 倍。所以"把 GPU 打满"和"保证 P99"在数学上就是矛盾的，只能靠优先级/份额把伤害集中到可牺牲的流量上。
2. **`Cs²` 是可控变量**。服务时间方差来自输出长度差异。按任务类型分队列（短输出 vs 长输出），等价于把一个大 `Cs` 拆成多个小 `Cs`，能显著降低等待。

### 1.2 Convoy effect：FIFO 的结构性缺陷

假设队列里有 10 个请求，其中 1 个是 3000 token 输出的批处理（耗时 40s），9 个是 200 token 的交互请求（耗时 1.5s）。

FIFO 下如果大请求排在前面，9 个交互请求全部要等 40s；平均等待 36s。
如果大请求排在后面，平均等待 7s。

**同样的负载，排序不同，平均延迟差 5 倍。** 而 FIFO 完全不看请求大小——这正是 SJF（短作业优先）在批处理系统里被发明出来的原因，也是 LLM 网关必须做调度的原因。

但纯 SJF 会饿死长请求，纯优先级会让低优先级租户永远拿不到资源。所以需要**带权重的公平队列**。

## 二、调度策略谱系

| 策略 | 决策依据 | 公平性 | 优点 | 问题 |
|---|---|---|---|---|
| FIFO | 到达时间 | 无 | 简单、无饥饿 | convoy effect、无隔离 |
| 静态优先级 | 请求优先级 | 无 | 交互流量可保护 | 低优先级饥饿 |
| 加权轮询（WRR） | 轮次 + 权重 | 中 | 实现简单 | 不感知请求大小，短请求被长请求拖 |
| **WFQ** | 虚拟完成时间 | 高 | 按权重比例分配带宽，天然抗大请求 | 需维护虚拟时间 |
| DRR | 赤字计数器 | 高 | O(1)、支持变长 | 多维资源不友好 |
| **DRF** | 主导资源份额 | 高（多维） | 多维 max-min 公平 | 需定义"主导资源" |
| 分层配额 | 树形 WFQ | 高 | 租户/应用/用户多级隔离 | 配置复杂 |

生产推荐组合：**分层 WFQ（租户 → 应用）+ 每租户 DRF 约束（并发/TPM/在途 token 三维）+ 交互/批量队列分离**。

## 三、WFQ 的核心：虚拟时间

### 3.1 公式

WFQ（Weighted Fair Queueing）来自网络分组调度，思想是"给每个包算一个虚拟完成时间，永远服务虚拟完成时间最小的那个"。

对第 `i` 个流的第 `k` 个请求：

```
S(i,k) = max(V(a(i,k)), F(i,k-1))        // 虚拟开始时间
F(i,k) = S(i,k) + L(i,k) / w(i)          // 虚拟完成时间
```

- `L(i,k)`：请求的"长度"，在 LLM 场景就是 **预估 token 数**（或 1，如果按请求数公平）；
- `w(i)`：租户权重（比如金牌 4、银牌 2、普通 1）；
- `V(t)`：系统的虚拟时间，代表"当前已经被服务的总权重归一化工作量"。

调度器每次选 `F` 最小的请求执行。当系统空闲时，`V` 取新到请求的 `S`。

**为什么这个公式能保证公平**：虚拟时间本质是"按权重折算后的服务进度"。权重 4 的租户，同样 1000 token 只消耗 250 单位虚拟时间，所以它能以 4 倍速率推进——长期看，各租户获得的服务量严格正比于权重。而大请求的 `L` 大、`F` 大，自然排到后面，**WFQ 同时实现了"按权重公平"和"近似 SJF"**，这就是它比优先级队列优越的地方。

### 3.2 cost 该按什么算

这是 LLM 调度与网络调度最大的不同点：**请求的"长度"事先不知道**。

三种选择：

| cost 定义 | 公平维度 | 优点 | 缺点 |
|---|---|---|---|
| `L = 1` | 请求数 | 实现最简单 | 长请求（3000 token）与短请求（50 token）等价，短请求被拖 |
| `L = 预估 token` | 计算量 | 接近真实资源占用 | 预估误差大（输出长度难预测，误差常 2~3 倍） |
| `L = 预扣 + 结算` | 实际用量 | 最公平 | 需要在完成后回填，已入队请求的 `F` 会变，破坏堆序 |

工程上的折中：**用 `L = prompt_tokens + 预估 max_tokens × 0.5` 入队，完成后按实际 usage 记到"租户账本"里，用于下一轮的 `w` 动态校准；但不回改已入队请求的 `F`**（否则堆序失效，且对已排队的请求不公平）。

预估偏差的补偿手段：给每个租户维护"预估/实际"比值 `r`（EWMA），下次入队时用 `L_est × r` 校正。这是个小技巧但效果明显——某些租户总是问"详细解释一下"，`r` 会稳定在 2.5 左右，校正后 WFQ 的公平性明显改善。

### 3.3 单机实现：最小堆 + 单调度线程

```java
public final class WfqScheduler {

    record Job(String tenantId, String requestId, long cost, double finish,
               CompletableFuture<String> result) {}

    private final PriorityQueue<Job> heap =
            new PriorityQueue<>(Comparator.comparingDouble(Job::finish));
    private final Map<String, Double> lastFinish = new HashMap<>();
    private final Map<String, Double> weights = new ConcurrentHashMap<>();
    private final Map<String, Semaphore> tenantSlots = new ConcurrentHashMap<>();
    private double virtualTime = 0;
    private final Object lock = new Object();

    public CompletableFuture<String> submit(String tenantId, String requestId, long cost) {
        double w = weights.getOrDefault(tenantId, 1.0);
        synchronized (lock) {
            double last = lastFinish.getOrDefault(tenantId, virtualTime);
            double start = Math.max(virtualTime, last);
            double finish = start + cost / w;
            lastFinish.put(tenantId, finish);
            Job job = new Job(tenantId, requestId, cost, finish, new CompletableFuture<>());
            heap.add(job);
            lock.notify();
            return job.result();
        }
    }

    /** 单线程调度循环：取 F 最小者，交给虚拟线程执行 */
    public void loop(ExecutorService vthreads, Function<Job, String> handler) {
        while (!Thread.currentThread().isInterrupted()) {
            Job job;
            synchronized (lock) {
                while (heap.isEmpty()) {
                    try { lock.wait(); } catch (InterruptedException e) { return; }
                }
                job = heap.poll();
                virtualTime = Math.max(virtualTime, job.finish() - job.cost() / weightOf(job));
            }
            vthreads.submit(() -> {
                try { job.result().complete(handler.apply(job)); }
                catch (Throwable t) { job.result().completeExceptionally(t); }
            });
        }
    }

    private double weightOf(Job j) { return weights.getOrDefault(j.tenantId(), 1.0); }
}
```

几个实现要点：

- **堆里只放"待调度"的请求，不放"执行中"的请求**。LLM 请求一旦开始流式输出就无法抢占（token 已经花钱了），所以调度只能决定"下一个是谁"，不能抢占。这决定了**必须靠准入控制 + 预留槽位来防饿死，而不是靠抢占**。
- **`virtualTime` 只在出队时推进**。推进到"当前服务的请求的虚拟开始时间"是 SFQ（Start-time Fair Queueing）的做法，比推进到 `finish` 更精确，能避免"虚拟时间跑太快导致新请求永远排在后面"。
- **每租户并发信号量独立于 WFQ**。WFQ 决定顺序，信号量决定并行度；两层都要，否则一个租户的 20 个请求虽然分散在队列里，但一旦被调度就会同时打满下游。
- **`lastFinish` 必须清理**。租户下线/长时间不活跃后，`lastFinish` 里的旧值会让它的新请求 `S` 变得很大（永远排最后）。加一个每小时清理：`lastFinish.removeIf((k,v) -> v < virtualTime - 1e6)`。

### 3.4 跨实例：Redis ZSET + Lua 保证原子

单机堆在多副本部署下失效（同一租户的请求分散到 8 个 Pod，各自排队）。跨实例方案：**把虚拟完成时间放进 Redis ZSET，score = finish**。

```lua
-- KEYS[1]=zset  KEYS[2]=virtual_time  KEYS[3]=flow_last_finish(hash)
-- ARGV[1]=tenant ARGV[2]=cost ARGV[3]=weight ARGV[4]=requestId
local v    = tonumber(redis.call('GET', KEYS[2]) or '0')
local last = tonumber(redis.call('HGET', KEYS[3], ARGV[1]) or '0')
local start  = math.max(v, last)
local finish = start + tonumber(ARGV[2]) / tonumber(ARGV[3])
redis.call('HSET', KEYS[3], ARGV[1], finish)
redis.call('ZADD', KEYS[1], finish, ARGV[1] .. ':' .. ARGV[4])
return finish
```

出队用 `ZPOPMIN`，取到后同样推进虚拟时间（`SET virtual_time <start>`）。三个注意点：

1. **`virtual_time` 必须单点维护**（一个 Redis key），否则各实例的时钟/进度不一致，公平性直接崩；
2. **`ZPOPMIN` 与执行要在同一次 Lua 里完成"认领"**，否则两个 Pod 可能抢到同一个请求；
3. **Redis 不可用时的降级**：退化为本地 WFQ（权重仍然生效，跨实例公平性暂时丢失），而不是退化为 FIFO——这是有意的取舍，因为本地 WFQ 至少能保护单 Pod 内的租户隔离。

## 四、DRF：多维资源下的公平

WFQ 只处理"一个维度"（token 或请求数）。但 LLM 平台同时受限于三个资源：

- 并发请求数（上游 provider 的 RPM/并发配额）；
- 每分钟 token（TPM）；
- 在途 token 总量（长上下文请求会占用大量 KV cache/显存）。

DRF（Dominant Resource Fairness）的思想：**每个租户的"主导资源份额"= 它在各维度占比的最大值；调度时优先服务主导份额最小的租户**。

```java
record Usage(double rpmShare, double tpmShare, double inflightShare) {
    double dominant() { return Math.max(rpmShare, Math.max(tpmShare, inflightShare)); }
}

// 选择主导份额最小的租户
Optional<String> pickTenant(Map<String, Usage> usage) {
    return usage.entrySet().stream()
            .min(Comparator.comparingDouble(e -> e.getValue().dominant()))
            .map(Map.Entry::getKey);
}
```

实践中不需要完整实现 DRF（它更适合批处理调度器），用它的**思想**就够：

- 每租户三维配额（并发/TPM/在途 token），任一维度超过 80% 就降权；
- 权重动态化：`w_effective = w_base × (1 - 0.5 × dominantShare)`，让已经"占便宜"的租户自动让路。

这比固定的静态权重更抗突发——静态权重下，一个大租户突发时仍然按权重拿份额，小租户照样受伤；动态权重会把突发者的份额压下去。

## 五、必做的四件事（否则调度器形同虚设）

### 5.1 队列分离

交互式（用户等待）和批量（离线任务）**必须走不同队列**，甚至不同资源池。

| 队列 | 调度策略 | 目标 | 资源 |
|---|---|---|---|
| interactive | WFQ + deadline 感知 | P99 稳定 | 预留 60% 并发 |
| batch | WFQ + 最大并发上限 | 吞吐 | 剩余 40%，可被交互抢占（缩容 batch） |

如果只有一套资源，交互队列的预留槽位不能被 batch 占用——这是"work-conserving vs isolation"的经典取舍。我的选择：**交互池预留 60%，batch 可用剩余 40%，交互空闲时 batch 可临时借用，但交互流量回升时必须能快速收回**（通过缩短 batch 请求的超时 + 降低其并发，让在途请求自然结束）。

### 5.2 预留 + 共享

单纯按份额分配会导致利用率低（小租户用不完自己的份额）。两级结构：

```
总容量 = 预留池（各租户 guaranteed）+ 共享池（work-conserving）
```

- 预留池：每租户保底 `guaranteed_i`，永不外借，保证"最坏情况下也能跑"；
- 共享池：谁有空谁用，但受每租户 `max_i` 限制。

`Σ guaranteed_i ≤ 总容量 × 0.7` 是经验值，剩下 30% 给共享池做弹性。

### 5.3 防饥饿：aging

WFQ 理论上不会饿死（只要权重 > 0），但两个现实因素会破坏它：

- `lastFinish` 未清理（见 3.3）；
- 动态降权把某租户的 `w` 压到接近 0。

对策：**等待时间超过阈值（如 30s）的请求，把它的 `finish` 强制减半**（等价于 aging），保证最终会被服务。同时打点记录"因 aging 被提升"的次数，这个数字持续 > 0 说明权重配置有问题。

### 5.4 早拒绝优于晚排队

队列长度必须有上限（按"预计总耗时"而不是"请求数"算）。超限直接返回 `429` + `Retry-After`，而不是让请求在队列里等 60s 然后超时。

判据：`队列内所有请求的预估总耗时 > 可接受等待上限（如 10s）` 时，新请求直接拒绝。这样客户端能立刻重试或降级，而不是挂在那里。

## 六、指标：怎么证明"公平"

只说"我们做了 WFQ"没有意义，要有数字。

| 指标 | 定义 | 目标 |
|---|---|---|
| 每租户排队时延 P99 | `dequeue_time - enqueue_time` | 交互 < 500ms |
| Jain 公平指数 | `(Σxᵢ)² / (n·Σxᵢ²)`，xᵢ 为租户获得的服务量 | > 0.9 |
| 隔离度（influence interval） | 一个大租户突发时，其他租户 P99 的涨幅 | < 20% |
| 队列深度 | 待调度请求数 × 预估耗时 | 有上限 |
| 拒绝率 | 429 数 / 总请求 | 分租户看，避免个别租户被打满 |
| 预留利用率 | 预留池使用 / 预留池容量 | > 50%（否则说明预留过多） |
| aging 触发率 | 被提升的请求占比 | ≈ 0 |

**隔离度**是最能说明问题的指标：故意让一个大租户发 10 倍流量，观察其他租户 P99。如果调度器有效，涨幅应该 < 20%；如果是 FIFO，涨幅会接近 10 倍。

## 七、七个踩坑

1. **虚拟时间被"空闲"推飞**。系统空闲时如果有请求进来又立刻完成，`V` 可能被推到很大，导致后续所有请求的 `F` 都偏大、排序错乱。解决：`V` 只在新请求到达且堆为空时重置为 `S`，不要无条件推进。
2. **权重变更使已入队请求的分数失效**。调整权重只应影响**新入队**的请求；已入队的 `F` 保持不变（否则堆序破坏）。记录一条"权重变更从下一批生效"的规则。
3. **跨实例时钟不一致**。用本地 `System.nanoTime()` 做 `V` 的实例间比较必然出错。所有跨实例的虚拟时间必须来自 Redis 单点。
4. **预估 token 偏差导致长请求霸占**。不校正的话，一个总是问长问题的租户会持续低估 cost，获得超额份额。用 EWMA 比值校正。
5. **单 Pod 内的信号量与全局配额打架**。每 Pod 并发 10 × 8 Pod = 80，但上游只给 50 → 30 个请求在 pod 层排队后被上游 429。全局配额必须在调度前扣减（Redis），不能只在单机做。
6. **流式请求的"完成"定义错误**。以"收到第一个 token"为完成会让长输出请求被严重低估；以"最后一个 token"为完成才能反映真实占用。调度器必须用**流结束**作为释放信号。
7. **交互队列被 batch 的"借用"卡住**。batch 借用共享池后，如果它的请求是 3000 token 输出，交互流量回升时要等 30s 才能收回。解决：batch 请求设置更短的 `max_tokens` 和超时，或者干脆用独立的模型副本跑 batch。

## 八、面试追问

**Q1：有了限流为什么还需要调度？**
限流控制"进入速率"，调度控制"竞争时的顺序"。5 个租户都在配额内，但同时打满并发时，FIFO 会让先到的大请求占满资源，后来者的 P99 崩掉。限流解决不了这个问题。

**Q2：WFQ 和优先级队列的本质区别？**
优先级队列是"绝对优先"——高优先级永远先执行，低优先级可能饿死。WFQ 是"比例公平"——权重 4:1 意味着长期获得 4:1 的服务量，但低权重租户仍能保证 1/5 的份额，不会饿死。

**Q3：LLM 请求无法抢占，怎么办？**
在准入阶段做：①预留槽位；②队列长度上限 + 早拒绝；③给不可抢占的长请求设 `max_tokens` 上限；④交互/批量分池。调度只能决定顺序，"抢占"要靠资源隔离实现。

**Q4：cost 用预估 token，预估错了怎么办？**
不影响已入队请求的排序（`F` 固化），但用 EWMA 校正后续请求的 `L`；同时把"预估/实际"比值作为租户级指标暴露出来，偏差持续 > 2 的租户单独排查（通常是 prompt 模板导致输出长度分布特殊）。

**Q5：怎么评估调度器的效果？**
三个实验：①固定负载下对比 P50/P99 与 Jain 指数；②单租户 10 倍突发，测其他租户的隔离度；③逐步提高总利用率（0.5→0.9），看 P99 曲线的拐点位置——好的调度器会把拐点推后。

## 九、总结

- FIFO 在高方差服务时间下必然产生 convoy effect，P-K 公式说明高利用率本身就是延迟的敌人；
- WFQ 用"虚拟完成时间"同时实现按权重公平与近似 SJF，是 LLM 网关最合适的调度原语；
- cost 用预估 token 入队、实际用量做账本校正，不回改已入队请求的 `F`；
- 单机用最小堆 + 单调度线程，跨实例用 Redis ZSET + Lua 原子认领，虚拟时间必须单点；
- 光有 WFQ 不够：队列分离、预留 + 共享、aging 防饿、早拒绝，四件事缺一不可；
- 用 **Jain 指数 + 隔离度 + 每租户排队 P99** 证明公平，而不是用"我们实现了 WFQ"。

多租户系统的本质不是"资源共享"，而是"**在资源共享的同时，让每个租户相信资源是自己的**"。调度器就是这份信任的技术兑现。
