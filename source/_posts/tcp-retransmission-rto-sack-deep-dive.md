---
title: 【网络深挖】TCP 重传机制全解析：RTO 估算、SACK、RACK-TLP 与 Java 应用尾延迟治理
date: 2026-12-04 08:10:00
tags:
  - TCP
  - 网络
  - 性能调优
  - Java
categories:
  - 网络
author: 东哥
---

# 【网络深挖】TCP 重传机制全解析

## 前言

一个真实的问题：某 Java 服务平均响应 12ms，P99 是 210ms，P999 是 410ms。GC 正常、数据库正常、CPU 30%，火焰图上看不到热点。

答案往往藏在内核计数器里：

```bash
nstat -az | grep -E "TcpRetransSegs|TCPTimeouts|TCPSynRetrans"
TcpRetransSegs                  4821      0.0
TcpExtTCPTimeouts                391      0.0
TcpExtTCPSynRetrans               12      0.0
```

**391 次超时重传**。Linux 的 `TCP_RTO_MIN` 是 200ms —— 一次 RTO 超时，就是 200ms 的停顿。270ms 的 P99 抖动、410ms 的 P999，和这个数字完全对得上。

重传不是"网络故障"，它是 TCP 的正常自愈机制。但它对**尾延迟**的伤害极大，而且绝大多数应用层监控看不见。这篇文章从 RTO 的计算公式讲到 SACK/RACK，再讲怎么在 Java 侧定位和治理。

---

## 一、RTO 是怎么算出来的

RFC 6298 定义的算法，Linux 实现至今遵循：

```
第一次测量： SRTT = R,  RTTVAR = R/2
后续测量：   RTTVAR = (1 - β) × RTTVAR + β × |SRTT - R|
             SRTT   = (1 - α) × SRTT   + α × R
             RTO    = SRTT + max(G, K × RTTVAR)

α = 1/8, β = 1/4, K = 4, G = 时钟粒度
RTO 下限 = 200ms（TCP_RTO_MIN），上限 = 120s（TCP_RTO_MAX）
```

关键点：

1. **RTO 不是"平均 RTT"**，而是"平均 + 4 倍偏差"，是一个悲观上界。RTT 抖动越大，RTO 越大。
2. **下限 200ms 是硬编码**（`TCP_RTO_MIN = 200ms`，早期版本 1s）。也就是说，哪怕你的 RTT 只有 0.5ms，一次超时重传也要等 200ms。这就是机房内网也能出现 200ms 毛刺的原因。
3. **重传后 RTO 指数退避**：200ms → 400ms → 800ms → 1.6s …（`tcp_retries2` 默认 15 次，累计约 15 分钟才放弃）。
4. **Karn 算法**：重传过的报文不参与 RTT 采样，避免"到底 ACK 的是哪一次"的歧义。这也是为什么丢包后 RTO 会"僵"在一个较高的值。

### 1.1 时间戳选项（TSopt）为什么重要

没有时间戳时，RTT 采样粒度受 ACK 合并影响，一次 ACK 可能确认多个段，采样会失真。开启 `net.ipv4.tcp_timestamps=1`（默认开）后，每个段带发送时间戳，接收端原样回显（TSecr），可以精确采样，也让 **PAWS**（防序号回绕）成为可能。

副作用：时间戳会暴露主机 uptime（约 1ms 精度），有轻微指纹风险；且在 NAT/中间设备上偶尔会被改写导致 RTT 异常。生产环境不要关它。

---

## 二、三种"发现丢包"的路径

TCP 不是只有"超时"才知道丢包。按快慢排序：

### 2.1 快速重传（Fast Retransmit）

接收端收到乱序段时，立刻重复发送最后一个连续 ACK（dup ACK）。发送端收到 **3 个 dup ACK** 就认为中间那段丢了，立即重传，不等 RTO。

这是最常见的恢复路径，代价是 **1 个 RTT** 而不是 200ms+。

### 2.2 SACK（选择性确认）

没有 SACK 时，发送端只知道"某段之前都收到了"，一次只能重传一个段，一个窗口丢 10 个包就要 10 个 RTT。

有 SACK 后，接收端在 ACK 里附带"我已经收到这些区间"（SACK block，最多 4 个），发送端一次就能把所有空洞补齐。

```bash
# 确认开启
sysctl net.ipv4.tcp_sack      # 1
sysctl net.ipv4.tcp_dsack     # 1，DSACK 用于识别伪重传
```

**DSACK** 是 SACK 的扩展：如果接收端收到的段是重复的，它会告诉发送端"这段我早有了"。发送端据此判断"我刚才的重传是多余的"（spurious retransmission），可以撤销拥塞窗口缩减 —— 这对乱序链路（多路径、bonding）非常关键。

### 2.3 RACK-TLP（RFC 8985）

现代 Linux（4.4+）默认开启 `tcp_recovery=1`（RACK）：

- **RACK**：不再用"3 个 dup ACK"计数，而是用**时间**判断。如果某个段发出后已经过了 `SRTT + 偏差`，而序号更大的段已被 SACK，就判定它丢了。
- **TLP（Tail Loss Probe）**：在 RTO 到期前（`PTO = 2 × SRTT`，有上限）主动发一个探测包（新数据或重传最后一个段），强制对端产生 ACK，从而触发快速恢复，**避免直接掉进 200ms 的 RTO**。

TLP 是尾延迟治理的关键：它把"窗口尾部丢包"的恢复时间从 200ms 降到约 2×RTT。

```bash
sysctl net.ipv4.tcp_recovery      # 1 = RACK
sysctl net.ipv4.tcp_early_retrans # 3 = 启用 TLP + ER
```

---

## 三、重传的观测手段

### 3.1 内核计数器

```bash
nstat -az | grep -Ei "retrans|timeout|sack|reorder"
```

| 计数器 | 含义 | 异常信号 |
|---|---|---|
| `TcpRetransSegs` | 重传段总数 | 占 `OutSegs` > 0.5% 需关注 |
| `TcpExtTCPTimeouts` | RTO 超时次数 | **任何非零都值得看**（每次 ≥200ms） |
| `TcpExtTCPSynRetrans` | SYN 重传 | 建连失败/防火墙丢 SYN |
| `TcpExtTCPSpuriousRTOs` | 伪超时 | 高说明 RTT 估计失效或链路乱序严重 |
| `TcpExtTCPFastRetrans` | 快速重传次数 | 正常丢包恢复 |
| `TcpExtTCPLostRetransmit` | 重传又丢了 | 链路质量差 |
| `TcpExtTCPOFOQueue` | 乱序队列 | 高说明乱序，非真丢包 |

`ss -ti` 能看到单连接的细节：

```bash
ss -tin dst 10.0.3.17:8080
# cubic wscale:7,7 rto:204 rtt:1.2/0.6 ato:40 mss:1448
#   retrans:0/37 retrans_total:37
#   unacked:2 sacked:5 lost:1
```

`retrans:当前/累计`、`lost:`（被 RACK 判定丢失但还没重传的段）、`sacked:` 都很直观。

### 3.2 tcpdump 判定

```bash
tcpdump -i eth0 -nn 'tcp port 8080' -w /tmp/t.pcap
# 判据：同一个 seq 出现两次，且第二次不带新数据 → 重传
```

**注意 offload 陷阱**：开启 TSO/GRO 时，抓包点看到的是"超大片"（几十 KB），重传判断会失真。做严谨分析前要在抓包侧关闭 offload，或直接在交换机镜像口抓。

---

## 四、五类归因：不是所有重传都是"网络丢包"

| 归因 | 特征 | 判据 |
|---|---|---|
| 真实链路丢包 | `TcpRetransSegs` 高、`TCPTimeouts` 高、RTT 正常 | 交换机/云网络侧丢包统计、`tc -s` |
| 乱序导致伪重传 | `TCPOFOQueue` 高、`SpuriousRTOs` 高 | 多路径 ECMP、bonding、云 SLB |
| 接收窗口为零 | `ss` 显示 `rwnd:0`、应用不读 | Java 侧消费慢/线程池打满 |
| conntrack/NAT 表满 | 新连接丢 SYN、已有连接随机断 | `dmesg | grep conntrack`、`nf_conntrack_count` |
| 中间设备限速/清洗 | 固定时间点丢包、特定端口 | 安全组、云 WAF、DDoS 清洗 |

**最容易误判的是第二类**：ECMP 多路径下报文走不同链路，RTT 差几毫秒就会乱序。此时 Wireshark 显示大量"重传"，但其实是 DSACK 可识别的伪重传。治理方向不是"修网络"，而是开启 RACK + DSACK，让内核别误判。

---

## 五、Java 应用侧的联动

### 5.1 连接超时与 SYN 重传

建连时丢 SYN，内核会按 1s、2s、4s… 重试（由 `tcp_syn_retries=6` 控制，累计约 127s）。但 Java 客户端的 `connectTimeout` 通常设为 1s：

```java
// connectTimeout=1000ms 意味着：第一次 SYN 丢了就直接抛异常
HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(1))
    .build();
```

内网跨可用区丢 SYN 概率很低，但一旦发生，用户看到的是"偶发连接超时"。若 SLA 允许，把 `connectTimeout` 设到 3s，可以覆盖前两次 SYN 重传（1s + 2s）。

### 5.2 读超时必须大于 RTO

```java
// ❌ readTimeout=1500ms + 一次 RTO 200ms 叠加两次重传=800ms，仍可能超时
// ✅ 给"一次 RTO + 一次快速恢复"留余量
RequestConfig.custom()
    .setConnectTimeout(3000)
    .setSocketTimeout(5000)
    .setConnectionRequestTimeout(500);
```

经验公式：**读超时 ≥ 3 × P99 服务耗时，且 ≥ 2 × (RTO + RTT × 重试次数)**。低于这个值，网络自愈能力还没生效，客户端已经放弃了 —— 而且放弃会产生"重试风暴"，把本来只是轻微丢包的服务打挂。

### 5.3 幂等与重试预算

重传是 TCP 层的，应用无感；但**超时重试是应用层的**，会造成重复请求。两者叠加时，一个 200ms 的 RTO 就能触发应用重试，形成放大：

```java
// 用 Resilience4j 给重试加预算，避免重试风暴
RetryConfig config = RetryConfig.custom()
    .maxAttempts(2)
    .waitDuration(Duration.ofMillis(100))
    .retryExceptions(IOException.class)
    .ignoreExceptions(BusinessException.class)
    .build();
```

配套必须有幂等键（`Idempotency-Key` header + 服务端去重表），否则"网络抖动"会变成"重复下单"。

### 5.4 尾延迟的观测口径

应用层只看 `http_client_requests_seconds` 的 P99 是不够的，要把网络指标关联进来：

```java
// Micrometer 自定义指标：把重传次数打到时间序列上
MeterRegistry registry;
Gauge.builder("node.tcp.retrans.segs", () -> readLong("/proc/net/snmp", "Tcp", "RetransSegs"))
     .tag("host", hostname)
     .register(registry);
```

然后在 Grafana 里把"服务 P99"与"节点重传率"放同一张图 —— 如果两者同步抖动，就不用再怀疑代码了。

---

## 六、调优清单

| 参数 | 默认 | 说明 |
|---|---|---|
| `tcp_sack` | 1 | 必须开，否则一次只能补一个空洞 |
| `tcp_dsack` | 1 | 识别伪重传，乱序链路必备 |
| `tcp_recovery` | 1 | RACK，基于时间的丢包检测 |
| `tcp_early_retrans` | 3 | TLP + ER，把尾部丢包恢复从 RTO 降到 2×RTT |
| `tcp_retries2` | 15 | 超时重传总次数，约 15 分钟；内网可降到 8 |
| `tcp_syn_retries` | 6 | 建连重试，约 127s；内网可降到 3（约 7s） |
| `tcp_rto_min` | 200ms | **不建议改**，调小会在抖动链路上制造伪重传 |
| `tcp_thin_linear_timeouts` | 0 | 长肥管道（卫星/跨洋）可开 |
| `initcwnd` | 10 | 短连接多的服务可提到 10~12，减少慢启动 |

改 `tcp_rto_min` 是最常见的"民间偏方"，也是坑最多的：把它改成 50ms，在 RTT 抖动大的链路上会大量误判丢包 → 伪重传 → 拥塞窗口被砍 → 吞吐反而下降。**正确做法是让 RACK 用时间判断，而不是把 RTO 下限压低。**

---

## 七、生产踩坑

**坑 1：把重传当网络故障，疯狂扩容。**
重传 0.3% 在跨可用区链路上完全正常（云厂商 SLA 通常不承诺 0 丢包）。盲目加机器只会让连接数更多、丢包更分散。

**坑 2：只看平均值。**
平均 RTT 1.2ms 很漂亮，但 `RTTVAR` 大意味着 RTO 被拉高。要看 P99 与 `TcpExtTCPTimeouts`，而不是平均值。

**坑 3：容器里看不到宿主的计数器。**
`/proc/net/snmp` 在容器 netns 里是**该 netns 的**统计，veth 上的丢包可能记在宿主侧。排查要同时看两端（pod 与 node）。

**坑 4：keepalive 与 TCP 重传混淆。**
`tcp_keepalive_time` 默认 7200s，它探测的是"连接是否还活着"（对端进程消失），与丢包重传完全是两套机制。把 keepalive 调小救不了"偶发 200ms 抖动"。

**坑 5：`TIME_WAIT` 与重传无关。**
TIME_WAIT 多说明短连接多、主动关闭方多，它不影响重传。有人为了"减少 TIME_WAIT"改 `tcp_tw_reuse`，结果在 NAT 环境造成连接串话 —— 这两件事必须分开治理。

**坑 6：HTTP/2 多路复用放大单连接丢包影响。**
HTTP/2 把几十个请求压到一条 TCP 连接上，一旦这条连接进入 RTO，**所有流一起卡 200ms**（队头阻塞）。这是 HTTP/2 在高丢包率链路上不如 HTTP/1.1 多连接的根本原因。解法是：限制单连接并发流数，或直接用 HTTP/3（QUIC 在用户态做重传，一个流丢包不阻塞其它流）。

---

## 八、面试追问

**Q1：RTO 最小为什么是 200ms？**
历史上是 1s（RFC 1122），Linux 后来降到 200ms（`TCP_RTO_MIN`）。它决定了"最坏情况下无反馈多久"，再小会在 RTT 抖动时误判丢包。所以内网出现 200ms 毛刺，第一反应应该查超时重传，而不是查 GC。

**Q2：快速重传为什么要等 3 个 dup ACK，不是 1 个？**
因为 1~2 个 dup ACK 可能只是轻微乱序，等 3 个能显著降低伪重传概率。代价是恢复慢一点。RACK 出现后用时间判断，本质上是把这个"计数阈值"换成了"时间阈值"，更适应高带宽链路。

**Q3：SACK 最多 4 个 block，丢了 10 个段怎么办？**
一个 RTT 补 4 个，需要 3 个 RTT。这也是为什么"高丢包 + 大窗口"场景下，TCP 恢复很慢。QUIC 的 ACK 帧可以带更多区间，且支持更灵活的恢复。

**Q4：为什么重传过的报文不参与 RTT 采样？**
Karn 算法：重传后收到的 ACK 无法确定对应原始发送还是重传，采样会产生歧义，导致 RTO 计算失真。现代实现用时间戳（TSopt）绕过了这个限制，有 TSopt 时可以精确采样。

**Q5：TLP 和 RTO 的区别？**
TLP 是"提前探测"，在 RTO 到期前（约 2×SRTT）发一个包，逼出 ACK，从而进入快速恢复；RTO 是"超时兜底"，代价是至少 200ms 且会指数退避。TLP 让尾部丢包的恢复时间下降一个数量级。

**Q6：HTTP/3 是怎么解决这个问题的？**
QUIC 在用户态实现丢包检测与重传，每个 stream 独立排序，一个流丢包不阻塞其它流；同时有更精细的 ACK 区间和 PTO（Probe Timeout），不需要等 200ms 的 RTO 下限。代价是 UDP 可能被中间设备限速/拦截。

---

## 总结

- 重传是 TCP 的自愈机制，但**每一次 RTO 都是 ≥200ms 的停顿**，是尾延迟的隐形杀手。
- RTO = SRTT + 4×RTTVAR，下限 200ms；重传后指数退避。
- 恢复有三条路径：快速重传（3 dup ACK）、SACK（一次补多个空洞）、RACK-TLP（基于时间 + 提前探测）。
- 观测靠 `nstat` 的 `TCPTimeouts`/`TCPSynRetrans`/`SpuriousRTOs` 与 `ss -ti` 的 `retrans/rto/lost`。
- Java 侧要保证 **connectTimeout 覆盖 SYN 重传、readTimeout 覆盖 RTO、重试有幂等与预算**。
- 别乱调 `tcp_rto_min`；要减少 RTO 依赖，靠 RACK/TLP，或者换 HTTP/3。
