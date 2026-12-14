# ByteBuf内存管理

<cite>
**本文档引用的文件**
- [ByteBuf.java](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java)
- [AbstractByteBuf.java](file://buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java)
- [Unpooled.java](file://buffer/src/main/java/io/netty/buffer/Unpooled.java)
- [PooledByteBufAllocator.java](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java)
- [PoolArena.java](file://buffer/src/main/java/io/netty/buffer/PoolArena.java)
- [PoolChunk.java](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java)
- [PoolSubpage.java](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java)
- [PoolThreadCache.java](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java)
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
本技术文档围绕 Netty 的 ByteBuf 内存管理机制展开，面向初学者与高级开发者。内容涵盖：
- ByteBuf 接口设计理念、堆内存与直接内存的差异
- 池化分配器 PooledByteBufAllocator 的实现原理与内存池结构
- 缓冲区复用策略、引用计数机制与内存泄漏防护
- 复合缓冲区的使用方式
- 内存优化技巧、性能调优参数与监控指标
- 通过架构图与流程图帮助理解底层实现细节

## 项目结构
Netty buffer 模块中，与 ByteBuf 内存管理相关的核心类位于 io.netty.buffer 包下。关键文件包括：
- 抽象与接口层：ByteBuf、AbstractByteBuf
- 非池化创建工具：Unpooled
- 池化分配器与线程缓存：PooledByteBufAllocator、PoolThreadCache
- 内存池与分块管理：PoolArena、PoolChunk、PoolSubpage

```mermaid
graph TB
subgraph "缓冲层"
BB["ByteBuf<br/>抽象接口"]
ABB["AbstractByteBuf<br/>通用实现"]
UP["Unpooled<br/>非池化工具"]
end
subgraph "分配器层"
PBA["PooledByteBufAllocator<br/>池化分配器"]
PTC["PoolThreadCache<br/>线程本地缓存"]
end
subgraph "内存池层"
PA["PoolArena<br/>堆/直接内存池"]
PC["PoolChunk<br/>分块管理"]
PSP["PoolSubpage<br/>子页位图"]
end
BB --> ABB
UP --> ABB
PBA --> PTC
PBA --> PA
PA --> PC
PC --> PSP
```

**图表来源**
- [ByteBuf.java:248-800](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L248-L800)
- [AbstractByteBuf.java:47-800](file://buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java#L47-L800)
- [Unpooled.java:73-800](file://buffer/src/main/java/io/netty/buffer/Unpooled.java#L73-L800)
- [PooledByteBufAllocator.java:38-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L800)
- [PoolArena.java:35-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L800)
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)

**章节来源**
- [ByteBuf.java:248-800](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L248-L800)
- [AbstractByteBuf.java:47-800](file://buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java#L47-L800)
- [Unpooled.java:73-800](file://buffer/src/main/java/io/netty/buffer/Unpooled.java#L73-L800)
- [PooledByteBufAllocator.java:38-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L800)
- [PoolArena.java:35-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L800)
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)

## 核心组件
- ByteBuf：提供统一的字节缓冲抽象，包含读写指针（readerIndex/writerIndex）、容量管理、派生视图（slice/duplicate）等能力。
- AbstractByteBuf：实现通用的索引校验、边界检查、扩容策略（ensureWritable）、标记/重置等逻辑。
- Unpooled：非池化的缓冲创建工具，支持从数组、ByteBuffer、字符串等包装或拷贝生成缓冲。
- PooledByteBufAllocator：池化分配器，维护堆/直接内存的 Arena 数组、线程本地缓存 PoolThreadCache，负责按大小分类分配与回收。
- PoolArena：Arena 将 ChunkList 链（qInit/q000/q025/q050/q075/q100）与 Small Subpage 池组织起来，协调小块与大块的分配与释放。
- PoolChunk：以“run”和“subpage”两级粒度管理一块连续内存，使用位图与优先队列进行空闲区间查找与合并。
- PoolSubpage：对小块（small）分配使用位图管理元素槽位，支持快速分配与回收。
- PoolThreadCache：线程本地缓存，减少跨线程竞争，按 small/normal 两类尺寸缓存已分配的 chunk 与 handle。

**章节来源**
- [ByteBuf.java:248-800](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L248-L800)
- [AbstractByteBuf.java:47-800](file://buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java#L47-L800)
- [Unpooled.java:73-800](file://buffer/src/main/java/io/netty/buffer/Unpooled.java#L73-L800)
- [PooledByteBufAllocator.java:38-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L800)
- [PoolArena.java:35-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L800)
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)
- [PoolThreadCache.java:44-500](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L500)

## 架构总览
下图展示从应用调用到内存池分配的完整流程，以及堆/直接内存的分发路径。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant Alloc as "PooledByteBufAllocator"
participant Cache as "PoolThreadCache"
participant Arena as "PoolArena"
participant Chunk as "PoolChunk"
participant Sub as "PoolSubpage"
App->>Alloc : 申请缓冲(初始容量, 最大容量)
Alloc->>Cache : 获取线程本地缓存
Cache-->>Alloc : 返回缓存对象
Alloc->>Arena : allocate(cache, buf, reqCapacity)
alt 小对象(small)
Arena->>Cache : allocateSmall(...)
Cache-->>Arena : 命中则初始化buf并返回
opt 未命中
Arena->>Sub : 从subpage池分配handle
Sub-->>Arena : handle
Arena->>Chunk : initBufWithSubpage(...)
Chunk-->>Arena : 完成
end
else 普通对象(normal)
Arena->>Cache : allocateNormal(...)
Cache-->>Arena : 命中则初始化buf并返回
opt 未命中
Arena->>Chunk : allocateRun(...)
Chunk-->>Arena : handle
Arena->>Chunk : initBuf(...)
Chunk-->>Arena : 完成
end
else 超大对象(huge)
Arena->>Chunk : newUnpooledChunk(...)
Chunk-->>Arena : 完成
end
Alloc-->>App : 返回PooledByteBuf
```

**图表来源**
- [PooledByteBufAllocator.java:383-412](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L383-L412)
- [PoolArena.java:129-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L235)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolThreadCache.java:146-169](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L146-L169)

## 详细组件分析

### ByteBuf 接口设计与内存布局
- 设计要点：
  - 统一抽象：屏蔽底层堆数组与直接内存差异，提供一致的读写 API。
  - 双指针模型：readerIndex 与 writerIndex 将缓冲划分为可丢弃区、可读区、可写区三段。
  - 派生视图：slice/duplicate/readSlice 等提供零拷贝视图，配合 retained 系列方法控制引用计数。
  - 类型安全：大量 get/set 重载覆盖基本类型与端序（LE/BE）。
- 内存布局示意（概念图）：
```mermaid
flowchart TD
Start(["缓冲布局"]) --> Discardable["可丢弃字节<br/>[0..readerIndex)"]
Discardable --> Readable["可读字节<br/>[readerIndex..writerIndex)"]
Readable --> Writable["可写字节<br/>[writerIndex..capacity)"]
Writable --> End(["结束"])
```

**章节来源**
- [ByteBuf.java:32-247](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L32-L247)
- [ByteBuf.java:248-800](file://buffer/src/main/java/io/netty/buffer/ByteBuf.java#L248-L800)

### AbstractByteBuf 通用实现与索引管理
- 索引校验与边界检查：提供 checkIndexBounds、checkReadableBytes0 等方法确保 readerIndex/writerIndex 合法。
- 扩容策略：ensureWritable 计算目标容量，必要时调用 alloc().calculateNewCapacity 并按 2 的幂对齐。
- 标记/重置：markReaderIndex/markWriterIndex/resetReaderIndex/resetWriterIndex 支持回溯。
- 数据操作：get/set 系列方法委托给具体实现的 _get*/_set*，保证热路径最小开销。

```mermaid
flowchart TD
Entry(["ensureWritable(min)"]) --> Check["检查是否已有足够空间"]
Check --> |是| ReturnOK["直接返回"]
Check --> |否| Calc["计算新容量(对齐到2的幂)"]
Calc --> Cap["调用 capacity(newCapacity)"]
Cap --> Exit(["完成"])
```

**图表来源**
- [AbstractByteBuf.java:279-335](file://buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java#L279-L335)

**章节来源**
- [AbstractByteBuf.java:47-800](file://buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java#L47-L800)

### Unpooled 非池化缓冲创建
- 用途：快速创建固定容量的堆缓冲或直接缓冲；包装现有 byte[]、ByteBuffer、String 等。
- 特点：不经过池化，适合一次性或低频使用场景；支持 copiedBuffer 深拷贝与 wrappedBuffer 零拷贝视图。

**章节来源**
- [Unpooled.java:73-800](file://buffer/src/main/java/io/netty/buffer/Unpooled.java#L73-L800)

### PooledByteBufAllocator 池化分配器
- 核心职责：
  - 维护 heapArenas 与 directArenas 两个 Arena 数组，按 leastUsedArena 选择负载最低的 Arena。
  - 线程本地缓存 PoolThreadLocalCache 为每个线程提供 PoolThreadCache，减少锁竞争。
  - 系统属性驱动默认值：pageSize、maxOrder、numHeapArenas、numDirectArenas、cache 大小等。
- 分配入口：newHeapBuffer/newDirectBuffer 委托给对应 Arena.allocate。

```mermaid
classDiagram
class PooledByteBufAllocator {
+heapArenas
+directArenas
+threadCache
+chunkSize
+metric()
+newHeapBuffer(initial,max)
+newDirectBuffer(initial,max)
+trimCurrentThreadCache()
}
class PoolThreadLocalCache {
+initialValue()
+onRemoval()
-leastUsedArena()
}
class PoolArena {
+allocate(cache,buf,req)
+free(chunk,nio,handle,norm,cache)
+reallocate(buf,newCap)
}
PooledByteBufAllocator --> PoolThreadLocalCache : "持有"
PooledByteBufAllocator --> PoolArena : "管理多个"
```

**图表来源**
- [PooledByteBufAllocator.java:38-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L800)
- [PoolArena.java:35-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L800)

**章节来源**
- [PooledByteBufAllocator.java:38-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L800)

### PoolArena 内存池与分块链表
- 分块链表：qInit/q000/q025/q050/q075/q100 按占用率分级，便于在回收时提升或降级。
- 小块分配：smallSubpagePools 按 sizeIdx 维护双向循环链表头，分配时先尝试线程缓存，再走 subpage。
- 大对象处理：huge 分配直接 newUnpooledChunk，不走缓存。
- 统计与度量：记录 allocations/deallocations、active bytes、chunk 数量等。

```mermaid
flowchart TD
AStart(["allocate(reqCapacity)"]) --> SizeIdx["sizeClass.size2SizeIdx(req)"]
SizeIdx --> Small{"<= smallMax?"}
Small --> |是| TcacheSmall["tcacheAllocateSmall(...)"]
Small --> |否| Normal{"< nSizes?"}
Normal --> |是| TcacheNormal["tcacheAllocateNormal(...)"]
Normal --> |否| Huge["allocateHuge(...)"]
TcacheSmall --> Done(["完成"])
TcacheNormal --> Done
Huge --> Done
```

**图表来源**
- [PoolArena.java:129-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L235)

**章节来源**
- [PoolArena.java:35-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L800)

### PoolChunk 分块管理与 Run/Subpage
- 数据结构：
  - runsAvailMap：记录可用 run 的首尾页偏移到 handle 的映射。
  - runsAvail：按页数分桶的优先队列，按 offset 升序排列，保证优先分配低地址。
  - subpages：按 runOffset 索引的子页对象数组。
- 分配算法：
  - 小对象：若 subpage 池有可用项则直接分配，否则 allocateSubpage 计算 runSize 并分配 run。
  - 大对象：allocateRun 找到合适 run，splitLargeRun 拆分剩余部分回 runsAvail。
- 释放与合并：free 后 collapsePast/collapseNext 合并相邻空闲 run，更新 freeBytes。

```mermaid
flowchart TD
CStart(["allocate(buf,req,sizeIdx)"]) --> IsSmall{"sizeIdx <= smallMax?"}
IsSmall --> |是| TrySub["尝试subpage池"]
TrySub --> |命中| InitSub["initBufWithSubpage(...)"]
TrySub --> |未命中| AllocSub["allocateSubpage(sizeIdx)"]
AllocSub --> InitSub
IsSmall --> |否| AllocRun["allocateRun(runSize)"]
AllocRun --> InitRun["initBuf(...)"]
InitSub --> CEnd(["完成"])
InitRun --> CEnd
```

**图表来源**
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolChunk.java:473-491](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L473-L491)
- [PoolChunk.java:500-546](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L500-L546)

**章节来源**
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)

### PoolSubpage 小块位图管理
- 位图表示：long[] bitmap 按 64 位为一组，记录元素槽位的占用情况。
- 分配：getNextAvail 快速定位下一个可用槽位，更新 numAvail 并在满时移出 pool。
- 释放：free 复位位图，若全部空闲且池中还有其他 subpage，则从池移除以便后续回收。

```mermaid
flowchart TD
SStart(["allocate()"]) --> Avail{"numAvail > 0 ?"}
Avail --> |否| Fail(["返回-1"])
Avail --> |是| Next["getNextAvail()"]
Next --> SetBit["设置位图位"]
SetBit --> Dec["numAvail--"]
Dec --> Full{"numAvail == 0 ?"}
Full --> |是| Remove["removeFromPool()"]
Full --> |否| Done(["完成"])
Remove --> Done
```

**图表来源**
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolSubpage.java:118-151](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L118-L151)

**章节来源**
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)

### PoolThreadCache 线程本地缓存
- 目的：为每条线程维护 small/normal 两类缓存，降低跨线程锁竞争。
- 行为：
  - allocateSmall/allocateNormal 优先从缓存取，未命中再回退到 Arena。
  - add 将释放的 chunk/handle 入队，超过阈值触发 trim 回收。
  - free 在线程退出或 finalizer 时清理缓存，归还资源。

```mermaid
flowchart TD
TStart(["allocateSmall/Normal"]) --> Hit{"缓存命中?"}
Hit --> |是| Init["initBuf(...)"]
Hit --> |否| Fallback["回退到 Arena.allocate"]
Init --> TDone(["完成"])
Fallback --> TDone
```

**图表来源**
- [PoolThreadCache.java:146-169](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L146-L169)
- [PoolThreadCache.java:175-187](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L175-L187)
- [PoolThreadCache.java:203-229](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L203-L229)

**章节来源**
- [PoolThreadCache.java:44-500](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L500)

## 依赖关系分析
- 耦合关系：
  - PooledByteBufAllocator 依赖 PoolThreadLocalCache 与 PoolArena 数组。
  - PoolArena 依赖 PoolChunkList 链与 smallSubpagePools。
  - PoolChunk 依赖 PoolSubpage 与 runsAvail 结构。
  - PoolThreadCache 依赖 MemoryRegionCache 子类（SubPage/Normal）。
- 外部依赖：
  - PlatformDependent 用于 Unsafe/DirectBuffer 能力检测与内存拷贝。
  - ResourceLeakDetector 用于泄漏检测。

```mermaid
graph LR
PBA["PooledByteBufAllocator"] --> PTC["PoolThreadCache"]
PBA --> PA["PoolArena"]
PA --> PC["PoolChunk"]
PC --> PSP["PoolSubpage"]
PTC --> MRC["MemoryRegionCache"]
```

**图表来源**
- [PooledByteBufAllocator.java:38-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L800)
- [PoolArena.java:35-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L800)
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)
- [PoolThreadCache.java:44-500](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L500)

**章节来源**
- [PooledByteBufAllocator.java:38-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L800)
- [PoolArena.java:35-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L800)
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)
- [PoolThreadCache.java:44-500](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L500)

## 性能考量
- 堆内存 vs 直接内存：
  - 堆缓冲（byte[]）由 GC 管理，易用但存在额外拷贝成本。
  - 直接缓冲（Direct ByteBuffer）避免 JVM 与内核间拷贝，适合网络 I/O，需关注 DirectMemory 上限与对齐。
- 池化优势：
  - 减少频繁分配/释放带来的 GC 压力与锁竞争。
  - 线程本地缓存显著降低热点路径上的同步开销。
- 关键参数（可通过系统属性调整）：
  - pageSize、maxOrder、numHeapArenas、numDirectArenas
  - smallCacheSize、normalCacheSize、maxCachedBufferCapacity
  - cacheTrimInterval、cacheTrimIntervalMillis、useCacheForAllThreads
  - directMemoryCacheAlignment、disableCacheFinalizersForFastThreadLocalThreads
- 监控指标：
  - 活跃分配数、小块/普通/巨型分配与释放计数
  - 活跃字节数、被 pinned 的字节数（跟踪实际占用）
  - Arena/ChunkList 使用率与碎片情况

[本节为通用指导，无需列出具体文件来源]

## 故障排查指南
- 引用计数与释放：
  - 使用 retain/release 成对管理生命周期，避免提前释放导致 Use-After-Free。
  - 启用 ResourceLeakDetector 捕获潜在泄漏点。
- 常见问题：
  - IndexOutOfBoundsException：检查 readerIndex/writerIndex 边界与 ensureWritable 调用时机。
  - 内存增长过快：确认是否频繁 huge 分配或未正确 release；观察 activeBytesHuge 与 numActiveChunks。
  - 直接内存不足：调整 maxDirectMemory 或降低 directMemoryCacheAlignment。
- 诊断建议：
  - 使用 dumpStats 输出 Arena/ChunkList 状态。
  - 结合 JFR 事件（如开启 JfrEventRegistration）分析分配热点。

**章节来源**
- [AbstractByteBuf.java:47-800](file://buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java#L47-L800)
- [PooledByteBufAllocator.java:779-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L779-L800)

## 结论
Netty 的 ByteBuf 内存管理通过分层抽象与精细的池化策略，实现了高性能、低延迟的缓冲分配与复用。理解 ByteBuf 的设计、PooledByteBufAllocator 的 Arena/Chunk/Subpage 三级结构，以及 PoolThreadCache 的线程本地缓存机制，有助于在实际项目中做出合理的内存优化决策。结合监控指标与系统参数调优，可在高并发场景下获得稳定且高效的内存表现。

[本节为总结性内容，无需列出具体文件来源]

## 附录
- 示例路径（不展示代码内容，仅给出参考位置）：
  - 缓冲创建与读写：见 [Unpooled.java:101-149](file://buffer/src/main/java/io/netty/buffer/Unpooled.java#L101-L149)、[AbstractByteBuf.java:738-800](file://buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java#L738-L800)
  - 池化分配流程：见 [PooledByteBufAllocator.java:383-412](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L383-L412)、[PoolArena.java:129-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L235)
  - 释放与回收：见 [PoolArena.java:237-290](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L237-L290)、[PoolThreadCache.java:203-229](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L203-L229)

[本节为补充信息，无需列出具体文件来源]