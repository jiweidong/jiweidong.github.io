---
title: 【云原生安全】Landlock LSM 深度解析：路径级沙箱、ABI 演进，以及 Java Agent 沙箱里它和 seccomp 的分工
date: 2026-12-25 08:00:00
tags:
  - Linux
  - 安全
  - Landlock
  - LSM
  - Java
  - 沙箱
  - JNA
categories:
  - 云原生
  - 安全
author: 东哥
---

# 【云原生安全】Landlock LSM 深度解析

## 一、seccomp 挡不住的事

给 Agent 的工具执行环境做沙箱，最常见的起点是 seccomp：用系统调用白名单把 `execve`、`socket`、`mount` 之类危险调用一刀切。但 seccomp 有一个天然盲区——**它管"调用了哪个 syscall"，不管"访问了哪个路径"**。

`openat(dirfd, "x", O_RDWR)` 是一个完全合法的 syscall。seccomp 无法表达：

- 你可以读 `/app/data`，但不能读 `/etc/shadow`；
- 你可以写 `/tmp/scratch`，但不能写 `/app`；
- 你可以执行 `/usr/bin/python3`，但不能执行 `/usr/bin/curl`。

传统上要做这种"按路径的正常权限控制"，答案叫 **SELinux / AppArmor**：写策略、加载、重启，重则整机不可用，轻则一个月不敢改。对一个"每次工具调用都要生成临时沙箱"的场景，完全不可用。

**Landlock 就是为这个场景设计的**：无需特权、无需写策略、无需重启，一个进程可以在自己的生命周期里，用一个系统调用把自己关进一个"只能访问某些路径"的笼子，笼子一旦关上不可打开。

它在 Linux 5.13 进入主线，是一个 LSM（Linux Security Module），但不是 SELinux 那种"全局强制策略"，而是一种**自限制（self-sandboxing）**机制：

- 不需要 `CAP_SYS_ADMIN`；
- 不需要 root；
- 不需要预先配置策略文件；
- 进程自己决定限制自己，然后 `execve` 出子进程，子进程继承限制（这样才真正"关住"）。

## 二、模型：handled 集合 + 规则

Landlock 的核心概念只有三个，理解了就掌握了 80%：

### 2.1 handled_access_fs：我要管哪些权限

把所有可能访问文件的操作分成一组位掩码：

| 权限位 | 含义 |
|---|---|
| `EXECUTE` | `execve` 执行文件（注意：**不限制 `mmap(PROT_EXEC)`**） |
| `READ_FILE` | 打开文件读取 |
| `WRITE_FILE` | 打开文件写入/截断 |
| `READ_DIR` | 列出目录内容（`opendir`/`getdents`） |
| `REMOVE_DIR` / `REMOVE_FILE` | 删除 |
| `MAKE_DIR` / `MAKE_REG` | 创建目录/普通文件 |
| `MAKE_SOCK` / `MAKE_FIFO` / `MAKE_CHAR` / `MAKE_BLOCK` / `MAKE_SYM` | 创建各类特殊文件 |
| `REFER`（ABI v2） | 跨层级 rename/link（`renameat2`/`linkat` 跨越规则边界） |
| `TRUNCATE`（ABI v3） | `truncate`/`ftruncate` |
| `IOCTL_DEV`（ABI v5） | 对设备文件做 `ioctl` |

**只有你放进 handled 集合的权限才会被限制；没放进去的权限，任何路径都放行**。这个设计让"渐进收紧"成为可能，也带来一个常见的误用：只写了 `READ_FILE` 而忘了 `WRITE_FILE`，结果写操作畅通无阻。

### 2.2 ruleset：一个不可变的规则集合

```c
int landlock_create_ruleset(const struct landlock_ruleset_attr *attr, size_t size, __u32 flags);
```

`attr` 里目前有三个字段，按 ABI 递增：

```c
struct landlock_ruleset_attr {
    __u64 handled_access_fs;   // v1
    __u64 handled_access_net;  // v4: TCP bind/connect
    __u64 scoped;              // v6: signal / abstract unix socket 作用域
};
```

注意 size 的兼容规则：**内核会用 `copy_struct_from_user` 读这个结构，超出内核已知字段的部分必须全为 0**，否则返回 `E2BIG`。所以稳妥的写法是按探测到的 ABI 决定 struct 长度，并且把不认识的字段保持 0。

### 2.3 path_beneath：给某棵子树授予权限

```c
int landlock_add_rule(int ruleset_fd, enum landlock_rule_type type,
                      const void *rule_attr, __u32 flags);
```

`type = LANDLOCK_RULE_PATH_BENEATH` 时，`rule_attr` 指向：

```c
struct landlock_path_beneath_attr {
    __u64 allowed_access;
    __s32 parent_fd;   // 用 O_PATH | O_CLOEXEC 打开的文件描述符
} __attribute__((packed));
```

**规则是"子树 + 已允许权限"的描述**。一旦 `landlock_restrict_self()` 生效：

- 对 handled 里涉及的操作，凡是不在任何规则子树内的路径 → 拒绝；
- 在规则子树内的路径 → 只允许规则里写明的那些权限；
- 未 handled 的权限 → 全部放行。

所以规则本质是**白名单**，不是黑名单。这也是 Landlock 和 SELinux 最大的观念差异：你没法写 "deny /etc/shadow"，只能写 "只允许 /app 和 /tmp"。

### 2.4 生效与继承

```c
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);   // 必须先设置
int fd = landlock_create_ruleset(...);
landlock_add_rule(fd, LANDLOCK_RULE_PATH_BENEATH, &rule, 0);
landlock_restrict_self(fd, 0);
close(fd);
```

`PR_SET_NO_NEW_PRIVS` 是硬性前置条件：如果不设，`landlock_restrict_self` 返回 `EPERM`。它的作用是防止进程通过执行 setuid 程序重新获得权限——否则沙箱可以被"执行一个 setuid root 的二进制"绕过。

限制会随 `fork`/`execve` 继承，**但不会凭空消失**。想要结束沙箱，唯一的办法是**再叠加一层更严格的**（Landlock 规则是单调递减的），或者退出进程让父进程重新启动。

## 三、ABI 版本：功能是长出来的

Landlock 的 ABI 是**单调递增公开**的，探测方式极为简单：

```c
long abi = syscall(SYS_landlock_create_ruleset, NULL, 0, LANDLOCK_CREATE_RULESET_VERSION);
// 返回 1..N，或 -1 (errno=EOPNOTSUPP 表示内核没开 Landlock)
```

大致对应关系（**必须实测，不要凭内核版本号猜**，发行版可能没编译）：

| ABI | 内核 | 新增能力 |
|---|---|---|
| v1 | 5.13 | 基础文件系统权限（EXECUTE / READ / WRITE / MAKE_* / REMOVE_*） |
| v2 | 5.19 | `REFER`：跨规则边界的 rename/link |
| v3 | 6.2 | `TRUNCATE` |
| v4 | 6.7 | `handled_access_net`：TCP `bind`/`connect` 的端口过滤 |
| v5 | 6.10 | `IOCTL_DEV` |
| v6 | 6.12 | `scoped`：信号作用域、abstract UNIX socket 作用域 |

工程上要注意两件事：

1. **老内核上不要设置新权限位**。比如在 6.2 内核上把 `IOCTL_DEV` 写进 handled，`landlock_create_ruleset` 会直接 `EOPNOTSUPP`（因为内核不认识这一位）。所以代码里必须"按 ABI 打补丁"；
2. **网络能力只到 TCP 端口**。Landlock v4+ 只能限制"允许 bind/connect 哪些端口"，不能限制目的 IP、不能限制 UDP、不能做域名过滤。想限制出网，仍然需要 netns + nftables/iptables，或者用一个 HTTP 代理做 egress 网关。

## 四、Java 侧落地：用 JNA 调三个 syscall

JDK 没有 Landlock 的 API，Java 22+ 的 FFM API 或者 JNA 都能做。下面用 JNA（代码最短，生产里也够用）：

```xml
<dependency>
  <groupId>net.java.dev.jna</groupId>
  <artifactId>jna</artifactId>
  <version>5.14.0</version>
</dependency>
```

```java
import com.sun.jna.*;

public final class Landlock {
    interface LibC extends Library {
        LibC INSTANCE = Native.load("c", LibC.class);
        int prctl(int option, long a2, long a3, long a4, long a5);
        long syscall(int number, Object... args);
        int open(String path, int flags);
        int close(int fd);
    }

    // landlock 三个 syscall 号在 x86_64 / aarch64 上都是 444/445/446
    private static final int SYS_CREATE_RULESET = 444;
    private static final int SYS_ADD_RULE       = 445;
    private static final int SYS_RESTRICT_SELF  = 446;

    private static final int PR_SET_NO_NEW_PRIVS = 38;
    private static final int CREATE_RULESET_VERSION = 1;
    private static final int RULE_PATH_BENEATH = 1;

    private static final long FS_EXECUTE      = 1L << 0;
    private static final long FS_WRITE_FILE   = 1L << 1;
    private static final long FS_READ_FILE    = 1L << 2;
    private static final long FS_READ_DIR     = 1L << 3;
    private static final long FS_REMOVE_DIR   = 1L << 4;
    private static final long FS_REMOVE_FILE  = 1L << 5;
    private static final long FS_MAKE_DIR     = 1L << 7;
    private static final long FS_MAKE_REG     = 1L << 8;

    public static long abi() {
        long r = LibC.INSTANCE.syscall(SYS_CREATE_RULESET, Pointer.NULL, 0L, CREATE_RULESET_VERSION);
        if (r < 0) {
            throw new IllegalStateException("Landlock not supported, errno=" + Native.getLastError());
        }
        return r;
    }

    /** 返回 ruleset fd；调用方在 restrict 之后关闭 */
    public static int createRuleset(long handledFs) {
        Memory attr = new Memory(8);          // v1 结构体只有 8 字节
        attr.setLong(0, handledFs);
        long fd = LibC.INSTANCE.syscall(SYS_CREATE_RULESET, attr, 8L, 0);
        if (fd < 0) throw new IllegalStateException("create_ruleset failed, errno=" + Native.getLastError());
        return (int) fd;
    }

    public static void allowPath(int rulesetFd, String path, long allowed) {
        // O_PATH|O_CLOEXEC 打开目录：0x200000 | 0x80000 (x86_64)
        int parent = LibC.INSTANCE.open(path, 0x200000 | 0x80000);
        if (parent < 0) throw new IllegalStateException("open " + path + " failed");
        try {
            Memory rule = new Memory(12);     // packed: u64 + s32
            rule.setLong(0, allowed);
            rule.setInt(8, parent);
            long r = LibC.INSTANCE.syscall(SYS_ADD_RULE, rulesetFd, RULE_PATH_BENEATH, rule, 0L);
            if (r < 0) throw new IllegalStateException("add_rule failed, errno=" + Native.getLastError());
        } finally {
            LibC.INSTANCE.close(parent);
        }
    }

    public static void enforce(int rulesetFd) {
        if (LibC.INSTANCE.prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0) != 0)
            throw new IllegalStateException("no_new_privs failed");
        if (LibC.INSTANCE.syscall(SYS_RESTRICT_SELF, rulesetFd, 0L) != 0)
            throw new IllegalStateException("restrict_self failed, errno=" + Native.getLastError());
    }
}
```

`LibC` 里的 `open`/`close` 也可以换成 `Files.newByteChannel`？不行——这里需要拿到一个 fd 给内核用，用 JNA 的 libc 是最直接的路子。

使用方式：

```java
long handled = FS_EXECUTE | FS_READ_FILE | FS_READ_DIR | FS_WRITE_FILE
             | FS_MAKE_DIR | FS_MAKE_REG | FS_REMOVE_FILE | FS_REMOVE_DIR;

int rule = Landlock.createRuleset(handled);
// 只读：JDK 与系统库
Landlock.allowPath(rule, System.getProperty("java.home"), FS_READ_FILE | FS_READ_DIR | FS_EXECUTE);
Landlock.allowPath(rule, "/usr/lib", FS_READ_FILE | FS_READ_DIR);
Landlock.allowPath(rule, "/etc", FS_READ_FILE | FS_READ_DIR);
// 设备与内核接口（读）
Landlock.allowPath(rule, "/dev", FS_READ_FILE);
Landlock.allowPath(rule, "/proc/self", FS_READ_FILE | FS_READ_DIR);
Landlock.allowPath(rule, "/sys/fs/cgroup", FS_READ_FILE | FS_READ_DIR);
// 唯一可写目录
Landlock.allowPath(rule, "/tmp/agent-scratch/" + toolCallId,
        FS_READ_FILE | FS_READ_DIR | FS_WRITE_FILE | FS_MAKE_REG | FS_MAKE_DIR
      | FS_REMOVE_FILE | FS_REMOVE_DIR);

Landlock.enforce(rule);
// 从现在起，进程只能访问上面这些路径
```

### 三条实践建议

**第一，JVM 需要的路径要实测出来，不要凭感觉列。** 不同 JDK 版本、不同 GC、是否启用容器感知，访问的路径都不一样。推荐先用：

```bash
strace -f -e trace=openat,open,execve,statx -o /tmp/jvm.strace java -version
```

拿到真实访问集合，再对照 `ls` 收敛。经验上至少这些是必需的：`$JAVA_HOME`（read + execute，`bin/java` 与 `lib/jspawnhelper` 需要 execute）、`/usr/lib` 与 `/lib`、`/etc`（`nsswitch.conf`、`resolv.conf`、`localtime`）、`/dev/urandom`、`/dev/null`、`/proc/self`、`/sys/fs/cgroup`。如果开了 `-XX:+UsePerfData`，还要放行 `/tmp/hsperfdata_*` 的写入——**沙箱场景建议直接 `-XX:-UsePerfData`**，省得为性能数据开一个写口子。

**第二，别让工具的执行和沙箱在同一个 JVM 里。** `landlock_restrict_self` 作用于**调用线程所在的进程**，而且是不可撤销的。在 Java 里"先执行工具、再恢复权限"是不可能的。正确的结构是：

```
控制面 JVM（不受限）
   └─ fork/exec 一个 launcher（可执行文件）
         └─ launcher 里 apply Landlock → execve JVM 工具进程
```

Launcher 用几十行 C 写，或者干脆用一个静态的小二进制。**规则必须在 execve 之前应用**，这样工具 JVM 一启动就在笼子里，没有任何"先跑一段再收紧"的窗口。

**第三，`EXECUTE` 只限制 `execve`。** JVM 加载 `.so` 用的是 `mmap(PROT_EXEC)`，不受 `FS_EXECUTE` 约束，只需要 `READ_FILE`。这个细节很关键：很多人把 `EXECUTE` 只授予 `bin/java` 一个文件，结果 JVM 起不来，其实是 `libjvm.so` 的 `READ_FILE` 没给。反过来，如果你真的想禁止执行某个二进制，得靠 `EXECUTE` 位而不是"不给读"。

## 五、和 seccomp / namespace / cgroup 的分工

| 机制 | 管什么 | 粒度 | 典型用法 |
|---|---|---|---|
| namespace | 看到什么 | 资源视图 | 挂载、PID、网络隔离 |
| cgroup v2 | 用多少 | 资源量 | CPU/内存/IO 限额 |
| seccomp | 能调哪些 syscall | 系统调用号 + 参数（有限） | 禁 `mount`、`ptrace`、`socket` |
| **Landlock** | 能访问哪些路径/端口 | **路径子树** | 只允许读 `/app`、只允许写 `/tmp` |

它们的组合关系是"交集"：一个操作必须同时过 seccomp、Landlock、以及文件系统本身的权限（DAC）。所以一个完整的 Agent 工具沙箱一般长这样：

```
进程级：namespace 隔离 + cgroup 限额 + seccomp 白名单 + Landlock 路径白名单
调用级：只读挂载 rootfs + 每工具一个 scratch 目录 + 出口代理白名单
```

Landlock 在这里补的正是"路径级"这一块，而且是**唯一一个可以按调用粒度动态生成、不需要预先加载策略**的方案。

值得一提的是，systemd 254+ 已经把 Landlock 封装成了 `RestrictFileSystems=`（按文件系统类型做白名单，语法见 `systemd.exec(5)`）。但它的粒度太粗——你需要的是"允许 `/app`、禁止 `/etc`"，两者在同一个 ext4 上——所以真正做工具沙箱，还是得自己调 syscall。

## 六、几个反直觉的细节

**1. 规则不可追加，只能叠加。**
`landlock_restrict_self` 之后，再想给进程多开一个路径是不可能的。想"临时放宽再收紧"，只能换进程。这也是为什么一定要在 `execve` 之前一次性构造完整规则。

**2. 已经被打开的文件描述符不受约束。**
如果你在 apply 之前打开了 `/etc/shadow`，apply 之后照样能读。沙箱必须"先关笼子再开门"，进程启动时继承的 fd 要逐个审视（`/proc/self/fd`）。

**3. `READ_DIR` 和 `READ_FILE` 是两回事。**
允许读文件并不意味着能列目录；反过来允许列目录也不代表能读里面的文件。想"看不见某个目录里的文件名"，别给 `READ_DIR` 就是最直接的做法。

**4. 通配符不存在。**
Landlock 是路径前缀 + fd 引用，没有 `*.log` 这种模式匹配，也没有"按 inode 匹配"。要允许一个动态生成的路径集合，只能在规则里逐个 add。

**5. 错误码值得区分。**
- `EOPNOTSUPP`：内核不支持 / 该 ABI 不支持该权限位 / 内核编译时关了 Landlock；
- `EINVAL`：struct size 不对、权限位与 handled 不匹配（例如 allowed_access 里有 handled 之外的位，或 `parent_fd` 不是目录）；
- `EPERM`：忘了 `no_new_privs`，或当前进程已经有更严格的规则导致无法再 restrict（例如已处于沙箱中）。

`allowed_access` 必须是 handled 的子集，这一点在动态拼装规则时最容易出错：**handled 里没有的位，规则里也不能出现**，否则 `EINVAL`。

## 七、面试追问

**Q1：Landlock 和 seccomp 到底怎么选？**
不是二选一。seccomp 是"禁止危险 syscall"，Landlock 是"限制路径访问"。一个成熟的沙箱两者都用：seccomp 挡住 `ptrace`、`mount`、`keyctl`、`bpf` 等提权面，Landlock 挡住"合法 syscall 访问不该访问的文件"。如果只能选一个，做代码执行沙箱优先 seccomp（防提权），做多租户文件隔离优先 Landlock。

**Q2：为什么必须 `PR_SET_NO_NEW_PRIVS`？**
因为沙箱进程可能 `execve` 一个 setuid 二进制（比如 `su`、`ping`），执行后 euid 变化，如果不禁止，攻击者就能借 setuid 程序跳出受限状态。`no_new_privs` 保证 execve 不会带来权限提升，Landlock 因此才敢把策略"随 exec 继承"。

**Q3：Landlock 能限制出网吗？**
只能限制 TCP 的 `bind`/`connect` 端口（ABI v4+），不能限制目的 IP、不能限制 UDP、不能按域名过滤。想做 egress 控制还是要 netns + nftables，或者在应用层用 HTTP 代理 + 出口白名单。

**Q4：为什么性能开销极小？**
规则在 `restrict_self` 时被编译成一棵按 inode 组织的红黑树/层级结构，之后的每次 open 只是在遍历路径的每一级做一次树查找。官方给的数字是每次文件访问的额外开销在纳秒级。相比 SELinux 的"字符串匹配 + 审计日志"，Landlock 的路径匹配是有结构的。当然，**如果你在规则里加了上百个路径，路径遍历的层级查找会变多**，这是容量规划时要考虑的点。

**Q5：怎么验证沙箱真的生效了？**
在沙箱里跑 `cat /etc/shadow`、`echo x > /app/test`、`python3 -c "import os; os.listdir('/app')"`，然后看返回值是否是 `EACCES`。注意**必须是 `EACCES` 而不是 `ENOENT`**：前者是 Landlock 拦下的，后者是路径不存在。另外可以用 `strace -e trace=openat` 看失败的 errno。

## 小结

- Landlock 是**无特权、自限制、按路径**的沙箱机制，Linux 5.13 起，ABI 单调递增到 v6；
- 语义是**白名单**：handled 集合决定"管什么"，path_beneath 规则决定"允许什么"，没被 handled 的权限完全不受限；
- 规则不可追加、不可撤销、随 exec 继承，所以要"先在 launcher 里 apply，再 exec 工具进程"；
- 网络只到 TCP 端口，出网控制仍需 netns/nftables；`EXECUTE` 只管 `execve`，`mmap(PROT_EXEC)` 只需 `READ_FILE`；
- 和 seccomp、namespace、cgroup 组合，才是完整的 Agent 工具沙箱。
