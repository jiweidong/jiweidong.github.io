---
title: 【云原生底层】Linux Namespace 深度解析：容器隔离边界、pivot_root 与 Java 进程的八个陷阱
date: 2026-12-06 08:10:00
tags:
  - Linux
  - Namespace
  - 容器
  - Docker
  - Java
categories:
  - 性能调优
author: 东哥
---

# 【云原生底层】Linux Namespace 深度解析：容器隔离边界、pivot_root 与 Java 进程的八个陷阱

## 前言

“容器就是轻量级虚拟机”——这句话不能算错，但会误导人。容器没有自己的内核，也没有硬件虚拟化；它只是**一组被内核隔离的进程**。隔离靠三样东西：

1. **Namespace**：决定“看得见什么”（PID、网络、挂载、用户……）；
2. **Cgroup**：决定“能用多少”（CPU、内存、IO）；
3. **rootfs + capabilities + LSM**：决定“能改什么”（文件系统、权限、安全策略）。

其中 Namespace 是最容易被“会用 Docker 但讲不清原理”的工程师忽略的一层。它直接解释了很多线上怪现象：

- 为什么容器里的 Java 进程收到 `docker stop` 不退出？
- 为什么宿主机 `jstack` 连不上容器里的 JVM？
- 为什么 `Runtime.availableProcessors()` 在容器里返回 64，但 limit 只有 2 核？
- 为什么容器里 `ps` 只看到几个进程，但宿主机能看到全部？

本文把 8 种 Namespace 逐个拆开，讲清隔离边界、逃逸面和 Java 进程的实际影响。

---

## 一、8 种 Namespace 一览

Linux 目前有 8 种 Namespace（截至 6.x）：

| Namespace | 隔离内容 | 典型标志 | Docker 默认 |
|---|---|---|---|
| Mount (mnt) | 挂载点、文件系统视图 | `/proc/pid/ns/mnt` | 开启 |
| PID | 进程 ID、进程树 | `/proc/pid/ns/pid` | 开启 |
| Network (net) | 网卡、路由、端口、iptables | `/proc/pid/ns/net` | 开启 |
| IPC | System V IPC、POSIX 消息队列 | `/proc/pid/ns/ipc` | 开启 |
| UTS | 主机名、域名 | `/proc/pid/ns/uts` | 开启 |
| User | UID/GID 映射、capabilities | `/proc/pid/ns/user` | 默认关闭 |
| Cgroup | cgroup 根目录视图 | `/proc/pid/ns/cgroup` | 开启 |
| Time | CLOCK_MONOTONIC/BOOTTIME 偏移 | `/proc/pid/ns/time` | 默认关闭 |

“Docker 默认关闭”的两项很关键：

- **User namespace 默认关闭**：容器内的 root 在宿主机上仍然是 root（只是 capabilities 被削减）。这是容器逃逸危害大的根源之一。
- **Time namespace 默认关闭**：容器和宿主机共享时钟偏移，做时间相关测试时要注意。

---

## 二、Mount Namespace：容器文件系统的真相

### 2.1 不是 chroot，而是 pivot_root

很多人以为容器用 `chroot` 切换根目录。实际上 Docker/containerd 用的是 `pivot_root`：

- `chroot` 只改变进程看到的“根”，但**不改变进程的当前工作目录和已打开的 fd**。如果进程还持有旧根的 fd，或者有 `CAP_SYS_CHROOT`，可以轻易逃出去。
- `pivot_root` 会把旧根挂到新根下的一个目录（通常是 `.pivot_root`），然后 `umount` 掉，**真正把旧根从命名空间里摘除**。

伪代码：

```c
mount("none", "/newroot", NULL, MS_REC | MS_PRIVATE, NULL);
pivot_root("/newroot", "/newroot/.oldroot");
chdir("/");
umount2("/.oldroot", MNT_DETACH);
```

### 2.2 挂载传播（mount propagation）

Mount namespace 之间还有“传播”关系：

| 类型 | 行为 |
|---|---|
| `shared` | 挂载事件双向传播 |
| `slave` | 只从主命名空间接收，不反向传播 |
| `private` | 完全不传播 |
| `unbindable` | 不可被 bind mount |

Docker 默认把容器内的挂载设为 `slave`，所以宿主机新挂载的盘会出现在容器里（取决于配置），但容器内的挂载不会影响宿主机。K8s 挂 ConfigMap/Secret 时，依赖的就是这套传播机制来做热更新。

### 2.3 对 Java 的影响

- 容器内 `/tmp` 通常是独立的 tmpfs 或 overlay 层，**PerfData 文件、临时文件、堆转储都落在容器层**，容器一删就没了；
- 如果根文件系统只读，JVM 创建 `/tmp/hsperfdata_*` 会失败，`jps`/`jstat` 直接失效；
- 挂载 `hostPath` 时，容器内看到的 UID/GID 是宿主机视角，非 root 容器写宿主机目录经常遇到权限问题。

---

## 三、PID Namespace：PID 1 的特殊性

### 3.1 容器里的 PID 1

在新的 PID namespace 里，第一个进程的 PID 是 1。它有两个特殊行为：

1. **没有默认信号处理**：内核不会对 PID 1 施加“默认动作”。也就是说，如果 PID 1 没有注册 `SIGTERM` 处理器，`docker stop` 发的 `SIGTERM` 会被**直接忽略**，等 10 秒后 `SIGKILL`。
2. **负责回收孤儿进程**：PID 1 要 `wait()` 收养的孤儿进程，否则会产生僵尸。

这解释了一个经典问题：**Java 应用直接作为容器入口（PID 1）时，`docker stop` 很慢甚至超时**。因为 JVM 对 `SIGTERM` 有默认的 shutdown hook 处理，通常会退出；但如果应用自己捕获了信号又没正确退出，或者用了 `exec` 方式不对，就会卡住。

正确做法：

- 用 `tini`、`dumb-init` 作为 PID 1，或者 Docker 的 `--init`；
- Java 侧注册 shutdown hook，确保在 `SIGTERM` 后完成优雅停机；
- 设置合理的 `terminationGracePeriodSeconds`，给足在途请求处理时间。

### 3.2 宿主机看不到容器内的 PID

容器内的 `ps` 只显示本 namespace 的进程；宿主机能看到全部，但 PID 是宿主机的。于是：

```bash
# 容器内
jps
# 1234 JarLauncher

# 宿主机
jps
# 找不到 1234，因为宿主机上是 56789
```

宿主机上可以通过 `/proc/<host-pid>/status` 的 `NSpid` 字段看到映射关系：

```text
NSpid: 56789 1234
```

表示宿主机 PID 56789，容器内 PID 1234。

### 3.3 Java attach 为什么经常失败

`jcmd`、`jstack`、Arthas 都依赖 attach 机制：在目标进程的 `/tmp` 下创建 `.attach_pid<pid>` 文件，然后发 `SIGQUIT`。这套机制要求：

- 调用方和目标进程在**同一个 PID namespace**（否则 PID 对不上）；
- 能访问目标的 `/proc/<pid>` 和 `/tmp`；
- 用户权限一致（或同组）。

所以：

- 宿主机 `jcmd <host-pid>` 有时能成功，因为 attach 走的是宿主机 PID 和宿主机的 `/proc`；
- 但容器内 `jcmd` 看不到宿主机上的 JVM；
- K8s 里推荐 `kubectl exec` 进容器执行，不要在节点上猜 PID。

---

## 四、Network Namespace：每个容器一套网络栈

Network namespace 隔离：

- 网卡（veth pair 的一端在容器内）；
- 路由表、ARP 表；
- iptables/nftables 规则；
- 端口空间（容器内 80 和宿主机 80 不冲突）；
- `/proc/net`、`/sys/class/net` 视图。

几个容易踩的点：

1. **`localhost` 是容器自己的**，不是宿主机的；
2. **容器内看到的 `eth0` 是 veth**，MTU 通常 1500，跨 VXLAN 时可能是 1450，大包会被丢；
3. **`SO_REUSEPORT` 在容器内正常工作**，但多容器共享同一个 Service 端口时，靠的是 kube-proxy/iptables 的 DNAT，不是内核层的 reuseport；
4. **conntrack 表是宿主机级的**，容器数量多时容易打满，表现是“偶发超时而不是拒绝”。

Java 侧的典型影响：

- `InetAddress.getLocalHost()` 在容器里可能返回容器主机名，解析失败时启动很慢；
- 服务注册时注册了容器 IP，跨节点调用需要 CNI 路由；
- 连接池的 `keepAlive` 和 LB 的空闲超时不匹配，会出现偶发 `Connection reset`。

---

## 五、User Namespace：最容易被忽视的隔离

User namespace 允许把容器内的 UID 映射到宿主机的非特权 UID：

```text
容器内 root (0) → 宿主机 100000
```

好处：

- 容器内 root 在宿主机上没有特权；
- 可以安全地给容器分配“假 root”；
- 配合 `userns-remap`、rootless 容器。

代价：

- 文件权限映射复杂，挂载宿主机目录时经常“明明是 root 却写不了”；
- 某些需要真实 `CAP_SYS_ADMIN` 的操作不可用；
- 与部分存储驱动、设备直通不兼容。

Docker 默认**不开启** user namespace，所以容器内 root 在宿主机上仍是 root（但 capabilities 被削减）。这意味着：

- 如果容器逃逸，攻击者直接拿到宿主机 root；
- 单纯依赖“容器内不是 root”来做安全隔离是不够的。

生产建议：

- 开启 `userns-remap` 或使用 rootless 容器；
- 容器内用非 root 用户运行 Java 进程（`USER 10001`）；
- 配合 `readOnlyRootFilesystem`、`allowPrivilegeEscalation: false`、`capabilities.drop: ALL`。

---

## 六、Cgroup Namespace 与 Time Namespace

### 6.1 Cgroup Namespace

Cgroup namespace 让容器内看到的 cgroup 根是“自己的”，而不是宿主机的完整层级。作用是：

- 防止容器内进程看到宿主机其他 cgroup；
- 让容器内的 `/proc/self/cgroup` 显示 `/`，而不是 `/kubepods/...`；
- 简化容器内监控工具的路径处理。

对 Java 的影响：`-XX:+UseContainerSupport` 读取 cgroup 限额时，走的是内核接口，不受 cgroup namespace 的“视图”影响；但你自己写脚本解析 `/proc/self/cgroup` 时，要注意容器内外路径不同。

### 6.2 Time Namespace

Time namespace 允许容器拥有独立的 `CLOCK_MONOTONIC` 和 `CLOCK_BOOTTIME` 偏移。用途：

- 迁移/快照恢复后保持时间连续；
- 测试时间相关逻辑；
- 避免容器内进程感知宿主机时钟调整。

Docker 默认不开启。对 Java 的影响：

- `System.nanoTime()` 走 `CLOCK_MONOTONIC`，通常不受影响；
- `System.currentTimeMillis()` 走 `CLOCK_REALTIME`，time namespace 也不隔离它；
- 做时间旅行测试需要额外工具，不能只靠 namespace。

---

## 七、Java 进程的八个实际陷阱

### 陷阱 1：PID 1 不响应 SIGTERM

前面讲过。解决：用 init 进程，或确保 JVM 注册了 shutdown hook 并能退出。

### 陷阱 2：`availableProcessors()` 返回宿主机核数

老版本 JDK（8u191 之前）不感知 cgroup CPU limit，会按宿主机核数创建线程池，导致容器内线程过多、上下文切换爆炸。JDK 10+ 默认 `UseContainerSupport`，但仍要注意：

- `cpu.max` 是 quota/period，JVM 用 `ceil(quota/period)` 推导；
- `500m` 会被算成 1 核，不是 0.5；
- `ActiveProcessorCount` 可以显式覆盖。

### 陷阱 3：`/proc` 是容器视图

容器内读 `/proc/meminfo` 看到的是宿主机内存（除非用 lxcfs 等工具），所以自定义内存监控脚本会误判。Java 的 `OperatingSystemMXBean.getTotalMemorySize()` 在支持容器感知的 JDK 上返回 cgroup limit，但并非所有指标都如此。

### 陷阱 4：`jstack` 在宿主机上 attach 失败

原因：PID namespace 不同、`/tmp` 不同、权限不同。解决：进容器执行，或用 `nsenter` 进入目标 namespace。

### 陷阱 5：`/tmp` 不共享导致工具链断裂

宿主机上的 `jcmd` 和容器内 JVM 的 `/tmp` 不是同一个，attach 文件找不到。K8s 里常见的“Sidecar 诊断容器”方案，需要共享 `process` namespace 和 `/tmp` 卷。

### 陷阱 6：hostPath 的 UID 映射

非 root 容器写 hostPath 目录时，UID 不匹配导致 `Permission denied`。解决：`fsGroup`、initContainer 改权限、或直接用 CSI 驱动。

### 陷阱 7：网络 namespace 导致服务注册错误

容器注册了自己的 IP，但跨节点不可达（CNI 配置错误），表现为“注册成功但调用超时”。排查：`ip route`、`traceroute`、CNI 插件日志。

### 陷阱 8：Time namespace 与定时任务

如果开启了 time namespace，容器内 `date` 和宿主机可能不一致，定时任务、证书过期判断、JWT 过期校验都会受影响。排查时先确认 `lsns -t time`。

---

## 八、观测与调试命令

```bash
# 查看进程的所有 namespace
lsns -p <pid>

# 查看当前 shell 的 namespace
ls -l /proc/self/ns/

# 进入目标进程的 mount/pid/net namespace
nsenter -t <pid> -m -p -n -- /bin/sh

# 查看 PID 映射
grep NSpid /proc/<host-pid>/status

# 查看容器内 cgroup
cat /proc/self/cgroup

# 查看挂载传播
findmnt -o TARGET,PROPAGATION
```

Java 侧可以写一个启动自检，打印关键隔离信息：

```java
import java.lang.management.ManagementFactory;
import java.nio.file.*;

public class ContainerSelfCheck {
    public static void main(String[] args) throws Exception {
        System.out.println("pid=" + ProcessHandle.current().pid());
        System.out.println("cpus=" + Runtime.getRuntime().availableProcessors());
        System.out.println("maxHeap=" + Runtime.getRuntime().maxMemory() / 1024 / 1024 + "MB");

        String status = Files.readString(Path.of("/proc/self/status"));
        status.lines()
              .filter(l -> l.startsWith("NSpid:") || l.startsWith("CapEff:"))
              .forEach(System.out::println);

        String cgroup = Files.readString(Path.of("/proc/self/cgroup"));
        System.out.println("cgroup=" + cgroup.trim());

        System.out.println("uptimeMs=" + ManagementFactory.getRuntimeMXBean().getUptime());
    }
}
```

输出示例：

```text
pid=1
cpus=2
maxHeap=1024MB
NSpid: 1
CapEff: 00000000a80425fb
cgroup=0::/
```

如果 `pid=1`，说明 Java 是容器 init，要特别注意信号处理；如果 `cpus` 和 limit 不符，检查 `ActiveProcessorCount`。

---

## 九、面试追问

**Q1：容器和虚拟机的本质区别是什么？**

虚拟机通过 Hypervisor 虚拟硬件，每台 VM 有独立内核；容器共享宿主机内核，通过 namespace 做视图隔离、cgroup 做资源限制、rootfs 做文件系统隔离。容器启动快、开销小，但隔离强度弱于 VM，内核漏洞可能影响所有容器。

**Q2：为什么 `docker stop` 有时要等 10 秒？**

`docker stop` 先发 `SIGTERM`，等待默认 10 秒，再发 `SIGKILL`。如果容器 PID 1 没有正确处理 `SIGTERM`（比如 Java 进程捕获了但没退出，或者用了 shell 作为 PID 1 而 shell 不转发信号），就会等到超时。

**Q3：`chroot` 和 `pivot_root` 的区别？**

`chroot` 只改变根目录视图，不改变已打开的 fd 和当前工作目录，容易被逃逸；`pivot_root` 把旧根挂到新根下再卸载，真正把旧根从 namespace 摘除，是容器运行时的标准做法。

**Q4：User namespace 默认关闭有什么风险？**

容器内 root 在宿主机上仍是 root（capabilities 被削减），一旦逃逸，攻击者直接获得宿主机 root 权限。开启 userns-remap 或 rootless 容器可以把容器内 root 映射到宿主机非特权 UID，降低逃逸危害。

**Q5：为什么宿主机 `jstack` 连不上容器里的 JVM？**

attach 机制依赖 PID namespace、`/proc/<pid>` 和 `/tmp`。宿主机和容器 PID 不同、`/tmp` 不共享、权限不一致都会导致失败。正确做法是 `kubectl exec` 进容器执行，或用 `nsenter` 进入目标 namespace。

---

## 十、小结

- 容器 = namespace（看得见什么）+ cgroup（能用多少）+ rootfs/capabilities/LSM（能改什么）；
- 8 种 namespace 中，user 和 time 默认不开启，是安全与时间语义的盲区；
- `pivot_root` 不是 `chroot`，挂载传播决定了 ConfigMap 热更新等行为；
- PID 1 的信号特殊性、PID namespace 导致的 attach 失败、cgroup 不感知导致的线程数错误，是 Java 容器化最常见的三个坑；
- 观测靠 `lsns`、`nsenter`、`/proc/<pid>/status` 的 `NSpid`。

理解 namespace，不是为了手写容器运行时，而是为了在“容器里行为不对”时，能快速判断是隔离边界、资源限制还是工具链视角的问题。这比背 Docker 命令有用得多。
