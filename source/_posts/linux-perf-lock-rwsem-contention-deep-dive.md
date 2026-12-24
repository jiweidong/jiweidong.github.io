---
title: 【性能调优】Linux 内核锁竞争深度解析：perf lock、lock_stat 与 rwsem 读写语义，Java 线程为什么卡在 D 状态
date: 2026-12-24 08:00:00
tags:
  - Linux
  - 性能调优
  - perf
  - rwsem
  - 内核锁
  - Java
  - 面试
categories:
  - 性能调优
  - Linux
author: 东哥
---

# 【性能调优】Linux 内核锁竞争深度解析：perf lock、lock_stat 与 rwsem 读写语义

## 面试官：CPU 利用率 40%，Java 线程全在 RUNNABLE，为什么 P99 还是抖？

这个问题在面试里经常被当作「压轴题」，因为它把候选人分成两拨：

- 只会看应用层的人：觉得 RUNNABLE 就是有 CPU，CPU 有富余就不该慢，于是怀疑 GC、怀疑下游、怀疑网络；
- 真的拿过 `perf` 的人：会先问一句——**线程在 RUNNABLE 和 RUNNING 之间，是不是卡在某个系统调用里等内核锁？**

因为 Java 线程的状态字段和操作系统线程状态根本不是一回事。`Thread.State.RUNNABLE` 只代表「可运行」，它对应的可能是内核的 `R`（正在跑或在 runqueue 里），也可能是 `D`（不可中断睡眠，典型是等 IO 或等内核锁）。jstack 里那一片 `RUNNABLE` 里，藏着相当一部分正在 `rwsem_down_read_slowpath` 里排队的线程。

分工说明：`linux-futex-java-lock-contention-deep-dive.md` 讲的是**用户态锁**（`synchronized`/AQS 如何落到 futex 唤醒），`linux-perf-mem-c2c-numa-memory-latency-deep-dive.md` 讲的是**访存与缓存行**，`linux-ftrace-sched-latency-java-deep-dive.md` 讲的是**调度延迟**。本文只讲一件事：**内核里的锁（rwsem / mutex / spinlock）怎么被竞争、怎么被观测、怎么落到 Java 应用上**。

---

## 一、先把两层锁分开：Java 锁不一定会进内核

很多人以为「锁竞争 = 内核锁竞争」，这是第一个认知错误。

| 层次 | 代表 | 竞争时的行为 | 观测手段 |
|---|---|---|---|
| 用户态自旋/原子 | 偏向锁、轻量级锁、AQS 的 CAS | 纯用户态，CPU 空转或 park | JFR、jstack、async-profiler |
| 用户态睡眠 | `Unsafe.park` → futex | 进内核 `futex_wait`，按 futex 哈希分桶等 | `perf trace`、futex 篇 |
| 内核同步原语 | `rwsem`、`mutex`、`spinlock`、`seqlock` | 内核态排队，可能长时间 D 状态 | `perf lock`、`lock_stat` |
| 内核隐式锁 | `mmap_lock`、`sk_lock`、`ep->mtx`、`i_rwsem` | 业务代码完全看不见，由 syscall 触发 | 同上 + `cat /proc/PID/stack` |

关键点：**Java 代码里没有一把内核锁，但几乎每个系统调用都会顺手拿一把。** 这就是为什么应用层调优做到极致，抖动依然存在。

---

## 二、rwsem：读多写少场景的默认选择，也是竞争的重灾区

### 2.1 它长什么样

Linux 的读写信号量（`struct rw_semaphore`）在 5.x 之后被精简成两个原子变量：

```c
struct rw_semaphore {
    atomic_long_t count;   /* 低 8 位是标志位 + 读者计数，高位是等待者数量 */
    atomic_long_t owner;   /* 持有者 task_struct 指针（带标志位） */
    struct optimistic_spin_queue osq;   /* MCS 队列，用于乐观自旋 */
    raw_spinlock_t wait_lock;
    struct list_head wait_list;
};
```

标志位大致是这几个（不同内核版本略有差异）：

| 标志 | 含义 |
|---|---|
| `RWSEM_WRITER_LOCKED` | 写锁被持有 |
| `RWSEM_FLAG_WAITERS` | 有等待者，唤醒路径要接管 |
| `RWSEM_FLAG_HANDOFF` | 写者交接：直接把手里的锁交给队首写者，防饥饿 |
| `RWSEM_READER_OWNED` | `owner` 字段此刻存的是读者数量而不是指针 |

### 2.2 三个容易答错的细节

**细节一：读者也会「持锁排队」。** 读锁理论上可以并发，但实现上读者递增 `count` 的前提是没有写者在等（`RWSEM_FLAG_WAITERS` 置位后会阻止新读者直接加锁）。否则写者会被源源不断的新读者饿死。所以「读读不互斥」是语义，不是实现。

**细节二：读者有「接力棒」。** 一次 `rwsem_down_read_slowpath` 只会唤醒**一个**读者，被唤醒的读者在退出慢路径前负责唤醒下一个。这样避免了一次性唤醒几十个读者造成惊群。所以你会在栈里看到读者也在 `rwsem_wake` 里。

**细节三：乐观自旋 + 写者交接。** 持有者还在 CPU 上跑（`owner` 指针有效）时，等待者先在 `osq`（乐观自旋队列）里自旋一小会儿，指望锁马上释放；如果自旋失败才真正睡眠。写者等待时若判定需要交接，会置 `HANDOFF`，把锁直接传给队首写者，队列后面的人连抢的机会都没有——**这就是「读者延迟突然变差」的常见原因：一位写者在排队，后面所有读者都得等它**。

### 2.3 和 mutex、spinlock 的选型对比

| 原语 | 语义 | 典型使用者 | 竞争代价 |
|---|---|---|---|
| `spinlock` | 忙等，不许睡眠 | 中断上下文、极短临界区 | 抢不到就烧 CPU，长临界区直接灾难 |
| `mutex` | 睡眠等待，有乐观自旋 | 大多数驱动/子系统 | 上下文切换，MCS 队列 |
| `rwsem` | 读写锁，读者可并发 | 文件系统、`mmap_lock`、`epoll` | 读者写者互相阻塞 + 交接开销 |
| `RCU` | 读侧无锁 | 路由表、`files_struct` | 读零开销，写侧延迟回收 |

面试里被追问「为什么不用读写自旋锁」时，答案要落在**临界区长度与是否可睡眠**：`mmap_lock` 要保护几十 GB 的 VMA 树，临界区可能落到页表操作甚至 IO，绝不可能自旋。

---

## 三、Java 应用最常撞上的四把内核锁

### 3.1 `mmap_lock`：缺页、`fork`、`mprotect` 都在抢

进程地址空间的读写锁，位于 `mm_struct` 里。它会以读锁出现在：

- **缺页中断**（`handle_mm_fault`）——也就是堆内存第一次被触碰、文件映射第一次被读的时候；
- `get_user_pages` 一类路径（DirectByteBuffer 的 `pin`、`sendfile` 的某些分支）；
- `/proc` 读取（读 `/proc/self/smaps` 也会）。

以写锁出现在：

- `mmap` / `munmap` / `mprotect` / `mremap`；
- `brk` 扩张堆；
- `fork`（复制页表）；
- **khugepaged 做 THP 折叠**；
- 一部分 `madvise`（比如 `MADV_HUGEPAGE`）。

为什么它对 Java 特别致命：JVM 启动后 `-Xms` 没设满时，堆会不断 `brk/mmap` 扩张；大量线程各自第一次触碰新页，全在缺页里抢读锁；若此时 khugepaged 或某个 `mmap` 抢到写锁，**所有缺页线程都要等**。表现出来就是：CPU 不低、GC 正常、但吞吐的 P99 出现周期性锯齿。

### 3.2 `sk_lock-AF_INET`：socket 的内核锁

每个 `struct sock` 有一把 `sk_lock`（内部是 spinlock + 拥有者标记），软中断收包（`bh_lock_sock`）和进程上下文发送（`lock_sock`）都要拿。表现：

- 高并发短连接、大量小包时，发送路径和收包软中断在同一个 socket 上对撞；
- `lock_stat` 里 `sk_lock-AF_INET` 的 `contended` 计数上升；
- 用 `SO_REUSEPORT` 做多进程时，每个进程有独立 listen socket，锁粒度随之分裂（对应文章：`linux-so-reuseport-java-multi-process-deep-dive.md`）。

### 3.3 `ep->mtx`：epoll 实例锁

`epoll_ctl` 与 `epoll_wait` 都会碰 `ep->mtx`（读多、写少，写是 `EPOLL_CTL_ADD/DEL`）。如果一个 epoll fd 被多个线程共享（自己手写的 Reactor、某些 NIO 框架的错误用法、或者把同一个 `EventLoopGroup` 的 selector 跨线程用），就会出现：

- `epoll_wait` 返回的事件处理线程与注册新连接的线程互斥；
- 大量连接建立时（`epoll_ctl ADD` 写锁）所有 `epoll_wait` 被阻塞 → **新连接抖动会传染给老连接的读事件**。

Netty 的模型是「一个 EventLoop 一个 epoll fd 一个线程」，正是为了避开这把锁。反过来，如果监控发现 `ep_poll`/`ep_insert` 附近 wait 很高，先查是不是共享了 selector。

### 3.4 `i_rwsem`：目录操作串行化

VFS 的 `inode->i_rwsem` 在**同一目录下 create/delete/rename** 时是写锁。Java 侧最典型的踩坑：

- 日志/临时文件按时间戳成千上万地写同一个目录；
- 上传服务把文件先落到同一个 `tmp/` 目录再 `rename`；
- Lucene/ES 的段文件写入与删除（ES 自己也吃这个亏，所以有 `async` 删除与目录分级）。

症状是 `open(O_CREAT)`、`rename` 的延迟升高，`perf lock` 里出现 `&type->i_mutex_dir_key` 一类符号（名字随内核版本变化）。**解法不是调内核，是拆目录 / 分桶 / 改文件名前缀到 16 个子目录。**

---

## 四、观测：从 `/proc` 到 `perf lock`

### 4.1 最便宜的三件事

```bash
# 1) 线程到底在等什么：内核栈
cat /proc/<pid>/task/<tid>/stack
cat /proc/<pid>/task/<tid>/wchan     # 只能给一个符号，栈更直观

# 2) 进程/线程状态分布（D 状态是不是很多）
ps -eLo pid,tid,stat,wchan:32,comm | awk '$3 ~ /D/'

# 3) 全局 VM 事件，看看缺页/THP 有没有异常
grep -E "thp_|pgfault|pgmajfault|compact_stall" /proc/vmstat
```

`compact_stall` 一直涨，说明有内存规整（compaction）在抢 `mmap_lock` 写锁，通常和 THP 有关。

### 4.2 `perf lock record` / `report`（经典路线）

```bash
# 采样 30 秒，-G 抓调用栈，-c 只统计指定锁类
perf lock record -G -o /tmp/lock.data -- sleep 30

# 报告：按 wait 总量排序
perf lock report -i /tmp/lock.data --sort wait_total | head -40

# 只看 rwlock 类型
perf lock report -i /tmp/lock.data --lock:rwlock

# 看每次等待的分布（定位是"偶发超长"还是"普遍排队"）
perf lock report -i /tmp/lock.data --sort wait_max
```

输出字段是面试常问的，必须会读：

| 字段 | 含义 | 误读姿势 |
|---|---|---|
| `contended` | 发生竞争的次数 | 只说明撞上了，不说明贵 |
| `acquired` | 真正获取到的次数 | 和 contended 比值看竞争比例 |
| `wait_total` | 全部等待时间之和 | 这是"总额"，会被热点放大 |
| `wait_avg` | 平均等待 | 平均会掩盖长尾 |
| `wait_max` | 最长一次等待 | 抖动看这个 |
| Caller | 竞争发生点的调用栈 | 只有 `-G` 才有，且需要符号 |

**重要限制**：`perf lock record` 的开销不小（每把锁两次探针），生产上只适合短时抓取（30 秒以内）。想常开就得用内核侧统计。

### 4.3 `/proc/lock_stat`（`CONFIG_LOCK_STAT`）

需要内核开启 `CONFIG_LOCK_STAT`（多数发行版的 debug 内核有，生产内核常常没有——这一点面试时要主动说，否则显得没踩过坑）。

```bash
# 打开统计
echo 1 > /proc/sys/kernel/lock_stat
# ... 跑一段时间 ...
cat /proc/lock_stat | head -30    # 按 wait_time_total 排序的输出
echo 0 > /proc/sys/kernel/lock_stat
```

列大概包括 `class name`、`contentions`、`waittime min/avg/max/total`、`acquisitions`。它**没有调用栈**，也没有进程维度，只适合回答「哪一类锁在打」。名字形如 `&mm->mmap_lock`、`sk_lock-AF_INET`、`&type->i_mutex_dir_key`。

### 4.4 新版 `perf lock contention`（更轻）

较新的 perf 提供了聚合形态：

```bash
perf lock contention -a -b -d 10   # -a 全系统，-d 持续 10 秒
perf lock contention -p <pid> -t   # 只看某进程 + 每个线程分列
perf lock contention --lock:rwlock -a
```

它不落盘、直接统计，开销比 `record` 低一个量级，适合先粗筛再决定要不要 `record`。

### 4.5 一个 30 秒判读流程

1. `ps -eLo stat`：D 状态线程多不多？集中在哪个进程？
2. `perf lock contention -a -d 10`：top 的锁类是什么？
3. 命中 `mmap_lock` → 查 `thp_*`、`compact_stall`、是否 `-Xms` 未设满、是否有线程在 `fork`（Java 侧 `ProcessBuilder`）；
4. 命中 `i_rwsem` → 查 `strace -f -e trace=openat,rename,unlink` 的目录分布；
5. 命中 `sk_lock` → 查是否短连接风暴、是否 `SO_REUSEPORT`；
6. 命中 `ep->mtx` → 查 epoll 共享；
7. 再上 `perf lock record -G` 拿栈，确认到具体 syscall。

---

## 五、把 Java 侧证据串起来

内核锁竞争在 Java 侧的「指纹」非常固定，记住这四条：

**指纹一：`strace` 与 `perf` 对不上。** async-profiler 的 CPU 火焰图很平，但 `perf top` 里内核符号占了一大块。这时把 `perf top` 的 `__lock`/`rwsem`/`mutex_lock` 过滤出来，再用 `perf lock` 对号。

**指纹二：线程栈显示 `RUNNABLE` 但没有 Java 栈顶。** `jstack` 里大量线程处于 `RUNNABLE`，`_thread_blocked` 很少，可 `top -H` 看不到对应线程吃 CPU。这不是矛盾——**它们在内核里等锁，不在 runqueue，也不在 Java 的锁队列**。此时用 `cat /proc/<pid>/task/<tid>/stack` 比 jstack 有用。

**指纹三：`/proc/pid/status` 的 `voluntary_ctxt_switches` 暴涨但 CPU 不高。** rwsem 睡眠唤醒会体现在这里；对比 `nonvoluntary` 可排除 CPU 抢占。

**指纹四：JFR 里 `jdk.JavaMonitorEnter`/`jdk.ThreadPark` 事件很稀少，但延迟确实存在。** 说明瓶颈在 JDK 视野之外，直接转向内核观测。

一个真实的排查片段（脱敏）：

```
# perf lock contention -a -t -d 10 | head -5
  contended   total wait     max wait     avg wait         type   caller
      41203      31.42s      1.21s       762.87us        rwsem   mmap_lock
       9012      8.75s       402.11ms     971.20us        spinlock sk_lock-AF_INET
```

`mmap_lock` 占了 78% 的等待总额 —— 接着查：

```bash
grep -E "compact_stall|thp_fault_alloc|thp_collapse_alloc" /proc/vmstat
# compact_stall 240            <- 有规整
```

再确认 JVM 参数：`-Xms4g -Xmx4g` 已设满，那问题就不在堆扩张，而在 THP 折叠与大量文件映射（`MappedByteBuffer`）。把 THP 改为 `madvise` 并把 mmap 大块做池化后，`compact_stall` 停涨，P99 回落。**这类案子 90% 的收益来自参数与结构，而不是「加机器」。**

---

## 六、治理手段：能改应用就别指望调内核

rwsem 的算法参数（自旋次数、交接策略）**没有对外可调 knob**，所以治理只有三个方向：

### 6.1 缩小临界区的持有时间

- **`-Xms == -Xmx`，配合 `-XX:+AlwaysPreTouch`**：让缺页发生在启动期，避免运行期成千上万个线程抢 `mmap_lock` 读锁。代价是启动慢、RSS 立刻到顶，容器里要按 `MaxRAMPercentage` 算好。
- **THP 改成 `madvise`**：大页对 Java 堆的好处不稳定，但 khugepaged 的写锁是可观测的抖动源（细节见 THP 篇）。容器里用 `madvise`，宿主机上至少别用 `always`。
- **不吃 `fork`**：Java 里 `ProcessBuilder` 每次启动子进程都会复制页表（写锁），批处理里频繁起子进程是典型的自伤。
- **目录分桶**：按 `hash % 16` 分子目录，削减 `i_rwsem` 写锁竞争。
- **连接与 selector 不共享**：Netty 保持 one-loop-per-thread；自研 NIO 不要跨线程共用一个 epoll fd。

### 6.2 把写锁变成读锁

- 读多写少的元数据，能用 `RCU`（内核侧）或 `StampedLock` 乐观读（用户态）就别用互斥。
- 文件映射场景优先「只读 mmap 一次、长期复用」，避免反复 `mprotect`。
- 配置热更新用不可变快照 + 原子引用替换（对应 `spring-cloud-refresh-scope-deep-dive.md` 里的快照方案），避免全局读写锁。

### 6.3 换观测而不是换内核

多数团队没有权限换内核，所以把「内核锁指标」接进常规监控更实际：

- `perf lock contention` 定时采样，输出 `lock_class, wait_total, contended` 到 Prometheus（用 `node_exporter` 的 textfile collector 或自研 agent）；
- 告警阈值不要拍脑袋，用基线比较：`wait_total` 的 1 分钟增量超过 7 天同时段 P95 的 1.5 倍；
- 与 Java 侧指标对齐时间窗：GC pause、`jdbc` 延迟、HTTP 5xx 三张图叠在一起看关联。

---

## 七、五个常见追问

**Q1：`perf lock` 和 `perf sched` 有什么区别？**
`perf sched` 看的是调度：runqueue 延迟、上下文切换、迁移；`perf lock` 看的是锁：谁在等哪把锁、等多久。一个线程「等锁」时会睡眠，所以 `perf sched` 里表现为延迟，但归因不到锁对象。两者常常一起用。

**Q2：为什么 `lock_stat` 里 `sk_lock` 的 contended 很高，但业务延迟没变？**
`contended` 是「碰撞次数」，如果每次等待只有几微秒，总额并不大。必须看 `wait_total`/`wait_max`，并且和请求量做归一化。**只报 contended 的监控都是假监控。**

**Q3：`rwsem` 读者真的可以无限并发吗？**
不能。新读者在 `WAITERS` 标志位存在时会被挡住。这是防写者饥饿的设计。所以「读多写少」的系统里，只要有一个写者排队，读者吞吐就会断崖——这就是为什么 `/proc/sys/vm/drop_caches`、`sysctl -w`、`echo 1 > compact_memory` 这类操作会在生产上造成尖刺。

**Q4：Java 线程 D 状态一定是 IO 吗？**
不是。D 是不可中断睡眠，等 IO、等 `rwsem`、等 `mutex`、等 `jbd2` 提交、等 `writeback` 都会是 D。区分方法：`/proc/<tid>/stack` 看栈顶，`/proc/<tid>/wchan` 看符号，`perf lock` 看锁类。**「D 状态 = 磁盘慢」是运维里最常见的一句话，也是最容易错的一句话。**

**Q5：怎么解释「加了线程反而更慢」？**
两条路径都会踩：一是用户态锁竞争（futex 篇），二是内核锁竞争——线程越多，对同一把 `mmap_lock`/`sk_lock`/`i_rwsem` 的碰撞概率越高，等待时间是非线性上升的。更隐蔽的是**锁交接**：写者交接后读者要等整段写临界区，线程数上去了只会让队列更长，而不是让吞吐更高。

---

## 八、速查表

| 现象 | 优先怀疑的锁 | 一条命令 | 治理方向 |
|---|---|---|---|
| 启动/扩容锯齿，CPU 不低 | `mmap_lock` | `grep compact_stall /proc/vmstat` | `-Xms=-Xmx`、PreTouch、THP=madvise |
| 新连接抖动传染老连接 | `ep->mtx` | `perf lock contention --lock:rwlock` | 拆 epoll，一 loop 一线程 |
| 打开/重命名文件慢 | `i_rwsem` | `strace -e openat,rename` | 目录分桶、文件复用 |
| 小包高并发、软中断高 | `sk_lock-AF_INET` | `perf lock report --lock:rwlock` | 连接复用、REUSEPORT、批量化 |
| 周期性全局停顿 | `jbd2`/`writeback` | `cat /proc/PID/stack` | 控制 fsync 频率、写合并（fsync 篇） |
| 线程 D 状态多 | 以上任意 | `ps -eLo stat,wchan` | 先归因，再动参数 |

一句话总结：**应用层的锁看 jstack，内核层的锁看 `perf lock`；Java 线程的 RUNNABLE 不等于在跑，D 状态也不等于磁盘慢。** 把这两层分开，绝大多数「CPU 有余量但延迟抖」的案子都能落地归因。
