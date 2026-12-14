---
title: 【AI 体系】GPU 推理服务的显存隔离与 K8s 调度：MIG、time-slicing 与「整卡」的取舍
date: 2026-12-14 09:20:00
tags:
  - AI
  - GPU
  - Kubernetes
  - 推理服务
  - 显存
categories:
  - AI 工程
author: 东哥
---

# 【AI 体系】GPU 推理服务的显存隔离与 K8s 调度：MIG、time-slicing 与「整卡」的取舍

## 前言

GPU 在 Kubernetes 里是个异类：它不能被超卖，不能被切片（原生），`nvidia.com/gpu: 1` 是整数，没有 `500m` 这种说法。于是一个很常见的场景：一个只用了 8GB 显存的小模型独占一张 80GB 的 A100，集群利用率 12%，但新来的推理服务排不上队。

大家第一反应是「切一下」。但 GPU 的切分有四种完全不同的机制，隔离性差了一个数量级：**MIG 有显存和算力隔离，time-slicing 和 MPS 只有时间片/并发共享，显存是共用的**。选错了，一个服务 OOM 会把同卡上的邻居一起带走。

这篇从显存账开始算起，讲清四种方案的边界、K8s 上怎么调、以及 Java 侧网关该怎么配合。

## 一、先算账：一张卡上的显存去哪了

推理服务的显存占用可以拆成五块：

```
显存 = 权重 + KV Cache + 激活峰值 + CUDA Context + 碎片
```

以 7B 模型、FP16、batch=8、seq=2048 为例：

- **权重**：7B × 2 bytes ≈ 14 GB
- **KV Cache**：`2 × layers × kv_heads × head_dim × seq × batch × bytes`
  32 层、32 头（MHA）、head_dim=128：`2 × 32 × 32 × 128 × 2048 × 8 × 2` ≈ 8.6 GB
- **激活峰值**：与 batch × seq 成正比，几 GB
- **CUDA Context**：每进程 300~600 MB（这是常被忽略的固定成本）
- **碎片**：vLLM 的 PagedAttention 已经很好，但仍要留 5%~10%

合计约 26~30 GB。也就是说 **7B FP16 也吃不满一张 40GB 卡，但两张服务放一起就会打架**。

关键洞察：**KV Cache 是弹性的**。vLLM 用 `gpu_memory_utilization`（默认 0.9）先占住一大块显存做 KV block pool，剩下的并发能力由这块池子决定。所以「显存隔离」在推理场景里等价于「KV pool 不能互相抢」。

## 二、四种切分方案

### 2.1 整卡独占（baseline）

`resources.limits: nvidia.com/gpu: 1`。隔离性最好，利用率最差。适合：大模型（70B+）、对尾延迟敏感、需要 NVLink 多卡并行的场景。

### 2.2 MIG（Multi-Instance GPU）

A100/H100/H200 支持，在硬件层把一张卡切成最多 7 个实例，**每个实例有独立的显存切片、独立的 SM、独立的 L2 分区**。这是唯一「真隔离」的方案。

```bash
# 在节点上创建 MIG 实例
nvidia-smi mig -cgi 3g.40gb -C        # 3/7 算力 + 40GB
nvidia-smi mig -lgip                  # 查看可用 profile
```

K8s 侧需要 device plugin 开 MIG 模式，资源名变成 `nvidia.com/mig-3g.40gb`：

```yaml
resources:
  limits:
    nvidia.com/mig-3g.40gb: 1
```

限制：

- **MIG profile 是静态的**，改配置要重建实例，运行中的 Pod 不能动态调整；
- 不是所有卡都支持（消费卡、L40S 部分型号不支持）；
- 切得太碎会浪费：`1g.10gb` 的算力只有整卡的 1/7，小模型也会变慢；
- MIG 实例之间不能做 NVLink 通信，多卡并行训练/大模型推理不适用。

### 2.3 Time-slicing

NVIDIA device plugin 的软件能力：把一张卡虚拟成 N 份，多个容器轮流使用。**没有显存隔离，没有算力隔离**，只是「排队用」。

```yaml
# device-plugin 的 time-slicing 配置（ConfigMap）
version: v1
sharing:
  timeSlicing:
    resources:
      - name: nvidia.com/gpu
        replicas: 4
```

四个 Pod 都以为自己在用整卡，实际是分时。风险很直接：一个 Pod 把显存吃到 70GB，第二个 Pod 启动时 `CUDA out of memory`，而且**报错的是受害者**，排查时很容易找错对象。

适合：开发/测试环境、低负载的 embedding 服务、CI 推理任务。

### 2.4 MPS（Multi-Process Service）

多个进程共享同一个 CUDA Context，并发提交 kernel，减少上下文切换开销。仍然**没有显存隔离**。配置复杂（需要 `CUDA_MPS_PIPE_DIRECTORY`、`CUDA_MPS_ACTIVE_THREAD_PERCENTAGE`），在 K8s 里落地麻烦。

适合：多个小模型拼在一张卡上且都受控的场景，生产上不如 MIG 干净。

### 2.5 对比表

| 方案 | 显存隔离 | 算力隔离 | 故障隔离 | 动态调整 | 适用 |
|---|---|---|---|---|---|
| 整卡 | ✅ | ✅ | ✅ | — | 大模型、低延迟 |
| MIG | ✅ 硬件 | ✅ 硬件 | ✅ | ❌ 需重建 | 多租户、稳定负载 |
| time-slicing | ❌ | ❌ 分时 | ❌ | ✅ | 开发环境、低负载 |
| MPS | ❌ | ⚠️ 部分 | ❌ | ⚠️ | 受控多进程 |
| 三方虚拟化（如 HAMi） | ⚠️ 拦截层 | ⚠️ 限额 | ⚠️ | ✅ | 需要显存配额但无 MIG |

第三方方案（HAMi / 火山 vGPU）通过在容器里注入 `libvgpu.so` 拦截 CUDA 调用，实现「显存上限 + 算力配额」。**它是限制不是隔离**：超限会 OOM 或限速，但底层显存仍是共享的，一个进程的越界访问仍可能影响邻居。适合「多租户但彼此可信」的内部平台。

## 三、K8s 调度：GPU 是「扩展资源」

GPU 通过 device plugin 注册成 extended resource，调度器只看「数量」，不看显存、算力、型号。

### 3.1 型号异构

一个集群里同时有 A100、L40S、4090 时，必须打标签并用 nodeAffinity 区分：

```yaml
metadata:
  labels:
    gpu.model: a100-80g
    gpu.mig.profile: "3g.40gb"
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: gpu.model
                operator: In
                values: ["a100-80g"]
```

否则调度器可能把需要 80GB 的 Pod 扔到 24GB 的卡上，启动时才 OOM。

### 3.2 装箱策略：bin-packing 还是 spread

默认调度是 spread（打散）。对 GPU 反而不利——把 8 个服务摊到 8 张卡上，每张卡都跑一个，碎片化严重。生产上通常希望 **bin-packing**（尽量填满一张卡），把空出来的卡留给大任务或缩容。

K8s 原生没有 GPU bin-packing，需要：

- 用 `podTopologySpread` 反向配置，或
- 上 Volcano / Kueue 这类批调度器，或
- 用节点池隔离：小模型池（MIG 切分）+ 大模型池（整卡）

### 3.3 拓扑与 NUMA

多卡推理（TP/PP）要求卡之间有 NVLink，同一 PCIe Switch 下最好。K8s 原生不感知 GPU 拓扑，需要 NVIDIA GPU Feature Discovery 打上 `nvidia.com/gpu.topology` 标签，再用 affinity 约束。

```yaml
- key: nvidia.com/gpu.topology
  operator: In
  values: ["nvlink"]
```

### 3.4 常见配置错误

| 错误 | 后果 |
|---|---|
| 只写 `limits` 不写 `requests` | K8s 会自动把 request 设为 limit，没问题；但反过来只写 request 不会生效 |
| 用 `nvidia.com/gpu: 0.5` | 非法值，Pod 一直 Pending |
| 忘记 `runtimeClassName: nvidia` | 容器里看不到 GPU |
| MIG 模式下仍申请 `nvidia.com/gpu` | 资源名不匹配，Pending |
| 不设 `NVIDIA_VISIBLE_DEVICES` 就用 hostPath 挂驱动 | 版本错配，`CUDA driver version is insufficient` |

## 四、显存碎片与 OOM：两个不同的故障

**启动时 OOM**：权重 + KV pool 预分配超过可用显存。调小 `gpu_memory_utilization` 或 `max_model_len`。

**运行中 OOM**：并发上来后 KV block 不够。vLLM 会做抢占（preemption），把部分请求的 KV 换出或重算；但如果 `max_num_seqs` 设得太大，会频繁抢占，表现为**吞吐没上去、延迟抖动剧烈**。

```bash
# vLLM 关键参数
--gpu-memory-utilization 0.85   # 留 15% 给激活和碎片
--max-model-len 8192            # 别按模型上限设，按业务实际
--max-num-seqs 64               # 并发上限，与 KV pool 匹配
--enable-prefix-caching         # 共享 system prompt，省 KV
--swap-space 8                  # CPU 换出空间（GB）
```

容量估算的实用公式：

```
可容纳并发 ≈ (可用显存 × util − 权重 − context开销) / 单请求KV
单请求KV ≈ 2 × layers × kv_heads × head_dim × seq × bytes
```

GQA 模型（如 `kv_heads=8` 而非 32）单请求 KV 只有 MHA 的 1/4，同样的卡能撑 4 倍并发——这是选模型时必须算的一项。

## 五、Java 侧网关怎么配合

Java 服务通常不直接跑推理，而是做**前置网关**：鉴权、限流、排队、路由、计费。它必须理解下游的显存约束，否则会把 GPU 打爆。

### 5.1 并发上限要按「下游容量」设，不是按 QPS

```java
// 每个模型副本的并发信号量，值是算出来的，不是拍的
private final Map<String, Semaphore> inflight = Map.of(
    "qwen-7b",  new Semaphore(48),
    "bge-large", new Semaphore(16)
);
```

超出的请求不要直接拒绝，进有界队列等待（例如 2s），队列满再 429/503。这比让 vLLM 内部抢占要好——内部抢占会造成「已经开始生成又被踢掉」的浪费。

```java
public String generate(String model, String prompt) throws Exception {
    Semaphore s = inflight.get(model);
    if (!s.tryAcquire(2, TimeUnit.SECONDS)) {
        throw new TooManyRequestsException(model);
    }
    try {
        return client.generate(model, prompt);
    } finally {
        s.release();
    }
}
```

### 5.2 超时要覆盖「排队 + 首 token + 生成」

三个时间要分开度量，混在一起就没法定位：

- `queue_time`：网关排队（应该 < 100ms）
- `ttft`：首 token 延迟（prefill 成本，与输入长度强相关）
- `tpot`：每 token 时间（decode 成本，与并发强相关）

```java
Timer.builder("llm.latency")
     .tag("model", model)
     .tag("phase", "ttft")
     .register(meterRegistry)
     .record(Duration.ofMillis(ttftMs));
```

如果 `ttft` P99 突增而 `tpot` 正常，多半是输入变长或 prefill 排队；如果 `tpot` 突增，多半是并发打满、KV 抢占。

### 5.3 降级链

GPU 排队时的降级顺序：换小模型 → 缩短 `max_tokens` → 关闭流式（省连接）→ 返回缓存 → 限流。注意**不要降级到「换 cheaper 模型但 prompt 不变」**，小模型对长 prompt 的遵循能力差，输出质量会断崖。

## 六、观测：DCGM 是唯一可信来源

```yaml
# DCGM Exporter 的关键指标
DCGM_FI_DEV_GPU_UTIL              # SM 利用率
DCGM_FI_DEV_MEM_COPY_UTIL         # 显存带宽利用率
DCGM_FI_DEV_FB_USED / FB_FREE     # 显存
DCGM_FI_DEV_XID_ERRORS            # XID 错误（硬件/驱动）
DCGM_FI_DEV_ECC_DBE_VOL_TOTAL     # 显存 ECC 双比特错误
DCGM_FI_PROF_PIPE_TENSOR_ACTIVE   # Tensor Core 活跃度
```

三个判读经验：

- **`GPU_UTIL` 高但吞吐低**：可能是 SM 在等显存带宽，或者 batch 太小。
- **`FB_USED` 缓慢上涨不回落**：KV cache 泄漏或请求未释放，重启才能恢复。
- **XID 错误非 0**：`XID 48`（ECC 双比特）意味着这张卡该换了；`XID 13/31` 常见于非法内存访问，通常是代码/驱动问题。

## 七、成本：利用率从 12% 到 60%

一个 8 卡 A100 的推理池，成本优化顺序：

1. **合并小模型到 MIG**：把 5 个 embedding/rerank 服务塞进 2 张卡的 MIG 实例，释放 6 张卡。
2. **开 prefix caching**：系统 prompt 相同的请求共享 KV，客服类场景能省 30%~50% 的 prefill。
3. **continuous batching 调优**：`max_num_seqs` 从 8 提到 64，吞吐提升 3~4 倍，代价是 P99 上升。
4. **模型量化**：INT8/FP8 让权重减半，同样显存能放更大模型或更多并发（注意质量门禁）。
5. **错峰混部**：离线批推理跑在夜间，用 time-slicing 共享同一批卡。

## 八、故障对照表

| 现象 | 可能原因 | 处置 |
|---|---|---|
| Pod Pending，事件 `Insufficient nvidia.com/gpu` | 资源名不匹配 / 卡被占满 | 查 `kubectl describe node` 的 Allocated resources |
| 启动即 OOM | `gpu_memory_utilization` 过高 / 权重超显存 | 降 util、降 `max_model_len` |
| 运行中偶发 OOM，且是邻居先挂 | time-slicing 共享显存 | 换 MIG 或整卡 |
| 吞吐周期性归零 | 频繁抢占 / swap | 降 `max_num_seqs`，加 `swap-space` |
| `CUDA error: unknown error` 后所有请求失败 | CUDA Context 损坏 | 重启进程（context 不可恢复） |
| 同一 Pod 换节点后变慢 | 卡型号不同 | nodeAffinity 锁定型号 |

## 九、面试追问

**Q：为什么 K8s 不支持 `nvidia.com/gpu: 0.5`？**
GPU 是 extended resource，调度器只做整数计数；显存/算力不是可调度维度。要细粒度只能靠 MIG（暴露成不同资源名）或三方拦截层。

**Q：MIG 和 time-slicing 最本质的区别？**
MIG 在硬件层切分显存控制器和 SM，实例之间物理隔离，一个实例 OOM 不影响其它；time-slicing 只是分时复用同一份显存，隔离性为零。前者适合多租户生产，后者适合开发环境。

**Q：vLLM 的 `gpu_memory_utilization=0.9` 是什么含义？**
启动时按「总显存 × 0.9 − 已用」预分配 KV block pool，是**预留**不是限制。设太高会被激活峰值和碎片挤爆，设太低浪费并发容量。生产一般 0.8~0.9，并留出 `max_model_len` 的余量。

## 总结

GPU 隔离的本质是「你要隔离的是显存还是算力」。要真隔离只有 MIG（或整卡），要利用率就只能在隔离性上让步。K8s 只负责把整块 GPU 分配出去，显存预算、并发上限、KV 池大小这些必须在**推理引擎参数**和**Java 网关信号量**里对齐，否则调度再优雅，运行时照样 OOM。把显存账算清楚，比换任何调度器都管用。
