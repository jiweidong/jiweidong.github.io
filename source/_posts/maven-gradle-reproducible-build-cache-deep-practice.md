---
title: 【Java 工程化】可复现构建与构建缓存治理深度实战：同一个 commit 为什么能构建出两个不同的 jar
date: 2026-12-01 08:00:00
tags:
  - Java
  - Maven
  - Gradle
  - 工程化
  - 供应链安全
categories:
  - Java 工程化
author: 东哥
---

# 【Java 工程化】可复现构建与构建缓存治理深度实战

## 前言

先看一个真实场景：

线上出故障，回滚到上一个 tag，重新构建、重新发布。结果运维说："**同一个 commit，构建出来的 jar 和上周的不一样，能不能用上周那个包？**"

再换一个场景：

做供应链安全审计，需要证明"线上运行的二进制确实来自这个 commit 的源码"。你打开 CI，发现每次构建的 `sha256` 都不同——**你无法证明任何事。**

这两个场景指向同一个工程能力：**可复现构建（Reproducible Build）**。它不是一个学术概念，而是"出事时能自证清白"的基础设施。

本文讲三件事：为什么构建不可复现、Maven/Gradle 各自怎么做到、以及构建缓存（Build Cache）在什么情况下会"缓存出错误的结果"。

---

## 一、构建产物为什么天生不可复现

一个 jar 是 zip 文件，zip 里每一项都带**元数据**：

| 不可复现来源 | 具体表现 | 后果 |
|---|---|---|
| 文件时间戳 | `META-INF/MANIFEST.MF`、`.class`、`pom.properties` 的 mtime 是构建时间 | 每次构建字节不同 |
| 条目顺序 | 打包时文件系统遍历顺序受 OS / 并行度影响 | zip 字节流顺序不同 |
| 文件权限 | 不同 umask 导致 unix mode 位不同 | 字节不同 |
| 绝对路径 | 某些插件把源码绝对路径写进注释/元数据 | 换 CI 目录即变 |
| 依赖版本漂移 | `1.2.+`、`LATEST`、`SNAPSHOT` | 输入本身就变了 |
| 时区 / Locale | 日期格式化、排序规则 | 元数据内容变化 |
| 编译器差异 | 不同 JDK 小版本生成的字节码/常量池顺序 | class 文件不同 |

前五个是"打包层"问题，第六七个是"环境层"问题。**可复现构建的目标是：在给定相同源码 + 相同依赖 + 相同工具链版本的前提下，产物 bit-for-bit 相同。**

注意前提里没有"相同机器"和"相同时间"——这正是难点。

---

## 二、Maven 侧：三个开关 + 一个校验

### 1. `project.build.outputTimestamp`

Maven 3.5.4+ 支持在 `pom.xml` 里固定归档时间戳：

```xml
<properties>
  <project.build.outputTimestamp>2026-01-01T00:00:00Z</project.build.outputTimestamp>
</properties>
```

这个属性会被 `maven-jar-plugin`、`maven-war-plugin`、`maven-assembly-plugin`、`maven-shade-plugin`（3.3.0+）等读取，**把归档内所有条目的时间统一成这个值**。

更好的做法是接 CI 的提交时间，而不是写死：

```xml
<project.build.outputTimestamp>${env.SOURCE_DATE_EPOCH_ISO}</project.build.outputTimestamp>
```

CI 里：

```bash
export SOURCE_DATE_EPOCH=$(git log -1 --format=%ct)
export SOURCE_DATE_EPOCH_ISO=$(date -u -d "@$SOURCE_DATE_EPOCH" +%Y-%m-%dT%H:%M:%SZ)
mvn -B -DskipTests package
```

`SOURCE_DATE_EPOCH` 是可复现构建的社区标准（由 reproducible-builds.org 推动），把它作为唯一时间源，能让 Maven、Gradle、Docker 构建共享同一个"构建时间"。

### 2. 固定条目顺序

`maven-jar-plugin` 默认按文件系统顺序，可通过 `maven-archiver` 配置：

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jar-plugin</artifactId>
  <version>3.4.1</version>
  <configuration>
    <archive>
      <addMavenDescriptor>true</addMavenDescriptor>
      <manifestEntries>
        <Build-Jdk-Spec>${java.specification.version}</Build-Jdk-Spec>
        <Implementation-Build>${env.GIT_COMMIT}</Implementation-Build>
      </manifestEntries>
    </archive>
  </configuration>
</plugin>
```

真正保证顺序的是 `maven-shade-plugin` 的 `shadedArtifactAttached` 与 `maven-assembly-plugin` 的 `fileSets` 显式声明。**fat jar 是最容易不可复现的产物**，因为 shade 的合并顺序依赖依赖解析顺序。

`maven-shade-plugin` 3.4.0+ 增加了：

```xml
<configuration>
  <createDependencyReducedPom>false</createDependencyReducedPom>
  <shadedArtifactAttached>false</shadedArtifactAttached>
  <useDependencyReducedPomInJar>false</useDependencyReducedPomInJar>
</configuration>
```

关掉 dependency-reduced-pom 能消除一大类抖动（它会把解析结果写回 pom，且顺序不稳定）。

### 3. 关闭 SNAPSHOT 与动态版本

```xml
<!-- 禁止 SNAPSHOT 进入 release 构建 -->
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-enforcer-plugin</artifactId>
  <executions>
    <execution>
      <id>ban-snapshot</id>
      <goals><goal>enforce</goal></goals>
      <configuration>
        <rules>
          <requireReleaseDeps>
            <message>Release 构建不允许 SNAPSHOT 依赖</message>
          </requireReleaseDeps>
          <requireUpperBoundDeps/>
        </rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

### 4. 校验：两次构建 + 字节比对

```bash
# 构建 A
mvn -B -DskipTests clean package
sha256sum target/app.jar > /tmp/a.sha

# 换目录、换时间、换用户，再构建 B
cp -r . /tmp/build-b && cd /tmp/build-b
mvn -B -DskipTests clean package
sha256sum target/app.jar > /tmp/b.sha

diff /tmp/a.sha /tmp/b.sha && echo "REPRODUCIBLE"
```

不一致时不要靠肉眼，用 `diffoscope`（或至少 `unzip -l` + `unzip -p` 逐条比对）：

```bash
unzip -l target/app.jar > /tmp/list-a.txt
unzip -l target/app.jar > /tmp/list-b.txt
diff /tmp/list-a.txt /tmp/list-b.txt
```

九成情况下差异就在 `META-INF/MANIFEST.MF` 的时间戳或 `pom.properties` 上。

---

## 三、Gradle 侧：两个 cache 与一个"输入快照"

Gradle 的可复现构建配置更直接：

```kotlin
// build.gradle.kts
tasks.withType<AbstractArchiveTask>().configureEach {
    isPreserveFileTimestamps = false
    isReproducibleFileOrder = true
}

tasks.withType<Jar>().configureEach {
    manifest {
        attributes(
            "Implementation-Version" to project.version,
            "Implementation-Build" to (System.getenv("GIT_COMMIT") ?: "unknown"),
            "Build-Jdk-Spec" to System.getProperty("java.specification.version")
        )
    }
}
```

`isPreserveFileTimestamps = false` 会把所有条目时间置为 `0`（或 Gradle 内部的常量），`isReproducibleFileOrder = true` 保证顺序稳定。**这两行是 Gradle 侧可复现的最低要求。**

### Build Cache：正确性比命中率重要

Gradle 的 Build Cache 用 **task inputs 的哈希**作为缓存键。命中条件是：

- task 类型与实现（含插件版本、Gradle 版本）
- 输入文件内容 + 相对路径
- 输入属性（`@Input`、`@InputFiles`）
- 输出属性声明（`@OutputDirectory`）
- **JVM/编译器版本**（通过 `javaCompiler` 的 metadata 参与）
- classpath 的 ABI（compile avoidance 场景）

这带来一个关键结论：**缓存键不包含"环境"**。如果 task 有隐式输入（读环境变量、读当前时间、读网络、读未声明的文件），缓存就会返回**错误但命中**的结果——比不命中危险得多。

典型的隐式输入事故：

| 隐式输入 | 表现 | 修复 |
|---|---|---|
| `System.getenv("BUILD_ENV")` | 生产包打进了 dev 配置 | 声明 `@Input` 或 `providers.environmentVariable` |
| 读 `git rev-parse` 写进 manifest | 缓存命中后版本号是旧的 | 用 `@Input` 注入 commit，或关闭该 task 缓存 |
| 代码生成读数据库 schema | 换库后仍用旧生成物 | 把 schema 文件声明为 input |
| 时间戳写进资源 | 产物不可复现 | 使用 `SOURCE_DATE_EPOCH` |

Gradle 8+ 的 **Configuration Cache** 还会缓存"配置阶段"的执行结果，它对"配置期读环境变量/读文件"更敏感，报错通常是：

```
invocation of 'Task.project' at execution time is unsupported
```

这不是让你加 `--no-configuration-cache`，而是提示你把"执行期读 project"改成"配置期声明 Provider"。

### 远程缓存的三条安全边界

1. **不可信 PR 不能写共享缓存**。攻击者可以构造一个 task，让缓存里存下被篡改的产物，后续 main 分支命中——这是真实存在的构建缓存投毒路径。
2. **缓存要按分支/JDK 分命名空间**，否则 JDK 升级后会大量命中旧编译器产物（Gradle 会把编译器版本算进 key，但自定义 task 不会）。
3. **缓存要可失效**。保留"清空缓存重跑一次"的例行任务，在发布前对 release 分支强制 `--no-build-cache` 做一次全量构建，作为最终事实来源。

---

## 四、Docker 构建：把可复现延伸到镜像

镜像层同样带时间戳，且 `RUN` 指令的执行结果受网络影响。做法：

```dockerfile
# syntax=docker/dockerfile:1.7
FROM eclipse-temurin:21-jre AS base

# 1) 固定基础镜像 digest，不用 tag
# FROM eclipse-temurin@sha256:xxxx

# 2) 构建期缓存挂载，不进入最终层
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -q dependency:go-offline
COPY src ./src
ARG SOURCE_DATE_EPOCH=0
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -q -DskipTests \
    -Dproject.build.outputTimestamp=$(date -u -d @${SOURCE_DATE_EPOCH} +%Y-%m-%dT%H:%M:%SZ) \
    package

FROM base
COPY --from=build /src/target/app.jar /app/app.jar
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

两个要点：

- **`--mount=type=cache` 的 m2 缓存不会进入镜像层**，既加速又不破坏层哈希；
- **基础镜像必须用 digest 固定**，`eclipse-temurin:21-jre` 这种 tag 会随上游更新而指到不同镜像，你的"可复现"从第一层就破了。

镜像构建完做校验：

```bash
docker buildx build --build-arg SOURCE_DATE_EPOCH=$(git log -1 --format=%ct) -t app:a .
docker buildx build --build-arg SOURCE_DATE_EPOCH=$(git log -1 --format=%ct) -t app:b .
docker inspect app:a | jq -r '.[0].Id'
docker inspect app:b | jq -r '.[0].Id'
```

注意：**默认 buildx 构建的镜像 ID 天然包含构建时间**，要完全复现需要 `--rewrite-timestamp`（BuildKit 0.13+）或 `SOURCE_DATE_EPOCH` 支持。实践上很多团队只要求"应用 jar 可复现 + 镜像内容一致（除元数据）"，这是合理的折中。

---

## 五、落地路线：从"能比对"到"能拦截"

不要一上来就追求 bit-for-bit，按四步走：

**第 1 步（1 周）**：给所有模块加 `project.build.outputTimestamp` / `isPreserveFileTimestamps=false`，让离线构建两次 sha256 一致。这一步能解决 80% 的"同 commit 不同包"。

**第 2 步（2 周）**：CI 增加"双构建比对"任务，只在 release 分支跑（成本可接受）。不一致时打印 `unzip -l` 差异并失败。

**第 3 步（1 个月）**：把 SBOM（CycloneDX）与产物 sha256 一起归档，发布系统记录"commit → artifact digest"映射，回滚时校验 digest 是否与上次一致。

**第 4 步（持续）**：把"隐式输入"纳入代码评审清单：任何 `System.getenv`、`LocalDateTime.now()`、`new Random()`、网络调用出现在构建脚本里，都必须显式声明为 task input 或直接禁止。

---

## 六、踩坑清单

| 现象 | 根因 | 修复 |
|---|---|---|
| 只有 `MANIFEST.MF` 不同 | manifest 里写了构建时间 | 用 `SOURCE_DATE_EPOCH`，或去掉时间字段 |
| `pom.properties` 时间戳不同 | `maven-archiver` 未受控 | 升级到读取 `project.build.outputTimestamp` 的版本 |
| fat jar 顺序不稳定 | shade 合并依赖顺序 | 固定依赖顺序 / 关闭 dependency-reduced-pom |
| 换 JDK 后 class 不同 | 编译器版本差异 | 固定 toolchain（`maven-toolchains-plugin` / Gradle toolchain） |
| 换 OS 后换行不同 | 资源文件被 filter 处理 | 用 `lineSeparator` 或二进制复制 |
| 缓存命中但产物是旧的 | task 有未声明输入 | 声明 `@Input`，或对该 task 关闭缓存 |
| 镜像 ID 每次都变 | 构建时间进了层元数据 | `--rewrite-timestamp` 或接受"内容一致" |
| `1.2.+` 依赖漂移 | 动态版本 | enforcer 禁止 + 依赖锁文件 |

---

## 七、面试追问

**Q1：可复现构建和"构建缓存"是一回事吗？**
不是。可复现构建保证"相同输入 → 相同输出"，是产物的性质；构建缓存是"相同输入 → 跳过计算"，是性能优化。缓存做错了会破坏可复现性（返回旧产物），所以缓存键必须覆盖所有输入。

**Q2：为什么 jar 天然不可复现？**
jar 是 zip，zip 条目带 mtime、权限位、顺序。只要打包器把当前时间写进去，字节就变了。Maven 用 `project.build.outputTimestamp`、Gradle 用 `isPreserveFileTimestamps=false` 统一时间戳。

**Q3：Gradle Build Cache 的 key 由什么组成？**
task 实现 + 输入文件内容与路径 + 声明的输入属性 + classpath ABI + 编译器/插件版本。**不含环境变量、当前时间、网络状态**，所以任何隐式输入都会导致错误命中。

**Q4：为什么共享构建缓存有安全风险？**
缓存是"按 key 存取产物"。如果不可信代码能写入缓存，就能让可信分支命中被篡改的产物。防护是：只读缓存给 PR、读写缓存只给受信分支、缓存按分支命名空间隔离。

**Q5：怎么证明线上二进制来自这个 commit？**
三件套：产物 sha256（可复现构建保证可比对）、SBOM（依赖清单）、签名（cosign/Sigstore）。发布系统记录 commit → digest → signature 的映射，审计时逐层校验。

---

## 总结

- 不可复现的根因只有三类：**时间戳、顺序、环境**。分别用 `SOURCE_DATE_EPOCH`、固定排序、toolchain 固定解决。
- Maven 的核心开关是 `project.build.outputTimestamp`；Gradle 是 `isPreserveFileTimestamps=false` + `isReproducibleFileOrder=true`。
- 构建缓存的危险不是"不命中"，而是"**错误命中**"——所有隐式输入都必须显式声明。
- 落地顺序：先让两次构建可比对，再进 CI 门禁，最后接 SBOM 与签名，别一步到位。

可复现构建的收益不在平时，而在出事那天：你能指着一个 sha256 说"这就是线上跑的东西，它来自这个 commit"。这句话值多少，取决于你那天有多需要它。
