---
title: 【性能调优】Linux tc 与 netem 流量整形深度实战：延迟注入、带宽限制与网络抖动归因
date: 2026-11-30 08:00:00
tags:
  - Java
  - Linux
  - 性能调优
  - tc
  - netem
  - 混沌工程
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】Linux tc 与 netem 流量整形深度实战

## 前言

做 Java 后端久了，总会遇到这类问题：

- 联调环境一切正常，上了生产就偶发 P99 飙到 2s，抓包看单个请求的 RTT 忽高忽低；
- 客户端在弱网下频繁超时重试，服务端日志却显示"处理只花了 8ms"；
- 想验证超时、重试、熔断参数配得对不对，但没法在机房里"制造"一个 200ms 延迟 + 1% 丢包的网络。

真正的答案往往不在应用层，而在内核的**流量控制（traffic control，tc）**子系统里。`tc` + `netem` 是 Linux 上"人为制造网络故障"和"定位网络抖动"最直接的工具：它既能给混沌工程提供可控的故障注入，也能解释为什么某些机器的 TCP 表现和别的机器不一样。

这篇文章从 tc 的三层模型讲到 netem 的实现细节，给出可直接复制的命令模板，重点讲那些"照着文档敲却在生产上翻车"的坑，最后落到 Java 侧的超时参数与观测指标。

## 一、先建立模型：qdisc / class / filter

内核的流量控制是**排队规则（queueing discipline）**驱动的。所有出方向的包，在交给网卡驱动之前，都会先进入某个 qdisc 的队列，由 qdisc 决定"什么时候发、发哪个"。

```
应用 write() → TCP/IP 协议栈 → [ qdisc 队列 ] → 网卡驱动 → 硬件
                                    ↑
                              class / filter 决定入哪个队列
```

三层结构：

| 层 | 作用 | 典型对象 |
|---|---|---|
| qdisc | 队列本身，决定排队与出队策略 | `pfifo_fast`、`fq_codel`、`netem`、`tbf`、`htb` |
| class | 只在**可分类 qdisc**（htb、prio）内部存在，形成树 | `htb class 1:10` |
| filter | 决定一个包进入哪个 class | `u32`、`flower`、`fw`、`bpf` |

三条必须先记住的规则：

1. **tc 主要作用于出方向（egress）**。入方向（ingress）需要挂一个特殊的 `ingress` qdisc，再用 `mirred` 把包重定向到 `ifb` 虚拟设备上整形——因为内核不能在"包已经到达"之后再决定它的到达时间。
2. **一个网卡的 root 只能挂一个 qdisc**。所以"既要限速又要加延迟"必须用 `htb`（分类）+ 子 qdisc `netem` 的组合，不能两条 `tc qdisc add ... root` 叠着敲。
3. **重启即失效**。tc 配置不持久化，要么写 systemd unit / `networkd-dispatcher` 脚本，要么由混沌平台在实验开始时下发、结束时清理。

查看当前状态：

```bash
tc qdisc show dev eth0
# qdisc fq_codel 0: root refcnt 2 limit 10240p flows 1024 quantum 1514 target 5ms interval 100ms ...
tc -s qdisc show dev eth0     # -s 带统计：sent/backlog/drops/overlimits
```

现代发行版默认 root qdisc 基本是 `fq_codel`（systemd 的 `net.core.default_qdisc` 决定）。这点很重要：**你敲 `tc qdisc add dev eth0 root netem ...` 时，是替换掉 fq_codel，而不是叠加**。测完一定要 `tc qdisc del dev eth0 root` 恢复，否则会一直用 `netem` 的单一 FIFO 队列，牺牲掉 fq_codel 的抗 bufferbloat 能力。

## 二、netem：把网络故障变成参数

`netem`（network emulator）是一个"可以扭曲时间的 qdisc"：它给每个包打上"应当何时发出"的时间戳，然后按时间顺序出队。

### 2.1 能力清单

| 参数 | 含义 | 注意 |
|---|---|---|
| `delay 100ms` | 固定延迟 | 可加抖动 `100ms 20ms` |
| `distribution normal\|uniform\|pareto\|pareto64` | 抖动分布 | 不写默认是均匀/正态的近似，真实网络更接近 pareto |
| `loss 1%` | 随机丢包 | 可加相关性 `loss 1% 25%`（25% 概率延续上一次结果，模拟突发丢包） |
| `duplicate 0.5%` | 复制包 | 会触发对端重复 ACK |
| `reorder 25% 50%` | 乱序 | **必须配合 delay 使用**，否则没有"可乱"的队列 |
| `corrupt 0.1%` | 位翻转 | 校验失败后表现为丢包 |
| `rate 10mbit` | 限速 | 内部用令牌桶，粒度较粗 |
| `limit 1000` | 队列长度（包数） | **默认 1000，这是最大的坑，见下** |
| `gap N` | 每包额外插入 N 字节 | 用于制造 MTU 相关的边界 |

典型命令：

```bash
# 100ms ± 20ms 正态抖动 + 1% 丢包
tc qdisc add dev eth0 root netem delay 100ms 20ms distribution normal loss 1%

# 模拟跨洲链路：250ms 延迟 + 0.5% 丢包 + 0.1% 重复
tc qdisc add dev eth0 root netem delay 250ms 10ms loss 0.5% duplicate 0.1%

# 弱网 + 乱序（必须先有延迟）
tc qdisc add dev eth0 root netem delay 50ms 10ms reorder 25% 50%
```

### 2.2 最大的坑：`limit` 引起的"额外丢包"

`netem` 是一个**真实队列**，队列满了就丢包。默认 `limit 1000` 个包。做限速实验时：

```bash
tc qdisc add dev eth0 root netem rate 5mbit
```

如果链路本身有很多并发连接（比如 200 个 keep-alive 连接在推数据），1000 个包（约 1.5MB）瞬间塞满，于是你在"限速 5mbit"之外，额外得到了大量丢包——实验结论完全失真：你以为是带宽不足导致超时，其实是队列溢出。

**正确做法**：限速用 `tbf` 或 `htb`，或者显式放大 `netem` 的 limit：

```bash
tc qdisc add dev eth0 root handle 1: netem delay 100ms limit 100000
tc qdisc add dev eth0 parent 1:1 handle 10: tbf rate 5mbit burst 64kbit latency 400ms
```

### 2.3 tbf 的 burst 必须按 BDP 算

`tbf`（token bucket filter）是最常用的限速 qdisc：

```bash
tc qdisc add dev eth0 root tbf rate 10mbit burst 32kbit latency 400ms
```

`burst` 太小是第二个高频坑。令牌桶的语义是"桶里有多少令牌，就能一次性突发多少字节"。TCP 的发送窗口往往远大于 32KB：

- 一条 RTT=40ms、10mbit 的链路，BDP = 10Mbit × 0.04s = 50KB；
- 若 `burst` 只有 32KB，超过部分全部被判超限丢弃（`overlimits`），TCP 退回拥塞避免，吞吐可能只有标称值的 1/3。

经验公式：`burst ≈ rate × RTT`，再留 2 倍余量。千兆网内网 RTT 通常 <1ms，但**不要按 0 算**——至少给 32KB。

```bash
# 100mbit + RTT 20ms → BDP ≈ 250KB，burst 给 320kbit
tc qdisc add dev eth0 root tbf rate 100mbit burst 320kbit latency 400ms
```

### 2.4 htb：分类 + 每类独立整形

真实场景往往是"只给某个下游服务限速"：

```bash
tc qdisc add dev eth0 root handle 1: htb default 30
tc class add dev eth0 parent 1: classid 1:1  htb rate 1gbit ceil 1gbit
tc class add dev eth0 parent 1:1 classid 1:10 htb rate 10mbit ceil 20mbit
tc class add dev eth0 parent 1:1 classid 1:30 htb rate 100mbit ceil 1gbit

# 目标端口 8080 的流量进 1:10，其余走 default 1:30
tc filter add dev eth0 protocol ip parent 1:0 prio 1 u32 \
  match ip dport 8080 0xffff flowid 1:10
```

注意 `rate` 是保证带宽、`ceil` 是上限：`rate` 之和不要超过父类带宽，否则 htb 会在内部"借带宽"，实际分配和你算的不一样。

### 2.5 ingress：入方向整形

入方向没有天然队列，标准做法是重定向到 `ifb`：

```bash
modprobe ifb
ip link set ifb0 up
tc qdisc add dev eth0 handle ffff: ingress
tc filter add dev eth0 parent ffff: protocol ip u32 \
  match u32 0 0 action mirred egress redirect dev ifb0
tc qdisc add dev ifb0 root netem delay 100ms
```

代价是每个包多一次设备跳转，吞吐会下降。**压测时不要用它，只在功能验证/故障注入时用。**

## 三、容器与 K8s：tc 到底作用在哪一段

这是最容易搞错的部分。容器里的 `eth0` 是一对 veth 的一端，另一端挂在宿主机（或 CNI 网桥）上。

```
容器进程 → 容器 netns eth0 → veth pair → host 侧 vethX / cni0 → 物理网卡
```

结论：

- 在**容器内**对 `eth0` 做 `netem delay`，影响的是**容器发出的包**（以及该 netns 内看到的出方向），这正好是"模拟客户端网络差"的正确位置；
- 想模拟"服务端返回慢"，要在容器的**入方向**做（ingress + ifb），或者在宿主机 veth 的对端做 egress；
- 在宿主机对其他容器做 tc，需要准确的 veth 名字（`ip -d link show` 里能看到 `veth` 和 peer ifindex），Container ID 变化后名字会变，**不要写死**。

K8s 环境一般不用手工 tc，而用 chaos-mesh 的 `NetworkChaos`：

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: delay-payment-svc
spec:
  action: delay
  mode: one
  selector:
    namespaces: [prod]
    labelSelectors:
      app: payment-service
  delay:
    latency: "200ms"
    jitter: "50ms"
    correlation: "50"
  direction: to
  duration: "5m"
```

但要知道它底层做的还是 tc（大多数实现用 `tc netem` + iptables 分类），所以上面所有坑同样适用。

## 四、让实验数据可信：四个前提

1. **关掉网卡 offload**。TSO/GSO/GRO 会让"包"的边界和实际不符，`netem` 看到的是 64KB 的"超级包"，延迟与丢包的分布会被抹平。做精确实验前：

   ```bash
   ethtool -K eth0 tso off gso off gro off
   ```

   实验后记得开回来（关掉会显著增加 CPU 开销）。

2. **确认没被其他 qdisc 覆盖**。`tc qdisc show` 看 root 是不是你挂的那个；Docker/K8s 的网络插件有时会自己加规则。

3. **一次只改一个变量**。延迟、丢包、带宽同时加，最后无法归因。混沌实验矩阵应该这样排：

   | 实验 | 参数 | 观察目标 |
   |---|---|---|
   | 纯延迟 | 50/100/200/500ms | 超时阈值是否合理、连接池是否被打满 |
   | 纯丢包 | 0.1%/1%/5% | TCP 重传与重试风暴 |
   | 带宽 | 1/10/50mbit | 大响应体的流式背压 |
   | 抖动 | 20ms±50ms | 客户端 P99 分布形态 |
   | 乱序 | delay+reorder 10% | 协议栈 SACK 表现 |

4. **实验后必须清理**，并验证：

   ```bash
   tc qdisc del dev eth0 root
   tc qdisc show dev eth0   # 应恢复 fq_codel/noqueue
   ```

   我见过因为忘了删 netem 100ms，导致整批机器"发布后变慢"被排查了两天的案例。

## 五、观测：从 tc 统计到 Java 指标

### 5.1 tc 侧

```bash
tc -s qdisc show dev eth0
```

输出里四个字段最有价值：

- `sent`：出队包数；
- `backlog`：当前排队包数与字节数（**持续非 0 说明队列在堆积**）；
- `drops`：队列满丢弃（不是 netem 的 `loss`，而是真的溢出）；
- `overlimits`：令牌桶/速率超限次数（tbf/htb 才有）。

如果 `backlog` 长期增长，说明下游消费速度 < 上游生产速度，tc 只是把问题变成了延迟。

### 5.2 TCP 侧

```bash
ss -tin state established '( dport = :8080 )'
```

关注 `rtt`、`retrans`、`cwnd`、`snd_wnd`、`rcv_space`。丢包实验时 `retrans` 比例应与注入的丢包率量级一致；如果不一致，说明丢包发生在别处（比如 conntrack 表满、网卡 ring buffer 溢出，`ethtool -S eth0 | grep -i drop`）。

### 5.3 Java 侧

Java 应用不需要"感知 tc"，但需要**把网络症状映射到自己的指标**：

```java
// Micrometer：把连接池等待、请求耗时、重试次数放到同一张看板上
Timer.builder("http.client.duration")
     .tag("peer", "payment")
     .publishPercentiles(0.5, 0.95, 0.99)
     .publishPercentileHistogram()
     .register(registry)
     .record(() -> client.send(request, BodyHandlers.ofString()));
```

弱网实验时应重点看三件事：

1. **P99 与超时阈值的距离**。如果超时设 2s 而 P99 已经 1.8s，网络稍有抖动就会雪崩。
2. **重试放大**。1% 丢包 + 3 次重试，会把成功率从 99% 拉到接近 100%，但流量放大 1.02 倍；如果重试没有退避和预算，丢包 5% 时会放大 1.16 倍并叠加队列压力。
3. **连接池占用时间**。网络慢会让"借出-归还"的时间变长，池子被占满后表现为**应用层排队**，此时 CPU 和 GC 都是正常的——这是最容易被误判为"数据库慢"的场景。

## 六、五个面试追问

**Q1：tc 能作用于入方向吗？**
原生 qdisc 是出队机制，入方向只能挂 `ingress` qdisc 做"过滤 + 动作"（丢包、镜像），要真正整形必须 `mirred` 到 `ifb` 再在 ifb 的 egress 上排队。代价是多一次转发。

**Q2：netem 的 delay 会不会累积？**
不会。它记录的是包的入队时间 + 延迟得到"应当发出的绝对时间"，按时间堆出队，所以是"每包独立延迟"而不是"链路时延累加"。但在 `limit` 打满时，包会在队列中额外等待，测量到的延迟 = 注入延迟 + 排队延迟。

**Q3：为什么加了 netem 之后吞吐掉了，但我只加了延迟？**
因为你替换掉了 `fq_codel`：netem 内部是单一 FIFO（`limit` 个包），失去了按流排队和 AQM，长 RTT 下窗口增长会把队列填满，触发 drop-tail 丢包。解决：`netem` 只做延迟，外面套 `fq_codel`：

```bash
tc qdisc add dev eth0 root handle 1: netem delay 100ms limit 100000
tc qdisc add dev eth0 parent 1:1 handle 2: fq_codel
```

**Q4：`tbf` 和 `htb` 怎么选？**
单一速率限制用 `tbf`（简单、开销小）；需要分类、保证带宽、共享剩余带宽用 `htb`。`htb` 的 `rate`/`ceil` 语义必须分清：`rate` 是保证值，`ceil` 是借带宽上限。

**Q5：怎么证明线上抖动不是应用引起的？**
三段归因：①`ss -tin` 看 RTT 分布是否与应用耗时同相位；②`tc -s` 和 `ethtool -S` 看是否有队列溢出/网卡丢包；③应用侧用 `System.nanoTime()` 打点，把"发出请求"到"收到首字节"（TTFB）与"处理耗时"分开计时。若 TTFB 波动而处理稳定，问题在网络路径；两者同波动，才是应用。

## 七、总结

- tc 是内核的排队规则框架，**出方向为主**，一个 root qdisc，分类靠 class + filter；
- `netem` 是"可编程的坏网络"：延迟、抖动、丢包、乱序、限速都能参数化，但 `limit` 会造成额外丢包；
- 限速优先用 `tbf`/`htb`，`burst` 必须按 `rate × RTT` 给足，否则 overlimits 会毁掉实验结论；
- 容器的 veth 结构决定了"在哪一端做 tc"完全等价于"影响哪个方向"，K8s 里用 chaos-mesh 但别忘记它也是 tc；
- 实验可复现的前提是**关 offload、单变量、必清理**；
- 观测要串起来：`tc -s` → `ss -tin` → Java 的 P99/重试/连接池占用，才能把"网络慢"从"应用慢"里摘出来。

下次再遇到"偶发 P99 抖动"，先别改 JVM 参数，先敲一句 `tc -s qdisc show dev eth0`。
