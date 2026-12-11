---
title: 【Java AI】大模型输出的富文本渲染链路深度实战：增量 Markdown、HTML 白名单与图片代理
date: 2026-12-11 08:15:00
tags:
  - Java
  - AI
  - Markdown
  - 安全
  - 流式
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】大模型输出的富文本渲染链路深度实战

## 前言

大模型的输出格式，事实上已经收敛到 Markdown：标题、列表、表格、代码块、链接、图片。前端拿到这段文本，最省事的做法是 `marked.parse()` 然后 `innerHTML`。

这个做法能上线，但它同时踩了四个雷：

1. **XSS**：模型可以被诱导输出 `<img src=x onerror=...>`，而 Markdown 渲染器默认会把 HTML 原样透传；
2. **流式抖动**：逐 token 到达时，`**加粗` 还没闭合、代码围栏只来了三个反引号，每来一个 chunk 就重排一次 DOM，用户看到的是疯狂闪烁的页面；
3. **数据外泄**：模型输出的图片链接指向第三方域名，浏览器直连会暴露用户 IP，还能被用作「是否已读」的追踪像素；
4. **伪造引用**：模型一本正经地给出一个不存在的 `https://...` 链接，用户点进去是钓鱼站。

这四件事都不是前端能单独解决的。**渲染安全的第一责任方是后端**：后端必须产出「最小可信 HTML」，前端只负责展示。这篇文章讲一条完整的 Java 渲染管线：切块、增量解析、白名单清洗、链接与图片治理、引用校验、缓存与前端协议。

---

## 一、先划责任边界

| 层 | 该做什么 | 不该做什么 |
|---|---|---|
| 模型 | 输出结构化 Markdown | 输出原始 HTML、输出外链图片 |
| 后端 | 增量切块、Markdown→HTML、白名单清洗、链接重写、引用校验 | 信任模型输出的 HTML |
| 前端 | 渲染可信 HTML、虚拟列表、滚动锚定 | 用 `innerHTML` 直接塞原始文本 |
| 网关 | CSP、`X-Content-Type-Options` | 代替业务做内容清洗 |

一句话：**后端给的是「白名单过滤后的 HTML」，不是「模型原文」**。前端拿到的任何一段 HTML，都应当是「即使恶意也无害」的。

---

## 二、渲染管线的六段

```
SSE chunk
   │
   ▼
① 聚合器（按 messageId 累积，处理重连去重）
   │
   ▼
② 块切分器（围栏/列表/表格感知，只在块闭合时提交）
   │
   ▼
③ Markdown → HTML（commonmark-java）
   │
   ▼
④ HTML 白名单清洗（OWASP Java HTML Sanitizer）
   │
   ▼
⑤ 链接/图片重写（站内引用、图片代理、SSRF 校验）
   │
   ▼
⑥ 输出 + 缓存（按 revision 缓存，ETag）
```

其中**②是整个链路的难点**，④是安全底线，⑤是合规与体验。

---

## 三、增量切块：不要在半个语法上渲染

### 3.1 为什么不能「每来一个 chunk 就渲染整段」

三个具体后果：

- **代码块闪烁**：围栏 ` ```java ` 还没闭合时，Markdown 解析器会把后面的内容当普通段落，闭合后又变回代码块，样式跳变两次。
- **表格错位**：表头行到了、分隔行没到，解析器不认为这是表格，先渲染成一行竖线，下一帧再变成表格。
- **加粗/链接断裂**：`**重点` 会先显示两个星号，等到 `**` 闭合才加粗。

正确做法是**块级提交**：维护一个「未闭合块」缓冲区，只有遇到块边界（空行、围栏闭合、列表结束）才把这段交给渲染器。用户看到的是「一段一段出现」，而不是「一个字一个字变形」。

### 3.2 一个够用的状态机

```java
/**
 * 按 Markdown 块切分。返回「已闭合、可安全渲染」的块列表，
 * 剩余部分留在 buffer 里等下一个 chunk。
 */
public final class MarkdownBlockSplitter {

    private final StringBuilder buffer = new StringBuilder();
    private boolean inFence;
    private String fenceMarker;      // ``` 或 ~~~

    public List<String> accept(String chunk) {
        buffer.append(chunk);
        List<String> blocks = new ArrayList<>();
        int lineStart = 0;
        for (int i = 0; i < buffer.length(); i++) {
            if (buffer.charAt(i) != '\n') continue;
            String line = buffer.substring(lineStart, i);
            String trimmed = line.stripLeading();

            if (trimmed.startsWith("```") || trimmed.startsWith("~~~")) {
                String marker = trimmed.substring(0, 3);
                if (!inFence) {
                    inFence = true;
                    fenceMarker = marker;
                } else if (marker.equals(fenceMarker)) {
                    inFence = false;
                    // 围栏闭合，整块可以提交
                    blocks.add(buffer.substring(0, i + 1));
                    buffer.delete(0, i + 1);
                    i = -1;
                    lineStart = 0;
                    continue;
                }
            }

            // 空行是段落/列表/表格的块边界，但围栏内不算
            if (!inFence && line.isBlank()) {
                blocks.add(buffer.substring(0, i + 1));
                buffer.delete(0, i + 1);
                i = -1;
                lineStart = 0;
                continue;
            }
            lineStart = i + 1;
        }
        return blocks;
    }

    /** 流结束时把剩余内容强制吐出（可能语法不完整，交给清洗器兜底） */
    public Optional<String> flush() {
        if (buffer.isEmpty()) return Optional.empty();
        String rest = buffer.toString();
        buffer.setLength(0);
        return Optional.of(rest);
    }
}
```

这个状态机刻意做得很小，它只保证**围栏内不切块**。真实场景还要处理：

- **列表**：连续列表项之间有空行也可视为同一块，否则每一项都会变成一个 `<ul>`；
- **缩进代码块**：4 空格缩进，没有围栏，靠空行判断；
- **表格**：需要连续两行（表头 + 分隔）才能确认，建议整表缓冲；
- **引用块**：`>` 连续行。

工程上更省事的替代方案是：**按「双换行 + 围栏计数」切块，前端用 `content-visibility: auto` 降低重排成本**，不必追求完美增量。毕竟用户能接受的刷新频率是「每 100~200ms 一次」，而不是每个 token 一次。

### 3.3 前端要做的一半

后端发的是「块事件」，不是「HTML 片段流」：

```
event: block.start   data: {"index":7,"type":"code","lang":"java"}
event: block.delta   data: {"index":7,"text":"public class A {"}
event: block.end     data: {"index":7,"html":"<pre><code>...</code></pre>"}
```

前端按 `index` 做 key，`block.end` 到达时才替换该块的 HTML。**不要发半成品 HTML**——半成品无法做白名单清洗（标签没闭合，sanitizer 会整段丢弃或自动补全，结果不可控）。

---

## 四、HTML 白名单：只允许「文档结构」，不允许「行为」

### 4.1 用 commonmark-java 转 HTML

```java
Parser parser = Parser.builder()
        .extensions(List.of(TablesExtension.create(), StrikethroughExtension.create(),
                            AutolinkExtension.create()))
        .build();
HtmlRenderer renderer = HtmlRenderer.builder()
        .extensions(List.of(TablesExtension.create(), StrikethroughExtension.create()))
        // 关键：禁止原始 HTML 直通
        .escapeHtml(true)
        .build();

String rawHtml = renderer.render(parser.parse(markdown));
```

`.escapeHtml(true)` 会把 Markdown 里的原始 HTML 转义成文本。这一条能挡掉大部分注入，但它有两个副作用：模型输出的 `<br>`、`<details>` 会变成可见字符。业务上能接受就接受，不能接受就靠下一步的白名单放行——**但绝不要为了「支持一点 HTML」而关掉转义再自己写正则**。

### 4.2 OWASP Java HTML Sanitizer 的策略

```java
import org.owasp.html.HtmlPolicyBuilder;
import org.owasp.html.PolicyFactory;

public final class MarkdownSanitizer {

    private static final PolicyFactory POLICY = new HtmlPolicyBuilder()
            .allowElements("p", "br", "hr", "blockquote",
                    "h1", "h2", "h3", "h4", "h5", "h6",
                    "ul", "ol", "li",
                    "strong", "b", "em", "i", "del", "code", "pre",
                    "table", "thead", "tbody", "tr", "th", "td",
                    "a", "img", "span")
            // 属性白名单：只留必要的
            .allowAttributes("href").onElements("a")
            .allowAttributes("src", "alt", "width", "height").onElements("img")
            .allowAttributes("class").matching(Pattern.compile("^language-[a-z0-9+#-]{1,20}$"))
                .onElements("code")
            .allowUrlProtocols("https", "http", "mailto")
            .requireRelNofollowOnLinks()
            .toFactory();

    public static String sanitize(String html) {
        return POLICY.sanitize(html);
    }
}
```

几个必须知道的细节：

- **`allowUrlProtocols` 是防线核心**。不写这行，`javascript:`、`data:` 协议都能过。`data:` 尤其危险，`data:text/html;base64,...` 就是一个完整的 XSS 载荷。
- **`class` 只放行 `language-xxx`**，否则模型可以输出 `class="fixed inset-0 z-50"` 覆盖你的 UI（这是「CSS 注入」，不是 XSS，但一样能骗用户）。
- **`requireRelNofollowOnLinks()`** 顺手补 `rel="nofollow"`，配合前端 `target="_blank"` 时还要 `noopener noreferrer`（否则新页面能通过 `window.opener` 操纵原页面）。
- **不要允许 `style`**。一旦允许，`position:fixed` + 全屏透明层就能做点击劫持。
- **清洗要在服务端做，且只做一次**。前端再清洗一遍会引入第二套规则，两边不一致时以谁为准就成了玄学。

### 4.3 为什么「转义所有 HTML」不够

因为 Markdown 渲染器生成的 HTML 需要保留结构。你要区分「渲染器生成的标签」和「用户/模型输入的标签」：

```
输入: **粗体** <script>alert(1)</script>
     │
     ├─ escapeHtml(true) → <strong>粗体</strong> &lt;script&gt;...
     └─ sanitizer        → 只保留 <strong>，script 被丢弃
```

两道处理叠加，才是「结构保留 + 行为剥离」。

---

## 五、图片与外链：别让浏览器直连第三方

### 5.1 直连的四个问题

| 问题 | 后果 |
|---|---|
| 暴露客户端 IP | 第三方能拿到用户真实出口 IP |
| 追踪像素 | 1×1 图片可判断「是否打开」「何时打开」 |
| 混合内容 | `http://` 图片在 HTTPS 页面被拦截，出现裂图 |
| 防盗链/失效 | 图片 403，用户看到破图，体验崩坏 |

### 5.2 代理 + 签名

后端提供 `/api/img-proxy?u=<base64url>&sig=<hmac>`：

- `u` 是原始 URL 的 base64url，避免明文拼接；
- `sig = HMAC-SHA256(secret, u)`，防止被当作开放代理（否则你的域名会成为别人刷流量的跳板）；
- 响应头带 `Cache-Control: public, max-age=86400`，CDN 缓存；
- **限制大小**（比如 5MB）和 **Content-Type 白名单**（`image/png|jpeg|webp|gif`）。

### 5.3 SSRF 校验：解析后再判断

```java
public final class UrlGuard {

    private static final Set<String> ALLOWED_SCHEMES = Set.of("http", "https");

    public static URI validate(String raw) throws IOException {
        URI uri = URI.create(raw);
        if (!ALLOWED_SCHEMES.contains(uri.getScheme())) {
            throw new IllegalArgumentException("scheme not allowed");
        }
        InetAddress[] addrs = InetAddress.getAllByName(uri.getHost());
        for (InetAddress addr : addrs) {
            if (addr.isLoopbackAddress() || addr.isSiteLocalAddress()
                    || addr.isLinkLocalAddress() || addr.isAnyLocalAddress()
                    || isUniqueLocal(addr)          // fc00::/7
                    || isMetadata(addr)) {          // 169.254.169.254 / fd00:ec2::254
                throw new IllegalArgumentException("private address blocked: " + addr);
            }
        }
        return uri;
    }

    private static boolean isUniqueLocal(InetAddress a) {
        byte[] b = a.getAddress();
        return b.length == 16 && (b[0] & 0xFE) == 0xFC;
    }

    private static boolean isMetadata(InetAddress a) {
        return "169.254.169.254".equals(a.getHostAddress())
                || "fd00:ec2::254".equals(a.getHostAddress());
    }
}
```

三个必须补的细节：

1. **DNS rebinding**：`getAllByName` 校验完，`HttpClient` 又会自己解析一次，两次结果可能不同。严格场景要「用解析出的 IP 建连 + 设置 Host 头」，或者干脆只允许白名单域名。
2. **重定向**：必须禁用自动重定向，或逐跳校验（`HttpClient.Redirect.NEVER` + 手动跟 3 次）。
3. **响应体是图片吗**：只看 `Content-Type` 不够，要读 magic bytes（`\x89PNG`、`\xFF\xD8\xFF`、`GIF89a`、`RIFF....WEBP`）。

---

## 六、引用与链接：把「模型说的」变成「可验证的」

模型最危险的能力不是胡说，是**胡说得很有格式**。`[来源](https://fake-site.com/article)` 看起来和真的没区别。

治理方案是**「引用编号 + 服务端替换」**：

1. 检索阶段给每个证据分配 `docId` 和短编号，写进系统提示：「引用只能写成 `[ref:1]`，不得输出 URL」；
2. 模型输出 `[ref:1]`；
3. 后端用 `docId → 站内链接` 映射替换，映射表里没有的编号直接渲染成纯文本 `[ref:9]` 并标记「引用缺失」；
4. 外链（模型坚持输出的 URL）统一加 `rel="nofollow noopener"`，并在前面加域名提示，或走「二次确认页」。

```java
private static final Pattern REF = Pattern.compile("\\[ref:(\\d{1,3})]");

String renderCitations(String html, Map<Integer, Citation> citations) {
    return REF.matcher(html).replaceAll(m -> {
        Citation c = citations.get(Integer.parseInt(m.group(1)));
        if (c == null) return "<span class=\"cite-missing\">[ref:" + m.group(1) + "]</span>";
        return "<a class=\"cite\" href=\"" + c.url() + "\" rel=\"nofollow noopener\""
                + " target=\"_blank\" title=\"" + escapeAttr(c.title()) + "\">["
                + m.group(1) + "]</a>";
    });
}
```

注意：**URL 来自你自己的库，不来自模型**，所以不需要再走一遍 sanitizer；但 `title` 是文档标题（可能含引号），必须做属性转义。

---

## 七、缓存、ETag 与成本

- 缓存键：`messageId + revision + rendererVersion`。模型重生成会递增 revision，渲染器升级会改 version，两者任一变化都让缓存失效。
- **流式过程不缓存**，只在 `block.end` 和消息完成时写入。
- 输出带 `ETag`，前端用 `If-None-Match` 复用，长对话回看时省掉重复渲染。
- 清洗是 CPU 操作，单次 1~3ms（几 KB 文本），比一次模型调用便宜五个数量级，**不要为了省这点 CPU 把清洗放到异步**——安全逻辑同步做，出错就降级成纯文本。

---

## 八、测试：黄金样本 + 属性测试

```java
@ParameterizedTest
@ValueSource(strings = {
    "<script>alert(1)</script>",
    "<img src=x onerror=alert(1)>",
    "[x](javascript:alert(1))",
    "[x](data:text/html;base64,PHNjcmlwdD4=)",
    "<a href=\"jav&#x09;ascript:alert(1)\">x</a>",
    "<div style=\"position:fixed;inset:0\">x</div>",
    "```\n<img src=x onerror=alert(1)>\n```"
})
void never_emits_dangerous_markup(String payload) {
    String html = RenderPipeline.render(payload);
    assertThat(html).doesNotContain("<script", "onerror=", "javascript:", "data:text/html");
}
```

再补三类：

1. **未闭合样本**：`**bold`、` ```java\ncode`、表格只有表头——断言不抛异常、不产生未闭合标签。
2. **属性测试**：随机生成 Markdown 片段，断言输出总能被解析为合法 HTML（用 jsoup 解析，对比节点数不异常）。
3. **渲染快照**：固定 20 条真实模型输出，存 HTML 快照，防止升级 commonmark/sanitizer 后样式回归。

---

## 九、面试追问

**Q1：为什么不在前端做 sanitize？**
因为前端拿到的是「后端给的 HTML」，如果后端已经把危险内容透传，前端清洗是第二道防线而不是第一道；而且移动端、小程序、邮件推送多个消费方，每端实现一套规则必然不一致。安全边界要在服务端。

**Q2：`escapeHtml(true)` 和 sanitizer 是不是重复了？**
不重复。前者处理「模型输入的原始 HTML」，后者处理「渲染器产出的 HTML + 可能残留的危险属性」。前者是输入侧，后者是输出侧，纵深防御。

**Q3：`javascript:` 协议在 Markdown 里怎么写进来的？**
`[点我](javascript:alert(1))`，commonmark 会生成 `<a href="javascript:alert(1)">`。如果 sanitizer 没配 `allowUrlProtocols`，这行会原样输出。还有变体：大小写混写、`&#x09;` 插入制表符、`java\nscript:`，所以必须用库而不是正则。

**Q4：图片代理会不会变成开放代理？**
会，如果不签名。必须 HMAC 签名 + 域名白名单 + 大小/类型限制 + 禁重定向，四件套缺一不可。

**Q5：流式渲染怎么保证不闪？**
块级提交（围栏/空行边界）+ 前端按块 key 更新 + 对未完成块只显示「生成中」占位。不要每个 token 重渲染整段 Markdown。

---

## 总结

- 模型输出的 Markdown 必须经过**后端管线**：切块 → 渲染 → 白名单 → 链接重写 → 缓存。
- 增量渲染的关键不是「快」，是「只在块闭合时提交」，否则一定闪。
- 安全底线是 `allowUrlProtocols` + 属性白名单 + 禁 `style`，用库不要用正则。
- 图片一律走签名代理，SSRF 校验要防 DNS rebinding 和重定向。
- 引用用「编号 + 服务端替换」，让模型没有机会编造 URL。
- 最后的校验手段是黄金样本 + 未闭合样本 + 属性测试，把 XSS 挡在 CI 里。
