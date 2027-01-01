---
title: 【Nginx 实战】响应体重写 sub_filter 深度实战：替换语义、缓冲陷阱与 CSP nonce 落地
date: 2027-01-01 08:00:00
tags:
  - Nginx
  - 实战
  - 安全
  - Java
categories:
  - Nginx
author: 东哥
---

# 【Nginx 实战】响应体重写 sub_filter 深度实战

## 前言

有些需求，绕一圈还是会回到网关层：

- 全站 HTML 注入 CSP nonce，但又不想改 5 个前端工程的构建；
- 老页面里硬编码了 `http://cdn.old.com`，要统一切到 `https://cdn.new.com`；
- 要在 `<head>` 里插一段灰度探针脚本，只有 1% 的流量带；
- 要去掉某个已下线的第三方统计脚本。

这些都属于"**改响应体**"。Nginx 自带的 `ngx_http_sub_module` 就是干这个的 —— 它足够简单，也足够多坑：上游一开 gzip 就失效、流式响应被拖慢、`Content-Length` 对不上、替换串里的 `$` 被当变量、缓存头变了却没人发现。

这篇把 `sub_filter` 的语义、过滤器链位置、缓冲行为、性能与替代方案讲清楚，最后给一个能直接抄的 CSP nonce 落地配置。

> 分工说明：`nginx-proxy-buffering-streaming-response-deep-practice.md` 讲的是 `proxy_buffering` 对**流式透传**的影响；本篇讲的是**响应体被改写**这件事本身的语义与代价。两者会在"为什么 SSE 不能用 sub_filter"这一点上交汇。

## 一、能力清单：它能做什么，不能做什么

| 能力 | 支持 | 说明 |
|---|---|---|
| 字符串替换 | ✅ | 大小写不敏感的字面量匹配 |
| 正则替换 | ❌ | 要正则请用 njs / OpenResty / 应用层 |
| 替换响应头 | ❌ | 用 `headers-more` 模块或 `add_header` |
| 替换响应状态码 | ❌ | 用 `proxy_intercept_errors` + `error_page` |
| 改 `Content-Length` | ✅ 自动 | 长度变化时改为 chunked |
| 处理上游 gzip | ❌ | 必须先让上游别压缩，或编译 gunzip 模块 |
| 只替换第一处 / 全部 | ✅ | `sub_filter_once on|off` |
| 按 MIME 类型启用 | ✅ | `sub_filter_types` |
| 替换串带变量 | ✅ | 如 `$request_id`，注意 `$` 转义问题 |
| 流式（SSE）安全 | ⚠️ | 不建议，见第五节 |

模块默认编译进主线包（`--without-http_sub_module` 才去掉），所以绝大多数环境 `nginx -V` 里能看到它。

## 二、四个指令，每个都有坑

### 2.1 `sub_filter`

```nginx
sub_filter 'http://cdn.old.com' 'https://cdn.new.com';
sub_filter '</head>' '<script src="/probe.js"></script></head>';
```

- 匹配**大小写不敏感**（内部做了 lowercase 比较），但替换串按你写的原样输出；
- 支持变量：`sub_filter '__NONCE__' $request_id;`
- 上下文：`http`、`server`、`location`；
- 同一个 location 里可以写多条，但**不要指望链式替换**（A→B，B 再被 C 替掉）：模块在一次扫描里按配置顺序匹配，结果具有实现相关性，需要链式逻辑就用 njs。

### 2.2 `sub_filter_types`

```nginx
sub_filter_types text/html text/css application/javascript;
```

默认只有 `text/html`。**这是最常见的"配了没效果"原因**：你想替换的是 JS 里的接口域名，但响应 `Content-Type` 是 `application/javascript`，规则根本没跑到。`text/html` 始终包含在默认集合里，不需要重复写（写了也无害）。

反过来，别图省事写 `sub_filter_types *;` —— JSON、图片、字体都会被当作文本扫一遍，既浪费 CPU，又可能破坏二进制。

### 2.3 `sub_filter_once`

默认 `on`：**只替换第一处**。

- 替换 `</head>`：一处就够，`on` 合适；
- 替换 CDN 域名：页面上可能有几十处，必须 `off`。

踩坑现场通常是"本地测的时候只有一个链接，上线发现有 20 个，只改了第一个"。

### 2.4 `sub_filter_last_modified`

默认 `off`。含义是：**响应体被改了，所以 `Last-Modified` 不再可信，nginx 会把它去掉**。

```nginx
sub_filter_last_modified on;   # 保留上游的 Last-Modified
```

什么时候该开？当你想让 CDN / 浏览器继续用上游的缓存校验信息时。什么时候不能开？当改写是**按请求变化**的（比如注入 per-request nonce），此时同一个 URL 对不同请求返回不同内容，却带着同一个 `Last-Modified`，缓存就会串味。

同样的道理适用于 `ETag`：nginx 不会自动帮你重算 ETag，**建议显式处理**：

```nginx
proxy_hide_header ETag;
```

或者在 `add_header` 里按需重新生成弱 ETag。别让"内容变了、校验头没变"这种脏事留在生产里。

## 三、过滤器链：sub_filter 站在哪一层

Nginx 的输出是**过滤器链**：上游返回的 buffer 从下往上依次经过 header filter、body filter。`sub_filter` 是一个 body filter，位置大致在：

```
上游 / 静态文件
   ↓
proxy 模块（缓冲 / 非缓冲）
   ↓
sub_filter（改写）   ← 需要看得到完整匹配片段
   ↓
gzip / gunzip（压缩）
   ↓
writev 发包
```

三条推论：

**① 上游 gzip 会让 sub_filter 完全失效。** 上游如果返回的是 gzip 二进制，sub_filter 扫到的是压缩字节，什么也匹配不到。而开源 Nginx 默认**不会**替上游解压（`ngx_http_gunzip_module` 需要显式编译，且在部分发行版没进包）。所以标准做法是：

```nginx
proxy_set_header Accept-Encoding "";   # 告诉上游：别压缩，我要改
```

**② 客户端 gzip 不受影响。** 改写发生在压缩之前，客户端拿到的仍然是 gzip 响应。顺序对了，两边都满意。

**③ 跨 buffer 匹配需要"留尾巴"。** 如果你的 `</head>` 恰好被上游分两次 flush 到两个 buffer 里，sub_filter 必须保留第一个 buffer 末尾的部分字节，等下一个 buffer 到来再比较。这就是它不能纯透传的原因。

## 四、缓冲、流式与 SSE：为什么"边生成边推"不能用它

理解了"留尾巴"，就能理解流式场景的坑：

- 上游每 50ms flush 一小段 chunk；
- sub_filter 为了判断"这段末尾是不是某个匹配串的前缀"，必须**按住这几十个字节**；
- 客户端于是收不到这段尾部字节，SSE 事件被切断、JSON 流式解析卡住、`data:` 不完整。

更糟的是，如果你的匹配串压根不会出现在 SSE 里，那行为取决于 chunk 边界 —— **时好时坏，最难排查**。

所以：

> 对 `text/event-stream`、NDJSON 流式、gRPC-web、文件下载，**不要挂 sub_filter**。

真要做流式改写，用 njs（`body_filter` 里可以自己控制 buffer 与 flush），或者回应用层（Java 侧 `ServerHttpResponse` 的 `writeWith` 包装）。`nginx-proxy-buffering-streaming-response-deep-practice.md` 里讲的那些"`proxy_buffering off` 才能流式"的结论，和这里是同一个约束的两面。

## 五、五个高频坑

**坑 1：替换串里有 `$`。**
Nginx 配置里的字符串会做变量插值，替换成 jQuery 代码 `$(document).ready(...)` 时会被当成变量解析，轻则输出错乱，重则 `nginx -t` 报 "unknown variable"。
规避方式：把脚本片段放进静态文件 / 用 njs 生成；确实必须在配置里出现 `$` 时，把它放进 `map` 的结果里再引用（`map` 的 `default` 值同样会插值，需按社区惯用写法处理），并务必 `nginx -t` + 实测。

**坑 2：替换串把 HTML 结构改坏。**
`sub_filter '</head>'` 匹配到 `</header>` 吗？不会 —— 但 `sub_filter_once on` 时若页面里先出现了字符串 `'</head>'`（例如注释、脚本里的字符串），就会在那儿断掉，页面直接破版。**规则越短，误伤概率越高**。优先匹配足够独特的片段（带上 `</head>\n` 或前端埋的占位符）。

**坑 3：`Content-Type` 带参数。**
响应是 `text/html;charset=utf-8`，匹配是前缀匹配，没问题；但如果响应头是 `application/xhtml+xml`，需要单独加进 `sub_filter_types`。

**坑 4：`if` 里写 sub_filter。**
`sub_filter` 在 `if` 块里属于"配置合并"的灰色地带，行为不可靠。要按条件启用，用 `map` 生成变量当作替换串（不想要差异时替换成自身），或者拆 location。

**坑 5：改完之后 CDN / 浏览器缓存打架。**
只在网关改写、没动 `Last-Modified` / `ETag`，CDN 上旧副本会继续命中；如果你把 `sub_filter` 用在灰度（只给 1% 流量注入探针），那几乎必然导致 CDN 缓存串味。灰度类改写应该走"独立的 location / 独立域名"，而不是在同一个缓存键下做按比例注入。

## 六、性能：线性、廉价，但不是免费

`sub_filter` 的匹配算法是"对每个规则做一次流式子串匹配"，复杂度大致与 `响应体积 × 规则条数` 线性相关。经验判断：

- 单条规则、100KB HTML：开销在毫秒以下，可以忽略；
- 20 条规则 + 1MB 响应 + 高 QPS：会开始出现在 CPU profile 里，和 SSL、gzip 一起成为网关热点；
- 响应越大、规则越多，内存峰值越高（需要保留的尾部与拷贝的 buffer）。

优化顺序：

1. **能上游改就别在网关改**（前端构建时的占位符替换是最便宜的）；
2. 规则合并，只留必要字段；
3. 缩小 scope：`sub_filter_types` 精确到具体类型，`sub_filter_once on` 尽量保留；
4. 用 `map` 提前算好"到底要不要改"，避免每次请求重复判断。

另外注意：`sub_filter` 是 **每个响应** 执行的，有缓存命中的响应也会走（缓存的是上游原始体，改写在下游）。所以网关上加一条全局 `sub_filter`，等于给所有 HTML 请求加固定 CPU 成本 —— 这就是为什么大促前做容量评估时它值得单独记一笔。

## 七、实战：CSP nonce 注入（可抄）

目标：把 CSP 从 `'unsafe-inline'` 收紧到 nonce，且不改前端构建。做法是让页面里预留占位符（模板里加一次即可，比重写所有 `<script>` 简单得多）：

```html
<!-- 上游渲染的 HTML：所有 script 标签写 nonce="__CSP_NONCE__" -->
<script nonce="__CSP_NONCE__" src="/app.js"></script>
```

Nginx 侧：

```nginx
server {
    listen 443 ssl;
    server_name www.example.com;

    # 1) 关掉上游压缩，否则匹配不到
    proxy_set_header Accept-Encoding "";

    # 2) 同一请求内 nonce 必须一致：$request_id 每个请求唯一
    sub_filter_once off;
    sub_filter_types text/html;
    sub_filter '__CSP_NONCE__' $request_id;

    # 3) 响应头用同一个变量
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'nonce-$request_id'; object-src 'none'; base-uri 'self'" always;

    # 4) 缓存一致性：按请求变化的内容不要带校验头
    proxy_hide_header ETag;
    sub_filter_last_modified off;

    location / {
        proxy_pass http://app_backend;
    }
}
```

几个要点：

- `$request_id` 是 Nginx 内置变量（16 字节随机数的十六进制串），**每个请求唯一**，正好当 nonce 用，不用自己造；
- nonce 必须是"每个响应都不同"，所以这条改写**天然不可缓存**（CDN 层要么 bypass，要么把 HTML 的 TTL 设为 0）；
- `always` 保证 4xx/5xx 也带 CSP 头；
- 页面里的 `__CSP_NONCE__` 占位符由上游模板统一输出 —— 这一步是"改上游一次"，比在 Nginx 里做正则注入稳得多。

如果确实需要"给所有 `<script>` 动态加 nonce"（不能改上游），`sub_filter` 做不到（无法属性替换），得上 njs：

```nginx
js_import main from conf.d/nonce.js;
js_set $nonce main.genNonce;

location / {
    js_body_filter main.addNonce;
    proxy_pass http://app_backend;
}
```

`js_body_filter` 里你可以拿到 chunk、做正则、控制 flush —— 代价是引入了一层 njs 引擎（QPS 高时注意 `js_shared_dict` 与 worker 级 CPU）。

## 八、替代方案对比

| 方案 | 能力 | 性能 | 维护成本 | 适合 |
|---|---|---|---|---|
| `sub_filter` | 字面量替换 | 极低 | 低 | 域名替换、占位符注入、简单标签改写 |
| `njs` / `js_body_filter` | 正则、状态机 | 中 | 中 | 属性注入、条件改写、复杂链路 |
| OpenResty Lua | 全功能 | 中高 | 中 | 已有 OpenResty 栈 |
| Spring Cloud Gateway 过滤器 | 全功能 + 可观测 | 中 | 中 | 改写逻辑要跟业务配置联动 |
| Servlet `Filter` + ContentCachingResponseWrapper | 全功能 | 中 | 低 | 单体应用、需要读 session / DB |
| 前端构建时替换 | 最精确 | 零 | 低 | 能改前端工程时优先 |

一条经验：**改写的逻辑离业务越近越好，离流量越近越要克制**。网关层改写是"最后的兜底"，不是首选实现方式。

## 九、验证清单

```bash
# 1) 看响应是否被改、是否变成 chunked（长度变了必然 chunked）
curl -sI -H 'Accept-Encoding: gzip' https://www.example.com/ | grep -i 'content-\|transfer-encoding'

# 2) 确认上游没压缩（对比直连上游）
curl -s -H 'Accept-Encoding: gzip' http://backend:8080/ | file -

# 3) 看规则到底跑没跑（生产慎开，日志量大）
# 配置里临时加：error_log /var/log/nginx/sub_debug.log debug;
grep -i 'sub' /var/log/nginx/sub_debug.log | head

# 4) 端到端校验（HTML 结构没坏 + 替换串出现次数符合预期）
curl -s https://www.example.com/ | grep -c '__CSP_NONCE__'   # 应为 0
curl -s https://www.example.com/ | grep -o 'nonce="[^"]*"' | sort -u | wc -l  # 应为 1
```

第 4 步里"nonce 去重后应为 1"是最容易被忽略的验收：如果一个页面里出现了两个不同的 nonce，说明某条路径（缓存、静态文件、另一个 location）没被同一套规则覆盖，CSP 会在浏览器里直接报错。

## 十、面试追问

**Q1：为什么上游开了 gzip，sub_filter 就不生效？**
因为 body filter 拿到的已经是压缩后的字节流，字面量匹配无从谈起。开源 Nginx 不会自动解压上游响应，常规做法是 `proxy_set_header Accept-Encoding ""` 让上游别压；客户端侧压缩由 Nginx 的 gzip 模块在改写之后做。

**Q2：`proxy_buffering off` 能不能让 sub_filter 在流式下工作？**
能跑，但不安全。sub_filter 需要跨 buffer 保留尾部字节做匹配，关闭缓冲只会让 chunk 边界更碎，反而更容易出现"半个事件被按住"的情况。且 SSE 的 `data:` 完整性要求高，建议彻底放弃在流式响应上做改写。

**Q3：为什么默认把 `Last-Modified` 去掉？**
内容变了，时间戳不再代表内容版本。去掉是为了避免 CDN / 代理继续用旧副本做条件校验。要保留就显式 `sub_filter_last_modified on`，但要自己确保改写不按请求变化，否则缓存串味。

**Q4：CSP nonce 为什么不能用固定的字符串？**
nonce 的语义是"这个响应里我明确信任的这段脚本"，固定值等于允许注入者复用同一值，安全模型失效。必须每响应唯一，且不可被响应缓存复用，所以带 nonce 的 HTML 不能进共享缓存。

**Q5：同一个 location 写多条 sub_filter，能实现链式替换吗？**
不要依赖。模块在一次扫描里按配置顺序匹配，A→B 之后 B 是否还会被后续规则命中，属于实现细节。需要链式逻辑（比如先替换协议再替换域名）时，用 njs 写清楚步骤。

## 小结

`sub_filter` 是个"小工具、大用途"的模块，用好它只要记住四点：

1. **语义**：字面量、大小写不敏感、默认只替第一处、按 MIME 白名单启用；
2. **位置**：在压缩之前、在缓冲之后，所以怕上游 gzip、怕流式；
3. **一致性**：改了 body 就要处理 `Last-Modified` / `ETag` / CDN 缓存；
4. **克制**：能上游改就上游改，网关层只做兜底。

配置能抄，但这四条认知抄不走 —— 线上最贵的从来不是那几行配置，而是"为什么这里不生效"。
