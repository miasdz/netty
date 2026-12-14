# CORS跨域示例

<cite>
**本文档引用的文件**
- [CorsConfig.java](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java)
- [CorsConfigBuilder.java](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java)
- [CorsHandler.java](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java)
- [HttpHeaders.java](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpHeaders.java)
- [HttpCorsServer.java](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServer.java)
- [HttpCorsServerInitializer.java](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServerInitializer.java)
- [cors.html](file://example/src/main/resources/cors/cors.html)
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
本文件围绕 Netty 的 CORS（跨域资源共享）能力，系统性说明跨域请求处理流程、预检请求（OPTIONS）响应、安全策略配置与高级特性。重点覆盖以下方面：
- Access-Control-Allow-Origin、Access-Control-Allow-Methods、Access-Control-Allow-Headers 等响应头的动态设置
- 白名单机制、动态域名配置、条件判断
- 复杂请求的处理逻辑、凭证传递、缓存控制
- 安全最佳实践、常见跨域问题解决方案、浏览器兼容性考虑

## 项目结构
Netty 提供了一套完整的 CORS 实现，位于 codec-http 模块中，并通过 example 模块给出可运行的 HTTP CORS 服务器示例。

```mermaid
graph TB
subgraph "HTTP 编解码层"
HH["HttpHeaders<br/>CORS 常量定义"]
end
subgraph "CORS 核心"
CC["CorsConfig<br/>配置模型"]
CCB["CorsConfigBuilder<br/>构建器"]
CH["CorsHandler<br/>处理器"]
end
subgraph "示例应用"
ECS["HttpCorsServer<br/>启动入口"]
ECI["HttpCorsServerInitializer<br/>Pipeline 装配"]
HTML["cors.html<br/>浏览器测试页"]
end
HH --> CC
CCB --> CC
CC --> CH
ECS --> ECI
ECI --> CH
HTML --> ECS
```

**图表来源**
- [HttpHeaders.java:91-105](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpHeaders.java#L91-L105)
- [CorsConfig.java:32-49](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L32-L49)
- [CorsConfigBuilder.java:33-80](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java#L33-L80)
- [CorsHandler.java:47-69](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L47-L69)
- [HttpCorsServer.java:28-44](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServer.java#L28-L44)
- [HttpCorsServerInitializer.java:30-72](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServerInitializer.java#L30-L72)
- [cors.html:1-43](file://example/src/main/resources/cors/cors.html#L1-L43)

**章节来源**
- [HttpCorsServer.java:28-44](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServer.java#L28-L44)
- [HttpCorsServerInitializer.java:30-72](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServerInitializer.java#L30-L72)

## 核心组件
- CorsConfig：CORS 配置的不可变数据模型，包含允许的来源、方法、头部、凭据、缓存时间、私有网络访问、短路策略等。
- CorsConfigBuilder：链式构建器，用于灵活构造 CorsConfig，支持任意来源、白名单、暴露头、自定义预检头等。
- CorsHandler：Channel 级处理器，负责识别预检请求、校验 Origin、写入 CORS 响应头、处理短路与 Vary 头。
- HttpHeaders：提供 CORS 相关响应头常量，如 ACCESS_CONTROL_ALLOW_ORIGIN 等。
- HttpCorsServer / HttpCorsServerInitializer：示例服务端，演示如何装配 Pipeline 并启用 CORS。
- cors.html：浏览器端测试页面，演示简单 GET 与触发预检请求的方式。

**章节来源**
- [CorsConfig.java:32-49](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L32-L49)
- [CorsConfigBuilder.java:33-80](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java#L33-L80)
- [CorsHandler.java:47-69](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L47-L69)
- [HttpHeaders.java:91-105](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpHeaders.java#L91-L105)
- [HttpCorsServer.java:28-44](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServer.java#L28-L44)
- [HttpCorsServerInitializer.java:30-72](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServerInitializer.java#L30-L72)
- [cors.html:1-43](file://example/src/main/resources/cors/cors.html#L1-L43)

## 架构总览
下图展示了从浏览器到 Netty 服务端的完整 CORS 交互流程，包括预检请求与实际请求的处理路径。

```mermaid
sequenceDiagram
participant Browser as "浏览器"
participant Server as "Netty 服务端"
participant Pipeline as "ChannelPipeline"
participant CorsH as "CorsHandler"
participant App as "业务处理器"
Browser->>Server : "发起跨域请求(可能含Origin)"
Server->>Pipeline : "进入Pipeline"
Pipeline->>CorsH : "channelRead(HttpRequest)"
alt "是预检请求(OPTIONS+Origin+ACRM)"
CorsH->>CorsH : "handlePreflight()"
CorsH-->>Browser : "200 OK + CORS响应头"
else "非预检请求"
CorsH->>CorsH : "校验Origin/短路策略"
CorsH->>App : "转发请求"
App-->>CorsH : "HttpResponse"
CorsH->>CorsH : "write()时注入CORS头/Vary"
CorsH-->>Browser : "带CORS头的响应"
end
```

**图表来源**
- [CorsHandler.java:100-131](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L100-L131)
- [CorsHandler.java:133-153](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L133-L153)
- [CorsHandler.java:271-285](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L271-L285)

## 详细组件分析

### CorsConfig：配置模型
- 关键属性
  - origins：允许的来源集合
  - anyOrigin：是否允许通配符“*”
  - allowNullOrigin：是否允许 Origin=null（本地文件加载场景）
  - allowCredentials：是否允许携带凭据
  - maxAge：预检缓存秒数
  - allowedRequestMethods：允许的方法集合
  - allowedRequestHeaders：允许的请求头集合
  - preflightResponseHeaders：预检响应额外头（支持 Callable 动态值）
  - shortCircuit：是否在 Origin 无效时短路返回错误
  - allowPrivateNetwork：是否允许私有网络访问
- 行为要点
  - origin() 返回将用于 Access-Control-Allow-Origin 的值
  - exposedHeaders() 返回需要暴露给浏览器的响应头
  - preflightResponseHeaders() 在响应创建时执行 Callable 生成动态值

```mermaid
classDiagram
class CorsConfig {
+isCorsSupportEnabled() boolean
+isAnyOriginSupported() boolean
+origin() String
+origins() Set~String~
+isNullOriginAllowed() boolean
+isPrivateNetworkAllowed() boolean
+exposedHeaders() Set~String~
+isCredentialsAllowed() boolean
+maxAge() long
+allowedRequestMethods() Set~HttpMethod~
+allowedRequestHeaders() Set~String~
+preflightResponseHeaders() HttpHeaders
+isShortCircuit() boolean
}
```

**图表来源**
- [CorsConfig.java:32-49](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L32-L49)
- [CorsConfig.java:65-274](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L65-L274)

**章节来源**
- [CorsConfig.java:32-49](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L32-L49)
- [CorsConfig.java:65-274](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L65-L274)

### CorsConfigBuilder：构建器
- 常用 API
  - forAnyOrigin()/forOrigin()/forOrigins()：指定来源策略
  - allowNullOrigin()：允许 Origin=null
  - allowCredentials()：允许凭据
  - exposeHeaders(...)：暴露响应头
  - allowedRequestMethods(...)/allowedRequestHeaders(...)：允许方法与请求头
  - preflightResponseHeader(name, value|Iterable|Callable)：为预检响应添加额外头
  - noPreflightResponseHeaders()：清空默认预检头
  - shortCircuit()：开启短路
  - allowPrivateNetwork()：允许私有网络访问
  - build()：生成不可变的 CorsConfig
- 默认行为
  - 未显式设置时，预检响应会包含 Date 和 Content-Length=0

```mermaid
flowchart TD
Start(["开始"]) --> ChooseOrigin["选择来源策略<br/>forAnyOrigin/forOrigin/forOrigins"]
ChooseOrigin --> OptionalFlags{"可选标志"}
OptionalFlags --> |allowNullOrigin| AllowNull["允许 Origin=null"]
OptionalFlags --> |allowCredentials| AllowCred["允许凭据"]
OptionalFlags --> |exposeHeaders| Expose["暴露响应头"]
OptionalFlags --> |allowedRequestMethods| Methods["允许方法"]
OptionalFlags --> |allowedRequestHeaders| Headers["允许请求头"]
OptionalFlags --> |preflightResponseHeader| Pref["预检额外头"]
OptionalFlags --> |shortCircuit| Short["短路策略"]
OptionalFlags --> |allowPrivateNetwork| PrivNet["私有网络访问"]
AllowNull --> Build["build() -> CorsConfig"]
AllowCred --> Build
Expose --> Build
Methods --> Build
Headers --> Build
Pref --> Build
Short --> Build
PrivNet --> Build
Build --> End(["结束"])
```

**图表来源**
- [CorsConfigBuilder.java:33-80](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java#L33-L80)
- [CorsConfigBuilder.java:109-379](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java#L109-L379)

**章节来源**
- [CorsConfigBuilder.java:33-80](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java#L33-L80)
- [CorsConfigBuilder.java:109-379](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java#L109-L379)

### CorsHandler：跨域处理核心
- 预检请求识别
  - 当请求为 OPTIONS 且包含 Origin 与 Access-Control-Request-Method 时视为预检
- 预检响应处理
  - 设置 Access-Control-Allow-Origin（支持“*”或回显请求 Origin）
  - 设置 Access-Control-Allow-Methods、Access-Control-Allow-Headers
  - 根据配置设置 Access-Control-Allow-Credentials
  - 设置 Access-Control-Max-Age
  - 附加预检额外头（支持动态值）
  - 处理私有网络访问头
- 实际请求处理
  - 若开启短路且 Origin 无效，直接返回 403
  - 否则转发至下游处理器
  - 在 write() 阶段为 HttpResponse 注入 CORS 头与 Vary: Origin
- 安全与兼容性
  - 当允许凭据时，不允许使用“*”作为 Access-Control-Allow-Origin，需回显请求 Origin
  - 始终添加 Vary: Origin，确保缓存正确区分不同来源

```mermaid
flowchart TD
A["收到 HttpRequest"] --> B{"是否预检请求?"}
B --> |是| C["handlePreflight()<br/>设置CORS响应头"]
C --> D["返回200 OK"]
B --> |否| E{"是否开启短路且Origin无效?"}
E --> |是| F["返回403 Forbidden"]
E --> |否| G["转发到下游处理器"]
G --> H["下游返回HttpResponse"]
H --> I["write()阶段注入CORS头/Vary"]
I --> J["返回响应"]
```

**图表来源**
- [CorsHandler.java:100-131](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L100-L131)
- [CorsHandler.java:133-153](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L133-L153)
- [CorsHandler.java:236-269](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L236-L269)
- [CorsHandler.java:271-285](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L271-L285)

**章节来源**
- [CorsHandler.java:100-131](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L100-L131)
- [CorsHandler.java:133-153](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L133-L153)
- [CorsHandler.java:236-269](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L236-L269)
- [CorsHandler.java:271-285](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L271-L285)

### 示例应用：HttpCorsServer 与 HttpCorsServerInitializer
- HttpCorsServer：启动 Netty 服务端，绑定端口，装配 Pipeline
- HttpCorsServerInitializer：组装 Pipeline，插入 CORS 处理器与业务处理器
  - 通过 CorsConfigBuilder.forAnyOrigin().allowNullOrigin().allowCredentials().build() 构建配置
  - 将 CorsHandler 加入 Pipeline，使所有响应携带 CORS 头与 Vary: Origin

```mermaid
sequenceDiagram
participant Main as "HttpCorsServer.main"
participant Bootstrap as "ServerBootstrap"
participant Init as "HttpCorsServerInitializer"
participant Pipe as "ChannelPipeline"
participant Cors as "CorsHandler"
participant App as "OkResponseHandler"
Main->>Bootstrap : "bind(PORT)"
Bootstrap->>Init : "childHandler(initChannel)"
Init->>Pipe : "addLast(Encoder/Decoder/Aggregator/ChunkedWrite/CorsHandler/App)"
Note over Pipe : "请求到达后由CorsHandler处理CORS逻辑"
```

**图表来源**
- [HttpCorsServer.java:79-95](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServer.java#L79-L95)
- [HttpCorsServerInitializer.java:81-94](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServerInitializer.java#L81-L94)

**章节来源**
- [HttpCorsServer.java:79-95](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServer.java#L79-L95)
- [HttpCorsServerInitializer.java:81-94](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServerInitializer.java#L81-L94)

### 浏览器侧测试：cors.html
- 页面加载后自动发起 GET 请求到服务端
- 可通过取消注释 xhr.setRequestHeader('custom-request-header', ...) 强制触发预检请求
- 成功时显示“CORS is working”，失败时显示“CORS is NOT working”

**章节来源**
- [cors.html:1-43](file://example/src/main/resources/cors/cors.html#L1-L43)

## 依赖关系分析
- CorsHandler 依赖 CorsConfig 提供的策略与数据
- CorsConfig 由 CorsConfigBuilder 构建
- HttpHeaders 提供 CORS 相关常量
- 示例通过 HttpCorsServerInitializer 将 CorsHandler 接入 Pipeline

```mermaid
graph LR
HH["HttpHeaders"] --> CH["CorsHandler"]
CCB["CorsConfigBuilder"] --> CC["CorsConfig"]
CC --> CH
ECI["HttpCorsServerInitializer"] --> CH
```

**图表来源**
- [HttpHeaders.java:91-105](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpHeaders.java#L91-L105)
- [CorsConfigBuilder.java:33-80](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java#L33-L80)
- [CorsConfig.java:32-49](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L32-L49)
- [CorsHandler.java:47-69](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L47-L69)
- [HttpCorsServerInitializer.java:81-94](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServerInitializer.java#L81-L94)

**章节来源**
- [HttpHeaders.java:91-105](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpHeaders.java#L91-L105)
- [CorsConfigBuilder.java:33-80](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfigBuilder.java#L33-L80)
- [CorsConfig.java:32-49](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L32-L49)
- [CorsHandler.java:47-69](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L47-L69)
- [HttpCorsServerInitializer.java:81-94](file://example/src/main/java/io/netty/example/http/cors/HttpCorsServerInitializer.java#L81-L94)

## 性能考量
- 预检缓存：通过 maxAge 减少重复预检开销，降低两次请求带来的延迟
- 短路策略：对无效 Origin 的请求尽早返回 403，避免后续处理消耗
- Vary: Origin：保证代理与浏览器缓存按来源区分，避免跨源污染
- 预检额外头：按需添加，避免不必要的头部开销

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见问题
  - 浏览器报“CORS 头缺失”：检查 Access-Control-Allow-Origin 是否正确设置；若允许凭据，不能为“*”
  - 预检失败：确认 Access-Control-Allow-Methods 与 Access-Control-Allow-Headers 包含客户端请求所需值
  - 本地文件加载失败：启用 allowNullOrigin 以允许 Origin=null
  - 私有网络访问被拒：如需允许，启用 allowPrivateNetwork
- 调试建议
  - 使用示例页面 cors.html 验证简单请求与预检请求
  - 观察服务端日志与浏览器开发者工具中的请求/响应头
  - 逐步缩小范围：先放开为“*”，再收紧为白名单

**章节来源**
- [CorsHandler.java:180-205](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L180-L205)
- [CorsHandler.java:229-234](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L229-L234)
- [CorsConfig.java:101-126](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L101-L126)
- [cors.html:1-43](file://example/src/main/resources/cors/cors.html#L1-L43)

## 结论
Netty 的 CORS 实现提供了完善的配置与处理能力，涵盖来源白名单、方法/头部限制、凭据与缓存控制、私有网络访问以及短路策略等。通过 CorsConfigBuilder 可以灵活组合策略，配合 CorsHandler 在预检与实际请求中精准注入响应头，满足生产环境的安全与性能需求。示例工程便于快速验证与调优。

[本节为总结性内容，不直接分析具体文件]

## 附录

### 响应头与语义速查
- Access-Control-Allow-Origin：允许的来源（可为“*”或回显请求 Origin）
- Access-Control-Allow-Methods：允许的方法集合
- Access-Control-Allow-Headers：允许的请求头集合
- Access-Control-Allow-Credentials：是否允许凭据（与“*”互斥）
- Access-Control-Expose-Headers：暴露给浏览器的响应头
- Access-Control-Max-Age：预检缓存秒数
- Access-Control-Allow-Private-Network：私有网络访问开关

**章节来源**
- [HttpHeaders.java:91-105](file://codec-http/src/main/java/io/netty/handler/codec/http/HttpHeaders.java#L91-L105)
- [CorsConfig.java:128-209](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L128-L209)
- [CorsHandler.java:229-269](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L229-L269)

### 安全最佳实践
- 生产环境避免使用“*”作为 Access-Control-Allow-Origin，优先使用精确白名单
- 启用凭据时务必回显请求 Origin，禁止“*”
- 最小化 allowedRequestHeaders 与 allowedRequestMethods，仅放行必要项
- 合理设置 maxAge，平衡性能与安全
- 谨慎启用 allowPrivateNetwork，仅在可信场景下开放

**章节来源**
- [CorsConfig.java:154-173](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L154-L173)
- [CorsConfig.java:114-126](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L114-L126)
- [CorsHandler.java:180-205](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsHandler.java#L180-L205)

### 浏览器兼容性提示
- 本地文件加载场景 Origin 为 null，需显式允许
- 某些旧版浏览器对预检缓存与 Vary 头支持差异较大，建议结合服务端缓存策略
- 自定义请求头会触发预检，需在 allowedRequestHeaders 中声明

**章节来源**
- [CorsConfig.java:101-126](file://codec-http/src/main/java/io/netty/handler/codec/http/cors/CorsConfig.java#L101-L126)
- [cors.html:1-43](file://example/src/main/resources/cors/cors.html#L1-L43)