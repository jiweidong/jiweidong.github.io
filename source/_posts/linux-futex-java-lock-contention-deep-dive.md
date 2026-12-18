---
title: 【Linux 底层】futex 深度解析：从用户态原子操作到 Java 锁竞争的归因链路
date: 2026-12-18 08:00:00
tags:
  - Java
  - Linux
  - 并发
  - 锁
  - 性能调优
categories:
  - 性能调优
author: 东哥
---

# 【Linux 底层】futex 深度解析

## 前言

线上一个 Java 服务 CPU 不高、QPS 上不去，`jstack` 里一堆线程停在 `BLOCKED (on object monitor)` 或 `WAITING (parking)`。你把栈打出来，只能看到 `Object.wait`、`ReentrantLock.lock`、`LockSupport.park`——再往下就是 JVM 的 native 代码，Java 层的信息到这里断了。

想知道线程在操作系统层面到底在等什么，就必须看 `futex`。

很多人对它的认知只停留在「`strace` 里能看到 `FUTEX_WAIT_PRIVATE`」。但面试或排障时，真正有用的是这条链：

```
synchronized / ReentrantLock
  → HotSpot ObjectMonitor / ParkEvent
    → pthread mutex + condvar
      → futex syscall
        → 内核 futex hash bucket 等待队列
```

这篇文章把这条链讲清楚：futex 的设计、状态机、glibc 怎么用它实现互斥量和条件变量、JVM 怎么把 Java 锁落到它上面、虚拟线程改变了什么，以及怎么用它做锁竞争归因。

## 一、为什么需要 futex

锁竞争时，线程有两个选择：

1. **自旋**：在用户态反复 CAS。优点是发现锁释放快、没有上下文切换；缺点是抢不到就白烧 CPU，线程数一多把 CPU 全浪费在自旋上。
2. **睡眠**：让出 CPU，等锁释放时被唤醒。优点是不烧 CPU；缺点是睡眠/唤醒必须进内核，一次 `syscall` 的成本在微秒级。

如果每次抢锁失败都直接进内核，那短临界区的锁会被 syscall 成本拖垮；如果一直自旋，长临界区又会浪费 CPU。futex（Fast Userspace Mutex）的设计思路就是：

> **无竞争时完全在用户态完成，有竞争时才进内核；内核只负责「排队和唤醒」，锁的状态仍由用户态的那个 32 位整数表示。**

这就是它叫「fast userspace」mutex 的原因。

## 二、futex 的机制：一个整数 + 一棵等待队列

### 2.1 接口

```c
int futex(int *uaddr, int futex_op, int val,
          const struct timespec *timeout,
          int *uaddr2, int val3);
```

- `uaddr`：用户态的一个 32 位整数地址（对齐要求 4 字节）；
- `futex_op`：操作类型；
- `val`：操作参数（等待时是「期望值」，唤醒时是「最多唤醒几个」）；
- `timeout`：等待超时；
- `uaddr2` / `val3`：用于 requeue 等复合操作。

常用的 `futex_op`：

| 操作 | 语义 |
|---|---|
| `FUTEX_WAIT` | 若 `*uaddr == val`，则睡眠；否则立即返回 `EAGAIN` |
| `FUTEX_WAKE` | 唤醒最多 `val` 个等待在 `uaddr` 上的线程 |
| `FUTEX_WAIT_BITSET` | 带 bitset 的等待（可按位唤醒） |
| `FUTEX_WAKE_BITSET` | 按 bitset 唤醒 |
| `FUTEX_REQUEUE` | 把等待者从 `uaddr` 转移到 `uaddr2` |
| `FUTEX_CMP_REQUEUE` | 先校验 `*uaddr == val3` 再转移，避免丢唤醒 |
| `FUTEX_WAKE_OP` | 唤醒的同时对另一个地址做原子操作（用于读写锁等） |
| `FUTEX_LOCK_PI` / `FUTEX_UNLOCK_PI` | 优先级继承锁（PI futex） |

`FUTEX_PRIVATE_FLAG` 是常用标志位：告诉内核这些 futex 只在本进程线程间使用，内核可以用 `mm + 地址` 作为 key，省掉共享映射的查找。`strace` 里看到的 `FUTEX_WAIT_PRIVATE` / `FUTEX_WAKE_PRIVATE` 就是它。

### 2.2 内核里长什么样

内核为每个 `(mm, uaddr)` 组合在 `futex_queues` 哈希表里找到一个 bucket，等待者被挂到这个 bucket 的等待队列上。关键点：

- 等待队列的 key 是「地址」而不是「线程」，多个地址可能哈希到同一个 bucket，bucket 内部有自旋锁；
- 同一时刻，只有 `*uaddr == val` 才会真正睡眠；
- 唤醒时按等待顺序（FIFO）唤醒最多 `val` 个。

futex 本身**不保存锁的状态**。锁是不是被占用，是用户态那个 int 的值决定的。内核只是一个「按地址排队」的服务。

### 2.3 为什么 `FUTEX_WAIT` 一定要带期望值

这是 futex 最精彩的设计，也是面试必问。

考虑这个竞态：

```
线程 A（加锁失败）:
  1. 检查到 *lock == 1（被占用）
  2. 准备调用 FUTEX_WAIT 睡眠
                    ← 此时线程 B 释放锁: *lock = 0; FUTEX_WAKE(lock)
  3. A 真正进入内核睡眠
```

如果第 2 步之后、第 3 步真正睡眠之前，B 已经完成了 unlock + wake，那么 wake 找不到等待者，A 又睡下去——**丢唤醒（lost wakeup）**，A 永远醒不来。

带上 `val` 后，内核在睡眠前会原子地检查 `*uaddr == val`。上例中 A 调用 `FUTEX_WAIT(lock, 1)` 时，`*lock` 已经是 0，检查失败，内核直接返回 `EAGAIN`，A 知道「锁可能已经被释放了」，重新走一遍抢锁逻辑。

所以：

- `FUTEX_WAIT` 的 `val` 是「我睡着之前看到的锁值」；
- 内核用它做「无锁状态确认」，把「检查状态」和「入队睡眠」合并成一个原子动作（相对于用户态的写操作）。

### 2.4 为什么需要 REQUEUE

条件变量的 `broadcast()` 是一个典型场景：

- 条件变量的等待队列上有 100 个线程；
- 调用 `broadcast()` 时，这 100 个线程都被唤醒，然后同时去抢互斥量——只有一个成功，其余 99 个又失败、又睡回去。
- 这就是「惊群 / thundering herd」，白白产生 100 次唤醒和上下文切换。

`FUTEX_REQUEUE` 的优化是：把等待在条件变量上的线程**整体搬到互斥量的等待队列**，只唤醒其中少数（甚至 0 个）。这样线程不会同时被唤醒，而是像从「条件队列」转到「锁队列」，由互斥量的解锁逻辑逐个唤醒。

`FUTEX_CMP_REQUEUE` 多了校验，防止在转移过程中条件状态已经变化导致的丢唤醒。glibc 的 `pthread_cond_broadcast` 在 NPTL 实现里就用了 `CMP_REQUEUE`。

## 三、glibc 怎么用它：三态互斥量与条件变量

### 3.1 pthread mutex 的三态

glibc 的 `pthread_mutex_lock` 内部用一个 int 表示状态：

| 值 | 含义 |
|---|---|
| 0 | 未加锁 |
| 1 | 已加锁，没有等待者（或不确定） |
| 2 | 已加锁，且可能有等待者 |

加锁：

1. 用户态 CAS `0 → 1`，成功则直接返回，**零系统调用**；
2. 失败说明有竞争：如果当前值是 1，CAS 成 2；如果当前是 2，直接进入 futex 等待（`FUTEX_WAIT`，期望值为 2）；
3. 醒来后重新尝试 CAS。

解锁：

1. 如果 CAS 从 1 → 0 成功，说明没有等待者，**不调用 futex**；
2. 如果发现值是 2，CAS 成 0 后调用 `FUTEX_WAKE` 唤醒一个等待者。

为什么值 1 和 2 要区分？**为了避免每次 unlock 都发一次 futex wake 系统调用**。如果只有一个线程偶尔竞争，绝大多数 unlock 的 CAS 1→0 就结束了；只有确实有人在等（2）才需要进内核。

这套「无竞争走用户态、有竞争才进内核」的逻辑，正是 futex 要服务的。

### 3.2 条件变量

`pthread_cond_wait` 要做的是「检查条件失败 → 释放锁 → 睡眠 → 被唤醒后重新抢锁」。释放锁与睡眠之间的丢唤醒风险，靠 `FUTEX_WAIT` 的 val 校验和 condvar 内部状态来兜住。

`pthread_cond_signal` 唤醒一个等待者；`pthread_cond_broadcast` 用 requeue 把等待者转到 mutex 队列。这些细节解释了为什么「条件变量 `signal` 只唤醒一个」是语义保证，而不仅仅是性能建议。

## 四、Java 层的映射：`synchronized` 与 `AQS` 最终都在 futex 上

### 4.1 synchronized

`synchronized` 的实现分几层：

- **无锁/轻量级锁**：通过 CAS 在对象头的 Mark Word 上抢先占位。这一阶段完全在用户态，无系统调用；
- **竞争**：线程自旋（自适应自旋）若干次，仍拿不到就膨胀（inflate）成 `ObjectMonitor`；
- **ObjectMonitor 阻塞**：使用 `ParkEvent`（HotSpot 的 `os::PlatformEvent`），底层是 pthread mutex + condvar，最终在竞争时走到 futex。

所以一个「平时没竞争」的 synchronized 方法，你几乎看不到 futex；一旦出现竞争，`strace` 里就会开始刷 `FUTEX_WAIT_PRIVATE` / `FUTEX_WAKE_PRIVATE`。

注意 JDK 15 起 **偏向锁被废弃（JEP 374 默认关闭）**，早期的「无竞争连 CAS 都不需要」没了；现在无竞争至少要 CAS 一次。这也是为什么一些老性能文章里的锁优化建议要打问号。

### 4.2 ReentrantLock

`ReentrantLock` 基于 AQS：

- 竞争通过 CAS 修改 AQS 的 `state`，失败后进 CLH 队列；
- 需要挂起线程时调用 `LockSupport.park()`；
- `park()` 底层是每个线程一个 `Parker` 对象，内部同样用 mutex + condvar（`PlatformEvent`）；
- 所以 `ReentrantLock` 的阻塞最终也会落到 futex。

区别在于：

| 维度 | synchronized | ReentrantLock |
|---|---|---|
| 实现层 | ObjectMonitor（JVM 内 C++） | AQS（Java 层 + park） |
| 状态 | 对象头 / ObjectMonitor | `AbstractQueuedSynchronizer.state` |
| 可中断 | 不可中断（等待时） | `lockInterruptibly` 可中断 |
| 超时 | 无 | `tryLock(timeout)` |
| 公平性 | 非公平 | 可选公平/非公平 |
| 条件队列 | `Object.wait/notify` | 多个 `Condition` |
| 内核等待 | 有竞争时 futex | 有竞争时 futex |

**在系统调用层面两者没有本质区别**：都是「用户态自旋/CAS → 失败挂起 → futex」。很多人说「ReentrantLock 比 synchronized 快」或反过来，实际差异更多来自自旋策略、队列结构、是否可中断、是否公平，而不是 futex 本身。

### 4.3 虚拟线程带来的变化

JDK 21 的虚拟线程（JEP 444）park 时，通常会把虚拟线程从 carrier 上「卸载」（unmount），把 carrier 还给调度器，由 carrier 去跑别的虚拟线程——此时**不会有每个虚拟线程一个 futex 等待**。这正是虚拟线程能以极少量线程支撑数十万并发 IO 的关键。

但要小心两个例外：

1. **pinning**：虚拟线程在 `synchronized` 内阻塞、或调用 JNI/某些 native 代码时，会 pin 住 carrier，此时 carrier 平台线程可能真的进 futex 睡眠；
2. **平台线程自身**：`ForkJoinPool` 的 worker 空闲时仍然会 park，这些 futex 是 carrier 池的，不是每个虚拟线程的。

所以用 `strace` 看到 futex 数量时，不能把它直接等价为「虚拟线程都在睡」。

## 五、怎么观测：从 syscall 到 off-CPU 火焰图

### 5.1 入门：`strace` 计数

```bash
# 只统计 futex，别被其他 syscall 淹没
strace -f -c -e trace=futex -p <pid>

# 看具体调用（带 -T 显示耗时）
strace -f -e trace=futex -T -p <pid> 2>&1 | head -50
```

你会看到：

```
futex(0x7f..., FUTEX_WAIT_PRIVATE, 2, NULL) = 0
futex(0x7f..., FUTEX_WAKE_PRIVATE, 1) = 1
```

`strace -c` 里的 `futex` 次数、耗时，可以快速判断「是不是锁竞争严重」。但要记住 `strace` 本身有较高开销，**线上慎用，尤其 `-f` 跟随大量线程时**。

### 5.2 内核 tracepoint 与 perf

futex 在 tracefs 里有 tracepoint：

```bash
ls /sys/kernel/debug/tracing/events/futex/
# futex_wait, futex_wait_return, futex_wake, ...

perf trace -e futex -p <pid>
perf trace -e futex --duration 30 --summary
```

`perf trace` 开销比 `strace` 小，但仍是采样/追踪类工具，生产要评估。

### 5.3 eBPF：看「谁在等、等了多久」

futex 的 off-CPU 时间最适合用 eBPF 看。`offcputime` 一类的工具会记录线程从 `finish_task_switch` 到再次被调度的间隔，并保存内核栈——futex 等待的内核栈通常长这样：

```
__futex_abstimed_wait_common
futex_wait_queue
do_futex
__x64_sys_futex
...
```

再叠加 Java 栈（`-Wl,--build-id`、`perf-map-agent` 或 async-profiler 的 `-e offcpu` 模式），就能从「哪个 Java 方法 → 哪个锁 → 哪个 futex」串起来。

```bash
# async-profiler：off-CPU 采样
asprof -e offcpu -d 30 -f /tmp/offcpu.html <pid>
```

线上最常用的是 async-profiler 的 wall-clock / off-CPU 模式，而不是手写 bpftrace。

### 5.4 其他信号

```bash
# 线程在哪个内核函数上睡眠（futex_wait_queue 说明在等 futex）
cat /proc/<pid>/wchan
cat /proc/<pid>/stack     # 需要 root，看内核栈

# 自愿上下文切换次数（大量 wait 会在这上面体现）
grep ctxt_switches /proc/<pid>/status
```

`jstack <pid>` 里 `BLOCKED (on object monitor)` 对应 monitor 竞争；`WAITING (parking)` 对应 `LockSupport.park`/`wait`/`join`。但 jstack 看不到内核栈，这正是需要 eBPF/perf 的地方。

### 5.5 JDK 自带观测

```bash
jcmd <pid> Thread.print
jcmd <pid> JFR.start name=lock duration=60s settings=profile
```

JFR 的 `jdk.JavaMonitorEnter`（等待 monitor 进入的时间）和 `jdk.ThreadPark`（park 时长）能给出 Java 层的竞争热点，带堆栈、按类聚合。它不告诉你 futex，但能告诉你是哪把锁、等了多久、谁持有（需要 `jdk.JavaMonitorEnter` 的 `monitorClass`/`thread` 信息）。先用 JFR 定位锁，再用 futex 侧数据确认「确实在睡眠、睡多久」，是很实用的组合。

## 六、典型现象与归因

### 6.1 futex 次数很多，但每次耗时极短

说明锁竞争频繁但临界区短。常见原因：

- 用一个大 `synchronized` 保护整个方法，里面包含日志/序列化/字符串拼接；
- `StringBuffer`、`Collections.synchronizedList` 这类全局锁容器；
- 全局计数器（`AtomicLong` 在高并发下也有 CAS 竞争，但不会有 futex，除非用 `synchronized`）；
- 日志框架的 `synchronized` appender。

治理方向：缩小临界区、分段（`LongAdder`、分桶计数）、无锁化（CAS/不可变对象）、异步化（队列 + 单写者）。

### 6.2 `FUTEX_WAKE` 调用多，但被唤醒的线程经常抢不到锁

典型的「唤醒风暴」：`notifyAll` / `Condition.signalAll` 唤醒所有等待者，只有一个能拿到锁，其余回到等待队列。解决：

- 用 `signal` 而不是 `signalAll`（确认只有一个等待条件匹配时）；
- 多条件队列（ReentrantLock 的多个 `Condition`）；
- 避免在锁里做「检查条件 → 等待」之外的复杂逻辑。

### 6.3 一个 200ms 的慢调用被 `synchronized` 包住

```java
public synchronized void reload() {
    // 200ms 的远程配置拉取 + 解析
}
```

所有调用方线程都在 futex 上排成一队，吞吐直接归零，线程池被打满。这类问题的特征是：JFR 显示 `JavaMonitorEnter` 平均等待时长很高；`strace` 显示大量 futex wait；CPU 反而很闲。

修复不是「换 ReentrantLock」，而是：

- 读写锁/不可变快照（读不加锁，写做单飞）；
- 双缓冲 + `AtomicReference` 原子切换；
- `virtual threads`/异步化，避免阻塞调用占着锁；
- 只有真正需要互斥的临界区才加锁。

### 6.4 优先级反转 / PI futex

实时场景里，低优先级线程持有锁、高优先级线程等锁、中优先级线程抢占 CPU，会出现优先级反转。Linux 的 `FUTEX_LOCK_PI` 用 rtmutex 做优先级继承。

但 **Java 的线程优先级在 Linux 上基本是提示性的**（HotSpot 不会对 Java 线程做实时优先级设置；`Thread.setPriority` 的影响非常有限），所以 Java 应用不能依赖 PI futex 解决优先级反转。要做实时性，需要从线程模型、CPU 隔离（cpuset/isolcpus）、避免共享锁上入手。这一条在面试里可以作为「了解原理但知道边界」的加分项。

### 6.5 容器里的 futex

futex 不需要特殊权限，默认 seccomp profile 也允许 `futex`（Docker 默认白名单里有 `futex`），所以容器化本身不影响。但要注意：

- `nproc`/线程数限制 → 线程创建失败，锁竞争的排队更严重；
- cgroup CPU throttle → 持有锁的线程被 throttle，所有等锁线程一起睡，P99 抖动放大（这一类问题建议结合 `cpu.stat` 的 `nr_throttled` 看）；
- `--pid` 隔离下的 `/proc/<pid>/stack` 可能需要特权。

## 七、一个可复用的排查顺序

1. **看线程状态**：`jcmd Thread.print`，按 `BLOCKED (on object monitor)` / `WAITING (parking)` 分组，数数量和栈；
2. **看 Java 层锁竞争**：JFR `JavaMonitorEnter` / `ThreadPark`，找耗时最长的类/方法；
3. **确认内核行为**：`/proc/<pid>/wchan` 是否 `futex_wait_queue`；必要时短时 `strace -f -c -e trace=futex`（低峰期）；
4. **看调度/容器**：cgroup throttling、CPU 使用率、`voluntary_ctxt_switches`；
5. **定位临界区**：从 Java 栈回到代码，找锁内慢操作（IO、远程调用、日志、大对象分配）；
6. **改设计**：缩小锁、分段、单飞、不可变快照、读写分离、异步化。

切记别一上来就上 `strace -f`，在高并发服务上它可能把问题放大十倍。先用 JFR 和 `/proc`，再按需深入。

## 八、面试追问合集

**Q1：futex 一定是系统调用吗？**
不是。无竞争时用户态 CAS 就完成了，根本不进内核；只有需要排队/唤醒时（`FUTEX_WAIT`/`FUTEX_WAKE`）才是系统调用。这是它「fast userspace」的含义。

**Q2：为什么 `FUTEX_WAIT` 要带期望值？**
防止丢唤醒：内核在入队前原子地检查 `*uaddr == val`，如果值已经变化，直接返回 `EAGAIN`，调用方重试。这样避免了「检查状态」和「进入睡眠」之间状态被修改造成永远睡下去。

**Q3：`FUTEX_REQUEUE` 解决什么问题？**
条件变量 `broadcast` 时，把等待者从条件变量队列整体转移到互斥量队列，只唤醒少数线程，避免大量线程同时被唤醒又同时抢锁失败（惊群）。

**Q4：glibc 的 mutex 为什么有 0/1/2 三态？**
0 未锁、1 已锁无等待者、2 已锁有等待者。目的：解锁时如果是 1→0 就无需 `FUTEX_WAKE`，少一次系统调用；只有 2 才需要唤醒等待者。

**Q5：synchronized 和 ReentrantLock 在内核层面有区别吗？**
没有本质区别：都是用户态 CAS/自旋失败后，通过 pthread/ParkEvent 阻塞，最终走到 futex。区别在 Java/JVM 层的队列结构、可中断性、超时、公平性、条件队列数量。

**Q6：虚拟线程会减少 futex 吗？**
会。虚拟线程 park 时通常卸载 carrier，不表现为每个虚拟线程一个 futex 等待；但 pinning 场景（`synchronized` 内阻塞、JNI）和 carrier 池空闲时仍会有 futex。

**Q7：怎么判断是锁竞争而不是 IO 等待？**
`wchan`：futex 等待是 `futex_wait_queue`；网络等待通常在 `sk_wait_data`/`tcp_recvmsg` 一类；磁盘 IO 在 `io_schedule`。结合 JFR 事件（`JavaMonitorEnter` vs `SocketRead`）更准确。

## 九、小结

- futex 是「用户态状态 + 内核等待队列」的组合：锁的状态在用户态，内核只提供按地址排队和唤醒；
- `FUTEX_WAIT` 的期望值校验解决丢唤醒，`REQUEUE` 解决惊群，PI futex 解决优先级反转（Java 基本用不上）；
- glibc 用三态 mutex 减少 syscall；JVM 的 `synchronized`、AQS 的 `park` 最终都落在这套机制上；
- 观测要以 JFR/async-profiler 为主、`strace`/`perf trace` 为辅，结合 `/proc` 与 cgroup 数据；
- 真正的优化方向是缩小临界区、分段、单飞、异步化，而不是在 `synchronized` 与 `ReentrantLock` 之间纠结。

理解了 futex，你再看 jstack 里那些 `BLOCKED`/`WAITING`，就不再只是「等锁」三个字，而是一条从 Java 代码到内核等待队列的完整链路。
