---
title: 【Java 工程化】依赖供应链安全深度实战：SBOM、SCA 扫描与 CVE 门禁
date: 2026-11-30 08:00:00
tags:
  - Java
  - 供应链安全
  - SBOM
  - SCA
  - CVE
  - Maven
categories:
  - Java 工程化
author: 东哥
---

# 【Java 工程化】依赖供应链安全深度实战

## 前言

一个 Spring Boot 服务的 `mvn dependency:tree` 打出 200~400 个 jar，是常态。你只在 `pom.xml` 里写了 15 个依赖，剩下 90% 是"别人的别人的别人的"。

Log4Shell 之后，行业终于承认一个事实：**你交付的不是你的代码，而是整棵依赖树**。而绝大多数团队对自己的依赖树一无所知：

- 不知道生产镜像里到底有哪些 jar（fat jar、shaded jar、base image 里的 OS 包）；
- 不知道某个 CVE 到底影响不影响自己（组件在、类没被用到、或者配置不开）；
- 知道要修，但不知道该升到哪个版本、会不会破坏兼容。

这篇文章讲三件事：**把依赖说清楚（SBOM）**、**把风险找出来（SCA）**、**把门禁立起来（CI + VEX）**，全部以 Java 技术栈落地。

## 一、SBOM：先让依赖可见

### 1.1 两个标准怎么选

| 维度 | CycloneDX | SPDX |
|---|---|---|
| 主导方 | OWASP | Linux Foundation |
| 设计目标 | 安全与供应链风险 | 许可证合规 |
| 表达力 | 组件、依赖图、VEX、服务、漏洞 | 包、文件、许可证、关系 |
| 格式 | JSON / XML / Protobuf | Tag-Value / JSON / YAML / RDF |
| Java 生态 | Maven/Gradle 插件成熟 | 工具较少 |
| 强项 | 漏洞关联、VEX、服务依赖 | 许可证与文件级溯源 |

结论：**做安全用 CycloneDX，做法务合规用 SPDX**。如果要一份，选 CycloneDX（1.5+ 已经能内嵌 `vulnerabilities` 和 `formulation`）。

一个组件的核心字段：

```json
{
  "type": "library",
  "bom-ref": "pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1?type=jar",
  "group": "org.apache.logging.log4j",
  "name": "log4j-core",
  "version": "2.14.1",
  "purl": "pkg:maven/org.apache.logging.log4j/log4j-core@2.14.1?type=jar",
  "hashes": [{ "alg": "SHA-1", "content": "9a3eb1..." }]
}
```

`purl`（package URL）是整个体系的主键，格式固定为：

```
pkg:maven/<groupId>/<artifactId>@<version>[?qualifiers]
```

为什么强调 purl：**SCA 工具匹配漏洞靠的是坐标，不是文件名**。`log4j-core-2.14.1.jar` 被 shade 插件重命名成 `com.myapp.shaded.log4j-core.jar` 后，文件名匹配彻底失效，但 purl 不变。

### 1.2 Maven 落地

```xml
<plugin>
  <groupId>org.cyclonedx</groupId>
  <artifactId>cyclonedx-maven-plugin</artifactId>
  <version>2.8.0</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals><goal>makeAggregateBom</goal></goals>
    </execution>
  </executions>
  <configuration>
    <projectType>application</projectType>
    <schemaVersion>1.5</schemaVersion>
    <includeTestScope>false</includeTestScope>
    <includeLicenseText>false</includeLicenseText>
    <outputFormat>json</outputFormat>
  </configuration>
</plugin>
```

```bash
mvn -q package
# 产物：target/bom.json
jq '.components | length' target/bom.json     # 组件数
jq -r '.components[].purl' target/bom.json | head
```

多模块项目一定用 `makeAggregateBom`（聚合根模块出报告），而不是每个子模块各出一份——否则你会得到 12 份互相引用不全的 SBOM。

Gradle 用 `org.cyclonedx.bom` 插件，`./gradlew cyclonedxBom`，产物在 `build/reports/bom.json`。

**SBOM 必须随构建产物归档**，并打上构建号/Git SHA。理由：出事后你要回答"`v2.3.1` 这个镜像里有没有受影响组件"，没有归档就只能重建，而重建的依赖树可能已经变了（SNAPSHOT、动态版本、镜像仓库被覆盖）。

### 1.3 一个被忽视的问题：fat jar 与 base image

三种"SBOM 说了没有、其实有"的情况：

1. **shade/relocate 后的内嵌依赖**。`maven-shade-plugin` 把依赖打进 jar 并重命名包名，普通 SCA 只扫 `pom.xml` 的依赖树，看不到内嵌 jar 的**实际版本**。要用能扫 jar 内容的工具（Trivy 的 `trivy-java-db` 通过 jar 内部 `pom.properties` 的 SHA-1 反查坐标，正是为此设计）。
2. **`provided` scope 的容器托管依赖**。`spring-boot-starter-tomcat` 标 `provided` 后不进 fat jar，但运行时 Tomcat 由镜像/平台提供，其版本同样要进 SBOM，标记为"由平台提供"。
3. **OS 包**。`eclipse-temurin:21-jre` 里有 `openssl`、`zlib`、`glibc`，这些也有 CVE（OpenSSL 的心血漏洞就是典型）。镜像扫描必须覆盖 OS 层。

所以完整覆盖率是三层：**应用依赖树 + 镜像内 jar 实体 + OS 包**。

## 二、SCA：把"有 CVE"变成"有风险"

### 2.1 工具光谱

| 工具 | 数据源 | 优势 | 短板 |
|---|---|---|---|
| OWASP Dependency-Check | NVD | 免费、Maven 插件直接集成 | NVD 全量同步慢（小时级）、CPE 匹配误报多 |
| Trivy | NVD + 各发行版 + GHSA | 一个命令扫 fs/镜像/SBOM | 对 Java 传递依赖的可达性无判断 |
| Grype | 同 Trivy 系 | SBOM 优先、CI 友好 | 同上 |
| osv-scanner | OSV.dev | 覆盖生态广、可按 lockfile/SBOM | Java 需显式提供依赖清单 |
| 商业（Snyk/Endor 等） | 多源 + 可达性 | 能判"类是否被调用" | 收费、需要上传代码 |

### 2.2 Maven 集成：能跑起来只是第一步

```xml
<plugin>
  <groupId>org.owasp</groupId>
  <artifactId>dependency-check-maven</artifactId>
  <version>9.2.0</version>
  <configuration>
    <failBuildOnCVSS>7</failBuildOnCVSS>
    <suppressionFiles>
      <suppressionFile>security/dependency-check-suppressions.xml</suppressionFile>
    </suppressionFiles>
    <nvdApiKey>${env.NVD_API_KEY}</nvdApiKey>
    <assemblyAnalyzerEnabled>false</assemblyAnalyzerEnabled>
  </configuration>
</plugin>
```

```bash
export NVD_API_KEY=xxxx      # 没有 key 会被限流到几乎跑不动
mvn dependency-check:check
```

三个实战经验：

- **一定要配 `NVD_API_KEY`**。NVD 从 2023 年起对匿名调用做了严格限流，无 key 的全量同步经常跑几小时甚至中断。
- **一定要配 suppression 文件并带过期时间**。误报不可避免（CPE 错配、组件其实不用），但 suppression 必须写成"带理由 + 带到期日"，否则三年后没人知道为什么忽略。
- **不要只看 `failBuildOnCVSS`**。CVSS 7 是一个静态阈值，而真实的可利用性取决于：是否暴露在公网、是否在请求路径上、是否需要特定配置。

### 2.3 从 CVSS 到真实风险：四个信号

我的评分公式（工程近似，不是学术标准）：

```
risk = CVSS × 暴露系数 × 可达系数 × 利用系数
```

| 信号 | 取值建议 | 说明 |
|---|---|---|
| CVSS | 0~10 | 基础严重度 |
| EPSS | 0~1 | 未来 30 天被利用的概率，比 CVSS 更能预测真实攻击 |
| KEV | 0/1 | CISA 已知被利用目录，命中即最高优先级 |
| 可达性 | 0/0.5/1 | 受影响类是否在当前应用的方法调用图里 |

`Log4Shell`（CVE-2021-44228）之所以可怕，是四个信号全部拉满：CVSS 10、EPSS 极高、进 KEV、`log4j-core` 的 `JndiLookup` 在任何打日志的路径上都可达。

而一个只在 `test` scope 的 `junit` 依赖里的 CVE，四个信号里至少三个是 0。

### 2.4 可达性分析：用 ASM 做最小版本

商业工具的核心卖点之一是可达性。自己做一个 MVP 并不难：扫描应用自身与依赖的 class 常量池，找出"被引用到的类/方法"，再和漏洞库给出的"受影响符号"比对。

```java
public final class ReachabilityScanner {

    /** 收集所有被引用到的 类名 -> 方法名集合 */
    public static Map<String, Set<String>> collectReferences(Path classesDir) throws IOException {
        Map<String, Set<String>> refs = new HashMap<>();
        try (Stream<Path> walk = Files.walk(classesDir)) {
            for (Path p : (Iterable<Path>) walk.filter(f -> f.toString().endsWith(".class"))::iterator) {
                try (InputStream in = Files.newInputStream(p)) {
                    ClassReader reader = new ClassReader(in);
                    reader.accept(new ClassVisitor(Opcodes.ASM9) {
                        @Override
                        public MethodVisitor visitMethod(int access, String name, String desc,
                                                         String sig, String[] ex) {
                            return new MethodVisitor(Opcodes.ASM9) {
                                @Override
                                public void visitMethodInsn(int opcode, String owner,
                                                            String mName, String mDesc, boolean itf) {
                                    refs.computeIfAbsent(owner.replace('/', '.'), k -> new HashSet<>())
                                        .add(mName);
                                }
                            };
                        }
                    }, ClassReader.SKIP_DEBUG | ClassReader.SKIP_FRAMES);
                }
            }
        }
        return refs;
    }
}
```

注意这只是**静态近似**：反射、`ServiceLoader`、JNI、动态代理、框架的 XML 配置都会造成漏判。所以正确的用法是"可达 = 提高优先级"，"不可达 = 降级但不免除"，而不是"不可达 = 安全"。Spring 应用里到处都是反射调用，纯静态可达性对 Spring 生态尤其不准。

## 三、传递依赖治理：真正的战场

### 3.1 看清树

```bash
# 只看某个组件从哪来（含被仲裁掉的版本）
mvn dependency:tree -Dverbose -Dincludes=com.fasterxml.jackson.core:jackson-databind

# [INFO] +- org.springframework.boot:spring-boot-starter-web:jar:3.3.0
# [INFO] |  \- com.fasterxml.jackson.core:jackson-databind:jar:2.17.0
# [INFO] \- com.aliyun:aliyun-java-sdk-core:jar:4.6.0
# [INFO]    \- (com.fasterxml.jackson.core:jackson-databind:jar:2.9.10:compile - omitted for conflict with 2.17.0)
```

`omitted for conflict with` 这一行就是答案：**你的应用实际用的是 2.17.0，2.9.10 被仲裁掉了**。Maven 的规则是"路径最短优先，同深度先声明优先"；Gradle 默认是"版本最高优先"。两个构建工具的仲裁规则不同，**同一份代码在 Maven 和 Gradle 下可能有不同的实际版本**，这是多构建体系团队的高频事故源。

### 3.2 三种收敛手段

| 手段 | 适用 | 风险 |
|---|---|---|
| `dependencyManagement` 统一版本 | 多模块、Spring BOM | 只影响声明，不会自动引入；漏声明的模块仍有旧版本 |
| `maven-enforcer-plugin` 禁依赖 | 明确禁止某些组件 | 需要维护黑名单，容易误伤 |
| Gradle `constraints` / `resolutionStrategy.force` | Gradle 项目 | 强制升级可能破坏二进制兼容 |

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-enforcer-plugin</artifactId>
  <executions>
    <execution>
      <id>ban-vulnerable-artifacts</id>
      <goals><goal>enforce</goal></goals>
      <configuration>
        <rules>
          <bannedDependencies>
            <excludes>
              <exclude>commons-collections:commons-collections</exclude>
              <exclude>com.alibaba:fastjson:[1.2.0,1.2.83)</exclude>
              <exclude>org.apache.logging.log4j:log4j-core:[2.0,2.17.1)</exclude>
            </excludes>
            <message>检测到已知高危组件，请升级或替换</message>
          </bannedDependencies>
        </rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

关键点：**版本区间语法 `[2.0,2.17.1)` 比写死版本更有效**。写死 `2.14.1` 只能拦住一个版本，区间能拦住所有下游偷偷带进来的旧版本。

`commons-collections:commons-collections`（3.2.1 的 `InvokerTransformer` 反序列化链）至今仍能从各种老 SDK 里被拖进来，是黑名单的常客。

## 四、CI 门禁：怎么做到"能落地"

只告警不阻断的门禁等于没有门禁；全部阻断的门禁活不过两周。可行的是**分级 + 例外 + 期限**：

| 级别 | 条件 | 动作 |
|---|---|---|
| P0 | 进 KEV 或 CVSS ≥ 9 且公网可达 | 阻断合并，2 小时内响应 |
| P1 | CVSS ≥ 7 且可达 | 阻断合并，7 天内修复 |
| P2 | CVSS ≥ 7 不可达 / CVSS 4~7 可达 | 告警 + 建单，30 天 |
| P3 | 其他 | 只记录，季度清理 |

### 4.1 GitLab CI 片段

```yaml
sca:
  stage: security
  image: aquasec/trivy:0.53.0
  script:
    - trivy fs --scanners vuln,license
        --format json --output trivy.json
        --exit-code 0 .
    - trivy sbom --format cyclonedx --output sbom.json target/bom.json
  artifacts:
    paths: [trivy.json, sbom.json]
    expire_in: 1 year
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

gate:
  stage: security
  needs: [sca]
  script:
    - ./scripts/risk-gate.sh trivy.json security/vex.json   # 自行实现的阈值判断
```

`--exit-code 0` + 自己写 gate 脚本，比直接用 `--exit-code 1` 更好：前者能实现"P2 只告警"，后者只能全阻断。

### 4.2 VEX：把"不用修"这件事说得有据

VEX（Vulnerability Exploitability eXchange）解决的是"这个 CVE 影响不影响我"的正式声明问题。OpenVEX 最小示例：

```json
{
  "@context": "https://openvex.dev/ns/v0.2.0",
  "author": "platform-security@example.com",
  "timestamp": "2026-11-30T00:00:00Z",
  "statements": [
    {
      "vulnerability": { "name": "CVE-2021-44228" },
      "products": [{ "@id": "pkg:maven/com.example/order-service@2.3.1" }],
      "status": "not_affected",
      "justification": "vulnerable_code_not_in_execute_path",
      "impact_statement": "log4j-core 仅作为测试依赖引入，未进入运行时镜像"
    }
  ]
}
```

`status` 可选：`not_affected` / `affected` / `fixed` / `under_investigation`。`justification` 有枚举值（`component_not_present`、`vulnerable_code_not_present`、`vulnerable_code_not_in_execute_path`、`vulnerable_code_cannot_be_controlled_by_adversary`、`inline_mitigations_already_exist`），**必须用枚举，不要自由发挥**，否则下游工具无法自动消费。

VEX 的价值：把"忽略"从口头约定变成机器可读的声明，且能审计。每份 VEX 都要有**到期日**（`timestamp` + 团队内部的 review 周期），否则会变成永久豁免。

## 五、签名与追溯：供应链的最后一环

- **制品签名**：`cosign sign --key cosign.key $IMAGE`，部署时 `cosign verify` 校验；
- **SBOM 随制品签名**：`cosign attest --predicate sbom.json --type cyclonedx $IMAGE`，这样"这个镜像的 SBOM"本身不可篡改；
- **SLSA 等级**：L1 有构建流程文档；L2 用托管 CI + 签名证明；L3 构建环境隔离且防篡改；L4 双人评审 + 可复现构建。大多数团队的现实目标是 L2~L3，"可复现构建"（同一 commit 构建出 bit-identical 产物）在 Java 里还受时间戳、依赖下载顺序、`MANIFEST` 影响，成本较高。
- **内部仓库代理**：Nexus/Artifactory 代理中央仓库 + 白名单，禁止直接连公网。这是防投毒（dependency confusion、typosquatting）最有效的一层。

依赖混淆攻击值得单独说：攻击者发布一个和内部包同名的公开包（`com.example:internal-utils`），且版本号更高，如果构建时仓库顺序把公网放在前面，就会拉到攻击者的包。防御：内部包用独立 groupId 前缀 + 仓库顺序固定 + `maven-enforcer` 的 `requireProperty`/`bannedRepositories` 规则。

## 六、运行时防线：升级不了的时候

现实里总有"这个组件升不了"的情况（老 SDK、厂商锁定）。此时靠运行时缓解：

```bash
# JDK 8u191+/11+ 已默认关闭远程 codebase，显式再确认
-Dcom.sun.jndi.ldap.object.trustURLCodebase=false
-Dcom.sun.jndi.rmi.object.trustURLCodebase=false

# Log4j2 2.10+ 关闭 lookup（2.15 之前的缓解措施，不能替代升级）
-Dlog4j2.formatMsgNoLookups=true

# JDK 反序列化白名单（JEP 290），只允许业务类
-Djdk.serialFilter=com.example.dto.*;java.base/*;!*
```

`jdk.serialFilter` 语法要点：`;` 分隔，`!*` 表示"拒绝其他一切"，`java.base/*` 放行 JDK 基础类。**上线前必须用全量业务场景回归**，因为 RMI、Session 复制、缓存序列化都可能被误伤。

## 七、一张落地检查表

| 项 | 做法 | 验收 |
|---|---|---|
| SBOM 生成 | 构建期出 CycloneDX，随制品归档 | 每个 release 都能找到对应 SBOM |
| SBOM 覆盖 | 依赖树 + 镜像内 jar + OS 包 | 随机抽一个 CVE 能在 SBOM 里定位/排除 |
| SCA 频率 | MR 增量 + 每日全量 | 新 CVE 24 小时内可见 |
| 门禁 | P0/P1 阻断，P2 建单，P3 记录 | 有阻断记录，不是"永远绿灯" |
| 例外 | VEX + 到期日 + owner | 无超过 90 天的裸 suppression |
| 传递依赖 | 统一 BOM + enforcer 区间黑名单 | `dependency:tree` 里无已知旧版本 |
| 镜像 | 非 root、只读 rootfs、最小 base | Trivy image 高危为 0 |

## 八、面试追问

**Q1：SBOM 和 SCA 是什么关系？**
SBOM 是"物料清单"（有什么），SCA 是"漏洞分析"（有什么风险）。SBOM 是 SCA 的输入之一，也是出事时回答"谁受影响"的依据。没有 SBOM 的 SCA 只能看当前构建，无法回溯历史版本。

**Q2：Maven 和 Gradle 的依赖仲裁规则差异会带来什么风险？**
Maven 是"最近路径优先"，Gradle 默认"最高版本优先"。同一份依赖声明，在 Gradle 下可能拿到一个 Maven 下不会用的高版本，反之亦然。多构建体系并存时（比如主工程 Gradle、某个 SDK 用 Maven 发布），必须以**实际运行时的 `mvn dependency:tree` 输出**为准做 SBOM。

**Q3：CVSS 9.8 一定要立刻修吗？**
不一定。要看可达性与暴露面：如果该组件只在 `test` scope、或受影响的方法在生产路径上不可达、或需要特定非默认配置才能触发，风险会大幅下降。反之 CVSS 6.5 但进 KEV 的漏洞应该优先修。这就是引入 EPSS/KEV/VEX 的原因。

**Q4：shade 插件为什么会让 SCA 失效？**
shade 把依赖的 class 重命名（relocate）后打进同一个 jar，外部 `pom.xml` 里可能已 `provided` 或不声明，SCA 按坐标扫描就看不到内嵌的实际版本。解决：用能解析 jar 内 `pom.properties`/类文件的工具（Trivy 的 java-db），或对 shaded 产物单独出 SBOM。

**Q5：怎么防止依赖混淆攻击？**
①内部包统一 groupId 前缀并做仓库白名单；②仓库顺序固定为内部优先，且禁止 fallback 到公网；③CI 校验每个依赖的来源仓库；④对内部包做签名/校验和比对。

## 九、总结

- **可见性优先**：先出 SBOM（CycloneDX + purl），覆盖依赖树、镜像内 jar、OS 包三层；
- **SCA 要落到风险而不是严重度**：CVSS × EPSS × KEV × 可达性，才有可执行的优先级；
- **传递依赖是主战场**：统一 BOM + 区间黑名单，比逐个升版本可持续；
- **门禁要分级**：P0/P1 阻断、P2 建单、P3 记录，配合带到期日的 VEX，才能长期活着；
- **签名与归档**：SBOM 随制品签名，历史版本可追溯，才谈得上"响应"；
- **运行时缓解只是过渡**：`jdk.serialFilter`、关 JNDI、关 lookup 都不能替代升级。

供应链安全不是一次专项行动，而是一条持续运转的流水线：**每次构建产出物料清单，每个新 CVE 自动进来，每条例外都有主人和期限**。做到这三点，就已经超过大多数团队了。
