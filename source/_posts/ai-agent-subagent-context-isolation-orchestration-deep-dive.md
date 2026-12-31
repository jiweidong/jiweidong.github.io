---
title: 【AI Agent】子智能体（Subagent）编排深度解析：上下文隔离、委派契约与并发预算
date: 2026-12-31 08:00:00
tags:
  - AI
  - Agent
  - Java
  - 架构
categories:
  - AI Agent
author: 东哥
---

# 【AI Agent】子智能体（Subagent）编排深度解析

## 前言

做过 Agent 的人大概都经历过这么一条 token 曲线：对话开始很省，十几轮之后，主上下文里塞满了工具返回的 JSON、搜索到的原文、失败的报错堆栈……然后你发现两个问题：

1. **变贵了**：每轮都要把这一大坨重新送进模型；
2. **变笨了**：模型开始忘记最初的约束、开始复述过期的中间结论、开始在错误的分支上打转。

「上下文工程」的很多招式（压缩、摘要、裁剪）都是在给这条曲线**踩刹车**。而 **Subagent（子智能体）** 是另一条路：**别让它长进来——把探索过程关在另一个上下文里，只把结论带回来。**

这篇讲清楚 subagent 的机制与工程约束：它跟多智能体协作、handoff 的区别；委派契约怎么写；上下文隔离到底隔离了什么；递归与并发怎么设上限；Java 怎么实现；以及最容易犯的几个错。

> 分工说明：`multi-agent-collaboration-deep-dive.md` 讲的是**对等协作**（角色分工、通信协议、冲突消解）；`java-agent-handoff-protocol-context-transfer-deep-practice.md` 讲的是**控制权移交**（谁接着干）；本篇讲的是**主从委派 + 上下文隔离**（干完交还、只回结论）。

## 一、Subagent 的三个动机

| 动机 | 说明 | 量化效果 |
|---|---|---|
| 上下文隔离 | 探索性工具调用（搜索、抓网页、跑命令）的结果只进子上下文 | 主上下文 token 曲线从"随轮次线性涨"变为"只随结论条数涨" |
| 并行 | 多个互不依赖的子任务同时跑 | 墙钟时间从 sum 变 max |
| 权限与专业化 | 子 agent 只挂必要工具（只读查询、代码执行受限） | 攻击面缩小；prompt 更短、行为更稳 |

这里最容易被低估的是第一条。一个"帮我调研 5 个竞品"的任务，如果让主 agent 自己搜，每搜一次都要把结果塞进主上下文——5 个竞品 × 每个 3 次检索 × 每次 2k token，光噪声就 30k。如果拆成 5 个子 agent，主上下文最后只多了 5 段各 200 字的结论。

## 二、隔离的边界：隔离什么、不隔离什么

**子 agent 拿到什么（brief）**：

- 目标（一句话，可验证）
- 范围（能碰哪些数据源/工具/目录，明确不能碰什么）
- 已知事实（父 agent 已经确认的前提，避免重复劳动）
- 验收标准（什么样算完成）
- 输出 schema（结构化返回，便于父 agent 解析）
- 预算（token、步数、时间、工具调用次数上限）

**子 agent 拿不到什么**：

- 父 agent 的完整对话历史（这既是隔离的意义，也是风险来源）
- 父 agent 的其他子任务结果
- 未显式写进 brief 的隐含约束

**回流什么（result）**：

- 结论（符合 schema）
- 证据引用（来源 URL / 文件路径 / 查询语句 / 行号）
- 置信度与"我没做到的部分"
- 消耗（tokens、steps、耗时）

关键词是**结构化**与**证据引用**。如果允许子 agent 回一段自由文本，父 agent 无法判断可信度，也没法在后续步骤里引用；极端情况下子 agent 编一段"我查了，确实是 X"，父 agent 照单全收——这是最典型的"委派型幻觉"。

## 三、委派契约：brief 的六要素

写成 JSON schema 更利于程序化校验：

```json
{
  "taskId": "t-7f3a",
  "goal": "确认 Acme 2024Q3 云业务营收同比增速",
  "scope": {
    "allow": ["search.web", "fetch.page", "db.read:finance"],
    "deny": ["db.write", "shell.exec"]
  },
  "inputs": [
    {"type": "fact", "text": "Acme 财年与自然年一致"},
    {"type": "file", "path": "reports/acme-2024q3.pdf"}
  ],
  "acceptance": [
    "给出百分比数值与口径（同比/环比）",
    "至少 1 条可访问的一手来源",
    "若多个来源冲突，列出冲突"
  ],
  "outputSchema": {
    "type": "object",
    "required": ["value", "metric", "sources", "confidence", "gaps"],
    "properties": {
      "value": {"type": "number"},
      "metric": {"enum": ["yoy", "qoq"]},
      "sources": {"type": "array", "items": {"type": "string"}},
      "confidence": {"type": "number", "minimum": 0, "maximum": 1},
      "gaps": {"type": "array", "items": {"type": "string"}}
    }
  },
  "budget": {"maxTokens": 30000, "maxSteps": 8, "maxToolCalls": 25, "timeoutSec": 180}
}
```

六要素各自的作用：

1. **goal**：必须可验证。"调研一下竞品"不合格，"给出 3 个竞品的定价与我方对比表"合格。
2. **scope**：权限是隔离的另一半。**能碰什么写在 brief 里，不能碰什么靠工具集与沙箱保证**（只写"请不要写数据库"是没用的）。
3. **inputs**：把父 agent 已确认的事实地格式化传进去。这是"父上下文不传但知识不丢"的关键。
4. **acceptance**：让子 agent 自己判断"做完了没有"，也让父 agent 能判定"要不要重试"。
5. **outputSchema**：强制结构化，避免自由文本回流。
6. **budget**：**没有预算的子 agent 就是 fork bomb**。

## 四、编排模式

| 模式 | 结构 | 适用 | 风险 |
|---|---|---|---|
| 扇出-扇入（map-reduce） | 主拆 N 个子任务并行，等全部/多数返回再综合 | 调研、批量核对、多文档问答 | 需要并发上限；部分失败要能降级 |
| 串行流水线 | 子任务 A → B → C，各自独立上下文 | 长流程（抓取→抽取→校验→成文） | 每段都丢上下文，brief 要传递"契约" |
| 递归委派 | 子 agent 再拆子任务 | 超大任务（一个模块的重构） | 深度必须限制；预算必须递减 |
| 专职代理 | 固定角色（researcher / coder / reviewer） | 需要不同工具集与 prompt 的场景 | 角色边界模糊时互相推诿 |

工程上有一个"该不该委派"的判断：

```
委派净收益 ≈ 省下的主上下文 token × 单价
           + 并行省下的时间 × 时延成本
           - 子任务固定开销（brief 构造 + 子 agent 冷启动 + 结果解析）
           - 信息损失带来的返工概率 × 返工成本
```

对于"3 次工具调用就能答完"的小任务，固定开销常常大于收益，**不委派反而更准更快**。经验阈值：子任务预计需要 ≥5 次工具调用、或预计产生 ≥3k token 的中间结果时，委派才开始划算。

## 五、预算、并发与防放大

这是 subagent 架构里最像"分布式系统"的部分：

1. **深度限制**：`maxDepth = 1` 或 `2`。允许无限递归的理由只有"任务真的需要"，但实践里 3 层以上的委派几乎总是失控。
2. **预算递减**：子预算 ≤ 父剩余预算 / (并发子任务数 + 1)。这样即使所有子任务都跑满，也不会超支。
3. **全局熔断**：整个任务一个总 token 上限、总墙钟上限，超了就返回"部分结果 + 未完成原因"，而不是继续烧。
4. **并发上限**：信号量控制同时活跃的子 agent 数；对模型 provider 的 QPS 限流要**按全局**算，不是按每个 agent 算。
5. **重复任务合并**：同一 `goal + inputs` 的哈希已经在跑，直接复用在途结果（single-flight），否则两个子 agent 会做完全一样的事。
6. **权限最小化**：`scope.deny` 必须在**执行层**生效（工具注册表过滤、沙箱、DB 只读账号），不能只写在 prompt 里。
7. **循环检测**：子 agent 反复调同一工具、或简要重复 goal 且无新证据 → 提前终止。

## 六、Java 实现骨架

```java
public record Budget(int maxTokens, int maxSteps, long deadlineNanos) {
    public Budget slice(int fanOut) {
        int per = Math.max(1, maxTokens / (fanOut + 1));
        return new Budget(per, Math.max(1, maxSteps / (fanOut + 1)), deadlineNanos);
    }
}

public record Brief(String taskId, String role, String goal, Scope scope,
                    List<String> facts, List<String> acceptance,
                    JsonSchema outputSchema, Budget budget) {}

public record SubResult(String taskId, JsonNode output,
                        List<String> sources, int tokensUsed, int steps,
                        boolean complete, String gaps) {}

public interface Subagent {
    String role();
    SubResult run(Brief brief);
}
```

编排器：虚拟线程并发 + 全局限流 + 预算递减 + 部分结果。

```java
@Service
public class Orchestrator {

    private final Map<String, Subagent> registry;
    private final Semaphore globalGate;      // 全局并发
    private final int maxDepth;

    public List<SubResult> fanOut(Brief parent, List<Brief> tasks, int depth) {
        if (depth >= maxDepth) {
            throw new IllegalStateException("delegation depth exceeded");
        }
        Budget childBudget = parent.budget().slice(tasks.size());

        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            List<Future<SubResult>> futures = tasks.stream()
                .map(t -> executor.submit(() -> {
                    globalGate.acquire();
                    try {
                        return registry.get(t.role()).run(rebudget(t, childBudget));
                    } catch (Exception e) {
                        return failed(t, e.getMessage());
                    } finally {
                        globalGate.release();
                    }
                }))
                .toList();

            List<SubResult> results = new ArrayList<>();
            for (Future<SubResult> f : futures) {
                try { results.add(f.get(120, TimeUnit.SECONDS)); }
                catch (TimeoutException te) { results.add(timeout()); }
                catch (Exception e) { results.add(failed(null, e.getMessage())); }
            }
            return results;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return List.of(failed(parent.taskId(), "interrupted"));
        }
    }
}
```

几个实现细节值得单独说：

- **每个子 agent 一个独立的 `ChatClient`（或至少独立的 `ChatMemory`）**，否则 memory 会互相串；
- **子 agent 的中间消息不落主会话存储**，只落"任务日志"（便于审计/回放）；
- **token 计数必须在包装层统一记账**（provider 返回的 usage + 估算），不能用"模型说它用了多少"；
- **结果解析要能容忍 schema 违反**：解析失败 → 重试一次（附上错误）→ 再失败则降级为 `complete=false`，绝不把畸形 JSON 丢给父 agent。

## 七、可观测：把委派变成可分析的树

至少要记录这棵树：

```
trace: task-2026-12-31-001
├─ span root       tokens=42k  steps=12
│  ├─ span delegate:t-7f3a (role=researcher) tokens=9k steps=7  status=ok
│  │  ├─ tool:calls=11 (search 6, fetch 5)
│  │  └─ brief_hash=ab12  result_hash=cd34
│  ├─ span delegate:t-7f3b (role=researcher) tokens=14k steps=8 status=partial
│  └─ span delegate:t-7f3c (role=factchecker) tokens=3k steps=4 status=ok
```

关键指标：委派次数/深度分布、单任务 token P50/P95、子任务失败率、因 brief 缺失导致的返工率、**隔离收益**（"若不委派，主上下文预计多出多少 token"——用子任务中间结果的 token 数估算）、平均墙钟加速比。

一个容易被忽略的缺口：**brief 本身的质量没有指标**。可以做一个小评测：抽取历史子任务，人工标注"该任务的失败是否源于 brief 信息缺失"，把比例作为 brief 模板的改进指标。

## 八、评测：怎么证明"委派没有降低准确率"

最常见的事故不是"变慢"，而是"变傻"——因为信息在 brief 里丢了。要专门测：

1. **隐含约束测试**：构造只在"父对话"里出现、但没写进 brief 的约束（比如"不要用 2023 年前的数据"），看子 agent 是否会违反。若违反，说明 brief 模板缺字段（应该有 `constraints`）。
2. **证据链测试**：要求每个结论必须有来源；统计"无来源结论比例"。
3. **冲突保留测试**：两个来源冲突时，子 agent 是"挑一个"还是"列出冲突"。这是委派场景最容易丢的信息——因为 brief 的输出 schema 如果只有 `value`，冲突就没地方放。
4. **返工率**：父 agent 拿到结果后重新委派同一任务的比例。高返工率 = brief 或子 agent 能力不匹配。
5. **假成功**：子 agent 返回 `complete=true` 但验收标准没满足。做法是把 `acceptance` 交给一个独立的校验器（规则 + 小模型裁判）过一遍。

对比实验至少要三组：全在主 agent 做 / 委派给通用子 agent / 委派给专职子 agent。三组的 token、延迟、准确率、返工率放在一起看，才知道"委派到底值不值"。

## 九、踩坑清单

1. **brief 写成"你去帮我看看"** —— 子 agent 只能看到 brief，看不到你脑子里的上下文；模糊 brief 必然跑偏。
2. **把结果压成一句话回传** —— 细节丢了，父 agent 只能凭印象下结论；**结论 + 证据 + 缺口** 是最小集。
3. **并行写冲突** —— 多个子 agent 同时改同一文件/同一 DB 行；要么串行化写，要么给每个子 agent 分配独立工作区再合并。
4. **共享 memory 对象** —— Spring AI 的 `ChatMemory` 若被多个子 agent 复用，上下文会互相污染，表现为"答着答着串台"。
5. **预算按 agent 算而不是按任务算** —— 5 个并发子 agent 各吃满预算，总账翻 5 倍；必须从父预算切分。
6. **递归深度没限制** —— 一个"帮我全面分析"的 goal 会自我复制；必须有 `maxDepth` 与"同 goal 已在跑则拒绝"。
7. **权限写在 prompt 里** —— 模型可能被 prompt injection 说服；`deny` 必须落到工具注册表与沙箱层。
8. **子 agent 的输出进主上下文当"事实"** —— 必须带 `confidence` 与 `sources`，且父 agent 的 prompt 要明确"未验证的子结论不能当已确认前提"。
9. **委派了但没记 trace** —— 出问题无法回答"它为什么这么答"；span 父子关系是排障的唯一入口。

## 十、面试追问

**Q：Subagent 和多智能体协作的区别？**
A：subagent 是主从结构，子任务有明确边界、返回结构化结果、控制权始终在父；多智能体协作是对等结构，agent 之间要协商、要解决冲突、可能反复移交。前者更像"函数调用（带独立上下文）"，后者更像"团队开会"。

**Q：上下文隔离解决了什么问题，代价是什么？**
A：解决主上下文膨胀导致的成本、遗忘、跑偏。代价是信息损失——子 agent 看不到父对话，隐含约束会丢，因此需要显式 brief、证据回传和专门的隐含约束评测。

**Q：为什么不直接把压缩后的历史传给子 agent？**
A：可以，但要清楚这是"折中"：压缩本身会丢信息且引入漂移。更稳的做法是传结构化 brief（事实 + 约束 + 验收 + schema），而不是传一段"摘要过的聊天记录"。

**Q：怎么防止子 agent 无限递归？**
A：三层：深度上限（1~2）、预算递减（子预算 ≤ 父剩余/并发数）、同 goal 去重 + 全局熔断。三者都在编排器里做，不依赖模型自觉。

**Q：怎么衡量委派的价值？**
A：四个维度：主上下文 token 峰值下降、墙钟加速比、准确率/返工率变化、单位任务成本变化。只看"省了 token"会忽略信息损失带来的返工，得出错误结论。

## 十一、小结

Subagent 的本质是**把"探索"和"决策"分到两个上下文里**：探索的那部分便宜、脏、可以重来；决策的那部分要干净、短、可追溯。这个结构一旦立住，Agent 就能处理"需要读 50 个网页才能回答"的任务，而不会在第 20 页时忘掉用户的问题。

三条工程底线：**brief 要写全（尤其是约束与验收）、结果要结构化带证据、预算与深度必须在编排器里硬约束。**
