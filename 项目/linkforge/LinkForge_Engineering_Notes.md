---
title: LinkForge 工程机制笔记：Lombok、时区、Spring Bean 与 Redis
aliases:
  - Lombok 与时区问题
  - Spring Boot 启动流程
  - Spring Bean 注册机制
  - RedisConfig 与 Pub/Sub
tags:
  - Java
  - SpringBoot
  - MyBatis
  - Maven
  - Lombok
  - MySQL
  - 时区
  - Redis
  - IoC
  - Bean
  - PubSub
created: 2026-11-04
---

# LinkForge 工程机制笔记：Lombok、时区、Spring Bean 与 Redis

> [!abstract] 本篇内容
> 从 LinkForge 项目中的实际代码出发，理解 Java 工程的**编译与打包、时间处理、Spring 容器启动、Bean 装配和 Redis 消息通信**。
>
> 1. 为什么 Lombok 编译时需要、打包运行时却可以排除？
> 2. 为什么 JVM 与 MySQL 时区不一致，可能让 webhook 重试晚约 8 小时？
> 3. `LinkForgeApplication` 启动时，Spring Boot 在背后做了什么？
> 4. `@Component`、`@Bean` 和自动配置如何注册 Bean？工厂方法是什么？
> 5. Lombok 常见注解分别生成什么代码？
> 6. LinkForge 的 `RedisConfig` 如何装配 RedisTemplate 和消息监听容器？

## 目录

- [[#一、Lombok：编译时需要，运行时不需要]]
- [[#二、JVM 与 MySQL 时区错位：为什么 webhook 重试会晚 8 小时？]]
- [[#三、LinkForge 的 Spring Boot 应用启动流程]]
- [[#四、从启动阶段连接到一次 HTTP 请求]]
- [[#五、Spring Bean 的三种注册路径与工厂方法]]
- [[#六、Lombok 注解分类速查]]
- [[#七、LinkForge 的 RedisConfig：Redis 基础设施装配]]
- [[#八、核心概念速查]]
- [[#九、建议形成的 mental model]]

> [!tip] 阅读顺序
> 可以先按一至三理解 Java 构建、时间语义和 Spring 启动，再读第五、六节掌握 Bean 装配与 Lombok，最后结合第七节追踪 LinkForge 的 Redis 基础设施。

## 一、Lombok：编译时需要，运行时不需要

### 1. Lombok 做了什么？

Lombok 是一个**编译期代码生成/增强工具**。开发者在源码中写注解，Lombok 在编译过程中参与处理，让编译结果中包含相应的方法。

例如：

```java
@Data
public class User {
    private String name;
    private Integer age;
}
```

`@Data` 会让编译结果包含 getter、setter、`equals()`、`hashCode()`、`toString()` 等方法。可以把它理解为：开发时少写样板代码，编译后仍然得到正常的 Java 字节码。

需要注意：Lombok 通常通过注解处理器与编译器的集成来修改编译器处理的语法树等内部结构，并不意味着一定会在项目目录中生成一份可见的 `.java` 源文件。

### 2. 为什么运行时不需要 Lombok？

编译完成后，生成的方法已经进入项目自己的 `.class` 字节码。例如，`User.class` 中已经包含 `getName()`、`setName()` 等方法。

JVM 运行时加载并执行的是这些 `.class` 字节码。它不需要再读取 `@Data`，也不需要调用 Lombok 来现场生成 getter 或 setter。

因此要区分：

- **Lombok 库本身**：编译时供编译器/注解处理使用。
- **Lombok 生成的代码**：已经成为项目编译产物的一部分，运行时仍然存在。

> [!important] 核心结论
> 打包时排除 Lombok，排除的是 `lombok-*.jar` 这个工具库，不是已经编译进业务类 `.class` 文件的方法。

### 3. Spring Boot Maven Plugin 为什么排除 Lombok？

项目可能在 `spring-boot-maven-plugin` 的 `repackage` 配置中看到：

```xml
<configuration>
    <excludes>
        <exclude>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
        </exclude>
    </excludes>
</configuration>
```

Spring Boot Maven Plugin 会把应用类和运行时依赖重新打包成可执行 JAR。排除 Lombok 的目的是避免把**运行时不需要的编译辅助工具**放进最终可运行包。

简化后的 JAR 结构可以理解为：

```text
linkforge.jar
└── BOOT-INF/
    ├── classes/
    │   └── com/linkforge/...   # 项目编译后的 .class，含 Lombok 生成的方法
    └── lib/
        ├── spring-boot-*.jar
        ├── mybatis-*.jar
        ├── mysql-connector-j-*.jar
        └── ...                 # 应用运行时需要的依赖
```

如果不排除 Lombok，它可能也被放进 `BOOT-INF/lib/`，但应用运行时并不需要它。

### 4. 排除 Lombok不等于删除 Maven 依赖

这几个概念不要混淆：

| 操作 | 影响 |
|---|---|
| 从 `pom.xml` 删除 Lombok 依赖 | 编译时可能无法识别、处理 Lombok 注解，导致编译失败 |
| 在 Boot Plugin 的 `excludes` 中排除 | 只影响 Spring Boot 最终重新打包时是否把该依赖放进可执行 JAR |
| 使用 Maven `optional` | 主要控制该依赖是否传递给依赖当前项目的下游项目，不等同于打包排除 |
| 使用 `provided` 等依赖范围 | 改变依赖的 classpath/打包语义，应结合构建插件和项目需求配置 |

常见的合理思路是：编译时保留 Lombok，最终运行包不携带 Lombok。IDE 还需要安装或启用 Lombok 支持，才能正确识别编辑器中的生成方法。

---

## 二、JVM 与 MySQL 时区错位：为什么 webhook 重试会晚 8 小时？

### 1. 先区分“时间点”和“本地时间”

这是理解时区问题最重要的一步。

| 概念 | 含义 | Java 类型示例 |
|---|---|---|
| 时间点（Instant） | 时间线上确定的某一刻，不依赖时区 | `Instant` |
| 本地日期时间 | 年月日、时分秒，不包含时区或 UTC 偏移 | `LocalDateTime` |
| 带时区日期时间 | 日期时间 + 时区规则 | `ZonedDateTime` |
| 固定偏移日期时间 | 日期时间 + UTC 偏移量 | `OffsetDateTime` |

例如，下面两个时间表示的是同一个时间点：

```text
2026-11-04T12:00:00Z          # UTC
2026-11-04T20:00:00+08:00     # UTC+8
```

但是：

```text
2026-11-04 20:00:00
```

单独的 `LocalDateTime` 不知道自己是 UTC 还是 UTC+8。它只是一个“墙上时钟读数”。必须由应用约定它的时区含义。

### 2. JVM 默认时区会影响哪些 Java API？

JVM 启动时会有一个默认时区。通常它来自操作系统环境，也可以通过 JVM 参数指定：

```bash
java -Duser.timezone=Asia/Shanghai -jar linkforge.jar
```

几个常见 API 的区别：

```java
Instant instant = Instant.now();                 // 当前时间点
LocalDateTime local = LocalDateTime.now();       // JVM 默认时区中的本地时间
ZonedDateTime zoned = ZonedDateTime.now();       // 带 JVM 默认时区的日期时间
```

假设同一个现实时间点是 `12:00 UTC`：

- `Instant.now()` 表达的仍然是这个时间点。
- JVM 默认时区为 UTC 时，`LocalDateTime.now()` 大约得到 `12:00`。
- JVM 默认时区为 Asia/Shanghai 时，`LocalDateTime.now()` 大约得到 `20:00`。

所以，`LocalDateTime.now()` 的结果会受到 JVM 默认时区影响；`Instant.now()` 表达的时间点则不因默认时区而改变。

### 3. 8 小时偏差是怎样产生的？

假设真实当前时刻为 `12:00 UTC`，JVM 默认时区为东八区：

```java
LocalDateTime nextRetryTime = LocalDateTime.now().plusMinutes(5);
```

JVM 得到的本地值是：

```text
2026-11-04 20:05:00
```

如果后续持久化和调度逻辑把这个值**当作 UTC 时间**解释，那么数据库/调度端认为重试时间是 `20:05 UTC`。而正确的时间点应当是 `12:05 UTC`，因此重试可能被推迟约 8 小时。

```text
真实当前时刻：       12:00 UTC
JVM 本地时钟显示：   20:00 UTC+8
预期重试时刻：       12:05 UTC
旧值（本地时间）：   20:05
若误当 UTC：         20:05 UTC

结果：比预期晚约 8 小时
```

> [!warning] 不是两台机器的物理时钟差了 8 小时
> 这里的典型问题不是 JVM 所在机器和 MySQL 容器的系统时钟真的相差 8 小时，而是同一个时间值在写入、读取或比较时，被赋予了不一致的时区含义。实际是否发生偏差，还取决于 Java 类型、数据库字段类型、JDBC 驱动和连接会话时区。

### 4. MySQL 的 `TIMESTAMP` 与 `DATETIME` 不一样

MySQL 中最容易混淆的是这两种类型：

| 类型 | 时区行为 | 需要注意的地方 |
|---|---|---|
| `TIMESTAMP` | 写入时按连接的 session 时区转换为 UTC 保存；读取时再按 session 时区转换 | 会受到 MySQL 会话时区影响 |
| `DATETIME` | 保存年月日时分秒，不自动进行时区转换 | 应用必须自行约定保存的是 UTC 还是某个本地时区 |

MySQL 还存在不同层级的时区设置：

```sql
SELECT
    @@system_time_zone,
    @@GLOBAL.time_zone,
    @@SESSION.time_zone,
    NOW(),
    UTC_TIMESTAMP();
```

- `system_time_zone`：MySQL 所在操作系统的系统时区。
- `@@GLOBAL.time_zone`：MySQL 全局默认时区。
- `@@SESSION.time_zone`：当前连接的会话时区。
- `NOW()`：按当前 session 时区返回当前日期时间。
- `UTC_TIMESTAMP()`：返回 UTC 日期时间。

特别注意：MySQL 容器的操作系统时区是 UTC，不代表所有 JDBC 连接的 `@@SESSION.time_zone` 必然就是 UTC；需要实际查询确认。

### 5. JDBC 驱动也是时间转换链路的一部分

Java 应用通常经由 JDBC 驱动读写 MySQL，并不是 Java 对象直接“原样进入”数据库。对于带有时间语义的类型，驱动可能参与时区解释或转换。

使用 MySQL Connector/J 时，值得了解的配置包括：

- `connectionTimeZone`：驱动用于解释连接时区的设置。
- `preserveInstants`：控制转换过程中是否尽可能保留时间点。
- `forceConnectionTimeZoneToSession`：是否将指定连接时区应用到数据库 session。

因此，排查 8 小时问题不能只看 JVM 和容器的时区，还应核对：

1. Java 字段使用 `Instant`、`LocalDateTime`、`LocalDate`、`Date` 还是 `Timestamp`。
2. MySQL 字段使用 `TIMESTAMP` 还是 `DATETIME`。
3. JDBC Connector/J 版本与时区配置。
4. 实际数据库连接的 `@@SESSION.time_zone`。
5. 写入值、数据库中保存的值、读取值以及调度比较逻辑各自采用什么约定。

### 6. 为什么测试要固定 JVM 为 Asia/Shanghai？

LinkForge 这个 bug 的测试策略是：**无论 CI 机器本身处于什么时区，都人为制造 JVM 与数据库之间稳定的时区错位。**

例如在测试 JVM fork 参数中设置：

```xml
<argLine>-Duser.timezone=Asia/Shanghai</argLine>
```

测试拓扑约定为：

| 组件 | 时区 |
|---|---|
| 测试 JVM | `Asia/Shanghai`（UTC+8） |
| MySQL 容器 | 保持默认 UTC（但应通过 SQL 验证实际 session 时区） |

为什么要这样做？

- 如果 CI 的 JVM 默认是 UTC，JVM 与 MySQL 可能恰好处于相同的时区，旧 bug 就不容易暴露。
- 开发者的电脑可能是东八区，也可能是 UTC，不能依赖每个人的操作系统设置。
- 将测试 JVM 固定为 `Asia/Shanghai`，就能让测试环境稳定地覆盖“JVM +8、数据库 UTC”的场景。

这是一种**负向环境测试 / 时区鲁棒性测试**：故意构造容易出错的环境，验证代码不依赖机器默认时区。

### 7. 更稳妥的时间处理原则

对于 webhook 重试时间、订单过期时间、任务执行时间等代表现实世界某个确定时刻的业务，优先使用 `Instant` 表达和计算：

```java
Instant now = Instant.now();
Instant nextRetryTime = now.plus(Duration.ofMinutes(5));
```

需要展示给用户时，再按用户或业务指定的时区转换：

```java
ZonedDateTime displayTime = nextRetryTime
        .atZone(ZoneId.of("Asia/Shanghai"));
```

建议遵循：

1. 时间点使用 `Instant` 表达。
2. 时间计算尽量基于时间点和 `Duration`，不要依赖 JVM 默认时区。
3. 数据库存储和 JDBC 映射采用明确且一致的 UTC 约定。
4. 用户展示时再转换为目标时区。
5. 对 `DATETIME` 尤其要明确字段保存值的时区语义，因为它本身不携带时区。
6. 保留跨时区测试，避免代码只在开发者本机时区下碰巧正确。

`Instant` 能减少时区歧义，但不能自动修复错误的 JDBC 映射或数据库字段约定；读写链路仍然需要验证。

---

## 三、LinkForge 的 Spring Boot 应用启动流程

### 1. 启动类在做什么？

LinkForge 的启动类：

```java
@SpringBootApplication
@MapperScan({
    "com.linkforge.user.mapper",
    "com.linkforge.link.mapper",
    "com.linkforge.stats.mapper",
    "com.linkforge.apikey.mapper",
    "com.linkforge.webhook.mapper"
})
public class LinkForgeApplication {

    public static void main(String[] args) {
        SpringApplication.run(LinkForgeApplication.class, args);
    }
}
```

它不是业务逻辑入口，而是应用的**启动配置入口**：

- `main()`：Java 程序入口。
- `@SpringBootApplication`：声明配置类、启用组件扫描和自动配置。
- `@MapperScan`：明确告诉 MyBatis 去哪些包扫描 Mapper 接口。
- `SpringApplication.run()`：协调 Spring Boot 启动过程。

### 2. 先看整体流程

```mermaid
flowchart TD
    A[ JVM 执行 main ] --> B[ SpringApplication.run ]
    B --> C[ 准备 Environment ]
    C --> D[ 创建 ApplicationContext ]
    D --> E[ 准备上下文并加载启动配置 ]
    E --> F[ refresh 刷新容器 ]
    F --> G[ 解析配置类、扫描组件和自动配置 ]
    G --> H[ 注册 BeanDefinition ]
    H --> I[ 注册后置处理器 ]
    I --> J[ 创建非懒加载 singleton Bean ]
    J --> K[ 启动内嵌 Web Server ]
    K --> L[ 执行 Runner ]
    L --> M[ 发布 ApplicationReadyEvent ]
    M --> N[ 应用就绪 ]
```

这是一张帮助理解的逻辑图。真实启动由 Spring Boot 和 Spring Framework 的生命周期机制共同管理，部分步骤会交错发生；例如自动配置类的解析、Bean 定义注册都发生在容器刷新流程内部。

### 3. `SpringApplication.run()`：启动协调者

```java
SpringApplication.run(LinkForgeApplication.class, args);
```

- `LinkForgeApplication.class`：指定主要配置源。
- `args`：传递命令行参数，例如 `--spring.profiles.active=prod`。

可以区分两个核心对象：

| 对象 | 职责 |
|---|---|
| `SpringApplication` | 组织、协调 Spring Boot 的启动流程 |
| `ApplicationContext` | Spring IoC 容器，负责管理 Bean、依赖和应用上下文能力 |

`SpringApplication` 负责把应用启动起来；`ApplicationContext` 是运行期间管理 Bean 的核心容器。

### 4. Environment：应用配置环境

`Environment` 统一管理应用配置和 Profile 等环境信息。配置来源可能包括：

- `application.yml`
- `application-dev.yml`、`application-prod.yml`
- 操作系统环境变量
- JVM 系统属性，例如 `-Duser.timezone=Asia/Shanghai`
- 命令行参数，例如 `--server.port=9090`

例如：

```yaml
spring:
  application:
    name: linkforge
  profiles:
    active: dev

server:
  port: 8080
```

启动时可用命令行参数覆盖配置：

```bash
java -jar linkforge.jar --spring.profiles.active=prod --server.port=9090
```

Environment 的意义是：数据源、Web 服务器、线程池等组件在创建和配置时，可以从统一的环境中读取最终生效的属性。

### 5. ApplicationContext：Spring 容器

对于传统 Spring MVC / Servlet Web 应用，Spring Boot 会创建 Servlet Web 类型的 ApplicationContext，常见实现是 `AnnotationConfigServletWebServerApplicationContext`。

它不只是一个存放对象的 Map，还负责：

- Bean 的注册、创建、依赖注入和销毁。
- Bean 生命周期回调。
- AOP 等代理增强。
- 事件发布与监听。
- 资源和 Environment 管理。
- 协调 Web Server 的启动。

例如：

```java
@RestController
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

`UserController` 不自己 `new UserService()`，而是声明构造器依赖，由 Spring 容器提供对应 Bean。这就是 IoC / 依赖注入在项目中的具体体现。

### 6. `@SpringBootApplication` 是组合注解

它主要组合了三个注解：

```java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

#### 6.1 `@SpringBootConfiguration`

它是 Spring 配置类语义的一种特化，本质上具备 `@Configuration` 的作用。启动类因此可以作为配置源，也可以通过 `@Bean` 方法显式注册对象：

```java
@Configuration
public class ExampleConfig {
    @Bean
    public SomeComponent someComponent() {
        return new SomeComponent();
    }
}
```

#### 6.2 `@ComponentScan`

负责扫描普通 Spring 组件，例如：

- `@Component`
- `@Service`
- `@Repository`
- `@Controller`
- `@RestController`
- 其他带有相应组件元注解的类

如果启动类位于 `com.linkforge`，默认扫描范围通常是该包及其子包。因此 LinkForge 中的 Controller、Service、配置类等可以被发现并注册。

注意：它不是把包内每一个 Java 类都创建成 Bean，而是寻找符合组件扫描规则的候选类。

#### 6.3 `@EnableAutoConfiguration`

启用 Spring Boot 自动配置。Spring Boot 会根据：

- classpath 中是否存在某些类或依赖；
- 容器中是否已经有某个 Bean；
- Environment 中的配置属性；
- 其他条件注解；

决定哪些自动配置生效。

例如，项目引入 Web Starter 后，Spring Boot 可以配置 MVC 和内嵌 Servlet 容器所需的基础设施；引入数据库相关依赖后，也可能配置数据源等基础设施。

常见条件注解：

```java
@ConditionalOnClass(DataSource.class)
@ConditionalOnMissingBean
```

- `@ConditionalOnClass`：classpath 中存在指定类时，配置才有机会生效。
- `@ConditionalOnMissingBean`：容器中不存在符合条件的 Bean 时，才采用默认配置。

所以自动配置不是“无条件创建所有组件”，而是**按依赖、配置和已有 Bean 判断是否应用配置**。开发者也可以提供自己的 Bean 覆盖部分默认配置。

### 7. `@MapperScan`：MyBatis Mapper 接口扫描

LinkForge 显式配置：

```java
@MapperScan({
    "com.linkforge.user.mapper",
    "com.linkforge.link.mapper",
    "com.linkforge.stats.mapper",
    "com.linkforge.apikey.mapper",
    "com.linkforge.webhook.mapper"
})
```

MyBatis Mapper 通常是接口，例如：

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
}
```

接口本身不能 `new`，但业务代码可以注入它：

```java
@Service
public class UserService {
    private final UserMapper userMapper;

    public UserService(UserMapper userMapper) {
        this.userMapper = userMapper;
    }
}
```

原因是 MyBatis-Spring 会为 Mapper 接口注册相应的 FactoryBean / 代理对象。业务代码调用 Mapper 方法时，由 MyBatis 代理机制接管，再根据映射信息执行 SQL。

简化调用链：

```text
UserService
    ↓
UserMapper 代理对象
    ↓
MyBatis / SqlSessionTemplate
    ↓
Executor
    ↓
JDBC
    ↓
MySQL
```

`SqlSessionTemplate` 是 MyBatis-Spring 的重要组件，负责把 MyBatis 的 `SqlSession` 使用方式整合到 Spring 管理的事务和生命周期中。

#### 为什么不直接扫描整个 `com.linkforge`？

启动类注释解释了原因：

```java
// Explicit mapper packages: a broad "com.linkforge" scan also proxied plain
// interfaces like ClickEventPublisher into mapper beans.
```

`@MapperScan("com.linkforge")` 的范围太宽。Mapper 扫描器可能把包内本来不是数据库 Mapper 的普通接口也当成 Mapper 候选对象，例如：

```java
public interface ClickEventPublisher {
    void publish(ClickEvent event);
}
```

如果它被错误地当成 Mapper 注册，调用时 MyBatis 可能会尝试查找对应的 SQL 映射，进而出现类似 `Invalid bound statement` 的异常，或者造成 Bean 类型和注入关系异常。

因此 LinkForge 只扫描明确存放 Mapper 的包。

> [!important] 两种扫描不要混淆
>
> | 扫描机制 | 扫描对象 | 目的 |
> |---|---|---|
> | `@ComponentScan` | Spring 普通组件 | 注册 Controller、Service、Component 等 Bean |
> | `@MapperScan` | MyBatis Mapper 接口 | 注册 Mapper 工厂/代理 Bean |

### 8. `refresh()`：容器刷新是启动核心

`ApplicationContext.refresh()` 是 Spring 容器生命周期中的关键方法。它内部有多个阶段，下面是便于学习的简化版。

#### 8.1 解析配置并注册 BeanDefinition

扫描发现 `UserService` 等类后，Spring 通常先注册它们的 `BeanDefinition`，而不是立刻把每个类都实例化。

`BeanDefinition` 可以理解为 Bean 的“创建说明书”，包含 Bean 类型、名称、作用域、构造参数、属性和初始化配置等元数据。

```text
BeanDefinition: userService
├── Bean 类型：UserService
├── Scope：singleton（默认）
├── 构造器依赖：UserMapper
└── 初始化配置：...
```

#### 8.2 `BeanFactoryPostProcessor`

它处理的是 **BeanDefinition / Bean 元数据**，可以在普通 Bean 大量实例化之前修改 Bean 定义。

重要例子是 `ConfigurationClassPostProcessor`：它负责处理配置类相关内容，例如 `@Configuration`、`@ComponentScan`、`@Import`、`@Bean` 以及自动配置导入等。

这也是 Spring Boot 能够解析组合注解并加载自动配置类的重要基础。

#### 8.3 `BeanPostProcessor`

它处理的是 **已经创建出来的 Bean 实例**，可以在 Bean 初始化前后进行扩展。

例如 Spring 的一些基础设施会借助后置处理器处理注入、生命周期注解和代理增强。

可以用一句话区分：

| 扩展点 | 主要处理对象 | 记忆方式 |
|---|---|---|
| `BeanFactoryPostProcessor` | BeanDefinition | 修改“创建说明书” |
| `BeanPostProcessor` | Bean 实例 | 对“创建出来的对象”做处理 |

#### 8.4 创建 Bean、依赖注入和初始化

对于默认的非懒加载 singleton Bean，Spring 通常会在容器刷新阶段完成实例化。

例如：

```java
@Service
public class UserService {
    private final UserMapper userMapper;

    public UserService(UserMapper userMapper) {
        this.userMapper = userMapper;
    }

    @PostConstruct
    public void init() {
        // 依赖注入后执行初始化逻辑
    }
}
```

Spring 创建 `UserService` 时，会解析其构造器依赖，找到 `UserMapper` Bean 并传入。Bean 初始化期间还可能执行 `@PostConstruct` 等回调，也可能在适用的情况下创建 AOP 代理。

#### 8.5 AOP 代理与事务

例如：

```java
@Service
@Transactional
public class UserService {
    public void createUser() {
        // 业务逻辑
    }
}
```

在满足代理条件时，Spring 可以为 `UserService` 创建 AOP 代理，让事务拦截逻辑包裹目标方法调用：

```text
调用方
  ↓
Spring AOP 代理
  ↓ 开启事务
UserService.createUser()
  ↓ 提交或回滚
调用方
```

并不是每个 Bean 都会被代理；只有匹配相应 AOP 条件的 Bean 才会增强。事务管理由 Spring 的事务基础设施协同数据库事务管理器完成。

### 9. 内嵌 Tomcat 启动

LinkForge 是 Servlet Web 应用。使用 Spring Boot Web 相关依赖时，项目通常可以使用内嵌 Tomcat，不需要单独部署一个外部 Tomcat。

Spring Boot 的 Servlet Web ApplicationContext 会在容器刷新过程中创建并启动 Web Server。启动后，服务器监听配置端口，例如：

```yaml
server:
  port: 8080
```

可以把它理解为：Spring Boot 管理应用组件的同时，也负责让内嵌 Web 服务器启动起来，开始接受 HTTP 请求。

### 10. `ApplicationRunner`、`CommandLineRunner` 与应用就绪事件

容器刷新完成后，Spring Boot 会执行注册的启动 Runner：

```java
@Component
public class StartupRunner implements ApplicationRunner {
    @Override
    public void run(ApplicationArguments args) {
        System.out.println("LinkForge startup logic");
    }
}
```

两个接口的区别：

| 接口 | 参数 |
|---|---|
| `CommandLineRunner` | `String... args` |
| `ApplicationRunner` | `ApplicationArguments` |

它们适合执行应用启动后的自定义逻辑，例如缓存预热、启动检查或初始化任务。不要把耗时且不必要的工作随意放在 Runner 中，以免拖延应用进入就绪状态。

Runner 执行后，Spring Boot 发布 `ApplicationReadyEvent`，表示应用已经准备好接受请求。`SpringApplication.run()` 最终返回 `ApplicationContext`。

---

## 四、从启动阶段连接到一次 HTTP 请求

启动阶段是“准备好对象和运行环境”；请求阶段才是“使用这些对象处理业务”。以短链接查询为例：

```mermaid
flowchart TD
    A[SpringApplication.run] --> B[创建并刷新 ApplicationContext]
    B --> C[扫描 Controller / Service]
    B --> D[扫描 Mapper]
    B --> E[加载自动配置]
    C --> F[创建 Bean 并注入依赖]
    D --> F
    E --> F
    F --> G[启动内嵌 Tomcat]
    G --> H[应用就绪]
    H --> I[HTTP 请求到达]
    I --> J[Tomcat / Servlet 容器]
    J --> K[DispatcherServlet]
    K --> L[ShortLinkController]
    L --> M[ShortLinkService]
    M --> N[ShortLinkMapper 代理]
    N --> O[MyBatis / JDBC]
    O --> P[MySQL]
```

启动时创建并管理的 Controller、Service、Mapper 等 Bean，会在后续处理请求时被调用。Spring MVC 的 `DispatcherServlet` 负责协调请求映射和 Controller 调用；Service 承担业务逻辑；Mapper 代理通过 MyBatis 访问数据库。

## 五、Spring Bean 的三种注册路径与工厂方法

前面已经接触过 `@Component`、`@Bean` 和 Spring Boot 自动配置。它们最终都会把对象纳入 Spring IoC 容器管理，但声明位置、对象创建方式和使用场景不同。

### 1. 先区分“创建对象”和“注册 Bean”

Java 中执行 `new` 就会创建对象，但对象不一定是 Spring Bean。

```java
@Component
public class RedisRateLimiter {
    private static final DefaultRedisScript<List> SCRIPT =
            new DefaultRedisScript<>();
}
```

这段代码中：

- `RedisRateLimiter`：因为有 `@Component`，且处于组件扫描范围内，所以会被注册为 Spring Bean。
- `SCRIPT`：只是 `RedisRateLimiter` 内部通过 `new` 创建的普通 Java 对象，不会因为外层类是 Bean，就自动成为独立 Bean。

Spring 不会递归扫描某个 Bean 的字段，再把字段引用的每个对象都注册进容器。

如果希望 `DefaultRedisScript` 也成为可单独注入的 Bean，就需要通过组件扫描、`@Bean` 或其他注册机制显式注册它。否则由 `RedisRateLimiter` 自己持有和使用即可。

在 LinkForge 的实际代码中，这个脚本对象还被声明为 `static final`：

```java
private static final DefaultRedisScript<List> SLIDING_WINDOW_SCRIPT =
        new DefaultRedisScript<>();

static {
    SLIDING_WINDOW_SCRIPT.setLocation(
            new ClassPathResource("redis/sliding_window.lua"));
    SLIDING_WINDOW_SCRIPT.setResultType(List.class);
}
```

`static` 表示它属于类级别，而不是每个 `RedisRateLimiter` 实例各持有一份；`final` 表示变量引用不能重新指向另一个对象，并不代表对象内部不可变。静态初始化块负责设置脚本资源位置和结果类型。这个对象仍然不是独立 Spring Bean。

> [!important] 判断关键
> `@Component` 管理被标注的类；`@Bean` 管理方法返回的对象；普通 `new` 只负责创建 Java 对象，本身不等于注册 Bean。

### 2. 方式一：`@Component` 及其衍生注解

适合自己编写、希望由 Spring 管理的应用组件。

```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserMapper userMapper;
}
```

`@ComponentScan` 发现符合规则的组件类后，Spring 注册对应的 `BeanDefinition`，后续再创建实例并注入依赖。

常见组件注解：

| 注解 | 通常表达的职责 | 说明 |
|---|---|---|
| `@Component` | 通用组件 | 没有更具体的分层语义 |
| `@Service` | 业务服务 | 语义上表示业务逻辑层 |
| `@Repository` | 数据访问组件 | 还可参与持久化异常转换 |
| `@Controller` | MVC 控制器 | 面向 Spring MVC 请求处理 |
| `@RestController` | REST 控制器 | 可理解为 `@Controller` + `@ResponseBody` |
| `@Configuration` | Java 配置类 | 本身也是组件，并会被解析配置方法 |

这些注解并不是“贴上就一定生效”：类通常还必须位于组件扫描范围内，或通过 `@Import` 等机制被导入。

### 3. 方式二：`@Configuration` + `@Bean`

适合第三方库对象、需要显式控制创建过程的对象，以及希望集中装配的基础设施组件。

```java
@Configuration
public class RedisConfig {

    @Bean
    public StringRedisTemplate stringRedisTemplate(
            RedisConnectionFactory factory) {
        return new StringRedisTemplate(factory);
    }
}
```

这里：

- `@Configuration`：声明这是一个配置类；配置类本身也会成为 Spring Bean。
- `@Bean`：标记一个工厂方法，Spring 会调用它，并把返回对象注册为 Bean。
- `stringRedisTemplate`：默认就是该 Bean 的名称；也可以通过 `@Bean("myRedisTemplate")` 指定名称。
- `factory`：由 Spring 从容器中解析并注入到工厂方法参数中。

`@Bean` 并不要求返回对象是第三方类。自己编写的类也可以通过 `@Bean` 注册；只是对普通业务组件而言，`@Component` 系列通常更直接。

### 4. 什么是工厂方法？

工厂方法（factory method）泛指负责创建对象并返回对象的方法。它把对象创建逻辑从使用者处抽离出来。

```java
public StringRedisTemplate createTemplate(
        RedisConnectionFactory factory) {
    return new StringRedisTemplate(factory);
}
```

这里的 `createTemplate()` 就是广义上的工厂方法。Spring 的 `@Bean` 方法则是由 Spring 容器负责调用和管理结果的工厂方法。

要区分两个相关概念：

- **工厂方法**：泛指创建对象的方法。
- **GoF 工厂方法设计模式（Factory Method Pattern）**：一种具体设计模式，通常通过创建者抽象及其子类，让子类决定创建哪种产品。

所以，`@Bean` 方法可以称为工厂方法，但不代表每个 `@Bean` 都使用了 GoF 工厂方法设计模式。

另外，工厂方法也不要和 Spring 的 `FactoryBean<T>` 接口混为一谈。`FactoryBean` 是 Spring 提供的专门扩展点，用一个工厂 Bean 来生产另一个对象；它和普通 `@Bean` 方法是不同机制。

### 5. 方式三：Spring Boot 自动配置

自动配置不是完全独立于 `@Bean` 的另一套底层对象创建技术。它通常也是通过配置类和 `@Bean` 方法来注册对象，只不过配置由 Spring Boot 或 Starter 提供，并且受条件注解决定是否生效。

例如，概念上可以简化成：

```java
@AutoConfiguration
@ConditionalOnClass(RedisOperations.class)
public class SomeRedisAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public SomeRedisComponent someRedisComponent() {
        return new SomeRedisComponent();
    }
}
```

常见条件注解：

| 条件注解 | 含义 |
|---|---|
| `@ConditionalOnClass` | classpath 中存在指定类时才匹配 |
| `@ConditionalOnMissingClass` | classpath 中不存在指定类时才匹配 |
| `@ConditionalOnBean` | 容器中存在指定 Bean 时才匹配 |
| `@ConditionalOnMissingBean` | 容器中不存在指定 Bean 时才匹配 |
| `@ConditionalOnProperty` | 配置属性满足条件时才匹配 |

`@ConditionalOnMissingBean` 尤其重要：Spring Boot 先提供默认实现；应用如果自己声明了合适的 Bean，自动配置通常就会退让。这通常称为 auto-configuration back-off（自动配置回退）。

Spring Boot 3 的自动配置类由自动配置导入机制发现，常见项目会通过 `AutoConfiguration.imports` 文件列出自动配置类；它不只是依靠业务包的普通 `@ComponentScan` 来发现。

### 6. 三种注册路径对照

| 维度 | `@Component` 系列 | `@Configuration` + `@Bean` | 自动配置 |
|---|---|---|---|
| 声明来源 | 通常是应用自己编写的组件类 | 应用自己编写的配置方法 | Spring Boot / Starter 提供的配置 |
| 标注位置 | 类上 | 配置类和方法上 | 自动配置类及其方法上 |
| 对象创建 | Spring 根据类定义实例化 | Spring 调用工厂方法，取得返回对象 | 条件满足时调用自动配置中的工厂方法 |
| 常见用途 | Controller、Service、业务组件 | 第三方对象、复杂初始化、基础设施装配 | 数据源、Redis、MVC 等默认基础设施 |
| 是否能自定义 | 可以 | 可以 | 通常可以通过自定义 Bean 或属性覆盖 |

实际判断顺序可以是：

1. 容器里是否已经有需要的 Bean？有就直接注入。
2. Starter 是否已经提供默认 Bean？有就先使用自动配置。
3. 如果需要创建自己编写的应用组件，通常用 `@Component` / `@Service`。
4. 如果需要明确创建第三方对象、复杂对象或集中配置的基础设施，通常用 `@Bean`。
5. 如果对象仅是某个类内部的简单辅助对象、不需要独立注入或容器生命周期管理，直接 `new` 即可。

> [!note] `@Configuration` 的代理模式
> 默认 `@Configuration(proxyBeanMethods = true)` 会增强配置类，以拦截配置类内部对 `@Bean` 方法的直接调用，确保完整配置模式下复用容器中的 Bean。设置 `proxyBeanMethods = false` 时不做这种方法调用拦截。日常配置更推荐通过 `@Bean` 方法参数注入依赖，而不是直接调用另一个 `@Bean` 方法。

---

## 六、Lombok 注解分类速查

Lombok 是编译期参与代码生成的工具。它减少 Getter、Setter、构造器、`equals()`、`hashCode()`、日志对象等样板代码。注解本身不负责 Spring Bean 注册；Lombok 和 Spring 是两个不同的机制。

### 1. 属性访问与对象方法

| 注解 | 作用 | 重要细节 |
|---|---|---|
| `@Getter` | 生成 Getter | 可标在类或字段上；可用 `AccessLevel` 控制访问级别 |
| `@Setter` | 生成 Setter | 可标在类或字段上；`final` 字段不会生成 Setter |
| `@ToString` | 生成 `toString()` | 可排除敏感字段，避免密码、Token 被打印 |
| `@EqualsAndHashCode` | 生成 `equals()` 和 `hashCode()` | 默认依据相关实例字段；要注意可变字段作为 Map/Set 键的风险 |
| `@Data` | 多个常用注解的组合 | 包含 Getter、非 final 字段 Setter、ToString、EqualsAndHashCode、RequiredArgsConstructor |
| `@Value` | 生成偏不可变的数据类 | 字段默认 `private final`，无 Setter，类默认 `final`，生成 Getter、`equals()`、`hashCode()`、`toString()` 和相应构造器 |

`AccessLevel` 是 Lombok 提供的访问级别枚举，不是注解；它常用于 `@Getter`、`@Setter` 等注解的参数，例如 `@Getter(AccessLevel.PRIVATE)`。

`@Data` 可以理解为：

```java
@Getter
@Setter
@ToString
@EqualsAndHashCode
@RequiredArgsConstructor
```

这是一种帮助记忆的近似展开。`@Data` 不会无条件生成“所有字段全参构造器”，它使用的是 `@RequiredArgsConstructor` 的规则。

示例：

```java
@Data
public class User {
    private Long id;
    private String username;
    private Integer age;
}
```

谨慎在所有实体类上机械使用 `@Data`：它可能生成不需要的 Setter、把敏感字段带入 `toString()`，并让字段参与 `equals()` / `hashCode()`。对于业务实体或敏感 DTO，分别使用需要的注解通常更可控。

### 2. 构造方法

| 注解 | 生成规则 |
|---|---|
| `@NoArgsConstructor` | 无参构造器 |
| `@RequiredArgsConstructor` | 为未初始化的 `final` 字段，以及未初始化且标注 Lombok `@NonNull` 的字段生成参数 |
| `@AllArgsConstructor` | 为所有实例字段生成参数 |

例如：

```java
@RequiredArgsConstructor
public class RedisRateLimiter {
    private final StringRedisTemplate stringRedisTemplate;
    private final MeterRegistry meterRegistry;
}
```

相当于生成一个接收这两个参数的构造器。Spring 可以使用这个构造器进行构造器注入。

`@NoArgsConstructor(force = true)` 可以为 `final` 字段赋类型默认值，但这可能暂时破坏对象的不变性约束，不能把它当成随意绕过构造器设计的工具。

### 3. 对象创建与不可变对象

| 注解 | 作用 | 使用场景 |
|---|---|---|
| `@Builder` | 生成 Builder API | 字段多、创建参数较多的 DTO / 配置对象 |
| `@Builder.Default` | 为 Builder 未显式设置的字段保留默认初始化值 | 配合 `@Builder` 使用 |
| `@Singular` | 为集合字段生成逐项添加的方法 | 配合 `@Builder` 使用 |
| `@SuperBuilder` | 支持父类与子类字段的 Builder | 继承型对象；相关父类也需要配合使用 |
| `@With` | 生成“改一个字段并返回新对象”的方法 | 不可变对象的局部更新 |

```java
@Builder
public class User {
    private Long id;
    private String username;
    private Integer age;
}

User user = User.builder()
        .id(1L)
        .username("Tom")
        .age(20)
        .build();
```

`@Builder` 提供 Builder API，但不等于 Spring Bean 注册，也不等于 GoF Builder 模式的所有结构都自动齐备。

### 4. 空值、资源与异常

| 注解 | 作用 | 注意点 |
|---|---|---|
| `@NonNull` | 在 Lombok 生成的代码中添加空值检查 | 不等同于 Jakarta Validation 的 `@NotNull` / `@NotBlank` |
| `@Cleanup` | 在作用域结束时调用资源的 `close()` 方法 | 现代 Java 通常优先用 `try-with-resources` |
| `@SneakyThrows` | 绕过编译器对受检异常声明的检查 | 不会消灭运行时异常；会隐藏调用方需要了解的异常契约，慎用 |

Web DTO 参数校验通常使用 Jakarta Bean Validation，例如 `@NotNull`、`@NotBlank`、`@Size`，再结合 Spring MVC 的 `@Valid` / `@Validated`。Lombok `@NonNull` 不负责完整的请求参数校验流程。

### 5. 日志注解

| 注解 | 生成的日志门面 / 类型 |
|---|---|
| `@Slf4j` | SLF4J `Logger` |
| `@Log` | JDK Logging |
| `@Log4j` | Log4j |
| `@Log4j2` | Log4j 2 |
| `@CommonsLog` | Apache Commons Logging |
| `@JBossLog` | JBoss Logging |
| `@Flogger` | Google Flogger |
| `@XSlf4j` | SLF4J 扩展日志接口 |
| `@CustomLog` | 自定义日志生成方式 |

LinkForge 中常见的：

```java
@Slf4j
@Component
public class RedisRateLimiter {
    public void check() {
        log.info("开始执行限流");
    }
}
```

`@Slf4j` 负责生成 `log` 字段；`@Component` 才负责把 `RedisRateLimiter` 注册为 Spring Bean。

### 6. 同步、延迟计算及其他常用能力

| 注解 / 功能 | 作用 | 注意点 |
|---|---|---|
| `@Synchronized` | 为方法生成基于私有锁对象的同步逻辑 | 避免直接锁 `this` 或类对象，但仍需理解锁粒度 |
| `@Locked` | 帮助使用 `ReentrantLock` 等锁机制 | 先理解并发语义，不要只因为少写代码就使用 |
| `@Getter(lazy = true)` | 首次调用 Getter 时计算并缓存结果 | 要求字段为 `private final` 且有初始化表达式 |
| `val` | Lombok 的局部变量类型推断写法，推断为 final 局部变量 | 它不是注解；现代 Java 可使用 `var` / 显式类型 |
| `var` | Lombok 曾提供的局部变量类型推断写法 | 现代 Java 自 Java 10 起原生支持 `var`，通常不必依赖 Lombok |

### 7. 实验性注解

Lombok 将部分尚未达到核心功能稳定性承诺的功能放在 `lombok.experimental` 或实验性功能类别中。官方说明这些功能的 API 可能变化，支持程度也低于核心功能。使用前应查当前 Lombok 版本文档。

| 注解 | 用途 |
|---|---|
| `@Accessors` | 自定义 Getter / Setter 命名、链式调用等 |
| `@FieldDefaults` | 为字段统一设置访问级别或 `final` |
| `@UtilityClass` | 创建私有构造器、静态成员形式的工具类 |
| `@FieldNameConstants` | 根据字段生成字段名常量 |
| `@Delegate` | 为字段生成委托方法 |
| `@ExtensionMethod` | 提供扩展方法调用形式 |
| `@Helper` | 简化方法局部辅助类的使用 |
| `@Tolerate` | 让 Lombok 在生成方法时忽略特定成员 |
| `@Jacksonized` | 让 Jackson 配合 Lombok Builder 反序列化 |
| `@StandardException` | 生成常见异常构造器 |

例如：

```java
@Jacksonized
@Builder
public class UserDTO {
    private Long id;
    private String username;
}
```

`@Builder` 负责生成 Builder；`@Jacksonized` 帮助 Jackson 在反序列化时使用生成的 Builder。它不是 Spring 的注解。

`val` / `var` 是 Lombok 提供过的局部变量类型推断写法，不是注解；`AccessLevel` 是枚举，也不是注解。阅读 Lombok 代码时，不要把它们都归为“注解”。

### 8. 结合 LinkForge 优先掌握哪些？

| 优先级 | 建议先掌握的注解 | 掌握目标 |
|---|---|---|
| P0 | `@Getter`、`@Setter`、`@Data` | 能说清楚生成了什么代码 |
| P0 | `@NoArgsConstructor`、`@RequiredArgsConstructor`、`@AllArgsConstructor` | 能读懂构造器生成规则，理解构造器注入 |
| P0 | `@Slf4j` | 能读懂 `log.info()` / `log.error()` |
| P1 | `@Builder`、`@Builder.Default`、`@Singular` | 能读懂复杂对象的创建过程 |
| P1 | `@ToString`、`@EqualsAndHashCode` | 理解打印内容与相等性契约 |
| P1 | `@Value`、`@With` | 理解不可变对象 |
| P1 | `@NonNull` | 区分 Lombok 空值检查与参数校验 |
| P2 | `@SuperBuilder`、`@Jacksonized`、`@Accessors` | 知道继承构建、JSON 反序列化和访问器定制场景 |

> [!important] 两套注解体系不要混淆
> `@Slf4j`、`@RequiredArgsConstructor` 属于 Lombok；`@Component`、`@Service`、`@Bean`、`@Autowired` 属于 Spring。前者生成代码，后者参与容器管理和依赖注入。

---

## 七、LinkForge 的 RedisConfig：Redis 基础设施装配

### 1. 原始配置代码

```java
package com.linkforge.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.listener.RedisMessageListenerContainer;

@Configuration
public class RedisConfig {

    @Bean
    public StringRedisTemplate stringRedisTemplate(
            RedisConnectionFactory factory) {
        return new StringRedisTemplate(factory);
    }

    /** Shared listener container; C2 cache-bus subscribers register on it before it starts. */
    @Bean
    public RedisMessageListenerContainer redisMessageListenerContainer(
            RedisConnectionFactory factory) {
        RedisMessageListenerContainer container =
                new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        return container;
    }
}
```

这个配置类的定位是：**把 Redis 操作模板和 Redis 消息监听容器组装为 Spring Bean，供业务组件使用。** 它不负责实现具体的缓存业务。

### 2. `@Configuration`：Redis 配置类

`@Configuration` 表示这是一个 Java 配置类。它本身也是 Spring 组件，会被解析；类中的 `@Bean` 方法会被识别为对象注册声明。

LinkForge 的启动类位于 `com.linkforge` 时，`com.linkforge.config.RedisConfig` 默认处于组件扫描范围内。

默认 `@Configuration` 使用 `proxyBeanMethods = true` 的完整配置模式，Spring 会增强配置类，以处理配置类内部直接调用 `@Bean` 方法的场景。这里的两个 Bean 方法没有互相调用，因此重点是理解方法参数注入和返回对象注册即可。

### 3. `RedisConnectionFactory`：共同的底层依赖

`RedisConnectionFactory` 是 Spring Data Redis 的连接工厂抽象，负责提供 Redis 连接。常见具体实现包括 Lettuce 和 Jedis 对应的连接工厂。

在引入 Spring Boot Redis Starter 并正确配置 Redis 连接属性时，Spring Boot 通常会自动配置连接工厂。配置可能类似：

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      database: 0
      timeout: 3s
```

`RedisConfig` 的两个 `@Bean` 方法都声明了：

```java
RedisConnectionFactory factory
```

这是方法参数依赖注入。Spring 在调用工厂方法时，会从容器中解析合适的 `RedisConnectionFactory` 并传入。

如果容器中存在多个同类型连接工厂，可能需要通过 `@Primary` 或 `@Qualifier` 消除注入歧义。

### 4. 第一个 Bean：`StringRedisTemplate`

```java
@Bean
public StringRedisTemplate stringRedisTemplate(
        RedisConnectionFactory factory) {
    return new StringRedisTemplate(factory);
}
```

`StringRedisTemplate` 是 Spring Data Redis 提供的 Redis 操作模板，继承自 `RedisTemplate<String, String>`。它使用字符串序列化器处理 Key、Value、Hash Key 和 Hash Value，适合存储字符串形式的数据。

常见使用方式：

```java
// String：写入和读取
stringRedisTemplate.opsForValue().set("user:1001", "Tom");
String name = stringRedisTemplate.opsForValue().get("user:1001");

// 删除
stringRedisTemplate.delete("user:1001");

// 发布 Pub/Sub 消息
stringRedisTemplate.convertAndSend(
        "cache:invalidate", "link:abc123");
```

`RedisTemplate` 还提供不同数据结构的操作入口：

| Redis 数据结构 | Java 操作入口 | 典型用途 |
|---|---|---|
| String | `opsForValue()` | 缓存、计数器 |
| List | `opsForList()` | 列表、简单队列 |
| Set | `opsForSet()` | 去重、集合运算 |
| ZSet | `opsForZSet()` | 排行榜、按分数排序的数据 |
| Hash | `opsForHash()` | 字段-值映射 |

注意：`StringRedisTemplate` 不是 JSON 序列化模板。如果要存复杂对象，通常先将对象转换为 JSON 字符串，再写入 Redis，读取后再反序列化。

#### 为什么项目手动声明 `StringRedisTemplate`？

Spring Boot 的 Redis 自动配置通常已经能够提供默认的 `StringRedisTemplate`，并通过条件判断避免在应用已经提供同类 Bean 时重复创建。

因此，LinkForge 再次声明：

```java
@Bean
public StringRedisTemplate stringRedisTemplate(
        RedisConnectionFactory factory) {
    return new StringRedisTemplate(factory);
}
```

在当前代码中没有体现自定义序列化器或其他特殊配置，创建方式与常见默认实现基本相同。这段声明可能是为了显式集中管理，也可能只是重复声明；仅凭该片段无法确认作者的真实意图。

如果完整项目没有其他定制需求，通常可以评估是否删除这段 `@Bean`，直接使用 Spring Boot 自动配置的实例。删除前要检查是否有 Bean 名称、Qualifier、序列化或其他依赖约定。

### 5. 第二个 Bean：`RedisMessageListenerContainer`

```java
@Bean
public RedisMessageListenerContainer redisMessageListenerContainer(
        RedisConnectionFactory factory) {

    RedisMessageListenerContainer container =
            new RedisMessageListenerContainer();

    container.setConnectionFactory(factory);
    return container;
}
```

`RedisMessageListenerContainer` 是 Spring Data Redis 的消息监听容器，负责管理 Redis Pub/Sub 的订阅连接、消息接收线程和监听器分发等基础设施工作。

它并不负责业务逻辑本身。真正的业务逻辑通常写在实现 `MessageListener` 的监听器类或被适配的普通 POJO 中。

例如：

```java
@Component
public class CacheInvalidationListener implements MessageListener {

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String body = new String(
                message.getBody(), StandardCharsets.UTF_8);
        // 根据消息内容清理本地缓存
    }
}
```

容器需要知道监听器和频道之间的对应关系，例如：

```java
container.addMessageListener(
        listener,
        new ChannelTopic("cache:invalidate")
);
```

LinkForge 当前展示的 `RedisConfig` 只创建并配置了共享容器，没有在这个方法中添加 Listener。代码注释说明 C2 cache-bus subscribers 会在容器启动前注册到这个共享容器。具体注册逻辑应继续追踪相关 Subscriber、Listener 或注册器代码确认。

### 6. 为什么注释强调启动前注册订阅者？

原注释：

```java
/** Shared listener container; C2 cache-bus subscribers register on it before it starts. */
```

含义是：这是一个共享的消息监听容器，C2 缓存消息总线的订阅者会在容器启动前注册进去。

一般流程是：

1. 创建 `RedisMessageListenerContainer`。
2. 设置 `RedisConnectionFactory`。
3. 将各个 `MessageListener` 与频道或模式绑定。
4. 容器启动并建立订阅。
5. 接收消息并分发到对应监听器。

先注册再启动，可以确保容器启动时就知道需要订阅哪些频道。容器也支持运行期间动态增加或移除监听器，但项目注释明确表达了启动前注册的设计约定。

### 7. 发布者与订阅者怎样配合？

发布者使用 `StringRedisTemplate`：

```java
stringRedisTemplate.convertAndSend(
        "cache:invalidate",
        "link:abc123"
);
```

Redis 收到发布命令后，把消息推送给当时订阅了该频道的连接。订阅者一侧由 ListenerContainer 接收，再调用监听器的 `onMessage()`。

```mermaid
sequenceDiagram
    participant A as LinkForge 实例 A
    participant T as StringRedisTemplate
    participant R as Redis
    participant C as RedisMessageListenerContainer
    participant L as CacheInvalidationListener
    participant B as LinkForge 实例 B

    A->>T: convertAndSend(channel, message)
    T->>R: PUBLISH
    R->>C: 推送订阅消息
    C->>L: onMessage(message, pattern)
    L->>B: 执行本地缓存失效逻辑
```

发布者不需要知道有哪些订阅者；订阅者也不需要知道是哪台应用实例发布消息。双方通过 Redis 频道解耦。

### 8. 为什么两个 Bean 使用同一个 Factory？

`StringRedisTemplate` 和 `RedisMessageListenerContainer` 都使用同一个 `RedisConnectionFactory`，表示它们共享同一套 Redis 连接配置和连接管理基础设施。

但这不表示它们共用同一个 TCP 连接：

- 模板执行普通 Redis 命令。
- 监听容器管理 Pub/Sub 订阅连接。

Redis 订阅是阻塞式等待消息的通信方式，订阅状态下的连接用途受限制，不能把它当成普通命令连接随意复用。ListenerContainer 将订阅连接、线程和消息分发的复杂性封装起来。

### 9. 监听容器的生命周期

`RedisMessageListenerContainer` 支持 Spring 生命周期管理（包括 `SmartLifecycle` 机制）。在正常 Spring 管理方式下，应用启动时会按生命周期规则启动监听容器，关闭时停止并释放资源；业务代码通常不需要自行调用 `start()` / `stop()`。

可用下面的简化模型理解：

```text
Bean 创建
   ↓
设置 RedisConnectionFactory
   ↓
注册订阅者和频道
   ↓
容器进入启动阶段
   ↓
建立订阅连接、开始接收消息
   ↓
应用运行
   ↓
容器停止、释放资源
```

ListenerContainer 还负责消息接收和分发线程的协调。根据负载和部署环境，可以进一步配置 `TaskExecutor` 等执行资源。

### 10. 共享容器的意义

多个监听器可以注册到同一个 `RedisMessageListenerContainer`：

```text
                 Redis
                   ↓
     RedisMessageListenerContainer
           ↙       ↓        ↘
      Listener A Listener B Listener C
```

这样可以集中管理订阅连接、监听器注册、消息分发和资源释放，而不需要每个订阅者分别维护一套监听容器。

### 11. Pub/Sub 的可靠性边界

Redis Pub/Sub 是实时消息广播机制，不是持久化消息队列。它具有 **at-most-once（至多一次）** 的投递语义：订阅者离线或断线期间错过的消息，不会像持久化队列那样自动保存并在恢复后重放。

因此：

- 缓存失效通知可以结合 TTL、缓存版本、重新读取数据等机制兜底。
- 不能丢失的订单事件、Webhook 任务等，不应只依赖 Pub/Sub。
- 需要持久化、消费确认或断线后追赶消息时，应评估 Redis Streams 或专业消息队列。

### 12. RedisConfig 的整体关系

```mermaid
flowchart TD
    A[Spring Boot Redis 自动配置] --> B[RedisConnectionFactory]
    B --> C[RedisConfig]
    C --> D[StringRedisTemplate Bean]
    C --> E[RedisMessageListenerContainer Bean]
    D --> F[缓存读写 / 发布消息 / 执行 Lua]
    E --> G[订阅者注册]
    G --> H[接收 Redis Pub/Sub 消息]
    F --> I[Redis Server]
    I --> H
```

| 组件 | 来源 | 职责 |
|---|---|---|
| `RedisConfig` | LinkForge 自己编写 | 声明 Redis 基础设施 Bean |
| `RedisConnectionFactory` | 通常由 Spring Boot 自动配置 | 提供 Redis 连接 |
| `StringRedisTemplate` | Spring Data Redis | 操作 Redis 数据、发布消息、执行脚本 |
| `RedisMessageListenerContainer` | Spring Data Redis | 管理订阅、接收消息并分发给监听器 |
| `MessageListener` / Subscriber | 通常由应用编写 | 实现收到消息后的业务行为 |

---

## 八、核心概念速查

| 概念 | 一句话理解 |
|---|---|
| Lombok | 编译期参与处理注解、帮助生成代码的工具 |
| `.class` | 编译后的字节码，包含 Lombok 生成的方法 |
| Spring Boot Maven Plugin `excludes` | 从最终可执行 JAR 中排除指定依赖 |
| `Instant` | 时间线上确定的时间点 |
| `LocalDateTime` | 不带时区的本地日期时间 |
| `ZoneId` | 时区规则，例如 `Asia/Shanghai` |
| MySQL `TIMESTAMP` | 写入/读取会结合 session 时区转换 |
| MySQL `DATETIME` | 存年月日时分秒，本身不做时区转换 |
| `Environment` | Spring 统一管理配置和 Profile 的环境对象 |
| `ApplicationContext` | Spring IoC 容器和应用上下文 |
| `@ComponentScan` | 扫描 Spring 普通组件 |
| `@EnableAutoConfiguration` | 按条件加载 Spring Boot 自动配置 |
| `@MapperScan` | 扫描 MyBatis Mapper 接口并注册代理相关 Bean |
| `BeanDefinition` | Bean 的创建元数据/说明书 |
| `BeanFactoryPostProcessor` | 修改 Bean 定义元数据 |
| `BeanPostProcessor` | 在 Bean 初始化前后处理 Bean 实例 |
| `refresh()` | 刷新 Spring 容器的核心生命周期入口 |
| `ApplicationRunner` | 容器启动后的自定义执行接口 |
| `ApplicationReadyEvent` | Spring Boot 应用已经就绪的事件 |
| `@Component` | 通过组件扫描或导入注册被标注的类 |
| `@Bean` | 将工厂方法返回的对象注册为 Bean |
| 工厂方法 | 封装对象创建过程的方法；`@Bean` 方法是常见形式 |
| 自动配置 | Spring Boot 按 classpath、Bean 和属性条件导入配置 |
| `@ConditionalOnMissingBean` | 没有用户自定义 Bean 时才采用默认配置 |
| `StringRedisTemplate` | 面向字符串 Key/Value 的 Redis 操作模板 |
| `RedisConnectionFactory` | Spring Data Redis 的连接工厂抽象 |
| `RedisMessageListenerContainer` | 管理 Redis Pub/Sub 订阅与消息分发 |
| Pub/Sub | 实时发布订阅；消息不持久化，离线期间可能丢失 |
| Lombok `@RequiredArgsConstructor` | 为必要字段生成构造器，常用于构造器注入 |
| Lombok `@Builder` | 生成 Builder 风格的对象创建 API |
| Lombok `@Slf4j` | 生成 SLF4J 日志字段 |

## 参考资料与版本提醒

- [Project Lombok：功能索引](https://projectlombok.org/features/)
- [Project Lombok：实验性功能](https://projectlombok.org/features/experimental/)
- [Spring Boot：开发自动配置](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)
- [Spring Data Redis：Pub/Sub](https://docs.spring.io/spring-data/redis/reference/redis/pubsub.html)
- [Spring Data Redis：接收消息与 Listener Container](https://docs.spring.io/spring-data/redis/reference/redis/pubsub-receiving.html)

> [!note] 版本提醒
> Lombok、Spring Boot 和 Spring Data Redis 的功能及配置细节会随版本变化。尤其是 Lombok 实验性注解、Spring Boot 自动配置条件和 Redis 客户端行为，应以项目实际依赖版本及对应官方文档为准。

## 九、建议形成的 mental model

### 1. 构建与运行

```text
Java 源码 + Lombok 注解
        ↓ 编译期处理
包含生成方法的 .class
        ↓ Spring Boot 重新打包
可执行 JAR（排除 Lombok 工具库）
        ↓ JVM 运行
执行已经编译好的字节码
```

### 2. 时间处理

```text
Instant：表示确定的时间点
        ↓ 按指定时区转换
ZonedDateTime：用于本地展示
        ↓ 按明确的 JDBC / 数据库约定读写
MySQL
```

### 3. Spring Boot 启动

```text
main()
  ↓
SpringApplication.run()
  ↓
Environment + ApplicationContext
  ↓
解析配置、扫描组件、自动配置、Mapper 扫描
  ↓
BeanDefinition 注册与后处理
  ↓
Bean 创建、依赖注入、初始化和必要的代理增强
  ↓
内嵌 Web Server 启动
  ↓
Runner 执行、ApplicationReadyEvent
  ↓
应用处理 HTTP 请求
```

> [!tip] 学习建议
> 阅读 Spring 源码时，可以从 `SpringApplication.run()` 和 `AbstractApplicationContext.refresh()` 两个入口开始；理解 Bean 生命周期时，重点区分 `BeanDefinition`、`BeanFactoryPostProcessor` 和 `BeanPostProcessor`。回到 LinkForge 项目，则可以从 `LinkForgeApplication` 出发，分别追踪 Controller、Service、Mapper 的注册和注入过程。
