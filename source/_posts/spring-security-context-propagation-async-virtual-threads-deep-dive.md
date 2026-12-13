---
title: 【Spring 深挖】SecurityContext 传播全链路：异步、线程池、虚拟线程与 WebFlux 下的身份丢失与串号
date: 2026-12-13 08:00:00
tags:
  - Spring Security
  - Java
  - 并发
  - 虚拟线程
  - WebFlux
categories:
  - Spring
author: 东哥
---

# 【Spring 深挖】SecurityContext 传播全链路

## 前言

先看一段「看起来没问题」的代码：

```java
@GetMapping("/orders/{id}")
public CompletableFuture<OrderVO> detail(@PathVariable Long id) {
    String user = SecurityContextHolder.getContext()
                        .getAuthentication().getName();
    return CompletableFuture.supplyAsync(() ->
        orderService.loadForUser(id, user)   // 这里其实已经拿不到 user 了？
    );
}
```

这段代码在单测里经常是绿的，上线后偶发 `NullPointerException`，或者更可怕——**查到了别人的订单**。

根因不是 `CompletableFuture`，而是 `SecurityContextHolder` 默认用 `ThreadLocal` 存身份。一旦工作线程换了，身份就没了；如果线程池复用且清理不干净，身份还可能「串」到下一个人。

这篇把 SecurityContext 的传播链路完整拆开：

- 它到底存在哪、什么时候被设置和清理；
- `@Async`、`CompletableFuture`、`DeferredResult`、`SseEmitter` 分别怎么丢；
- WebFlux 的 Reactor Context 为什么是另一套；
- 虚拟线程下有没有变化，`ScopedValue` 会不会取代它；
- 怎么用一套统一的基础设施把坑堵死。

---

## 一、机制：ThreadLocal、过滤器与两种保存策略

### 1.1 SecurityContextHolder 的三种模式

```java
SecurityContextHolder.setStrategyName(
    SecurityContextHolder.MODE_THREADLOCAL);        // 默认
// MODE_INHERITABLETHREADLOCAL
// MODE_GLOBAL
```

| 模式 | 底层 | 行为 | 风险 |
|---|---|---|---|
| THREADLOCAL | `ThreadLocal` | 仅当前线程可见 | 换线程即丢 |
| INHERITABLETHREADLOCAL | `InheritableThreadLocal` | 子线程创建时继承 | 线程池线程只创建一次，后续任务继承到的是「创建时」的身份；高危串号 |
| GLOBAL | 静态字段 | 全 JVM 共享 | 所有请求互相覆盖，只能用于单用户桌面应用 |

`MODE_INHERITABLETHREADLOCAL` 是最危险的「看似能修好」的方案：本地测试每次新建线程，确实能继承；生产线程池的线程早就创建好了，新任务不会重新继承，于是要么拿不到，要么拿到第一个任务的用户。

### 1.2 请求链路

Spring Security 6 的默认链路：

```
请求
  → SecurityContextHolderFilter
       ├─ 从 SecurityContextRepository 加载 context（默认 NullSecurityContextRepository）
       ├─ SecurityContextHolder.setContext(context)
       └─ finally: SecurityContextHolder.clearContext()
  → AuthenticationFilter（如 UsernamePasswordAuthenticationFilter）
       └─ 认证成功后 setContext + repository.saveContext(...)
  → Controller
  → 响应
```

两个关键点：

1. **`SecurityContextHolderFilter` 只负责「加载 + 设置 + 清理」，不自动保存**。这是 Spring Security 6 与 5.x 的最大差异：5.x 的 `SecurityContextPersistenceFilter` 会在响应提交时自动保存；6.x 改成显式保存（`SecurityContextRepository.saveContext`），避免无谓的 Session 写入。
2. **清理发生在过滤器返回时**。如果业务把请求交给另一个线程后立刻返回，过滤器会先把当前线程的 context 清掉，异步线程再去拿就是空的。

### 1.3 为什么用 ThreadLocal 而不是方法参数

因为安全上下文是「横切关注点」：几乎每个 Service 都可能需要当前用户，一路透传 `Authentication` 参数会污染所有签名。ThreadLocal 把「请求级上下文」绑定到执行线程，代价是**一旦跨线程就失效**。

这也解释了为什么所有传播方案的本质都是同一件事：**在任务提交时捕获 context，在任务执行时设置，执行完清理**。

---

## 二、异步的四种形态与各自的坑

### 2.1 `@Async`

```java
@Async
public void audit(String action) {
    String user = SecurityContextHolder.getContext()
                        .getAuthentication().getName(); // 空
}
```

`@Async` 把方法提交给 `TaskExecutor`，执行线程是池里的线程，ThreadLocal 不会跟过去。

正确做法一：给线程池加 `TaskDecorator`。

```java
@Bean("bizExecutor")
public ThreadPoolTaskExecutor bizExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(8);
    executor.setMaxPoolSize(32);
    executor.setQueueCapacity(1000);
    executor.setThreadNamePrefix("biz-");
    executor.setTaskDecorator(new SecurityContextTaskDecorator());
    executor.initialize();
    return executor;
}
```

```java
public class SecurityContextTaskDecorator implements TaskDecorator {
    @Override
    public Runnable decorate(Runnable runnable) {
        // 提交线程上捕获（不可变快照）
        SecurityContext captured = SecurityContextHolder.getContext();
        return () -> {
            SecurityContext previous = SecurityContextHolder.getContext();
            try {
                SecurityContextHolder.setContext(captured);
                runnable.run();
            } finally {
                // 恢复而不是简单 clear，避免嵌套任务丢上下文
                if (previous.getAuthentication() == null) {
                    SecurityContextHolder.clearContext();
                } else {
                    SecurityContextHolder.setContext(previous);
                }
            }
        };
    }
}
```

正确做法二：用 Spring Security 提供的包装器。

```java
@Bean("bizExecutor")
public AsyncTaskExecutor bizExecutor(ThreadPoolTaskExecutor raw) {
    return new DelegatingSecurityContextAsyncTaskExecutor(raw);
}
```

它的行为与上面的 decorator 等价：提交时捕获、执行时设置、结束后清理。

### 2.2 `CompletableFuture.supplyAsync`

`CompletableFuture` 用的是 `ForkJoinPool.commonPool()`（或你传入的 Executor），**不会**经过 Spring 的 `TaskExecutor`，所以 `TaskDecorator` 也管不到。

```java
// 错误：commonPool 没有上下文
CompletableFuture.supplyAsync(() -> service.doWork());

// 正确：显式传入包装过的 Executor
CompletableFuture.supplyAsync(
    () -> service.doWork(),
    new DelegatingSecurityContextExecutor(bizExecutor)
);
```

另一个隐蔽问题：`thenApply` / `thenCompose` 默认在**上一个阶段的完成线程**执行。如果上一步是异步 IO 的回调线程，上下文同样丢失。要么每个阶段都传 executor，要么在链路起点把需要的数据（用户名、租户 ID）抽成不可变参数，别在回调里读 ThreadLocal。

### 2.3 `DeferredResult`

```java
@GetMapping("/report")
public DeferredResult<Report> report() {
    DeferredResult<Report> result = new DeferredResult<>(5000L);
    SecurityContext ctx = SecurityContextHolder.getContext();

    reportExecutor.execute(() -> {
        SecurityContextHolder.setContext(ctx);
        try {
            result.setResult(reportService.build());
        } finally {
            SecurityContextHolder.clearContext();
        }
    });
    return result;
}
```

为什么必须手动传？因为 `SecurityContextHolderFilter` 在初始 dispatch 结束时已经清理；异步 dispatch 默认不会重新执行该过滤器（`OncePerRequestFilter.shouldNotFilterAsyncDispatch()` 默认为 `true`）。

MVC 对 `Callable` 有内建支持：`WebAsyncManagerIntegrationFilter` 会注册 `SecurityContextCallableProcessingInterceptor`，把 context 传到 `Callable` 的执行线程。但 `DeferredResult` 和 `SseEmitter` 不在此列，需要自己处理。

### 2.4 `SseEmitter`

SSE 的坑更隐蔽：`SseEmitter` 的回调（`onCompletion`、`onTimeout`、`onError`）由容器线程触发，不是请求线程。

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter stream() {
    SseEmitter emitter = new SseEmitter(0L);
    SecurityContext ctx = SecurityContextHolder.getContext();

    executor.execute(() -> {
        SecurityContextHolder.setContext(ctx);
        try {
            for (Chunk chunk : service.stream()) {
                emitter.send(chunk);
            }
            emitter.complete();
        } catch (Exception e) {
            emitter.completeWithError(e);
        } finally {
            SecurityContextHolder.clearContext();
        }
    });
    return emitter;
}
```

如果流式任务里还要调下游（带用户 token），建议在提交前把 token 取出来放进任务参数，而不是在执行线程里反复读 `SecurityContextHolder`。

---

## 三、线程池复用与「身份串号」

这是最严重的一类问题，属于安全漏洞而不是功能 bug。

### 3.1 串号是怎么发生的

```
线程 T1：
  任务 A（用户 Alice）→ setContext(Alice) → 业务抛异常 → 没走 finally 清理
  任务 B（用户 Bob）  → 进入时没有 setContext（或 set 失败）
                      → SecurityContextHolder.getContext() 仍是 Alice
                      → Bob 的请求以 Alice 身份执行
```

三个条件同时满足就会出事：

1. 线程池复用线程；
2. 某个任务设置了 context 但未清理（异常路径、提前 return、包装器实现有 bug）；
3. 后续任务假定「context 一定存在」，没有校验。

### 3.2 防御措施

- **统一用 `DelegatingSecurityContext*` 包装器**，不要手写 `setContext` 而不写 `finally`；
- **入口处校验**：异步任务开头断言 `getAuthentication() != null && isAuthenticated()`，失败直接拒绝，不要「回退到匿名」；
- **不要把 `SecurityContext` 当缓存**：它是可变对象，异步线程修改 `Authentication` 会影响其他持有同一引用的线程；
- **线程池隔离**：处理用户请求的池与后台任务池分开，后台任务默认无身份；
- **测试覆盖异常路径**：故意让任务抛异常，再提交下一个任务，断言身份为空。

### 3.3 一个可复用的检查器

```java
public final class SecurityContextAssertions {
    public static Authentication requireAuthenticated() {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth == null || !auth.isAuthenticated()
                || auth instanceof AnonymousAuthenticationToken) {
            throw new IllegalStateException(
                "no authenticated user on thread " + Thread.currentThread().getName());
        }
        return auth;
    }
}
```

在异步任务、消息消费者、定时任务的入口调用它，能让「静默串号」变成「快速失败」。

---

## 四、WebFlux：另一套上下文

### 4.1 为什么 ThreadLocal 不适用

WebFlux 用少量事件循环线程处理大量请求，一个请求的多个操作可能在不同线程上执行。ThreadLocal 绑定的是线程，不是请求，所以 Reactor 用 `Context` 做请求级存储。

Spring Security 在 WebFlux 中的链路：

```
请求
  → WebFilterChainProxy
  → ReactorContextWebFilter
       └─ 把 SecurityContext 写入 Reactor Context
  → Controller（Mono/Flux）
```

### 4.2 正确读取方式

```java
@GetMapping("/me")
public Mono<String> me() {
    return Mono.deferContextual(ctx -> {
        SecurityContext context = ctx.get(SecurityContext.class);
        return Mono.just(context.getAuthentication().getName());
    });
}
```

或者用 Spring Security 的桥接：

```java
return ReactiveSecurityContextHolder.getContext()
        .map(ctx -> ctx.getAuthentication().getName());
```

注意 `ReactiveSecurityContextHolder` 在 6.x 已标记为过时（推荐直接用 Reactor Context），新代码不要依赖它。

### 4.3 阻塞桥接的坑

在 WebFlux 里调用阻塞代码，常见两种错误：

```java
// 错误一：在事件循环线程上阻塞
return Mono.fromCallable(() -> blockingService.call());

// 错误二：以为 SecurityContextHolder 能用
return Mono.fromCallable(() ->
    SecurityContextHolder.getContext().getAuthentication().getName());
```

第一种要用 `subscribeOn(Schedulers.boundedElastic())`；第二种即使换了线程也拿不到，因为 ThreadLocal 里没有值。正确做法是把需要的信息从 Reactor Context 里取出来，作为参数传进阻塞调用。

### 4.4 WebClient 透传

服务间调用需要带用户 token 时：

```java
public Mono<String> callDownstream() {
    return Mono.deferContextual(ctx -> {
        SecurityContext sc = ctx.get(SecurityContext.class);
        String token = extractToken(sc);
        return webClient.get().uri("/api/data")
                .header(HttpHeaders.AUTHORIZATION, "Bearer " + token)
                .retrieve().bodyToMono(String.class);
    });
}
```

不要用「从 ThreadLocal 取 token 再塞 header」的写法，在 WebFlux 里必然偶发为空。

---

## 五、虚拟线程：变了什么，没变什么

### 5.1 ThreadLocal 仍然有效

每个虚拟线程有独立的 `ThreadLocal` 存储，所以在虚拟线程里：

```java
Thread.ofVirtual().start(() -> {
    SecurityContextHolder.setContext(ctx);
    try {
        service.doWork();       // 同一个虚拟线程内可见
    } finally {
        SecurityContextHolder.clearContext();
    }
});
```

这是有效的。但要注意：

- **每个虚拟线程一份 ThreadLocalMap**，百万级虚拟线程时内存开销不可忽略；
- 虚拟线程会被挂起/恢复，但**不会**在挂起时切换到另一个虚拟线程执行你的代码，所以 ThreadLocal 语义仍然成立；
- 不要用 `MODE_INHERITABLETHREADLOCAL`，虚拟线程的继承行为同样不可靠。

### 5.2 Spring Boot 的虚拟线程开关

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

开启后 Tomcat 用虚拟线程处理请求，`@Async` 也可以用虚拟线程执行器。此时每个请求一个虚拟线程，ThreadLocal 不再被池化复用，**串号风险大幅下降**，但「跨线程传递」问题依然存在（你 `new Thread` 或提交到别的池，照样丢）。

### 5.3 `ScopedValue` 会不会取代它

JDK 25 正式引入 `ScopedValue`（JEP 506），它比 ThreadLocal 更适合「请求级只读上下文」：

```java
static final ScopedValue<Authentication> AUTH = ScopedValue.newInstance();

ScopedValue.where(AUTH, authentication).run(() -> {
    service.doWork();   // AUTH.get() 可见
});
```

优势：

- 不可变、作用域明确，绑定结束自动失效，**没有清理遗漏**；
- 对虚拟线程友好，不需要每个线程一份 map；
- 结构化并发下传播语义清晰。

限制：

- 只能沿调用栈向下传播，不能跨线程池自动传递（仍需包装）；
- Spring Security 目前仍以 `SecurityContextHolder` 为主，迁移需要框架支持；
- 它是「绑定作用域」而不是「可修改的上下文」，认证信息变更要重新绑定。

短期结论：虚拟线程 + ThreadLocal 仍可用，`ScopedValue` 是更干净的长期方向，但不要为了用它而自己造一套安全上下文。

---

## 六、消息队列与定时任务

这两类场景根本没有 HTTP 请求，`SecurityContextHolder` 天然为空。

### 6.1 消息消费

```java
@KafkaListener(topics = "order-events")
public void onMessage(ConsumerRecord<String, String> record) {
    // 这里没有用户身份，不要假装有
    auditService.recordSystemAction(record.key(), record.value());
}
```

如果业务确实需要「以某个用户身份执行」，正确做法是：

- 生产端把 `userId` 放进消息头（不是完整 token，避免泄露长期凭证）；
- 消费端用 `userId` 重新加载授权信息，构造一个**服务账号 + 代理用户**的 `Authentication`；
- 显式设置并在 finally 清理，且只在该消息的处理范围内有效。

不要直接把生产端的 `SecurityContext` 序列化传过来——里面可能包含密码、token、会话信息。

### 6.2 定时任务

```java
@Scheduled(cron = "0 0 2 * * ?")
public void nightlyJob() {
    // 系统身份，不是某个用户
    SecurityContextHolder.setContext(systemContext());
    try {
        reportService.generate();
    } finally {
        SecurityContextHolder.clearContext();
    }
}
```

定时任务的 context 最容易「设置后忘了清」，因为线程是调度池复用的。一旦污染，后续任务全带着系统身份跑，审计日志会失真。

---

## 七、测试怎么写

### 7.1 `@WithMockUser` 不跨线程

```java
@Test
@WithMockUser(username = "alice", roles = "ADMIN")
void asyncShouldSeeUser() throws Exception {
    service.asyncAudit();                 // @Async，另一个线程
    // 断言：异步线程里拿不到 alice
}
```

这个测试暴露问题，但不能证明修复。修复后要断言异步线程里确实拿到了 alice：

```java
@Test
void decoratorPropagates() throws Exception {
    SecurityContext ctx = SecurityContextHolder.createEmptyContext();
    ctx.setAuthentication(new TestingAuthenticationToken("alice", "n/a", "ROLE_ADMIN"));
    SecurityContextHolder.setContext(ctx);

    ExecutorService pool = new DelegatingSecurityContextExecutorService(
            Executors.newSingleThreadExecutor());
    try {
        String name = pool.submit(() ->
            SecurityContextHolder.getContext().getAuthentication().getName()).get();
        assertThat(name).isEqualTo("alice");
    } finally {
        pool.shutdownNow();
        SecurityContextHolder.clearContext();
    }
}
```

### 7.2 串号回归测试

```java
@Test
void contextMustNotLeakBetweenTasks() {
    ExecutorService pool = Executors.newSingleThreadExecutor();
    try {
        pool.submit(() -> {
            SecurityContext c = SecurityContextHolder.createEmptyContext();
            c.setAuthentication(new TestingAuthenticationToken("alice", "n/a"));
            SecurityContextHolder.setContext(c);
            throw new RuntimeException("boom");   // 故意不清理
        }).get();

        Boolean leaked = pool.submit(() ->
            SecurityContextHolder.getContext().getAuthentication() != null).get();
        assertThat(leaked).isFalse();
    } catch (Exception ignored) { }
}
```

裸线程池这个测试会失败——这正是它的价值：证明「不能靠人记得清理」，必须用包装器。

---

## 八、面试追问

**Q1：`SecurityContextHolderFilter` 和 `SecurityContextPersistenceFilter` 有什么区别？**

前者是 Spring Security 5.8+ 的新实现，只负责加载与清理，保存要显式调用 `SecurityContextRepository.saveContext`；后者在响应提交时自动保存。6.x 默认前者，目的是避免不必要的 Session 写和并发修改。

**Q2：为什么 `@Async` 里拿不到当前用户？**

`@Async` 把任务提交到线程池，`SecurityContextHolder` 默认是 ThreadLocal，绑定的是提交线程。要用 `TaskDecorator` 或 `DelegatingSecurityContextAsyncTaskExecutor` 在提交时捕获、执行时设置。

**Q3：`MODE_INHERITABLETHREADLOCAL` 能解决吗？**

不能用于线程池。`InheritableThreadLocal` 只在子线程创建时复制一次，池化线程不会重新继承；而且它会把身份泄漏给后续任务，属于高危配置。

**Q4：WebFlux 里怎么拿当前用户？**

从 Reactor Context 取 `SecurityContext`，用 `Mono.deferContextual` 或 `ReactiveSecurityContextHolder`（已过时）。ThreadLocal 在事件循环模型下不可靠。

**Q5：虚拟线程下 ThreadLocal 会失效吗？**

不会。每个虚拟线程有独立 ThreadLocal，单个虚拟线程内传播正常。但跨线程池提交仍然丢失，且大量虚拟线程会放大 ThreadLocal 内存开销，长期看 `ScopedValue` 更合适。

**Q6：异步任务里修改 Authentication 会怎样？**

`SecurityContext` 是可变对象。如果多个线程共享同一个实例，一个线程的修改会影响其他线程。异步任务应使用快照或不可变副本，不要修改共享的 `Authentication`。

---

## 九、检查清单

| 场景 | 检查项 |
|---|---|
| 自建线程池 | 是否用 `DelegatingSecurityContext*` 包装 / 是否配 `TaskDecorator` |
| `CompletableFuture` | 是否显式传包装过的 Executor；回调阶段是否依赖 ThreadLocal |
| `DeferredResult` / `SseEmitter` | 是否在提交前捕获 context，执行线程设置并 finally 清理 |
| 消息消费 | 是否误以为有用户身份；是否用 userId 重新加载授权 |
| 定时任务 | 系统身份是否设置并清理；是否污染调度线程 |
| WebFlux | 是否从 Reactor Context 取；阻塞调用是否切 `boundedElastic` |
| 虚拟线程 | 是否关闭 `MODE_INHERITABLETHREADLOCAL`；是否评估 ThreadLocal 内存 |
| 测试 | 是否覆盖异常路径与线程复用；是否断言「无身份时快速失败」 |

---

## 结语

SecurityContext 的传播问题，本质是「请求级上下文」与「线程级存储」的错配。记住三句话：

1. **提交时捕获，执行时设置，结束时清理**——所有方案都是这个模式；
2. **不要相信线程池里的 ThreadLocal**，要么包装，要么显式传参；
3. **拿不到身份时必须快速失败**，静默回退到匿名或上一个用户，就是安全事故。

把这三点做成基础设施（统一 Executor、统一断言、统一测试），而不是靠每个开发记得写 `finally`，才算真正解决。
