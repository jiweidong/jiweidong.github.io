---
title: 【系统设计】在线状态（Presence）系统架构设计：百万长连接下的状态聚合、多端合并与弱网判定
date: 2026-12-02 08:20:00
tags:
  - Java
  - 系统设计
  - Redis
  - 长连接
  - IM
categories:
  - 系统设计
author: 东哥
---

# 【系统设计】在线状态（Presence）系统架构设计

## 面试官：IM 里的"在线/离线"小绿点，你会怎么设计？

很多人第一反应是"连上就写 Redis，断开就删掉"，然后面试官追问三句就崩了：

- 手机切后台、进电梯、地铁断网，TCP 连接没断但人已经不可达，你怎么判？
- 用户有手机、PC、iPad 三端，一端下线了，他算在线吗？
- 好友列表 3000 人，每个人上下线都要通知你，一次登录要扩散多少条消息？

"在线状态"看起来是个布尔值，实际上是**分布式系统里最典型的"弱一致 + 高写入 + 读扩散"问题**。这篇文章把它当成一个独立子系统来设计。

> 与站内 `im-system-architecture-design` 的分工：那篇讲消息链路（长连接网关、路由、消息可靠性、群聊扩散）；本文只钻 **Presence 状态本身**——怎么写、怎么判、怎么读、怎么扩散。

---

## 一、需求拆解：先把"在线"定义清楚

### 1.1 四种状态，而不是两种

| 状态 | 判定依据 | 语义 |
|---|---|---|
| `ONLINE` | 有心跳且前台活跃 | 可即时送达 |
| `AWAY` | 心跳正常但用户无操作超过 N 分钟 | 能收推送，但不保证即时看 |
| `BACKGROUND` | 移动端进程在后台（连接可能保活） | 只能走系统推送 |
| `OFFLINE` | 心跳超时 / 主动断开 | 存离线消息 |

只有 `ONLINE` 才适合做"实时音视频邀请""正在输入"这类强实时功能。把 `BACKGROUND` 当在线，是很多"消息已读但人没看到"投诉的根源。

### 1.2 三个必须写进设计文档的约束

1. **可接受的判定延迟**：下线感知允许 30~60s 的滞后（换取心跳成本下降），但上线必须秒级。
2. **多端语义**：任一设备在线即"人可能在线"，但业务需要知道"哪端在线"以决定推送策略。
3. **可见性**：状态是隐私数据。"隐身"不是把状态改成离线，而是**对特定观察者呈现不同视图**。

第 3 点最容易被忽略，也最容易在实现时推倒重来。

### 1.3 规模假设

- 100 万 DAU，峰值 60 万同时在线；
- 人均 1.8 台设备 → 约 108 万条设备级状态；
- 心跳周期 30s → 平均 **36k QPS** 心跳；
- 好友关系平均 200 人，峰值用户 5000 人。

后面所有设计都围绕这组数字。

---

## 二、状态模型：设备级写入，用户级读取

核心原则：**写入按设备，读取按用户**。

```
设备级（真实）:  (uid, deviceId) → { gwId, state, lastSeen, sessionEpoch }
用户级（派生）:  uid → merge(所有设备状态)
```

### 2.1 为什么不能直接存用户级

如果只有 `uid → online`，那么"手机关了但 PC 还开着"就无法表达；一端下线时你也不知道该不该把整体置为离线。多端合并必须保留设备维度。

### 2.2 合并规则

```java
public enum PresenceState { ONLINE, AWAY, BACKGROUND, OFFLINE }

// 设备优先级：桌面端 > 移动前台 > 移动后台
static final Map<String, Integer> DEVICE_RANK =
        Map.of("desktop", 3, "web", 2, "mobile", 1, "tablet", 1);

public static PresenceState merge(Collection<DevicePresence> devices, long now) {
    PresenceState best = PresenceState.OFFLINE;
    for (DevicePresence d : devices) {
        if (now - d.lastSeen() > OFFLINE_GRACE_MS) continue;   // 过期设备不参与
        if (d.state().ordinal() < best.ordinal()) best = d.state();  // 枚举按"越活跃越靠前"定义
    }
    return best;
}
```

注意"离线宽限"（`OFFLINE_GRACE_MS`，建议 60s）：设备最后心跳后 60s 内仍按原状态算，避免网络抖动导致状态闪烁。

---

## 三、存储选型：三种方案与一条现实结论

| 方案 | 结构 | 优点 | 致命问题 |
|---|---|---|---|
| A. 每用户一个 String + TTL | `SET p:{uid} json EX 60` | 简单，自动过期 | 多端互相覆盖；无法按设备下线 |
| B. 每用户一个 Hash | `HSET p:{uid} {deviceId} json` | 保留设备维度，可局部更新 | 单设备下线要等整 key 过期或主动删字段 |
| C. 设备级 ZSET + Hash | `ZADD beat ts uid:device` + `HSET p:{uid}` | 可批量清扫，能按时间窗口判定 | 内存开销大（2M 成员约 200~300MB） |

**现实结论：B + C 的组合。**

- **Hash 存状态**（读路径快，一次 `HMGET`/`HGETALL` 拿全设备）；
- **ZSET 存心跳时间**（清扫路径可按分数范围批量取，避免全量 `SCAN`）。

不要用 Redis 的 keyspace notification 做过期回调——它是"至少一次"且**不保证不丢**，集群模式下还有额外的 pub/sub 开销。线上用它做核心状态机，迟早出事故。

### 3.1 Key 设计

```
p:{uid}          Hash   field=deviceId  value=gwId|state|lastSeen|sessionEpoch
beat             ZSET   member=uid:deviceId  score=lastSeenMillis
rt:{uid}         String value=gwId|epoch  EX 90        # 路由租约
view:{uid}       Set    member=observerUid  EX 300     # 谁在关注我（兴趣集）
```

`sessionEpoch` 是防"旧连接覆盖新状态"的关键，下一节展开。

---

## 四、写路径：一次连接的生命周期

```
1. TCP/WS 建连
2. 鉴权（token → uid）
3. 网关分配 sessionEpoch = 单调递增（Redis INCR 或雪花号）
4. 写路由租约 rt:{uid} = gwId|epoch (EX 90)
5. 写状态 p:{uid}[deviceId] = gwId|ONLINE|now|epoch
6. ZADD beat now uid:deviceId
7. 心跳：每 30s 刷新 lastSeen（本地聚合，见 4.2）
8. 断开：立即写 OFFLINE（延迟 grace 生效），删路由
```

### 4.1 防旧写覆盖：epoch + Lua CAS

想象这个场景：用户从地铁 WiFi 切到 4G。新连接在网关 B 建立并写入 ONLINE，旧连接在网关 A 上因为 TCP 超时晚 5 秒才被判定断开，然后 A 写入 OFFLINE。用户在线的，但状态变成了离线。

解法是**每次写入都带 epoch，只允许更大的 epoch 覆盖**：

```lua
-- presence_cas.lua
-- KEYS[1] = p:{uid}   KEYS[2] = beat
-- ARGV[1] = deviceId  ARGV[2] = gwId  ARGV[3] = state
-- ARGV[4] = lastSeen  ARGV[5] = epoch  ARGV[6] = ttlSeconds
local key   = KEYS[1]
local field = ARGV[1]
local cur   = redis.call('HGET', key, field)

if cur then
  local sep = string.find(cur, '|', 1, true)
  local sep2 = string.find(cur, '|', sep + 1, true)
  local sep3 = string.find(cur, '|', sep2 + 1, true)
  local curEpoch = tonumber(string.sub(cur, sep3 + 1))
  if curEpoch and curEpoch > tonumber(ARGV[5]) then
    return 0                      -- 旧连接，拒绝写入
  end
end

redis.call('HSET', key, field,
    ARGV[2] .. '|' .. ARGV[3] .. '|' .. ARGV[4] .. '|' .. ARGV[5])
redis.call('EXPIRE', key, tonumber(ARGV[6]))
redis.call('ZADD', KEYS[2], tonumber(ARGV[4]), ARGV[1] .. ':' .. field)
return 1
```

Java 侧：

```java
public boolean writeDeviceState(String uid, String deviceId, String gwId,
                                PresenceState state, long epoch) {
    long now = System.currentTimeMillis();
    Long r = redis.execute(PRESENCE_CAS,
            List.of("p:" + uid, "beat"),
            List.of(deviceId, gwId, state.name(), String.valueOf(now),
                    String.valueOf(epoch), "180"));
    return r != null && r == 1L;
}
```

TTL 设 180s 而不是 60s，是给"清扫兜底"留时间：真正判定离线靠 `lastSeen` + grace，而不是靠 key 过期。

### 4.2 心跳降频：本地聚合，异步落 Redis

36k QPS 心跳如果每次都写 Redis，等于给 Redis 打 36k 写 + 36k ZADD。两个优化：

1. **网关本地内存维护心跳**，每 30s 收 1 次，但**每 60~90s 才同步一次 Redis**；
2. **批量 pipeline**：单次 flush 把本网关所有活跃设备的更新合并成一条 pipeline。

```java
// 网关侧：每个设备的心跳只更新本地 map，定时批量刷
public class HeartbeatAggregator {

    private final Map<String, Long> dirty = new ConcurrentHashMap<>();  // uid:device -> lastSeen
    private final PresenceStore store;

    public void onHeartbeat(String uid, String deviceId) {
        dirty.put(uid + ":" + deviceId, System.currentTimeMillis());
    }

    @Scheduled(fixedDelay = 60_000)
    public void flush() {
        if (dirty.isEmpty()) return;
        Map<String, Long> batch = new HashMap<>(dirty);
        dirty.keySet().removeAll(batch.keySet());     // 先摘走，避免丢更新
        store.batchTouch(batch);                      // pipeline: HSET + ZADD
    }
}
```

代价：Redis 里的 `lastSeen` 有最多 60s 滞后，所以离线判定必须把这个滞后算进 grace（60s 同步 + 60s grace = 最坏 120s 感知）。**这就是"判定延迟"与"写入成本"的兑换率**，必须在设计文档里写死。

---

## 五、离线判定：三种信号，一个决策

### 5.1 信号来源

| 信号 | 延迟 | 可靠性 | 说明 |
|---|---|---|---|
| TCP FIN/RST（正常断开） | 立即 | 高 | 客户端主动关闭 |
| 心跳超时（服务端） | 30~90s | 高 | 唯一能覆盖"半开连接"的手段 |
| 系统推送回执 / 客户端上报 | 秒级 | 低 | 移动端可作辅助，不可作主判据 |

**半开连接**是核心难点：手机进电梯，TCP 没有 FIN，服务端 socket 仍然 `ESTABLISHED`。只有心跳超时能发现。

### 5.2 去抖：不要一次失败就判离线

```java
public final class OfflineDecider {
    private static final int MISS_THRESHOLD = 2;        // 连续 2 次心跳缺失
    private static final long GRACE_MS = 60_000;

    // 由清扫任务调用：扫描 ZSET 中 lastSeen 过期的成员
    public PresenceState decide(long lastSeen, long now, int missCount) {
        long age = now - lastSeen;
        if (age <= GRACE_MS) return PresenceState.ONLINE;        // 宽限期内不动
        if (missCount >= MISS_THRESHOLD) return PresenceState.OFFLINE;
        return PresenceState.AWAY;                                // 疑似异常，先降级
    }
}
```

先降到 `AWAY` 再判 `OFFLINE`，比直接翻转体验好得多：列表上显示"离开"，比"在线→离线→在线"的闪烁更可接受。

### 5.3 清扫任务：ZSET 分片扫描

```java
@Scheduled(fixedDelay = 30_000)
public void sweep() {
    long deadline = System.currentTimeMillis() - GRACE_MS;
    while (true) {
        // 每次最多 500 个过期成员，避免单次阻塞
        List<String> stale = redis.zrangeByScore("beat", 0, deadline, 0, 500);
        if (stale.isEmpty()) break;
        for (String member : stale) {
            int idx = member.lastIndexOf(':');
            String uid = member.substring(0, idx);
            String device = member.substring(idx + 1);
            presenceStore.markOfflineIfStale(uid, device, deadline);  // Lua: 再校验一次 lastSeen
            redis.zrem("beat", member);
        }
    }
}
```

注意 `markOfflineIfStale` 内部要再校验一次 `lastSeen`——清扫是异步的，期间可能刚有心跳写入，不能盲删。

---

## 六、读路径：推拉结合，别做全量扩散

### 6.1 问题的量级

用户 A 有 3000 个好友。A 上线，如果按"通知所有好友"设计，单次上线 = 3000 条推送。60 万在线用户每天上下线各 3 次 → 数十亿条通知。这不是"优化一下"能解决的，是架构错了。

### 6.2 三档策略

| 策略 | 适用 | 成本 | 实时性 |
|---|---|---|---|
| 全量推 | 好友 < 50 的小圈子 | 高 | 最好 |
| 会话内推 | **当前正在聊天/正在看的会话** | 低 | 好 |
| 列表页拉 | 好友列表、群成员列表 | 最低 | 秒级延迟可接受 |

**主力方案：会话内推 + 列表页拉。**

- 当 A 打开与 B 的会话，客户端调 `subscribe(presence, [B])`，服务端把 A 加入 B 的 `view:{B}` 集合（TTL 300s）；
- B 的状态变化时，只推给 `view:{B}` 里的观察者；
- 好友列表页的状态用**批量拉 + 本地缓存 30s**，用户感知不到差异。

```java
public List<UserPresence> batchQuery(List<String> uids, String viewerUid) {
    // 1. 本地缓存（Caffeine，30s，key 带 viewer 以支持隐私视图）
    // 2. 未命中走 pipeline HMGET
    List<Object> pipe = redis.pipeline(conn -> {
        for (String uid : uids) conn.hgetAll("p:" + uid);
    });
    // 3. 合并设备状态 + 应用隐私规则
    return uids.stream()
            .map(uid -> Projection.project(uid, viewerUid, devicesOf(uid)))
            .toList();
}
```

### 6.3 隐私视图：状态是"算"出来的，不是"存"出来的

存储层只保存**事实**（哪些设备在线、lastSeen）。对外的状态是**投影**：

```java
public final class Projection {
    public static UserPresence project(String uid, String viewer, List<DevicePresence> devices) {
        PrivacyRule rule = PrivacyRules.of(uid);          // 本地缓存，变更走事件刷新
        if (rule.isInvisibleTo(viewer)) {
            return UserPresence.offline(uid);             // 对特定人呈现离线
        }
        if (rule.isInvisibleToAll() && !rule.isException(viewer)) {
            return UserPresence.offline(uid);
        }
        PresenceState state = Merger.merge(devices, System.currentTimeMillis());
        return new UserPresence(uid, state, rule.showLastSeenTo(viewer));
    }
}
```

**关键认知：隐身用户不能"不写状态"。** 他仍然在线、仍然要收消息，只是对外投影为离线。如果把隐身实现成"删除状态"，消息路由就断了。

---

## 七、容量与成本估算

按 60 万在线、108 万设备：

| 项 | 估算 | 说明 |
|---|---|---|
| Redis Hash 内存 | 108 万 × ~120B ≈ 130MB | 含 key 开销（用 hash tag 分片） |
| ZSET 内存 | 108 万 × ~100B ≈ 110MB | 可换时间桶降低 |
| 心跳 QPS（Redis 侧） | 约 12k（本地聚合后） | 原始 36k，聚合降 3 倍 |
| 状态读 QPS | 峰值 8k（批量后） | 单次批量 50 人 |
| 推送量 | 峰值 3k/s | 仅活跃会话 |
| 清扫 | 每 30s 扫 500 条 | 分片并行 |

优化点：

- **Hash 分片**：`p:{uid%64}:{uid}` 避免集群单 slot 热点（注意 hash tag 用 `{...}` 保证同用户同 slot）；
- **ZSET 换时间桶**：`beat:{minute}` 只存当前分钟的成员，清扫扫过去 3 个桶，天然分片且能整体删除；
- **网关本地缓存**：单网关 10 万连接，状态变更先本地生效，异步广播，减少 Redis 往返。

---

## 八、六个生产踩坑

**坑 1：用连接数当在线数。**
网关重启、LB 优雅摘除时，连接会瞬间归零，监控上"在线人数断崖"。要区分"连接断开"和"用户离线"（走 grace）。

**坑 2：心跳周期设 10s。**
100 万在线 = 10 万 QPS 心跳，Redis 直接被打满。30s 是移动端与成本的良好平衡点，配合系统推送通道做兜底。

**坑 3：Redis 集群跨 slot 批量操作。**
`HMGET` 多个 uid 的 key 时，pipeline 里的 key 落在不同 slot，集群模式会报 `CROSSSLOT`。必须逐 key pipeline（不是 MGET 多 key），或用 hash tag 把同一用户的多设备 key 收到同 slot。

**坑 4：多机房双写。**
两地同时写同一用户的 presence，last-writer-wins 会让状态来回跳。正确做法是**按用户归属机房单写**，另一机房只读+订阅变更。

**坑 5：隐身用户被"优化"掉。**
为了省内存，把隐身用户的状态直接从 Redis 删除，结果消息路由查不到 gatewayId，消息全进离线库。隐身必须是投影层的事。

**坑 6：状态变更事件丢了就不一致。**
推送走 MQ 时，消费者漏消费会导致列表状态长期不更新。必须有"拉模式兜底"——客户端每次打开列表都主动拉一次。

**坑 7：`EXPIRE` 刷新导致 key 永不过期。**
每次心跳都 `EXPIRE`，但某个设备已经死了，其他设备还在刷，key 永远不过期。所以清理必须按 **field 级 lastSeen**，不能依赖 key TTL。

---

## 九、面试高频追问

**Q1：为什么不用 WebSocket 的 ping/pong 就够了？**
协议层 ping 只证明"TCP 链路通"，不证明"客户端进程活着"。手机锁屏后连接可能由系统代持，pong 仍会回。业务心跳要带**客户端状态**（前台/后台），才能区分 `ONLINE` 与 `BACKGROUND`。

**Q2：60 万在线，网关怎么分配？**
一致性哈希 + 动态权重。每台网关承载 8~10 万连接，注册到路由表 `rt:{uid}`，带 90s 租约。网关宕机时租约过期，客户端重连到新网关，路由自然修正。

**Q3：用户状态能不能只存本地内存？**
单机可以，跨网关不行：A 在网关 1，B 在网关 2，B 要查 A 的状态必须跨进程。本地内存只能做**缓存**，真相源仍是共享存储（Redis）。

**Q4：Mixed 状态（一端前台一端后台）对外显示什么？**
按设备优先级合并：桌面端在线 > 移动前台 > 移动后台。业务上"人在电脑前"比"手机在后台"更有意义。

**Q5：怎么做到上线秒级、下线分钟级？**
上线是主动写入，天然快；下线依赖心跳超时，天然慢。这是**成本与实时性的物理约束**，不是实现问题。要更快下线只能缩短心跳周期，代价是 QPS 线性上升。

**Q6：Presence 需要强一致吗？**
不需要。它是"观测性数据"，允许秒级最终一致。真正需要强一致的是**消息路由**（消息不能投错网关），所以路由表用租约 + 版本号，状态表用最终一致。

**Q7：如何评估这套系统的健康度？**
四个指标：状态写入 P99、心跳丢失率、`OFFLINE` 判定延迟分布、推送放大比（推送条数 / 状态变更次数）。最后一个指标能直接暴露"全量扩散"的回潮。

---

## 总结

Presence 系统的设计可以浓缩成四句话：

1. **写入按设备，读取按用户**——多端合并必须有设备维度；
2. **状态是投影，不是字段**——隐身、勿扰、仅好友可见，都在读路径算；
3. **上线靠写，下线靠超时**——判定延迟是心跳成本换来的，要显式定义 grace；
4. **推送只给感兴趣的人**——全量扩散在百万在线规模下必然崩，推拉结合是唯一出路。

把"在线状态"当成一个小功能做，它会在半年后变成最难改的模块；当成一个独立子系统设计，它其实只有四个组件：连接网关、状态存储、清扫任务、投影服务。
