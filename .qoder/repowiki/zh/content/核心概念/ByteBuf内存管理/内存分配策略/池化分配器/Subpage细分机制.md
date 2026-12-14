# Subpage细分机制

<cite>
**本文引用的文件**   
- [PoolSubpage.java](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java)
- [SizeClasses.java](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java)
- [PoolChunk.java](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java)
- [PoolArena.java](file://buffer/src/main/java/io/netty/buffer/PoolArena.java)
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
本技术文档聚焦于 Netty 的 Subpage 细分机制，深入解析 PoolSubpage 的核心架构与实现细节。内容涵盖：
- 子页的内存划分、精细粒度分配、位图索引管理
- SizeClasses 的大小类别定义与不同容量范围的分配策略
- Subpage 的分配算法、内存对齐处理、碎片最小化策略
- Subpage 的创建、分配、回收流程示例（以代码路径引用方式）
- Subpage 与 PoolChunk 的协作关系及小对象分配的内存效率提升
- 内存布局优化、访问性能提升、缓存友好性设计
- 生命周期管理、内存统计与性能监控

面向初学者解释 Subpage 的概念与设计目的；为高级开发者提供底层实现细节和优化策略。

## 项目结构
Netty 的堆外内存池在 buffer 模块中实现，关键类位于 io.netty.buffer 包下：
- PoolArena：按大小类别组织小块（Small）和常规（Normal）分配，维护 smallSubpagePools 链表头数组
- PoolChunk：管理一块连续内存，维护 run 列表、subpages 表，负责 run 的分配/合并与 subpage 的协调
- PoolSubpage：对单个 run 进行细粒度划分，使用位图记录每个元素的占用状态
- SizeClasses：计算并缓存大小类别、查找表、对齐规则等

```mermaid
graph TB
A["PoolArena<br/>按大小类别组织分配"] --> B["PoolChunk<br/>run + subpages 管理"]
B --> C["PoolSubpage<br/>位图细分元素"]
A --> D["SizeClasses<br/>大小类别/对齐/查找表"]
B --> D
```

**图表来源**
- [PoolArena.java:115-186](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L115-L186)
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)

**章节来源**
- [PoolArena.java:115-186](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L115-L186)
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)

## 核心组件
- PoolSubpage：表示一个 run 的子页，内部使用 long[] 位图记录元素占用，维护 nextAvail 快速定位空闲槽，支持 allocate/free 操作，并通过双向链表挂接到 PoolArena 的 smallSubpagePools 对应 sizeIdx 的头节点
- SizeClasses：生成大小类别表、sizeIdx2sizeTab、pageIdx2sizeTab、size2idxTab 等查找表，提供 size2SizeIdx、normalizeSize、pages2pageIdx 等方法，统一对齐与归一化逻辑
- PoolChunk：维护 runsAvailMap/runsAvail 队列，负责 run 的分配/拆分/合并，以及 subpage 的创建与释放；持有 subpages 数组映射 runOffset -> PoolSubpage
- PoolArena：根据 sizeIdx 决定走 Small 或 Normal 分支；Small 分支通过 smallSubpagePools[sizeIdx] 的双向链表头获取可用 subpage，必要时新建 subpage 并调用 PoolChunk.allocateSubpage

**章节来源**
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)
- [SizeClasses.java:81-414](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L414)
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)
- [PoolArena.java:115-257](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L115-L257)

## 架构总览
Subpage 细分机制的整体流程如下：
- 分配入口：PoolArena.allocate 根据 sizeIdx 判断 Small/Normal/Huge
- Small 分支：优先从 smallSubpagePools[sizeIdx] 的链表头取已有 subpage；若无则进入 PoolChunk.allocateSubpage 分配新 run 并创建 PoolSubpage
- PoolSubpage.allocate 使用位图与 nextAvail 快速返回 bitmapIdx，构造 handle 回传给 PoolChunk.initBufWithSubpage
- PoolChunk.initBufWithSubpage 根据 runOffset 与 bitmapIdx 计算实际偏移，初始化 PooledByteBuf
- 回收：PoolChunk.free 先尝试将 subpage 归还到 PoolSubpage.free；若 subpage 完全空闲且非唯一，则标记 doNotDestroy=false 并从 pool 移除；随后合并相邻 run 并更新 freeBytes

```mermaid
sequenceDiagram
participant Caller as "调用方"
participant Arena as "PoolArena"
participant Chunk as "PoolChunk"
participant Sub as "PoolSubpage"
Caller->>Arena : allocate(cache, buf, reqCapacity)
Arena->>Arena : sizeClass.size2SizeIdx(reqCapacity)
alt sizeIdx <= smallMaxSizeIdx
Arena->>Arena : tcacheAllocateSmall(...)
Arena->>Arena : 检查 smallSubpagePools[sizeIdx].next
alt 有可用 subpage
Arena->>Sub : allocate()
Sub-->>Arena : handle(bitmapIdx)
Arena->>Chunk : initBufWithSubpage(buf, ..., handle, ...)
Chunk-->>Caller : 成功
else 无可用 subpage
Arena->>Chunk : allocateSubpage(sizeIdx, head)
Chunk->>Chunk : calculateRunSize(sizeIdx)
Chunk->>Chunk : allocateRun(runSize)
Chunk->>Sub : new PoolSubpage(head, chunk, pageShifts, runOffset, runSize, elemSize)
Sub-->>Chunk : allocate()
Chunk-->>Arena : handle
Arena->>Chunk : initBufWithSubpage(...)
Chunk-->>Caller : 成功
end
else sizeIdx >= nSizes
Arena->>Arena : allocateHuge(...)
else Normal
Arena->>Chunk : allocateRun(...)
Chunk-->>Caller : 成功
end
```

**图表来源**
- [PoolArena.java:129-186](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L186)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolChunk.java:473-491](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L473-L491)
- [PoolSubpage.java:64-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L64-L112)

## 详细组件分析

### PoolSubpage：子页细分与位图索引
- 数据结构
  - chunk：所属 PoolChunk
  - elemSize：元素大小（由 SizeClasses 归一化）
  - pageShifts/runOffset/runSize：页位移、run 起始页偏移、run 页数
  - bitmap[]：long 数组位图，每 64 个元素用一个 long 位
  - maxNumElems：最大元素数 = runSize / elemSize
  - nextAvail：最近一次可用的 bitmapIdx 缓存，加速分配
  - numAvail：当前可用元素计数
  - prev/next：双向链表指针，挂接至 smallSubpagePools[sizeIdx] 的头节点
  - doNotDestroy：是否允许销毁（当 subpage 被回收时置 false）
- 分配算法 allocate()
  - 若 numAvail == 0 或 !doNotDestroy，直接返回 -1
  - 通过 getNextAvail() 获取 bitmapIdx；若 < 0 说明状态异常，抛出断言
  - 设置位图对应位为 1，numAvail--；若 numAvail == 0，从 pool 移除
  - 返回 toHandle(bitmapIdx)，handle 编码了 runOffset、pages、isUsed、isSubpage、bitmapIdx
- 回收算法 free(head, bitmapIdx)
  - 清除位图对应位，setNextAvail(bitmapIdx)
  - numAvail++；若从 0 变为 > 0，重新加入 pool
  - 若 numAvail == maxNumElems 且不是唯一项，则 doNotDestroy=false 并从 pool 移除
- 位图扫描 findNextAvail()/findNextAvail0()
  - 遍历 bitmap[]，找到第一个 ~bits != 0 的 long，再逐位扫描找到最低 0 位
  - 保证 val < maxNumElems，避免越界
- 句柄编码 toHandle()
  - 将 runOffset、pages、isUsed、isSubpage、bitmapIdx 组合成 long handle，便于后续解码

```mermaid
flowchart TD
Start(["allocate()"]) --> CheckAvail{"numAvail > 0 且 doNotDestroy?"}
CheckAvail --> |否| ReturnNeg["返回 -1"]
CheckAvail --> |是| GetNext["getNextAvail()"]
GetNext --> NextValid{"bitmapIdx >= 0?"}
NextValid --> |否| RemoveInvalid["removeFromPool() 并断言失败"]
NextValid --> |是| SetBit["设置位图对应位"]
SetBit --> DecAvail["numAvail--"]
DecAvail --> IsZero{"numAvail == 0?"}
IsZero --> |是| RemoveFromPool["removeFromPool()"]
IsZero --> |否| EndAlloc["返回 toHandle(bitmapIdx)"]
RemoveFromPool --> EndAlloc
```

**图表来源**
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolSubpage.java:169-206](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L169-L206)
- [PoolSubpage.java:208-215](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L208-L215)

**章节来源**
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)

### SizeClasses：大小类别与对齐策略
- 目标
  - 生成 sizeClasses 表，包含 index、log2Group、log2Delta、nDelta、isMultiPageSize、isSubPage、log2DeltaLookup
  - 构建查找表：sizeIdx2sizeTab、pageIdx2sizeTab、size2idxTab
  - 提供 size2SizeIdx、normalizeSize、pages2pageIdx 等方法
- 关键常量
  - LOG2_QUANTUM=4：最小粒度 1<<4=16 字节
  - LOG2_SIZE_CLASS_GROUP=2：每组 4 个类别
  - LOG2_MAX_LOOKUP_SIZE=12：查找表覆盖的最大 log2 尺寸
- 类别生成
  - 第一组 nDelta 从 0 开始，后续组 nDelta 从 1 开始
  - size = (1 << log2Group) + (nDelta << log2Delta)
  - isSubPage 判定：log2Size < pageShifts + LOG2_SIZE_CLASS_GROUP
  - isMultiPageSize 判定：size 是否为 pageSize 的整数倍
- 查找表
  - sizeIdx2sizeTab：index -> 对齐后的 size
  - pageIdx2sizeTab：pageIdx -> 对齐后的 size（仅多页类别）
  - size2idxTab：size -> index（size <= lookupMaxSize）
- 对齐
  - alignSizeIfNeeded：按 directMemoryCacheAlignment 向上对齐

```mermaid
classDiagram
class SizeClasses {
+int pageSize
+int pageShifts
+int chunkSize
+int directMemoryCacheAlignment
+int nSizes
+int nSubpages
+int nPSizes
+int lookupMaxSize
+int smallMaxSizeIdx
+sizeIdx2size(int) int
+size2SizeIdx(int) int
+normalizeSize(int) int
+pages2pageIdx(int) int
}
```

**图表来源**
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)
- [SizeClasses.java:275-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L275-L343)
- [SizeClasses.java:382-412](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L382-L412)

**章节来源**
- [SizeClasses.java:81-414](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L414)

### PoolChunk：run 管理与 subpage 协作
- run 管理
  - runsAvailMap：runOffset -> handle
  - runsAvail：IntPriorityQueue[]，按 pages 分组，按 offset 排序
  - insertAvailRun/removeAvailRun：维护首尾页偏移映射
  - splitLargeRun：按需拆分 run，尾部剩余作为新 avail run
  - collapseRuns/collapsePast/collapseNext：回收时合并相邻空闲 run
- subpage 协作
  - allocateSubpage：计算 runSize（基于 LCM 与 maxElements），分配 run，创建 PoolSubpage 并插入 subpages[runOffset]
  - initBufWithSubpage：根据 runOffset 与 bitmapIdx 计算偏移，初始化 PooledByteBuf
  - free：先尝试 subpage.free；若完全空闲且非唯一，则 doNotDestroy=false 并从 pool 移除；随后合并 run 并更新 freeBytes

```mermaid
flowchart TD
AllocStart(["allocate(buf, reqCapacity, sizeIdx)"]) --> SmallCheck{"sizeIdx <= smallMaxSizeIdx?"}
SmallCheck --> |是| TryHead["smallSubpagePools[sizeIdx].head.next"]
TryHead --> HasSub{"head.next != head?"}
HasSub --> |是| UseSub["nextSub.allocate() -> handle"]
UseSub --> InitSub["initBufWithSubpage(...)"]
HasSub --> |否| NewSub["allocateSubpage(sizeIdx, head)"]
NewSub --> RunAlloc["calculateRunSize -> allocateRun"]
RunAlloc --> CreateSub["new PoolSubpage(...)"]
CreateSub --> SubAlloc["subpage.allocate()"]
SubAlloc --> InitSub
SmallCheck --> |否| NormalRun["allocateRun(runSize)"]
NormalRun --> InitRun["initBuf(...)"]
InitSub --> Done(["返回 true"])
InitRun --> Done
```

**图表来源**
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolChunk.java:473-491](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L473-L491)
- [PoolChunk.java:617-628](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L617-L628)

**章节来源**
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)

### PoolArena：Small/Normal/Huge 分流与统计
- 分流逻辑
  - sizeIdx <= smallMaxSizeIdx：Small 分支，优先 smallSubpagePools[sizeIdx]
  - sizeIdx < nSizes：Normal 分支，走 run 分配
  - sizeIdx >= nSizes：Huge 分支，直接 unpooled chunk
- Small 分支
  - tcacheAllocateSmall：先尝试线程缓存；否则同步 smallSubpagePools[sizeIdx].head，若有可用 subpage 则直接分配；否则进入 allocateNormal
- 统计
  - incSmallAllocation：Small 分配计数
  - activeBytesHuge/deallocationsHuge：Huge 分配统计

**章节来源**
- [PoolArena.java:115-257](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L115-L257)

## 依赖关系分析
- PoolArena 依赖 SizeClasses 进行 sizeIdx 计算与归一化
- PoolChunk 依赖 SizeClasses 计算 runSize、pages2pageIdx、sizeIdx2size
- PoolSubpage 依赖 PoolChunk 提供的 runOffset/pageShifts/runSize 信息，并通过 handle 编码与解码与 PoolChunk 交互
- PoolSubpage 通过双向链表挂接到 PoolArena.smallSubpagePools[sizeIdx] 的头节点

```mermaid
graph LR
SizeClasses --> PoolArena
SizeClasses --> PoolChunk
PoolArena --> PoolChunk
PoolChunk --> PoolSubpage
PoolArena --> PoolSubpage
```

**图表来源**
- [PoolArena.java:115-186](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L115-L186)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)

**章节来源**
- [PoolArena.java:115-257](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L115-L257)
- [PoolChunk.java:138-740](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L740)
- [PoolSubpage.java:26-301](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L301)
- [SizeClasses.java:81-414](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L414)

## 性能考量
- 位图扫描优化
  - nextAvail 缓存最近可用索引，减少 findNextAvail 的扫描开销
  - 位图按 64 位 long 分组，~bits != 0 快速跳过全 1 的块
- 对齐与归一化
  - SizeClasses.alignSizeIfNeeded 确保 directMemoryCacheAlignment 对齐，减少跨行访问与伪共享
  - normalizeSize 将请求大小归一到最接近的类别，降低碎片
- 碎片最小化
  - PoolChunk.splitLargeRun 保留尾部 run 供后续分配
  - PoolChunk.collapseRuns 合并相邻空闲 run，提高大块可用性
- 缓存友好性
  - PoolChunk.cachedNioBuffers 复用 ByteBuffer 容器，减少 GC 压力
  - PoolSubpage 的位图紧凑存储，局部性好

[本节为通用性能指导，不直接分析具体文件]

## 故障排查指南
- 常见错误
  - allocate() 返回 -1：可能 numAvail == 0 或 doNotDestroy=false，检查 subpage 是否已被回收
  - 断言失败：getNextAvail() 返回 < 0 但 numAvail > 0，说明位图与 numAvail 不一致，需检查 free() 是否正确清位
  - subpage 未从 pool 移除：free() 后 numAvail == maxNumElems 且非唯一项，应 doNotDestroy=false 并 removeFromPool
- 诊断步骤
  - 打印 PoolSubpage.toString() 查看 runOffset/maxNumElems/numAvail/elemSize
  - 检查 PoolChunk.free 中 subpage.free 返回值与 doNotDestroy 标志
  - 确认 SizeClasses.normalizeSize 与 size2SizeIdx 的一致性

**章节来源**
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolSubpage.java:118-151](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L118-L151)
- [PoolChunk.java:500-546](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L500-L546)

## 结论
Subpage 细分机制通过 PoolSubpage 的位图索引与 nextAvail 缓存，实现了小对象的精细粒度分配；SizeClasses 提供统一的类别与对齐策略；PoolChunk 负责 run 的分配/拆分/合并以及与 subpage 的协作。该设计在保证高并发安全的同时，显著提升了小对象分配的内存效率与访问性能，并通过合并空闲 run 与对齐策略有效抑制碎片。对于初学者，理解“run -> subpage -> element”的层次关系是关键；对于高级开发者，关注 handle 编码、位图扫描优化与对齐策略是实现高性能的关键点。

[本节为总结，不直接分析具体文件]

## 附录
- 代码示例路径（以源码路径引用方式）
  - 创建 subpage：PoolChunk.allocateSubpage -> new PoolSubpage(head, chunk, pageShifts, runOffset, runSize, elemSize)
    - 参考：[PoolChunk.java:473-491](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L473-L491)
  - 分配 subpage：PoolSubpage.allocate -> toHandle(bitmapIdx)
    - 参考：[PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
  - 初始化 ByteBuf：PoolChunk.initBufWithSubpage -> buf.init(...)
    - 参考：[PoolChunk.java:617-628](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L617-L628)
  - 回收 subpage：PoolChunk.free -> subpage.free(head, bitmapIdx)
    - 参考：[PoolChunk.java:500-546](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L500-L546)
  - 大小类别计算：SizeClasses.size2SizeIdx/normalizeSize
    - 参考：[SizeClasses.java:316-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L316-L343)
    - 参考：[SizeClasses.java:392-412](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L392-L412)