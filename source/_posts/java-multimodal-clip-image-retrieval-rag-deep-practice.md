---
title: 【Java AI】以图搜图与多模态检索深度实战：CLIP 双塔、ONNX Runtime 与混合召回
date: 2026-12-19 08:00:00
tags:
  - Java
  - AI
  - 多模态
  - CLIP
  - 向量检索
  - ONNX Runtime
  - RAG
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】以图搜图与多模态检索深度实战

## 前言：图片理解 ≠ 图片检索

前面写过一篇多模态落地：把图片交给 VLM，让模型"看懂"票据、截图、商品图，输出文字。那条路是**生成式理解**：一张图进来，一段文字出去。

但业务里还有另一类需求：

- 用户上传一张商品图，要找出"同款/相似款"；
- 用户输入"白色蕾丝长袖连衣裙"，要直接搜出商品图；
- 图库里 500 万张图，给一张局部截图，要找到原图所在的商品。

这类需求的核心不是"生成描述"，而是**在向量空间里做相似度检索**。用 VLM 逐张生成描述再走文本检索，成本高、延迟高，而且描述会丢细节；更合适的方案是 **CLIP 这类双塔模型**：图片和文本各自编码到同一个向量空间，用余弦相似度直接比。

这篇就用 Java 技术栈把这条链路落地：CLIP 怎么工作、ONNX Runtime 怎么在 JVM 里跑图文双编码器、向量库怎么设计、召回和重排怎么分工、以及一堆生产上会踩的坑。

> 边界说明：VLM 图片理解、TTS、语音转写见多模态落地那篇；通用 RAG 的切分/混合检索/重排见 RAG 系列；Embedding 模型升级的双索引迁移见 Embedding 迁移那篇。本篇聚焦**图像向量检索**这一条线。

---

## 一、CLIP 是什么：对比学习训练出来的"图文对齐空间"

CLIP（Contrastive Language-Image Pre-training）的结构非常朴素：

```text
文本 ──► Text Encoder ──► 文本向量 (如 512 维)
图片 ──► Image Encoder ─► 图片向量 (如 512 维)
```

训练时，一个 batch 里有 N 个"图片-文本"配对。模型要让**配对的图文向量相似度高**，让**不配对的图文向量相似度低**（对比学习 / InfoNCE 损失）。训练完，两个编码器共享同一个向量空间，于是可以：

- 文本向量 × 图片向量 → 判断这张图是否符合这句话；
- 图片向量 × 图片向量 → 找相似图片；
- 文本向量 × 文本向量 → 文本语义检索（但通常不如专门的文本 embedding 模型）。

### 和 VLM 的区别

| 维度 | CLIP 双塔 | VLM（多模态大模型） |
|---|---|---|
| 输出 | 一个向量 | 一段文本/结构化结果 |
| 速度 | 毫秒级（CPU 也能跑） | 秒级，通常要 GPU |
| 成本 | 低，可批量离线算 | 高，按 token 计费 |
| 细粒度理解 | 弱（数不清数量、读不了小字） | 强（能读 OCR、能推理） |
| 适合 | 召回、去重、相似推荐 | 理解、问答、校验、重排 |

生产上常见的组合是：**CLIP 做召回，OCR/VLM 做重排或校验**。不要指望 CLIP 单独解决"图里有多少个苹果"或者"这张发票的金额是多少"。

---

## 二、输入处理：CLIP 对预处理极其敏感

CLIP 的图片和文本编码器都有固定的输入约定，错一个细节，向量就会偏。

### 1. 图片：224×224、RGB、特定均值方差

以 ViT-B/32 为例：

```text
1. 等比缩放，短边到 224
2. 中心裁剪 224×224
3. 像素值 / 255，再按 CLIP 的 mean/std 归一化
   mean = (0.48145466, 0.4578275, 0.40821073)
   std  = (0.26862954, 0.26130258, 0.27577711)
4. 输出 CHW 排列，shape = [1, 3, 224, 224]
```

注意：

- **RGB，不是 BGR**。Java 的 `BufferedImage` 默认是 RGB，但如果中间用了 OpenCV，要确认通道顺序；
- **缩放策略是"短边缩放 + 中心裁剪"**，不是直接拉伸到 224×224。拉伸会改变长宽比，向量明显变差；
- 均值方差是 CLIP 特有的，不是 ImageNet 的 `(0.485, 0.456, 0.406)`。用错会让相似度整体偏移；
- 透明通道（PNG）要合成到白底或黑底，不能直接丢掉 alpha 当 RGB 用。

### 2. 文本：77 个 token 的上限

CLIP 的文本编码器使用 BPE tokenizer，**上下文长度 77**（包含起始/结束特殊 token）。这意味着：

- 超过 77 个 token 的描述会被截断，后半段完全不参与编码；
- 中文原生 CLIP 效果差（原始 CLIP 主要在英文图文对上训练），中文场景要用 **Chinese-CLIP**、多语言 OpenCLIP 或其他图文对齐模型；
- 长描述建议先摘要/抽取关键词，或者切成多个短 query 分别检索再融合。

另外，CLIP 的文本向量通常取 **EOS token 的最终隐藏状态**（不是对所有 token 做 mean pooling）。很多 ONNX 导出已经把 pooling 做进模型，输出 `text_embeds`；如果导出只给 `last_hidden_state`，要按 EOS 位置取，别默认 mean pooling。

---

## 三、Java 落地：ONNX Runtime + HuggingFace Tokenizer

### 1. 依赖与模型

需要三样东西：

- CLIP 的 ONNX 模型：通常导出为两个文件（`image_encoder.onnx`、`text_encoder.onnx`），或者一个带两个子图的大模型；
- `tokenizer.json`（HuggingFace fast tokenizer 格式）；
- ONNX Runtime Java 和 HuggingFace Tokenizers 的 Java 包。

```xml
<!-- 版本以仓库最新稳定版为准 -->
<dependency>
    <groupId>com.microsoft.onnxruntime</groupId>
    <artifactId>onnxruntime</artifactId>
</dependency>
<dependency>
    <groupId>ai.djl.huggingface</groupId>
    <artifactId>tokenizers</artifactId>
</dependency>
```

### 2. 文本编码器

```java
import ai.djl.huggingface.tokenizers.Encoding;
import ai.djl.huggingface.tokenizers.HuggingFaceTokenizer;
import ai.onnxruntime.OnnxTensor;
import ai.onnxruntime.OrtEnvironment;
import ai.onnxruntime.OrtSession;

import java.nio.file.Path;
import java.util.HashMap;
import java.util.Map;

public class ClipTextEncoder implements AutoCloseable {
    private static final int MAX_LEN = 77;
    private static final long PAD_ID = 0L; // 必须与导出模型的 tokenizer_config 一致

    private final OrtEnvironment env = OrtEnvironment.getEnvironment();
    private final OrtSession session;
    private final HuggingFaceTokenizer tokenizer;

    public ClipTextEncoder(Path modelPath, Path tokenizerPath) throws Exception {
        this.session = env.createSession(modelPath.toString(),
                new OrtSession.SessionOptions());
        this.tokenizer = HuggingFaceTokenizer.newInstance(tokenizerPath);
    }

    public float[] encode(String text) throws Exception {
        Encoding enc = tokenizer.encode(text);
        long[] src = enc.getIds();
        long[] srcMask = enc.getAttentionMask();

        long[] ids = new long[MAX_LEN];
        long[] mask = new long[MAX_LEN];
        int n = Math.min(src.length, MAX_LEN);
        System.arraycopy(src, 0, ids, 0, n);
        System.arraycopy(srcMask, 0, mask, 0, n);
        // 超出 77 时更稳妥的做法是保留 SOT、截断中间、把 EOS 放到最后
        for (int i = n; i < MAX_LEN; i++) {
            ids[i] = PAD_ID;
            mask[i] = 0L;
        }

        Map<String, OnnxTensor> feed = new HashMap<>();
        feed.put("input_ids", OnnxTensor.createTensor(env, new long[][]{ids}));
        if (session.getInputNames().contains("attention_mask")) {
            feed.put("attention_mask", OnnxTensor.createTensor(env, new long[][]{mask}));
        }

        try (OrtSession.Result result = session.run(feed)) {
            float[][] emb = (float[][]) result.get("text_embeds").get().getValue();
            return l2Normalize(emb[0]);
        }
    }

    private static float[] l2Normalize(float[] v) {
        double sum = 0;
        for (float x : v) sum += (double) x * x;
        float norm = (float) Math.sqrt(sum);
        if (norm == 0) return v;
        float[] out = new float[v.length];
        for (int i = 0; i < v.length; i++) out[i] = v[i] / norm;
        return out;
    }

    @Override
    public void close() throws Exception {
        session.close();
    }
}
```

几个细节：

- `session.getInputNames()` 因导出方式而异：有的模型只收 `input_ids`，有的要求 `attention_mask`，老导出可能叫 `text`。**以模型签名为准**，不要照抄博客；
- 输出名同理：优先用 `text_embeds` / `text_features`；如果只有 `last_hidden_state`，要取 EOS 位置的向量；
- `PAD_ID` 必须和导出时一致。CLIP 常见是 0 或 EOS id，填错会让 padding 部分变成有效 token，向量直接歪掉；
- 文本编码器通常比图片编码器轻，CPU 上也能跑，但高 QPS 下仍要复用 `OrtSession`，不要每次请求新建。

### 3. 图片编码器

```java
import javax.imageio.ImageIO;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.Map;

public class ClipImageEncoder implements AutoCloseable {
    private static final int SIZE = 224;
    private static final float[] MEAN = {0.48145466f, 0.4578275f, 0.40821073f};
    private static final float[] STD  = {0.26862954f, 0.26130258f, 0.27577711f};

    private final OrtEnvironment env = OrtEnvironment.getEnvironment();
    private final OrtSession session;

    public ClipImageEncoder(Path modelPath) throws Exception {
        this.session = env.createSession(modelPath.toString(),
                new OrtSession.SessionOptions());
    }

    public float[] encode(File imageFile) throws Exception {
        BufferedImage src = ImageIO.read(imageFile);
        if (src == null) throw new IllegalArgumentException("unsupported image: " + imageFile);
        float[][][][] pixelValues = preprocess(src);

        try (OnnxTensor input = OnnxTensor.createTensor(env, pixelValues);
             OrtSession.Result result = session.run(Map.of("pixel_values", input))) {
            float[][] emb = (float[][]) result.get("image_embeds").get().getValue();
            return l2Normalize(emb[0]);
        }
    }

    private static float[][][][] preprocess(BufferedImage src) {
        // 1. 短边缩放到 224（保持长宽比）
        double scale = (double) SIZE / Math.min(src.getWidth(), src.getHeight());
        int w = (int) Math.round(src.getWidth() * scale);
        int h = (int) Math.round(src.getHeight() * scale);
        BufferedImage resized = new BufferedImage(w, h, BufferedImage.TYPE_INT_RGB);
        Graphics2D g = resized.createGraphics();
        g.setRenderingHint(RenderingHints.KEY_INTERPOLATION,
                RenderingHints.VALUE_INTERPOLATION_BILINEAR);
        g.drawImage(src, 0, 0, w, h, null);
        g.dispose();

        // 2. 中心裁剪 224×224
        int x = (w - SIZE) / 2, y = (h - SIZE) / 2;
        BufferedImage crop = resized.getSubimage(x, y, SIZE, SIZE);

        // 3. 归一化并按 CHW 填充
        float[][][][] out = new float[1][3][SIZE][SIZE];
        for (int yy = 0; yy < SIZE; yy++) {
            for (int xx = 0; xx < SIZE; xx++) {
                int rgb = crop.getRGB(xx, yy);
                float r = ((rgb >> 16) & 0xFF) / 255f;
                float gg = ((rgb >> 8) & 0xFF) / 255f;
                float b = (rgb & 0xFF) / 255f;
                out[0][0][yy][xx] = (r - MEAN[0]) / STD[0];
                out[0][1][yy][xx] = (gg - MEAN[1]) / STD[1];
                out[0][2][yy][xx] = (b - MEAN[2]) / STD[2];
            }
        }
        return out;
    }

    private static float[] l2Normalize(float[] v) {
        double sum = 0;
        for (float x : v) sum += (double) x * x;
        float norm = (float) Math.sqrt(sum);
        if (norm == 0) return v;
        float[] out = new float[v.length];
        for (int i = 0; i < v.length; i++) out[i] = v[i] / norm;
        return out;
    }

    @Override
    public void close() throws Exception { session.close(); }
}
```

注意 `ImageIO.read` **不处理 EXIF 方向**。手机拍的照片经常带 orientation 标记，直接读出来可能是横的/倒的，预处理就会裁错。生产上要在读取后按 EXIF 旋转（可用 metadata-extractor 之类的库），或者让上传端先纠正。

### 4. 会话线程与内存

- `OrtSession` 是线程安全的，可以多线程并发 `run`；
- 但不要每次请求都 `createSession`：一个 session 会加载模型、分配内存、可能创建线程池，代价很大；
- 用 `SessionOptions` 控制 `setIntraOpNumThreads` / `setInterOpNumThreads`，避免多个 session 各开一堆线程把 CPU 打满；
- 批量推理可以显著提高 GPU/CPU 利用率，图片多时按 batch 编码（注意显存/内存上限）。

---

## 四、向量库设计：别只存一个向量

### 1. 最小表结构

以 pgvector 为例：

```sql
CREATE TABLE image_vec (
    id           BIGSERIAL PRIMARY KEY,
    tenant_id    TEXT        NOT NULL,
    image_id     BIGINT      NOT NULL,
    model        TEXT        NOT NULL,          -- 模型/版本，例如 clip-vit-b32-v1
    embedding    vector(512) NOT NULL,
    ocr_text     TEXT,
    caption      TEXT,
    width        INT,
    height       INT,
    created_at   TIMESTAMPTZ DEFAULT now(),
    UNIQUE (tenant_id, image_id, model)
);

CREATE INDEX ON image_vec USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON image_vec (tenant_id, model);
```

关键字段：

- `model`：**必须存**。换模型后旧向量和新向量不在一个空间，混在一起检索会得到荒谬的结果；
- `tenant_id`：多租户必须隔离，查询时强制带；
- `ocr_text` / `caption`：给混合召回和重排用；
- 唯一键包含 `model`，方便双写新模型向量、灰度切换。

### 2. 查询：文本搜图

```sql
SELECT image_id, 1 - (embedding <=> ?::vector) AS score
FROM image_vec
WHERE tenant_id = ?
  AND model = 'clip-vit-b32-v1'
ORDER BY embedding <=> ?::vector
LIMIT 50;
```

`<=>` 是余弦距离，`1 - 距离` 是余弦相似度。向量已经 L2 归一化时，余弦相似度等于点积，但很多向量库的 SQL 仍然按距离运算符写，别混。

### 3. 过滤和召回

- **先过滤再 ANN** 还是 **先 ANN 再过滤**，结果完全不同。租户/模型这种高选择性过滤，最好用支持"过滤下推"的索引（pgvector 的 `WHERE` + 索引，或 Milvus/Qdrant 的 filter 参数），否则先取 topK 再过滤会把好结果滤光；
- 图片多租户、多模型版本时，按 `tenant_id` 分区或分 collection，比在一个大索引里硬过滤更稳；
- 索引参数（HNSW 的 `M`、`ef_construction`、`ef_search`）要结合召回率和延迟实测，不要照抄默认值。

---

## 五、召回策略：文本搜图、图搜图、局部搜图

### 1. 三种查询

| 查询 | 查询向量 | 适用 |
|---|---|---|
| 文本搜图 | 文本编码器 | 用户输入描述、标签、风格词 |
| 图搜图 | 图片编码器（整图） | 上传同款、相似图去重 |
| 局部搜图 | 图片编码器（裁剪区域） | 截图找原图、局部找相似 |

局部搜图要注意：裁剪区域太小、或者裁剪包含了背景/水印，CLIP 的全局语义会被稀释。可以裁剪多个候选区域，每个区域编码一次，取最高分或投票。

### 2. 混合召回

CLIP 擅长"整体语义相似"，但不擅长精确文字、颜色、品牌、款号。生产上通常融合多路召回：

```text
文本 query
  ├─ CLIP 文本向量 → 图片向量 ANN（语义相似）
  ├─ OCR 文本检索（图里有没有这行字）
  ├─ caption 文本检索（离线生成的描述）
  └─ 元数据过滤（类目、品牌、颜色）
        ↓
      RRF / 加权融合
        ↓
      Top 50 候选 → VLM/Cross-Encoder 重排
```

融合方式：

- **RRF（Reciprocal Rank Fusion）**：只依赖排名，最适合不同分数量纲不可比的场景：
  `score = Σ 1 / (k + rank_i)`，常用 `k = 60`；
- 加权线性融合：需要把每一路的分数归一化（min-max 或 z-score），而且权重要在验证集上调；
- 元数据过滤不要和向量分数混在一个公式里，先做硬过滤，再做融合。

### 3. 重排

CLIP 的向量召回是"粗召回"。Top 50 之后可以：

- 用 OCR 文本做关键词匹配；
- 用 VLM 对候选图生成 caption 或回答"这张图是否符合 query"；
- 用图文 Cross-Encoder（如果有多模态 reranker）打分。

重排的收益通常比继续调 ANN 参数大，但成本也高，所以只对 Top N 做。

---

## 六、阈值和模态鸿沟：别拿一个绝对分数卡所有场景

CLIP 的一个著名现象是 **modality gap（模态鸿沟）**：文本向量和图片向量在空间中占据不同的"锥形"区域，文本-图片的相似度分布和图片-图片、文本-文本的分布并不一样。

实践后果：

- 网上看来的"余弦相似度 > 0.3 就算匹配"不能直接用在你的模型和业务上；
- 文本搜图和图搜图要用**不同的阈值**；
- 不同模型（ViT-B/32、ViT-L/14、Chinese-CLIP）的分数分布不同，换模型必须重新校准阈值；
- 用**相对排名**（Top-K + 业务规则）通常比绝对阈值更稳；一定要阈值的话，用标注的验证集画 precision-recall 曲线，按业务可接受的误杀率选点。

一个可用的校准方法：

```text
1. 构造 N 条"query-图片"标注对（正样本 + 难负样本）
2. 计算每个 query 的 Top-1 分数、Top-10 分数
3. 画阈值-准确率/召回率曲线
4. 按业务目标选阈值；如果各租户分布差异大，按租户单独校准
```

---

## 七、评测：没有标注集，就不知道模型好不好

CLIP 检索常用的指标：

| 指标 | 含义 |
|---|---|
| Recall@K | Top-K 里有没有正确答案（召回） |
| Precision@K | Top-K 里有多少是对的（准确） |
| mAP@K | 多查询下的平均精度 |
| MRR | 第一个正确答案的排名倒数 |

Java 侧写一个简单的 Recall@K 统计：

```java
public double recallAtK(List<List<Long>> expected, List<List<Long>> retrieved, int k) {
    int hit = 0;
    for (int i = 0; i < expected.size(); i++) {
        Set<Long> topK = new HashSet<>(retrieved.get(i).subList(0, Math.min(k, retrieved.get(i).size())));
        for (Long id : expected.get(i)) {
            if (topK.contains(id)) { hit++; break; }
        }
    }
    return (double) hit / expected.size();
}
```

评测集怎么构造：

- 真实用户的 query-点击日志（最真实，但有位置偏差）；
- 人工标注的"query → 正确图片"对（成本高，但质量可控）；
- 从商品标题/类目自动构造（规模大，但噪声多）；
- 专门收集**难负样本**：相似款、同系列不同颜色、同图不同裁剪、加了水印的图。难负样本决定上线后的真实体验。

上线后还要看：

- 无结果率（用户搜了但 Top-K 分数都低于阈值）；
- 点击位置分布（Top-1 点击率、Top-3 点击率）；
- 换模型/换预处理后的 A/B 对比。

---

## 八、生产链路

```text
图片上传
  → 对象存储（原图）
  → 计算 sha256 去重
  → 异步任务：EXIF 纠正 → 预处理 → 图片编码 → 写入向量库
  → 状态置为 READY

查询
  → 鉴权 + 租户识别
  → 文本/图片编码（带缓存）
  → 向量库检索（tenant + model 过滤 + HNSW）
  → 混合召回融合
  → Top-N 重排
  → 返回图片 URL + 分数 + 高亮信息
```

几个工程点：

- **异步化**：图片编码比文本慢，必须异步，接口只返回任务状态；
- **幂等**：同一张图重复上传，用 sha256 + `(tenant, image_id, model)` 唯一键去重；
- **模型版本**：向量表带 `model`，新模型上线时双写/影子索引，评测通过再切流量；
- **删除**：图片下架/删除时同步删向量（软删 + 异步硬删），否则"以图搜图"还会搜出已下架商品；
- **限流**：图片编码是 CPU/GPU 密集，接口要按租户限流、排队、超时取消；
- **安全**：不要让用户传任意 URL 让你去 fetch（SSRF），图片要在对象存储/受控 CDN 上；限制文件大小、解码后的像素数（防 decompression bomb）、校验 content-type；
- **回退**：CLIP 无结果时降级到 OCR/关键词检索，或返回"无相似结果"，不要硬返回低分结果。

---

## 九、踩坑清单

### 坑 1：预处理不一致

离线建库和在线查询用了不同的 resize/crop、mean/std、RGB/BGR。模型没变，向量分布却变了，相似度整体漂移。**把预处理写成唯一实现，离线在线共用**，并在向量表里记录预处理版本。

### 坑 2：忘记 L2 归一化

模型输出的向量未必归一化。用点积检索时，向量模长会影响结果；用余弦距离检索时，虽然距离算子会归一化，但你自己算的"分数"可能不一致。统一在编码器出口做 L2 归一化。

### 坑 3：padding id 或 pooling 选错

CLIP 文本编码器要求特定的 pad id 和 EOS pooling。自己手写 padding 时用了 0 但模型要求 EOS，或者拿 `last_hidden_state` 做了 mean pooling，都会让文本向量质量明显下降。以模型卡和导出脚本为准。

### 坑 4：77 token 截断

长描述被截断，用户以为模型"没看懂"。要么在编码前压缩 query，要么把长描述拆成多段分别检索，再用 RRF 合并。

### 坑 5：中文用原版 CLIP

原版 CLIP 的文本编码器对中文几乎无效（训练数据以英文为主）。中文业务选 Chinese-CLIP 或多语言 OpenCLIP，并且重新校准阈值。

### 坑 6：模型版本混用

新旧模型向量在同一个索引里，ANN 会把它们当同一空间比较，结果毫无意义。查询必须带 `model` 过滤；模型升级时用双索引/影子索引，不要原地覆盖。

### 坑 7：绝对阈值照搬

不同模型、不同业务、不同 query 类型的分数分布不同。阈值必须在自己的验证集上校准，且文本搜图/图搜图分开设。

### 坑 8：EXIF 方向和透明通道

手机照片旋转 90°、PNG 带 alpha，都会让预处理裁出错误区域。读取后先纠正 EXIF，再把透明图合成到纯色背景。

### 坑 9：每请求创建 OrtSession

内存暴涨、线程数爆炸、首请求延迟高。Session 要单例/池化，线程数要设上限。

### 坑 10：召回没过滤租户

向量检索最怕"跨租户召回"。查询必须强制带 `tenant_id`，最好在索引层就物理隔离；返回结果前再校验一次归属。

---

## 十、面试常见追问

**问：为什么不用 VLM 生成图片描述，然后走文本 RAG？**

可以用，但成本和延迟都更高，而且描述是有损压缩：细节、颜色、构图、品牌信息都会丢。CLIP 直接对齐图文空间，召回快且便宜。生产上常见的是"CLIP 召回 + VLM 重排/校验"，两者互补。

**问：CLIP 的对比学习为什么能让文本和图片对齐？**

训练时一个 batch 里 N 对图文，模型最大化配对样本的相似度、最小化非配对样本的相似度（InfoNCE）。这相当于在共享空间里做"图文配对分类"，长期训练后，语义相近的图文就会靠近。

**问：余弦相似度和点积有什么区别？**

点积受向量模长影响；余弦只看向量方向。如果向量已经 L2 归一化，两者等价。向量检索里通常用余弦距离（或归一化后的内积），避免模长长的向量占便宜。

**问：图搜图和文本搜图的阈值能共用吗？**

不建议。模态鸿沟导致两个方向的分数分布不同；即使同一模型，图-图和文-图的相似度分布也不一样。分别校准，或者用相对排名。

**问：模型升级怎么不停机迁移？**

建新索引（带新 `model` 字段），离线回填新向量；双写/影子查询；用同一评测集对比新旧模型的 Recall@K；灰度切读流量；确认后下线旧索引。不要在一个索引里原位覆盖向量。

**问：CLIP 能不能读图里的文字？**

不能可靠地读。CLIP 是全局语义对齐，对细小文字、数字、计数不敏感。图内文字要走 OCR，再把 OCR 文本作为独立的召回通道或重排特征。

---

## 总结

- CLIP 是**双塔对比学习**模型，输出共享空间的图文向量，适合召回而不是细粒度理解；
- 预处理（resize/crop、mean/std、RGB、EXIF）和文本（77 token、pad id、EOS pooling）必须严格对齐模型卡；
- Java 侧用 ONNX Runtime + HuggingFace Tokenizer，`OrtSession` 复用、线程数受控；
- 向量库要存 `tenant_id`、`model`、OCR/caption 等字段，查询必须带模型版本过滤；
- 召回用 CLIP，精确文字/计数/校验用 OCR/VLM 重排；
- 阈值要按模型、方向、租户校准，别照搬网上的绝对值；
- 生产重点是异步建库、幂等、模型版本迁移、删除一致性和租户隔离。
