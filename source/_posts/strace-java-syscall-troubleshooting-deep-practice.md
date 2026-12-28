---
title: 【性能调优】strace 诊断 Java 应用深度实战：ptrace 语义、-c 汇总、-y 看 fd，以及什么时候不该用它
date: 2026-12-28 08:00:00
tags:
  - Linux
  - strace
  - ptrace
  - 系统调用
  - 性能调优
  - 排障
  - Java
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】strace 诊断 Java 应用深度实战

## 前言

有些问题的答案不在 Java 里。比如：

- 接口偶发超时 3 秒，日志里没有任何异常，线程 dump 只显示 `SocketInputStream.socketRead0`；
- 容器 CPU 不高、也没 Full GC，但 `jstack` 有一堆线程卡着；
- 磁盘使用率不高，但写日志偶发 `No space left on device`；
- 一个线程一直处于 `D` 状态，`jstack`、`kill -3` 都拿不到栈。

这些问题的共同点是：**请求已经从 JVM 走到了内核，JVM 侧的观测手段（JFR、jstack、async-profiler）看不到「卡在哪个系统调用上」**。`strace` 就是回答这个问题的最直接工具：它把进程的每一次系统调用、参数、返回值、耗时都打出来。

但它也是最容易被误用的工具：**ptrace 的注入开销可能让性能问题变形**、**`-f` 抓 Java 会产生几十万行输出**、**在容器里经常直接报 `Operation not permitted`**。这篇讲清楚：

1. `strace` 到底做了什么（ptrace 语义与开销来源）；
2. Java 进程里最值得看的几类系统调用；
3. 三个参数组合（`-c` / `-y` / `-T`）的实战用法；
4. 怎么把 `strace` 的结果和 `jstack` 的线程对上（tid 对齐）；
5. 什么时候该换 `perf trace` / eBPF / JFR，而不是硬上 `strace`。

> 与既有文章的分工：`linux-futex-java-lock-contention-deep-dive.md` 讲 futex 的内核原理与锁竞争归因；`ebpf-java-application-observability-deep-practice.md` 讲 eBPF 的观测体系；`jfr-event-streaming-online-observability-deep-practice.md` 讲 JFR 的在线消费；`linux-perf-lock-rwsem-contention-deep-dive.md` 讲 perf lock。本篇讲的是**最「重」的那种手工工具**的语义与边界。

---

## 一、ptrace：为什么 strace 会改变程序的行为

`strace` 的机制是 `ptrace(PTRACE_ATTACH, pid)`，然后每一条系统调用都会经历：

```
tracee: syscall → 陷入内核 → 通知 tracer → tracer 读取寄存器/参数 → tracee 恢复 → 系统调用真正执行
                              ↑ 一次完整的调度往返（两次上下文切换）
```

因此：

- **每条系统调用都会被拦两次**（entry/exit），即使你只关心某几个；
- 每次拦截都是一次调度，**延迟是微秒级起步**；系统调用越密集，放大越明显；
- 对 Java 这种「大量短 syscall」（`futex`、`epoll_ctl`、`read`）的应用，`strace` 可能把 QPS 打掉一半以上，甚至让超时问题「看起来更严重」；
- 对「本来就要等很久」的阻塞调用（`connect` 卡 3 秒、`read` 等数据），`strace` 的额外开销可以忽略——**这才是它的主战场**。

现代 `strace` 提供了 `--seccomp-bpf`：把过滤下推到内核的 seccomp 层，只有匹配的系统调用才会被 ptrace 拦截，能显著降低开销。但**它不是免费的**，也仍不适合长时间挂生产。

### 1. 权限与容器

- 同用户 attach 自己子进程通常可以；attach 任意进程需要 `CAP_SYS_PTRACE` 或 `ptrace_scope` 放宽：

```bash
cat /proc/sys/kernel/yama/ptrace_scope
# 0: 无限制；1: 仅允许父子/同 uid + CAP_SYS_PTRACE；2: 仅 CAP_SYS_PTRACE；3: 完全禁止
```

- Docker：需要 `--cap-add=SYS_PTRACE`（较新的 default seccomp 已允许 ptrace，但 capability 仍要加）；
- Kubernetes：

```yaml
securityContext:
  capabilities:
    add: ["SYS_PTRACE"]
# 如果要看同一 Pod 里其他容器的进程，还需要 shareProcessNamespace: true
```

- **`ptrace_scope=1` + 非 root 的典型报错**：

```
strace: attach: ptrace(PTRACE_SEIZE, 12345): Operation not permitted
```

- 另一个常见报错是 `strace: Process 12345 not found`，多数是 PID 命名空间/进程已退出，不是权限问题。

### 2. 线程在 D 状态时，strace 会卡住

进程处于 `D`（uninterruptible sleep，通常是块设备 IO 或某些内核锁）时，**不能响应 ptrace stop**。你会看到 `strace` 挂住不动，但这并不代表它坏了。这时该看的是：

```bash
cat /proc/<pid>/task/<tid>/wchan      # 内核里卡在哪个函数
cat /proc/<pid>/task/<tid>/stack      # 内核栈（root）
```

以及 `iostat`、`/proc/fs/...`、块层指标。`strace` 对 D 状态无能为力。

---

## 二、Java 进程里，哪些系统调用值得看

| 场景 | 典型 syscall | 说明 |
|---|---|---|
| 线程在等锁 / 等 `park` | `futex(FUTEX_WAIT_PRIVATE, ...)` | 数量巨大是常态；**不能只看 `futex` 就下结论** |
| 空闲事件循环 | `epoll_wait(..., -1)` | 正常空闲；如果一直 `epoll_wait` 但业务没响应，看是不是没人往队列里放事件 |
| 网络读 | `read(..., 8192)` / `recvfrom` | 读到 0 = 对端关闭；`EAGAIN` = 非阻塞没数据 |
| 网络写 | `writev` / `write` | 日志打满 pipe、下游不读时，这里会阻塞 |
| 建立连接 | `connect(..., -1 EINPROGRESS)` | 非阻塞 connect；之后由 `epoll_wait` 等可写 |
| DNS | `sendto(..., 53)` / `connect` to 53 | 解析慢/超时的直接证据（注意 `sendto` 参数里是二进制 DNS 报文） |
| 类加载/读配置 | `openat(AT_FDCWD, "...", O_RDONLY)` | 大量 `openat` + `ENOENT` = classpath 扫得太宽或资源查找失败 |
| 内存/代码缓存 | `mmap`、`mprotect` | JIT 申请 code cache；**短时间大量 `mprotect` 说明 JIT 在频繁生成代码** |
| 线程创建 | `clone3` / `clone` | 新建线程；大量 clone 可能是线程泄漏/每次请求建线程 |
| 文件写 | `write(fd, ..., n)` | fd 带路径时（`-y`）可看到具体文件；`EMFILE`/`ENOSPC` 在这里暴露 |

**一个反直觉的点**：`futex` 次数多不代表锁竞争严重。线程池里线程 `park`/`unpark` 一次就是一对 `FUTEX_WAIT`/`FUTEX_WAKE`，这是正常的调度行为。判断锁竞争要看 **`FUTEX_WAIT` 的等待时长分布**（`-T`）和 Java 侧 `jstack`/JFR `JavaMonitorEnter`，而不是次数。

---

## 三、三个必备组合

### 1. `-c`：先看总量，再看单条

```bash
timeout 20 strace -f -c -p 12345 -o /tmp/strace.sum
cat /tmp/strace.sum
```

输出形如：

```
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 45.23    3.234512         210     15392           futex
 22.10    1.580120          98     16123           epoll_wait
 12.86    0.919330         512      1796           read
  8.10    0.579120        1043       555           write
  4.02    0.287120         512       561           openat
```

注意三件事：

- **`% time` 是「花在 syscall 上的时间占比」**，不是 CPU 占比；一个 3 秒的 `connect` 会独占一行；
- **`errors` 列**是关键：大量 `ENOENT`（`openat`）、`EAGAIN`（`read`）、`ETIMEDOUT`（`connect`）各有含义；
- 先用 `-c` 定位「哪一类调用值得细看」，再换 `-e trace=` 精确抓——**不要一开始就 `-f` 全量输出**。

### 2. `-y`：让 fd 说出它是谁

```bash
strace -f -yy -e trace=openat,read,write,close -p 12345
```

`-y` 会把文件描述符替换成 `fd<路径>`，`-yy` 对 socket 还会打出协议与对端（下面就是 `-yy` 的效果）：

```
write(1</var/log/app/application.log>, "2026-12-28 ...", 118) = 118
read(85<TCP:[10.0.3.12:6379]>, ..., 8192)  = 0
openat(AT_FDCWD, "/app/conf/application.yml", O_RDONLY) = 42</app/conf/application.yml>
```

这一步的价值极大：

- fd 泄漏（`EMFILE`）时，能看到**到底是哪个文件/连接没关**；
- 写日志阻塞时，能看到是 **stdout（容器日志管道）** 还是某个文件；
- Redis/MySQL 连接超时，能看到具体对端 `ip:port`。

注意：`-y` 对匿名 socket 通常只能给出 `socket:[inode]`，要看到 `TCP:[ip:port]` 必须用 `-yy`。

### 3. `-T` / `-tt`：时间线

```bash
strace -f -tt -T -e trace=connect -p 12345
```

```
08:12:31.102345 connect(91<TCP:[10.0.3.12:3306]>, {sa_family=AF_INET, ...}, 16) = -1 EINPROGRESS (Operation now in progress) <0.000021>
08:12:34.109872 connect(95<TCP:[10.0.3.12:3306]>, {sa_family=AF_INET, ...}, 16) = -1 ETIMEDOUT (Connection timed out) <3.007512>
```

`<3.007512>` 就是这次系统调用的耗时。**看到 `ETIMEDOUT` 且耗时正好是 3 秒/10 秒/60 秒这种整数**，基本可以确定是某一层的连接超时，而不是业务逻辑慢。

**注意**：`-T` 测的是「系统调用在内核里的时间」，不包含线程在 Java 队列里排队的时间。`-tt` 加时间戳是为了和日志、GC 日志、jstack 时间对齐。

---

## 四、把 strace 和 jstack 对上：tid 是唯一的桥

Java 线程在 Linux 上是一个 task，`jstack` 里每个线程有一段：

```
"http-nio-8080-exec-12" #87 daemon prio=5 os_prio=0 tid=0x00007f3c1c0f8000 nid=0x1a2f waiting on condition [0x00007f3be4fdd000]
   java.lang.Thread.State: WAITING (parking)
        at jdk.internal.misc.Unsafe.park(Native Method)
```

这里的 `nid=0x1a2f` 就是 **Linux tid（十六进制）**。`ps -T`：

```bash
ps -T -p 12345 -o tid,spid,stat,pcpu,comm | head
```

`strace -f` 的输出里每条 syscall 前面是 `[pid 12345]` 或 `[pid 66959]`，这个 pid 正是 tid。

**排查套路**（一个真实场景）：

1. 业务报「下单接口偶发 3 秒超时」；
2. `jstack` 发现 20 个 `http-nio-8080-exec-*` 都卡在 `SocketInputStream.socketRead0`（等 DB 响应）→ 以为是 DB 慢；
3. `strace -f -e trace=network -T` 抓到 3.007 秒的 `connect(...ETIMEDOUT)` → **不是 DB 慢，是连不上/建连超时**；
4. `-y` 看到对端是 `10.0.3.12:3306`，`-c` 看到 `connect` 有几百次 `ETIMEDOUT`；
5. 继续查：连接池 `maxLifetime` 配置比 LB/cron 的 5 分钟空闲超时更长 → 长连接被中间设备静默丢弃，应用拿到「半死连接」后 `read` 才超时；
6. 修：`maxLifetime` < 空闲超时，开 `validationQuery` / `testWhileIdle`。

如果只停在 `jstack`，你会得到「DB 慢」的错误结论。

---

## 五、Java 侧封装：strace 汇总 + 解析

生产中不要手工敲几百次。可以先做一个「按需采样」的小工具：拿到 `strace -c` 的输出，解析成结构化指标，落到日志/监控。

```java
import java.io.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.Duration;
import java.util.*;
import java.util.regex.*;

public final class SyscallDigestReader {

    private static final Pattern ROW = Pattern.compile(
            "\\s*([\\d.]+)\\s+([\\d.]+)\\s+(\\d+)\\s+(\\d+)\\s+(\\d+)\\s*(\\d*)\\s+([a-zA-Z0-9_]+)\\s*$");

    public record Row(double pct, double seconds, long usecsPerCall, long calls,
                      long errors, String syscall) {}

    public static List<Row> parse(Path file) throws IOException {
        List<Row> rows = new ArrayList<>();
        for (String line : Files.readAllLines(file, StandardCharsets.UTF_8)) {
            Matcher m = ROW.matcher(line);
            if (m.matches()) {
                rows.add(new Row(
                        Double.parseDouble(m.group(1)),
                        Double.parseDouble(m.group(2)),
                        Long.parseLong(m.group(3)),
                        Long.parseLong(m.group(4)),
                        m.group(5).isEmpty() ? 0L : Long.parseLong(m.group(5)),
                        m.group(7)));
            }
        }
        rows.sort(Comparator.comparingLong(Row::calls).reversed());
        return rows;
    }

    /** 只报告「可疑」的行：错误率高 或 单次耗时异常（>50ms） */
    public static List<String> suspicious(List<Row> rows) {
        List<String> out = new ArrayList<>();
        for (Row r : rows) {
            if (r.calls() == 0) continue;
            double errRate = (double) r.errors() / r.calls();
            if (r.errors() > 100 && errRate > 0.05) {
                out.add("%s errors=%d (%.1f%%)".formatted(r.syscall(), r.errors(), errRate * 100));
            }
            if (r.usecsPerCall() > 50_000) {   // 平均每次 > 50ms
                out.add("%s avg=%dus calls=%d".formatted(r.syscall(), r.usecsPerCall(), r.calls()));
            }
        }
        return out;
    }
}
```

采集侧的注意点：

- **加超时**：`timeout 15 strace ...`，否则一次忘关可能让进程慢一小时；
- **落在独立目录**：`/tmp/strace-<pid>-<timestamp>.sum`，避免塞爆容器日志；
- **先 `-c`，不要默认全量 `-f`**：Java 线程多，全量输出一分钟就是几百 MB（**用 `-ff -o` 会按 tid 拆成几百个文件**，更容易打满 `/tmp`）；
- **采样前后记录 QPS/P99**：如果 QPS 明显下降，说明这次的观测本身影响了业务，结论要打折扣。

---

## 六、什么时候不该用 strace

| 目标 | 更合适的工具 | 原因 |
|---|---|---|
| 长期观测系统调用分布 | eBPF（`bpftrace` / `bcc` 的 `syscount`） | 内核态聚合，开销远小于 ptrace |
| Java 方法级热点 | async-profiler / JFR | 能看到 Java 栈，`strace` 只有 native 栈 |
| 网络延迟、重传、队列 | `ss -ti`、`nstat`、`/proc/net/snmp`、eBPF | `strace` 只看到 `read/write` 的阻塞时间 |
| 锁竞争（JVM 内） | JFR `JavaMonitorEnter` / `jstack` / `jcmd Thread.print` | `futex` 地址无法映射到 Java 对象 |
| 文件系统延迟 | `biolatency`、`iostat -x`、`/proc/diskstats` | `strace` 的 `-T` 是 syscall 时间，不代表介质延迟 |
| 生产环境不能停的进程 | `perf trace`（更低开销，可采样）或 eBPF | ptrace 会 stop 整个 task，且每条 syscall 两次切换 |

**一个常见误判**：`strace -c` 显示 `write` 花了 3 秒，就认为「磁盘慢」。实际可能是：

- `write` 到 socket，对端不读，发送缓冲区满（内核等对端窗口）；
- `write` 到 stdout 管道，容器日志驱动消费慢（K8s 下很常见）；
- 文件写走了 page cache 但 dirty page 触发了 balance_dirty_pages 的限流。

这时 `-y` 看清 fd 是**第一步**，`iostat`/`ss`/`nstat` 才是**第二步**。

---

## 七、几个真实排障片段

### 片段 1：`EMFILE` 到底是谁没关

```bash
strace -f -y -e trace=openat,close -p 12345 2>&1 | tail -50
# 也可以直接看进程当前 fd：
ls -l /proc/12345/fd | wc -l
ls -l /proc/12345/fd | awk '{print $NF}' | sort | uniq -c | sort -rn | head
```

`strace` 的价值在于**看到「打开」和「关闭」的配对**：大量 `openat("/tmp/xxx", ...) = 42` 却找不到对应 `close(42)`，基本可以确认泄漏点。注意 `-y` 的路径解析本身有开销。

### 片段 2：日志写不进去了

```
write(1</var/log/app/out.log>, "...", 4096) = -1 ENOSPC (No space left on device)
```

`-y` 一眼定位到是日志文件所在分区满了，而不是业务逻辑抛异常。配合 `lsof +L1` 还能看到「已删除但仍被占用的文件」——这是磁盘满最常见的隐藏原因。

### 片段 3：应用启动慢

```bash
strace -f -c -tt -o /tmp/start.sum -e trace=openat,mmap,mprotect,clone3 java -jar app.jar
```

- `openat` 大量 `ENOENT`：classpath 扫描宽（`@ComponentScan("com.xxx")` 太大）或依赖冲突；
- `mprotect`/`mmap` 集中在前 10 秒：JIT 编译 + 类加载，属正常；
- `clone3` 数量异常：线程池初始化过多线程（`Executors.newCachedThreadPool` 激进扩容）。

启动慢要看「时间线」，不是只看 `-c` 的百分比。`-tt` 加时间戳才能知道「卡在哪一秒」。

---

## 八、面试/复盘追问

**Q1：strace 为什么比 jstack「重」？**
因为每条 syscall 都要通过 ptrace 让 tracer 介入两次（entry/exit），伴随两次上下文切换与调度；系统调用密集时开销可达数倍到数十倍。`jstack` 只是让目标进程在 safepoint 停一下并输出线程栈，不逐条拦截。

**Q2：`strace -c` 里 `futex` 占比很高，说明锁竞争严重吗？**
不能。`futex` 同时也承担线程 `park/unpark`（线程池空闲、`wait/notify`、`LockSupport`），大量等待/唤醒是正常的线程调度行为。要看「等待时长」和 Java 侧监控；真正锁竞争的证据是 JFR `JavaMonitorEnter` 的阻塞时间、`jstack` 里 `BLOCKED` 状态的线程，或者 `perf lock`。

**Q3：容器里 strace 报 `Operation not permitted` 怎么办？**
三处检查：`kernel.yama.ptrace_scope`；容器是否有 `CAP_SYS_PTRACE`；是否跨 PID namespace（看别的容器需要 `shareProcessNamespace`）。K8s 里加 capability 与 `securityContext`；生产建议用临时 pod/nodes 上的副本，别在主力 Pod 上动。

**Q4：为什么 `strace` 抓不到 Java 方法栈？`-k` 能给出什么？**
`strace` 是内核视角，Java 方法被 JIT 编译成机器码，没有可用的 libunwind 元数据，`-k` 只能给出 native 帧（libjvm 的 `JavaCalls`、`Interpreter`、`dlsym` 等），JIT 帧通常显示为未知地址。要做 Java 栈：async-profiler（`-e wall`/`-e cpu`，`--cstack`）或 JFR；要 perf 里看 Java 帧，用 `-XX:+PreserveFramePointer` + `perf-map-agent` 生成 `/tmp/perf-<pid>.map`。

**Q5：`-T` 的耗时能当「接口延迟」用吗？**
不能。它只覆盖「一次系统调用在内核里的时间」，不包含排队、序列化、GC、锁等 JVM 内时间。尤其对非阻塞 IO，`read` 返回 `EAGAIN` 只要几微秒，真正的等待发生在 `epoll_wait` 里，而 `epoll_wait` 又可能同时等几十个连接。

---

## 结语

`strace` 的定位很清楚：**当「JVM 里的证据链断了，而问题表现为『线程不动了、连接不断了、文件不写了』时，它是把内核那一半真相取回来的最直接工具**。用它的正确姿势是：

1. `-c` 先看整体分布，锁定可疑 syscall；
2. `-y` 把 fd 变成路径，定位「是谁」；
3. `-T` + `-tt` 看「多久、什么时候」；
4. `-e trace=` 精确过滤 + `timeout` 限时，采样后立刻关；
5. 需要 Java 栈/长期观测时，换 JFR、async-profiler、eBPF。

最后记住一句：**strace 给出的是「内核里发生了什么」，不是「业务为什么慢」**。把 `strace` 的输出和 `jstack`/JFR/`iostat`/`ss` 的指标拼起来，才算完成一次归因。
