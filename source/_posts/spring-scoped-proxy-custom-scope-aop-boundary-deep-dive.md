---
title: 【Spring 源码】@Scope、scoped-proxy 与自定义作用域深度解析：代理模式、AOP 叠加边界与「request scope 在异步线程失效」的根因
date: 2026-12-28 08:00:00
tags:
  - Spring
  - Spring Boot
  - Scope
  - scoped-proxy
  - AOP
  - 源码
  - 面试
categories:
  - Spring
author: 东哥
---

# 【Spring 源码】@Scope、scoped-proxy 与自定义作用域深度解析

## 前言

`@Scope("request")` 写在 `@Component` 上是很多人学 Spring 时背过的句子，但一放到真实项目里，问题就来了：

- 注入 `request` 作用域的 Bean 到单例 `Service` 里，为什么**不报错**，反而每次都能拿到当前请求的数据？
- 为什么在 `@Async` 方法里、在定时任务里、在 Kafka 消费线程里访问它，就抛 `Scope 'request' is not active for the current thread`？
- `proxyMode = TARGET_CLASS` 与 `INTERFACES` 到底差什么？为什么把 Bean 标成 `final` 就炸？
- 这个「作用域代理」和我自己写的 `@Transactional` AOP 代理，是**两层还是一层**？谁先谁后？
- 我想实现「按租户隔离」「按批次隔离」的作用域，`Scope` 接口那几个方法各自什么时候被调用？

这些问题的答案都在 `ScopedProxyFactoryBean`、`AbstractBeanFactory`、`RequestScope`、`ProxyFactory` 这四处源码里。本文按「概念 → 源码 → 踩坑」的顺序讲透，并给一个可用的自定义 `Scope` 实现（带销毁回调与租户清理）。

> 与既有文章的分工：`spring-cloud-refresh-scope-deep-dive.md` 讲的是 Spring Cloud 的 `RefreshScope`（刷新时重建）；`spring-aop-self-invocation-proxy-boundary-deep-dive.md` 讲自调用为什么绕过代理。本篇讲**作用域本身与作用域代理**，以及与 AOP 代理的叠加顺序。

---

## 一、Spring 的 Scope 模型：不是「对象的生命周期」这么简单

`BeanDefinition` 里有两个相关字段：`scope`（作用域名字）与 `singleton`（布尔）。`AbstractBeanFactory.doGetBean` 的分支大致是：

```java
if (mbd.isSingleton()) {
    sharedInstance = getSingleton(beanName, () -> createBean(beanName, mbd, args));
} else if (mbd.isPrototype()) {
    prototypeInstance = createBean(beanName, mbd, args);
} else {
    String scopeName = mbd.getScope();
    Scope scope = this.scopes.get(scopeName);      // 自定义 / web 作用域
    if (scope == null) throw new IllegalStateException("No Scope registered for scope name '" + scopeName + "'");
    scopedInstance = scope.get(beanName, () -> createBean(beanName, mbd, args));
}
```

关键点：**自定义作用域并不是 Spring 替你「缓存」对象，而是把缓存这件事完全交给 `Scope.get(name, objectFactory)`**。Spring 只负责在需要时调用 `get`，要不要复用、什么时候丢弃，全由你决定。

`Scope` 接口一共五个方法：

| 方法 | 谁调用 | 用途 |
|---|---|---|
| `get(name, objectFactory)` | `AbstractBeanFactory` | 返回作用域内的实例；不存在则调用 `objectFactory.getObject()` 并缓存 |
| `remove(name)` | `Scope` 的实现者（如 session 销毁）、`ScopedBean` 清理 | 移除实例 |
| `registerDestructionCallback(name, callback)` | `AbstractAutowireCapableBeanFactory.registerDisposableBeanIfNecessary` | 注册销毁回调（`@PreDestroy`/`DisposableBean`） |
| `resolveContextualObject(key)` | 需要从作用域拿到「上下文对象」时（如 `WebApplicationContext.SCOPE_REQUEST` 的 `"request"`） | 暴露作用域本体 |
| `getConversationId()` | 调试/日志/`SessionScope` | 作用域实例的标识（如 session id） |

**注意**：`registerDestructionCallback` 只有**非 singleton、非 prototype** 的 Bean 才会被调用到。prototype 的 `@PreDestroy` **永远不会执行**，因为容器不保存它的引用；而自定义作用域如果实现了该方法，就必须自己保证「作用域结束时」去触发它，否则就是内存泄漏 + 连接没关。

---

## 二、scoped-proxy 是什么：一个「每次调用都去查表」的代理

### 1. 为什么单例里注入 request Bean 不报错

因为注入进去的根本不是那个 request Bean，而是一个**作用域代理**：

```java
@RestController
public class OrderController {

    private final OrderContext orderContext;   // 注入的是代理对象

    public OrderController(@Lazy OrderContext orderContext) { ... }
}
```

```java
@Component
@Scope(value = WebApplicationContext.SCOPE_REQUEST, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class OrderContext {
    private Long userId;       // 每个请求一份
}
```

如果没有 `proxyMode`，容器在启动创建 `OrderController` 时会尝试解析 `OrderContext`，此时**没有 HTTP 请求**，`RequestScope.get` 直接抛 `IllegalStateException: No thread-bound request found`（或是 `Scope 'request' is not active for the current thread`），应用启动失败。

加了 `proxyMode` 之后，容器注册的是两个 Bean：

- `scopedTarget.orderContext`：真正的目标 Bean，`scope=request`；
- `orderContext`：一个**单例**的作用域代理，`ScopedProxyFactoryBean` 生成，`targetSource` 指向 `scopedTarget.orderContext`。

```java
// ScopedProxyFactoryBean 的核心逻辑（简化）
public void setBeanFactory(BeanFactory beanFactory) {
    this.targetSource.setBeanFactory(beanFactory);
    ProxyFactory proxyFactory = new ProxyFactory();
    proxyFactory.copyFrom(this);
    proxyFactory.setTargetSource(this.targetSource);     // SimpleBeanTargetSource
    proxyFactory.addInterface(ScopedObject.class);
    if (this.proxyTargetClass) {
        proxyFactory.setProxyTargetClass(true);
    }
    this.proxy = proxyFactory.getProxy();
}
```

`SimpleBeanTargetSource.getTarget()` 很简单：

```java
public Object getTarget() {
    return getBeanFactory().getBean(getTargetBeanName());   // 每次调用都走 doGetBean
}
```

于是每次调用 `orderContext.getUserId()` 时：

1. 走外层的代理（`JdkDynamicAopProxy` 或 `CGLIB`）；
2. 通过 `TargetSource` 拿到当前请求对应的 `OrderContext` 实例；
3. 反射调用目标方法。

**这就是「单例里注入 request Bean」的实现原理**：代理是单例，目标按作用域解析。

### 2. `INTERFACES` vs `TARGET_CLASS`

`ScopedProxyMode` 有四个值：`NO`、`INTERFACES`、`TARGET_CLASS`、`DEFAULT`（表示「跟随 component-scan 级别配置的默认值」，而 component-scan 的默认值就是 `NO`）。

| 模式 | 代理类型 | 前提 |
|---|---|---|
| `INTERFACES` | JDK 动态代理 | 目标**必须实现接口**；只代理接口方法 |
| `TARGET_CLASS` | CGLIB 子类代理 | 目标类**不能是 final**，方法**不能是 final/private**；会代理所有可见方法 |
| `NO` | 不代理 | 只能在「当前作用域内」注入（比如 Controller 里直接注入 request Bean 且 Controller 也是 request 范围） |

**坑 1**：`final` 类 + `TARGET_CLASS` → 启动报 `Cannot subclass final class ...`（不是运行时才发现）。
**坑 2**：`INTERFACES` 模式下，目标类里「接口之外的方法」调用会抛 `ClassCastException`/`NoSuchMethodError`；如果你注入时用的是具体类，JDK 代理无法转型 → `BeanNotOfRequiredTypeException`。
**坑 3**：CGLIB 代理的**构造函数会被调用两次**（一次是代理类实例，一次是目标实例）。如果构造函数有副作用（注册监听、启动线程、校验配置），只能用 `@Scope` 的 `proxyMode=TARGET_CLASS` 时必须保证构造函数幂等/无副作用，或者把副作用挪到 `@PostConstruct`（但注意 `@PostConstruct` 也会在目标实例上执行，代理实例不会）。
**坑 4**：`@Autowired` 解析时看的是代理对象的类型。`TARGET_CLASS` 下 `getBean(OrderContext.class)` 能拿到；`INTERFACES` 下若按类注入，Spring 6 的 `@Autowired` 能通过 `BeanFactory` 的 `getBeanNamesForType` 找到，但 `ObjectProvider`/集合注入时可能类型不匹配，需要接口。

### 3. 这个代理不是「为了 AOP」，但它本身就是 AOP 代理

`ScopedProxyFactoryBean` 内部用的就是 `ProxyFactory`，所以：

- 它实现了 `ScopedObject`（内部只有 `getTargetObject()`/`removeFromScope()`）；
- 如果目标是接口代理，`Advised` 接口也会被暴露出来（`proxyFactory.addInterface(Advised.class)`? 实际由 `ProxyFactory` 自动加）；
- 它的 `toString()`、`equals()`、`hashCode()` 行为要小心：**不要拿作用域代理当 `Map` 的 key**，也不要用 `==` 比较两次得到的目标；Spring 不保证代理之间的 `equals` 与目标一致。

---

## 三、端到端：一次请求里发生了多少次代理调用

这是最容易搞混的地方。假设：

```java
@Service
@Scope(value = "request", proxyMode = TARGET_CLASS)
public class OrderService {
    @Transactional
    public void create(Order o) { ... }
}
```

Bean 创建过程：

1. `AbstractAutowireCapableBeanFactory` 创建 `scopedTarget.orderService`（真实 Bean）；
2. 因为容器里有 `AnnotationAwareAspectJAutoProxyCreator`，它会对「真实 Bean」做一次 `postProcessAfterInitialization` → 如果 `@Transactional` 生效，得到 `AopProxy` 包裹的实例（此时作用域是 request，代理被缓存在 `RequestScope` 里）；
3. 再为 `orderService` 生成作用域代理（`ScopedProxyFactoryBean`），它在 `BeanFactoryPostProcessor` 阶段就把 `orderService` 的 BeanDefinition 指向了代理，而 `scopedTarget.orderService` 指向真实 Bean。

所以调用链是：

```
Controller → orderService(作用域代理, 单例)
           → TargetSource.getTarget() → RequestScope.get("scopedTarget.orderService")
                                     → (已缓存) TransactionProxy
           → TransactionInterceptor → 真实 OrderService.create()
```

**结论**：是**两层代理叠加**，外层是作用域代理，内层是 AOP 代理。带来的后果：

| 现象 | 原因 |
|---|---|
| `@Transactional` 生效 | 外层代理把调用转发给内层 AOP 代理，事务拦截器照常执行 |
| 内部 `this.create()` 自调用失效 | 内层 AOP 代理被绕过，`this` 是真实对象（老问题，和作用域无关） |
| `AopContext.currentProxy()` 返回的是内层 AOP 代理 | 外层作用域代理不是 `exposeProxy` 设置的 |
| `orderService.getClass()` 是 CGLIB 子类 ×2 | 两层代理都可能是 CGLIB；日志里类名带 `$$SpringCGLIB$$` |
| `@Async` 打在作用域 Bean 上，方法里访问 `RequestContextHolder` 为 null | 异步线程没有绑定 `RequestAttributes`，与代理无关 |

**关键**：作用域代理只解决「**在哪里找到目标**」，不解决「**线程上下文**」。`RequestScope.get` 的实现依赖 `RequestContextHolder.currentRequestAttributes()`，本质上是一个 `ThreadLocal`。

---

## 四、`request` scope 在异步线程/定时任务里为什么失效

### 1. 源码路径

`RequestScope` 继承 `AbstractRequestAttributesScope`：

```java
public Object get(String name, ObjectFactory<?> objectFactory) {
    RequestAttributes attributes = RequestContextHolder.currentRequestAttributes(); // ← 这里
    Object scopedObject = attributes.getAttribute(name, getScope());
    if (scopedObject == null) {
        scopedObject = objectFactory.getObject();
        attributes.setAttribute(name, scopedObject, getScope());
    }
    return scopedObject;
}
```

`RequestContextHolder.currentRequestAttributes()` 读的是 `requestAttributesHolder`（`ThreadLocal`）。异步线程、`@Async`、`CompletableFuture.supplyAsync`、`@Scheduled`、Kafka Listener 线程都没有这个 `ThreadLocal`，于是：

```
java.lang.IllegalStateException: No thread-bound request found: Are you referring to request
attributes outside of an actual web request, or processing a request outside of the originally
request thread? If you are actually operating within a web request and still receive this message,
your code is probably running outside of DispatcherServlet: In this case, use
RequestContextListener or DispatcherServlet to expose the request.
```

### 2. 正确与错误的修法

**错误修法 1**：在异步线程里 `RequestContextHolder.setRequestAttributes(new ServletRequestAttributes(request))` 手动传 `HttpServletRequest` —— 对象引用被带到别的线程，`request` 在容器回收后会被复用/清空，数据会串请求（**这是最危险的一类 bug，测试很难发现**）。

**错误修法 2**：开 `threadContextInheritable`（`RequestContextFilter#setThreadContextInheritable(true)`）。子线程继承的是同一个 `RequestAttributes` 实例，同样存在复用与并发修改问题，只适合「只读、生命周期明确短于请求」的场景。

**正确做法按场景分**：

| 场景 | 做法 |
|---|---|
| 异步任务只需要几个字段 | 在请求线程里**取值**（`userId`、`tenantId`），显式传参给异步方法 |
| 异步任务需要完整请求上下文（含 header） | 用 `TaskDecorator` 在提交时抓取 `RequestAttributes` 并**复制**（构造不可变的 `RequestAttributes` 快照），任务结束时 `resetRequestAttributes()` |
| 需要 MDC/traceId 传递 | `MDC.getCopyOfContextMap()` + `TaskDecorator` 恢复（与请求作用域是两件事，别混） |
| 面向线程的临时作用域 | 用 Spring 自带 `SimpleThreadScope`（见下） |

一个可用的 `TaskDecorator` 示例：

```java
@Bean
TaskDecorator requestContextCopyingDecorator() {
    return runnable -> {
        RequestAttributes attrs = RequestContextHolder.getRequestAttributes();
        Map<String, String> mdc = MDC.getCopyOfContextMap();
        return () -> {
            try {
                if (attrs != null) RequestContextHolder.setRequestAttributes(attrs, false);
                if (mdc != null) MDC.setContextMap(mdc);
                runnable.run();
            } finally {
                RequestContextHolder.resetRequestAttributes();
                MDC.clear();
            }
        };
    };
}
```

注意：这里传的是**同一个** `attrs` 对象，仍然只适合只读；如果异步任务会写 attribute，就需要自己构造一个 `RequestAttributes` 的深拷贝实现。生产中更推荐「只传需要的字段」。

### 3. `SimpleThreadScope` 的细节

Spring 自带一个 `SimpleThreadScope`（`org.springframework.context.support`），默认**不注册**，需要：

```java
@Bean
static CustomScopeConfigurer customScopeConfigurer() {
    CustomScopeConfigurer cfg = new CustomScopeConfigurer();
    cfg.addScope("thread", new SimpleThreadScope());
    return cfg;
}
```

它的 `get` 用 `ThreadLocal<Map<String, Object>>` 缓存。**注意**：`registerDestructionCallback` 只打一条 warning：

```
SimpleThreadScope does not support destruction callbacks. Consider using RequestScope in a web environment.
```

也就是说 `@PreDestroy` 不会执行。用它做「线程内缓存」时，**必须**自己保证线程池线程不泄漏大对象（线程复用 → 上次任务的实例还留在 map 里）。

---

## 五、自己实现一个 Scope：按租户隔离

需求：某些 Bean（如租户级缓存、租户级 `DataSource` 路由）想按 `tenantId` 隔离，且租户切换时能销毁。下面是一个最小可用实现（生产需补清理与监控）：

```java
public class TenantScope implements Scope {

    public static final String SCOPE_NAME = "tenant";

    private final Map<String, Map<String, Object>> instances = new ConcurrentHashMap<>();
    private final Map<String, Map<String, Runnable>> destructionCallbacks = new ConcurrentHashMap<>();

    private static String currentTenant() {
        String tenant = TenantContext.get();
        if (tenant == null) {
            throw new IllegalStateException("No tenant bound in current thread; scope 'tenant' is not active");
        }
        return tenant;
    }

    @Override
    public Object get(String name, ObjectFactory<?> objectFactory) {
        return instances.computeIfAbsent(currentTenant(), k -> new ConcurrentHashMap<>())
                        .computeIfAbsent(name, k -> objectFactory.getObject());
    }

    @Override
    public Object remove(String name) {
        Map<String, Object> map = instances.get(currentTenant());
        Runnable cb = null;
        if (map != null) {
            map.remove(name);
            Map<String, Runnable> cbs = destructionCallbacks.get(currentTenant());
            if (cbs != null) cb = cbs.remove(name);
        }
        if (cb != null) cb.run();
        return null;
    }

    @Override
    public void registerDestructionCallback(String name, Runnable callback) {
        destructionCallbacks.computeIfAbsent(currentTenant(), k -> new ConcurrentHashMap<>())
                             .put(name, callback);
    }

    @Override
    public Object resolveContextualObject(String key) {
        return "tenantId".equals(key) ? currentTenant() : null;
    }

    @Override
    public String getConversationId() {
        return currentTenant();
    }

    /** 租户下线/租约到期时调用：先移除，再执行销毁回调（关闭资源） */
    public void destroyTenant(String tenantId) {
        Map<String, Runnable> cbs = destructionCallbacks.remove(tenantId);
        instances.remove(tenantId);
        if (cbs != null) {
            cbs.values().forEach(r -> {
                try { r.run(); } catch (Exception e) { log.warn("destroy failed", e); }
            });
        }
    }
}
```

注册：

```java
@Configuration
public class ScopeConfig {
    @Bean
    public static CustomScopeConfigurer tenantScopeConfigurer() {
        CustomScopeConfigurer cfg = new CustomScopeConfigurer();
        cfg.addScope("tenant", new TenantScope());
        return cfg;
    }
}
```

使用：

```java
@Component
@Scope(value = "tenant", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class TenantCache { ... }
```

**必踩的坑**：

1. **`CustomScopeConfigurer` 必须是 `static @Bean`**（它是 `BeanFactoryPostProcessor`，非 static 会导致 `@Configuration` 类被提前实例化，作用域注册过晚）。
2. **`destroyTenant` 要有兜底调度**：租户异常下线、实例宕机都会让 `instances` 里留垃圾；配一个定期扫描（或 `Caffeine` 带 expireAfterAccess 的容器）比「只靠业务调用 remove」可靠。
3. **`get` 里 `computeIfAbsent` 递归风险**：`objectFactory.getObject()` 内部如果又触发了同一个 `tenant` 作用域 Bean 的解析（循环依赖），`ConcurrentHashMap.computeIfAbsent` 的递归会抛 `IllegalStateException: Recursive update` 或死锁。**不要在 compute 里创建对象**，改成「先 get，miss 则 create，再 putIfAbsent，失败则丢弃」，或者用锁分段。
4. **作用域 Bean 的依赖**：`TenantScope` 的 Bean 依赖 singletons 没问题；但如果依赖另一个 `tenant` Bean，会递归解析（同上）。
5. **线程切换要绑租户**：`TenantContext` 要在 filter 里 set + finally clear，异步任务用 `TaskDecorator` 复制租户 id；否则异步线程直接抛 `No tenant bound`。

---

## 六、几个容易被忽略的边界

### 1. `@Scope` 与 `@RefreshScope` 的区别

`RefreshScope` 本质也是自定义 Scope（`org.springframework.cloud.context.scope.refresh.RefreshScope`），但它的语义是「**刷新时整体销毁并重建**」，而不是「按请求隔离」。它创建的是 `ScopedProxyMode.TARGET_CLASS` 的代理，并且实现了 `RefreshScopeRefreshedEvent` 监听。两者不能混用：`@RefreshScope` 的 Bean 一般来自配置，`@Scope("request")` 的 Bean 来自请求数据。

### 2. `@Scope` 放在 `@Configuration` 上

Spring 会忽略/报错。作用域只对 Bean 定义有意义，`@Configuration` 类必须是 singleton（容器需要它创建其他 Bean）。

### 3. `@Scope` 与 `@Lazy`

`@Lazy` 解决的是「延迟创建单例」，不解决「跨作用域」。单例里注入 request Bean，用 `@Lazy` 也不行（仍然是在第一次真正调用时解析，还是线程上下文问题）。**必须是 `proxyMode`**。

### 4. `ObjectProvider` / `@Lookup` 替代方案

- `ObjectProvider<OrderContext>`：每次 `getObject()` 走一遍容器解析，能拿到当前作用域实例，但它需要调用方自己 `getObject()`，不能像普通 Bean 一样直接用；
- `@Lookup`：在单例 Bean 里定义一个返回 `OrderContext` 的抽象方法，由 CGLIB 覆写为 `getBean` 调用。适合「需要多个实例」的场景（比如原型 Bean），对 request 也能用，但侵入性强、不能用于构造函数注入；
- `ScopedProxyMode`：最透明，代价是多一层代理 + 类型是代理（`final`/`private` 方法不可代理）。

### 5. 与 AOP 顺序有关的两个细节

- **`@Order` 不控制「作用域代理」与「AOP 代理」的顺序**：作用域代理是 Bean 定义层面的替换，永远在最外层；`@Order` 只影响多个 Advisor 之间的顺序。
- **`@EnableTransactionManagement(order=...)` / `@EnableAspectJAutoProxy(exposeProxy=true)`** 只影响内层代理链。`exposeProxy` 会把内层 AOP 代理放进 `ThreadLocal`，所以 `AopContext.currentProxy()` 拿到的是内层（事务）代理，不是外层作用域代理。

---

## 七、面试追问

**Q1：单例 Bean 注入 request 作用域 Bean，Spring 是怎么做到的？**
通过 `ScopedProxyFactoryBean` 生成一个单例的作用域代理，注入进单例的是这个代理；代理的 `TargetSource` 是 `SimpleBeanTargetSource`，每次方法调用时从 `BeanFactory` 重新 `getBean("scopedTarget.xxx")`，从而按当前线程绑定的 `RequestAttributes` 解析出本次请求的实例。

**Q2：`proxyMode` 用 `INTERFACES` 和 `TARGET_CLASS` 怎么选？**
有接口且只按接口调用 → `INTERFACES`；没有接口或需要代理具体类方法 → `TARGET_CLASS`（要求非 final 类/方法）。Spring Boot 默认 `spring.aop.proxy-target-class=true`，但 `@Scope` 的 `proxyMode` 是独立的，不会被这个配置自动改写；`DEFAULT` 也不是「自动选」，它只是跟随 component-scan 级别的默认，而那个默认是 `NO`——这个语义经常有人记错）。

**Q3：为什么 `@Async` 方法里访问 request scope Bean 会报错？怎么修？**
`RequestScope.get` 依赖 `RequestContextHolder` 的 `ThreadLocal`，异步线程没有绑定请求上下文。修法：不要在异步线程访问请求作用域；需要的数据在提交任务前取出并显式传入；或用 `TaskDecorator` 复制上下文（只读、生命周期短）；MDC/traceId 单独传递。

**Q4：自定义 Scope 的 `registerDestructionCallback` 什么时候被调用？如果不实现会怎样？**
容器在 `registerDisposableBeanIfNecessary` 里对非 singleton/prototype 的 Bean 调用 `scope.registerDestructionCallback(beanName, DisposableBeanAdapter)`。如果不实现（空实现/抛异常），`@PreDestroy` 不会执行，连接/线程/文件句柄泄漏。实现后还必须保证「作用域结束时」主动调用这些回调，否则等于没做。

**Q5：`SimpleThreadScope` 有什么坑？**
它用 `ThreadLocal<Map>`，`registerDestructionCallback` 只打 warning 不执行销毁回调；线程池复用线程时，上一个任务的对象会留在 map 里，若不手动 `remove` 会造成泄漏与串数据。它适合「线程内短生命周期缓存」，不适合放连接池等有状态资源。

**Q6：作用域代理会导致 `equals`/`hashCode` 异常吗？**
会带来不一致：代理对象与目标对象、两次解析出的代理与目标，`equals` 语义取决于代理类型与是否覆写。**不要把作用域代理用作 `Map` key 或做身份判断**；需要标识就用业务 id。

---

## 结语

把 `@Scope` 理解成「一个带缓存的 `ObjectFactory` 查表」，把 `proxyMode` 理解成「把查表动作推迟到每次方法调用」，把 `RequestScope` 理解成「ThreadLocal 上的请求属性表」——三个概念一打通，所有「为什么这里能用、那里不能用」的问题都会变成同一个答案：**作用域是线程绑定的上下文，代理只是延迟解析，不会替你搬运上下文**。

工程建议：

1. **能不用 request scope Bean 就不用**：Controller 层拿到请求数据后传参，是最清晰、最可测的做法；
2. 确实要跨层共享请求数据时，用 `ScopedProxyMode.TARGET_CLASS` + 明确的生命周期；
3. 自定义作用域（租户/批次）时，想清楚三件事：**缓存容器、销毁回调、清理兜底**；
4. 永远记住 `CustomScopeConfigurer` 要 `static @Bean`，以及 `SimpleThreadScope` 不管销毁。
