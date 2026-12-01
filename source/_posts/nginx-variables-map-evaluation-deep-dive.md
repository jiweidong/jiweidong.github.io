---
title: 【Nginx 实战】变量体系与 map 求值时机深度解析：为什么你的灰度规则会在凌晨三点失效
date: 2026-12-01 08:00:00
tags:
  - Nginx
  - 中间件
  - 灰度发布
  - 性能优化
categories:
  - 中间件
author: 东哥
---

# 【Nginx 实战】变量体系与 map 求值时机深度解析

## 前言

Nginx 的配置看起来像一门"声明式小语言"，很多人写了几年 `proxy_pass`、`map`、`if`，却始终没搞清一件事：**变量到底在什么时候被求值。**

这个问题不搞清楚，就会遇到这些"玄学"故障：

- 灰度 `map` 明明写了 `default 0`，凌晨却把 100% 流量切到了新版本；
- `access_log` 里记的 `$http_x_forwarded_for` 是客户端伪造的 IP，风控封错人；
- `proxy_pass` 里加了变量，Nginx 重启后所有上游 502，报 `no resolver defined to resolve xxx`；
- `if` 里 `set $flag 1`，到了 `proxy_pass` 那一行 `$flag` 还是空；
- 日志里 `$upstream_response_time` 是 `-`，误判成"上游没响应"，其实是请求根本没走 upstream。

这些都不是 Nginx 的 bug，而是**变量的求值模型**没掌握。本文把变量来源、`map` 的匹配与求值、`set`/`if` 的上下文、日志阶段快照、以及 Java 侧如何配合，一次讲透。

---

## 一、核心认知：变量不是"值"，是"求值表达式"

Nginx 的变量（`$uri`、`$arg_x`、`$http_user_agent`、自定义 `$my_flag`）本质上是一个**带 getter 的惰性表达式**，只有在被引用的那一刻才会计算。

```nginx
map $http_user_agent $is_bot {
    default        0;
    ~*(bot|spider) 1;
}

server {
    listen 80;
    # 这里只是"注册"了引用关系，还没算
    set $trace "${is_bot}-${request_id}";
    add_header X-Trace $trace;
}
```

三个关键推论：

1. **没被引用 = 不计算**。`map` 写了 200 条正则，如果这个变量在该请求链路里从未被引用，一条都不会匹配，零成本。
2. **引用位置决定"当时能看到什么"**。`$upstream_response_time` 在 `rewrite` 阶段一定是空的，因为上游还没被访问。
3. **一个请求内不保证只算一次**。部分变量（尤其是带 `volatile` 标记或上游相关变量）每次访问都会重算。

这就解释了一个经典现象：同一个变量在 `log_format` 和 `add_header` 里值不一样——它们处于不同的阶段。

### 阶段速查（简化）

| 阶段 | 典型指令 | 变量可见性 |
|---|---|---|
| post-read | `set_real_ip_from`、`real_ip_header` | 仅连接级信息 |
| server-rewrite | `server` 块内 `set`、`if` | `$host`、`$uri` 初值可用 |
| find-config | `location` 匹配 | — |
| rewrite | `rewrite`、`if`、`set` | `$args` 可改，`$uri` 可改 |
| preaccess | `limit_req`、`limit_conn`、`satisfy` | 限流键在此求值 |
| access | `allow/deny`、`auth_request` | 子请求在此发起 |
| content | `proxy_pass`、`return`、`root` | 上游变量此时才有值 |
| log | `log_format`、`add_header`（部分） | 全链路结果可见 |

**记住一句话：越靠后的阶段，能看到的变量越完整；越靠前的阶段，看到的是"半成品"。**

---

## 二、变量的四个来源，语义完全不同

### 1. 内置静态变量

`$host`、`$remote_addr`、`$server_port`、`$scheme`、`$request_method`：连接建立或请求行解析后就有值，基本不变。

### 2. 内置动态变量（惰性 + 可能重算）

`$arg_name`（查询串）、`$http_xxx`（请求头）、`$cookie_xxx`、`$sent_http_xxx`（响应头）都是**按需解析**的。

⚠️ 三个最容易被误用的：

| 变量 | 含义 | 坑 |
|---|---|---|
| `$uri` | 当前**内部** URI，会随 `rewrite` 变化 | 不是原始请求地址 |
| `$request_uri` | 原始请求行里的 URI，**含查询串且永不改变** | 拿它做缓存 key 会因参数顺序不同而穿透 |
| `$document_uri` | `$uri` 的别名 | 同上 |
| `$args` | 查询串，**可被 `set $args` 改写** | 改写后 `$request_uri` 不变，两者不一致 |
| `$is_args` | 有参数时为 `?`，否则空 | 拼 URL 时必须用，否则出现 `??` |

正确拼 URL 的写法：

```nginx
proxy_pass http://backend/api$uri$is_args$args;
```

### 3. `set` 定义的变量

```nginx
set $flag "";
if ($http_x_env = "gray") {
    set $flag "gray";
}
```

`set` 属于 **rewrite 模块**，只在 rewrite 阶段执行。它的变量在请求内存池里分配，生命周期到请求结束。

**关键陷阱：`if` 里的 `set` 是否执行，取决于 `if` 所在的上下文和条件类型。** `if` 在 Nginx 里是"rewrite 阶段的配置块"，不是通用控制流。它有三个已知的诡异行为：

- `if` 内部不能再嵌套 `if`；
- `if` 里 `proxy_pass` 会继承外层 location 的部分配置，但 `try_files` 之类不生效；
- `if` 条件里的变量如果在更晚阶段才有值（如 `$upstream_status`），永远为假。

所以业界才有那句 "if is evil"——**能用 `map` 表达的，绝不用 `if`。**

### 4. `map` 定义的变量

`map` 是纯粹的值映射表，**在变量被引用的那一刻求值**，且同一个请求内结果会缓存（除非源变量是 `volatile`）。

```nginx
map $http_x_gray_tag $backend_pool {
    default        "prod";
    "v2"           "canary";
    "internal"     "canary";
}
```

---

## 三、`map` 的匹配顺序：不是"从上到下"

这是灰度事故的第一大来源。`map` 的匹配优先级是：

1. **精确字符串匹配**（哈希表，O(1)）
2. **最长前缀匹配**（`hostnames` 模式下按域名标签）
3. **正则匹配**（`~` 区分大小写、`~*` 不区分，**按配置顺序，第一个命中即返回**）
4. **`default`**

也就是说，**字符串精确匹配永远优先于正则，哪怕正则写在前面**。

```nginx
map $http_user_agent $device {
    ~*iphone     "ios";      # 正则写在前面
    "iPhone"     "ios-exact"; # 精确匹配仍优先命中这个
    default      "other";
}
```

还有一个隐藏细节：`map` 的结果如果以 `~` 开头会被当作正则结果吗？不会——**结果值不做二次解析**，但 `map` 的**源变量名**支持 `$1`~`$9` 捕获组引用，需要配合 `hostnames` 或正则捕获。

### 灰度场景的正确写法

```nginx
# 1) 按请求头灰度：必须显式兜底
map $http_x_gray $pool {
    default  "prod";
    "1"      "canary";
    "true"   "canary";
}

# 2) 按比例灰度：用 split_clients，不要自己写 random
split_clients "${remote_addr}${http_user_agent}" $bucket {
    5%   "canary";
    *    "prod";
}

# 3) 组合条件：map 不能表达"与"，用两级 map（第二级源变量是第一级结果）
map $pool $final_pool {
    default  $pool;
    "canary" $canary_pool_name;
}
```

关于 `split_clients`：它的哈希输入**必须包含稳定因子**。只用 `$remote_addr` 会导致同一 NAT 出口的用户全部落到同一桶；只用 `$request_id` 会导致同一用户每次请求都在两个版本间跳。

### `map` 的性能注意点

- 每条正则都是一次 PCRE 匹配，20 条以内无所谓，200 条以上且放在热路径（每个请求都引用）要重新设计；
- `map` 结果在请求内缓存，但**如果源变量是 `volatile`（如 `$upstream_addr`），每次引用都会重算**；
- `map` 不要做"业务计算"（拼 JSON、算哈希），它不是脚本语言，用 `njs` 或 OpenResty 更合适。

---

## 四、`proxy_pass` 里的变量：DNS 解析的分水岭

这是最贵的一课：**`proxy_pass` 里一旦出现变量，Nginx 就从"启动时解析并缓存 IP"变成"运行时解析域名"。**

```nginx
# A. 静态写法：启动时解析一次，永不变化（上游扩容后需要 reload）
proxy_pass http://backend-svc:8080;

# B. 变量写法：每次请求（受 valid 影响）走 resolver 解析
resolver 10.96.0.10 valid=10s ipv6=off;
set $up "backend-svc";
proxy_pass http://$up:8080;
```

写法 B 的三个必备条件：

1. 必须显式配置 `resolver`，否则报 `no resolver defined to resolve backend-svc`，请求 502；
2. 变量化后**不再继承 `upstream` 块的负载均衡、健康检查、`keepalive` 连接池**——它退化成一个"单地址转发"，这往往才是性能下降的真凶；
3. 解析失败时的行为是 502，不是 504，容易误判成"后端挂了"。

**结论：只有在"上游地址需要动态变化"（多集群路由、按租户转发）时才用变量形式，并且必须自己实现失败重试与连接复用（`proxy_http_version 1.1` + `proxy_set_header Connection ""` 只能复用 keepalive 到同一个解析结果）。**

---

## 五、日志阶段的变量：为什么 `$upstream_response_time` 是 `-`

`log_format` 在 log 阶段求值，此时上游交互已结束，理论上 `$upstream_response_time` 应该有值。出现 `-` 只有三种情况：

1. 请求**没有走 upstream**（命中 `return`、静态文件、本地 `error_page`）；
2. 请求在 `access` 阶段就被拒绝（`deny`、`auth_request` 401），从未发起上游连接；
3. 使用了 `proxy_cache` 且**缓存命中**——此时没有上游交互。

同理，`$upstream_addr` 为 `-`、`$upstream_status` 为空都是这个原因。

一个实用的结构化日志模板：

```nginx
log_format main escape=json
  '{"ts":"$time_iso8601","rid":"$request_id",'
  '"cip":"$remote_addr","xff":"$http_x_forwarded_for",'
  '"m":"$request_method","u":"$request_uri","s":"$status",'
  '"rt":$request_time,"urt":"$upstream_response_time",'
  '"ua":"$http_user_agent","up":"$upstream_addr",'
  '"cache":"$upstream_cache_status","pool":"$final_pool"}';
```

注意 `$request_time` 是 `$msec` 级别的浮点（毫秒精度），`$upstream_response_time` 可能是逗号分隔的多个值（重试过多个上游），**采集端必须按字符串处理，不能直接转数字**。

还有一条血泪经验：**`$http_x_forwarded_for` 是客户端可伪造的**。要拿真实 IP，必须在最外层入口用 `real_ip` 模块重写 `$remote_addr`：

```nginx
set_real_ip_from 10.0.0.0/8;
set_real_ip_from 172.16.0.0/12;
real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

`real_ip_recursive on` 的含义是：从右往左跳过可信代理，取第一个不可信地址。**不开它，取的是最右一个（可能是内网代理 IP）；开错信任网段，取的是最左一个（客户端随便填）。**

---

## 六、一个真实事故复盘

某次灰度，配置如下：

```nginx
map $http_x_gray $pool {
    default "prod";
    "1"     "canary";
}

upstream canary { server 10.0.1.11:8080; }
upstream prod   { server 10.0.2.11:8080; }

location /api/ {
    set $pool "prod";                 # ← 致命一行
    proxy_pass http://$pool;
}
```

问题出在 `set $pool "prod"`：`set` 在 rewrite 阶段无条件执行，**把 `map` 的结果覆盖了**（`set` 优先级高于 `map` 初始值，因为 `map` 是惰性求值，而 `set` 是立即赋值）。

结果：灰度逻辑完全失效，所有流量走 prod。但更糟的是，`proxy_pass` 用了变量，`upstream` 块的 keepalive 与健康检查全部失效，连接数暴涨，凌晨触发 `worker_connections` 耗尽。

修复：

```nginx
location /api/ {
    # 不写 set，直接用 map 结果
    proxy_pass http://$pool;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
}
```

并补了一条配置检查规则：**CI 里 grep `set $` 后面紧跟 `proxy_pass http://$` 的组合，直接拒绝合入。**

---

## 七、把变量当成"接口"来设计

给团队定三条规范，能挡掉 80% 的变量类事故：

1. **一个变量只有一个写入点**。`map` 和 `set` 不要同时写同一个变量；确实需要覆盖时，变量名加后缀区分（`$pool_base` → `$pool_final`）。
2. **热路径变量必须能在 `map` 里静态推导**。凡是需要读 Redis、调接口、算哈希的，用 `auth_request` 或 OpenResty，不要塞进 `map`。
3. **日志字段先验证再上线**。新增 `log_format` 字段，先在 1% 流量上跑一天，确认非空率 > 99%，再全量。`$upstream_*` 类字段尤其要验证"是否走了 upstream"。

---

## 八、面试追问

**Q1：`$uri` 和 `$request_uri` 有什么区别？**
`$request_uri` 是请求行原始值，含查询串，经过 `rewrite` 也不变；`$uri` 是当前内部 URI，会被 `rewrite`、`try_files`、内部跳转改变，且已做 URL decode。做缓存 key 要用 `$uri` + 规范化后的 `$args`；做审计日志要用 `$request_uri`。

**Q2：`map` 里正则和字符串同时存在，谁优先？**
字符串精确匹配优先，其次最长前缀，最后才是按配置顺序的正则，最后 `default`。很多人以为"从上往下"，这是灰度配置写错的头号原因。

**Q3：为什么 `proxy_pass` 加了变量之后性能下降？**
因为变量化后不再使用 `upstream` 块的连接池、健康检查与负载均衡，每次请求都要走 `resolver`，且大概率新建连接。TCP 握手 + TLS（如果回源是 HTTPS）成本直接翻倍。

**Q4：`if` 为什么被称为 evil？**
因为 `if` 是 rewrite 模块的一部分，不是通用分支：内部不能嵌套、部分指令在其中行为不一致、条件依赖的变量可能尚未求值。能用 `map` + `try_files` + `error_page` 表达的，都不要用 `if`。

**Q5：如何在 Nginx 层做 A/B 测试且保证同一用户粘性？**
用 `split_clients`，哈希输入取"用户稳定标识"（登录 uid 或 cookie），不要用 `$remote_addr`（NAT 会聚集）或 `$request_id`（每次不同）。比例变更会重新洗牌，所以要把比例变更与实验周期绑定，不能中途调。

---

## 总结

- 变量是**惰性求值表达式**，引用位置决定它能取到什么值；越早的阶段看到的是半成品。
- `map` 的匹配顺序是 **精确 > 最长前缀 > 正则（配置顺序）> default**，不是从上到下。
- `set` 属于 rewrite 阶段，会覆盖 `map` 的结果，**同一变量只允许一个写入点**。
- `proxy_pass` 里出现变量 = 放弃 upstream 的连接池与健康检查 + 必须配 `resolver`，只在真正需要动态地址时使用。
- 日志里的 `-` 不是"没数据"，而是"这条链路没走到那一步"，排查时要先判断请求是否真的访问了上游。

配置语言也是语言，变量也有作用域和求值时机。把它当接口设计，而不是当字符串拼接，事故率会下降一个数量级。
