---
title: 【AI Agent】工具选择评测与描述工程深度解析：混淆矩阵、干扰工具集与「选错工具」的归因
date: 2027-01-01 08:00:00
tags:
  - AI
  - Agent
  - 评测
  - Java
  - Function Calling
categories:
  - AI Agent
author: 东哥
---

# 【AI Agent】工具选择评测与描述工程深度解析

## 前言

Agent 上线之后的真实工单，很少是"模型不会用工具"，更多是这几种：

- **该用不用**：用户明明问的是订单状态，模型却开始编答案；
- **选错了**：`search_orders` 和 `search_order_items` 两个都长得像，选了一个查不到；
- **不该用却用了**：用户只是闲聊，模型非要调 `create_ticket`；
- **参数胡填**：工具选对了，`orderNo` 里填了用户昵称。

这四类问题的共同点是：**它们都能被"度量"**，而且**最有效的修复手段往往不是换模型，而是改工具描述和候选集**。

问题是，大多数团队的"评测"只做了一件事：跑一遍端到端，看答案对不对。工具选错会被"答案碰巧对"掩盖，也被"答案全错"淹没 —— 你不知道该改什么。

于是需要一个**工具选择专项评测**：把"是否需要工具 / 选哪个工具 / 参数对不对"拆开，各自给指标，再用混淆矩阵定位到具体的工具对，最后落到描述工程上。

> 分工说明：`java-agent-tool-retrieval-rag-deep-practice.md` 讲"候选工具怎么检索出来"（RAG over tools）；`java-mcp-tool-marketplace-governance-deep-practice.md` 讲工具市场的准入、评级、灰度；`java-agent-tool-result-contract-versioning-deep-practice.md` 讲结果契约演进。本篇讲的是**评测与描述**：给定候选集，模型选得对不对、错在哪、怎么改描述改回来。

## 一、先把"工具选择"定义成三层可评测的任务

| 层 | 决策问题 | 指标 | 失败表现 |
|---|---|---|---|
| L1 触发 | 这轮要不要调工具？ | need 精确率 / 召回率 | 该调不调（幻觉）、不该调乱调（越权/骚扰） |
| L2 选择 | 调哪个工具？ | top-1 准确率、macro-F1、混淆矩阵 | 选了相近工具 |
| L3 参数 | 参数填什么？ | 参数级精确率、必填缺失率、类型/枚举合规率 | 参数错、漏、编造 |

三层分开度量很重要，因为它们的**修复手段完全不同**：

- L1 差 → 系统提示词里的"何时使用工具"规则、`tool_choice` 策略；
- L2 差 → 工具**命名与描述**、候选集裁剪（工具太多）；
- L3 差 → 参数的 schema 与 description、示例、校验与重试。

只做一个"端到端正确率"，你就只能瞎猜是哪一层的问题。

## 二、评测集怎么建

### 2.1 单条样本长什么样

```java
public record ToolCase(
    String id,
    String userUtterance,          // 用户这轮说的话
    List<Message> history,         // 多轮上下文（很重要，见 5.5）
    List<String> candidateTools,   // 这一轮**实际可见**的工具名列表
    Expected expected              // 期望行为
) {}

public record Expected(
    boolean shouldCallTool,
    String toolName,               // shouldCallTool=false 时为 null
    Map<String, Object> args,      // 期望参数（可只断言关键字段）
    boolean allowAnyOrder          // 多工具调用时是否顺序无关
) {}
```

三点设计要点：

1. **`candidateTools` 必须还原线上**。线上不会把 80 个工具全塞给模型，通常是"检索 top-k + 常驻工具"。如果评测时给全量工具集，指标会虚高；给错候选集，测的就不是线上那条路径。
2. **`history` 不能省**。多轮里"就那个""再来一次""换成上周的"完全依赖上文，省掉历史会把 L2 噪声记到工具的头上。
3. **要允许"多个都算对"**。有些场景 `search_orders(orderNo=X)` 和 `get_order_detail(orderNo=X)` 都能拿到答案，`Expected` 应该支持 `acceptableTools` 列表，而不是死磕唯一答案。

### 2.2 数据从哪来

| 来源 | 优点 | 缺点 | 建议占比 |
|---|---|---|---|
| 线上日志挖掘（带人工回标） | 真实分布 | 只覆盖已发生的事；有偏 | 50%~60% |
| 人工构造（按工具枚举） | 覆盖长尾、可控 | 不像真人说话 | 20%~30% |
| 合成（LLM 生成再筛） | 便宜、量大 | 分布漂移、易漏难例 | 10%~20% |
| 事故/工单回填 | 全是难例 | 量少 | 持续补充 |

**关键原则：按工具分层，而不是随机抽样。** 常见做法是"每个工具至少 N 条正例（比如 15 条），外加每个工具至少 5 条容易混淆的负例"。长尾工具在随机抽样里几乎不出现，于是永远测不出它的问题 —— 这正是线上"某个冷门工具总是选错"的根源。

### 2.3 干扰工具集：评测设计的灵魂

模型选错，绝大多数时候是因为**候选集里有"长得像"的工具**。所以构造评测集时，除了目标工具，必须放**干扰项（distractors）**，并且干扰项要分三类：

| 干扰类型 | 例子 | 考的是什么 |
|---|---|---|
| 名称相似 | `search_orders` vs `search_order_items` | 命名区分度 |
| 功能重叠 | `get_user` vs `get_user_profile` | 描述里的边界是否清楚 |
| 高频无关 | 闲聊轮里也塞 `create_ticket` | L1 的"不该调不调" |

线上候选集是从检索器来的，所以最真实的做法是：**用线上同一套检索逻辑取 top-k**，再把这 k 个作为 `candidateTools`。这样测出来的"选择准确率"才和线上一致，而且能顺带评估**检索器**的贡献（如果目标工具压根没进 top-k，那是检索问题，不是选择问题 —— 这两件事必须分开归因）。

## 三、指标：为什么 accuracy 不够

### 3.1 基础指标

```
L1: need_precision = 该调且调了 / 所有调了的
    need_recall    = 该调且调了 / 所有该调的
L2: top1_acc       = 工具选对 / 该调工具的样本数
    macro_f1       = 各工具 F1 的算术平均（长尾友好）
L3: arg_exact      = 参数完全匹配 / 选对工具的样本数
    arg_field_acc  = 逐字段匹配率（定位到"哪个字段总错"）
```

注意 `top1_acc` 的分母是"该调工具的样本"，不要和"全部样本"混在一起 —— 否则一个"从不调工具"的策略也能有很高准确率（因为大部分样本不需要工具）。这类**类别不平衡**下，`macro_f1` 比 accuracy 有用得多。

### 3.2 混淆矩阵：定位到"哪一对工具在打架"

```java
// 行 = 期望工具，列 = 实际调用工具；"__NONE__" 表示没调
String[][] matrix = new String[labels.size()][labels.size()];
```

一份典型的输出：

```
              search_orders  search_order_items  get_order_detail  __NONE__
search_orders         42               3                  1          4
search_order_items     5              31                  2          6
get_order_detail       1               2                 28          3
__NONE__               2               0                  1         96
```

一眼就能读出来：

- `search_orders` 有 3 次被选成 `search_order_items` —— 一对一的**混淆对**，改这两条描述就有效；
- `search_order_items` 有 6 次**该调没调**（`__NONE__` 列）—— 这是 L1 问题，可能是提示词里"工具使用条件"没写清；
- `__NONE__` 行有 3 次乱调 —— 该拒绝却调了，得看系统提示的"不要调用"规则。

**这张矩阵是整篇文章里最有价值的东西。** 因为它把"评测"变成了"可执行的修改清单"：只需要处理 top-3 混淆对，往往就能吃掉 70% 的错误。

## 四、Java 评测 harness

```java
public class ToolSelectionEvaluator {

    public record Result(double needPrecision, double needRecall,
                         double top1Acc, double macroF1,
                         Map<String, Map<String, Integer>> confusion) {}

    public Result evaluate(List<ToolCase> cases, ToolSelector selector) {
        Map<String, Map<String, Integer>> conf = new LinkedHashMap<>();
        Map<String, int[]> perTool = new LinkedHashMap<>();  // [tp, fp, fn]
        int needTp = 0, needPred = 0, needGold = 0;

        for (ToolCase c : cases) {
            Selection s = selector.select(c);   // 返回 {calledTool, args} 或 null
            String gold = c.expected().shouldCallTool() ? c.expected().toolName() : "__NONE__";
            String pred = (s == null || s.calledTool() == null) ? "__NONE__" : s.calledTool();

            conf.computeIfAbsent(gold, k -> new LinkedHashMap<>())
                .merge(pred, 1, Integer::sum);

            if (c.expected().shouldCallTool()) needGold++;
            if (!"__NONE__".equals(pred)) needPred++;
            if (c.expected().shouldCallTool() && !"__NONE__".equals(pred)) needTp++;

            // 单工具 F1（只在"应当调用该工具"的样本里算）
            if (c.expected().shouldCallTool()) {
                int[] a = perTool.computeIfAbsent(gold, k -> new int[3]);
                if (gold.equals(pred)) a[0]++;       // tp
                else a[2]++;                         // fn
            }
            if (!"__NONE__".equals(pred)) {
                int[] a = perTool.computeIfAbsent(pred, k -> new int[3]);
                if (!pred.equals(gold)) a[1]++;      // fp
            }
        }

        double needP = needPred == 0 ? 0 : (double) needTp / needPred;
        double needR = needGold == 0 ? 0 : (double) needTp / needGold;

        double f1Sum = 0; int toolCount = 0;
        for (int[] a : perTool.values()) {
            if (a[0] + a[1] + a[2] == 0) continue;
            double p = (a[0] + a[1]) == 0 ? 0 : (double) a[0] / (a[0] + a[1]);
            double r = (a[0] + a[2]) == 0 ? 0 : (double) a[0] / (a[0] + a[2]);
            f1Sum += (p + r) == 0 ? 0 : 2 * p * r / (p + r);
            toolCount++;
        }
        return new Result(needP, needR, needP == 0 ? 0 : needTp / (double) needGold,
                          toolCount == 0 ? 0 : f1Sum / toolCount, conf);
    }
}
```

接进 CI 时，用**分工具的门禁**而不是总分门禁：

```java
@Test
void toolSelectionQualityGate() {
    Result r = evaluator.evaluate(cases, selector);
    assertThat(r.macroF1()).isGreaterThan(0.88);
    assertThat(r.needPrecision()).isGreaterThan(0.95);   // 乱调工具的代价最高
    // 每个工具单独守门：长尾工具不允许掉队
    r.confusion().forEach((gold, row) -> {
        int total = row.values().stream().mapToInt(Integer::intValue).sum();
        int hit = row.getOrDefault(gold, 0);
        if (total >= 10) {
            assertThat((double) hit / total)
                .as("工具 %s 的选择准确率", gold)
                .isGreaterThan(0.80);
        }
    });
}
```

**为什么要分工具守门**：总分 0.92 看着挺好，但某个工具 0.5 —— 而它恰好是付费转化链路上的那个，事故就是它。长尾工具不设门禁，等于没测。

## 五、从混淆矩阵到归因：五类错因

### 5.1 名称太像

`search_orders` / `search_order_items` / `search_order_logs`。

修法：名字里带上**对象层级**和**动作差异**，比如 `search_orders`（订单头）、`list_order_items`（订单明细行）、`query_order_events`（订单流水）。用 `list` / `query` / `search` 这类动词其实帮助有限 —— 模型读的是整体语义，**名词部分的区分度**更重要。

### 5.2 描述重叠，没有"何时不用"

这是最高频的错因。看两个典型的坏描述：

```
# 坏：只说自己能做什么
search_orders: 搜索订单
search_order_items: 搜索订单项
```

```
# 好：说清边界、说清什么时候该用谁
search_orders:
  按订单维度检索订单（订单号、用户、状态、时间范围）。返回订单头信息
  （状态、金额、下单时间），**不含商品明细**。
  需要商品级明细（SKU、数量、单价）时请改用 list_order_items。
  当用户只给了模糊描述、没有订单号时，先用本工具定位订单。

list_order_items:
  按订单号返回该订单下的商品行（SKU、数量、单价、优惠）。
  必须提供 orderNo 或 orderId；**不能**按用户或时间检索。
  若用户没有订单号，先调用 search_orders 拿到订单号。
```

差别在哪？好描述里包含四个要素：**返回什么、不含什么、什么时候必须换工具、前置依赖**。这四条恰好对应 L2 和 L3 的大部分错误。

### 5.3 参数语义不明

```
# 坏
orderNo: string  订单号

# 好
orderNo: string  订单号，形如 SO2026 开头 + 12 位数字，例如 SO202601010001。
                 若用户给的是 8 位数字，那是"订单流水号"，请改用 orderSeq。
```

参数描述要**给例子、给格式、给对照**，尤其是有两个相似字段（`id` / `no` / `seq`）的时候。参数名建议带上语义后缀（`orderNo` 而不是 `no`），因为模型对字段名的注意力高于对描述的注意力。

### 5.4 工具太多

工具数从 10 涨到 40，top-1 准确率通常会明显下降 —— 不是因为模型变笨，而是因为**候选集里相似项变多**，且系统提示变长后注意力被稀释。

治理手段（按性价比排序）：

1. **候选集裁剪**：检索 top-8 + 角色常驻工具，而不是全量暴露（这就是 `java-agent-tool-retrieval-rag-deep-practice.md` 的用途）；
2. **工具族分阶段**：先选"族"（订单 / 退款 / 物流），再选族内工具，把一次 40 选 1 变成两次 5 选 1；
3. **合并过细的工具**：`get_order_status` + `get_order_amount` + `get_order_time` 完全可以合成一个 `get_order`；
4. **按角色裁剪**：客服只看到 12 个工具，运营看到 25 个 —— 不要给所有人全量。

### 5.5 上下文缺失

用户说"再来一次""换成上周的""就那个"。

这类错误在评测里会表现为"某工具大量 `__NONE__` 或错选"，但根因不在工具描述，而在**指代消解**。修法是把多轮上下文改写（coreference rewrite）纳入链路，或者给工具加"当指代不清时优先调用 `get_last_order`"这种显式兜底工具。评测集里必须保留这类样本，否则你测的是一个"每轮都说完整需求"的假用户。

## 六、描述工程的写法模板

把描述当成 **API 文档 + 决策规则的混合体**，而不是一句摘要：

```
<name>              动词 + 对象，全局唯一，不含缩写
<summary>           一句话：这个工具做什么（用户语言，不是实现语言）
<when_to_use>       触发条件：什么意图/什么实体出现时用它
<when_not_to_use>   反面条件 + 应该改用哪个工具（最重要的一行）
<returns>           返回什么字段、粒度、是否分页、是否有副作用
<constraints>       权限、速率、幂等性、不可逆性
<params>            逐字段：类型、格式、示例、默认值、必填/可选
<example>           一条真实的 (用户话术 → 调用) 示例
```

一个可以直接抄的样例：

```json
{
  "name": "refund_order",
  "description": "对已支付订单发起退款申请（非即时到账，1-3 个工作日审核）。仅在用户明确表达退款意愿且订单状态为 PAID/SHIPPED 时使用。查询退款进度请用 get_refund；取消订单请用 cancel_order，不要用本工具。",
  "parameters": {
    "type": "object",
    "properties": {
      "orderNo": {
        "type": "string",
        "description": "订单号，SO 开头 + 12 位数字，如 SO202601010001"
      },
      "reason": {
        "type": "string",
        "enum": ["NO_LONGER_NEEDED", "QUALITY_ISSUE", "WRONG_ITEM", "OTHER"],
        "description": "退款原因；OTHER 时必须在 note 里写明"
      },
      "confirmToken": {
        "type": "string",
        "description": "二次确认令牌，由 confirm_refund 工具返回；缺失时先调用 confirm_refund"
      }
    },
    "required": ["orderNo", "reason", "confirmToken"]
  }
}
```

三个工程细节：

1. **`when_not_to_use` 一定要点名"应该改用谁"**。只说"不适用"没用，模型需要的是替代方案。
2. **工具的写操作要有前置确认工具**（`confirm_refund` → `confirmToken`），这在评测里会体现为"参数缺失率"，也是安全边界。
3. **描述文本会作为 prompt 的一部分被计费**。40 个工具 × 300 字描述，很容易吃掉 3~5k token。精简与裁剪要一起做 —— 这也解释了为什么"工具越多越贵、越不准"。

## 七、描述优化的迭代闭环

```
基线评测 → 看混淆矩阵 top-3 对 → 只改这 2~3 个工具的描述
         → 同一评测集重跑 → 看那几对是否下降、有没有把别人带坏
         → 再进 CI 门禁
```

四条纪律：

1. **一次只改一类问题**。同时改命名 + 描述 + 参数，指标动了也不知道是谁的功劳；
2. **固定评测集，别边改边加样本**。想加就另开一组，不然前后不可比；
3. **注意非确定性**。`temperature = 0` 也不是绝对确定（服务端批处理、MoE 路由、版本快照都会造成抖动）。小样本上的 ±2% 波动不要当真，重要决策要重复 3~5 次看均值与方差（统计细节见 `llm-model-selection-evaluation-methodology-deep-dive.md`）；
4. **描述变更要走版本管理**。工具描述本质上就是 prompt，改描述等于改行为 —— 和 `java-prompt-version-management-gray-release-deep-practice.md` 一样，要能灰度、能回滚、能对比。

## 八、六个坑

**① 评测时忘了把"检索 top-k"算进来。** 如果目标工具压根没进候选集，记成"选错工具"会导致你去改描述 —— 其实该改的是检索器（query 生成、工具索引、embedding 模型）。所以评测里要把"候选集命中率"单独作为一项指标。

**② 拿全量工具集做评测。** 分数虚高，上线后掉一大截。

**③ 只用准确率。** 长尾工具被平均掉。

**④ 忽略"不该调"的样本。** L1 的 precision 往往比 L2 的 accuracy 更重要：乱调一个写操作工具的代价，远高于选错一个读工具。

**⑤ 只看平均，不看方差。** 同一份评测集跑三遍，准确率 0.88 / 0.86 / 0.89 —— 这种量级的抖动下，你不能声称"改描述提升了 2%"。

**⑥ 描述里写实现细节。** "调用 ORDER_SERVICE.queryByNo" 这类内部信息对模型没用，还泄漏架构。描述要写**语义与边界**，不是实现。

## 九、面试追问

**Q1：Agent 工具选错，你怎么定位是"检索问题"还是"选择问题"？**
看候选集命中率：目标工具在不在 top-k 里。不在 → 检索/工具索引问题；在但没选 → 选择/描述问题。两条链路分开度量，指标才可归因。

**Q2：为什么 `macro-F1` 比准确率更适合工具选择？**
工具使用是长尾分布，常见工具占样本 80%，准确率会被它们主导。macro-F1 对每个工具等权，能暴露冷门工具的系统性错误 —— 而事故往往就发生在这些"少但关键"的工具上。

**Q3：工具描述写得越详细越好吗？**
不是。详细描述占用 context、推高成本，还可能引入互相冲突的指令。有效的做法是**结构化**：做什么、什么时候用、什么时候别用、参数示例。信息密度比长度重要；同时要靠候选集裁剪控制"同时可见的工具数"。

**Q4：怎么评测参数的填写质量？**
三层：必填缺失率、类型/枚举合规率、关键字段精确匹配率。别做"整个 JSON 字符串相等"的对比 —— 顺序、空白、可选字段差异会让它变得毫无意义。

**Q5：工具从 10 个加到 40 个，指标掉了 10 个点，你会怎么处理？**
先确认候选集是否同步膨胀（大概率是）。三招：缩小 top-k、按角色分组暴露、合并过细工具。再补一次"工具族分阶段选择"的评测对比。换更强模型是最后手段 —— 而且通常只能补回一部分。

**Q6：描述优化需要做多轮吗？会不会过拟合评测集？**
会。典型表现是"评测集涨 5 点、线上不涨"。对策：留一份**未参与调优的 holdout**，或者用双周新挖的线上样本做一次盲测；描述改动本身也要灰度发布。

## 小结

工具选择评测看起来是个"小指标"，其实是 Agent 工程质量的核心抓手：

- **三层拆解**（要不要用 / 用哪个 / 参数对不对）让问题可归因；
- **候选集还原线上**让指标可信；
- **混淆矩阵**把"评测报告"变成"修改清单"；
- **描述工程**（何时用 / 何时不用 / 参数示例 / 错误语义）是性价比最高的修复手段；
- **分工具门禁**防止长尾工具悄悄烂掉。

一句话：**别问"模型为什么选错"，去问"这两个工具的描述，凭什么让人分得清"。**
