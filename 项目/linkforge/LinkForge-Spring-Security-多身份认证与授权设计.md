---
title: LinkForge：Spring Security 多身份认证与授权设计
tags:
  - Java
  - Spring-Boot
  - Spring-Security
  - JWT
  - LinkForge
aliases:
  - LinkForge 安全过滤器链
---

# LinkForge：Spring Security 多身份认证与授权设计

> [!abstract] 本节核心
> LinkForge 的安全体系本质上是一个**多身份认证、统一权限授权**的访问控制系统。不同类型的请求使用各自的凭证完成身份认证，再由 Spring Security 根据接口规则统一判断是否允许访问。

## 1. 为什么需要这套设计？

LinkForge 不只有普通用户登录，还需要支持多种访问者。不同访问者的凭证和权限范围并不相同：

| 访问者 | 身份凭证 | 主要用途 |
|---|---|---|
| 普通用户 | JWT | 创建、管理自己的短链等业务操作 |
| 外部程序 | API Key | 通过程序调用短链 API |
| 二维码访问者 | QR Share Token | 访问被分享的资源 |
| Prometheus | Metrics Token | 抓取系统监控指标 |
| 普通访客 | 无凭证 | 访问允许公开的接口，例如短链跳转 |

如果把所有访问者都当成普通用户，就会产生两个问题：

1. 外部程序、监控系统和分享访问者并不一定需要普通用户账号。
2. 不同身份应该拥有不同的权限，不能因为认证成功就获得相同的访问范围。

因此，LinkForge 将**身份认证**与**权限授权**分开处理：

- **认证（Authentication）**：确认当前请求来自谁，所携带的凭证是否有效。
- **授权（Authorization）**：根据当前身份及请求的接口，判断是否允许访问。

## 2. 整体请求链路

请求进入 Spring Security 后，会经过安全过滤器链。LinkForge 在其中安排多个自定义 Filter，分别处理不同类型的凭证。

```text
客户端发送 HTTP 请求
        │
        ▼
MetricsScrapeTokenFilter
识别 Prometheus 的监控令牌
        │
        ▼
JwtAuthFilter
验证普通用户 JWT，并复核数据库中的用户状态
        │
        ▼
ApiKeyAuthFilter
识别外部程序的 API Key
        │
        ▼
QrShareAuthFilter
识别二维码分享凭证
        │
        ▼
AuthorizationFilter
根据 URL、HTTP 方法和角色检查访问权限
        │
        ├── 允许：进入 Controller → Service
        │
        └── 拒绝：返回相应的 HTTP 错误响应
```

上图展示的是 LinkForge 自定义认证 Filter 的业务顺序及其后的授权阶段。实际 Spring Security 过滤器链还包含其他框架内置 Filter。

### 每一层负责什么？

| 组件 | 核心职责 |
|---|---|
| `MetricsScrapeTokenFilter` | 处理监控系统专用令牌，建立监控身份 |
| `JwtAuthFilter` | 验证普通用户 JWT，并确认用户当前仍然有效 |
| `ApiKeyAuthFilter` | 验证 API Key，建立外部程序身份 |
| `QrShareAuthFilter` | 验证二维码分享凭证，建立分享访问身份 |
| `AuthorizationFilter` | 根据授权规则判断当前身份能否访问目标接口 |

**设计重点：** 各种凭证可以有不同的验证方式，但认证结果最终需要进入 Spring Security 的统一身份与权限体系，供后续授权规则使用。

## 3. 用实际请求理解链路

### 场景一：普通用户登录后创建短链

请求：

```http
POST /api/links
Authorization: Bearer <JWT>
```

处理过程：

1. Metrics Filter 检查是否为监控请求；不是则继续。
2. JWT Filter 读取并验证 JWT。
3. JWT Filter 根据 Token 中的用户标识查询数据库，复核用户是否存在、是否启用、Token Version 是否匹配，以及是否处于强制修改密码状态。
4. 认证通过后，建立普通用户身份 `ROLE_USER`。
5. 后续认证 Filter 继续处理各自负责的凭证。
6. 授权阶段匹配 `/api/links/**`，发现该路径允许 `USER` 或 `API_KEY`，因此放行。
7. 请求进入 Controller 和 Service，执行创建短链的业务逻辑。

这个场景说明：JWT Filter 负责确认用户身份；能否访问短链接口，由后续授权规则决定。

### 场景二：用户已经被禁用，但还持有旧 JWT

假设用户昨天正常登录，今天管理员将其账号禁用，但旧 JWT 尚未过期。

如果系统只检查 JWT 签名和有效期，旧 Token 仍可能被接受。LinkForge 因此在 JWT 验证成功后回查数据库：

```text
JWT 验证通过
    ↓
查询用户记录
    ↓
发现用户 status 已被禁用
    ↓
不建立 USER 身份
    ↓
继续后续授权检查
    ↓
受保护的接口因缺少有效身份而拒绝访问
```

这就是 **JWT + 数据库复核（DB Recheck）** 的作用：JWT 表明凭证本身可信，数据库则反映用户当前是否仍有资格使用系统。

Token Version 也采用类似思路：当数据库中的版本号提高后，旧 JWT 携带的版本与数据库不一致，旧 Token 就无法通过复核。

### 场景三：外部程序通过 API Key 创建短链

请求：

```http
POST /api/links
X-API-Key: <API_KEY>
```

处理过程：

1. JWT Filter 没有发现普通用户 Bearer JWT，因此不建立 `USER` 身份，继续执行。
2. API Key Filter 验证 API Key。
3. 验证通过后建立 `ROLE_API_KEY` 身份。
4. 授权规则发现 `/api/links/**` 允许 `USER` 或 `API_KEY`，因此放行。

但如果同一个 API Key 请求 `/api/webhooks/**`，就会被拒绝，因为 Webhook 管理接口只允许 `USER`。

这说明：**认证成功不代表拥有系统内的所有权限。** API Key 可以调用指定业务能力，但不应自动获得管理凭证、管理 Webhook 等管理权限。

### 场景四：普通访客直接访问短链

请求：

```http
GET /r/abc123
```

访客没有 JWT，也没有其他凭证。各认证 Filter 不建立相应身份，但请求仍然可以继续进入授权阶段。

由于 SecurityConfig 将 `GET /r/**` 设置为 `permitAll()`，因此允许匿名访问，最终进入短链 Controller 并完成跳转。

这说明：**没有身份不等于不能访问系统。** 有些接口本身就是公开接口，是否允许匿名访问由授权规则决定。

### 场景五：Prometheus 抓取监控指标

Prometheus 使用专门的 Metrics Token 访问：

```http
GET /actuator/prometheus
Authorization: Bearer <METRICS_TOKEN>
```

这个令牌不是普通用户 JWT，因此由 `MetricsScrapeTokenFilter` 负责验证。`JwtAuthFilter` 会跳过该路径，避免把 Metrics Token 当作 JWT 解析。认证成功后建立 `ROLE_METRICS` 身份，授权规则只允许该身份访问 Prometheus 指标端点。

## 4. JWT 为什么还要查询数据库？

JWT 可以携带用户标识和 Token Version 等声明，并通过签名验证凭证是否被篡改。但 JWT 本身不能自动反映签发之后数据库中的最新状态。

例如：

- 用户被管理员禁用；
- 用户记录被删除；
- 用户 Token Version 被提高，旧 Token 需要撤销；
- 用户账户进入强制修改密码状态。

因此 LinkForge 的普通 JWT 认证不是“验签成功就直接相信”，而是：

```text
JWT：证明凭证本身可信，并提供用户标识
                 │
                 ▼
数据库：确认用户当前存在、启用，且 Token Version 有效
                 │
                 ▼
通过后才建立当前请求的 USER 身份
```

这是一种工程权衡：每次需要 JWT 身份复核时查询数据库，会增加数据库访问成本，但能让用户禁用、Token 撤销等状态变更更及时地影响后续请求。

## 5. 认证身份如何交给 Spring Security？

各认证 Filter 验证凭证后，需要将身份交给后续授权机制。

以普通用户为例，JWT Filter 复核成功后会建立 `Authentication`，其中包含：

- **Principal**：当前用户对象，例如项目中的 `AuthUser`。
- **Authorities**：当前用户拥有的权限，例如 `ROLE_USER`。

随后将 `Authentication` 放入 `SecurityContextHolder`。Spring Security 的授权组件就能据此判断请求是否满足角色要求。

LinkForge 还维护了自己的 `UserContext`，方便业务代码在当前请求中获取用户信息。两者分工不同：

| 上下文 | 主要用途 |
|---|---|
| `UserContext` | 为 LinkForge 的业务代码提供当前用户信息 |
| `SecurityContextHolder` | 为 Spring Security 提供当前认证身份和权限 |

可以把它们理解为：一个主要服务业务代码，一个主要服务安全框架。

## 6. 授权规则：不同身份能访问什么？

根据项目中的授权矩阵，可以概括为：

| 接口范围 | 允许的身份 | 设计目的 |
|---|---|---|
| `GET /r/**`、`HEAD /r/**` | 匿名访问 | 短链需要便于公开访问 |
| `/api/links/**` | `USER`、`API_KEY` | 普通用户和外部程序都可以使用短链能力 |
| `/api/keys/**` | `USER` | API Key 不应管理 API Key 自身 |
| `/api/webhooks/**` | `USER` | Webhook 属于管理能力，不向普通 API Key 开放 |
| `/actuator/prometheus` | `METRICS` | 监控指标只允许监控身份读取 |
| 其他未匹配请求 | `USER` | 兜底保护，避免新增接口意外公开 |

这里体现了**最小权限原则（Principle of Least Privilege）**：一个身份只获得完成其任务所必需的权限。

例如，API Key 可以创建短链，不代表它也能管理 API Key 或 Webhook；Metrics 身份能抓取监控指标，不代表它能访问普通业务接口。

### 授权规则的声明顺序很重要

Spring Security 的请求授权规则按声明顺序匹配，通常由第一个匹配的规则决定授权结果。因此，具体路径应放在宽泛路径之前。

例如：

```java
.requestMatchers("/actuator/prometheus").hasRole("METRICS")
.requestMatchers("/actuator/**").hasRole("USER")
```

`/actuator/prometheus` 必须放在 `/actuator/**` 前面。否则 Prometheus 请求可能先匹配宽泛规则，被错误地要求具有 `ROLE_USER`。

## 7. 几个容易混淆的概念

| 概念 | 实际作用 | 不代表什么 |
|---|---|---|
| `permitAll()` | 授权阶段允许匿名请求通过 | 不代表跳过所有安全 Filter |
| `shouldNotFilter()` | 跳过当前这个 Filter | 不代表跳过整个 SecurityFilterChain |
| 认证成功 | 已确认请求身份 | 不代表可以访问所有接口 |
| `STATELESS` | 不通过 HTTP Session 保存和恢复认证状态 | 不代表系统完全没有状态，也不代表不查询数据库 |
| JWT 验签成功 | Token 的签名和有效性检查通过 | 不代表数据库中的用户状态仍然有效 |

## 8. 本节应该形成的整体认识

LinkForge 的安全架构可以归纳为四个阶段：

1. **识别请求类型**：判断请求来自普通用户、外部程序、二维码分享者、监控系统，还是匿名访客。
2. **分别认证身份**：使用对应凭证和验证逻辑确认身份；普通用户 JWT 还要结合数据库复核当前状态。
3. **建立统一身份**：把认证结果转换为 Spring Security 可以识别的 `Authentication` 和角色权限。
4. **统一执行授权**：根据请求路径、HTTP 方法和角色决定允许访问还是拒绝访问。

> [!tip] 最重要的一句话
> LinkForge 的安全体系不是简单地“检查用户有没有登录”，而是让不同来源的请求通过各自的凭证证明身份，再按照最小权限原则统一控制它们能够访问的资源。

## 9. 后续源码学习顺序

理解整体设计后，再按以下顺序深入源码会更容易：

1. `SecurityConfig.java`：理解 Filter 的装配顺序和 URL 授权矩阵。
2. `JwtAuthFilter.java`：理解普通用户 JWT 的验证与数据库复核。
3. `ApiKeyAuthFilter.java`：理解外部程序身份如何建立，以及 API Key 的权限边界。
4. `QrShareAuthFilter.java`：理解分享凭证如何形成受限身份。
5. `MetricsScrapeTokenFilter.java`：理解监控凭证为什么与普通 JWT 分开处理。
6. `UserContext.java`、`AuthUser.java`：理解业务用户上下文与 Spring Security 认证对象的分工。
