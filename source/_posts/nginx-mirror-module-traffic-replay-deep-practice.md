---
title: 【Nginx 实战】mirror 模块与流量回放深度实战：把生产流量复制一份给新版本，怎么配才不出事
date: 2026-12-23 08:20:00
tags:
  - Nginx
  - 流量回放
  - 灰度
  - 影子流量
  - 中间件
  - 面试
categories:
  - 中间件实战
author: 东哥
---

# 【Nginx 实战】mirror 模块与流量回放深度实战

## 面试官：新版本上线前，你怎么验证「行为一致」？

单元测试覆盖的是分支，脚手架压测覆盖的是容量，但有一类问题它们都测不出来：

- 新版本把某个字段的四舍五入从 `HALF_UP` 改成了 `HALF_EVEN`，上游没感知，报表对不上；
- 重构后某个边界条件返回了 200，但业务码从 `A0000` 变成了 `A0001`；
- 依赖升级导致序列化字段顺序变了，下游按字符串 hash 做幂等，全部判重失败。

这类「**同输入是否同输出**」的问题，最有效的验证手段是：**拿真实流量回放，对比新旧两个版本的响应**。

而最省事、对业务代码零侵入的采集/分发点，就是 **Nginx 的 `mirror` 模块**。这一篇讲清楚它的机制、配置、隔离设计和对比验证方法。

---

## 一、mirror 模块：一个「顺手复制一份」的子请求

`ngx_http_mirror_module` 从 nginx 1.13.4 开始内置（默认编译，不需要额外 module）。它做的事：

```
客户端请求 ──► nginx ──► 生产 upstream（正常返回，客户端拿到的是它的响应）
                   └──► 镜像 upstream（响应被丢弃）
```

核心指令只有两个：

| 指令 | 上下文 | 说明 |
|---|---|---|
| `mirror uri \| off` | http, server, location | 指定镜像子请求的内部 URI；`off` 关闭 |
| `mirror_request_body on \| off` | http, server, location | 是否把请求体转发给镜像；默认 `on`（1.13.4+） |

### 最小可用配置

```nginx
upstream prod   { server 10.0.1.10:8080; keepalive 64; }
upstream shadow { server 10.0.2.10:8080; keepalive 64; }

server {
    listen 80;

    location /api/ {
        mirror        /_mirror;
        mirror_request_body on;

        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header X-Request-Id $request_id;
        proxy_pass http://prod;
    }

    # 镜像入口：internal 禁止外部直接访问
    location = /_mirror {
        internal;

        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host              $host;
        proxy_set_header X-Request-Id      $request_id;
        proxy_set_header X-Shadow          "1";
        proxy_set_header X-Original-URI    $request_uri;

        # 关键：镜像链路必须短超时，且不复用主请求的超时预算
        proxy_connect_timeout 50ms;
        proxy_send_timeout    500ms;
        proxy_read_timeout    1s;

        proxy_pass http://shadow$request_uri;
    }
}
```

几个容易配错的点：

1. **`internal` 必须写**，否则外部可以直接打 `/_mirror` 制造影子流量。
2. **`proxy_pass http://shadow$request_uri` 里的变量会让 nginx 在运行时解析上游**——如果 `shadow` 是域名而不是 upstream 组，必须配 `resolver`，否则报 `no resolver defined to resolve`。这是 Day 70 那篇动态解析文章里同一个坑。
3. **`Connection ""` + `proxy_http_version 1.1`** 才能用上 upstream 的 `keepalive`，否则每条镜像请求都是一次新建连接，`TIME_WAIT` 会把源端口吃光。
4. **`X-Shadow: 1` 这类标记要显式加**。子请求不会自动继承父请求的所有 header 语义（尤其是你想让影子服务走不同分支时，必须自己打标）。

---

## 二、机制细节：主请求会不会被拖慢？

这是被问得最多的问题。答案是：**主请求的响应不受镜像子请求影响**，但镜像子请求**仍然是一条真实的上游调用**，会占用 worker 的连接与内存直到它结束。

由此推导出三条硬规则：

| 风险 | 机制 | 对策 |
|---|---|---|
| 影子服务慢 → worker 连接被长期占用 | 镜像子请求是异步的，响应被丢弃，但连接要等 | `proxy_read_timeout` 设到毫秒/秒级；影子 upstream 单独 `keepalive` |
| 影子服务挂 → 大量 502 日志淹没 | 镜像失败不影响主请求，但会打 error.log | 影子 upstream 加 `max_fails`/`fail_timeout`，日志单独分流 |
| 大 body → 临时文件写爆磁盘 | `mirror_request_body on` 时 body 需要缓冲（超过 `client_body_buffer_size` 落盘） | 限制 `client_max_body_size`；大文件上传接口直接 `mirror off` |

另一个细节：**mirror 不会被递归触发**。镜像子请求自身再命中带 `mirror` 的 location 时，nginx 不会无限套娃（子请求默认不参与 mirror 逻辑），但配置上仍建议用 `internal` + 独立 location 隔离，避免误配。

---

## 三、要不要按比例镜像？——采样与开关

生产流量全量镜像，影子集群要扛 100% 的容量，通常不现实。三种控制手段：

### 1. `split_clients` 按比例采样

```nginx
split_clients "${remote_addr}${http_user_agent}${request_uri}" $mirror_bucket {
    10%     "on";
    *       "off";
}
```

### 2. `map` 组合条件（只镜像 GET + 非上传 + 特定 URI）

```nginx
map "$request_method:$uri:$mirror_bucket" $mirror_uri {
    default                             "off";
    "~^GET:/api/(order|user)/.*:on$"    "/_mirror";
}

location /api/ {
    mirror        $mirror_uri;      # 变量为 off 时关闭镜像
    mirror_request_body off;        # 只镜像 GET，关掉 body 省一次缓冲
    proxy_pass http://prod;
}
```

> ⚠️ 注意 `mirror` 的官方 context 是 `http/server/location`，**放在 `if` 里在多数版本会报 `"mirror" directive is not allowed here`**。用 `map` 产出变量、把变量交给 `mirror` 指令，比在 `if` 里写要稳。

### 3. 只镜像「读请求」

写请求（POST/PUT/DELETE）镜像到影子库是**事故源头**：影子服务如果没做好隔离，一条 UI 点击就可能把订单写两遍。经验规范：

- **只镜像 GET/HEAD**；
- 必须镜像 POST 时，影子服务强制 `X-Shadow: 1` → 走影子库/影子 MQ/影子缓存，且**所有写操作改为「记录但不落库」**；
- 不要在主链路上做「影子确认」——镜像的语义就是「发了不管」。

---

## 四、流量回放的三条技术路线

| 方案 | 采集点 | 是否改业务 | 回放能力 | 适用 |
|---|---|---|---|---|
| **Nginx `mirror`** | 接入层 | 否（只改配置） | 实时复制，能采样/过滤 | 在线对比、灰度前验证 |
| **GoReplay / tcpcopy** | 网卡/流量层 | 否 | 支持录制、倍速回放、改写 | 大促前压测、离线回放 |
| **JVM 侧录制（sandbox-repeater）** | 方法入口 | 需要 agent | 支持子调用 mock、精确比对 | 单服务回归、依赖隔离 |
| **eBPF 采集** | 内核层 | 否 | 新，工具链不成熟 | 观测类场景 |

`mirror` 的定位很清晰：**它是最轻的「在线影子流量」方案**，优点是零侵入、配置即用；缺点是**它不做录制**——关掉 mirror，历史流量就没了。需要「保存下来明天再回放」的场景，还是要 GoReplay 这类工具。

---

## 五、Java 侧怎么接住影子流量

接入层只负责复制，**真正的隔离在应用里**。一个可落地的做法是「影子上下文 + 三不写」：

```java
@Component
public class ShadowFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse resp,
                                    FilterChain chain) throws ServletException, IOException {
        boolean shadow = "1".equals(req.getHeader("X-Shadow"));
        String requestId = req.getHeader("X-Request-Id");

        ShadowContext.set(new ShadowContext(shadow, requestId));
        try {
            chain.doFilter(req, resp);
        } finally {
            ShadowContext.clear();
        }
    }
}

public final class ShadowContext {
    private static final ThreadLocal<ShadowContext> HOLDER = new ThreadLocal<>();
    // 注意：异步/虚拟线程场景要用 TransmittableThreadLocal 或显式传递，
    // 否则 @Async / CompletableFuture 里会丢上下文
    public static boolean isShadow() {
        ShadowContext c = HOLDER.get();
        return c != null && c.shadow;
    }
}
```

配合三个「不写」：

```java
// 1. MQ：影子流量不发消息
if (!ShadowContext.isShadow()) {
    rocketMQTemplate.send(topic, message);
}

// 2. 缓存：影子只读，不写缓存（避免污染生产缓存）
if (!ShadowContext.isShadow()) {
    redisTemplate.opsForValue().set(key, value, ttl);
}

// 3. DB：数据源路由到影子库（推荐用 AbstractRoutingDataSource）
```

数据源路由示例：

```java
public class ShadowRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return ShadowContext.isShadow() ? "shadow" : "prod";
    }
}
```

> 关键点：**影子流量必须有自己的连接池上限**。否则影子服务一旦被放大流量打满连接池，会反向拖慢生产库（同库不同表也不行，连接是共享的）。给影子数据源单独配一个小池子（比如 `maximumPoolSize=10`），并在入口做限流。

---

## 六、对比验证：怎么判断「一致」

回放不是目的，**diff 才是**。工程上最容易失败的地方是「直接字符串比对」——时间戳、`requestId`、`traceId`、`serverTime`、字段顺序、浮点精度，每一项都能制造 100% 的假差异。

### 6.1 归一化后再比

```java
public final class ResponseNormalizer {

    private static final Set<String> IGNORED = Set.of(
        "timestamp", "serverTime", "requestId", "traceId", "costMs", "hostName");

    public static JsonNode normalize(JsonNode raw) {
        ObjectNode copy = raw.deepCopy();
        IGNORED.forEach(copy::remove);
        return canonicalize(copy); // key 排序、数字统一为 BigDecimal、null 归一
    }

    private static JsonNode canonicalize(JsonNode node) {
        if (node.isObject()) {
            ObjectNode sorted = JsonNodeFactory.instance.objectNode();
            List<String> names = new ArrayList<>();
            node.fieldNames().forEachRemaining(names::add);
            Collections.sort(names);
            for (String n : names) {
                sorted.set(n, canonicalize(node.get(n)));
            }
            return sorted;
        }
        if (node.isArray()) {
            ArrayNode arr = JsonNodeFactory.instance.arrayNode();
            node.forEach(e -> arr.add(canonicalize(e)));
            return arr;
        }
        if (node.isNumber()) {
            return JsonNodeFactory.instance.numberNode(node.decimalValue().stripTrailingZeros());
        }
        return node;
    }
}
```

### 6.2 分级判定，而不是「有差异就报警」

| 级别 | 判据 | 处置 |
|---|---|---|
| P0 | HTTP 状态码不同 / 业务码不同 / 关键金额字段不同 | 直接阻断发布 |
| P1 | 数组顺序不同（非排序语义）/ 多字段 / 少字段 | 人工确认后决定 |
| P2 | 仅有被忽略字段 / 浮点尾差 | 记录不告警 |

### 6.3 用「同 requestId 配对」

nginx 用 `$request_id` 生成 32 位十六进制，主请求和镜像子请求**共享同一个** `$request_id`，我们在两边都透传它，影子服务把响应体 + 状态码 + 耗时写到 Kafka/ES，离线用 `requestId` 做 join：

```sql
-- 简化示意（ES/Lucene 语法）
SELECT a.requestId, a.status, b.status, a.body, b.body
FROM responses a JOIN responses b USING (requestId)
WHERE a.env = 'prod' AND b.env = 'shadow'
  AND a.status <> b.status;
```

### 6.4 通过率门禁

把「一致率」做成发布门禁：

- 采样 10000 条有效请求，**一致率 ≥ 99.5%** 才允许进入灰度；
- 差异中 P0 比例 **必须为 0**；
- 差异样本自动聚合成「差异 Top 10 接口 + 字段」，作为发布评审材料。

---

## 七、五个高频坑

1. **`mirror_request_body off` 之后影子服务读不到 body，却返回 200**
   影子服务如果对空 body 不校验，会静默走默认分支，diff 全部「一致」——这是最危险的假通过。影子侧要断言 `Content-Length`/body 非空。

2. **镜像了带 `Authorization` 的请求，影子服务记了明文日志**
   要么在镜像 location 里 `proxy_set_header Authorization "";`，要么影子侧日志脱敏。

3. **影子 upstream 用了 `proxy_next_upstream`，写请求被重试两次**
   写请求不要开重试，或在镜像 location 显式 `proxy_next_upstream off;`。

4. **只对比 HTTP 200，不对比慢请求**
   超时（504）与降级响应往往才是差异高发区。要按状态码分桶看一致率。

5. **把 mirror 当压测用**
   mirror 复制的是「真实流量」，无法放大 QPS；要压测请用 GoReplay 倍速或独立压测平台，别把生产流量当压力源。

---

## 八、面试追问

**Q1：mirror 和 `proxy_pass` 到两个 upstream 有什么区别？**
`proxy_pass` 只能有一个主上游，且主请求的响应取决于它；mirror 是**异步子请求**，主请求的响应完全来自主上游，镜像响应被丢弃、失败也不影响客户端。另外 mirror 支持 `mirror_request_body` 控制 body 复制，粒度更细。

**Q2：mirror 会不会导致「主请求阻塞等待」？**
不会等响应用，但子请求本身占用连接和内存（尤其在影子服务慢的时候）。所以镜像链路的超时必须单独设短，且影子 upstream 建议限制 `max_conns`。

**Q3：怎么做「影子流量的数据隔离」？**
三个层次：接入层打标（`X-Shadow`）、应用层路由（`AbstractRoutingDataSource` + MQ/缓存开关）、存储层物理隔离（影子库/影子表/影子索引）。最忌讳的是「同库不同表」——共享连接池与磁盘，影子流量大时照样把生产拖下水。

**Q4：为什么不直接在 Java 里写个 Filter 复制请求？**
能做，但要在业务进程内发起二次 HTTP 调用，占用业务线程/连接池，还会和主链路的超时预算打架；而且每个服务都要改一遍。放在接入层做，**改一处、全链路受益**，也更容易做采样、限流和灰度开关。

---

## 九、小结

- `mirror` 模块 = **子请求 + 响应丢弃 + 主请求不受影响**，两个指令（`mirror`、`mirror_request_body`）搞定；
- 生产上要配三件事：**采样（split_clients/map）、短超时、独立 upstream 连接池**；
- 隔离靠「**打标 + 三不写 + 独立池**」，绝不能只靠「镜像了就说影子」；
- 回放的价值在 **归一化 diff + 分级判定 + 一致率门禁**，不是为了看日志。
- 记住它的边界：**mirror 不录制、不放大**；要离线回放和倍速压测，用 GoReplay/录制回放工具。
