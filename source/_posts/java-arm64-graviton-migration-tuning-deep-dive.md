---
title: 【Java 性能】ARM64 迁移深度实战：Graviton/倚天上的 JVM、JNI 与多架构镜像
date: 2026-12-11 08:10:00
tags:
  - Java
  - ARM64
  - 性能调优
  - 云原生
categories:
  - 性能调优
author: 东哥
---

# 【Java 性能】ARM64 迁移深度实战

## 前言

「Java 不是一次编写、到处运行吗？换个 CPU 架构改个镜像 tag 就行了吧。」

这句话在 90% 的场景下成立，在剩下的 10% 里会让你在凌晨三点对着 `SIGILL`、`UnsatisfiedLinkError` 和一条平得可疑的 P99 曲线发呆。而 2025 年之后，这 10% 变成了常态：AWS Graviton、阿里云倚天 710、华为鲲鹏 920、Ampere Altra，ARM 服务器已经不是「便宜试水」的选项，而是很多公司默认的机型。

这篇文章讲清楚三件事：**ARM64 上 JVM 到底哪里不一样、JNI 依赖怎么系统性排查、多架构镜像与灰度怎么做**。所有结论都可以用一条 `-XX:+PrintFlagsFinal` 和一个基准脚本自己验证。

---

## 一、先破除一个误解：字节码一样，机器码不一样

Java 的可移植性停在字节码层。往下走，JIT 会针对目标架构生成不同的指令：

| 层面 | x86-64 | AArch64 | 是否影响你 |
|---|---|---|---|
| 字节码 / 类文件 | 相同 | 相同 | 否 |
| JVM 实现 | HotSpot x86 端口 | HotSpot aarch64 端口 | 参数兼容性有坑 |
| JIT 指令选择 | AVX2/AVX-512、`lock` 前缀 | NEON 128 位、`ldxr/stxr`、LSE | 性能曲线会变 |
| 内存模型实现 | TSO（强） | 弱内存序 + `dmb ish` | 并发 bug 可能暴露 |
| Native 库 | `.so` x86-64 | `.so` aarch64 | 必须重编/换 classifier |
| 容器镜像 | amd64 manifest | arm64 manifest | 必须多架构构建 |

**内存模型这一行值得展开**，因为它是「迁移后偶发诡异 bug」的头号来源。

Java 内存模型（JMM）在两种架构上给出的**语义保证是一样的**，所以正确的并发代码不会因为换架构而变错。但 x86 是 TSO，很多违反 JMM 的写法在 x86 上「碰巧能跑」——比如缺 `volatile` 的双检锁、依赖 store 顺序的无锁队列。到了 ARM 的弱内存序上，重排真的会发生，bug 就出来了。

所以迁移 ARM 的第一份收益往往不是省钱，而是**免费帮你做了一次并发正确性测试**。上线前跑一遍 `jcstress` 或者开 `-XX:+StressLCM -XX:+StressGCM`（需要 debug 版 JVM）比什么都值。

---

## 二、JVM 在 ARM64 上的四个真实差异

### 2.1 原子指令：LL/SC 与 LSE

AArch64 早期只有 `ldxr/stxr`（Load-Exclusive / Store-Exclusive）这对指令，CAS 要靠循环重试：

```asm
retry:
  ldxr  x0, [x1]
  cmp   x0, x2
  b.ne  fail
  stxr  w3, x2, [x1]
  cbnz  w3, retry      ; 被别的核打断就重来
```

高竞争下这个循环会大量空转。ARMv8.1 引入 LSE（Large System Extensions）后有了单指令原子操作 `casal`、`ldadd`，HotSpot 通过 `-XX:+UseLSE` 使用它（JDK 10 引入，较新版本默认开启；可以用 `-XX:-UseLSE` 做对照实验）。

**结论**：如果你的服务有高竞争的 `AtomicLong`/`ConcurrentHashMap` 热点，在 ARM 上先用 `-XX:+PrintFlagsFinal | grep UseLSE` 确认，再压测对比。老 JDK 8 的 aarch64 端口没有 LSE，高并发下 CAS 吞吐会明显低于同代 x86。

### 2.2 CRC32 / CRC32C：校验密集型应用的隐形税

Kafka 的每个 RecordBatch、Elasticsearch 的 translog、以及大量自研协议都用 CRC32C 做完整性校验。

- x86 有 SSE4.2 的 `crc32` 指令，更新的平台还有 `PCLMULQDQ`（AVX-512 下是 `VPCLMULQDQ`）做折叠计算；
- AArch64 有 CRC 扩展（`crc32x` 等），JDK 也有对应 intrinsic，但**向量化宽度和折叠能力通常不如 x86 的 PCLMUL 路径**。

结果是：一个 CPU 打满在压缩/校验上的服务（Kafka broker、日志采集、网关 body 校验），迁到 ARM 后 CPU 使用率可能上升 10%~30%。这不是 bug，是微架构差异。**压测时必须用真实的消息体大小和压缩算法**，别用空 body 跑吞吐。

### 2.3 自动向量化宽度：NEON 128 位 vs AVX2/AVX-512

`Arrays.equals`、`String.indexOf`、`arraycopy`、`Math` 里的一些批量操作，HotSpot 会用 SIMD 指令。x86 上最宽 512 位，aarch64 主流仍是 NEON 的 128 位（SVE 在 HotSpot 里还没有大规模用起来）。

对 CRUD 服务无感，但对「大数组比较、大字符串处理、图片/音频编解码」这类服务，单核吞吐会下降。判断方法很土但有效：**用 JMH 把热点方法单独跑一遍**，不要只压接口。

### 2.4 启动参数：x86 专属 flag 会让 JVM 直接拒绝启动

这是最常见、也最冤的迁移故障：

```
Unrecognized VM option 'UseAVX=2'
Error: Could not create the Java Virtual Machine.
```

`-XX:+UseAVX`、`-XX:UseSSE`、`-XX:+UseSHA`（部分实现）这类参数在 aarch64 上不存在。启动脚本里从别处抄来的调优参数，在 ARM 上直接让进程起不来。**迁移前先 grep 一遍所有 `JAVA_OPTS`**：

```bash
grep -rEn "UseAVX|UseSSE|UseSHA|UseAES|UseBMI|UseADX|UseCLMUL" deploy/ helm/ k8s/ Dockerfile*
```

---

## 三、JNI：迁移的真正工作量所在

纯 Java 应用迁 ARM 通常一天搞定；带 JNI 的应用可能要两周。因为**每一个 native 依赖都要单独确认有没有 aarch64 构建**。

### 3.1 三步盘点

```bash
# 1) fat jar 里有没有 .so
unzip -l app.jar | grep -E '\.so$|\.dll$|\.dylib$'

# 2) 依赖树里有没有 native artifact
mvn -q dependency:tree | grep -iE "native|jni|tcnative|netty-transport"

# 3) 本地缓存里已下载的 so 是什么架构
find ~/.m2 -name "*.so" -exec file {} \; | grep -v aarch64
```

`file` 的输出里出现 `ELF 64-bit LSB shared object, x86-64` 就是定时炸弹：在 ARM 上加载会报 `wrong ELF class` 或直接 `SIGILL`。

### 3.2 常见依赖的 ARM64 情况

| 依赖 | ARM64 支持 | 注意点 |
|---|---|---|
| `netty-transport-native-epoll` | ✅ 有 `linux-aarch64` classifier | **不显式加 classifier 会静默回退 NIO** |
| `netty-tcnative-boringssl-static` | ✅ 有 `linux-aarch64` | 版本要与 Netty 对齐 |
| `snappy-java` / `zstd-jni` / `lz4-java` | ✅ 较新版本提供 | 老版本可能只有 x86 |
| `rocksdbjni` | ✅ | Flink/Kafka Streams 场景必查 |
| `sqlite-jdbc` | ✅ | |
| 自研 JNI / JNA 调用的 `.so` | ❓ | 必须用目标架构重新编译 |

最隐蔽的是 Netty：`Epoll.isAvailable()` 返回 `false` 时它不会报错，只会用 NIO。你的服务能跑，但连接数一上来性能断崖。所以**必须显式断言**：

```java
@Slf4j
@Component
public class PlatformSelfCheck implements ApplicationRunner {

    @Override
    public void run(ApplicationArguments args) {
        String arch = System.getProperty("os.arch");   // Linux ARM64 上是 aarch64
        boolean arm = "aarch64".equals(arch) || "arm64".equals(arch);
        boolean epoll = io.netty.channel.epoll.Epoll.isAvailable();
        log.info("platform arch={} epoll={} nettyNative={}", arch, epoll,
                epoll ? "epoll" : "nio-fallback");

        if (arm && !epoll && requiresHighConcurrency()) {
            // 直接快速失败，别让它带着 NIO 上线
            throw new IllegalStateException("epoll native transport unavailable on " + arch);
        }
    }
}
```

配套的 `pom.xml` 要把 classifier 写清楚（用 Maven 的 `os-maven-plugin` 的 `os.detected.classifier` 或 BuildKit 的 `TARGETARCH` 注入）：

```xml
<dependency>
  <groupId>io.netty</groupId>
  <artifactId>netty-transport-native-epoll</artifactId>
  <classifier>${netty.native.classifier}</classifier>
</dependency>
```

### 3.3 JNI 崩溃的三种形态

| 现象 | 含义 | 排查 |
|---|---|---|
| `UnsatisfiedLinkError: ... cannot open shared object file` | 找不到 so（路径/包名） | `-Djava.library.path`、`System.loadLibrary` 日志 |
| `UnsatisfiedLinkError: ... wrong ELF class` | 架构或位数不对 | `file` 看 so 的架构 |
| `SIGILL`（hs_err 里 `SIGILL (0x4)`） | 指令集不被当前 CPU 支持 | 常见于 ARMv9/SVE 编译的 so 跑在 ARMv8 上 |

第三种最坑，因为它在启动时可能不崩，跑到某个代码路径才崩。hs_err 的 `Problematic frame` 会指向 `C  [libxxx.so+0x...]`，这时候 `objdump -d` 看那几条指令是不是 `sve` 前缀就能确认。

---

## 四、多架构镜像：别在 CI 里用 QEMU 硬扛

三种做法，按推荐度排序：

**方案 A：CI 分架构构建，manifest 合并（推荐）**

```yaml
# GitHub Actions 片段
strategy:
  matrix:
    platform: [linux/amd64, linux/arm64]
steps:
  - uses: docker/build-push-action@v6
    with:
      platforms: ${{ matrix.platform }}
      push: true
      tags: registry/app:${{ github.sha }}-${{ strategy.job-index }}
# 最后 docker manifest create 合并成同一个 tag
```

**方案 B：buildx 多平台一次构建**。简单，但 ARM 部分走 QEMU 模拟编译，Maven 打包 + JIT 预热能慢 5~10 倍，大型项目会把 CI 拖到不可用。

**方案 C：交叉编译**。只适合纯 Java（无 native 编译）的项目，本质还是方案 A。

Dockerfile 里的关键写法：

```dockerfile
# 构建阶段用构建机架构，避免 QEMU
FROM --platform=$BUILDPLATFORM maven:3.9-eclipse-temurin-21 AS build
ARG TARGETARCH
WORKDIR /src
COPY . .
RUN mvn -q -DskipTests package \
 && cp target/app.jar /app.jar

FROM eclipse-temurin:21-jre
ARG TARGETARCH
COPY --from=build /app.jar /app.jar
ENTRYPOINT ["java","-XX:MaxRAMPercentage=70","-jar","/app.jar"]
```

`--platform=$BUILDPLATFORM` 是性能关键：让 Maven 在原生架构上跑，只让最终产物进入目标架构的基础镜像。`TARGETARCH` 用于选择 native classifier（`amd64` → `linux-x86_64`，`arm64` → `linux-aarch64`）。

---

## 五、性能对比怎么做才算数

迁移评审里最常见的一句废话是「ARM 便宜 20%」。便宜不等于划算，要算**单位请求成本**：

```
单位成本 = 实例小时单价 / (QPS × 平均 CPU 利用率可承载系数)
```

基准测试的四条纪律：

1. **固定 CPU 配额**。比较 `2 vCPU` 的 x86 和 `2 vCPU` 的 ARM 才有意义；ARM 单核 IPC 通常略低但核数多，用整机比会得出相反结论。
2. **等 JIT 预热**。两种架构的编译阈值、内联决策不同，压测前至少跑 3~5 分钟或 10 万请求，否则测的是解释执行。
3. **看 P99 和 CPU 秒，不只看 QPS**。ARM 往往吞吐持平但 P99 更稳（无 turbo、频率固定），也可能相反（单核性能低导致长尾变长）。
4. **用真实 payload**。压缩、JSON 序列化、CRC 校验的差异，只有真实数据能体现。

一个可复用的对比表模板：

| 指标 | x86 (c7i.2xlarge) | ARM (c7g.2xlarge) | 差异 |
|---|---|---|---|
| 吞吐 (req/s) | 12,400 | 11,800 | -4.8% |
| P99 (ms) | 48 | 44 | -8.3% |
| P99.9 (ms) | 210 | 180 | -14% |
| CPU 使用率 | 72% | 78% | +6pt |
| 单位请求成本 | 1.00 | 0.83 | **-17%** |

（以上是示意数据，结论要自己跑。）

---

## 六、上线路径与回滚

1. **同 tag 双架构**：`registry/app:1.2.3` 的 manifest 同时含 amd64/arm64，调度到哪种节点就跑哪种，回滚只改节点池。
2. **灰度按流量比例**：入口按 5% → 20% → 50% → 100% 分桶，每档观察 30 分钟，对比错误率、P99、CPU、GC 次数。
3. **保留 x86 节点池至少两周**，并且**保留一份 amd64 镜像**（别只 push 了 arm64 就删旧 tag）。
4. **回滚判据前置**：错误率 > 基线 + 0.5pt、P99 > 基线 × 1.3、CPU > 85% 持续 10 分钟——任一触发即回。

---

## 七、八个坑

1. **`os.arch` 的值不统一**：Linux ARM64 返回 `aarch64`，macOS 返回 `arm64`。判断要两个都认。
2. **`/proc/cpuinfo` 的特性位不可信**：容器里可能看到宿主的 flags，`Features` 里有 `sve` 不代表你的 cgroup 能用。以实际执行结果为准。
3. **64K 页内核**：部分 ARM 发行版默认 64K 页，`getconf PAGESIZE` 会是 65536。JVM 的 `-XX:LargePageSizeInBytes`、某些 JNI 的 `mmap` 对齐假设都会受影响；跨这种内核和 4K 内核混部，务必统一。
4. **async-profiler / JFR 的 native 部分**：async-profiler 要用 `linux-arm64` 版本，否则 attach 失败或采不到栈。
5. **JIT 编译线程抢核**：2 核容器里 `CICompilerCount` 默认可能只有 2，ARM 单核慢，预热期更长，启动探针的 `initialDelay` 要给够。
6. **NUMA 拓扑更碎**：多 die 的 ARM 服务器 `numactl -H` 会看到多个节点，跨节点访存延迟差异比 x86 双路更明显；JVM 不感知，靠绑核或 `numactl --interleave`。
7. **依赖里的 `.so` 藏在嵌套 jar 里**：fat jar 的 `BOOT-INF/lib/xxx.jar` 内部还有 `.so`，`unzip -l` 只看一层会漏。
8. **CI 缓存串架构**：Maven/npm 缓存里如果混入了 x86 的 native 产物，会在 ARM 构建时被复用，报错信息完全不指向根因。按 `TARGETARCH` 分 key。

---

## 八、面试追问

**Q1：Java 代码迁 ARM 需要改吗？**
正确的代码不用改。但依赖 x86 强内存序「碰巧正确」的代码会暴露问题；依赖 x86 专属 JVM 参数的启动脚本会直接起不来；JNI 依赖必须换 aarch64 构建。所以「不用改代码」不等于「不用改工程」。

**Q2：为什么 ARM 上无锁队列可能变慢？**
CAS 在 ARMv8.1 之前只能靠 `ldxr/stxr` 重试循环，高竞争下大量空转；即使有 LSE，弱内存序下每次发布/获取都可能需要 `dmb ish`，比 x86 的 `lock` 前缀在低竞争时更贵。结论：**低竞争差别不大，高竞争必须实测**。

**Q3：怎么确认 Netty 用的是 epoll 而不是 NIO？**
`Epoll.isAvailable()` + 启动日志断言；再看 `jstack` 里的线程名（`epollEventLoopGroup` vs `nioEventLoopGroup`）。NIO 回退不会报错，这是最容易被忽略的性能退化。

**Q4：多架构镜像为什么不能只用 buildx 一把梭？**
ARM 那部分走 QEMU 模拟，编译期 CPU 密集任务慢 5~10 倍，大项目 CI 时间不可接受。正确做法是分架构原生构建再合并 manifest。

**Q5：ARM 一定更便宜吗？**
看负载类型。吞吐型、无状态、纯 Java 的服务通常性价比更高；单核性能敏感（加解密、压缩、复杂计算）或 native 依赖多的服务，可能因为 CPU 使用率上升而抵消单价优势。必须用「单位请求成本」而不是「实例单价」比较。

---

## 总结

- 字节码相同，但 **JIT 指令、内存序、SIMD 宽度、原生库** 四层都变了。
- ARM 的弱内存序会免费帮你抓出并发 bug，`jcstress` 值得跑一遍。
- JNI 是迁移的主要工作量：**盘点 → 换 classifier → 启动断言**，三步不能省。
- Netty 的 epoll 回退是静默的，必须显式检查。
- 多架构镜像用「分架构原生构建 + manifest 合并」，别让 QEMU 拖垮 CI。
- 成本评估用「单位请求成本」，压测要等 JIT 预热、固定 CPU 配额、用真实 payload。
