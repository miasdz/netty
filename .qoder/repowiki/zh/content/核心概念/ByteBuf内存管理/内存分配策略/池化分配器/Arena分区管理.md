# Arena分区管理

<cite>
**本文档引用的文件**
- [PoolArena.java](file://buffer/src/main/java/io/netty/buffer/PoolArena.java)
- [PooledByteBufAllocator.java](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java)
- [PoolChunk.java](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java)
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
本文件面向Netty的内存分配器，聚焦于Arena分区管理机制。内容涵盖：
- PoolArena的核心架构与堆/直接内存两种实现的区别
- Arena初始化、选择策略与负载均衡
- Chunk管理与内存分配请求分发流程
- 生命周期管理、统计指标与监控
- 与PooledByteBufAllocator的关系及线程本地缓存集成
- 并发安全机制、锁优化与内存泄漏防护
- 配置选项与调优参数示例（以源码路径引用方式给出）

## 项目结构
Netty缓冲池相关代码位于buffer模块中，关键类包括：
- PooledByteBufAllocator：分配器入口，持有多个Arena数组和线程本地缓存
- PoolArena：抽象基类，定义分配/释放主流程，提供HeapArena/DirectArena两个具体实现
- PoolChunk：按页组织的大块内存，维护可用Run列表与子页PoolSubpage
- PoolSubpage：小块内存的子页位图管理
- PoolThreadCache：线程本地缓存，减少跨线程竞争
- SizeClasses：尺寸分类表，用于快速将容量映射到sizeIdx
- PoolChunkList：按使用率分桶的Chunk链表，支持自动迁移

```mermaid
graph TB
A["PooledByteBufAllocator"] --> B["PoolArena(抽象)"]
B --> C["HeapArena"]
B --> D["DirectArena"]
B --> E["PoolChunk"]
E --> F["PoolSubpage"]
B --> G["PoolChunkList"]
A --> H["PoolThreadCache"]
B --> I["SizeClasses"]
```

**图表来源**
- [PooledByteBufAllocator.java:190-340](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L190-L340)
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [PoolThreadCache.java:44-103](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L103)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)
- [PoolChunkList.java:30-72](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L30-L72)

**章节来源**
- [PooledByteBufAllocator.java:190-340](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L190-L340)
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)

## 核心组件
- PooledByteBufAllocator
  - 负责创建并持有heapArenas/directArenas数组
  - 通过leastUsedArena进行负载均衡选择
  - 维护PoolThreadLocalCache，为每个线程提供独立缓存
- PoolArena
  - 抽象分配器，封装allocate/free/reallocate等核心逻辑
  - 维护smallSubpagePools、多级PoolChunkList（qInit/q000/q025/q050/q075/q100）
  - 提供HeapArena/DirectArena两种实现，分别对应堆内存与直接内存
- PoolChunk
  - 管理一块连续内存，内部维护runsAvailMap/runsAvail（按大小分桶的优先队列）
  - 处理run分配/拆分/合并，以及subpage分配/回收
- PoolSubpage
  - 用位图管理小块内存的分配与释放
  - 维护空闲索引nextAvail加速查找
- PoolThreadCache
  - 线程本地缓存，包含small/normal两类缓存
  - 在add/allocate时尝试命中缓存，降低锁竞争
- SizeClasses
  - 生成sizeIdx与size的双向映射表，支持快速归一化与对齐
- PoolChunkList
  - 基于使用率的链表分桶，支持自动迁移与销毁

**章节来源**
- [PooledByteBufAllocator.java:190-340](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L190-L340)
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [PoolThreadCache.java:44-103](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L103)
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)
- [PoolChunkList.java:30-72](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L30-L72)

## 架构总览
下图展示从用户调用到最终分配的完整调用链，体现Arena、Chunk、Subpage与线程缓存的协作。

```mermaid
sequenceDiagram
participant App as "应用"
participant Alloc as "PooledByteBufAllocator"
participant Cache as "PoolThreadCache"
participant Arena as "PoolArena"
participant List as "PoolChunkList"
participant Chunk as "PoolChunk"
participant Sub as "PoolSubpage"
App->>Alloc : newHeapBuffer/newDirectBuffer(capacity)
Alloc->>Cache : get()
Cache-->>Alloc : 返回线程缓存
Alloc->>Arena : allocate(cache, capacity, maxCapacity)
Arena->>Arena : sizeClass.size2SizeIdx(capacity)
alt 小对象
Arena->>Cache : allocateSmall(...)
Cache-->>Arena : 命中则返回
Arena->>Arena : tcacheAllocateSmall(...)
Arena->>Arena : smallSubpagePools[sizeIdx]
opt 无空闲
Arena->>Arena : lock()
Arena->>List : allocate(...)
List->>Chunk : allocate(...)
Chunk->>Sub : allocateSubpage(...)
Sub-->>Chunk : handle
Chunk-->>Arena : initBufWithSubpage(...)
end
else 普通对象
Arena->>Cache : allocateNormal(...)
Cache-->>Arena : 命中则返回
Arena->>Arena : lock()
Arena->>List : allocate(...)
List->>Chunk : allocateRun(...)
Chunk-->>Arena : initBuf(...)
else 超大对象
Arena->>Arena : allocateHuge(...)
Arena->>Chunk : newUnpooledChunk(...)
Chunk-->>Arena : unpooled chunk
end
Arena-->>App : PooledByteBuf
```

**图表来源**
- [PooledByteBufAllocator.java:382-412](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L382-L412)
- [PoolArena.java:129-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L235)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolThreadCache.java:146-169](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L146-L169)

## 详细组件分析

### PoolArena：分配主流程与分桶策略
- 初始化
  - 构造smallSubpagePools数组，每个sizeIdx一个双向链表头
  - 构建多级PoolChunkList：qInit(0~25%)、q000(0~50%)、q025(25~75%)、q050(50~100%)、q075(75~100%)、q100(100%)
  - 维护chunkListMetrics用于监控
- 分配流程
  - 根据sizeClass.size2SizeIdx(reqCapacity)决定Small/Normal/Huge分支
  - Small/Normal先尝试线程缓存；未命中则进入Arena.lock()保护下的List.allocate()
  - 若所有List均失败，newChunk并加入qInit
  - Huge直接newUnpooledChunk，不走缓存
- 释放流程
  - free()区分unpooled与pooled；pooled尝试放回线程缓存，否则freeChunk()
  - freeChunk()委托给chunk.parent.free()，必要时destroyChunk()
- 统计与监控
  - 提供numAllocations/numDeallocations/numActiveBytes/numPinnedBytes等接口
  - 使用LongAdder与ReentrantLock保证并发安全

```mermaid
flowchart TD
Start(["allocate入口"]) --> SizeIdx["计算sizeIdx"]
SizeIdx --> Branch{"sizeIdx范围"}
Branch --> |Small| SmallPath["tcacheAllocateSmall"]
Branch --> |Normal| NormalPath["tcacheAllocateNormal"]
Branch --> |Huge| HugePath["allocateHuge"]
SmallPath --> TryCacheS["尝试线程缓存"]
TryCacheS --> |命中| ReturnS["返回"]
TryCacheS --> |未命中| LockS["lock()"]
LockS --> ListS["List.allocate()"]
ListS --> |成功| InitS["initBufWithSubpage"]
ListS --> |失败| NewChunkS["newChunk + qInit.add"]
NormalPath --> TryCacheN["尝试线程缓存"]
TryCacheN --> |命中| ReturnN["返回"]
TryCacheN --> |未命中| LockN["lock()"]
LockN --> ListN["List.allocate()"]
ListN --> |成功| InitN["initBuf"]
ListN --> |失败| NewChunkN["newChunk + qInit.add"]
HugePath --> Unpooled["newUnpooledChunk + activeBytesHuge++"]
InitS --> End(["完成"])
InitN --> End
NewChunkS --> End
NewChunkN --> End
Unpooled --> End
```

**图表来源**
- [PoolArena.java:129-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L235)
- [PoolArena.java:206-223](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L206-L223)
- [PoolArena.java:229-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L229-L235)

**章节来源**
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)
- [PoolArena.java:129-235](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L129-L235)
- [PoolArena.java:237-290](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L237-L290)
- [PoolArena.java:395-559](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L395-L559)

### HeapArena与DirectArena：堆内存与直接内存的差异
- HeapArena
  - isDirect()返回false
  - newChunk复用lastDestroyedChunk以减少GC压力
  - newByteBuf优先使用Unsafe版本以提升性能
  - memoryCopy使用System.arraycopy
- DirectArena
  - isDirect()返回true
  - newChunk/newUnpooledChunk支持directMemoryCacheAlignment对齐
  - destroyChunk通过CleanableDirectBuffer.clean()释放底层内存
  - memoryCopy优先使用PlatformDependent.copyMemory

```mermaid
classDiagram
class PoolArena {
+allocate(...)
+free(...)
+reallocate(...)
#newChunk(...)
#newUnpooledChunk(...)
#newByteBuf(...)
#memoryCopy(...)
#destroyChunk(...)
}
class HeapArena {
+isDirect() boolean
#newChunk(...)
#newUnpooledChunk(...)
#newByteBuf(...)
#memoryCopy(...)
#destroyChunk(...)
}
class DirectArena {
+isDirect() boolean
#newChunk(...)
#newUnpooledChunk(...)
#newByteBuf(...)
#memoryCopy(...)
#destroyChunk(...)
}
PoolArena <|-- HeapArena
PoolArena <|-- DirectArena
```

**图表来源**
- [PoolArena.java:662-721](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L662-L721)
- [PoolArena.java:723-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L723-L800)

**章节来源**
- [PoolArena.java:662-721](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L662-L721)
- [PoolArena.java:723-800](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L723-L800)

### PoolChunk：Run/Subpage管理与分配算法
- Run管理
  - runsAvailMap记录每个Run的首尾页偏移到handle的映射
  - runsAvail是IntPriorityQueue[]，按页数分桶，保证最小偏移优先
  - allocateRun()通过runFirstBestFit找到合适队列，splitLargeRun拆分剩余部分
- Subpage管理
  - allocateSubpage()计算runSize，分配run后创建PoolSubpage并插入subpages数组
  - free()合并相邻Run，更新freeBytes
- 统计与监控
  - usage()/freeBytes()/pinnedBytes()等接口
  - 可选trackPinnedMemory开关控制pinnedBytes统计

```mermaid
flowchart TD
A["allocate(buf, reqCapacity, sizeIdx)"] --> B{"sizeIdx <= smallMax?"}
B --> |是| C["获取smallSubpagePools[sizeIdx].head"]
C --> D{"head.next != head ?"}
D --> |是| E["从PoolSubpage.allocate()取handle"]
D --> |否| F["allocateSubpage(sizeIdx, head)"]
F --> G["calculateRunSize -> allocateRun(runSize)"]
G --> H["创建PoolSubpage并插入subpages"]
H --> E
E --> I["initBufWithSubpage(...)"]
B --> |否| J["allocateRun(runSize)"]
J --> K["splitLargeRun(handle, pages)"]
K --> L["initBuf(...)"]
I --> M["返回true"]
L --> M
```

**图表来源**
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolChunk.java:370-462](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L370-L462)
- [PoolChunk.java:473-491](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L473-L491)

**章节来源**
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolChunk.java:325-368](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L325-L368)
- [PoolChunk.java:370-462](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L370-L462)
- [PoolChunk.java:473-491](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L473-L491)
- [PoolChunk.java:500-598](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L500-L598)

### PoolSubpage：小块内存的位图分配
- 数据结构
  - bitmap[]按64位为一组，记录元素占用状态
  - nextAvail缓存最近可用索引，加速分配
- 分配/释放
  - allocate()通过getNextAvail()找到bitmapIdx，置位并更新numAvail
  - free()复位位，若全部释放则从pool移除或标记doNotDestroy=false以便后续回收

```mermaid
flowchart TD
S["allocate()"] --> T{"numAvail == 0 || !doNotDestroy ?"}
T --> |是| U["返回-1"]
T --> |否| V["getNextAvail()"]
V --> W{"bitmapIdx < 0 ?"}
W --> |是| X["removeFromPool() + 异常"]
W --> |否| Y["置位bitmap[q] |= 1<<r"]
Y --> Z{"numAvail == 0 ?"}
Z --> |是| AA["removeFromPool()"]
Z --> |否| AB["返回toHandle(bitmapIdx)"]
```

**图表来源**
- [PoolSubpage.java:90-112](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L112)
- [PoolSubpage.java:118-151](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L118-L151)

**章节来源**
- [PoolSubpage.java:26-85](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L26-L85)
- [PoolSubpage.java:90-151](file://buffer/src/main/java/io/netty/buffer/PoolSubpage.java#L90-L151)

### PoolThreadCache：线程本地缓存与负载均衡
- 初始化
  - 为small/normal两类分别创建direct/heap缓存数组
  - 增加arena.numThreadCaches计数
- 分配/回收
  - allocateSmall/allocateNormal尝试命中缓存
  - add()尝试将chunk/handle放入缓存，未满则立即回收Entry
  - trim()周期性清理低频使用的缓存
- 负载均衡
  - leastUsedArena()选择numThreadCaches最小的Arena，降低热点

```mermaid
sequenceDiagram
participant T as "线程"
participant C as "PoolThreadCache"
participant A as "PoolArena"
T->>C : allocateSmall/allocateNormal(...)
C->>C : cacheForSmall/Normal(...)
C->>C : MemoryRegionCache.allocate(...)
alt 命中
C-->>T : true
else 未命中
C-->>T : false
T->>A : 继续Arena分配
end
Note over C,A : 释放时add()尝试回缓存
```

**图表来源**
- [PoolThreadCache.java:146-169](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L146-L169)
- [PoolThreadCache.java:175-187](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L175-L187)
- [PooledByteBufAllocator.java:561-580](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L561-L580)

**章节来源**
- [PoolThreadCache.java:44-103](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L103)
- [PoolThreadCache.java:146-187](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L146-L187)
- [PooledByteBufAllocator.java:561-580](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L561-L580)

### SizeClasses：尺寸分类与对齐
- 生成sizeIdx与size的双向映射表
- 支持directMemoryCacheAlignment对齐
- 提供size2SizeIdx/normalizeSize/pages2pageIdx等快速查询

**章节来源**
- [SizeClasses.java:81-186](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L81-L186)
- [SizeClasses.java:316-343](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L316-L343)
- [SizeClasses.java:346-380](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L346-L380)
- [SizeClasses.java:392-412](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L392-L412)

### PoolChunkList：按使用率分桶与自动迁移
- 维护minUsage/maxUsage阈值，计算freeMinThreshold/freeMaxThreshold
- allocate()遍历链表，若chunk.freeBytes<=freeMinThreshold则迁移至nextList
- free()若chunk.freeBytes>freeMaxThreshold则迁移至prevList，直至销毁

**章节来源**
- [PoolChunkList.java:30-72](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L30-L72)
- [PoolChunkList.java:99-127](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L99-L127)
- [PoolChunkList.java:129-154](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L129-L154)
- [PoolChunkList.java:156-179](file://buffer/src/main/java/io/netty/buffer/PoolChunkList.java#L156-L179)

## 依赖关系分析
- PooledByteBufAllocator依赖PoolArena数组与PoolThreadLocalCache
- PoolArena依赖SizeClasses、PoolChunkList、PoolSubpage
- PoolChunk依赖PoolArena与PoolSubpage
- PoolThreadCache依赖MemoryRegionCache（内部类）与PoolArena

```mermaid
graph LR
PBA["PooledByteBufAllocator"] --> PA["PoolArena"]
PA --> SC["SizeClasses"]
PA --> PCL["PoolChunkList"]
PA --> PS["PoolSubpage"]
PA --> PC["PoolChunk"]
PC --> PS
PBA --> PTC["PoolThreadCache"]
```

**图表来源**
- [PooledByteBufAllocator.java:190-340](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L190-L340)
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)
- [PoolChunk.java:138-224](file://buffer/src/main/java/io/netty/buffer/PoolChunk.java#L138-L224)
- [PoolThreadCache.java:44-103](file://buffer/src/main/java/io/netty/buffer/PoolThreadCache.java#L44-L103)

**章节来源**
- [PooledByteBufAllocator.java:190-340](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L190-L340)
- [PoolArena.java:35-113](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L35-L113)

## 性能考量
- 线程本地缓存
  - 通过PoolThreadCache减少跨线程锁竞争，提升分配/释放吞吐
- 分桶与迁移
  - PoolChunkList按使用率分桶，避免频繁扫描，提高命中率
- 对齐与归一化
  - SizeClasses对directMemoryCacheAlignment进行对齐，减少CPU缓存行浪费
- 统计开销
  - pinnedBytes统计可通过系统属性关闭，降低额外开销

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - 分配失败：检查sizeIdx是否超出范围，确认PoolChunkList是否有可用Chunk
  - 内存泄漏：关注numActiveBytes/numPinnedBytes增长，确保及时释放
  - 直接内存对齐错误：校验directMemoryCacheAlignment是否为2的幂且不超过pageSize
- 诊断方法
  - 使用dumpStats()输出各Arena与ChunkList的使用情况
  - 开启JFR事件（如启用）观察分配/释放热点

**章节来源**
- [PooledByteBufAllocator.java:779-800](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L779-L800)
- [PoolArena.java:395-559](file://buffer/src/main/java/io/netty/buffer/PoolArena.java#L395-L559)

## 结论
Arena分区管理通过多层抽象与精细的分桶策略，实现了高并发下的高效内存分配。HeapArena与DirectArena的差异体现在底层内存管理与对齐策略上。结合线程本地缓存与SizeClasses的快速映射，整体性能得到显著提升。合理配置Arena数量、页面大小、最大阶数与对齐参数，可进一步优化不同场景下的表现。

[本节为总结，不直接分析具体文件]

## 附录
- 配置选项与调优参数（以源码路径引用）
  - 默认Arena数量与页面大小：见静态初始化块
    - [PooledByteBufAllocator.java:68-185](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L68-L185)
  - 构造函数参数说明（nHeapArena/nDirectArena/pageSize/maxOrder/smallCacheSize/normalCacheSize/useCacheForAllThreads/directMemoryCacheAlignment）
    - [PooledByteBufAllocator.java:271-340](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L271-L340)
  - 线程缓存行为与修剪间隔
    - [PooledByteBufAllocator.java:519-580](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L519-L580)
  - 直接内存对齐支持与校验
    - [PooledByteBufAllocator.java:282-305](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L282-L305)
  - SizeClasses对齐与归一化
    - [SizeClasses.java:382-412](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L382-L412)

**章节来源**
- [PooledByteBufAllocator.java:68-185](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L68-L185)
- [PooledByteBufAllocator.java:271-340](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L271-L340)
- [PooledByteBufAllocator.java:519-580](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L519-L580)
- [SizeClasses.java:382-412](file://buffer/src/main/java/io/netty/buffer/SizeClasses.java#L382-L412)