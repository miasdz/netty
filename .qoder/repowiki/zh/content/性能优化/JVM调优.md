# JVM调优

<cite>
**本文引用的文件**
- [RuntimeJvmArgs.java](file://common/src/main/java/io/netty/util/internal/RuntimeJvmArgs.java)
- [PlatformDependent.java](file://common/src/main/java/io/netty/util/internal/PlatformDependent.java)
- [AbstractBufferEvent.java](file://buffer/src/main/java/io/netty/buffer/AbstractBufferEvent.java)
- [AdvancedLeakAwareByteBuf.java](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareByteBuf.java)
- [AdvancedLeakAwareCompositeByteBuf.java](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareCompositeByteBuf.java)
- [UnitializedArrayBenchmark.java](file://microbench/src/main/java/io/netty/microbench/internal/UnitializedArrayBenchmark.java)
- [AbstractMicrobenchmark.java](file://microbench/src/main/java/io/netty/microbench/util/AbstractMicrobenchmark.java)
- [AbstractSharedExecutorMicrobenchmark.java](file://microbench/src/main/java/io/netty/microbench/util/AbstractSharedExecutorMicrobenchmark.java)
- [AsciiStringMemoryTest.java](file://common/src/test/java/io/netty/util/AsciiStringMemoryTest.java)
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
本指南聚焦于在Netty应用中如何进行JVM调优，涵盖堆内存与直接内存配置、GC算法选择、不同场景下的启动参数模板、生产环境最佳实践，以及内存泄漏检测、线程dump分析与性能监控工具的使用。内容基于仓库中Netty对JVM参数的解析逻辑、微基准测试中的JVM参数示例，以及内存事件与泄漏检测相关实现进行系统化总结。

## 项目结构
Netty代码库按功能模块划分，与JVM调优相关的核心位置包括：
- common模块：提供运行时JVM参数解析（如MaxDirectMemorySize）与环境探测能力
- buffer模块：提供内存分配、直接内存使用与泄漏检测包装类
- microbench模块：包含大量微基准测试，其中定义了多种JVM启动参数组合，可作为参考模板

```mermaid
graph TB
subgraph "common"
A["RuntimeJvmArgs<br/>解析 -XX:MaxDirectMemorySize"]
B["PlatformDependent<br/>获取最大直接内存"]
end
subgraph "buffer"
C["AbstractBufferEvent<br/>JFR内存事件"]
D["AdvancedLeakAwareByteBuf<br/>泄漏检测包装"]
E["AdvancedLeakAwareCompositeByteBuf<br/>复合缓冲泄漏检测"]
end
subgraph "microbench"
F["UnitializedArrayBenchmark<br/>JVM参数示例"]
G["AbstractMicrobenchmark<br/>默认JVM参数"]
H["AbstractSharedExecutorMicrobenchmark<br/>共享执行器JVM参数"]
end
A --> B
B --> C
D --> C
E --> C
F --> G
G --> H
```

图表来源
- [RuntimeJvmArgs.java:29-51](file://common/src/main/java/io/netty/util/internal/RuntimeJvmArgs.java#L29-L51)
- [PlatformDependent.java:1570-1587](file://common/src/main/java/io/netty/util/internal/PlatformDependent.java#L1570-L1587)
- [AbstractBufferEvent.java:22-47](file://buffer/src/main/java/io/netty/buffer/AbstractBufferEvent.java#L22-L47)
- [AdvancedLeakAwareByteBuf.java:411-511](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareByteBuf.java#L411-L511)
- [AdvancedLeakAwareCompositeByteBuf.java:38-88](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareCompositeByteBuf.java#L38-L88)
- [UnitializedArrayBenchmark.java:60-60](file://microbench/src/main/java/io/netty/microbench/internal/UnitializedArrayBenchmark.java#L60-L60)
- [AbstractMicrobenchmark.java:137-138](file://microbench/src/main/java/io/netty/microbench/util/AbstractMicrobenchmark.java#L137-L138)
- [AbstractSharedExecutorMicrobenchmark.java:42-42](file://microbench/src/main/java/io/netty/microbench/util/AbstractSharedExecutorMicrobenchmark.java#L42-L42)

章节来源
- [README.md:1-44](file://README.md#L1-L44)

## 核心组件
- JVM参数解析：RuntimeJvmArgs负责从JVM输入参数中解析-XX:MaxDirectMemorySize，支持k/m/g单位换算，并回退到默认值
- 直接内存上限：PlatformDependent根据平台信息或JVM参数计算最大直接内存，若未设置则回退到堆最大值
- JFR内存事件：AbstractBufferEvent暴露缓冲区容量、是否直接内存及地址等字段，便于通过JFR观测内存分配
- 泄漏检测包装：AdvancedLeakAwareByteBuf与AdvancedLeakAwareCompositeByteBuf在读取/切片等操作时记录非引用计数操作，辅助定位泄漏点
- 微基准JVM参数：多个微基准类提供了典型JVM参数组合，包括堆大小、新生代比例、直接内存上限与GC选项

章节来源
- [RuntimeJvmArgs.java:29-78](file://common/src/main/java/io/netty/util/internal/RuntimeJvmArgs.java#L29-L78)
- [PlatformDependent.java:1570-1591](file://common/src/main/java/io/netty/util/internal/PlatformDependent.java#L1570-L1591)
- [AbstractBufferEvent.java:22-47](file://buffer/src/main/java/io/netty/buffer/AbstractBufferEvent.java#L22-L47)
- [AdvancedLeakAwareByteBuf.java:411-511](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareByteBuf.java#L411-L511)
- [AdvancedLeakAwareCompositeByteBuf.java:38-88](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareCompositeByteBuf.java#L38-L88)
- [UnitializedArrayBenchmark.java:60-60](file://microbench/src/main/java/io/netty/microbench/internal/UnitializedArrayBenchmark.java#L60-L60)
- [AbstractMicrobenchmark.java:137-138](file://microbench/src/main/java/io/netty/microbench/util/AbstractMicrobenchmark.java#L137-L138)
- [AbstractSharedExecutorMicrobenchmark.java:42-42](file://microbench/src/main/java/io/netty/microbench/util/AbstractSharedExecutorMicrobenchmark.java#L42-L42)

## 架构总览
下图展示了Netty在运行期如何获取并应用JVM参数，尤其是直接内存上限的解析流程，以及与JFR事件的关联。

```mermaid
sequenceDiagram
participant App as "应用进程"
participant PD as "PlatformDependent"
participant RJ as "RuntimeJvmArgs"
participant JVM as "JVM Runtime"
participant JFR as "JFR事件"
App->>PD : 请求最大直接内存
PD->>JVM : 查询平台/VM限制
alt 平台返回有效值
PD-->>App : 返回平台限制
else 需要解析JVM参数
PD->>RJ : parseMaxDirectMemorySize()
RJ->>JVM : 读取输入参数列表
RJ->>RJ : 解析 -XX : MaxDirectMemorySize=...
RJ-->>PD : 返回解析结果(字节)
end
PD-->>App : 最终直接内存上限
App->>JFR : 触发缓冲区分配事件(AbstractBufferEvent)
JFR-->>App : 上报容量/地址/direct标记
```

图表来源
- [PlatformDependent.java:1570-1587](file://common/src/main/java/io/netty/util/internal/PlatformDependent.java#L1570-L1587)
- [RuntimeJvmArgs.java:35-51](file://common/src/main/java/io/netty/util/internal/RuntimeJvmArgs.java#L35-L51)
- [AbstractBufferEvent.java:22-47](file://buffer/src/main/java/io/netty/buffer/AbstractBufferEvent.java#L22-L47)

## 详细组件分析

### JVM参数解析与直接内存上限
- 解析逻辑：RuntimeJvmArgs从ManagementFactory.getRuntimeMXBean().getInputArguments()中查找以“-XX:MaxDirectMemorySize=”开头的参数，并按后缀(k/m/g)换算为字节数；若无匹配则返回传入的默认值
- 上限决策：PlatformDependent优先使用平台提供的最大直接内存；若不可用且未忽略系统属性，则调用RuntimeJvmArgs解析JVM参数；仍不可用时回退到Runtime.getRuntime().maxMemory()
- 可插拔开关：可通过系统属性io.netty.ignoreMaxDirectMemorySize=true跳过JVM参数解析

```mermaid
flowchart TD
Start(["进入 getMaximumDirectMemory"]) --> CheckPlatform["检查平台限制"]
CheckPlatform --> PlatformOk{"平台返回值 > 0 ?"}
PlatformOk --> |是| ReturnPlatform["返回平台限制"]
PlatformOk --> |否| CheckIgnore["检查 io.netty.ignoreMaxDirectMemorySize"]
CheckIgnore --> Ignore{"忽略标志为true ?"}
Ignore --> |是| UseDefault["使用传入默认值"]
Ignore --> |否| ParseArg["RuntimeJvmArgs.parseMaxDirectMemorySize()"]
ParseArg --> HasArg{"找到 -XX:MaxDirectMemorySize ?"}
HasArg --> |是| Convert["按k/m/g换算为字节"]
HasArg --> |否| Fallback["回退到 maxMemory()"]
Convert --> ReturnResult["返回结果"]
Fallback --> ReturnResult
UseDefault --> ReturnResult
ReturnPlatform --> End(["结束"])
ReturnResult --> End
```

图表来源
- [PlatformDependent.java:1570-1591](file://common/src/main/java/io/netty/util/internal/PlatformDependent.java#L1570-L1591)
- [RuntimeJvmArgs.java:35-78](file://common/src/main/java/io/netty/util/internal/RuntimeJvmArgs.java#L35-L78)

章节来源
- [RuntimeJvmArgs.java:29-78](file://common/src/main/java/io/netty/util/internal/RuntimeJvmArgs.java#L29-L78)
- [PlatformDependent.java:1570-1591](file://common/src/main/java/io/netty/util/internal/PlatformDependent.java#L1570-L1591)

### JFR内存事件与直接内存观测
- AbstractBufferEvent将缓冲区的容量、最大快速容量、最大容量、是否direct、内存地址等信息暴露给JFR，便于在生产环境中采集与分析直接内存使用情况
- 这些字段有助于识别大对象分配、频繁的直接内存分配与潜在泄漏点

章节来源
- [AbstractBufferEvent.java:22-47](file://buffer/src/main/java/io/netty/buffer/AbstractBufferEvent.java#L22-L47)

### 内存泄漏检测包装
- AdvancedLeakAwareByteBuf与AdvancedLeakAwareCompositeByteBuf在各类读取、切片、复制等操作中记录“非引用计数”操作，配合ResourceLeakTracker进行泄漏追踪
- 当出现未正确释放的ByteBuf时，可在日志中看到详细的栈跟踪，帮助定位泄漏点

章节来源
- [AdvancedLeakAwareByteBuf.java:411-511](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareByteBuf.java#L411-L511)
- [AdvancedLeakAwareCompositeByteBuf.java:38-88](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareCompositeByteBuf.java#L38-L88)

### 微基准中的JVM参数模板
- UnitializedArrayBenchmark使用了并行老年代GC(-XX:+UseParallelOldGC)，并设置了较大的堆与新生代空间
- AbstractMicrobenchmark默认设置-Xms/-Xmx为768m
- AbstractSharedExecutorMicrobenchmark设置了-Xms/-Xmx与-XX:MaxDirectMemorySize的组合

这些示例可作为不同负载场景下JVM参数的起点，结合业务特征进行调整。

章节来源
- [UnitializedArrayBenchmark.java:60-60](file://microbench/src/main/java/io/netty/microbench/internal/UnitializedArrayBenchmark.java#L60-L60)
- [AbstractMicrobenchmark.java:137-138](file://microbench/src/main/java/io/netty/microbench/util/AbstractMicrobenchmark.java#L137-L138)
- [AbstractSharedExecutorMicrobenchmark.java:42-42](file://microbench/src/main/java/io/netty/microbench/util/AbstractSharedExecutorMicrobenchmark.java#L42-L42)

## 依赖关系分析
- PlatformDependent依赖RuntimeJvmArgs进行JVM参数解析，二者共同决定直接内存上限
- AbstractBufferEvent依赖JFR框架上报内存事件，便于外部监控
- AdvancedLeakAware*系列依赖ResourceLeakTracker进行泄漏追踪，并在关键方法中记录操作

```mermaid
classDiagram
class PlatformDependent {
+getMaximumDirectMemory() long
}
class RuntimeJvmArgs {
+parseMaxDirectMemorySize(maxDirectMemory) long
+parseSize(arg, offset) long
}
class AbstractBufferEvent {
+size int
+maxFastCapacity int
+maxCapacity int
+direct boolean
+address long
}
class AdvancedLeakAwareByteBuf {
+recordLeakNonRefCountingOperation(leak) void
}
class AdvancedLeakAwareCompositeByteBuf {
+recordLeakNonRefCountingOperation(leak) void
}
PlatformDependent --> RuntimeJvmArgs : "解析 -XX : MaxDirectMemorySize"
AbstractBufferEvent --> PlatformDependent : "间接使用直接内存"
AdvancedLeakAwareByteBuf --> AbstractBufferEvent : "泄漏检测与事件上报"
AdvancedLeakAwareCompositeByteBuf --> AbstractBufferEvent : "泄漏检测与事件上报"
```

图表来源
- [PlatformDependent.java:1570-1591](file://common/src/main/java/io/netty/util/internal/PlatformDependent.java#L1570-L1591)
- [RuntimeJvmArgs.java:35-78](file://common/src/main/java/io/netty/util/internal/RuntimeJvmArgs.java#L35-L78)
- [AbstractBufferEvent.java:22-47](file://buffer/src/main/java/io/netty/buffer/AbstractBufferEvent.java#L22-L47)
- [AdvancedLeakAwareByteBuf.java:411-511](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareByteBuf.java#L411-L511)
- [AdvancedLeakAwareCompositeByteBuf.java:38-88](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareCompositeByteBuf.java#L38-L88)

## 性能考量
- 堆内存与新生代比例：微基准中常见-Xms与-Xmx相等以避免动态扩缩容抖动；新生代比例可根据对象生命周期调整，短命对象多则增大新生代
- GC算法选择：
  - G1GC：适合大堆与低延迟目标，需关注停顿时间与吞吐平衡
  - ZGC：超低停顿，适合超大堆与高并发场景
  - ParallelOldGC：批处理场景可用，但停顿较长
- 直接内存：合理设置-XX:MaxDirectMemorySize，避免与堆竞争导致OOM；结合JFR事件观察直接内存分配热点
- 监控与诊断：启用JFR/JMX，采集GC日志、CPU与内存指标；结合线程dump分析阻塞与死锁

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 内存泄漏检测：
  - 使用AdvancedLeakAwareByteBuf/CompositeByteBuf的泄漏检测能力，开启后会在日志输出未释放的ByteBuf栈跟踪
  - 结合JFR事件分析直接内存分配热点，定位异常分配路径
- 线程dump分析：
  - 定期采集线程快照，关注阻塞在I/O或锁上的线程
  - 结合Netty事件循环模型，排查EventLoop线程占用过高原因
- 性能监控工具：
  - 使用JFR采集GC、CPU、内存、网络I/O等事件
  - 使用JMX导出指标，接入监控系统进行告警与趋势分析

章节来源
- [AdvancedLeakAwareByteBuf.java:411-511](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareByteBuf.java#L411-L511)
- [AdvancedLeakAwareCompositeByteBuf.java:38-88](file://buffer/src/main/java/io/netty/buffer/AdvancedLeakAwareCompositeByteBuf.java#L38-L88)
- [AbstractBufferEvent.java:22-47](file://buffer/src/main/java/io/netty/buffer/AbstractBufferEvent.java#L22-L47)

## 结论
通过对Netty源码中JVM参数解析、直接内存上限决策、JFR内存事件与泄漏检测机制的分析，可以形成一套系统的JVM调优方法论：以明确的堆与直接内存边界为基础，选择合适的GC算法，结合JFR与JMX进行持续监控，辅以泄漏检测与线程dump分析，逐步定位并优化性能瓶颈。微基准中的JVM参数模板可作为不同场景的起点，结合实际负载与SLA目标进行迭代优化。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 常用JVM参数要点（来自仓库示例与实现）
  - 堆大小：-Xms与-Xmx保持一致以减少动态扩缩容
  - 新生代比例：根据对象生命周期调整，短命对象多则增大新生代
  - 直接内存：-XX:MaxDirectMemorySize按需设置，避免与堆竞争
  - GC算法：G1GC/ZGC/ParallelOldGC按场景选择
- 监控与诊断建议
  - 启用JFR采集内存、GC、CPU与网络事件
  - 使用JMX导出指标，建立告警与趋势分析
  - 开启泄漏检测，结合日志与JFR定位问题

[本节为补充说明，不直接分析具体文件]