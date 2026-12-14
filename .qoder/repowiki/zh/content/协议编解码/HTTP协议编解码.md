# HTTP协议编解码

<cite>
**本文档引用的文件**
- [HttpServerCodec.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java)
- [HttpClientCodec.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java)
- [HttpObjectDecoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java)
- [HttpObjectEncoder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java)
- [Http2FrameCodec.java](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java)
- [Http2ConnectionHandler.java](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java)
- [HttpToHttp2ConnectionHandler.java](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java)
- [InboundHttp2ToHttpAdapter.java](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java)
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
本文件面向HTTP/1.1与HTTP/2的编解码实现，系统性说明请求解析、响应生成、头部处理、分块传输编码等核心能力；深入讲解HttpServerCodec与HttpClientCodec的工作原理与使用要点；并覆盖HTTP消息对象模型、状态码处理、内容协商与缓存控制相关的高级特性。此外，文档还包含HTTP升级机制（如WebSocket、HTTP/2）、管道配置示例、性能优化技巧与常见问题解决方案，帮助读者在Netty中高效构建高性能HTTP服务与客户端。

## 项目结构
- codec-http模块提供HTTP/1.1编解码：
  - HttpServerCodec：服务端组合处理器（解码请求 + 编码响应）
  - HttpClientCodec：客户端组合处理器（编码请求 + 解码响应）
  - HttpObjectDecoder/HttpObjectEncoder：HTTP/1.1通用解码/编码器基类
- codec-http2模块提供HTTP/2编解码：
  - Http2FrameCodec：HTTP/2帧编解码与流管理
  - Http2ConnectionHandler：连接级生命周期、预读前缀、优雅关闭等
  - HttpToHttp2ConnectionHandler / InboundHttp2ToHttpAdapter：HTTP/1.x与HTTP/2之间的适配转换

```mermaid
graph TB
subgraph "HTTP/1.1"
A["HttpServerCodec"] --> B["HttpObjectDecoder"]
A --> C["HttpObjectEncoder"]
D["HttpClientCodec"] --> E["HttpResponseDecoder(继承自HttpObjectDecoder)"]
D --> F["HttpRequestEncoder(继承自HttpObjectEncoder)"]
end
subgraph "HTTP/2"
G["Http2FrameCodec"] --> H["Http2ConnectionHandler"]
I["HttpToHttp2ConnectionHandler"] --> H
J["InboundHttp2ToHttpAdapter"] --> H
end
```

**图示来源**
- [HttpServerCodec.java:52-196](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L196)
- [HttpClientCodec.java:63-244](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L63-L244)
- [HttpObjectDecoder.java:146-356](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L146-L356)
- [HttpObjectEncoder.java:55-100](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L55-L100)
- [Http2FrameCodec.java:144-177](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L144-L177)
- [Http2ConnectionHandler.java:67-109](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L67-L109)
- [HttpToHttp2ConnectionHandler.java:36-69](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java#L36-L69)
- [InboundHttp2ToHttpAdapter.java:41-80](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L41-L80)

**章节来源**
- [HttpServerCodec.java:52-196](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L196)
- [HttpClientCodec.java:63-244](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L63-L244)
- [HttpObjectDecoder.java:146-356](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L146-L356)
- [HttpObjectEncoder.java:55-100](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L55-L100)
- [Http2FrameCodec.java:144-177](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L144-L177)
- [Http2ConnectionHandler.java:67-109](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L67-L109)
- [HttpToHttp2ConnectionHandler.java:36-69](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java#L36-L69)
- [InboundHttp2ToHttpAdapter.java:41-80](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L41-L80)

## 核心组件
- HttpServerCodec
  - 组合HttpRequestDecoder与HttpResponseEncoder，提供服务端HTTP/1.1编解码能力
  - 内置管道深度限制与HEAD/CONNECT特殊处理，支持升级后移除自身
- HttpClientCodec
  - 组合HttpResponseDecoder与HttpRequestEncoder，提供客户端HTTP/1.1编解码能力
  - 维护请求-响应队列，支持CONNECT后透传、缺失响应检测
- HttpObjectDecoder
  - 解析HTTP/1.1初始行、头部、固定长度/可变长度/分块内容
  - 支持重复Content-Length合并、部分分块读取、严格CRLF校验
- HttpObjectEncoder
  - 将FullHttpMessage/HttpMessage/HttpContent编码为ByteBuf
  - 自动选择非分块/分块/空体模式，优化缓冲区分配与写入
- Http2FrameCodec
  - 将HTTP/2帧映射为Http2Frame对象，反之亦然
  - 管理流生命周期、流量控制、升级事件、错误传播
- Http2ConnectionHandler
  - 处理HTTP/2连接前缀、SETTINGS、GOAWAY、优雅关闭
  - 统一异常处理、流关闭、写缓冲刷新
- HttpToHttp2ConnectionHandler / InboundHttp2ToHttpAdapter
  - HTTP/1.x对象与HTTP/2帧的双向适配，含优先级、权重、尾部头扩展

**章节来源**
- [HttpServerCodec.java:52-196](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L196)
- [HttpClientCodec.java:63-244](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L63-L244)
- [HttpObjectDecoder.java:146-356](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L146-L356)
- [HttpObjectEncoder.java:55-100](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L55-L100)
- [Http2FrameCodec.java:144-177](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L144-L177)
- [Http2ConnectionHandler.java:67-109](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L67-L109)
- [HttpToHttp2ConnectionHandler.java:36-69](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java#L36-L69)
- [InboundHttp2ToHttpAdapter.java:41-80](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L41-L80)

## 架构总览
HTTP/1.1与HTTP/2在Netty中以“编解码器+适配器”的方式解耦：
- HTTP/1.1：通过HttpServerCodec/HttpClientCodec组合基础编解码器，完成请求解析与响应生成
- HTTP/2：通过Http2FrameCodec与Http2ConnectionHandler管理帧与连接，配合适配器完成HTTP/1.x与HTTP/2互转

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Codec as "HttpClientCodec"
participant Decoder as "HttpResponseDecoder"
participant Encoder as "HttpRequestEncoder"
participant Server as "服务端"
Client->>Codec : 发送HttpRequest
Codec->>Encoder : encode(HttpRequest)
Encoder-->>Client : ByteBuf(HTTP/1.1请求)
Server-->>Codec : ByteBuf(HTTP/1.1响应)
Codec->>Decoder : decode(ByteBuf)
Decoder-->>Client : HttpResponse/LastHttpContent
```

**图示来源**
- [HttpClientCodec.java:272-300](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L272-L300)
- [HttpClientCodec.java:302-340](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L302-L340)
- [HttpObjectEncoder.java:158-191](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L158-L191)
- [HttpObjectDecoder.java:367-567](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L367-L567)

## 详细组件分析

### HttpServerCodec（服务端HTTP/1.1编解码）
- 职责
  - 组合HttpRequestDecoder与HttpResponseEncoder
  - 维护管道深度限制，防止恶意或异常客户端压满内存
  - 对HEAD/CONNECT进行特殊处理，确保响应体为空时不发送多余数据
  - 支持升级后从管道移除自身
- 关键行为
  - 解码阶段统计方法标志位，限制并发未决请求数
  - 编码阶段根据方法标志清理Transfer-Encoding等头部
  - 当达到最大管道深度时，设置mustCloseAfterResponse并在首个响应写出后关闭连接

```mermaid
classDiagram
class HttpServerCodec {
-long methodQueue
-int methodQueueSize
-Queue~Byte~ methodOverflowQueue
-int maxPipelineDepth
-boolean mustCloseAfterResponse
+upgradeFrom(ctx) void
-enqueueMethod(method) boolean
-pollMethod() byte
}
class HttpRequestDecoder
class HttpResponseEncoder
HttpServerCodec --> HttpRequestDecoder : "组合"
HttpServerCodec --> HttpResponseEncoder : "组合"
```

**图示来源**
- [HttpServerCodec.java:52-196](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L196)
- [HttpServerCodec.java:207-259](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L207-L259)
- [HttpServerCodec.java:303-340](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L303-L340)

**章节来源**
- [HttpServerCodec.java:52-196](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L196)
- [HttpServerCodec.java:207-259](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L207-L259)
- [HttpServerCodec.java:303-340](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L303-L340)

### HttpClientCodec（客户端HTTP/1.1编解码）
- 职责
  - 组合HttpResponseDecoder与HttpRequestEncoder
  - 维护请求-响应队列，跟踪HEAD/CONNECT语义
  - 可选failOnMissingResponse，在通道关闭时抛出PrematureChannelClosureException
  - CONNECT成功后可选择透传后续字节（parseHttpAfterConnectRequest）
- 关键行为
  - 编码阶段记录请求方法到队列
  - 解码阶段根据方法标志判断响应体是否始终为空
  - 通道不活动时检查缺失响应计数并触发异常

```mermaid
flowchart TD
Start(["进入decode"]) --> CheckDone{"done标记?"}
CheckDone --> |是| PassThrough["透传剩余字节"]
CheckDone --> |否| DecodeBase["调用父类解码"]
DecodeBase --> FailCheck{"failOnMissingResponse?"}
FailCheck --> |是| Decrement["递减requestResponseCounter"]
FailCheck --> |否| End(["结束"])
Decrement --> End
PassThrough --> End
```

**图示来源**
- [HttpClientCodec.java:272-300](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L272-L300)
- [HttpClientCodec.java:302-340](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L302-L340)
- [HttpClientCodec.java:404-418](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L404-L418)

**章节来源**
- [HttpClientCodec.java:63-244](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L63-L244)
- [HttpClientCodec.java:272-300](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L272-L300)
- [HttpClientCodec.java:302-340](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L302-L340)
- [HttpClientCodec.java:404-418](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L404-L418)

### HttpObjectDecoder（HTTP/1.1解码核心）
- 职责
  - 解析初始行、头部、内容（固定长度/可变长度/分块）
  - 支持allowDuplicateContentLengths、allowPartialChunks、严格CRLF校验
  - 状态机驱动：READ_INITIAL → READ_HEADER → READ_FIXED_LENGTH_CONTENT/READ_VARIABLE_LENGTH_CONTENT → READ_CHUNK_SIZE/READ_CHUNKED_CONTENT → READ_CHUNK_DELIMITER → READ_CHUNK_FOOTER
- 关键行为
  - 遇到非法消息或分块错误时进入BAD_MESSAGE状态并丢弃后续数据
  - 升级场景下切换到UPGRADED状态，透传原始字节给上层

```mermaid
stateDiagram-v2
[*] --> SKIP_INITIAL_LINE_CHARS
SKIP_INITIAL_LINE_CHARS --> READ_INITIAL : "解析初始行"
READ_INITIAL --> READ_HEADER : "创建消息"
READ_HEADER --> READ_FIXED_LENGTH_CONTENT : "Content-Length"
READ_HEADER --> READ_VARIABLE_LENGTH_CONTENT : "无长度/连接关闭"
READ_HEADER --> READ_CHUNK_SIZE : "Transfer-Encoding : chunked"
READ_FIXED_LENGTH_CONTENT --> READ_FIXED_LENGTH_CONTENT : "继续读取"
READ_FIXED_LENGTH_CONTENT --> READ_HEADER : "读完"
READ_VARIABLE_LENGTH_CONTENT --> READ_HEADER : "连接关闭"
READ_CHUNK_SIZE --> READ_CHUNKED_CONTENT : "chunk大小>0"
READ_CHUNK_SIZE --> READ_CHUNK_FOOTER : "chunk大小=0"
READ_CHUNKED_CONTENT --> READ_CHUNK_DELIMITER : "读完chunk"
READ_CHUNK_DELIMITER --> READ_CHUNK_SIZE : "CRLF"
READ_CHUNK_FOOTER --> READ_HEADER : "尾随头读完"
READ_HEADER --> BAD_MESSAGE : "解析错误"
BAD_MESSAGE --> SKIP_INITIAL_LINE_CHARS : "重置"
```

**图示来源**
- [HttpObjectDecoder.java:221-236](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L221-L236)
- [HttpObjectDecoder.java:367-567](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L367-L567)
- [HttpObjectDecoder.java:570-626](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L570-L626)

**章节来源**
- [HttpObjectDecoder.java:146-356](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L146-L356)
- [HttpObjectDecoder.java:367-567](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L367-L567)
- [HttpObjectDecoder.java:570-626](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L570-L626)

### HttpObjectEncoder（HTTP/1.1编码核心）
- 职责
  - 将FullHttpMessage/HttpMessage/HttpContent编码为ByteBuf
  - 自动选择ST_CONTENT_NON_CHUNK/ST_CONTENT_CHUNK/ST_CONTENT_ALWAYS_EMPTY状态
  - 优化缓冲区分配，避免不必要的拷贝
- 关键行为
  - FullHttpMessage优先处理，减少类型判断开销
  - 分块模式下输出长度十六进制+CRLF，尾部头单独编码
  - 空体或FileRegion特殊处理，保证协议正确性

```mermaid
flowchart TD
Start(["write(msg)"]) --> TypeCheck{"消息类型?"}
TypeCheck --> |FullHttpMessage| EncodeFull["encodeFullHttpMessage"]
TypeCheck --> |HttpMessage| EncodeMsg["encodeJustHttpMessage"]
TypeCheck --> |HttpContent| EncodeContent["encodeHttpContent"]
TypeCheck --> |其他| Passthrough["透传或抛异常"]
EncodeFull --> StateDecide{"内容模式?"}
StateDecide --> |非分块| NonChunk["encodeContentNonChunk"]
StateDecide --> |分块| Chunked["encodeChunkedHttpContent"]
StateDecide --> |空体| Empty["encodeEmptyLastHttpContent"]
NonChunk --> End(["结束"])
Chunked --> End
Empty --> End
```

**图示来源**
- [HttpObjectEncoder.java:158-191](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L158-L191)
- [HttpObjectEncoder.java:307-357](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L307-L357)
- [HttpObjectEncoder.java:496-525](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L496-L525)

**章节来源**
- [HttpObjectEncoder.java:55-100](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L55-L100)
- [HttpObjectEncoder.java:158-191](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L158-L191)
- [HttpObjectEncoder.java:307-357](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L307-L357)
- [HttpObjectEncoder.java:496-525](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectEncoder.java#L496-L525)

### HTTP/2编解码（Http2FrameCodec与Http2ConnectionHandler）
- Http2FrameCodec
  - 将HTTP/2帧映射为Http2Frame对象，反之亦然
  - 管理流ID、流量控制窗口、升级事件、未知帧处理
  - 支持缓冲新流直到SETTINGS_MAX_CONCURRENT_STREAMS允许
- Http2ConnectionHandler
  - 处理连接前缀、SETTINGS、GOAWAY、优雅关闭
  - 统一异常处理，区分连接错误与流错误
  - 刷新逻辑避免死锁，确保写缓冲及时发出

```mermaid
sequenceDiagram
participant App as "应用层"
participant Codec as "Http2FrameCodec"
participant Conn as "Http2ConnectionHandler"
participant Enc as "Http2ConnectionEncoder"
participant Dec as "Http2ConnectionDecoder"
App->>Codec : write(Http2HeadersFrame)
Codec->>Enc : writeHeaders(streamId, headers)
Enc-->>Conn : SETTINGS/PREFACE
Conn-->>App : userEvent(连接就绪)
Dec-->>Codec : onHeadersRead(...)
Codec-->>App : fireChannelRead(Http2HeadersFrame)
```

**图示来源**
- [Http2FrameCodec.java:308-370](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L308-L370)
- [Http2ConnectionHandler.java:404-437](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L404-L437)
- [Http2ConnectionHandler.java:440-449](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L440-L449)

**章节来源**
- [Http2FrameCodec.java:144-177](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L144-L177)
- [Http2FrameCodec.java:308-370](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L308-L370)
- [Http2ConnectionHandler.java:404-437](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L404-L437)
- [Http2ConnectionHandler.java:440-449](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L440-L449)

### HTTP/1.x与HTTP/2适配（HttpToHttp2ConnectionHandler与InboundHttp2ToHttpAdapter）
- HttpToHttp2ConnectionHandler
  - 将HTTP/1.x对象写入转换为HTTP/2帧（HEADERS/DATA/TRAILERS）
  - 支持自定义streamId、SCHEME扩展头、优先级与权重
- InboundHttp2ToHttpAdapter
  - 将HTTP/2帧转换为HTTP/1.x FullHttpMessage
  - 支持立即发送（如1xx、Expect: 100-continue）与内容长度校验

```mermaid
flowchart TD
A["HTTP/1.x HttpMessage/HttpContent"] --> B["HttpToHttp2ConnectionHandler.write"]
B --> C["HttpConversionUtil.toHttp2Headers"]
C --> D["encoder.writeHeaders/writeData"]
E["HTTP/2 HEADERS/DATA"] --> F["InboundHttp2ToHttpAdapter.onHeadersRead/onDataRead"]
F --> G["newMessage(...)/processHeadersBegin"]
G --> H["fireChannelRead(FullHttpMessage)"]
```

**图示来源**
- [HttpToHttp2ConnectionHandler.java:86-152](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java#L86-L152)
- [InboundHttp2ToHttpAdapter.java:120-154](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L120-L154)
- [InboundHttp2ToHttpAdapter.java:225-249](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L225-L249)

**章节来源**
- [HttpToHttp2ConnectionHandler.java:36-69](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java#L36-L69)
- [HttpToHttp2ConnectionHandler.java:86-152](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java#L86-L152)
- [InboundHttp2ToHttpAdapter.java:41-80](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L41-L80)
- [InboundHttp2ToHttpAdapter.java:120-154](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L120-L154)
- [InboundHttp2ToHttpAdapter.java:225-249](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L225-L249)

## 依赖关系分析
- HTTP/1.1编解码依赖链
  - HttpServerCodec/HttpClientCodec → HttpObjectDecoder/HttpObjectEncoder
  - 头部工厂与验证由DefaultHttpHeadersFactory/DefaultHttpHeaders承担
- HTTP/2编解码依赖链
  - Http2FrameCodec → Http2ConnectionHandler → Http2ConnectionEncoder/Decoder
  - 适配器HttpToHttp2ConnectionHandler/InboundHttp2ToHttpAdapter桥接HTTP/1.x与HTTP/2

```mermaid
graph LR
S["HttpServerCodec"] --> D1["HttpObjectDecoder"]
S --> E1["HttpObjectEncoder"]
C["HttpClientCodec"] --> D2["HttpResponseDecoder"]
C --> E2["HttpRequestEncoder"]
F["Http2FrameCodec"] --> H["Http2ConnectionHandler"]
H --> ENC["Http2ConnectionEncoder"]
H --> DEC["Http2ConnectionDecoder"]
T["HttpToHttp2ConnectionHandler"] --> H
A["InboundHttp2ToHttpAdapter"] --> H
```

**图示来源**
- [HttpServerCodec.java:52-196](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L196)
- [HttpClientCodec.java:63-244](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L63-L244)
- [Http2FrameCodec.java:144-177](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L144-L177)
- [Http2ConnectionHandler.java:67-109](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L67-L109)
- [HttpToHttp2ConnectionHandler.java:36-69](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java#L36-L69)
- [InboundHttp2ToHttpAdapter.java:41-80](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L41-L80)

**章节来源**
- [HttpServerCodec.java:52-196](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpServerCodec.java#L52-L196)
- [HttpClientCodec.java:63-244](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L63-L244)
- [Http2FrameCodec.java:144-177](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L144-L177)
- [Http2ConnectionHandler.java:67-109](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L67-L109)
- [HttpToHttp2ConnectionHandler.java:36-69](file://codec-http2/src/main/java/io/netty/handler/codec/http2/HttpToHttp2ConnectionHandler.java#L36-L69)
- [InboundHttp2ToHttpAdapter.java:41-80](file://codec-http2/src/main/java/io/netty/handler/codec/http2/InboundHttp2ToHttpAdapter.java#L41-L80)

## 性能考量
- 缓冲区与复制优化
  - HttpObjectEncoder按历史平均估算头部大小，减少扩容与拷贝
  - 小内容直接嵌入头部缓冲，降低碎片化
- 分块与部分读取
  - allowPartialChunks允许在不满足chunk大小时提前产出HttpContent，提升吞吐
  - 合理设置maxChunkSize平衡内存占用与延迟
- 管道深度与背压
  - HttpServerCodec默认限制并发未决请求数，防止内存耗尽
  - HTTP/2侧可通过SETTINGS_MAX_CONCURRENT_STREAMS限制并发流
- 刷新与写缓冲
  - Http2ConnectionHandler的flush逻辑避免重入死锁，结合writability变化触发刷新
- 头部验证与安全
  - 建议始终启用头部验证，防御HTTP响应拆分攻击

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见异常与定位
  - TooLongHttpLineException/TooLongHttpHeaderException：初始行或头部过大，调整maxInitialLineLength/maxHeaderSize
  - InvalidChunkExtensionException/InvalidChunkTerminationException：分块扩展或终止符错误，检查客户端实现
  - PrematureChannelClosureException：客户端failOnMissingResponse开启且存在缺失响应，检查服务端响应完整性
  - Http2Exception（连接/流错误）：查看onError/onStreamError分支，确认GOAWAY/RST_STREAM原因
- 调试建议
  - 启用日志与用户事件（如Http2ConnectionPrefaceAndSettingsFrameWrittenEvent）
  - 检查管道顺序与升级处理器（HttpServerUpgradeHandler/Http2ServerUpgradeCodec）
  - 监控流量控制窗口与缓冲流数量（numBufferedStreams）

**章节来源**
- [HttpClientCodec.java:404-418](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpClientCodec.java#L404-L418)
- [HttpObjectDecoder.java:720-759](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L720-L759)
- [Http2ConnectionHandler.java:700-725](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2ConnectionHandler.java#L700-L725)
- [Http2FrameCodec.java:540-580](file://codec-http2/src/main/java/io/netty/handler/codec/http2/Http2FrameCodec.java#L540-L580)

## 结论
Netty的HTTP/1.1与HTTP/2编解码以清晰的分层与可扩展的设计，提供了高吞吐、低延迟、强安全的网络处理能力。通过HttpServerCodec/HttpClientCodec快速搭建HTTP/1.1服务与客户端；借助Http2FrameCodec与适配器完成HTTP/2帧管理与协议升级；结合合理的配置与最佳实践，可在复杂业务场景中稳定运行。建议在工程中始终启用头部验证、合理设置分块与管道深度，并结合HTTP/2流量控制与并发限制，以获得更优的性能与稳定性。