# LinkForge 安全体系：章节知识地图

> 本笔记围绕 LinkForge 的安全请求链路展开。重点先理解每个设计的目的、所在层次和请求经过的路径，再按需深入具体实现。
>
> 章节编号沿用项目材料：包含 5.1、5.2、5.3、5.5、5.6；本笔记不补写未提供的 5.4。

## 目录

- [整体知识地图](#整体知识地图)
- [5.1 过滤器链装配](#51-过滤器链装配)
- [5.2 JWT 认证与数据库复核](#52-jwt-认证与数据库复核)
- [5.3 Filter 异常处理](#53-filter-异常处理)
- [补充：Spring Web 请求处理的层次](#补充spring-web-请求处理的层次)
  - [Filter、Interceptor 与 Advice](#一filterinterceptor-与-advice)
  - [DispatcherServlet 的角色](#二dispatcherservlet-的角色)
  - [SecurityFilterChain 与容器 Filter](#三securityfilterchain-与容器-filter)
  - [OncePerRequestFilter](#四onceperrequestfilter-解决什么)
  - [把请求链路串起来](#五把请求链路串起来)
- [5.5 Profile 与 Multipart](#55-profile-与-multipart)
- [5.6 HTML 安全：响应头、CSP 与 Cookie](#56-html-安全响应头csp-与-cookie)
- [整章总结：从请求入口到浏览器](#整章总结从请求入口到浏览器)

---

## 整体知识地图

| 章节 | 关注点 | 要回答的问题 |
|---|---|---|
| 5.1 过滤器链装配 | Filter 顺序与授权规则 | 不同认证 Filter 如何排列？不同身份能访问什么？ |
| 5.2 JWT 认证 | 身份验证与数据库复核 | 如何验证普通用户身份，并及时感知账号状态变化？ |
| 5.3 Filter 异常处理 | Servlet 层错误响应 | 为什么 Filter 认证失败不能指望 `@RestControllerAdvice`？ |
| 补充：请求处理层次 | Servlet、Security、MVC 的边界 | 请求如何从 Tomcat 进入 Controller？各组件处于哪一层？ |
| 5.5 Profile 与 Multipart | 环境隔离与上传限制 | 为什么开发环境和生产环境采用不同暴露策略？文件上传如何做纵深防御？ |
| 5.6 HTML 安全 | 浏览器端安全边界 | 如何保护门禁页面、跳转过程和解锁凭证？ |

可以先把整个安全体系概括成一条主线：

```text
HTTP 请求
   │
   ▼
Servlet 容器 / Filter
   │
   ▼
Spring Security 内部过滤器链
   │
   ├─ 识别凭证
   ├─ 建立身份
   └─ 执行授权
   │
   ▼
DispatcherServlet / Spring MVC
   │
   ├─ 找到 Controller
   ├─ 参数绑定与校验
   ├─ 调用 Controller / Service
   └─ 处理返回值与 MVC 异常
   │
   ▼
HTTP 响应
   │
   ▼
浏览器
```

## 5.1 过滤器链装配

### 1. 先看整体配置意图

安全配置中的一部分：

```java
http.csrf(AbstractHttpConfigurer::disable)
    .cors(Customizer.withDefaults())
    .sessionManagement(sm ->
        sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .authorizeHttpRequests(auth -> {
        auth.requestMatchers("/actuator/health", "/api/health").permitAll()
            .requestMatchers("/api/auth/**").permitAll()
            .requestMatchers(HttpMethod.GET, "/r/**").permitAll()
            .requestMatchers(HttpMethod.HEAD, "/r/**").permitAll()
            .requestMatchers(HttpMethod.POST, "/r/*/unlock").permitAll();
    });
```

这段配置不是单纯地“放行几个 URL”，而是在声明整个系统的安全模型：

- `csrf.disable()`：关闭 Spring Security 的 CSRF 防护。项目采用无状态凭证方式时，通常不依赖传统 Session 登录态；但是否可以关闭 CSRF，仍取决于认证凭证是否会被浏览器自动携带，以及具体接口设计，不能机械套用。
- `cors()`：启用跨域配置机制，具体允许哪些来源、方法和请求头由 CORS 配置决定。
- `STATELESS`：Spring Security 不使用 `HttpSession` 持久化 SecurityContext。每个请求应自行携带认证凭证。
- `permitAll()`：允许请求通过授权判断，但不等于跳过此前所有 Filter。认证 Filter 仍可能读取请求中的凭证并建立身份。

### 2. 为什么这些路径允许匿名访问？

| 路径 | 方法 | 放行原因 |
|---|---|---|
| `/actuator/health`、`/api/health` | 按配置匹配 | 健康检查通常需要被监控系统访问 |
| `/api/auth/**` | 按配置匹配 | 登录、注册等认证入口本身不能要求已有登录身份 |
| `/r/**` | `GET`、`HEAD` | 普通短链跳转需要允许匿名访问 |
| `/r/*/unlock` | `POST` | 用户需要先提交短链密码，才能完成解锁 |

需要区分两件事：

- **授权放行**：`permitAll()` 表示授权层允许匿名访问。
- **认证 Filter 是否运行**：由 Filter 自己的跳过规则和逻辑决定。放行 URL 不会自动使此前的认证 Filter 全部停止运行。

例如，短链解锁接口允许匿名访问，但解锁密码的尝试频率仍要在业务层限制。项目由 `ShortLinkService.unlock` 执行两级限流，而不是把所有解锁暴力破解逻辑都塞进 JWT Filter。

### 3. 自定义 Filter 的相对顺序

项目通过下面的配置安排自定义 Filter：

```java
.addFilterBefore(jwtAuthFilter,
    UsernamePasswordAuthenticationFilter.class)
.addFilterBefore(metricsScrapeTokenFilter,
    JwtAuthFilter.class)
.addFilterAfter(apiKeyAuthFilter,
    JwtAuthFilter.class)
.addFilterAfter(qrShareAuthFilter,
    ApiKeyAuthFilter.class);
```

根据这些相对约束，四个自定义 Filter 的顺序是：

```text
MetricsScrapeTokenFilter
          ↓
     JwtAuthFilter
          ↓
    ApiKeyAuthFilter
          ↓
   QrShareAuthFilter
```

这些顺序不是随意安排的：

- `MetricsScrapeTokenFilter` 在 JWT 前：Prometheus 抓取使用独立的 scrape token，不是 JWT。先让 JWT Filter 把它当作普通 JWT 解析，可能导致无谓的 401。
- `ApiKeyAuthFilter` 在 JWT 后：项目需要识别 JWT 与 API Key 同时出现的冲突；当两种凭证同时提供时，返回 400，避免身份来源含糊。
- `QrShareAuthFilter` 在 API Key 后：按项目定义的认证处理顺序识别二维码分享凭证。

这里的 `addFilterBefore` / `addFilterAfter` 指的是 **Spring Security 内部过滤器链** 中的相对位置，不是直接指定 Tomcat 外层 Filter 的排序。

### 4. 授权规则的顺序

项目的授权矩阵可以概括为：

| 资源 | 允许的身份或规则 |
|---|---|
| 健康检查、认证入口、匿名短链访问与解锁 | 按前述 `permitAll()` 规则 |
| `qr.png` 相关路径 | 根据分享访问场景区分角色 |
| `/api/links/**` | `USER` 或 `API_KEY` |
| `/api/keys/**` | 仅 `USER` |
| `/api/webhooks/**` | 仅 `USER` |
| `/actuator/prometheus` | 仅 `METRICS` |
| 其他请求 | `USER` 兜底 |

Spring Security 的请求匹配规则通常按配置顺序匹配，因此更具体的规则应放在更宽泛的规则前面。例如：

```java
.requestMatchers("/actuator/prometheus").hasRole("METRICS")
.requestMatchers("/actuator/**").denyAll()
```

若把宽泛的 `/actuator/**` 放在前面，后面的 Prometheus 特例就可能永远匹配不到。

### 5. 本节的工程思想

**认证 Filter 负责识别请求携带的凭证，授权配置负责决定某种身份能访问哪些资源。**

两者职责不同：

- 认证：你是谁？
- 授权：你能做什么？

Filter 顺序影响身份建立过程；请求匹配规则顺序影响最终授权结果。安全配置不仅是路径白名单，更是系统的身份与资源访问模型。

## 5.2 JWT 认证与数据库复核

### 1. JWT Filter 不只是验签器

JWT 通常包含经过签名保护的 Claims，例如用户标识、签发时间和过期时间。验签成功意味着 Token 的签名有效、内容符合验证规则，但不代表用户当前仍然有权访问系统。

LinkForge 的 `JwtAuthFilter` 因此采用了两段式判断：

1. 验证 JWT 本身是否合法。
2. 根据 JWT 中的用户标识回查数据库，确认账号当前仍有效。

这是一种以每请求数据库校验成本，换取账号状态和 Token 撤销更及时生效的设计。

### 2. `shouldNotFilter()`：哪些请求不走 JWT 认证？

项目会跳过部分特殊入口：

- `/actuator/prometheus`：使用独立的 Metrics scrape token，不应让 JWT Filter 把它当作普通用户 Token。
- `/api/auth/refresh`：使用 refresh token 完成续期，不应被过期 access token 提前拦截。
- `/api/auth/logout`、`/api/auth/accept-invitation`：使用各自专用的凭证语义，避免过期 access token 阻断这些入口。

注意，跳过 JWT Filter 不等于这些接口完全没有安全校验。它们需要在自己的处理路径中验证对应的 refresh token、邀请 token 或其他凭证。

而 `logout-all`、`change-password` 等仍需要 JWT 身份，因此不应随意加入跳过列表。

### 3. 正常 JWT 认证链路

```text
请求到达 JwtAuthFilter
        │
        ▼
读取 Authorization: Bearer <token>
        │
        ▼
jwtService.parse(token)
        │
        ├─ 验签 / 格式 / 过期检查失败
        │       └─ 返回 401：invalid token
        │
        ▼
从 subject 取得 userId
        │
        ▼
根据 userId 查询数据库用户
        │
        ├─ 用户不存在
        ├─ 账号已禁用
        └─ token_version 不匹配
                │
                └─ 不建立用户身份，继续过滤链
        │
        ▼
检查 must_change_password
        │
        ├─ 需要改密，且当前路径不在豁免列表
        │       └─ 返回 403：PASSWORD_CHANGE_REQUIRED
        │
        ▼
从数据库用户记录构建 AuthUser
        │
        ▼
写入 UserContext
        │
        ▼
写入 Spring SecurityContext
        │
        ▼
继续 Filter 链
```

### 4. 为什么验签之后还要查数据库？

假设用户 A 登录后获得一个尚未过期的 JWT。随后管理员禁用了用户 A 的账号。

如果服务端只做 JWT 本地验签，那么在 Token 自然过期之前，它仍可能被接受。数据库复核可以在下一次请求时发现：

- 用户记录已不存在；
- 用户状态不再有效；
- 用户的 `token_version` 已经变化。

`token_version` 是一种简单的 Token 失效机制：签发 Token 时记录一个版本号，服务端验证时将 Token 中的版本号与数据库当前版本比较。用户登出全部设备、密码变更或其他需要撤销旧 Token 的操作，可以更新版本号，使旧 Token 失效。

### 5. 为什么身份字段以数据库为准？

JWT Claims 是签发时写入的信息，可能已经过时。项目从数据库记录构建 `AuthUser`，意味着当前账号状态、角色等权威身份信息以服务端存储为准，而不是无条件信任 Token 中的历史字段。

可以这样理解：

- JWT 证明请求者持有一个由服务端签发的有效凭证。
- 数据库复核证明这个凭证对应的账号在当前时刻仍然有效。
- `SecurityContext` 和 `UserContext` 则让后续业务代码能够访问已经确认的身份。

### 6. 几种失败情况要区分

| 情况 | 项目处理思路 | 含义 |
|---|---|---|
| JWT 格式错误、签名错误、过期 | 401 | 凭证无效 |
| 用户不存在、账号禁用、版本不匹配 | 不建立身份，继续过滤链 | 后续受保护资源无法通过认证/授权 |
| 必须改密但访问非豁免路径 | 403 | 身份已识别，但当前操作被限制 |
| 数据库不可用 | 503 | 服务端认证依赖故障，不应伪装成用户凭证错误 |

特别注意：数据库查询失败和 Token 无效不是一回事。如果把数据库故障统一当作 401，会让客户端误以为需要重新登录，掩盖服务端故障。

项目捕获 `DataAccessException` / `PersistenceException` 等存储层异常，并直接返回稳定的 503 响应。

### 7. 为什么 `finally` 中要清理上下文？

项目使用了 `UserContext`（基于 `ThreadLocal`）和 Spring Security 的 `SecurityContextHolder`。

Tomcat 会复用工作线程处理多个 HTTP 请求。如果某次请求设置了 ThreadLocal，却没有清理，后续请求恰好复用同一个线程，就有可能读到上一次请求遗留的身份数据。

所以 Filter 在 `finally` 中执行：

```java
finally {
    UserContext.clear();
    SecurityContextHolder.clearContext();
}
```

`finally` 在正常结束、异常退出和提前返回等控制流下都会执行，是清理请求级上下文的合适位置。

### 8. 本节的工程思想

**JWT 负责证明凭证来源和完整性，数据库负责提供账号当前状态，SecurityContext 负责在本次请求处理中传播已经确认的身份。**

这种做法不是“完全无状态”：它没有依赖传统 HTTP Session，但每次请求仍会查询数据库以实现及时撤销。这是用运行成本换取安全控制能力的工程权衡。

## 5.3 Filter 异常处理

### 1. 为什么 Filter 不直接依赖 `@RestControllerAdvice`？

关键不在于异常发生时 Controller 是否已经执行，而在于异常发生在哪一层。

简化请求顺序：

```text
Servlet Filter
      │
      ▼
DispatcherServlet
      │
      ▼
Controller
      │
      ▼
Service
```

`@RestControllerAdvice` 属于 Spring MVC 的异常处理机制，由 DispatcherServlet 协调的 `HandlerExceptionResolver` 链调用。

Filter 在 DispatcherServlet 之前执行。**如果异常发生在 Spring Security Filter 中，它通常不会自动进入 MVC 的 `@RestControllerAdvice`。**

容器仍可能执行 Servlet 错误处理，Spring Boot 也可能通过 `/error` 进行兜底，但这条路径不等价于 MVC Advice，响应格式也不能保证与项目的统一 JSON 格式一致。

所以，Filter 中的认证失败、配额耗尽和认证存储故障，需要在 Filter 层明确处理，或显式委托给合适的 Spring Security 异常处理机制。

### 2. ApiKeyAuthFilter 的处理策略

项目注释定义了几种重要情况：

| 情况 | HTTP 状态 | 含义 |
|---|---:|---|
| JWT 与 API Key 同时出现 | 400 | 凭证组合有歧义 |
| API Key 无效或已撤销 | 401 | 认证凭证无效 |
| API Key 配额耗尽 | 429 | 凭证有效，但请求超过配额 |
| 认证所需存储不可用 | 503 | 服务端依赖发生故障 |

其中无效与已撤销 Key 对外使用一致文案，可以减少对外暴露内部状态；Metrics 可以在内部区分具体失败原因。

典型代码：

```java
ApiKey key = apiKeyService.authenticate(apiKey);

if (key == null) {
    meterRegistry.counter(
        "linkforge.apikey.auth",
        "result",
        "invalid"
    ).increment();

    writeJson(
        response,
        401,
        "{\"code\":401,\"message\":\"invalid api key\",\"data\":null}"
    );
    return;
}
```

这段代码依次做了三件事：

1. **记录指标**：把本次认证失败计入 Metrics，便于监控趋势。
2. **直接写 HTTP 响应**：设置状态码、Content-Type 和 JSON body。
3. **终止当前过滤链**：`return` 后不再调用 `filterChain.doFilter()`，后续 Filter 和 Controller 不会继续执行。

### 3. 为什么 429 要返回 `Retry-After`？

当 API Key 配额耗尽时，返回 429（Too Many Requests）表示请求触发了限流策略。

`Retry-After` 响应头向客户端提供一个重试时间依据。客户端可以等待指定时间后再尝试，而不是立即连续重试，加剧服务端压力。

### 4. 为什么要共享 503 响应体常量？

项目中 JWT Filter 与 API Key Filter 都可能遇到认证存储不可用。

如果两个 Filter 分别手写 JSON，时间久了可能出现字段、文案或格式不一致。项目把 `STORE_UNAVAILABLE_BODY` 定义为共享常量，减少重复和漂移。

但这并不意味着它自动与 `ApiResponse` 保持同步：共享常量仍然是一份需要维护的响应定义。若统一响应结构发生变化，Filter 层的响应体也需要同步更新。

### 5. 401、403、429、503 的语义差异

| 状态码 | 核心语义 | 例子 |
|---|---|---|
| 400 | 请求本身有问题 | 同时提交 JWT 和 API Key，身份来源冲突 |
| 401 | 未能通过认证 | Token 或 API Key 无效 |
| 403 | 已识别身份，但当前操作不允许 | 用户必须先修改密码 |
| 429 | 请求频率或配额超限 | API Key 达到配额上限 |
| 503 | 服务端暂时无法完成请求 | 认证依赖数据库不可用 |

### 6. 本节的工程思想

**统一异常处理不是全局无条件生效的。异常处理能力受组件所处层次约束。**

Filter 层要明确管理自己的失败响应；MVC 层可以利用 `@RestControllerAdvice` 统一处理 Controller、Service 等 MVC 请求流程中的异常。两层应尽量保持响应结构和错误语义一致，但不能误以为它们共享同一条异常处理链。

## 补充：Spring Web 请求处理的层次

本节是对 5.1～5.3 的框架原理补充。它有助于理解 Filter 为什么在 MVC 之前、SecurityFilterChain 为什么有自己的内部顺序，以及 Advice 为什么接不到普通 Filter 中抛出的异常。

### 一、Filter、Interceptor 与 Advice

三者经常被放在一起比较，因为它们都能对 Web 请求处理施加横切影响。但它们并不是同一种机制。

#### 1. Filter：Servlet 层的请求与响应处理

Filter 来自 Java Servlet 规范，运行在 DispatcherServlet 之前。它能够包装或修改 Servlet Request / Response，也可以决定是否继续执行后面的过滤器和 Servlet。

```java
public void doFilter(
        ServletRequest request,
        ServletResponse response,
        FilterChain chain) {

    // 前置处理
    chain.doFilter(request, response);
    // 后置处理
}
```

`chain.doFilter()` 表示继续执行后面的 Filter 或目标 Servlet。如果不调用它，而是直接写响应并返回，后续链路就会被终止。

适合放在 Filter 的逻辑通常与具体 Controller 无关：

- 认证、跨域、安全响应头；
- 请求级别日志、通用请求包装；
- 在进入 MVC 前即可决定拒绝的请求。

#### 2. Interceptor：Spring MVC 内部围绕 Handler 执行

Spring MVC 的 `HandlerInterceptor` 位于 DispatcherServlet 管理的 MVC 流程中。此时请求已经由 `HandlerMapping` 找到了对应 Handler，因此 Interceptor 可以知道本次请求将调用哪个 Controller 方法。

| 方法 | 时机 | 典型用途 |
|---|---|---|
| `preHandle()` | Handler 执行前 | 检查请求；返回 `false` 可阻止 Handler 执行 |
| `postHandle()` | Handler 执行后、视图渲染前 | 对 ModelAndView 做后置处理 |
| `afterCompletion()` | MVC 请求完成后 | 清理资源、记录处理结果 |

Interceptor 可以读取 Handler 上的注解等元数据，因此适合 Controller 级别的审计、特定方法拦截等逻辑。

注意：对于 `@RestController`，响应体通常由返回值处理器和 `HttpMessageConverter` 写出。`postHandle()` 不意味着可以任意修改已经写出的 JSON 响应体。需要加工响应体时，应考虑 `ResponseBodyAdvice` 等专门扩展点。

#### 3. Advice：MVC 的全局增强与异常处理机制

项目中的典型用法是：

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BizException.class)
    public ApiResponse<?> handleBizException(BizException ex) {
        return ApiResponse.fail(ex.getCode(), ex.getMessage());
    }
}
```

Service 抛出 `BizException` 后，如果异常沿 MVC 调用链传播到 DispatcherServlet，MVC 异常解析器就可以寻找适用的 `@ExceptionHandler`，包括 `@RestControllerAdvice` 中定义的方法。

```text
Controller
    │
    ▼
Service
    │
    ▼
抛出 BizException
    │
    ▼
DispatcherServlet 的异常解析机制
    │
    ▼
GlobalExceptionHandler
    │
    ▼
统一 JSON 响应
```

`@RestControllerAdvice` 不只是异常处理，它还可以统一提供模型属性、数据绑定等 Controller 增强能力；其 `@ResponseBody` 语义使处理方法的返回值写入响应体。

不要把 Advice 理解成一层常规的前置／后置拦截器。它主要参与 MVC 的异常处理和全局增强。

#### 4. 三者对比

| 维度 | Filter | Interceptor | Advice |
|---|---|---|---|
| 所属层次 | Servlet 规范层 | Spring MVC | Spring MVC |
| 位置 | DispatcherServlet 之前 | DispatcherServlet 内部的 Handler 执行流程 | MVC 异常解析或其他增强阶段 |
| 能否知道具体 Handler | 通常不能 | 可以 | 异常处理时可关联 Controller |
| 能否阻止 Handler 执行 | 可以，不调用后续链 | 可以，`preHandle()` 返回 `false` | 不负责常规请求拦截 |
| 常见用途 | 认证、CORS、安全头 | Controller 级审计、方法拦截 | 全局异常转换、响应体增强 |
| LinkForge 例子 | `JwtAuthFilter` | 项目暂无对应使用 | `GlobalExceptionHandler` |

选型经验：

- 与 MVC 无关、希望请求进入 MVC 前就处理的逻辑，考虑 Filter。
- 需要知道当前匹配的 Controller 方法的逻辑，考虑 Interceptor。
- 需要统一翻译 MVC 异常或增强 Controller 响应的逻辑，考虑 Advice。

### 二、DispatcherServlet 的角色

#### 1. 它是什么？

`DispatcherServlet` 是 Spring MVC 的核心 Servlet，也是典型的 **Front Controller（前端控制器）**。

可以把它理解成 Spring MVC 的统一调度中心：请求进入 MVC 后，由它协调后续组件，而不是让每个 Controller 各自成为 Servlet 入口。

Spring Boot 常见配置中，DispatcherServlet 映射到 `/`。它并不意味着项目中的所有请求最终都会执行 Controller：静态资源、错误处理等也可能由 MVC 的其他 Handler 处理。

#### 2. 它负责协调哪些事情？

以创建短链为例：

```http
POST /api/links
Content-Type: application/json
Authorization: Bearer <token>

{
  "url": "https://example.com"
}
```

大致处理过程：

```text
DispatcherServlet
      │
      ▼
HandlerMapping
根据 URL、HTTP 方法等寻找 Handler
      │
      ▼
HandlerExecutionChain
包含 Handler 与匹配的 Interceptor
      │
      ▼
Interceptor.preHandle()
      │
      ▼
HandlerAdapter
调用匹配的 Controller 方法
      │
      ├─ 参数解析与绑定
      ├─ @RequestBody JSON 转 DTO
      ├─ @PathVariable / @RequestParam 解析
      ├─ @Valid 参数校验
      └─ Controller 调用 Service
      │
      ▼
返回值处理器
      │
      ▼
HttpMessageConverter
例如将 Java 对象序列化为 JSON
      │
      ▼
响应返回
```

如果处理过程中发生 MVC 能够接管的异常，DispatcherServlet 还会协调 `HandlerExceptionResolver` 链处理它。

#### 3. 几个核心组件

| 组件 | 职责 |
|---|---|
| `HandlerMapping` | 根据请求找到匹配的 Handler |
| `HandlerExecutionChain` | 组织 Handler 及对应的 Interceptor |
| `HandlerAdapter` | 适配并调用 Handler |
| 参数解析器 | 解析路径变量、请求参数、请求体等 |
| `HttpMessageConverter` | 在 HTTP 内容与 Java 对象之间转换 |
| `HandlerExceptionResolver` | 解析 MVC 处理流程中的异常 |
| `ViewResolver` | 在使用视图渲染时解析视图 |

因此，之前学过的 `@RequestBody`、`@PathVariable`、`@RequestParam`、`@Valid`、`@ExceptionHandler` 和 `@ResponseBody`，都与 DispatcherServlet 所协调的 MVC 流程密切相关。

#### 4. 静态资源也可能由 MVC 处理

Spring Boot 默认会把 classpath 下的静态资源目录（例如 `static/`）映射为可访问资源。请求找不到 Controller Handler 时，静态资源处理器 `ResourceHttpRequestHandler` 可能负责提供文件。

项目在生产环境使用：

```yaml
spring:
  web:
    resources:
      add-mappings: false
```

关闭 Spring Boot 默认的静态资源映射。这里关闭的是静态资源 Handler 的自动映射，不是关闭 DispatcherServlet 本身。

因此，之前 5.5 中的：

- `add-mappings: false`：静态资源层面不再自动映射；
- Security `denyAll()`：安全过滤器链明确拒绝对应 URL；

属于不同层次的控制，并不是重复配置。

### 三、SecurityFilterChain 与容器 Filter

#### 1. Spring Security 建立在 Servlet Filter 机制上

Spring Security 并不是绕过 Servlet 容器另起一套请求机制。它把自己的安全处理组织成内部过滤器链，再通过一个容器级 Filter 接入 Servlet 请求流程。

常见结构：

```text
Tomcat / Servlet 容器
        │
        ▼
DelegatingFilterProxy
        │
        ▼
FilterChainProxy
        │
        ▼
SecurityFilterChain
        │
        ▼
Spring Security 内部 Filter
        │
        ▼
DispatcherServlet
```

几个名称要分清：

| 名称 | 含义 |
|---|---|
| `DelegatingFilterProxy` | 注册在 Servlet 容器中的代理 Filter，将调用委托给 Spring Bean |
| `FilterChainProxy` | Spring Security 管理内部安全过滤器链的核心代理组件 |
| `SecurityFilterChain` | 一条具体的安全过滤器链，包含匹配规则和要执行的安全 Filter |

`springSecurityFilterChain` 是 Spring Security 常见的 Bean 名称。Servlet 容器侧通常通过 `DelegatingFilterProxy` 找到对应 Bean，实际由 `FilterChainProxy` 负责协调内部链路。

#### 2. FilterChainProxy 如何选择链？

如果应用配置了多条 `SecurityFilterChain`，`FilterChainProxy` 会根据请求匹配链。通常执行第一条匹配的链，而不是把所有 `SecurityFilterChain` 依次执行。

每条安全链内部又包含多个 Filter，负责安全上下文、认证、异常处理、授权等职责。

#### 3. `addFilterBefore` / `addFilterAfter` 的锚点在哪里？

例如 LinkForge：

```java
.addFilterBefore(jwtAuthFilter,
    UsernamePasswordAuthenticationFilter.class)
.addFilterBefore(metricsScrapeTokenFilter,
    JwtAuthFilter.class)
.addFilterAfter(apiKeyAuthFilter,
    JwtAuthFilter.class)
.addFilterAfter(qrShareAuthFilter,
    ApiKeyAuthFilter.class);
```

`UsernamePasswordAuthenticationFilter` 是 Spring Security 内部过滤器链中的一个节点。

因此 `addFilterBefore` 的含义是：

> 在 Spring Security 自己管理的内部过滤器链中，把自定义 Filter 放到指定安全 Filter 之前。

它不是在告诉 Tomcat，把自定义 Filter 插入外层容器 Filter 列表中的某个位置。

LinkForge 的四个自定义 Filter 通过 Spring Security 统一管理，可以明确安排认证处理顺序，并在认证 Filter 建立身份后交给后续授权规则判断。

### 四、OncePerRequestFilter 解决什么？

#### 1. 为什么同一个请求可能再次进入 Filter？

一个 HTTP 请求可能经历多个 Servlet 分发阶段。例如，Servlet 内部转发（`FORWARD`）可能让同一请求再次经过某些 Filter，前提是这些 Filter 映射到了相应分发类型。

如果认证逻辑不区分这种情况，就可能重复解析 JWT、重复查询数据库、重复设置上下文。

注意区分：

- HTTP 请求：客户端发起的一次请求。
- Servlet Dispatch：容器对这次请求进行的一次分发处理。

#### 2. OncePerRequestFilter 如何工作？

LinkForge 的安全 Filter 继承 `OncePerRequestFilter`，而不是每个 Filter 都直接实现通用 `Filter` 接口。

这个基类通过 HttpServletRequest 上的属性标记当前 Filter 是否已经处理过请求。概念上类似：

```java
if (request.getAttribute("alreadyFiltered") != null) {
    filterChain.doFilter(request, response);
    return;
}

request.setAttribute("alreadyFiltered", true);
try {
    doFilterInternal(request, response, filterChain);
} finally {
    request.removeAttribute("alreadyFiltered");
}
```

以上只是帮助理解的伪代码，并非框架源码。真实实现还会处理 Filter 名称、异步分发和错误分发等情况。

核心思路：

1. 检查当前请求是否已经由这个 Filter 处理。
2. 如果已处理，则跳过本次重复的内部逻辑。
3. 如果未处理，则设置标记并执行 `doFilterInternal()`。
4. 根据基类的分发策略管理标记和后续分发。

#### 3. 它不代表整个 HTTP 生命周期绝对只执行一次

`OncePerRequestFilter` 的准确含义不是“无论经过多少线程和分发，都绝对只执行一次”。

它基于请求属性标记，并对不同 DispatcherType 提供默认策略。常见分发类型：

| 分发类型 | 含义 | 默认策略概念 |
|---|---|---|
| `REQUEST` | 客户端发起的常规请求 | 正常执行 |
| `FORWARD` | Servlet 内部转发 | 已处理标记可避免重复执行 |
| `ASYNC` | 异步分发，可能涉及其他线程 | 默认跳过后续异步分发 |
| `ERROR` | 容器错误分发 | 默认跳过错误分发 |

异步和错误分发行为可以通过覆写 `shouldNotFilterAsyncDispatch()`、`shouldNotFilterErrorDispatch()` 调整。

所以更准确的理解是：

**`OncePerRequestFilter` 提供基于请求属性与分发类型策略的防重复机制，具体覆盖范围由框架默认行为和子类配置共同决定。**

#### 4. 为什么适合 LinkForge？

JWT、API Key、二维码分享和 Metrics 认证都属于请求级认证逻辑。重复执行可能带来额外数据库访问、指标重复计数或上下文管理复杂度。

使用 `OncePerRequestFilter` 可以复用成熟的防重复处理机制，避免每个安全 Filter 手写一份。

### 五、把请求链路串起来

假设客户端请求创建短链：

```http
POST /api/links
Authorization: Bearer <token>
Content-Type: application/json
```

简化链路：

```text
浏览器 / API 客户端
        │
        ▼
Tomcat 收到 HTTP 请求
        │
        ▼
Servlet 容器 Filter 链
        │
        ▼
DelegatingFilterProxy
        │
        ▼
FilterChainProxy
        │
        ▼
选择 SecurityFilterChain
        │
        ▼
MetricsScrapeTokenFilter
        │
        ▼
JwtAuthFilter：验证 JWT、回查用户
        │
        ▼
ApiKeyAuthFilter：处理 API Key 逻辑
        │
        ▼
QrShareAuthFilter：处理分享凭证逻辑
        │
        ▼
Spring Security 授权判断
        │
        ▼
DispatcherServlet
        │
        ▼
HandlerMapping 找到 ShortLinkController
        │
        ▼
Interceptor.preHandle（若配置）
        │
        ▼
参数绑定、校验、调用 Controller
        │
        ▼
ShortLinkService
        │
        ▼
返回值处理与 JSON 序列化
        │
        ▼
Interceptor 后置处理（若配置）
        │
        ▼
Filter 链完成
        │
        ▼
返回 HTTP 响应
```

异常发生的位置会改变处理路径：

- 如果 JWT 在安全 Filter 阶段失败，Filter 可以直接返回 401，不进入 DispatcherServlet。
- 如果 Service 抛出 `BizException`，异常沿 MVC 链传播到 DispatcherServlet，可由 `GlobalExceptionHandler` 转换成统一 JSON。
- 如果容器或 Servlet 分发发生错误，还可能进入 Servlet 错误处理机制；这与 MVC Advice 不是同一条路径。

## 5.5 Profile 与 Multipart

本节包含两个主题：**生产环境减少不必要的 HTTP 暴露面**，以及**文件上传入口的资源保护**。

### 1. 静态控制台：开发与生产环境采用不同策略

项目的静态控制台位于：

```text
src/main/resources/static/index.html
```

它是一个单文件控制台，包含改密、接受邀请、模态口令框、恢复会话、登出全部设备等交互。

Spring Boot 开发环境默认会把 `static/` 下资源映射到 Web 路径，因此开发时可以直接访问控制台。

生产配置中：

```yaml
spring:
  web:
    resources:
      add-mappings: false
```

它关闭 Spring Boot 默认的静态资源自动映射。

但项目还在 SecurityConfig 中显式拒绝控制台路径：

```java
// prod: deny docs and the static console at the filter chain
auth.requestMatchers(docsPaths).denyAll()
    .requestMatchers(consolePaths).denyAll();
```

其中：

```text
consolePaths = {
    "/",
    "/index.html",
    "/favicon.ico"
}
```

这两个控制分别处于不同层次：

| 配置 | 控制层 | 目的 |
|---|---|---|
| `spring.web.resources.add-mappings: false` | Spring Boot 静态资源映射层 | 关闭默认静态资源 Handler 映射 |
| `requestMatchers(consolePaths).denyAll()` | Spring Security 授权层 | 明确拒绝访问控制台路径 |

项目注释指出，只关闭资源映射时，访问 `/` 可能进入错误处理路径并表现为 500；在安全层明确拒绝可让访问行为更确定。应以项目实际运行验证结果为准，不要把所有 Spring Boot 应用都概括为关闭映射必然返回 500。

此外，生产环境还关闭 Springdoc API 文档功能：

```yaml
springdoc:
  api-docs:
    enabled: false
```

并对 docs 路径执行 `denyAll()`。这几个开关从不同层面减少生产暴露面：

- 静态资源映射：不自动提供静态控制台；
- HTTP 授权：明确拒绝控制台和文档 URL；
- API 文档功能：关闭文档端点本身。

**工程思想：开发环境强调便利，生产环境强调最小暴露面。不要只依赖一个开关。**

### 2. Multipart 上传大小限制

项目配置：

```yaml
servlet:
  multipart:
    max-file-size: 256KB
    max-request-size: 512KB
```

含义：

- `max-file-size: 256KB`：单个上传文件不能超过 256 KB。
- `max-request-size: 512KB`：整个 multipart 请求不能超过 512 KB，包含多个 part、文件、表单字段及相关开销。

两个上限并不相同。例如，某个请求上传两个各 200 KB 的文件，单文件限制都没有超出，但整个请求可能超过 512 KB。

### 3. 超限异常在哪一层产生？

文件过大时，multipart 解析器可能抛出 `MaxUploadSizeExceededException`。

注意一个重要区别：

**Controller 之前发生的异常，不一定就是 DispatcherServlet 之前发生的异常。**

Spring MVC 的 multipart 解析通常由 DispatcherServlet 所管理的 multipart resolution 机制处理。因此，虽然异常可能发生在 Controller 方法执行之前，但它仍处于 MVC 的处理流程中，可以交给 MVC 异常解析机制和 `@RestControllerAdvice` 处理。

项目的 `GlobalExceptionHandler` 对上传超限有专门处理分支，避免把用户文件过大错误笼统地变成 500。

### 4. 为什么 Service 还要检查一次？

`ShortLinkService.importCsv` 开头再次检查：

```java
if (file.isEmpty()) {
    // ...
}

if (file.getSize() > 256 * 1024) {
    // ...
}
```

这并不是简单重复，而是不同层次的防御：

| 检查位置 | 目标 | 防护价值 |
|---|---|---|
| Multipart parser / Spring 配置 | HTTP 请求入口的资源限制 | 尽早限制过大的上传，保护容器和解析过程 |
| Service 业务校验 | 业务输入规则 | 保证业务方法本身不接受空文件或超出业务上限的文件 |

未来如果 Service 被定时任务、消息消费者或其他内部代码调用，就可能绕过 HTTP multipart parser 的限制。Service 自己校验，可以保证业务规则不依赖某一种入口。

**工程思想：入口层限制资源，业务层保证业务不变量。两者构成纵深防御。**

## 5.6 HTML 安全：响应头、CSP 与 Cookie

本节主要讨论浏览器如何处理门禁页面、跳转页面和短链解锁凭证。它与 JSON API 的安全重点有所不同。

### 1. 统一 CSP

项目在 `GatePages.java` 中定义共用 CSP：

```java
public static final String CSP =
    "default-src 'none'; " +
    "style-src 'unsafe-inline'; " +
    "form-action 'self'; " +
    "base-uri 'none'; " +
    "frame-ancestors 'none'";
```

CSP（Content Security Policy，内容安全策略）是浏览器执行的内容加载和页面行为限制策略。服务器通过响应头告诉浏览器页面允许做什么。

逐项解释：

| 指令 | 含义 |
|---|---|
| `default-src 'none'` | 默认禁止加载任何未被其他指令明确允许的资源 |
| `style-src 'unsafe-inline'` | 允许内联 CSS，适配页面内联样式 |
| `form-action 'self'` | 表单只能提交到当前站点 |
| `base-uri 'none'` | 禁止页面使用 `<base>` 修改文档基础 URL |
| `frame-ancestors 'none'` | 禁止页面被其他站点通过 frame / iframe 嵌入 |

特别注意：

- 允许 `style-src 'unsafe-inline'` 不等于允许内联 JavaScript。
- `form-action 'self'` 允许页面中的解锁表单提交到本站，但阻止表单提交到外站。
- `frame-ancestors 'none'` 可以降低页面被恶意网站嵌入后实施点击劫持的风险。

项目的三张门禁页不使用 JavaScript，动态值通过 `HtmlUtils.htmlEscape` 转义后再写入 HTML。

### 2. HTML 转义与 CSP 不可互相替代

假设用户输入：

```html
<script>alert(1)</script>
```

如果把未经处理的内容拼进 HTML，浏览器可能把它解析成脚本元素。

经过 HTML 转义后：

```html
&lt;script&gt;alert(1)&lt;/script&gt;
```

浏览器会把它作为普通文本显示，而不是把它解释成脚本标签。

两者的职责：

- **HTML 输出编码**：确保动态数据在 HTML 上下文中被当成数据，而不是标签或脚本。
- **CSP**：限制浏览器允许加载哪些资源、允许哪些页面行为。

CSP 不能代替正确的输出编码；输出编码也不能代替 CSP。项目同时采用零 JS 页面、HTML 转义和严格 CSP，减少门禁页面的攻击面。

### 3. RedirectController 设置的安全响应头

项目中类似：

```java
ResponseEntity.BodyBuilder builder =
    ResponseEntity.status(HttpStatus.FORBIDDEN)
        .header("Cache-Control", "no-store")
        .header("Content-Security-Policy", GatePages.CSP)
        .header("X-Content-Type-Options", "nosniff");
```

三个响应头的作用：

| 响应头 | 含义 | 防护目标 |
|---|---|---|
| `Cache-Control: no-store` | 不存储该响应 | 避免门禁页或敏感响应被浏览器及中间缓存保存 |
| `X-Content-Type-Options: nosniff` | 禁止浏览器进行 MIME 类型嗅探 | 降低 Content-Type 混淆导致的内容解释风险 |
| `Content-Security-Policy` | 限制页面资源和行为 | 缩小脚本、表单、嵌入等攻击面 |

`no-store` 和 `no-cache` 不一样：

- `no-store`：要求缓存不要存储响应。
- `no-cache`：允许缓存存储，但在使用缓存副本前需要重新验证。

### 4. Warn 分支的 Referrer-Policy

Warn 分支额外设置：

```java
.header("Referrer-Policy", "no-referrer")
```

浏览器从当前页面跳转到其他地址时，`Referer` 请求头可能携带来源页面 URL。

短链 URL 可能包含短链 code 等信息，因此项目在警告跳转场景使用 `no-referrer`，让浏览器不向目标站发送来源 URL，减少来源信息泄露。

### 5. 解锁成功后的 Cookie

解锁成功后，项目会设置短链专用 Cookie。几个属性尤其重要：

| 属性 | 含义 | 需要注意的边界 |
|---|---|---|
| `HttpOnly` | JavaScript 不能通过 `document.cookie` 读取该 Cookie | 浏览器仍会按规则自动发送；不能阻止 XSS 代表用户发起请求 |
| `SameSite=Lax` | 限制 Cookie 在跨站请求中发送 | 不是所有 CSRF 场景的万能防护 |
| `Secure` | 仅通过 HTTPS 发送 Cookie | 生产环境需正确识别外部 HTTPS；反向代理场景要正确配置转发协议识别 |
| `Path=/r/{code}` | 将 Cookie 发送范围限制在对应短链路径 | 缩小凭证的适用路径范围 |

项目根据请求协议决定 `Secure` 属性；开发环境 HTTP 可能为 `false`，生产 HTTPS 应为 `true`。如果服务部署在反向代理之后，应用必须正确识别外部请求使用的协议，否则可能误判。

这个 Cookie 也不是通用登录凭证。它只证明访问者已经通过某一条短链的密码验证，作用范围与该短链绑定。

### 6. 本节的工程思想

**HTML 门禁页面与 JSON API 面对的浏览器风险不同。**

门禁页面需要同时考虑：

- 页面内容是否能被当成脚本执行；
- 页面能否加载外部资源或向外部提交表单；
- 页面能否被第三方 iframe 嵌入；
- 页面响应是否会被缓存；
- 跳转时是否泄露来源 URL；
- 解锁凭证是否只在必要的路径和条件下发送。

通过零 JS、HTML 转义、CSP、安全响应头和受限 Cookie，项目把浏览器端的攻击面压到尽可能小。

## 整章总结：从请求入口到浏览器

### 1. 一条请求的安全边界

| 阶段 | 关键组件 | 主要问题 |
|---|---|---|
| 请求进入容器 | Servlet Filter | 请求是否需要被提前处理或拒绝？ |
| 身份认证 | JWT / API Key / Metrics / QR Filter | 请求携带的凭证是否有效？ |
| 授权 | Spring Security 授权规则 | 当前身份能否访问目标资源？ |
| 进入 MVC | DispatcherServlet | URL 对应哪个 Handler？参数如何绑定？ |
| 业务执行 | Controller / Service | 业务规则是否满足？ |
| MVC 异常处理 | `@RestControllerAdvice` | 如何把业务异常转换成稳定响应？ |
| 文件上传 | Multipart parser + Service | 请求大小与业务输入是否合规？ |
| 浏览器呈现 | CSP / HTML 转义 / Cookie / 安全头 | 页面内容、跳转与凭证是否受到保护？ |

### 2. 最值得记住的设计原则

1. **认证与授权分离**：认证回答“你是谁”，授权回答“你能做什么”。
2. **信任边界明确**：JWT 验签后仍回查数据库，账号当前状态由服务端数据确认。
3. **异常处理遵守层次边界**：Filter 层失败由 Filter / Security 机制处理；MVC 流程中的异常由 MVC 异常解析机制处理。
4. **生产环境最小暴露**：静态资源映射、Security 授权和 API 文档开关分别控制不同层次。
5. **纵深防御**：入口层限制上传资源，Service 层再次保证业务规则。
6. **浏览器安全多层配合**：CSP、HTML 转义、安全响应头和 Cookie 属性各自解决不同问题，不能互相替代。
7. **请求级上下文必须清理**：ThreadLocal 和 SecurityContext 的生命周期不能泄漏到线程池中的下一个请求。

### 3. 建议的源码阅读顺序

```text
SecurityConfig
    │
    ├─ 先理解 Filter 装配与授权规则
    │
    ▼
JwtAuthFilter
    │
    ├─ 理解 JWT 验证、数据库复核、上下文建立与清理
    │
    ▼
ApiKeyAuthFilter
    │
    ├─ 理解多认证方式冲突、限流与 Filter 层响应
    │
    ▼
GlobalExceptionHandler
    │
    ├─ 对比 MVC 异常处理和 Filter 异常处理
    │
    ▼
静态资源 / Multipart 配置
    │
    ├─ 理解 profile 差异与入口资源限制
    │
    ▼
GatePages / RedirectController
        └─ 理解 HTML、CSP、Cookie 与跳转安全
```

---

## 参考资料

- [Spring Framework Reference — DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
- [Spring Framework Reference — Interceptors](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/interceptors.html)
- [Spring Framework Reference — Exception Handling](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html)
- [Spring Security Reference — Servlet Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
- [Spring Framework Javadoc — OncePerRequestFilter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html)
