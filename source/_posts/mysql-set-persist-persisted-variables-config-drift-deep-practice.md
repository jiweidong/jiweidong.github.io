---
title: 【MySQL 运维】SET PERSIST 与 mysqld-auto.cnf 深度实战：那些「看不见的配置文件」和参数漂移
date: 2026-12-31 08:00:00
tags:
  - MySQL
  - 运维
  - 配置治理
  - Java
categories:
  - MySQL
author: 东哥
---

# 【MySQL 运维】SET PERSIST 与 mysqld-auto.cnf 深度实战

## 前言

线上有个经典的扯皮场面：

> 「这个参数谁改的？」
> 「我没动 my.cnf。」
> 「那为什么重启之后它还是生效了？」

答案往往就藏在数据目录里那个大多数人不看的文件：`mysqld-auto.cnf`。

MySQL 8.0 之后，动态参数有三条写入路径：`SET GLOBAL`（内存生效、重启丢弃）、改 `my.cnf`（重启生效、需要动文件）、`SET PERSIST`（内存生效 + 写 `mysqld-auto.cnf` + 重启保留）。第三条最方便，也最容易制造**配置漂移**：文件不在配置管理里、变更不进 Git、不停留在工单里，但它在重启后会真实生效，并且在主从切换时会给新主库带来一个"不属于它"的参数集合。

这篇把 `SET PERSIST` 这套机制讲透：文件长什么样、优先级怎么排、怎么观测来源、有哪些会咬人的坑，以及 Java 侧怎么做配置漂移巡检。

## 一、三条写入路径的差别

| 路径 | 立即生效 | 重启保留 | 写文件 | 需要改 my.cnf | 典型误用 |
|---|---|---|---|---|---|
| `SET GLOBAL` | 是（会话级变量不影响已有会话） | 否 | 否 | 否 | 以为改完就永久生效，重启回退 |
| 改 `my.cnf` + 重启 | 否 | 是 | 是 | 是 | 线上为了"立刻生效"直接重启 |
| `SET PERSIST` | 是 | 是 | 是（`mysqld-auto.cnf`） | 否 | 变更不可见、不复制、随备份/克隆扩散 |
| `SET PERSIST_ONLY` | 否 | 是 | 是 | 否 | 对只读变量用它，忘了还要重启 |

几个容易忽略的细节：

- `SET PERSIST` 只能设置**动态变量**；只读变量（例如某些与分配在启动期决定的参数）必须用 `SET PERSIST_ONLY`，它只写文件不改内存，等重启。
- 写权限不是 `SUPER` 一个口子：需要 `SYSTEM_VARIABLES_ADMIN`，对只读变量则需要 `PERSIST_RO_VARIABLES_ADMIN`。很多"我明明有权限"的现场，其实是缺后者。
- `SET PERSIST` 会**写本地文件**，不写 binlog，因此**不会复制到从库**。这一点在读写分离 + 故障切换的架构里是事故源头，后面细讲。

## 二、mysqld-auto.cnf 长什么样

文件放在数据目录（`datadir`）根下，权限通常是 `0600`，内容是一个 JSON：

```json
{
  "Version": 1,
  "mysql_dynamic_variables": {
    "max_connections": {
      "Value": "1500",
      "Metadata": {
        "Timestamp": 1735603200123456,
        "User": "dba",
        "Host": "10.0.0.21"
      }
    },
    "innodb_buffer_pool_size": {
      "Value": "12884901888",
      "Metadata": {
        "Timestamp": 1735603260987654,
        "User": "dba",
        "Host": "10.0.0.21"
      }
    }
  },
  "mysql_static_variables": {}
}
```

三个关键点：

1. `mysql_dynamic_variables` 和 `mysql_static_variables` 是两段，分别对应 `SET PERSIST` 与 `SET PERSIST_ONLY`。做审计时两段都要看。
2. `Metadata` 里的 `Timestamp` / `User` / `Host` 就是**变更人**。这是排查"谁改的"最直接的证据，比翻堡垒机审计快得多。
3. 值一律是字符串，数值、布尔（`ON`/`OFF`）、枚举都按字符串存，比对时要做归一化（例如 `1` 与 `ON`）。

文件损坏的后果不轻：它是启动期读取的，如果 JSON 非法或者文件不可读，实例会直接起不来，错误日志里会指向这个文件。所以**变更前备份这个文件**，和处理 `my.cnf` 一样对待。

## 三、优先级与加载顺序

启动顺序大致是：

1. 读取编译默认值；
2. 读取 `my.cnf`（以及 `--defaults-extra-file` 等附加文件）；
3. 读取 `mysqld-auto.cnf`，其中的值**覆盖**第 2 步；
4. 命令行参数优先级最高。

也就是说优先级为：**命令行 > `mysqld-auto.cnf` > `my.cnf` > 编译默认值**。

这条规则解释了两个高频困惑：

- 「我在 my.cnf 里改了，为什么重启后没生效？」——因为 `mysqld-auto.cnf` 里有同名变量把它盖住了。
- 「我在 my.cnf 里删掉了，为什么还在？」——同理，删 my.cnf 不会删除 persisted 的值，要用 `RESET PERSIST`。

关掉它：`persisted_globals_load=OFF` 时，实例会忽略 `mysqld-auto.cnf`（文件保留，不删除），并在错误日志里给出被忽略变量的提示。这个开关适合"我要彻底用配置管理工具收口"的团队，关掉之前请先确认文件里没有别人依赖的参数。

清理动作：

```sql
RESET PERSIST max_connections;         -- 清掉单个
RESET PERSIST IF EXISTS foo;           -- 不存在也不报错
RESET PERSIST;                         -- 清掉全部（谨慎）
```

## 四、怎么观测「这个值从哪来」

两个视图，配合使用：

```sql
-- 1) 被持久化的变量清单
SELECT VARIABLE_NAME, VARIABLE_VALUE
FROM performance_schema.persisted_variables;

-- 2) 每个变量当前生效值的来源
SELECT VARIABLE_NAME, VARIABLE_SOURCE, VARIABLE_PATH,
       SET_TIME, SET_USER, SET_HOST
FROM performance_schema.variables_info
WHERE VARIABLE_NAME IN ('max_connections','innodb_buffer_pool_size',
                        'long_query_time','transaction_isolation');
```

`variables_info` 的价值在于**归因**：同一个 `max_connections`，它可能来自默认值、配置文件、命令行，也可能来自 persisted 文件；`SET_USER`/`SET_HOST`/`SET_TIME` 则给出了"最后一次动态修改"的人和时间。做巡检时，我们只关心一件事：**`VARIABLE_SOURCE` 是 persisted（即来自 `mysqld-auto.cnf`）的变量，是否都在我们的配置基线上**。不在基线上的，就是漂移。

注意 `VARIABLE_SOURCE` 的字符串取值随小版本可能有差异（`option file`、`command line`、`persisted`、`default` 等），代码里不要写死单向比较，做大小写无关的包含判断更稳。

## 五、会咬人的七个坑

### 坑 1：`SET PERSIST` 不复制，主从参数分叉

主库执行 `SET PERSIST max_connections=2000`，从库纹丝不动。平时看不出问题，主库宕机、从库提升为新主库之后，线上连接数上限突然回到 1000，出现大面积 `Too many connections`。

**对策**：把"参数变更"当成一类需要**双写**的变更——主库持久化 + 配置管理里同步 + 从库执行同样语句；或者干脆禁用 `SET PERSIST`，统一走配置管理 + 滚动重启（更可控，但成本高）。至少要在巡检里对比主从的 `persisted_variables` 与关键参数差异。

### 坑 2：物理备份与 Clone 会带走这个文件

`xtrabackup` 之类的物理备份、MySQL 8 的 Clone 插件，都是拷数据目录，`mysqld-auto.cnf` 自然被带走。用 Clone 搭从库时，从库会**继承主库的持久化参数**——你以为从库是干净的，其实它带了一整套主库的历史变更。

**对策**：Clone 完成后显式 `RESET PERSIST` 或按从库基线重设；把 `mysqld-auto.cnf` 纳入备份后的核查清单。

### 坑 3：升级后被自动清理，变更悄悄消失

跨大版本升级时，如果某个 persisted 变量被移除或改名，启动会忽略它并把这个条目从文件里清掉（同时留警告）。特征是"升级后某个参数回到了默认值，而且 `mysqld-auto.cnf` 里那条不见了"。升级前后都要导出 `persisted_variables` 做 diff。

### 坑 4：只读变量用了 `SET PERSIST`

报错看起来像权限问题，实际是变量不可动态修改。用 `SET PERSIST_ONLY`，并且明确"下次重启才生效"，别把"已执行"当成"已生效"。

### 坑 5：值格式与归一化

`SET PERSIST` 存的是字符串，`ON`/`OFF`/`1`/`0`、带单位的值（`128M` 会被解析成字节数）在文件里形态不同。人工 diff 时容易得出"不一致"的假结论，代码里要先归一化。

### 坑 6：权限被当成 `SUPER`

8.0 把权限拆细了，缺 `SYSTEM_VARIABLES_ADMIN` 或 `PERSIST_RO_VARIABLES_ADMIN` 时，报错信息不一定直观。给巡检账号按最小权限授予，别给 `SUPER`。

### 坑 7：文件不可读导致启动失败

容器化部署时常见：`datadir` 挂载卷权限变化、以非 mysql 用户启动，读不到 `mysqld-auto.cnf`，实例起不来。发布脚本里加一条"启动前检查文件可读"的成本很低。

## 六、Java 侧落地：配置漂移巡检

思路：把"期望配置"放进 Git（YAML/Properties），巡检服务定时连库，拉 `variables_info` 与 `persisted_variables`，做三件事——**基线比对**、**主从比对**、**变更审计**。

```java
public record VariableFact(String name, String value, String source,
                           String setUser, String setHost, LocalDateTime setTime) {}

public record Drift(String name, String expected, String actual, String source,
                    String setUser, String reason) {}

@Repository
public class VariableInfoRepository {

    private final JdbcTemplate jdbc;

    public VariableInfoRepository(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    public List<VariableFact> loadFacts() {
        String sql = """
            SELECT i.VARIABLE_NAME, v.VARIABLE_VALUE, i.VARIABLE_SOURCE,
                   i.SET_USER, i.SET_HOST, i.SET_TIME
            FROM performance_schema.variables_info i
            JOIN performance_schema.global_variables v
              ON v.VARIABLE_NAME = i.VARIABLE_NAME
            WHERE i.VARIABLE_NAME = ANY(?)
            """;
        return jdbc.query(sql, (rs, i) -> new VariableFact(
                        rs.getString(1), rs.getString(2), rs.getString(3),
                        rs.getString(4), rs.getString(5),
                        rs.getTimestamp(6) == null ? null
                                : rs.getTimestamp(6).toLocalDateTime()),
                (Object) baselineNames());
    }

    public Set<String> persistedNames() {
        return new HashSet<>(jdbc.queryForList(
                "SELECT VARIABLE_NAME FROM performance_schema.persisted_variables",
                String.class));
    }

    private String[] baselineNames() {
        return new String[]{"max_connections", "innodb_buffer_pool_size",
                "long_query_time", "transaction_isolation", "read_only"};
    }
}
```

比对逻辑要守住两条原则：**只对"我们声明过管理范围"的变量做比对**（别把上百个变量全拉进来制造噪声）；**差异要带来源与变更人**，否则告警没人愿意处理。

```java
public List<Drift> inspect(Map<String, String> baseline) {
    var drifts = new ArrayList<Drift>();
    var facts = repo.loadFacts();
    var persisted = repo.persistedNames();

    for (var f : facts) {
        String expected = baseline.get(f.name());
        if (expected == null) continue;
        if (!normalize(expected).equals(normalize(f.value()))) {
            drifts.add(new Drift(f.name(), expected, f.value(), f.source(),
                    f.setUser(),
                    persisted.contains(f.name())
                            ? "值偏离基线且由 mysqld-auto.cnf 持久化"
                            : "值偏离基线（来源：" + f.source() + "）"));
        }
    }
    // 基线之外却被持久化的变量：即使当前值"看着没问题"也要报，因为它会在重启后生效
    for (String name : persisted) {
        if (!baseline.containsKey(name)) {
            drifts.add(new Drift(name, "<未纳管>", "-", "persisted", null,
                    "存在于 mysqld-auto.cnf，但不在配置基线内"));
        }
    }
    return drifts;
}

private static String normalize(String v) {
    if (v == null) return "";
    String s = v.trim().toUpperCase(Locale.ROOT);
    return switch (s) {
        case "ON", "1", "TRUE" -> "1";
        case "OFF", "0", "FALSE" -> "0";
        default -> s;
    };
}
```

再往上一层：把巡检结果打成 Micrometer gauge（`mysql.config.drift.count`），接一条"漂移条数 > 0 持续 10 分钟"的告警；每天把 `persisted_variables` 快照存一份到对象存储，做日级 diff——这样才是真正的**审计**，而不是"出事后去翻日志"。

## 七、变更规范（可以直接抄）

1. 变更单里写清：变量名、目标值、影响面（是否需要重启）、回滚语句。
2. 优先走配置管理（Ansible/ConfigMap）改 `my.cnf`；只有"必须立即生效"时才用 `SET PERSIST`。
3. 用 `SET PERSIST` 时，同一批操作里显式做三件事：写入变更记录表、同步到 Git 基线、从库执行同样语句。
4. 变更前 `cp mysqld-auto.cnf mysqld-auto.cnf.bak.$(date +%F)`。
5. 回滚用 `RESET PERSIST <var>` + 恢复基线值，不要"再 PERSIST 一个旧值"（会留下两条变更历史，审计时说不清）。
6. 每月一次漂移巡检，把"基线外 persisted 变量"清零。

## 八、面试追问

**Q：`SET PERSIST` 和 `SET PERSIST_ONLY` 的区别，什么时候必须用后者？**
A：前者改内存 + 写文件，后者只写文件。只读变量（不可动态修改）只能用后者，且要重启才生效。另外 `PERSIST_ONLY` 也用于"我现在不想改内存，只想让它在下次重启后生效"的场景。

**Q：它会被复制吗？**
A：不会。它是本地配置文件写入，不写 binlog。所以主从切换、克隆搭从库都会带来参数不一致，必须靠流程或巡检补齐。

**Q：`my.cnf` 改了不生效，怎么排查？**
A：查 `performance_schema.variables_info` 的 `VARIABLE_SOURCE`，看是否被 persisted 覆盖；再看是否被命令行参数覆盖；最后确认是否改的是正确的实例/文件（容器里常见"改宿主机文件、跑容器实例"）。

**Q：为什么说它是"看不见的配置文件"？**
A：它不在配置管理里、不在代码评审里、不在发布流水线里，但它参与启动期决策且优先级高于 `my.cnf`。只要它存在，"Git 里的配置就是线上配置"这个假设就不成立。

**Q：怎么彻底收口？**
A：两条路：一是 `persisted_globals_load=OFF` 并清空文件，所有变更走配置管理 + 滚动重启；二是保留它但纳入基线巡检与双写流程。前者干净但成本高，后者灵活但依赖纪律。多数中小团队选后者，但一定要有巡检兜底。

## 九、小结

`SET PERSIST` 解决了"不想重启又要持久生效"的痛点，代价是把配置来源从一处变成了两处。它带来的不是语法问题，而是**治理问题**：优先级会盖住 my.cnf、文件会随备份扩散、变更不会复制、升级会静默清理。

记住三句话就够了：**看来源用 `variables_info`，看清单用 `persisted_variables`，查人名看 JSON 里的 `Metadata`。** 把这三件事做成日常巡检，参数漂移就不再是玄学事故。
