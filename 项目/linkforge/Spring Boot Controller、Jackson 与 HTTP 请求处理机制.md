---
title: Spring Boot Controller、Jackson 与 HTTP 请求处理机制
aliases:
  - Spring MVC 参数绑定与内容协商
  - LinkForge Controller 学习笔记
tags:
  - Java
  - Spring-Boot
  - Spring-MVC
  - Jackson
  - HTTP
  - LinkForge
created: 2026-11-09
---

# Spring Boot Controller、Jackson 与 HTTP 请求处理机制

> [!abstract] 本文范围
> 结合 LinkForge 的 Controller 代码，梳理 HTTP 参数绑定、文件上传、短链接跳转、幂等性、Jackson JSON 转换，以及 `consumes` / `produces` 内容协商。
>
> 核心思路：**HTTP 请求先经过 Spring MVC 的映射与参数解析，再进入 Controller；Controller 调用 Service；返回值最后通过消息转换器写成 HTTP 响应。**

## 目录

- [[#1. Spring MVC 处理请求的大致流程]]
- [[#2. Controller 中常见的参数绑定方式]]
  - [[#2.1 @RequestBody：从请求体绑定 JSON]]
  - [[#2.2 @RequestHeader：从请求头绑定]]
  - [[#2.3 @RequestParam：获取查询参数或表单参数]]
  - [[#2.4 @PathVariable：从 URL 路径中绑定]]
  - [[#2.5 @Valid：校验绑定后的对象]]
  - [[#2.6 MultipartFile：接收上传文件]]
  - [[#2.7 HttpServletRequest：获取当前请求上下文]]
- [[#3. Idempotency-Key：幂等性键]]
- [[#4. 短链接跳转接口]]
- [[#5. Jackson：JSON 与 Java 对象之间的转换]]
  - [[#5.1 Jackson、ObjectMapper、Spring MVC 的关系]]
  - [[#5.2 未知属性捕获：@JsonAnySetter]]
  - [[#5.3 LocalDateTime 序列化与时区]]
  - [[#5.4 HTTP 与 MQ 复用 ObjectMapper]]
  - [[#5.5 Record 作为 DTO]]
- [[#6. consumes 与 produces：HTTP 内容协商]]
- [[#7. 关键概念速查表]]

---

## 1. Spring MVC 处理请求的大致流程

可以把一次典型的 Spring MVC 请求理解为以下过程：

```text
客户端发送 HTTP 请求
        ↓
DispatcherServlet 接收请求
        ↓
HandlerMapping 选择 Controller 方法
  - URL 路径是否匹配？
  - HTTP 方法是否匹配？
  - consumes 是否匹配？
  - produces 是否匹配？
        ↓
HandlerAdapter 解析方法参数
  - @PathVariable
  - @RequestParam
  - @RequestHeader
  - @RequestBody
  - MultipartFile
  - HttpServletRequest
        ↓
必要时执行参数校验（@Valid）
        ↓
调用 Controller 方法
        ↓
Controller 调用 Service 完成业务
        ↓
HttpMessageConverter 写出 HTTP 响应
        ↓
客户端收到响应
```

> [!warning] 不要把所有失败都归为“参数绑定失败”
> - `consumes` / `produces` 不匹配：可能在选择 Controller 方法时就失败。
> - JSON 格式错误、参数类型转换失败：可能发生在参数解析阶段。
> - `@Valid` 校验不通过：参数解析后校验失败。
> - Service 业务异常：Controller 已经开始执行，异常通常交给全局异常处理机制。

Controller 不只是“接收参数并调用 Service”，它也通过映射注解声明接口的 HTTP 契约。

## 2. Controller 中常见的参数绑定方式

### 2.1 `@RequestBody`：从请求体绑定 JSON

LinkForge 创建短链接接口：

```java
@PostMapping
public ApiResponse<CreateShortLinkResponse> create(
        @Valid @RequestBody CreateShortLinkRequest request,
        @RequestHeader(value = "Idempotency-Key", required = false)
        String idempotencyKey) {
    return ApiResponse.ok(shortLinkService.create(request, idempotencyKey));
}
```

`@RequestBody` 表示：将 HTTP 请求体中的内容读取出来，并转换成方法参数对应的 Java 对象。

例如客户端发送：

```http
POST /api/links HTTP/1.1
Content-Type: application/json

{
  "targetUrl": "https://example.com/article/123",
  "customCode": "my-link"
}
```

Spring MVC 通常通过 Jackson 消息转换器，把 JSON 反序列化成 `CreateShortLinkRequest` 对象。进入方法后，可以通过 DTO 的访问方法读取字段。

```text
HTTP JSON
   ↓
HttpMessageConverter
   ↓
Jackson ObjectMapper
   ↓
CreateShortLinkRequest
```

`@RequestBody` 本身不负责定义字段校验规则；它负责读取并转换请求体。

### 2.2 `@RequestHeader`：从请求头绑定

```java
@RequestHeader(value = "Idempotency-Key", required = false)
String idempotencyKey
```

它会读取 HTTP Header 中名为 `Idempotency-Key` 的值：

```http
Idempotency-Key: 7f8a9b2c-1234-4567-abcd
```

绑定结果：

```java
idempotencyKey = "7f8a9b2c-1234-4567-abcd";
```

`required = false` 表示请求头可以缺省；不传时，引用类型参数通常得到 `null`。如果不设置 `required = false`，默认要求请求中存在该请求头，缺失时通常会产生 400 错误。

常见请求头还有：

- `Authorization`：身份认证信息。
- `Content-Type`：请求体媒体类型。
- `Accept`：客户端可接受的响应媒体类型。
- `User-Agent`：客户端软件信息。

### 2.3 `@RequestParam`：获取查询参数或表单参数

LinkForge 分页查询接口：

```java
@GetMapping
public ApiResponse<PageResponse<ShortLinkDetail>> list(
        @RequestParam(defaultValue = "1") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(required = false) String keyword,
        @RequestParam(required = false) String tag) {
    return ApiResponse.ok(shortLinkService.list(page, size, keyword, tag));
}
```

请求示例：

```http
GET /api/links?page=2&size=10&keyword=spring&tag=java
```

对应绑定结果：

```java
page = 2;
size = 10;
keyword = "spring";
tag = "java";
```

参数含义：

| 参数 | 用途 | 默认/缺省行为 |
|---|---|---|
| `page` | 当前页码 | 缺省时为 1 |
| `size` | 每页数量 | 缺省时为 20 |
| `keyword` | 关键词筛选 | 可缺省，通常为 `null` |
| `tag` | 标签筛选 | 可缺省，通常为 `null` |

注意：

- `defaultValue` 不只是提供默认值，也会使该参数不再是必需参数。
- `required = false` 允许参数缺失。
- `?keyword=` 显式传入空值时，通常得到空字符串 `""`，不等同于 `null`。
- 默认值不等于合法性校验。`page=-1`、`size=100000` 仍可能成功绑定，但业务上不合理，需要额外校验。

`@RequestParam` 不只用于 URL 中 `?` 后面的查询参数，也可用于表单字段；在 multipart 请求中还可以按字段名接收上传文件。

### 2.4 `@PathVariable`：从 URL 路径中绑定

短链接跳转接口：

```java
@GetMapping("/r/{code}")
public ResponseEntity<String> redirect(
        @PathVariable String code,
        HttpServletRequest request) {
    // ...
}
```

`{code}` 是路径模板变量。例如：

```text
GET /r/abc123
```

会将 `abc123` 绑定到 `code`。

对比：

| 注解 | 数据位置 | 示例 |
|---|---|---|
| `@RequestParam` | 查询参数/表单参数 | `/api/links?page=2` |
| `@PathVariable` | URL 路径中的占位符 | `/r/abc123` |
| `@RequestHeader` | HTTP 请求头 | `Idempotency-Key: abc` |
| `@RequestBody` | HTTP 请求体 | JSON 文档 |

### 2.5 `@Valid`：校验绑定后的对象

```java
@Valid @RequestBody CreateShortLinkRequest request
```

这里两个注解分工不同：

- `@RequestBody`：将 JSON 转换成 Java 对象。
- `@Valid`：触发 Bean Validation 校验。

例如：

```java
public class CreateShortLinkRequest {

    @NotBlank(message = "目标网址不能为空")
    private String targetUrl;

    @Size(min = 4, max = 16, message = "短码长度必须为 4-16 位")
    private String customCode;
}
```

当请求转换成 DTO 后，Spring 会根据字段上的约束注解进行校验。校验不通过时，通常抛出 `MethodArgumentNotValidException`，请求不会正常执行 Controller 方法体，异常可由全局异常处理器统一处理。

`@Valid` 本身不定义规则；规则来自 `@NotBlank`、`@Size`、`@Email` 等约束注解。

### 2.6 `MultipartFile`：接收上传文件

LinkForge CSV 导入接口：

```java
@PostMapping(
    value = "/import",
    consumes = MediaType.MULTIPART_FORM_DATA_VALUE
)
public ApiResponse<ImportResponse> importCsv(
        @RequestParam("file") MultipartFile file,
        @RequestHeader(value = "Idempotency-Key", required = false)
        String idempotencyKey) {
    return ApiResponse.ok(shortLinkService.importCsv(file, idempotencyKey));
}
```

这里有两个重点。

**第一，`consumes` 限定请求格式。**

```java
consumes = MediaType.MULTIPART_FORM_DATA_VALUE
```

等价于声明该接口接收 `multipart/form-data` 请求。文件上传请求体由多个 Part 组成，文件是其中一个 Part。

**第二，`@RequestParam("file")` 中的 `file` 是表单字段名，不是文件名。**

例如 multipart 表单中的文件字段名叫 `file`，用户选择的文件名可能是 `links.csv`。Spring MVC 会按 Part 名称 `file` 将文件绑定到 `MultipartFile file`。

`MultipartFile` 常用方法：

| 方法 | 作用 |
|---|---|
| `getName()` | 获取表单字段名 |
| `getOriginalFilename()` | 获取客户端提供的原始文件名 |
| `getContentType()` | 获取客户端声明的 MIME 类型 |
| `getSize()` | 获取文件大小，单位字节 |
| `isEmpty()` | 判断文件是否为空 |
| `getBytes()` | 读取文件字节数组 |
| `getInputStream()` | 获取输入流 |
| `transferTo(...)` | 将文件保存到指定位置 |

`MultipartFile` 是 Spring 对上传文件的抽象封装，不等于一个已经存在于业务目录中的磁盘路径。Spring MVC 通常通过 multipart 解析机制将请求中的文件 Part 包装成它。

> [!warning] 文件上传安全
> `getOriginalFilename()` 和 `getContentType()` 都来自客户端，不能单独作为可信依据。后端还应检查文件大小、扩展名与实际内容、CSV 结构和字段值，并注意文件名路径穿越等风险。

### 2.7 `HttpServletRequest`：获取当前请求上下文

```java
public ResponseEntity<String> redirect(
        @PathVariable String code,
        HttpServletRequest request) {
    // ...
}
```

`HttpServletRequest` 是 Servlet API 提供的当前 HTTP 请求对象。Spring MVC 能识别这种特殊方法参数，并把当前请求对应的对象传入 Controller；它不是普通业务 Bean 注入的例子。

常用方法：

| 方法 | 作用 |
|---|---|
| `getMethod()` | 获取 HTTP 方法，如 GET、POST |
| `getRequestURI()` | 获取请求 URI |
| `getQueryString()` | 获取查询字符串 |
| `getHeader(name)` | 获取指定请求头 |
| `getRemoteAddr()` | 获取直接连接对端的 IP |
| `getParameter(name)` | 获取请求参数 |
| `getCookies()` | 获取 Cookie |

获取 User-Agent 通常这样写：

```java
String userAgent = request.getHeader("User-Agent");
```

没有标准的 `request.getUserAgent()` 方法。

如果服务器前面有 Nginx 等反向代理，`getRemoteAddr()` 通常得到的是直接连接服务器的代理地址，不一定是最终用户 IP。解析 `X-Forwarded-For` 等头时，必须只信任受控的代理链，不能盲目信任客户端自行提供的请求头。

## 3. Idempotency-Key：幂等性键

### 3.1 它是什么？

`Idempotency-Key` 是一种常见的应用层请求约定：客户端为一次独立业务操作生成一个唯一标识，并在该操作的重试请求中复用它，让服务端识别“这是同一次操作的再次提交”。

它常放在 HTTP Header 中：

```http
POST /api/links
Content-Type: application/json
Idempotency-Key: 7f8a9b2c-1234-4567-abcd
```

它不是 Spring 自动提供的幂等功能。`@RequestHeader` 只负责读取这个值；真正的去重、状态记录、并发控制和结果重放需要应用自行实现。

### 3.2 为什么需要它？

假设客户端创建短链接：

1. 服务端已经成功创建短链接。
2. 响应在网络中丢失，客户端没有收到成功结果。
3. 客户端认为失败，重新发送创建请求。
4. 如果服务端把重试当成新操作，就可能再创建一条短链接。

因此，同一次业务操作重试时应复用原来的 Key：

```text
第一次请求：Key = abc-123 → 创建短链接 abc123
网络超时
重试请求：  Key = abc-123 → 识别为同一次操作，按策略返回已有结果
```

新的、独立的业务操作则应生成新的 Key。

### 3.3 幂等与 HTTP 方法

幂等的含义是：对同一个操作执行一次或多次，最终业务效果相同。

| 操作 | 通常是否幂等 | 说明 |
|---|---|---|
| GET 查询 | 是 | 多次读取通常不改变资源状态 |
| PUT 设置资源状态 | 是 | 多次设置为同一个目标状态，效果相同 |
| DELETE 删除指定资源 | 是 | 删除一次或多次，最终资源都不存在 |
| POST 创建资源 | 通常不是 | 每次请求可能创建新资源 |

HTTP 方法的语义与应用实际实现仍需区分。POST 本身不保证业务幂等，应用可以用 Idempotency-Key 为特定 POST 操作增加幂等控制。

### 3.4 一个常见的实现思路

```text
收到请求，提取 Key
        ↓
在当前用户/接口作用域内查找或原子占用 Key
        ↓
不存在：原子地占用 Key，记录 PROCESSING
        ↓
执行业务
        ↓
成功：保存结果，标记 SUCCESS
失败：根据策略记录失败或释放 Key
```

重复请求可能有不同处理策略：

- `SUCCESS`：返回之前保存的结果。
- `PROCESSING`：返回处理中、冲突或其他约定结果。
- `FAILED`：根据失败类型和业务策略决定是否允许再次执行。

### 3.5 工程上必须考虑的细节

1. **并发控制**：不能只做“先查 Key 是否存在，再写入”的非原子操作。并发请求可能同时发现 Key 不存在。可考虑 Redis `SET NX`、数据库唯一约束或事务性占位记录。
2. **请求内容一致性**：同一个 Key 不应被用于不同请求内容。可以保存请求摘要（fingerprint），发现同 Key 对应不同内容时拒绝请求。
3. **Key 的作用域**：通常要结合用户、租户、接口或业务操作类型限定作用域，避免不同用户之间冲突。
4. **有效期**：需要根据业务重试窗口设置 TTL 或清理策略，避免记录无限增长。
5. **身份认证**：Key 不是 Token，不能替代身份认证和权限检查。
6. **可选参数的边界**：LinkForge 代码设置 `required = false`，代表客户端可以不传 Key；未提供 Key 的请求是否有其他去重保护，要看 Service 的实际实现。

LinkForge 的创建短链接和 CSV 导入都接收 `Idempotency-Key`：前者可避免网络重试产生重复创建，后者可避免同一批导入任务被重复执行。是否真正做到这些，必须继续查看 `shortLinkService.create()` 和 `importCsv()` 的具体实现。

## 4. 短链接跳转接口

LinkForge 的跳转方法：

```java
@GetMapping("/r/{code}")
public ResponseEntity<String> redirect(
        @Parameter(description = "short code, case-sensitive (exact match)")
        @PathVariable String code,
        HttpServletRequest request) {
    return render(shortLinkService.resolveForGet(code, request), code, true);
}
```

### 4.1 `@GetMapping("/r/{code}")`

定义 GET 路由，`{code}` 是动态路径变量。例如：

```text
GET /r/abc123
```

将 `abc123` 绑定到 `code`。

### 4.2 `@Parameter`

通常来自 `io.swagger.v3.oas.annotations.Parameter`，用于 OpenAPI / Swagger 文档描述参数。

```java
@Parameter(description = "short code, case-sensitive (exact match)")
```

意思是短码区分大小写、进行精确匹配。但这是文档描述，不会自动改变 Java 字符串比较或数据库查询行为。真正是否大小写敏感，要看 Service 查询逻辑、数据库列排序规则（collation）等实现。

### 4.3 为什么返回 `ResponseEntity<String>`？

普通业务接口通常返回 `ApiResponse<T>`，而跳转接口需要控制 HTTP 层的响应，例如状态码和 `Location` 响应头。

`ResponseEntity<T>` 可以封装：

- HTTP 状态码。
- HTTP 响应头。
- 响应体。

典型的临时重定向响应：

```http
HTTP/1.1 302 Found
Location: https://example.com/article
```

浏览器收到 302 和 `Location` 后，会继续请求目标地址。

`ResponseEntity<String>` 中的 `String` 只说明响应体类型是字符串；并不代表一定用字符串实现跳转。响应状态和头由实际构造的 `ResponseEntity` 决定。

### 4.4 Service 与 `render()` 的职责

```java
return render(
    shortLinkService.resolveForGet(code, request),
    code,
    true
);
```

从命名可以判断：

- `resolveForGet(code, request)`：负责根据短码解析短链接，并可能结合请求信息处理统计或访问策略。
- `render(...)`：负责将解析结果构造成最终 HTTP 响应。

但仅凭调用代码无法断定 `render()` 中的 `true` 代表什么，也不能断定它一定返回 302。需要查看 `render()` 的方法定义和 `resolveForGet()` 的返回类型才能确认。

## 5. Jackson：JSON 与 Java 对象之间的转换

### 5.1 Jackson、ObjectMapper、Spring MVC 的关系

这几个概念不是相互替代关系：

| 名称 | 定位 | 职责 |
|---|---|---|
| Jackson | Java JSON 处理库 | 提供 JSON 解析、生成和对象映射能力 |
| `ObjectMapper` | Jackson Databind 的核心类 | 执行 JSON 与 Java 对象之间的映射 |
| `HttpMessageConverter` | Spring MVC 消息转换机制 | 将 HTTP 请求/响应消息与 Java 对象转换 |
| `MappingJackson2HttpMessageConverter` | Spring MVC 的 Jackson 转换器 | 使用 ObjectMapper 处理 JSON 消息 |
| Spring Boot 自动配置 | 配置与整合机制 | 创建并配置应用共享的 ObjectMapper 等组件 |

Jackson 常见模块可以粗略理解为：

- `jackson-core`：底层 JSON 流解析与生成。
- `jackson-annotations`：提供 `@JsonIgnore`、`@JsonAnySetter` 等注解。
- `jackson-databind`：提供 `ObjectMapper` 等对象映射能力。

`ObjectMapper` 最常见的两个操作：

**JSON → Java 对象（反序列化）**

```java
ObjectMapper mapper = new ObjectMapper();

CreateShortLinkRequest request =
    mapper.readValue(json, CreateShortLinkRequest.class);
```

**Java 对象 → JSON（序列化）**

```java
String json = mapper.writeValueAsString(request);
```

它还提供树模型读取、对象类型转换、模块注册、序列化和反序列化特性配置等能力。

在 Spring Boot Controller 中通常不需要手动调用 `ObjectMapper`：

```java
@PostMapping
public ApiResponse<?> create(@RequestBody CreateShortLinkRequest request) {
    // request 已由 Spring MVC 的消息转换机制准备好
}
```

请求进入时，Spring MVC 的 Jackson 消息转换器使用 ObjectMapper 将 JSON 反序列化成 DTO；响应返回时，再使用转换器将 Java 对象序列化成 JSON。

Spring Boot 通常会自动配置一个共享的 `ObjectMapper` Bean。业务代码或消息转换器需要统一规则时，应复用和正确配置这个 Bean，而不是在各处随意 `new ObjectMapper()`，否则容易产生配置不一致。

### 5.2 未知属性捕获：`@JsonAnySetter`

LinkForge 的 `CreateShortLinkRequest`：

```java
@JsonIgnore
private final Map<String, Object> unknown = new LinkedHashMap<>();

@JsonIgnore
public Map<String, Object> getUnknown() {
    return unknown;
}

@JsonAnySetter
void captureUnknown(String name, Object value) {
    unknown.put(name, value);
}
```

假设 DTO 正常定义了 `targetUrl` 和 `customCode`，但客户端提交：

```json
{
  "targetUrl": "https://example.com",
  "customCode": "abc123",
  "utm_source": "wechat",
  "extra": "hello"
}
```

其中 `targetUrl`、`customCode` 是 DTO 已知属性；`utm_source`、`extra` 是 DTO 未知属性。

`@JsonAnySetter` 可以标注一个方法，用于接收无法映射到普通属性的 JSON 字段。Jackson 会把字段名称和值交给该方法：

```java
captureUnknown("utm_source", "wechat");
captureUnknown("extra", "hello");
```

最终 `unknown` Map 类似：

```java
{
    "utm_source": "wechat",
    "extra": "hello"
}
```

`Map<String, Object>` 的 value 使用 `Object`，因为 JSON 值可能是字符串、数字、布尔值、对象或数组。`LinkedHashMap` 会保留插入顺序。

**为什么 `unknown` 字段和 getter 标注 `@JsonIgnore`？**

- `@JsonAnySetter`：控制反序列化时如何收集未知属性。
- `@JsonIgnore`：避免 `unknown` 收集容器作为普通属性被序列化出去。

这样内部 Map 可以供 Service 检查，但不会意外变成对外 JSON 的一个普通字段。

#### Jackson 默认未知字段行为的注意事项

不要把“Jackson 默认行为”和“Spring Boot 自动配置后的行为”混为一谈：

- Jackson 2.x 原生 `ObjectMapper` 的 `FAIL_ON_UNKNOWN_PROPERTIES` 默认通常是开启的，遇到无法识别的字段可能抛出 `UnrecognizedPropertyException`。
- Spring Boot 自动配置的 Jackson `ObjectMapper` 通常会关闭该特性，因此普通未知字段可能被忽略。
- 项目也可以通过配置或自定义 ObjectMapper 改变行为。
- `@JsonAnySetter` 则显式提供了未知字段的接收入口，使业务层可以检查这些字段，而不是简单依赖“忽略”或“报错”。

实际项目应以所用 Jackson / Spring Boot 版本和项目配置为准。

#### LinkForge 为什么要捕获未知字段？

根据项目中的设计，Service 会检查未知字段，并通过 `rejectSmuggledAttribution` 拒绝被夹带的归因字段：

| 未知字段类型 | 项目策略 |
|---|---|
| `utm_*` 及其他归因字段 | 返回 400，拒绝请求 |
| 其他无关未知字段 | 静默忽略 |

这样做兼顾了兼容性和业务边界：普通额外字段不一定让接口失败，但客户端不能通过额外字段夹带不允许的统计归因信息。

> [!important] 注意区分两种 UTM 出现位置
> JSON 顶层的 `"utm_source": "wechat"` 是额外 JSON 属性，可能被 `@JsonAnySetter` 捕获并由 Service 拒绝。
>
> `"targetUrl": "https://example.com?utm_source=wechat"` 中的 UTM 则是目标 URL 自身的查询参数，不是额外 JSON 属性。是否允许它，取决于目标网址校验和业务策略。

### 5.3 LocalDateTime 序列化与时区

项目配置示意：

```yaml
spring:
  jackson:
    time-zone: Asia/Shanghai
    serialization:
      write-dates-as-timestamps: false
```

两个配置要分开理解。

**`write-dates-as-timestamps: false`**

要求日期时间使用文本形式序列化，而不是时间戳/数组形式。例如：

```json
{
  "expireAt": "2026-01-01T00:00:00"
}
```

对于 `LocalDateTime`，开启时间戳模式时，Jackson 的 Java Time 支持通常可能输出数组，例如：

```json
[2026, 1, 1, 0, 0, 0]
```

**`time-zone: Asia/Shanghai`**

为 Jackson 的日期时间处理提供 Asia/Shanghai（UTC+8）时区配置。但不能据此认为所有时间类型都会自动变成东八区，也不能认为 `LocalDateTime` 会自动携带 `+08:00`。

`LocalDateTime` 本身不包含时区或 UTC 偏移量：

```java
LocalDateTime time = LocalDateTime.of(2026, 1, 1, 0, 0);
```

它只是一个本地日期时间。通常序列化为：

```text
2026-01-01T00:00:00
```

而不是：

```text
2026-01-01T00:00:00+08:00
```

要区分以下概念：

| 类型/配置 | 含义 |
|---|---|
| `LocalDateTime` | 不带时区的年月日时分秒 |
| `OffsetDateTime` | 日期时间加 UTC 偏移量 |
| `ZonedDateTime` | 日期时间加时区规则 |
| `Instant` | 时间线上的一个瞬间，通常以 UTC 表示 |
| Jackson `time-zone` | Jackson 处理相关日期时间类型时使用的时区配置 |
| JVM 默认时区 | 影响 `LocalDateTime.now()` 等默认时区操作 |
| 数据库会话时区 | 影响数据库时间类型的读写解释，具体依数据库类型而定 |

如果明确需要获取上海时区的当前本地时间，可以写：

```java
LocalDateTime.now(ZoneId.of("Asia/Shanghai"));
```

如果要表示一个可以跨系统精确对应的时间点，应考虑使用 `Instant`、`OffsetDateTime` 等带有明确时间语义的类型，而不是只依赖 `LocalDateTime` 和 Jackson 时区配置。

### 5.4 HTTP 与 MQ 复用 ObjectMapper

如果 HTTP JSON 转换和 RabbitMQ JSON 消息转换分别使用配置不同的 ObjectMapper，可能出现：

- 日期时间格式不一致。
- 某些 Java 类型在一边能转换，在另一边不能转换。
- 生产者和消费者对消息结构的理解不一致。

LinkForge 的 RabbitMQ 配置特意复用应用共享的 ObjectMapper，目的在于统一 HTTP 与 MQ 的 JSON 映射规则，尤其减少 Java 时间类型转换配置不一致的问题。

但要注意：**复用 ObjectMapper 不等于保证消息不会进入 DLQ（Dead Letter Queue，死信队列）。** 消息是否进入 DLQ 还取决于消费者业务异常、反序列化错误、重试策略、ACK/NACK、拒绝策略和死信路由等配置。

### 5.5 Record 作为 DTO

LinkForge 的 `ImportResponse`：

```java
public record ImportResponse(
        int successCount,
        int failureCount,
        List<RowSuccess> successes,
        List<RowFailure> failures) {

    public record RowSuccess(int row, String code) {
    }

    public record RowFailure(int row, String reason) {
    }
}
```

`record` 是 Java 提供的数据载体类型，适合表达创建后通常不再修改的数据。

编译器会为 record 组件生成：

- `private final` 组件字段。
- 以所有组件为参数的构造方法。
- 与组件同名的访问器，例如 `successCount()`，而不是 `getSuccessCount()`。
- 基于组件值的 `equals()`、`hashCode()` 和 `toString()`。

创建和读取示例：

```java
ImportResponse response = new ImportResponse(
    95,
    5,
    successes,
    failures
);

int count = response.successCount();
```

#### 为什么导入结果适合用 record？

CSV 导入结束后，业务层需要返回一份结果报告：总成功数、失败数、成功行详情和失败行详情。它通常是一个只读结果快照，不需要在创建后反复调用 setter 修改，因此 record 很合适。

两个嵌套 record 表达逐行结果：

```java
public record RowSuccess(int row, String code) {}
public record RowFailure(int row, String reason) {}
```

它们比 `Map<String, Object>` 更明确：字段名称和类型在编译期就固定下来，IDE 和编译器能够提供更好的检查。

#### Record 与 Lombok `@Data` 对比

| 比较项 | `record` | Lombok `@Data` 普通类 |
|---|---|---|
| 组件/字段 | `private final` | 普通字段通常可变 |
| 访问器 | `fieldName()` | `getFieldName()` |
| setter | 没有 | 对非 final 字段生成 setter |
| 构造方法 | 自动生成规范构造器 | 按 Lombok 规则生成所需构造器等 |
| `equals/hashCode/toString` | 自动生成 | Lombok 生成 |
| 常见用途 | 不可变数据载体、响应 DTO | 可变 JavaBean、请求 DTO 等 |

项目使用 `@Data` 请求 DTO、record 响应 DTO，是一种合理的风格选择，不是 Spring 强制要求。

> [!note] Record 是浅层不可变
> Record 的组件引用不能重新赋值，但如果组件内部是可变集合，集合内容仍可能被修改：
>
> ```java
> response.successes().add(new RowSuccess(10, "abc"));
> ```
>
> 如果希望列表本身不可修改，可以在紧凑构造器中复制：
>
> ```java
> public ImportResponse {
>     successes = List.copyOf(successes);
>     failures = List.copyOf(failures);
> }
> ```
>
> `List.copyOf()` 返回不可修改的列表副本。它实现的是集合层面的防修改，不代表集合内任意对象都自动深度不可变。

#### Record 能不能使用校验注解？

可以。现代 Jakarta Bean Validation 实现支持在 record 组件上使用适用的约束注解，例如：

```java
public record CreateRequest(
    @NotBlank String targetUrl,
    @Size(min = 4, max = 16) String customCode
) {}
```

然后在 Controller 参数上使用 `@Valid`。因此，不是“record 不能校验”，而是项目根据 DTO 的用途和风格选择了不同写法。

## 6. `consumes` 与 `produces`：HTTP 内容协商

理解这两个属性前，要先区分 HTTP 的两个请求头。

| Header | 含义 | 方向 |
|---|---|---|
| `Content-Type` | 当前请求体实际使用什么媒体类型 | 客户端 → 服务端 |
| `Accept` | 客户端希望接收什么媒体类型 | 客户端告诉服务端 |

记忆方法：

- `Content-Type`：我发送的是什么。
- `Accept`：我希望收到什么。

### 6.1 `consumes`：按请求 Content-Type 匹配

CSV 上传接口：

```java
@PostMapping(
    value = "/import",
    consumes = MediaType.MULTIPART_FORM_DATA_VALUE
)
public ApiResponse<ImportResponse> importCsv(
        @RequestParam("file") MultipartFile file) {
    // ...
}
```

`consumes` 限定该 Controller 方法能够处理的请求媒体类型。这里要求 `multipart/form-data`。

正确请求：

```http
POST /api/links/import
Content-Type: multipart/form-data; boundary=----boundary
```

如果客户端发送不匹配的类型，例如：

```http
POST /api/links/import
Content-Type: application/json
```

通常无法匹配这个 `consumes` 条件，产生 415 Unsupported Media Type（不支持的媒体类型）。这种映射匹配失败时，Controller 方法体不会执行。

### 6.2 `produces`：按客户端 Accept 匹配

假设导出接口：

```java
@GetMapping(
    value = "/export",
    produces = "text/csv"
)
public ResponseEntity<byte[]> export() {
    // 生成并返回 CSV 内容
}
```

`produces` 声明该映射能够产生的响应媒体类型，并参与根据客户端 `Accept` 进行的内容协商。

| 请求 Accept | `produces` | 典型结果 |
|---|---|---|
| `text/csv` | `text/csv` | 匹配成功 |
| `application/json` | `text/csv` | 不匹配，通常 406 |
| `*/*` | `text/csv` | 可匹配 |
| 未显式提供 Accept | `text/csv` | 通常按可接受任意类型处理，可匹配 |

如果客户端只接受 JSON，而 `/export` 明确声明只提供 CSV，Spring MVC 通常返回 406 Not Acceptable（不可接受），映射匹配失败时不会执行这个方法。

### 6.3 为什么导出接口使用 `produces = "text/csv"`？

如果 `/export` 的业务语义就是下载 CSV，那么将响应媒体类型固定为 CSV 能让接口契约更明确：客户端请求 CSV 可以使用，客户端明确只接受 JSON 时则不匹配。

这可以避免同一个导出接口因内容协商而被设计成多种响应表示，除非项目确实希望同时支持 CSV、JSON 等格式。

### 6.4 `produces` 不会自动生成 CSV 或触发下载

`produces = "text/csv"` 只是声明映射的响应媒体类型，并不负责把 Java 对象自动转换成 CSV。CSV 内容仍需由业务代码或专门的转换组件生成。

文件下载通常还会设置：

```http
Content-Type: text/csv
Content-Disposition: attachment; filename="links.csv"
```

| 配置/响应头 | 作用 |
|---|---|
| `produces = "text/csv"` | 声明该映射可产生的媒体类型，参与映射匹配 |
| 响应 `Content-Type: text/csv` | 声明实际响应体的数据格式 |
| `Content-Disposition: attachment` | 告诉浏览器按附件方式处理 |
| `filename="links.csv"` | 提供建议下载文件名 |

### 6.5 匹配失败通常发生在什么时候？

`consumes` 和 `produces` 都是请求映射条件，会参与 HandlerMapping 选择 Controller 方法。

```text
HTTP 请求
   ↓
DispatcherServlet
   ↓
HandlerMapping 匹配路径、HTTP 方法、consumes、produces
   ├─ 映射条件不匹配 → 415 / 406 等错误处理
   └─ 映射成功
          ↓
      参数绑定和校验
          ↓
      Controller 方法体
          ↓
      返回值处理和 HttpMessageConverter
```

> [!warning] 关于 406 的一个细节
> 当 `Accept` 与 `produces` 映射条件不匹配时，通常在映射选择阶段就无法选中该方法，因此方法体不执行。
>
> 但 406 不只可能发生在映射选择阶段：如果 Controller 方法已经执行，返回对象也已产生，而后续没有合适的 `HttpMessageConverter` 能按客户端要求写出响应，也可能在响应写出阶段产生 406。因此，不能把所有 406 都简单理解成“方法体一定没执行”。

## 7. 关键概念速查表

### 7.1 参数绑定与校验

| 注解/类型 | 核心作用 | 典型位置 |
|---|---|---|
| `@RequestBody` | 请求体转换为 Java 对象 | JSON Body |
| `@RequestHeader` | 读取 HTTP 请求头 | Header |
| `@RequestParam` | 读取查询参数或表单参数 | Query / Form / Multipart |
| `@PathVariable` | 读取 URL 路径变量 | Path |
| `@Valid` | 触发 Bean Validation | DTO 参数 |
| `MultipartFile` | 表示上传文件 | Multipart Part |
| `HttpServletRequest` | 获取当前 HTTP 请求上下文 | Controller 方法参数 |

### 7.2 HTTP 请求映射和响应

| 注解/类型 | 核心作用 |
|---|---|
| `@GetMapping` | 映射 GET 请求 |
| `@PostMapping` | 映射 POST 请求 |
| `consumes` | 按请求 `Content-Type` 限定可接收媒体类型 |
| `produces` | 按客户端 `Accept` 限定可产生媒体类型 |
| `ResponseEntity<T>` | 控制响应状态码、响应头和响应体 |
| `Location` | 重定向目标地址所在的响应头 |
| `Content-Disposition` | 指示浏览器如何处理响应内容，如附件下载 |

### 7.3 Jackson 与 DTO

| 概念 | 核心作用 |
|---|---|
| Jackson | Java JSON 处理库 |
| `ObjectMapper` | JSON 与 Java 对象映射的核心入口 |
| `HttpMessageConverter` | Spring MVC 的 HTTP 消息转换机制 |
| `@JsonAnySetter` | 接收无法映射到普通属性的 JSON 字段 |
| `@JsonIgnore` | 忽略指定属性的常规 JSON 映射 |
| `LocalDateTime` | 不含时区的本地日期时间 |
| `record` | 适合承载不可重新赋值的数据组件 |
| Lombok `@Data` | 为常规 Java Bean 生成 getter、setter 等方法 |

### 7.4 本次学习应形成的整体认识

1. **参数绑定与业务校验是两回事**：Spring MVC 负责从 HTTP 请求中取值并转换类型；Bean Validation 和 Service 负责判断数据是否合法、业务是否允许。
2. **Controller 映射注解也是 HTTP 契约**：不仅是路径路由，还能声明请求方法、请求媒体类型和响应媒体类型。
3. **幂等性不是 Header 自动带来的能力**：Key 只是标识，必须配套持久化、并发控制、请求指纹和状态处理。
4. **Jackson 与 ObjectMapper 不是二选一**：Jackson 是库，ObjectMapper 是其中执行对象映射的核心类，Spring MVC 通过消息转换器自动使用它。
5. **时间类型需要明确语义**：`LocalDateTime` 没有时区；Jackson 的时区配置不能替代应用、JVM、数据库之间的时间约定。
6. **DTO 应按用途设计**：可变请求 DTO 可以使用普通类；只读响应结果适合考虑 record，但 record 是浅层不可变。

---

## 延伸阅读与下一步源码定位

建议结合 LinkForge 源码继续验证以下位置：

- `CreateShortLinkRequest.java`：查看未知字段捕获、字段校验注解和 DTO 定义。
- `ShortLinkService.create(...)`：查看 `unknown` Map 如何被检查，以及幂等性 Key 如何处理。
- `ShortLinkService.importCsv(...)`：查看文件读取、CSV 解析、逐行校验和幂等性逻辑。
- `ShortLinkController.render(...)`：确认短链接跳转最终使用的状态码、响应头和响应体。
- `ShortLinkService.resolveForGet(...)`：确认短码解析、有效性判断、访问统计和请求上下文使用方式。
- `application.yml`：确认 Jackson 的日期时间配置。
- `RabbitMqConfig`：确认 MQ 消息转换器是否复用 Spring 容器中的 ObjectMapper。
- `ImportResponse.java`：查看 record 响应 DTO 的具体组件结构。
- `/export` 对应的 Controller 方法：确认 `produces`、响应 `Content-Type` 和 `Content-Disposition` 的实际设置。

> [!tip] 阅读源码时的习惯
> 对于“从命名推断”的逻辑（例如 `render(..., true)` 中的 `true`），不要直接把推断当成事实。继续查看方法定义、调用链和测试用例，才能确定实际行为。
