---
title: 【Nginx 实战】动态 DNS 解析与上游刷新深度实战：resolver、resolve 参数与变量 proxy_pass 的边界
date: 2026-12-21 08:05:00
tags:
  - Nginx
  - DNS
  - 服务发现
  - Kubernetes
  - 运维
  - 面试
categories:
  - 中间件实战
author: 东哥
---

# 【Nginx 实战】动态 DNS 解析与上游刷新深度实战

## 面试官：K8s 里 Pod 扩缩容了，为什么 Nginx 还往老 Pod 发请求？

因为**Nginx 默认只在启动/重载时解析一次 upstream 域名**，然后把 IP 缓存到进程生命周期结束。Pod 重建后 IP 变了，但 Nginx 不知道，继续打旧 IP，直到你 `nginx -s reload`——或者连接超时被重试到新 IP。

这个问题在物理机时代不明显（IP 稳定），在 K8s 里是高频故障：滚动发布、节点漂移、HPA 扩容都会换 IP。这篇把 Nginx 的 DNS 解析机制讲透，给出三种方案的边界与配置。

---

## 一、Nginx 什么时候解析域名

### 1.1 静态 upstream：启动时解析一次

```nginx
upstream app_backend {
    server app.default.svc.cluster.local:8080;
}

server {
    location / {
        proxy_pass http://app_backend;
    }
}
```

这条配置在 **配置加载阶段**（`nginx -t` / 启动 / reload）就会调用阻塞式解析，把域名变成 IP 列表写进 upstream。之后：

- DNS TTL 到期？**不影响**，Nginx 不会再去查；
- Pod IP 变了？**不知道**，继续用旧 IP；
- 解析失败？**Nginx 直接启动失败**：`host not found in upstream "app..."`。

这就是"为什么滚动发布后有一段时间 502"的经典原因之一。

### 1.2 变量 `proxy_pass`：请求时解析，但要配 resolver

```nginx
location /legacy/ {
    set $target app.default.svc.cluster.local:8080;
    proxy_pass http://$target;     # URL 里出现变量 → 走运行时解析
}
```

只要 `proxy_pass` 的地址里出现变量，Nginx 就不会在启动时解析，而是**每个请求按需解析**（有缓存）。代价：

- **必须配置 `resolver`**，否则报 `no resolver defined to resolve ...`；
- **绕过了 `upstream` 块**：没有 `keepalive` 连接池、没有 `least_conn`/`hash` 等负载均衡策略、没有 `max_fails` 健康判断；
- 变量里的 URI 规则要小心：`proxy_pass http://$target/;` 的 `/` 会替换原始 URI，不做你预期的路径拼接。

### 1.3 `resolve` 参数：1.27.3 之后的正确姿势

Nginx 1.27.3 起，开源版 `upstream` 的 `server` 指令支持 `resolve` 参数：

```nginx
http {
    resolver 10.96.0.10:53 valid=10s ipv6=off;

    upstream app_backend {
        zone app_backend 64k;                       # 必须共享内存
        server app.default.svc.cluster.local:8080 resolve;
        keepalive 32;
    }

    server {
        location / {
            proxy_pass http://app_backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
        }
    }
}
```

三个硬条件（官方文档明确要求）：

1. `server` 带 `resolve` 参数；
2. upstream 组**必须放在共享内存**（`zone` 指令）；
3. `resolver` 必须在 `http` 块或对应 `upstream` 块里配置。

满足后，Nginx 会监控域名解析结果变化，**自动修改 upstream 配置，不需要 reload**。而且它仍然是完整的 upstream：keepalive、负载均衡、失败重试都还在。这是目前最推荐的方案。

> 版本注意：`resolve` 参数在 1.27.3 之前是商业版（NGINX Plus）能力；如果你还在 1.24/1.26，只能用"变量 proxy_pass"或"外部脚本 + reload"。

---

## 二、resolver 指令的三个细节

```nginx
resolver 10.96.0.10:53 valid=10s ipv6=off;
resolver_timeout 5s;
```

| 参数 | 作用 | 常见坑 |
|---|---|---|
| `valid=time` | 覆盖 DNS 响应 TTL，控制缓存时间 | 不写就按响应 TTL；TTL 很长（如 300s）时故障恢复慢 |
| `ipv4=off` / `ipv6=off` | 只解析某类地址 | 双栈集群里关掉 IPv6 可能导致 AAAA 优先的连接失败 |
| 多个 resolver 地址 | 轮询查询 | 第一个 DNS 挂了不会立刻切换，超时后才试下一个 |
| `resolver_timeout` | 单次查询超时，默认 30s | 太长会让请求挂很久，建议 2~5s |

**缓存是 per-worker 的**：Nginx 的 resolver 缓存不在 worker 间共享（商业版的 `status_zone` 才能看统计）。所以 `valid=10s` 意味着每个 worker 每 10 秒各自查询一次，worker 多时 DNS QPS 会乘以 worker 数。CoreDNS 压力大时，可以适当放大 `valid`，或减少 worker 数（但注意 CPU 核数）。

---

## 三、三种方案怎么选

| 方案 | 是否自动刷新 | 保留 upstream 能力 | 配置复杂度 | 适用场景 |
|---|---|---|---|---|
| 静态 `server` | ❌ 需 reload | ✅ 完整 | 低 | IP 稳定、物理机/VM |
| 变量 `proxy_pass` | ✅ 请求时解析 | ❌ 丢失 keepalive/均衡 | 中 | 老版本 Nginx、临时过渡 |
| `server ... resolve`（1.27.3+） | ✅ 自动 | ✅ 完整 | 低 | K8s、云原生服务发现 |

还有一个容易混淆的点：**ClusterIP Service 的 DNS 名解析出来是 ClusterIP，不是 Pod IP**。ClusterIP 本身不会变，所以即使用静态 upstream 也不会因为 Pod 扩缩容而失效——但流量会经过 kube-proxy 的 DNAT，Nginx 看不到真实 Pod。真正需要动态解析的是：

- **Headless Service**（`clusterIP: None`）：DNS 直接返回 Pod IP 列表，Pod 变化 DNS 就变；
- 跨集群/跨 Region 的服务发现（Consul、CoreDNS 自定义记录）；
- 使用外部 DNS 的 `ExternalName`、蓝绿切换域名。

如果你的场景是普通 ClusterIP，问题往往不在 Nginx DNS，而在 kube-proxy/conntrack 或后端就绪探针——别把锅扣错。

---

## 四、K8s 里的两个真实坑

### 坑 1：Headless Service 返回一堆 IP，Nginx 怎么均衡？

`resolve` 模式下，Nginx 会把每个解析到的 A 记录当作一个 upstream server，按配置的策略均衡。但要注意：

- 记录数受 DNS 响应大小限制（UDP 512 字节，超过会走 TCP 或被截断）；
- Pod 很多时（几百个），每次 DNS 变化都会触发 upstream 重建，`zone` 要留够内存；
- 它没有主动健康检查，只有被动失败重试（`max_fails`/`fail_timeout`）。Pod 刚创建还没 Ready 就被解析出来？Headless Service 默认只发布 Ready 地址（除非 `publishNotReadyAddresses: true`），这点比想象中安全。

### 坑 2：`resolve` 不等于"立刻生效"

DNS TTL 是下限还是上限？Nginx 用 TTL 做缓存，`valid` 覆盖它。也就是说：

- DNS 记录 TTL=30s，`valid=10s` → Nginx 每 10s 查一次；
- DNS 记录 TTL=300s，`valid=10s` → 仍然每 10s 查一次（valid 覆盖）；
- 没写 `valid` → 完全跟随 TTL。

**变更生效时间 ≈ TTL/valid 周期 + 连接池里旧连接的存活时间。** 旧 keepalive 连接可能还指向已下线的 Pod，所以滚动发布时仍需要优雅摘流（preStop、就绪探针、`fail_timeout`），不能只依赖 DNS。

---

## 五、排障命令与日志

```bash
# 1. 看 Nginx 实际使用的配置（含 include）
nginx -T | grep -A5 -E "resolver|upstream"

# 2. 对比 DNS 与 Nginx 认知
dig +short app.default.svc.cluster.local @10.96.0.10
getent hosts app.default.svc.cluster.local

# 3. 打开 debug 日志看解析行为（临时）
# error_log /var/log/nginx/error.log debug;
# 关注 "resolve" / "dns" 相关行

# 4. 看是否报 resolver 缺失
grep -i "no resolver defined" /var/log/nginx/error.log
```

常见错误信息对照：

| 现象 | 原因 |
|---|---|
| 启动失败 `host not found in upstream` | 静态模式下域名解析失败（DNS 未就绪/CoreDNS 不可用） |
| 运行时报 `no resolver defined to resolve` | 用了变量 `proxy_pass` 但没配 `resolver` |
| 改了 DNS 不生效 | 静态 upstream 未 reload，或 TTL/valid 未到 |
| `resolve` 配置报错 | 版本 < 1.27.3，或 upstream 没配 `zone` |
| 502 但后端正常 | 连接池里旧 IP 的连接，或 `proxy_next_upstream` 未覆盖超时 |

一个建议：**把"Nginx 解析到的后端 IP 列表"暴露成监控**。变量模式可以在日志里打印 `$upstream_addr`；`resolve` 模式可以定期 `dig` 对比;更直接的办法是看 Nginx 的 access log 里 `$upstream_addr` 与 Pod 列表的差集。DNS 漂移导致的问题，越早发现越好。

---

## 六、面试追问

**Q1：为什么 `proxy_pass` 用了变量就不能用 upstream 的 keepalive？**
因为变量形式走的是"运行时构造目标地址"的路径，不经过 upstream 组的选 peer 逻辑，自然没有连接池和负载均衡。要保留这些能力，用 1.27.3+ 的 `resolve`。

**Q2：`resolver` 配在 `location` 里和 `http` 里有什么区别？**
作用域不同：`resolver` 可在 `http`、`server`、`location` 配置，就近覆盖。变量 `proxy_pass` 在 location 里解析，会使用该 location 继承到的 resolver。放在 http 全局最省事，特殊域名可单独覆盖。

**Q3：K8s 里为什么不用 ClusterIP + 静态 upstream？**
可以，而且大多数场景推荐。ClusterIP 稳定，Pod 变化由 kube-proxy/iptables 处理；缺点是 Nginx 看不到真实 Pod、无法按 Pod 维度做负载均衡，且多了一跳 DNAT。Headless + `resolve` 适合需要直连 Pod、或需要感知 Pod 数量的场景。

**Q4：`resolve` 会不会造成 DNS 查询风暴？**
会，如果 `valid` 太小 + worker 太多 + 记录频繁变化。控制手段：合理 `valid`（10~30s）、限制 worker 数、CoreDNS 做好缓存与水平扩展、必要时用 NodeLocal DNSCache。

**Q5：Nginx 的 DNS 缓存和 Java 的 DNS 缓存是什么关系？**
两层独立缓存。Java 客户端有自己的 `networkaddress.cache.ttl`（见 JVM DNS 篇），Nginx 有 resolver 缓存；任何一层没刷新，流量都可能打到旧 IP。排查时要分别验证。

---

## 结语

Nginx 的 DNS 行为可以浓缩成三句话：

1. **静态 upstream 只在加载时解析**，变了要 reload；
2. **变量 `proxy_pass` 每次请求解析**，但丢掉 upstream 能力；
3. **1.27.3+ 的 `resolve` 参数**才是既自动刷新又保留完整 upstream 的方案（记得 `zone` + `resolver`）。

在 K8s 里，先确认你用的是 ClusterIP 还是 Headless——很多"DNS 不刷新"的问题，其实是 kube-proxy、就绪探针或连接池的锅。把 `$upstream_addr` 打出来，比猜快得多。
