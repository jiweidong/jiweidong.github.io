---
title: 【Java 前沿】JVM 上跑 WebAssembly 深度实战：Chicory、GraalWasm 与沙箱插件落地
date: 2026-12-15 08:00:00
tags:
  - Java
  - WebAssembly
  - WASM
  - 沙箱
  - 安全
categories:
  - Java进阶
author: 东哥
---

# 【Java 前沿】JVM 上跑 WebAssembly 深度实战：Chicory、GraalWasm 与沙箱插件落地

## 前言

Java 服务里最怕什么？**执行一段「别人写的、你控制不了」的代码**。用户自定义的计费规则、运营配置的风控表达式、租户上传的插件、Agent 生成后要立刻跑的脚本——这些东西放在 JVM 里跑，就意味着类加载、反射、线程、文件、网络，全部暴露出去。

WASM 提供的正是另一个方向的安全模型：**没有 syscall、没有隐式能力、线性内存、入口必须显式导入**。它不是你熟悉的「Java 沙箱」（SecurityManager 已被废弃，见《内存马》与《SecurityManager 移除》两篇），而是把不可信代码放进一个数学上更干净的盒子里。

这篇文章讲三件事：WASM 的能力边界到底是什么；Java 侧三条落地路线（Chicory / wasmtime-java / GraalWasm）怎么选；以及把 WASM 做成「插件沙箱」时，资源限额、主机函数和观测该怎么设计。

## 一、WASM 执行模型的四条铁律

1. **线性内存（Linear Memory）**：一块连续的字节数组，按 64KiB 一页增长，32 位寻址上限 65536 页（4GiB）。指针是一个 `i32` 偏移量，不是真实地址。
2. **无系统调用**：WASM 指令集里没有 `open/read/socket`。要读文件、取时间、调 LLM，必须通过 **import 函数**由宿主显式提供。
3. **强类型边界**：跨边界只有 `i32/i64/f32/f64`（GC proposal 之后才有引用类型），字符串要自己写进线性内存再传指针+长度。
4. **能力即授权**：WASI 把文件、环境变量、时钟、随机数都做成「preopen / inherit」式的显式授权，默认什么都没有。这正是它比容器更细粒度的原因。

这四条决定了工程上的两个推论：

- **隔离性上限取决于宿主函数**，不是 WASM 本身。你导出了一个 `exec(String cmd)`，盒子就白做了。
- **DoS 风险在宿主侧**：WASM 没有「CPU 时间」概念，死循环会一直转。必须有 fuel / 超时 / 内存上限。

## 二、三条 Java 落地路线对比

| 维度 | Chicory | wasmtime-java | GraalWasm |
| --- | --- | --- | --- |
| 实现 | 纯 Java（解释器 + 可选 AOT 编译为字节码） | JNI 绑定 Wasmtime（Rust 内核） | Truffle/GraalVM 上的 WASM 引擎 |
| 运行时依赖 | 无（只要 JDK） | 需分发 `libwasmtime` 动态库（glibc/musl 要对） | 需 GraalVM 发行版 |
| 性能（计算密集） | 解释模式明显慢于原生；AOT 模式大幅改善 | 最好，接近原生 Wasm | 中等，JIT 后接近原生 |
| 启动/预热 | 快，纯 Java 类加载 | 快，但 native 库首次加载有成本 | 慢（Truffle 需要预热与 JIT） |
| WASI 支持 | preview1 为主的模块齐全 | preview1 完整，preview2/component 支持最好 | 覆盖 preview1 常用子集，preview2 支持较晚 |
| 容器/原生镜像 | 友好，可跑 GraalVM Native Image | 要处理 native 库打包 | 本身就是 GraalVM 生态 |
| 调试与可审计 | 全 Java，栈可读、可断点 | native 栈，问题定位跨语言 | 跨语言 |
| 适用 | 插件沙箱、规则引擎、需要极简依赖 | 性能敏感、已有 Rust/Wasmtime 团队 | 已在 GraalVM 上、需要 polyglot |

一句话选型：**要「零 native 依赖 + 好审计」选 Chicory；要「性能 + 完整 WASI」选 wasmtime-java；已经在 GraalVM 上且要多语言互操作选 GraalWasm**。

## 三、Chicory 最小可运行链路

以一个「风控规则插件」为例：WASM 模块导出 `check(ptr, len) -> i32`，入参是 JSON 字符串在线性内存中的位置，返回 0/1。

```xml
<dependency>
  <groupId>com.dylibso.chicory</groupId>
  <artifactId>runtime</artifactId>
  <version>1.0.0</version>
</dependency>
<dependency>
  <groupId>com.dylibso.chicory</groupId>
  <artifactId>wasi</artifactId>
  <version>1.0.0</version>
</dependency>
```

```java
// 示意：类名在 0.x → 1.x 迭代中调整过，以当前 README 为准
var module = Parser.parse(Path.of("/srv/plugins/risk.wasm"));

var wasi = WasiPreview1.builder()
        .withOptions(WasiOptions.builder()
                .withDirectory("/srv/plugins/data")   // 只授权这一个目录
                .withArguments(List.of("risk.wasm"))
                .build())
        .build();

var instance = Instance.builder(module)
        .withImportValues(wasi.toImportValues())
        .withMemoryLimits(64, 256)          // 最小 64 页, 最大 256 页 (16MiB)
        .build();

Memory memory = instance.exports().memory();
memory.writeString(0, "{\"amount\":9999,\"country\":\"XX\"}");

ExportFunction check = instance.export("check");
long[] r = check.apply(0, 31);
int decision = (int) r[0];
```

几个容易忽略的点：

- **`Instance` 不是线程安全的**。一个实例就是一份线性内存，多线程共享必须自己加锁，或者每线程一个实例（池化）。`Instance` 的构建成本远低于进程启动，池化很划算。
- **字符串编码**：WASM 侧通常按 UTF-8 解析，Java 侧 `writeString` 也是 UTF-8；如果插件是 C/Rust 编译的，注意长度是字节数不是字符数。
- **内存上限要写死**。默认允许增长到模块声明的 maximum，如果模块声明了 4GiB，恶意插件就能把 JVM 堆外内存打满。

### 3.1 主机函数：能力与计费都在这里

插件要记录审计、要计费、要读配置，都通过 import 暴露：

```java
var budget = new AtomicLong(2_000_000);   // 指令/预算配额

var imports = ImportValues.builder()
        .addFunction(new HostFunction("env", "charge", (inst, args) -> {
            long cost = args[0];
            if (budget.addAndGet(-cost) < 0) {
                throw new TrapException("quota exceeded");   // 直接 trap 掉本次调用
            }
            return new long[0];
        }))
        .build();
```

**主机函数的三条纪律**：

1. **校验一切入参**：`ptr` 和 `len` 必须在 `memory.size()` 范围内，`ptr + len` 要防 int 溢出；不能把负偏移传进 `readString`。
2. **不要暴露宽接口**：`readFile(String path)` 这类函数等于把整个文件系统交出去；要暴露的是「按 key 取配置」这种业务级窄接口。
3. **异常要转成 trap**：宿主抛 `RuntimeException` 会被当 JVM 异常穿透，可能留下半初始化状态；显式 trap 更安全，便于统一计费与审计。

## 四、资源限额：别让一个插件拖垮整个 JVM

WASM 的 DoS 面比你想的多：

| 攻击面 | 表现 | 防线 |
| --- | --- | --- |
| 死循环 | 一个核跑满，接口永不返回 | 外部超时 + 线程中断；Wasmtime 可用 fuel/epoch；Chicory 靠 host 分段调用点检查 |
| 内存增长 | `memory.grow` 持续成功 | 设置最大页数；JVM 侧也要有总数配额 |
| 表/间接调用爆炸 | 大量 `funcref` 扩容 | 表上限；限制模块体积与段数 |
| 递归 | 栈溢出/超时 | WASM 栈深度限制 + 宿主超时 |
| 大模块编译 | 启动期 CPU/内存尖刺 | 模块预校验、缓存已编译结果、限制大小 |

Chicory 这种纯解释器没有内建 fuel 计量，工程做法是「**把一次调用切成 N 段**」：要么在主机函数里扣减（上面的 `charge`），要么用外部 `ExecutorService` + `Future.get(timeout)` 兜底并丢弃实例。注意 `Thread.stop` 已不可用，超时后只能**丢弃实例**（并让它在线程结束时自然消亡），所以实例一定要「轻、可丢弃」。

Wasmtime 在这一点上更成熟：`fuel`（按指令数扣减）和 `epoch interruption`（按时间片中断）都是官方能力，适合严格 SLO 的场景。

## 五、性能：边界比计算贵

经验数据（量级参考，必须自测）：

- 一次跨宿主调用（Java → WASM → Java）在百纳秒级，和普通 Java 调用同量级；
- **真正贵的是数据拷贝**：把 1MB JSON 写进线性内存、再解析回来，比计算本身慢得多；
- 大对象应该「一次写入、多次只读」，或者把结构化数据放在宿主侧，只传句柄/ID。

基准测试必须用 JMH，并且要区分三种口径：

1. 冷启动（首次解析 + 编译/加载）；
2. 预热后纯计算（排除 JIT/GC 噪声）；
3. 端到端（含宿主函数、序列化、内存拷贝）。

一个常见的误判：拿 Chicory 解释模式去打 Wasmtime 原生基准，得出「慢 50 倍」的结论。如果计算量大，开启 Chicory 的 AOT（把 WASM 预编译成 Java 字节码）能显著缩小差距；如果计算量小，边界开销占比高，两者差距其实没那么夸张。

## 六、生产落地的六个坑

1. **WASI preview1 vs preview2/component model**：生态正在迁移，Chicory 和 GraalWasm 的 preview2 支持节奏不同；如果要用 component model，先确认目标运行时版本。
2. **native 库与容器**：wasmtime-java 的 `.so` 要匹配基础镜像的 libc（Alpine 是 musl）；多架构要分别打包。
3. **类加载与 Native Image**：Chicory 在 GraalVM Native Image 下需要 reflection/resource 配置；Chicory 的 AOT 产物是 Java 类，模型热更新时要重新注册。
4. **模块接口契约**：不要「WASM 导出什么就调什么」，要定义一个版本化的接口（`check` 的入参 schema、错误码），否则插件升级就是破坏性变更。
5. **可观测性**：每次调用记录 `pluginId/version/duration/instructions/trap`；把 trap 分类（OOM、quota、非法访问），否则线上只能看到「不知道为什么返回 500」。
6. **热更新与灰度**：模块是文件时，注意读文件与替换的原子性（临时文件 + rename），并保留旧版本用于回滚；实例池要按版本分组。

## 七、面试追问

**Q1：WASM 能替代容器吗？**
不能。容器隔离的是进程与文件系统，WASM 隔离的是「一段计算」。WASM 的边界更细、启动更快，但需要语言工具链支持、缺乏完整 OS 语义、生态库不如容器丰富。二者是互补：Agent 沙箱里常见的分层是「gVisor/Firecracker 兜底 + WASM 跑纯计算」。

**Q2：WASM 沙箱一定安全吗？**
WASM 的内存安全是语言级保证，但安全边界是**宿主函数**。只要宿主导出了高权限函数，就等于把权限交给模块；另外运行时自身也可能有 bug（JIT 逃逸、越界读写）。所以最小权限 + 审计 + 预算限额三件套缺一不可。

**Q3：为什么 WASM 字符串传指针+长度，而不直接传对象？**
WASM 的类型系统只有数值，GC 引用类型是较新的提案，跨语言 ABI 不统一；指针+长度是最通用、零额外依赖的约定。

**Q4：Chicory 和 GraalWasm 最大的区别？**
Chicory 是「用 Java 实现 WASM 运行时」，零 native 依赖、可跑普通 JVM 与 Native Image；GraalWasm 是「在 GraalVM 上用 Truffle 实现」，依赖 GraalVM 的 JIT/多语言生态，性能依赖预热。

## 八、总结

- WASM 给 JVM 补的是「**可授权的执行边界**」：没有 syscall、内存自持、入口显式。
- Java 侧三条路：**Chicory**（纯 Java、易审计）、**wasmtime-java**（性能与 WASI 完整）、**GraalWasm**（GraalVM 生态）。
- 工程重点是 **实例池化 + 内存上限 + 超时/fuel + 窄主机函数 + trap 可观测**，而不是「跑个 Hello World」。
- 典型适用场景：规则/表达式插件、租户自定义逻辑、Agent 里跑不可信代码的纯计算部分。

如果你的系统里正在用「Java 解释器 + 白名单」搞插件，那么 WASM 是更干净的下一步；如果你只需要跑一段自己人写的脚本，那 JVM 本身已经够用，别为了技术栈而技术栈。
