---
title: 【MySQL 底层】binlog 事件二进制格式深度解析：19 字节头、TABLE_MAP、行事件位图与自研解析器
date: 2026-12-11 08:05:00
tags:
  - MySQL
  - binlog
  - CDC
  - Java
categories:
  - MySQL 底层
author: 东哥
---

# 【MySQL 底层】binlog 事件二进制格式深度解析

## 前言

用 Canal、Debezium 的人很多，能说清 binlog 里一个字节代表什么的人很少。平时这没关系，直到有一天：

- CDC 任务把某个 `DECIMAL(18,4)` 解析成了 `1234.56780001`，对账差了 0.003%；
- 一个 `UPDATE` 只带主键和变更列，下游把其余字段覆盖成了 NULL（这就是 `binlog_row_image=MINIMAL` 的经典事故）；
- 明明显式开了 `binlog_checksum=CRC32`，自研解析器读出来的每个字段都偏移 4 个字节。

这三个问题的根因都在同一层：**你以为了解 binlog 的语义，其实你只知道它的名字**。这篇文章从字节开始，把 binlog 的事件格式拆一遍，最后给一个能跑的 Java 解析骨架。

一句话先给结论：binlog 是**小端整数 + 大端时间位域 + 两种位图 + 一套 packed 变长整数**拼起来的事件流，任何一个细节错位，后面全错。

---

## 一、文件级结构：只有四件事

一个 binlog 文件长这样：

```
┌────────────┬──────────┬──────────┬──────────┬─────
│ magic 4B   │ event 1  │ event 2  │ event 3  │ ...
│ FE 62 69 6E│          │          │          │
└────────────┴──────────┴──────────┴──────────┴─────
```

- **magic number**：`0xFE 'b' 'i' 'n'`，4 字节。注意 MySQL 用 `0xFE` 作为 binlog 文件的起始标记，这也是为什么事件类型里没有 `0xFE` 这个值。
- **事件序列**：每个事件由「19 字节公共头 + 事件体 + 可选的 4 字节 CRC32」构成。
- **没有文件级索引**。定位靠 `log_pos` 在文件内的偏移，跨文件靠文件名序号 + `ROTATE_EVENT` 串联。
- **`FORMAT_DESCRIPTION_EVENT` 是解析的元信息入口**：它告诉你 server 版本、事件头长度（固定 19）、以及**校验算法**（body 最后一个字节：0 = OFF，1 = CRC32）。

**第一个坑**：`binlog_checksum` 是可以在线改的。如果你从文件中间开始解析，必须先找到一个 `FORMAT_DESCRIPTION_EVENT` 或 `ROTATE_EVENT` 来确定当前文件的校验状态，否则「跳过 4 字节」这个假设可能让整个文件错位。

---

## 二、19 字节公共头：每一列都要背下来

| 偏移 | 长度 | 字段 | 说明 |
|---|---|---|---|
| 0 | 4 | `timestamp` | 事件开始的秒级时间戳（小端 u32） |
| 4 | 1 | `type_code` | 事件类型 |
| 5 | 4 | `server_id` | 产生事件的实例 id |
| 9 | 4 | `event_size` | **含 19 字节头 + 事件体 + 4 字节 CRC** |
| 13 | 4 | `log_pos` | 下一个事件的起始位置（当前文件内） |
| 17 | 2 | `flags` | `LOG_EVENT_BINLOG_IN_USE_F` 等 |

`event_size` 这个字段是自描述的，所以读文件的最小单元是：**先读 19 字节，拿到 size，再读 `size - 19` 字节**。不要试图「一次读一个固定大小的块然后切」，跨块边界会让代码迅速变成意大利面。

常见类型码：

| 值 | 事件 | 用途 |
|---|---|---|
| 2 | `QUERY_EVENT` | BEGIN / COMMIT / DDL / 语句模式下的一般 SQL |
| 4 | `ROTATE_EVENT` | 切文件 |
| 15 | `FORMAT_DESCRIPTION_EVENT` | 格式与校验算法 |
| 16 | `XID_EVENT` | InnoDB 事务提交（带 xid） |
| 19 | `TABLE_MAP_EVENT` | 表结构映射，行事件的前置 |
| 27 | `HEARTBEAT_EVENT` | 主库空闲时的心跳 |
| 30/31/32 | `WRITE_ROWS_V2` / `UPDATE_ROWS_V2` / `DELETE_ROWS_V2` | 行事件（v2 带 extra_data） |
| 33 | `GTID_EVENT` | GTID 事务开始标记 |
| 35 | `PREVIOUS_GTIDS_EVENT` | 文件头部的 GTID 集合 |
| 40 | `TRANSACTION_PAYLOAD_EVENT` | 压缩事务（ZSTD 包住一组事件） |

一次典型的 DML 事务在 binlog 里的顺序：

```
GTID_EVENT(33)
QUERY_EVENT(2)  "BEGIN"
TABLE_MAP_EVENT(19)   -- 每张涉及的表各一条
WRITE_ROWS_V2(30) ... -- 可多条
XID_EVENT(16)         -- 提交
```

**关键认知：事务边界是 `GTID_EVENT` 到 `XID_EVENT`，不是单条行事件。** 下游必须按事务攒批提交，否则会出现「扣了钱没加钱」的中间态被读到。DDL 是单独一条 `QUERY_EVENT`，不产生行事件，也不带 XID——这就是为什么 CDC 要单独处理 DDL，不能指望行事件流里自然出现表结构变更。

---

## 三、TABLE_MAP_EVENT：行事件的“字典”

行事件里**不存库名表名，只存 6 字节的 `table_id`**。所以每个事务在行事件之前，必须为每张表发一条 `TABLE_MAP_EVENT`，告诉下游「这个 id 对应哪张表、有哪些列、什么类型、元数据是什么」。

事件体布局：

| 部分 | 长度 | 说明 |
|---|---|---|
| `table_id` | 6 | 小端 u48 |
| `flags` | 2 | 表级标志 |
| `db_name` | 1 + n | 1 字节长度 + 库名 |
| `table_name` | 1 + n | 1 字节长度 + 表名 |
| `column_count` | packed | 列数（变长整数） |
| `column_types` | n | 每列 1 字节类型码 |
| `metadata_len` | packed | 元数据区长度 |
| `metadata` | m | 按类型解析的元数据 |
| `null_bitmap` | (n+7)/8 | **表级**：哪些列允许为 NULL |

元数据区是**按列顺序依次排列的**，每种类型占的字节数不同，这是解析器最容易写错的地方：

| 类型 | 元数据 | 说明 |
|---|---|---|
| `VARCHAR` / `VAR_STRING` | 2 字节 | 最大长度，决定长度前缀是 1 还是 2 字节 |
| `NEWDECIMAL` | 2 字节 | precision、scale |
| `BLOB`/`TINY_BLOB`/`MEDIUM_BLOB`/`LONG_BLOB`/`GEOMETRY`/`JSON` | 1 字节 | 长度前缀占几字节（1~4） |
| `FLOAT` / `DOUBLE` | 1 字节 | 值宽度（4 / 8） |
| `BIT` | 2 字节 | 位数、字节数 |
| `TIMESTAMP2`/`DATETIME2`/`TIME2` | 1 字节 | 小数秒精度 fsp（0~6） |
| `STRING`（CHAR/ENUM/SET 都走它） | 3 字节 | 真实类型（2 字节）+ 打包长度（1 字节） |

最后一行是历史包袱：`ENUM` 和 `SET` 在 binlog 里的类型码是 `254 (STRING)`，真实类型藏在元数据里（247 = ENUM，248 = SET），**必须靠元数据里的真实类型 + 打包长度才能正确解码**。如果你只看 `column_types[i] == 247`，会发现永远匹配不上。

---

## 四、行事件：两种位图决定“这一行有什么”

以 `WRITE_ROWS_EVENT_V2` 为例：

| 部分 | 长度 | 说明 |
|---|---|---|
| `table_id` | 6 | 对应哪条 TABLE_MAP |
| `flags` | 2 | |
| `extra_data_len` | 2 | v2 独有，**长度包含自身这 2 字节**，所以实际 extra_data 是 `len - 2` |
| `extra_data` | len-2 | 通常 0 |
| `column_count` | packed | 列数 |
| `present_bitmap_1` | (n+7)/8 | 本行**带了哪些列** |
| `present_bitmap_2` | 同上 | 仅 UPDATE：更新后的列集合 |
| `null_bitmap` | (k+7)/8 | **k = bitmap 里置位的列数**，不是总列数 |
| `values` | 变长 | 只解析 present 的列，按顺序 |

两个位图 + 一个长度基数是三个高频错误源：

1. **`null_bitmap` 的长度按「present 的列数」算**，不是按表的总列数。`binlog_row_image=FULL` 时两者相等，所以测试环境永远发现不了；一旦线上改成 `MINIMAL`，解析立刻越界。
2. **`present_bitmap` 决定「哪些列的值出现在字节流里」**，而不是「哪些列有值」。没置位的列既不是 NULL 也没有值，它在物理上就不存在——这正是 Day 59 那篇 `binlog_row_image` 里说的「半行」问题：下游拿到的只是一部分列，直接 `INSERT ... ON DUPLICATE KEY UPDATE` 会把其余列覆盖成默认值。
3. **NULL 有两种表达**：`null_bitmap` 置位（值为 NULL），以及 `packed integer` 读到 `0xFB`（仅 JSON 等少数场景）。两者语义不同，混用会得到「不是 NULL 的 NULL」。

`UPDATE_ROWS_V2` 的结构是「前像 + 后像」两套（各自的 present bitmap + null bitmap + values），且前像同样受 `binlog_row_image` 影响。

---

## 五、字段值编码：小端与大端的混战

记住一条总原则：**整数是小端，时间位域是大端，字符串带长度前缀**。

| 类型 | 编码 |
|---|---|
| `TINY`/`SHORT`/`INT24`/`LONG`/`LONGLONG` | 1/2/3/4/8 字节小端 |
| `FLOAT`/`DOUBLE` | IEEE754 小端 |
| `VARCHAR`/`VAR_STRING`/`STRING` | 长度前缀（1 或 2 字节）+ 字节 |
| `BLOB` 家族 | 长度前缀（1~4 字节，由元数据决定）+ 字节 |
| `NEWDECIMAL` | 每 9 位十进制数压 4 字节，符号在首字节最高位，负数为补码取反 |
| `DATE` | 3 字节：day(5) \| month(4)<<5 \| year(15)<<9 |
| `YEAR` | 1 字节，值 + 1900 |
| `TIMESTAMP2` | 4 字节**大端**秒 + fsp 小数（1~3 字节大端） |
| `DATETIME2` | 5 字节**大端**位域：1 符号 + 17（year*13+month）+ 5 day + 5 hour + 6 min + 6 sec，+ fsp |
| `TIME2` | 3 字节大端位域 + fsp |
| `BIT` | (bits+7)/8 字节，**大端** |
| `JSON` | 长度前缀 + MySQL 二进制 JSON（类型字节 + 偏移表 + 键值区） |
| `GEOMETRY` | 长度前缀 + WKB |

`NEWDECIMAL` 的细节值得单独说，因为它是最容易「差几分钱」的地方：

- 小数点左右分别按 9 位一组压缩，每组 4 字节；
- 不足 9 位的组按 `dig2bytes = {0,1,1,2,2,3,3,4,4,4}` 决定字节数；
- 首字节最高位是符号位：正数为 1，负数为 0，且负数整段按位取反。

所以「取绝对值 = 去掉最高位」是错的，必须按补码还原。线上那个 `1234.56780001` 的 bug，就是负数分支没处理。

---

## 六、Java 解析骨架

下面这段代码不依赖任何第三方库，只做三件事：读事件头、解析 TABLE_MAP、解析行事件。

```java
public record BinlogEvent(EventHeader header, byte[] body) {}

public record EventHeader(long timestamp, int type, long serverId,
                          long eventSize, long logPos, int flags) {}

public final class BinlogParser {

    public static final int QUERY = 2, ROTATE = 4, FORMAT_DESC = 15, XID = 16,
            TABLE_MAP = 19, WRITE_ROWS_V2 = 30, UPDATE_ROWS_V2 = 31,
            DELETE_ROWS_V2 = 32, GTID = 33, TRANSACTION_PAYLOAD = 40;

    /** 小端游标 */
    static final class Cursor {
        final byte[] b;
        int p;

        Cursor(byte[] b, int offset) { this.b = b; this.p = offset; }

        int u8()  { return b[p++] & 0xFF; }
        int u16() { int v = u8() | (u8() << 8); return v; }
        long u24() { return u8() | (u8() << 8) | ((long) u8() << 16); }
        long u32() { return (long) u16() | ((long) u16() << 16); }
        long u48() { return u24() | (u24() << 24); }

        /** MySQL 的 length-encoded integer */
        long packed() {
            int first = u8();
            if (first < 0xFB) return first;
            if (first == 0xFB) return -1L;      // SQL NULL
            if (first == 0xFC) return u16();
            if (first == 0xFD) return u24();
            return u32() | (u32() << 32);       // 0xFE
        }

        byte[] bytes(int n) {
            byte[] out = Arrays.copyOfRange(b, p, p + n);
            p += n;
            return out;
        }

        /** 大端 u32，用于 TIMESTAMP2 的秒 */
        long be32() {
            long v = ((long) u8() << 24) | ((long) u8() << 16) | ((long) u8() << 8) | u8();
            return v;
        }
    }

    public static EventHeader header(byte[] file, int off) {
        Cursor c = new Cursor(file, off);
        return new EventHeader(c.u32(), c.u8(), c.u32(), c.u32(), c.u32(), c.u16());
    }

    public static TableMap parseTableMap(byte[] body) {
        Cursor c = new Cursor(body, 0);
        long tableId = c.u48();
        c.u16();                                  // flags
        int dbLen = c.u8();
        String db = new String(c.bytes(dbLen), StandardCharsets.UTF_8);
        int tblLen = c.u8();
        String table = new String(c.bytes(tblLen), StandardCharsets.UTF_8);

        int columnCount = (int) c.packed();
        int[] types = new int[columnCount];
        for (int i = 0; i < columnCount; i++) types[i] = c.u8();

        int metadataLen = (int) c.packed();
        int metaEnd = c.p + metadataLen;
        int[] meta1 = new int[columnCount], meta2 = new int[columnCount];
        for (int i = 0; i < columnCount; i++) {
            switch (types[i]) {
                case 15 -> { meta1[i] = c.u16(); }                 // VARCHAR 最大长度
                case 246 -> { meta1[i] = c.u8(); meta2[i] = c.u8(); } // NEWDECIMAL precision/scale
                case 249, 250, 251, 252, 255, 245 -> meta1[i] = c.u8(); // BLOB 长度前缀字节数
                case 16 -> { meta1[i] = c.u8(); meta2[i] = c.u8(); } // BIT
                case 17, 18, 19 -> meta1[i] = c.u8();              // TIME2/DATETIME2/TIMESTAMP2 的 fsp
                case 254 -> { meta1[i] = c.u16(); meta2[i] = c.u8(); } // STRING: 真实类型 + 打包长度
                default -> { }
            }
        }
        c.p = metaEnd;                                        // 元数据可能比我们认识的长，直接跳过

        int nullBitmapLen = (columnCount + 7) / 8;
        boolean[] nullable = new boolean[columnCount];
        for (int i = 0; i < columnCount; i++) {
            nullable[i] = (body[c.p + i / 8] & (1 << (i % 8))) != 0;
        }
        c.p += nullBitmapLen;

        return new TableMap(tableId, db, table, types, meta1, meta2, nullable);
    }

    public static List<Object[]> parseWriteRows(byte[] body, TableMap map) {
        Cursor c = new Cursor(body, 0);
        c.u48();                    // table_id
        c.u16();                    // flags
        int extraLen = c.u16();     // v2 才有，且包含自身
        c.p += Math.max(0, extraLen - 2);

        int columnCount = (int) c.packed();
        int bitmapLen = (columnCount + 7) / 8;
        boolean[] present = new boolean[columnCount];
        for (int i = 0; i < columnCount; i++) {
            present[i] = (body[c.p + i / 8] & (1 << (i % 8))) != 0;
        }
        c.p += bitmapLen;

        int presentCount = 0;
        for (boolean b : present) if (b) presentCount++;

        int nullLen = (presentCount + 7) / 8;
        boolean[] isNull = new boolean[presentCount];
        for (int i = 0; i < presentCount; i++) {
            isNull[i] = (body[c.p + i / 8] & (1 << (i % 8))) != 0;
        }
        c.p += nullLen;

        List<Object[]> rows = new ArrayList<>();
        while (c.p < body.length - 1) {   // 末尾可能有 1 字节的 rows 结束标记
            Object[] row = new Object[columnCount];
            int presentIdx = 0;
            for (int i = 0; i < columnCount; i++) {
                if (!present[i]) continue;
                row[i] = isNull[presentIdx++] ? null : readValue(c, map, i);
            }
            rows.add(row);
        }
        return rows;
    }

    static Object readValue(Cursor c, TableMap map, int col) {
        return switch (map.types()[col]) {
            case 1 -> c.u8();                 // TINY
            case 2 -> c.u16();                // SHORT
            case 3 -> c.u32();                // LONG
            case 8 -> c.u32() | (c.u32() << 32); // LONGLONG
            case 15 -> {                       // VARCHAR
                int len = map.meta1()[col] > 255 ? c.u16() : c.u8();
                yield new String(c.bytes(len), StandardCharsets.UTF_8);
            }
            case 252 -> {                      // BLOB
                int prefix = map.meta1()[col];
                long len = switch (prefix) {
                    case 1 -> c.u8();
                    case 2 -> c.u16();
                    case 3 -> c.u24();
                    default -> c.u32();
                };
                yield c.bytes((int) len);
            }
            case 18 -> readDateTime2(c, map.meta1()[col]);  // DATETIME2
            case 17 -> c.be32();                            // TIMESTAMP2（fsp 非 0 时还要读小数）
            default -> throw new IllegalStateException("unsupported type " + map.types()[col]);
        };
    }

    static LocalDateTime readDateTime2(Cursor c, int fsp) {
        // 5 字节大端位域
        long v = ((long) c.u8() << 32) | ((long) c.u8() << 24) | ((long) c.u8() << 16)
                | ((long) c.u8() << 8) | c.u8();
        long intpart = v >> 24;                 // 去掉 fsp 区（这里简化处理）
        long ym = (intpart >> 22) & 0x1FFFF;
        int day = (int) ((intpart >> 17) & 0x1F);
        int hour = (int) ((intpart >> 12) & 0x1F);
        int minute = (int) ((intpart >> 6) & 0x3F);
        int second = (int) (intpart & 0x3F);
        int year = (int) (ym / 13);
        int month = (int) (ym % 13);
        if (fsp > 0) {                          // 小数秒：1~3 字节，按 fsp 换算
            int fracBytes = (fsp + 1) / 2;
            long frac = 0;
            for (int i = 0; i < fracBytes; i++) frac = (frac << 8) | c.u8();
            int nanos = (int) (frac * (long) Math.pow(10, 9 - fsp));
            return LocalDateTime.of(year, month, day, hour, minute, second, nanos);
        }
        return LocalDateTime.of(year, month, day, hour, minute, second);
    }
}

record TableMap(long tableId, String db, String table, int[] types,
                int[] meta1, int[] meta2, boolean[] nullable) {}
```

这段代码是「骨架」而不是「产品」，但它把最容易错的三件事写对了：**event_size 自描述、两种位图的长度基数、小端与大端的边界**。生产上建议直接读 MySQL 源码 `sql/log_event.cc` 或 Debezium 的 `AbstractRowsEventDataDeserializer` 对照校验。

---

## 七、六个坑与对应判据

| 坑 | 现象 | 判据/解法 |
|---|---|---|
| 没跳 CRC | 第一个字段就错，且每行偏移固定 4 字节 | 从 `FORMAT_DESCRIPTION_EVENT` 读校验算法，别硬编码 |
| `null_bitmap` 用总列数算长度 | `FULL` 下正常，`MINIMAL` 下越界 | 长度基数 = present 的列数 |
| `table_id` 缓存不刷新 | 换表后字段串位、类型对不上 | 每个 `TABLE_MAP_EVENT` 都覆盖缓存；`table_id` 会被复用 |
| `DATETIME2` 当小端读 | 年份变成 500 多万 | 时间位域大端，整数小端 |
| `ENUM` 只认 247 | 永远解不出值 | 真实类型在 STRING(254) 的元数据里 |
| 按事件提交 | 下游看到半个事务 | 按 `GTID`…`XID` 攒批，`XID` 才提交 |

再补两个「不算坑但很痛」的点：

- **JSON 列的二进制格式**不是文本。它是「类型字节 + 偏移表 + 键值区」的自描述结构，手写解析器至少要处理 small/large object/array、literal、int16/32/64、double、string、opaque 九种类型。生产建议：**能不在 CDC 层解析 JSON 就不解析**，把二进制透传给下游，或按需回查主库。
- **压缩事务（`TRANSACTION_PAYLOAD_EVENT`）**里包着的是一串事件，解压（ZSTD）后要按同样的事件头再解析一遍。省了网络和存储，但把「事件流是平的」这个假设打破了——很多自研解析器在这里直接崩。

---

## 八、面试追问

**Q1：为什么每个事务都要重发 TABLE_MAP，不能缓存一次吗？**
因为 `table_id` 是实例内自增复用的，表结构也可能在线变更（加列、改类型）。binlog 必须自包含：只给一个文件，消费端也能独立解析。所以 TABLE_MAP 跟着事务走，是「用冗余换自描述」。

**Q2：行事件里 NULL 怎么表示？**
两处：`null_bitmap` 置位表示该列值为 NULL；`packed integer` 读到 `0xFB` 也是 NULL（用于 JSON 内部等场景）。前者是列级，后者是编码级，不能混。

**Q3：`binlog_row_image=MINIMAL` 对 CDC 有什么影响？**
行事件只带主键 + 变更列，`present_bitmap` 不完整，`null_bitmap` 长度也随之变小。下游如果按「整行覆盖」写入，未带出的列会被写成默认值/NULL。正确做法是「按主键做部分更新」，或回查主库补全。

**Q4：`log_pos` 能当全局唯一偏移吗？**
不能。它只在当前文件内有意义，`ROTATE_EVENT` 之后从 4 重新开始。全局位点必须是 `(binlog 文件名, log_pos)` 二元组，GTID 模式下则是 GTID 集合。

**Q5：为什么 DDL 不走行事件？**
DDL 改的是数据字典，不是行数据。它作为一条 `QUERY_EVENT` 记录原始 SQL（可能带 `use db`），消费端需要自己做 DDL 解析和 schema 演进——这也是 CDC 平台里最脏的一块。

---

## 总结

- binlog 的最小单元是事件：**19 字节头（自描述 size）+ 事件体 + 可选 4 字节 CRC**。
- `TABLE_MAP_EVENT` 是行事件的字典：6 字节 `table_id`、列类型数组、按类型排列的元数据、表级 null bitmap。
- 行事件靠**两个位图 + 一个按 present 列数计算的 null bitmap** 描述「这一行有什么」，`MINIMAL` 下这是半个行。
- 值编码的规律是「整数小端、时间位域大端、字符串带前缀」，`NEWDECIMAL` 的补码与分组是最容易错的地方。
- 事务边界是 `GTID` 到 `XID`，DDL 是独立 `QUERY`；压缩事务会把「平的事件流」变成嵌套结构。
- 自研解析器的价值不在「能读」，而在「知道哪里会错」——上面那张六坑表，比任何库的 README 都值钱。
