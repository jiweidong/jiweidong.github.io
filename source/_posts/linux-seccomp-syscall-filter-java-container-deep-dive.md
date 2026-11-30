---
title: 【云原生安全】seccomp 系统调用过滤深度实战：容器最小权限与 JVM 启动被拦截的排查
date: 2026-11-30 08:00:00
tags:
  - Java
  - Linux
  - seccomp
  - 云原生
  - 容器安全
categories:
  - 云原生
author: 东哥
---

# 【云原生安全】seccomp 系统调用过滤深度实战

## 前言

容器"隔离"经常被当成一个整体概念，实际上它由一组互相独立的内核机制拼起来：

| 机制 | 拦住什么 | 典型问题 |
|---|---|---|
| namespaces | 让进程看不到别的进程/网络/挂载 | 容器里 `ps` 只看到自己 |
| cgroups | 限制 CPU/内存/IO 用量 | OOMKilled、CPU throttle |
| capabilities | 拆分 root 特权 | `ping` 报权限不足 |
| seccomp | 限制**能调用哪些系统调用** | `strace` 报 EPERM、`io_uring` 不可用 |
| LSM（AppArmor/SELinux） | 限制**能访问哪些对象**（路径、标签） | 读写挂载卷被拒 |

其中 seccomp 是最容易被忽视、但出问题时最难排查的一个：它不报"权限不足"，也不在应用日志里留痕，表现往往是 `Operation not permitted`、`Function not implemented`，或者进程直接被 `SIGSYS` 杀掉。

Java 应用踩这个坑的概率比想象中高：JVM 启动要调几十个系统调用，Netty 的 io_uring transport、async-profiler 的 perf 模式、JDK 的容器感知逻辑都会碰到被默认 profile 屏蔽的调用。

这篇文章把 seccomp 的机制、Docker/K8s 默认策略、JVM 相关的具体系统调用、以及一套可复用的排障流程讲清楚。

## 一、机制：一个只能收紧的 BPF 过滤器

### 1.1 四种模式

```c
// 1) 严格模式：只允许 read/write/_exit/sigreturn，几乎没人用
prctl(PR_SET_SECCOMP, SECCOMP_MODE_STRICT);

// 2) 过滤模式：挂一个 cBPF 程序，逐包（逐调用）判断
prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, &prog);

// 3) 等价的 syscall 接口，可带 flag
syscall(SYS_seccomp, SECCOMP_SET_MODE_FILTER, flags, &prog);

// 4) 查询能力/通知尺寸
syscall(SYS_seccomp, SECCOMP_GET_ACTION_AVAIL, 0, &action);
syscall(SYS_seccomp, SECCOMP_GET_NOTIF_SIZES, 0, &sizes);
```

两个硬约束：

1. **过滤器只能收紧，不能放宽**。一旦装了过滤器，后续 `seccomp()` 只能添加更严格的规则（内核取"最严格动作"）。这也是为什么容器运行时的 profile 一旦配错，应用自己无法自救。
2. **安装过滤器的进程必须带 `no_new_privs`**（`prctl(PR_SET_NO_NEW_PRIVS, 1)`）。否则 setuid 程序可以绕过——这正是 seccomp 与提权防护绑定的原因。

还有一个对 JVM 至关重要的细节：**过滤器默认只作用于调用 `seccomp()` 的那个线程**。JVM 启动时已经是多线程（VM thread、GC thread、Compiler thread…），运行时必须用 `SECCOMP_FILTER_FLAG_TSYNC` 同步到所有线程，否则会出现"主线程被拦、GC 线程没被拦"的诡异状态。runc/libseccomp 默认都带 TSYNC，自己写 profile 工具时不要漏。

### 1.2 返回动作：不是一个布尔值

seccomp 的返回值是 16 位动作 + 16 位数据。内核在同一调用被多个过滤器匹配时，取**数值最小**的动作（即最严格的）：

| 动作 | 值 | 行为 |
|---|---|---|
| `KILL_PROCESS` | 0x80000000 | 杀整个进程组（SIGSYS） |
| `KILL_THREAD` | 0x00000000 | 只杀当前线程 |
| `TRAP` | 0x00030000 | 发 SIGSYS，可被 handler 捕获（调试用） |
| `ERRNO(data)` | 0x00050000 | 返回 `-data`，**不执行系统调用** |
| `USER_NOTIF` | 0x7fc00000 | 挂起并通知用户态 supervisor 决策 |
| `TRACE(data)` | 0x7ff00000 | 交给 ptrace 跟踪器 |
| `LOG` | 0x7ffc0000 | 记录后放行（4.14+） |
| `ALLOW` | 0x7fff0000 | 放行 |

工程上最重要的区分：

- `ERRNO(EPERM)` → 应用看到 `Operation not permitted`，**很多库会静默降级**（比如 glibc 的 `clone3` 回退到 `clone`），问题被掩盖；
- `ERRNO(ENOSYS)` → 应用看到 `Function not implemented`，库会认为"内核不支持此特性"，同样静默降级；
- `KILL_PROCESS` → 直接 `SIGSYS` 死掉，`dmesg` 里有 audit 记录。

所以"容器里某功能不可用"往往不是内核不支持，而是 profile 没放行。

### 1.3 一个最小可用 profile（OCI JSON）

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_X32"],
  "syscalls": [
    {
      "names": ["read", "write", "openat", "close", "fstat", "mmap",
                "mprotect", "munmap", "brk", "rt_sigaction", "rt_sigprocmask",
                "ioctl", "pread64", "pwrite64", "readv", "writev",
                "futex", "clone", "execve", "exit_group", "epoll_wait"],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["socket", "connect", "sendto", "recvfrom", "bind", "listen"],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["personality"],
      "action": "SCMP_ACT_ALLOW",
      "args": [{ "index": 0, "value": 0, "op": "SCMP_CMP_EQ" }]
    }
  ]
}
```

两点说明：

- `defaultAction` 必须显式写 `ERRNO` 且带上默认 errno，否则拒绝时返回的是 0 号错误（成功），会出现"被拦了但程序以为成功"的灾难；
- **必须校验 arch**。x86_64 内核上可以通过 `int 0x80` 走 32 位调用号绕过只按 64 位编号写的白名单——Docker 默认 profile 里 `archMap` 就是干这个的，自定义 profile 别省。

## 二、默认策略：Docker 与 K8s 到底放行了什么

### 2.1 Docker 默认 profile

Docker 的默认 profile 大致是"允许 ~300 个常用调用 + 按 capabilities 条件放行一批"，被明确拒绝的包括：

```
acct, add_key, bpf, clock_adjtime, clock_settime, create_module,
delete_module, fanotify_init, get_kernel_syms, get_mempolicy,
init_module, iopl, ioperm, kcmp, kexec_load, keyctl, lookup_dcookie,
mbind, mount, move_pages, nfsservctl, open_by_handle_at,
perf_event_open, personality, pivot_root, process_vm_readv,
process_vm_writev, ptrace, query_module, quotactl, reboot,
request_key, set_mempolicy, setns, settimeofday, swapoff, swapon,
sysfs, _sysctl, umount2, unshare, userfaultfd, uselib, ustat, vm86
```

注意这里的三个"高价值目标"：

- **`ptrace` 被拒** → 容器里跑 `strace`、`jstack`（attach 模式）、`gdb` 全部失败，报 `ptrace(PTRACE_ATTACH, ...): Operation not permitted`。这不是权限位问题，是 seccomp。要排查必须临时 `--cap-add=SYS_PTRACE --security-opt seccomp=unconfined`。
- **`perf_event_open` 被拒** → async-profiler 的 `--event perf`（perf_events 采样）不可用，只能退回 `-e itimer`（CPU 时间采样）或 `-e wall`（墙钟采样）。这是"容器里 profile 图很怪"的常见原因。
- **`mount`/`unshare`/`setns` 被拒** → 容器内不能起嵌套容器、不能 `nsenter` 进其他 namespace。

`personality` 被拒还会带来一个副作用：某些 JVM 在启动早期会尝试 `personality(ADDR_NO_RANDOMIZE)` 关闭 ASLR（用于可复现崩溃分析），失败通常无害，只在开启 `-XX:+ShowMessageBoxOnError` 类调试时才有影响。

### 2.2 clone3 与 glibc 的兼容史

这是容器圈最有名的 seccomp 事故之一：glibc 2.34 起，`pthread_create()` 等路径优先使用 `clone3`；而一批老版本 Docker/runc 的默认 profile **没有列 `clone3`**，于是：

```
clone3(...) = -1 EPERM (Operation not permitted)
```

glibc 对大多数路径有回退（改调 `clone`），所以大部分场景只是"多一次失败调用"；但在使用 `CLONE_PIDFD` 等新标志的封装（如某些 `posix_spawn` 场景）里会直接失败，表现为进程创建线程失败、Java 报 `java.lang.OutOfMemoryError: unable to create native thread`——**看起来像内存问题，实际是 seccomp**。

结论：跨版本升级 glibc / JVM / 容器运行时之前，先确认 profile 里有 `clone` 和 `clone3`。

### 2.3 io_uring：为什么容器里跑不起来

`io_uring_setup` / `io_uring_enter` / `io_uring_register` 在很长一段时间里不在默认白名单内（内核攻击面较大，部分发行版和运行时甚至主动禁用）。这直接影响：

- Netty 的 `io_uring` transport（`EpollChannelOption` 之外的实验性能力）在容器内 `EPERM`；
- 一些新的异步文件 IO 库直接降级到 `epoll + 线程池`。

判断方式很简单：先 `syscall(SYS_io_uring_setup)` 的返回值是 `EPERM` 还是 `ENOSYS`——`ENOSYS` 是内核不支持，`EPERM` 是 seccomp 拦的。

### 2.4 Kubernetes 侧

```yaml
apiVersion: v1
kind: Pod
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault      # 或 Localhost（指向节点上的 profile 文件）/ Unconfined
  containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```

- `RuntimeDefault` = 用容器运行时（containerd/CRI-O）的默认 profile，等价于 Docker 默认策略；
- `Localhost` = 用节点 `/var/lib/kubelet/seccomp/` 下的自定义 profile，适合"精确放行某几个调用"；
- Kubelet 的 `seccompDefault: true` 可以把 `RuntimeDefault` 变成默认值（1.27 GA），**升级前必须验证所有工作负载**，否则会有一批应用突然起不来；
- Pod Security Standards 的 `restricted` 级别**强制要求** `RuntimeDefault` 或 `Localhost`。

## 三、Java 应用会碰到哪些系统调用

JVM 不是"一个 syscall 打天下"，它启动与运行时依赖的调用面很宽：

| 场景 | 关键 syscall | 被拦后的表现 |
|---|---|---|
| 创建线程 | `clone`, `clone3` | `unable to create native thread` |
| 栈保护/内存保护 | `mprotect`, `mmap`, `madvise` | JVM 启动崩溃或 JIT 拒绝生成代码 |
| 线程同步 | `futex` | 启动卡死、`SIGSEGV` |
| 代码缓存同步 | `membarrier` | 部分平台上报错或退化（视版本） |
| glibc 内部优化 | `rseq` | 静默回退，通常无害 |
| 网络 | `socket`, `connect`, `epoll_*`, `sendmsg` | 连接失败/超时 |
| 时钟 | `clock_gettime`, `clock_nanosleep` | 计时异常（少见） |
| 性能分析 | `perf_event_open` | async-profiler perf 模式不可用 |
| 诊断 attach | `ptrace` | jstack/jcmd attach 失败 |
| 容器感知 | 读 `/proc/self/cgroup`、`sysinfo` | `availableProcessors` 异常 |

实践中最常见的三个现象：

1. **`unable to create native thread`**：先看 `ulimit -u`/`pids.max`，再排除 seccomp 拦 `clone3`。判据：`dmesg` 里没有 OOM，`/sys/fs/cgroup/pids.current` 没到上限，但线程创建就是失败。
2. **`jcmd` 连不上自己容器里的进程**：`jcmd <pid> VM.version` 报 `AttachNotSupportedException`。JVM 的 attach 机制通过 `/tmp/.java_pid<pid>` socket 通信，但在部分加固环境里 `process_vm_readv` 被拒也会导致 attach 失败；此外容器内 `ptrace` 被拒会影响 `jstack -F`。
3. **性能分析工具"没数据"**：async-profiler 在无 `perf_event_open` 时自动降级，但如果你显式指定了 `-e cache-misses` 之类事件，会直接报错。

排查命令：

```bash
# 1) 看有没有 SIGSYS/audit 记录
dmesg | grep -i -E "seccomp|SIGSYS|audit" | tail -20
# audit: type=1326 ... comm="java" sig=31 syscall=435 ...   ← sig=31 就是 SIGSYS

# 2) 看进程当前的 seccomp 状态（0=disabled, 1=strict, 2=filter）
grep Seccomp /proc/<pid>/status
# Seccomp: 2
# Seccomp_filters: 1

# 3) 直接测某个调用是否被拦
strace -f -e trace=clone3,io_uring_setup,perf_event_open -p <pid>
```

## 四、排障流程：五步定位

我在生产上用的固定流程：

**Step 1：确认是 seccomp 还是别的机制。**
`/proc/<pid>/status` 的 `Seccomp: 2` 说明装了过滤器；`ERRNO` 类错误在 `strace` 里表现为 `= -1 EPERM` 且**没有任何内核审计明细**；`KILL_PROCESS` 类会在 `dmesg` 留下 `type=1326` 审计记录。

**Step 2：二分验证。**
临时用 `--security-opt seccomp=unconfined`（K8s 用 `type: Unconfined`）起一个副本。如果问题消失，基本锁定 seccomp；**验证完立刻回滚**，不要在生产长期跑 unconfined。

**Step 3：采集真实调用集。**
在 unconfined 的副本上跑完整业务流程（含启动、预热、峰值、优雅停机），用 `strace -f -c -o /tmp/sc.txt` 或 eBPF 采集系统调用清单。注意：`strace` 本身有 2~10 倍开销，只用于短时采集。

**Step 4：生成最小 profile。**
以 `defaultAction: ERRNO` 为基线，把采集到的调用按"启动必需 / 请求路径 / 运维路径"分三组放行，然后逐组删除验证（先删运维组，再删请求组）。**不要一次性全放行**，否则 profile 退化成默认策略，白干。

**Step 5：固化与回归。**
profile 文件进 Git，作为镜像/Helm chart 的一部分；CI 里加一条"用目标 profile 启动容器并跑冒烟用例"的 job。seccomp 的坑几乎全部来自"profile 与代码不同步"——比如某次升级把 HttpClient 换成了 io_uring，profile 没跟着改。

## 五、与 capabilities / LSM 的边界

很多团队把这三者混着配，结果排查时完全不知道是谁拦的。职责划分：

- **capabilities**：控制"特权操作"的粗粒度开关。`CAP_NET_RAW`（原始套接字）、`CAP_SYS_PTRACE`（ptrace）、`CAP_SYS_ADMIN`（mount 等）。它是**按能力**而不是**按调用**放行，粒度粗。
- **seccomp**：控制"能不能发起某个系统调用"。粒度细到调用号 + 参数，但**不理解路径、用户、文件**。
- **AppArmor/SELinux**：控制"能不能访问某个对象"。比如"只允许写 `/app/logs/**`"，这是 seccomp 做不到的。

所以"容器内禁止 strace"这件事：`CAP_SYS_PTRACE` 没有 → 拒绝；即使加了 capability，seccomp 默认 profile 里 `ptrace` 仍是 `ERRNO` → 还是拒绝。两者是"与"关系。

这也解释了为什么 `--privileged` 能"解决一切"：它同时关掉了 seccomp、给了全部 capabilities、关了 AppArmor。**生产上永远不要用它**，那等于把容器退化成普通进程。

## 六、生产建议清单

1. **默认 `RuntimeDefault`，敏感服务用 `Localhost` 定制**。从 RuntimeDefault 起步，只对明确需要额外调用的服务做定制，避免"全公司一个宽松 profile"。
2. **profile 与镜像同版本管理**。把 seccomp JSON 放进应用仓库，随镜像一起发布；改 profile 走正常发布流程，有 review 和回滚。
3. **CI 里跑"受限启动"冒烟**。用生产 profile 起容器跑关键路径，能在合并前拦掉 90% 的问题。
4. **不要给业务容器 `CAP_SYS_ADMIN`**。它会连带把一批 seccomp 白名单打开（Docker 的 profile 对某些 capability 是条件放行的），隔离性大幅下降。
5. **保留可观测**：采集 `Seccomp_filters` 数量、容器退出码（`SIGSYS`=159）、`dmesg` 审计事件。容器被 `KILL_PROCESS` 时退出码是 159，能被识别成"被信号 31 杀死"。
6. **升级前做兼容矩阵**：内核版本 × 容器运行时 × glibc × JDK，重点验证 `clone3`、`io_uring_*`、`membarrier`、`rseq` 四个调用。

## 七、面试追问

**Q1：seccomp 过滤器和 iptables 有什么区别？**
iptables 过滤的是**网络包**，seccomp 过滤的是**进程发起的系统调用**。前者在网络栈，后者在系统调用入口，二者层级完全不同。

**Q2：为什么装了 seccomp 的进程还能被 exec 成别的程序？**
`execve` 本身通常被允许（否则容器无法启动进程），过滤器会随 `execve` 保留（因为过滤器挂在 task 上，且 `no_new_privs` 会传递）。所以 seccomp 限制的是"新程序能做什么"，而不是"能不能启动"。

**Q3：`ERRNO` 和 `KILL_PROCESS` 怎么选？**
默认用 `ERRNO(EPERM)`，让应用有机会降级/报错；只对"绝对不该出现"的调用（如 `kexec_load`、`init_module`）用 `KILL_PROCESS`，因为这类调用出现即意味着入侵或严重 bug。注意 `ERRNO` 会被库静默降级，隐蔽性反而是风险。

**Q4：一个进程能装多个 seccomp 过滤器吗？**
能，但不能放宽。多个过滤器的结果按"最严格动作"合并。Docker 的 profile 是单个过滤器，runc 也只用一层。

**Q5：容器里 `strace` 报 EPERM，怎么最快确认原因？**
`grep Seccomp /proc/self/status` 看是否 `2`；`capsh --print` 看有没有 `cap_sys_ptrace`；两者任一不满足就会 EPERM。临时验证用 `--cap-add=SYS_PTRACE --security-opt seccomp=unconfined` 起一个一次性容器。

## 八、总结

- seccomp 是"系统调用级"的白名单，**只能收紧**，且要求 `no_new_privs`，多线程程序必须用 `TSYNC`；
- 返回值不是布尔：`ERRNO` 会被静默降级，`KILL_PROCESS` 才会留审计痕迹（`sig=31`）；
- Docker/K8s 默认 profile 拒掉了 `ptrace`、`perf_event_open`、`mount`、`unshare` 等，直接决定容器里的**可观测工具与嵌套能力**；
- Java 侧的高频坑集中在 `clone3`（线程创建）、`perf_event_open`（profiling）、`ptrace`（attach）、`io_uring_*`（异步 IO）；
- 排障五步：确认 seccomp → unconfined 二分 → 采集真实调用 → 最小化 profile → 进 CI 回归；
- seccomp 管"能不能调用"，capabilities 管"有没有特权"，LSM 管"能不能访问对象"，三者是"与"关系。

安全加固和可用性从来是一对矛盾。seccomp 的价值不在于"配得最严"，而在于**你知道每一条拒绝规则的代价**。
