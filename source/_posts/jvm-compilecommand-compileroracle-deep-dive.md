---
title: 【JVM 底层】HotSpot CompileCommand 与 CompilerOracle 深度解析：把「这个方法别编译」说清楚
date: 2027-01-02 08:00:00
tags:
  - Java
  - JVM
  - JIT
  - 性能调优
  - 排障
categories:
  - JVM 底层
author: 东哥
---

# 【JVM 底层】HotSpot CompileCommand 与 CompilerOracle 深度解析

## 前言

有些线上问题，`-XX:+PrintCompilation` 一打开就写在脸上了：

```
66    4       2       com.demo.PriceCalc::buildReport (12874 bytes)
67    6       4       com.demo.PriceCalc::buildReport (12874 bytes)   made not entrant
```

一个大方法被 C2 反复编译、反复失效，编译线程吃掉两个核，业务 P99 却在抖。这时候你需要的不是改代码（发版要等两周），而是一条启动参数：

```
-XX:CompileCommand=exclude,com/demo/PriceCalc.buildReport
```

CompileCommand 是 HotSpot 暴露给运维和排查人员的「编译控制面」。它便宜、即时、可回滚，但它的语义细节比大多数人以为的多：`exclude` 到底排不排内联？`quiet` 静音的是谁？为什么写错一个选项名 JVM 直接起不来？`compileonly` 为什么会把 `java.lang.Object::<init>` 都标成 `excluded`？

这篇把 CompilerOracle 的解析规则、CompileBroker 的队列模型、十条命令的真实语义，以及我在生产上踩过的五个坑，一次讲清楚。文中所有输出都来自 JDK 17 的真实运行结果。

## 一、CompileCommand 在 JVM 里的位置

先把链路摆出来，否则很多行为解释不通：

```
命令行 / .hotspot_compiler 文件
        │  （JVM 启动早期，解析成 CompileCommand 列表）
        ▼
CompilerOracle  ── 持有 List<MethodMatcher> + 每个方法的 option 位
        │
        ├─► CompilationPolicy：这个方法该不该编、编到第几层
        ├─► CompileBroker：把它塞进 C1/C2 的编译队列
        └─► Compile::InlinePolicy / ciMethod：能不能内联、能不能用 intrinsic
```

三个关键结论：

1. **它是启动期配置**，解析完成后结构不可变。所以 `exclude` 不能热加，想加只能重启（或 `jcmd` 触发不了，别信某些博客）。
2. **它作用在「方法」粒度**，不是类、不是调用点。匹配的是 HotSpot 内部的 `package/Class.method(signature)` 形态。
3. **它同时影响编译和内联**。这点最容易被忽略，也是许多「我排除了怎么还生效」的困惑来源。

## 二、十条命令，逐条对齐真实行为

`java -XX:CompileCommand=help -version` 会打印全部可用项。JDK 17 的实现里，命令是「带类型的选项」，不是关键字：

```
All available options:
    log (bool)            print (bool)          inline (bool)
    dontinline (bool)     blackhole (bool)      compileonly (bool)
    exclude (bool)        break (bool)          ...
```

其余还有 `PrintAssembly`、`PrintInlining`、`PrintIntrinsics`、`BackgroundCompilation`、`CompileThresholdScaling`、`MaxNodeLimit`、`DisableIntrinsic`、`ControlIntrinsic`、`Vectorize` 等几十个方法级选项。真正天天用的就这六个：

| 命令 | 真实语义 | 典型场景 |
|---|---|---|
| `exclude` | 不编译该方法，**并且禁止它被内联** | 巨方法编译慢、编译期 OOM、奇怪 deopt |
| `dontinline` | 允许编译该方法本身，但调用它的地方不许内联 | 内联后代码膨胀、指令缓存抖动 |
| `inline` | 强制内联（会绕过热度和大小判断） | 实验性验证「内联到底有没有收益」 |
| `compileonly` | **只**编译匹配的方法，其余全部排除在编译之外 | 想验证「某方法被 C2 编译后到底快多少」 |
| `print` | 打印匹配方法的 nmethod 与汇编 | 看机器码、验证 intrinsic 是否生效 |
| `log` | 把匹配方法的编译细节写进 `LogCompilation` | 分析内联树 |

另外两个容易被误解的：

- **`quiet`**：它不是静音 `PrintCompilation`，而是**静音 CompileCommand 自己的启动回显**（那句 `CompileCommand: dontinline T.add bool dontinline = true`）。我实测过，加 `-XX:CompileCommand=quiet,T.add`，`PrintCompilation` 里 `T::add` 仍然照打。
- **`break`**：被 `PrintAssembly` 体系取代的历史产物，现代排查基本用不到。

### 2.1 一个必须实测确认的语义：exclude 会阻断内联

网上流传「`exclude` 只是不编译这个方法，它还是会被内联进调用者」——**在 JDK 17 上这是错的**。实测：

```bash
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining \
     -XX:CompileCommand=exclude,T.add T
```

输出：

```
51    4 %     3       T::main @ 4 (33 bytes)
                              @ 13   T::add (4 bytes)   disallowed by CompileCommand
```

`disallowed by CompileCommand`，就是 `CompilerOracle::should_not_inline` 返回 true。也就是说**排除一个大方法，会连带让它的调用者失去内联优化**。如果你只是因为编译慢而排除，最后发现性能更差了，原因往往在这里。

反过来，只想禁内联、保留编译，就用 `dontinline`。

### 2.2 `compileonly` 的真实形态

```bash
java -XX:+PrintCompilation -XX:CompileCommand=compileonly,T.add T
```

```
CompileCommand: compileonly T.add bool compileonly = true
### Excluding compile: java.lang.Object::<init>
made not compilable on level 3  java.lang.Object::<init> (1 bytes)   excluded by CompileCommand
### Excluding compile: java.lang.String::hashCode
...
44    1       3       T::add (4 bytes)
```

注意：**所有人都被排除了，连 `Object::<init>` 都不编**，只有目标方法被编。这是个「显微镜」命令，绝不能上生产——全解释执行会让吞吐掉一个数量级。

### 2.3 写错选项名会怎样

```bash
java -XX:CompileCommand=option,T.add,NoSuchOption,1 T
```

```
CompileCommand: An error occurred during parsing
Error: Unrecognized option 'NoSuchOption'
Line: 'option,T.add,NoSuchOption,1'
Usage: '-XX:CompileCommand=<option>,<method pattern>' - to set boolean option to true
```

**JVM 直接起不来**。这是个优点（不会静默失效），但在 K8s 上讲错就变成 CrashLoopBackOff，发布前一定要在预发跑一遍 `java -version` 级别的最小验证。

## 三、语法：被忽略的三个细节

`help` 里写得很清楚，但很多人只记住了 `-XX:CompileCommand=exclude,com.foo.Bar.baz`：

```
Method patterns has the format:
  package/Class.method()

For backward compatibility this form is also allowed:
  package.Class::method()

The signature can be separated by an optional whitespace or comma:
  package/Class.method ()

The class and method identifier can be used together with leading or
trailing *'s for wildcard matching:
  *ackage/Clas*.*etho*()
```

1. **点号 + 斜杠混用是合法的**：`com/demo/Foo.bar()` 和 `com.demo.Foo::bar()` 都行，因为解析器统一换算成内部符号。但**别写 `com.demo.Foo.bar`（第三个点）**，会被当成包名错误。
2. **签名可以带上**：`com/demo/Foo.bar(Ljava/lang/String;)I` 能精确锁定重载。方法重载多、只想排除某一个时，这就是唯一办法；不带签名则是「所有同名重载一起中招」，这是线上最容易误伤的地方。
3. **通配符只能打两头**：`*` 只能出现在类名/方法名的开头或结尾，`*ertex*` 这种中间通配不保证生效。

文件形式更适合多行配置：

```bash
-XX:CompileCommandFile=/opt/app/hotspot_compiler
# 或者把文件放在工作目录下，命名为 .hotspot_compiler（无需任何参数）
```

```
# /opt/app/hotspot_compiler
exclude  com/demo/PriceCalc.buildReport
dontinline com/demo/ReportFormatter::*()
option   */*.hashCode DisableIntrinsic _hashCode
```

注意文件里是**空格分隔**，命令行里是**逗号分隔**，两者语法不同源，写混了会静默匹配失败（文件格式解析失败时可能只打一行 warning）。

## 四、编译队列：为什么「排除」有时候不生效

要理解 `-XX:CompileCommand` 的边界，得先理解 CompileBroker 的队列。

分层编译（JDK 17 默认开启）下，方法按「热度」逐级上升：

| 层级 | 编译器 | 触发阈值（默认） |
|---|---|---|
| 3 | C1 + 完整 profile | `Tier3InvocationThreshold=200`、`Tier3BackEdgeThreshold=60000` |
| 4 | C2 | `Tier4InvocationThreshold=5000`、`Tier4BackEdgeThreshold=40000` |

`-XX:+PrintCompilation` 里那列数字就是层级：

```
66    4       2       T::add (4 bytes)
```

含义依次是：`时间戳(ms) | 编译任务号 | 层级 | 方法名(字节码大小)`。`%` 表示 OSR，`s` 表示 synchronized，`!` 表示有异常处理器，`b` 表示阻塞式编译。

这里有个关键点：**`exclude` 只影响「编译」，不影响「解释执行」和「OSR」**。但因为有 `exclude`，插了计数也不会有编译任务，所以表现为纯解释执行——慢，但不崩。

而 `-XX:CompileThreshold` 只在**关闭分层编译**时生效；开着 tiered 时改它几乎没用，要改改 `Tier3InvocationThreshold` / `Tier4InvocationThreshold`。这一点误导了很多人（把 `-XX:CompileThreshold=1000` 当成「快点编译」的开关）。

另外，`-XX:CICompilerCount` 是编译线程总数（这里 ergonomic 出来是 2，即 C1 一个 + C2 一个，JDK 17 最小就是 2）。如果一个大方法反复进出 C2，你会看到编译线程 CPU 打满，而业务线程在等 `Compile` 锁——这就是「编译风暴」。

## 五、五个生产场景

### 场景 1：巨方法导致编译超时与 CPU 抖动

字节码 > 8000 bytes 的方法，C2 的节点数很容易撞 `MaxNodeLimit=80000`，最后要么内联失败，要么编译超时被丢弃，然后到期再试一次。观测特征：

```
67    6       4       com/demo/PriceCalc.buildReport (12874 bytes)   made not entrant
```

处理顺序：**先量化，再排除**。

```bash
# 1) 是不是它？看编译耗时（耗时 > 100ms 就值得关注）
java -XX:+LogCompilation -XX:LogFile=/tmp/comp.log -jar app.jar
# 2) 确认编译层级与节点数
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation -XX:+PrintInlining ...
# 3) 缓解（不是治愈）
-XX:CompileCommand=exclude,com/demo/PriceCalc.buildReport
```

要强调：**排除是止血，不是治疗**。真正该做的是把 `buildReport` 拆成小方法，或者把重计算从热路径挪走。排除只是给你争取两周的重构窗口。

### 场景 2：只想禁内联，别把方法本身也废了

```bash
-XX:CompileCommand=dontinline,com/demo/ReportFormatter.format(*)
```

适用：内联之后代码量暴涨导致巨大方法、或者你想验证「这个内联是收益还是伤害」。

验证有没有生效，看 `PrintInlining` 里那句 `disallowed by CompileCommand`。如果只看到 `never executed` / `too big` / `hot method too big`，说明是别的原因，不要怀疑参数写错。

### 场景 3：排查 intrinsic 到底有没有跑

`String.hashCode`、`Arrays.equals`、`Math.abs`、`Integer.rotateLeft` 这些走 intrinsic 的路径，行为可能和字节码语义「看起来一致但实现不同」。想禁掉某一个：

```bash
-XX:CompileCommand=option,*/*.hashCode,DisableIntrinsic,_hashCode
```

注意：这是**方法级**的 intrinsic 关闭，影响面很大，只适合定位问题。全局关闭用 `-XX:+UnlockDiagnosticVMOptions -XX:DisableIntrinsic=...`（JDK 17 里 `DisableIntrinsic` 是 ccstrlist 类型，可多次指定）。

### 场景 4：只想看「这个方法编译成了什么」

```bash
-XX:CompileCommand=print,com/demo/Codec.encode
```

会打印 nmethod 头 + 汇编。C2 的汇编需要 hsdis 插件（`-XX:+PrintAssembly` 同源），没有 hsdis 时只能看到半截输出。生产排查更常用的是：

```bash
-XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation -XX:+PrintInlining
```

以及把 `-XX:+LogCompilation` 的 XML 丢给 JITWatch，能直接看到内联树、编译耗时、deopt 原因。

### 场景 5：`made not entrant` 的归因

`PrintCompilation` 里最常见的两个后缀：

- `made not entrant`：这个方法的老版本编译产物不再被调用（典型原因是 C2 重新编译替换了 C1 的产物，或者发生 deopt）。
- `made zombie`：nmethod 已经没有任何活跃栈帧，等待回收。

如果同一个方法反复 `made not entrant`，先看有没有「未加载类导致的内联依赖失效」——`LogCompilation` 里的 `<uncommon_trap>` 和 `<dependency>` 会告诉你是哪个类没加载。这时候用 `dontinline` 把那个不稳定依赖的内联点切掉，往往比排除整个方法更精准。

## 六、五条踩坑记录

**坑 1：`exclude` 忘了内联后果。** 前面讲过，JDK 17 上 `exclude` 同时禁内联。线上排掉一个 12KB 的方法后吞吐反而下降，就是因为它的调用者失去了一次关键内联。

**坑 2：不带签名误伤重载。** `exclude,com/demo/JsonUtil.from` 会把 `from(String)`、`from(byte[])`、`from(Reader)` 全排掉。线上一定要带签名，或者在预发用 `PrintCompilation` 确认只命中一个。

**坑 3：把 `quiet` 当静音 PrintCompilation。** 静不了。真要少打日志，用 `-XX:CompileCommand=log` 重定向到文件，或者直接用 `-XX:LogFile` + JFR。

**坑 4：写在 `JAVA_TOOL_OPTIONS` 里却没转义。** 容器里 `JAVA_TOOL_OPTIONS` 的值有 shell 解析，`(`、`)`、`*` 在某些 entrypoint 里会被展开或截断，最后变成「不报错但没生效」。稳妥做法是走 `hotspot_compiler` 文件 + `-XX:CompileCommandFile`。

**坑 5：以为它能热更新。** CompilerOracle 在 JVM 启动早期一次性构建，之后只读。想动态关闭编译，唯一手段是 JFR 的 `jdk.Compilation` 事件观测，或者上层的开关（比如 Sentinel 的「降级到解释执行」这种业务开关，压根不是一回事）。

## 七、面试追问

**Q1：`exclude` 和 `dontinline` 的区别？**
`exclude` 是「别编译这个方法」，`dontinline` 是「可以编译，但别往调用者里塞」。JDK 17 上 `exclude` 会附带禁内联，所以两者都会在 `PrintInlining` 里看到 `disallowed by CompileCommand`，区别在方法自身的编译产物存不存在。

**Q2：为什么 `-XX:CompileThreshold=1000` 没让它早点编译？**
分层编译开启时，阈值走的是 `Tier3InvocationThreshold` / `Tier4InvocationThreshold` / `Tier4BackEdgeThreshold`，`CompileThreshold` 只在关闭 tiered 时生效。这也是为什么很多「调优参数」贴到网上没反应——前提条件就错了。

**Q3：`compileonly` 为什么连 `Object::<init>` 都被排除？**
因为 `compileonly` 的语义是「白名单」：只有命中的方法可以编译，其余一律 `made not compilable ... excluded by CompileCommand`。它设计出来是给编译器开发者做最小复现的，不是生产开关。

**Q4：C2 编译一个方法很慢，有什么观测手段？**
三层：`-XX:+PrintCompilation` 看时间戳与 `made not entrant`；`-XX:+LogCompilation` 看每个编译任务的 `<task compile_id=... method=...>` 耗时与内联树；JFR 的 `jdk.Compilation` 事件做聚合统计（生产可常开，开销可接受）。进一步想看机器码就 `-XX:CompileCommand=print`。

**Q5：这个参数能解决「编译线程抢占业务线程」吗？**
只能缓解。编译线程是 native 线程，和业务线程抢 CPU 时,`-XX:CompileCommand=exclude` 减少任务量、`-XX:CICompilerCount` 限并发、`-XX:CompileThresholdScaling`（按方法缩放阈值）都能起作用；根治还是得看是不是代码里造了「编译热点」——循环里动态生成类、Lambda 爆炸、反射调用巨方法。

## 小结

CompileCommand 的价值，不在于「能关掉某个方法的编译」，而在于它把 JIT 这个黑盒开了一个可控的窗口：

- 解析层是 **CompilerOracle**，启动期只读，方法粒度的 type 化选项；
- 语义上最容易错的是 **exclude 连带禁内联**、**quiet 只静音回显**、**compileonly 是白名单**；
- 生效面受 **CompileBroker 的 tier 阈值**约束，`CompileThreshold` 在 tiered 下是废参数；
- 它是**止血带**：真正的治疗是把巨方法拆小、把动态生成收敛、把热路径上的反射干掉。

我一直觉得 JVM 调优最难的从来不是「知道有哪些参数」，而是「知道这个参数的语义边界在哪」。CompileCommand 这种一眼看上去只有六行 help 的东西，恰恰是边界最多的一类：搞清楚了，它能救一个通宵；搞错了，它能让你的服务直接起不来。
