---
title: 【AI 工程化】LLM 应用压测与容量规划深度实战：为什么 JMeter 压出来的 QPS 一点用都没有
date: 2026-12-01 08:00:00
tags:
  - Java
  - AI
  - 压测
  - 容量规划
  - 工程化
categories:
  - AI 工程
author: 东哥
---

# 【AI 工程化】LLM 应用压测与容量规划深度实战

## 前言

给 AI 问答服务做容量规划，很多团队的第一反应是：拿 JMeter 压一下网关，看 QPS 能到多少。

结果一定是错的。原因很简单：**LLM 请求不是一个"短事务"，而是一个"长作业 + 流式输出"**。

- 传统接口：一次请求 20ms，测出 500 QPS，容量就是"单实例 500 QPS"；
- LLM 接口：一次请求 8 秒，其中首 token 1.2 秒、后续每 token 30ms、输出 300 token，**同一时刻有几百个请求在"进行中"**。

你压出来的"QPS"其实是"每秒能开始多少个请求"，它和"能同时服务多少个会话"完全是两个维度。用 QPS 做容量规划，必然在上线后遇到：连接池耗尽、上游 429、TTFT 劣化、成本爆炸。

本文给一套可落地的方案：**负载模型怎么建、SLO 怎么定、压测客户端怎么写、容量怎么换算、成本怎么控**。

---

## 一、先建对负载模型：三个维度，缺一不可

| 维度 | 符号 | 含义 | 谁在限制它 |
|---|---|---|---|
| 并发会话数 | `C` | 同一时刻在途请求数 | 你的线程/连接/内存 |
| 请求速率 | `RPM` | 每分钟新发起请求数 | 上游配额、准入控制 |
| Token 吞吐 | `TPM` | 每分钟消耗的输入+输出 token | 上游配额、成本预算 |

三者由 Little 定律联系：

```
C = R × T
```

其中 `T` 是平均服务时间：

```
T = TTFT + TPOT × output_tokens
```

举例：`TTFT=1.2s`、`TPOT=30ms`、`output_tokens=300`，则 `T = 1.2 + 0.03×300 = 10.2s`。
如果目标 `C = 200`，那么 `R = C / T = 19.6 req/s ≈ 1176 RPM`。

**这个数字才是你要拿去和上游配额对齐的**，而不是"QPS 500"。

### 一个反直觉的结论

输出越长，单位时间能服务的请求数越少，但**单请求的 token 成本也越高**。所以"容量"和"成本"是同一个公式的两个面：

```
每分钟成本 = RPM × (input_tokens × Pin + output_tokens × Pout)
```

规划时必须同时给出"容量表"和"成本表"，否则业务方会挑一个你付不起的档位。

---

## 二、SLO 定义：LLM 应用要看四个数

| 指标 | 定义 | 建议目标（对话类） |
|---|---|---|
| TTFT P95 | 从发请求到收到第一个 token | < 1.5s |
| TPOT P95 | 首 token 之后每 token 的平均间隔 | < 50ms（≈20 token/s） |
| 端到端 P95 | 整个回答完成时间 | < 8s（300 token 场景） |
| 成功率 | 非 5xx、非超时、非空回答 | > 99.5% |

再加两个"业务型"指标：

- **取消率**：用户等不及点"停止"的比例。它比 TTFT 更真实——用户不看你的监控，他用手指投票。
- **每成功回答成本**（`cost per success`）：注意分母是"成功"，失败重试的成本也要摊进去。

⚠️ 一个常见错误：**只统计 2xx**。流式接口在已经返回 200 之后中途报错，HTTP 层是成功的，但用户看到的是半截回答。必须在应用层用"是否收到 finish_reason"来判定成功。

---

## 三、排队论：为什么 ρ 不能超过 0.7

LLM 服务是典型的 **M/G/c 队列**（到达近似泊松，服务时间方差大，多实例）。等待时间随利用率非线性上升：

| 利用率 ρ | 平均排队时间（相对服务时间） |
|---|---|
| 0.5 | 0.5× |
| 0.7 | 1.2× |
| 0.85 | 2.8× |
| 0.95 | 9.5× |

（M/M/1 近似：`Wq = ρ/(1-ρ) × Ts`，实际 M/G/c 会好一些，但趋势一致。）

**结论：LLM 网关的目标利用率应控制在 0.6~0.7**，因为：

1. 服务时间方差极大（输出长度从 20 token 到 2000 token），方差越大，排队越不可预测；
2. 上游模型侧也有队列，你的 ρ=0.9 会叠加成上游的 ρ=0.95；
3. 长尾请求会"占住"并发槽位，形成**队头阻塞**。

所以容量公式要再乘一个安全系数：

```
所需并发槽位 = 目标 C / 0.7
```

---

## 四、压测客户端：必须自己写

JMeter 的 HTTP Sampler 会把 SSE 响应当成"慢响应"，它记录的是"整个响应完成时间"，**拿不到 TTFT**，也模拟不了"边收边取消"。所以压测客户端必须自己写。

Java 21 的虚拟线程非常适合这个场景：一个虚拟线程 = 一个虚拟用户，阻塞读 SSE 也不占平台线程。

```java
public final class LlmLoadTester {

    private final HttpClient http = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(5))
            .version(HttpClient.Version.HTTP_1_1)   // SSE 用 1.1 更省心
            .build();

    private final Semaphore inflight;              // 控制并发会话数
    private final LongAdder success = new LongAdder();
    private final LongAdder failed = new LongAdder();
    private final ConcurrentLinkedQueue<Long> ttftMillis = new ConcurrentLinkedQueue<>();
    private final ConcurrentLinkedQueue<Long> e2eMillis = new ConcurrentLinkedQueue<>();

    public LlmLoadTester(int concurrency) {
        this.inflight = new Semaphore(concurrency);
    }

    public void run(Duration duration, String prompt, int maxTokens) throws Exception {
        long deadline = System.nanoTime() + duration.toNanos();
        List<Thread> users = new ArrayList<>();
        for (int i = 0; i < inflight.availablePermits(); i++) {
            Thread t = Thread.ofVirtual().name("vu-" + i).start(() -> {
                while (System.nanoTime() < deadline) {
                    try {
                        inflight.acquire();
                        try {
                            oneRequest(prompt, maxTokens);
                        } finally {
                            inflight.release();
                        }
                    } catch (Exception e) {
                        failed.increment();
                    }
                }
            });
            users.add(t);
        }
        for (Thread t : users) t.join();
    }

    private void oneRequest(String prompt, int maxTokens) throws Exception {
        String body = """
            {"model":"your-model","stream":true,"max_tokens":%d,
             "messages":[{"role":"user","content":"%s"}]}
            """.formatted(maxTokens, prompt);

        HttpRequest req = HttpRequest.newBuilder()
                .uri(URI.create("http://localhost:8080/v1/chat/completions"))
                .header("Content-Type", "application/json")
                .header("Authorization", "Bearer " + System.getenv("API_KEY"))
                .POST(HttpRequest.BodyPublishers.ofString(body))
                .build();

        long start = System.nanoTime();
        HttpResponse<InputStream> resp = http.send(req, HttpResponse.BodyHandlers.ofInputStream());
        if (resp.statusCode() != 200) {
            resp.body().close();
            failed.increment();
            return;
        }

        Long firstTokenAt = null;
        boolean finished = false;
        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(resp.body(), StandardCharsets.UTF_8))) {
            String line;
            while ((line = reader.readLine()) != null) {
                if (!line.startsWith("data:")) continue;
                String payload = line.substring(5).trim();
                if ("[DONE]".equals(payload)) {
                    finished = true;
                    break;
                }
                // 统计"有内容"的 chunk，忽略 role-only 的首帧
                if (payload.contains("\"content\":\"") && firstTokenAt == null) {
                    firstTokenAt = System.nanoTime();
                    ttftMillis.add((firstTokenAt - start) / 1_000_000);
                }
            }
        }
        if (finished && firstTokenAt != null) {
            success.increment();
            e2eMillis.add((System.nanoTime() - start) / 1_000_000);
        } else {
            failed.increment();      // 半截回答 = 失败，必须这样判定
        }
    }
}
```

四个关键设计：

1. **用 `Semaphore` 而不是"起 N 个线程"**：虚拟线程很便宜，但上游并发必须受限，否则你测的是"被上游 429 的速度"。
2. **必须识别 role-only 首帧**：很多 API 的第一个 SSE chunk 只有 `role`、没有 `content`。如果把它当首 token，TTFT 会被低估 200~500ms。
3. **`[DONE]` 才算成功**：这是区分"HTTP 成功"和"回答完整"的唯一可靠信号。
4. **记录原始样本**，不要只记平均值。P95/P99 必须从全量样本算。

分位数计算用 HdrHistogram（不要用平均值 + 标准差糊弄）：

```java
Histogram h = new Histogram(1, 120_000, 3);   // 1ms ~ 120s，3 位有效数字
ttftMillis.forEach(h::recordValue);
System.out.printf("TTFT P50=%dms P95=%dms P99=%dms max=%dms%n",
        h.getValueAtPercentile(50),
        h.getValueAtPercentile(95),
        h.getValueAtPercentile(99),
        h.getMaxValue());
```

---

## 五、压测要分三层，别混在一起测

| 层 | 目的 | 上游怎么处理 |
|---|---|---|
| L1 网关层 | 测你自己的并发能力（路由、鉴权、限流、转发） | Mock 上游，固定延迟 + 固定 token 流 |
| L2 端到端 | 测真实体验（含模型推理） | 真实上游，固定模型/参数 |
| L3 成本压测 | 测单位时间花费与配额消耗 | 真实上游，短输出 + 便宜模型 |

**L1 必须 Mock**，否则你无法区分"我的网关慢"和"模型慢"。Mock 服务要能模拟：首 token 延迟、每 token 间隔、随机长度、5% 错误率、2% 中途断流。

```java
// 极简 SSE Mock：按固定节奏吐 300 个 token
@GetMapping(value = "/v1/chat/completions", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public void mock(HttpServletResponse response) throws IOException {
    response.setContentType("text/event-stream");
    response.setCharacterEncoding("UTF-8");
    sleepQuietly(800);                                  // 模拟首 token 延迟
    for (int i = 0; i < 300; i++) {
        response.getWriter().write("data: {\"choices\":[{\"delta\":{\"content\":\"x\"}}]}\n\n");
        response.getWriter().flush();
        sleepQuietly(25);                               // 模拟 TPOT 25ms
    }
    response.getWriter().write("data: [DONE]\n\n");
    response.getWriter().flush();
}
```

**L2/L3 必须固定变量**：固定 prompt、固定 `max_tokens`、关闭思考模式（如果可关）、固定 temperature=0。否则每一轮的输入都不同，测出来的数没法比。

还要注意**上游 prompt cache 的干扰**：同一个 prompt 压 1 万次，第二轮开始全部命中缓存，TTFT 会"变好看"。所以要准备两套 prompt 集：一套固定（测稳态），一套每轮随机（测冷启动）。

---

## 六、容量换算：从压测结果到实例数

假设 L1 压测结果：单实例（4C8G）在 `C=120` 时，TTFT P95 = 300ms，CPU 65%。

那么：

```
单实例安全并发 = 120 × (0.65 / 0.7) ≈ 111    // 按 CPU 归一到 70% 水位
业务目标并发   = 目标 RPM × T / 60
所需实例数     = ceil(业务目标并发 / 111) × 1.3   // 1.3 为故障冗余
```

**但真正的瓶颈往往不是 CPU**，按出现频率排序：

| 瓶颈 | 判据 | 解法 |
|---|---|---|
| 上游 RPM/TPM 配额 | 429 比例上升，且 `retry-after` 有值 | 提配额 / 多 key 池 / 降级小模型 |
| 出站连接数 | `TIME_WAIT` 暴涨、`connect` 耗时上升 | HTTP 连接池 + keep-alive，别每次新建 |
| 网关内存 | GC 频繁、老年代增长 | 流式转发不要全量 buffer |
| 线程/协程 | 平台线程数打满 | 虚拟线程（IO 密集场景收益最大） |
| 下游依赖 | DB/Redis RT 上升 | 缓存、连接池、异步化 |

一条硬规则：**上游配额是硬上限，你的实例数不能超过它能服务的能力**。算出来需要 20 个实例但配额只够 10 个，那就得改产品（缩短输出、限制并发、排队）。

---

## 七、限流与降级：压测的另一个目的是验证它们

压测不只是"测能扛多少"，更是"**验证扛不住时的行为是否正确**"。

必须验证的四件事：

1. **准入控制是否早拒绝**。超过并发上限时，应该立刻返回 429（带 `Retry-After`），而不是让请求在队列里等到 30 秒超时——后者会把 TTFT 拖到不可接受，且用户早已离开。
2. **队列是否有界**。无界队列 = 内存 OOM 的定时炸弹。有界 + `AbortPolicy` + 明确的错误码。
3. **降级链是否生效**。大模型 → 小模型 → 缓存答案 → 静态兜底，每一跳都要能在压测里被触发验证。
4. **取消是否真的省钱**。用户点"停止"后，服务端必须真正中断上游请求（关闭连接），否则 token 照算。压测时对比"取消率 30%"场景下的账单，能直接看出是否泄漏。

```java
// 取消传播：把客户端的断开映射成上游连接的关闭
emitter.onCompletion(() -> upstreamFuture.cancel(true));
emitter.onTimeout(() -> upstreamFuture.cancel(true));
emitter.onError(e -> upstreamFuture.cancel(true));
```

Spring MVC 的 `SseEmitter` 在客户端断开时会触发 `onError`/`onCompletion`，但**不会自动中断你内部的 HTTP 调用**，必须手动 cancel。这一条不做，成本会凭空多 20~40%。

---

## 八、成本压测：别用生产 key 压

| 手段 | 效果 | 风险 |
|---|---|---|
| 用最便宜的模型压 | 成本降 90% | 延迟特征不同，只能测链路不能测容量 |
| `max_tokens` 设小（如 32） | 成本降 80% | 输出长度不影响 TTFT，可接受 |
| 专用压测 key + 配额上限 | 防止打爆账单 | 需要上游支持 |
| 只压 5% 流量做外推 | 成本降 95% | 需要线性假设，注意排队非线性 |

一次完整压测（200 并发 × 10 分钟 × 300 token 输出）在中等价位模型上可能花费几十到几百元。**先算预算再压，不要一把梭。**

---

## 九、常见错误清单

| 错误 | 后果 | 正确做法 |
|---|---|---|
| 用 QPS 描述 LLM 容量 | 上线即雪崩 | 用并发会话数 + TPM |
| 只测 2xx | 半截回答被算成功 | 以 `finish_reason`/`[DONE]` 判定 |
| 把 role 首帧当首 token | TTFT 偏低 300ms | 过滤无 content 的 chunk |
| 固定 prompt 压一天 | 全命中缓存，数据失真 | 冷/热两组 prompt |
| 平均值代替分位数 | 长尾被掩盖 | HdrHistogram 算 P95/P99 |
| 无界队列 | OOM | 有界 + 早拒绝 |
| 取消不中断上游 | 成本多 30% | 显式 cancel |
| 忽略上游配额 | 429 风暴 | 配额纳入容量公式 |
| 压测环境与生产不同规格 | 换算失真 | 同规格同参数 |

---

## 十、面试追问

**Q1：为什么 LLM 应用不能用 QPS 做容量指标？**
因为 LLM 请求是长作业 + 流式输出，同一时刻大量请求在途。QPS 只反映"开始速率"，不反映"并发占用"。正确指标是并发会话数 `C = R × (TTFT + TPOT × output_tokens)`，再叠加 TPM 配额约束。

**Q2：TTFT 和 TPOT 分别受什么影响？**
TTFT 主要受输入长度（prefill 计算量）、排队时间、prompt cache 命中影响；TPOT 主要受输出解码速度、批处理并发度、显存带宽影响。优化 TTFT 靠缩短上下文和缓存，优化 TPOT 靠减少并发争抢和用更快的模型。

**Q3：为什么目标利用率要控制在 0.7 以下？**
LLM 服务时间方差极大（输出长度差异），排队延迟随利用率非线性上升（`Wq ∝ ρ/(1-ρ)`）。ρ 从 0.7 到 0.95，等待时间涨近 8 倍。留 30% 余量是为了吸收长尾与突发。

**Q4：怎么验证"取消"真的省钱？**
在压测中注入固定取消率（如 30% 请求在首 token 后 500ms 断开），对比"取消 vs 不取消"两组的总 token 消耗账单。如果账单没降，说明上游请求没被真正中断。

**Q5：压测发现 P99 很差但 P50 正常，怎么排查？**
先看是否"队头阻塞"（长输出请求占满并发槽），再看上游是否有偶发慢请求（分模型/分时段统计），最后看 GC 与连接池（P99 常与 Full GC、连接建立、DNS 解析对齐）。用分层压测（L1 Mock）先排除自身网关问题。

---

## 总结

- LLM 容量 = **并发会话数 + RPM + TPM** 三件套，由 `C = R × (TTFT + TPOT × output)` 串联，QPS 是错的指标。
- SLO 看 TTFT / TPOT / 端到端 / 成功率，外加取消率与"每成功回答成本"。
- 压测客户端必须自己写：虚拟线程 + 信号量 + SSE 逐帧解析 + 分位数统计，JMeter 拿不到 TTFT。
- 分三层压：网关（Mock 上游）、端到端（真实上游）、成本（短输出 + 便宜模型）。
- 容量换算后乘 1.3 冗余，目标利用率压到 0.7；真正的瓶颈通常是**上游配额**而不是 CPU。
- 压测的最终目的是验证"扛不住时行为是否正确"：早拒绝、有界队列、降级链、取消真中断。

容量规划的本质不是"算出能扛多少"，而是"**在付得起的成本下，承诺一个守得住的延迟**"。这句话想清楚了，压测才有意义。
