# 编解码API

<cite>
**本文引用的文件**
- [ByteToMessageDecoder.java](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java)
- [HttpServerCodec.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java)
- [HttpRequestDecoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java)
- [MqttMessage.java](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java)
- [MqttMessageFactory.java](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java)
- [RedisMessage.java](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisMessage.java)
- [RedisEncoder.java](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件面向Netty编解码模块，系统性梳理并文档化以下关键API与使用要点：
- 流式解码基类 ByteToMessageDecoder：帧检测、消息聚合、内存管理、错误恢复。
- HTTP编解码器 HttpServerCodec 及其请求解码器 HttpRequestDecoder：HTTP请求解析、分块处理、头部校验、管道深度限制。
- MQTT消息模型 MqttMessage 与工厂 MqttMessageFactory：固定头、可变头、负载的统一抽象与构造。
- Redis编解码接口与编码器 RedisMessage 与 RedisEncoder：RESP协议编码、数组/批量字符串流式输出。

同时提供HTTP、MQTT、Redis三类协议的编解码使用示例路径、自定义协议开发建议、消息聚合与分片处理策略、错误恢复机制以及性能优化与内存最佳实践。

## 项目结构
本仓库采用按协议/功能划分的模块化组织方式，编解码相关代码主要分布在以下模块：
- codec-base：通用编解码基础设施（如 ByteToMessageDecoder）。
- codec-http：HTTP协议编解码（如 HttpServerCodec、HttpRequestDecoder）。
- codec-mqtt：MQTT协议编解码（如 MqttMessage、MqttMessageFactory）。
- codec-redis：Redis协议编解码（如 RedisMessage、RedisEncoder）。

```mermaid
graph TB
subgraph "基础编解码"
BTD["ByteToMessageDecoder"]
end
subgraph "HTTP编解码"
HSC["HttpServerCodec"]
HRD["HttpRequestDecoder"]
end
subgraph "MQTT编解码"
MM["MqttMessage"]
MMF["MqttMessageFactory"]
end
subgraph "Redis编解码"
RM["RedisMessage"]
RE["RedisEncoder"]
end
HSC --> HRD
HSC --> BTD
MMF --> MM
RE --> RM
```

图表来源
- [ByteToMessageDecoder.java:78-605](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java#L78-L605)
- [HttpServerCodec.java:52-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L342)
- [HttpRequestDecoder.java:91-399](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java#L91-L399)
- [MqttMessage.java:25-93](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java#L25-L93)
- [MqttMessageFactory.java:25-103](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java#L25-L103)
- [RedisMessage.java:20-26](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisMessage.java#L20-L26)
- [RedisEncoder.java:34-215](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java#L34-L215)

章节来源
- [ByteToMessageDecoder.java:78-605](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java#L78-L605)
- [HttpServerCodec.java:52-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L342)
- [HttpRequestDecoder.java:91-399](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java#L91-L399)
- [MqttMessage.java:25-93](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java#L25-L93)
- [MqttMessageFactory.java:25-103](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java#L25-L103)
- [RedisMessage.java:20-26](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisMessage.java#L20-L26)
- [RedisEncoder.java:34-215](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java#L34-L215)

## 核心组件
- ByteToMessageDecoder：将字节流解码为业务消息的基类，负责累积缓冲、帧检测、调用子类 decode()、自动释放与内存回收、重入保护、输入关闭清理等。
- HttpServerCodec：组合 HttpRequestDecoder 与 HttpResponseEncoder 的服务器端HTTP编解码器，支持最大管道深度、头部校验、升级移除等。
- HttpRequestDecoder：将HTTP字节流解码为 HttpRequest 与 HttpContent，提供大量可配置参数以控制内存与解析行为。
- MqttMessage：MQTT消息统一抽象，包含固定头、可变头与负载，并提供静态常量消息（PINGREQ/PINGRESP/DISCONNECT）及解码结果。
- MqttMessageFactory：根据固定头类型创建具体MQTT消息实例或无效消息。
- RedisMessage：Redis编解码的基础接口，作为RESP协议消息类型的统一入口。
- RedisEncoder：将RedisMessage序列化为RESP字节流，支持简单字符串、整数、完整/流式BulkString、Array等类型。

章节来源
- [ByteToMessageDecoder.java:78-605](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java#L78-L605)
- [HttpServerCodec.java:52-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L342)
- [HttpRequestDecoder.java:91-399](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java#L91-L399)
- [MqttMessage.java:25-93](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java#L25-L93)
- [MqttMessageFactory.java:25-103](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java#L25-L103)
- [RedisMessage.java:20-26](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisMessage.java#L20-L26)
- [RedisEncoder.java:34-215](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java#L34-L215)

## 架构总览
下图展示HTTP服务器端编解码在Pipeline中的典型位置与交互流程：客户端请求进入后由 HttpServerCodec 内部组合的 HttpRequestDecoder 完成解析，随后交由上层业务处理器；响应侧由 HttpResponseEncoder 编码写出。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Pipeline as "ChannelPipeline"
participant Codec as "HttpServerCodec"
participant Decoder as "HttpRequestDecoder"
participant Encoder as "HttpResponseEncoder"
participant App as "业务处理器"
Client->>Pipeline : TCP数据
Pipeline->>Codec : channelRead(ByteBuf)
Codec->>Decoder : decode(ByteBuf, out)
Decoder-->>Codec : HttpRequest/HttpContent
Codec->>App : fireChannelRead(HttpRequest/HttpContent)
App->>Encoder : write(HttpResponse/LastHttpContent)
Encoder-->>Client : 编码后的HTTP响应
```

图表来源
- [HttpServerCodec.java:52-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L342)
- [HttpRequestDecoder.java:91-399](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java#L91-L399)

## 详细组件分析

### ByteToMessageDecoder 流式解码器
- 职责
  - 累积输入字节到内部缓冲区，避免频繁复制。
  - 通过 Cumulator 策略合并缓冲（MERGE_CUMULATOR 拷贝合并，COMPOSITE_CUMULATOR 组合缓冲）。
  - 循环调用子类 decode()，直到无更多可读字节或不再产出新消息。
  - 自动释放已消费缓冲、定期 discardSomeReadBytes() 防止内存膨胀。
  - 重入保护与 handlerRemoved 清理，确保资源安全释放。
- 关键API
  - setSingleDecode(boolean)：每次channelRead仅解码一条消息，适合协议升级场景。
  - setCumulator(Cumulator)：替换累积策略。
  - setDiscardAfterReads(int)：设置触发discardSomeReadBytes()的读取次数阈值。
  - actualReadableBytes()/internalBuffer()：访问内部累积缓冲（谨慎使用）。
  - decode(ChannelHandlerContext, ByteBuf, List<Object>)：子类实现的核心解码逻辑。
  - decodeLast(...)：通道非活跃时的最后一次解码清理。
- 帧检测与聚合
  - 建议在流水线前端使用 DelimiterBasedFrameDecoder、FixedLengthFrameDecoder、LengthFieldBasedFrameDecoder、LineBasedFrameDecoder 进行帧切分。
  - 若需自定义帧检测，务必检查 readableBytes() 是否足够，未满足时不修改readerIndex并返回等待更多数据。
- 内存与错误处理
  - 避免直接 readBytes() 导致泄漏，优先使用 readSlice() 派生缓冲。
  - 当 decode() 未消费任何输入却产出消息会抛出异常，防止死循环。
  - 输入关闭时调用 channelInputClosed() 与 decodeLast() 做收尾。

```mermaid
flowchart TD
Start(["channelRead(ByteBuf)"]) --> Merge["Cumulator.cumulate(累积缓冲)"]
Merge --> CallDecode["callDecode(ctx, in, out)"]
CallDecode --> Loop{"in.isReadable() ?"}
Loop --> |是| Decode["decode(ctx, in, out)"]
Decode --> CheckOut{"out.size()>0 ?"}
CheckOut --> |是| Fire["fireChannelRead(out)"]
Fire --> CheckRemoved{"ctx.isRemoved() ?"}
CheckRemoved --> |是| Break["跳出循环"]
CheckRemoved --> |否| Continue["继续循环"]
CheckOut --> |否| ReadCheck{"oldInputLength == in.readableBytes() ?"}
ReadCheck --> |是| Throw["抛出DecoderException"]
ReadCheck --> |否| Single{"singleDecode ?"}
Single --> |是| Break
Single --> |否| Loop
Loop --> |否| Cleanup["release/clear/discard"]
Cleanup --> End(["结束"])
```

图表来源
- [ByteToMessageDecoder.java:286-517](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java#L286-L517)

章节来源
- [ByteToMessageDecoder.java:78-605](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java#L78-L605)

### HttpServerCodec 与 HttpRequestDecoder
- HttpServerCodec
  - 组合 HttpRequestDecoder 与 HttpResponseEncoder，简化服务端HTTP实现。
  - 默认启用头部校验，推荐始终开启以防止CRLF注入攻击。
  - 支持最大管道深度限制（DEFAULT_MAX_PIPELINE_DEPTH），超出则丢弃后续请求并在首个响应写出后关闭连接。
  - upgradeFrom()：从HTTP升级到其它协议时移除自身。
- HttpRequestDecoder
  - 将HTTP字节流解码为 HttpRequest 与 HttpContent。
  - 提供多项配置：maxInitialLineLength、maxHeaderSize、maxChunkSize、allowDuplicateContentLengths、allowPartialChunks、initialBufferSize等。
  - 针对常见头部与方法名（Host/Accept/Connection/Content-Type/Content-Length、GET/POST、HTTP/1.0/1.1）做了快速路径优化。
  - createInvalidMessage() 用于构造非法请求对象。

```mermaid
classDiagram
class HttpServerCodec {
+upgradeFrom(ctx)
+HttpServerCodec(config)
+HttpServerCodec(config, maxPipelineDepth)
}
class HttpRequestDecoder {
+HttpRequestDecoder()
+HttpRequestDecoder(config)
+createMessage(initialLine)
+splitHeaderName(sb,start,length)
+isDecodingRequest()
}
class HttpResponseEncoder
HttpServerCodec --> HttpRequestDecoder : "组合"
HttpServerCodec --> HttpResponseEncoder : "组合"
```

图表来源
- [HttpServerCodec.java:52-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L342)
- [HttpRequestDecoder.java:91-399](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java#L91-L399)

章节来源
- [HttpServerCodec.java:52-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L342)
- [HttpRequestDecoder.java:91-399](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java#L91-L399)

### MQTT消息模型与工厂
- MqttMessage
  - 统一表示所有MQTT消息类型，包含 fixedHeader、variableHeader、payload 与 decoderResult。
  - 提供静态常量 PINGREQ、PINGRESP、DISCONNECT。
- MqttMessageFactory
  - 根据固定头 messageType 创建对应具体消息类型（CONNECT、CONNACK、SUBSCRIBE、PUBLISH等）。
  - 提供 newInvalidMessage(Throwable) 与 newInvalidMessage(MqttFixedHeader, Object, Throwable) 用于错误场景。

```mermaid
classDiagram
class MqttMessage {
+fixedHeader()
+variableHeader()
+payload()
+decoderResult()
}
class MqttMessageFactory {
+newMessage(fixedHeader, variableHeader, payload)
+newInvalidMessage(cause)
+newInvalidMessage(fixedHeader, variableHeader, cause)
}
MqttMessageFactory --> MqttMessage : "创建"
```

图表来源
- [MqttMessage.java:25-93](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java#L25-L93)
- [MqttMessageFactory.java:25-103](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java#L25-L103)

章节来源
- [MqttMessage.java:25-93](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessage.java#L25-L93)
- [MqttMessageFactory.java:25-103](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java#L25-L103)

### Redis编解码接口与编码器
- RedisMessage
  - RESP协议消息的基础接口，作为编解码的统一入口。
- RedisEncoder
  - 将 RedisMessage 编码为RESP字节流，支持多种消息类型：InlineCommand、SimpleString、Error、Integer、FullBulkString、BulkStringHeader/BulkStringContent、ArrayHeader/Array。
  - 支持流式数组输出（先写ArrayHeader，再逐个子元素写入）。
  - 对简单消息内容禁止换行符，避免协议违规。

```mermaid
classDiagram
class RedisMessage
class RedisEncoder {
+encode(ctx, msg, out)
-writeRedisMessage(allocator, msg, out)
-writeString(allocator, type, content, out)
-writeIntegerMessage(allocator, msg, out)
-writeBulkStringHeader(allocator, msg, out)
-writeBulkStringContent(allocator, msg, out)
-writeFullBulkStringMessage(allocator, msg, out)
-writeArrayHeader(allocator, msg, out)
-writeArrayMessage(allocator, msg, out)
}
RedisEncoder --> RedisMessage : "编码"
```

图表来源
- [RedisMessage.java:20-26](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisMessage.java#L20-L26)
- [RedisEncoder.java:34-215](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java#L34-L215)

章节来源
- [RedisMessage.java:20-26](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisMessage.java#L20-L26)
- [RedisEncoder.java:34-215](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java#L34-L215)

## 依赖关系分析
- ByteToMessageDecoder 被协议解码器广泛复用（如HTTP解码器基于其累积与解码循环）。
- HttpServerCodec 依赖 HttpRequestDecoder 与 HttpResponseEncoder，并通过内部队列与标志位管理管道深度与HEAD/CONNECT方法语义。
- MqttMessageFactory 依赖 MqttMessage 及其子类（CONNECT、PUBLISH等）进行实例化。
- RedisEncoder 依赖 RedisMessage 接口及其具体实现，借助消息池与常量进行高效编码。

```mermaid
graph LR
BTD["ByteToMessageDecoder"] --> HRD["HttpRequestDecoder"]
HSC["HttpServerCodec"] --> HRD
HSC --> HRE["HttpResponseEncoder"]
MMF["MqttMessageFactory"] --> MM["MqttMessage"]
RE["RedisEncoder"] --> RM["RedisMessage"]
```

图表来源
- [ByteToMessageDecoder.java:78-605](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java#L78-L605)
- [HttpServerCodec.java:52-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L342)
- [HttpRequestDecoder.java:91-399](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java#L91-L399)
- [MqttMessageFactory.java:25-103](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java#L25-L103)
- [RedisEncoder.java:34-215](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java#L34-L215)

章节来源
- [ByteToMessageDecoder.java:78-605](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java#L78-L605)
- [HttpServerCodec.java:52-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L342)
- [HttpRequestDecoder.java:91-399](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpRequestDecoder.java#L91-L399)
- [MqttMessageFactory.java:25-103](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java#L25-L103)
- [RedisEncoder.java:34-215](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java#L34-L215)

## 性能考虑
- 累积策略选择
  - MERGE_CUMULATOR：通过拷贝合并，适合小缓冲与高频合并场景。
  - COMPOSITE_CUMULATOR：使用 CompositeByteBuf 零拷贝组合，索引更复杂，可能较慢但减少拷贝。
- 单条解码模式
  - setSingleDecode(true) 可降低重入风险，但会带来性能开销，仅在协议升级等必要场景启用。
- 内存回收
  - 合理设置 setDiscardAfterReads(n)，避免累积缓冲无限增长。
  - 避免直接使用 readBytes() 产生泄漏，优先使用 readSlice() 派生缓冲。
- HTTP参数调优
  - maxInitialLineLength、maxHeaderSize、maxChunkSize 应结合业务峰值与内存预算调整。
  - allowPartialChunks 控制分块边界，配合 HttpObjectAggregator 可将分块聚合为完整消息。
- Redis编码优化
  - 使用 FixedRedisMessagePool 缓存数字字节数组，减少分配。
  - 流式数组输出（ArrayHeader + 子元素）降低一次性构建大对象的压力。

[本节为通用指导，无需列出具体文件来源]

## 故障排查指南
- 解码未消费输入却产出消息
  - ByteToMessageDecoder 会在 decode() 未移动readerIndex却产出消息时抛出异常，检查自定义解码逻辑是否正确推进索引。
- 头部校验失败
  - HttpServerCodec 默认启用头部校验，若出现CRLF注入相关异常，请确认上游输入合法性或临时关闭校验（不推荐）。
- 管道深度超限
  - HttpServerCodec 超过 maxPipelineDepth 时会丢弃后续请求并标记 mustCloseAfterResponse，在首个响应写出后关闭连接。
- 无效MQTT消息
  - MqttMessageFactory.newInvalidMessage(...) 可用于携带解码失败的上下文，便于上层定位问题。
- Redis简单消息含换行
  - RedisEncoder 对简单消息内容禁止换行符，若出现异常需检查业务生成内容。

章节来源
- [ByteToMessageDecoder.java:464-517](file://codec-base/src/main/java/io/netty/handler/codec/ByteToMessageDecoder.java#L464-L517)
- [HttpServerCodec.java:207-342](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L207-L342)
- [MqttMessageFactory.java:92-103](file://codec-mqtt/src/main/java/io/netty/handler/codec/mqtt/MqttMessageFactory.java#L92-L103)
- [RedisEncoder.java:103-117](file://codec-redis/src/main/java/io/netty/handler/codec/redis/RedisEncoder.java#L103-L117)

## 结论
Netty编解码模块提供了从通用流式解码到多协议编解码的完整能力。通过 ByteToMessageDecoder 的累积与解码循环、HttpServerCodec 的安全默认配置与管道深度保护、MqttMessage 的统一抽象与工厂构造、RedisEncoder 的高效RESP编码，开发者可以构建高性能、可扩展且安全的网络服务。在实际工程中，应根据业务特征选择合适的累积策略、解码粒度与内存回收策略，并结合协议特性进行帧切分与聚合，以实现稳定可靠的编解码链路。

[本节为总结性内容，无需列出具体文件来源]

## 附录
- HTTP编解码使用示例路径
  - 服务端初始化参考：example/src/main/java/io/netty/example/http/server/...
  - 客户端请求参考：example/src/main/java/io/netty/example/http/client/...
- MQTT编解码使用示例路径
  - HeartBeat示例参考：example/src/main/java/io/netty/example/mqtt/heartBeat/...
- Redis编解码使用示例路径
  - Redis示例参考：example/src/main/java/io/netty/example/redis/...

[本节为概念性指引，无需列出具体文件来源]