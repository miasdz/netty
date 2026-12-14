# PoolChunk块管理

<cite>
**本文档引用的文件**
- [PoolChunk.java](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java)
- [PoolArena.java](file://buffer/src/main/java/io/netty/buffer/PoolArena.java)
- [PoolSubpage.java](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java)
- [SizeClasses.java](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java)
- [PooledByteBufAllocator.java](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java)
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

## 简介
本文聚焦 Netty 的池化内存分配器中“块”（PoolChunk）的管理机制，系统阐述页（page）与子页面（subpage）的概念、位图（bitmap）空闲块查找与偏移计算、handle 编码解码、生命周期管理以及与 PoolArena 的协作。文档兼顾初学者理解与高级开发者调优需求，提供可视化图表和关键路径说明。

## 项目结构
Netty 的池化内存分配相关代码集中在 buffer 模块：
- PoolChunk：负责一个 chunk 内的 run 与 subpage 分配、回收、合并等核心逻辑
- PoolSubpage：管理小块（subpage）的位图与元素分配
- SizeClasses：定义尺寸类、页索引映射、对齐策略
- PoolArena：协调多个 PoolChunkList、统计信息、创建/销毁 Chunk
- PooledByteBufAllocator：对外暴露分配接口，配置对齐、页大小、chunk 大小等

```mermaid
graph TB
Allocator["PooledByteBufAllocator"] --> Arena["PoolArena"]
Arena --> ChunkList["PoolChunkList(多队列)"]
ChunkList --> Chunk["PoolChunk"]
Chunk --> Subpage["PoolSubpage(位图)"]
Chunk --> Run["Run(页集合)"]
Arena --> Metrics["统计指标上报"]
```

[本图为概念性结构示意，不直接对应具体源码行]

## 核心组件
- PoolChunk：维护 runsAvailMap、runsAvail（按页数量分桶的优先队列）、subpages 数组；通过 handle 的位域编码表示 run/subpage 的状态与位置；支持 splitLargeRun、collapseRuns 等算法实现高效碎片整理。
- PoolSubpage：使用 long[] bitmap 管理固定大小元素的分配与释放，维护 nextAvail 加速查找，并通过链表挂接到 PoolArena 的小块池中。
- SizeClasses：生成尺寸类表、页索引表、size->index 查找表，并处理 directMemoryCacheAlignment 对齐。
- PoolArena：根据 sizeIdx 选择 small/normal/huge 分支，维护多个 PoolChunkList（qInit/q000/q025/q050/q075/q100），负责新建/回收 Chunk 及统计。

章节来源
- [PoolChunk.java:29-137](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L29-L137)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)

## 架构总览
下图展示从用户申请到最终分配的调用链路与数据流转：

```mermaid
sequenceDiagram
participant App as "应用"
participant Alloc as "PooledByteBufAllocator"
participant Arena as "PoolArena"
participant CList as "PoolChunkList"
participant Chunk as "PoolChunk"
participant Sub as "PoolSubpage"
App->>Alloc : allocate(reqCapacity)
Alloc->>Arena : allocate(cache, buf, reqCapacity)
Arena->>Arena : sizeClass.size2SizeIdx()
alt small
Arena->>CList : tcacheAllocateSmall(...)
CList->>Chunk : allocate(buf, reqCapacity, sizeIdx, cache)
Chunk->>Sub : allocateSubpage(sizeIdx, head)
Sub-->>Chunk : handle(subpage)
Chunk-->>Arena : initBufWithSubpage(...)
else normal
Arena->>CList : tcacheAllocateNormal(...)
CList->>Chunk : allocate(...)
Chunk->>Chunk : allocateRun(runSize)
Chunk-->>Arena : initBuf(...)
else huge
Arena->>Arena : allocateHuge(...)
end
Arena-->>App : PooledByteBuf
```

图示来源
- [PoolArena.java:129-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L235)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolSubpage.java:64-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L64-L112)

## 详细组件分析

### 1) 页（page）与子页面（subpage）的概念区分
- page：最小可分配单位，由 pageSize 决定，run 是若干连续 page 的集合
- subpage：将 run 进一步切分为固定大小的 elemSize 单元，用位图管理每个单元的占用状态
- 在 PoolChunk 中，run 与 subpage 共用一个 long 类型的 handle，通过位域标记 isUsed、isSubpage、runOffset、size(pages)、bitmapIdx

图示：handle 位布局
```mermaid
flowchart TD
A["handle(long)"] --> B["RUN_OFFSET_SHIFT<br/>runOffset(页偏移)"]
A --> C["SIZE_SHIFT<br/>runPages(页数)"]
A --> D["IS_USED_SHIFT<br/>是否已使用"]
A --> E["IS_SUBPAGE_SHIFT<br/>是否子页面"]
A --> F["BITMAP_IDX_BIT_LENGTH<br/>bitmapIdx(子页面内偏移)"]
```

章节来源
- [PoolChunk.java:76-100](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L76-L100)
- [PoolChunk.java:697-723](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L697-L723)

### 2) 位图（bitmap）管理机制与空闲块查找
- PoolSubpage 使用 long[] bitmap 存储元素占用情况，每 64 个元素用一个 long 位
- 分配时：
  - 优先使用 nextAvail 缓存的下标
  - 否则扫描 bitmap，找到第一个未置位的 bit，设置后返回
- 释放时：
  - 清除对应 bit，更新 nextAvail
  - 若全部释放则从 PoolArena 的小块池中移除（doNotDestroy=false）

关键流程（分配）
```mermaid
flowchart TD
Start(["allocate()"]) --> CheckAvail{"numAvail > 0 ?"}
CheckAvail --> |否| ReturnNeg["返回 -1"]
CheckAvail --> |是| GetNext["getNextAvail()"]
GetNext --> NextAvailOk{"nextAvail >= 0 ?"}
NextAvailOk --> |是| UseCached["使用缓存下标"]
NextAvailOk --> |否| Scan["findNextAvail() 扫描 bitmap"]
Scan --> Found{"找到空闲位?"}
Found --> |否| RemoveFromPool["从池中移除"]
Found --> |是| SetBit["设置位图位"]
SetBit --> DecAvail["numAvail--"]
DecAvail --> Full{"numAvail == 0 ?"}
Full --> |是| RemoveFromPool
Full --> |否| ToHandle["toHandle(bitmapIdx)"]
ToHandle --> End(["返回 handle"])
```

章节来源
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolSubpage.java:173-206](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L173-L206)
- [PoolSubpage.java:208-215](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L208-L215)

### 3) 偏移量计算与内存布局优化
- runOffset(handle)：从 handle 提取 run 起始页偏移
- runPages(handle)：从 handle 提取 run 包含的页数
- runSize(pageShifts, handle)：run 字节长度 = runPages << pageShifts
- 子页面 offset 计算：offset = (runOffset << pageShifts) + bitmapIdx * elemSize

章节来源
- [PoolChunk.java:697-703](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L697-L703)
- [PoolChunk.java:617-628](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L617-L628)

### 4) handle 的编码/解码与 isSubpage 判断
- isSubpage(handle)：检查 IS_SUBPAGE_SHIFT 位
- isUsed(handle)：检查 IS_USED_SHIFT 位
- toRunHandle(runOffset, runPages, inUsed)：构造 run 的 handle
- toHandle(bitmapIdx)：构造 subpage 的 handle（含 isUsed、isSubpage 标志）

章节来源
- [PoolChunk.java:709-723](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L709-L723)
- [PoolChunk.java:600-604](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L600-L604)
- [PoolSubpage.java:208-215](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L208-L215)

### 5) 分配算法：run 与 subpage
- allocateRun(runSize)：
  - 根据 pages 计算 pageIdx
  - 在 runsAvail 中找到合适队列（best-fit）
  - 取出最小 offset 的 run，splitLargeRun 拆分出剩余部分插入可用区
- allocateSubpage(sizeIdx, head)：
  - calculateRunSize(sizeIdx) 计算合适的 run 大小（满足最大元素数约束）
  - 分配 run 后初始化 PoolSubpage 并加入 subpages 数组

章节来源
- [PoolChunk.java:370-399](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L370-L399)
- [PoolChunk.java:401-424](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L401-L424)
- [PoolChunk.java:473-491](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L473-L491)

### 6) 回收与合并：collapseRuns
- free(handle, normCapacity, nioBuffer)：
  - 若是 subpage，先尝试归还给 PoolSubpage；若完全释放则从 subpages 数组清空
  - 对 run 执行 collapsePast/collapseNext 合并相邻空闲 run
  - 将合并后的 run 标记为未使用并插入 runsAvail
  - 回收 ByteBuffer 副本至 cachedNioBuffers

章节来源
- [PoolChunk.java:500-546](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L500-L546)
- [PoolChunk.java:548-598](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L548-L598)

### 7) 生命周期管理：创建、分配、回收、销毁
- 创建：
  - PoolArena.newChunk(...) 创建 PoolChunk，初始插入整个 chunk 为一个 run
- 分配：
  - PoolArena.allocate(...) -> PoolChunkList -> PoolChunk.allocate(...)
- 回收：
  - PoolArena.free(...) -> PoolChunk.free(...) -> PoolChunkList.free(...)
  - 若无法再复用，则 destroyChunk(...)
- 销毁：
  - HeapArena.destroyChunk(...) 保留一个 chunk 用于复用
  - DirectArena.destroyChunk(...) 直接 clean 释放

章节来源
- [PoolArena.java:216-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L216-L235)
- [PoolArena.java:237-290](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L237-L290)
- [PoolArena.java:699-705](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L699-L705)
- [PoolArena.java:771-774](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L771-L774)

### 8) 与 PoolArena 的协作关系
- parent 引用：PoolChunk 持有 arena 引用，用于访问 sizeClass、smallSubpagePools 等
- chunkList 集成：PoolChunk.parent 指向所属 PoolChunkList，free 时回退到 list 进行分级管理
- 统计信息上报：PoolArena 维护 allocations/deallocations、activeBytes、numActiveChunks 等指标

章节来源
- [PoolChunk.java:152-196](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L152-L196)
- [PoolArena.java:43-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L43-L113)
- [PoolArena.java:394-573](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L394-L573)

### 9) 内存对齐与缓存友好设计
- directMemoryCacheAlignment：
  - PooledByteBufAllocator 校验并调整 pageSize 使其为 alignment 的整数倍
  - SizeClasses.alignSizeIfNeeded 对 size 做向上对齐
  - DirectArena 在分配 direct buffer 时额外分配 alignment 空间并使用 PlatformDependent.alignDirectBuffer 对齐 base/mem
- 好处：减少 CPU 缓存行伪共享，提升 SIMD/向量化读取效率

章节来源
- [PooledByteBufAllocator.java:282-307](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L282-L307)
- [SizeClasses.java:382-389](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L382-L389)
- [PoolArena.java:735-764](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L735-L764)

### 10) 性能优化技巧
- 批量操作：
  - runsAvail 按页数量分桶，best-fit 快速定位
  - PoolSubpage.nextAvail 缓存最近可用下标，避免全量扫描
- 内存预分配：
  - PoolArena 维护多个 PoolChunkList，按需创建新 chunk，减少频繁分配
  - HeapArena 保留一个已销毁 chunk 以复用
- GC 优化：
  - PoolChunk.cachedNioBuffers 缓存 ByteBuffer 副本，降低对象创建频率
  - LongAdder 统计活跃字节与分配计数，减少锁竞争

章节来源
- [PoolChunk.java:185-190](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L185-L190)
- [PoolChunk.java:542-546](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L542-L546)
- [PoolSubpage.java:169-180](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L169-L180)
- [PoolArena.java:699-705](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L699-L705)

## 依赖关系分析
```mermaid
classDiagram
class PooledByteBufAllocator {
+directMemoryCacheAlignment
+allocate(...)
}
class PoolArena {
+sizeClass
+smallSubpagePools
+allocate(...)
+free(...)
+newChunk(...)
+destroyChunk(...)
}
class PoolChunkList {
+allocate(...)
+free(...)
}
class PoolChunk {
+arena
+runsAvailMap
+runsAvail
+subpages
+allocate(...)
+free(...)
+initBuf(...)
}
class PoolSubpage {
+bitmap
+elemSize
+allocate()
+free(...)
}
class SizeClasses {
+size2SizeIdx(...)
+sizeIdx2size(...)
+normalizeSize(...)
}
PooledByteBufAllocator --> PoolArena : "创建/配置"
PoolArena --> PoolChunkList : "维护多队列"
PoolChunkList --> PoolChunk : "分配/回收"
PoolChunk --> PoolSubpage : "管理 subpage"
PoolArena --> SizeClasses : "尺寸映射"
PoolChunk --> SizeClasses : "页索引/大小映射"
```

图示来源
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)

章节来源
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)

## 性能考量
- 时间复杂度
  - 分配 run：O(log k) 或近似 O(1)（best-fit 分桶 + 优先队列）
  - 分配 subpage：O(1) 均摊（nextAvail 缓存 + 位图扫描）
  - 回收合并：O(m) m 为相邻 run 数量
- 空间开销
  - runsAvailMap 记录首尾页偏移，便于合并
  - subpages 数组按 runOffset 索引，避免哈希冲突
- 并发安全
  - runsAvailLock 保护 runsAvail 与 freeBytes
  - PoolSubpage 通过 head.lock() 保护小块池链表
- 对齐与缓存
  - directMemoryCacheAlignment 提升 SIMD/缓存命中
  - cachedNioBuffers 减少 GC 压力

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - 分配失败（返回 -1）：检查 runsAvail 是否为空、freeBytes 是否不足
  - 碎片过多：观察 collapseRuns 是否有效合并相邻 run
  - 对齐异常：确认 directMemoryCacheAlignment 为 2 的幂且平台支持
- 诊断要点
  - 查看 PoolArena 的 numActiveChunks、numActiveBytes 等指标
  - 检查 PoolChunk.usage() 与 freeBytes
  - 验证 SizeClasses 的 size2SizeIdx 与 normalizeSize 是否符合预期

章节来源
- [PoolArena.java:394-573](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L394-L573)
- [PoolChunk.java:297-323](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L297-L323)
- [PooledByteBufAllocator.java:282-307](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L282-L307)

## 结论
PoolChunk 通过 run/subpage 双层抽象、位图与分桶优先队列的高效组合，实现了高吞吐、低延迟的内存分配。配合 SizeClasses 的尺寸映射与 PoolArena 的多队列管理，既保证了碎片可控，又提升了缓存友好性与 GC 友好性。对于高性能网络服务，合理配置 directMemoryCacheAlignment、pageSize、maxOrder 等参数，并结合监控指标持续调优，可获得更稳定的性能表现。