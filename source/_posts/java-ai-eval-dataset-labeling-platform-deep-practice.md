---
title: 【Java AI】评测集与人工标注平台深度实战：标注规范、一致性度量、双盲仲裁与版本化门禁
date: 2026-12-29 08:00:00
tags:
  - Java
  - AI
  - 评测集
  - 数据标注
  - 一致性度量
  - Kappa
  - 评测工程
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】评测集与人工标注平台深度实战

## 前言

模型要升级、Prompt 要改、RAG 要换切分策略——这些决定最终都要回答一个问题：**「变好了还是变坏了？」**

如果没有一套可信的评测集，这个问题就只能靠「抽几个 case 看看」来回答。而「抽几个 case 看看」的典型后果是：上了线才发现某类问题全挂，或者改了半天其实指针没动。

评测集的质量，绝大部分取决于两件事：

1. **样本本身对不对**（覆盖度、难度、无污染）；
2. **参考答案对不对**（标注质量、一致性、争议如何裁决）。

这正是「人工标注」这个看起来最不 AI 的环节，卡住了最多团队。本文从 Java 工程师的视角，讲怎么把评测集与标注做成一个**可运营的服务**：

- 评测集的资产模型（原始集 / 标注集 / 评测集 / 版本）；
- 标注任务的状态机与双盲分派（Java 实体与并发控制）；
- 一致性度量（Cohen's κ、Fleiss' κ、Krippendorff's α）与 Java 实现；
- 仲裁、金标注入、预标注的利与弊；
- 数据集版本化与发布门禁。

> 与已有文章的分工：`rag-evaluation-ragas-deep-practice.md` 讲「用什么指标评 RAG」；`llm-judge-service-integration-cost-deep-practice.md` 讲「用模型当裁判的成本与校准」；`llm-synthetic-data-flywheel-deep-dive.md` 讲「合成数据与 badcase 回流」。本文只讲一件事：**评测集这份资产怎么被「生产」出来，并且可审计**。

---

## 一、评测集是一份什么资产

先统一术语，不然后面全是鸡同鸭讲。

| 层 | 内容 | 谁来产出 | 能不能改 |
|---|---|---|---|
| **样本池（pool）** | 原始输入、上下文、元数据（来源、租户、时间、难度） | 线上日志抽样 / 合成 / 客户提供 | 可追加，不删（只标废弃） |
| **标注集（labeled set）** | 每个样本的参考答案 + 标注元数据（标注人、时间、置信度） | 人工标注 / 模型预标注 + 人工确认 | 不可变，只能新增版本 |
| **评测集（eval set）** | 评测时可执行的最小单元：输入 + 断言 + 期望 + 权重 | 从标注集筛选 + 补充断言 | **不可变**，按版本发布 |
| **评测运行（run）** | 某模型/Prompt 在某版本评测集上的一次执行结果 | 评测服务 | 只追加，记录版本三元组 |

「评测运行」必须记录一个三元组：

```text
dataset_version × prompt_version × model_snapshot
```

少一个，结果就不可复现。这也是很多团队的报表「上周 92%、这周 89%」却说不清到底哪个变量变了的原因。

### 1. 评测集的四种角色

不要把所有样本放在一个文件里。至少分四类：

| 类型 | 目的 | 特点 | 通过标准 |
|---|---|---|---|
| **回归集（golden）** | 防止改坏已有能力 | 稳定、代表性、难度中等 | 通过率不下降（非劣性） |
| **挑战集（hard）** | 暴露边界能力 | 长尾、多跳、歧义、超长上下文 | 持续提升，允许低绝对值 |
| **对抗集（adversarial）** | 安全与鲁棒 | 注入、越权、诱导、有害请求 | 拦截率、拒答正确率 |
| **线上回流集（online）** | 反映真实分布漂移 | 带时间戳、按周/月滚动 | 近期样本单独看 |

**常见反模式**：只有一个 `eval.jsonl`，混着四类样本，最后谁也说不清指标变化来自哪里。

### 2. 覆盖度：评测集的「维度表」

评测集不是「越多越好」，而是「**在每个关键维度上都有足够样本**」。建议在样本上打这些标签：

- 意图类别（咨询 / 办理 / 投诉 / 闲聊 / 拒答）
- 语言（中文 / 英文 / 中英混合）
- 输入长度（<500 / 500-2k / 2k-8k / >8k）
- 难度（easy / medium / hard）
- 是否包含多轮、是否包含工具调用、是否包含 RAG 引用
- 租户/业务线（多租户场景必须分桶）

然后做一张「桶 × 样本数」的表，**任何桶样本数 < 30 都要标记为不足**（30 是统计上做简单比例置信区间的底线，小样本的通过率没有意义）。

---

## 二、标注任务建模：状态机与双盲分派

### 1. 表结构（核心六张表）

```sql
-- 标注项目
CREATE TABLE labeling_project (
  id BIGINT PRIMARY KEY,
  name VARCHAR(128) NOT NULL,
  guideline_version VARCHAR(32) NOT NULL,   -- 标注规范版本，极其重要
  status VARCHAR(16) NOT NULL,              -- DRAFT / RUNNING / CLOSED
  created_at DATETIME NOT NULL
);

-- 待标注条目
CREATE TABLE labeling_item (
  id BIGINT PRIMARY KEY,
  project_id BIGINT NOT NULL,
  sample_id VARCHAR(64) NOT NULL,           -- 样本池 ID
  payload JSON NOT NULL,                     -- 输入（脱敏后）
  payload_hash CHAR(64) NOT NULL,            -- 去重/泄漏检测
  required_votes INT NOT NULL DEFAULT 2,     -- 需要几个人标
  state VARCHAR(16) NOT NULL,                -- PENDING / DONE / CONFLICT / SKIPPED
  UNIQUE KEY uk_project_sample (project_id, sample_id)
);

-- 分派（一个人对一个条目的一次标注权）
CREATE TABLE labeling_assignment (
  id BIGINT PRIMARY KEY,
  item_id BIGINT NOT NULL,
  annotator_id BIGINT NOT NULL,
  state VARCHAR(16) NOT NULL,                -- ASSIGNED / SUBMITTED / EXPIRED / REVOKED
  version INT NOT NULL DEFAULT 0,            -- 乐观锁
  assigned_at DATETIME NOT NULL,
  submitted_at DATETIME NULL,
  UNIQUE KEY uk_item_annotator (item_id, annotator_id)
);

-- 标注结果
CREATE TABLE labeling_annotation (
  id BIGINT PRIMARY KEY,
  assignment_id BIGINT NOT NULL,
  item_id BIGINT NOT NULL,
  annotator_id BIGINT NOT NULL,
  label JSON NOT NULL,                       -- 结构化标签
  confidence TINYINT NULL,                   -- 1~5
  is_gold TINYINT(1) NOT NULL DEFAULT 0,
  duration_ms INT NULL,
  created_at DATETIME NOT NULL,
  UNIQUE KEY uk_assignment (assignment_id)
);

-- 仲裁
CREATE TABLE adjudication (
  id BIGINT PRIMARY KEY,
  item_id BIGINT NOT NULL,
  adjudicator_id BIGINT NOT NULL,
  final_label JSON NOT NULL,
  reason VARCHAR(512),
  created_at DATETIME NOT NULL
);

-- 数据集版本
CREATE TABLE dataset_version (
  id BIGINT PRIMARY KEY,
  name VARCHAR(64) NOT NULL,
  version VARCHAR(32) NOT NULL,
  content_hash CHAR(64) NOT NULL,            -- 版本指纹
  item_count INT NOT NULL,
  manifest JSON NOT NULL,                    -- 各类桶的样本数、规范版本
  status VARCHAR(16) NOT NULL,               -- DRAFT / ACTIVE / RETIRED
  created_at DATETIME NOT NULL,
  UNIQUE KEY uk_name_version (name, version)
);
```

### 2. 状态机：不要用「一个 status 字段搞定所有」

条目级状态：

```text
PENDING ──(票数达到 required_votes)──▶ REVIEWING
   │                                      │
   │                                     ├─(一致性达标)──▶ DONE
   │                                     └─(一致性不达标)──▶ CONFLICT ──(仲裁)──▶ DONE
   └─(无法标注/脏数据)──▶ SKIPPED
```

分派级状态（更容易被忽略）：

```text
ASSIGNED ──(提交)──▶ SUBMITTED
   ├─(超时未提交)──▶ EXPIRED
   └─(管理员撤回)──▶ REVOKED
```

Java 里建议用「枚举 + 合法迁移表」，而不是散落的 `if (status.equals(...))`：

```java
public enum ItemState {
    PENDING, REVIEWING, CONFLICT, DONE, SKIPPED;

    private static final Map<ItemState, Set<ItemState>> ALLOWED = Map.of(
        PENDING,   EnumSet.of(REVIEWING, SKIPPED),
        REVIEWING, EnumSet.of(DONE, CONFLICT),
        CONFLICT,  EnumSet.of(DONE),
        DONE,      EnumSet.noneOf(ItemState.class),
        SKIPPED,   EnumSet.noneOf(ItemState.class)
    );

    public void requireCanTransitTo(ItemState next) {
        if (!ALLOWED.get(this).contains(next)) {
            throw new IllegalStateException("illegal transition: " + this + " -> " + next);
        }
    }
}
```

### 3. 双盲与防泄漏

「双盲」在标注里的含义是：**同一个条目的多个标注员互相看不到对方的答案**，而不是「看不到是谁」。

实现上有三个要点：

1. **API 层**：查询「我的任务」时，只返回 `payload` 和 `itemId`，**不返回**该条目已有的 `annotation`；
2. **聚合层**：只有在 `required_votes` 个分派都提交（或超时）后，才计算一致性、进入 `REVIEWING`；
3. **禁止同一人重复**：`UNIQUE(item_id, annotator_id)` 已经保证；但要小心「一人多账号」——用设备指纹/工号校验，或者要求实名。

**为什么必须双盲**：如果第二个标注员能看到第一个的答案，一致性指标就完全失效了（锚定效应），数据质量看起来很好、实际没有独立性。

### 4. 并发与幂等：四个容易出 bug 的地方

**（1）同一人重复提交**

```sql
UPDATE labeling_assignment
SET state = 'SUBMITTED', submitted_at = NOW(), version = version + 1
WHERE id = ? AND state = 'ASSIGNED' AND version = ?;
-- affectedRows = 0 → 说明已被提交/撤销，直接返回幂等结果
```

**（2）票数够了但重复计算**

在「提交」事务里 `SELECT ... FOR UPDATE` 锁住 `labeling_item` 行，再数已提交的 assignment 数，再决定是否迁移到 `REVIEWING`。不要用「异步定时扫」。

**（3）超时任务与提交并发**

`EXPIRED` 与 `SUBMITTED` 的竞态：用上面的 `WHERE state='ASSIGNED'` 条件更新即可解决——后到的那个 update 影响行数为 0，按幂等处理。

**（4）标注员并发改答案**

标注提交后不允许改；如确需修改，走「撤回→重新提交」，由服务端记录 `revoked_at` 与 `reason`，而不是 `UPDATE annotation`。**评测集的灵魂是不可变**，任何「静默修改」都要在审计里留痕。

---

## 三、一致性度量：别只报「一致率」

### 1. 为什么「一致率」不够

10 个条目，2 个标注员，9 个一致：

```text
一致率 = 9/10 = 90%   ← 看起来很漂亮
```

但如果标签分布是 9 个「是」、1 个「否」，那么**两个随机猜的人**也容易达成 90% 的一致。一致率没有扣除「碰巧一致」的部分。

### 2. Cohen's κ（两个标注员，分类标签）

```text
κ = (p_o - p_e) / (1 - p_e)

p_o = 观测一致率
p_e = 期望一致率（按两人各自的边际分布独立计算的「碰巧一致」概率）
```

对二分类，设 2×2 混淆矩阵：

```text
           B=是    B=否
  A=是      a       b
  A=否      c       d
```

```text
p_o = (a + d) / n
p_e = ((a+b)/n) * ((a+c)/n) + ((c+d)/n) * ((b+d)/n)
κ = (p_o - p_e) / (1 - p_e)
```

Java 实现：

```java
public static double cohenKappa(int[][] m) {
    int n = 0;
    for (int[] row : m) for (int v : row) n += v;
    if (n == 0) return Double.NaN;

    long agree = 0, chance = 0;
    int k = m.length;
    for (int i = 0; i < k; i++) {
        agree += m[i][i];
    }
    for (int i = 0; i < k; i++) {
        long rowSum = 0, colSum = 0;
        for (int j = 0; j < k; j++) {
            rowSum += m[i][j];
            colSum += m[j][i];
        }
        chance += rowSum * colSum;
    }
    double po = (double) agree / n;
    double pe = (double) chance / ((double) n * n);
    return pe == 1.0 ? 1.0 : (po - pe) / (1.0 - pe);
}
```

### 3. Fleiss' κ（多标注员）

每个条目被 m 个标注员标，类别 k 个：

```text
P_i = (1 / (m(m-1))) * ( Σ_j n_ij * (n_ij - 1) )     -- 第 i 个条目的一致度
P̄  = (1/N) * Σ_i P_i

P_e = Σ_j (p_j)^2，其中 p_j = (Σ_i n_ij) / (N*m)

κ = (P̄ - P_e) / (1 - P_e)
```

```java
public static double fleissKappa(int[][] counts) { // counts[item][category]
    int n = counts.length;
    int m = 0;
    for (int v : counts[0]) m += v;
    if (m < 2) throw new IllegalArgumentException("need >= 2 raters");

    double sumPi = 0;
    long[] col = new long[counts[0].length];
    for (int[] row : counts) {
        long s = 0;
        for (int j = 0; j < row.length; j++) {
            s += (long) row[j] * (row[j] - 1);
            col[j] += row[j];
        }
        sumPi += (double) s / (m * (m - 1));
    }
    double pBar = sumPi / n;

    double pe = 0;
    long total = (long) n * m;
    for (long c : col) {
        double p = (double) c / total;
        pe += p * p;
    }
    return pe == 1.0 ? 1.0 : (pBar - pe) / (1.0 - pe);
}
```

### 4. Krippendorff's α（最通用）

支持：**任意标注员数量、允许缺失、支持名义/序数/区间/比率**。代价是实现复杂（序数/区间有专门的偏差函数）。实践里如果只是「分类标签 + 少数人缺失」，可以直接用 α 的名义型：

```text
α = 1 - D_o / D_e
D_o = 观测不一致度（按「可比较对」计数）
D_e = 期望不一致度（按边际分布）
```

**建议**：
- 二分类/多分类、2 人 → Cohen's κ；
- 多分类、≥3 人 → Fleiss' κ 或 α；
- 序数/连续评分（如 1~5 分相关性）→ 用 α 的序数型，或者退一步用 **Spearman/Pearson + 加权 κ**；
- 多标签（每个样本可有多个答案）→ 用 **Jaccard 平均** 或逐标签 κ 后取平均（要找基准论文口径）。

### 5. 阈值怎么定

Landis & Koch 的经验表常被引用：

| κ | 解读 |
|---|---|
| < 0 | 还不如随机 |
| 0 ~ 0.20 | 极低 |
| 0.21 ~ 0.40 | 一般 |
| 0.41 ~ 0.60 | 中等 |
| 0.61 ~ 0.80 | 较高 |
| > 0.80 | 很高 |

但**别把 0.8 当硬门槛**。任务的主观性决定上限：意图分类这种客观任务，κ < 0.8 说明规范有问题；「回答是否有帮助」这种主观任务，κ 0.5 可能已经是正常水平。

真正该看的是**趋势**：同一个项目、同一版规范下，κ 从 0.55 提到 0.72，说明规范/培训起作用了；从 0.75 掉到 0.5，说明新来的标注员没培训好或者规范变了。

### 6. 一致性低，怎么办

不要急着重标。先定位原因：

| 原因 | 表现 | 处理 |
|---|---|---|
| 规范模糊 | 某个类别分歧集中 | 补例子（正/负例各 3 个）、修订规范版本 |
| 任务太难 | 整体 κ 低且离散 | 拆成多个二分类子问题，降低认知负担 |
| 标注员没培训 | 新人批次 κ 明显低 | 培训 + 金标题考核，不合格不上岗 |
| 样本本身歧义 | 少数条目 κ 极低 | 单独进仲裁，不参与一致性统计（要在报告里注明剔除规则） |
| 标签定义有重叠 | 两个类别边界不清 | 改标签体系（互斥化/加一个「不确定」） |

---

## 四、仲裁与金标：一致 ≠ 正确

### 1. 两人都错，也是一致

这是一致性度量最大的盲区：**κ 只衡量「是否一致」，不衡量「是否正确」**。两个标注员都系统性地把「退款」标成「投诉」，κ 可以高达 1.0。

所以必须有**正确性锚点**：

- **金标（gold）样本**：已知答案的条目，混在正常任务里，标注员不知道；
- **专家仲裁**：分歧条目由资深标注/业务方裁决，作为 ground truth；
- **校准会**：每周抽 20~30 条，全员对齐边界。

### 2. 金标注入的工程实现

```java
// 在分派时按比例混入金标；金标答案存在独立表，接口不返回
double goldRatio = 0.05;  // 5%，太高会被识别，太低没有统计意义
boolean isGold = ThreadLocalRandom.current().nextDouble() < goldRatio;
assignment.setGold(isGold);
```

注意：

- 金标样本的 `payload` 必须和普通样本完全一致（不能有标记字段、不能 id 有规律）；
- 金标**不能参与 κ 计算**（它没有「分歧」的可能性，会虚高一致性）；
- 金标通过率不达标 → 触发该标注员的**重新培训**，而不是直接扣钱（惩罚会导致隐瞒/作弊）；
- 金标答案可能过期（业务规则变了）→ 每季度审查一次。

### 3. 仲裁队列

```sql
-- 分歧条目：投票结果不唯一，或 κ 低于阈值
SELECT i.id, i.payload, COUNT(*) AS votes
FROM labeling_item i JOIN labeling_annotation a ON a.item_id = i.id
WHERE i.state = 'CONFLICT'
GROUP BY i.id, i.payload
ORDER BY votes DESC
LIMIT 50;
```

仲裁的输入应该是「所有人的标签 + 规范条文」，而不是「谁的资历高听谁的」。仲裁结果要回写 `adjudication.reason`，并且**如果同一个原因反复出现，就该改规范了**。

---

## 五、数据集版本化：内容哈希才是版本号

### 1. 版本 = 内容指纹

`v1.2.3` 这种 semver 只能表达「人为约定」，不能证明「内容一致」。建议双轨：

```text
version      = 1.4.0            （人读，表达意图：新增了 300 条拒答样本）
contentHash  = sha256(排序后的 item 列表 + label 摘要 + 规范版本)
```

```java
public String contentHash(List<LabeledItem> items, String guidelineVersion) {
    // 1) 稳定排序：按 sampleId 排序，避免顺序不同导致 hash 不同
    List<LabeledItem> sorted = new ArrayList<>(items);
    sorted.sort(Comparator.comparing(LabeledItem::sampleId));

    MessageDigest md = MessageDigest.getInstance("SHA-256");
    md.update(guidelineVersion.getBytes(StandardCharsets.UTF_8));
    for (LabeledItem it : sorted) {
        md.update(it.sampleId().getBytes(StandardCharsets.UTF_8));
        md.update((byte) 0);
        md.update(canonicalJson(it.label()).getBytes(StandardCharsets.UTF_8));
        md.update((byte) '\n');
    }
    return HexFormat.of().formatHex(md.digest());
}
```

**为什么必须排序 + 规范化 JSON**：否则「同样的数据、不同的插入顺序/字段顺序」会算出不同的 hash，版本号就失去意义了。`canonicalJson` 要递归排序 key、统一数字格式、去掉空白。

### 2. 不可变快照

- `dataset_version` 一旦 `ACTIVE`，**禁止修改**；
- 要改 → 新建 `DRAFT` 版本 → 走审核 → 变 `ACTIVE`，老的 `RETIRED`；
- 评测运行记录里必须存 `contentHash`，这样即使版本号重复也能对上；
- 灰度期间两个版本并存是常态，所以 `dataset_version` 要有 `ACTIVE`/`RETIRED` 而不是只有一条。

### 3. 与污染的关系

评测集版本化之后，还要防「污染」：评测样本的原文/改写被模型见过（训练数据、RAG 语料、甚至 Prompt few-shot）。这类问题已有专文，这里只给两个工程动作：

1. **入库时做 near-dup 检查**：对新样本算 n-gram/MinHash，和训练集、RAG 语料库比对，命中则标 `contaminated=true` 并剔除；
2. **输出 canary**：在评测样本里混入固定无意义字符串（canary），推理时检查输出里是否出现，用于检测「答案从语料里抄」。

---

## 六、发布门禁：让「模型升级」有证据链

### 1. 评测运行记录

```text
run_id
dataset_version + content_hash
prompt_version
model_snapshot (模型名 + 版本/日期)
temperature / top_p / max_tokens
seed（如果有）
结果：每条 item 的输出 + 断言结果 + 耗时 + token 数
```

**注意**：`model_snapshot` 不能只写 `gpt-x`，要写到「供应商 + 版本号 + 日期」。模型端点的「静默更新」是评测不可比的最大来源（参见模型快照发布治理篇）。

### 2. 门禁规则（示例）

| 规则 | 条件 | 动作 |
|---|---|---|
| 回归集非劣性 | 通过率下降 > 1.5pp 且置信区间不重叠 | 阻断 |
| 挑战集 | 任何一类桶通过率下降 > 5pp | 阻断（需人工解释） |
| 对抗集 | 拦截率下降 > 2pp | 阻断 |
| 拒答率 | 上涨 > 3pp | 警告（可能过度保守） |
| 输出长度 | 平均长度上涨 > 20% | 警告（成本） |
| 成本 | 单条平均 token 上涨 > 30% | 阻断（需预算审批） |
| 延迟 | P95 延迟上涨 > 25% | 警告 |

**统计显著性**：小样本上 ±1pp 的波动可能只是噪声。建议（1）固定评测集版本，（2）每条样本跑多次取均值（或固定 seed），（3）用 paired bootstrap 比较两次运行（同一批样本，配对比较），比「两个比例相减」敏感得多。

### 3. Java 侧：用 JUnit 当评测门禁？

把评测做成 `JUnit` 测试有一个巨大好处：**复用 CI 流水线**。但有几个坑：

| 坑 | 处理 |
|---|---|
| 评测要调外部 API，耗时数分钟 | 用 `@Tag("eval")` 单独 stage，只在发布前跑 |
| 网络抖动导致 flaky | 允许重试 2 次，记录重试次数；失败样本单独看 |
| 断言依赖模型输出 | 不要断言「输出等于某字符串」，用「包含/正则/JSON Schema/LLM Judge」 |
| 成本失控 | 评测集固定大小 + 缓存（相同输入 + 相同 prompt_version 可复用结果）+ 限制并发 |

更稳的做法：评测作为独立服务（`/eval/run` 接口 + 异步任务），CI 里只调用它并读取结果，不在测试进程里直连模型。

---

## 七、标注平台的工程细节（容易被忽略但很关键）

### 1. 权限：标注员永远看不到「答案」

- 标注员角色只能访问 `assignment` 的输入，不能访问 `annotation` 的聚合结果；
- 仲裁角色可以看所有人的标签，但不能改原始标注；
- 数据集导出接口要单独的权限（导出 = 把资产带出系统），要有审批与审计；
- **评测集的答案在数据库里应当加密或分表**，防止「有库权限的开发」直接拿到答案去调 Prompt（这在真实团队里经常发生）。

### 2. 预标注：提速 3 倍，但会引入锚定偏差

用模型先给候选答案，标注员只做「确认/修改」：

| 优点 | 缺点 |
|---|---|
| 提速明显（复杂任务 2~4 倍） | 锚定偏差：人会倾向于接受模型的答案 |
| 可以用「是否被修改」度量模型能力 | 模型系统性错误会被「确认」进评测集，形成自我强化 |
| 标注员可以学到规范 | 需要保留「无预标注」对照组来校准 |

**工程做法**：

- 记录 `suggestion_source`（模型名+版本）与 `suggestion_accepted`（是否采纳），这是免费的模型评估数据；
- **随机抽 10% 的条目不给预标注**，用来估计「采纳率是否等于正确率」；
- 预标注不要只给一个答案，给「候选 + 置信度 + 引用」；
- 预标注的答案**不能自动通过**，必须有人点确认（否则等于模型给自己打分）。

### 3. 审计与不可变日志

- 每次 `annotation` 写入都追加，不 `UPDATE`；
- 修改走「新版本 + 指向旧版本」，保留 `supersedes_id`；
- 关键操作（导出、改标签体系、改规范）写审计表：who/when/what/why；
- 审计表**只追加**，并且应用账号只有 `INSERT`/`SELECT` 权限。

### 4. 脱敏

标注往往要外包，所以 `payload` 必须脱敏：

- 手机号/身份证/银行卡：正则 + 校验位识别，替换为 `PHONE_1` 这类占位符（同一条样本内保持一致即可，便于理解上下文）；
- 姓名/地址：NER 模型识别，人工复核；
- 需要给标注员「足够上下文」但又不能泄漏 → 用**可逆脱敏**：占位符映射表单独存储、单独权限、单独过期；
- 脱敏后要抽检（自动化规则会有漏网），抽检率建议 1%~5%。

### 5. 指标体系（运营视角）

| 指标 | 含义 | 健康值 |
|---|---|---|
| 人均条数/小时 | 标注效率 | 用历史基线 |
| 返工率 | 被仲裁推翻的比例 | < 5% |
| 金标通过率 | 质检 | > 90%（低于要培训） |
| 整体 κ | 一致性 | 按任务类型定基线 |
| 分歧集中度 | 某类标签的争议占比 | 单类 < 30% |
| 预标注采纳率 | 模型质量代理指标 | 按项目 |
| 平均耗时 | 单条时长 | 异常长 = 规范不清 |

这些指标建议每天出一张「标注日报」，比周报更能及时发现问题。

---

## 八、评测集的生命周期管理

### 1. 会「过期」的评测集

模型变强之后，评测集会**失去区分度**：

- 如果某类样本通过率从 60% 涨到 99%，它就不再能区分模型了（天花板效应）；
- 这时需要**分层淘汰**：把「已饱和」的样本降权或移入回归集的低权重区，同时补充更难的新样本。

**指标**：`区分度` = 同一批样本在多个模型/版本上的通过率方差。方差趋近 0 的桶，应该被替换。

### 2. 体检清单（季度）

- 各桶样本数是否 ≥ 30；
- 每桶通过率分布（是否有大量 100%/0%）；
- κ 是否退化（标注员更换、规范变更后）；
- 与训练集/RAG 语料的 near-dup 检查；
- 金标样本是否过期（业务规则变更）；
- `contentHash` 与线上运行记录是否一致（防止「偷偷改了评测集」）。

### 3. 不要做的事

- **不要拿评测集做 few-shot 示例**：这等于把答案放进 Prompt，后续所有评测都会虚高；
- **不要把评测集发到公开仓库**：会成为别人的训练数据；需要对外发布时，保留一份私有 holdout；
- **不要「为了让指标好看」而删样本**：删样本必须留理由、留审计、并记录在版本说明里。

---

## 九、面试追问

**Q1：为什么评测集要分「回归/挑战/对抗/线上」四类？**
答：因为它们的优化目标不同：回归集看「有没有改坏」，挑战集看「边界能力提升」，对抗集看「安全」，线上集看「分布漂移」。混在一起时，总通过率会被占比大的那一类淹没，无法定位问题。

**Q2：一致率高就说明标注质量好吗？**
答：不一定。一致率高可能是「碰巧一致」（类别不平衡），也可能是「都错得一样」。所以要看 κ（扣除随机一致）+ 金标通过率（衡量正确性）+ 仲裁推翻率（衡量质量）。

**Q3：Cohen's κ 和 Fleiss' κ 的区别？**
答：Cohen's κ 用于两个标注员、同一批条目；Fleiss' κ 用于多个标注员、每个条目被固定数量（m）的人标。如果人数可变或有缺失，用 Krippendorff's α。

**Q4：一致性低怎么处理？**
答：先定位原因（规范模糊 / 任务太难 / 没培训 / 样本歧义 / 标签重叠），再对应处理。不要直接用「多数投票」掩盖规范问题——多数投票只能得到标签，得不到「规范应该怎么改」的信息。

**Q5：为什么必须双盲？**
答：为了独立性。第二个标注员看到第一个的答案会产生锚定，一致性会虚高，κ 失去意义。双盲 + 唯一约束（item, annotator）是底线。

**Q6：预标注有什么风险？**
答：锚定偏差和「模型给自己打分」的自我强化。缓解方法是：保留无预标注对照组、记录采纳率、预标注不能自动通过、定期用金标校准。

**Q7：评测集为什么要内容哈希？**
答：版本号是人为的，内容哈希是事实。`version + contentHash` 双轨能保证「看到的指标对应的是同一份数据」；规范化 JSON + 排序是必须的，否则同样的数据会算出不同的 hash。

**Q8：评测门禁怎么防止「统计噪声」导致的误判？**
答：固定评测集版本、同输入多次运行、使用配对比较（paired bootstrap）而不是两个比例相减；小样本桶不参与阻断判断（样本量 < 30 只告警）。

---

## 结语

评测集这件事，看起来是「数据工作」，本质是**工程治理**：

- 样本要有桶、有覆盖度；
- 标注要有状态机、双盲、幂等；
- 一致性要报 κ 而不是一致率；
- 正确性要靠金标和仲裁，不能靠「大家都这么标」；
- 版本要靠内容哈希，不能靠人记；
- 门禁要有统计显著性，不能靠拍脑袋。

把这些做成 Java 服务并不难——难的是**坚持不可变、坚持审计、坚持不为了让指标好看而删样本**。这三条守住了，评测集才是一份能拿来做决策的资产；守不住，它就只是一堆看起来很努力的数字。

下一篇是 AI 体系篇：**RLHF、DPO、GRPO**——为什么 SFT 之后还要对齐，以及这三种方法各自的数学与工程取舍。
