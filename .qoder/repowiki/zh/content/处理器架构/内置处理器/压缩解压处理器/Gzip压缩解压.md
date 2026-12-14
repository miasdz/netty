# Gzip压缩解压

<cite>
**本文档引用的文件**
- [JdkZlibEncoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java)
- [JdkZlibDecoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java)
- [GzipOptions.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/GzipOptions.java)
- [DeflateOptions.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/DeflateOptions.java)
- [StandardCompressionOptions.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/StandardCompressionOptions.java)
- [ZlibWrapper.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibWrapper.java)
- [HttpContentCompressor.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量与调优](#性能考量与调优)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：HTTP服务器启用Gzip示例](#附录http服务器启用gzip示例)

## 简介
本文件聚焦于Netty中Gzip压缩与解压的实现，围绕JdkZlibEncoder与JdkZlibDecoder展开，解释DEFLATE算法的封装、GZIP格式的头尾处理、压缩级别配置选项（1-9级）的性能权衡、流式压缩机制（缓冲策略与内存管理）、RFC 1952标准兼容性，以及在HTTP服务器中启用Gzip压缩响应的完整配置方式。同时提供性能调优建议与常见问题排查方法。

## 项目结构
- codec-compression模块包含压缩编解码器实现，包括基于JDK Deflater/Inflater的JdkZlibEncoder/JdkZlibDecoder，以及GzipOptions等配置类。
- codec-http模块中的HttpContentCompressor负责根据客户端Accept-Encoding协商选择gzip/deflate等编码，并创建对应的编码器。

```mermaid
graph TB
subgraph "HTTP层"
HCC["HttpContentCompressor"]
end
subgraph "压缩编解码层"
ZF["ZlibCodecFactory"]
JZE["JdkZlibEncoder"]
JZD["JdkZlibDecoder"]
GW["ZlibWrapper(GZIP/ZLIB/NONE)"]
GO["GzipOptions"]
DO["DeflateOptions"]
end
HCC --> ZF
ZF --> JZE
ZF --> JZD
JZE --> GW
JZD --> GW
GO --> DO
HCC --> GO
```

**图表来源**
- [HttpContentCompressor.java:302-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L302-L345)
- [JdkZlibEncoder.java:123-137](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L123-L137)
- [JdkZlibDecoder.java:177-207](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L177-L207)
- [ZlibWrapper.java:22-40](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibWrapper.java#L22-L40)
- [GzipOptions.java:23-37](file://codec-compression/src/main/java/io/netty/handler/codec/compression/GzipOptions.java#L23-L37)
- [DeflateOptions.java:37-57](file://codec-compression/src/main/java/io/netty/handler/codec/compression/DeflateOptions.java#L37-L57)

**章节来源**
- [HttpContentCompressor.java:1-482](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L1-L482)
- [JdkZlibEncoder.java:1-357](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L1-L357)
- [JdkZlibDecoder.java:1-623](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L1-L623)

## 核心组件
- JdkZlibEncoder：基于JDK Deflater实现流式压缩，支持ZLIB/GZIP/NONE包装；在GZIP模式下写入固定头并在结束时追加CRC32与未压缩长度尾部。
- JdkZlibDecoder：基于JDK Inflater实现流式解压，解析GZIP头部字段（magic、method、flags、mtime、xlen、fname、comment、fhcrc），校验CRC16/CRC32与ISIZE，支持拼接成员流。
- GzipOptions/DeflateOptions：封装compressionLevel(1-9)、windowBits(9-15)、memLevel(1-9)等参数，用于控制压缩质量、窗口大小与内存占用。
- HttpContentCompressor：根据Accept-Encoding协商选择gzip/deflate等编码，并通过ZlibCodecFactory创建对应编码器。

**章节来源**
- [JdkZlibEncoder.java:123-137](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L123-L137)
- [JdkZlibDecoder.java:177-207](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L177-L207)
- [GzipOptions.java:23-37](file://codec-compression/src/main/java/io/netty/handler/codec/compression/GzipOptions.java#L23-L37)
- [DeflateOptions.java:37-57](file://codec-compression/src/main/java/io/netty/handler/codec/compression/DeflateOptions.java#L37-L57)
- [HttpContentCompressor.java:302-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L302-L345)

## 架构总览
下图展示从HTTP请求到响应压缩的端到端流程：客户端发送Accept-Encoding，服务端协商后通过HttpContentCompressor选择gzip，并使用JdkZlibEncoder进行流式压缩输出。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "HTTP服务器"
participant HCC as "HttpContentCompressor"
participant ZF as "ZlibCodecFactory"
participant JZE as "JdkZlibEncoder"
participant Net as "网络通道"
Client->>Server : HTTP请求(Accept-Encoding : gzip, deflate)
Server->>HCC : beginEncode(response, acceptEncoding)
HCC->>HCC : determineEncoding()
HCC->>ZF : newZlibEncoder(GZIP, level, windowBits, memLevel)
ZF-->>HCC : Encoder实例
HCC->>JZE : encode(ByteBuf)
JZE->>Net : 写出GZIP数据(含头+体+尾)
Net-->>Client : 压缩响应
```

**图表来源**
- [HttpContentCompressor.java:272-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L272-L345)
- [JdkZlibEncoder.java:214-276](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L214-L276)

## 详细组件分析

### JdkZlibEncoder（压缩）
- 职责：将ByteBuf输入按块喂给Deflater，生成压缩输出；在GZIP模式下写入固定头并在close时写入尾部CRC32与未压缩长度。
- 关键行为：
  - 首次写入时根据wrapper决定是否写入GZIP头。
  - 对GZIP模式计算CRC32，并在finish阶段写入尾部。
  - 动态估算输出缓冲区大小，必要时扩容。
  - 支持关闭时flush剩余数据，确保完整性。

```mermaid
classDiagram
class JdkZlibEncoder {
-ZlibWrapper wrapper
-Deflater deflater
-CRC32 crc
-boolean writeHeader
+encode(ctx, in, out)
+allocateBuffer(ctx, msg, preferDirect)
+close(ctx, promise)
-finishEncode(ctx, promise)
-deflate(out)
}
```

**图表来源**
- [JdkZlibEncoder.java:50-60](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L50-L60)
- [JdkZlibEncoder.java:214-276](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L214-L276)
- [JdkZlibEncoder.java:278-340](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L278-L340)

**章节来源**
- [JdkZlibEncoder.java:123-137](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L123-L137)
- [JdkZlibEncoder.java:214-276](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L214-L276)
- [JdkZlibEncoder.java:278-340](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L278-L340)

### JdkZlibDecoder（解压）
- 职责：解析GZIP头部字段，调用Inflater解压数据，校验CRC16/CRC32与ISIZE，支持多成员拼接流。
- 关键行为：
  - 状态机解析GZIP头部：magic、method、flags、mtime、xlen、fname、comment、fhcrc。
  - 解压循环中按需分配输出缓冲，避免零长度写入。
  - 完成解压后读取并校验尾部CRC32与ISIZE。
  - 检测截断流，抛出异常防止不完整数据被当作有效内容。

```mermaid
flowchart TD
Start(["开始"]) --> ReadHdr["读取GZIP头部<br/>校验Magic/Method/Flags"]
ReadHdr --> SkipFields{"跳过可选字段?<br/>XLEN/FNAME/COMMENT/FHCRC"}
SkipFields --> Inflate["调用Inflate解压数据"]
Inflate --> CheckFooter{"是否完成?"}
CheckFooter --> |否| Inflate
CheckFooter --> |是| ReadFooter["读取尾部CRC32与ISIZE"]
ReadFooter --> Verify{"校验通过?"}
Verify --> |是| Done(["结束"])
Verify --> |否| Error(["抛出DecompressionException"])
```

**图表来源**
- [JdkZlibDecoder.java:417-511](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L417-L511)
- [JdkZlibDecoder.java:545-581](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L545-L581)

**章节来源**
- [JdkZlibDecoder.java:177-207](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L177-L207)
- [JdkZlibDecoder.java:417-511](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L417-L511)
- [JdkZlibDecoder.java:545-581](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L545-L581)

### GzipOptions与DeflateOptions（配置）
- compressionLevel：1最快，9最佳压缩，0表示不压缩；默认6。
- windowBits：历史窗口大小的以2为底的对数，范围9-15；越大压缩越好但内存更高；默认15。
- memLevel：内部压缩状态内存分配，范围1-9；越大压缩更快更好但内存更高；默认8。

```mermaid
classDiagram
class DeflateOptions {
+int compressionLevel()
+int windowBits()
+int memLevel()
}
class GzipOptions {
<<extends DeflateOptions>>
}
GzipOptions --|> DeflateOptions
```

**图表来源**
- [DeflateOptions.java:37-57](file://codec-compression/src/main/java/io/netty/handler/codec/compression/DeflateOptions.java#L37-L57)
- [GzipOptions.java:23-37](file://codec-compression/src/main/java/io/netty/handler/codec/compression/GzipOptions.java#L23-L37)

**章节来源**
- [DeflateOptions.java:37-57](file://codec-compression/src/main/java/io/netty/handler/codec/compression/DeflateOptions.java#L37-L57)
- [GzipOptions.java:23-37](file://codec-compression/src/main/java/io/netty/handler/codec/compression/GzipOptions.java#L23-L37)
- [StandardCompressionOptions.java:106-151](file://codec-compression/src/main/java/io/netty/handler/codec/compression/StandardCompressionOptions.java#L106-L151)

### HttpContentCompressor（HTTP层集成）
- 根据Accept-Encoding协商选择目标编码（优先br/zstd/snappy/gzip/deflate）。
- 当选择gzip时，通过ZlibCodecFactory.newZlibEncoder(ZlibWrapper.GZIP, level, windowBits, memLevel)创建编码器。
- 支持contentSizeThreshold阈值控制，仅对超过阈值的响应体进行压缩。

```mermaid
sequenceDiagram
participant HCC as "HttpContentCompressor"
participant ZF as "ZlibCodecFactory"
participant JZE as "JdkZlibEncoder"
HCC->>HCC : determineEncoding(acceptEncoding)
alt 选择gzip
HCC->>ZF : newZlibEncoder(GZIP, level, windowBits, memLevel)
ZF-->>HCC : JdkZlibEncoder
HCC->>JZE : encode(...)
else 选择deflate
HCC->>ZF : newZlibEncoder(ZLIB, ...)
ZF-->>HCC : JdkZlibEncoder
end
```

**图表来源**
- [HttpContentCompressor.java:302-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L302-L345)

**章节来源**
- [HttpContentCompressor.java:272-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L272-L345)

## 依赖关系分析
- JdkZlibEncoder依赖JDK java.util.zip.Deflater与CRC32，按ZlibWrapper决定包装格式。
- JdkZlibDecoder依赖JDK java.util.zip.Inflater与CRC32，按ZlibWrapper决定解包逻辑。
- HttpContentCompressor依赖ZlibCodecFactory与GzipOptions/DeflateOptions，负责协议协商与编码器创建。

```mermaid
graph LR
HCC["HttpContentCompressor"] --> ZF["ZlibCodecFactory"]
ZF --> JZE["JdkZlibEncoder"]
ZF --> JZD["JdkZlibDecoder"]
JZE --> DEF["java.util.zip.Deflater"]
JZE --> CRC["java.util.zip.CRC32"]
JZD --> INF["java.util.zip.Inflater"]
JZD --> CRC
HCC --> GO["GzipOptions"]
GO --> DO["DeflateOptions"]
```

**图表来源**
- [HttpContentCompressor.java:302-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L302-L345)
- [JdkZlibEncoder.java:123-137](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L123-L137)
- [JdkZlibDecoder.java:177-207](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L177-L207)
- [GzipOptions.java:23-37](file://codec-compression/src/main/java/io/netty/handler/codec/compression/GzipOptions.java#L23-L37)
- [DeflateOptions.java:37-57](file://codec-compression/src/main/java/io/netty/handler/codec/compression/DeflateOptions.java#L37-L57)

**章节来源**
- [HttpContentCompressor.java:302-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L302-L345)
- [JdkZlibEncoder.java:123-137](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L123-L137)
- [JdkZlibDecoder.java:177-207](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L177-L207)

## 性能考量与调优
- 压缩级别（1-9）：
  - 1：最快压缩，CPU低，压缩率较低。
  - 6：默认平衡点，兼顾速度与压缩率。
  - 9：最佳压缩率，CPU开销高。
  - 0：禁用压缩。
- windowBits（9-15）：
  - 增大窗口提升压缩率，但增加内存占用；默认15适合大多数场景。
- memLevel（1-9）：
  - 增大内存分配可提升压缩速度和质量，但增加内存使用；默认8。
- 缓冲策略与内存管理：
  - 编码器估算输出缓冲大小，必要时扩容；GZIP头写入与尾部CRC32/ISIZE写入在close阶段完成。
  - 解码器按需分配输出缓冲，避免零长度写入；达到阈值时前移缓冲，限制内存增长。
- CPU使用率控制：
  - 在高并发下，适当降低compressionLevel或提高contentSizeThreshold以减少CPU压力。
  - 结合业务特征（文本/二进制）调整windowBits与memLevel。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见错误与原因：
  - “Input is not in the GZIP format”：输入非GZIP格式或magic不匹配。
  - “Unsupported compression method”：method不为DEFLATED。
  - “Reserved flags are set”：保留位被设置。
  - “CRC value mismatch / CRC16 value mismatch”：CRC校验失败，可能传输损坏或编码不一致。
  - “Number of bytes mismatch”：ISIZE与实际解压长度不符。
  - “Input ended before the end of the compressed stream”：流被截断，未完成压缩。
- 排查步骤：
  - 确认两端均使用GZIP包装（ZlibWrapper.GZIP）。
  - 检查Accept-Encoding协商结果与编码器创建参数一致。
  - 验证网络传输无损坏，重试或抓包分析。
  - 若启用拼接成员流，确保每个成员尾部完整。

**章节来源**
- [JdkZlibDecoder.java:417-511](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L417-L511)
- [JdkZlibDecoder.java:545-581](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L545-L581)
- [JdkZlibDecoder.java:378-388](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L378-L388)

## 结论
Netty的Gzip压缩解压由JdkZlibEncoder与JdkZlibDecoder协同完成，严格遵循RFC 1952规范，提供灵活的压缩级别、窗口大小与内存级别配置。HttpContentCompressor在HTTP层完成协议协商与编码器装配，便于在生产环境中快速启用Gzip压缩。通过合理配置与监控，可在带宽节省与CPU开销之间取得平衡。

[本节为总结性内容，不直接分析具体文件]

## 附录：HTTP服务器启用Gzip示例
- 在HTTP服务器的ChannelPipeline中添加HttpContentCompressor，并传入GzipOptions（compressionLevel、windowBits、memLevel）。
- 客户端需发送Accept-Encoding: gzip，服务端将根据q值协商选择gzip。
- 可通过contentSizeThreshold控制仅对大于阈值的响应体进行压缩。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant HCC as "HttpContentCompressor"
participant ZF as "ZlibCodecFactory"
participant JZE as "JdkZlibEncoder"
App->>HCC : new HttpContentCompressor(gzipOptions)
HCC->>ZF : newZlibEncoder(GZIP, level, windowBits, memLevel)
ZF-->>HCC : JdkZlibEncoder
App->>HCC : addHandler(HCC)
Note over HCC,JZE : 后续响应经HCC协商与JZE压缩输出
```

**图表来源**
- [HttpContentCompressor.java:302-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L302-L345)
- [GzipOptions.java:23-37](file://codec-compression/src/main/java/io/netty/handler/codec/compression/GzipOptions.java#L23-L37)
- [StandardCompressionOptions.java:106-151](file://codec-compression/src/main/java/io/netty/handler/codec/compression/StandardCompressionOptions.java#L106-L151)

**章节来源**
- [HttpContentCompressor.java:272-345](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpContentCompressor.java#L272-L345)
- [GzipOptions.java:23-37](file://codec-compression/src/main/java/io/netty/handler/codec/compression/GzipOptions.java#L23-L37)
- [StandardCompressionOptions.java:106-151](file://codec-compression/src/main/java/io/netty/handler/codec/compression/StandardCompressionOptions.java#L106-L151)