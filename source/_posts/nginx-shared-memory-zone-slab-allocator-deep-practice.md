---
title: 【Nginx 实战】共享内存与 slab 分配器深度实战：zone 该设多大，以及「could not allocate node」到底在说什么
date: 2026-12-31 08:00:00
tags:
  - Nginx
  - 性能调优
  - 内存管理
  - Java
categories:
  - Nginx
author: 东哥
---

# 【Nginx 实战】共享内存与 slab 分配器深度实战

## 前言

Nginx 的性能故事里，"共享内存"是最容易被当成黑盒的一块：

- `limit_req_zone $binary_remote_addr zone=api:10m rate=20r/s;` —— 这个 `10m` 是怎么定的？
- `ssl_session_cache shared:SSL:10m;` —— 设小了会怎样？
- 为什么 reload 之后限流突然"放水"了一瞬间？
- 错误日志里那句 `ngx_slab_alloc() failed: no memory` 是内存不够，还是 zone 太小？

这些问题背后是同一套机制：**master 用 `mmap` 建一段共享内存，多个 worker 在上面跑一个自制的 slab 分配器**。这套分配器设计得非常省，但它有几个"只涨不退"的特性，会直接影响容量规划。这篇从机制讲到容量算式，再讲到 Java 应用侧该怎么配合。

> 分工说明：`nginx-proxy-cache-deep-practice.md` 讲的是缓存策略（key、有效期、回源、锁）；本篇讲**承载这些策略的内存本体**——zone 的生命周期、slab 分配器与容量计算。

## 一、谁在用共享内存

| 指令 | 共享的是什么 | 生命周期特征 |
|---|---|---|
| `limit_req_zone` | 每个 key 的漏桶状态（速率、超额、时间戳） | reload 后状态清零 |
| `limit_conn_zone` | 每个 key 的并发连接计数 | reload 后状态清零 |
| `proxy_cache_path ... keys_zone=` | 缓存 key 与元数据（不存正文，正文在磁盘） | reload 后丢失索引 |
| `ssl_session_cache shared:SSL:Nm` | TLS 会话票据/会话状态 | reload 后会话复用率归零 |
| `upstream ... zone=` | 后端节点状态、连接数、健康检查结果 | reload 后重建 |
| OpenResty `lua_shared_dict` | 任意 Lua 共享数据 | reload 后重建 |

共性：**都是为了在多个 worker 之间共享"全局状态"**（限流阈值、连接计数、会话缓存），否则每个 worker 各算一套，限流就是 `worker_processes × rate`，会话复用则看运气命中哪个 worker。

## 二、zone 的生命周期：三个必须知道的事实

### 1. 由 master 在启动时创建，fork 后继承

master 进程调用 `mmap(MAP_ANON|MAP_SHARED)` 分配内存（带上 `MAP_NORESERVE`，所以"设了 10m"并不意味着立刻吃掉 10m 物理页），初始化 `ngx_slab_pool_t` 头部与页表，然后 fork 出 worker。之后所有 worker 通过同一段地址空间读写。

### 2. reload 会创建**新的**共享内存段

这是最常被忽略的一条：reload 时新 worker 用的是**新建的** zone，旧 zone 由旧 worker 持有，等旧 worker 退出后才释放。于是：

- 限流状态在 reload 后归零 —— 如果此时正有突发流量，等于瞬时放行了一个窗口；
- `ssl_session_cache` 命中率短暂掉零 —— 大量客户端重新做完整握手，握手 CPU 尖刺；
- `proxy_cache` 的 keys_zone 索引丢失 —— 磁盘上的文件还在，但索引没了，相当于缓存被"清空"。

**结论**：发布/reload 频繁的网关，要么接受这个窗口，要么把限流做成"应用层 + 网关层"双层（网关 reload 时应用层兜住）。

### 3. zone 只能"整段"分配，不能扩

尺寸在配置里定死，运行期无法扩容。设小了只有两种结局：状态条目分配失败（新 key 无法建桶，限流失效）或缓存索引写不进去（新对象不再被缓存）。**都不报错到客户端**，只在 error.log 留一行，非常隐蔽。

## 三、slab 分配器：为什么它又省又"粘"

Nginx 的共享内存分配器（`ngx_slab.c`）是专门为"大量小对象、很少释放、几乎不要求归还整页"的场景做的：

1. **页**：以 4KB（`ngx_pagesize`）为单位切分。zone 头部 + 页描述数组占掉开头一段，剩余才是可用页。
2. **小对象走 bitmap 槽位**：小于 `exact_size` 的分配需求，用每页一个 bitmap 管理等长槽位。分配是"找 bitmap 里的空闲位"，快且几乎零碎片。
3. **中等对象走 size-class 槽位**：从 `exact_size` 到 `page/2` 之间，按对齐后的大小分档（档位随版本略有差异，相邻档位大约相差 25% 左右）。请求 100 字节，可能落到 104 或 112 字节的档位。
4. **大于 `page/2` 直接占整页**：以页数为单位分配。
5. **释放只回到自己的档位**：这是关键——一个页一旦被切成某档位的槽位，即使上面的对象全部释放，这个页也**不会**被拿去切别的档位。于是"峰值 + 尺寸混杂"的负载，水位只涨不降。

所以那句 `ngx_slab_alloc() failed: no memory` 的准确含义是：**在这个 zone 里，找不到能放下该对象的空闲页/槽位了**。不是整机内存不够，而是这个 zone 的碎片化 + 水位到了顶。`free -m` 看着还很宽裕，Nginx 已经在报错了。

## 四、容量怎么算（可操作的算式）

不要背"1MB 能装多少个"的文档数字，用算式，然后压测校准：

```
所需 zone 大小 ≈ 状态条目数峰值 × 单条字节数 × (1.3 ~ 1.5)
                + 头部与页对齐开销（几 KB 量级）
```

单条字节数怎么估：`limit_req` 的桶节点约为「key 指针 + key 长度 + 速率 + 超额量 + 两个时间戳 + 链表指针」，量级在 64 B 上下；官方文档给的经验量级是 **1 MB 约 1.6 万个 `limit_req` 状态**，也基本对应 64 B/条。`limit_conn` 结构更小，量级约 3 万条/MB。TLS 会话缓存的条目更大（保存 session 内容），文档量级是 **1 MB 约 4000 个会话**，约 256 B/条。

于是：

| 场景 | 峰值条目 | 单条估算 | 建议 zone | 说明 |
|---|---|---|---|---|
| 网关限流（IP 维度，活跃 IP 5 万） | 5 万 | 64 B | `8m` 起步，留到 `16m` | 活跃 IP 有长尾，宁大勿小 |
| 限流（API Key 维度，2000 个） | 2000 | 64 B | `1m` | key 少但固定，注意 key 会变更 |
| TLS 会话缓存（5000 并发会话） | 5000 | 256 B | `4m ~ 8m` | 太小等于没有复用 |
| 缓存 keys_zone（10 万对象） | 10 万 | 100 B 量级 | `16m ~ 32m` | zone 只管 key，正文在磁盘 |

三条经验：

- **先按峰值 × 1.5 起步，压测后回调**；不要"按平均值的 1.1 倍"设，长尾一定打穿。
- **key 维度越细，条目越多**：`$binary_remote_addr` 只有几个字节，但 5 万 IP 就是 5 万条；换 `$server_name` 就只有几条。限流维度设计本身就是容量决策。
- **多 zone 分开算**：`limit_req` 和 `limit_conn` 是两个 zone，别共用一个尺寸假设。

## 五、观测与排障

Nginx 不像 JVM 有 `jstat`，这块可观测性先天弱，能用的手段就几个：

1. **error.log 关键字**：`ngx_slab_alloc() failed`、`could not allocate node`、`no memory`。日志里会带 zone 名字和大小，是最直接的定位入口。把这几条加入日志监控（Java 侧照着正则扫即可，见下一节）。
2. **`nginx -t` / `nginx -T`**：看最终生效配置，确认 zone 定义有没有被 include 覆盖、有没有两块同名 zone（`shared memory zone "x" is already declared` 会导致配置校验失败）。
3. **`stub_status`** 只给连接数，不给 zone 水位；商业版有 API，开源版可以靠 **OpenResty 的 `ngx.shared.dict:free_space()` / `capacity()`** 暴露指标。
4. **压测复核**：用 `wrk`/`gatling` 打到峰值条目数，然后看 error.log 是否出现分配失败——这是唯一可靠的验收方式。

一个典型误判：看到 `no memory` 就去扩 `worker_connections` 或加机器，其实跟 worker 无关，是 zone 内部水位满了。

## 六、Java 应用侧怎么配合

### 1. 不要把限流全押在网关

网关 reload 会清空限流状态，突发窗口里所有请求直达后端。成熟的架构是**双层限流**：

- 网关层：按 IP / 路由粗粒度限流，挡住绝大多数恶意流量；
- 应用层（Java）：按租户 / 用户 / 接口做细粒度令牌桶，兜住网关的"漏放"。

Java 侧用 Resilience4j 做租户维度限流时，要注意**桶状态不能放本机内存**（多实例不同步），要么用 Redis 令牌桶（Lua 原子操作），要么接受"每实例独立阈值 = 总阈值/实例数"的近似。这是与网关 zone 完全不同的成本模型：网关 zone 共享在进程内，Java 侧要么集中式存储，要么分桶估算。

### 2. 日志巡检：用 Java 把 error.log 变成指标

```java
public final class NginxSlabLogWatcher {

    private static final Pattern SLAB = Pattern.compile(
            "(?<zone>\\S+).*?(?:ngx_slab_alloc\\(\\) failed|could not allocate node)",
            Pattern.CASE_INSENSITIVE);

    private final Path errorLog;
    private final AtomicLong cursor = new AtomicLong(0);

    public NginxSlabLogWatcher(Path errorLog) { this.errorLog = errorLog; }

    /** 每次调用只读增量，配合 Micrometer 上报 */
    public List<String> scanNewLines() throws IOException {
        long from = cursor.get();
        try (var ch = FileChannel.open(errorLog, StandardOpenOption.READ)) {
            long size = ch.size();
            if (size < from) {            // 日志被 rotate
                from = 0;
            }
            if (size == from) return List.of();
            ByteBuffer buf = ByteBuffer.allocate((int) Math.min(1 << 20, size - from));
            ch.position(from);
            ch.read(buf);
            cursor.set(from + buf.position());
            buf.flip();
            return new String(buf.array(), 0, buf.limit(), StandardCharsets.UTF_8)
                    .lines()
                    .filter(l -> SLAB.matcher(l).find())
                    .toList();
        }
    }
}
```

工程要点：**按字节游标读增量**（避免每次全量扫几个 GB 的日志）；**处理 rotate**（`size < from` 就回到 0，或者用 inode 比对）；上报的指标至少带 `zone` 标签，否则"有报错"和"哪个 zone 报错"还得再查一次。

### 3. 让 Java 侧的错误码可区分

zone 耗尽导致的限流是"静默失效"（新 key 直接放行），而限流命中是"显式 503/429"。这两种完全不同的健康状态，如果统一返回 429，监控上就分不出来。建议：

- 网关命中限流 → 返回 `429` 并带 `X-RateLimit-*` 头；
- 网关 zone 分配失败 → 应用层日志打 `WARN`，走"降级放行 + 报警"，同时对该路由开启应用层保护。

也就是说，**"限流生效"和"限流失效"必须有不同信号**，否则你永远不知道 zone 已经不够用了。

## 七、踩坑清单

1. **reload 后限流瞬时放行** —— 状态清零，不是 bug 是机制；靠应用层兜底。
2. **zone 设小了不报错** —— 只在 error.log 留痕；把它当指标盯。
3. **改了 zone 大小必须重启（不是 reload）** —— 共享内存大小在 master 启动时确定，改尺寸需要重启；reload 只会按新配置新建段，旧 worker 还在用旧段，中间会出现"两套限流并存"的窗口。
4. **同名 zone 重复定义** —— include 多个 vhost 文件时各写了一遍 `limit_req_zone`，直接启动失败。
5. **把会话缓存设成 1m** —— 5000 会话要 1.25MB，结果大量会话被淘汰，TLS 握手率居高不下，CPU 高但查不出原因。
6. **`limit_req` 的 `rate` 与 `burst` 配合不当** —— 桶里存的是"超额量"，`nodelay` 与否决定排队还是立刻 503；容量上和 zone 大小是两回事，别混。
7. **用 `$remote_addr` 却在 CDN 后面** —— 所有流量 key 都是 CDN 回源 IP，zone 里只有几条，限流形同虚设；要换成 `$realip_remote_addr` 或设置 `set_real_ip_from`/`real_ip_header`。

## 八、面试追问

**Q：Nginx 共享内存是怎么在 worker 间共享的？**
A：master 启动时 `mmap` 一段 `MAP_SHARED|MAP_ANON` 的内存并初始化 slab，fork 后父子共享同一物理页。多 worker 写同一 zone 靠 zone 内的 `ngx_shmtx`（自旋 + 信号量/原子操作）互斥。

**Q：为什么不用 malloc？**
A：`malloc` 是每进程一份，跨进程共享要额外机制；而且 malloc 的元数据开销、碎片与锁在"多进程 + 小对象 + 频繁分配"场景下不可控。Nginx 自研 slab 用 bitmap 与 size-class 把开销压到几字节。

**Q：`ngx_slab_alloc() failed: no memory` 一定是内存不足吗？**
A：不是。zone 是固定大小的独立内存池，失败通常意味着该 zone 的水位/碎片到了上限，跟整机内存、worker 数量无关。要扩的是这个 zone 的尺寸。

**Q：slab 的"页不归还"会导致什么？**
A：一个页被切成某档位后无法改作他用，短命大对象与长命小对象混在一起时，水位只涨不降。所以容量要按峰值留余量，或者把不同生命周期的状态拆到不同 zone。

**Q：reload 会保留 zone 里的状态吗？**
A：不会。新 worker 用新建的共享内存段，旧段在旧 worker 全部退出后释放。所以限流、会话缓存、缓存索引都会重置。

## 九、小结

把这套机制记成三句话：

1. **zone 是启动期定死的独立内存池**，reload 会换新池，所以状态会清零；
2. **slab 的设计是"省 + 快"，代价是页不归还**，容量按峰值 × 1.5 起步；
3. **zone 耗尽是静默失败**，只能靠 error.log 关键字做成指标来兜。

把 `ngx_slab_alloc` 那条日志接进监控，把限流做成网关 + 应用双层，这两件事做完，Nginx 的共享内存就不再是玄学。
