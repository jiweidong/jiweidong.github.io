---
title: 【Kafka 实战】SASL/SCRAM 认证与 ACL 授权深度实战：多 listener、KRaft StandardAuthorizer 与「配了却不生效」的七个坑
date: 2026-12-25 08:00:00
tags:
  - Java
  - Kafka
  - 安全
  - SASL
  - SCRAM
  - ACL
  - 面试
categories:
  - 消息队列
  - 安全
author: 东哥
---

# 【Kafka 实战】SASL/SCRAM 认证与 ACL 授权深度实战

## 一、先看两个真实故障

**故障一**：运维给新业务开了账号，`kafka-acls.sh` 也执行成功了，业务启动后 producer 一直报：

```
org.apache.kafka.common.errors.TopicAuthorizationException:
Not authorized to access topics: [orders]
```

但在 ZooKeeper/KRaft 里查 ACL，明明是 `User:app-orders` 对 `orders` 有 `Write`。

**故障二**：同一个集群，内部服务用 `PLAINTEXT` 监听，外部业务用 `SASL_SSL` 监听。安全整改那天把 `PLAINTEXT` 关掉了，结果内部服务全部开始报 `SaslAuthenticationException`——因为它们配的 `security.protocol` 还是 `PLAINTEXT`，而 listener 换了之后，**同一台 broker 的同一个端口上不再接受明文**。

这两个故障的共同点是：**Kafka 的认证（Authentication）和授权（Authorization）是两条完全独立的链路**，而且 listener、principal 名字、ACL 的 resource 维度三者必须严格对齐。任何一环错位，报错信息都只会告诉你「没权限」。

这篇文章拆三块：

1. **认证**：SASL 机制选型、SCRAM 凭据的存储与创建、多 listener 与 protocol map；
2. **授权**：ACL 的资源模型、operation 与 Kafka API 的真实映射、`StandardAuthorizer` 在 KRaft 下的行为；
3. **落地**：Java/Spring 客户端配置、凭据轮换、审计快照、七个高频坑。

## 二、认证：确定「你是谁」

### 2.1 SASL 机制怎么选

| 机制 | 是否加密信道 | 是否支持动态凭据 | 依赖 | 适用场景 |
|---|---|---|---|---|
| PLAIN | 否（**必须配 SSL 内层**） | 是 | 用户名/密码 | 内网 + TLS，最简单 |
| SCRAM-SHA-256/512 | 否（同样建议配 SSL） | 是（broker 侧存哈希） | 用户名/密码 | 通用首选，避免明文密码落盘 |
| GSSAPI | 视配置 | 否 | Kerberos KDC | 已有 Kerberos 的大企业 |
| OAUTHBEARER | 否 | 是（JWT/token） | OAuth2/OIDC 提供方 | 对接企业 SSO、短期令牌 |

对绝大多数自建 Kafka，推荐组合是：

```
SASL_SSL + SCRAM-SHA-512
```

理由很直接：**SCRAM 在 broker 上只存加盐哈希**（PBKDF2 派生），不像 PLAIN 那样要求 broker 保存/比对明文；而 SASL 机制本身不做信道加密，必须套 SSL。

需要注意的一点：SCRAM 是**逐机制**的凭据。你给用户创建的只有 `SCRAM-SHA-256`，客户端却配 `sasl.mechanism=SCRAM-SHA-512`，就会得到 `SaslAuthenticationException: ... unsupported SASL mechanism` 或者直接认证失败。创建时把两个都写上最省事。

### 2.2 Broker 侧配置

```properties
# 两个 listener：内部明文（仅限内网网卡）+ 外部 SASL_SSL
listeners=INTERNAL://10.0.1.10:9092,SASL_SSL://10.0.1.10:9093
advertised.listeners=INTERNAL://kafka1.internal:9092,SASL_SSL://kafka1.example.com:9093
listener.security.protocol.map=INTERNAL:PLAINTEXT,SASL_SSL:SASL_SSL

# SASL 机制
sasl.enabled.mechanisms=SCRAM-SHA-256,SCRAM-SHA-512
# 集群内部（broker 之间）走 SASL_SSL 时用的协议与机制
security.inter.broker.protocol=SASL_SSL
sasl.mechanism.inter.broker.protocol=SCRAM-SHA-512

# 授权器（KRaft 模式）
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
allow.everyone.if.no.acl.found=false
super.users=User:admin
```

三个容易忽略的点：

1. `listener.security.protocol.map` 的 **key 必须大写**，且必须和 `listeners` 里的名字一致；漏配一个名字，broker 启动时会直接报 `No security protocol defined for listener`；
2. 一旦把 broker 间通信切到 `SASL_SSL`，**每个 broker 自己也需要一个 SCRAM 账号**（`sasl.mechanism.inter.broker.protocol` 指定的那个机制），并在 `super.users` 里放行。很多团队在灰度改造时只改了客户端，忘了 broker 间链路，结果集群自己先挂了；
3. `super.users` 的分隔符是**分号**（`User:admin;User:kafka-broker`），不是逗号。写成逗号会变成「一个名字里带逗号的用户」，实际等于没配。

### 2.3 创建 SCRAM 凭据

```bash
# 管理员用 SASL_SSL 连接，需要一个 admin 的客户端配置
cat > /tmp/admin.properties <<'EOF'
security.protocol=SASL_SSL
sasl.mechanism=SCRAM-SHA-512
sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="admin" password="xxx";
ssl.truststore.location=/etc/kafka/ssl/kafka.truststore.jks
ssl.truststore.password=changeit
EOF

# 创建/更新用户（同时写两套 SCRAM 凭据）
kafka-configs.sh --bootstrap-server kafka1.example.com:9093 \
  --command-config /tmp/admin.properties \
  --alter \
  --add-config 'SCRAM-SHA-256=[iterations=8192,password=AppOrders#2026],SCRAM-SHA-512=[password=AppOrders#2026]' \
  --entity-type users --entity-name app-orders

# 查看（只会看到 iterations，看不到密码）
kafka-configs.sh --bootstrap-server kafka1.example.com:9093 \
  --command-config /tmp/admin.properties \
  --describe --entity-type users --entity-name app-orders
```

几个细节：

- `iterations` 不写就是 broker 的默认值（4096）。迭代次数是**存进凭据里**的，客户端会用服务端返回的 salt + iterations 计算，所以不同用户可以有不同 iterations；
- 密码里如果有 `,`、`]`、`=` 之类字符，会破坏这个 `key=[...]` 格式，**强烈建议用 `--add-config-file` 或者先做 URL 编码/换字符集**。这是运维脚本最常见的翻车点；
- 在 KRaft 模式下，凭据存在元数据日志里；在 ZooKeeper 模式下存在 `/config/users/<name>`。**迁集群时不要只迁数据，忘了迁 SCRAM 凭据和 ACL**——这也是很多「迁移演练成功、割接当天全挂」的根因；
- SCRAM 凭据的修改**无需重启 broker**，但客户端要重新建连（长连接池里的旧连接仍然用旧凭据，见第七节）。

## 三、授权：确定「你能干什么」

### 3.1 ACL 的四个维度

Kafka 的 ACL 是一个四元组加一个效果位：

```
Principal + ResourceType + ResourceNamePattern + Operation + PermissionType(ALLOW)
```

- **Principal**：`User:alice`（SASL 用户名）或 `User:CN=alice,O=example`（mTLS 的 DN）。**这个名字必须和 broker 认出来的 principal 完全一致**，差一个字符就是不匹配；
- **ResourceType**：`TOPIC`、`GROUP`、`CLUSTER`、`TRANSACTIONAL_ID`、`DELEGATION_TOKEN`、`USER`（较新版本加入）；
- **ResourceNamePattern**：`literal`（精确）、`prefixed`（前缀）、`wildcard`（`*`）、`match`（只用于查询）；
- **Operation**：见下表；
- Kafka **只有 ALLOW，没有 DENY**。这一点和大多数权限系统不同：想「拒绝某个用户」只能通过「不给它任何 ALLOW」实现，无法写一条显式拒绝覆盖。

### 3.2 Operation 与 API 的真实映射

这张表是排障时最该背下来的：

| 业务动作 | 需要的 ACL（最小集） |
|---|---|
| 生产到 topic `orders` | `TOPIC:orders` 的 `Write` + `Describe` |
| 消费 topic `orders`（消费组 `cg-1`） | `TOPIC:orders` 的 `Read` + `Describe`；`GROUP:cg-1` 的 `Read` |
| 列出 topic | `TOPIC:*` 的 `Describe`（否则列表会被**静默过滤**，只返回有权限的） |
| 创建 topic | `CLUSTER` 的 `Create`（或 `CLUSTER` 的 `Create` + `TOPIC:*` 的 `Create`，取决于版本/自动创建） |
| 删除 topic | `TOPIC:orders` 的 `Delete` |
| 查配置 | `TOPIC:orders` 的 `DescribeConfigs` |
| 改配置 | `TOPIC:orders` 的 `AlterConfigs`（回读还需要 `DescribeConfigs`） |
| 事务生产（consume-transform-produce） | `TRANSACTIONAL_ID:tx-*` 的 `Write` + `TOPIC` 的读写权限 |
| 幂等生产 | 通常还涉及 `CLUSTER` 的 `IdempotentWrite` |
| 查集群/列 broker | `CLUSTER` 的 `Describe` |

这里的「坑」非常集中：

- **只给了 `Write` 没给 `Describe`**：producer 在拿 metadata 时就被拒，报 `TopicAuthorizationException`，和「完全没有 ACL」的表现一模一样；
- **消费只给了 topic 的 `Read`，没给 group 的 `Read`**：报的是 `GroupAuthorizationException`，但很多人的日志过滤只截取了第一行 `TopicAuthorizationException`，就一路往 topic 上查；
- **`listTopics` 不报错，只是少了几个 topic**：Kafka 对 `listTopics` 的处理是「过滤到有 `Describe` 的」，所以「看不到 topic」和「没有 topic」在 API 层表现相同，这个设计坑过无数人。排查时用 `--list` 对比管理员视角。

### 3.3 授权器：从 AclAuthorizer 到 StandardAuthorizer

ZooKeeper 时代，ACL 存在 ZK 的 `/kafka-acl/...` 节点下，`authorizer.class.name=kafka.security.authorizer.AclAuthorizer`。

KRaft 模式（Kafka 3.5 起生产可用，**4.0 起 ZooKeeper 被移除，只能跑 KRaft**）里，ACL 存在元数据日志 `__cluster_metadata` 中，由 `org.apache.kafka.metadata.authorizer.StandardAuthorizer` 负责：

- ACL 变更通过元数据日志复制到所有 broker，天然有高可用，不再依赖 ZK 的树结构；
- `kafka-acls.sh` 走的是 Admin API，所以**同一套命令在 ZK 模式与 KRaft 模式都能用**，只是 `--zookeeper` 换成了 `--bootstrap-server`；
- 迁移工具 `kafka-acls` 从 ZK 模式导出再导入（或者用 `kafka-metadata-migration` 的 ACL 迁移流程），**这一步经常被漏**，导致迁移后服务全挂。

一个和旧文章重叠但必须重复的点：**ACL 的作用域是整个 broker，不是 listener**。同一个 principal 不管从 `INTERNAL` 还是 `SASL_SSL` 连进来，看到的是同一份 ACL。想要「内网免认证、外网强认证」，靠的是 listener 隔离与网络隔离，而不是 ACL。

### 3.4 常用 ACL 命令

```bash
# 授一个业务账号：生产 + 消费 + 消费组
kafka-acls.sh --bootstrap-server kafka1.example.com:9093 \
  --command-config /tmp/admin.properties \
  --add --allow-principal User:app-orders \
  --operation Write --operation Describe --operation Read \
  --topic orders \
  --resource-pattern-type literal

kafka-acls.sh --bootstrap-server kafka1.example.com:9093 \
  --command-config /tmp/admin.properties \
  --add --allow-principal User:app-orders \
  --operation Read --group cg-orders-prod

# 按前缀批量：所有 app-orders- 开头的 topic
kafka-acls.sh --bootstrap-server kafka1.example.com:9093 \
  --command-config /tmp/admin.properties \
  --add --allow-principal User:app-orders \
  --operation All --topic app-orders- \
  --resource-pattern-type prefixed

# 列出全部（审计）
kafka-acls.sh --bootstrap-server kafka1.example.com:9093 \
  --command-config /tmp/admin.properties --list
```

`--operation All` 只对**你已经允许的 resource** 生效，不会顺带授予 cluster 级权限。写脚本时务必用 `--resource-pattern-type` 显式指定，否则默认是 literal，`*` 与前缀的语义会让人误解。

## 四、Java 客户端配置：三种写法与各自的坑

### 4.1 原生 Kafka client

```java
Properties props = new Properties();
props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka1.example.com:9093");
props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());

props.put("security.protocol", "SASL_SSL");
props.put("sasl.mechanism", "SCRAM-SHA-512");
props.put("sasl.jaas.config",
    "org.apache.kafka.common.security.scram.ScramLoginModule required "
  + "username=\"app-orders\" password=\"AppOrders#2026\";");

props.put("ssl.truststore.location", "/etc/kafka/ssl/kafka.truststore.jks");
props.put("ssl.truststore.password", "changeit");
props.put("ssl.endpoint.identification.algorithm", "https");

KafkaProducer<String, String> producer = new KafkaProducer<>(props);
```

`ssl.endpoint.identification.algorithm` 默认就是 `https`（校验 CN/SAN），**不要为了「先跑通」把它设成空字符串**——那等于关掉了主机名校验，SASL 的凭证就会发给任何能连上的服务端。

### 4.2 Spring Boot

```yaml
spring:
  kafka:
    bootstrap-servers: kafka1.example.com:9093
    properties:
      security.protocol: SASL_SSL
      sasl.mechanism: SCRAM-SHA-512
      sasl.jaas.config: |
        org.apache.kafka.common.security.scram.ScramLoginModule required
        username="app-orders"
        password="AppOrders#2026";
      ssl.truststore.location: /etc/kafka/ssl/kafka.truststore.jks
      ssl.truststore.password: changeit
```

注意 `spring.kafka.properties` 是**透传**给所有 client（producer/consumer/admin）的；如果你要单独给 `admin` 配不同的机制，可以用 `spring.kafka.admin.properties.*`。另外 `sasl.jaas.config` 的值是**一行逻辑语句**，YAML 里的多行折叠只是方便阅读，实际传过去必须是单行或换行被折叠掉——在 `|` 块里带缩进的换行有些版本会保留，出现 `SaslAuthenticationException: Invalid login module` 时先怀疑这个。

### 4.3 动态凭据：不要把密码写进配置文件

Kafka 的 `sasl.jaas.config` 可以指向**自定义 LoginModule**（和 `OAuthBearerLoginModule` 同一个机制）：

```properties
sasl.jaas.config=com.example.kafka.SecretManagerScramLoginModule required vaultPath="secret/kafka/app-orders";
```

```java
public class SecretManagerScramLoginModule implements LoginModule {
    private Subject subject;
    @Override public void initialize(Subject subject, CallbackHandler cb, Map<String, ?> opts, Map<String, ?> shared) {
        this.subject = subject;
        this.vaultPath = (String) opts.get("vaultPath");
    }
    @Override public boolean login() throws LoginException {
        Credentials c = VaultClient.read(vaultPath);   // 从 Vault/KMS 拉取，带本地缓存与 TTL
        // 组装标准 ScramLoginModule 需要的 options，并把认证委托给它
        Map<String, String> opts = Map.of(
                "username", c.username(),
                "password", c.password());
        ScramLoginModule delegate = new ScramLoginModule();
        delegate.initialize(subject, null, opts, sharedState);
        return delegate.login();
    }
    // commit/abort/logout 省略
}
```

这种写法的价值是：**密码可以随 TTL 轮换，并且客户端的每次重连都会重新登录**。代价是要维护好本地缓存和异常降级（Vault 挂了不该直接把全部消费线程打挂，应有 last-known-good 与告警）。

## 五、七个高频坑（按踩到频率排序）

**坑 1：mTLS 的 principal 是完整 DN，不是 CN**
用 `SASL_SSL` 时 principal 是 `User:alice`；但用 `SSL`（双向认证）时，Kafka 的 `SslPrincipalMapper` 默认把 X.500 DN 当 principal，形如 `User:CN=alice,OU=app,O=example.com`。ACL 里写 `User:alice` 永远不匹配。解决：

```properties
ssl.principal.mapping.rules=RULE:^CN=(.*?),.*$/$1/,DEFAULT
```

**坑 2：`super.users` 用了逗号分隔**
分号才是分隔符。写错之后 broker 认为「有一个叫 `User:admin,User:broker` 的用户」，谁都不是 super。

**坑 3：`allow.everyone.if.no.acl.found` 被误解**
默认 `false`。它的语义是「当某个 resource **没有任何 ACL** 时，是否允许所有人」；一旦给 resource 加了任意一条 ACL，就进入正常的匹配逻辑。有人以为它是「没有 ACL 就拒绝一切」，在只有部分 topic 配了 ACL 的集群里，发现新 topic 谁都能读——因为新 topic 上**没有任何 ACL**，且这个开关被某人设成了 `true`。

**坑 4：`--command-config` 忘了传**
`kafka-acls.sh` 连 `SASL_SSL` 端口必须传 `--command-config`，否则自己就会先认证失败。脚本里如果漏了，报错是 `TimeoutException: Timed out waiting for a node assignment`，很容易被当成「broker 挂了」。

**坑 5：凭据轮换后旧连接还在用旧密码**
SCRAM 凭据改了，已有的 TCP 长连接**不会重新做 SASL 握手**；只有新建连接才用新密码。所以轮换完你会看到「一部分实例正常，一部分 401 一样地失败」，直到旧连接自然断开或重启。正确做法：轮换时同时通知客户端重建连接（Spring 里 `KafkaAdmin`/`Producer` 重启，或主动 `producer.close()` 后重建），并接受一个 TTL 窗口。

**坑 6：只给 topic 权限，不给 group 权限**
消费端报 `GroupAuthorizationException`。另外，**新版消费者协议（KIP-848，`group.protocol=consumer`）** 会带来额外的 `ConsumerGroupHeartbeat` 请求，如果集群已升级但 ACL 还是按老协议配的，某些 group 相关的 operation 需求可能表现不同，升级前应先做一次权限回归。

**坑 7：** `kafka-acls.sh --list` 查不到你以为的那条，因为它只列 literal 和 prefixed，且不看 `*` 通配的匹配结果。做审计别只靠 `--list`，用 `AdminClient` 拉全量快照再自己 diff。

## 六、审计与巡检：把 ACL 变成可对账的数据

安全审计最怕「谁什么时候加的这条 ACL 说不清」。最省事的办法是**每天拉一次快照做 diff**：

```java
public List<AclBinding> snapshot(Admin admin) throws Exception {
    AclBindingFilter any = AclBindingFilter.ANY;
    return admin.describeAcls(any)
                .values().get(any)
                .get(10, TimeUnit.SECONDS);
}

public String fingerprint(AclBinding a) {
    // 稳定排序后拼接，便于 diff
    return String.join("|",
            a.pattern().resourceType().name(),
            a.pattern().patternType().name(),
            a.pattern().name(),
            a.entry().principal(),
            a.entry().operation().name(),
            a.entry().permissionType().name(),
            a.entry().host());
}

public void audit(Admin admin) throws Exception {
    Set<String> now = snapshot(admin).stream().map(this::fingerprint).collect(toSet());
    Set<String> today = Files.readAllLines(SNAPSHOT).stream().collect(toSet());
    Set<String> added = Sets.difference(now, today);
    Set<String> removed = Sets.difference(today, now);
    if (!added.isEmpty() || !removed.isEmpty()) {
        alert("ACL drift: +" + added + " -" + removed);
    }
    Files.write(SNAPSHOT, now);
}
```

再配合 broker 侧的 deny 日志（`kafka.authorizer.logger`），就能形成「授权快照 + 拒绝事件」两条对账线。生产上更稳的做法是把这些数据打到审计日志系统，和 IAM 变更工单关联。

## 七、Kafka 4.x 之后的注意点

- **ZooKeeper 移除**：4.0 起只能跑 KRaft，`AclAuthorizer` 随 ZK 一起退场，`StandardAuthorizer` 是唯一选择；老的 `--zookeeper` 参数已经不可用；
- **ACL 存在 `__cluster_metadata` 里**：意味着 ACL 的变更和元数据快照一起走，备份集群时元数据日志一起备；
- **迁移检查清单**：SCRAM 凭据（每个用户每个机制）→ ACL（含 group 与 transactional id）→ super users → listener 配置 → 客户端 `security.protocol` 与 `sasl.mechanism`。漏任何一项，表现都是「认证失败」或「没权限」，而这两者在前端看起来常常是同一个错误；
- **配额**：认证和授权之后别忘了配额。`kafka-configs.sh --alter --entity-type users --entity-name app-orders --add-config 'producer_byte_rate=1048576,consumer_byte_rate=2097152'`，否则一个重试风暴的业务能把整个集群带宽打满。用户级配额与 client-id 级配额取**较小值**，这条规则在设计限流方案时很容易算错。

## 八、面试追问

**Q1：Kafka 的 ACL 有 DENY 吗？**
没有，只有 ALLOW。想实现「黑名单」只能靠不给权限 + 网络隔离；这一点和 Redis ACL 的 `-@all` / `~` 语法、Linux 的 `deny` 规则都不同，答题时点出来会很加分。

**Q2：为什么给了 `Write` 还会报 `TopicAuthorizationException`？**
因为 producer 需要的常常是 `Write` + `Describe`；在没有 `Describe` 的情况下，获取 metadata 就被拒。反过来，「消费给了 `Read` 却报 `GroupAuthorizationException`」是另一个高频对称错误。

**Q3：SCRAM 相比 PLAIN 的优势是什么？**
broker 不存明文，存的是 PBKDF2(salt, iterations) 的哈希；认证过程是挑战-应答，密码不在网络上明文传输（虽然仍需 TLS 保护 channel binding 与防中间人）。局限是：它只解决「证明知道密码」，不解决凭据的撤销与过期——那要靠凭据管理流程。

**Q4：KRaft 下 ACL 变更怎么生效？**
走 Admin API 写元数据日志，所有 broker 通过元数据复制看到，`StandardAuthorizer` 在内存里维护匹配结构。因为存在元数据里，ACL 的可见性是**最终一致**的（秒级），所以批量 `--add` 之后立刻压测，偶尔会看到瞬间的授权失败，属于正常窗口。

**Q5：如何做到「外部接入必须认证、内部免认证」？**
两套 listener + 网络隔离：`INTERNAL` 只绑内网网卡/安全组只放内网段，`SASL_SSL` 面向外网。注意 **ACL 是全局的、与 listener 无关**，所以「免认证」只能由网络可达性保证，不能由 Kafka 自己保证。

## 小结

- 认证和授权是两条独立链路：**listener + protocol map + SASL 机制**决定「你是谁」，**ACL（principal/resource/operation）+ 授权器**决定「你能干什么」；
- SCRAM 凭据是逐机制的，`iterations` 存在凭据里；密码里的特殊字符会破坏配置语法；
- ACL 只有 ALLOW；`Describe` 的缺失会伪装成「完全没有权限」；`listTopics` 会静默过滤；
- KRaft + `StandardAuthorizer` 是 4.x 的唯一路线，迁移时不要把凭据和 ACL 落在旧集群；
- 安全做到最后，一定是**可对账**：审计快照、拒绝日志、配额与轮换流程，缺一不可。
