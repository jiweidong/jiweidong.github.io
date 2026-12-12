---
title: 【Java AI】AI 根因分析 Agent 深度实战：把 JVM 诊断数据变成可引用的排障结论
date: 2026-12-12 08:30:00
tags:
  - Java
  - AI
  - Agent
  - 可观测性
  - 排障
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】AI 根因分析 Agent 深度实战：把 JVM 诊断数据变成可引用的排障结论

## 前言

把一次线上故障的 `jstack` 直接丢给大模型，问「为什么慢」，会得到一段看起来很有道理、实际上完全经不起推敲的回答。原因不是模型不够强，而是：

1. **数据太大**：一次 `jstack` 5000 行、GC 日志 100MB、慢 SQL 日志几十万行，塞不进上下文；
2. **模型不会算**：它会「估算」线程数、会「推测」GC 停顿占比，而这些数字本来是可以精确统计的；
3. **没有工具**：真正的根因往往需要「再查一步」——`jstack` 之后要 `jstat -gcutil`，看到 Full GC 之后要 `jcmd GC.heap_info`，这些是串行的调查动作；
4. **无法验证**：它给出的结论没有出处，你无法判断是真读了日志还是在编。

所以 AI 排障不是「把日志贴给模型」，而是要搭一个 **Agent**：有采集器、有证据库、有工具、有引用约束、有评测。这篇文章讲这条流水线怎么用 Java 落地。

> 与已有的《Java 应用「假死」诊断全链路》分工：那篇讲**人**怎么按黄金五分钟排查，这篇讲**机器**怎么把同样的方法论固化成 Agent。

---

## 一、整体架构：五段流水线

```
告警/人工触发
    │
    ▼
① 证据采集（Evidence Collectors）
    jstack / jstat / jcmd / JFR / GC log / 慢 SQL / 应用日志 / 指标
    │  原始数据 → 归一化 → 裁剪 → 打 evidenceId
    ▼
② 证据库（Evidence Store）
    不可变、可寻址、带类型与摘要；每条有 ID 和 token 估算
    │
    ▼
③ 规划-执行循环（Diagnosis Agent）
    LLM 输出「下一步要什么证据 / 要调哪个工具」
    → ToolGateway 执行（只读、超时、脱敏）
    → 结果回灌证据库
    │
    ▼
④ 结论生成（结构化输出）
    根因 + 置信度 + 证据引用 + 待验证假设 + 建议动作
    │
    ▼
⑤ 校验与升级
    引用有效性校验 / 数值一致性校验 / 低置信度转人工
```

关键设计原则一句话：**模型负责「决定看什么」和「组织结论」，不负责「计算」和「记忆」。**

---

## 二、证据采集：先解决 token 问题

### 2.1 一次 jstack 有多大

5000 行、平均 60 字符 ≈ 300KB ≈ **8 万 token**。三个时间点就是 24 万 token，还没算 GC 日志。直接塞进上下文，成本和质量都不可接受。

所以采集器必须做**结构化折叠**，而不是原文搬运。

### 2.2 线程栈折叠：从 5000 行到 40 行

```java
public record ThreadGroup(String state, String topFrame, int count, List<String> sampleNames) {}

public final class ThreadDumpFolder {

    /** 把 jstack 输出折叠成「状态 + 栈顶帧」的直方图 */
    public static List<ThreadGroup> fold(String dump) {
        Map<String, Integer> counter = new LinkedHashMap<>();
        Map<String, List<String>> samples = new HashMap<>();

        String name = null;
        String state = "UNKNOWN";
        String topFrame = "";
        boolean inStack = false;

        for (String raw : dump.split("\n")) {
            String line = raw.strip();
            if (line.startsWith("\"")) {
                // 新线程开始：先落上一个
                flush(counter, samples, state, topFrame, name);
                name = line.substring(1, Math.max(1, line.indexOf('"', 1)));
                state = "UNKNOWN";
                topFrame = "";
                inStack = false;
            } else if (line.startsWith("java.lang.Thread.State:")) {
                state = line.substring("java.lang.Thread.State:".length()).strip();
                inStack = true;
            } else if (inStack && line.startsWith("at ") && topFrame.isEmpty()) {
                topFrame = line.substring(3);      // 只要栈顶一帧，够定位
            }
        }
        flush(counter, samples, state, topFrame, name);

        return counter.entrySet().stream()
                .sorted((a, b) -> b.getValue() - a.getValue())
                .map(e -> {
                    String[] parts = e.getKey().split("\\|", 2);
                    return new ThreadGroup(parts[0], parts[1], e.getValue(),
                            samples.getOrDefault(e.getKey(), List.of()).stream().limit(3).toList());
                })
                .toList();
    }

    private static void flush(Map<String, Integer> counter, Map<String, List<String>> samples,
                              String state, String topFrame, String name) {
        if (name == null) return;
        String key = state + "|" + (topFrame.isEmpty() ? "(no stack)" : topFrame);
        counter.merge(key, 1, Integer::sum);
        samples.computeIfAbsent(key, k -> new ArrayList<>()).add(name);
    }
}
```

折叠后的输出大概长这样（**40 行以内**）：

```
RUNNABLE  | com.acme.OrderService.calc | 212 | [http-nio-8080-exec-1, ...]
WAITING   | sun.misc.Unsafe.park        | 168 | [pool-3-thread-1, ...]
BLOCKED   | com.acme.InventoryDao.lock  |  47 | [http-nio-8080-exec-88, ...]
TIMED_WAITING | java.lang.Thread.sleep  |  12 | [scheduler-1]
```

**关键信息一点没丢**：200 多个 RUNNABLE 线程卡在同一个方法上，这本身就是最强的信号。而原始 5000 行里 95% 是重复的栈帧。

### 2.3 GC 日志折叠：从 100MB 到 30 行

不要贴原始 GC 日志，统计这十几个数就够定位 80% 的问题：

```java
public record GcSummary(
        long youngCount, double youngAvgMs, double youngMaxMs,
        long fullCount, double fullAvgMs, double fullMaxMs,
        double heapUsedAfterGcMaxPercent,   // GC 后老年代占用峰值
        double promotionAvgMb,              // 平均晋升量
        double allocationRateMbPerSec,      // 分配速率
        String collector                    // G1 / ZGC / Parallel
) {}
```

采集时用 `jstat -gcutil <pid> 1000 60` 或者解析 `-Xlog:gc*` 输出，算出上面这些数，**把 100MB 变成 300 个字符**。

### 2.4 证据对象

```java
public record Evidence(
        String id,            // ev-001
        String kind,          // THREAD_DUMP / GC_SUMMARY / HEAP_HISTO / SLOW_SQL / LOG_SLICE / METRIC
        String source,        // 采集命令或查询语句（审计用）
        Instant collectedAt,
        String summary,       // 给模型看的浓缩文本
        Map<String, Object> attributes,  // 结构化字段，供校验
        int estimatedTokens
) {}
```

`id` 是后面所有引用和校验的基础。`source` 用于审计「这条证据到底是怎么来的」。

---

## 三、工具集：让 Agent 能「再查一步」

### 3.1 工具清单与硬约束

| 工具 | 作用 | 关键约束 |
|---|---|---|
| `thread_dump` | 抓一次线程栈并折叠 | 限 3 次/故障，间隔 ≥10s |
| `gc_summary` | 采样 GC 状态 | 只读，60 秒窗口 |
| `heap_histo` | 类直方图 Top50 | 有 STW 成本，限 1 次 |
| `slow_sql_top` | 慢 SQL TopN | 从 slow log 或 APM，限 50 条 |
| `log_grep` | 关键词检索日志 | **必须带时间窗和行数上限** |
| `metric_query` | 查指标（QPS/RT/错误率/连接数） | 只读 Prometheus |
| `dependency_status` | 下游健康检查 | 只做被动查询，不主动压测 |

这里最重要的设计是**每个工具都必须返回「结构化 + evidenceId」**，而不是一段文本：

```java
public interface DiagnosisTool {
    String name();
    /** 返回证据列表；实现里必须做超时、脱敏、行数上限 */
    List<Evidence> invoke(ToolRequest req) throws ToolException;
}
```

### 3.2 只读与安全边界

排障 Agent 天然要高权限（能看堆、看日志、看 SQL），所以边界必须写死：

- **只读**：所有工具都不接受写操作，`jcmd` 只用查询类命令（`GC.heap_info`、`VM.flags`），**绝不允许** `GC.run`、`Thread.print -l` 之外的诊断命令；
- **脱敏**：SQL 参数、手机号、身份证、token 在采集层就替换（`WHERE phone = '138****1234'`）；
- **限流**：同一实例 5 分钟内最多一次全量诊断，避免「排障把系统排挂」；
- **审计**：谁触发的、调了哪些工具、拿到什么证据，全量落库。

`heap_histo` 这类有 STW 成本的工具，必须显式标注「可能造成 200ms 停顿」，并需要人工确认或仅在低峰期允许。

---

## 四、Agent 循环：规划-执行-收敛

### 4.1 循环骨架

```java
public final class DiagnosisAgent {

    private static final int MAX_STEPS = 8;

    private final ChatClient llm;              // Spring AI
    private final DiagnosisToolRegistry tools;
    private final EvidenceStore store;

    public DiagnosisReport diagnose(Incident incident) {
        // 第一轮：无条件采集基础四件套
        tools.get("thread_dump").invoke(ToolRequest.of(incident));
        tools.get("gc_summary").invoke(ToolRequest.of(incident));
        tools.get("metric_query").invoke(ToolRequest.of(incident, "rt,qps,error"));
        tools.get("slow_sql_top").invoke(ToolRequest.of(incident, 20));

        for (int step = 0; step < MAX_STEPS; step++) {
            DiagnosisDraft draft = llm.prompt()
                    .system(SYSTEM_PROMPT)
                    .user(u -> u.text("""
                            故障描述：{desc}
                            已收集证据（摘要）：
                            {evidence}

                            请判断：是否可以给出根因？
                            - 可以 → 输出最终结论（必须引用 evidenceId）
                            - 不可以 → 只输出下一步要调用的工具名与参数（一次一个）
                            """)
                            .param("desc", incident.description())
                            .param("evidence", store.renderForPrompt()))
                    .call()
                    .entity(DiagnosisDraft.class);   // 结构化输出

            if (draft.isFinal()) {
                return validate(draft, store);       // 引用/数值校验
            }
            List<Evidence> newEv = tools.get(draft.nextTool()).invoke(draft.nextArgs());
            if (newEv.isEmpty()) {
                store.addNote("工具 " + draft.nextTool() + " 无新证据");
            }
            store.addAll(newEv);
        }
        return DiagnosisReport.inconclusive(store.all(), "达到最大步数仍未收敛");
    }
}
```

### 4.2 为什么一次只允许调一个工具

并行调工具看起来更快，但会让模型「在没看到 A 结果时就决定要 B」，产生大量无用采集（每次 `heap_histo` 都是 STW 成本）。**串行、一步一观测**，是排障场景的正确选择——这和 GUI Agent 的「一步一截图」是同一个道理。

### 4.3 收敛条件要显式

不要让模型自己「感觉差不多了」，给它明确的终止条件：

1. 找到了能解释**所有**观测现象的单一路径（不是只解释一个指标）；
2. 关键假设都已被工具验证（不是「可能」「也许」）；
3. 再调工具不会改变结论（边际收益为零）；
4. 达到最大步数（8 步）→ 输出「不确定」并升级人工。

---

## 五、反幻觉：三道硬校验

这是整个系统能不能上生产的分水岭。

### 5.1 引用必须真实存在

```java
private DiagnosisReport validate(DiagnosisDraft draft, EvidenceStore store) {
    for (String ref : draft.evidenceRefs()) {
        if (!store.contains(ref)) {
            throw new InvalidCitationException(ref);   // 触发重试，不是「宽容处理」
        }
    }
    ...
}
```

模型编造 `ev-007`（实际只有 5 条证据）是高频行为。**必须直接判失败并重试**，而不是「忽略无效引用」——忽略等于默许它编。

### 5.2 数值必须来自证据

```java
// 结论里出现的百分比/毫秒数，必须能在证据的结构化字段里找到
private void checkNumbers(DiagnosisDraft draft, EvidenceStore store) {
    for (NumberClaim c : draft.numbers()) {
        boolean found = store.attributes().stream()
                .anyMatch(a -> a.matches(c.metricName(), c.value(), c.tolerance()));
        if (!found) {
            throw new UnsupportedNumberException(c);
        }
    }
}
```

典型反例：模型说「Full GC 占用了 43% 的时间」，但 `gc_summary` 里根本没有这个字段——它是用「次数 × 平均停顿 / 总时长」心算的，而心算经常错。**要么工具直接算好给它，要么不许它说。**

### 5.3 结论必须能被证伪

报告里强制包含「如果这个结论是对的，下面这条命令应该看到什么」：

```json
{
  "rootCause": "库存服务的行锁等待导致 Tomcat 线程池耗尽",
  "confidence": 0.82,
  "evidence": ["ev-001", "ev-003", "ev-005"],
  "verification": [
    { "command": "jstack <pid> | grep -c BLOCKED", "expect": "> 40" },
    { "command": "SELECT * FROM performance_schema.data_lock_waits", "expect": "非空" }
  ],
  "nextActions": ["kill 长事务 session 12345", "为 inventory 表加 covering index"]
}
```

这条要求把「AI 说」变成「可验证的假设」，是排障 Agent 和聊天机器人最大的区别。

---

## 六、结构化输出契约

```java
public record DiagnosisReport(
        String incidentId,
        String rootCause,          // 一句话根因
        String reasoning,          // 3~5 步推理链，每步带 evidenceId
        double confidence,         // 0~1，由模型给，但需与证据数/一致性挂钩
        List<String> evidence,     // 引用的 evidenceId
        List<Verification> verification,
        List<String> nextActions,
        List<String> ruledOut,     // 已排除的假设及排除依据
        boolean needHuman
) {}
```

`ruledOut` 这个字段很关键：它让报告体现「排除法」的过程。人类排障时的信任感很大程度来自「他知道我怀疑过什么，并且排除了」。

置信度的计算不要完全交给模型，可以做个简单校准：

```
confidence = base(model_score)
           × (证据覆盖度: 引用的证据种类数 / 预期种类数)
           × (一致性: 是否存在互相矛盾的证据 ? 0.7 : 1.0)
```

低于 0.6 直接标记 `needHuman=true`，不要让它给出「建议重启」这种危险动作。

---

## 七、评测：用历史故障做黄金集

没有评测的 Agent 不能上线。最小可行的评测集是**20 个历史故障**：

| 字段 | 说明 |
|---|---|
| `incident` | 故障描述 + 当时的指标快照 |
| `evidenceBundle` | 当时采集的原始数据（离线回放用） |
| `trueRootCause` | 事后复盘的结论 |
| `acceptableRootCauses` | 等价表述（避免措辞不同判错） |
| `mustCite` | 必须引用的关键证据 |

四个指标：

- **根因命中率**：结论与 `trueRootCause` 语义等价（用 LLM-as-Judge + 人工抽检校准）；
- **证据准确率**：引用的证据是否真的支持结论（人工标注 50 条做基线）；
- **平均步数**：越少越好，反映规划能力；
- **单次成本**：token 数 × 单价，排障场景通常可接受 $0.05~0.3/次。

再加一个**负向指标：编造率**。统计「引用了不存在的证据」「说了证据里没有的数字」的比例，这个必须为 0，否则整个系统不可信。

---

## 八、六个生产坑

**坑 1：把原始日志当证据。**
上下文被塞爆，模型反而抓不住重点。折叠是必须的前置步骤，不是优化项。

**坑 2：工具没有超时。**
`log_grep` 在大文件上跑 5 分钟，整个诊断卡死。每个工具必须有硬超时（建议 10s）和行数上限。

**坑 3：诊断本身加剧故障。**
连续 `jstack` + `heap_histo` 会让一个已经半死的进程彻底死掉。必须限流 + 标注 STW 成本 + 低峰期约束。

**坑 4：脱敏做在展示层。**
模型看到的是明文手机号，脱敏只在 UI 上做——等于没做。脱敏必须在**采集层**，进证据库之前。

**坑 5：置信度不可信。**
模型对错误结论也会给 0.9。用「证据覆盖度 × 一致性」做二次校准，并保留人工复核通道。

**坑 6：没有回放能力。**
线上故障现场转瞬即逝。采集时就把证据包完整落盘（含原始数据），否则事后无法复现、无法评测、无法改进 prompt。

---

## 九、面试追问

**Q1：为什么不能让模型直接读 jstack？**
token 成本、信噪比、数值不可靠三个原因。折叠后的直方图信息密度高一个数量级，且数值由代码统计，可校验。

**Q2：Agent 和「一次性 prompt」的本质区别？**
Agent 能根据观测结果决定下一步采集什么（串行调查），并且有工具保证数据真实性。一次性 prompt 只能基于已有信息猜。

**Q3：怎么防模型编造？**
三道校验：引用必须存在、数值必须来自证据结构化字段、结论必须给出可证伪的验证命令。任一不满足即判失败重试。

**Q4：工具权限怎么控制？**
只读白名单 + 每工具限流 + STW 成本标注 + 全量审计。绝不允许写操作（重启、改配置、kill 线程）由 Agent 直接执行。

**Q5：怎么衡量这个系统值不值得做？**
看三个数：MTTR 缩短比例、误判率（给出错误根因的比例）、人工介入率。如果 MTTR 没降或误判率高，不如把同样的精力投到更好的告警和 dashboard 上。

**Q6：为什么不直接用现成的 AIOps 产品？**
通用产品不懂你的业务语义（哪个方法该快、哪个慢是正常的）。价值在于「把你们团队的排障方法论固化成工具和 prompt」，这部分必须自己做。

---

## 十、总结

AI 排障 Agent 的技术含量不在 prompt，而在三件事：

1. **折叠**：把 GB 级诊断数据变成几百 token 的高密度证据；
2. **工具**：让模型能「再查一步」，且每一步的数据都真实可审计；
3. **校验**：引用、数值、可证伪性三道闸门，把「像对的答案」变成「可验证的结论」。

做到这三点，它才是一个能写进 on-call 手册的工具，而不是一个会说话的日志查看器。
