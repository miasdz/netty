# Brotli现代压缩

<cite>
**本文引用的文件**   
- [Brotli.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/Brotli.java)
- [BrotliEncoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliEncoder.java)
- [BrotliDecoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliDecoder.java)
- [BrotliOptions.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliOptions.java)
- [BrotliMode.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliMode.java)
- [pom.xml](file://codec-compression/pom.xml)
- [BrotliEncoderTest.java](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliEncoderTest.java)
- [BrotliDecoderTest.java](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliDecoderTest.java)
- [BrotliIntegrationTest.java](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliIntegrationTest.java)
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
本文件围绕 Netty 的 Brotli 压缩/解压处理器，系统性讲解其技术优势、配置选项、与 Gzip/Deflate 的对比、Web 资源压缩实践、浏览器兼容性与降级策略、CDN 与静态资源服务部署方案，以及性能调优建议。Netty 通过 codec-compression 模块集成 brotli4j 原生库，提供高性能的 Brotli 编解码能力。

## 项目结构
Brotli 相关代码位于 codec-compression 模块中，主要包含：
- 可用性检测与原生库加载：Brotli
- 编码器：BrotliEncoder（基于 BrotliEncoderChannel）
- 解码器：BrotliDecoder（基于 DecoderJNI.Wrapper）
- 配置封装：BrotliOptions（封装 Encoder.Parameters）
- 模式枚举：BrotliMode（GENERIC/TEXT/FONT）
- 测试用例：BrotliEncoderTest、BrotliDecoderTest、BrotliIntegrationTest

```mermaid
graph TB
subgraph "codec-compression"
A["Brotli<br/>可用性检测"] --> B["BrotliEncoder<br/>MessageToByteEncoder"]
C["BrotliDecoder<br/>ByteToMessageDecoder"] --> D["BrotliOptions<br/>参数封装"]
E["BrotliMode<br/>模式枚举"] --> D
F["BrotliEncoderTest"] --> B
G["BrotliDecoderTest"] --> C
H["BrotliIntegrationTest"] --> B
H --> C
end
```

**图表来源**
- [Brotli.java:24-84](file://codec-compression/src/main/java/io/netty/handler/codec/compression/Brotli.java#L24-L84)
- [BrotliEncoder.java:43-286](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliEncoder.java#L43-L286)
- [BrotliDecoder.java:33-262](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliDecoder.java#L33-L262)
- [BrotliOptions.java:25-48](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliOptions.java#L25-L48)
- [BrotliMode.java:25-62](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliMode.java#L25-L62)
- [BrotliEncoderTest.java:24-84](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliEncoderTest.java#L24-L84)
- [BrotliDecoderTest.java:43-253](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliDecoderTest.java#L43-L253)
- [BrotliIntegrationTest.java:26-38](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliIntegrationTest.java#L26-L38)

**章节来源**
- [Brotli.java:24-84](file://codec-compression/src/main/java/io/netty/handler/codec/compression/Brotli.java#L24-L84)
- [BrotliEncoder.java:43-286](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliEncoder.java#L43-L286)
- [BrotliDecoder.java:33-262](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliDecoder.java#L33-L262)
- [BrotliOptions.java:25-48](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliOptions.java#L25-L48)
- [BrotliMode.java:25-62](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliMode.java#L25-L62)
- [BrotliEncoderTest.java:24-84](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliEncoderTest.java#L24-L84)
- [BrotliDecoderTest.java:43-253](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliDecoderTest.java#L43-L253)
- [BrotliIntegrationTest.java:26-38](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliIntegrationTest.java#L26-L38)

## 核心组件
- 可用性检测与原生库加载
  - 负责检查 brotli4j 是否在类路径且原生库可用，提供 isAvailable()、ensureAvailability()、cause() 等能力。
- 编码器（BrotliEncoder）
  - 基于 MessageToByteEncoder，内部使用 Writer 实现 WritableByteChannel，将 ByteBuf 写入 BrotliEncoderChannel 进行压缩并输出到下游。
  - 支持共享实例（isSharable），在 handlerAdded 时创建 Writer 并通过 Channel.attr 绑定；非共享模式下直接持有 Writer。
  - 提供 finish/close 流程，确保最终数据写出与资源释放。
- 解码器（BrotliDecoder）
  - 基于 ByteToMessageDecoder，内部使用 DecoderJNI.Wrapper 进行流式解压。
  - 支持输入/输出缓冲大小控制，以及 maxForwardBytes 语义，避免单次输出过大。
  - 处理 NEEDS_MORE_INPUT/NEEDS_MORE_OUTPUT/DONE/ERROR 状态机，保证流式正确性。
- 配置封装（BrotliOptions）
  - 封装 Encoder.Parameters，默认 quality=4、mode=TEXT。
  - 构造时校验 Brotli.isAvailable()，不可用时抛出异常。
- 模式枚举（BrotliMode）
  - GENERIC/TEXT/FONT，适配底层 Encoder.Mode。

**章节来源**
- [Brotli.java:24-84](file://codec-compression/src/main/java/io/netty/handler/codec/compression/Brotli.java#L24-L84)
- [BrotliEncoder.java:43-286](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliEncoder.java#L43-L286)
- [BrotliDecoder.java:33-262](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliDecoder.java#L33-L262)
- [BrotliOptions.java:25-48](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliOptions.java#L25-L48)
- [BrotliMode.java:25-62](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliMode.java#L25-L62)

## 架构总览
Brotli 编解码在 Netty 管道中的位置如下：
- 入站数据经 BrotliDecoder 解压后交给后续业务处理器。
- 出站数据经 BrotliEncoder 压缩后写入网络。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "服务端Netty管道"
participant Dec as "BrotliDecoder"
participant Enc as "BrotliEncoder"
participant App as "业务处理器"
Note over Client,Server : 入站方向
Client->>Server : 发送Brotli压缩数据
Server->>Dec : decode(ByteBuf)
Dec-->>App : 解压后的ByteBuf
Note over Client,Server : 出站方向
App->>Enc : 待发送ByteBuf
Enc->>Client : 压缩后的ByteBuf
```

**图表来源**
- [BrotliDecoder.java:193-262](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliDecoder.java#L193-L262)
- [BrotliEncoder.java:101-181](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliEncoder.java#L101-L181)

## 详细组件分析

### 组件A：BrotliEncoder（编码器）
- 职责
  - 将 ByteBuf 压缩为 Brotli 格式并写出。
  - 管理 Writer 生命周期，支持共享与非共享模式。
- 关键流程
  - handlerAdded：创建 Writer，按 isSharable 决定绑定到 Channel.attr 或成员变量。
  - allocateBuffer：根据 preferDirect 选择 direct/heap 缓冲区，调用 Writer.encode 完成压缩与 flush。
  - close/finish：异步关闭 Writer，写出尾部数据并释放资源。
- 共享与性能
  - isSharable=true 时，Writer 通过 Channel.attr 复用，减少对象创建开销，但每次 encode 需从 Channel 获取 Writer，存在少量额外开销。
  - 高并发场景下，若追求极致性能，可设置 isSharable=false 并为每个 Pipeline 创建独立实例。

```mermaid
classDiagram
class BrotliEncoder {
+BrotliEncoder()
+BrotliEncoder(BrotliOptions)
+BrotliEncoder(Parameters)
+BrotliEncoder(Parameters, boolean)
+handlerAdded(ctx)
+allocateBuffer(ctx, msg, preferDirect)
+finish(ctx)
+close(ctx, promise)
-writer : Writer
-parameters : Parameters
-isSharable : boolean
}
class Writer {
-writableBuffer : ByteBuf
-brotliEncoderChannel : BrotliEncoderChannel
-ctx : ChannelHandlerContext
-closeFuture : ChannelPromise
-encode(msg, preferDirect)
-write(src) int
-close()
-finish(promise)
}
BrotliEncoder --> Writer : "创建/持有"
```

**图表来源**
- [BrotliEncoder.java:43-286](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliEncoder.java#L43-L286)

**章节来源**
- [BrotliEncoder.java:43-286](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliEncoder.java#L43-L286)

### 组件B：BrotliDecoder（解码器）
- 职责
  - 将 Brotli 压缩数据流式解压为 ByteBuf。
  - 控制输出分片大小，避免一次性分配超大缓冲区。
- 状态机
  - DONE：完成解压。
  - NEEDS_MORE_INPUT：需要更多输入。
  - NEEDS_MORE_OUTPUT：需要更多输出空间。
  - ERROR：数据损坏或异常。
- 缓冲与转发
  - inputBufferSize：输入缓冲大小。
  - outputBufferSize/maxForwardBytes：控制输出分片大小，防止内存峰值过高。
  - forwardOutput：从 native 缓冲拉取数据并累积到 accumBuffer，达到阈值后触发下游读取。

```mermaid
flowchart TD
Start(["decode入口"]) --> CheckReadable{"输入可读?"}
CheckReadable --> |否| ReturnNoop["返回"]
CheckReadable --> |是| Decompress["decompress循环"]
Decompress --> Status{"decoder.getStatus()"}
Status --> |DONE| Done["标记完成并销毁"]
Status --> |OK| Push["push(length)"]
Status --> |NEEDS_MORE_INPUT| NeedInput["尝试pull输出/读入新数据"]
Status --> |NEEDS_MORE_OUTPUT| Forward["forwardOutput()"]
Status --> |ERROR| Error["抛出异常并销毁"]
NeedInput --> PullOut{"hasOutput?"}
PullOut --> |是| Forward
PullOut --> |否| ReadIn["readBytes(input) -> push"]
ReadIn --> Decompress
Forward --> Accumulate["累积到accumBuffer"]
Accumulate --> Threshold{">=maxForwardBytes?"}
Threshold --> |是| FireRead["fireChannelRead(accumBuffer)"]
Threshold --> |否| Decompress
FireRead --> Decompress
Done --> FlushAccum["flushAccumBuffer"]
Error --> Destroy["destroy()"]
FlushAccum --> End(["结束"])
Destroy --> End
```

**图表来源**
- [BrotliDecoder.java:137-262](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliDecoder.java#L137-L262)

**章节来源**
- [BrotliDecoder.java:33-262](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliDecoder.java#L33-L262)

### 组件C：BrotliOptions 与 BrotliMode（配置与模式）
- BrotliOptions
  - 封装 Encoder.Parameters，默认 quality=4、mode=TEXT。
  - 构造时校验 Brotli.isAvailable()，不可用则抛异常。
- BrotliMode
  - GENERIC/TEXT/FONT，分别对应通用文本、UTF-8 文本优化、字体数据优化。
  - 提供 adapt() 方法转换为底层 Encoder.Mode。

```mermaid
classDiagram
class BrotliOptions {
-parameters : Parameters
+parameters() Parameters
<<static DEFAULT>>
}
class BrotliMode {
<<enum>>
GENERIC
TEXT
FONT
+adapt() Mode
}
BrotliOptions --> BrotliMode : "可选使用"
```

**图表来源**
- [BrotliOptions.java:25-48](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliOptions.java#L25-L48)
- [BrotliMode.java:25-62](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliMode.java#L25-L62)

**章节来源**
- [BrotliOptions.java:25-48](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliOptions.java#L25-L48)
- [BrotliMode.java:25-62](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliMode.java#L25-L62)

### 组件D：可用性检测（Brotli）
- 功能
  - 检查 brotli4j 是否在类路径且原生库可用。
  - ensureAvailability() 强制初始化，失败时抛出异常。
  - cause() 返回不可用的原因。

**章节来源**
- [Brotli.java:24-84](file://codec-compression/src/main/java/io/netty/handler/codec/compression/Brotli.java#L24-L84)

## 依赖关系分析
- 模块依赖
  - codec-compression 依赖 netty-common、netty-buffer、netty-transport、netty-codec-base。
  - 可选依赖 brotli4j 及其多平台原生包（Linux x86_64/aarch64/riscv64、macOS x86_64/aarch64、Windows x86_64）。
- 运行时依赖
  - BrotliEncoder 依赖 com.aayushatharva.brotli4j.encoder.BrotliEncoderChannel。
  - BrotliDecoder 依赖 com.aayushatharva.brotli4j.decoder.DecoderJNI.Wrapper。

```mermaid
graph TB
P["pom.xml<br/>codec-compression"] --> N1["netty-common"]
P --> N2["netty-buffer"]
P --> N3["netty-transport"]
P --> N4["netty-codec-base"]
P --> B4J["brotli4j (optional)"]
B4J --> LNX["native-linux-*"]
B4J --> OSX["native-osx-*"]
B4J --> WIN["native-windows-*"]
```

**图表来源**
- [pom.xml:35-116](file://codec-compression/pom.xml#L35-L116)

**章节来源**
- [pom.xml:35-116](file://codec-compression/pom.xml#L35-L116)

## 性能考量
- 压缩级别与质量
  - BrotliOptions.DEFAULT 使用 quality=4、mode=TEXT，适合 Web 文本资源（HTML/CSS/JS）。
  - 可根据 CPU 与带宽权衡调整 quality（越高压缩比越好，CPU 消耗越大）。
- 模式选择
  - TEXT：针对 UTF-8 文本优化，适合 Web 资源。
  - GENERIC：通用数据，适合二进制或非文本。
  - FONT：针对字体数据优化（WOFF2）。
- 共享与实例化
  - isSharable=true：减少对象创建，适合长连接复用；但每次 encode 需从 Channel.attr 获取 Writer。
  - isSharable=false：为每个 Pipeline 创建独立实例，减少跨通道访问开销，适合高吞吐场景。
- 输出分片控制
  - BrotliDecoder 的 outputBufferSize/maxForwardBytes 控制输出分片大小，避免单次输出过大导致内存峰值。
  - 对于高度可压缩数据（如大量零字节），解码器会多次 pull 输出，合理设置阈值有助于稳定内存占用。
- 内存优化
  - 优先使用 direct buffer（preferDirect=true）以减少拷贝。
  - 合理设置 inputBufferSize/outputBufferSize，平衡吞吐与内存。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - 类路径缺少 brotli4j 或原生库不可用：
    - 现象：Brotli.ensureAvailability() 抛出异常或 isAvailable() 返回 false。
    - 排查：确认 pom.xml 已引入 brotli4j 及对应平台的 native 包。
  - 解码异常（数据损坏）：
    - 现象：BrotliDecoder 抛出 DecompressionException。
    - 排查：检查上游是否错误截断或篡改了 Brotli 流。
  - 内存峰值过高：
    - 现象：解码大文件时出现 OOM 或 GC 压力。
    - 排查：降低 outputBufferSize/maxForwardBytes，观察分片数量变化。
- 测试用例参考
  - BrotliEncoderTest：验证编码/解码端到端一致性。
  - BrotliDecoderTest：覆盖小/大数据、批量流、高度可压缩数据、非正数 defaultMaxForwardBytes 等边界场景。
  - BrotliIntegrationTest：集成测试编码器与解码器组合。

**章节来源**
- [Brotli.java:58-79](file://codec-compression/src/main/java/io/netty/handler/codec/compression/Brotli.java#L58-L79)
- [BrotliDecoder.java:211-224](file://codec-compression/src/main/java/io/netty/handler/codec/compression/BrotliDecoder.java#L211-L224)
- [BrotliEncoderTest.java:24-84](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliEncoderTest.java#L24-L84)
- [BrotliDecoderTest.java:43-253](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliDecoderTest.java#L43-L253)
- [BrotliIntegrationTest.java:26-38](file://codec-compression/src/test/java/io/netty/handler/codec/compression/BrotliIntegrationTest.java#L26-L38)

## 结论
Netty 的 Brotli 编解码器通过 brotli4j 原生库提供了高效、可配置的压缩能力。结合 BrotliOptions 的质量与模式设置、BrotliEncoder 的共享策略、BrotliDecoder 的输出分片控制，可在 Web 资源压缩场景中取得良好的压缩比与性能平衡。在生产环境中，建议根据数据类型选择合适的 mode 与 quality，并结合 CDN 与浏览器兼容性策略，实现最优的用户体验。

[本节为总结，不直接分析具体文件]

## 附录
- 实际应用示例（Web 资源压缩）
  - HTML/CSS/JavaScript：建议使用 BrotliOptions.DEFAULT（quality=4、mode=TEXT），或在高质量需求下提升 quality。
  - 字体资源：使用 BrotliMode.FONT。
  - 二进制数据：使用 BrotliMode.GENERIC。
- 浏览器兼容性与降级策略
  - 现代浏览器普遍支持 Brotli，可通过响应头协商（如 Accept-Encoding）启用。
  - 对不支持的旧浏览器，可回退至 Gzip/Deflate。
- CDN 与静态资源服务部署
  - 在 CDN 层启用 Brotli 缓存，减少源站压力。
  - 静态资源服务可按 Content-Type 或扩展名决定是否启用 Brotli。
- 性能调优清单
  - 调整 quality 与 mode。
  - 合理设置 isSharable 与实例化策略。
  - 调整 inputBufferSize/outputBufferSize/maxForwardBytes。
  - 优先使用 direct buffer。
  - 监控 GC 与内存峰值，必要时降低输出分片大小。

[本节为通用指导，不直接分析具体文件]