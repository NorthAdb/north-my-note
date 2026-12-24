---
title: LinkForge：安全体系章节知识地图
tags:
  - Java
  - Spring-Boot
  - Spring-Security
  - Security
  - LinkForge
aliases:
  - LinkForge 安全章节笔记
  - LinkForge Filter 与 HTML 安全
---

# LinkForge：安全体系章节知识地图

> [!abstract] 本章核心
> LinkForge 的安全体系不是简单地“检查用户有没有登录”，而是围绕请求入口建立一套分层防护：
>
> 1. **识别请求与认证身份**：判断请求携带什么凭证，并确认凭证是否有效。
> 2. **统一授权**：根据身份、角色、请求路径和 HTTP 方法决定能否访问。
> 3. **控制异常出口**：让不同处理阶段的失败都返回稳定、明确的响应。
> 4. **保护浏览器与资源入口**：区分开发/生产环境，限制文件上传，并保护 HTML、跳转和 Cookie。

## 章节地图

| 章节 | 关注点 | 要回答的核心问题 |
|---|---|---|
| 5.1 过滤器链装配 | Filter 顺序、URL 授权规则 | 不同凭证由谁识别？不同身份能访问什么？ |
| 5.2 JWT 认证 | JWT 验签、数据库复核、上下文 | Token 有效是否就代表用户当前仍然有效？ |
| 5.3 Filter 异常处理 | Filter 与 MVC 异常处理边界 | 为什么认证 Filter 要自己写错误响应？ |
| 5.5 Profile 与 Multipart | 环境隔离、静态资源、上传限制 | 为什么开发环境方便的功能不一定应该在生产开放？ |
| 5.6 HTML 安全 | CSP、安全响应头、输出转义、Cookie | 如何保护浏览器中的门禁页面、跳转过程和解锁凭证？ |

> 本笔记沿用项目材料中的章节编号。这里没有单独补写 5.4。

---

## 5.1 过滤器链装配：先识别身份，再统一授权

### 1. 为什么需要多种 Filter？

LinkForge 有不同类型的访问者，它们使用的凭证和权限范围并不一样：

| 访问者 | 身份凭证 | 典型用途 |
|---|---|---|
| 普通用户 | JWT | 创建、管理自己的短链 |
| 外部程序 | API Key | 通过程序调用短链 API |
| 二维码访问者 | QR Share Token | 访问被分享的资源 |
| Prometheus | Metrics Token | 抓取系统监控指标 |
| 普通访客 | 无凭证 | 访问公开短链等接口 |

因此，系统不能把所有请求都当成普通用户登录请求。不同凭证应由不同 Filter 识别，但认证后的身份要交给统一的授权机制判断。

这里有两个概念：

- **认证（Authentication）**：确认请求携带的凭证是否有效，以及请求者是谁。
- **授权（Authorization）**：根据请求者的身份和权限，判断能不能访问目标资源。

认证成功不等于可以访问所有接口。

### 2. 自定义 Filter 的顺序

LinkForge 通过 `addFilterBefore` 和 `addFilterAfter` 将自定义过滤器插入 Spring Security 的过滤器链：

```java
.addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
.addFilterBefore(metricsScrapeTokenFilter, JwtAuthFilter.class)
.addFilterAfter(apiKeyAuthFilter, JwtAuthFilter.class)
.addFilterAfter(qrShareAuthFilter, ApiKeyAuthFilter.class);
```

对应的自定义认证顺序是：

```text
HTTP 请求
    ↓
MetricsScrapeTokenFilter
    ↓
JwtAuthFilter
    ↓
ApiKeyAuthFilter
    ↓
QrShareAuthFilter
    ↓
后续 Spring Security 过滤器与授权阶段
    ↓
Controller → Service
```

这只是自定义认证 Filter 的相对顺序，Spring Security 完整过滤器链中还有其他内置 Filter。

**为什么 Metrics Filter 要在 JWT Filter 前面？**

Prometheus 使用的是专用 Metrics Token，不是普通用户 JWT。如果 JWT Filter 先处理该请求，就可能把 Metrics Token 当作普通 JWT 解析，导致监控请求被错误拒绝。因此 Metrics Filter 必须先识别并处理自己的请求，JWT Filter 再跳过 `/actuator/prometheus`。

**为什么 API Key Filter 在 JWT Filter 后面？**

两种凭证由不同 Filter 处理。项目规定 JWT 与 API Key 同时出现时返回 400，避免一个请求携带两套不同身份凭证，造成身份归属不明确。

### 3. Filter 之外还有授权规则

过滤器主要负责识别凭证、建立身份；最终能否访问接口，由授权规则决定。

项目中的关键规则可以概括为：

| 接口范围 | 允许的身份 | 目的 |
|---|---|---|
| `GET /r/**`、`HEAD /r/**` | 匿名 | 短链跳转需要公开访问 |
| `/api/links/**` | `USER`、`API_KEY` | 普通用户和外部程序都能使用短链能力 |
| `/api/keys/**` | `USER` | API Key 不应管理 API Key 自身 |
| `/api/webhooks/**` | `USER` | Webhook 管理不向普通 API Key 开放 |
| `/actuator/prometheus` | `METRICS` | 监控指标只允许监控身份读取 |
| 其他未匹配请求 | `USER` | 默认保护新增接口，避免意外公开 |

这里体现的是**最小权限原则（Principle of Least Privilege）**：一个身份只获得完成任务所必需的权限。

例如，API Key 可以创建短链，不代表它也能管理 API Key 或 Webhook；Metrics 身份能抓取指标，不代表它能访问普通业务接口。

### 4. 为什么规则顺序很重要？

Spring Security 的请求授权规则通常按声明顺序匹配，由第一个匹配的规则决定授权结果。因此，具体规则要放在宽泛规则之前。

```java
.requestMatchers("/actuator/prometheus").hasRole("METRICS")
.requestMatchers("/actuator/**").hasRole("USER")
```

`/actuator/prometheus` 必须放在 `/actuator/**` 前面。否则 Prometheus 请求可能先匹配宽泛规则，被错误地要求具有 `ROLE_USER`。

### 5. 无状态与放行规则

配置中还有几项重要设置：

```java
http.csrf(AbstractHttpConfigurer::disable)
    .cors(Customizer.withDefaults())
    .sessionManagement(sm ->
        sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
```

- `csrf().disable()`：关闭 Spring Security 的 CSRF 防护。它通常建立在 API 使用显式 Bearer Token 等认证方式、不会依赖浏览器自动附带的登录 Cookie 这一前提上。**不能简单理解为“只要无状态就一定没有 CSRF 风险”**；若某个接口依赖浏览器自动发送 Cookie，仍需评估 CSRF。
- `cors()`：启用跨域配置机制，由 CORS 配置决定哪些来源、方法和请求头可以访问。
- `STATELESS`：Spring Security 不通过传统 HTTP Session 保存、恢复认证状态。请求需要自行携带凭证。

项目还会对健康检查、认证入口、公开短链跳转和解锁接口设置 `permitAll()`。其中 `permitAll()` 的含义是**授权阶段允许匿名请求**，不等于跳过整个 Security Filter 链，也不代表请求不会经过自定义过滤器。

> [!important] 5.1 记住这条分工
> **Filter 负责认证身份，授权规则负责决定身份能访问什么。**
> 不要把“有没有登录”“凭证是否有效”“能否访问某个接口”混成一个判断。

---

## 5.2 JWT 认证：Token 有效，不代表用户当前仍然有效

### 1. JWT 验签解决什么问题？

JWT 通常携带用户标识、过期时间和 Token Version 等声明，并通过签名防止内容被篡改。

验签与解析主要回答：

- Token 是否由可信密钥签发？
- 内容是否被篡改？
- Token 是否过期？
- 能否从 Token 中取得用户标识等声明？

但 JWT 是签发时形成的凭证。它不会自动知道用户之后是否被禁用、删除，或者是否已经要求撤销旧 Token。

### 2. LinkForge 的做法：JWT + 数据库复核

LinkForge 的 `JwtAuthFilter` 不会在 JWT 验签成功后立即相信 Token，而是继续查询数据库，确认用户当前状态：

```text
收到 Authorization: Bearer <JWT>
              ↓
读取并解析 JWT
              ↓
验签、检查有效期并提取用户标识
              ↓
根据用户标识查询数据库
              ↓
检查用户存在、账号启用、Token Version 匹配
              ↓
检查是否处于强制修改密码状态
              ↓
通过后建立 USER 身份
```

数据库复核关注的典型状态：

- 用户是否仍然存在；
- 用户账号是否处于启用状态；
- Token 中的 `token_version` 是否与数据库一致；
- 用户是否被要求强制修改密码。

例如，用户昨天登录时账号正常，今天管理员将其禁用。即便旧 JWT 的签名和有效期都没有问题，数据库复核仍能发现用户已被禁用，阻止后续受保护请求继续使用旧身份。

Token Version 也是类似机制：数据库版本号提高后，旧 JWT 携带的版本不再匹配，旧 Token 就无法通过复核。

### 3. 为什么不只依赖 JWT？

这是一个工程权衡：

| 方案 | 优点 | 代价 |
|---|---|---|
| 只验 JWT | 请求处理快，减少数据库访问 | 用户禁用、Token 撤销等状态难以立即反映 |
| JWT 验证后再查数据库 | 能结合用户当前状态进行复核 | 增加数据库访问和认证链路成本 |

LinkForge 选择了后者：牺牲一部分请求开销，换取更及时的身份撤销与账号状态控制。

### 4. 认证成功后，身份放在哪里？

JWT Filter 认证成功后，会建立 Spring Security 的 `Authentication`，其中包含：

- **Principal**：当前用户对象，例如项目中的 `AuthUser`；
- **Authorities**：当前身份拥有的权限，例如 `ROLE_USER`。

随后将它放入 `SecurityContextHolder`，供 Spring Security 后续授权组件使用。

LinkForge 还维护了自己的 `UserContext`，两者职责不同：

| 上下文 | 用途 |
|---|---|
| `UserContext` | 让业务代码方便地获取当前请求对应的用户信息 |
| `SecurityContextHolder` | 让 Spring Security 获取当前认证身份与权限 |

可以理解为：一个主要服务业务代码，一个主要服务安全框架。

### 5. JWT Filter 如何处理不同失败？

| 情况 | Filter 的处理思路 | 原因 |
|---|---|---|
| JWT 格式错误、签名错误或过期 | 返回 401 | 凭证本身无效 |
| 用户不存在、已禁用或 Token Version 不匹配 | 不建立用户身份，继续过滤链 | 让后续授权阶段拒绝受保护请求；公开接口仍可按规则匿名访问 |
| 必须修改密码，但访问非豁免接口 | 返回 403 | 身份可能有效，但当前状态限制其继续操作 |
| 数据库不可用 | 返回 503 | 属于认证依赖故障，不应伪装成用户凭证错误 |

项目对强制修改密码设置了豁免路径，例如修改密码、登出、刷新 Token 等必要入口，避免用户被要求改密后反而无法进入改密流程。

### 6. 为什么要清理 ThreadLocal？

认证通过后，Filter 会把当前用户信息放入 `UserContext`，它使用的是 `ThreadLocal`。Web 容器（例如 Tomcat）会复用工作线程：一次请求结束后，同一个线程可能继续处理另一个用户的请求。

如果不清理，线程中残留的用户身份就可能污染下一次请求。

因此，Filter 在 `finally` 中清理：

```java
finally {
    UserContext.clear();
    SecurityContextHolder.clearContext();
}
```

`finally` 的意义是：无论请求正常结束、提前返回，还是中途发生异常，都执行清理逻辑。

> [!important] 5.2 的核心思想
> **JWT 证明凭证本身可信，数据库复核用户当前是否仍有资格使用系统。**
> 认证结果建立在 Token 与实时用户状态两方面，而不是单纯依赖 JWT 验签。

---

## 5.3 Filter 异常处理：为什么不能依赖 `@RestControllerAdvice`？

### 1. 关键区别是请求所处的处理阶段

一个典型 Spring MVC 请求可以简化为：

```text
HTTP 请求
    ↓
Servlet Filter 链（包括 Spring Security）
    ↓
DispatcherServlet
    ↓
HandlerMapping / Controller
    ↓
Service
    ↓
返回响应
```

`@RestControllerAdvice` 属于 Spring MVC 的异常处理体系，由 `DispatcherServlet` 所在的 MVC 处理流程调用。

而安全 Filter 位于 `DispatcherServlet` 之前。Filter 阶段发生的异常，通常不会进入 MVC 的 `@RestControllerAdvice`。

这里需要注意：**“Controller 之前”不等于“Filter 阶段”。** 有些异常虽然发生在 Controller 方法执行之前，但仍然发生在 DispatcherServlet 的 MVC 流程里，因此仍可能由 MVC 异常解析机制处理。后面的 Multipart 上传异常就是一个例子。

### 2. Filter 为什么需要自己写响应？

以 `ApiKeyAuthFilter` 为例，API Key 认证失败时，Filter 可以直接写入 HTTP 响应：

```java
ApiKey key = apiKeyService.authenticate(apiKey);

if (key == null) {
    meterRegistry.counter(
        "linkforge.apikey.auth", "result", "invalid"
    ).increment();

    writeJson(response, 401,
        "{\"code\":401,\"message\":\"invalid api key\",\"data\":null}");

    return;
}
```

这段逻辑可拆成三步：

1. **记录指标**：将无效凭证的认证结果写入 Metrics，方便监控和分析。
2. **写入响应**：设置 HTTP 状态码、`Content-Type` 等响应头，并写出约定格式的 JSON。
3. **终止当前过滤链**：执行 `return`，不再调用 `filterChain.doFilter(...)`，因此请求不会继续进入后面的 Filter、Controller 和 Service。

这里的 `return` 不只是结束一个 `if` 分支，而是阻止本次请求继续向后处理。

### 3. 为什么错误响应格式要保持一致？

Controller 中的异常通常由 `GlobalExceptionHandler` 统一转换成项目约定的 JSON 结构。

但 Filter 阶段的失败不会自然走到这个 MVC 异常处理器。因此，Filter 需要自己返回稳定的响应格式。项目通过共享响应常量等方式，尽量让不同 Filter 的 503 响应保持一致。

这仍然存在维护成本：如果全局响应结构变化，Filter 中手写的 JSON 也要同步修改。

另外，Filter 抛出的异常有时可能进入 Servlet 容器或 Spring Boot 的错误处理路径，例如 `/error`。但这不意味着一定能得到与 `GlobalExceptionHandler` 相同的 JSON。因此，不能把容器兜底当作 Filter 统一响应机制。

### 4. 认证失败的状态码如何区分？

| HTTP 状态码 | 含义 | LinkForge 中的典型场景 |
|---|---|---|
| 400 Bad Request | 请求本身存在冲突或歧义 | JWT 与 API Key 同时出现 |
| 401 Unauthorized | 缺少有效认证凭证 | JWT 无效、API Key 无效或已撤销 |
| 403 Forbidden | 身份有效或已识别，但当前不允许执行 | 强制改密期间访问非豁免接口、权限不足 |
| 429 Too Many Requests | 请求过于频繁或配额耗尽 | API Key 配额耗尽、触发限流 |
| 503 Service Unavailable | 认证依赖暂时不可用 | 认证过程中数据库不可用 |

其中 429 响应可以携带 `Retry-After`，告诉客户端建议等待多久后再重试，避免客户端盲目、持续地重复请求。

> [!important] 5.3 的核心思想
> **异常处理机制有边界，不能指望一个全局异常处理器覆盖整个请求生命周期。**
> Filter 阶段要有明确的认证失败响应出口；进入 MVC 之后，才由 MVC 的异常处理体系接管。

---

## 5.5 Profile 与 Multipart：开发和生产环境的不同策略

这一节关注两类入口风险：生产环境不应暴露开发控制台和文档；文件上传则必须限制资源消耗并校验业务输入。

### 1. 静态控制台：为什么要区分 dev 和 prod？

LinkForge 在：

```text
src/main/resources/static/index.html
```

放置了单文件静态控制台。它包含改密、接受邀请、恢复会话、登出全部设备等管理操作。

开发环境中，Spring Boot 通常会自动把 `static/` 目录下的资源映射到 HTTP 路径，因此访问 `/` 或 `/index.html` 就可能返回控制台页面。这对本地调试很方便，但生产环境未必希望公开这个入口。

项目在生产配置中关闭静态资源自动映射：

```yaml
spring:
  web:
    resources:
      add-mappings: false
```

这表示 Spring Boot 不再使用默认静态资源映射机制提供这些资源。

但项目还在 SecurityConfig 中明确拒绝控制台路径：

```java
auth.requestMatchers(docsPaths).denyAll()
    .requestMatchers(consolePaths).denyAll();
```

其中控制台路径包括：

```text
/
/index.html
/favicon.ico
```

**为什么两项配置都要做？**

它们控制的是不同层面：

| 配置 | 控制层 | 作用 |
|---|---|---|
| `spring.web.resources.add-mappings: false` | 静态资源处理层 | 关闭静态资源自动映射 |
| `denyAll()` | Spring Security 授权层 | 明确拒绝对相应 URL 的 HTTP 访问 |

只关闭静态资源映射，不代表请求一定会得到理想的 403。请求可能继续进入 MVC 的资源处理/错误处理路径；项目曾观察到单独关闭映射时可能出现 500。增加 `denyAll()` 后，请求会在 Security 授权阶段被拒绝，不再进入后续 MVC 资源处理。

### 2. API 文档也要从多个层面关闭

生产环境还关闭 Springdoc API 文档功能，例如：

```yaml
springdoc:
  api-docs:
    enabled: false
```

同时 SecurityConfig 会拒绝文档相关路径。

这两类设置同样不是重复配置：

- `enabled: false`：关闭 API 文档功能本身；
- `denyAll()`：从 HTTP 访问控制层拒绝文档 URL。

**工程思路：开发环境可以为了调试便利开放工具；生产环境应主动缩小暴露面。不要只依赖一个开关。**

### 3. Multipart 文件上传的两层限制

项目配置：

```yaml
servlet:
  multipart:
    max-file-size: 256KB
    max-request-size: 512KB
```

两者限制的对象不同：

| 配置 | 限制范围 |
|---|---|
| `max-file-size` | 单个上传文件最大 256 KB |
| `max-request-size` | 整个 multipart 请求最大 512 KB，包含多个 part 及表单字段等内容 |

如果文件或请求超过限制，Multipart 解析过程可能抛出 `MaxUploadSizeExceededException`。

### 4. 为什么上传异常能由 MVC 异常处理器接管？

Multipart 解析一般由 DispatcherServlet 的 MVC 请求处理流程管理。它可能发生在 Controller 方法执行之前，但仍处于 DispatcherServlet 内部。

所以：

```text
HTTP 请求
    ↓
Servlet Filter 链
    ↓
DispatcherServlet
    ↓
Multipart 解析
    ├── 超限：抛出 MaxUploadSizeExceededException
    │          ↓
    │       MVC 异常解析机制
    │          ↓
    │       GlobalExceptionHandler
    │
    └── 成功：参数绑定 / Controller
```

这与 5.3 的 Filter 异常不同：Multipart 解析异常虽然发生在 Controller 前，但它仍处于 MVC 的处理边界内，因此可以由 `@RestControllerAdvice` 处理。

### 5. Service 为什么还要再检查一次？

项目的 `ShortLinkService.importCsv` 开头还会检查：

```java
file.isEmpty()
file.getSize() > 256 * 1024
```

看起来和 Multipart 配置重复，但两个检查解决的问题不同：

- **Multipart 配置**：入口层限制请求体大小，尽量在业务代码处理前保护服务器资源。
- **Service 校验**：业务层确认导入操作收到的文件满足业务要求，例如文件非空、大小符合要求。

Service 也可能被其他业务流程直接调用，并不一定永远经由 HTTP Multipart 入口。因此业务层不能完全依赖 Web 层替它完成校验。

这是一种**纵深防御（Defense in Depth）**：入口限制资源消耗，业务层保证输入满足业务规则。

> [!important] 5.5 的核心思想
> **不同环境采用不同暴露策略；不同层次承担各自的校验职责。**
> 生产环境关闭不必要入口，上传入口限制资源，业务层再次保证数据符合规则。

---

## 5.6 HTML 安全：保护门禁页、跳转过程和解锁凭证

LinkForge 不只有 JSON API，还有浏览器直接展示的门禁页面。浏览器会解析 HTML、执行页面行为、处理 Cookie 和跳转，因此需要额外考虑 Web 安全策略。

### 1. 为什么门禁页采用零 JavaScript？

项目的 `GatePages.java` 提供共用 CSP：

```java
public static final String CSP =
    "default-src 'none'; " +
    "style-src 'unsafe-inline'; " +
    "form-action 'self'; " +
    "base-uri 'none'; " +
    "frame-ancestors 'none'";
```

三张门禁页正文不使用 JavaScript，动态值通过 `HtmlUtils.htmlEscape` 转义后再写入 HTML。

这样做的原因是：门禁页面主要展示提示信息、表单和操作入口，不一定需要复杂前端逻辑。普通 HTML 表单就能完成密码提交等基本交互。减少脚本也就减少了脚本注入和第三方资源依赖等攻击面。

### 2. CSP 中每条指令的含义

CSP（Content Security Policy，内容安全策略）是浏览器执行的资源加载与页面行为策略。

| 指令 | 含义 | 设计目的 |
|---|---|---|
| `default-src 'none'` | 默认禁止加载各类资源 | 默认拒绝，只有显式放行的能力才能使用 |
| `style-src 'unsafe-inline'` | 允许内联 CSS | 兼容页面中的内联样式；它不等于允许内联 JavaScript |
| `form-action 'self'` | 表单只能提交到本站 | 允许门禁页提交解锁表单，同时防止表单被改为提交到外部站点 |
| `base-uri 'none'` | 禁止使用 `<base>` 修改页面基础 URL | 避免页面相对 URL 的解析基础被恶意改变 |
| `frame-ancestors 'none'` | 禁止页面被其他站点通过 iframe 嵌入 | 降低点击劫持风险 |

`default-src 'none'` 是一个收紧的默认策略。页面只放开确实需要的能力，例如内联样式和本站表单提交。

### 3. HTML 转义与 CSP 不是一回事

动态值写入 HTML 时，项目使用：

```java
HtmlUtils.htmlEscape(value)
```

假设动态内容是：

```html
<script>alert(1)</script>
```

输出转义后会变成类似：

```html
&lt;script&gt;alert(1)&lt;/script&gt;
```

浏览器会把它作为文本展示，而不是把它识别成真正的脚本标签。

两种防护的侧重点不同：

| 防护 | 解决的问题 |
|---|---|
| HTML 输出转义 | 防止不可信数据被解释为 HTML 标签或属性，降低 XSS 风险 |
| CSP | 限制浏览器允许加载和执行哪些资源、允许表单提交到哪里、页面能否被嵌入 |

CSP 不能替代正确的输出编码；输出编码也不能替代 CSP。两者属于不同层面的纵深防御。

### 4. 响应头：控制缓存、内容嗅探和页面策略

门禁响应会设置：

```java
.header("Cache-Control", "no-store")
.header("Content-Security-Policy", GatePages.CSP)
.header("X-Content-Type-Options", "nosniff");
```

| 响应头 | 作用 |
|---|---|
| `Cache-Control: no-store` | 要求缓存不要存储该响应，减少敏感门禁内容留在浏览器或中间缓存中的风险 |
| `Content-Security-Policy` | 告诉浏览器执行页面资源与行为限制 |
| `X-Content-Type-Options: nosniff` | 阻止浏览器随意嗅探 MIME 类型，降低内容类型混淆风险 |

注意：`no-store` 与 `no-cache` 不同。`no-cache` 允许缓存存储响应，但在复用前需要重新验证；`no-store` 则要求不要存储响应。

在 Warn 分支中还会额外设置：

```java
.header("Referrer-Policy", "no-referrer")
```

当用户从门禁页跳转到外部目标站时，浏览器不发送 `Referer`，从而避免来源页面 URL（可能包含短链 code 等信息）泄露给目标站。

### 5. 解锁成功后下发的 Cookie

短链密码解锁成功后，服务端会下发一个范围受限的 Cookie，用于证明访问者已经通过该短链的密码验证。

关键属性：

| 属性 | 含义 | 安全价值与边界 |
|---|---|---|
| `HttpOnly` | JavaScript 不能通过 `document.cookie` 读取 | 降低 XSS 直接窃取 Cookie 的风险，但不能阻止 XSS 以用户身份发起请求 |
| `SameSite=Lax` | 限制 Cookie 在跨站请求中的发送 | 有助于缓解 CSRF，但不是覆盖所有场景的 CSRF 防护 |
| `Secure` | 仅在 HTTPS 连接中发送 Cookie | 防止凭证通过明文 HTTP 传输；反向代理场景要正确识别外部请求协议 |
| `Path=/r/{code}` | 只在对应短链路径范围内发送 | 缩小凭证适用范围，避免 Cookie 被发送到整个站点的其他路径 |

这个 Cookie **不是通用登录凭证**，它只证明访问者通过了某一条短链的密码验证。通过 Path 限制，其他短链或普通 API 不需要携带这份凭证。

`HttpOnly`、`SameSite`、`Secure` 和 `Path` 解决的风险不同，不能互相替代。

> [!important] 5.6 的核心思想
> **HTML 页面也是安全边界。**
> 不执行不必要的脚本，对动态内容做输出转义，通过 CSP 限制浏览器行为，通过响应头控制缓存和跳转信息，并把解锁 Cookie 限制在最小作用范围内。

---

## 最后：把整个安全体系串起来

### 一次请求会经过哪些安全边界？

```text
客户端发起请求
      │
      ▼
Spring Security Filter 链
      │
      ├─ Metrics Filter：识别监控凭证
      ├─ JWT Filter：验证用户凭证并复核数据库状态
      ├─ API Key Filter：验证外部程序凭证
      └─ QR Share Filter：验证分享凭证
      │
      ▼
授权规则
      │
      ├─ 身份和权限满足要求 → 进入 Controller / Service
      └─ 不满足要求 → 拒绝访问
      │
      ▼
业务处理阶段
      │
      ├─ MVC 参数 / Multipart 解析异常 → MVC 异常处理机制
      └─ 业务异常 → GlobalExceptionHandler
      │
      ▼
响应阶段
      │
      ├─ JSON API：统一响应结构
      └─ HTML 门禁页：CSP、输出转义、安全响应头、受限 Cookie
```

### 五个章节分别在保护什么？

| 章节 | 核心保护对象 | 关键设计 |
|---|---|---|
| 5.1 过滤器链装配 | 请求身份与资源访问权限 | 多种凭证分开认证，统一授权，最小权限 |
| 5.2 JWT 认证 | 普通用户身份的真实性与时效性 | JWT 验证 + 数据库复核 + 请求结束清理上下文 |
| 5.3 Filter 异常处理 | 安全入口的失败响应 | 认清 Filter 与 MVC 异常处理边界，Filter 明确写响应并终止链路 |
| 5.5 Profile 与 Multipart | 生产环境暴露面与上传资源 | 生产关闭不必要入口；请求大小限制 + Service 业务校验 |
| 5.6 HTML 安全 | 浏览器页面、跳转信息与解锁凭证 | CSP、HTML 转义、安全响应头、Cookie 最小作用范围 |

### 阅读源码时建议抓住的主线

1. 先读 `SecurityConfig.java`：看懂 Filter 顺序、CSRF / Session 策略和 URL 授权矩阵。
2. 再读 `JwtAuthFilter.java`：理解 JWT 验证、数据库复核、强制改密和上下文清理。
3. 读 `ApiKeyAuthFilter.java` 等 Filter：对比不同凭证如何认证，以及失败时如何返回响应。
4. 读 `GlobalExceptionHandler.java`：对比 MVC 异常如何统一转换成 JSON。
5. 查看 `application.yml` 和 `SecurityConfig.java` 中的 prod 分支：理解静态资源、API 文档与文件上传限制。
6. 最后读 `GatePages.java` 与 `RedirectController`：理解 HTML 页面策略、响应头和解锁 Cookie。

> [!tip] 本章最值得记住的总原则
> **安全不是一个注解或一个 Filter，而是多层边界协同工作。**
> 认证负责确认身份，授权负责限制权限，异常处理负责稳定失败出口，Profile 负责控制环境暴露面，Multipart 负责入口资源约束，HTML 安全负责保护浏览器侧的页面和凭证。
