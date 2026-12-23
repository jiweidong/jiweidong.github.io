---
title: 【AI Agent】Agent 的时间约束与调度规划深度解析：STN、截止时间与时区夏令时，别让模型心算「周三下午三点前」
date: 2026-12-23 09:20:00
tags:
  - AI
  - Agent
  - 规划
  - 时间约束
  - STN
  - Java
categories:
  - AI Agent
author: 东哥
---

# 【AI Agent】Agent 的时间约束与调度规划深度解析

## 一、先看三个真实翻车

**翻车一：「下周三下午三点前给我一份报告」**
模型算出「下周三 = 12 月 24 日」，但实际上今天是 12 月 23 日周三——它把「下周三」算成了「这周三」。更常见的版本是：跨月、跨年、闰年 2 月 29 日、以及「这个月末最后一个工作日」。

**翻车二：「美东时间周一上午 9 点开会」**
模型给出了 `2026-03-09 09:00 America/New_York`。那天正好是夏令时开始，凌晨 2 点跳到 3 点——`09:00` 本身没问题，但如果约束是「凌晨 2:30 维护窗口」，那个本地时间**根本不存在**。反过来 11 月回拨那天，`01:30` **出现两次**，你的调度器挑哪一个都是「对」的，但业务上可能是错的。

**翻车三：计划本身不可行，但没人发现**
「先等供应商确认（预计 2 天），然后 3 天内发货，周五前必须签收」。模型很顺地排出了顺序，但没人算过：今天周三 + 2 天 = 周五，+3 天发货 = 下周一，**周五签收在数学上不可能**。模型不会主动说「这不可能」，它只会编一个看起来合理的计划。

这三个翻车有一个共同点：**把时间约束当成了自然语言，让 LLM 用「语言直觉」去解一个约束满足问题**。

正确的分工是：

> **LLM 负责抽取约束（把「周三下午三点前」变成结构化的 `deadline`），校验器负责判定可行性，调度器负责排序与排期，LLM 只负责解释结果和向用户澄清。**

这一篇讲的就是「校验器」和「调度器」这两块该怎么做，核心工具是 **STN（Simple Temporal Network，简单时间网络）**。

---

## 二、时间约束的三种形态

在 Agent 场景里，时间约束远比「一个 deadline」复杂，先分类：

| 形态 | 例子 | 数学表示 |
|---|---|---|
| **绝对时间点** | 12 月 24 日 15:00 前 | `t_i ≤ T` |
| **相对时间窗** | 3 个工作日内 / 两小时内 | `t_j - t_i ≤ D`，且带工作日语义 |
| **时间窗（窗口）** | 只能在工作时间 9:00–18:00 执行 | `a ≤ t_i ≤ b` |
| **顺序 + 延迟** | A 完成后至少等 30 分钟才能做 B | `t_B - t_A ≥ 30min` |
| **资源互斥** | 同一个会议室/同一个人不能同时做两件事 | 析取约束（disjunctive） |
| **周期性/日历** | 每周一 10:00 例会 | 日历展开 |

前四种是 **STN 能精确表达的**；第五种（析取）和第六种（日历展开到具体实例）需要额外处理。

先说清一个前提：**所有时间都要转成「绝对时刻」再算**。`LocalDateTime` 不能参与跨时区比较，必须带 `ZoneId` → `Instant`。业务展示时再转回本地时间。

---

## 三、STN：把时间约束变成一个矩阵

### 3.1 定义

STN 由一组**时间点变量** $t_0, t_1, ..., t_n$ 和一组**差分约束**组成：

$$l_{ij} \le t_j - t_i \le u_{ij}$$

其中 $t_0$ 是参考零点（比如「现在」）。任意两个时间点之间的约束，都可以写成这种形式：

- `t_A ≤ deadline` → `t_A - t_0 ≤ deadline - t_0`
- `t_B ≥ t_A + 30min` → `t_A - t_B ≤ -30min`
- `t_B ≤ t_A + 5min` → `t_B - t_A ≤ 5min`
- 窗口 `9:00 ≤ t_C ≤ 18:00` → 两条约束

只要把上下界记在一个矩阵里（**DBM，Difference Bound Matrix**），就可以用 **Floyd-Warshall 做闭包**，得到任意两点之间的最短路径——也就是「最紧的上界」。

### 3.2 关键性质

- 矩阵 `d[i][j]` 表示 `t_j - t_i` 的**上界**；
- `d[i][i] < 0` 说明**存在负环**，即约束矛盾（比如要求 A 在 B 前 1 小时、B 在 A 前 1 小时）；
- 闭包后：`t_j` 的最早时间 = `-d[0][j]`，最晚时间 = `d[j][0]`（当 `t_0 = 0`）。

### 3.3 Java 实现

```java
public final class STN {

    private static final double INF = 1e15;

    private final int n;
    private final double[][] d; // d[i][j] = t_j - t_i 的上界

    public STN(int n) {
        this.n = n;
        this.d = new double[n][n];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                d[i][j] = (i == j) ? 0 : INF;
            }
        }
    }

    /** 约束：min <= t_j - t_i <= max，单位秒 */
    public void add(int i, int j, double min, double max) {
        d[i][j] = Math.min(d[i][j], max);
        d[j][i] = Math.min(d[j][i], -min);
    }

    /** Floyd-Warshall 闭包；返回 false 表示约束矛盾 */
    public boolean close() {
        for (int k = 0; k < n; k++) {
            for (int i = 0; i < n; i++) {
                if (d[i][k] >= INF) continue;
                for (int j = 0; j < n; j++) {
                    double cand = d[i][k] + d[k][j];
                    if (cand < d[i][j]) {
                        d[i][j] = cand;
                    }
                }
            }
        }
        for (int i = 0; i < n; i++) {
            if (d[i][i] < -1e-9) return false;
        }
        return true;
    }

    /** 以 0 为参考时，t_i 的最早/最晚可行时间（相对 t0） */
    public double earliest(int i) { return -d[i][0]; }
    public double latest(int i)   { return d[0][i]; }
    public double slack(int i)    { return latest(i) - earliest(i); }
}
```

### 3.4 一个完整例子

约束：现在 `t0 = 0`；任务 A 最吃 30 分钟；A 完成后至少 10 分钟才能启动 B；B 需要 20 分钟；B 必须在 90 分钟内完成。

```java
STN stn = new STN(4); // 0=现在的参考点, 1=A, 2=B, 3=finish

stn.add(0, 1, 0, 0);        // A 可以立即开始（不早于现在）
stn.add(1, 2, 10, INF);     // B 不早于 A+10min
stn.add(2, 3, 20, 20);      // B 到 finish 恰好 20min（也可以用两个约束）
stn.add(0, 3, 0, 90);       // finish 不晚于 90min

boolean ok = stn.close();
System.out.println("feasible=" + ok
    + ", A.earliest=" + stn.earliest(1)/60 + "min"
    + ", B.earliest=" + stn.earliest(2)/60 + "min"
    + ", finish.slack=" + stn.slack(3)/60 + "min");
```

这段代码能回答三个问题：

1. **可行吗？** `close()` 返回 false 就是矛盾，可以立刻把冲突约束回给 LLM 去修复；
2. **最早什么时候能完成？** `earliest(3)`；
3. **还有多少余量？** `slack(3)`——余量 0 意味着「一环延迟就全盘延迟」，这是重规划的高危信号。

---

## 四、STN 表达不了的：析取与离散

### 4.1 析取约束（「要么 10:00 要么 15:00」）

STN 只能表达**凸**的约束区间，`t ∈ {10:00} ∪ {15:00}` 不是凸的。两种处理方式：

1. **分支枚举**：如果候选时刻只有几个，枚举所有组合，每个分支建一个 STN，取可行解里「成本最低」的。3 个任务 × 每个 2 个候选 = 8 个分支，完全可接受；
2. **上 SMT 求解器**（Z3 的 Java 绑定 `com.microsoft.z3`），把时间写成整数变量 + 布尔选择变量，`Or(...)` 表达析取。适合组合爆炸但约束复杂的场景。

我的经验：**Agent 应用中 90% 的析取约束候选数很少，枚举 + STN 足够**，不必引入 Z3 的依赖与学习成本；只有当「几十个任务各自有多个候选、还要满足资源互斥」时才值得上 SMT。

### 4.2 离散时间槽

业务时间往往不是连续的：会议只能 15 分钟一格，运维窗口只能整点。做法是**先连续求解，再向上取整到槽位，然后重新校验**——注意取整可能破坏「B ≥ A + 10min」这类约束，所以必须回代到 STN 再 `close()` 一次（此时把 `t_i` 固定为取整后的值，即加两条 `t_i - t0 ∈ [v, v]`）。

### 4.3 资源互斥

同一个执行者/会议室/设备不能并行，这本质是「两个任务的时间区间不重叠」。两个任务的互斥是析取（A 在 B 前 或 B 在 A 前），STN 直接表达不了。工程上常用：

- **按优先级排序后串行化**（简单、可预测）；
- **EDF（Earliest Deadline First）** 贪心排（对单资源有最优性保证）；
- **多资源** 就是 RCPSP（资源受限项目调度）问题，NP-hard，生产上用启发式（列表调度 + 优先级规则）即可，别追求最优。

---

## 五、时区与夏令时：Java 工程师最容易栽的地方

### 5.1 三件事必须分开

| 概念 | Java 类型 | 说明 |
|---|---|---|
| 本地时间 | `LocalDateTime` | 没有时区，**不能比较** |
| 带时区时间 | `ZonedDateTime` | 「某个地区的钟表时间」+ 偏移量 |
| 绝对时刻 | `Instant` | 时间线上的点，**才能做算术和比较** |

Agent 里所有计算都应在 `Instant` 上做，只在「解析用户输入」和「展示」时用 `ZonedDateTime`。

### 5.2 不存在的本地时间（夏令时开始）

```java
ZoneId zone = ZoneId.of("America/New_York");
LocalDateTime local = LocalDateTime.of(2026, 3, 8, 2, 30); // 这一天 2:00 直接跳到 3:00

List<ZoneOffset> offsets = zone.getRules().getValidOffsets(local);
// offsets.isEmpty() == true → 这个本地时间不存在
```

正确姿势：**检测到 gap 必须抛错或显式让用户确认**（「这个时间在夏令时切换时不存在，是否改为 3:30？」），绝不能静默 `atZone` 悄悄挪到别的时间。

### 5.3 出现两次的本地时间（夏令时结束）

```java
LocalDateTime local = LocalDateTime.of(2026, 11, 1, 1, 30);
List<ZoneOffset> offsets = zone.getRules().getValidOffsets(local);
// size == 2，分别是 -04:00 和 -05:00
```

`atZone()` 默认取**较早**的偏移（夏令时那一次），但用户说的「凌晨 1:30」到底是哪一次？必须显式消歧。做法：在数据结构里存 `Instant` 而不是本地时间；如果只有本地时间，把两个候选都保留，让 LLM 提问或按业务规则选。

### 5.4 「本周」「下周」的歧义

- 一周从周几开始？中国习惯周一，美国习惯周日；
- 「下周三」在英文里可能是 `next Wednesday`（下周）或 `this Wednesday`（本周三）；
- 跨周/跨月/跨年的边界。

做法：**不要让模型自己算**。给模型注入「当前时间 + 时区 + 一周起始日」，并要求它输出**结构化的相对表达式**（如 `{"unit":"WEEK","offset":1,"weekday":"WEDNESDAY","time":"15:00"}`），由 Java 用 `LocalDate` + `TemporalAdjusters` 解析。这样算错的概率从「模型心情」变成「代码逻辑」，可以写单测覆盖。

---

## 六、工作日与业务日历

「三个工作日内」「T+2」「每月最后一个工作日」这些是**业务日历**，不是简单的加天数。

```java
public interface BusinessCalendar {
    /** 从 from 开始，顺延 n 个工作日（from 本身是否为工作日不影响，含/不含由参数控制） */
    LocalDate plusBusinessDays(LocalDate from, int n);
    /** 该日是否工作日（排除周末 + 法定假日 + 公司特殊休息日） */
    boolean isBusinessDay(LocalDate date);
    /** 取某天的工作时段 */
    List<LocalTimeInterval> workingHours(LocalDate date);
}
```

实现要点：

- **节假日要按地区/租户配置**：中国法定假日每年公布，还有调休（周末上班）；
- **调休**意味着「周末可能是工作日、工作日可能是假日」，所以判定表必须是「日期 → 是否工作日 + 工作时段」，不能用 `DayOfWeek` 硬编码；
- **工作日顺延必须处理「顺延跨年」**，别用 `plusDays(3*2)` 这种估算；
- 数据库里存**日历表**（`calendar(date, is_workday, work_start, work_end, zone)`）比硬编码更灵活，Java 侧做内存缓存 + 每日刷新。

---

## 七、截止时间与不确定性：计划要留 slack

工具执行时间是不确定的，计划的「估算时长」应该用 **P95** 而不是均值，并且要显式留出 slack：

```
free_slack(节点) = deadline - earliest_finish(节点)
```

三类处理：

1. **slack ≈ 0**：路径上没有余量，任何一步慢一点就 miss，必须给出风险提示，或把可并行的任务提前；
2. **slack 为负**：不可行，要么砍需求（缩小范围），要么延长 deadline，要么换更快路径（跳过某个可选步骤）；
3. **slack 充足**：正常执行，观察 drift。

### 重规划触发条件

| 触发 | 判定 | 动作 |
|---|---|---|
| 工具超时 | 实际耗时 > P95 × 1.5 | 重排后续节点，必要时降级 |
| 关键路径延迟 | 累计 drift > slack | 触发 replan |
| 新约束 | 用户追加「必须 5 点前」 | 重新 `close()` 判定可行性 |
| 外部依赖变化 | 供应商回复「要 3 天」 | 更新 duration，重算 STN |
| 计划失效 | 完成节点 < 50% 但时间过半 | 放弃原计划，走降级出口 |

### 重规划别丢状态

`replan` 时必须保留：
- 已完成节点的结果（幂等键已固化）；
- 当前时刻的 `t0`（重新以「现在」为参考点，已过时间要扣减）；
- 历史约束（用户说过的「不能早于周五」不能因为重规划就丢）。

---

## 八、长等待：别用 `Thread.sleep`

Agent 的「明天再提醒」「等 2 小时看结果」不能靠线程 sleep：

- 进程重启即丢失；
- 占着线程/虚拟线程，浪费资源；
- 无法取消、无法提前唤醒。

正确做法：

- **短期（秒~分钟级）**：用调度线程池 + 持久化记录，重启后扫描恢复；
- **长期（小时~天级）**：Quartz 持久化 Job 或 Temporal 的 durable timer，或直接写 `scheduled_task` 表 + 定时扫描（`WHERE next_run_at <= now() AND status='PENDING'`，`FOR UPDATE SKIP LOCKED`）；
- **等待期间 Agent 状态**：存 checkpoint（计划、已执行节点、上下文摘要），恢复时按「以现在为 t0 重算 STN」继续。

---

## 九、评测：时间约束的四个指标

| 指标 | 定义 | 目标 |
|---|---|---|
| **时间约束可满足率** | 有解的计划 / 总能产出计划 | 高（说明抽取没丢约束） |
| **截止时间命中率** | 实际完成 ≤ deadline 的比例 | 高（说明估算和 slack 合理） |
| **重规划次数/任务** | 平均 replan 次数 | 低（说明估算准） |
| **时间约束抽取准确率** | 抽取的约束与人工标注一致的比例 | 高（说明 prompt 和 schema 好） |

测试集要专门造「陷阱样本」：

- 跨年/跨月/闰年；
- 夏令时 gap 与 overlap；
- 调休日（周末上班）；
- 「下周三」这种歧义表达；
- 不可行计划（应该被系统判死，而不是让模型编）。

---

## 十、面试追问

**Q1：为什么不用 LLM 直接算时间？**
LLM 做的是模式匹配，不是算术。日期加减、跨月天数、时区偏移、夏令时转换、工作日顺延，这些都有精确算法，交给代码即可。LLM 应该做的是**把自然语言变成结构化约束**，以及**把结果解释给用户**。

**Q2：STN 和 cron/Quartz 的区别？**
cron/Quartz 解决「**什么时候触发**」；STN 解决「**一组互相依赖的任务能不能在约束内排完**」。一个 Agent 的计划可以有几十个节点、带相对延迟和窗口约束，cron 表达不了；反过来 STN 也不负责定时触发的持久化——两者是配合关系。

**Q3：`Instant` 和 `LocalDateTime` 什么时候用哪个？**
存储、比较、算术一律用 `Instant`（或带时区的 `ZonedDateTime` 转 `Instant`）；`LocalDateTime` 只用于「用户本地钟表时间」的输入输出，因为它没有时区，一旦拿来比较就会在跨时区/夏令时上出错。

**Q4：如果约束矛盾了，怎么让 Agent 自动修复？**
`STN.close()` 返回 false 时，用采样/消去法定位「最小冲突集」（逐个移除约束，看哪些移除后可行），把冲突的约束 ID 返回给模型，让它选择「放宽哪个约束」或向用户澄清。比直接说「不可行」有用得多。

---

## 十一、小结

- **分工**：LLM 抽取，STN 判定，调度器排序，LLM 解释；**别让模型心算时间**；
- **STN**：差分约束 + Floyd 闭包，一个矩阵解决「可行吗、最早何时、余量多少」；
- **时区/夏令时**：用 `Instant` 算，用 `ZoneRules` 检测 gap/overlap，绝不静默吞掉；
- **业务日历**：工作日 ≠ 加天数，调休必须用日历表；
- **计划要有 slack**：用 P95 估时，drift 超 slack 就重规划；
- **长等待要持久化**：checkpoint + durable timer，别 sleep。
