---
title: 【AI 体系】Prefill/Decode 分离深度解析：PD 分离、chunked prefill 与推理池化
date: 2026-12-15 08:00:00
tags:
  - AI
  - 推理优化
  - LLM
  - 系统设计
  - 性能调优
categories:
  - AI 工程
author: 东哥
---

# 【AI 体系】Prefill/Decode 分离深度解析：PD 分离、chunked prefill 与推理池化

## 前言

LLM 推理有两个阶段：**prefill**（把整段 prompt 一次性算完，产出第一个 token 的 KV Cache）和 **decode**（一个一个 token 往外蹦）。这两个阶段的硬件特征几乎是相反的：

- prefill：**算力密集**（compute-bound），矩阵乘吃满 Tensor Core，延迟指标是 **TTFT**；
- decode：**显存带宽密集**（memory-bandwidth-bound），每步只算 1 个 token，却要把权重和 KV Cache 全读一遍，延迟指标是 **TPOT / ITL**。

混在同一张卡上跑，会互相干扰：一个 30K 的长 prompt 进来做 prefill，正在 decode 的几十条请求的 TPOT 瞬间从 20ms 抖到 300ms。这就是「PD 分离」（Prefill-Decode Disaggregation）要解决的问题：**把两个阶段放到不同的 GPU 池子里，各自独立扩缩容**。

这篇讲清三件事：为什么要分、KV 传输的真实成本、什么时候不该分。

## 一、两个阶段的不对称性

| 维度 | Prefill | Decode |
| --- | --- | --- |
| 输入 | 整段 prompt（S 个 token） | 上一步的输出（1 个 token） |
| 计算量 | 随 S **超线性**增长（attention 部分是 S²） | 随 batch 线性，单请求恒定 |
| 瓶颈 | Tensor Core 算力 / 显存带宽的比值高 | HBM 带宽 |
| 并行方式 | 沿序列维切分（chunk）、沿 head 维切分 | 沿 batch 维 batching、沿 KV 维切分 |
| 指标 | TTFT、prefill 吞吐（prompt tokens/s） | TPOT、decode 吞吐（output tokens/s） |
| KV Cache 需求 | 瞬时产生，之后可以放走 | 必须一直持有到生成结束 |

粗略的算力账（忽略 MLP 与注意力头细节）：

```text
prefill FLOPs  ≈ 2·P·S + 4·L·H·S²        (P: 参数量, L: 层数, H: 隐藏维)
decode  FLOPs  ≈ 2·P                      (每生成 1 个 token)
decode 访存    ≈ 权重字节数 + KV Cache 字节数
```

第一项里的 `S²` 是长上下文的分水岭：S=1K 时 MLP 项占主导，S=64K 时 attention 项轻松超过前者。**长 prompt 的 prefill 是「一台昂贵的算术机器」，而 decode 是「一台昂贵的搬运机器」**，用同一种卡、同一个并行配置去服务两者，注定有一边浪费。

## 二、混部（co-location）的三种干扰

1. **算力争抢**：prefill 的长请求把 SM 占满，同卡的 decode 请求排队 → TPOT P99 尖刺。
2. **显存争抢**：KV Cache 的分块池是共享的。长请求 prefill 完立刻要占几 GB KV，decode 请求的可用块被压缩，触发抢占/重算（recompute）或 swap。
3. **配比固化**：混部时你只能设一个 `max_num_batched_tokens`、一个 `gpu_memory_utilization`。但业务里 prompt:output 的比例是随时间变化的（白天问答短 prompt、夜间长文档总结），固定配比必然有一侧长期闲置。

**chunked prefill** 是混部下的第一层缓解：把长 prompt 切成小块，和 decode 一起组 batch（Sarathi-Serve 的思路），避免一个长 prefill 独占一步。它把 TPOT 的抖动压下来了，但代价是长请求的 TTFT 略微变长，且**算力争抢的本质没变** —— 只是把「一次性抢占」摊成了「持续占用」。

PD 分离是第二层：彻底解耦。

## 三、PD 分离的架构

```text
                 ┌──────────────┐
  请求 ──────────▶│  Router/网关  │
                 └──────┬───────┘
                  ┌─────┴──────┐
                  ▼            ▼
          ┌────────────┐  ┌────────────┐
          │ Prefill 池  │  │  Decode 池  │
          │ (无状态)    │  │ (持有 KV)   │
          └─────┬──────┘  └─────▲──────┘
                │  KV 传输        │
                └────────────────┘
                NVLink / RDMA / PCIe
```

要点：

- **Prefill 池无状态**：算完 KV、传走，就可以处理下一个请求 → 扩缩容非常灵活，可以按 prefill 吞吐单独扩容。
- **Decode 池有状态**：必须持有 KV 直到生成结束 → 容量受显存限制，且要考虑 KV 分块、抢占。
- **KV 传输是新增成本**：多了跨设备拷贝，也多了失败模式。
- **可以异构**：prefill 用高算力、低显存的卡；decode 用大显存、高带宽的卡。

### 3.1 KV 传输到底多贵

单个 token 的 KV 字节数：

```text
KV_bytes_per_token = 2(K,V) × L × n_kv_heads × head_dim × dtype_bytes
```

| 模型形态 | 层数 | KV heads | head_dim | dtype | 每 token |
| --- | --- | --- | --- | --- | --- |
| 8B 级 GQA | 32 | 8 | 128 | fp16 | **128KB** |
| 70B 级 GQA | 80 | 8 | 128 | fp16 | **320KB** |
| 传统 MHA 32 头 | 32 | 32 | 128 | fp16 | **512KB** |

于是：

| Prompt 长度 | 8B GQA | 70B GQA |
| --- | --- | --- |
| 2K | 256MB | 640MB |
| 8K | 1GB | 2.5GB |
| 32K | 4GB | 10GB |

一次 8K 请求要搬 1GB，这个量级相当惊人。按 50GB/s 的 RDMA 有效带宽算，理论传输 ~20ms；加上协议与调度开销，**KV 传输本身就可能贡献 20~40ms 的 TTFT**。如果是 32K，4GB 就要 100ms+，PD 分离的收益会被吃掉一大半。

所以工程上必须做两件事：

1. **overlap**：按层（layer-wise）传输 —— 第 k 层算完就开始传第 k 层，与第 k+1 层的计算重叠（Splitwise 的做法），把传输藏在计算后面；
2. **压缩/量化**：KV 用 fp8/int8 跨池传输（两端格式必须一致），或者只传 GQA 压缩后的 KV，不要传冗余。

这条成本线也直接给出适用边界：**短 prompt、高 QPS 的在线问答收益最大；超长上下文（32K+）做 PD 分离要非常谨慎**，除非在同一个 NVLink 域内（几百 GB/s 带宽，代价完全不同）。

## 四、收益与代价：一张决策表

| 项目 | 混部 + chunked prefill | PD 分离 |
| --- | --- | --- |
| TTFT（单请求） | 好 | 多一次 KV 传输，可能略差 |
| TPOT 抖动 | 中 | **好**（decode 池不受 prefill 干扰） |
| 独立扩缩容 | 不可 | **可以**，P:D 比例独立调 |
| 硬件选型 | 统一 | 可异构（算力卡 / 显存卡） |
| 显存利用率 | KV 池共享，弹性好 | 两池各自留余量，**总显存可能更高** |
| 系统复杂度 | 低 | 高（传输、路由、故障恢复） |
| 故障域 | 单池 | 两池 + 传输链路，decode 节点故障丢 KV |
| 适合场景 | 中小规模、单模型、请求长度均衡 | 大规模、长上下文占比高、多 SLO 多租户 |

经验判据：

- **卡数少于 8~16 张、模型单一、prompt 长度分布集中** → 老老实实混部 + chunked prefill，PD 分离的复杂度不值；
- **几十张卡以上、K/V 流量占比高、TTFT 与 TPOT 都有明确 SLO** → PD 分离开始值；
- **多租户/多模型**：把「agent 交互式短请求」放 decode 池、把「批量摘要/评测」放 prefill 池，收益最明显。

## 五、路由与调度：PD 分离后新的难点

分离之后，router 要回答比「选一台卡」复杂得多的问题：

1. **prefill 选谁**：看排队长度、显存余量、以及 **prefix cache 命中**（prefix 匹配上的 prefill 节点能省掉大量计算）；
2. **decode 选谁**：看 KV 剩余块数（不是 GPU 利用率！），按 KV 容量做准入控制；
3. **P:D 比例**：由吞吐反推

```text
P:D = (prompt_tokens / prefill_tps) / (output_tokens / decode_tps)
```

其中 `prefill_tps` 与 `decode_tps` 是实测的单卡吞吐。假设 prompt 1K、输出 300、prefill 单卡 8000 tok/s、decode 单卡 1500 tok/s：

```text
prefill 时间 = 1000 / 8000 = 0.125s
decode  时间 = 300 / 1500 = 0.2s
P:D ≈ 0.125 : 0.2 = 1 : 1.6
```

注意这个比例**会随业务流量结构变化**，所以 P 池和 D 池必须能独立扩缩容 —— 这正是 PD 分离最大的运维收益。

4. **KV 感知的负载均衡**：decode 池里每个请求占的 KV 块数不同，按「连接数」均衡会让某台卡先 OOM；要按 `blocks_used / blocks_total` 做加权。
5. **重试语义**：prefill 失败可以换节点重算（幂等）；decode 失败则 KV 已丢，只能从 prefill 重来 —— 对长输出任务意味着几秒的损失，需要在网关侧记录 checkpoint 或接受重算。

## 六、Java 网关侧：容量算账与准入控制

推理网关不需要自己做 KV 传输，但**必须做容量准入**，否则 decode 池会被打爆。

```java
public record PoolBudget(long totalKvBytes, long usedKvBytes, int queued) {
    public boolean canAdmit(long kvBytes, int maxQueue) {
        return usedKvBytes + kvBytes <= totalKvBytes && queued < maxQueue;
    }
}

public class DisaggRouter {
    // 每 token KV 字节，来自模型配置（GQA/L、dtype）
    private final long kvBytesPerToken;

    public String route(Req req, List<Node> prefill, List<Node> decode) {
        long kvBytes = (long) req.promptTokens() * kvBytesPerToken;

        // 1) decode 侧先做 KV 容量准入，按剩余 KV 块比例选节点
        Node d = decode.stream()
            .filter(n -> n.budget().canAdmit(kvBytes, n.maxQueue()))
            .max(Comparator.comparingDouble(n -> n.freeKvRatio()))
            .orElseThrow(() -> new OverloadedException("decode pool full"));

        // 2) prefill 侧优先 prefix cache 命中，其次排队最短
        Node p = prefill.stream()
            .min(Comparator.comparingDouble(n -> n.prefixCacheScore(req) * 0.6
                                             + n.queueRatio() * 0.4))
            .orElseThrow(() -> new OverloadedException("prefill pool full"));

        return p.id() + "->" + d.id();
    }
}
```

再配三个保护：

- **两级信号量**：prefill 池、decode 池各自限流，避免一个池的拥塞把另一个池的队列拉长；
- **KV 预算上限**：按「最长可能输出」预留 KV（`prompt + max_output`），否则生成到一半才发现放不下；
- **降级链**：decode 池满 → 拒绝新请求（快速失败）优先于排队雪崩；prefill 池满 → 短 prompt 优先，长 prompt 排队或走批处理通道。

## 七、生产坑

1. **只算 TTFT 不算 TPOT**：PD 分离的价值主要在 TPOT 稳定性，只看 TTFT 会得出「没提升」的错误结论。
2. **KV 传输格式不一致**：两端 dtype/量化不同、layer 数不同，传输成功但数值错，表现为「回答质量莫名下降」—— 这比报错更难查。
3. **忽略 prefix cache 的归属**：prefill 池换了节点，prefix cache 就失效，重复 prefill 成本上升；要么按 prefix 粘滞，要么接受成本。
4. **decode 池按 GPU 利用率扩容**：显存才是瓶颈，利用率可能只有 30% 而 KV 已经满了。
5. **长 prompt 没有单独通道**：32K 的请求在 prefill 池里会阻塞 100 个短请求；应单独设长上下文队列/限流。
6. **trace 断链**：KV 传输跨节点，如果不在 trace 里打 `kv_transfer_ms` 与 `prefill_node/decode_node`，排障时根本不知道慢在算还是慢在传。
7. **故障恢复没演练**：prefill 副本挂掉时，router 是否摘除？decode 节点挂掉时，正在生成的任务如何重试？这是分离架构的必修课。

## 八、面试追问

**Q1：为什么 prefill 和 decode 要分开？**
因为算力特征相反：prefill 计算密集、decode 访存密集；混部时会互相干扰，且无法各自扩缩容、无法异构硬件选型。

**Q2：chunked prefill 和 PD 分离冲突吗？**
不冲突，是两层手段。PD 分离后，prefill 池内部仍然可以用 chunked prefill 做长 prompt 调度；区别是干扰被限制在 prefill 池内部，不再影响 decode 的 TPOT。

**Q3：PD 分离多出来的 KV 传输，为什么有时反而能让 TTFT 更低？**
因为 prefill 不再和 decode 抢算力，prefill 的排队时间大幅下降；且按层传输可以 overlap。额外传输的几十毫秒，可能换来排队时间从几百毫秒降到几毫秒。

**Q4：什么时候不该做 PD 分离？**
规模小、单模型、请求长度集中、上下文超长（KV 传输成本过高）、且没有独立扩缩容诉求时。此时混部 + chunked prefill + prefix caching 性价比更高。

**Q5：怎么估算 P:D 比例？**
用「prefill 时间 / decode 时间」，两者分别等于 `prompt_tokens / prefill_tps` 与 `output_tokens / decode_tps`；按业务分布的均值算，再留 20~30% 余量，并做成可动态调整。

## 九、总结

- PD 分离的本质是**按硬件特征拆分工作负载**：prefill 要算力，decode 要显存带宽。
- KV 传输是核心成本，公式是 `2 × L × n_kv_heads × head_dim × dtype`，8K prompt 就是 GB 级；overlap 与 KV 量化是必需品。
- 收益在 **TPOT 稳定性、独立扩缩容、异构选型**；代价在复杂度、显存总占用和故障恢复。
- 小规模先做 chunked prefill + prefix caching，大规模再上 PD 分离；**别把架构升级当成性能优化**。

推理优化的路线图从来没变：先把 batch 做满，再把 KV 用省，再考虑拆池子。PD 分离是这一步的终点，而不是起点。
