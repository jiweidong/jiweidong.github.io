---
title: 【JVM 底层】Compiler Control 深度解析：用指令文件精确控制 JIT 编译、内联与排除
date: 2026-12-06 08:05:00
tags:
  - Java
  - JVM
  - JIT
  - Compiler Control
  - 性能调优
categories:
  - JVM 底层
author: 东哥
---

# 【JVM 底层】Compiler Control 深度解析：用指令文件精确控制 JIT 编译、内联与排除

## 前言

线上遇到一个诡异问题：某个方法在压测环境跑得好好的，一到生产就慢 3 倍；或者某个 JMH 微基准里，加了日志就快、去掉日志就慢。你怀疑是 JIT 内联决策变了，但 `-XX:+PrintCompilation` 只能告诉你“编译了什么”，没法告诉你“为什么没内联”，更没法在**不改代码、不重启**的前提下做对照实验。

JDK 9 引入的 **Compiler Control（JEP 165）** 就是为这类场景设计的。它允许你用一份声明式指令文件，精确控制 HotSpot 的 JIT 行为：

- 排除某个方法，禁止它被 C1/C2 编译；
- 强制某个方法内联，或者禁止内联；
- 只编译指定方法，其余全部走解释执行（做隔离实验）；
- 为某个方法单独打开 `PrintAssembly`、`PrintInlining`、`Log`；
- 在运行时通过 `jcmd` 动态加载/清除指令。

这篇文章从语法、加载方式、真实案例讲到生产坑，最后给一份可以直接抄的指令模板。

---

## 一、为什么需要 Compiler Control

JIT 的编译决策是**启发式**的：方法大小、调用频率、内联预算、类型画像、分层编译阈值，任何一项变化都可能让结果不同。于是常见困境是：

| 困境 | 传统做法 | Compiler Control 的做法 |
|---|---|---|
| 怀疑某方法被错误内联 | 改代码加 `@CompilerControl` 注解，重新发版 | 指令文件里 `inline: ["-com.Foo::bar"]`，重启或热加载 |
| 怀疑某方法不该被编译 | 加 `-XX:CompileCommand=exclude,...`，只能启动时配 | 指令文件支持批量、多属性、运行时追加 |
| 只想看一个方法的汇编 | `-XX:CompileCommand=print,...` 全局开 PrintAssembly，日志爆炸 | 指令里只对目标方法开 `PrintAssembly` |
| 做 A/B 实验 | 改代码/改参数，重启两次 | 两份指令文件，`jcmd` 切换 |
| 规避 JIT bug | 升级 JDK 或等补丁 | 先 `exclude` 掉问题方法，争取修复时间 |

`-XX:CompileCommand` 是“单条命令”模型，一行只能表达一个动作；Compiler Control 是“指令对象”模型，一个 `match` 可以挂多个属性，还能分层（C1/C2 不同配置）。这是它更灵活的根本原因。

---

## 二、指令文件语法

### 2.1 最小示例

```json
[
  {
    "match": ["com.example.OrderService::calculate"],
    "c2": {
      "inline": ["-java.lang.String::indexOf"],
      "level": 4
    },
    "PrintInlining": true,
    "Log": true
  }
]
```

含义：

- 匹配 `com.example.OrderService::calculate`；
- 在 C2 编译时，禁止内联 `java.lang.String::indexOf`；
- 强制使用 level 4（C2）；
- 打开内联日志和编译日志。

### 2.2 匹配规则

`match` 是一个字符串数组，元素格式为：

```text
[类名][::方法名][(签名)]
```

支持通配符 `*`：

| 写法 | 匹配范围 |
|---|---|
| `com.example.Foo::bar` | 精确匹配 |
| `com.example.Foo::*` | Foo 的所有方法 |
| `com.example.*::bar` | 该包下所有类的 bar |
| `*::bar` | 所有类的 bar |
| `com.example.Foo::bar(int)` | 带参数签名的精确匹配 |

规则是**从上到下、第一条匹配生效**。所以要把精确规则放前面，宽泛规则放后面，否则宽泛规则会“吃掉”后面的精确规则。

### 2.3 可用属性

| 属性 | 作用域 | 说明 |
|---|---|---|
| `enable` | 全局 | `false` 表示忽略本条指令 |
| `exclude` | 全局 | `true` 表示禁止编译匹配的方法 |
| `compileonly` | 全局 | `true` 表示只编译匹配的方法，其余全部排除 |
| `breakAt` | 全局 | 在指定字节码索引处断点（调试用） |
| `quiet` | 全局 | 不打印指令匹配信息 |
| `log` | 全局 | 打印编译决策日志 |
| `inline` | 全局/C1/C2 | 内联指令数组，`+` 强制、`-` 禁止 |
| `level` | C1/C2 | 编译级别，0~4，4 为 C2 |
| `PrintAssembly` | C1/C2 | 输出汇编（需要 hsdis） |
| `PrintInlining` | C1/C2 | 输出内联决策 |
| `PrintIntrinsics` | C1/C2 | 输出 intrinsic 使用情况 |
| `Vectorize` | C2 | 是否向量化 |
| `EscapeAnalysis` | C2 | 是否做逃逸分析 |

> 注意：`exclude` 和 `compileonly` 是“方法级”的强控制，`inline` 是“调用点级”的弱控制。前者影响方法本身是否编译，后者影响它作为被调用者是否被内联进调用方。

### 2.4 内联指令的写法

```json
{
  "match": ["com.example.*::process"],
  "inline": [
    "+com.example.util.FastPath::compute",
    "-com.example.util.SlowPath::audit"
  ]
}
```

- `+` 表示**强制内联**（仍受编译器最大内联深度/大小限制，不是 100% 成功）；
- `-` 表示**禁止内联**；
- 不带符号的写法等价于 `+`。

强制内联常用于：

- 微基准里排除调用开销；
- 确认某个热点方法内联后是否真的更快；
- 规避“方法太大导致不内联”的启发式。

但**不要在生产环境大面积强制内联**，它会让代码膨胀、指令缓存命中率下降，甚至触发新的编译问题。

---

## 三、四种加载方式

### 3.1 启动时加载文件

```bash
java -XX:+UnlockDiagnosticVMOptions \
     -XX:CompilerDirectivesFile=/opt/app/directives.json \
     -XX:CompilerDirectivesPrint \
     -jar app.jar
```

- `CompilerDirectivesFile`：启动时读取；
- `CompilerDirectivesPrint`：启动时打印解析结果，确认指令被正确识别；
- 需要 `-XX:+UnlockDiagnosticVMOptions`，因为部分参数是诊断级别。

### 3.2 启动时追加

```bash
java -XX:CompilerDirectivesAdd=/opt/app/extra.json ...
```

`CompilerDirectivesAdd` 可以在已有指令后追加，适合“基础指令 + 环境特调”分层。

### 3.3 运行时通过 jcmd 加载

```bash
# 查看当前指令
jcmd <pid> Compiler.directives_print

# 追加一份指令
jcmd <pid> Compiler.directives_add /opt/app/hotfix.json

# 清空所有指令
jcmd <pid> Compiler.directives_clear
```

这是 Compiler Control 最有价值的能力：**线上不重启做 JIT 对照实验**。比如怀疑某个方法被错误编译，可以先 `exclude` 它，观察 QPS/延迟变化；如果恢复，再考虑升级 JDK 或改代码。

### 3.4 代码内注解

```java
import jdk.internal.vm.annotation.ForceInline;
import jdk.internal.vm.annotation.DontInline;

public class Demo {
    @ForceInline
    static int fast(int x) { return x * 2; }

    @DontInline
    static int slow(int x) { return x * 3; }
}
```

这两个注解在 `jdk.internal.vm.annotation` 包下，属于 JDK 内部 API，需要 `--add-exports`。它们适合框架/库作者，不适合业务代码大规模使用。

---

## 四、真实案例：三次对照实验

### 案例 1：排除一个“疑似拖慢”的方法

现象：订单计价接口 P99 从 80ms 涨到 240ms，GC 正常，CPU 不高，火焰图显示 `PriceCalculator::applyRules` 占比很高。

第一步，先看它有没有被编译：

```bash
jcmd <pid> Compiler.codelist | grep applyRules
```

发现有 C2 编译产物。于是加指令排除它，让它走解释执行：

```json
[
  {
    "match": ["com.example.PriceCalculator::applyRules"],
    "exclude": true,
    "Log": true
  }
]
```

```bash
jcmd <pid> Compiler.directives_add /opt/app/exclude.json
```

观察 10 分钟：

- 如果 P99 恢复，说明问题出在该方法的 JIT 编译产物上（可能是去优化抖动、类型画像污染、编译 bug）；
- 如果 P99 更差，说明它本来是热点，排除后解释执行更慢，问题在别处。

这个实验的价值是**快速排除法**，不是最终修复。确认后应该收集 `-XX:+PrintCompilation`、JFR 编译事件，定位到具体原因。

### 案例 2：强制内联验证微基准

JMH 里测一个 3 行方法，结果波动很大。怀疑是调用开销和内联决策干扰。指令：

```json
[
  {
    "match": ["com.example.Benchmark::baseline"],
    "inline": ["+com.example.Benchmark::work"],
    "PrintInlining": true
  }
]
```

如果强制内联后结果稳定，说明之前的波动来自内联不确定性；如果结果没变，说明瓶颈不在调用开销。

### 案例 3：只编译目标方法做隔离

怀疑某个方法触发了 C2 的向量化 bug（结果偶发错误）。用：

```json
[
  {
    "match": ["com.example.VectorOps::dot"],
    "compileonly": true,
    "c2": { "Vectorize": false }
  }
]
```

`compileonly` 会让其他方法都不编译，整个应用变慢，但能确认“关闭向量化后问题是否消失”。**这只适合测试环境**，生产环境用 `exclude` + 局部回退更稳。

---

## 五、生产环境的七个坑

### 坑 1：指令只影响“之后”的编译

已编译的 nmethod 不会因为新增指令自动失效。`jcmd Compiler.directives_add` 之后，只有**之后进入编译队列**的方法会应用新指令。要让已编译方法立即重新编译，通常需要触发反优化或重启。

所以线上热加载指令的正确预期是：

- 对“还没编译”的方法：立即生效；
- 对“已编译”的方法：可能几分钟后才因为反优化重新编译，也可能一直不生效。

### 坑 2：`match` 顺序写反，精确规则被宽泛规则覆盖

```json
[
  { "match": ["com.example.*::*"], "exclude": true },
  { "match": ["com.example.OrderService::calculate"], "inline": ["+..."] }
]
```

第二条永远不会生效，因为第一条已经匹配了所有方法。**精确规则必须在前**。

### 坑 3：`exclude` 热点方法导致性能雪崩

把 QPS 最高的方法排除编译，等于让它一直解释执行，性能可能掉 10 倍以上。线上做实验前一定要：

- 先确认该方法不是绝对热点；
- 设置观察窗口和自动回滚；
- 不要对 `java.*`、框架核心方法做全局排除。

### 坑 4：`compileonly` 是“核弹级”开关

`compileonly` 会让未匹配的方法全部不编译。用在生产上，等于把整个应用打回解释执行。它只适合短时间的隔离实验，且必须在测试环境。

### 坑 5：`PrintAssembly` 需要 hsdis，且日志量巨大

`PrintAssembly` 依赖 `hsdis` 反汇编插件，JDK 不自带。只对一个方法开也会产生大量输出，务必配合 `Log` 和日志轮转，别把磁盘打满。

### 坑 6：不同 JDK 版本的指令兼容性

Compiler Control 的指令格式在 JDK 9+ 基本稳定，但**可用的属性会随版本变化**（比如某些 C2 优化开关只存在于特定版本）。升级 JDK 后要重新验证指令文件，不要直接复用。

### 坑 7：`-XX:CompileCommand` 与指令文件混用

两者可以共存，但优先级和生效顺序容易混淆。建议：

- 简单场景用 `-XX:CompileCommand`；
- 复杂场景（多方法、多属性、运行时切换）统一用指令文件；
- 不要在同一个方法上同时配两套互相矛盾的规则。

---

## 六、和 `-XX:CompileCommand` 的对比

| 维度 | `-XX:CompileCommand` | Compiler Control |
|---|---|---|
| 引入版本 | 很早 | JDK 9（JEP 165） |
| 表达力 | 一行一个动作 | 一个 match 挂多属性 |
| 分层配置 | 不支持 | C1/C2 可分别配置 |
| 运行时加载 | 不支持 | `jcmd Compiler.directives_add` |
| 批量规则 | 需要多行 | 一个 JSON 数组 |
| 适用场景 | 临时排除/打印 | 系统化 JIT 治理 |

一个实用组合：

```bash
# 启动时只保留最小规则
java -XX:CompileCommand=quiet \
     -XX:CompilerDirectivesFile=/opt/app/base.json \
     -jar app.jar

# 线上临时加规则
jcmd <pid> Compiler.directives_add /opt/app/hotfix.json
```

---

## 七、一份可直接抄的模板

```json
[
  {
    "match": ["com.example.*::*"],
    "exclude": false,
    "quiet": true
  },
  {
    "match": ["com.example.legacy.LegacyPricing::compute"],
    "exclude": true,
    "Log": true
  },
  {
    "match": ["com.example.hot.Path::resolve"],
    "c2": {
      "inline": ["+com.example.hot.Path::step"],
      "level": 4
    },
    "PrintInlining": true
  },
  {
    "match": ["com.example.debug.Suspect::run"],
    "compileonly": false,
    "c2": {
      "PrintAssembly": true,
      "Vectorize": false
    }
  }
]
```

使用建议：

1. 先在测试环境用 `CompilerDirectivesPrint` 确认解析结果；
2. 生产环境只加**最小必要规则**，并记录变更；
3. 每条规则都要有“观察指标 + 回滚方式”；
4. 实验结束用 `Compiler.directives_clear` 清理，避免遗留规则影响后续排障。

---

## 八、面试追问

**Q1：Compiler Control 和 `-XX:CompileCommand` 有什么区别？**

`CompileCommand` 是单条命令行指令，一行只能表达一个动作，且主要在启动时配置；Compiler Control 是结构化的指令文件，支持一个 match 挂多个属性、C1/C2 分层配置、运行时通过 `jcmd` 动态加载/清除。后者更适合系统化的 JIT 治理和线上对照实验。

**Q2：`exclude` 和 `inline` 的区别是什么？**

`exclude` 是方法级的：禁止该方法本身被 JIT 编译，它会一直解释执行。`inline` 是调用点级的：控制该方法作为被调用者是否被内联进调用方，不影响它自己是否被编译。排除热点方法会导致严重性能下降，禁止内联通常影响小得多。

**Q3：为什么加了指令后性能没变化？**

最常见的原因是方法已经被编译，指令只对之后的编译生效。需要触发反优化或重启。其次要检查 `match` 是否真的匹配（用 `CompilerDirectivesPrint` 和 `Log` 确认），以及是否被前面的宽泛规则覆盖。

**Q4：`compileonly` 能用在生产吗？**

不建议。它会让所有未匹配的方法都不编译，等于把应用打回解释执行，性能可能下降一个数量级。它只适合测试环境做隔离实验。生产环境做类似验证应该用 `exclude` 精确排除单个方法。

**Q5：Compiler Control 能修复 JIT bug 吗？**

它不能修复 bug，但可以作为**临时缓解**：排除触发 bug 的方法，或关闭相关优化（如 `Vectorize`），为升级 JDK/等待补丁争取时间。根因还是要靠 JFR 编译事件、`PrintCompilation`、hsdis 汇编和 JDK bug 库定位。

---

## 九、小结

- Compiler Control 用声明式指令文件控制 JIT 的编译、内联、排除、日志和汇编输出；
- 支持启动加载、启动追加、运行时 `jcmd` 加载三种方式；
- 最大价值是**线上不重启做 JIT 对照实验**，快速排除“是不是 JIT 的锅”；
- 指令只影响之后的编译，`match` 顺序、`exclude` 热点方法、`compileonly` 滥用是三大坑；
- 生产使用要遵循“最小规则 + 可观测 + 可回滚”。

JIT 调优不是“参数越多越好”，而是“先有假设，再用最小实验验证”。Compiler Control 就是那个让实验变得便宜的工具。
