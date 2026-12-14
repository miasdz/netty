# HTTP代理处理器

<cite>
**本文档引用的文件**
- [HttpProxyHandler.java](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java)
- [ProxyHandler.java](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java)
- [ProxyConnectException.java](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyConnectException.java)
- [HttpProxyHandlerTest.java](file://handler-proxy/src/test/java/io/netty/handler/proxy/HttpProxyHandlerTest.java)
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
本文件聚焦于Netty的HTTP代理处理器，深入解析基于HTTP CONNECT方法的隧道建立机制、CONNECT请求构造与响应处理流程。文档同时覆盖Basic认证（用户名/密码Base64编码与Authorization头设置）、HOST头中默认端口忽略策略、初始头部校验开关、完整的HTTP代理配置示例、错误处理机制（特别是HttpProxyConnectException）以及性能优化建议与最佳实践。

## 项目结构
- handler-proxy模块提供代理相关处理器：
  - HttpProxyHandler：实现HTTP CONNECT代理隧道
  - ProxyHandler：通用代理连接生命周期管理、超时控制、写队列等
  - ProxyConnectException：代理连接异常基类
- 测试用例位于handler-proxy测试包，验证CONNECT请求构造、HOST头行为、认证头、异常传播等

```mermaid
graph TB
subgraph "handler-proxy"
A["HttpProxyHandler<br/>HTTP CONNECT代理"]
B["ProxyHandler<br/>通用代理连接管理"]
C["ProxyConnectException<br/>代理连接异常"]
end
A --> B
A --> C
```

**图表来源**
- [HttpProxyHandler.java:47-76](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L47-L76)
- [ProxyHandler.java:37-73](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L37-L73)
- [ProxyConnectException.java:19-38](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyConnectException.java#L19-L38)

**章节来源**
- [HttpProxyHandler.java:47-76](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L47-L76)
- [ProxyHandler.java:37-73](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L37-L73)
- [ProxyConnectException.java:19-38](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyConnectException.java#L19-L38)

## 核心组件
- HttpProxyHandler
  - 负责通过HTTP CONNECT方法建立透明隧道
  - 支持Basic认证（可选），自动设置PROXY_AUTHORIZATION头
  - 可配置是否忽略CONNECT HOST头中的默认端口（80/443）
  - 可配置初始头部校验开关，用于严格校验自定义头部
- ProxyHandler
  - 抽象基类，统一处理代理连接的握手、超时、失败、成功回调、写队列缓冲等
  - 定义协议与认证方案抽象方法，由具体子类实现
- ProxyConnectException / HttpProxyConnectException
  - 代理连接失败的异常类型，携带上下文信息与可选响应头

**章节来源**
- [HttpProxyHandler.java:47-76](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L47-L76)
- [ProxyHandler.java:37-73](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L37-L73)
- [ProxyConnectException.java:19-38](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyConnectException.java#L19-L38)

## 架构总览
HTTP代理客户端通过HttpProxyHandler发起CONNECT请求到代理服务器，代理服务器返回200后建立隧道；后续数据在隧道内透传。若启用Basic认证，则在CONNECT请求中包含PROXY_AUTHORIZATION头。

```mermaid
sequenceDiagram
participant Client as "应用客户端"
participant Handler as "HttpProxyHandler"
participant Base as "ProxyHandler"
participant Proxy as "HTTP代理服务器"
Client->>Handler : connect(目标地址)
Handler->>Base : connect(ctx, proxyAddress, ...)
Base->>Proxy : TCP连接到代理服务器
Base-->>Base : channelActive() -> sendInitialMessage()
Base->>Handler : newInitialMessage()
Handler-->>Base : FullHttpRequest(CONNECT url, Host, 可选PROXY_AUTHORIZATION)
Base->>Proxy : 发送CONNECT请求
Proxy-->>Base : HttpResponse(状态码, 头部)
Base->>Handler : handleResponse(response)
alt 状态码=200且LastHttpContent
Handler-->>Base : true
Base->>Base : setConnectSuccess()
Base-->>Client : 触发ProxyConnectionEvent并释放管道编解码器
else 非200或缺少响应
Handler-->>Base : false + 抛出HttpProxyConnectException
Base->>Base : setConnectFailure(...)
Base-->>Client : 异常传播
end
```

**图表来源**
- [HttpProxyHandler.java:184-237](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L184-L237)
- [ProxyHandler.java:197-226](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L197-L226)
- [ProxyHandler.java:262-284](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L262-L284)
- [ProxyHandler.java:296-324](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L296-L324)

## 详细组件分析

### HttpProxyHandler：CONNECT方法与隧道建立
- CONNECT请求构造
  - URL格式为目标主机+端口；Host头根据ignoreDefaultPortsInConnectHostHeader决定是否省略默认端口（80/443）
  - 若提供username/password，则生成Basic认证字符串并设置PROXY_AUTHORIZATION头
  - 支持附加自定义outboundHeaders
- 响应处理
  - 接收HttpResponse，记录状态码与头部
  - 当收到LastHttpContent时，校验状态码是否为200；否则抛出HttpProxyConnectException
  - 成功时完成连接，触发ProxyConnectionEvent，移除内部HttpClientCodec，恢复数据透传

```mermaid
flowchart TD
Start(["newInitialMessage"]) --> BuildURL["构建URL = host + ':' + port"]
BuildURL --> CheckPort{"忽略默认端口?"}
CheckPort --> |是(80/443)| HostOnly["Host = host"]
CheckPort --> |否| HostWithPort["Host = host + ':' + port"]
HostOnly --> Req["创建FullHttpRequest(CONNECT)"]
HostWithPort --> Req
Req --> Auth{"有Basic认证?"}
Auth --> |是| SetAuth["设置PROXY_AUTHORIZATION = Basic base64(user:pass)"]
Auth --> |否| SkipAuth["跳过"]
SetAuth --> AddCustom["添加自定义头部(outboundHeaders)"]
SkipAuth --> AddCustom
AddCustom --> ReturnReq["返回CONNECT请求"]
```

**图表来源**
- [HttpProxyHandler.java:184-213](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L184-L213)

**章节来源**
- [HttpProxyHandler.java:184-213](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L184-L213)

### Basic认证实现
- 用户名密码拼接为"user:pass"，使用UTF-8编码后Base64编码
- 将结果前缀"Basic "作为PROXY_AUTHORIZATION值写入CONNECT请求头
- authScheme()返回basic以标识认证方案

```mermaid
flowchart TD
Start(["构造Basic认证"]) --> Concat["拼接 user + ':' + pass (UTF-8)"]
Concat --> Encode["Base64编码"]
Encode --> Prefix["前缀 'Basic '"]
Prefix --> Header["设置 PROXY_AUTHORIZATION = 'Basic <base64>'"]
Header --> Done(["完成"])
```

**图表来源**
- [HttpProxyHandler.java:121-147](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L121-L147)
- [HttpProxyHandler.java:154-157](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L154-L157)

**章节来源**
- [HttpProxyHandler.java:121-147](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L121-L147)
- [HttpProxyHandler.java:154-157](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L154-L157)

### ignoreDefaultPortsInConnectHostHeader参数影响
- 当目标端口为80或443且该参数为true时，Host头仅包含主机名，不包含默认端口
- 否则Host头包含完整host:port
- 测试覆盖了IPv4/IPv6、已解析/未解析地址及默认端口场景

**章节来源**
- [HttpProxyHandler.java:184-213](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L184-L213)
- [HttpProxyHandlerTest.java:90-129](file://handler-proxy/src/test/java/io/netty/handler/proxy/HttpProxyHandlerTest.java#L90-L129)

### validateInitialHeaders参数作用
- 控制DefaultHttpHeadersFactory的withValidation开关
- 为true时对初始请求头部进行严格校验，非法头部会抛出IllegalArgumentException
- 测试覆盖了开启/关闭校验的行为差异

**章节来源**
- [HttpProxyHandler.java:195-200](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L195-L200)
- [HttpProxyHandlerTest.java:187-208](file://handler-proxy/src/test/java/io/netty/handler/proxy/HttpProxyHandlerTest.java#L187-L208)

### 错误处理机制与HttpProxyConnectException
- 连接失败路径
  - 缺少响应、响应过多、状态码非200均抛出HttpProxyConnectException
  - 异常携带代理返回的响应头（可能为空）
- 上层通过connectFuture()获取Future，或在exceptionCaught中捕获异常
- 测试展示了服务端返回非200时异常传播并携带头部信息

```mermaid
flowchart TD
ReadResp["handleResponse(response)"] --> HasStatus{"已有status?"}
HasStatus --> |是| TooMany["抛出HttpProxyConnectException('too many responses')"]
HasStatus --> |否| Save["保存status与inboundHeaders"]
Save --> IsLast{"LastHttpContent?"}
IsLast --> |否| Continue["继续等待更多消息"]
IsLast --> |是| CheckCode{"status.code == 200?"}
CheckCode --> |否| Fail["抛出HttpProxyConnectException('status: ...')"]
CheckCode --> |是| Success["连接成功"]
```

**图表来源**
- [HttpProxyHandler.java:215-237](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L215-L237)

**章节来源**
- [HttpProxyHandler.java:215-262](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L215-L262)
- [HttpProxyHandlerTest.java:210-267](file://handler-proxy/src/test/java/io/netty/handler/proxy/HttpProxyHandlerTest.java#L210-L267)

### 完整的HTTP代理配置示例（客户端侧）
- 基本用法
  - 创建HttpProxyHandler(proxyAddress)，加入ChannelPipeline
  - 调用channel.connect(destinationAddress)发起CONNECT
  - 监听connectFuture()或exceptionCaught处理结果
- 带Basic认证
  - 使用构造函数传入username/password
  - 自动设置PROXY_AUTHORIZATION头
- 自定义头部与HOST头策略
  - 传入HttpHeaders以附加自定义头部
  - 设置ignoreDefaultPortsInConnectHostHeader控制Host头是否省略默认端口
  - 设置validateInitialHeaders控制头部校验严格度

参考测试用例中的构造与断言方式，可在实际项目中按相同模式组合参数。

**章节来源**
- [HttpProxyHandlerTest.java:269-315](file://handler-proxy/src/test/java/io/netty/handler/proxy/HttpProxyHandlerTest.java#L269-L315)

## 依赖关系分析
- HttpProxyHandler继承自ProxyHandler，复用连接生命周期、超时、写队列、事件分发等能力
- 内部通过HttpClientCodecWrapper包装HttpClientCodec，避免被其他处理器误删
- 异常体系：ProxyConnectException为基类，HttpProxyConnectException扩展其语义并携带响应头

```mermaid
classDiagram
class ProxyHandler {
+protocol() String
+authScheme() String
+connectFuture() Future~Channel~
+setConnectTimeoutMillis(ms) void
#newInitialMessage(ctx) Object
#handleResponse(ctx, response) boolean
}
class HttpProxyHandler {
+username() String
+password() String
+newInitialMessage(ctx) Object
+handleResponse(ctx, response) boolean
}
class ProxyConnectException
class HttpProxyConnectException {
+headers() HttpHeaders
}
HttpProxyHandler --|> ProxyHandler : "继承"
HttpProxyConnectException --|> ProxyConnectException : "继承"
```

**图表来源**
- [ProxyHandler.java:37-73](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L37-L73)
- [HttpProxyHandler.java:47-76](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L47-L76)
- [ProxyConnectException.java:19-38](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyConnectException.java#L19-L38)
- [HttpProxyHandler.java:239-262](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L239-L262)

**章节来源**
- [ProxyHandler.java:37-73](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L37-L73)
- [HttpProxyHandler.java:47-76](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L47-L76)
- [ProxyConnectException.java:19-38](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyConnectException.java#L19-L38)
- [HttpProxyHandler.java:239-262](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L239-L262)

## 性能考量
- 连接超时控制
  - ProxyHandler默认10秒连接超时，可通过setConnectTimeoutMillis调整
  - 超时未完成时主动失败connectFuture()，避免资源泄漏
- 写队列缓冲
  - 连接未建立前的write/flush会被缓存，成功后一次性写出，减少抖动
- 编解码器生命周期
  - HttpClientCodec仅在握手阶段存在，成功后安全移除，避免额外开销
- 头部校验
  - validateInitialHeaders=true时进行严格校验，有助于尽早发现非法头部，但会带来少量CPU开销
- 默认端口优化
  - 合理设置ignoreDefaultPortsInConnectHostHeader可减少不必要的端口字段，降低头部大小

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 常见异常
  - HttpProxyConnectException：代理返回非200、缺少响应或响应过多
  - ProxyConnectException：底层连接失败、超时、断开等
- 定位步骤
  - 检查connectFuture().isSuccess()与cause
  - 在exceptionCaught中捕获异常并打印headers()（如有）
  - 确认代理服务器是否正确返回200 OK及必要的头部
- 调试要点
  - 使用validateInitialHeaders=false先放宽校验，逐步收紧
  - 检查ignoreDefaultPortsInConnectHostHeader是否符合代理期望
  - 确保Basic认证的用户名密码正确，且代理支持Basic认证

**章节来源**
- [HttpProxyHandler.java:215-262](file://handler-proxy/src/main/java/io/netty/handler/proxy/HttpProxyHandler.java#L215-L262)
- [ProxyHandler.java:243-260](file://handler-proxy/src/main/java/io/netty/handler/proxy/ProxyHandler.java#L243-L260)
- [HttpProxyHandlerTest.java:210-267](file://handler-proxy/src/test/java/io/netty/handler/proxy/HttpProxyHandlerTest.java#L210-L267)

## 结论
HttpProxyHandler提供了标准的HTTP CONNECT代理隧道能力，结合ProxyHandler的统一连接管理与异常体系，能够稳定地处理认证、头部策略、超时与失败恢复。通过合理的参数配置（Basic认证、HOST头策略、头部校验）与性能调优（超时、写队列、编解码器生命周期），可以在生产环境中高效、可靠地使用HTTP代理。