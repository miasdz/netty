# SOCKS4代理处理器

<cite>
**本文档引用的文件**
- [Socks4ProxyHandler.java](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java)
- [Socks4ProxyServer.java](file://handler-proxy/src/test/java/io/netty/handler/proxy/Socks4ProxyServer.java)
- [Socks4ClientDecoder.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java)
- [Socks4ServerDecoder.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java)
- [Socks4CommandRequest.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4CommandRequest.java)
- [Socks4CommandResponse.java](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4CommandResponse.java)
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

## 简介
本文件面向SOCKS4代理处理器的实现与使用，重点围绕Socks4ProxyHandler的协议握手、命令类型处理、连接建立过程展开。文档同时覆盖SOCKS4协议的CONNECT命令执行（目标地址解析与端口绑定）、无认证模式的数据传输格式、完整代理配置示例、错误处理与网络异常管理，以及安全考虑与性能优化建议。读者无需深入底层即可理解并搭建可用的SOCKS4代理服务器。

## 项目结构
Netty仓库中与SOCKS4相关的代码主要分布在以下模块：
- handler-proxy：提供代理客户端侧的通用处理器抽象及Socks4ProxyHandler具体实现
- codec-socks：提供SOCKS4编解码器（客户端与服务端）及请求/响应消息接口
- example：提供SOCKS代理示例（含SOCKS4/5），可用于参考整体管道装配与转发逻辑

```mermaid
graph TB
subgraph "代理客户端"
SPH["Socks4ProxyHandler"]
SCDec["Socks4ClientDecoder"]
SCEnc["Socks4ClientEncoder"]
end
subgraph "代理服务端"
SSDec["Socks4ServerDecoder"]
SSEnc["Socks4ServerEncoder"]
Srv["测试用Socks4ProxyServer<br/>Intermediary/Terminal Handler"]
end
SPH --> SCDec
SPH --> SCEnc
SSDec --> SSEnc
SSDec --> Srv
```

图表来源
- [Socks4ProxyHandler.java:71-108](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L71-L108)
- [Socks4ClientDecoder.java:36-95](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L36-L95)
- [Socks4ServerDecoder.java:38-136](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L38-L136)
- [Socks4ProxyServer.java:49-67](file://handler-proxy/src/test/java/io/netty/handler/proxy/Socks4ProxyServer.java#L49-L67)

章节来源
- [Socks4ProxyHandler.java:1-121](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L1-L121)
- [Socks4ProxyServer.java:1-146](file://handler-proxy/src/test/java/io/netty/handler/proxy/Socks4ProxyServer.java#L1-L146)
- [Socks4ClientDecoder.java:1-96](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L1-L96)
- [Socks4ServerDecoder.java:1-137](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L1-L137)

## 核心组件
- Socks4ProxyHandler：代理客户端侧的SOCKS4处理器，负责在管道中插入SOCKS4编解码器、构造初始CONNECT请求、解析服务端响应并决定是否放行数据流。
- Socks4ServerDecoder：服务端侧SOCKS4请求解码器，解析版本、命令、用户ID、目标地址/端口，支持SOCKS4a域名扩展。
- Socks4ClientDecoder：客户端侧SOCKS4响应解码器，解析状态码、目标地址/端口，并将后续数据透传。
- Socks4CommandRequest / Socks4CommandResponse：SOCKS4命令请求/响应的接口定义，包含类型、状态、目标地址与端口等字段。

章节来源
- [Socks4ProxyHandler.java:31-121](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L31-L121)
- [Socks4ServerDecoder.java:38-136](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L38-L136)
- [Socks4ClientDecoder.java:36-95](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L36-L95)
- [Socks4CommandRequest.java:18-42](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4CommandRequest.java#L18-L42)
- [Socks4CommandResponse.java:18-37](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4CommandResponse.java#L18-L37)

## 架构总览
下图展示了从客户端发起CONNECT到代理服务器完成握手并进入数据转发的关键流程。

```mermaid
sequenceDiagram
participant C as "客户端应用"
participant H as "Socks4ProxyHandler"
participant CD as "Socks4ClientDecoder"
participant SD as "Socks4ServerDecoder"
participant S as "SOCKS4代理服务器"
C->>H : 写入CONNECT请求
H->>H : newInitialMessage() 构造DefaultSocks4CommandRequest
H->>CD : 通过编码器发送
CD-->>SD : 经网络到达服务端
SD->>SD : 解析版本/命令/用户ID/目标地址端口
SD-->>S : 交给业务处理器进行鉴权/路由
S-->>SD : 返回Socks4CommandResponse(状态码+绑定信息)
SD-->>CD : 响应报文
CD->>H : 解码为Socks4CommandResponse
H->>H : handleResponse() 校验状态
H-->>C : 成功则透传数据；失败抛出异常
```

图表来源
- [Socks4ProxyHandler.java:71-119](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L71-L119)
- [Socks4ClientDecoder.java:50-95](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L50-L95)
- [Socks4ServerDecoder.java:61-120](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L61-L120)
- [Socks4ProxyServer.java:89-143](file://handler-proxy/src/test/java/io/netty/handler/proxy/Socks4ProxyServer.java#L89-L143)

## 详细组件分析

### Socks4ProxyHandler：握手、命令处理与连接建立
- 协议标识与认证方案
  - 协议名固定为“socks4”
  - 当传入username非空时，authScheme返回用户名认证；否则返回无认证
- 管道编解码器装配
  - addCodec：动态插入Socks4ClientDecoder与Socks4ClientEncoder，记录decoderName与encoderName以便后续移除
- 初始消息构造
  - newInitialMessage：根据destinationAddress决定主机字符串（未解析时使用主机名，已解析时使用IP），构造CONNECT命令请求，携带可选的用户ID
- 响应处理
  - handleResponse：仅接受SUCCESS状态；其他状态抛出ProxyConnectException并附带状态信息

```mermaid
flowchart TD
Start(["进入newInitialMessage"]) --> CheckAddr{"目标地址是否已解析?"}
CheckAddr --> |是| UseIP["使用IP作为主机字符串"]
CheckAddr --> |否| UseHost["使用主机名作为主机字符串"]
UseIP --> BuildReq["构造DefaultSocks4CommandRequest<br/>CONNECT + 主机 + 端口 + 用户ID"]
UseHost --> BuildReq
BuildReq --> End(["返回请求对象"])
```

图表来源
- [Socks4ProxyHandler.java:97-108](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L97-L108)

章节来源
- [Socks4ProxyHandler.java:31-121](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L31-L121)

### Socks4ServerDecoder：服务端请求解析与SOCKS4a域名扩展
- 版本校验：要求SOCKS4a版本号
- 字段解析：命令类型、目标端口、目标地址（IPv4或SOCKS4a域名）
- 用户ID读取：以NUL结尾的ASCII字符串
- 错误处理：解析异常时封装为带失败结果的请求对象并置入管道

```mermaid
flowchart TD
SStart(["START"]) --> ReadVer["读取版本"]
ReadVer --> VerOK{"版本=SOCKS4a?"}
VerOK --> |否| Err["抛出DecoderException"]
VerOK --> |是| ReadCmd["读取命令类型"]
ReadCmd --> ReadPort["读取目标端口"]
ReadPort --> ReadAddr["读取目标地址(IPv4)"]
ReadAddr --> Check4a{"是否为0.0.0.x标记?"}
Check4a --> |是| ReadDomain["读取域名(DSTADDR)"]
Check4a --> |否| BuildReq["构建DefaultSocks4CommandRequest"]
ReadDomain --> BuildReq
BuildReq --> Success(["SUCCESS"])
Err --> Fail(["FAILURE"])
```

图表来源
- [Socks4ServerDecoder.java:61-120](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L61-L120)

章节来源
- [Socks4ServerDecoder.java:38-136](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L38-L136)

### Socks4ClientDecoder：客户端响应解析与数据透传
- 响应解析：读取版本、状态码、目标端口、目标地址
- 状态机：START→SUCCESS/FAILURE
- 数据透传：成功后将剩余可读字节直接透传给下游；失败时丢弃剩余数据

```mermaid
flowchart TD
CStart(["START"]) --> ReadVer["读取版本"]
ReadVer --> VerOK{"版本=0?"}
VerOK --> |否| DecodeErr["抛出DecoderException"]
VerOK --> |是| ReadStatus["读取状态码"]
ReadStatus --> ReadPort["读取目标端口"]
ReadPort --> ReadAddr["读取目标地址"]
ReadAddr --> BuildResp["构建DefaultSocks4CommandResponse"]
BuildResp --> Success(["SUCCESS"])
DecodeErr --> Failure(["FAILURE"])
```

图表来源
- [Socks4ClientDecoder.java:50-95](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L50-L95)

章节来源
- [Socks4ClientDecoder.java:36-95](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L36-L95)

### 测试用Socks4ProxyServer：中间代理与终端代理模式
- 中间代理模式（INTERMEDIARY）
  - 鉴权通过后，提取目标地址与端口，返回SUCCESS，随后移除编解码器，交由上层进行实际转发
- 终端代理模式（TERMINAL）
  - 鉴权通过后校验目标地址与端口是否与预期一致，不一致返回REJECTED_OR_FAILED；一致则返回SUCCESS并可选择发送额外问候帧
- 鉴权逻辑
  - 若配置了username，则比对请求中的userId；否则无条件通过

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Server as "Socks4ProxyServer"
participant IH as "IntermediaryHandler"
participant TH as "TerminalHandler"
Client->>Server : CONNECT请求(含USERID, DSTADDR, DSTPORT)
Server->>Server : authenticate()
alt 中间代理模式
Server->>IH : handleProxyProtocol()
IH-->>Server : SUCCESS + 目标地址/端口
else 终端代理模式
Server->>TH : handleProxyProtocol()
TH-->>Server : SUCCESS/REJECTED_OR_FAILED
end
Server-->>Client : Socks4CommandResponse
```

图表来源
- [Socks4ProxyServer.java:89-143](file://handler-proxy/src/test/java/io/netty/handler/proxy/Socks4ProxyServer.java#L89-L143)

章节来源
- [Socks4ProxyServer.java:49-146](file://handler-proxy/src/test/java/io/netty/handler/proxy/Socks4ProxyServer.java#L49-L146)

## 依赖关系分析
- Socks4ProxyHandler依赖：
  - Socks4ClientDecoder/Socks4ClientEncoder：用于编解码SOCKS4命令
  - DefaultSocks4CommandRequest：构造CONNECT请求
  - ProxyConnectException：连接失败时的异常
- Socks4ServerDecoder依赖：
  - Socks4CommandType/SocksVersion：命令与版本常量
  - NetUtil/ByteBufUtil：地址与字节操作
- Socks4ClientDecoder依赖：
  - Socks4CommandStatus：状态枚举
  - NetUtil/ByteBufUtil：地址与字节操作

```mermaid
classDiagram
class Socks4ProxyHandler {
+protocol() String
+authScheme() String
+username() String
+addCodec(ctx) void
+removeEncoder(ctx) void
+removeDecoder(ctx) void
+newInitialMessage(ctx) Object
+handleResponse(ctx, response) boolean
}
class Socks4ServerDecoder {
+decode(ctx, in, out) void
-readString(fieldName, in) String
}
class Socks4ClientDecoder {
+decode(ctx, in, out) void
-fail(out, cause) void
}
class Socks4CommandRequest {
+type() Socks4CommandType
+userId() String
+dstAddr() String
+dstPort() int
}
class Socks4CommandResponse {
+status() Socks4CommandStatus
+dstAddr() String
+dstPort() int
}
Socks4ProxyHandler --> Socks4ClientDecoder : "插入/移除"
Socks4ProxyHandler --> Socks4CommandRequest : "构造CONNECT"
Socks4ServerDecoder --> Socks4CommandRequest : "解析为请求"
Socks4ClientDecoder --> Socks4CommandResponse : "解析为响应"
```

图表来源
- [Socks4ProxyHandler.java:71-119](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L71-L119)
- [Socks4ServerDecoder.java:61-120](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L61-L120)
- [Socks4ClientDecoder.java:50-95](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L50-L95)
- [Socks4CommandRequest.java:18-42](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4CommandRequest.java#L18-L42)
- [Socks4CommandResponse.java:18-37](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4CommandResponse.java#L18-L37)

章节来源
- [Socks4ProxyHandler.java:31-121](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L31-L121)
- [Socks4ServerDecoder.java:38-136](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L38-L136)
- [Socks4ClientDecoder.java:36-95](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L36-L95)
- [Socks4CommandRequest.java:18-42](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4CommandRequest.java#L18-L42)
- [Socks4CommandResponse.java:18-37](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4CommandResponse.java#L18-L37)

## 性能考虑
- 编解码器生命周期管理
  - 在握手完成后及时移除编解码器，避免后续数据继续走协议解析路径，降低CPU开销
- 零拷贝与缓冲复用
  - 解码成功后直接透传剩余可读字节，减少不必要的复制
- 连接池与线程模型
  - 结合事件循环与连接池策略，避免频繁创建/销毁SocketChannel
- DNS解析与地址选择
  - 对未解析的目标地址尽量缓存解析结果，减少DNS查询延迟
- 背压与流量控制
  - 合理设置写缓冲区阈值，避免内存抖动

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见错误与定位
  - 版本不匹配：服务端期望SOCKS4a，客户端发送其他版本会导致DecoderException
  - 状态非SUCCESS：Socks4ProxyHandler在handleResponse中会抛出ProxyConnectException，需检查服务端返回的状态码
  - 鉴权失败：服务端鉴权逻辑拒绝请求，返回IDENTD_AUTH_FAILURE或REJECTED_OR_FAILED
- 日志与诊断
  - 关注DecoderException与ProxyConnectException的堆栈信息
  - 在服务端打印鉴权结果与目标地址/端口，确认是否符合预期
- 常见问题
  - 目标地址为空或非法：检查newInitialMessage的主机字符串生成逻辑
  - 端口越界：确保端口在有效范围内
  - 管道残留：确保握手完成后正确移除编解码器

章节来源
- [Socks4ProxyHandler.java:110-119](file://handler-proxy/src/main/java/io/netty/handler/proxy/Socks4ProxyHandler.java#L110-L119)
- [Socks4ServerDecoder.java:100-120](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ServerDecoder.java#L100-L120)
- [Socks4ClientDecoder.java:79-95](file://codec-socks/src/main/java/io/netty/handler/codec/socksx/v4/Socks4ClientDecoder.java#L79-L95)
- [Socks4ProxyServer.java:89-143](file://handler-proxy/src/test/java/io/netty/handler/proxy/Socks4ProxyServer.java#L89-L143)

## 结论
Socks4ProxyHandler基于Netty的编解码器实现了简洁高效的SOCKS4代理握手与连接建立。其核心在于：
- 正确的管道装配与生命周期管理
- 严格的CONNECT命令构造与响应校验
- 清晰的服务端鉴权与路由逻辑
在实际部署中，应结合鉴权、限流、DNS缓存与连接池等策略，提升安全性与性能。对于生产环境，建议升级到SOCKS5以获得更强的认证与扩展能力。