# Deflate压缩解压

<cite>
**本文引用的文件**
- [ZlibWrapper.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibWrapper.java)
- [JdkZlibEncoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java)
- [JdkZlibDecoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java)
- [JZlibEncoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java)
- [JZlibDecoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibDecoder.java)
- [ZlibEncoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibEncoder.java)
- [ZlibDecoder.java](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibDecoder.java)
- [pom.xml](file://codec-compression/pom.xml)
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
本文件面向Netty的Deflate编解码处理器，系统性说明：
- Deflate算法的核心原理（LZ77与Huffman编码的结合）
- JdkZlibEncoder/JdkZlibDecoder、JZlibEncoder/JZlibDecoder的配置项（压缩级别、窗口大小、内存等级、最大分配等）
- ZlibWrapper枚举的作用及ZLIB/GZIP/RAW DEFLATE三种包装格式的差异与适用场景
- 编解码流程、错误处理、内存泄漏防护与资源管理最佳实践
- 在不同网络协议中的使用建议与示例路径

## 项目结构
Netty的压缩编解码实现位于模块netty-codec-compression中。与Deflate相关的核心类包括：
- 抽象基类：ZlibEncoder、ZlibDecoder
- JDK实现：JdkZlibEncoder、JdkZlibDecoder
- jzlib实现：JZlibEncoder、JZlibDecoder
- 包装格式枚举：ZlibWrapper

```mermaid
graph TB
subgraph "编解码抽象"
ZEnc["ZlibEncoder"]
ZDec["ZlibDecoder"]
end
subgraph "JDK实现"
JDEnc["JdkZlibEncoder"]
JDDec["JdkZlibDecoder"]
end
subgraph "jzlib实现"
JZEnc["JZlibEncoder"]
JZDec["JZlibDecoder"]
end
Wrap["ZlibWrapper<br/>ZLIB / GZIP / NONE / ZLIB_OR_NONE"]
ZEnc --> JDEnc
ZEnc --> JZEnc
ZDec --> JDDec
ZDec --> JZDec
JDEnc --> Wrap
JDDec --> Wrap
JZEnc --> Wrap
JZDec --> Wrap
```

图表来源
- [ZlibEncoder.java:26-54](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibEncoder.java#L26-L54)
- [ZlibDecoder.java:28-96](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibDecoder.java#L28-L96)
- [JdkZlibEncoder.java:36-357](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L36-L357)
- [JdkZlibDecoder.java:32-623](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L32-L623)
- [JZlibEncoder.java:37-402](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L37-L402)
- [JZlibDecoder.java:27-256](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibDecoder.java#L27-L256)
- [ZlibWrapper.java:22-41](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibWrapper.java#L22-L41)

章节来源
- [pom.xml:26-156](file://codec-compression/pom.xml#L26-L156)

## 核心组件
- ZlibWrapper：定义Deflate数据的容器封装格式（ZLIB、GZIP、NONE、ZLIB_OR_NONE），用于控制头部/尾部校验和元数据。
- JdkZlibEncoder/JdkZlibDecoder：基于JDK java.util.zip.Deflater/Inflater的实现，支持GZIP头尾校验、字典、流结束检测等。
- JZlibEncoder/JZlibDecoder：基于第三方jzlib库的实现，暴露windowBits与memLevel等更细粒度的压缩参数。
- ZlibEncoder/ZlibDecoder：抽象基类，统一编码器/解码器接口与缓冲区分配策略。

章节来源
- [ZlibWrapper.java:22-41](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibWrapper.java#L22-L41)
- [JdkZlibEncoder.java:36-357](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L36-L357)
- [JdkZlibDecoder.java:32-623](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L32-L623)
- [JZlibEncoder.java:37-402](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L37-L402)
- [JZlibDecoder.java:27-256](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibDecoder.java#L27-L256)
- [ZlibEncoder.java:26-54](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibEncoder.java#L26-L54)
- [ZlibDecoder.java:28-96](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibDecoder.java#L28-L96)

## 架构总览
Deflate在Netty中以“编码器/解码器”的形式接入ChannelPipeline。JDK与jzlib两套实现共享同一抽象接口，便于按需切换。ZlibWrapper决定输出/输入数据的封装格式，影响头部写入、CRC/ADLER校验以及流结束语义。

```mermaid
sequenceDiagram
participant App as "应用层"
participant Enc as "JdkZlibEncoder/JZlibEncoder"
participant Net as "网络通道"
participant Dec as "JdkZlibDecoder/JZlibDecoder"
App->>Enc : 写入ByteBuf(明文)
Enc->>Enc : 选择wrapper(ZLIB/GZIP/NONE)
Enc->>Net : 写出压缩帧(含头/尾或裸流)
Net-->>Dec : 接收压缩帧
Dec->>Dec : 解析wrapper并校验(如GZIP CRC)
Dec->>App : 写出解压缩后的ByteBuf
```

图表来源
- [JdkZlibEncoder.java:214-350](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L214-L350)
- [JdkZlibDecoder.java:214-351](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L214-L351)
- [JZlibEncoder.java:262-395](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L262-L395)
- [JZlibDecoder.java:138-238](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibDecoder.java#L138-L238)

## 详细组件分析

### Deflate算法核心原理
- LZ77滑动窗口匹配：将重复出现的字节序列替换为“距离+长度”指针，减少冗余。
- Huffman编码：对LZ77产生的符号进行变长编码，进一步降低比特数。
- 组合方式：先LZ77后Huffman，形成标准的deflate数据流；ZLIB/GZIP在其上增加头部/尾部校验信息。

本节为概念性说明，不直接分析具体源码文件。

### ZlibWrapper枚举与包装格式
- ZLIB：RFC1950，包含2字节头部与ADLER32尾部校验。
- GZIP：RFC1952，包含文件头、可选扩展字段、CRC32与ISIZE尾部。
- NONE：裸deflate流，无头尾，常用于WebSocket permessage-deflate等场景。
- ZLIB_OR_NONE：仅用于解码，自动探测是ZLIB还是裸deflate。

适用场景与转换方法：
- 通用二进制传输：优先ZLIB，兼容性好。
- 需要标准归档/工具链互操作：GZIP。
- 低开销、已有上层协议边界：NONE。
- 未知格式输入：ZLIB_OR_NONE自动探测。

章节来源
- [ZlibWrapper.java:22-41](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibWrapper.java#L22-L41)

### JdkZlibEncoder（JDK实现）
- 压缩级别：构造参数compressionLevel，范围[0,9]，默认6；-1表示底层默认。
- 包装格式：通过ZlibWrapper指定，GZIP会写入固定头并在结束时追加CRC32与ISIZE。
- 内存与缓冲：内部维护临时堆缓冲，按输入估算输出大小，必要时扩容；提供系统属性控制初始输出缓冲大小与输入拷贝上限。
- 关闭与收尾：finishEncode确保写入尾部并调用底层end释放资源。

章节来源
- [JdkZlibEncoder.java:76-177](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L76-L177)
- [JdkZlibEncoder.java:214-350](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L214-L350)

### JdkZlibDecoder（JDK实现）
- 包装格式：支持GZIP、NONE、ZLIB、ZLIB_OR_NONE；GZIP需完整解析头部与尾部CRC32/ISIZE。
- 最大分配：maxAllocation限制解压器输出缓冲增长，防止恶意/异常数据导致OOM。
- 流结束与截断检测：detectTruncation在非NONE模式下启用，decodeLast检查是否提前结束。
- 字典：当Inflator请求字典时，若未配置则抛出异常；支持预设字典。

章节来源
- [JdkZlibDecoder.java:177-207](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L177-L207)
- [JdkZlibDecoder.java:214-351](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L214-L351)
- [JdkZlibDecoder.java:378-402](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L378-L402)

### JZlibEncoder（jzlib实现）
- 压缩级别：compressionLevel，范围[0,9]，默认6。
- 窗口大小：windowBits，范围[9,15]，越大压缩率越高但内存占用更高。
- 内存等级：memLevel，范围[1,9]，越大压缩更快且更好，但内存占用更高。
- 包装格式：ZlibWrapper，内部通过ZlibUtil转换；GZIP会在末尾写入ADLER32/CRC32。
- 关闭与收尾：finishEncode调用Z_FINISH并释放底层资源。

章节来源
- [JZlibEncoder.java:96-142](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L96-L142)
- [JZlibEncoder.java:262-395](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L262-L395)

### JZlibDecoder（jzlib实现）
- 包装格式：ZlibWrapper，初始化时转换。
- 最大分配：maxAllocation限制输出缓冲增长，避免OOM。
- 流结束：Z_STREAM_END时标记finished并释放底层资源。
- 字典：支持预设字典，当需要字典但未设置时失败。

章节来源
- [JZlibDecoder.java:82-92](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibDecoder.java#L82-L92)
- [JZlibDecoder.java:138-238](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibDecoder.java#L138-L238)

### 编解码流程图（以JDK实现为例）
```mermaid
flowchart TD
Start(["进入encode/decode"]) --> CheckFinished{"已关闭?"}
CheckFinished --> |是| PassThrough["透传输入/跳过"]
CheckFinished --> |否| Prepare["准备输入/输出缓冲"]
Prepare --> CompressOrInflate{"压缩/解压"}
CompressOrInflate --> |压缩| WriteHeader{"是否需要写头?"}
WriteHeader --> |是| WriteHdr["写入GZIP头或ZLIB头"]
WriteHeader --> |否| DoCompress["调用底层Deflater"]
DoCompress --> FlushCheck{"需要刷新?"}
FlushCheck --> |是| SyncFlush["SYNC_FLUSH"]
FlushCheck --> |否| Continue["继续"]
SyncFlush --> Continue
Continue --> EndCheck{"完成?"}
EndCheck --> |否| Prepare
EndCheck --> |是| Finish["写入尾部(CRC/ISIZE)并释放资源"]
Finish --> End(["返回"])
```

图表来源
- [JdkZlibEncoder.java:214-350](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L214-L350)
- [JdkZlibDecoder.java:214-351](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L214-L351)

## 依赖关系分析
- 模块依赖：netty-codec-compression依赖netty-common、netty-buffer、netty-transport、netty-codec-base。
- 可选依赖：jzlib、compress-lzf、lz4-java、lzma-java、zstd-jni、brotli4j及其原生库。
- 测试依赖：mockito、junit、assertj、commons-compress（Bzip2测试）。

```mermaid
graph LR
A["netty-codec-compression"] --> B["netty-common"]
A --> C["netty-buffer"]
A --> D["netty-transport"]
A --> E["netty-codec-base"]
A -.optional.-> F["jzlib"]
A -.optional.-> G["compress-lzf"]
A -.optional.-> H["lz4-java"]
A -.optional.-> I["lzma-java"]
A -.optional.-> J["zstd-jni"]
A -.optional.-> K["brotli4j + native-*"]
```

图表来源
- [pom.xml:35-156](file://codec-compression/pom.xml#L35-L156)

章节来源
- [pom.xml:35-156](file://codec-compression/pom.xml#L35-L156)

## 性能考量
- 压缩级别与速度/体积权衡：level越低越快但体积更大，level越高越慢但体积更小。
- 窗口大小与内存：windowBits增大提升压缩率但增加内存占用；memLevel增大提升速度与质量但增加内存。
- 输出缓冲估算：JdkZlibEncoder根据输入大小估算输出缓冲，必要时扩容；JZlibEncoder计算wrapperOverhead并预留空间。
- 最大分配保护：ZlibDecoder.maxAllocation限制解压器输出缓冲增长，防止恶意数据导致OOM。
- 流结束与截断：JdkZlibDecoder在非NONE模式下检测截断，避免部分数据被误认为完整。

章节来源
- [JdkZlibEncoder.java:278-300](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L278-L300)
- [JZlibEncoder.java:290-312](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L290-L312)
- [ZlibDecoder.java:62-84](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibDecoder.java#L62-L84)
- [JdkZlibDecoder.java:378-402](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L378-L402)

## 故障排查指南
- 压缩失败：检查compressionLevel、windowBits、memLevel是否在合法范围；确认wrapper与对端一致。
- 解压失败：
  - GZIP CRC/ISIZE不匹配：检查是否被中间代理修改或截断。
  - 字典不匹配：确保两端使用相同预设字典。
  - 流截断：在非NONE模式下，decodeLast会抛出截断异常。
- 内存溢出：
  - 设置合理的maxAllocation，避免无限增长。
  - 关注prepareDecompressBuffer抛出的“达到最大大小”异常。
- 资源泄漏：
  - 编码器close()与finishEncode确保底层Deflater.end()/deflateEnd()被调用。
  - 解码器handlerRemoved0中确保Inflator.end()被调用。

章节来源
- [JdkZlibEncoder.java:303-350](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L303-L350)
- [JZlibEncoder.java:324-395](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L324-L395)
- [JdkZlibDecoder.java:378-415](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L378-L415)
- [ZlibDecoder.java:62-93](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibDecoder.java#L62-L93)

## 结论
Netty的Deflate编解码通过统一的抽象接口与两种实现（JDK与jzlib）提供了灵活、可控的压缩能力。ZlibWrapper明确了不同包装格式的边界与校验语义，配合压缩级别、窗口大小、内存等级与最大分配等参数，可在性能、体积与安全性之间取得平衡。在生产环境中，建议：
- 明确选择ZLIB/GZIP/NONE，保证对端一致。
- 合理设置压缩级别与jzlib的windowBits/memLevel。
- 始终设置maxAllocation，防止OOM。
- 正确调用close/finishEncode，确保资源释放。
- 针对GZIP严格校验CRC/ISIZE，防范截断与篡改。

## 附录

### 配置选项速查
- 压缩级别（compressionLevel）：0-9，默认6；-1表示底层默认（JDK）。
- 窗口大小（windowBits）：9-15，默认15（jzlib）。
- 内存等级（memLevel）：1-9，默认8（jzlib）。
- 最大分配（maxAllocation）：>=0，0表示由分配器决定（解码器）。
- 包装格式（ZlibWrapper）：ZLIB、GZIP、NONE、ZLIB_OR_NONE（仅解码）。

章节来源
- [JdkZlibEncoder.java:86-137](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L86-L137)
- [JZlibEncoder.java:96-142](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L96-L142)
- [ZlibDecoder.java:42-50](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibDecoder.java#L42-L50)
- [ZlibWrapper.java:22-41](file://codec-compression/src/main/java/io/netty/handler/codec/compression/ZlibWrapper.java#L22-L41)

### 实际编解码示例（代码路径指引）
- 服务端HTTP响应压缩：在ChannelPipeline中加入JdkZlibEncoder或JZlibEncoder，选择GZIP包装，设置合适的compressionLevel与windowBits/memLevel。
- WebSocket permessage-deflate：使用NONE包装，避免头尾开销，注意流结束语义由上层协议处理。
- 文件传输：使用ZLIB包装，便于跨平台工具链互操作；如需归档兼容性，改用GZIP。

以上示例可通过参考以下源码路径理解实现细节：
- 编码器入口与收尾：[JdkZlibEncoder.java:214-350](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibEncoder.java#L214-L350)、[JZlibEncoder.java:262-395](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibEncoder.java#L262-L395)
- 解码器入口与收尾：[JdkZlibDecoder.java:214-351](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JdkZlibDecoder.java#L214-L351)、[JZlibDecoder.java:138-238](file://codec-compression/src/main/java/io/netty/handler/codec/compression/JZlibDecoder.java#L138-L238)