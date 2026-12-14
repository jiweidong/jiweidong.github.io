---
title: 【Java AI】日志与堆栈的结构化上下文深度实战：把 200MB 日志喂成 4K token 的可用证据
date: 2026-12-14 09:00:00
tags:
  - Java
  - AI
  - LLM
  - 可观测性
  - 排障
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】日志与堆栈的结构化上下文深度实战：把 200MB 日志喂成 4K token 的可用证据

## 前言

让大模型帮忙看线上问题，最直觉的做法是把异常堆栈和最近日志 `grep` 出来贴进 prompt。做一次 demo 很惊艳，做成产品就立刻崩：一个中等服务的异常日志动辄几百 MB，一次请求的 MDC 上下文能有 200 行，堆栈里 60% 是框架帧，还有手机号、身份证、token 混在里面。

这篇文章讲的是**表示层**问题：怎么把「给人看的日志」变成「给模型用的证据」。它和排障 Agent 的工作流（怎么规划、怎么调工具）是两件事——本篇只解决「单次上下文怎么组装」，这是所有 Agent 方案里最容易被低估、也最决定效果的一层。

## 一、为什么原始日志不能直接进上下文

先把成本算清楚。一条典型的 Spring Boot 异常：

```
2026-12-14 08:12:33.441 ERROR [order-service,7f3a9c1b2d4e5f60,9a8b7c6d5e4f3a2b] 42 --- [http-nio-8080-exec-7] c.e.order.OrderController : create order failed
java.lang.NullPointerException: Cannot invoke "com.e.order.Member.getLevel()" because "member" is null
    at com.e.order.service.OrderService.calcDiscount(OrderService.java:214)
    at com.e.order.service.OrderService.create(OrderService.java:98)
    at com.e.order.controller.OrderController.create(OrderController.java:57)
    ... 68 more
```

单条约 900 字符 ≈ 250 token。一次故障 5000 条同类异常 = 125 万 token，直接超出任何模型的上下文，成本也不是一个数量级的问题。

更麻烦的是信噪比：5000 条里 4990 条是同一个根因的重复，模型读完只会重复说同一句话，还可能被中间几条无关的 WARN 带偏。

所以核心思路是三步：**脱敏 → 聚合 → 裁剪**，最后才谈 prompt。

## 二、事件模型：先定义「一条证据」长什么样

不要直接把字符串丢给模型，先归一化成结构化事件。这是整个方案的地基：

```java
public record LogEvent(
        long epochMillis,
        String level,
        String logger,
        String thread,
        String traceId,
        String spanId,
        String template,        // 模板化后的消息
        String fingerprint,     // 归一化指纹
        int repeatCount,        // 聚合后的重复次数
        ThrowableInfo error,    // 可空
        Map<String, String> attrs
) {}

public record ThrowableInfo(
        String type,
        String message,
        List<Frame> appFrames,   // 仅应用帧
        List<ThrowableInfo> causes,
        String signature          // type + top app frame
) {}

public record Frame(String className, String method, String file, int line) {}
```

注意几个设计决策：

- **`template` 而不是 `message`**：把变量挖掉（`order 12345 failed` → `order {id} failed`），同类日志才能合并。
- **`repeatCount`**：聚合后的次数本身就是强信号，模型看到「同一模板 4980 次」比看 4980 行更有效。
- **`signature`**：`NullPointerException @ OrderService.calcDiscount`，这是做去重和跨版本对比的主键。
- **`attrs` 而不是拼字符串**：MDC 里的 `tenantId`、`orderId` 要保留成字段，方便后续按字段裁剪。

## 三、脱敏：必须在进入模型之前

日志脱敏不是「上线前扫一遍」，而是**在采集管线里逐条做**。三层策略：

| 层 | 手段 | 适用 |
|---|---|---|
| 字段级 | 结构化字段按 key 白名单/黑名单 | JSON 日志（推荐） |
| 正则 | 手机号、身份证、银行卡、JWT、AK/SK | 非结构化文本 |
| 语义 | 长随机串、Base64、URL query 中的 token | 兜底 |

```java
private static final List<Pattern> PII = List.of(
    Pattern.compile("\\b1[3-9]\\d{9}\\b"),                        // 手机号
    Pattern.compile("\\b\\d{17}[\\dXx]\\b"),                       // 身份证
    Pattern.compile("\\beyJ[A-Za-z0-9_-]{10,}\\.[A-Za-z0-9_-]{10,}\\.[A-Za-z0-9_-]{10,}\\b"), // JWT
    Pattern.compile("(?i)(password|passwd|secret|token)\\s*[=:]\\s*\\S+")
);

public static String mask(String s) {
    String r = s;
    for (Pattern p : PII) {
        r = p.matcher(r).replaceAll(m -> {
            String v = m.group();
            int keep = Math.min(3, v.length() / 4);
            return v.substring(0, keep) + "***" + v.substring(v.length() - keep);
        });
    }
    return r;
}
```

两个工程要点：

1. **保留可定位信息**。手机号 `138***1234` 既脱敏又能对上人，比全打码有用得多。
2. **脱敏要在入库/入模前，而不是展示时**。展示层脱敏等于明文已经进了向量库和第三方 API，合规上就是事故。

## 四、堆栈裁剪：只留「人写的代码」

框架帧占 60%~80%，且对定位几乎无用。裁剪规则：

```java
private static final List<String> FRAMEWORK_PREFIXES = List.of(
    "org.springframework.", "java.", "jdk.", "javax.", "sun.", "com.sun.",
    "org.apache.", "io.netty.", "org.hibernate.", "com.fasterxml.",
    "org.mybatis.", "feign.", "okhttp3.", "reactor."
);

List<Frame> appFrames(StackTraceElement[] st, int max) {
    return Arrays.stream(st)
        .filter(e -> FRAMEWORK_PREFIXES.stream().noneMatch(p -> e.getClassName().startsWith(p)))
        .limit(max)
        .map(e -> new Frame(e.getClassName(), e.getMethodName(), e.getFileName(), e.getLineNumber()))
        .toList();
}
```

规则细化：

- **保留行号**。模型经常被要求「指出哪一行」，行号是它唯一能对齐代码的锚点；但要在 prompt 里明确「行号来自日志，不得编造未出现的行号」。
- **每个 cause 链只留 3~5 帧**。`Caused by` 链往往有 4~6 层，全留会挤掉日志预算。
- **`... 68 more` 要展开一次再裁剪**。JDK 打印的 `... N more` 是省略的共同帧，很多采集器直接丢掉了，导致「栈不完整」——用 `Throwable.getStackTrace()` 拿的是完整数组，别用 `printStackTrace` 的字符串。
- **区分「业务异常」与「框架异常」**。`BizException` 的栈通常只需 1 帧（抛出点），重点在 message 和错误码。

## 五、聚合与指纹：5000 条变 20 条

指纹生成的关键是**归一化**：

```java
private static final Pattern NUM = Pattern.compile("\\b\\d+\\b");
private static final Pattern UUID = Pattern.compile(
    "\\b[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}\\b");
private static final Pattern HEX = Pattern.compile("\\b[0-9a-f]{16,}\\b", Pattern.CASE_INSENSITIVE);

public static String fingerprint(LogEvent e) {
    String msg = e.template() == null ? e.message() : e.template();
    String norm = UUID.matcher(msg).replaceAll("{uuid}");
    norm = HEX.matcher(norm).replaceAll("{hex}");
    norm = NUM.matcher(norm).replaceAll("{n}");
    String err = e.error() == null ? "" : e.error().signature();
    return sha256(e.level() + "|" + e.logger() + "|" + norm + "|" + err).substring(0, 16);
}
```

然后按 `fingerprint` 分组，每组保留：

- 首条（最早出现，含完整堆栈）
- 末条（最近一次，含最新上下文）
- `repeatCount`、首次/末次时间、涉及的 traceId 样本（最多 3 个）

这一步通常能把 5000 条压到 10~30 组，token 从百万级降到几千。**这是唯一有数量级收益的优化**，比任何 prompt 技巧都重要。

## 六、Token 预算：给每一类证据配额

固定预算（例如 4000 token）按类型分配，超了就按优先级丢：

| 证据类型 | 预算占比 | 裁剪策略 |
|---|---|---|
| 异常摘要（聚合后） | 40% | Top 5 指纹，每个 3 帧 |
| 错误日志（聚合后） | 25% | Top 10 组，每组首末条 |
| 关键业务日志（同 traceId） | 20% | 按时间排序，掐头去尾保留中间 |
| 指标/变更/配置 | 15% | 预聚合数值，不贴原始序列 |

实现上用一个简单的预算分配器：

```java
public final class Budget {
    private int remaining;
    public Budget(int tokens) { this.remaining = tokens; }

    public boolean tryConsume(String text, int estimate) {
        if (estimate > remaining) return false;
        remaining -= estimate;
        return true;
    }
    public int remaining() { return remaining; }
}

// 粗估：中文 1 字 ≈ 1 token，英文 4 字符 ≈ 1 token
static int estimate(String s) {
    int cjk = 0;
    for (int i = 0; i < s.length(); i++) {
        if (Character.UnicodeScript.of(s.charAt(i)) == Character.UnicodeScript.HAN) cjk++;
    }
    return cjk + (s.length() - cjk) / 4 + 1;
}
```

预算分配要**先放确定性最高的证据**（异常 + 聚合日志），再放可选的（业务日志样本）。反过来会导致堆栈被截断，模型只能说「信息不足」。

## 七、Prompt 契约：让模型输出可解析、可验证

上下文组装好之后，输出侧也要约束，否则你拿到一段漂亮但无法入库的自然语言。

```java
public record Diagnosis(
        String rootCauseFingerprint,   // 必须来自输入的 fingerprint
        String rootCause,
        List<String> evidenceFingerprints,  // 引用而非复述
        List<String> nextSteps,
        double confidence              // 0~1
) {}
```

三条硬规则写进 system prompt：

1. `rootCauseFingerprint` 必须从输入里选，不允许编造；
2. 每条结论必须带 `evidenceFingerprints`，否则视为无效；
3. 信息不足时输出 `confidence < 0.5` 并列出「需要补充什么」，而不是猜。

配合 Spring AI 的结构化输出：

```java
var converter = new BeanOutputConverter<>(Diagnosis.class);
String prompt = """
    你是 Java 线上故障分析助手。只依据下面的证据作答。
    证据（JSON）：
    %s
    %s
    """.formatted(evidenceJson, converter.getFormat());

Diagnosis d = chatClient.prompt().user(prompt).call()
        .entity(converter);
```

解析失败时不要重试三次同一 prompt——把校验错误回灌一次（「字段 rootCauseFingerprint 不在候选集合中」），再失败就降级为人工。

## 八、效果怎么衡量

不要用「感觉挺准」验收。四个指标：

| 指标 | 计算 | 目标 |
|---|---|---|
| 根因命中率 | 人工标注的根因指纹是否被 Top1 命中 | > 60% 起步 |
| 引用正确率 | 输出引用是否都存在于输入 | > 99% |
| 平均输入 token | 单次诊断的上下文 token | < 4000 |
| 无效输出率 | 解析失败 / 缺字段占比 | < 2% |

黄金集的构造方式：从历史事故里挑 50~100 个，人工写好「根因指纹 + 关键证据」，每次改 prompt 或换模型都跑一遍回归。这和模型快照发布是同一套纪律。

## 九、九个踩坑

1. **多行日志被按行切碎**：`logback` 的堆栈是多行的，采集器如果按 `\n` 切，堆栈会被拆成几十条独立事件，指纹全乱。必须用 `multiline` codec 或在应用侧输出 JSON。
2. **时间戳时区不一致**：容器 UTC、日志 UTC、指标 CST，模型会算出「异常发生在指标尖峰前 8 小时」。
3. **traceId 断裂**：异步线程池没透传 MDC，同一次请求的日志被分成多个 trace，关联不上。
4. **`printStackTrace` 输出被截断**：某些日志框架限制单条长度，栈尾丢失，务必从 `Throwable` 对象取。
5. **重复计数失真**：采样日志（如 1%）的 `repeatCount` 不能直接当真实次数，要在上下文里标注采样率。
6. **脱敏正则回溯爆炸**：手机号正则写得过于宽松，在长文本上回溯到超时，务必加词边界并压测。
7. **把整个 `application.yml` 贴进去**：配置动辄几千行，只贴与故障相关的 key。
8. **模型对行号幻觉**：它会「顺着」行号往下推一个不存在的调用，所以只让它引用，不让它推断。
9. **上下文里的相互矛盾**：两条日志时间顺序反了（多节点时钟漂移），模型会编一个因果链，必须先按 NTP 校正或标注节点。

## 十、面试追问

**Q：为什么不直接把日志丢给长上下文模型？**
成本随长度线性甚至超线性上升，且「Lost in the Middle」会让中段证据被忽略；聚合后的 4K 上下文在准确率和成本上都优于 200K 的原始日志。长上下文和 RAG/聚合是互补关系，不是替代。

**Q：怎么防止模型编造不存在的日志？**
三道：输入侧给每个事件稳定的 `logId`，输出侧要求引用 `logId`，校验侧做集合包含检查；不通过就让模型重答或直接降级。

**Q：这套东西和传统日志聚类（Drain）什么关系？**
Drain 类的模板挖掘适合离线批处理，实时管线里用「正则归一化 + hash」更轻、更可控。两者可以叠加：离线用 Drain 发现新模板，在线用固定规则匹配。

## 总结

把日志喂给模型，本质是一个**信息压缩**问题：5000 条 → 20 组指纹 → 4K token，压缩比 300:1，靠的是模板化、指纹聚合和分层预算，而不是更大的上下文窗口。表示层做对了，后面换任何模型、任何 Agent 框架都能直接受益；表示层做错了，再强的模型也只能对着噪声猜。
