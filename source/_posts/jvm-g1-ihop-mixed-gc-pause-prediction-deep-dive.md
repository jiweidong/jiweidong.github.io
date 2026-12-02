---
title: 【JVM 底层】G1 自适应 IHOP、混合回收与停顿预测模型深度解析：一次 Mixed GC 到底怎么被"算"出来
date: 2026-12-02 08:10:00
tags:
  - Java
  - JVM
  - G1
  - GC 调优
  - 性能调优
categories:
  - JVM 底层
author: 东哥
---

# 【JVM 底层】G1 自适应 IHOP、混合回收与停顿预测模型深度解析

## 面试官：G1 什么时候开始并发标记？Mixed GC 回收哪些 Region？

大多数人能答出"堆占用超过 IHOP 就触发"和"回收老年代 Region"，但再往下问三层就卡住了：

- IHOP 的默认值 45% 是相对谁的 45%？
- 自适应 IHOP 到底在"自适应"什么？它凭什么敢把阈值调高或调低？
- Mixed GC 一次回收几个老年代 Region？谁决定收哪几个？
- `MaxGCPauseMillis=200` 是怎么变成"这次 Young 区开几个 Region"的？

这四个问题其实共用一套底层机制：**G1 的成本模型与预测器（G1Analytics + G1Predictions）**。这篇文章把这条链路从"标记启动时机"一路讲到"停顿预测"，并给出可复现的日志与调优路径。

> 与站内既有文章的分工：`java-gc-g1-zgc-shenandoah-deep-dive` 讲三种收集器的横向对比与选型；`jvm-g1-humongous-object-allocation-deep-dive` 专讲大对象与 TLAB/PLAB；`jvm-gc-log-analysis-deep-dive` 讲日志怎么读。本文只钻 G1 的**自适应决策内部**。

---

## 一、G1 的一年：从 Young-only 到 Space Reclamation

G1 的运行不是"Young GC 一直跑，偶尔 Full GC"，而是一个循环：

```
Young-only 阶段
  ├─ Young GC（默认目标 200ms）
  └─ 堆占用达到 IHOP → 触发 Concurrent Start（Initial Mark，搭车一次 Young GC）
        ↓
Space Reclamation 阶段
  ├─ Concurrent Mark（并发标记，和业务线程一起跑）
  ├─ Remark（STW，处理 SATB 缓冲）
  ├─ Cleanup（STW，统计各 Region 存活、重置 RSet）
  └─ Mixed GC × N（每次 = 全部 Young Region + 若干老年代 Region）
        ↓
  垃圾比例低于阈值 → 回到 Young-only
```

两个阶段的分界线就是 **IHOP（Initiating Heap Occupancy Percent）**。

注意一个容易答错的点：**IHOP 的百分比是相对"整堆容量"**，不是相对"当前已用"，也不是相对老年代容量。`InitiatingHeapOccupancyPercent=45` 意味着整堆用到 45% 就开始标记。

---

## 二、为什么需要"自适应"：固定 IHOP 的两个死法

固定阈值在两种负载下都会翻车。

### 2.1 阈值太高：标记来不及，退化成 Full GC

并发标记需要时间（记为 `marking_length`）。这段时间里业务还在分配对象（速率记为 `allocation_rate`）。

如果：

```
剩余空间 < allocation_rate × marking_length
```

那么标记还没跑完，堆就满了。G1 只有两个选择：

1. **中止并发标记**（日志里的 `concurrent-mark-abort`），然后 Full GC；
2. 硬着头皮继续，最后 `to-space exhausted`。

两种都是灾难。

### 2.2 阈值太低：标记过于频繁，白烧 CPU

每次并发标记都要遍历对象图、处理 SATB、更新 RSet。标记太频繁，吞吐直接掉，而且 Mixed GC 会反复回收那些"其实没多少垃圾"的老年代 Region。

### 2.3 结论

正确的 IHOP 不是一个常数，而是**关于当前分配速率和标记耗时的函数**：

```
safe_threshold ≈ heap_capacity − allocation_rate × marking_length − reserve
```

分配快、标记慢 → 阈值要低（早点开始）；分配慢、标记快 → 阈值可以高（省 CPU）。

这就是自适应 IHOP 的全部动机。

---

## 三、自适应 IHOP 的算法拆解

### 3.1 三个关键参数

| 参数 | 默认值 | 作用 |
|---|---|---|
| `G1UseAdaptiveIHOP` | true（JDK 10+） | 开关 |
| `G1AdaptiveIHOPNumInitialSamples` | 3 | 前 N 次用固定 45%，攒够样本再自适应 |
| `InitiatingHeapOccupancyPercent` | 45 | 初始值 / 关闭自适应时的固定值 |

### 3.2 内部记账：G1IHOPControl

JDK 内部由 `G1IHOPControl`（自适应版本是 `G1AdaptiveIHOPControl`）维护三类观测值：

1. **`last_allocation_time_s`**：上一次标记周期持续时间；
2. **`last_marking_length_s`**：上一次并发标记耗时；
3. **`last_unrestrained_young_length`**：如果没有停顿目标限制，Young 区"想"开多大（字节）。

核心方法 `get_conc_mark_start_threshold()` 的逻辑可以简化为：

```java
// 伪代码，对应 G1AdaptiveIHOPControl::get_conc_mark_start_threshold
long threshold() {
    if (samples < initialSamples) {
        return (long) (heapCapacity * initIhopPercent / 100.0);   // 前 3 次：45%
    }
    double allocRate = lastAllocationTime > 0
            ? (double) allocatedDuringCycle / lastAllocationTime : 0;   // B/s
    double predictedMarkTime = predictMarkingLength();                  // 秒，带方差上界
    long predictedAllocDuringMark = (long) (allocRate * predictedMarkTime);
    long target = heapCapacity - predictedAllocDuringMark - reserve();
    return clamp(target, minThreshold, maxThreshold);
}
```

三个细节值得注意：

- **`predictMarkingLength()` 不是平均值**，而是"平均值 + 置信区间"，见下一节；
- **reserve 不是 `G1ReservePercent`**，而是"至少要留出一次 Young GC 的空间"，避免标记还没开始就先 Evacuation Failure；
- **阈值有上下钳制**：不会低于当前已用堆，也不会高于 `heapCapacity - youngLength`，否则永远不会触发。

### 3.3 预测器：G1Predictions

G1 的所有"预测"都走同一个组件：

```java
// hotspot/src/share/vm/gc/g1/g1Predictions.hpp（简化）
class G1Predictions {
  const double _sigma;          // 由 G1ConfidencePercent 换算，默认 50% → 约 0.5
  TruncatedSeq _predictor;      // 衰减序列，decay = 0.9

  double predict_zero() { return _predictor.predict_next(); }

  double predict_in_unit_interval() {
    return clamp(_predictor.predict_next() + _sigma * _predictor.sd(), 0.0, 1.0);
  }

  double predict_size(double val) { return val * predict_in_unit_interval(); }
};
```

关键点：

- **`TruncatedSeq` 是衰减序列**，decay 0.9 意味着"最近一次样本权重 1，上一次 0.9，再上一次 0.81……"。这让 G1 对负载变化有记忆但不过度迟钝。
- **`_sigma * sd()` 是在均值上加标准差**，即"按悲观情况估计"。`G1ConfidencePercent=50` 对应 `sigma≈0.5`，等价于大约 68% 置信上界。调高它 → 预测更保守 → 阈值更低 → 标记更早。
- 预测的对象是**单位区间的比例**（`predict_in_unit_interval`），再乘上具体量纲（region 数、字节数）。所以同一个预测器能同时服务"该开几个 Young Region"和"这次复制要多久"。

### 3.4 日志怎么验证

```bash
-Xlog:gc,gc+ihop=debug,gc+ergo*=trace,gc+marking=debug:file=/var/log/gc.log:time,uptime,level,tags
```

开启后会看到类似（字段含义见注释）：

```
[info][gc,ihop] GC(42) Basic information (value update)
[debug][gc,ihop] GC(42) Last unconstrained young length: 412 ms, ...
[debug][gc,ihop] GC(42) Predicted allocation during marking: 731M
[debug][gc,ihop] GC(42) Actual allocation during marking: 688M
[debug][gc,ihop] GC(42) Marking duration: 214ms, predicted: 236ms
[debug][gc,ihop] GC(42) Threshold: 2.1G (heap 4.0G)      // 53%
```

对照着看：

- `predicted` 与 `actual` 差距持续扩大 → 负载在漂移，或 `G1ConfidencePercent` 设得太乐观；
- `Threshold` 突然掉到很低 → 分配速率飙升，这时候往往紧跟一次 Mixed GC 风暴；
- `Last unconstrained young length` 远大于实际 Young 区 → 说明 `MaxGCPauseMillis` 在强压 Young 区大小，可能是停顿目标过紧。

---

## 四、Mixed GC：回收哪几个老年代 Region

标记结束后进入 Cleanup，G1 得到一张"每个 Region 有多少存活字节"的表。接下来是选择问题。

### 4.1 候选资格：三条硬门槛

一个老年代 Region 能被选入 Collection Set（CSet），必须同时满足：

1. **存活率低于 `G1MixedGCLiveThresholdPercent`（默认 85%）**：存活对象太多，复制成本高于收益，不如留着；
2. **不是 Humongous 且无法整体回收**：Humongous Region 只有在**全部**对象死亡时才能直接回收，否则不动；
3. **在 `_collectionSetChooser` 中有正收益**：按 `garbage_bytes / region_size` 排序，垃圾比例高的优先。

### 4.2 每次收多少：三个"闸门"

| 参数 | 默认 | 语义 |
|---|---|---|
| `G1MixedGCCountTarget` | 8 | 把这批老年代 Region 摊到最多 8 次 Mixed GC 里 |
| `G1OldCSetRegionThresholdPercent` | 10 | 单次 Mixed GC 最多收堆容量 10% 的老年代 Region |
| `G1HeapWastePercent` | 5 | 可回收垃圾低于堆 5% 就停止混合回收 |

三者是"与"关系。举例：4G 堆，候选老年代 Region 共 600 个（每 Region 2MB 时 600 × 2MB = 1.2G）：

- 按 `G1MixedGCCountTarget=8` → 平均每次 75 个；
- 按 `G1OldCSetRegionThresholdPercent=10` → 单次上限 4G×10%/2MB = 200 个；
- 实际取小者：**每次约 75 个**，共 8 次左右。

如果中途垃圾比例降到 5% 以下，剩下的候选直接放弃——这就是日志里 `Mixed GC` 次数少于 8 的原因。

### 4.3 回收顺序为什么是"垃圾优先"

`G1CollectionSetChooser` 不是按地址顺序扫，而是按**垃圾密度**排序。原因很直接：G1 是复制式回收，成本 ≈ 存活字节数，收益 ≈ 垃圾字节数。单位成本收益最高的 Region 先收，才能在有限停顿预算里最大化释放空间。

这也解释了一个常见现象：**老年代占用长期停在 70% 不降**。不是泄漏，而是剩下 30% 的 Region 存活率都高于 85%，G1 认为"收了不划算"。

> 判断泄漏还是"正常不高回收"的方法：看 `gc+heap=info` 里 after-GC 的 old 区占用是否随时间单调上升。稳定在一个平台期就不是泄漏。

---

## 五、停顿预测：`MaxGCPauseMillis` 怎么变成 Region 数

`-XX:MaxGCPauseMillis=200` 不是"保证 200ms 内完成"，而是"**尽量让 95% 的停顿不超过 200ms**"。它是目标，不是契约。

### 5.1 成本模型

一次 Young GC 的成本由三部分组成：

```
pause ≈ fixed_cost
      + Σ(young_region_copy_cost)      // 每个 Young Region 的复制成本
      + Σ(old_region_copy_cost)        // Mixed GC 才有
      + other_cost                     // RSet 扫描、根扫描、卡片处理
```

G1 用 `G1Analytics` 分别预测：

| 方法 | 预测对象 | 样本来源 |
|---|---|---|
| `predict_young_region_other_cost` | 单个 Young Region 的固定开销 | 历史 Young GC |
| `predict_region_copy_cost` | 单 Region 复制耗时（按存活字节） | 历史复制数据 |
| `predict_old_region_other_cost` | 老年代 Region 的额外开销（RSet） | 历史 Mixed GC |
| `predict_young_other_cost` | 与 Region 数无关的固定开销 | 历史 |

### 5.2 决策流程（简化）

```java
// G1Policy::calculate_young_list_target_length() 的简化版
int targetYoungLength() {
    double pauseGoal = maxGcPauseMillis;                       // 200ms
    double fixed = analytics.predictYoungOtherCost();
    double perRegion = analytics.predictYoungRegionOtherCost()
                     + analytics.predictRegionCopyCost(avgSurvivingBytes);
    int byPause = (int) Math.floor((pauseGoal - fixed) / perRegion);

    byPause = clamp(byPause,
                    minDesiredYoungLength(),                   // G1NewSizePercent=5%
                    maxDesiredYoungLength());                  // G1MaxNewSizePercent=60%
    return byPause;
}
```

三个直接推论：

1. **存活率上升 → 每次开的 Young Region 变少 → Young GC 更频繁**。这不是 bug，是成本模型在自保。
2. **`MaxGCPauseMillis` 设得过小（比如 20ms）→ Young 区被压到最小 → GC 频率暴涨 → 吞吐崩**。G1 的官方建议是不小于 100ms。
3. **固定开销占比高时，再压 Region 数也没用**。这时要看 RSet/根扫描，而不是继续调 `MaxGCPauseMillis`。

### 5.3 预测失准的后果：Evacuation Failure

如果实际存活字节远超预测（比如突然一个大对象图被引用），复制时 to-space 不够：

```
[info][gc] GC(88) To-space exhausted
[info][gc] GC(88) Pause Young (Mixed) (G1 Evacuation Pause) 1987M->1902M(2048M) 512.3ms
```

`To-space exhausted` 的代价是：这次 GC 没释放多少空间，且大概率紧跟 Full GC（JDK 10+ 是并行 Full GC，但仍然慢）。

缓解手段：

- 提高 `G1ReservePercent`（默认 10，最多 50）；
- 降低 `G1MixedGCLiveThresholdPercent`（少收高存活 Region）；
- 排查"突然的大对象/大集合"——这类问题靠调参解决不了。

---

## 六、一个可复现的调优案例

**现象**：4C8G 容器，`-Xmx4g`，G1，每天 10:00 和 16:00 各出现一次 800ms+ 停顿，日志显示 `Pause Young (Mixed)` 且 `To-space exhausted`。

**排查步骤**：

```bash
# 1. 确认是否 Full GC 前兆
grep -c "To-space exhausted" gc.log
grep "Pause Full" gc.log | tail -5

# 2. 看 IHOP 阈值是否被压得过低
grep "gc,ihop" gc.log | tail -20

# 3. 看老年代存活率分布（Cleanup 阶段）
grep "gc,phases" gc.log | grep -i cleanup | tail -10
```

**日志给出的答案**：

- 阈值被自适应压到 38%，标记启动太频繁；
- 每次 Mixed GC 候选 Region 存活率普遍在 70%~80%，接近 85% 阈值；
- 单次 Mixed 收 90+ 个 Region，实际存活字节远超预测。

**根因**：业务在整点做批量预热，把大量长期存活对象灌进老年代，存活率高但垃圾也多，恰好卡在阈值边缘。

**处理**：

```bash
-XX:G1MixedGCLiveThresholdPercent=75      # 降低门槛，少收高存活 Region
-XX:G1MixedGCCountTarget=12               # 摊薄到更多次
-XX:G1OldCSetRegionThresholdPercent=6     # 单次上限收紧
-XX:G1ReservePercent=15                   # 留更多 to-space
-XX:MaxGCPauseMillis=250                  # 略微放宽目标
```

同时把整点预热改成带 jitter 的滚动预热。

**结果**：Mixed GC 单次停顿从 800ms 降到 180~240ms，`To-space exhausted` 归零，Young GC 频率上升约 15%，整体吞吐基本不变。

> 关键认知：**G1 调优不是"把参数调大"，而是让成本模型的输入更真实。** 存活率、Region 数、复制成本三者任一失准，调参都是碰运气。

---

## 七、七个容易踩的坑

1. **把 `InitiatingHeapOccupancyPercent` 当万能旋钮。** 自适应开启时它只是初始值，改它影响很小。真要干预，应该理解 `G1ConfidencePercent` 与分配速率。
2. **`MaxGCPauseMillis` 设 50ms。** G1 会疯狂缩小 Young 区，GC 次数翻几倍，吞吐掉 20% 以上，而 P99 未必改善（因为固定成本压不下去）。
3. **以为 `G1HeapWastePercent=0` 能"收干净"。** 会导致混合回收无休止，CPU 全花在复制少量垃圾上。
4. **忽略 Humongous。** 单个对象 ≥ Region 一半就进 Humongous，连续 Region 分配，容易造成碎片与提前触发标记。
5. **在 JDK 8 上调 G1。** JDK 8 的 G1 有并发标记中止、Full GC 单线程等已知问题，生产建议至少 JDK 17。
6. **只看 GC 日志不看分配速率。** `-Xlog:gc+heap=info` 的 before/after 差值才是真实分配速率，也是 IHOP 预测的输入。
7. **把 "Mixed GC 次数少" 当故障。** 那通常是 `G1HeapWastePercent` 正常生效，说明没有值得回收的 Region。

---

## 八、面试高频追问

**Q1：IHOP 达到 45% 时，具体发生了什么？**
触发一次 Concurrent Start：G1 在下一次 Young GC 上"搭车"做 Initial Mark（STW，但很短），随后启动并发标记线程，与业务线程并行遍历对象图，使用 SATB 写屏障记录引用变更。

**Q2：自适应 IHOP 的输入是什么？**
上一次标记周期的分配量、标记耗时、以及"不受停顿目标约束时 Young 区的理想大小"。输出是一个新的堆占用阈值，公式本质是 `heap − allocRate × markTime − reserve`。

**Q3：为什么 G1 要在预测里加标准差？**
因为停顿预测的误差代价不对称：低估会导致 `To-space exhausted` 与 Full GC，高估只是少开几个 Region、多几次 Young GC。加 `sigma × sd` 是"宁可保守"的工程选择。

**Q4：Mixed GC 会不会回收 Young 区？**
会，而且每次都回收**全部** Young Region。Mixed 的"混合"指的是"Young + 部分 Old"，不是"只收 Old"。

**Q5：`G1MixedGCCountTarget` 和 `G1OldCSetRegionThresholdPercent` 冲突时谁生效？**
取更严格的那个。前者控制"分摊次数"，后者控制"单次上限"，最终 CSet 大小是两者约束的交集，再被 `G1HeapWastePercent` 提前终止。

**Q6：什么情况下 G1 会退化成 Full GC？**
四种典型：并发标记中止（分配太快）、Evacuation Failure / to-space exhausted、Humongous 分配失败、以及显式 `System.gc()`（未禁用时）。日志里分别对应 `concurrent-mark-abort`、`To-space exhausted`、`Evacuation Failure`。

**Q7：ZGC 会不会取代 G1？**
短期不会。G1 在吞吐与内存开销上仍占优，且能通过停顿预测做"可控退化"；ZGC 胜在极低停顿，但吞吐与内存占用代价更高。选择依据是"P99 是否被 GC 支配"，而不是"谁更新"。

---

## 总结

把 G1 的决策链压缩成一张图：

```
分配速率 + 标记耗时
      ↓（G1AdaptiveIHOPControl）
   IHOP 阈值  →  触发并发标记
      ↓
  Cleanup 得到每 Region 存活率
      ↓（G1CollectionSetChooser，垃圾优先）
  候选老年代 Region
      ↓（CountTarget / OldCSetThresholdPercent / HeapWastePercent）
  本次 CSet
      ↓（G1Analytics + G1Predictions，成本模型）
  实际停顿 ≈ 固定成本 + Σ 复制成本
      ↓
  反馈进 TruncatedSeq，影响下一次预测
```

理解这条闭环之后，参数就不再是"玄学数字"，而是这条链上不同位置的旋钮：**改 IHOP 相关参数是在改"何时开始"，改 CSet 参数是在改"收多少"，改停顿目标是在改"每次开多大"**。三者互相牵制，任何单点调优都必须回到"存活率与分配速率"这两个真实输入上验证。
