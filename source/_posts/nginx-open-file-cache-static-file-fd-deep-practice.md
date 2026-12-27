---
title: 【Nginx 实战】open_file_cache 与静态文件 fd 治理深度实战：元数据缓存、负缓存与 inode 复用的坑
date: 2026-12-27 08:10:00
tags:
  - Nginx
  - open_file_cache
  - 静态资源
  - 文件描述符
  - 性能调优
  - Java
categories:
  - Nginx
author: 东哥
---

# 【Nginx 实战】open_file_cache 与静态文件 fd 治理深度实战

## 前言

一个静态文件请求，Nginx 默认要做多少次系统调用？

```
openat(AT_FDCWD, "/var/www/app/index.html", O_RDONLY) = 12
fstat(12, {...size=1024...})                          = 0
sendfile(11, 12, [0, 1024])                           = 1024
close(12)                                             = 0
```

4 次。看起来不贵，但如果你的站点每秒有 3 万个静态资源请求、目录里散着 20 万个小文件，这 4 次调用会被放大到 **12 万次/秒的 syscall**，而且 `openat` 每次都要走 VFS 路径解析、inode 缓存查找、权限检查。

`open_file_cache` 就是把这一层「路径 → fd + stat 结果」缓存起来。它的语义和很多人以为的不一样：**它缓存的是"文件描述符与元数据"，不是文件内容**。理解这一点，才能理解它带来的两个好处（省 syscall、sendfile 更快）和一堆坑（旧 inode、负缓存、fd 翻倍）。

本文结构：

1. 默认路径 vs 缓存路径的 syscall 对比；
2. 五个指令的真实语义（`max`/`inactive`/`valid`/`min_uses`/`errors`）与容量算例；
3. Nginx 内部数据结构与失效时机；
4. 七个生产级坑（发布后旧资源、磁盘空间不释放、fd 上限、容器 overlayfs 等）；
5. 完整配置模板 + Nginx 与 Java 应用的分工；
6. 观测手段与面试追问。

> 与既有 `linux-file-descriptor-exhaustion-java-deep-dive.md` 的分工：那篇讲「fd 耗尽」的通用定位（Java 泄漏源、三层配额、EMFILE 变体）；本篇专讲 Nginx 这一侧的 fd 缓存机制与静态资源治理。与 `nginx-proxy-cache-deep-practice.md` 的分工：那是**内容缓存**（响应体），本篇是**元数据/fd 缓存**，两者可以叠加。

---

## 一、不开缓存的路径，与开了以后

### 1.1 默认（关闭）

每个请求，`ngx_http_static_handler` 走：

```
ngx_http_map_uri_to_path()          → 拼出文件路径（可能还有 alias/root 拼接）
ngx_open_cached_file()              → 未开缓存时退化为 ngx_open_file()
   ├── openat()
   └── fstat()                      → 取 size/mtime/设备号，判断 etag、Last-Modified
ngx_http_set_etag()                 → 基于 mtime+size 生成 ETag
... 之后读文件：sendfile() 或 read()
close()                             → 请求结束关闭 fd
```

注意 `ngx_open_cached_file()` 这个名字有迷惑性：**缓存关闭时它也是走这个函数**，只是内部直接调用 `ngx_open_file()`。所以从代码路径看"缓存"不是另一套 handler，而是同一个函数在不同配置下的分支。

### 1.2 开启后

命中缓存时：

```
ngx_open_cached_file()
   ├── 哈希表查 path → 有节点，且 now - valid < open_file_cache_valid
   ├── 直接用 node->file.fd 与 node->file.info
   └── 跳过 openat / fstat
sendfile()
... 不 close
```

`fstat` 什么时候还会做？**`valid` 到期后**：Nginx 会重新 stat（注意是 `fstat` 已有 fd，不是重新 `openat`）；如果发现 inode/mtime/size 变了，会替换节点（重新 open）。所以 `valid` 决定了"你能多快看到文件被修改"。

---

## 二、五个指令的真实语义

```nginx
open_file_cache          max=1000 inactive=60s;
open_file_cache_valid    60s;
open_file_cache_min_uses 2;
open_file_cache_errors   on;
```

| 指令 | 参数 | 语义 | 常见误解 |
|---|---|---|---|
| `open_file_cache` | `max=N [inactive=time]` | 缓存条目上限 N；`inactive` 内未被访问则关闭 fd 并移除节点 | `max` 不是"字节"，是"条目数" |
| `open_file_cache_valid` | time | 多久重新 stat 一次已有节点 | 不是「缓存有效期到了就丢弃」，而是「到期后校验」 |
| `open_file_cache_min_uses` | number | 在 `inactive` 期间访问次数达到该值，fd 才会**保持打开** | 不是「前 N 次不缓存」，而是「达不到就不再保活」 |
| `open_file_cache_errors` | on/off | 是否缓存错误（如 ENOENT/403） | 开了以后**新建文件的 404 不会立刻消失** |
| `inactive`（属于上一条指令） | time | 不活跃淘汰窗口 | 只有访问才会刷新 activity |

### 2.1 一个容易被忽略的实现细节

`ngx_open_file_cache_t` 是「哈希表 + LRU 双向链表」：

```c
typedef struct {
    ngx_rbtree_t       rbtree;      /* 按文件名/设备号排序查找 */
    ngx_queue_t        lru_queue;   /* 按 last_accessed 排序 */
    ngx_uint_t         max;
    ngx_msec_t         inactive;
    ngx_msec_t         valid;
} ngx_open_file_cache_t;
```

- 查找：红黑树 + 字符串比较（比想象中贵，但对本地内存仍远快于 syscall）；
- 淘汰：LRU 队尾且 `now - last_accessed > inactive`；`max` 满了就先淘汰最久未用的；
- **`min_uses` 的生效方式**：节点上有个 `count` 计数器，只有 `count >= min_uses` 时，`inactive` 到期才保留 fd；否则关闭 fd（节点信息可以留着做负缓存/元数据）。

### 2.2 容量算例

假设：

- 站点静态文件总数 8 万；
- 单 worker `open_file_cache max=10000 inactive=60s`；
- `worker_processes 8`（每 worker 独立缓存）；
- 满载时活跃文件 1 万个，每个 fd 占 1 个描述符。

那么：

```
单 worker 常驻 fd ≈ 10000
8 worker 合计 fd  ≈ 80000
再加：监听 socket、upstream 连接、日志文件、临时文件
```

所以 `worker_rlimit_nofile` 至少给 `max + 连接数 * 2 + 512`。**如果你同时开了 `max=100000` 而 worker 有 16 个，光静态缓存就要 160 万个 fd，系统 `fs.nr_open` 和你自己的 limit 一定扛不住**——这是「开了 open_file_cache 后 fd 飙到几万」的最常见原因。

**推荐起步值**：`max = 单文件热区数量 × 2`，`inactive=60s`，`valid=60s`，`min_uses=2`。先小，看 `/proc/<pid>/fd` 与命中效果再放大。

---

## 三、七个生产坑

### 坑 1：发布后「新 index.html + 旧 JS」导致白屏

这是最典型的事故，链路如下：

1. 前端发布：`rsync --delete` 用 rename 替换文件，JS 文件名带 hash（`app.3f9c1a.js`）；
2. 用户在 Open 期间的页面引用新 index.html 里的 `app.7d21ab.js`；
3. 你新文件**已经存在**，但 Nginx 的负缓存里还记着这个路径 `ENOENT`（如果你开了 `open_file_cache_errors on`），于是返回 404；
4. 或者旧文件被缓存了 fd，Nginx 继续从**被 unlink 的旧 inode** 读出旧内容。

具体是哪一种，取决于路径：

| 变更 | Nginx 缓存里的状态 | 结果 |
|---|---|---|
| 同名文件被覆盖（新 inode） | 缓存 fd 指向旧 inode | **返回旧内容**，直到 `valid` 到期 |
| 新文件首次访问前的 404 | 负缓存 ENOENT | **404**，直到 `valid` 到期 |
| 同名文件被原地追加 | fd 没变、size 变 | stat 过期后看到新 size，通常正常 |

所以发布期的正确做法不是「祈祷缓存过期」，而是：

```bash
# 方案 A（推荐）：发布后对发布目录执行一次 cache 清空——open_file_cache 没有清空命令，
# 只能 reload（新 worker 新建缓存）或优雅重启。
nginx -s reload

# 方案 B：发布前先 reload 也不是万能——旧 worker 仍在处理存量连接，
# 且每个 worker 的缓存是独立的，reload 后新 worker 里的缓存是空的（首次回源）
```

**最佳实践**：**发布流程里固定加一步 `nginx -s reload`**（reload 会启动新 worker，新 worker 缓存为空；旧 worker 处理完存量连接后退出）。这也是为什么"静态资源站每次上线都 reload"并不是迷信。

> 注意：`reload` 是「新 worker 空缓存」，不是「原子替换缓存」。如果你在 reload 后 1 秒内就收到大量请求，新 worker 会有一波 `openat` 峰值——但通常可以接受，因为 `max` 小、fds 有限。

### 坑 2：磁盘空间不释放（deleted inode 被 fd 持有）

```bash
lsof +L1 | grep nginx
# nginx  1234  www-data  12r  REG  253,0  1048576  ... /var/www/app/app.3f9c1a.js (deleted)
```

原因：缓存里持有旧 fd，文件被 unlink 后 inode 仍被引用 → 磁盘空间不释放。**如果发布频繁（一天几十次）且每个包几百 MB，这里能漏掉几十 GB**。排查手段就是 `lsof +L1`；解决是 reload 或重启 worker，让旧 fd 关闭。

### 坑 3：每 worker 独立缓存，fd 用量线性放大

前面算过。`ps -o nlwp`/`ls /proc/<pid>/fd | wc -l` 逐个 worker 看，别只看主进程。

### 坑 4：容器 / overlayfs 下的 inode 语义

容器里镜像层是只读的（lower），发布通常改的是 upper 层。`open_file_cache` 缓存的是 overlayfs 之上的 inode。**对同一路径做「写时复制」后 inode 变了**，但缓存里还是旧的 → 同样会出现旧内容。容器里这个窗口更隐蔽，因为「重建镜像」看起来是全新部署，实际 Nginx 容器可能没重启。

顺便说：overlayfs 的 copy-up 写放大问题见 `overlayfs-container-write-amplification-deep-dive.md`，静态资源发布建议直接换容器，而不是容器内替换文件。

### 坑 5：`max` 设得比文件总量还大

`max=1000000` 不会更快，只会让红黑树和 LRU 更忙、内存更高（单条 node 约 200~300 字节 + 路径字符串，100 万条约 200~300 MB/worker）。**内存 × worker 数**，很容易吃光容器限额。

### 坑 6：`min_uses` 在低频访问里是负优化

`min_uses=2` 的语义是「inactive 内访问 2 次才保活」。低频访问（比如每天只命中一次的长尾文件）每次都是「第一次不保活 → 第二次才保活」，收益很低；而 `min_uses=1` 会让所有访问过的文件都进缓存，内存和 fd 反而涨。**真实站点里最优值几乎总是 1~2 之间，按热点分布测**。

### 坑 7：把「动态生成的文件」也缓存了

比如 Nginx 直接 `root` 指向一个应用写的临时文件目录（报表导出、日志文件）。文件被追加或截断，缓存里的 `size` 是旧的 → 客户端拿到截断的内容（尤其是 `sendfile` 按 `size` 发送）。**不要把 open_file_cache 指向会被持续写入的目录**，或者给这个 location 单独 `open_file_cache off`。

---

## 四、正确理解它与 sendfile / aio / directio 的关系

### 4.1 sendfile 依赖 fd

```nginx
sendfile        on;        # 内核态零拷贝，fd → socket
sendfile_max_chunk 512k;   # 单次 sendfile 上限，防大文件独占 worker
tcp_nopush      on;
```

`open_file_cache` 关时，每次请求都要 `openat` 取 fd 再 `sendfile`。缓存 fd 后，`sendfile` 直接复用。所以两者是叠加关系：**open_file_cache 降低「打开文件」的成本，sendfile 降低「传输文件」的成本**。

### 4.2 aio / directio

```nginx
aio             threads;         # 文件读走线程池，释放 worker
directio        4m;              # >4MB 绕过 page cache
directio_alignment 4k;
```

这两个影响的是**读数据**的路径，与 `open_file_cache`（取 fd）正交。三者可以同时开。注意 `aio threads` 与 `sendfile` 的配合：Nginx 会在合适场景自动选择 `sendfile` 或 `aio`；**`open_file_cache` 不影响这个选择**。

### 4.3 proxy_cache 是内容层

| 层 | 指令 | 缓存对象 | 失效条件 |
|---|---|---|---|
| 元数据/fd | `open_file_cache*` | fd + stat 结果 | `valid` / `inactive` / reload |
| 内容 | `proxy_cache` / `fastcgi_cache` | 响应体 | `proxy_cache_valid` / purge / `X-Accel-Expires` |
| 内核页缓存 | OS | 文件页 | 内存压力/落盘 |

**排障时的判断顺序**：

1. 内容不对 → 先查 `proxy_cache` 与上游头；
2. 内容对但旧（旧包）→ 查 `open_file_cache` 与 inode；
3. 首字节慢 → 查 `valid` 到期后的 stat 抖动、页缓存是否被驱逐。

---

## 五、配置模板

```nginx
# 主配置
worker_processes      auto;
worker_rlimit_nofile  65535;      # 至少 (open_file_cache max + 连接数*2 + 512) * 1

events {
    worker_connections 8192;
}

http {
    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    sendfile_max_chunk  512k;

    # 静态资源：元数据缓存
    open_file_cache          max=20000 inactive=60s;
    open_file_cache_valid    60s;
    open_file_cache_min_uses 2;
    open_file_cache_errors   on;

    server {
        listen 443 ssl;
        server_name static.example.com;

        root /var/www/app;

        # 带 hash 的静态资源，浏览器长缓存 + 不缓存内容
        location ~* \.(?:js|css|woff2?|png|jpg|jpeg|gif|svg|ico)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
            access_log off;
            try_files $uri =404;
        }

        # index.html 不缓存，保证秒级生效
        location = /index.html {
            add_header Cache-Control "no-cache";
            expires -1;
        }

        # 会被应用写入的目录：关掉元数据缓存，避免 size/内容错乱
        location /export/ {
            open_file_cache off;
        }
    }
}
```

### 5.1 发布脚本里必须有的两步

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1) 同步静态资源（先传 hash 文件，最后传 index.html，减少中间态）
rsync -az --delete \
      --exclude='index.html' \
      /build/dist/ /var/www/app/
rsync -az /build/dist/index.html /var/www/app/index.html

# 2) 清空元数据缓存：reload 让新 worker 起来（缓存为空）
nginx -t && nginx -s reload

# 3) 验收：确认没有 deleted inode 残留
sleep 2
lsof +L1 2>/dev/null | grep -c nginx || true
```

> `nginx -s reload` 的结果不是「立刻清空」，旧 worker 会在处理完存量连接后退出。要精确确认可以看 `ps -ef | grep 'nginx: worker'` 的 pid 数量在下降。

---

## 六、Java 侧：Nginx 与 Spring Boot 的分工

### 6.1 谁该服务静态资源

| 场景 | 建议 |
|---|---|
| 纯静态前端（Vue/React 构建产物） | Nginx 直接 `root`，Java 不参与 |
| Java 后端内置静态资源（Swagger、Actuator） | 走 Java，但 Nginx 可以前置缓存 |
| 需要鉴权的下载（文件/报表） | Java 输出，Nginx 用 `X-Accel-Redirect` 内核发送 |
| 大文件下载 | Nginx `internal` location + `X-Accel-Redirect`，避免 Java 占线程 |

### 6.2 `X-Accel-Redirect` 的代码与 Nginx 配置

Java 只做鉴权、返回一个内部重定向头，实际数据由 Nginx 发：

```java
@GetMapping("/files/{id}")
public ResponseEntity<Void> download(@PathVariable Long id, @AuthenticationPrincipal User user) {
    ReportMeta meta = reportService.getOwned(id, user.getId());   // 权限校验

    // 内部路径必须落在 Nginx 的 internal location 里
    String internalPath = "/_protected/reports/" + meta.getRelativePath();

    return ResponseEntity.ok()
            .header("X-Accel-Redirect", internalPath)
            .header("Content-Disposition", "attachment; filename=\"" + meta.getFileName() + "\"")
            .header("Content-Type", "application/octet-stream")
            .build();
}
```

```nginx
location /_protected/ {
    internal;
    alias /data/reports/;        # 注意 alias 与 root 的路径拼接差异
    # 大文件走 aio，避免 worker 阻塞
    aio threads;
    # 这个目录是应用写的，别缓存元数据
    open_file_cache off;
}
```

要点：

- `internal` 保证外部不能直接访问 `/_protected/...`；
- `alias` 会替换匹配到的 location 前缀，`root` 是追加 —— 用错会 404；
- `X-Accel-Redirect` 的值要做**路径规范化**（`..` 不能出现），否则是目录穿越漏洞；
- 这类目录会被应用持续写入，`open_file_cache off` 更安全。

### 6.3 Java 侧的「对应物」：为什么应用内不需要做这件事

Spring Boot 的 `ResourceHttpRequestHandler` 每次请求都会 `Resource.getInputStream()`，对 `ClassPathResource` 是从 jar 里读（几乎都在内存），对 `FileSystemResource` 是重新打开文件。**在 Java 进程里缓存 fd 的收益远小于 Nginx，且很难安全处理文件替换**，所以常见架构是：

```
浏览器 → Nginx（静态资源 + open_file_cache）→ Java（仅 API）
```

把静态资源完全交给 Nginx，是 Java 侧"避免自己实现缓存"的正确选择。

### 6.4 一个 Java 侧的常见冲突：`server.tomcat.max-swallow-size` 之类无关，真正相关的是

- Spring Boot 的 `spring.web.resources.cache.cachecontrol.*` 只影响 HTTP 头，不影响 Nginx 的元数据缓存；
- 如果你在 Nginx 后面放了 Spring Boot 的 `index.html`（`spring.web.resources.static-locations` 指向外部目录），而 Nginx 又开了 `open_file_cache` 指向同一目录 → **两边都会看到自己的缓存**，排查时务必确认「这个响应到底谁发的」：看 Nginx access log 还是 Tomcat access log。

---

## 七、观测：怎么知道缓存到底有没有用

### 7.1 syscall 对比

```bash
# 找一个 worker pid
PID=$(pgrep -f 'nginx: worker' | head -1)

# 统计 10 秒内 openat / fstat / sendfile 的次数
timeout 10 strace -f -c -e trace=openat,fstat,newfstatat,sendfile -p $PID
```

开缓存前后的量级差就是收益。**如果 `openat` 数量 ≈ 请求数，说明缓存没命中**——多半是 `min_uses` 太高或文件太分散。

### 7.2 fd 数量

```bash
for p in $(pgrep -f 'nginx: worker'); do
  echo "$p $(ls /proc/$p/fd | wc -l)"
done
```

### 7.3 命中率没有内置指标

Nginx 的 `open_file_cache` **不暴露命中率指标**（`stub_status` 也没有）。可行的办法：

- 用 `strace -c` 采样估算；
- 对比开/关缓存时 `worker_cpu_usage` 与 QPS 上限；
- 用 eBPF（`bpftrace`）挂钩 `sys_enter_openat` 按 pid 统计；
- 线上压测：静态资源 3 万 QPS（见 `ebpf-java-application-observability-deep-practice.md` 的 off-CPU 思路，openat 是内核路径，同理可看）。

### 7.4 告警建议

| 指标 | 阈值 | 含义 |
|---|---|---|
| 单 worker fd 数 | > `max` 的 80% | 缓存/FD 上限逼近 |
| `lsof +L1` 中 nginx 条目数 | > 100 | 旧 inode 泄漏（发布频繁） |
| 静态资源 5xx 中 404 比例突增 | 基线 + 5% | 负缓存/发布顺序问题 |
| 静态资源 P99 TTFB | 基线 + 50% | valid 到期 stat 抖动 / 页缓存驱逐 |

---

## 八、面试常见追问

**Q1：`open_file_cache` 缓存什么？和 `proxy_cache` 区别？**
缓存「路径 → fd + stat 元数据」，以及（开了 errors 时）失败结果。不缓存响应体。`proxy_cache` 缓存响应体，属于内容层。二者正交，可以同时开。

**Q2：`open_file_cache_valid` 到了会重新打开文件吗？**
不会重新 `openat`，而是对已持有 fd 做 `fstat`，比对 `size/mtime/ino`；发现变了才重新打开（并更新节点）。所以它是「惰性校验」而不是「过期淘汰」。

**Q3：`open_file_cache_min_uses` 是什么意思？**
`inactive` 期间内访问次数达到该值时，fd 才会被保留；达不到则在 `inactive` 到期时关闭 fd（节点信息仍可能保留）。默认 1。

**Q4：开了以后为什么改文件不生效？**
因为缓存里保存的是旧 fd/旧 stat，`valid` 未到期就继续服务旧内容；且文件被替换（rename）后旧 inode 仍被引用。解决：发布后 `nginx -s reload`，或把 `valid` 调小（代价是 stat 变多）。

**Q5：为什么 fd 数量翻了几倍？**
`open_file_cache` 是**每个 worker 一份**。`max` 是每个 worker 的条目数，所以常驻 fd 上界 ≈ `worker_processes × max`。再叠加连接 fd（上游 + 客户端）。

**Q6：`open_file_cache_errors on` 有什么副作用？**
会缓存 ENOENT/403 等错误，意味着**新建文件在被负缓存的时间窗口内仍然 404**。发布系统「先传 index 再传资源」或「先传资源再传 index」的顺序问题都会被它放大，必须配合 reload。

**Q7：Nginx 的 `sendfile` 和 `open_file_cache` 有冲突吗？**
不冲突，反而互补：`sendfile` 需要一个 fd，缓存 fd 省掉了每次 `openat`。但注意 `sendfile` 按 fd 的 `size` 发送，若文件被追加而缓存 stat 过期，会发送旧长度——所以不要把缓存指向持续写入的目录。

**Q8：为什么用 `lsof +L1` 能看出磁盘泄漏？**
`+L1` 列出「链接数为 0 但被进程打开」的文件。Nginx 缓存持有旧 fd → 文件 unlink 后 inode 不释放 → 磁盘空间不回落。reload/重启 worker 后消失。

**Q9：这个缓存对「小文件多」和「大文件少」哪个收益大？**
小文件多收益大：syscall 成本与文件大小无关，请求数才是乘数。大文件（GB 级）的瓶颈在带宽和 page cache，`openat` 的开销可以忽略，但缓存 fd 也没坏处。

---

## 九、小结

- `open_file_cache` 是**元数据/fd 缓存**，不是内容缓存；它把每个请求的 `openat+fstat` 变成内存查表；
- 五个指令里，真正决定行为的是 `valid`（多久校验）、`inactive`（多久淘汰）、`min_uses`（是否保活 fd）、`max`（每 worker 条目上限）；
- 三个高频事故：发布后旧 inode 继续服务 / 负缓存导致新文件 404 / 每 worker 缓存导致 fd 翻倍；
- 发布流程里固定 `nginx -s reload`，并用 `lsof +L1` 检查旧 inode 残留；
- 静态资源交给 Nginx，Java 用 `X-Accel-Redirect` 只做鉴权与授权，两边边界清晰；
- 观测重点：`openat` syscall 量级、每 worker fd 数、404 比例、TTFB。

静态资源看起来是"最简单"的一层，但线上真正让人加班到凌晨的，往往是「为什么我发的新版本浏览器还在用旧 JS」。把 inode 和负缓存这两件事想明白，这个问题就从玄学变成了确定的时间窗口。
