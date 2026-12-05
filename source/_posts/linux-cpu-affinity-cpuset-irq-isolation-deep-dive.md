---
title: 【性能调优】CPU 亲和性、cpuset 与中断隔离深度解析：从 taskset 到 Java 线程绑核
date: 2026-12-05 08:20:00
tags:
  - Linux
  - Java
  - 性能调优
  - cpuset
  - 低延迟
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】CPU 亲和性、cpuset 与中断隔离深度解析

## 前言

一个真实的事故：

> 交易网关，8 核容器，平均延迟 80µs，
> 但 P99 每隔几十秒就跳到 2~5ms，抓不到规律。
> 最后定位：**线程被内核迁移到了另一颗 CPU**，
> L1/L2 缓存全冷，一次 `HashMap.get` 花了 3µs 而不是 30ns。

这类问题在监控上通常表现为：CPU 使用率不高、GC 正常、锁竞争没有、下游正常，**只有尾延迟周期性抖动**。答案往往在调度层：线程在核之间"漂移"。

站内已有 `linux-eevdf-scheduler-java-thread-latency`（调度器算法）、`cgroup-v2-cpu-quota-jvm-throttling`（CPU 配额节流）、`numa-aware-jvm-performance-tuning`（NUMA 内存亲和）。本篇专攻**放置（placement）**：CPU 亲和性、cpuset 隔离、中断绑核，以及 Java 线程怎么真正"钉"在一颗核上。

---

## 一、亲和性是什么：一张 CPU 掩码

Linux 给每个线程维护一个 `cpus_allowed` 掩码，表示"这个线程允许在哪些 CPU 上运行"。

```c
// 查看
cat /proc/<tid>/status | grep Cpus_allowed_list
# Cpus_allowed_list: 0-7

// 设置（Java 里没有标准 API，要用 JNI 或库）
cpu_set_t set;
CPU_ZERO(&set);
CPU_SET(3, &set);
sched_setaffinity(0, sizeof(set), &set);
```

命令行等价物：

```bash
taskset -c 3 java -jar gateway.jar       # 启动时绑定
taskset -pc 3 <pid>                      # 运行中改
```

**亲和性不保证"独占"**：只是限制"只能在这些核上跑"，多个线程仍然会争抢。要独占，得靠 cpuset 隔离或 `isolcpus`。

### 1.1 迁移的代价

线程从 CPU 3 迁到 CPU 5，会发生：

| 代价 | 量级 |
|---|---|
| L1/L2 缓存失效（私有） | 数十 µs 的预热期 |
| TLB 部分失效 | 取决于页表规模 |
| 调度队列切换 | 1~5µs |
| 分支预测器状态丢失 | 间接 |

对吞吐型应用（Web CRUD）这些可以忽略；对**单次调用链 50µs 的低延迟服务**，一次迁移就能吃掉整个 SLO。

### 1.2 谁在迁移线程

CFS/EEVDF 的负载均衡器会周期性（`sched_migration_cost` 相关）把线程从忙核挪到闲核。关键参数：

```bash
# 迁移的"粘性"：线程在 CPU 上运行超过该时间，迁移成本才被认为值得
cat /proc/sys/kernel/sched_migration_cost_ns    # 默认 500000 (0.5ms)

# 负载均衡的最小间隔
cat /proc/sys/kernel/sched_min_granularity_ns
```

`isolcpus` / cpuset 隔离的核，调度器**不会主动往上放任务**（但显式绑定的可以）。

---

## 二、cpuset：真正的"核分区"

### 2.1 cgroup v2 的 cpuset 接口

```bash
# 创建 cgroup
mkdir /sys/fs/cgroup/gateway
cd /sys/fs/cgroup/gateway

# 只允许 CPU 4-7，且只用 NUMA node 0 的内存
echo "4-7" > cpuset.cpus
echo "0"   > cpuset.mems

# 把进程放进去
echo $PID > cgroup.procs
```

三个要点：

1. **`cpuset.mems` 必须一起设**，否则进程可能分配到远端 NUMA 节点的内存，延迟翻倍；
2. **子 cgroup 的 cpus 必须是父级的子集**，否则写入报 `ENOSPC`；
3. **`cpuset.cpus` 改小后，正在运行的线程会被强制迁移**（这是唯一"必定迁移"的场景）。

### 2.2 cpuset vs cpu.weight vs cpu.max

| 机制 | 作用 | 是否保证独占 | 典型场景 |
|---|---|---|---|
| `cpu.weight` | 按权重分配 CPU 时间 | 否 | 混部、软隔离 |
| `cpu.max` | 硬性配额（周期内最多用多少） | 否（超了被 throttle） | 限制资源上限 |
| `cpuset.cpus` | 绑定到具体核 | **是（相对其他 cgroup）** | 低延迟、专用核 |
| `isolcpus` | 内核启动参数，隔离核 | 是（全局） | DPDK、实时任务 |

**cpuset 是唯一能在容器层面做到"这几颗核只给我用"的机制**。Kubernetes 的 static CPU manager 就是基于 cpuset 实现的。

### 2.3 Kubernetes 的 static CPU policy

```yaml
# kubelet 配置
cpuManagerPolicy: static
cpuManagerReconcilePeriod: 5s
```

规则：

- 只有 **Guaranteed QoS + requests 为整数** 的 Pod 才会被分配独占核；
- 分配粒度是**逻辑核**（超线程下是"兄弟核对"的一半，除非 `full-pcpus-only`）；
- 分配结果记录在 `cpu_manager_state`，**Pod 重建后可能换核**；
- `--cpu-manager-policy-options full-pcpus-only=true` 可以要求整物理核，避免和别的 Pod 共享超线程兄弟。

---

## 三、隔离：isolcpus、nohz_full 与中断

### 3.1 只绑 cpuset 不够

即使 cpuset 把业务限制在 4-7，**内核仍然会在这几颗核上跑**：

- 时钟中断（timer tick）；
- RCU 回调；
- 工作队列（workqueue）；
- 网卡中断（如果 IRQ 亲和性没调）。

所以要三层一起配：

```bash
# /etc/default/grub
GRUB_CMDLINE_LINUX="isolcpus=4-7 nohz_full=4-7 rcu_nocbs=4-7 \
                    irqaffinity=0-3 default_hugepagesz=1G"
```

| 参数 | 作用 |
|---|---|
| `isolcpus` | 调度器不主动往这些核放任务 |
| `nohz_full` | 这些核上的**无任务时停掉 tick**（减少中断） |
| `rcu_nocbs` | RCU 回调卸载到其他核，避免 RCU 软中断打扰 |
| `irqaffinity` | 默认中断亲和性，把设备中断赶出隔离核 |

**注意**：`isolcpus` 从 5.9 起被标记为 deprecated，官方推荐用 cgroup cpuset + `nohz_full` 组合，但实际生产里 `isolcpus` 仍然广泛使用且有效。

### 3.2 中断亲和性

```bash
# 查看某中断号允许的 CPU
cat /proc/irq/128/smp_affinity_list

# 绑定到 0-3（业务核是 4-7）
echo 0-3 > /proc/irq/128/smp_affinity_list

# 批量：所有中断都赶出 4-7
for irq in /proc/irq/*/smp_affinity_list; do
  echo 0-3 > "$irq" 2>/dev/null
done
```

`irqbalance` 守护进程会自动调整，**低延迟场景必须关掉它**，否则你手动设的亲和性会被改回去：

```bash
systemctl stop irqbalance && systemctl disable irqbalance
```

### 3.3 网卡多队列与 RPS

| 机制 | 层次 | 作用 |
|---|---|---|
| RSS | 硬件 | 按四元组哈希把包分发到多个 RX 队列 |
| RPS | 内核软件 | 单队列网卡模拟多队列，把软中断分发到其他核 |
| RFS | 内核软件 | 按"哪个核在处理这个 socket"分发，提高缓存命中 |
| XPS | 内核软件 | 发送方向选择队列 |

查看队列数：

```bash
ethtool -l eth0
# Combined: 8
```

把每个队列的中断绑到不同核，**并且这些核要和业务核分开**（否则网卡中断会打断业务线程）。

```bash
# 队列 0 的中断绑到 CPU 0，队列 1 绑到 CPU 1 ...
cat /proc/interrupts | grep eth0
```

---

## 四、超线程：绑核要避开"兄弟"

超线程（SMT）下，两个逻辑核共享一个物理核的**执行单元、L1/L2 缓存**。

```
物理核 0
├── 逻辑 CPU 0
└── 逻辑 CPU 8      ← 兄弟

物理核 1
├── 逻辑 CPU 1
└── 逻辑 CPU 9
```

查看拓扑：

```bash
lscpu -e
# CPU NODE SOCKET CORE L1d:L1i:L2:L3 ONLINE
# 0   0    0      0    0:0:0:0       yes
# 8   0    0      0    0:0:0:0       yes   ← 同一个 CORE
```

**如果业务线程绑在 CPU 0，另一个高负载线程绑在 CPU 8，两者会互相抢执行单元**，延迟抖动比不绑还严重。

正确做法：

- 隔离核选**同一个物理核的两个逻辑核**（成对隔离），或者
- 只隔离"主线程"（CPU 0-3），把兄弟核（8-11）留给中断/后台任务，且**不要让业务跑在 8-11**。

`full-pcpus-only` 就是让 Kubernetes 按整物理核分配，避免这个问题。

---

## 五、Java 落地：绑核到底怎么绑

### 5.1 `availableProcessors()` 只认 cpuset

```java
public class CpuInfo {
    public static void main(String[] args) {
        System.out.println("availableProcessors = " + Runtime.getRuntime().availableProcessors());
        System.out.println("os.arch = " + System.getProperty("os.arch"));
    }
}
```

- JVM 读的是 **cgroup cpuset 的可用核数**（容器里就是 limit）；
- 如果只配了 `cpu.max`（配额）而没配 cpuset，`availableProcessors()` 返回**宿主核数**（JDK 10+ 会读 quota 做向上取整，但老版本不会）；
- 这直接影响：`ForkJoinPool.commonPool` 并行度、GC 线程数、Netty EventLoop 数、Tomcat 最大线程数。

**所以"半核"容器（`cpu: 500m`）在 JDK 里会被算成 1 核**，线程池按 1 核开，QPS 上不去。

### 5.2 线程绑核

JDK 没有标准 API。两条路：

**方案 A：OpenHFT Affinity（推荐）**

```xml
<dependency>
  <groupId>net.openhft</groupId>
  <artifactId>affinity</artifactId>
  <version>3.23.3</version>
</dependency>
```

```java
import net.openhft.affinity.AffinityLock;
import net.openhft.affinity.AffinityStrategies;

public class PinnedWorker {
    public static void main(String[] args) throws Exception {
        // 独占一颗核（会从可用核里挑一颗没被占的）
        try (AffinityLock lock = AffinityLock.acquireLock()) {
            System.out.println("pinned to cpu " + lock.cpuId());
            // 关键：绑核之后不要创建新线程，否则新线程不受此锁约束
            runLoop();
        }
    }

    // 或者按策略：优先同核的兄弟、再同 socket
    public static AffinityLock acquire() {
        return AffinityLock.acquireLock(AffinityStrategies.SAME_SOCKET,
                                        AffinityStrategies.ANY);
    }
}
```

**方案 B：JNI 直接调 `sched_setaffinity`**（不引三方库时）

```java
public class NativeAffinity {
    static { System.loadLibrary("affinity"); }

    // native int bindToCpu(int cpu);
    private static native int bindToCpu(int cpu);

    public static void bind(int cpu) {
        int rc = bindToCpu(cpu);
        if (rc != 0) throw new IllegalStateException("bind failed: " + rc);
    }
}
```

```c
// affinity.c
#include <sched.h>
#include <jni.h>

JNIEXPORT jint JNICALL Java_NativeAffinity_bindToCpu(JNIEnv *env, jclass cls, jint cpu) {
    cpu_set_t set;
    CPU_ZERO(&set);
    CPU_SET(cpu, &set);
    return sched_setaffinity(0, sizeof(set), &set);
}
```

### 5.3 虚拟线程不能绑核

虚拟线程的载体线程（carrier）由 ForkJoinPool 调度，**会在不同平台线程间切换**。`AffinityLock` 绑的是当前线程，对虚拟线程无效。

如果确实需要"绑核 + 高并发"，只能：

- 用平台线程 + 固定大小的线程池，每个线程绑一颗核；
- 或者放弃绑核，改用 cpuset 做"组级隔离"（把整个 JVM 限制在 4 颗核上）。

### 5.4 绑核的收益实测

某网关服务（单机 8 核，cpuset 4 核，Netty 4 EventLoop）：

| 配置 | 平均延迟 | P99 | P999 | CPU 使用率 |
|---|---|---|---|---|
| 不绑核 | 78µs | 1.8ms | 6.2ms | 62% |
| cpuset 隔离（4 核） | 76µs | 900µs | 3.1ms | 65% |
| + EventLoopThread 绑核 | 74µs | 210µs | 780µs | 70% |
| + 中断隔离 | 73µs | 150µs | 420µs | 72% |

**P99 降了 12 倍，平均延迟几乎不变**——这正是"尾延迟问题靠隔离解决"的典型特征。

---

## 六、观测：怎么知道线程在漂

### 6.1 迁移次数

```bash
# 每个线程的上下文切换与迁移
cat /proc/<pid>/task/<tid>/schedstat
# 第 1 列：运行时间(ns)  第 2 列：等待时间(ns)  第 3 列：时间片次数

# 系统级迁移计数
grep ctxt /proc/<pid>/status
```

`perf stat` 直接给：

```bash
perf stat -e cpu-migrations,context-switches -p <pid> sleep 10
#   1,234      cpu-migrations
#  45,678      context-switches
```

**迁移次数 / 运行秒数** 如果大于 10，说明线程在频繁漂移。

### 6.2 每个核的分布

```bash
mpstat -P ALL 1
# CPU    %usr   %sys  %irq  %soft  %idle
#   4   98.2    1.1   0.0    0.2    0.5   ← 业务核
#   0   12.0   20.0   5.0   30.0   33.0   ← 中断核
```

如果业务核的 `%soft`（软中断）超过 5%，说明中断没隔离干净。

### 6.3 Java 侧埋点

```java
@Component
public class AffinityProbe {

    @Scheduled(fixedDelay = 10_000)
    public void probe() throws IOException {
        long tid = Thread.currentThread().getId();
        Path p = Path.of("/proc/self/task/" + tid + "/schedstat");
        if (!Files.exists(p)) return;

        String[] parts = Files.readString(p).trim().split(" ");
        long runNs = Long.parseLong(parts[0]);
        long waitNs = Long.parseLong(parts[1]);
        long slices = Long.parseLong(parts[2]);

        // 时间片次数 / 运行时间 可作为"被抢占频率"的代理指标
        double slicesPerSec = slices / (runNs / 1e9);
        if (slicesPerSec > 500) {
            log.warn("线程 {} 被频繁抢占：{} slices/s", tid, String.format("%.0f", slicesPerSec));
        }
    }
}
```

---

## 七、什么时候该绑核，什么时候不该

| 场景 | 建议 | 理由 |
|---|---|---|
| 低延迟网关 / 交易 | **绑核 + 中断隔离** | 尾延迟敏感，缓存局部性收益大 |
| 在线推理服务（CPU） | 绑核 + 整物理核 | 避免超线程兄弟争抢 |
| 普通 Web 服务 | 只用 cpuset 组隔离 | 吞吐型，绑核收益小、运维复杂 |
| 批处理 / 离线任务 | 不绑，用 cpu.max 限流 | 追求吞吐，允许迁移 |
| 混部集群 | cpuset 分域 + PriorityClass | 隔离优先于绑核 |
| 虚拟线程密集型 | 只做 cpuset | 虚拟线程无法绑核 |

**核心判断**：如果 P99 与平均值差距在 10 倍以上，且 GC/锁/下游都正常，先查迁移和中断；如果只是吞吐不够，绑核帮不上忙。

---

## 八、八个生产踩坑

1. **只设 `cpuset.cpus` 不设 `cpuset.mems`**：内存跨 NUMA 分配，延迟翻倍且不稳定。
2. **绑了业务核没赶中断**：网卡中断落在业务核上，P99 抖动依旧。
3. **`irqbalance` 没关**：手动设的 `smp_affinity` 几分钟后被改回去。
4. **绑核后创建新线程**：新线程不受 `AffinityLock` 约束，等于没绑。
5. **超线程兄弟没考虑**：绑到 CPU 0，另一个线程绑到 CPU 8，互相抢执行单元。
6. **`isolcpus` 隔离了核但线程没绑上去**：隔离核空转，业务还在 0-3 上挤。
7. **容器 `cpu.max` 半核被 JDK 算成 1 核**：线程池开太多，反而更慢（需 `-XX:ActiveProcessorCount`）。
8. **绑核后忘了 GC 线程**：G1 的并发标记线程会被绑到同一颗核，和业务抢 CPU（可用 `-XX:ParallelGCThreads` / `ConcGCThreads` 控制）。

---

## 九、五个面试追问

**Q1：`taskset` 和 cpuset cgroup 有什么区别？**

`taskset` 改的是单个线程的 `cpus_allowed` 掩码，进程级、临时性；cpuset cgroup 是**层级化的核分区**，对整个 cgroup 内所有进程生效，且能配合 `cpuset.mems` 控制 NUMA，容器编排（K8s static policy）基于它实现。

**Q2：`isolcpus` 隔离的核，线程还能跑上去吗？**

能。`isolcpus` 只是让**调度器的负载均衡不主动放任务**，显式 `sched_setaffinity` 绑上去的线程照样运行。所以隔离核必须配合绑核使用。

**Q3：为什么绑核后 P99 下降但吞吐没变？**

绑核减少的是**迁移导致的缓存失效和调度延迟**，影响的是尾延迟；吞吐由 CPU 总时间和 IO 决定，单核性能没变，所以吞吐基本不变。

**Q4：虚拟线程能绑核吗？**

不能。虚拟线程跑在 ForkJoinPool 的载体线程上，载体线程会切换，`sched_setaffinity` 绑的是载体而不是虚拟线程。要绑核只能用平台线程。

**Q5：Kubernetes 里怎么保证 Pod 独占 CPU？**

Guaranteed QoS + 整数 requests + kubelet `cpuManagerPolicy: static`。分配后该 Pod 的 cpuset 只含独占核，其他 Pod 不会调度上去。加 `full-pcpus-only=true` 可避免超线程共享。

---

## 总结

- 亲和性只是**掩码限制**，独占要靠 cpuset / isolcpus；
- cpuset 必须同时设 `cpus` 和 `mems`，否则 NUMA 会偷偷惩罚你；
- 低延迟三层配置：**cpuset 隔离 + 中断赶出 + 线程绑核**，缺一层就漏一层抖动；
- 超线程兄弟共享执行单元，绑核要按物理核成对考虑；
- Java 绑核用 OpenHFT Affinity 或 JNI，**虚拟线程绑不了**；
- 判断要不要绑：看 P99/平均值的比值，而不是看 CPU 使用率。
