---
title: 【Nginx 实战】upstream 健康检查与失败重试全链路：max_fails 语义、proxy_next_upstream 与重试预算
date: 2026-12-09 08:00:00
tags:
  - Nginx
  - 反向代理
  - 高可用
  - 运维
categories:
  - 中间件
author: 东哥
---

# 【Nginx 实战】upstream 健康检查与失败重试全链路

## 前言

"后端挂了一台，为什么还有一半请求 502？"
"为什么 `max_fails=3` 都配了，坏节点还是被一直打？"
"为什么加了重试，用户反而看到重复下单？"

这三个问题几乎每年都会在群里出现一次。它们都指向同一件事：**大多数人只配了 `max_fails`，却没有真正理解 Nginx 的失败判定与重试链路**。Nginx OSS 只有**被动健康检查**（passive），没有主动探测；`max_fails` 的计数作用域、`proxy_next_upstream` 的触发条件、重试与幂等的关系，三者必须一起看，否则配置就是玄学。

这篇把 Nginx upstream 的失败识别、摘除、恢复、重试、观测，一条链讲清楚。

## 一、Nginx 健康检查的边界：OSS 只有被动

| 能力 | Nginx OSS | Nginx Plus | OpenResty |
|---|---|---|---|
| 被动健康检查（按请求结果计数） | ✅ | ✅ | ✅ |
| 主动健康检查（定时探测） | ❌ | ✅ `health_check` | ✅ `lua-resty-healthcheck` |
| `slow_start` 慢启动 | ❌（Plus 专有） | ✅ | 需自己实现 |
| 健康状态共享内存 | ✅（配 `zone` 时） | ✅ | ✅ |
| 状态查询接口 | 无（只有日志变量） | `/api` | 自定义 |

**这是第一个认知修正**：`max_fails` 不是"健康检查"，它是"**失败计数**"。没有流量就不会有计数，所以一台节点挂了但没被访问，Nginx 永远不知道。K8s 环境下这通常没问题（kubelet 的 readinessProbe 会摘端点），但在纯 Nginx 做负载均衡的虚机环境里，需要外部探针或 OpenResty。

## 二、`max_fails` 与 `fail_timeout` 的真实语义

```nginx
upstream backend {
    zone backend_zone 64k;          # 关键：有 zone 才共享失败计数
    server 10.0.0.11:8080 max_fails=3 fail_timeout=10s;
    server 10.0.0.12:8080 max_fails=3 fail_timeout=10s;
    keepalive 64;
}
```

语义拆开看：

- `max_fails=3`：在 `fail_timeout` 时间窗内累计 **3 次失败**，该节点被标记为"不可用"。
- `fail_timeout=10s`：**双重含义**——① 失败计数的统计窗口；② 被摘除后的**冷却时间**。10s 后节点自动"复活"，且只放**一个**请求过去试探（半开状态）。
- 失败计数**必须在一个 `fail_timeout` 窗口内累计**，不是永久累计。窗口过去计数清零。

⚠️ **作用域陷阱**：不配 `zone` 时，失败计数是**每个 worker 进程独立**的。4 个 worker 意味着实际阈值是 `max_fails × 4`。很多人配了 `max_fails=3` 却发现要挂 12 次才摘，就是这个原因。**生产必须配 `zone`**。

另一条容易忽略的规则：

> `max_fails=0` 表示**禁用失败计数**，该节点永远不会被被动摘除。

这在"单后端 + 我就是不想被摘"的场景有用，但更多时候是事故来源——有人为了"避免误摘"把 `max_fails` 设成 0，结果坏节点被永久打。

## 三、什么算"失败"？

这是第二个认知修正：**不是所有 5xx 都计入 `max_fails`**。判定由 `proxy_next_upstream` 决定。

默认值：

```nginx
proxy_next_upstream error timeout;
```

| 情况 | 默认是否算失败 | 说明 |
|---|---|---|
| 连接被拒（`ECONNREFUSED`） | ✅ `error` | 进程没起/端口不对 |
| 连接超时（`proxy_connect_timeout`） | ✅ `timeout` | 网络不通/防火墙 DROP |
| 读超时（`proxy_read_timeout`） | ✅ `timeout` | 后端处理慢 |
| 后端返回 502/503/504 | ❌ 默认不算 | 必须显式加 `http_502 http_503 http_504` |
| 后端返回 500 | ❌ | 加 `http_500` |
| 后端返回 429 | ❌ | 加 `http_429`（慎用，会放大限流） |
| 响应头非法 | ✅ `invalid_header` | 后端返回了垃圾 |
| 客户端提前断开 | ❌ | `client` 相关不算后端失败 |

所以第一个问题的答案往往是：

```nginx
proxy_next_upstream error timeout http_502 http_503 http_504;
```

没加 `http_502` 时，后端返回 502 会被直接透传给用户，既不重试也不计数——于是"挂了一台还有一半 502"。

## 四、重试的三种预算

`proxy_next_upstream` 打开后，必须同时约束三个维度，否则会出现"无限重试拖死整条链路"：

```nginx
proxy_next_upstream              error timeout http_502 http_503 http_504;
proxy_next_upstream_tries        2;      # 最多尝试 2 个节点（含首次）
proxy_next_upstream_timeout      3s;     # 重试总耗时不超 3s
proxy_connect_timeout            1s;
proxy_send_timeout               5s;
proxy_read_timeout               10s;
```

三个预算的关系：

| 参数 | 约束什么 | 建议 |
|---|---|---|
| `proxy_next_upstream_tries` | 尝试的**节点数** | 2~3，别把整个集群试一遍 |
| `proxy_next_upstream_timeout` | 重试阶段的**总时间** | 小于客户端超时的一半 |
| `proxy_read_timeout` | 单次读的**空闲间隔** | 按业务 P99 × 2 |

**超时预算必须逐层递减**：

```
客户端 30s > 网关 20s > Nginx proxy_read_timeout 10s > 应用 8s > DB statement_timeout 5s
```

任何一层比上层大，都会导致"上层已经放弃，下层还在跑"，白白消耗连接和线程。

## 五、幂等性：重试最危险的地方

`proxy_next_upstream` 默认**不重试非幂等请求**。要重试 POST，必须显式加 `non_idempotent`：

```nginx
proxy_next_upstream error timeout non_idempotent;
```

**这句话是"重复下单"事故的开关**。因为 Nginx 重试时，第一个后端可能已经**把请求处理完了**，只是响应在返回路上超时。重试到第二个后端 → 业务被执行两次。

正确做法不是禁用重试，而是**业务侧做幂等**：

```java
@PostMapping("/orders")
public ResponseEntity<OrderVO> create(@RequestBody CreateOrderReq req,
                                      @RequestHeader("Idempotency-Key") String key) {
    // 1. Redis SETNX 抢占，TTL 24h
    Boolean first = redis.opsForValue().setIfAbsent("idem:" + key, "1", Duration.ofHours(24));
    if (Boolean.FALSE.equals(first)) {
        // 2. 已处理过：返回首次结果，而不是报错
        return ResponseEntity.ok(orderService.findByIdemKey(key));
    }
    try {
        OrderVO vo = orderService.create(req, key);
        redis.opsForValue().set("idem:result:" + key, vo, Duration.ofHours(24));
        return ResponseEntity.ok(vo);
    } catch (Exception e) {
        redis.delete("idem:" + key);   // 失败要释放，允许客户端重试
        throw e;
    }
}
```

配合数据库唯一索引 `uk_idem_key` 做最终防线。**Nginx 层重试 + 业务层幂等**，才是完整方案。

另一个细节：`proxy_next_upstream` 里加 `http_500` 也很危险——500 通常是业务逻辑异常，换个节点执行大概率还是 500，只是把 1 次失败放大成 N 次。**500 不建议重试**。

## 六、keepalive 与坏连接

```nginx
upstream backend {
    zone backend_zone 64k;
    server 10.0.0.11:8080 max_fails=3 fail_timeout=10s;
    keepalive 64;
    keepalive_requests 1000;
    keepalive_timeout 60s;
}

location / {
    proxy_http_version 1.1;
    proxy_set_header Connection "";    # 必须！否则 keepalive 失效
    proxy_pass http://backend;
}
```

`keepalive` 的副作用：**池子里的连接可能已经被后端关了**（后端 `keepalive_timeout` 更短、或 Pod 重启）。Nginx 复用到这种"半死连接"时会收到 `EPIPE`/`ECONNRESET`，此时如果 `proxy_next_upstream` 包含 `error`，会自动重试另一个节点，用户无感。

但如果后端返回的是"连接正常、响应很慢"，keepalive 池会被慢请求占住，表现为：

- `$upstream_response_time` 高
- `$upstream_connect_time` 很低（连接是现成的）
- 后端线程池打满，但 CPU 不高

这就是标题里说的"慢节点比死节点更难处理"：**死节点会被 `max_fails` 摘掉，慢节点不会**（因为最终返回 200，只是慢）。解决办法：

1. 应用侧把超时控制做在业务里（不要让请求无限等）。
2. 用 `proxy_read_timeout` 兜底，超时后计入 `timeout` 失败。
3. 观测 `$upstream_response_time` 的分位，做节点级剔除（需要 Plus/OpenResty 或外部脚本）。

## 七、观测：把 upstream 变量打全

```nginx
log_format upstream_detail '$remote_addr - $request '
    'status=$status '
    'upstream=$upstream_addr '
    'ustatus=$upstream_status '
    'uconn=$upstream_connect_time '
    'uheader=$upstream_header_time '
    'uresp=$upstream_response_time '
    'tries=$upstream_tries '
    'rt=$request_time';

access_log /var/log/nginx/access.log upstream_detail;
```

| 变量 | 含义 | 排障用途 |
|---|---|---|
| `$upstream_addr` | 实际处理的后端地址，重试时用 `, ` 分隔 | 看请求最终落到哪 |
| `$upstream_status` | 每个后端的响应码，`:` 分隔 | 看第一个是否 502 |
| `$upstream_connect_time` | 建连耗时 | 高 → 网络/后端 accept 队列问题 |
| `$upstream_header_time` | 发出请求到收到响应头 | 高 → 后端处理慢 |
| `$upstream_response_time` | 完整响应耗时 | 与 `$request_time` 对比看是否卡在 Nginx |
| `$upstream_tries` | 尝试次数 | >1 说明发生了重试 |

一个典型的多节点重试日志：

```
upstream=10.0.0.11:8080, 10.0.0.12:8080 ustatus=502, 200 uconn=1.001, 0.002 uresp=1.001, 0.050 tries=2
```

读法：第一个节点建连花了 1s 后返回 502（大概率后端进程还在但线程池满），重试到第二个节点 2ms 建连、50ms 返回 200。

## 八、被动检查的三个死穴

1. **没有流量就没有健康状态**。低频接口挂了你也不知道，直到用户访问才 502。
2. **只有"全挂"才明显**。5 台挂 1 台，20% 的请求会先撞一次失败再重试，P99 变差 1 个量级，但错误率可能只有 0.1%，监控不报警。
3. **恢复是"半开"的**。`fail_timeout` 到期后只放一个请求试探，如果恰好是个重请求，可能又被打回去，形成"抖动式摘除"。

对应的缓解手段：

| 死穴 | 缓解 |
|---|---|
| 无流量不探测 | OpenResty `lua-resty-healthcheck` 主动 GET `/health`；或外部 sidecar 探测 |
| 部分挂不报警 | 采集 `$upstream_status` 的 502 计数，按 upstream 维度做「重试率」告警 |
| 半开抖动 | 配 `slow_start`（Plus）或把 `fail_timeout` 调大（30s），避免频繁复活 |

OpenResty 主动检查示例（OSS 的替代方案）：

```nginx
lua_shared_dict healthcheck 1m;
init_worker_by_lua_block {
    local hc = require "resty.healthcheck"
    local checker = hc.new("backend_checker")
    checker:add_target("10.0.0.11", 8080, "http", "/actuator/health", true)
    checker:add_target("10.0.0.12", 8080, "http", "/actuator/health", true)
    checker:set_timeouts(1000, 1000, 1000)
    checker:activate()   -- 进入 TIMER 阶段后调用
}
```

注意 `checker:activate()` 必须在 `timer` 阶段（`ngx.timer.at`）执行，在 `init_worker_by_lua_block` 里直接调会报错。

## 九、一次真实故障复盘

**现象**：晚高峰 20:03 起，订单服务 504 率从 0.1% 涨到 6%，Nginx 侧 `upstream_response_time` 从 80ms 涨到 9.8s（正好等于 `proxy_read_timeout`）。

**排查**：

1. `$upstream_addr` 分布正常，没有集中在某台 → 不是单节点问题。
2. 后端 CPU 35%、GC 正常、DB 慢查询无异常。
3. `jstack` 发现 Tomcat 200 个线程全在 `WAITING` 于一个 `synchronized` 的缓存刷新方法。
4. 根因：一个本地缓存全量刷新任务每 30 分钟跑一次，刷新期间持锁 8~10s，所有请求排队。

**为什么 `max_fails` 没救场**：因为后端最终都返回了 200（只是 9.8s），既不是 `error` 也不是 `timeout`（刚好在 10s 内），`max_fails` 完全不计数。

**修复**：

- 缓存刷新改增量 + 后台线程，不持锁。
- `proxy_read_timeout` 收到 3s（业务 P99 是 200ms，3s 已经非常宽松）。
- 加"响应时间 > 1s 的比例"告警，而不是只看 5xx。

**教训**：`max_fails` 只处理"硬失败"，"软失败"（慢）必须靠超时 + 分位监控。这是被动健康检查的天花板。

## 十、排障决策表

| 现象 | 优先看 | 常见根因 |
|---|---|---|
| 502 且上游是 `connection refused` | `$upstream_connect_time` | 后端进程没起 / 端口错 / 防火墙 |
| 502 但连接成功 | 后端日志 | 后端主动断连（keepalive 超时、请求体过大） |
| 504 且 `uconn` 高 | 网络、SYN 队列 | 后端 accept 队列满、`somaxconn` 太小 |
| 504 且 `uheader` 高 | 后端处理 | 线程池满、锁竞争、下游慢 |
| 只有部分请求 502 | `$upstream_addr` 分布 | 单节点故障但未摘除（`max_fails` 未生效/无 zone） |
| 重试率突然升高 | `$upstream_tries` | 集群整体劣化，不是单点 |
| 挂一台但错误率远超 1/N | 重试配置 | 缺 `http_502`，未触发重试 |
| 恢复后仍有零星 502 | `fail_timeout` | 半开探测撞上重请求 |

## 十一、面试追问

**Q1：`max_fails` 在多 worker 下为什么不准？**
失败计数存在共享内存 zone 里才是全局的；不配 `zone` 时每个 worker 各记一份，实际阈值被放大到 `max_fails × worker_processes`。

**Q2：`fail_timeout` 的两个含义？**
失败计数的统计窗口 + 节点被摘除后的冷却时间。到期后进入半开状态，只放一个请求试探。

**Q3：为什么 502 默认不参与重试？**
因为 `proxy_next_upstream` 默认只有 `error timeout`。HTTP 状态码属于"应用层响应"，Nginx 不假设它是后端故障（可能是业务主动返回）。需要显式声明 `http_502` 等。

**Q4：重试会不会导致请求重复执行？**
会。只要后端已经处理完、响应在返回路上失败，重试就会重复执行。所以：① 默认不重试非幂等请求；② 打开 `non_idempotent` 时必须配业务幂等键 + 唯一索引。

**Q5：`keepalive` 和健康检查有什么关系？**
`keepalive` 池里的连接可能已被后端关闭，复用时触发 `error`，依赖 `proxy_next_upstream` 自动切节点。它会让"建连耗时"看起来很好，但掩盖了"连接不可用"的问题，所以要看 `$upstream_tries`。

**Q6：Nginx 挂了怎么办？**
Nginx 本身要双活：DNS 轮询 / LVS / 云 LB 在前，两台 Nginx 在后，配置用配置管理下发。Nginx 是无状态转发，故障切换成本很低，别在它上面做业务逻辑。

## 结语

把这一篇压缩成四句话：

1. **`max_fails` 是失败计数，不是健康检查**；必须配 `zone` 才是全局的。
2. **默认只对 `error/timeout` 计数与重试**，502/504 要显式加。
3. **重试必须配三重预算**（tries / timeout / 单次超时），并且逐层递减。
4. **非幂等重试 = 重复执行**，要么不重试，要么业务幂等。

配好这四条，Nginx 的 upstream 才不会在关键时刻给你惊喜。
