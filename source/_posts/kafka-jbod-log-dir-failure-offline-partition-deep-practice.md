---
title: 【Kafka 运维】日志目录故障与离线分区深度实战：JBOD 一块盘坏了，Broker 到底会发生什么
date: 2026-12-26 08:00:00
tags:
  - Java
  - Kafka
  - 运维
  - JBOD
  - 高可用
  - 故障演练
  - 面试
categories:
  - 消息队列
  - 生产实践
author: 东哥
---

# 【Kafka 运维】日志目录故障与离线分区深度实战

## 前言

Kafka 的 broker 通常挂多块盘：`log.dirs=/data1/kafka-logs,/data2/kafka-logs,/data3/kafka-logs`。很多人把它当成「一个更大的盘」——直到某天 `/data2` 的 SSD 坏了。

这时现场往往有两种极端：

- **一派认为**：Kafka 有副本，坏一块盘没事，继续跑；
- **另一派认为**：赶紧重启 broker，让 Kafka 重新识别磁盘。

两种做法都可能出事。第一种忽略了「这块盘上的分区会立刻离线，副本不够的 topic 直接不可用」；第二种忽略了「重启会触发所有日志段的恢复扫描，几十万分区时可能几十分钟起不来」，而且**坏盘还在 `log.dirs` 里，broker 可能根本起不来**。

这篇把 JBOD 模式下「日志目录故障」的完整链路讲清楚：Kafka 怎么感知、controller 怎么处理、哪些指标会变、Java 侧怎么巡检、恢复 runbook 怎么走，以及 `unclean.leader.election` 这个「核按钮」什么时候才能按。

---

## 一、先区分：坏盘、慢盘、满盘不是一回事

| 故障类型 | 典型现象 | Kafka 的感知方式 | 后果 |
|---|---|---|---|
| 坏盘（IO error / 设备掉线） | `dmesg` 有 I/O error，目录不可读写 | 读写时抛 `IOException` → `KafkaStorageException` | 该 log dir 被标记 offline，分区离线 |
| 慢盘（延迟高但不报错） | p99 写延迟飙升，ISR 收缩 | Kafka **不感知**（没有主动健康检查） | 副本频繁进出 ISR、producer 超时，但不摘盘 |
| 满盘（No space left） | 写入失败、`No space left on device` | 写路径 `IOException` | 与坏盘同样触发 log dir failure |
| 权限/挂载丢失 | 目录变空、`No such file` | 启动时校验失败或运行时 IOException | broker 可能启动失败或 dir offline |

关键点：**Kafka 的磁盘故障检测是「被动」的**——只有在实际读写遇到 IO 异常时才会触发。慢盘不会自动摘除，只会表现为 ISR 抖动和请求超时。所以「等 Kafka 自己发现」是不够的，必须配合 OS 层监控（`smartctl`、`dmesg`、`df`、`iostat`）。

---

## 二、Kafka 感知到坏盘后做了什么

核心实现来自 KIP-112（Handle disk failure for JBOD）：`LogDirFailureChannel` + `KafkaStorageException`。

行为链路大致是：

1. 某个 log dir 上的 append/read 抛出 `IOException`；
2. `LogManager` 收到后调用 `handleLogDirFailure(dir)`，把该目录标记为 **offline**，关闭该目录下所有 partition 的 log 对象；
3. 通知 broker 的 `ReplicaManager`：这些分区在本 broker 上**不可用**；
4. broker 向 controller 汇报，controller 将这些副本标记为 offline，并在**其它副本**中选新 leader；
5. 如果这个 broker **只有一个** log dir 且它失败了，broker 会直接关闭（否则会处于「无日志目录却还在接请求」的状态）；
6. 该目录上的分区不会自动迁移到其它目录——**必须靠分区重分配**。

几个容易误解的细节：

- **坏盘上的分区不会「自动迁到好盘」**。Kafka 不会在多个 `log.dirs` 之间搬数据；它只是不再使用这个目录。
- **broker 进程不会退出**（只要还有其它可用目录）。所以从 `systemctl status` 看不出来，必须看 `OfflineLogDirectoryCount` 和分区状态。
- **坏盘目录在重启后依然会参与目录校验**。如果盘没换好、目录不可创建/不可写，broker 启动会失败——这就是「重启救不了，反而把 broker 搞挂」的原因。
- **`unclean.leader.election.enable=false`（默认）时**，如果该分区的其它副本都不可用（比如 RF=1，或其它副本也在同步中），分区会保持 **offline**，不会用可能丢数据的副本顶上。

---

## 三、指标：哪些数字会立刻变

| 指标（JMX） | 含义 | 期望值 |
|---|---|---|
| `kafka.log:type=LogManager,name=OfflineLogDirectoryCount` | 离线的日志目录数 | **必须为 0**，>0 立即告警 |
| `kafka.controller:type=KafkaController,name=OfflinePartitionsCount` | 没有 leader 的分区数 | 0 |
| `kafka.controller:type=KafkaController,name=ActiveControllerCount` | 每个集群应为 1 | 1（多 broker 求和） |
| `kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions` | ISR 小于 RF 的分区数 | 稳态 0，发布/故障时短时升高 |
| `kafka.server:type=ReplicaManager,name=UnderMinIsrPartitionCount` | ISR 小于 `min.insync.replicas` 的分区数 | 0；>0 时 `acks=all` 的写入会失败 |
| `kafka.server:type=ReplicaManager,name=PartitionCount` | 本 broker 承载的分区数 | 与容量规划对齐 |

命令行侧：

```bash
# 列出所有不可用分区
kafka-topics.sh --bootstrap-server broker1:9092 --describe --unavailable-partitions

# 列出所有副本不足的分区
kafka-topics.sh --bootstrap-server broker1:9092 --describe --under-replicated-partitions

# 查看某个 topic 的 ISR / leader
kafka-topics.sh --bootstrap-server broker1:9092 --describe --topic orders
```

`--unavailable-partitions` 直接对应「leader = none」，是最直观的故障面。

---

## 四、Java 侧巡检：两段 AdminClient 代码

### 4.1 找出没有 leader 的分区

```java
public List<String> offlinePartitions(Admin admin, Collection<String> topics)
        throws ExecutionException, InterruptedException {
    List<String> result = new ArrayList<>();
    DescribeTopicsResult res = admin.describeTopics(topics);
    for (Map.Entry<String, KafkaFuture<TopicDescription>> e : res.topicNameValues().entrySet()) {
        TopicDescription desc = e.getValue().get();
        for (TopicPartitionInfo p : desc.partitions()) {
            if (p.leader() == null) {   // 没有 leader = 分区不可用
                result.add(e.getKey() + "-" + p.partition());
            }
        }
    }
    return result;
}
```

### 4.2 查看每个 broker 的日志目录与副本状态

```java
public void inspectLogDirs(Admin admin, int brokerId)
        throws ExecutionException, InterruptedException {
    // 3.x: all() 返回 brokerId -> (TopicPartition -> ReplicaInfo)
    Map<Integer, Map<TopicPartition, ReplicaInfo>> all =
            admin.describeLogDirs(List.of(brokerId)).all().get();
    all.forEach((id, replicas) -> replicas.forEach((tp, info) -> {
        // size: 副本占用的字节数；offsetLag: 与 leader 的位移落后量
        if (info.offsetLag() > 10_000 || info.isFuture()) {
            log.warn("broker={} tp={} size={} lag={} future={}",
                    id, tp, info.size(), info.offsetLag(), info.isFuture());
        }
    }));
}

public void listLogDirs(Admin admin, int brokerId)
        throws ExecutionException, InterruptedException {
    // allDescriptions() 在较新版本可用，能拿到每个目录的路径与错误信息
    // 旧版本请用 describeLogDirs(...).all() 的 ReplicaInfo
    admin.describeLogDirs(List.of(brokerId)).allDescriptions().get()
         .get(brokerId)
         .forEach((dir, desc) -> log.info("dir={} err={} partitions={}",
                 dir, desc.error(), desc.replicas().size()));
}
```

> 不同 Kafka 客户端版本 `DescribeLogDirsResult` 的返回结构略有差异：早期是 `Map<TopicPartition, ReplicaInfo>`，3.7+ 增加了 `LogDirDescription`（含 `error()` 与 `replicas()`）。写代码前先确认依赖版本，别直接照抄。

### 4.3 巡检任务建议

- 每 30 秒：`OfflineLogDirectoryCount`、`OfflinePartitionsCount`；
- 每 5 分钟：`describeLogDirs` 抽查磁盘使用率、`offsetLag`；
- 每分钟：`UnderReplicatedPartitions` 与 `UnderMinIsrPartitionCount`；
- 每次故障后：`sync_full` 式的「副本重新同步」在 Kafka 里看 `UnderReplicatedPartitions` 回落曲线。

---

## 五、恢复 Runbook：坏盘之后按这个顺序做

### 5.1 止损（0~5 分钟）

1. **确认影响面**：
   ```bash
   kafka-topics.sh --bootstrap-server b1:9092 --describe --unavailable-partitions
   ```
   看是不是只有个别 topic；如果 `OfflinePartitionsCount` 很大，先确认 RF。
2. **不要立刻重启 broker**。重启会触发 log recovery：
   - 每个 topic-partition 的每个 log 都要扫描、校验、重建索引；
   - 故障盘上的目录还可能让 broker 起不来；
   - 几十万分区时，恢复可能比故障本身更久。
3. **确认坏盘上的 topic 是否有其它副本**（RF≥2 且其它副本在线）。有，则流量已经切走，属于「容量损失」而非「数据不可用」。
4. **暂停新建分区/自动平衡**，避免 controller 把新分区继续分配到有问题的 broker。

### 5.2 恢复数据面（5~30 分钟）

- 如果 `OfflinePartitionsCount > 0` 且**确实没有可用副本**：
  - 首选：等坏盘修复/换盘，重启 broker，让副本追上来；
  - 次选：如果数据可丢、业务允许，执行 **unclean leader election**（见第六节）；
  - 最后：如果 topic 是临时/可重建的，删除重建。
- 如果只是副本数不足（`UnderReplicatedPartitions` 高）但 leader 都在：**先不要动**，让其它副本追赶；确认 `num.replica.fetchers`、跨机架流量、网络带宽。

### 5.3 换盘与重启（30 分钟~）

1. **换盘并格式化**，挂载回**原路径**（`/data2/kafka-logs`）。Kafka 对目录路径敏感，路径变了等于新目录。
2. **确认目录属主与权限**（`kafka:kafka`，`0755`），否则启动失败。
3. 重启 broker。启动时会做 log dir 扫描与 recovery；观察日志：
   ```
   Loading log dir /data2/kafka-logs
   Completed load of log ...
   ```
4. 重启后观察：
   - `OfflineLogDirectoryCount` 回到 0；
   - 该 broker 上的分区重新上线，`UnderReplicatedPartitions` 逐步回落；
   - 坏盘期间被踢出 ISR 的副本完成同步。
5. **如果坏盘不再使用**：从 `log.dirs` 中移除该路径再重启，并按容量重新做一次分区重分配（把分区从「少了一块盘的 broker」上匀出去）。

### 5.4 分区重分配

```bash
# 1) 生成迁移计划（示例：把 broker 2 上的分区迁走一部分）
cat > topics.json <<'EOF'
{"topics":[{"topic":"orders"}],"version":1}
EOF
kafka-reassign-partitions.sh --bootstrap-server b1:9092 \
  --topics-to-move-json-file topics.json \
  --broker-list "1,3,4" --generate > reassign.json

# 2) 执行
kafka-reassign-partitions.sh --bootstrap-server b1:9092 \
  --reassignment-json-file reassign.json --execute

# 3) 校验
kafka-reassign-partitions.sh --bootstrap-server b1:9092 \
  --reassignment-json-file reassign.json --verify
```

注意：重分配会搬运大量数据，**必须限速**（`--throttle`，单位 bytes/s）并避开业务高峰；否则会把网络和磁盘打满，引发二次故障。

---

## 六、`unclean.leader.election.enable`：核按钮的使用条件

默认 `false`。含义：**只允许 ISR 内的副本成为 leader**。如果 ISR 全部不可用，分区保持 offline，不会用「落后但还活着」的副本顶上。

- 关闭（默认）：**保一致性，牺牲可用性**。适合订单、支付、账务；
- 打开：**保可用性，可能丢数据**。适合日志、埋点、可重算的指标。

打开后的风险不是「丢几条」这么简单：

1. 旧 leader 恢复后，它的 log 与新高水位不一致，需要 **truncate** 到新 leader 的 HW；
2. 被 truncate 掉的数据对下游已经消费过的消费者来说**无法重放**；
3. 如果开启了幂等生产者/事务，`producer.id` 与 sequence 在新 leader 上可能不连续，生产者会报 `OutOfOrderSequence`，需要重建生产者；
4. 如果 topic 还配置了 `min.insync.replicas=2`，但实际 ISR 只剩 1，`acks=all` 的写入本来就会失败——此时打开 unclean 也只是让「读」恢复，不能解决写入可用性。

所以正确决策顺序是：

1. 先确认「这个 topic 的数据能不能丢、能不能重算」；
2. 再看「RF 是否 ≥ 3、其它副本是死了还是只是落后」；
3. 最后才考虑对**单个 topic**（而不是全局）临时打开：

```bash
kafka-configs.sh --bootstrap-server b1:9092 --alter \
  --entity-type topics --entity-name orders \
  --add-config unclean.leader.election.enable=true
```

然后执行 unclean 选举：

```bash
kafka-leader-election.sh --bootstrap-server b1:9092 \
  --election-type UNCLEAN --topic orders --partition 3
```

处理完后立刻改回 `false`，并在复盘里记录「哪些数据被截断」。

---

## 七、为什么 Kafka 不建议把 JBOD 当 RAID

Kafka 官方立场大致是：**JBOD 可用，RAID 也可用，但 RAID 5/6 的写放大与重建代价对 Kafka 不友好**。

| 方案 | 优点 | 缺点 |
|---|---|---|
| JBOD（多 `log.dirs`） | 吞吐线性扩展、单盘故障只影响部分分区、重建靠副本而不是 RAID 控制器 | 需要 RF≥3、需要容量规划、盘坏后分区离线 |
| RAID 0 | 简单、单盘容量合并 | 一块坏全组丢，Kafka 副本也救不了「同组全丢」 |
| RAID 10 | 单盘故障自动重建、运维简单 | 一半容量、写放大 2 倍、重建期间性能下降 |
| RAID 5/6 | 容量利用率高 | 写惩罚、重建 IO 极大、大容量盘重建窗口长 |

Kafka 的复制机制本身就是「软件 RAID」，所以更推荐 JBOD + RF≥3 + 机架感知。但要注意：**JBOD 下 Kafka 的分区放置只看「分区数量最少」，不看磁盘容量与 IO 负载**。结果是新盘/小盘可能被塞进同样多的分区，先满。容量规划时要么保证盘规格一致，要么用 `kafka-reassign-partitions` 做人工均衡。

---

## 八、Kubernetes 场景的两个额外坑

1. **`emptyDir` 不是持久化**：Pod 重建后数据全没，等于每次滚动发布都触发全量副本同步。生产必须用 PVC（local PV 或云盘），并且 `terminationGracePeriodSeconds` 要大于副本切换时间。
2. **多个 PVC 挂到同一个 Pod 的多个路径**：可以模拟 JBOD，但节点重启后 PV 的挂载顺序/设备名可能变化，务必用 `subPath` 或稳定的 volume 名称，避免「盘换了路径」导致 Kafka 认为目录为空。
3. **节点级驱逐**：`ephemeral-storage` 打满会触发 kubelet 驱逐 Pod，而 Kafka 的 log 目录如果在 `emptyDir`，驱逐等于丢数据。监控要覆盖 node disk pressure 与 PVC 使用率。

---

## 九、面试追问

**Q1：Kafka 的 broker 挂了和 broker 的盘挂了，有什么区别？**
broker 挂：所有分区离线，controller 重新选 leader；盘挂：只有该 log dir 上的分区离线，broker 仍在线服务其它目录；单 log dir 的 broker 盘挂会直接导致 broker 关闭。

**Q2：Kafka 怎么发现磁盘故障？能发现慢盘吗？**
被动发现：读写抛 `IOException` → `KafkaStorageException` → `LogDirFailureChannel` 标记 offline。慢盘不会抛错，Kafka 不感知，只能靠 ISR 抖动、请求延迟和 OS 层指标发现。

**Q3：为什么 `OfflineLogDirectoryCount` 比 `UnderReplicatedPartitions` 更值得告警？**
前者是「盘已经坏了」的确定性信号，后者是常见波动（发布、GC、网络抖动）。前者 >0 必须立刻处理。

**Q4：`unclean.leader.election.enable=false` 时，分区一直 offline 怎么办？**
先确认其它副本是否真的不可用；如果是 RF=1 或全部副本都在坏盘上，只能修盘/重建副本；业务允许丢数据时，才临时对单个 topic 打开 unclean 选举，之后立即关回。

**Q5：换盘后重启 broker 为什么可能起不来？**
`log.dirs` 仍包含未修复/未挂载的路径，broker 启动时会校验所有目录，无法创建/访问即失败。应先修复或挂载回原路径，或从配置中移除该目录（但那会丢失该目录上的分区，需要重分配）。

**Q6：分区重分配要注意什么？**
限速、避开高峰、确认目标 broker 有足够磁盘与副本配额、先小批量验证；重分配期间会占用网络与磁盘 IO，可能引起 ISR 收缩，必须监控 `UnderReplicatedPartitions`。

---

## 十、小结

- Kafka 的 JBOD 故障处理是「**局部离线 + 副本接管**」，不是「自动迁盘」；
- 坏盘不会让 broker 退出（除非所有目录都坏），但会让盘上的分区立刻不可用；
- 慢盘不触发故障转移，只能靠指标发现；
- 恢复顺序：止损 → 确认副本 → 修盘/换盘/挂回原路径 → 重启 → 观察 ISR → 必要时限速重分配；
- `unclean.leader.election` 是单个 topic 的应急开关，不是集群级默认选项；
- 真正的高可用不是「Kafka 会处理」，而是 **RF≥3 + `min.insync.replicas≥2` + 机架感知 + 坏盘演练**。

最后一句：如果你的 topic 还是 RF=1，那这块盘坏的时候，Kafka 能做的只有「诚实地告诉你它没了」。
