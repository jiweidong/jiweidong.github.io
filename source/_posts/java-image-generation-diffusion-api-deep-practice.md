---
title: 【Java AI】Java 侧图像生成落地深度实战：文生图、图生图与异步任务编排
date: 2026-12-07 08:15:00
tags:
  - Java
  - AI
  - 图像生成
  - 异步任务
  - Spring Boot
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】Java 侧图像生成落地深度实战

## 前言

聊 AI 应用，绝大多数 Java 工程师的第一反应是"文本对话"：调 `chat/completions`、拼 prompt、解析 SSE。但真正落地到业务里，**图像生成的工程复杂度往往比文本更高**：

- 文本请求 2 秒返回，图像请求 15~60 秒，同步接口直接超时；
- 文本按 token 计费，图像按张计费且不同尺寸/质量档位价格差 3~10 倍；
- 文本结果可以流式增量展示，图像只能"从无到有"；
- 文本内容审核是"输入 + 输出"两段，图像还要多一层**视觉审核**（NSFW、暴力、肖像权）；
- 文本可以用 seed 复现不了（模型随机性），图像**必须**记录 seed + 采样器 + 步数，否则回归测试无从谈起。

这篇文章从 Java 后端视角，把"接入图像生成能力"拆成五个工程问题：**协议适配、异步编排、可复现性、成本控制、内容安全**，并给出可运行的 Spring Boot 代码。

---

## 一、先划清边界：三类图像能力

| 能力 | 输入 | 典型供应商 | 延迟 | 计费 |
|---|---|---|---|---|
| 文生图（text-to-image） | prompt | OpenAI Images、Stability、通义万相、SD 自建 | 5~30s | 按张 |
| 图生图（image-to-image） | 原图 + prompt + strength | Stability、SD WebUI、ComfyUI | 5~20s | 按张 |
| 图像编辑（inpainting / 局部重绘） | 原图 + mask + prompt | OpenAI `images/edits`、SD inpaint | 5~20s | 按张 |
| 图像理解（vision） | 图 + 问题 | GPT-4o、Qwen-VL | 1~5s | 按 token |

注意最后一类常被混进"图像功能"里讨论，但它本质是**多模态输入 + 文本输出**，走的是 chat 接口（站内 `java-multimodal-image-audio-llm-deep-practice` 已覆盖）。**本文只讲前三类：输出是图像的场景。**

### 1.1 什么场景值得用

| 场景 | 是否适合 | 说明 |
|---|---|---|
| 营销素材（banner、海报底图） | ✅ 很适合 | 人工出图成本高，AI 出 10 张挑 1 张 |
| 商品图背景替换 | ✅ 适合 | 图生图 + 白底，标准化流程 |
| 头像/插画风格化 | ✅ 适合 | 用户上传 → 风格迁移 |
| UI 占位图 | ✅ 适合 | 生成后转 webp，成本可控 |
| 需要精确文字的海报 | ❌ 不适合 | 模型渲染中文几乎必错，需后期排版 |
| 需要品牌一致性 | ⚠️ 需微调/LoRA | 纯 prompt 无法稳定复现品牌风格 |
| 涉及真人肖像 | ⚠️ 高风险 | 肖像权、深度伪造合规问题 |

---

## 二、协议适配：三家 API 的字段差异

### 2.1 字段对比表

| 维度 | OpenAI Images | Stability AI | ComfyUI（自建） |
|---|---|---|---|
| 端点 | `POST /v1/images/generations` | `POST /v2beta/stable-image/generate/core` | `POST /prompt` + `GET /history/{id}` |
| 鉴权 | `Authorization: Bearer` | `Authorization: Bearer` | 无（内网） |
| 请求格式 | JSON | `multipart/form-data` | JSON（节点图） |
| 返回格式 | JSON（`b64_json` 或 `url`） | 二进制流（`image/png`） | JSON（任务 id，需轮询） |
| 尺寸 | `size: "1024x1024"` 等枚举 | `aspect_ratio: "1:1"` | 节点参数 |
| 质量档 | `quality: low/medium/high` | `steps` + `cfg_scale` | `steps` + `cfg` + `sampler` |
| 随机控制 | 无 seed（不可复现） | `seed` | `seed` |
| 负面提示 | 无 | `negative_prompt` | 独立节点 |
| 审核 | 内置 moderation | 内置 | 需自建 |
| 同步/异步 | 同步（30~60s） | 同步（10~30s） | **异步**（提交+轮询） |
| 价格量级 | 高 | 中 | 自建机器成本 |

这张表里最关键的一列是**"是否可复现"**：OpenAI 的图像接口不暴露 seed，同样 prompt 两次结果不同，意味着**你无法做"同 prompt 回归对比"**。如果业务需要可复现（比如设计稿版本管理），必须选自建 SD/ComfyUI 或 Stability。

### 2.2 统一抽象

```java
public sealed interface ImageRequest permits TextToImage, ImageToImage {
    String prompt();
    int width();
    int height();
    String negativePrompt();
    Long seed();               // null 表示随机
}

public record TextToImage(String prompt, int width, int height,
                          String negativePrompt, Long seed) implements ImageRequest {}

public record ImageToImage(String prompt, int width, int height,
                           String negativePrompt, Long seed,
                           byte[] sourceImage, double strength) implements ImageRequest {}

public record ImageResult(byte[] bytes, String mimeType, String provider,
                          String modelSnapshot, Long seed, int width, int height,
                          long costMicros, Map<String, Object> raw) {}
```

`modelSnapshot` 和 `seed` 必须回传 —— 这两个字段是后续"可复现"的基础。

---

## 三、异步编排：图像任务的状态机

### 3.1 为什么必须异步

| 环节 | 耗时 |
|---|---|
| 输入审核（文本） | 100~300ms |
| 排队等待（供应商限流） | 0~10s |
| 模型推理 | 5~60s |
| 输出审核（视觉） | 500ms~2s |
| 存储 + CDN 预热 | 200~800ms |

总计 6~70s。任何网关的默认超时（Nginx 60s、Spring MVC 的 `AsyncRequestTimeout`、负载均衡 30s）都会被击穿。所以要拆成：

```
POST /api/images           → 202 + taskId        （立即返回）
GET  /api/images/{taskId}  → 200 + status/url    （前端轮询）
GET  /api/images/{taskId}/events → SSE 推送进度  （可选）
POST /api/webhooks/image   → 供应商回调          （若支持）
```

### 3.2 任务表设计

```sql
CREATE TABLE image_task (
  id            BIGSERIAL PRIMARY KEY,
  task_id       UUID        NOT NULL UNIQUE,
  tenant_id     BIGINT      NOT NULL,
  idem_key      VARCHAR(128) NOT NULL,          -- 幂等键：租户+业务单号+prompt 指纹
  status        VARCHAR(16) NOT NULL,           -- PENDING/RUNNING/SUCCEEDED/FAILED/CANCELED
  provider      VARCHAR(32) NOT NULL,
  model         VARCHAR(64) NOT NULL,
  request_json  JSONB       NOT NULL,
  result_url    TEXT,
  error_code    VARCHAR(64),
  error_msg     TEXT,
  attempts      INT         NOT NULL DEFAULT 0,
  cost_micros   BIGINT      NOT NULL DEFAULT 0,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, idem_key)
);
CREATE INDEX idx_image_task_status ON image_task (status, updated_at);
```

两个关键设计：

- **`(tenant_id, idem_key)` 唯一索引**：前端重复点击、网关重试、消息重复投递都只会产生一条任务；
- **`status` + `updated_at` 索引**：用于扫"卡在 RUNNING 超过 5 分钟"的僵尸任务。

### 3.3 状态机

```
PENDING ──claim──> RUNNING ──ok──> SUCCEEDED
   │                  │
   │                  ├──retryable──> PENDING (attempts++)
   │                  └──fatal──────> FAILED
   └──cancel────────> CANCELED
```

**`RUNNING` 必须有租约（lease）**，否则 worker 崩溃后任务永远卡住：

```sql
UPDATE image_task
SET status = 'RUNNING',
    updated_at = now(),
    attempts = attempts + 1
WHERE task_id = ?
  AND status = 'PENDING'
  AND attempts < 3
RETURNING *;
```

配合定时清扫：

```sql
UPDATE image_task
SET status = 'PENDING'
WHERE status = 'RUNNING'
  AND updated_at < now() - interval '5 minutes'
  AND attempts < 3;
```

### 3.4 虚拟线程 worker

```java
@Component
@RequiredArgsConstructor
public class ImageTaskWorker {

    private final ImageTaskRepository repo;
    private final ImageProviderRouter router;
    private final ImageStorage storage;
    private final Semaphore permits = new Semaphore(16);   // 全局并发上限

    @Scheduled(fixedDelay = 200)
    public void poll() {
        List<ImageTask> batch = repo.claimBatch(8);        // SELECT ... FOR UPDATE SKIP LOCKED
        for (ImageTask task : batch) {
            Thread.startVirtualThread(() -> runOne(task));
        }
    }

    private void runOne(ImageTask task) {
        try {
            permits.acquire();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }
        try {
            ImageProvider provider = router.route(task.getProvider());
            long start = System.nanoTime();
            ImageResult r = provider.generate(task.toRequest(), Duration.ofSeconds(90));
            String url = storage.put(r.bytes(), r.mimeType(), task.getTaskId());
            repo.markSucceeded(task.getTaskId(), url, r.costMicros(),
                               (System.nanoTime() - start) / 1_000_000);
        } catch (RetryableProviderException e) {
            repo.markRetry(task.getTaskId(), e.getCode(), e.getMessage());
        } catch (Exception e) {
            repo.markFailed(task.getTaskId(), "INTERNAL", e.getMessage());
        } finally {
            permits.release();
        }
    }
}
```

三个要点：

1. **`SKIP LOCKED` 取任务**，多实例部署不会重复消费（PG 9.5+/MySQL 8.0+ 都支持）；
2. **虚拟线程 + 全局信号量**：图像是重 IO（等 30s），虚拟线程几乎零成本；但供应商有 RPM 限制，必须用信号量兜住；
3. **`permits` 是进程内的**，多实例时真实并发 = 实例数 × 16，所以要按"实例数 × 单实例并发 ≤ 供应商配额"来配。

### 3.5 `SKIP LOCKED` 取任务

```sql
UPDATE image_task t
SET status = 'RUNNING', updated_at = now(), attempts = attempts + 1
WHERE t.id IN (
  SELECT id FROM image_task
  WHERE status = 'PENDING' AND attempts < 3
  ORDER BY created_at
  LIMIT 8
  FOR UPDATE SKIP LOCKED
)
RETURNING t.*;
```

---

## 四、可复现性：prompt manifest

### 4.1 为什么必须记录 manifest

设计团队说"上周那版风格更好，重新出一批"，如果你只存了 prompt 文本，**无法复现**：

- 模型可能已经静默升级（`gpt-image-1` 的 minor 版本变化）；
- 采样器、步数、CFG、seed 不同，结果天差地别；
- 同一 prompt 在 SD 1.5 和 SDXL 上完全是两种风格。

所以每次生成都要落一份 manifest：

```json
{
  "prompt": "a cozy reading corner, warm light, film grain",
  "negativePrompt": "text, watermark, deformed hands",
  "provider": "comfyui",
  "model": "sdxl-base-1.0",
  "modelSha256": "31e35c80fc4829d14f90153f4c74cd59c90b779f6afe05a74cd6120b893f7e5b",
  "sampler": "dpmpp_2m",
  "scheduler": "karras",
  "steps": 30,
  "cfg": 7.0,
  "seed": 1234567890,
  "width": 1024,
  "height": 1024,
  "lora": [{"name": "film-grain-v2", "weight": 0.6}],
  "workflowVersion": "wf-2026-11-3",
  "createdAt": "2026-12-07T08:15:00+08:00"
}
```

`modelSha256` 是**自建模型的关键**：模型文件被替换过，光看名字发现不了，hash 才能证明"确实是同一个模型"。

### 4.2 回归测试

有了 manifest，就能做"同输入比输出"的回归：

```java
@Test
void regression_batch_2026_12_01() {
    List<Manifest> cases = loadManifests("regression/2026-12-01/*.json");
    for (Manifest m : cases) {
        ImageResult r = provider.generate(m.toRequest(), Duration.ofSeconds(120));
        double ssim = ImageMetrics.ssim(r.bytes(), loadExpected(m.id()));
        assertThat(ssim).as("case %s", m.id()).isGreaterThan(0.92);
    }
}
```

SSIM（结构相似度）> 0.92 通常意味着"视觉上一致"。注意**不要用字节级比较**：即使 seed 相同，GPU 非确定性算子（cuDNN 的 atomic add）也会导致像素级差异。

---

## 五、成本控制

### 5.1 成本模型

```
单张成本 = 基础价 × 质量系数 × 尺寸系数 + 重试摊薄 + 审核成本 + 存储成本
```

以某供应商为例：

| 尺寸 | 质量 | 单价（相对） |
|---|---|---|
| 1024×1024 | low | 1.0 |
| 1024×1024 | high | 4.0 |
| 1536×1024 | high | 6.0 |
| 512×512 | low | 0.4 |

**尺寸是平方关系**：1536×1024 的像素数是 1024² 的 1.5 倍，但价格可能是 1.5~2 倍。所以业务上要问一句："真的需要 1536 宽吗？还是前端 CSS 放大就行？"

### 5.2 五个降本手段

| 手段 | 效果 | 代价 |
|---|---|---|
| 先生成低质量预览，用户确认后再出高清 | 省 50%~70% | 两次调用，延迟翻倍 |
| 尺寸按实际展示位裁剪（列表 512，详情 1024） | 省 30%~50% | 需要两套图 |
| 结果缓存（prompt + 参数指纹） | 命中即 0 成本 | 命中率取决于场景 |
| 批量任务走异步低价通道（如有 Batch 折扣） | 省 30%~50% | 延迟小时级 |
| 自建 SD（固定成本） | 量大时边际成本极低 | 运维 + GPU 成本 |

### 5.3 缓存键设计

```java
public String cacheKey(ImageRequest req) {
    String canonical = String.join("|",
        normalize(req.prompt()),                    // 去空白、统一小写？
        nullSafe(req.negativePrompt()),
        req.width() + "x" + req.height(),
        String.valueOf(req.seed()),
        modelSnapshot);                             // 必须带模型快照！
    return DigestUtils.sha256Hex(canonical);
}
```

**最常见的 bug 是缓存键没带模型版本**：换了模型之后，用户拿到的还是旧图。这和"Embedding 换模型必须重建索引"是同一类错误。

### 5.4 摊销监控

```java
// 每张图的实际成本（含重试）
double costPerDelivered = totalCostMicros / (double) succeededCount;
// 重试放大率
double retryAmplification = (double) totalAttempts / succeededCount;
```

`retryAmplification > 1.3` 就说明供应商不稳定或你的请求参数有问题（比如尺寸不被支持），要先修根因再谈降本。

---

## 六、内容安全：三层防线

### 6.1 三层结构

| 层 | 检查对象 | 手段 | 失败策略 |
|---|---|---|---|
| L1 输入 | prompt / 参考图 | 关键词 + 分类模型 | 拒绝（fail-closed） |
| L2 供应商 | 请求 | 平台内置 moderation | 依赖供应商返回 |
| L3 输出 | 生成图 | 视觉审核模型（NSFW/暴力/人脸） | 拦截 + 不落库 |

**L1 必须 fail-closed**：审核服务挂了就拒绝生成，而不是放行。图像是公开可见内容，一次事故的代价远高于可用性损失。

### 6.2 输出审核的工程细节

```java
public ModerationVerdict review(byte[] image) {
    // 1. 尺寸/格式校验（防止伪装成图片的可执行文件）
    if (!ImageIO.getImageReaders(new ByteArrayInputStream(image)).hasNext()) {
        return ModerationVerdict.reject("INVALID_IMAGE");
    }
    // 2. NSFW / 暴力分类
    double nsfw = nsfwModel.score(image);
    if (nsfw > 0.85) return ModerationVerdict.reject("NSFW");
    if (nsfw > 0.6)  return ModerationVerdict.hold("NSFW_REVIEW");   // 人工复核
    // 3. 人脸检测（涉及真人需额外授权链路）
    if (faceDetector.hasRealFace(image)) {
        return ModerationVerdict.hold("PORTRAIT_CONSENT");
    }
    return ModerationVerdict.pass();
}
```

### 6.3 水印与元数据

- **可见水印**：业务要求时叠加在右下角，注意不要遮挡主体；
- **不可见水印 / C2PA**：记录"AI 生成"来源信息，部分平台（如某些内容社区）已强制要求；
- **EXIF 清理**：自建 SD 生成的图可能带工作流元数据（ComfyUI 会把整个 prompt 写进 PNG 的 tEXt chunk），**对外发布前必须剥离**，否则等于泄露 prompt 和内部工作流。

这条很容易被忽略：

```java
// ComfyUI 输出的 PNG 里常有 "prompt" / "workflow" 两个 tEXt chunk
ImageMetadata.stripTextChunks(imageBytes);   // 重新编码时不带 tEXt
```

---

## 七、Java 调用示例

### 7.1 OpenAI Images（同步）

```java
@RequiredArgsConstructor
public class OpenAiImageProvider implements ImageProvider {

    private final RestClient restClient;   // baseUrl = https://api.openai.com

    @Override
    public ImageResult generate(ImageRequest req, Duration timeout) {
        Map<String, Object> body = Map.of(
            "model", "gpt-image-1",
            "prompt", req.prompt(),
            "size", req.width() + "x" + req.height(),
            "quality", "medium",
            "n", 1,
            "response_format", "b64_json"     // 避免 URL 1 小时过期
        );

        OpenAiImageResponse resp = restClient.post()
            .uri("/v1/images/generations")
            .contentType(MediaType.APPLICATION_JSON)
            .body(body)
            .retrieve()
            .body(OpenAiImageResponse.class);

        byte[] bytes = Base64.getDecoder().decode(resp.data().get(0).b64Json());
        return new ImageResult(bytes, "image/png", "openai", "gpt-image-1",
                               null, req.width(), req.height(), estimateCost(req), Map.of());
    }
}
```

**两个细节**：

- `response_format=b64_json`：默认返回的 URL 有效期只有 1 小时，如果你的存储链路有延迟（审核、异步后处理），URL 可能已过期；
- `b64_json` 的响应体是 base64，1MB 的图会变成 1.37MB 的字符串，**注意 `RestClient` 的 maxInMemorySize**，默认可能只有 256KB，会抛 `DataBufferLimitException`。

```java
@Bean
RestClient restClient() {
    return RestClient.builder()
        .baseUrl("https://api.openai.com")
        .requestFactory(new JdkClientHttpRequestFactory(
            HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(10)).build()))
        .build();
}
```

### 7.2 ComfyUI（异步轮询）

```java
public ImageResult generateOnComfy(ComfyWorkflow wf, Duration timeout) throws Exception {
    // 1. 提交：POST /prompt，body 是节点图 JSON（把 prompt/seed/steps 注入对应节点）
    Map<String, Object> payload = Map.of("prompt", wf.toApiJson(), "client_id", clientId);
    PromptResp submitted = restClient.post().uri("/prompt")
        .body(payload).retrieve().body(PromptResp.class);

    String promptId = submitted.promptId();
    Instant deadline = Instant.now().plus(timeout);
    long backoff = 200;

    // 2. 轮询 /history/{prompt_id}
    while (Instant.now().isBefore(deadline)) {
        Thread.sleep(backoff);
        backoff = Math.min(backoff * 2, 2000);           // 指数退避，避免打爆 ComfyUI
        HistoryResp h = restClient.get().uri("/history/{id}", promptId)
            .retrieve().body(HistoryResp.class);
        if (h != null && h.hasOutput()) {
            // 3. 从 /view?filename=... 下载
            byte[] bytes = restClient.get()
                .uri("/view?filename={f}&subfolder={s}&type=output",
                     h.filename(), h.subfolder())
                .retrieve().body(byte[].class);
            long seed = wf.seedUsed(promptId);
            return new ImageResult(bytes, "image/png", "comfyui",
                                   wf.modelName(), seed, wf.width(), wf.height(), 0, Map.of());
        }
    }
    throw new RetryableProviderException("COMFY_TIMEOUT", "comfyui timeout after " + timeout);
}
```

**ComfyUI 的两个坑**：

1. `/prompt` 返回 200 只代表"入队成功"，不代表"开始执行"。集群排队时可能等几分钟；
2. `seed` 如果传 `-1`（随机），ComfyUI 会自己选一个并写进 history，必须从 history 里读回来，否则 manifest 记的是 `-1`，无法复现。

更好的方式是**订阅 WebSocket**（`ws://host/ws?clientId=...`）接收 `executing` / `executed` 事件，比轮询省资源、延迟更低。

---

## 八、生产踩坑清单

| # | 坑 | 现象 | 修法 |
|---|---|---|---|
| 1 | `b64_json` 响应超限 | `DataBufferLimitException` | 调大 `maxInMemorySize` 或改用 URL 直传 |
| 2 | 同步接口被网关 60s 掐断 | 前端 504，后端还在跑 | 改异步 + 202 |
| 3 | 重复点击生成 3 张 | 多扣费 | 幂等键 + 唯一索引 |
| 4 | worker 崩溃任务卡 RUNNING | 任务永久不完成 | 租约 + 定时清扫 |
| 5 | 缓存键不带模型版本 | 换模型后仍返回旧图 | 键里带 `modelSnapshot` |
| 6 | 生成图带 ComfyUI 工作流元数据 | 对外泄露 prompt | 发布前剥离 tEXt |
| 7 | 中文文字渲染错乱 | 海报文字糊成一团 | 图只做底图，文字后期排版 |
| 8 | 429 未区分限流类型 | 无脑重试打满配额 | 按 `Retry-After` + 指数退避 |
| 9 | 图片体积过大 | CDN 成本高、首屏慢 | 转 webp + 按展示位裁剪 |
| 10 | 审核只做输入 | 输出违规图上线 | 输入 + 输出双层，输出 fail-closed |
| 11 | 多实例并发 × 单实例信号量 > 配额 | 供应商侧限流 | 用分布式令牌桶（Redis） |
| 12 | seed 用 `-1` 未回读 | 无法复现 | 从 history/响应回填真实 seed |

---

## 九、面试追问

**Q1：图像生成为什么要用异步任务，不能像 chat 一样同步返回？**

延迟量级不同：chat 首 token 1~2s、整段 5~20s，可以用 SSE 流式；图像是"整张生成完才有结果"，30~60s 的同步请求会击穿越游、网关、LB 的各层超时，且用户无法中途取消。异步 + 轮询（或 SSE 推送进度）是唯一稳妥的形态。

**Q2：如何保证同一个请求不重复扣费？**

两层：接口层用 `(tenantId, idemKey)` 唯一索引挡住重复提交，`idemKey` 由业务单号 + prompt 指纹组成；worker 层用 `UPDATE ... WHERE status='PENDING' RETURNING` 原子领取，保证同一任务只被一个 worker 执行。重试时复用同一个任务记录，只增加 `attempts`。

**Q3：图像生成的"可复现"要记录哪些信息？**

prompt、negative prompt、模型名 + **模型文件 hash**、sampler、scheduler、steps、CFG、尺寸、seed、LoRA 列表及权重、工作流版本。少了任何一项都可能复现不出来。OpenAI 这类不暴露 seed 的接口无法真正复现，需要业务上接受"风格相似但不一致"。

**Q4：为什么不能用字节比较做图像回归？**

GPU 推理存在非确定性：cuDNN 的某些算子（atomic add、卷积算法选择）在不同批次/不同显卡上结果有微小差异，即使 seed 相同，像素也会有 ±1~2 的偏差。正确做法是用 SSIM / LPIPS 这类感知指标，阈值取 0.92 左右。

**Q5：输入审核为什么要 fail-closed？**

图像是公开可见内容，一次违规事故（涉黄、涉政、侵权）的合规代价远高于"生成服务短暂不可用"。所以审核服务超时或异常时应拒绝生成，而不是放行。工程上给审核设一个短超时（300ms）+ 本地关键词兜底，避免审核成为可用性瓶颈。

**Q6：成本怎么算才准？**

不能只看"单价 × 张数"。要算 `总成本 / 成功交付数`，把重试、审核、存储、CDN、人工复核都摊进去。监控 `retryAmplification`（总调用/成功数），超过 1.3 说明有系统性问题。

---

## 十、小结

| 环节 | 关键决策 |
|---|---|
| 协议 | 统一 `ImageRequest`/`ImageResult`，保留 `seed` + `modelSnapshot` |
| 编排 | 异步任务表 + 幂等键 + 租约 + 虚拟线程 worker + 信号量 |
| 复现 | manifest 全字段 + 模型 hash + SSIM 回归 |
| 成本 | 预览/高清两段式 + 缓存键带模型版本 + 摊销监控 |
| 安全 | 输入输出双层审核 + 剥离元数据 + 水印 |
| Java 实现 | `RestClient` 注意响应体上限；ComfyUI 优先 WebSocket 而非轮询 |

图像生成在 Java 侧的难点从来不是"调通 API"，而是**把它做成一个可靠、可复现、可计费、可审计的业务能力**。文本链路踩过的坑（超时、幂等、重试、成本、审核），图像链路一个都不会少，而且每个都更贵 —— 一次重复扣费可能就是几十块，一次违规输出可能就是一次事故。
