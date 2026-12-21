---
title: 【性能调优】mmap_lock 与 TLB shootdown 深度解析：页表锁竞争、跨核 IPI 与 Java 侧的隐蔽延迟
date: 2026-12-21 08:00:00
tags:
  - Linux
  - mmap_lock
  - TLB
  - JVM
  - 性能优化
  - 面试
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】mmap_lock 与 TLB shootdown 深度解析

## 面试官：应用线程不多、CPU 也没跑满，但 P99 偶尔出现 20ms 的尖刺，你会往哪里查？

大部分人的第一反应是 GC、锁、慢 SQL、下游超时。这些都对，但有一条链路经常被忽略：**内核的 `mmap_lock` 竞争，以及修改页表时触发的 TLB shootdown 跨核 IPI**。

它的特点是：**不吃 CPU、不出现在 Java 火焰图里、日志也没有异常**，只在多核机器上表现为"其他核都在等一个核改页表"。如果你只用 `jstack` 和 async-profiler 看 Java 栈，大概率什么都看不到。

这篇文章把这条链路拆开：锁保护什么、谁在抢、TLB shootdown 为什么必须打断所有核、怎么用 tracepoint 抓到它，以及 Java 应用里哪些操作会制造它。

---

## 一、mmap_lock 保护的是什么

每个进程有一个 `mm_struct`，它描述这个进程的整个地址空间：

```
mm_struct
 ├── mmap_lock            ← 读写信号量（旧名 mmap_sem，5.8 改名）
 ├── mm_mt               ← VMA 树（虚拟内存区域：代码段、堆、栈、mmap 区）
 ├── pgd                ← 页表根
 └── mm_users / mm_count ← 引用计数（线程共享同一个 mm）
```

**同一个进程的所有线程共享同一个 `mm_struct`，因此也共享同一把 `mmap_lock`。** 这一点很关键：它不是 per-thread 的，而是 per-process 的。

锁的语义很简单：

| 操作 | 锁类型 | 典型路径 |
|---|---|---|
| 缺页中断（major/minor fault） | 读锁 | 访问尚未映射的堆页、mmap 文件页 |
| `mmap` / `munmap` | 写锁 | 映射文件、线程栈创建/销毁、JIT 代码区扩展 |
| `mprotect` | 写锁 | 改权限，如 Metaspace 提交、JIT 代码段可执行化 |
| `brk`（堆扩展） | 写锁 | glibc 小对象 arena 的堆扩展 |
| `mremap` | 写锁 | 大块内存重映射 |
| 部分 `madvise` 模式 | 写锁或读锁 | 回收、合并、NUMA hint |

读锁之间可以并发——多个线程同时缺页没问题。**但只要有写锁进来，所有读锁都要等；写锁也会等前面所有读锁释放。** 在大量线程频繁缺页的应用里（比如刚启动的 JVM、正在加载大量类的服务、大量 mmap 文件的搜索服务），写锁等待时间会被放大成 P99 尖刺。

---

## 二、TLB shootdown：改一个页表项，为什么要打断所有核

TLB（Translation Lookaside Buffer）是 CPU 里的地址翻译缓存。进程的页表变了，其他 CPU 上可能还缓存着旧的翻译。

x86 上，如果一个 CPU 修改了某个进程的 PTE（取消映射、改权限、迁移物理页），它必须让**其他所有可能正在运行该进程的 CPU** 失效对应的 TLB 项。做法是发 IPI（处理器间中断）：

```
CPU0: munmap(page) → 修改 PTE → 需要 flush
        ├─ send IPI to CPU1  → CPU1: 中断当前工作 → invlpg/flush → ack
        ├─ send IPI to CPU2  → ...
        └─ send IPI to CPU3  → ...
CPU0: 等所有 ack 回来，才能认为旧翻译彻底失效
```

这就是 **TLB shootdown**。它的代价和两个因素成正比：

1. **目标 CPU 数量**：核越多，IPI 越多（虽然内核会做批量与范围优化，但跨 NUMA、跨核的 IPI 仍然昂贵）；
2. **触发频率**：每一次 `munmap`、`mprotect`、页迁移、THP 合并、KSM 合并，都可能导致一次全量或范围 flush。

更麻烦的是：被 IPI 打断的 CPU 可能正在执行 Java 线程。**中断处理本身不慢（微秒级），但"所有核同时被叫停"会让低延迟服务出现同步抖动。** 如果你的服务对 P99 敏感，这条路径值得单独观测。

---

## 三、Java 进程里谁在制造 mmap_lock 写锁与 TLB flush

很多人以为 Java 只管堆，其实 JVM 自己就是 `mmap` 大户：

| 来源 | 内核动作 | 频率 |
|---|---|---|
| 线程创建/销毁 | `pthread_create` → `mmap` 栈 + guard page | 高频（虚拟线程请用堆栈方案，平台线程才走这条路） |
| `FileChannel.map` / `MappedByteBuffer` | `mmap`（写锁） | 取决于业务，Lucene/Kafka 索引、大文件处理很多 |
| MappedByteBuffer 释放 | GC 触发 Cleaner → `munmap`（写锁） | **不可控**，可能在 GC 时集中发生 |
| Metaspace 提交 | `mprotect`（写锁） | 类加载高峰 |
| JIT 代码缓存扩展 | `mprotect`（写锁） | 启动/预热期 |
| G1 归还堆内存 | `madvise(MADV_DONTNEED)` | 定期 GC / `G1PeriodicGCInterval` |
| glibc malloc 新 arena | `mmap` / `mprotect` | 线程多、分配模式碎 |
| THP / KSM / NUMA balancing | 页表修改 + flush | 后台线程，全机器范围 |

这里最容易被忽视的是 **`MappedByteBuffer` 的释放时机**。Java 没有公开的 `unmap()`，映射区的释放依赖 `Cleaner` 在 GC 时执行；也就是说，**什么时候 `munmap` 不是你决定的，是 GC 决定的**。大量短生命周期的 `FileChannel.map` 会造成"平时没事，一次 GC 集中 unmap 几十个映射区"，于是 `mmap_lock` 写锁排队、TLB 批量 flush，其他线程的缺页全部卡住。

> 反例代码（不要在生产这么写）：
>
> ```java
> for (Path p : files) {
>     try (FileChannel ch = FileChannel.open(p, READ)) {
>         MappedByteBuffer buf = ch.map(READ_ONLY, 0, ch.size());
>         process(buf);   // map 完就丢引用，unmap 等 GC
>     }
> }
> ```
>
> 每个文件都 `mmap` 一次，`munmap` 全部堆到 GC。文件数量一多，`/proc/<pid>/status` 里的 `VmPTE` 会明显上涨。

---

## 四、怎么观测：三个入口，从粗到细

### 4.1 先看全局计数

```bash
# TLB shootdown 相关的 IPI 次数（x86）
grep -E "TLB|NMI" /proc/interrupts

# 内核的 TLB flush 统计（不同内核版本字段略有差异）
grep -E "nr_tlb" /proc/vmstat

# 进程页表占用
grep VmPTE /proc/<pid>/status
```

`VmPTE` 持续上涨说明页表本身在膨胀（大量映射、THP 拆分、碎片化），这是 `mmap_lock` 竞争的前置信号。

### 4.2 用 tracepoint 抓锁等待

`mmap_lock` 有一组 tracepoint：

```bash
# 抓 10 秒，看谁在等锁、等了多久
perf record -e 'mmap_lock:*' -a -- sleep 10
perf script | head -50
```

事件包括 `mmap_lock_start_locking`、`mmap_lock_acquire_returned`、`mmap_lock_released`。重点看 `acquire_returned` 的返回值与调用栈：如果大量线程在 `page_fault` 路径上等读锁，而写锁持有者是 `munmap`/`mprotect`，基本就锁定了。

TLB flush 也有 tracepoint：

```bash
perf record -e 'tlb:tlb_flush' -a -- sleep 10
perf script
```

`tlb_flush` 的参数里有 `reason`、`pages`、`addr`。`pages` 很大且 `reason` 指向 `munmap` / `mprotect` / `migration` 时，说明你在做"大范围页表变更"。

### 4.3 在 Java 侧看关联现象

Java 火焰图看不到内核锁等待（除非用 perf 采内核栈）。可以配合：

```bash
# 每 2 秒采样一次线程状态，观察是否有大量线程卡在 RUNNABLE 但 CPU 不涨
jcmd <pid> Thread.print > /tmp/td-$(date +%s).txt

# 同时看内核栈
perf record -g -e 'mmap_lock:mmap_lock_acquire_returned' -a -- sleep 10
```

如果 `Thread.print` 里大量线程停在 `FileChannel.map`、`ClassLoader.defineClass`、`Unsafe.allocateMemory`、`Thread.start` 附近，而 CPU 使用率不高，就要怀疑页表锁而不是业务锁。

---

## 五、一个真实形态：GC 集中 unmap 引发的尖刺

假设一个日志/文档处理服务，每分钟打开 2000 个小文件做 `FileChannel.map` 只读扫描。现象：

- 平时 P99 8ms；
- 每隔几分钟出现 30~80ms 的尖刺，持续几百毫秒；
- GC 日志显示尖刺与一次 Young GC 时间接近，但 GC 停顿只有 15ms，解释不了 80ms；
- `grep TLB /proc/interrupts` 在尖刺时刻跳得很快；
- `VmPTE` 在两次 GC 之间持续上涨，GC 后回落。

原因链：

```
大量 MappedByteBuffer 等待回收
        ↓
Young GC 触发 Cleaner → 批量 munmap
        ↓
mmap_lock 写锁 + 大范围 TLB shootdown
        ↓
其他线程缺页/映射操作排队，P99 抬高
```

治理方式不是"调大堆"，而是**减少映射区数量与生命周期抖动**：

1. 小块文件用 `FileChannel.read` + 复用 `ByteBuffer`，不要 `map`；
2. 必须 `map` 的大文件，复用映射（按文件缓存 `MappedByteBuffer`），不要每次请求新建；
3. 需要对映射区做批量处理时，控制单批数量，避免一次 GC 回收上千个映射；
4. 在容器里给足 `VmPTE` 预算（页表也计入 cgroup memory），否则会先撞到内存上限。

---

## 六、治理清单：把页表操作从热路径上挪走

| 问题 | 建议 |
|---|---|
| 线程频繁创建销毁 | 使用有界线程池；不要每请求 `new Thread`；虚拟线程不要被 pin 在 `synchronized` 里 |
| 大量小文件 mmap | 改用 `read` + 复用 buffer，或合并成大文件一次映射 |
| MappedByteBuffer 不可控释放 | 缓存映射区；框架层（Lucene `MMapDirectory`）已有复用，不要自己再造轮子 |
| Metaspace 反复扩缩 | 预热类加载、固定 `-XX:MetaspaceSize` 初始值，减少提交抖动 |
| malloc arena 过多 | `MALLOC_ARENA_MAX=2~4`（与 Day 24 的 glibc arena 篇配合看） |
| THP 后台合并 | 对延迟敏感服务用 `madvise` 模式，避免 `always`；见 THP 专篇 |
| NUMA balancing | 确认 `kernel.numa_balancing` 是否在频繁迁移页（会改 PTE + flush） |
| 观测缺失 | 把 `TLB` 中断率、`nr_tlb_*`、`VmPTE` 接进 Micrometer |

一个可落地的 Java 侧指标采集片段：

```java
public record MemoryKernelMetrics(long vmPteKb, long tlbInterrupts) {}

public static MemoryKernelMetrics sample() throws IOException {
    long vmPte = 0;
    for (String line : Files.readAllLines(Path.of("/proc/self/status"))) {
        if (line.startsWith("VmPTE:")) {
            vmPte = Long.parseLong(line.replaceAll("\\D+", ""));
        }
    }
    long tlb = 0;
    for (String line : Files.readAllLines(Path.of("/proc/interrupts"))) {
        String[] cols = line.trim().split("\\s+");
        if (cols.length > 1 && cols[0].startsWith("TLB:")) {
            for (int i = 1; i < cols.length; i++) {
                if (cols[i].matches("\\d+")) tlb += Long.parseLong(cols[i]);
            }
        }
    }
    return new MemoryKernelMetrics(vmPte, tlb);
}
```

把它按 10s 采样打进日志/监控：`VmPTE` 斜率异常 + `TLB` 中断速率突增，是可以提前发现问题的组合信号。

---

## 七、面试追问

**Q1：`mmap_lock` 是读写锁，读锁不是可以并发吗？为什么还会成瓶颈？**
读锁并发，但写锁是排他的。更关键的是**写锁会阻塞后续所有读锁**：大量缺页线程排在写锁后面，形成"读锁长队"。而且写锁持有者可能在 `munmap` 大范围映射，持锁时间不短。

**Q2：为什么 `mmap` 比 `read` 快，但高并发下反而可能更慢？**
`mmap` 省掉了内核到用户态的一次拷贝，但代价是**缺页中断也要拿 `mmap_lock` 读锁**，并且映射区释放走 GC/Cleaner，时机不可控。高并发、小文件、短生命周期场景下，锁竞争和页表维护成本会超过拷贝收益。

**Q3：TLB shootdown 和 CPU 缓存一致性是一回事吗？**
不是。TLB shootdown 是**地址翻译缓存**失效，靠 IPI 通知其他核；缓存一致性（MESI）是**数据缓存行**一致性，靠总线/目录协议。两者都会造成核间干扰，但机制不同。

**Q4：容器里 `VmPTE` 算谁的内存？**
算进程的匿名内存，会计入 cgroup memory。页表膨胀不仅影响性能，也可能把容器推到 `memory.max` 触发 OOM。大内存 + 大量小映射的容器要特别小心。

**Q5：能不能关掉 TLB shootdown？**
不能。这是正确性要求：旧翻译不失效会导致访问已释放页，属于内存安全 bug。能做的只有减少页表变更频率和范围（批量、复用、避免无谓的 `mprotect`/`munmap`）。

---

## 结语

`mmap_lock` 和 TLB shootdown 是"Java 性能问题"里最像"玄学"的一类：火焰图上看不见、日志里没有、CPU 也不高，但延迟尖刺真实存在。

记住三个判断点：

1. **看 `VmPTE` 和 `TLB` 中断**，先确认是不是页表侧的问题；
2. **找 `mmap`/`munmap`/`mprotect` 的来源**，尤其是短生命周期映射和高频线程创建；
3. **把映射区变成可复用资产**，而不是每次请求的临时产物。

很多"GC 背锅"的尖刺，最后查到的都是这些不起眼的页表操作。下次再遇到"说不清原因的 P99"，不妨先把 `perf record -e 'mmap_lock:*'` 打开看一眼。
