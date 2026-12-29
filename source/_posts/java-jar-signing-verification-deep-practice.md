---
title: 【Java 交付】JAR 签名与代码签名校验深度实战：MANIFEST、.SF、签名块与 jarsigner 工程化
date: 2026-12-29 08:00:00
tags:
  - Java
  - JAR
  - 代码签名
  - jarsigner
  - 供应链安全
  - 安全
categories:
  - Java 实战
author: 东哥
---

# 【Java 交付】JAR 签名与代码签名校验深度实战

## 前言

「JAR 签名」是个很老的机制（1998 年随 Java 2 引入），老到很多人以为它跟着 Applet 一起死了。但它其实一直活在几个地方：

- 内网 SDK / 插件平台：宿主应用用自定义 `ClassLoader` 加载第三方插件 JAR，需要确认「这个插件是我签过的那份」；
- 金融、政企的交付验收：要求交付包具备可验证的完整性，并能追溯到签名主体；
- 遗留系统：依赖 `SecurityManager` + 代码签名做权限隔离（`SecurityManager` 已被 JEP 411 废弃/移除，但遗留系统里还在跑）；
- 供应链安全审计：SBOM 之外，需要「包内容与签名主体」的绑定证据。

同时，这个主题也是面试里「深挖 JVM / 类加载 / 安全」的好切口：**JAR 签名的校验发生在什么时机？JVM 真的会校验吗？自己签的证书算不算「受信任」？** 这几个问题的答案，往往能区分「用过 jarsigner」和「理解验证模型」。

本文会从 ZIP 结构讲到 `.SF`、签名块（PKCS#7）、`jarsigner` 的工程化用法、Maven/Spring Boot 打包对签名的破坏、JDK 版本带来的算法禁用问题，最后给一份可落地的 CI 门禁 + Java 侧校验代码。

---

## 一、先纠正三个常见误解

| 误解 | 事实 |
|---|---|
| 「JAR 签名是加密，加密后别人看不到内容」 | JAR 签名**不加密**任何内容。它只是「摘要 + 对摘要签名」，包内 class 依然是明文，反编译照旧 |
| 「签了名的 JAR 就安全，JVM 会拒绝被篡改的包」 | JVM 会校验**摘要一致性**（完整性），但默认**不校验签名者是否受信任**。自签证书签的包，JVM 一样能正常加载 |
| 「签名之后还能改 MANIFEST、加点文件」 | 改已签名内容会让签名失效；**追加未列出**的文件属于「unsigned entry」，用 `jarsigner -verify -strict` 会被判失败 |

理解这三点，后面的内容才顺。

---

## 二、JAR 签名的三层结构

一个被签名的 JAR，`META-INF/` 下会多出三类文件：

```text
META-INF/
  MANIFEST.MF          ← 每个 entry 的内容摘要
  RELEASE.SF           ← 对 MANIFEST 的摘要 + 对每个 entry 的摘要（签名文件）
  RELEASE.RSA          ← 对 .SF 的 PKCS#7 签名 + 证书链（签名块）
```

### 1. `MANIFEST.MF`：内容摘要

```text
Manifest-Version: 1.0
Created-By: 17.0.9 (Eclipse Adoptium)

Name: com/example/foo/Bar.class
SHA-256-Digest: 3q2+7w0yQ2m8m9m1zXhQ0lJcQy0k1l...

Name: application.yml
SHA-256-Digest: 9p1k...
```

规则：

- **每个 entry 一个 `Name:` 段**，`SHA-256-Digest` 是**未压缩内容**的摘要（不是压缩后的）；
- 换行必须是 `\r\n`，长行以「空格开头」续行（72 字节限制）——这就是为什么手写 MANIFEST 经常出错；
- 同一份 MANIFEST 里可以同时存在 `Main-Attributes`（第一个空行之前）和 per-entry 段。

### 2. `.SF`（Signature File）：两重摘要

```text
Signature-Version: 1.0
SHA-256-Digest-Manifest: Kx7+...
SHA-256-Digest-Manifest-Main-Attributes: 0mBv...
Created-By: 17.0.9

Name: com/example/foo/Bar.class
SHA-256-Digest: 0uZ1...
```

两种校验方式：

- `SHA-256-Digest-Manifest`：对**整个 MANIFEST.MF 文件字节**做摘要。只要 MANIFEST 有一个字节变化，就失败；
- `SHA-256-Digest-Manifest-Main-Attributes` + 每个 entry 的 `SHA-256-Digest`：对「Main 段各属性」和「单个 entry 段」分别摘要，**允许 MANIFEST 中增加新的 entry 段**（这就是为什么追加文件不会让已签 entry 失效）。

这两重设计的目的是兼容：既支持整包刚性校验，也支持后续追加未签名条目（但追加的条目本身是 unsigned 的）。

### 3. `.RSA` / `.DSA` / `.EC`：签名块

`.RSA` 实际是 **PKCS#7 SignedData**（DER 编码），内容包含：

1. 被签名的原始数据（`.SF` 的内容）；
2. 签名值；
3. 签名者的证书（以及证书链，如果有）；
4. 签名算法标识。

所以 **`.SF` 是被签名对象，`.RSA` 是签名结果 + 证书**。文件扩展名看密钥类型：RSA → `.RSA`，DSA → `.DSA`，EC → `.EC`。名字由 `-sigfile` 决定（默认取 alias 的前 8 个字符，大写）。

### 4. 校验链条

```text
[RSA 签名块]  ──用证书公钥验签──▶  [.SF]
                                      │
                                      ├─ SHA-256-Digest-Manifest ──▶ [MANIFEST.MF]
                                      └─ 每个 entry 的摘要 ─────────▶ [entry 段]
                                                                          │
                                                                          └─ 摘要 ──▶ [真实 entry 内容]
```

完整校验是「四段跳」：

1. 用证书公钥验证 `.RSA` 对 `.SF` 的签名；
2. 校验 `.SF` 里的 `SHA-256-Digest-Manifest` 与 `MANIFEST.MF` 是否一致；
3. 校验 `MANIFEST.MF` 里每个 entry 的 `SHA-256-Digest` 与 entry 内容是否一致；
4. （信任层，可选）校验证书链是否链到受信任根、证书是否过期、算法是否被禁用。

**前 3 步只保证「内容与签名一致」，第 4 步才回答「签名者是谁、可不可信」。** 这是 JAR 签名最容易被误解的地方。

---

## 三、jarsigner 全流程实操

### 1. 生成密钥对与自签证书

```bash
keytool -genkeypair \
  -alias release \
  -keyalg RSA -keysize 3072 -sigalg SHA256withRSA \
  -validity 9125 \
  -dname "CN=Example Release Signer, OU=Platform, O=Example, L=Shanghai, C=CN" \
  -storetype PKCS12 -keystore release.p12 \
  -storepass changeit -keypass changeit
```

几个点：

- JDK 9 之后 `keytool` 默认 keystore 类型是 **PKCS12**，不再是 JKS；脚本里显式写 `-storetype PKCS12` 更稳；
- `-validity` 单位是天，9125 天 ≈ 25 年（自签发场景可以长，但要接受「证书过期后需要重签」的事实）；
- 生产环境建议用 CA 签发（内部 CA 也可以），这样证书链完整，校验端可以只信任 CA。

### 2. 签名

```bash
jarsigner \
  -keystore release.p12 -storetype PKCS12 \
  -storepass "$KYSTORE_PASS" \
  -sigfile RELEASE \
  -digestalg SHA-256 \
  -sigalg SHA256withRSA \
  -tsa https://timestamp.example.com \
  app.jar release

# 查看签名结果
unzip -l app.jar | grep META-INF
```

参数说明：

| 参数 | 作用 | 建议 |
|---|---|---|
| `-sigfile` | 决定 `.SF` / 签名块的文件名 | 用稳定的名字（如 `RELEASE`），便于自动化识别 |
| `-digestalg` | entry 摘要算法 | 强制 `SHA-256`（不要用 SHA-1） |
| `-sigalg` | 签名算法 | `SHA256withRSA` / `SHA384withECDSA` |
| `-tsa` | 时间戳服务器 | 生产必加：证书过期后仍可证明「签名时有效」 |
| `-J` 参数 | 传给 JVM | 大包可加 `-J-Xmx1g` |

**多签名**：用不同 alias 再执行一次 `jarsigner`，会追加一组 `.SF` / 签名块。校验时会看到 `multiple signers`。注意：多签名不等于「更可信」，只代表多个主体各自签过。

### 3. 校验

```bash
# 基础校验
jarsigner -verify -verbose -certs app.jar

# 严格模式：任何警告都变成失败（推荐 CI 用）
jarsigner -verify -strict -verbose -certs app.jar

# 检查是否 OK
if jarsigner -verify -strict -verbose app.jar | grep -q "jar verified"; then
  echo "OK"
else
  echo "FAILED"
fi
```

`-strict` 会把以下几类警告升级为错误：

- JAR 中存在 unsigned 条目；
- 签名证书已过期 / 还未生效；
- 使用了被禁用的算法（如 SHA-1 摘要、弱密钥长度）；
- 签名块里缺少证书链。

**CI 里一定用 `-strict`。** 不加 `-strict` 时，即使有 unsigned 条目，`jarsigner` 也会打印 `jar verified.` 并附带一条 warning，脚本 `grep "jar verified"` 依然会误判通过。

### 4. 一个典型失败：SHA-1 签名的新 JDK 上过不了

JDK 的安全配置文件 `$JAVA_HOME/conf/security/java.security`（旧版本是 `lib/security/java.security`）里有：

```text
jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, DSA keySize < 1024, SHA1 denyAfter 2019-01-01
```

含义：SHA-1 摘要的 JAR 签名，在 2019-01-01 之后的校验时间点会被**拒绝**（不是警告）。现象：

```text
jarsigner: 无法验证 jar 的签名：... SHA1 ... is disabled
```

处理方式只有一条：**用 SHA-256 重新签名**。这里有个常见的坑——`-digestalg SHA-256` 只影响 entry 摘要，`.SF` 的摘要和签名算法由 `-sigalg` 决定，必须显式指定；老脚本里没写 `-sigalg` 的，默认可能还是 SHA1withRSA。

---

## 四、sealed 包：和签名配套的老机制

`sealed` 用于保证「同一个包里的类必须来自同一个 JAR」：

```text
Manifest-Version: 1.0
Sealed: true

Name: com/example/api/
Sealed: true
```

效果：如果 `com.example.api` 包里的类，一半来自 A.jar、一半来自 B.jar，JVM 会抛 `Severity: exception`（`java.lang.SecurityException: sealing violation`）。

它解决的是「类路径拼接导致的包污染」：攻击者把一个同名类塞进 classpath 靠前的 JAR，就能覆盖你的实现。sealed + 签名一起用，等价于给「包」加了命名空间。

注意：**sealed 只在类加载时检查**，对已经加载的类无效；并且它依赖 `ClassLoader` 的实现（自定义 ClassLoader 不一定实现 sealing 检查）。

---

## 五、运行时到底谁在验？—— 这是最容易讲错的部分

### 1. `JarFile` 的校验是「懒」的

```java
try (JarFile jar = new JarFile(file, true)) {   // verify = true
    // 注意：构造 JarFile 并不会校验所有内容
    JarEntry e = jar.getJarEntry("com/example/Foo.class");
    try (InputStream in = jar.getInputStream(e)) {
        // 只有把 entry 读完，摘要校验才会被触发
        in.readAllBytes();
    }
    // 此时 e.getCertificates() 才会有值
    Certificate[] certs = e.getCertificates();
}
```

三个关键事实：

1. `new JarFile(file, true)` 只是打开校验开关，**不会立刻验全包**；
2. **必须把 entry 的流读完**，`JarVerifier` 才会比对摘要；读一半就关流，等于没验；
3. 只有验过的 entry，`JarEntry.getCertificates()` 才非空；返回 `null` 表示「这个 entry 没有被签名」。

这意味着：**「启动时校验了 JAR」这件事，如果代码只遍历 `entries()` 而不读流，是假校验。** 很多自研的插件加载器就栽在这里。

### 2. JVM 的校验只覆盖「被加载的类」

JVM 在 `ClassLoader.defineClass` 时，如果类来自被签名的 JAR，会校验该 entry 的摘要与签名一致性。但：

- 只校验**被加载的类**，不校验包里其它资源；
- 校验失败抛 `SecurityException`（`invalid SHA1 signature file digest` / `invalid digest for ...`）；
- **不校验证书是否受信任**（没有 truststore 参与）。

### 3. 「自签名 = 可信」是错的

在 JDK 里，一个用自签证书签名的 JAR：

- `jarsigner -verify` 会输出 `jar verified.`（完整性 OK）；
- JVM 加载类时也不会拒绝（签名结构合法）；
- 但「签名者是谁」这件事，需要额外的信任决策：传统上由 `SecurityManager` + `Policy`（`grant signedBy "alias"`）完成，而 `SecurityManager` 在 JDK 17 被废弃（JEP 411），JDK 24 已经无法启用/被移除。

所以在现代 JVM 上，**代码签名的「信任」部分基本失效**，只剩下「完整性」部分。要落地「只加载我签过的插件」，必须在应用层自己做信任校验：拿内置的公钥/证书指纹去比对签名证书。

### 4. 一个完整的 Java 侧校验器

```java
public final class JarSignatureVerifier {

    private final Set<String> trustedSha256Fingerprints; // 内置的可信证书指纹

    public JarSignatureVerifier(Set<String> trustedSha256Fingerprints) {
        this.trustedSha256Fingerprints = Set.copyOf(trustedSha256Fingerprints);
    }

    public void verify(Path jarPath) throws IOException {
        try (JarFile jar = new JarFile(jarPath.toFile(), true)) {
            Enumeration<JarEntry> entries = jar.entries();
            int checked = 0;
            while (entries.hasMoreElements()) {
                JarEntry entry = entries.nextElement();
                if (entry.isDirectory()) {
                    continue;
                }
                // 1) 必须读完流，才能触发摘要校验
                try (InputStream in = jar.getInputStream(entry)) {
                    in.transferTo(OutputStream.nullOutputStream());
                }
                Certificate[] certs = entry.getCertificates();
                if (certs == null || certs.length == 0) {
                    throw new SecurityException("unsigned entry: " + entry.getName());
                }
                // 2) 信任层：证书指纹必须在白名单里
                if (!trusted(certs)) {
                    throw new SecurityException("untrusted signer for " + entry.getName());
                }
                // 3) 有效期检查（虽然 JVM 不做，但业务上通常要做）
                checkValidity(certs);
                checked++;
            }
            if (checked == 0) {
                throw new SecurityException("empty jar: " + jarPath);
            }
        }
    }

    private boolean trusted(Certificate[] certs) {
        for (Certificate c : certs) {
            try {
                byte[] digest = MessageDigest.getInstance("SHA-256").digest(c.getEncoded());
                String hex = HexFormat.of().formatHex(digest);
                if (trustedSha256Fingerprints.contains(hex)) {
                    return true;
                }
            } catch (Exception e) {
                throw new SecurityException("cannot hash certificate", e);
            }
        }
        return false;
    }

    private void checkValidity(Certificate[] certs) {
        for (Certificate c : certs) {
            if (c instanceof X509Certificate x) {
                try {
                    x.checkValidity();
                } catch (CertificateExpiredException | CertificateNotYetValidException e) {
                    throw new SecurityException("certificate not valid now", e);
                }
            }
        }
    }
}
```

这段代码就是「插件热加载前必须做的那件事」。注意第三点：**JVM 校验不查有效期**，但业务上"证书过期了还能加载"通常不可接受，所以自己补。

---

## 六、打包工具会破坏签名——这是最大的工程坑

JAR 签名是对**最终产物的字节**做的。任何在签名之后修改包内容的步骤，都会让签名失效。而 Maven/Spring Boot 的打包链路里，这种步骤特别多：

| 插件 | 行为 | 对签名的影响 |
|---|---|---|
| `maven-shade-plugin` | 合并依赖、**重写 MANIFEST**、合并 `META-INF/`（常带 `META-INF/*.SF` 冲突） | 直接破坏，且容易出现 `duplicate entry: META-INF/MANIFEST.MF` |
| `maven-assembly-plugin`（jar-with-dependencies） | 解压再打包 | 破坏 |
| `spring-boot-maven-plugin` `repackage` | 生成 fat jar，重写 MANIFEST、把依赖放进 `BOOT-INF/lib` | 破坏（且内嵌 jar 的签名与 fat jar 的签名是两回事） |
| `maven-jar-plugin` | 生成 MANIFEST | 需要在它之后签名 |
| `jarsigner` / `maven-jarsigner-plugin` | 签名 | 必须放在**打包链路最后一步** |

正确顺序：

```text
compile → package（含 shade / repackage）→ sign → verify → deploy
```

Maven 里可以用 `maven-jarsigner-plugin` 绑定在 `package` 之后：

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jarsigner-plugin</artifactId>
  <version>3.1.0</version>
  <executions>
    <execution>
      <id>sign</id>
      <phase>package</phase>
      <goals><goal>sign</goal></goals>
      <configuration>
        <keystore>${project.basedir}/build/release.p12</keystore>
        <storetype>PKCS12</storetype>
        <alias>release</alias>
        <storepass>${env.KYSTORE_PASS}</storepass>
        <arguments>
          <argument>-sigfile</argument><argument>RELEASE</argument>
          <argument>-digestalg</argument><argument>SHA-256</argument>
          <argument>-sigalg</argument><argument>SHA256withRSA</argument>
        </arguments>
      </configuration>
    </execution>
  </executions>
</plugin>
```

> 实践建议：**依赖打包与签名分属两个模块**。发布模块（`-distribution`）只负责把已经打好的二进制收集起来再签名，不要在同一个 `pom` 里既 shade 又 sign——顺序很难保证。

### Spring Boot fat jar 的特殊性

- `repackage` 之后，`app.jar` 是一个「JAR 里嵌 JAR」的结构，`BOOT-INF/lib/*.jar` 里的依赖是**独立文件**；
- 外层签名只能保证外层 JAR 的文件（含 `BOOT-INF/lib/*.jar` 这个字节流）不被改；
- 内层依赖 JAR 自己的签名**不会**被 Spring Boot 的 `LaunchedClassLoader` 主动校验（它是按 ZIP 条目读写的）；
- 所以「用 `jarsigner` 签 fat jar」并不等于「校验了所有依赖的签名」。如果要做依赖级校验，需要在构建期对 `BOOT-INF/lib/*.jar` 逐个校验，或使用 SBOM + 制品库的完整性校验。

---

## 七、JAR 签名在供应链安全里的位置

很多人把「JAR 签名」和「GPG 签名」「镜像签名」混为一谈。它们的目标完全不同：

| 机制 | 保护对象 | 信任根 | 验证时机 | 典型用途 |
|---|---|---|---|---|
| JAR 签名（jarsigner） | 单个 JAR 的内容与签名者绑定 | 证书 / 自签证书 | 构建期（`-verify`）、类加载期（摘要） | 插件、内网 SDK、遗留 JWS |
| GPG/PGP（Maven Central） | 发布的制品文件 | 发布者公钥（Web of Trust / KEYS） | 下载时 | 仓库分发防篡改 |
| 容器镜像签名（cosign / notation） | OCI 镜像 digest | Sigstore / 私有 CA | 部署前（admission controller） | 镜像来源可信 |
| SBOM | 依赖清单 | 无（只是清单） | 审计时 | 漏洞追溯 |
| 校验和（SHA256SUMS） | 文件字节 | 发布渠道可信 | 下载时 | 防传输损坏，不防篡改（同源可改） |

**结论**：JAR 签名不能替代 GPG，也不能替代镜像签名；它的独特价值在于**「类加载器能验证」**——即运行时对每个 entry 的完整性校验，这是其它机制做不到的（镜像签名只在部署前验一次）。

所以合理的组合是：

```text
构建 → GPG 签名制品 → 制品库
  → 镜像构建 → cosign 签名 → 部署准入校验
  → 插件 JAR → jarsigner 签名 → 宿主应用加载前 verify（本文的校验器）
```

---

## 八、把校验接进 CI 与运行时

### 1. CI 门禁（shell）

```bash
#!/usr/bin/env bash
set -euo pipefail

JAR="$1"
KEYSTORE="${KEYSTORE:-build/release.p12}"

# 1) 结构校验（strict：unsigned entry / 过期证书 / 弱算法都算失败）
jarsigner -verify -strict -verbose -certs "$JAR" > /tmp/verify.log 2>&1 || {
  echo "signature verification failed"; cat /tmp/verify.log; exit 1;
}

# 2) 必须包含期望的签名文件
unzip -l "$JAR" | grep -q "META-INF/RELEASE.SF" || { echo "missing .SF"; exit 1; }
unzip -l "$JAR" | grep -q "META-INF/RELEASE.RSA" || { echo "missing .RSA"; exit 1; }

# 3) 不允许残留他人签名（防止 shade 把上游签名带进来）
if unzip -l "$JAR" | grep -E "META-INF/.*\.(SF|RSA|DSA|EC)$" | grep -v "RELEASE\."; then
  echo "foreign signature files found"; exit 1
fi

# 4) 记录签名证书指纹，作为发布证据
keytool -printcert -jarfile "$JAR" | tee /tmp/cert.txt
```

第 3 条很实用：**shade 之后经常把依赖里的 `META-INF/XXX.SF` 带进产物**，导致 `jarsigner` 报签名冲突或校验时出现多个 signer。构建时应配置 `META-INF/*.SF`、`META-INF/*.DSA`、`META-INF/*.RSA` 的过滤。

### 2. 运行时自检

```java
static {
    // 插件加载器在 defineClass 之前调用
    new JarSignatureVerifier(TRUSTED).verify(pluginJar);
}
```

放到 `ClassLoader` 的构造里或 `ServiceLoader` 加载之前。注意两点：

1. **校验本身是 IO 密集的**（要把所有 entry 读一遍），大 JAR 会花几百毫秒到几秒，别放在每次请求里；
2. 校验结果可以按「文件 mtime + size + sha256」缓存，避免重复读。

### 3. 别忘了「签名不是访问控制」

签名的 JAR 只证明「内容没变 + 谁签的」。它**不限制**这个 JAR 能做什么（读文件、开端口、反射）。真正的隔离要靠进程/容器/`SecurityManager`（已废弃）/权限模型。这也是为什么现在更推荐「把插件放到独立容器/沙箱进程」而不是「同 JVM 加载 + 签名」——后者只能防篡改，不能防恶意行为。

---

## 九、踩坑清单

| 坑 | 现象 | 修法 |
|---|---|---|
| shade 之后才签名 | 签名后 MANIFEST 被重写，verify 失败 | 签名放最后，或拆分发布模块 |
| 包内残留上游签名 | `jarsigner` 报 `duplicate entry` / 多 signer | 过滤 `META-INF/*.SF|RSA|DSA|EC` |
| 只读 `entries()` 没读流 | 以为校验了，其实没验 | 必须 `readAllBytes()`/`transferTo(null)` |
| 用 `-strict` 之外的方式判成功 | unsigned entry 也返回 `jar verified.` | CI 必须 `-strict` |
| SHA-1 签名 | 新 JDK 上直接 `disabled` | 强制 `SHA256` 摘要 + `SHA256withRSA` |
| 证书过期 | JVM 不拦截，但业务校验会挂 | 加 `checkValidity`，并提前 30 天告警 |
| 自签证书当信任根 | 任何自签包都能过 | 应用内固定证书指纹白名单 |
| fat jar 签名当依赖签名 | 内嵌 jar 未校验 | 构建期校验 `BOOT-INF/lib/*.jar` |
| `-tsa` 不可用仍强制 | 签名失败 | TSA 不可用时降级为「无时间戳」并记录，不要阻断构建 |
| 签名在 CI 里明文存库密码 | 凭据泄漏 | 用 KMS/CI Secret，签名在专用签发机上做 |

---

## 十、面试追问

**Q1：JAR 签名的 `.SF` 和 `.RSA` 各是什么？**
答：`.SF` 是签名文件，包含「整份 MANIFEST 的摘要」和「每个 entry 的摘要」；`.RSA`（`.DSA`/`.EC`）是 PKCS#7 SignedData，包含对 `.SF` 的签名值和签名者证书链。验证时先验 `.RSA` 对 `.SF` 的签名，再验 `.SF` → MANIFEST → entry 的摘要链。

**Q2：为什么 JVM 不会拒绝一个自签名的 JAR？**
答：JVM 的类加载校验只做「摘要与签名一致性」，不涉及「证书链是否受信任」。信任决策历史上交给 `SecurityManager` + `Policy`，而 `SecurityManager` 已废弃/移除，所以现代应用如果要限制「只加载可信签名者」，必须自己校验证书指纹。

**Q3：为什么「遍历一遍 JarFile.entries()」不算校验？**
答：`JarFile` 的摘要校验是懒触发的，只有在 `getInputStream(entry)` 被**读到底**时才发生。只遍历 entry 而不消费流，什么都不会验。

**Q4：Maven shade 之后签名为什么容易失败？**
答：shade 会重写 MANIFEST、合并 `META-INF/`，还可能把依赖里的签名文件带进来。签名是对最终字节的，任何在签名后发生的重写都会导致校验失败。正确顺序是先打包再签名，并过滤 `META-INF/*.SF/RSA/DSA/EC`。

**Q5：JAR 签名和 GPG 签名有什么区别？**
答：GPG 签的是「发布的制品文件」，验证发生在下载/入库时；JAR 签名签的是「JAR 内部每个 entry」，验证可以发生在类加载时（每个 entry 的摘要）。两者目标不同，不能相互替代，供应链里通常都要有。

**Q6：sealed 包解决什么问题？**
答：防止同一个包里的类被来自不同 JAR 的类「拼接/覆盖」，缺陷场景是 classpath 污染导致的类覆盖。它和签名配合能加强「包 = 一个来源」的约束，但它依赖类加载器实现，且只对加载时生效。

**Q7：如果证书过期了，已经签名的 JAR 还能用吗？**
答：JVM 加载类时通常不检查有效期，所以「能跑」；但 `jarsigner -verify -strict` 会报 warning 并失败。稳妥做法是加时间戳（TSA），并在构建侧提前轮换证书，运行侧自己校验有效期。

---

## 结语

JAR 签名机制不复杂，但它的**边界**很清晰，也很容易被高估：

- 它能保证：**内容没被改、签名者是谁**（可验证）；
- 它不能保证：**签名者可信**（要自己定信任根）、**JAR 是安全的**（不能限制行为）、**依赖是安全的**（fat jar 内层不校验）。

把这三条讲清楚，工程上就不会踩「以为签了名就安全」的坑。落地时记住一句话：**签名必须在打包链路最后一步，校验必须真正把流读到底，信任必须来自你自己内置的证书指纹。**

下一篇转到数据库：MySQL 的 Document Store 与 X Protocol——一个被 Java 团队严重低估的 33060 端口。
