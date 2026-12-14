---
kind: configuration_system
name: 基于 JVM System Property 的运行时配置系统
category: configuration_system
scope:
    - '**'
source_files:
    - common/src/main/java/io/netty/util/internal/SystemPropertyUtil.java
    - common/src/main/java/io/netty/util/Version.java
    - buffer/src/main/java/io/netty/buffer/PooledByteBufAllocator.java
    - buffer/src/main/java/io/netty/buffer/AdaptivePoolingAllocator.java
    - buffer/src/main/java/io/netty/buffer/AbstractByteBuf.java
    - buffer/src/main/java/io/netty/buffer/ByteBufUtil.java
    - common/src/main/java/io/netty/util/internal/PlatformDependent.java
---

## 概述

Netty 4.2 多模块聚合工程**没有引入 Spring、Micronaut、Quarkus 等外部配置框架**，也没有集中式的 `application.properties` / `*.yaml` / `*.toml` 应用级配置文件。其“配置系统”完全建立在 **JVM 系统属性（`System.getProperty`）** 之上，通过 `common` 模块中的工具类统一读取与解析。

## 核心组件

### 1. `io.netty.util.internal.SystemPropertyUtil`
位于 `common/src/main/java/io/netty/util/internal/SystemPropertyUtil.java`，是仓库内所有运行时配置的**唯一入口**。它提供以下方法：
- `contains(String key)` — 判断属性是否存在
- `get(String key)` / `get(String key, String def)` — 获取字符串，支持默认值
- `getBoolean(String key, boolean def)` — 布尔解析，接受 `true/yes/1` 和 `false/no/0`（大小写不敏感）
- `getInt(String key, int def)` / `getLong(String key, long def)` — 整数解析，失败时回退到默认值并记录警告日志

关键实现细节：
- 当 `System.getSecurityManager() != null` 时，通过 `AccessController.doPrivileged` 安全地读取属性；捕获 `SecurityException` 后记录 warn 日志并返回默认值。
- 所有解析失败均**静默降级**为默认值，不会抛出异常，保证 Netty 在受限环境（如 GraalVM Native Image、沙箱）下仍可启动。

### 2. 版本元数据加载：`io.netty.util.Version`
位于 `common/src/main/java/io/netty/util/Version.java`，从构建期生成的 `META-INF/io.netty.versions.properties` 中读取各 artifact 的版本、buildDate、commitHash、repoStatus 等信息。该文件由 Maven 构建过程生成，属于**构建期配置**而非运行期配置。

## 使用模式与约定

各子模块通过常量 + `SystemPropertyUtil` 的方式声明自己的配置项，典型命名空间前缀为 `io.netty.*`。主要消费点包括：

- **buffer 模块**：`AbstractByteBuf`、`AdaptivePoolingAllocator`、`PooledByteBufAllocator`、`ByteBufUtil`、`PoolChunk` 等大量使用 `io.netty.allocator.pageSize`、`io.netty.allocator.maxOrder`、`io.netty.allocator.smallCacheSize`、`io.netty.allocator.normalCacheSize`、`io.netty.threadLocalDirectBufferSize`、`io.netty.maxThreadLocalCharBufferSize`、`io.netty.trackPinnedMemory` 等属性。
- **handler 模块**：`PlatformDependent` 通过 `System.getenv("TEMP")`、`"TMPDIR"`、`"USERPROFILE"` 定位临时目录。
- **其他模块**：广泛使用 `SystemPropertyUtil.getBoolean(...)` 作为可选开关（如 leak detection、bounds check、access check 等）。

## 分层与优先级

Netty 的配置来源按以下顺序生效（从高到低）：

1. **JVM 系统属性** `-Dkey=value`（最高优先级，由 `SystemPropertyUtil` 直接读取）
2. **环境变量**（仅少数场景，如 `TEMP`/`TMPDIR`/`USERPROFILE`）
3. **代码内硬编码默认值**（所有 `get*` 方法都带 `def` 参数）

不存在 `.env` 文件、`application.yml`、`@Value` 注入或 `Environment` 抽象层。配置是**静态、只读、进程级**的，在类初始化阶段即被读取并缓存为 `static final` 字段。

## 约束与规则

- **所有运行时配置必须通过 `SystemPropertyUtil` 访问**，禁止直接调用 `System.getProperty`（除极少数平台探测场景），以保证 SecurityManager 兼容与统一的失败降级行为。
- **布尔型属性**的值必须为 `true/yes/1` 或 `false/no/0`（忽略大小写），否则记录 warn 日志并回退默认值。
- **数值型属性**必须是可解析的整数/长整型，否则记录 warn 日志并回退默认值。
- **属性键为空字符串**会触发 `ObjectUtil.checkNonEmpty` 校验，抛出异常。
- **配置不可变**：一旦类初始化完成，属性值不再变化，不支持热更新。
- **构建期配置**（版本信息）通过 `META-INF/io.netty.versions.properties` 注入，由 `Version` 类在运行时扫描 classpath 上所有同名资源合并。

## 结论

Netty 的配置系统是一个**极简的、基于 JVM System Property 的工具层**，集中在 `common` 模块的 `SystemPropertyUtil` 中，被全仓以 `io.netty.*` 命名空间的属性键消费。它不提供配置文件的加载、分层覆盖、类型安全的绑定或动态刷新能力——这些职责由使用者（上层应用）通过 JVM 启动参数承担。