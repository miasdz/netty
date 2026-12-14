# 自定义Handler测试

<cite>
**本文档引用的文件**
- [StringEncoderTest.java](file://codec-base/src/test/java/io/netty/handler/codec/string/StringEncoderTest.java)
- [WebSocketServerProtocolHandlerTest.java](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java)
- [WebSocketProtocolHandlerTest.java](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandlerTest.java)
- [LengthFieldPrependerTest.java](file://codec-base/src/test/java/io/netty/handler/codec/frame/LengthFieldPrependerTest.java)
- [HttpContentCompressorTest.java](file://codec-http/src/test/java/io/netty/handler/codec/http/HttpContentCompressorTest.java)
- [EmbeddedChannel.java](file://transport/src/main/java/io/netty/channel/embedded/EmbeddedChannel.java)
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
本指南面向Netty自定义Handler的测试实践，重点围绕EmbeddedChannel在单元测试与集成测试中的使用，涵盖模拟网络环境、注入测试数据、验证输出结果、异常场景处理、多Handler管道测试、性能与压力测试方法、覆盖率分析与质量保证措施，并提供HTTP请求处理、WebSocket连接管理等常见场景的示例路径。

## 项目结构
仓库采用按模块划分的Maven多模块结构，测试代码位于各模块的src/test目录下。与自定义Handler测试密切相关的典型位置包括：
- codec-base: 编解码基础组件测试（如StringEncoder、ByteArrayDecoder等）
- codec-http: HTTP/HTTP2/HTTP3相关编解码与协议处理器测试（如WebSocket握手、压缩等）
- transport: EmbeddedChannel等传输层测试基础设施

```mermaid
graph TB
subgraph "测试模块"
A["codec-base<br/>编解码基础测试"]
B["codec-http<br/>HTTP/WS协议测试"]
C["transport<br/>EmbeddedChannel等"]
end
A --> C
B --> C
```

[无来源说明：该图为概念性结构示意]

## 核心组件
- EmbeddedChannel：用于在内存中模拟Channel生命周期和Pipeline执行，支持writeInbound/writeOutbound读取入站/出站消息，便于对自定义Handler进行隔离测试。
- Pipeline与Handler组合：通过向EmbeddedChannel的pipeline添加多个Handler，模拟真实网络栈的处理链路。
- 测试断言与资源管理：结合Junit5断言与ByteBuf引用计数释放，确保测试正确性与稳定性。

关键用法要点：
- 构造EmbeddedChannel并注册Pipeline
- writeInbound写入入站数据，readInbound读取入站结果
- writeOutbound写入出站数据，readOutbound读取出站结果
- finish()/finishAndReleaseAll()结束通道并清理缓冲
- advanceTimeBy/runScheduledPendingTasks用于时间推进与定时任务执行

**章节来源**
- [EmbeddedChannel.java](file://transport/src/main/java/io/netty/channel/embedded/EmbeddedChannel.java)

## 架构总览
下图展示基于EmbeddedChannel的典型测试流程：测试类构造EmbeddedChannel并组装Pipeline，向入站写入数据，经过Handler链处理后从出站或入站读取结果，最后完成通道并断言期望行为。

```mermaid
sequenceDiagram
participant Test as "测试类"
participant EC as "EmbeddedChannel"
participant H1 as "Handler1"
participant H2 as "Handler2"
participant Hn as "HandlerN"
Test->>EC : new EmbeddedChannel(H1,H2,...,Hn)
Test->>EC : writeInbound(输入数据)
EC->>H1 : channelRead(...)
H1->>H2 : 转发/转换
H2->>Hn : 继续传递
Hn-->>EC : 出站/入站结果
EC-->>Test : readOutbound()/readInbound()
Test->>EC : finish()/finishAndReleaseAll()
```

**图表来源**
- [WebSocketServerProtocolHandlerTest.java:752-771](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L752-L771)
- [WebSocketServerProtocolHandlerTest.java:773-794](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L773-L794)

## 详细组件分析

### EmbeddedChannel使用方法与最佳实践
- 构造与注册：
  - 直接传入Handler数组构建EmbeddedChannel
  - 或通过pipeline().addLast(...)动态添加
  - 必要时调用register()以触发初始化事件
- 数据注入与读取：
  - writeInbound将数据送入Pipeline入站方向
  - readInbound读取入站方向处理后的结果
  - writeOutbound将数据送入出站方向
  - readOutbound读取出站方向的结果
- 生命周期控制：
  - finish()结束通道并停止后续事件
  - finishAndReleaseAll()结束并释放所有缓冲
  - advanceTimeBy()与runScheduledPendingTasks()用于时间驱动测试（如超时、重试）

示例参考：
- 字符串编码器测试展示了writeOutbound/readOutbound的基本用法与资源释放
- WebSocket握手测试展示了复杂Pipeline组装、写握手请求、读响应、关闭流程

**章节来源**
- [StringEncoderTest.java:28-41](file://codec-base/src/test/java/io/netty/handler/codec/string/StringEncoderTest.java#L28-L41)
- [WebSocketServerProtocolHandlerTest.java:752-771](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L752-L771)
- [WebSocketServerProtocolHandlerTest.java:773-794](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L773-L794)

### 单元测试编写规范
- 测试用例设计：
  - 每个测试聚焦单一职责，覆盖正常路径与异常分支
  - 使用工厂方法或私有辅助方法创建EmbeddedChannel与Pipeline
- 断言使用：
  - 使用assertEquals/assertNull/assertThrows等进行精确断言
  - 对ByteBuf进行内容比较与引用计数释放
- Mock对象应用：
  - 使用SimpleChannelInboundHandler或ChannelOutboundHandlerAdapter作为Mock观察点
  - 通过队列收集出站消息，便于批量断言

示例参考：
- LengthFieldPrependerTest展示了异常路径断言与字节序配置
- HttpContentCompressorTest展示了出站压缩内容的断言与资源释放

**章节来源**
- [LengthFieldPrependerTest.java:85-109](file://codec-base/src/test/java/io/netty/handler/codec/frame/LengthFieldPrependerTest.java#L85-L109)
- [HttpContentCompressorTest.java:981-1005](file://codec-http/src/test/java/io/netty/handler/codec/http/HttpContentCompressorTest.java#L981-L1005)

### 集成测试策略
- 多Handler管道测试：
  - 将编解码器、协议处理器、业务Handler组合到同一EmbeddedChannel
  - 验证握手、升级、帧处理、关闭等端到端流程
- 异常场景测试：
  - 非法请求头、缺失Key、Origin校验失败等
  - 关闭握手超时、并发关闭、Promise泄漏等

示例参考：
- WebSocketServerProtocolHandlerTest覆盖了多种握手与关闭场景，包括AllowedOrigin拒绝、强制关闭超时、同时关闭不泄漏原始Promise等

**章节来源**
- [WebSocketServerProtocolHandlerTest.java:89-113](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L89-L113)
- [WebSocketServerProtocolHandlerTest.java:556-622](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L556-L622)

### 测试工具与方法
- ChannelTester：可封装EmbeddedChannel的常用操作，如writeInbound/readOutbound、finishAndReleaseAll、时间推进等，简化重复逻辑
- 测试辅助类：
  - 构造客户端/服务端EmbeddedChannel的工厂方法
  - 解码辅助方法，将ByteBuf解码为特定帧类型以便断言
  - 请求构建器，生成标准握手请求

示例参考：
- WebSocketServerProtocolHandlerTest中的createClient/createServer、decode、writeUpgradeRequest等辅助方法

**章节来源**
- [WebSocketServerProtocolHandlerTest.java:711-750](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L711-L750)
- [WebSocketServerProtocolHandlerTest.java:773-794](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L773-L794)

### 性能测试与压力测试
- 微基准测试：
  - microbench模块提供大量基准测试，适合评估编解码与Buffer访问的性能
- 压力测试思路：
  - 使用EmbeddedChannel批量写入/读取，统计吞吐与延迟
  - 结合advanceTimeBy模拟长时间运行与超时场景
  - 监控内存占用与引用计数，避免泄漏

示例参考：
- microbench模块包含编解码与Buffer访问的基准测试类

**章节来源**
- [microbench README.md](file://microbench/README.md)

### 测试覆盖率分析与质量保证
- 覆盖率工具：
  - 使用JaCoCo或类似工具生成覆盖率报告，关注Handler核心逻辑与异常分支
- 质量门禁：
  - 设置最低覆盖率阈值，纳入CI流水线
  - 结合静态检查与依赖扫描，确保测试稳定与安全

[无来源说明：本节为通用建议，未直接分析具体文件]

### 常见测试场景示例
- HTTP请求处理：
  - 构造HttpRequest/FullHttpRequest，经HttpServerCodec与聚合器后进入业务Handler
  - 断言响应状态码与内容
- WebSocket连接管理：
  - 构造握手请求，验证Switching Protocols响应
  - 发送Text/Binary/Ping/Pong帧，验证帧处理与自动Pong响应
  - 验证关闭握手与超时行为

示例参考：
- WebSocketServerProtocolHandlerTest展示了完整的握手、帧处理与关闭流程
- WebSocketProtocolHandlerTest展示了FlowControl与Ping/Pong行为

**章节来源**
- [WebSocketServerProtocolHandlerTest.java:245-307](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L245-L307)
- [WebSocketProtocolHandlerTest.java:67-104](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketProtocolHandlerTest.java#L67-L104)

## 依赖关系分析
- 测试类依赖EmbeddedChannel与Pipeline机制
- 编解码测试依赖具体的编解码Handler（如HttpRequestDecoder、HttpResponseEncoder）
- WebSocket测试依赖协议处理器与帧编解码器

```mermaid
classDiagram
class EmbeddedChannel {
+writeInbound(msg)
+readInbound()
+writeOutbound(msg)
+readOutbound()
+finish()
+finishAndReleaseAll()
+advanceTimeBy(time, unit)
+runScheduledPendingTasks()
}
class StringEncoderTest
class WebSocketServerProtocolHandlerTest
class LengthFieldPrependerTest
class HttpContentCompressorTest
StringEncoderTest --> EmbeddedChannel : "使用"
WebSocketServerProtocolHandlerTest --> EmbeddedChannel : "使用"
LengthFieldPrependerTest --> EmbeddedChannel : "使用"
HttpContentCompressorTest --> EmbeddedChannel : "使用"
```

**图表来源**
- [StringEncoderTest.java:28-41](file://codec-base/src/test/java/io/netty/handler/codec/string/StringEncoderTest.java#L28-L41)
- [WebSocketServerProtocolHandlerTest.java:752-771](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L752-L771)
- [LengthFieldPrependerTest.java:85-109](file://codec-base/src/test/java/io/netty/handler/codec/frame/LengthFieldPrependerTest.java#L85-L109)
- [HttpContentCompressorTest.java:981-1005](file://codec-http/src/test/java/io/netty/handler/codec/http/HttpContentCompressorTest.java#L981-L1005)

**章节来源**
- [StringEncoderTest.java:28-41](file://codec-base/src/test/java/io/netty/handler/codec/string/StringEncoderTest.java#L28-L41)
- [WebSocketServerProtocolHandlerTest.java:752-771](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L752-L771)
- [LengthFieldPrependerTest.java:85-109](file://codec-base/src/test/java/io/netty/handler/codec/frame/LengthFieldPrependerTest.java#L85-L109)
- [HttpContentCompressorTest.java:981-1005](file://codec-http/src/test/java/io/netty/handler/codec/http/HttpContentCompressorTest.java#L981-L1005)

## 性能考量
- 减少不必要的复制：尽量复用ByteBuf，避免频繁copy
- 合理设置AutoRead：在需要背压控制的场景关闭AutoRead，手动read
- 批量写入与读取：合并多次write/read以降低上下文切换开销
- 时间推进测试：使用advanceTimeBy避免真实等待，提高测试速度

[无来源说明：本节为通用建议，未直接分析具体文件]

## 故障排查指南
- 引用计数泄漏：
  - 确保每次readOutbound/readInbound获取的ByteBuf都release
  - 使用ReferenceCountUtil.release统一释放
- 通道状态错误：
  - 确认finish/finishAndReleaseAll的正确调用顺序
  - 检查isOpen状态与close握手是否完成
- 超时与死锁：
  - 使用advanceTimeBy与runScheduledPendingTasks推进时间
  - 检查Promise是否被正确完成，避免悬挂Promise

示例参考：
- WebSocketServerProtocolHandlerTest展示了forceCloseTimeout与并发关闭的排查思路

**章节来源**
- [WebSocketServerProtocolHandlerTest.java:556-622](file://codec-http/src/test/java/io/netty/handler/codec/http/websocketx/WebSocketServerProtocolHandlerTest.java#L556-L622)

## 结论
通过EmbeddedChannel，可以在内存中高效地模拟Netty网络栈，实现对自定义Handler的单元与集成测试。结合规范的测试设计、清晰的断言与Mock策略、完善的异常与性能测试，可以显著提升Handler的质量与稳定性。建议在CI中引入覆盖率门禁与微基准测试，持续保障代码质量。

[无来源说明：本节为总结性内容，未直接分析具体文件]

## 附录
- 测试环境搭建：
  - 使用Maven编译与运行测试
  - 配置JDK版本与必要原生库（如需）
- 常用断言与工具：
  - Junit5断言、AssertJ扩展
  - ReferenceCountUtil、Unpooled等工具类

[无来源说明：本节为通用建议，未直接分析具体文件]