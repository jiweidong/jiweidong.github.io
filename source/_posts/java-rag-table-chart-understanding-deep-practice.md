---
title: 【Java AI】RAG 表格与图表理解深度实战：从被拍平的 PDF 表格到可校验的数值问答
date: 2026-12-01 08:00:00
tags:
  - Java
  - AI
  - RAG
  - 文档解析
categories:
  - AI 工程
author: 东哥
---

# 【Java AI】RAG 表格与图表理解深度实战：从被拍平的 PDF 表格到可校验的数值问答

## 前言

企业知识库里最值钱的内容，往往在表格里：财报的三张表、产品的参数对比、合同的付款节点、医疗的检验指标、设备的巡检记录。

而 RAG 最擅长处理的是"段落"。于是就有了这个经典翻车现场：

> 用户问："2025 年第三季度华东区营收是多少？"
> 系统回答："根据文档，2025 年第三季度营收为 1.2 亿元。"
> 实际表格是：华东 1.2 亿、华南 0.8 亿、华北 0.5 亿——模型把"第一行"当成了"合计"。

问题不在模型，在**摄取阶段表格结构就已经丢了**。Tika/PDFBox 抽出来的文本是一串按坐标排序的碎片，表格被拍平成 `华东 1.2 0.8 0.5 华南...` 这样的字符串，行列关系彻底消失。检索到的 chunk 本身就是错的，后面再强的模型也救不回来。

本文讲透三件事：**表格结构怎么重建、图表怎么变成可检索的文本、以及数值类问答怎么做到"可校验"**。全部用 Java 技术栈落地。

---

## 一、先明确边界：本文与你已有的摄取管线是什么关系

RAG 文档摄取通常分四层：

| 层 | 职责 | 本文是否覆盖 |
|---|---|---|
| L1 取文本 | PDFBox/Tika 抽字符 + 坐标 | 只讲表格相关部分 |
| L2 版面分析 | 判断哪块是标题/正文/表格/图 | ✅ 重点 |
| L3 结构重建 | 表格行列还原、图表语义化 | ✅ 重点 |
| L4 分块与索引 | chunk 切分、元数据、双通道 | ✅ 重点 |

也就是说，**本文不重复讲"怎么把 PDF 转文本"，而是讲"转出来之后怎么不丢结构"**。这两件事的难度差一个数量级。

---

## 二、为什么表格是 RAG 的硬骨头

三个物理层面的原因：

**1. 表格的语义在"二维位置"里，不在"字符顺序"里。**
`(x=120, y=340)` 的"1.2"到底属于"华东"还是"华南"，取决于它和哪一行 y 坐标对齐。纯文本抽取把这个信息扔掉了。

**2. 合并单元格是树，不是网格。**
"2025 年"跨 4 列，"Q1/Q2/Q3/Q4"在其下各占 1 列。拍平后变成 `2025 年 Q1 Q2 Q3 Q4`，模型会以为"2025 年"是一个独立列的值。

**3. 跨页表格。**
财务报表经常一页放不下，第二页重复表头。拍平后两段文本互不相识，检索到第二页的 chunk 完全没有列名。

**结果**：数值问答的错误率极高，而且**错得很自信**——模型会把邻近的数字硬套到问题上。

---

## 三、表格结构重建：从字符坐标到单元格矩阵

### 3.1 技术路线对比

| 路线 | 代表工具 | 优点 | 缺点 |
|---|---|---|---|
| 规则法 | PDFBox 坐标聚类 | 无模型、可解释、快 | 对无边框表格/复杂合并弱 |
| 视觉检测 | Table Transformer、PP-Structure | 能处理无边框、跨页 | 需要 Python 侧服务，延迟高 |
| 商用 API | 云厂商文档智能 | 开箱即用 | 成本、数据出境、不可调 |
| 混合 | 规则优先 + 视觉兜底 | 准确率与成本平衡 | 工程复杂度高 |

**推荐落地：规则优先，视觉兜底。** 因为 80% 的企业文档表格是有边框的，规则法足够；剩下 20% 走异步的视觉识别任务，不阻塞主链路。

### 3.2 规则法核心：行列聚类

思路很朴素：**同一行的字符 y 坐标接近，同一列的字符 x 坐标接近**。

```java
public record Cell(int row, int col, String text, float x, float y, float w, float h) {}

public final class TableGridExtractor {

    private static final float Y_TOLERANCE = 3.0f;   // 行内 y 抖动容忍（pt）
    private static final float X_GAP_RATIO = 1.5f;   // 列间距 > 1.5 倍字宽视为新列

    /** 输入：已经按阅读顺序排好、但丢了表格结构的文本片段 */
    public List<Cell> rebuild(List<TextChunk> chunks) {
        // 1) 按 y 聚类成行（y 从上到下，PDF 坐标原点在左下，注意翻转）
        List<List<TextChunk>> rows = clusterByY(chunks, Y_TOLERANCE);

        // 2) 每行内按 x 排序，再按"间距突变"切列
        List<List<List<TextChunk>>> grids = new ArrayList<>();
        for (List<TextChunk> row : rows) {
            row.sort(Comparator.comparingDouble(TextChunk::x));
            grids.add(splitByXGap(row, X_GAP_RATIO));
        }

        // 3) 以"列数最多的行"为基准列数，其余行按 x 中心就近归位
        int colCount = grids.stream().mapToInt(List::size).max().orElse(0);
        List<Cell> cells = new ArrayList<>();
        for (int r = 0; r < grids.size(); r++) {
            for (List<TextChunk> group : grids.get(r)) {
                int col = nearestColumn(group, grids, colCount);
                cells.add(new Cell(r, col, join(group), cx(group), cy(group), 0, 0));
            }
        }
        return cells;
    }

    private List<List<TextChunk>> clusterByY(List<TextChunk> chunks, float tol) {
        List<TextChunk> sorted = new ArrayList<>(chunks);
        sorted.sort(Comparator.comparingDouble(TextChunk::y));
        List<List<TextChunk>> rows = new ArrayList<>();
        for (TextChunk c : sorted) {
            if (rows.isEmpty()) {
                rows.add(new ArrayList<>(List.of(c)));
                continue;
            }
            List<TextChunk> last = rows.get(rows.size() - 1);
            double meanY = last.stream().mapToDouble(TextChunk::y).average().orElse(c.y());
            if (Math.abs(c.y() - meanY) <= tol) {
                last.add(c);
            } else {
                rows.add(new ArrayList<>(List.of(c)));
            }
        }
        return rows;
    }

    private List<List<TextChunk>> splitByXGap(List<TextChunk> row, float ratio) {
        List<List<TextChunk>> groups = new ArrayList<>();
        List<TextChunk> cur = new ArrayList<>();
        TextChunk prev = null;
        for (TextChunk c : row) {
            if (prev != null) {
                float gap = c.x() - (prev.x() + prev.width());
                float threshold = prev.height() * ratio;
                if (gap > threshold) {
                    groups.add(cur);
                    cur = new ArrayList<>();
                }
            }
            cur.add(c);
            prev = c;
        }
        if (!cur.isEmpty()) groups.add(cur);
        return groups;
    }
}
```

三个必须调的参数，直接决定准确率：

| 参数 | 作用 | 调参经验 |
|---|---|---|
| `Y_TOLERANCE` | 同一行的判定 | 取正文字号的 0.3~0.5 倍；表格字号小则调小 |
| `X_GAP_RATIO` | 列切分阈值 | 1.2 偏碎（数字被拆列），2.0 偏粗（两列合并）；按样本扫 |
| 列基准 | 列数对齐 | 用众数而不是最大值，避免某行异常多列把整体拉歪 |

### 3.3 合并单元格：不要还原成网格，要还原成"层级路径"

合并单元格的正确表示不是 `rowspan/colspan`，而是**给每个单元格附一条"表头路径"**：

```java
// 原始表格：
// | 2025 年(跨4列)        |
// | Q1  | Q2  | Q3  | Q4  |
// | 1.2 | 0.9 | 1.1 | 1.3 |

// 重建后，Q3 单元格的 headerPath = ["2025 年", "Q3"]
public record EnrichedCell(String headerPath, String value, int row, int col) {}
```

为什么这么做？因为 **LLM 需要的是"这一列叫什么"，不是"合并了几行"**。把 `2025 年 > Q3 > 1.2` 序列化成文本，模型能准确回答"2025 年 Q3 是多少"，而不需要理解 rowspan。

实现上：检测某行是否"整行只有一个跨全宽的单元格"（用 x 跨度判断），如果是，就把它压入 `headerStack`，后续行拼接表头时带上它。

### 3.4 序列化：Markdown 还是 HTML

| 格式 | token 成本 | 模型理解 | 适用 |
|---|---|---|---|
| 纯文本（空格分隔） | 最低 | 差（列对齐丢失） | 不推荐 |
| Markdown 表格 | 中 | 好（结构清晰） | 推荐，默认 |
| HTML `<table>` | 高 30~50% | 最好（rowspan 语义完整） | 复杂合并表 |
| 逐行 JSON | 高 2~3 倍 | 好，且易校验 | 数值问答 |

**默认用 Markdown，复杂表用 HTML，数值问答用逐行 JSON。** 逐行 JSON 的好处是每个数值都带列名，便于后续代码校验：

```json
{"table":"华东区季度营收","unit":"亿元","rows":[
  {"period":"2025Q3","region":"华东","revenue":1.2},
  {"period":"2025Q3","region":"华南","revenue":0.8}
]}
```

---

## 四、图表理解：让 VLM 写"图注"，而不是让模型看图

图表（折线/柱状/饼图）的处理原则是：**摄取期一次性语义化，查询期不碰图。**

原因很实际：查询时把图片传给多模态模型，成本高、延迟高、且模型对坐标轴的读数经常错（它是在"描述趋势"，不是"读数值"）。

### 摄取期流程

```java
public record ChartDigest(
    String chartType,      // bar / line / pie / scatter
    String title,
    String xAxis,          // "季度（2024Q1-2025Q4）"
    String yAxis,          // "营收（亿元）"
    String series,         // "华东, 华南, 华北"
    String keyFindings,    // "华东在 2025Q2 超过华南，差距最大 0.4 亿"
    String dataPoints      // 可选：能从图里抽出的数值表
) {}
```

调用 VLM 的 prompt 要**强制结构化 + 禁止推测**：

```text
你是图表解析器。只输出 JSON，不要解释。
1) 只描述图中可见的信息，看不到的填 null。
2) 不要估算具体数值；若图上有数据标签，原样抄录。
3) keyFindings 最多 3 条，每条必须是"哪个系列在哪个区间发生了什么"。
4) 如果这不是图表，chartType 填 "unknown"。
```

关键约束是第 2 条：**允许模型说"看不到具体数值"**。否则它会一本正经地读出"约 1.15 亿"，而这个数字根本不存在于任何地方——这是图表 RAG 最大的幻觉来源。

### 双通道检索

图表 digest 与表格 markdown 一起入库，但**用不同的 metadata 标记**：

| 字段 | 表格 | 图表 |
|---|---|---|
| `content_type` | `table` | `chart` |
| `table_id` / `chart_id` | T-001 | C-001 |
| `unit` | 亿元 | 亿元 |
| `period` | 2025Q3 | 2025Q1-2025Q4 |

检索时如果命中 `chart` 类型，回答要带限定语："根据图表趋势（非精确数值）……"，并在引用里给出图 ID。**这是产品层面的诚实，比编一个数字强。**

---

## 五、数值问答：让模型"抽取"，让代码"计算"

这是本文最重要的一节。

### 错误做法

把表格塞进 prompt，问"同比增长多少"，让模型心算。结果：数字对不上，且无法验证。

### 正确做法：三段式

```text
① 抽取：模型只负责把问题翻译成"指标 + 维度 + 期间"的结构化查询
② 计算：Java 代码在结构化数据上做算术（求和、同比、环比）
③ 表达：模型把计算结果组织成自然语言，并附引用
```

```java
public record MetricQuery(String metric, String region, String period, String op) {}

// ① 模型输出（受 JSON Schema 约束）
// {"metric":"revenue","region":"华东","period":"2025Q3","op":"value"}

// ② 代码计算：数据来自表格解析后的结构化存储，不是模型记忆
BigDecimal value = tableStore.lookup("revenue", "华东", "2025Q3");   // 1.2
BigDecimal lastYear = tableStore.lookup("revenue", "华东", "2024Q3"); // 0.9
BigDecimal yoy = value.subtract(lastYear)
                      .divide(lastYear, 4, RoundingMode.HALF_UP);     // 0.3333

// ③ 组装回答
String answer = "2025 年第三季度华东区营收 1.2 亿元，同比增长 33.33%"
              + "（数据来源：财报 P12，表 T-001，行 3 列 2）";
```

三个好处：

1. **可校验**：任何数字都能追溯到单元格坐标；
2. **可复算**：换单位、换口径，改代码即可，不用重训模型；
3. **幻觉归零**：模型没有机会"编数字"，它只做翻译和措辞。

### 单位与口径：最容易被忽略的杀手

| 问题 | 例子 | 解法 |
|---|---|---|
| 单位不统一 | 表头写"万元"，正文说"亿元" | 表格元数据显式存 `unit`，计算前统一换算 |
| 口径不同 | "营收"含税/不含税 | 指标字典里定义口径，抽取时带 `caliber` |
| 期间错位 | 财年 vs 自然年 | 期间统一转 ISO 区间，存 `startDate/endDate` |
| 空值语义 | `-` / `N/A` / `0` | 解析阶段区分 `null` 与 `0`，绝不能默认填 0 |

最后一条尤其致命：把"未披露"当 0，算出来的同比会是天文数字。

---

## 六、分块：表格不能按字符数切

普通段落按 500 token 滑窗切没问题，表格这么切会**把表头和数据切散**。

规则：

1. **表头永远跟着数据块走**。每个 chunk 开头重复表头（Markdown 表头 + 分隔行），成本换准确率，值得。
2. **按行组切，不按字符切**。一张 200 行的表，按 20 行一组，每组带表头。
3. **行级元数据**：每个 chunk 带上 `table_id`、`row_range`、`unit`、`period`，检索后能定位到原表。
4. **超宽表**（列 > 20）按列组切，每组带"行标识列"（通常是第一列），否则切出来的块无法对齐。
5. **不要跨表合并**。同一页两张表，宁可分成两个 chunk，也不要拼在一起——模型会串行。

```java
public List<Chunk> chunkTable(ParsedTable table, int rowsPerChunk) {
    List<Chunk> chunks = new ArrayList<>();
    String header = table.toMarkdownHeader();          // 含列名 + 分隔行
    for (int start = 0; start < table.rows().size(); start += rowsPerChunk) {
        int end = Math.min(start + rowsPerChunk, table.rows().size());
        String body = table.toMarkdownRows(start, end);
        chunks.add(new Chunk(
            "表：" + table.title() + "\n" + header + "\n" + body,
            Map.of("content_type", "table",
                   "table_id", table.id(),
                   "row_range", start + "-" + end,
                   "unit", table.unit(),
                   "period", table.period())
        ));
    }
    return chunks;
}
```

---

## 七、评测：表格 RAG 必须单独建指标

用通用 RAG 指标（Faithfulness、Answer Relevancy）评表格，会得出"效果不错"的错误结论——因为回答读起来很顺，只是数字错了。

必须加四个表专属指标：

| 指标 | 定义 | 目标 |
|---|---|---|
| 单元格准确率 | 回答中的数值与原表单元格完全一致的比例 | > 95% |
| 行列对齐率 | 取到的数值属于正确的行+列 | > 97% |
| 引用可定位率 | 回答能给出 table_id + 行列坐标 | > 90% |
| 拒答正确率 | 表中无此数据时，正确说"未找到"而非编造 | > 95% |

黄金集构造：从真实文档里挑 100~200 个问题，覆盖"单值查询、跨行求和、同比环比、跨表对比、无答案"五类。**"无答案"这一类必须占 20%**，否则模型永远学不会拒答。

---

## 八、踩坑清单

| 坑 | 现象 | 解法 |
|---|---|---|
| 把"合计"行当数据 | 求和多算一遍 | 识别"合计/小计/总计"行，标记 `is_total`，聚合时排除 |
| 负数与括号 | `(1.2)` 被解析成 1.2 | 括号表示负数，解析时判断 |
| 千分位与小数点 | `1,234.56` / `1.234,56` | 按 locale 解析，不要用 `Double.parseDouble` 硬转 |
| 表头两行 | 只取了第二行，丢了年份 | 用 headerStack 做层级路径 |
| 空白单元格 | 被合并成前一列的值 | 保留空串，不要向右填充 |
| 图表读数 | 模型编造精确数值 | prompt 禁止估算 + 只接受数据标签 |
| 跨页表 | 第二页无表头 | 检测"首行是否为数据"，是则补上一页表头 |
| 单位换算 | 万元/亿元混用 | 元数据存 unit，计算前统一 |

---

## 九、面试追问

**Q1：为什么不能直接把表格图片传给多模态模型做问答？**
成本与稳定性。每次查询都传图，token 成本是文本的数十倍；且模型对坐标轴读数不可靠，会"描述趋势"而非"读取数值"。正确做法是摄取期一次性语义化，查询期走文本与结构化数据。

**Q2：表格 chunk 为什么要重复表头？**
因为检索是 chunk 级的，模型只看到被召回的那一块。没有表头，模型不知道每列是什么，只能猜。重复表头的 token 成本远低于答错的成本。

**Q3：怎么防止模型在数值问答里编数字？**
三段式：模型只做"问题 → 结构化查询"的翻译，算术由代码在结构化数据上执行，最后模型只负责措辞。任何数字都必须能追溯到单元格坐标。

**Q4：合并单元格怎么表示最好？**
不要还原成 rowspan/colspan 网格，而是给每个单元格生成"表头路径"（如 `2025 年 > Q3`）。LLM 需要的是列名语义，不是 HTML 结构。

**Q5：表格 RAG 的评测和普通 RAG 有什么不同？**
普通 RAG 看语义相关性；表格 RAG 必须看**单元格级精确匹配**（数值对不对、行列对不对）、引用可定位率、以及"无答案时是否正确拒答"。通用指标会掩盖数值错误。

---

## 总结

- 表格的价值在二维结构里，拍平成文本就等于丢失；重建的核心是**行列聚类 + 表头路径**，不是 rowspan。
- 序列化按场景选：Markdown 默认、HTML 处理复杂合并、逐行 JSON 服务数值问答。
- 图表在摄取期语义化成结构化 digest，prompt 必须允许"看不到数值"，否则必然幻觉。
- 数值问答的正确姿势是**模型抽取、代码计算、模型表达**，让每个数字都可追溯、可复算。
- 表格 RAG 要单独建评测：单元格准确率、行列对齐率、引用可定位率、拒答正确率。

RAG 的上限不在模型，在**你喂给它的上下文有多干净**。一张被拍平的表格，喂给再强的模型，也只能得到一句自信的错话。
