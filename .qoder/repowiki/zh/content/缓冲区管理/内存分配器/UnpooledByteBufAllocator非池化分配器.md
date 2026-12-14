# UnpooledByteBufAllocator非池化分配器

<cite>
**本文引用的文件**
- [UnpooledByteBufAllocator.java](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java)
- [UnpooledHeapByteBuf.java](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java)
- [UnpooledDirectByteBuf.java](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java)
- [PooledByteBufAllocator.java](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java)
- [UnpooledByteBufAllocatorTest.java](file://buffer/src/test/java/io/netty/buffer/UnpooledByteBufAllocatorTest.java)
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
本文件围绕 Netty 的 UnpooledByteBufAllocator（非池化分配器）展开，系统阐述其内存分配机制、适用场景、与池化分配器的对比、配置选项、使用注意事项与最佳实践。该分配器不缓存对象，每次分配直接调用底层实现：堆内存通过 JVM 数组分配，直接内存通过 NIO DirectByteBuffer 或 Unsafe 路径分配，并在生命周期结束时释放。

## 项目结构
与 UnpooledByteBufAllocator 相关的核心代码位于 buffer 模块中：
- 分配器入口：UnpooledByteBufAllocator
- 堆缓冲区实现：UnpooledHeapByteBuf
- 直接缓冲区实现：UnpooledDirectByteBuf
- 对比参考：PooledByteBufAllocator（池化分配器）
- 测试用例：UnpooledByteBufAllocatorTest

```mermaid
graph TB
A["UnpooledByteBufAllocator"] --> B["UnpooledHeapByteBuf"]
A --> C["UnpooledDirectByteBuf"]
A --> D["CompositeByteBuf(组合缓冲)"]
E["PooledByteBufAllocator"] -. 对比 .-> A
```

图表来源
- [UnpooledByteBufAllocator.java:25-120](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L25-L120)
- [UnpooledHeapByteBuf.java:33-100](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L33-L100)
- [UnpooledDirectByteBuf.java:34-130](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L34-L130)
- [PooledByteBufAllocator.java:38-120](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L120)

章节来源
- [UnpooledByteBufAllocator.java:25-120](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L25-L120)
- [UnpooledHeapByteBuf.java:33-100](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L33-L100)
- [UnpooledDirectByteBuf.java:34-130](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L34-L130)
- [PooledByteBufAllocator.java:38-120](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L120)

## 核心组件
- UnpooledByteBufAllocator：非池化分配器，负责创建堆/直接 ByteBuf 实例，提供度量统计，支持可选的泄漏检测开关和无 Cleaner 的直接内存路径。
- UnpooledHeapByteBuf：基于 byte[] 的堆缓冲区，所有读写操作直接作用于数组，扩容时重新分配并拷贝数据。
- UnpooledDirectByteBuf：基于 ByteBuffer 的直接缓冲区，内部维护 CleanableDirectBuffer 以支持显式释放；扩容时复制数据到新缓冲区。
- PooledByteBufAllocator：池化分配器，作为对比参考，展示缓存、Arena、Chunk 等复杂机制。

章节来源
- [UnpooledByteBufAllocator.java:25-120](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L25-L120)
- [UnpooledHeapByteBuf.java:33-100](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L33-L100)
- [UnpooledDirectByteBuf.java:34-130](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L34-L130)
- [PooledByteBufAllocator.java:38-120](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L120)

## 架构总览
UnpooledByteBufAllocator 的分配流程简单直接：根据 preferDirect 选择堆或直接缓冲区，构造具体实现类，并在必要时包装为带泄漏检测的版本。直接内存分配通过 PlatformDependent 提供的能力进行，支持无 Cleaner 的路径以减少清理开销。

```mermaid
sequenceDiagram
participant App as "应用"
participant Alloc as "UnpooledByteBufAllocator"
participant Heap as "UnpooledHeapByteBuf"
participant Direct as "UnpooledDirectByteBuf"
participant PD as "PlatformDependent"
App->>Alloc : buffer(capacity)
alt preferDirect=true
Alloc->>Direct : newDirectBuffer(...)
Direct->>PD : allocateDirect(...)
PD-->>Direct : CleanableDirectBuffer
Direct-->>App : ByteBuf
else preferDirect=false
Alloc->>Heap : newHeapBuffer(...)
Heap->>PD : allocateArray(...)
PD-->>Heap : byte[]
Heap-->>App : ByteBuf
end
```

图表来源
- [UnpooledByteBufAllocator.java:81-98](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L81-L98)
- [UnpooledHeapByteBuf.java:84-90](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L84-L90)
- [UnpooledDirectByteBuf.java:124-130](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L124-L130)

## 详细组件分析

### UnpooledByteBufAllocator 组件分析
- 构造函数参数
  - preferDirect：是否优先分配直接内存
  - disableLeakDetector：是否禁用泄漏检测
  - tryNoCleaner：是否尝试使用无 Cleaner 的直接内存分配路径
- 分配逻辑
  - newHeapBuffer：根据是否有 Unsafe 选择 Unsafe 或非 Unsafe 的堆缓冲区实现
  - newDirectBuffer：根据是否有 Unsafe 和 noCleaner 标志选择不同直接缓冲区实现，并可包装为泄漏感知版本
- 组合缓冲
  - compositeHeapBuffer/compositeDirectBuffer：创建组合缓冲，同样支持泄漏检测包装
- 指标统计
  - usedHeapMemory/usedDirectMemory：通过 LongAdder 统计当前使用的堆/直接内存大小

```mermaid
classDiagram
class UnpooledByteBufAllocator {
+boolean preferDirect
+boolean disableLeakDetector
+boolean noCleaner
+newHeapBuffer(initialCapacity, maxCapacity)
+newDirectBuffer(initialCapacity, maxCapacity)
+compositeHeapBuffer(maxNumComponents)
+compositeDirectBuffer(maxNumComponents)
+metric()
}
class InstrumentedUnpooledUnsafeHeapByteBuf
class InstrumentedUnpooledHeapByteBuf
class InstrumentedUnpooledUnsafeDirectByteBuf
class InstrumentedUnpooledDirectByteBuf
class DecrementingCleanableDirectBuffer
UnpooledByteBufAllocator --> InstrumentedUnpooledUnsafeHeapByteBuf : "创建"
UnpooledByteBufAllocator --> InstrumentedUnpooledHeapByteBuf : "创建"
UnpooledByteBufAllocator --> InstrumentedUnpooledUnsafeDirectByteBuf : "创建"
UnpooledByteBufAllocator --> InstrumentedUnpooledDirectByteBuf : "创建"
InstrumentedUnpooledUnsafeDirectByteBuf --> DecrementingCleanableDirectBuffer : "封装"
InstrumentedUnpooledDirectByteBuf --> DecrementingCleanableDirectBuffer : "封装"
```

图表来源
- [UnpooledByteBufAllocator.java:25-120](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L25-L120)
- [UnpooledByteBufAllocator.java:138-262](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L138-L262)
- [UnpooledByteBufAllocator.java:264-322](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L264-L322)

章节来源
- [UnpooledByteBufAllocator.java:25-120](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L25-L120)
- [UnpooledByteBufAllocator.java:138-262](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L138-L262)
- [UnpooledByteBufAllocator.java:264-322](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L264-L322)

### UnpooledHeapByteBuf 组件分析
- 堆内存分配
  - allocateArray：返回 new byte[initialCapacity]
  - freeArray：空实现，由 GC 回收
- 容量调整
  - capacity(newCapacity)：扩容时分配新数组并拷贝数据，缩容时裁剪索引
- 访问优化
  - 大量 get/set 方法委托给 HeapByteBufUtil，避免额外边界检查

```mermaid
flowchart TD
Start(["capacity(newCapacity)"]) --> Check["比较新旧容量"]
Check --> |相等| ReturnSelf["返回自身"]
Check --> |扩容| CopyOld["计算需拷贝字节数"]
CopyOld --> NewArray["allocateArray(newCapacity)"]
NewArray --> CopyData["System.arraycopy(oldArray, 0, newArray, 0, bytesToCopy)"]
CopyData --> SetNew["setArray(newArray)"]
SetNew --> FreeOld["freeArray(oldArray)"]
FreeOld --> ReturnSelf
Check --> |缩容| Trim["trimIndicesToCapacity(newCapacity)"]
Trim --> CopyOld
```

图表来源
- [UnpooledHeapByteBuf.java:117-138](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L117-L138)
- [UnpooledHeapByteBuf.java:84-90](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L84-L90)

章节来源
- [UnpooledHeapByteBuf.java:84-90](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L84-L90)
- [UnpooledHeapByteBuf.java:117-138](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L117-L138)

### UnpooledDirectByteBuf 组件分析
- 直接内存分配
  - allocateDirectBuffer：通过 PlatformDependent.allocateDirect 获取 CleanableDirectBuffer
  - setByteBuffer：设置新的 CleanableDirectBuffer，必要时释放旧缓冲
- 容量调整
  - capacity(newCapacity)：分配新缓冲，将旧数据复制到新缓冲，再替换引用
- 地址访问
  - hasMemoryAddress/memoryAddress：通过 CleanableDirectBuffer 或 ByteBuffer 获取底层地址

```mermaid
flowchart TD
Start(["capacity(newCapacity)"]) --> Check["比较新旧容量"]
Check --> |相等| ReturnSelf["返回自身"]
Check --> |扩容| CopyBytes["计算需拷贝字节数"]
CopyBytes --> NewBuf["allocateDirectBuffer(newCapacity)"]
NewBuf --> CopyData["复制旧缓冲数据到新缓冲"]
CopyData --> SetNew["setByteBuffer(newBuffer, true)"]
SetNew --> ReturnSelf
Check --> |缩容| Trim["trimIndicesToCapacity(newCapacity)"]
Trim --> CopyBytes
```

图表来源
- [UnpooledDirectByteBuf.java:182-203](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L182-L203)
- [UnpooledDirectByteBuf.java:124-130](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L124-L130)

章节来源
- [UnpooledDirectByteBuf.java:124-130](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L124-L130)
- [UnpooledDirectByteBuf.java:182-203](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L182-L203)

### 与 PooledByteBufAllocator 的对比
- 池化分配器特性
  - Arena/Chunk/ThreadLocalCache：减少分配开销，降低 GC 压力
  - 多配置项：pageSize、maxOrder、smallCacheSize、normalCacheSize 等
- 非池化分配器特性
  - 无缓存：每次分配都走底层分配路径
  - 简单直观：易于理解和调试
  - 适合小对象频繁分配、测试环境、内存敏感场景

```mermaid
graph LR
P["PooledByteBufAllocator"] --> PCache["PoolThreadLocalCache"]
P --> PArena["PoolArena"]
P --> PChunk["PoolChunk"]
U["UnpooledByteBufAllocator"] --> UHeap["UnpooledHeapByteBuf"]
U --> UDirect["UnpooledDirectByteBuf"]
```

图表来源
- [PooledByteBufAllocator.java:38-120](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L120)
- [UnpooledByteBufAllocator.java:25-120](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L25-L120)

章节来源
- [PooledByteBufAllocator.java:38-120](file://buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java#L38-L120)
- [UnpooledByteBufAllocator.java:25-120](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L25-L120)

## 依赖关系分析
- UnpooledByteBufAllocator 依赖 PlatformDependent 进行平台相关能力探测与直接内存分配
- UnpooledHeapByteBuf 依赖 HeapByteBufUtil 进行高效读写
- UnpooledDirectByteBuf 依赖 VarHandleByteBufferAccess 在可用时使用 VarHandle 提升性能
- 测试用例验证非池化分配器行为，并标记“不应复用块”的场景

```mermaid
graph TB
UBA["UnpooledByteBufAllocator"] --> PD["PlatformDependent"]
UHB["UnpooledHeapByteBuf"] --> HBU["HeapByteBufUtil"]
UDB["UnpooledDirectByteBuf"] --> VHA["VarHandleByteBufferAccess"]
T["UnpooledByteBufAllocatorTest"] --> UBA
```

图表来源
- [UnpooledByteBufAllocator.java:18-23](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L18-L23)
- [UnpooledHeapByteBuf.java:18-20](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L18-L20)
- [UnpooledDirectByteBuf.java:18-20](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L18-L20)
- [UnpooledByteBufAllocatorTest.java:20-36](file://buffer/src/test/java/io/netty/buffer/UnpooledByteBufAllocatorTest.java#L20-L36)

章节来源
- [UnpooledByteBufAllocator.java:18-23](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L18-L23)
- [UnpooledHeapByteBuf.java:18-20](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L18-L20)
- [UnpooledDirectByteBuf.java:18-20](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L18-L20)
- [UnpooledByteBufAllocatorTest.java:20-36](file://buffer/src/test/java/io/netty/buffer/UnpooledByteBufAllocatorTest.java#L20-L36)

## 性能考量
- 分配速度
  - 非池化：每次分配直接调用底层，路径短但无缓存，重复分配开销较大
  - 池化：通过 ThreadLocal 缓存与 Arena 管理，显著降低分配成本
- 内存开销
  - 非池化：无额外缓存结构，内存占用更贴近实际使用量
  - 池化：存在 Arena/Chunk 预分配与缓存，可能占用更多常驻内存
- GC 影响
  - 非池化：堆缓冲区由 GC 管理；直接内存可通过 Cleaner 或显式 clean 释放
  - 池化：减少对象创建频率，降低 GC 压力
- 适用场景
  - 小对象频繁分配：池化通常更快
  - 测试环境：非池化便于观察真实分配行为
  - 内存敏感应用：非池化可避免长期驻留的大块缓存

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 泄漏检测
  - 可通过 disableLeakDetector 控制是否启用泄漏检测；默认对直接缓冲启用
- 直接内存释放
  - 确保正确释放或使用 Cleaner；注意 tryNoCleaner 路径下需关注资源释放策略
- 容量调整异常
  - initialCapacity > maxCapacity 会抛出非法参数异常；扩容时注意数据拷贝开销
- 测试断言
  - 非池化分配器不应复用块，测试用例已标记相应断言

章节来源
- [UnpooledByteBufAllocator.java:59-79](file://buffer/src/main/java/io/netty/buffer/UnpooledByteBufAllocator.java#L59-L79)
- [UnpooledHeapByteBuf.java:50-61](file://buffer/src/main/java/io/netty/buffer/UnpooledHeapByteBuf.java#L50-L61)
- [UnpooledDirectByteBuf.java:55-71](file://buffer/src/main/java/io/netty/buffer/UnpooledDirectByteBuf.java#L55-L71)
- [UnpooledByteBufAllocatorTest.java:20-36](file://buffer/src/test/java/io/netty/buffer/UnpooledByteBufAllocatorTest.java#L20-L36)

## 结论
UnpooledByteBufAllocator 提供了简单、透明的非池化内存分配方案，适用于需要精确控制内存生命周期、测试验证或内存敏感的应用场景。与池化分配器相比，它在分配速度与内存开销上各有取舍：池化更适合高并发与高频分配，而非池化则更直观且内存占用贴近实际使用。合理选择分配器并结合配置与监控，可在性能与稳定性之间取得平衡。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 配置选项说明
  - preferDirect：控制 buffer(int) 优先分配直接内存
  - disableLeakDetector：关闭泄漏检测以降低额外开销
  - tryNoCleaner：尝试使用无 Cleaner 的直接内存分配路径
- 使用注意事项
  - 明确初始容量与最大容量，避免非法参数异常
  - 直接内存释放需谨慎，确保 clean 或 GC 回收
  - 在高并发与高频分配场景优先考虑池化分配器
- 迁移建议
  - 从非池化迁移到池化：评估分配热点与内存占用，逐步引入 PooledByteBufAllocator
  - 保留非池化用于测试与诊断，便于对比与定位问题

[本节为通用指导，不直接分析具体文件]