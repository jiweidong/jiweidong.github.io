---
title: 【性能调优】Linux KSM 内存去重深度解析：MADV_MERGEABLE、页合并路径与 Java 场景的真实边界
date: 2026-12-20 08:00:00
tags:
  - Linux
  - KSM
  - 内存
  - 性能优化
  - JVM
  - 面试
categories:
  - 性能调优
author: 东哥
---

# 【性能调优】Linux KSM 内存去重深度解析

## 面试官：容器内存超卖了 2 倍，有人说开 KSM 就能把内存省出来，你怎么看？

先给结论：**KSM 能省内存，但在"跑 Java 容器"这个场景里，它大概率省不到你想要的那部分内存**——因为 KSM 只扫描被 `madvise(MADV_MERGEABLE)` 显式标记过的匿名私有 VMA，而 JVM 的堆从来没有做过这个标记。

这个结论需要把 KSM 的实现路径走一遍才能说清楚。这篇就干这件事：机制、参数、收益公式、成本模型，以及 Java 场景的三个边界。

---

## 一、KSM 是什么：一个用 CPU 换内存的老内核线程

KSM（Kernel Samepage Merging）2009 年进入 Linux（2.6.32）。它做的事情非常朴素：

> 周期性扫描被标记为"可合并"的匿名私有页，**发现内容完全相同的两页，就把它们合并成一份物理页，所有映射都指向这一份**；之后任何一方写入时，触发正常的写时复制（COW），各自恢复独立。

这就是"去重"。理论上，10 个完全同构的 1GB 进程能省掉 9GB。

代价同样朴素：要**扫描**、要**算校验和**、要**建索引**、要**COW**。全部由内核线程 `ksmd` 用 CPU 时间付账。

```
    进程A 虚拟页 ──┐
                   ├──▶ [ 同一份物理页 ]  ← 只读共享
    进程B 虚拟页 ──┘
                   │  任何一方写入
                   ▼
            COW 分配新页，各自独立
```

---

## 二、合并路径：两棵树与两次确认

KSM 一个扫描周期大概是这样：

```
ksmd 扫描（pages_to_scan / 周期）
   │
   ├─ 只看 VMA 带 VM_MERGEABLE 的匿名私有页
   │
   ├─ 计算页内容的 checksum
   │
   ├─ 在 unstable tree（按内容组织的红黑树）里查
   │      ├─ 没找到 → 插入 unstable tree，等待下一轮
   │      └─ 找到 → 内容比较一致 → 确认合并
   │
   ├─ promote 到 stable tree（哈希表 + rmap_item 反向映射）
   │
   └─ 建立映射：多个虚拟页 → 同一个物理页（引用计数 +1）
```

两个关键细节：

1. **两次确认**。第一轮扫描命中后，先放进 unstable tree，**要等到下一轮扫描仍命中且 checksum 一致**，才真正合并。这是为了避免把"瞬时相同"（比如刚初始化完的缓冲区）误合并，从而引发频繁 COW。
2. **rmap_item 反向映射**。每个被合并的虚拟页都有一条 rmap 记录，指向 stable node。物理页要回收、要 COW、要 unmerge 时，内核靠它找到所有映射者。

所以 KSM 的「省内存」不是白来的：它把内存压力转化成了**持续的 CPU 扫描成本**和**写入时的 COW 成本**。

---

## 三、sysfs 参数速查

```bash
ls /sys/kernel/mm/ksm/
# run  pages_to_scan  sleep_millisecs  pages_shared  pages_sharing
# pages_unshared  pages_volatile  full_scans  merge_across_nodes
# max_page_sharing  use_zero_pages  stable_node_chains  stable_node_dups
```

| 参数 | 默认 | 含义 |
|---|---|---|
| `run` | 0 | 0=停止，1=运行，**2=停止并解除所有已合并的页（unmerge）** |
| `pages_to_scan` | 100 | 每个扫描周期最多扫描多少页 |
| `sleep_millisecs` | 20 | 两个扫描周期之间休眠多久 |
| `pages_shared` | 只读 | stable tree 中**实际保留的物理页数**（去重后的"副本数"） |
| `pages_sharing` | 只读 | 有多少虚拟页**映射到这些共享页** |
| `pages_unshared` | 只读 | 当前在 unstable tree 里等待确认的页数 |
| `pages_volatile` | 只读 | 内容变化太快、无法稳定合并的页数 |
| `full_scans` | 只读 | 完整扫描过多少轮 |
| `merge_across_nodes` | 1 | 是否跨 NUMA node 合并 |
| `max_page_sharing` | 256 | 单个物理页最多允许被多少映射共享（防 rmap 链过长） |
| `use_zero_pages` | 0 | 是否把全零页合并到内核共享零页 |

### 收益怎么算

```
节省的物理内存 ≈ (pages_sharing - pages_shared) × PAGE_SIZE
```

`pages_sharing` 统计的是"共享引用数"，`pages_shared` 是"被共享的物理页数"，差值就是省下来的页数。注意这个差值在**多轮扫描后**才有意义，刚开启时 `pages_sharing` 和 `pages_shared` 都是 0。

### 扫描吞吐怎么算

默认 `pages_to_scan=100`、`sleep_millisecs=20`：

```
吞吐 = 100 页 / 20ms = 5000 页/秒 ≈ 20 MB/秒（按 4KB 页）
扫一遍 64GB ≈ 55 分钟
```

也就是说，**默认配置下 KSM 一小时才能把 64G 内存过一遍**。指望它"开了就见效"，多半是没算过这个账。调大 `pages_to_scan` 会等比例吃 CPU：这是 ksmd 的扫描带宽瓶颈，不是能随便拉满的旋钮。

---

## 四、最大的边界：只有 MADV_MERGEABLE 的 VMA 才会被扫描

这是 KSM 文档里写得最清楚、生产上最常被忽略的一句话：

> KSM only operates on those areas of address space which an application has advised to be likely candidates for merging, by using the `madvise(2)` system call with `MADV_MERGEABLE`.

**必须由进程主动标记**。没有这个标记，无论 `run=1` 多久、`pages_to_scan` 多大，那块内存都不会被扫一眼。

这就解释了为什么很多团队"开了 KSM 但 `pages_sharing` 一直是 0"：

- JVM 的 Java 堆（`-Xmx` 那段）是 `mmap(MAP_ANONYMOUS)` 出来的，**没有任何一处调用 `MADV_MERGEABLE`**；
- 容器里 `/sys/kernel/mm/ksm/` 是**节点级全局视图**，容器之间不隔离，你在容器里看 `pages_sharing` 看到的其实是整台机器的数字，容易误判"我的容器在省内存"；
- 真正会被 KSM 扫到的是那些**主动标记过的运行时**：QEMU 的 guest RAM（`mem-merge=on`，默认就是开的）、Kata Container / Firecracker 一类虚拟化容器的内存、以及少数自己调了 `madvise` 的 native 程序。

所以面试官那句"开 KSM 省容器内存"，严格来说要反问一句：**谁给容器里的匿名页打了 MERGEABLE 标记？** 如果答不上来，那就省不了。

### 那 Java 就完全用不上 KSM 吗

不是，但要用对地方：

**(1) 直连内存（DirectByteBuffer / off-heap）可以手动标记。** 它是 `mmap` 出来的匿名区，可以按页对齐后 `madvise(MADV_MERGEABLE)`：

```java
// 1) Java 侧：拿到 DirectByteBuffer 的地址（生产慎用反射，建议包一层 native 方法）
ByteBuffer buf = ByteBuffer.allocateDirect(64 * 1024 * 1024);
Field f = Buffer.class.getDeclaredField("address");
f.setAccessible(true);
long addr = f.getLong(buf);   // Java 9+ 需 --add-opens java.base/java.nio=ALL-UNNAMED

// 2) JNI 侧：一个 20 行的 native 方法
extern "C" JNIEXPORT void JNICALL
Java_com_example_KsmSupport_mergeable(JNIEnv*, jclass, jlong addr, jlong len) {
    // addr 必须页对齐，len 建议页对齐；失败返回 -1，查 errno
    madvise((void*) addr, (size_t) len, MADV_MERGEABLE);
}
```

只有当你确实有多份**内容相同的只读 off-heap 数据**（例如多容器加载同一份大的词典/模型权重映射）时，这个标记才有意义。随手把整个 off-heap 区标上，只会让 ksmd 白扫。

**(2) 好奇可以验证，但别指望 Java 堆。** 用 `smaps_rollup` 看 PSS 变化，用 `pages_sharing` 增量算节省，一轮实验就能得出"基本不合并"的结论。

---

## 五、成本：`pages_unshared` 才是你真正的账单

`pages_sharing` 涨得慢、`pages_unshared` 涨得快，说明什么？说明 KSM 在**拼命扫描但合并不上**——所有的 CPU 都白花了。

- `pages_unshared` 持续增长 → 页内容不稳定或各不相同，unstable tree 里堆积；
- `pages_volatile` 增长 → 页在扫描间隔内就被改写，写时复制频繁，这是**最坏的情况**（合了又拆）；
- `ksmd` 的 CPU 占用可以直接用 `ps -o pid,pcpu,comm -C ksmd` 看；在没有合并收益的机器上，它就是在纯烧 CPU。

所以压测时的正确做法是：**先在节点上跑一轮基线（不开 KSM），再开 KSM 跑同一负载**，对比三组数：

1. 节点可用内存 / PSS 总和的变化；
2. `ksmd` 的 CPU 占用、整体业务 P99 延迟变化；
3. `pages_sharing`、`pages_unshared`、`pages_volatile` 的增量。

没有第 3 组的正向数据，别开。

---

## 六、THP 与 KSM：两个"省内存"的功能会打架

透明大页（THP）走 2MB 页，KSM 走 4KB 页粒度合并（stable tree 是以 4KB 为单位组织的）。两者在同一块内存上天然冲突：

- KSM 遇到 THP 页时，要么跳过，要么需要先拆分大页；
- 大页被拆后，TLB 命中率下降，THP 本来带来的性能收益被抹掉；
- 而 `merge_across_nodes=1` 时，跨 NUMA 的合并会把远端内存拖进访问路径，NUMA 敏感负载上延迟会变差。

实践上的取舍：

| 目标 | 建议 |
|---|---|
| 延迟敏感（Java 服务、数据库） | THP 用 `madvise`，KSM 关闭或只在明确的同构虚拟化负载上开 |
| 内存密度优先（同构 VM/沙箱） | 可开 KSM，同时把 THP 设为 `never`/`madvise`，接受 CPU 成本 |
| 混部（延迟 + 密度） | 别指望 KSM 兜混部，靠 cgroup 限额与调度错峰更靠谱 |

顺带一个反直觉的点：**`-XX:+AlwaysPreTouch` 与 KSM 是互相抵消的**。PreTouch 会把堆的全零页全部写成"真实分配"，这些页在 `use_zero_pages=1` 且 VMA 已标记 MERGEABLE 时会被合并到内核零页，看着省了内存；但业务第一次真实写入时全都要 COW，延迟抖动和 CPU 成本一起上来。**为了 KSM 去 Pretouch 是本末倒置。**

---

## 七、安全：去重本身就是一条侧信道

KSM 的合并是**跨进程、跨容器、跨 namespace** 的（`merge_across_nodes` 只控制 NUMA，不控制租户）。这意味着：

- 攻击者可以通过测量自己页的写入延迟（是否触发 COW），判断**某个特定内容页是否已存在于系统中**——这就是典型的去重侧信道；
- NDSS 2016 的《Dedup Est Machina》就是用这个侧信道探测 ASLR 布局、进而完成利用的经典工作；
- 在多租户公有云上，这是一条明确的跨租户信息泄露通道，所以多租户节点通常会关闭 KSM（或至少不做跨租户合并）。

结论：**KSM 是"可信租户"之间的内存优化，不是多租户共享宿主机上的安全默认值**。合规敏感的场景（金融、政务混合部署）需要单独评估威胁模型。

---

## 八、Java 场景的三个现实边界（总结）

| 边界 | 说明 | 结果 |
|---|---|---|
| ① 需要 `MADV_MERGEABLE` | JVM 堆、Metaspace、CodeCache 都不打这个标记 | 堆页根本不会被扫描 |
| ② 内容不可复制 | 即便标记，堆里对象图、哈希种子、时间戳、对象地址各不相同；JIT 代码含地址与 profile 数据 | 命中率极低 |
| ③ 收益场景错位 | 容器页缓存（镜像层、jar）本来就是 page cache 共享，不走 KSM | 该省的已经省了，KSM 帮不上忙 |

真正适合 KSM 的 Java 相关场景是：

- **同构微虚拟机**（Kata/Firecracker/QEMU 里的 JVM）：guest RAM 被 QEMU 标记为 MERGEABLE，多实例的相同页可以合并；
- **多实例加载同一份只读 native 大对象**（词典、ONNX 权重文件 mmap 出来的只读区）：这部分页在不同实例间几乎完全相同，去重命中率高；
- **CI / 构建机**跑大量同镜像容器、且对延迟不敏感：可以用 KSM 换密度。

对"跑 30 个 Spring Boot 副本的容器集群想靠 KSM 省内存"这个诉求，诚实的回答是：**先去看 cgroup 内存构成（anon/file/kernel），大概率 file 页才是大头，那是 page cache 共享的问题，不是 KSM 的问题。**

---

## 九、排查/落地清单

```bash
# 1. 当前状态
cat /sys/kernel/mm/ksm/run
grep -E "pages_(shared|sharing|unshared|volatile)|full_scans" /sys/kernel/mm/ksm/*

# 2. 谁在吃 CPU
ps -o pid,pcpu,rss,comm -C ksmd

# 3. 看容器内存构成，先判断该优化哪一块
#    anon 高 → 堆/堆外；file 高 → page cache / 镜像层
cat /sys/fs/cgroup/<path>/memory.stat | grep -E "^(anon|file|kernel|shmem) "

# 4. 单进程 PSS，用于实验前后对比
grep -E "^(Rss|Pss|Private_Clean|Private_Dirty)" /proc/<pid>/smaps_rollup

# 5. 关闭并解除合并（注意：unmerge 期间会有 COW 抖动，别在高峰做）
echo 2 > /sys/kernel/mm/ksm/run
```

面试时如果被追问"怎么判断 KSM 值不值"，可以这样答：

> 看三个数：`pages_sharing - pages_shared` 给出的节省页数、ksmd 的 CPU 占比、以及 `pages_volatile` 的增速。节省页数 × 页大小 / (ksmd CPU 秒) 就是"每 CPU 秒换多少内存"。如果这个比值还不如扩容便宜，就别开；如果开了以后 `pages_unshared` 一直涨，说明在空转，立刻关。

---

## 十、面试追问

**Q1：KSM 和 `use_zero_pages` 什么关系？**
`use_zero_pages=1` 时，全零页可以被合并到内核的共享零页（而不是在 stable tree 里存一份普通的零页）。它省的是"大量未使用但已分配的零页"，常见于虚拟机 RAM 刚分配还没被 guest 写过的部分。但前提仍然是扫描能覆盖到那块 VMA，且写入会触发 COW。

**Q2：为什么 KSM 要两轮才合并？**
第一轮只是"候选"，第二轮确认内容仍一致才 promote 到 stable tree。这样可以避免合并"刚初始化完就被改写"的页，减少无意义的 COW；代价是延迟一轮扫描周期才生效——这也是为什么"刚开 KSM 看不到效果"。

**Q3：`max_page_sharing` 为什么要限制？**
一个物理页被成千上万个映射共享，rmap 链会变得很长；一旦发生 unmerge 或页回收，内核要遍历整条链，延迟和锁竞争都会爆炸。限制 256 是在"合并收益"和"反向映射成本"之间取平衡。

**Q4：KSM 能替代 swap 吗？**
不能。swap 换的是"冷页到磁盘"，KSM 换的是"重复页合并"。它们可以叠加（KSM 减少换出量），但 KSM 不能解决内存不足，只是把"相同"变成"共享"。而且 KSM 对冷热页没有感知，它在扫描时也不知道这页会不会被用到。

**Q5：容器里读 `pages_sharing` 为什么不准？**
KSM 完全是节点级（全局）的，sysfs 也是节点级的；容器看到的数字是全机器的，不归属到某个 cgroup。要做容器级评估，只能用 `smaps_rollup` 的 PSS 做前后对比，或者干脆在单机实验环境里单实例验证。

---

## 结语

KSM 是一个设计得非常干净的内核特性：**两棵树、两次确认、COW 兜底**。但它在 Java 场景的适用面很窄——不是它不好，而是 JVM 的内存从来不是"多份完全相同的 4KB 匿名页"这种形态。

真正要省 Java 容器的内存，优先级应该是：

1. 先把堆算清楚（`MaxRAMPercentage`、堆外、Metaspace、线程栈）；
2. 再压堆内对象（缓存上限、对象复用、避免大 `byte[]` 常驻）；
3. 镜像层与 page cache 共享本来就是共享的，别重复建设；
4. 最后才考虑 KSM 这种"用 CPU 换密度"的手段，并且只在同构 VM/沙箱场景里用。

**把它当银弹的人，最后都会在 `pages_unshared` 上看到自己浪费的 CPU。**
