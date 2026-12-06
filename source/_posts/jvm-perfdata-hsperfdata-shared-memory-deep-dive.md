---
title: 【JVM 底层】PerfData 与 hsperfdata 深度解析：jps/jstat 背后的共享内存文件
date: 2026-12-06 08:00:00
tags:
  - Java
  - JVM
  - PerfData
  - jstat
  - 性能诊断
categories:
  - JVM 底层
author: 东哥
---

# 【JVM 底层】PerfData 与 hsperfdata 深度解析：jps/jstat 背后的共享内存文件

## 前言

线上排障时，我们习惯性敲下 `jps -l`、`jstat -gcutil <pid> 1000`。这两个命令几乎从不失手，于是很少有人追问一句：**jps 是怎么“发现”JVM 的？jstat 又是从哪里读到堆使用率的？**

答案不是 JMX，也不是 attach API，而是一个经常被忽略的机制：**PerfData**。JVM 在启动时会在 `/tmp/hsperfdata_<user>/<pid>` 创建一个内存映射文件，把线程数、堆使用量、GC 次数和耗时、JIT 编译统计等计数器写进去。jps、jstat、jcmd 的很多只读指标，都是直接读这个文件。

理解它有三个直接收益：

1. **排障不再玄学**：`jps` 看不到进程、`jstat` 报 “not found”，你能立刻判断是 PID namespace、权限、`/tmp` 挂载还是 `PerfDisableSharedMem` 的问题。
2. **知道性能代价**：PerfData 文件在 `/tmp` 上，如果 `/tmp` 是慢盘或网络盘，JVM 写计数器会产生可观测的抖动。
3. **面试加分**：这是“JDK 工具链原理”里区分度很高的一层，能讲清的人不多。

本文从文件布局讲到 Java 解析代码，再讲容器与生产环境的坑。

---

## 一、PerfData 到底是什么

JVM 内部维护一组**性能计数器（performance counter）**，分两类：

| 类型 | 更新方式 | 例子 | 读取开销 |
|---|---|---|---|
| 常量/单调计数 | 事件发生时累加 | `java.class.loaded`、`sun.gc.collector.0.invocations` | 极低，一次内存写 |
| 变量/采样值 | 周期性或读取时更新 | `java.heap.used`、`java.threads.live` | 低，读取共享内存 |
| 字节码/编译器统计 | JIT 线程更新 | `sun.ci.*`、编译时间 | 低 |

这些计数器不是放在 Java 堆里，而是放在一块**进程间共享的内存区域**。HotSpot 的实现是：

- 在 `/tmp/hsperfdata_<用户名>/` 下创建一个以 PID 命名的文件；
- 用 `mmap(MAP_SHARED)` 把文件映射进 JVM 地址空间；
- 文件头部是 **Prologue**，后面是一串 **Entry**，每个 Entry 对应一个计数器；
- JVM 运行时直接改映射内存，内核负责把脏页回写；
- JVM 正常退出时删除文件，`kill -9` 或崩溃时文件可能残留。

所以 `jstat` 根本不需要跟 JVM 通信：它只是**打开同一个文件、按同样的二进制格式解析**。这也是为什么 jstat 在 JVM 完全卡死（比如 STW 很久、线程全部阻塞）时仍然能工作——只要进程还在，共享内存就还在。

> 一句话总结：**PerfData 是 JVM 暴露给外部工具的一块只读（对工具而言）共享内存，jps/jstat 是它的解析器。**

---

## 二、文件布局：Prologue 与 Entry

### 2.1 目录与文件名

默认路径：

```text
/tmp/hsperfdata_<user>/<pid>
```

例如：

```text
/tmp/hsperfdata_app/12345
```

几个细节：

- `<user>` 是**启动 JVM 的操作系统用户名**，不是应用名；
- 目录权限通常是 `rwxr-xr-x`，文件权限 `rw-r--r--`，所以**同机其他用户可以读**（这也是信息泄露面）；
- PID 是**当前 PID namespace 内的 PID**；
- 可以通过 `-XX:PerfDataSaveFile=<path>` 改变保存路径（配合 `-XX:+PerfDataSaveToFile` 在退出时落盘）；
- `-XX:+PerfDisableSharedMem` 会关闭共享内存文件，jps/jstat 就读不到了。

### 2.2 Prologue 结构

Prologue 是一个固定头部，关键字段如下（HotSpot 的 `PerfDataPrologue`）：

| 字段 | 类型 | 含义 |
|---|---|---|
| `magic` | int | 魔数 `0xcafec0c0`，用于识别文件 |
| `byte_order` | byte | 字节序标记（大端/小端） |
| `major_version` | byte | 主版本 |
| `minor_version` | byte | 次版本 |
| `accessible` | byte | 是否可访问 |
| `used` | int | 已使用字节数 |
| `overflow` | int | 是否发生过溢出 |
| `mod_time_stamp` | long | 最后修改时间戳 |
| `entry_offset` | int | 第一个 Entry 的偏移 |
| `num_entries` | int | Entry 数量 |

### 2.3 Entry 结构

每个 Entry 大致是：

| 字段 | 类型 | 含义 |
|---|---|---|
| `entry_length` | int | 本条目的总长度 |
| `name_offset` | int | 名称字符串相对本条目起点的偏移 |
| `vector_length` | int | 向量长度（标量为 0） |
| `data_type` | byte | `B`=byte、`I`=int、`J`=long |
| `flags` | byte | 是否有单位、是否可采样等 |
| `data_units` | byte | 单位（`B`/`K`/`M`/`T`、`ns` 等） |
| `data_variability` | byte | `C`=常量、`M`=单调、`V`=可变 |
| `data_offset` | int | 数据区相对本条目起点的偏移 |

名称和单位是变长字符串，所以 Entry 不是定长结构，解析时必须按 `entry_length` 步进，不能假设固定大小。

### 2.4 常见计数器名称

| 计数器 | 含义 |
|---|---|
| `java.threads.live` | 当前存活线程数 |
| `java.threads.daemon` | 守护线程数 |
| `java.threads.started` | 累计启动线程数 |
| `java.class.loaded` | 累计加载类数 |
| `java.class.unloaded` | 累计卸载类数 |
| `java.heap.used` | 堆已用字节 |
| `java.heap.committed` | 堆已提交字节 |
| `java.heap.max` | 堆最大字节 |
| `java.nonheap.used` | 非堆已用 |
| `sun.gc.collector.0.invocations` | 第 0 个收集器次数 |
| `sun.gc.collector.0.time` | 第 0 个收集器累计耗时（ns） |
| `sun.gc.generation.0.space.0.used` | 新生代 Eden 使用量 |
| `sun.rt.createVmBeginTime` | JVM 创建开始时间（ms） |

`jstat -gc` 的绝大多数列，都能在这些计数器里找到对应项。

---

## 三、jps 与 jstat 的读取流程

### 3.1 jps 如何发现 JVM

`jps` 的大致流程：

1. 扫描 `/tmp/hsperfdata_<当前用户>/` 目录；
2. 文件名必须是纯数字（PID）；
3. 打开文件，校验 `magic`、`byte_order`、版本号；
4. 判断进程是否仍存活（进程存在性检查）；
5. 读取 Entry，找出 `sun.rt.javaCommand` 之类的条目，得到主类/命令行；
6. 输出 PID 与类名。

关键结论：**jps 只看当前用户的目录**。所以：

- `sudo -u app jps` 能看到 app 用户的 JVM，root 直接 `jps` 不一定能看到；
- 容器里 `jps` 只看到本 PID namespace 内的 JVM；
- `jps` 看不到进程，不一定是 JVM 没启动，可能只是 PerfData 文件没创建成功。

### 3.2 jstat 如何读指标

`jstat` 的流程更简单：

1. 拼出 `/tmp/hsperfdata_<user>/<pid>`；
2. 解析 Prologue 和 Entry；
3. 按 `-gc`、`-gcutil`、`-class`、`-compiler` 等选项取对应计数器；
4. 按固定间隔重复读取，打印差值或比率。

它不需要 attach，不需要 JVM 配合，所以对应用几乎零侵入。代价是：**只能读计数器，不能执行命令**。要执行 `jcmd GC.heap_dump` 这类操作，仍然要走 attach 机制。

---

## 四、Java 代码：手写一个 PerfData 解析器

下面代码演示如何读取本机某个 PID 的 PerfData 文件，解析出所有计数器的名称、类型和值。生产环境建议只做只读诊断，不要写入。

```java
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.MappedByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.util.LinkedHashMap;
import java.util.Map;

public final class PerfDataReader {

    private static final int MAGIC = 0xcafec0c0;

    public static Map<String, String> read(long pid) throws IOException {
        String user = System.getProperty("user.name");
        Path file = Paths.get("/tmp", "hsperfdata_" + user, Long.toString(pid));
        if (!Files.isReadable(file)) {
            throw new IOException("perfdata not readable: " + file);
        }

        try (FileChannel ch = FileChannel.open(file, StandardOpenOption.READ)) {
            MappedByteBuffer buf = ch.map(FileChannel.MapMode.READ_ONLY, 0, ch.size());
            buf.order(ByteOrder.nativeOrder());

            int magic = buf.getInt(0);
            if (magic != MAGIC) {
                throw new IOException("bad magic: 0x" + Integer.toHexString(magic));
            }

            byte byteOrder = buf.get(4);
            ByteOrder order = (byteOrder == 0) ? ByteOrder.BIG_ENDIAN : ByteOrder.LITTLE_ENDIAN;
            buf.order(order);

            int entryOffset = buf.getInt(24);
            int numEntries = buf.getInt(28);

            Map<String, String> result = new LinkedHashMap<>();
            int pos = entryOffset;
            for (int i = 0; i < numEntries; i++) {
                int entryLength = buf.getInt(pos);
                int nameOffset = buf.getInt(pos + 4);
                int vectorLength = buf.getInt(pos + 8);
                byte dataType = buf.get(pos + 12);
                byte flags = buf.get(pos + 13);
                byte units = buf.get(pos + 14);
                byte variability = buf.get(pos + 15);
                int dataOffset = buf.getInt(pos + 16);

                String name = readString(buf, pos + nameOffset);
                String unit = ((flags & 0x01) != 0) ? readString(buf, pos + units) : "";
                String value = readValue(buf, pos + dataOffset, vectorLength, dataType);

                result.put(name, value + (unit.isEmpty() ? "" : " " + unit));
                pos += entryLength;
            }
            return result;
        }
    }

    private static String readString(ByteBuffer buf, int offset) {
        int end = offset;
        while (buf.get(end) != 0) {
            end++;
        }
        byte[] bytes = new byte[end - offset];
        for (int i = 0; i < bytes.length; i++) {
            bytes[i] = buf.get(offset + i);
        }
        return new String(bytes, StandardCharsets.UTF_8);
    }

    private static String readValue(ByteBuffer buf, int offset, int vectorLength, byte type) {
        int len = Math.max(vectorLength, 1);
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < len; i++) {
            if (i > 0) sb.append(',');
            switch (type) {
                case 'J' -> sb.append(buf.getLong(offset + i * 8));
                case 'I' -> sb.append(buf.getInt(offset + i * 4));
                case 'B' -> sb.append(buf.get(offset + i));
                default -> sb.append('?');
            }
        }
        return sb.toString();
    }

    public static void main(String[] args) throws Exception {
        long pid = Long.parseLong(args[0]);
        read(pid).forEach((k, v) -> {
            if (k.startsWith("java.") || k.startsWith("sun.gc")) {
                System.out.printf("%-45s %s%n", k, v);
            }
        });
    }
}
```

几个实现要点：

- `entry_length` 是唯一的步进依据，不能用固定结构体大小；
- 字符串以 `\0` 结尾，必须按字节读，不能按字符；
- `vector_length > 0` 表示数组型计数器，要循环读；
- `flags` 的最低位表示是否有单位字符串；
- 字节序要按 Prologue 的 `byte_order` 设置，跨架构（x86/ARM）时尤其重要。

---

## 五、生产环境的六个坑

### 坑 1：容器里 `/tmp` 不可写，PerfData 创建失败

如果容器根文件系统只读，或者 `/tmp` 被挂载为只读，JVM 启动时会报：

```text
Cannot create perf memory file: /tmp/hsperfdata_app/1
```

表现是：应用能启动，但 `jps`/`jstat` 看不到。解决方式是挂一个可写的 `emptyDir` 到 `/tmp`，或者接受“工具不可用”的事实并改用 JMX/Actuator。

### 坑 2：PID namespace 导致“PID 对不上”

容器内 `jps` 看到的是容器内 PID，宿主机 `jps` 看到的是宿主机 PID。宿主机上执行：

```bash
jcmd <host-pid> GC.heap_info
```

可以工作，但前提是 attach 机制能访问到目标进程的 `/proc/<pid>`，并且用户一致、`/tmp` 路径可见。K8s 里最常见的做法是 `kubectl exec` 进容器执行，而不是在宿主机上猜 PID。

### 坑 3：`PerfDisableSharedMem` 让工具全部失效

低延迟服务常加：

```bash
-XX:+PerfDisableSharedMem
```

它能避免 PerfData 文件脏页回写带来的抖动，但代价是 `jps`、`jstat` 以及部分 `jcmd` 只读指标不可用。建议：

- 延迟敏感的核心服务开启，同时保证有 JMX/Prometheus 指标兜底；
- 普通业务服务不要盲目开启，否则排障时少一件趁手工具。

### 坑 4：`/tmp` 是网络盘或慢盘

PerfData 是 `mmap` 的共享文件，脏页回写由内核决定。如果 `/tmp` 挂载在 NFS、云盘或高负载的本地盘上，JVM 写计数器可能触发**同步回写或 page fault 抖动**。典型现象是：

- 应用 P99 偶发尖刺，GC 日志正常；
- `iostat` 看到 `/tmp` 所在设备有周期性小写入；
- 把 `/tmp` 换成 tmpfs 后尖刺消失。

容器环境通常 `/tmp` 是 tmpfs，问题不大；物理机/虚机要检查挂载。

### 坑 5：`kill -9` 留下僵尸文件

JVM 被 `SIGKILL` 后不会删除 PerfData 文件，`/tmp/hsperfdata_<user>/` 下会残留 PID 文件。`jps` 通常会通过进程存在性检查过滤掉，但：

- PID 被复用后，可能出现“同名文件但内容属于旧进程”的误读；
- 大量残留文件会占用 inode（每个文件很小，但数量可能上万）。

治理方式：定期清理超过 N 天且对应 PID 不存在的文件；不要直接 `rm -rf /tmp/hsperfdata_*`，避免误删正在运行的 JVM。

### 坑 6：信息泄露

PerfData 文件默认对其他用户可读，里面包含：

- 主类名、JVM 参数（可能含密码、Token）；
- 堆大小、GC 配置；
- 线程数、类加载数。

在多租户物理机上，这是实打实的信息泄露面。建议：

- 用独立用户运行 JVM；
- 目录权限收紧到 `700`；
- 不要把敏感参数放在命令行（用环境变量或配置中心，虽然环境变量也能被读，但至少不进 `sun.rt.javaCommand`）。

---

## 六、和 JMX、attach、JFR 的分工

| 机制 | 数据来源 | 是否需要 JVM 配合 | 典型用途 |
|---|---|---|---|
| PerfData | 共享内存文件 | 否（只读） | jps/jstat 快速看 GC、堆、线程 |
| JMX | MBeanServer RMI | 是 | 应用指标、连接池、自定义 MBean |
| attach | 动态加载 agent | 是 | jcmd、Arthas、JFR 启停、堆转储 |
| JFR | 环形缓冲区 | 是 | 低开销事件记录、在线分析 |

一个实用的排障顺序：

1. `jps -l` 确认进程与主类；
2. `jstat -gcutil <pid> 1000` 看 GC 趋势；
3. `jcmd <pid> VM.flags`、`Thread.print` 看配置与线程；
4. 需要方法级/分配级证据时，再上 async-profiler、JFR。

PerfData 适合“30 秒内判断方向”，不适合做长期监控。长期监控请用 Micrometer + Prometheus。

---

## 七、面试追问

**Q1：jstat 为什么在应用卡死时还能用？**

因为 jstat 不通过 attach 或 JMX 与 JVM 通信，而是直接读 `/tmp/hsperfdata_<user>/<pid>` 的共享内存映射文件。只要进程还在、文件还在，就能读到计数器。它读不到的是需要执行代码才能得到的信息（比如线程栈、堆直方图）。

**Q2：`jps` 看不到进程，可能有哪些原因？**

按概率排序：

1. 用户不一致（PerfData 目录按用户隔离）；
2. 容器 PID namespace 不同；
3. `/tmp` 不可写，PerfData 文件没创建；
4. 开启了 `-XX:+PerfDisableSharedMem`；
5. JVM 已经退出，文件残留但进程不存在；
6. `/tmp` 被 `PrivateTmp=true`（systemd）隔离。

**Q3：PerfData 会影响应用性能吗？**

正常情况影响极小，因为只是内存写。但在 `/tmp` 是慢盘、脏页回写压力大、或容器内存紧张时，可能表现为偶发延迟尖刺。延迟敏感服务可以用 `-XX:+PerfDisableSharedMem` 关闭，代价是失去 jps/jstat。

**Q4：为什么 PerfData 文件里能看到启动参数？**

JVM 会把 `sun.rt.javaCommand` 等运行时信息写入计数器，jps 用它展示主类。命令行参数如果包含密码，就会落在这个文件里。所以敏感信息不要放命令行。

**Q5：能不能自己往 PerfData 里写指标？**

可以，但不建议。HotSpot 没有稳定的公共 API，内部 `Perf` 类不是规范接口，不同 JDK 版本可能变化。要暴露自定义指标，用 JMX、Micrometer 或 OTel，别碰 PerfData。

---

## 八、小结

- PerfData 是 JVM 用 `mmap` 暴露的一块共享内存文件，路径 `/tmp/hsperfdata_<user>/<pid>`；
- jps 靠扫描目录 + 校验文件头发现 JVM，jstat 靠解析 Entry 读取计数器；
- 它零侵入、JVM 卡死也能读，但只能读计数器，不能执行命令；
- 容器、只读 `/tmp`、PID namespace、`PerfDisableSharedMem` 是最常见的四个“工具失效”原因；
- 理解它，排障时能少走很多弯路，面试时也能讲出别人讲不出的底层细节。

下一篇会讲 JVM 的另一块“冷门但强大”的机制：Compiler Control，用指令文件在运行时精确控制 JIT 的编译、内联与排除。
