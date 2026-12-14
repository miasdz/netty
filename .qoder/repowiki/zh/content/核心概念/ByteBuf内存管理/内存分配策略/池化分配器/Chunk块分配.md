# Chunk块分配

<cite>
**本文档引用的文件**
- [PoolChunk.java](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java)
- [PoolArena.java](file://buffer/src/main/java/io/netty/buffer/PoolArena.java)
- [PoolSubpage.java](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java)
- [PoolThreadCache.java](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java)
- [SizeClasses.java](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java)
- [PoolChunkList.java](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本技术文档聚焦 Netty 的 Chunk 块分配机制，深入解析 PoolChunk 的核心架构与实现细节。内容涵盖：
- Chunk 的内存布局、位图管理、空闲空间追踪
- SizeClasses 的大小类别划分与 Chunk 分配策略
- Chunk 的层次结构与分类管理（PoolChunkList）
- 分配算法、内存对齐、碎片整理（合并连续空闲 Run）
- 与 PoolArena 的协作关系、线程缓存优化
- 内存映射、零拷贝、生命周期管理与泄漏检测

面向初学者解释概念与重要性，为高级开发者提供底层实现细节与调优技巧。

## 项目结构
Netty 缓冲池相关代码位于 buffer 模块中，核心类包括：
- PoolChunk：负责 Chunk 内部 Run/Subpage 的分配与回收
- PoolSubpage：小对象子页的位图管理
- PoolArena：按大小类别调度 Chunk 列表，协调分配/释放
- PoolThreadCache：线程级缓存，减少锁竞争
- SizeClasses：大小类别表与归一化逻辑
- PoolChunkList：按使用率分级的 Chunk 链表

```mermaid
graph TB
subgraph "缓冲池层"
Arena["PoolArena<br/>大小类别调度"]
Cache["PoolThreadCache<br/>线程缓存"]
end
subgraph "Chunk 管理层"
List["PoolChunkList<br/>按使用率分级"]
Chunk["PoolChunk<br/>Run/Subpage 分配"]
Subpage["PoolSubpage<br/>位图管理"]
end
subgraph "尺寸分类"
Sizes["SizeClasses<br/>大小类别/对齐/归一化"]
end
Cache --> Arena
Arena --> List
List --> Chunk
Chunk --> Subpage
Arena --> Sizes
Chunk --> Sizes
```

图表来源
- [PoolArena.java:129-223](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L223)
- [PoolChunkList.java:99-127](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L99-L127)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [SizeClasses.java:316-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L316-L343)

章节来源
- [PoolArena.java:129-223](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L223)
- [PoolChunkList.java:99-127](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L99-L127)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [SizeClasses.java:316-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L316-L343)

## 核心组件
- PoolChunk：维护 Chunk 的 Run 集合、Subpage 数组、空闲 Run 优先级队列和位图索引；负责 Run 的拆分与合并、Subpage 的分配与回收、ByteBuffer 复用缓存。
- PoolSubpage：以位图管理固定大小的元素槽位，支持快速查找可用槽位并维护可用计数与链表状态。
- PoolArena：根据 SizeClasses 将请求归一化为 sizeIdx，选择 Small/Normal/Huge 路径；维护多个 PoolChunkList（按使用率分级），协调新建/销毁 Chunk。
- PoolThreadCache：线程本地缓存 Small/Normal 两类区域，降低锁竞争；在阈值触发时裁剪缓存。
- SizeClasses：生成大小类别表、页大小映射、查找表，并提供 size2SizeIdx、normalizeSize、pages2pageIdx 等关键方法。
- PoolChunkList：按 minUsage/maxUsage 阈值维护 Chunk 链表，支持 allocate/free 时的迁移与销毁。

章节来源
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)
- [PoolThreadCache.java:44-103](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L103)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)
- [PoolChunkList.java:30-72](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L30-L72)

## 架构总览
下图展示从用户申请到最终分配的完整流程，以及各组件之间的交互关系。

```mermaid
sequenceDiagram
participant App as "应用"
participant Cache as "PoolThreadCache"
participant Arena as "PoolArena"
participant List as "PoolChunkList"
participant Chunk as "PoolChunk"
participant Sub as "PoolSubpage"
App->>Cache : 申请缓冲区(容量)
Cache->>Cache : 选择Small/Normal缓存
alt 命中缓存
Cache-->>App : 返回已初始化Buffer
else 未命中
Cache->>Arena : allocate(cache, buf, reqCapacity)
Arena->>Arena : sizeClass.size2SizeIdx(reqCapacity)
alt Small
Arena->>List : tcacheAllocateSmall(...)
List->>Chunk : allocate(buf, reqCapacity, sizeIdx, cache)
Chunk->>Sub : allocate() (位图)
Sub-->>Chunk : handle
Chunk-->>List : initBufWithSubpage(...)
List-->>Cache : 完成
else Normal
Arena->>List : tcacheAllocateNormal(...)
List->>Chunk : allocateRun(runSize)
Chunk-->>List : handle
List-->>Cache : initBuf(...)
else Huge
Arena->>Arena : allocateHuge(...)
Arena-->>Cache : 直接返回非池化Buffer
end
Cache-->>App : 返回已初始化Buffer
end
```

图表来源
- [PoolThreadCache.java:146-169](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L146-L169)
- [PoolArena.java:135-148](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L135-L148)
- [PoolArena.java:150-223](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L150-L223)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)

## 详细组件分析

### PoolChunk：内存布局、Run 与 Subpage
- 内存布局
  - Chunk 由若干 Run 组成，每个 Run 是连续的 Page 集合；小于页大小的分配走 Subpage 路径。
  - 初始时整个 Chunk 作为一个空闲 Run 插入 runsAvailMap 与 runsAvail 队列。
- Handle 编码
  - 使用 long 类型编码 runOffset、size、isUsed、isSubpage、bitmapIdx，便于快速判断与定位。
- 空闲 Run 管理
  - runsAvailMap：记录每个 Run 的首尾页偏移到 handle 的映射。
  - runsAvail：按页数分桶的 IntPriorityQueue，按 offset 升序保证优先分配低地址段。
- 分配算法
  - allocateRun：根据 pages2pageIdx 找到合适队列，取最小 offset 的 Run，必要时 splitLargeRun 拆分尾部剩余部分。
  - allocateSubpage：计算 runSize（页大小与元素大小的最小公倍数约束），分配 Run 后创建 PoolSubpage 并调用其 allocate。
- 回收与碎片整理
  - free：若为 Subpage，先归还至 PoolSubpage；随后 collapsePast/collapseNext 合并相邻空闲 Run，更新 runsAvail 与 runsAvailMap，增加 freeBytes。
- ByteBuffer 缓存
  - cachedNioBuffers：复用 ByteBuffer 包装以减少 GC 压力。

```mermaid
flowchart TD
Start(["allocateRun(runSize)"]) --> Pages["计算需要页数 pages = runSize >> pageShifts"]
Pages --> FindQ["runFirstBestFit(pageIdx) 找到合适队列"]
FindQ --> |无可用| ReturnNeg["返回 -1"]
FindQ --> |有可用| Poll["从队列取出 handle"]
Poll --> Split{"是否需要拆分?"}
Split --> |是| InsertTail["insertAvailRun(availOffset, remPages, availRun)"]
InsertTail --> MarkUsed["标记 isUsed=1"]
Split --> |否| MarkUsed
MarkUsed --> UpdateFree["freeBytes -= runSize"]
UpdateFree --> End(["返回 handle"])
```

图表来源
- [PoolChunk.java:370-399](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L370-L399)
- [PoolChunk.java:439-462](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L439-L462)

章节来源
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolChunk.java:370-399](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L370-L399)
- [PoolChunk.java:439-462](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L439-L462)
- [PoolChunk.java:500-546](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L500-L546)
- [PoolChunk.java:548-598](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L548-L598)

### PoolSubpage：位图管理与小块分配
- 数据结构
  - bitmap[]：long 数组表示槽位占用情况，每 64 位一个槽。
  - nextAvail：最近可用索引缓存，加速查找。
  - numAvail/maxNumElems：可用槽数与最大槽数。
- 分配
  - allocate：通过 getNextAvail/findNextAvail 找到第一个空闲位，置位并更新 numAvail；当 numAvail==0 时从池中移除。
- 回收
  - free：清除位，恢复 nextAvail；当 numAvail 回到 maxNumElems 且存在其他 Subpage 时，从池中移除以便整页回收。

```mermaid
flowchart TD
S(["allocate()"]) --> CheckAvail{"numAvail > 0 ?"}
CheckAvail --> |否| Fail["返回 -1"]
CheckAvail --> |是| GetIdx["getNextAvail() / findNextAvail()"]
GetIdx --> SetBit["设置位图对应位"]
SetBit --> DecAvail{"numAvail == 0 ?"}
DecAvail --> |是| RemoveFromPool["removeFromPool()"]
DecAvail --> |否| Done(["返回 handle"])
RemoveFromPool --> Done
```

图表来源
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolSubpage.java:118-151](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L118-L151)
- [PoolSubpage.java:173-206](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L173-L206)

章节来源
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolSubpage.java:118-151](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L118-L151)
- [PoolSubpage.java:173-206](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L173-L206)

### SizeClasses：大小类别与归一化
- 设计目标
  - 将任意容量归一化为 sizeIdx，支持 Small/Normal 两级分类，并为页大小对齐与查找表优化。
- 关键方法
  - size2SizeIdx：容量→sizeIdx，包含对齐与查找表优化。
  - normalizeSize：容量→对齐后的 size，用于 Huge 分配。
  - pages2pageIdx/pages2pageIdxFloor：页数→页大小类别索引，供 Run 分桶使用。
- 表结构
  - sizeIdx2sizeTab、pageIdx2sizeTab、size2idxTab：预计算表加速查询。

```mermaid
flowchart TD
A(["size2SizeIdx(size)"]) --> Zero{"size == 0 ?"}
Zero --> |是| Ret0["返回 0"]
Zero --> |否| Align["对齐 directMemoryCacheAlignment"]
Align --> Lookup{"size <= lookupMaxSize ?"}
Lookup --> |是| UseTable["size2idxTab[...] 查表"]
Lookup --> |否| Calc["log2 + group/delta 计算"]
UseTable --> Ret(["返回 sizeIdx"])
Calc --> Ret
```

图表来源
- [SizeClasses.java:316-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L316-L343)
- [SizeClasses.java:345-380](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L345-L380)
- [SizeClasses.java:391-412](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L391-L412)

章节来源
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)
- [SizeClasses.java:316-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L316-L343)
- [SizeClasses.java:345-380](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L345-L380)
- [SizeClasses.java:391-412](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L391-L412)

### PoolChunkList：按使用率分级管理
- 分级策略
  - 每个 PoolChunkList 维护 minUsage/maxUsage 区间，基于 freeMinThreshold/freeMaxThreshold 决定 Chunk 的迁移或销毁。
- 分配与释放
  - allocate：遍历链表尝试分配，若 freeBytes <= freeMinThreshold 则迁移到 nextList。
  - free：释放后若 freeBytes > freeMaxThreshold 则迁移到 prevList，否则留在当前链；若无法迁移则销毁 Chunk。

```mermaid
flowchart TD
A(["allocate(buf, reqCapacity, sizeIdx, threadCache)"]) --> Norm["normCapacity = sizeIdx2size(sizeIdx)"]
Norm --> CapCheck{"normCapacity > maxCapacity ?"}
CapCheck --> |是| ReturnFalse["返回 false"]
CapCheck --> |否| Loop["遍历链表 cur"]
Loop --> TryAlloc{"cur.allocate(...) ?"}
TryAlloc --> |是| Threshold{"freeBytes <= freeMinThreshold ?"}
Threshold --> |是| MoveNext["remove(cur); nextList.add(cur)"]
Threshold --> |否| ReturnTrue["返回 true"]
TryAlloc --> |否| NextCur["cur = cur.next"]
NextCur --> Loop
Loop --> |结束| ReturnFalse
```

图表来源
- [PoolChunkList.java:99-127](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L99-L127)
- [PoolChunkList.java:119-154](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L119-L154)

章节来源
- [PoolChunkList.java:30-72](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L30-L72)
- [PoolChunkList.java:99-127](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L99-L127)
- [PoolChunkList.java:119-154](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L119-L154)

### PoolArena：调度与协作
- 大小类别调度
  - 根据 sizeIdx 选择 Small/Normal/Huge 路径；Small 走 smallSubpagePools 链表，Normal 走 PoolChunkList 链，Huge 直接非池化分配。
- 分配流程
  - tcacheAllocateSmall/tcacheAllocateNormal：优先线程缓存，未命中则进入 Arena 锁保护下的正常分配。
  - allocateNormal：依次尝试 q050/q025/q000/qInit/q075，失败则 newChunk 并加入 qInit。
- 释放流程
  - free：对 unpooled 直接销毁；否则尝试加入线程缓存，未命中则 freeChunk，可能触发 Chunk 销毁。

```mermaid
classDiagram
class PoolArena {
+allocate(cache, buf, reqCapacity)
+tcacheAllocateSmall(...)
+tcacheAllocateNormal(...)
+allocateNormal(...)
+allocateHuge(...)
+free(chunk, nioBuffer, handle, normCapacity, cache)
+freeChunk(...)
}
class PoolChunkList {
+allocate(...)
+free(...)
}
class PoolChunk {
+allocate(...)
+allocateRun(...)
+allocateSubpage(...)
+free(...)
}
class PoolSubpage {
+allocate()
+free(head, bitmapIdx)
}
PoolArena --> PoolChunkList : "调度"
PoolChunkList --> PoolChunk : "分配/释放"
PoolChunk --> PoolSubpage : "子页管理"
```

图表来源
- [PoolArena.java:129-223](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L223)
- [PoolArena.java:237-290](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L237-L290)
- [PoolChunkList.java:99-127](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L99-L127)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)

章节来源
- [PoolArena.java:129-223](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L223)
- [PoolArena.java:237-290](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L237-L290)

### PoolThreadCache：线程级缓存
- 缓存维度
  - smallSubPageHeapCaches/smallSubPageDirectCaches：Small 子页缓存
  - normalHeapCaches/normalDirectCaches：Normal 缓存
- 分配与回收
  - allocateSmall/allocateNormal：优先从对应缓存获取，未命中返回 false。
  - add：将释放的 Chunk/handle 入队，超过阈值时 trim 裁剪。
- 生命周期
  - free：线程退出时统一释放缓存条目，避免资源泄漏。

章节来源
- [PoolThreadCache.java:44-103](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L103)
- [PoolThreadCache.java:146-169](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L146-L169)
- [PoolThreadCache.java:175-187](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L175-L187)
- [PoolThreadCache.java:203-229](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L203-L229)
- [PoolThreadCache.java:328-472](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L328-L472)

## 依赖关系分析
- PoolArena 依赖 SizeClasses 进行容量归一化与索引映射。
- PoolChunk 依赖 SizeClasses 的 pages2pageIdx 进行 Run 分桶。
- PoolChunkList 依赖 PoolArena 的 lock 与 destroyChunk 接口。
- PoolThreadCache 依赖 PoolArena 的 freeChunk 与 SizeClasses 的 size2SizeIdx。

```mermaid
graph LR
Sizes["SizeClasses"] --> Arena["PoolArena"]
Sizes --> Chunk["PoolChunk"]
Arena --> List["PoolChunkList"]
List --> Chunk
Chunk --> Sub["PoolSubpage"]
Cache["PoolThreadCache"] --> Arena
```

图表来源
- [SizeClasses.java:316-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L316-L343)
- [PoolArena.java:135-148](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L135-L148)
- [PoolChunkList.java:99-127](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L99-L127)
- [PoolThreadCache.java:175-187](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L175-L187)

章节来源
- [SizeClasses.java:316-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L316-L343)
- [PoolArena.java:135-148](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L135-L148)
- [PoolChunkList.java:99-127](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L99-L127)
- [PoolThreadCache.java:175-187](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L175-L187)

## 性能考量
- 位图与查找表
  - PoolSubpage 使用 long 位图与 nextAvail 缓存，O(1) 近似查找；SizeClasses 预计算表加速 size2SizeIdx 与 pages2pageIdx。
- 锁粒度
  - PoolChunk 使用 ReentrantLock 保护 runsAvail 操作；PoolArena 使用细粒度 head.lock 保护 smallSubpagePools 链表。
- 线程缓存
  - PoolThreadCache 显著减少锁竞争，按需 trim 控制内存占用。
- 内存对齐与零拷贝
  - DirectArena 支持 directMemoryCacheAlignment，提升 SIMD/零拷贝效率；cachedNioBuffers 复用 ByteBuffer 降低 GC。
- 碎片整理
  - collapsePast/collapseNext 合并相邻空闲 Run，提高大块分配命中率。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - 频繁扩容：检查 PoolChunkList 的 minUsage/maxUsage 配置是否合理，确保足够多的空闲 Run。
  - 内存泄漏：确认 PoolThreadCache.free 被调用；启用泄漏检测工具（如 PooledByteBufAllocator 的 LeakDetector）。
  - 高锁竞争：观察 smallSubpagePools 的 head.lock 热点，考虑调整 small 类别数量或增大线程缓存。
- 诊断要点
  - 查看 PoolArena.numActiveChunks/numActiveBytes 监控活跃 Chunk 与字节数。
  - 检查 PoolChunk.usage() 与 freeBytes 分布，评估碎片程度。
  - 关注 PoolSubpage.numAvailable 与 doNotDestroy 标志，判断子页回收时机。

章节来源
- [PoolArena.java:546-573](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L546-L573)
- [PoolChunk.java:297-323](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L297-L323)
- [PoolSubpage.java:217-241](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L217-L241)

## 结论
Netty 的 Chunk 块分配机制通过 SizeClasses 精确分类、PoolChunk 高效 Run/Subpage 管理、PoolChunkList 按使用率分级、以及 PoolThreadCache 线程级缓存，实现了高性能、低竞争的内存分配与回收。理解其内存布局、位图管理、碎片整理与对齐策略，有助于在实际项目中调优内存使用效率与稳定性。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 示例流程参考
  - 创建与分配：参见 PoolArena.allocate → PoolChunkList.allocate → PoolChunk.allocate/run/subpage 初始化。
  - 回收与合并：参见 PoolChunk.free → collapsePast/collapseNext → insertAvailRun。
  - 线程缓存：参见 PoolThreadCache.add/trim/free。

章节来源
- [PoolArena.java:129-223](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L223)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolChunk.java:500-546](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L500-L546)
- [PoolThreadCache.java:175-187](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L175-L187)
- [PoolThreadCache.java:203-229](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L203-L229)