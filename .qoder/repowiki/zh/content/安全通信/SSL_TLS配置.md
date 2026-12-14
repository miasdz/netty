# SSL/TLS配置

<cite>
**本文引用的文件**   
- [SslContext.java](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java)
- [SslContextBuilder.java](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java)
- [JdkSslContext.java](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java)
- [OpenSslContext.java](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java)
- [QuicSslContext.java](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/QuicSslContext.java)
- [BoringSSLContextOption.java](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/BoringSSLContextOption.java)
- [HttpHelloWorldServer.java](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java)
- [HttpHelloWorldServerInitializer.java](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java)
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
本文件面向需要在 Netty 中安全地启用 TLS/SSL 的开发者，系统性说明 SslContext 的创建与配置、协议版本与加密套件选择、JDK 原生与 OpenSSL 实现差异、客户端与服务端模式、会话缓存与超时、以及常见场景（HTTP/HTTPS、WebSocket 安全连接、gRPC 安全通信）的配置要点与安全最佳实践。文档以代码级分析为基础，提供可视化图表与可追溯的来源引用，帮助读者快速定位到具体实现位置。

## 项目结构
Netty 的 SSL/TLS 能力集中在 handler 模块的 ssl 包中，并通过示例工程展示在 HTTP 服务中的集成方式；QUIC 场景通过 codec-classes-quic 模块扩展了专用上下文类型。

```mermaid
graph TB
subgraph "SSL/TLS 核心"
SC["SslContext<br/>抽象工厂"]
SCB["SslContextBuilder<br/>构建器"]
JDK["JdkSslContext<br/>JDK 实现"]
OSSL["OpenSslContext<br/>OpenSSL 实现"]
end
subgraph "QUIC 扩展"
QSC["QuicSslContext<br/>QUIC 专用上下文"]
BCO["BoringSSLContextOption<br/>BoringSSL 选项"]
end
subgraph "示例集成"
HWS["HttpHelloWorldServer<br/>HTTP 服务器入口"]
HWI["HttpHelloWorldServerInitializer<br/>管道初始化"]
end
SC --> JDK
SC --> OSSL
SCB --> SC
QSC --> SC
BCO --> QSC
HWS --> HWI
HWI --> SC
```

**图示来源**
- [SslContext.java:79-100](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L79-L100)
- [SslContextBuilder.java:54-80](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L54-L80)
- [JdkSslContext.java:57-87](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L57-L87)
- [OpenSslContext.java:28-43](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L28-L43)
- [QuicSslContext.java:25-43](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/QuicSslContext.java#L25-L43)
- [BoringSSLContextOption.java:23-39](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/BoringSSLContextOption.java#L23-L39)
- [HttpHelloWorldServer.java:34-64](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L64)
- [HttpHelloWorldServerInitializer.java:27-47](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L27-L47)

**章节来源**
- [SslContext.java:79-100](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L79-L100)
- [SslContextBuilder.java:54-80](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L54-L80)
- [JdkSslContext.java:57-87](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L57-L87)
- [OpenSslContext.java:28-43](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L28-L43)
- [QuicSslContext.java:25-43](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/QuicSslContext.java#L25-L43)
- [BoringSSLContextOption.java:23-39](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/BoringSSLContextOption.java#L23-L39)
- [HttpHelloWorldServer.java:34-64](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L64)
- [HttpHelloWorldServerInitializer.java:27-47](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L27-L47)

## 核心组件
- SslContext：TLS/SSL 的抽象工厂，负责创建 SSLEngine 或对应引擎，并统一暴露服务端/客户端上下文创建方法。内部根据 SslProvider 分派到 JDK 或 OpenSSL 实现。
- SslContextBuilder：推荐的构建器 API，集中配置证书、密钥、信任管理器、协议版本、加密套件、ALPN/NPN、会话缓存/超时、OCSP、端点验证算法、SNI 等。
- JdkSslContext：基于 JDK 的 SSLContext/SSLEngine 实现，默认协议与套件探测、过滤、封装 ALPN 协商。
- OpenSslContext：基于 OpenSSL/BoringSSL 的实现，支持 OCSP、多证书凭证等高级特性。
- QuicSslContext：为 QUIC 定制的 SslContext 子类，提供 QUIC 专用的 Engine 和 SessionContext。

关键职责与交互：
- 构建阶段：SslContextBuilder 收集配置项，build() 调用 SslContext.newServerContextInternal/newClientContextInternal，按 provider 分发到具体实现。
- 运行阶段：newEngine(newHandler) 创建底层引擎并应用协议、套件、端点验证、SNI 等参数。

**章节来源**
- [SslContext.java:178-547](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L178-L547)
- [SslContextBuilder.java:238-793](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L238-L793)
- [JdkSslContext.java:186-399](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L186-L399)
- [OpenSslContext.java:28-73](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L28-L73)
- [QuicSslContext.java:25-43](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/QuicSslContext.java#L25-L43)

## 架构总览
下图展示了从应用层到 TLS 引擎的调用链路与数据流，包括构建器、上下文、引擎创建与握手流程。

```mermaid
sequenceDiagram
participant App as "应用代码"
participant Builder as "SslContextBuilder"
participant Ctx as "SslContext(抽象)"
participant Impl as "JdkSslContext/OpenSslContext"
participant Eng as "SSLEngine/自定义引擎"
participant Pipe as "ChannelPipeline"
App->>Builder : forClient()/forServer(...)
Builder->>Ctx : build()
Ctx->>Impl : newServerContextInternal/newClientContextInternal
Impl-->>Ctx : 返回具体上下文实例
App->>Ctx : newHandler(alloc[, host, port])
Ctx->>Impl : newEngine(...)
Impl-->>Eng : 创建并配置引擎
App->>Pipe : addLast("ssl", handler)
Note over Eng,Pipe : 握手完成后进入业务处理器
```

**图示来源**
- [SslContextBuilder.java:776-793](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L776-L793)
- [SslContext.java:498-547](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L498-L547)
- [JdkSslContext.java:354-399](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L354-L399)
- [OpenSslContext.java:57-61](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L57-L61)

## 详细组件分析

### SslContext 与 SslContextBuilder
- 创建与分派：SslContext 提供静态工厂方法（部分已废弃），内部委托 newServerContextInternal/newClientContextInternal，依据 SslProvider 选择 JDK 或 OpenSSL 实现。
- 构建器 API：SslContextBuilder 提供链式配置，包括：
  - 提供者选择：sslProvider(SslProvider)
  - 证书与密钥：keyManager(...) / trustManager(...)
  - 协议与套件：protocols(...) / ciphers(...)
  - 应用协议协商：applicationProtocolConfig(...)
  - 会话缓存/超时：sessionCacheSize(...) / sessionTimeout(...)
  - 客户端认证：clientAuth(ClientAuth)
  - OCSP：enableOcsp(boolean)
  - 随机源：secureRandom(SecureRandom)
  - 端点验证算法：endpointIdentificationAlgorithm(String)
  - SNI：serverName(SNIServerName)
  - 构建：build() 生成 SslContext

```mermaid
classDiagram
class SslContext {
+newServerContextInternal(...)
+newClientContextInternal(...)
+newHandler(...)
+sessionContext()
}
class SslContextBuilder {
+sslProvider(provider)
+keyManager(...)
+trustManager(...)
+ciphers(...)
+protocols(...)
+applicationProtocolConfig(...)
+sessionCacheSize(...)
+sessionTimeout(...)
+clientAuth(...)
+enableOcsp(...)
+secureRandom(...)
+endpointIdentificationAlgorithm(...)
+serverName(...)
+build()
}
class JdkSslContext
class OpenSslContext
SslContext <|-- JdkSslContext
SslContext <|-- OpenSslContext
SslContextBuilder --> SslContext : "构建"
```

**图示来源**
- [SslContext.java:498-547](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L498-L547)
- [SslContextBuilder.java:238-793](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L238-L793)
- [JdkSslContext.java:186-399](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L186-L399)
- [OpenSslContext.java:28-73](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L28-L73)

**章节来源**
- [SslContext.java:178-547](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L178-L547)
- [SslContextBuilder.java:238-793](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L238-L793)

### JDK 原生 SSL 实现（JdkSslContext）
- 默认协议与套件探测：启动时通过 SSLContext/SSLEngine 探测支持的协议与套件，并维护默认列表与非 TLSv1.3 兼容列表。
- 引擎配置：设置 cipherSuites、protocols、useClientMode、clientAuth、endpointIdentificationAlgorithm、SNI serverNames。
- ALPN 协商：将 ApplicationProtocolConfig 转换为 JdkApplicationProtocolNegotiator，并在引擎包装时注入。

```mermaid
flowchart TD
Start(["创建 JdkSslContext"]) --> Detect["探测默认协议/套件"]
Detect --> Filter["按过滤器裁剪套件"]
Filter --> NewEngine["newEngine(...)"]
NewEngine --> SetParams["设置 cipherSuites/protocols/clientAuth"]
SetParams --> WrapAPN["包装 ALPN 协商器"]
WrapAPN --> Ready(["引擎就绪"])
```

**图示来源**
- [JdkSslContext.java:89-122](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L89-L122)
- [JdkSslContext.java:354-399](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L354-L399)

**章节来源**
- [JdkSslContext.java:89-122](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L89-L122)
- [JdkSslContext.java:354-399](file://handler/src/main/java/io/netty/handler/ssl/JdkSslContext.java#L354-L399)

### OpenSSL 集成（OpenSslContext）
- 资源管理：使用 finalize 确保本地资源释放；如需手动控制可使用 ReferenceCountedOpenSslContext。
- 特性支持：支持 OCSP、多证书凭证（OpenSslCredential）、BoringSSL 特定选项（如 GROUPS）。
- 引擎创建：newEngine0 返回 OpenSslEngine，并传入 endpointIdentificationAlgorithm、serverNames 等。

```mermaid
classDiagram
class OpenSslContext {
+newEngine0(...)
+finalize()
}
class ReferenceCountedOpenSslContext
class OpenSslEngine
OpenSslContext --|> ReferenceCountedOpenSslContext
OpenSslContext --> OpenSslEngine : "创建"
```

**图示来源**
- [OpenSslContext.java:28-73](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L28-L73)

**章节来源**
- [OpenSslContext.java:28-73](file://handler/src/main/java/io/netty/handler/ssl/OpenSslContext.java#L28-L73)

### QUIC 专用上下文（QuicSslContext）
- 继承自 SslContext，提供 QuicSslEngine 与 QuicSslSessionContext 的抽象方法，用于 QUIC 传输的安全通道。
- 证书解析复用 SslContext.toX509Certificates。

```mermaid
classDiagram
class SslContext
class QuicSslContext {
+newEngine(...)
+sessionContext()
}
SslContext <|-- QuicSslContext
```

**图示来源**
- [QuicSslContext.java:25-43](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/QuicSslContext.java#L25-L43)

**章节来源**
- [QuicSslContext.java:25-43](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/QuicSslContext.java#L25-L43)

### BoringSSL 上下文选项（BoringSSLContextOption）
- 提供 BoringSSL 专属的 SslContextOption，例如设置椭圆曲线组（GROUPS），覆盖 JDK 的系统属性。

**章节来源**
- [BoringSSLContextOption.java:23-39](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/BoringSSLContextOption.java#L23-L39)

### HTTP/HTTPS 服务器集成示例
- 示例服务器通过 ServerUtil.buildSslContext() 获取 SslContext，并在 ChannelPipeline 中插入 ssl 处理器，随后添加 HTTP 编解码与业务处理器。

```mermaid
sequenceDiagram
participant Main as "HttpHelloWorldServer.main"
participant Util as "ServerUtil.buildSslContext()"
participant Bootstrap as "ServerBootstrap"
participant Init as "HttpHelloWorldServerInitializer"
participant Pipeline as "ChannelPipeline"
Main->>Util : 构建 SslContext
Main->>Bootstrap : 绑定端口与事件循环
Bootstrap->>Init : childHandler(...)
Init->>Pipeline : addLast(sslCtx.newHandler(...))
Init->>Pipeline : addLast(HttpServerCodec/.../业务处理器)
```

**图示来源**
- [HttpHelloWorldServer.java:34-64](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L64)
- [HttpHelloWorldServerInitializer.java:27-47](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L27-L47)

**章节来源**
- [HttpHelloWorldServer.java:34-64](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServer.java#L34-L64)
- [HttpHelloWorldServerInitializer.java:27-47](file://example/src/main/java/io/netty/example/http/helloworld/HttpHelloWorldServerInitializer.java#L27-L47)

## 依赖关系分析
- SslContextBuilder 依赖 SslContext 的内部构造方法完成实际上下文创建。
- JdkSslContext 依赖 JDK 的 SSLContext/SSLEngine 与 ALPN 协商器。
- OpenSslContext 依赖 OpenSSL/BoringSSL 本地库与相关选项。
- QUIC 场景通过 QuicSslContext 扩展 SslContext，BoringSSLContextOption 提供额外选项。

```mermaid
graph LR
Builder["SslContextBuilder"] --> Ctx["SslContext"]
Ctx --> JDK["JdkSslContext"]
Ctx --> OSSL["OpenSslContext"]
OSSL --> BCO["BoringSSLContextOption"]
Ctx --> QSC["QuicSslContext"]
```

**图示来源**
- [SslContextBuilder.java:776-793](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L776-L793)
- [SslContext.java:498-547](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L498-L547)
- [BoringSSLContextOption.java:23-39](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/BoringSSLContextOption.java#L23-L39)
- [QuicSslContext.java:25-43](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/QuicSslContext.java#L25-L43)

**章节来源**
- [SslContextBuilder.java:776-793](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L776-L793)
- [SslContext.java:498-547](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L498-L547)
- [BoringSSLContextOption.java:23-39](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/BoringSSLContextOption.java#L23-L39)
- [QuicSslContext.java:25-43](file://codec-classes-quic/src/main/java/io/netty/handler/codec/quic/QuicSslContext.java#L25-L43)

## 性能考虑
- 会话缓存与超时：通过 sessionCacheSize 与 sessionTimeout 控制 SSL 会话对象缓存大小与生命周期，减少握手开销。
- 套件与协议选择：优先启用 TLSv1.3 与高效套件，避免弱算法；JDK 实现会在不支持 TLSv1.3 时自动剔除相关套件。
- 随机源：secureRandom 仅在确有需求时指定，默认 SecureRandom 通常足够。
- OCSP：按需启用，注意不同实现的可用性检查与异常处理。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 证书与密钥加载失败：检查 PEM 格式与私钥密码；SslContextBuilder 对无效输入抛出 IllegalArgumentException。
- 端点验证失败：确认 endpointIdentificationAlgorithm 设置为 "HTTPS" 或 "LDAPS"，或在客户端显式禁用（不推荐）。
- OCSP 不可用：OpenSSL 路径需检查 isOcspSupported；JDK 路径不支持 OCSP 会抛异常。
- ALPN 协商失败：核对 ApplicationProtocolConfig 的协议与失败行为是否被当前 Provider 支持。
- 握手超时：结合 WebSocket 握手超时配置与上层业务超时策略进行排查。

**章节来源**
- [SslContextBuilder.java:279-345](file://handler/src/main/java/io/netty/handler/ssl/SslContextBuilder.java#L279-L345)
- [SslContext.java:518-525](file://handler/src/main/java/io/netty/handler/ssl/SslContext.java#L518-L525)

## 结论
通过 SslContextBuilder 与 SslContext 的统一抽象，Netty 提供了跨 JDK 与 OpenSSL 的 TLS/SSL 配置能力。合理选择协议版本与加密套件、正确配置端点验证与 SNI、按需启用 OCSP 与会话缓存，是构建高性能且安全的网络服务的关键。示例工程展示了在 HTTP/HTTPS 服务中的标准集成方式，QUIC 场景则通过 QuicSslContext 扩展了专用能力。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 安全最佳实践
  - 禁用不安全协议：不要启用 SSL 3.0、TLS 1.0、TLS 1.1。
  - 选择合适的加密算法：避免 NULL、EXPORT、RC4、DES、3DES、匿名套件与 MD5-HMAC。
  - 端点验证：始终启用主机名校验（HTTPS/LDAPS），在所有校验路径上保持一致。
  - OCSP：确保响应新鲜度与签名有效性，并在异步撤销检查完成前不发送业务数据。
  - 工厂委托：确保 TrustManagerFactory/KeyManagerFactory 的所有分支均正确委派。

[本节为通用指导，不直接分析具体文件]