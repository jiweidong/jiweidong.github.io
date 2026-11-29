---
title: 【Java 25】Scoped Values 与结构化并发深度实战：虚拟线程上下文传递的正确姿势
date: 2026-11-29 08:15:00
tags:
  - Java
  - 并发编程
  - 虚拟线程
  - ScopedValue
  - JDK 25
categories:
  - Java 并发
author: 东哥
---

# 【Java 25】Scoped Values 与结构化并发深度实战

## 前言

`ThreadLocal` 统治了 Java 的"隐式上下文传递"快二十年：用户信息、租户 ID、traceId、事务上下文、数据源路由键，全靠它。

然后虚拟线程来了。一个请求一个虚拟线程，同时在线百万级，`ThreadLocal` 的三个老问题瞬间从"能忍"变成"致命"：

1. **每线程一份副本**：100 万个虚拟线程 × 每个 3 个 `ThreadLocal` × 每份几十字节，内存是 O(线程数) 的；
2. **必须显式 `remove()`**：线程池复用场景下忘了清理，就是经典的"上一个请求的用户串到下一个请求"；
3. **不可变共享做不到**：`ThreadLocal` 天然是可变的，谁都能 `set`，排查"值什么时候被改的"极其痛苦。

JDK 25 把 **Scoped Values（JEP 506）转为正式特性**，配合仍在预览的 **Structured Concurrency（JEP 505，第五版预览）**，给出了官方答案。

这篇讲清楚：API 怎么用、语义边界在哪、和 `ThreadLocal` 到底差多少、Spring 项目里怎么落地、有哪些坑。

---

## 一、ScopedValue 的最小可用模型

```java
public final class Ctx {
    public static final ScopedValue<Tenant> TENANT = ScopedValue.newInstance();
    public static final ScopedValue<String> TRACE_ID = ScopedValue.newInstance();
}

// 绑定并执行
ScopedValue.where(Ctx.TENANT, tenant)
           .where(Ctx.TRACE_ID, traceId)
           .run(() -> orderService.create(cmd));
```

读取：

```java
Tenant t = Ctx.TENANT.get();              // 未绑定则抛 NoSuchElementException
Tenant t = Ctx.TENANT.orElse(Tenant.DEFAULT);
Tenant t = Ctx.TENANT.orElseThrow(() -> new IllegalStateException("tenant missing"));
if (Ctx.TENANT.isBound()) { ... }
```

三个必须记住的语义：

**① 作用域是词法的、结构化的**

```java
ScopedValue.where(Ctx.TENANT, t1).run(() -> {
    System.out.println(Ctx.TENANT.get());          // t1

    ScopedValue.where(Ctx.TENANT, t2).run(() -> {
        System.out.println(Ctx.TENANT.get());      // t2（内层重绑定）
    });

    System.out.println(Ctx.TENANT.get());          // t1（自动恢复）
});
// 这里 get() 抛 NoSuchElementException
```

不需要 `try/finally` 手动清理——**退出 `run` 就自动解绑**。这一条直接消灭了"忘 remove 导致串号"的整类 bug。

**② 值不可变，且只有作用域持有者能重绑定**

`ScopedValue.where(...)` 返回的是一个 `Carrier`，`Carrier.run/call` 才真正建立绑定。在 `run` 内部，你**无法**修改已有绑定（没有 `set` 方法），只能再嵌一层 `where`。想改？只能由当前作用域的代码显式重绑。

这对排障是质变：一个 `ScopedValue` 的取值集合，就是代码里所有 `where` 调用的集合，静态可查。

**③ 子线程会继承绑定**

```java
ScopedValue.where(Ctx.TRACE_ID, "trace-1").run(() -> {
    Thread.ofVirtual().start(() -> {
        // 能读到 trace-1
        System.out.println(Ctx.TRACE_ID.get());
    }).join();
});
```

这解决了 `InheritableThreadLocal` 在**线程池**下失效的问题——因为 `InheritableThreadLocal` 只在 `Thread` 构造时复制一次，池化线程不会重建。Scoped Value 的继承是"绑定作用域"层面的，`StructuredTaskScope.fork()` 创建的子任务天然可见。

> 注意边界：继承只对**在作用域内新建的线程/子任务**成立。把任务丢进一个已存在的 `ExecutorService`（线程是早先创建的空闲线程），**不会**继承绑定——因为那些线程不是在这个作用域里创建的。

---

## 二、和 ThreadLocal 的正面比较

### 2.1 语义对比表

| 维度 | ThreadLocal | ScopedValue |
|---|---|---|
| 可变性 | 可变（`set`/`remove`） | 不可变（只能重绑定） |
| 生命周期 | 手动管理，易泄漏 | 词法作用域，自动结束 |
| 内存模型 | 每线程一份副本，O(threads) | 每绑定一份，O(bindings) |
| 读取成本 | `ThreadLocalMap` 哈希查找 | 接近读一个字段 |
| 写入成本 | 低 | 绑定有固定开销（不适合高频写） |
| 子线程继承 | `InheritableThreadLocal`，池化失效 | 作用域内新建线程自动继承 |
| 与虚拟线程 | 百万线程内存放大 | 无放大 |
| 适用场景 | 需要可变累积（计数器、缓冲区） | 只读上下文传递 |

### 2.2 内存账

假设每请求 4 个上下文值，每个值（含对象）平均 100 字节：

| 并发线程数 | ThreadLocal 副本总量 | ScopedValue 绑定总量 |
|---|---|---|
| 1,000 | ~400 KB | ~400 B（共享同一批对象引用） |
| 100,000 | ~40 MB | ~40 KB |
| 1,000,000 | ~400 MB | ~400 KB |

关键差别不是"每份多大"，而是 **ScopedValue 不复制值本身，只传递引用**。所以前提是：**放进去的对象必须不可变**，否则共享引用就是共享可变状态，比 ThreadLocal 更危险（ThreadLocal 至少是副本）。

### 2.3 性能量级

- `get()`：ScopedValue 走的是"当前线程的绑定快照 + 常量池偏移"，量级接近字段读取；ThreadLocal 是 `ThreadLocalMap` 的开放寻址查找，还要算 `threadLocalHashCode`。
- 绑定（`where(...).run(...)`）：ScopedValue 需要建立/撤销快照，单次开销比 `ThreadLocal.set()` 高一个量级。**所以不要把它用在循环里频繁重绑**，那是反模式。

结论：**读多写少的上下文传递用 ScopedValue，需要频繁变更的累积状态仍用 ThreadLocal 或显式参数。**

---

## 三、StructuredTaskScope：让并发任务有"作用域"

ScopedValue 解决"值怎么传"，Structured Concurrency 解决"任务怎么组织"。两者是配套的。

### 3.1 核心思想

一个并发任务的所有子任务，必须：

1. 在**同一个代码块**内 fork；
2. 在**离开代码块之前**全部结束（不逃逸）；
3. 父任务失败时，子任务被**取消**；
4. 子任务的异常能被父任务感知。

这就是"结构化"：并发控制流和代码块结构对齐，不再有"野任务"在后台跑着、线程泄漏、异常被吞。

### 3.2 JDK 25 预览 API

```java
// 需要 --enable-preview --release 25
try (var scope = StructuredTaskScope.open(
        StructuredTaskScope.Joiner.<Object>allSuccessfulOrThrow())) {

    var user    = scope.fork(() -> userClient.load(userId));
    var orders  = scope.fork(() -> orderClient.listByUser(userId));
    var coupons = scope.fork(() -> couponClient.available(userId));

    scope.join();                    // 等全部结束；任一失败则取消其余

    return new UserHome(user.get(), orders.get(), coupons.get());
}
```

`Joiner` 是第五版预览引入的策略对象，替代了早期预览里的 `ShutdownOnFailure` / `ShutdownOnSuccess`：

| Joiner 策略 | 语义 | 适用 |
|---|---|---|
| `allSuccessfulOrThrow()` | 全部成功才返回，任一失败立即取消其余并抛出 | 聚合查询（首页、详情页） |
| `awaitAllSuccessfulOrThrow()` | 等全部结束，再判断是否失败 | 需要完整结果的批处理 |
| `anySuccessfulResultOrThrow()` | 任一成功即返回，取消其余 | 多副本读取、竞速降级 |

如果你看到老代码里写 `new StructuredTaskScope.ShutdownOnFailure()`，那是 JDK 21~24 的预览 API，JDK 25 里已经退场，迁移时要注意。

### 3.3 超时与取消

```java
try (var scope = StructuredTaskScope.open(
        StructuredTaskScope.Joiner.<Object>allSuccessfulOrThrow())) {

    scope.fork(() -> slowService.call());   // 内部要响应中断
    scope.joinUntil(Instant.now().plusSeconds(2));   // 到点抛 TimeoutException
}
```

`joinUntil` 到点会取消所有未完成子任务（通过中断）。**前提是你的阻塞调用响应中断**：

- `Thread.sleep`、`Object.wait`、`Lock.lockInterruptibly`：响应；
- `socket` 阻塞读：老式 `java.net.Socket` 不响应中断（要靠 `close()` 或超时）；
- `synchronized` 等锁：JDK 24 起（JEP 491）不再钉住载体线程，但等锁期间仍不响应中断；
- 第三方 SDK 里的 `CountDownLatch.await()`：响应。

这是"取消传播"落地时最常见的坑：**超时了，但下游请求还在跑**，线程和连接都没释放。

---

## 四、Spring 项目落地

### 4.1 请求级上下文

```java
@Component
public class TenantContextFilter implements Filter {

    public static final ScopedValue<TenantCtx> CTX = ScopedValue.newInstance();

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        TenantCtx ctx = resolve((HttpServletRequest) req);
        ScopedValue.where(CTX, ctx).run(() -> {
            try {
                chain.doFilter(req, res);
            } catch (IOException | ServletException e) {
                throw new UncheckedIOException(e);   // 受检异常不能穿过 Runnable
            }
        });
    }
}
```

注意 `run(Runnable)` 不能抛受检异常。要么用 `call(Callable)`（能抛 `Exception`），要么像上面这样包一层。Servlet 的 `doFilter` 抛 `IOException/ServletException`，用 `call` 更自然：

```java
try {
    ScopedValue.where(CTX, ctx).call(() -> { chain.doFilter(req, res); return null; });
} catch (IOException | ServletException e) {
    throw e;
} catch (Exception e) {
    throw new ServletException(e);
}
```

### 4.2 虚拟线程 + 线程池的边界

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

开启后 Tomcat 用虚拟线程处理请求，`ScopedValue` 的收益才真正体现：每个请求的上下文不再随线程数线性增长。

但有两个现实问题：

**① MDC 还是 ThreadLocal**

SLF4J 的 `MDC` 目前仍基于 `ThreadLocal`，`ScopedValue` 不会自动同步到 MDC。日志里想带 `traceId`，需要桥接：

```java
ScopedValue.where(CTX, ctx).run(() -> {
    MDC.put("traceId", ctx.traceId());
    try {
        business();
    } finally {
        MDC.remove("traceId");
    }
});
```

这看起来"又回到了手动清理"，但范围小得多：只桥接日志框架需要的那一个字段，业务上下文全部走 `ScopedValue`。等日志框架原生支持 ScopedValue 后可以删掉。

**② `@Async` 和自定义线程池**

`@Async` 提交到线程池，任务在线程池线程执行，**不在** `where` 的作用域内，读不到绑定。解决方式：

- 用 `TaskExecutor` 包装：提交时把 `Carrier` 一起捕获，在线程池里 `carrier.run(task)`；
- 或者干脆改成 `StructuredTaskScope`，让子任务自然继承。

```java
public <T> CompletableFuture<T> submitScoped(ScopedValue.Carrier carrier, Supplier<T> task) {
    CompletableFuture<T> f = new CompletableFuture<>();
    executor.execute(() -> carrier.run(() -> {
        try { f.complete(task.get()); }
        catch (Throwable t) { f.completeExceptionally(t); }
    }));
    return f;
}
```

`Carrier` 是可复用的值对象，缓存它没有线程安全问题，但要小心它捕获的业务对象生命周期——别把一个请求级的大对象塞进去长期持有。

### 4.3 WebFlux 场景不适用

Reactor 的线程切换（`publishOn`/`subscribeOn`）会让"当前线程"不断变化，`ScopedValue` 的绑定无法跨越这些切换。WebFlux 里传递上下文要用 **Reactor Context**：

```java
mono.contextWrite(Context.of(TenantCtx.class, ctx))
    .flatMap(v -> Mono.deferContextual(cv -> handle(cv.get(TenantCtx.class))));
```

结论：**虚拟线程（命令式）用 ScopedValue，响应式用 Reactor Context，两者不要混**。

---

## 五、迁移策略：什么时候该换

| 场景 | 建议 |
|---|---|
| 新代码的只读上下文（租户、用户、traceId） | 直接用 ScopedValue |
| 老代码的 ThreadLocal | 不必急改，API 稳定且无 bug |
| 需要可变累积（计数、缓冲、重试次数） | 保留 ThreadLocal 或改成显式参数 |
| 框架内部（Spring Security、事务） | 跟随框架版本，别自己改 |
| 需要跨线程池传递 | 显式传递 `Carrier`，或改结构化并发 |

一个务实的迁移顺序：

1. 先在新模块用 `ScopedValue`，验证团队理解到位；
2. 把"请求级只读上下文"从 `ThreadLocal` 迁走（收益最大：内存 + 防串号）；
3. 最后处理跨线程池的场景（成本最高，收益最小）。

另外，`StructuredTaskScope` 在 JDK 25 仍是 **preview**，生产使用需要 `--enable-preview`，且**同一份 class 文件必须用相同 JDK 版本运行**（预览 API 的 class 文件带版本校验）。这意味着：

- 可以用在内部工具、批处理、离线任务；
- 不建议用在需要长期稳定运行的核心服务上，除非你能接受每次 JDK 升级都重新验证。

`ScopedValue` 是正式特性，没有这个限制。

---

## 六、七个坑

1. **在作用域外读取**：`get()` 抛 `NoSuchElementException`，别用 `try/catch` 兜底，那是设计错误而不是运行时异常。
2. **把可变对象放进去**：`ScopedValue` 共享引用，`List`/`Map` 被下游修改会污染所有读取者。**必须不可变**（`List.copyOf`、record）。
3. **用 `ExecutorService` 期待继承**：不会继承。要么 `Carrier` 显式传递，要么用 `StructuredTaskScope`。
4. **在循环里频繁重绑**：绑定开销远高于 `ThreadLocal.set`，热路径上是性能倒退。
5. **忽略中断语义**：`joinUntil` 超时靠中断取消，下游不响应中断就等于没取消。
6. **MDC 忘了桥接**：日志里 traceId 变空，排查时抓瞎。
7. **预览 API 混用版本**：`--enable-preview` 编译的 class 换 JDK 直接 `UnsupportedClassVersionError`，CI 与生产 JDK 必须严格一致。

---

## 七、面试追问

**Q1：ScopedValue 能替代 ThreadLocal 吗？**
不能完全替代。它替代的是"只读上下文传递"这一类用法，且是更优解（不可变、自动清理、无内存放大）。但需要可变累积状态时，ThreadLocal 仍是合适工具；需要跨线程池传递时，ScopedValue 反而更麻烦，要显式传 `Carrier`。

**Q2：为什么 ScopedValue 要求值不可变？**
因为绑定是共享的——同一作用域内所有线程读到的是同一个引用，而不是副本。如果值可变，就等于引入了一个无锁共享状态，比 ThreadLocal 的副本模型更危险。不可变是"共享"的前提条件。

**Q3：结构化并发解决了什么传统线程池解决不了的问题？**
三个：① 任务生命周期与代码块对齐，不会出现"方法返回了但任务还在跑"；② 失败传播——一个子任务失败自动取消其余，不用手写 `Future.cancel`；③ 可观测性——线程 dump 里子任务挂在父任务的作用域下，调用链清晰。线程池的本质问题是"任务与提交者解耦"，结构化并发把这条线重新接上。

**Q4：`joinUntil` 超时后，子任务真的停了吗？**
不一定。它发的是中断信号，能否停下取决于子任务是否响应中断。阻塞在不可中断的 IO 上（老式 socket 读、部分 JNI 调用）时，任务会继续跑。所以生产上要给下游调用配超时，形成"双保险"。

**Q5：虚拟线程下 ThreadLocal 一定会 OOM 吗？**
不一定，但风险显著上升。每个虚拟线程的 `ThreadLocalMap` 是真实对象，百万线程就是百万个 map；再加上 `ThreadLocal` 的值往往引用大对象（用户上下文、请求体），很容易把堆打满。ScopedValue 把这块内存从 O(depth × threads) 降到 O(bindings)。

---

## 八、总结

- `ScopedValue` 是 JDK 25 正式特性：不可变、词法作用域、自动解绑、子线程继承，专治虚拟线程时代的上下文传递；
- 它的代价是"不能改"和"绑定有开销"，所以适合读多写少的只读上下文，不适合累积状态；
- `StructuredTaskScope`（JDK 25 仍预览）解决任务生命周期与失败传播，和 `ScopedValue` 是天然搭档；
- Spring 落地要点：Filter 里绑定、MDC 桥接、`@Async` 显式传 `Carrier`、WebFlux 仍用 Reactor Context；
- 迁移不必激进：新代码先用起来，老代码按"只读上下文 → 跨线程场景"的顺序推进。

上下文传递这件小事，过去靠纪律（记得 remove），现在靠语言（作用域自动结束）。这就是 JDK 25 给虚拟线程补上的最后一块拼图。
