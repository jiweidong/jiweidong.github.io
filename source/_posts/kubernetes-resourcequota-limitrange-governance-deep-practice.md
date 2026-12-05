---
title: 【云原生】ResourceQuota 与 LimitRange 深度实战：配额、默认值注入与多租户容量治理
date: 2026-12-05 08:10:00
tags:
  - Kubernetes
  - 云原生
  - 资源管理
  - Java
categories:
  - 云原生
author: 东哥
---

# 【云原生】ResourceQuota 与 LimitRange 深度实战

## 前言

Kubernetes 里最容易被误解的一对对象就是 `ResourceQuota` 和 `LimitRange`。

常见的认知偏差：

- 以为配了 `ResourceQuota` 就能防住单个 Pod 吃满节点 —— **不能，它只管命名空间总量，不管单 Pod 上限**；
- 以为 Pod 不写 `resources` 也能跑 —— 在有配额的命名空间里，**没有 requests 的 Pod 会被直接拒绝**；
- 以为配额是"软限制" —— 它是**准入时的硬校验**，超了就是 `403 Forbidden`，不会自动缩容；
- 以为 `LimitRange` 是"限制" —— 它更重要的作用是**给没写 resources 的 Pod 注入默认值**。

结果就是：上线时 Pod 创建失败、HPA 扩容卡在配额、节点资源被 requests 占满但实际利用率 10%、多租户环境里一个团队把整集群 quota 吃光。

站内已有 `k8s-scheduling-hpa-vpa-practice` 讲调度与弹性、`k8s-pod-eviction-jvm-memory-governance` 讲驱逐与 JVM 内存、`kubernetes-poddisruptionbudget-node-drain-deep-practice` 讲节点维护。本篇专攻**资源配额与默认值这一层**：配额语义、LimitRange 注入、QoS 联动、配额碎片、多租户模型与 Java 侧观测。

---

## 一、ResourceQuota 到底管什么

### 1.1 三种配额维度

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    # ① 计算资源总量（requests 与 limits 分开算）
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.cpu: "40"
    limits.memory: 80Gi

    # ② 对象数量
    pods: "200"
    services: "20"
    configmaps: "50"
    persistentvolumeclaims: "30"
    services.loadbalancers: "2"
    services.nodeports: "0"

    # ③ 存储总量
    requests.storage: 500Gi
    requests.ephemeral-storage: 100Gi

    # ④ 特定 StorageClass 的存储
    gold.storageclass.storage.k8s.io/requests.storage: 100Gi
```

关键规则：

- **`requests` 和 `limits` 必须分别配**。只配 `limits.cpu` 不配 `requests.cpu`，那么"必须设置 requests"的校验不会通过（因为 `requests.cpu` 这个 key 存在时，所有 Pod 都必须声明 `requests.cpu`）。
- **`cpu` 和 `memory` 是两条独立的配额线**，不会互相换算。
- **对象数量配额**（`pods`、`services` 等）与资源配额写在同一个对象里，一起生效。

### 1.2 Scope：把配额切成几块

`ResourceQuota` 支持按 Pod 的"属性"再切一层作用域：

```yaml
spec:
  hard:
    pods: "50"
  scopeSelector:
    matchExpressions:
      - scopeName: PriorityClass
        operator: In
        values: ["high"]
```

支持的 scope：

| scope | 含义 | 典型用途 |
|---|---|---|
| `Terminating` | `activeDeadlineSeconds >= 0` 的 Pod（Job/批处理） | 限制批任务数量 |
| `NotTerminating` | 普通长驻 Pod | 限制在线服务 |
| `BestEffort` | 未设任何 requests/limits | 禁止 BestEffort 抢占 |
| `NotBestEffort` | 设了 requests 或 limits | 主流用法 |
| `PriorityClass` | 按 PriorityClass 名匹配 | 在线/离线资源隔离 |

**注意**：同一个命名空间里，**每个 scope 只能有一个 ResourceQuota**，否则配额计算会互相覆盖，出现"配额看起来没生效"的诡异现象。

### 1.3 配额是准入校验，不是运行时限制

```
kubectl apply pod
  → Admission: ResourceQuota admission controller
  → 查询 namespace 当前 used
  → used + 新 Pod 的 requests/limits > hard ?
      → 拒绝：403 exceeded quota
      → 通过：写入 etcd
```

两个推论：

1. **配额不限制单个 Pod**。一个 `limits.memory: 64Gi` 的 Pod，只要命名空间总配额够，照样能创建 —— 想限制单 Pod，用 `LimitRange`。
2. **已运行的 Pod 不会因为配额调小被杀**。调小 `hard` 只影响后续创建；如果 `used > hard`，该命名空间会进入"只能删不能建"的状态。

---

## 二、LimitRange：默认值注入才是主角

### 2.1 三个能力

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: team-a-defaults
  namespace: team-a
spec:
  limits:
    - type: Container
      # ① 注入默认值（没写就补上）
      default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 100m
        memory: 256Mi
      # ② 硬边界
      min:
        cpu: 50m
        memory: 64Mi
      max:
        cpu: "4"
        memory: 8Gi
      # ③ limit/request 比例上限
      maxLimitRequestRatio:
        cpu: "10"
        memory: "4"
    - type: PersistentVolumeClaim
      min:
        storage: 1Gi
      max:
        storage: 100Gi
```

### 2.2 顺序很重要

准入链上的顺序是：

```
MutatingAdmissionWebhook → LimitRange（注入默认值）→ ResourceQuota（校验总量）
```

所以：

- **LimitRange 先跑**，把默认值填进 Pod spec；
- **ResourceQuota 后跑**，看到的是"已经补全默认值"的 Pod；
- 如果没有 LimitRange，一个不写 resources 的 Pod 在有 `requests.cpu` 配额的命名空间里会被拒；有了 LimitRange 就会被自动补成 `100m/256Mi`，顺利通过。

这是**新团队接入多租户集群时最常见的第一个坑**。

### 2.3 maxLimitRequestRatio 的实战意义

`maxLimitRequestRatio: 4` 表示 `limit ≤ request × 4`。它的作用是**防止有人用极低的 request 换取调度，再用极高的 limit 抢占**：

```yaml
resources:
  requests: { cpu: 100m }   # 调度器只按 100m 算
  limits:   { cpu: "8" }    # 实际能跑 80 倍
```

这种 Pod 的 QoS 是 Burstable，节点资源紧张时会被驱逐，但在不紧张时会严重干扰同节点其他 Pod。比例限制能把它拦在准入阶段。

---

## 三、QoS 与配额的联动

| QoS | 条件 | 驱逐优先级 | 配额视角 |
|---|---|---|---|
| Guaranteed | 所有容器 requests == limits，且都设置了 | 最低 | `requests == limits`，配额占用最"实" |
| Burstable | 至少一个容器设了 requests 或 limits，但不满足 Guaranteed | 中 | 配额按 requests 算，实际可能超用 |
| BestEffort | 所有容器都没设 requests/limits | 最高 | 通常被 `BestEffort` scope 配额直接禁掉 |

**关键点：配额只按 requests 记账，但节点按实际使用决定驱逐。**

这带来一个反直觉的现象：

```
命名空间配额 requests.memory = 40Gi
20 个 Pod，每个 requests 2Gi，limits 4Gi
→ 配额刚好用满
→ 实际内存使用可能只有 10Gi（利用率 25%）
→ 但新 Pod 已经创建不了了
```

**配额是"预留制"，不是"计量制"**。所以容量规划必须按 requests 做，不能按实际用量做。

---

## 四、配额的五个计算陷阱

### 4.1 initContainer 取最大值，不是求和

```yaml
initContainers:
  - resources: { requests: { cpu: "2" } }   # 初始化时用 2 核
containers:
  - resources: { requests: { cpu: "500m" } } # 运行时用 0.5 核
```

Pod 的**有效 request = max(2, 0.5) = 2 核**（init 容器串行执行，取最大）。但 **sidecar（普通容器）是求和**：两个容器各 500m，Pod 就是 1 核。

### 4.2 Pod overhead 也要算

使用 RuntimeClass（如 gVisor、Kata）时，Pod 有 `overhead`：

```yaml
overhead:
  cpu: 250m
  memory: 128Mi
```

配额校验包含 overhead。很多人算完容器 requests 发现"还差一点"，就是漏了这个。

### 4.3 ephemeral-storage 是独立配额

容器的可写层、`emptyDir`、日志都算 ephemeral-storage。**不配 `requests.ephemeral-storage` 时，Pod 的驱逐阈值按节点磁盘压力算**，容易出现"日志写满节点磁盘导致全节点驱逐"。配额里配 `requests.ephemeral-storage` 能强制团队声明。

### 4.4 配额碎片

```
节点：16 核
已调度：3 个 Pod × 5 核 = 15 核
剩余：1 核
新 Pod requests 2 核 → Pending
```

但配额层面 `used = 15/20`，看起来还有空间。**配额够 ≠ 能调度**。这是配额告警与调度失败告警必须分开看的原因。

### 4.5 HPA 扩容撞配额

```yaml
# HPA 想扩到 30 副本
# 每个副本 requests 1 核 → 需要 30 核
# 配额 requests.cpu: 20
→ 扩到 20 个副本就停住，HPA 事件里是 FailedCreate
```

这个失败**不会体现在 HPA 的 `currentReplicas` 上**（它显示 30 desired / 20 current），要去看 Deployment 的 `ReplicaFailure` 条件。生产上必须给"配额使用率 > 80%"配告警，否则大促扩容时才发现扩不上去。

---

## 五、多租户配额模型

### 5.1 三层结构

```
Cluster
├── tenant-a (Namespace)
│   ├── ResourceQuota: 总配额 40 核 / 80Gi
│   ├── LimitRange: 默认值 + 单 Pod 上限
│   └── 子命名空间 (team-a-prod / team-a-dev) 各自再分
└── tenant-b ...
```

推荐做法：

| 层级 | 对象 | 职责 |
|---|---|---|
| 集群 | `ClusterResourceQuota`（OpenShift）或自定义控制器 | 防止单租户吃满集群 |
| 租户 | `ResourceQuota` | 租户总预算 |
| 环境 | `ResourceQuota` + `LimitRange` | prod/dev 分账，dev 用低优先级 |
| 应用 | `LimitRange`（可选） | 单服务上限 |

### 5.2 用 PriorityClass 做超卖

在线服务用 `high` 优先级、`NotBestEffort` 配额；离线批任务用 `low` 优先级、`Terminating` 配额。节点资源紧张时，离线任务先被驱逐，在线服务不受影响。

```yaml
# 离线批任务配额
spec:
  hard: { pods: "100", requests.cpu: "50" }
  scopeSelector:
    matchExpressions:
      - { scopeName: PriorityClass, operator: In, values: ["batch-low"] }
```

### 5.3 配额回收不是自动的

删掉 Deployment 后，Pod 进入 `Terminating`，**配额要等 Pod 真正删除后才释放**。如果 Pod 卡在 `Terminating`（比如有 finalizer、或节点失联），配额会一直被占着。

排查：

```bash
kubectl get resourcequota -n team-a -o yaml | grep -A20 status
kubectl get pods -n team-a --field-selector status.phase!=Running
```

---

## 六、Java 侧：启动自检与指标上报

### 6.1 启动前确认自己不会被配额卡死

```java
@Component
@ConditionalOnProperty(name = "k8s.quota.self-check.enabled", havingValue = "true")
public class QuotaSelfCheck implements ApplicationRunner {

    private final KubernetesClient k8s;
    private final String namespace = System.getenv("POD_NAMESPACE");

    @Override
    public void run(ApplicationArguments args) {
        ResourceQuotaList quotas = k8s.resourceQuotas().inNamespace(namespace).list();
        for (ResourceQuota q : quotas.getItems()) {
            Map<String, Quantity> hard = q.getSpec().getHard();
            Map<String, Quantity> used = q.getStatus().getUsed();
            hard.forEach((k, h) -> {
                Quantity u = used.getOrDefault(k, new Quantity("0"));
                double ratio = u.getNumericalValue() / (double) h.getNumericalValue();
                if (ratio > 0.85) {
                    log.warn("命名空间 {} 配额 {} 已用 {}%({}/{})",
                        namespace, k, String.format("%.1f", ratio * 100), u, h);
                }
            });
        }
        // 只告警不阻断：配额紧张不应阻止已有 Pod 启动
    }
}
```

依赖：

```xml
<dependency>
  <groupId>io.fabric8</groupId>
  <artifactId>kubernetes-client</artifactId>
  <version>6.13.0</version>
</dependency>
```

### 6.2 Prometheus 侧

kube-state-metrics 直接暴露：

```promql
# 配额使用率
kube_resourcequota{type="used"} / kube_resourcequota{type="hard"} > 0.85

# 某命名空间 Pod 数量配额
kube_resourcequota{resource="pods", type="hard"}
```

告警规则：

```yaml
- alert: NamespaceQuotaNearLimit
  expr: |
    (kube_resourcequota{type="used"} / kube_resourcequota{type="hard"} > 0.85)
    and kube_resourcequota{type="hard"} > 0
  for: 10m
  labels: { severity: warning }
  annotations:
    summary: "命名空间 {{ $labels.namespace }} 的 {{ $labels.resource }} 配额已用 {{ $value | humanizePercentage }}"
```

---

## 七、八个生产踩坑

1. **只配 ResourceQuota 不配 LimitRange**：团队不写 resources 的 Pod 全部创建失败，报 `failed quota: must specify limits.cpu`。
2. **配额按 limits 配、应用按 requests 想**：`limits.cpu` 配额 40 核，但 20 个 Pod 各 request 1 核 limit 4 核，实际调度只用 20 核，配额却卡在 40/40。
3. **scope 冲突**：同一命名空间建了两个 `NotBestEffort` 配额，第二个的 `used` 一直是 0，看起来"没生效"。
4. **HPA 与配额脱节**：扩容失败只在 Deployment 事件里，没配告警，大促当天才发现。
5. **ephemeral-storage 不设**：日志把节点磁盘写满，触发全节点驱逐（与 JVM 堆转储打满 disk 是同一类事故）。
6. **配额调小后无法回滚**：`used > hard` 时新 Pod 一律拒绝，想恢复只能先删 Pod 或临时调大。
7. **Terminating Pod 占配额**：节点 NotReady 时 Pod 卡住，配额迟迟不释放，扩容失败。
8. **忘记 PriorityClass 配额**：高优先级 Pod 绕过普通配额，把集群资源吃光。

---

## 八、五个面试追问

**Q1：ResourceQuota 和 LimitRange 的区别？**

`ResourceQuota` 管**命名空间总量**（准入时校验总量），`LimitRange` 管**单个 Pod/容器的默认值与边界**（准入时注入、校验单对象）。二者是"总量控制"与"单点约束"的关系，必须配合使用。

**Q2：为什么 Pod 没写 requests 会被拒绝？**

因为配额对象里声明了 `requests.cpu` 这个 key。Kubernetes 的语义是：**一旦配额声明了某个资源维度，该命名空间下所有 Pod 都必须显式声明该维度**。解决办法是配 LimitRange 自动注入默认值。

**Q3：配额超了会怎样？在线服务会被杀吗？**

不会。配额只在**创建/更新**时校验，已运行的 Pod 不受影响。如果调小 hard 导致 `used > hard`，命名空间进入"只读"状态：不能创建新 Pod，但已有 Pod 继续跑。

**Q4：Guaranteed 的 Pod 会占更多配额吗？**

配额按 `requests` 记账。Guaranteed 意味着 `requests == limits`，所以它占的配额等于 limits，看起来"更贵"。但从节点稳定性看，它最不容易被驱逐。**配额成本与稳定性是两件事**。

**Q5：如何限制单个 Pod 最多用 4 核？**

`LimitRange` 的 `max.cpu: "4"`。`ResourceQuota` 做不到这件事——它只看总量。

---

## 总结

- **ResourceQuota = 命名空间总量准入校验**，按 requests 记账，不限制单 Pod，不杀已运行 Pod；
- **LimitRange = 默认值注入 + 单对象边界**，是多租户接入的必需品，且执行顺序在配额之前；
- **配额够 ≠ 能调度**，配额碎片与节点容量是两套账；
- **HPA + 配额**必须联合告警，否则扩容失败会静默发生；
- 多租户用"总量配额 + 单点限制 + PriorityClass 分域"三层模型，比单纯调大配额可靠得多。
