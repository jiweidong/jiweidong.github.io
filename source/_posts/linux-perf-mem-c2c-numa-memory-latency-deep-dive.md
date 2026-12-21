---
title: 【性能调优】perf mem 与 perf c2c 深度实战：访存延迟、NUMA 远程内存与伪共享的硬件级归因
date: 2026-12-21 08:10:00
tags:
  - Linux
  - perf
  - NUMA
  - 伪共享
  - JVM
  - 性能优化
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】perf mem 与 perf c2c 深度实战

## 面试官：CPU 利用率不高、GC 也正常，但吞吐上不去，你怎么证明瓶颈在内存访问？

"缓存未命中"四个字谁都会说，但面试官接着问：**你怎么知道是哪一行代码、哪个变量、在 L1/L2/L3/DRAM/远程 NUMA 的哪一层慢？** 这时候光靠 `perf top` 看热点函数不够——热点函数可能是无辜的，它只是执行了那条访问内存的指令。

`perf mem` 和 `perf c2c` 就是干这件事的：

- `perf mem`：基于 PEBS/IBS 的访存采样，告诉你**每次访问落在哪一级缓存、延迟多高、哪个符号**；
- `perf c2c`：专门抓**缓存行在核间来回传递**（HITM），是伪共享与争用的硬件级证据。

这篇讲清楚两者的原理、命令、Java 场景的坑，以及怎么把采样结果翻译成优化动作。

---

## 一、perf mem：把"慢"拆成访存层级

### 1.1 原理：PEBS 记录的 data source

普通 `perf record` 采的是指令指针（IP）和调用栈；`perf mem` 在此基础上让硬件额外记录**这次访存的数据来源**：

```
指令: mov 0x10(%rax), %rbx
      ↓
PEBS 记录: 虚拟地址、数据源（L1/L2/L3/DRAM/Remote）、TLB 状态、是否锁操作
      ↓
perf 把它和 /proc/<pid>/maps、符号表关联 → 归因到代码行/变量
```

Intel 用 PEBS 的 `MEM_INST_RETIRED` 系列事件，AMD 用 IBS，ARM 用 SPE。**云主机、部分虚拟化环境、ARM 上可能不支持 `perf mem`**，先用一个小命令验证：

```bash
perf mem record -t load -- true && echo ok
```

（报 `failed to open` 或 `not supported` 就说明当前环境没有硬件采样能力。）

### 1.2 最常用的三条命令

```bash
# 1. 采样整个机器 10 秒的 load 访问
perf mem record -a -t load -- sleep 10

# 2. 只看某个 Java 进程
perf mem record -p <pid> -t load -- sleep 10

# 3. 看报告（默认按权重/层级排序）
perf mem report --stdio
perf mem report --stdio -s mem,sym | head -40
```

关键选项：

| 选项 | 含义 | 备注 |
|---|---|---|
| `-t load` / `-t store` | 采加载或存储 | 伪共享往往是 store 引发，两个都要看 |
| `--ldlat <n>` | 只记录延迟超过 n 周期的 load | 过滤掉 L1 命中，突出慢访问 |
| `--phys-data` | 记录物理地址 | 分析物理页分布、NUMA 时用 |
| `--data-page-size` | 记录页大小 | 配合 THP 分析 |
| `-a` | 全系统 | 容器里注意权限 |

### 1.3 报告怎么读

`perf mem report` 的关键维度（默认排序键大致是 `local_weight,mem,sym,...`）：

| 字段 | 含义 | 怎么用 |
|---|---|---|
| `mem` / `mem_lvl` | 命中层级：L1/L2/L3/RAM/Remote | 大量 `RAM` 或 `Remote` 说明内存墙 |
| `local_weight` | 本地访问权重（延迟近似） | 排序看最贵的热点 |
| `mem_remote` | 是否跨 NUMA 节点 | 跨节点比例高 → 查绑核/首次触碰 |
| `mem_dtlb` | 数据 TLB 是否命中 | TLB miss 高 → 大页/页表问题 |
| `mem_snoop` | 缓存一致性状态 | HITM 多 → 缓存行争用（配合 c2c） |
| `sym` / `dso` | 符号与模块 | 落到具体方法/库 |

一个典型的输出形态：

```
Samples  Memory access  Symbol
  42.3%  RAM hit        com.example.OrderService::calc
  18.1%  L3 hit         com.example.Cache::get
   9.7%  Remote RAM     com.example.ShardRouter::route
```

**注意：`Samples` 是采样条数，不是耗时占比。** 想估延迟，要结合 `local_weight` 和采样频率；不要直接拿百分比当 CPU 占比。

---

## 二、Java 进程的三个额外坑

### 坑 1：JIT 代码没有符号

解释执行/JIT 编译后的代码不在 ELF 符号表里，`perf` 看到的是 `[unknown]`。JVM 会把 JIT 代码写进 `/tmp/perf-<pid>.map`，但需要：

1. 进程有权限写 `/tmp`（容器里 `/tmp` 只读会失败）；
2. 采样时 map 已生成（短命进程用 `-XX:+DumpPerfMapAtExit` 在退出时落盘）；
3. 打开 `-XX:+PreserveFramePointer`（栈展开更准）和 `-XX:+DebugNonSafepoints`（采样点更准）。

推荐启动参数：

```bash
java -XX:+PreserveFramePointer -XX:+DebugNonSafepoints \
     -XX:+DumpPerfMapAtExit \
     -jar app.jar
```

### 坑 2：内联让热点"消失"

C2 内联后，`getPrice()` 可能被塞进 `calc()`，perf 只能看到外层方法。想定位到具体访问，可临时用 `-XX:CompileCommand=dontinline,com.example.Foo::getPrice` 关掉内联再采，采完记得去掉（会影响性能）。

### 坑 3：采样偏差（skid）

PEBS 是"精确事件"但仍有 skid；`perf mem` 的栈可能偏移 1~2 条指令。看热点时要结合源代码/字节码，不要死抠指令地址。

---

## 三、perf c2c：伪共享的硬件证据

### 3.1 什么是 HITM

两个核各持有一份缓存行副本，其中一个核要写，必须先拿到独占权：发 RFO（Read For Ownership），另一个核把"已修改"的行送过来（cache-to-cache transfer）。如果这行**本来是两个线程各自写的不同变量，却被放在同一 64 字节缓存行里**，就发生伪共享：两个线程互相把对方的行打回内存，性能断崖式下降。

`perf c2c` 通过采样 load/store 的 HITM 状态来定位这类行：

```bash
perf c2c record -a -- sleep 10
perf c2c report --stdio
```

报告分几块看：

| 报告块 | 看什么 |
|---|---|
| Shared Cache Line Distribution | 哪条缓存行被多核争用、HITM 次数、涉及的 CPU |
| Symbol | 争用落在哪个函数 |
| Offset | 落在缓存行的第几个字节 |
| Cortex/source | 数据地址对应哪个变量（需调试信息） |

### 3.2 Java 里的经典复现

```java
public final class Counter {
    volatile long a;
    volatile long b;   // 与 a 在同一缓存行（相邻 8 字节）
}

public void run() {
    Counter c = new Counter();
    Thread t1 = new Thread(() -> { for (long i = 0; i < 100_000_000L; i++) c.a = i; });
    Thread t2 = new Thread(() -> { for (long i = 0; i < 100_000_000L; i++) c.b = i; });
    t1.start(); t2.start();
}
```

用 `perf c2c` 跑，能看到 `Counter.a` / `Counter.b` 落在同一行的 HITM；把字段用 7 个 `long` 填充隔开（或者用 `@Contended`，需要 `-XX:-RestrictContended`），HITM 消失，耗时明显下降。这个实验配合既有的《伪共享与缓存行填充》篇一起看效果最好。

### 3.3 c2c 的适用边界

- 需要 Intel 平台与 PEBS；AMD/ARM 上常常不可用；
- 对**锁竞争**、**原子变量**也很敏感，不全是伪共享，要结合代码看；
- 采样开销比普通 perf record 高，生产上短时间采（10~30s），别长期挂；
- 容器内需要 `CAP_PERFMON` 或放宽 `perf_event_paranoid`。

---

## 四、NUMA：perf mem 最有价值的场景

在双路/多路服务器上，跨 NUMA 节点访问内存的延迟可能是本地访问的 1.5~2 倍。`perf mem` 能直接把 `Remote RAM` 的比例打出来。

典型的三个原因：

1. **线程和内存不在同一节点**：线程在 node0，内存首次触碰在 node1（首次触碰策略决定物理页落在哪）；
2. **容器 CPU 绑核了但内存没绑**：`cpuset` 只约束 CPU，不约束内存分配；
3. **线程池跨节点调度**：`numactl --interleave` 或 K8s topology manager 没对齐。

```bash
# 看机器拓扑
numactl --hardware

# 绑定 CPU 与内存节点运行 JVM（谨慎，容器里要配合 cpuset）
numactl --cpunodebind=0 --membind=0 java -jar app.jar

# 采样看 Remote 比例
perf mem record -a -t load -- sleep 10
perf mem report --stdio | head
```

注意：`-XX:+UseNUMA` 只对 Parallel GC 生效（G1/ZGC 不感知 NUMA），这一点在之前的 NUMA 篇里详细讲过。**不要以为加了 `-XX:+UseNUMA` 就万事大吉**，真正的修复往往在调度层（绑核/绑内存/拓扑感知调度）。

---

## 五、从一个采样结果到优化动作

假设 `perf mem` 报告显示：

- 70% 的 load 落在 RAM；
- Top 符号是 `OrderService.calc` 里的 `getPrice`；
- `mem_remote` 占比 35%；
- `mem_dtlb` miss 占比 8%。

分析路径：

1. **RAM 占比高** → 这个方法的访问模式是否是随机指针跳转？数据结构是否太大？考虑改成连续数组、减少对象头跳转（`long[]` vs `Long[]`）；
2. **Remote 35%** → 查线程绑核与内存分配节点是否一致；容器是否只绑了 CPU；是否开了 THP 但物理页分布偏斜；
3. **dTLB miss 8%** → 工作集超过 TLB 覆盖范围，考虑大页（`-XX:+UseLargePages`）或缩小随机访问范围；
4. **HITM 高**（如果同时跑了 c2c）→ 伪共享或热点锁，查相邻字段/原子变量。

对应的验证方式：改完后用同一命令再采一次，看 `RAM`/`Remote`/`dtlb` 比例是否下降，再对比压测 QPS/P99。**采样数据是"方向"，压测是"结论"。**

---

## 六、面试追问

**Q1：`perf mem` 和 `perf record -e cache-misses` 有什么区别？**
`cache-misses` 只告诉你"有多少次未命中"，没有符号归因（PMU 计数没有调用栈），也没有区分 L2/L3/DRAM/Remote。`perf mem` 用 PEBS 记录数据源与延迟，能定位到具体符号和层级。

**Q2：为什么 Java 的 `perf mem` 经常是 `[unknown]`？**
JIT 代码不在 ELF 里，需要 `/tmp/perf-<pid>.map` 映射；容器 `/tmp` 权限、`perf_event_paranoid`、`-XX:+PreserveFramePointer` 都会影响。先用 `perf script | grep java` 确认有没有 JIT 符号。

**Q3：伪共享为什么用 `perf c2c` 比 `perf stat` 好？**
`perf stat` 只能看到 HITM 总量，无法定位到哪条缓存行、哪个变量。`perf c2c` 给出 cache line 维度的分布和涉及的 CPU，能直接指出"这两个字段被放在同一行"。

**Q4：NUMA 远程访问能靠 `-XX:+UseNUMA` 解决吗？**
不能。`UseNUMA` 只影响 Parallel GC 的页分配策略，且要求 JVM 自己感知拓扑；G1/ZGC 阶段不按 NUMA 分配。更可靠的是 OS 层绑核绑内存、K8s topology manager，以及避免线程跨节点漂移。

**Q5：采样频率越高越好吗？**
不是。频率过高会带来 skid、采样抖动和性能开销，甚至改变被采程序的行为。生产环境用默认频率或适度调低，采样时长控制在几十秒；先看宏观指标，再针对性加采。

---

## 结语

内存墙是"CPU 看不出问题"的典型场景：指令在跑、利用率不高、GC 正常，但每次访问都慢在 DRAM 或远程 NUMA。

工具链可以这样组合：

1. `perf stat` 看 IPC、cache miss、dTLB miss 的宏观比例；
2. `perf mem` 定位到层级与符号；
3. `perf c2c` 定位到缓存行争用（伪共享/锁）；
4. `perf report -g` 或 async-profiler 看调用栈；
5. 压测验证。

**性能优化不是"猜一个参数改一改"，而是"用硬件计数器把假设证伪"。** perf mem 就是帮你做这件事的那把手术刀。
