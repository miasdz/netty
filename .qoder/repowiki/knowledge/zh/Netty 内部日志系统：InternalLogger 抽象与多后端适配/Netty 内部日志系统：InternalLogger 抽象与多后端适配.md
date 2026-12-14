---
kind: logging_system
name: Netty 内部日志系统：InternalLogger 抽象与多后端适配
category: logging_system
scope:
    - '**'
source_files:
    - common/src/main/java/io/netty/util/internal/logging/InternalLogger.java
    - common/src/main/java/io/netty/util/internal/logging/InternalLoggerFactory.java
    - common/src/main/java/io/netty/util/internal/logging/InternalLogLevel.java
    - common/src/main/java/io/netty/util/internal/logging/AbstractInternalLogger.java
    - common/src/main/java/io/netty/util/internal/logging/Slf4JLoggerFactory.java
    - common/src/main/java/io/netty/util/internal/logging/Slf4JLogger.java
    - common/src/main/java/io/netty/util/internal/logging/LocationAwareSlf4JLogger.java
    - common/src/main/java/io/netty/util/internal/logging/Log4J2LoggerFactory.java
    - common/src/main/java/io/netty/util/internal/logging/Log4JLoggerFactory.java
    - common/src/main/java/io/netty/util/internal/logging/CommonsLoggerFactory.java
    - common/src/main/java/io/netty/util/internal/logging/JdkLoggerFactory.java
    - common/src/main/java/io/netty/util/internal/logging/MessageFormatter.java
    - handler/src/main/java/io/netty/handler/logging/LogLevel.java
    - example/src/main/resources/logback.xml
---

## 1. 使用的系统与框架

Netty 在 `common` 模块中内置了一套**内部日志抽象层**（`io.netty.util.internal.logging`），不直接依赖具体日志框架，而是通过工厂模式在运行时探测并桥接到外部实现。对外暴露的 API 是 `InternalLogger` 接口和 `InternalLoggerFactory` 工厂；真正的输出由以下后端之一承担：

- **SLF4J**（默认首选）— `Slf4JLoggerFactory` / `Slf4JLogger` / `LocationAwareSlf4JLogger`
- **Log4j2** — `Log4J2LoggerFactory` / `Log4J2Logger`
- **Log4j 1.x** — `Log4JLoggerFactory` / `Log4JLogger`
- **Apache Commons Logging** — `CommonsLoggerFactory` / `CommonsLogger`
- **JDK `java.util.logging`** — `JdkLoggerFactory` / `JdkLogger`

所有业务/框架代码统一使用 `InternalLoggerFactory.getInstance(Class)` 获取 logger，再通过 `trace/debug/info/warn/error/log(InternalLogLevel, ...)` 输出。

## 2. 关键文件与包

核心位于 `common/src/main/java/io/netty/util/internal/logging/`：

| 文件 | 职责 |
|---|---|
| `InternalLogger.java` | 日志接口，定义 trace/debug/info/warn/error 及 `log(InternalLogLevel, ...)` 系列方法 |
| `InternalLoggerFactory.java` | 抽象工厂 + 默认后端探测与 `setDefaultFactory` 切换 |
| `InternalLogLevel.java` | TRACE/DEBUG/INFO/WARN/ERROR 五级枚举 |
| `AbstractInternalLogger.java` | 公共基类，封装格式化、占位符解析（`MessageFormatter`） |
| `Slf4JLoggerFactory.java` | SLF4J 适配器（含 NOP 检查） |
| `Slf4JLogger.java` | SLF4J 适配器实现 |
| `LocationAwareSlf4JLogger.java` | 基于 `LocationAwareLogger` 的版本 |
| `Log4J2LoggerFactory.java` | Log4j2 适配器 |
| `Log4JLoggerFactory.java` | Log4j 1.x 适配器 |
| `CommonsLoggerFactory.java` | Commons Logging 适配器 |
| `JdkLoggerFactory.java` | JDK logging 适配器 |
| `MessageFormatter.java` | `{}` 占位符格式化（避免禁用级别时字符串拼接开销） |
| `FormattingTuple.java` | 格式化结果元组 |

用户侧映射：`handler/src/main/java/io/netty/handler/logging/LogLevel.java` 将 Netty 公开 API 的 `LogLevel` 映射到 `InternalLogLevel`。

## 3. 架构与设计约定

### 3.1 后端探测顺序

`InternalLoggerFactory.newDefaultFactory(name)` 按固定优先级依次尝试加载后端，第一个成功即返回：

1. `Slf4JLoggerFactory`（若 `org.slf4j.LoggerFactory` 可用且非 NOP）
2. `Log4J2LoggerFactory`
3. `Log4JLoggerFactory`
4. `JdkLoggerFactory`（最终兜底）

每个步骤捕获 `LinkageError` 与 `Exception` 后回退到下一个，因此即使某框架缺失也不会抛错。

### 3.2 工厂可替换

`InternalLoggerFactory.setDefaultFactory(...)` 允许用户在任意 Netty 类加载之前设置自定义工厂；该值以 `volatile` 静态字段缓存，仅首次懒初始化 `newDefaultFactory(...)`。文档注释明确要求：**应在其他 Netty 类加载前调用，且不应重复调用**。

### 3.3 日志级别模型

`InternalLogLevel` 是 Netty 内部的五档枚举（TRACE/DEBUG/INFO/WARN/ERROR）。`AbstractInternalLogger` 提供 `isEnabled(level)` 与 `log(level, ...)` 通用实现，各适配器只需把 level 映射到各自框架的 level。

### 3.4 性能优化约定

- 所有日志方法都提供 `isXxxEnabled()` 守卫 + 带参重载（单参/双参/可变参），避免在禁用级别时构造参数对象或拼接字符串。
- 格式化走 `MessageFormatter`，支持 `{}` 占位符。
- SLF4J 路径优先选择 `LocationAwareSlf4JLogger`，以便下游框架获取调用位置信息。

### 3.5 使用约定（代码中的观察模式）

- 几乎所有需要日志的类声明 `private static final InternalLogger logger = InternalLoggerFactory.getInstance(SomeClass.class);`。
- 示例工程 `example/src/main/resources/logback.xml` 展示了典型 SLF4J+Logback 绑定方式。
- `codec-http2` 等模块通过 `static import io.netty.util.internal.logging.InternalLogLevel.DEBUG` 以常量形式传递级别。

## 4. 约定与约束

- **API 边界**：`InternalLogger` 的类级 Javadoc 明确标注为 `<em>Internal-use-only</em>`，并强调 **DO NOT access this class outside of Netty**。这是对外的硬性约束——应用代码应使用 Netty 公开 API（如 `LoggingHandler`、`LogLevel`），而非直接持有 `InternalLogger`。
- **默认后端不可变语义**：`InternalLoggerFactory` 的 Javadoc 要求 `setDefaultFactory` 只调用一次，否则行为未定义。
- **NOP 检测**：`Slf4JLoggerFactory` 在构造时检查 `LoggerFactory.getILoggerFactory() instanceof NOPLoggerFactory`，若为 NOP 则抛出 `NoClassDefFoundError("NOPLoggerFactory not supported")`，防止静默丢弃日志。
- **级别映射**：`handler/logging/LogLevel` 作为公开 API 与 `InternalLogLevel` 的一一对应映射，新增级别需同时维护两端。
- **无结构化字段/ sink 机制**：本仓库未引入结构化日志字段（如 JSON 字段名）或自定义 sink 路由；日志格式完全交由所选后端（SLF4J/Log4j2/JDK logging）决定，Netty 自身只负责消息文本与级别。

## 5. 结论

Netty 的日志系统是一个**自包含的内部抽象层**，通过 `InternalLoggerFactory` 在运行时自动探测并桥接 SLF4J → Log4j2 → Log4j1 → Commons Logging → JDK logging 五种后端，默认首选 SLF4J。它提供统一的五档日志级别、位置感知、零分配格式化以及可替换工厂能力，但不对输出格式、sink 路由做额外约束，全部委托给使用者配置的底层框架。