---
title: Spring Boot 中的反射与动态代理
aliases:
  - Java 反射与 Spring Bean 管理
tags:
  - Java
  - SpringBoot
  - 反射
  - 动态代理
  - AOP
  - IoC
  - DI
created: 2026-11-02
---

# Spring Boot 中的反射与动态代理

> [!abstract] 核心结论
> **反射是 Java 提供的运行时机制，允许程序动态获取类的信息，并创建对象、访问属性、调用方法。** Spring 使用反射等技术实现 Bean 的实例化、依赖注入和方法调用等能力。日常业务开发通常不需要自己写反射代码，而是通过 Spring 的注解和容器间接使用这些能力。

## 1. 反射是什么？

普通 Java 代码通常在编写时就明确了要使用的类、构造方法和方法，例如：

```java
UserService service = new UserService();
service.sayHello();
```

反射则允许程序在**运行期间**再决定要操作哪个类、哪个属性或哪个方法。即使编写代码时不知道目标类的具体类型，也可以根据运行时获得的类型信息进行操作。

反射常见的用途：

- 根据类名动态获取类信息或创建对象。
- 检查类、方法、字段上是否存在某个注解。
- 读取或修改对象的字段。
- 动态查找并调用方法。
- 为框架实现对象映射、依赖注入、序列化等通用能力。

### 1.1 反射的四个核心类型

| 类型 | 主要作用 | 常见 API |
|---|---|---|
| `Class` | 表示类在运行时的类型信息 | `getName()`、`getSuperclass()`、`getDeclaredFields()` |
| `Constructor` | 描述构造方法，并可用于创建对象 | `getDeclaredConstructor()`、`newInstance()` |
| `Field` | 描述字段，可读取或设置对象属性 | `getDeclaredField()`、`get()`、`set()` |
| `Method` | 描述方法，可动态调用方法 | `getDeclaredMethod()`、`invoke()` |

每个被 JVM 加载的类都有对应的 `Class` 对象。它不是该类创建出来的业务对象，而是描述该类的运行时类型信息。

### 1.2 一个简化的反射示例

```java
Class<?> clazz = Class.forName("com.example.UserService");

// 获取无参构造方法并创建对象
Constructor<?> constructor = clazz.getDeclaredConstructor();
Object instance = constructor.newInstance();

// 获取并调用方法
Method method = clazz.getDeclaredMethod("sayHello");
method.invoke(instance);
```

访问字段也可以通过 `Field` 完成：

```java
Field field = clazz.getDeclaredField("name");
field.setAccessible(true); // 尝试开放常规 Java 访问检查
field.set(instance, "张三");
Object value = field.get(instance);
```

注意：`setAccessible(true)` 并不意味着可以无条件突破所有访问限制。Java 模块系统等机制仍可能限制跨模块访问。

## 2. Spring 为什么需要反射？

Spring 的目标之一是管理对象，而不是要求开发者手动创建和连接所有对象。

例如：

```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
}
```

开发者只声明：

- `UserService` 交给 Spring 管理；
- `userRepository` 需要由 Spring 注入依赖。

Spring 则需要在运行期间分析类的信息、识别注解、创建对象、解析依赖，并把依赖放入对象中。由于 Spring 是通用框架，并不提前知道每个项目有哪些业务类，因此需要能够动态检查和操作类的机制，反射就是其中的重要技术之一。

可以这样区分：

- **IoC（控制反转）**：一种设计思想，对象的创建和管理交给容器。
- **DI（依赖注入）**：IoC 的一种实现方式，把对象需要的依赖提供给它。
- **反射**：实现上述能力时可能使用的底层技术手段。

IoC 不等于反射，DI 也不等于反射。

## 3. Spring 管理 Bean 时，反射参与了哪些环节？

下面是一个概念化的 Bean 管理流程。实际 Spring 内部还包含依赖排序、作用域、循环依赖处理、各种后置处理器和代理创建等细节。

```mermaid
flowchart TD
    A[Spring Boot 启动] --> B[扫描组件、读取注解元数据]
    B --> C[注册 BeanDefinition]
    C --> D[实例化 Bean]
    D --> E[解析依赖并注入]
    E --> F[初始化与 Bean 后置处理]
    F --> G{是否需要 AOP 代理?}
    G -- 是 --> H[创建代理对象]
    G -- 否 --> I[使用原始 Bean]
    H --> J[Bean 可供容器使用]
    I --> J
```

### 3.1 组件扫描与注解识别

例如 `@Component`、`@Service`、`@Repository`、`@Controller` 等注解可以标记组件。

Spring 需要读取类上的注解信息，判断它是否是组件候选对象。这里有一个重要细节：**组件扫描并不是简单地把所有类加载进 JVM，再逐个通过反射检查。** Spring 通常会利用 ASM 等字节码元数据读取技术分析 `.class` 文件中的类名、注解等信息，尽量避免为了扫描而提前加载所有类。

识别出候选组件后，Spring 会形成并注册对应的 Bean 定义。

### 3.2 BeanDefinition：Bean 的定义信息

`BeanDefinition` 可以理解为创建 Bean 的说明信息，而不是 Bean 实例本身。它描述了 Bean 的类型、作用域、是否懒加载、构造参数等元数据。

- `BeanDefinition`：对象的“说明书”。
- Bean 实例：根据定义创建出来的对象。

Spring 可以先注册定义，再在合适的时机创建实例。

### 3.3 实例化 Bean

Spring 根据 Bean 定义选择合适的实例化方式。对于普通类，过程可能涉及构造方法解析和反射调用。

例如，某个 Service 需要通过构造方法接收 Repository：

```java
@Service
public class UserService {
    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

Spring 会解析构造方法需要的参数，找到对应的 `UserRepository` Bean（必要时先创建它），再调用构造方法创建 `UserService`。真实过程由 Spring 的 BeanFactory 和实例化策略负责，并不只是简单执行一段 `Constructor.newInstance()`。

### 3.4 依赖注入：字段注入示例

对于字段注入：

```java
@Autowired
private UserRepository repository;
```

Spring 需要找到对应的依赖对象，再将它设置到字段中。概念上类似：

```java
Field field = UserService.class.getDeclaredField("repository");
field.setAccessible(true);
field.set(userService, repositoryBean);
```

Spring 中负责处理 `@Autowired`、`@Value` 等注解的重要组件是 `AutowiredAnnotationBeanPostProcessor`。它会识别注入点、解析依赖，并完成相应的注入工作；字段访问等环节会使用反射相关能力。

**补充：** 构造器注入同样需要 Spring 解析参数并调用构造方法，但不需要在对象创建后通过反射修改私有字段。业务开发中通常优先推荐构造器注入，因为依赖明确，可以使用 `final`，也更方便测试。

### 3.5 初始化与后置处理

Bean 创建和依赖填充后，Spring 还会执行初始化回调，并调用 `BeanPostProcessor` 等扩展点。某些后置处理器可能进一步包装 Bean，例如为它创建 AOP 代理。

## 4. 反射、动态代理、注解与 AOP 的关系

这些概念经常一起出现，但它们不是同一种东西。尤其要区分**反射**和**动态代理**：反射让程序能够在运行时检查、操作类和对象；动态代理则让程序能够创建一个代理对象，在调用目标方法时插入额外逻辑。

| 概念 | 本质 | 主要作用 |
|---|---|---|
| 反射 | Java 运行时机制 | 动态获取和操作类、字段、构造方法、方法 |
| 注解 | 元数据标记 | 向框架提供额外信息，例如组件标记、注入点、事务规则 |
| IoC | 设计思想 | 对象的创建和管理交给容器 |
| DI | IoC 的一种实现方式 | 将依赖提供给对象 |
| 动态代理 | 运行时代理技术 | 通过代理对象拦截调用，在目标方法前后增加逻辑 |
| AOP | 编程思想及框架能力 | 将事务、日志、权限等横切逻辑与业务逻辑分离 |

### 4.1 什么是动态代理？

先看一个没有代理的普通调用：

```java
UserService userService = new UserService();
userService.createUser();
```

调用者直接调用目标对象的方法。如果现在想在每次 `createUser()` 执行前后都记录日志，或者统一检查权限、开启事务，就必须修改业务代码，或者在每个调用位置重复编写这些逻辑。

**动态代理的思路是：不直接把目标对象交给调用者，而是创建一个代理对象。调用者调用代理对象的方法，代理对象先执行附加逻辑，再决定是否、何时调用真正的目标对象。**

```mermaid
flowchart TD
    A[调用者] --> B[代理对象]
    B --> C[执行前置逻辑：日志、事务等]
    C --> D[调用目标对象的方法]
    D --> E[执行后置逻辑：提交、记录结果等]
    E --> F[返回结果给调用者]
```

可以把代理理解为“代办窗口”：调用者把请求交给代理，代理在转交给真正办事的人之前或之后，完成一些统一处理。

### 4.2 JDK 动态代理

JDK 自带动态代理能力，核心 API 是：

- `java.lang.reflect.Proxy`：创建代理对象。
- `InvocationHandler`：定义代理对象收到方法调用时应该执行什么逻辑。
- `Method`：描述本次被调用的接口方法。

JDK 动态代理要求目标类型实现接口。下面是一个简化示例：

```java
// 代理所依据的接口
public interface UserService {
    void createUser(String name);
}

// 真正执行业务的目标对象
public class UserServiceImpl implements UserService {
    @Override
    public void createUser(String name) {
        System.out.println("创建用户：" + name);
    }
}
```

创建代理：

```java
UserService target = new UserServiceImpl();

UserService proxy = (UserService) Proxy.newProxyInstance(
    UserService.class.getClassLoader(),
    new Class<?>[]{UserService.class},
    (proxyObject, method, args) -> {
        System.out.println("方法执行前：记录日志");
        try {
            // 调用目标对象上真正的方法
            return method.invoke(target, args);
        } finally {
            System.out.println("方法执行后：完成收尾工作");
        }
    }
);

// 调用的是代理对象，不是直接调用 target
proxy.createUser("张三");
```

调用过程可以拆成四步：

1. `Proxy.newProxyInstance(...)` 根据接口创建代理对象。
2. 调用者调用 `proxy.createUser(...)`。
3. 代理对象把本次调用转交给 `InvocationHandler`，其中包含被调用的 `Method` 和参数 `args`。
4. 处理器执行附加逻辑，并通过 `method.invoke(target, args)` 调用目标对象的方法。

这里也能看到反射与动态代理的联系：上面的 `method.invoke(...)` 使用了反射进行方法调用；但**创建代理对象是动态代理机制，不等于反射**。

### 4.3 CGLIB 代理

JDK 动态代理以接口为基础。如果一个类没有实现接口，Spring 也可以使用基于子类的代理方式。CGLIB 通过生成目标类的子类，并重写可拦截的方法来实现代理。

| 对比项 | JDK 动态代理 | CGLIB 代理 |
|---|---|---|
| 主要方式 | 创建实现目标接口的代理对象 | 生成目标类的子类作为代理 |
| 是否要求接口 | 是 | 否 |
| 关键机制 | `Proxy`、`InvocationHandler` | 字节码生成、方法拦截 |
| 典型限制 | 代理类型以接口为边界 | `final` 类不能被继承，`final` 方法不能被子类重写拦截；私有方法也不能通过重写实现拦截 |

因此，CGLIB 并不是“另一种反射”。它主要依赖字节码生成技术来构造子类代理。Spring AOP 可以根据配置和目标类型选择代理策略；具体项目采用哪种方式，应结合 Spring 配置和目标类情况判断。

### 4.4 Spring AOP 与 `@Transactional`

AOP 是把日志、事务、权限校验等横切逻辑从业务代码中分离出来的一种编程方式。Spring AOP 通常通过代理实现这一能力。

例如：

```java
@Service
public class UserService {

    @Transactional
    public void createUser() {
        // 保存用户
        // 保存用户资料
    }
}
```

可以把调用过程理解为：

```mermaid
sequenceDiagram
    participant C as 调用者
    participant P as Spring 代理对象
    participant T as 事务拦截器
    participant S as UserService 目标对象
    C->>P: createUser()
    P->>T: 进入事务拦截逻辑
    T->>T: 开启事务
    T->>S: 调用目标方法
    S-->>T: 返回结果或抛出异常
    T->>T: 根据结果提交或回滚
    T-->>C: 返回结果或传播异常
```

这里各自的职责是：

- `@Transactional`：声明方法需要事务语义，是框架读取的元数据。
- Spring AOP：提供代理增强能力。
- 事务拦截器：在方法调用前后执行事务处理。
- 动态代理：让调用先经过拦截逻辑，再到达目标对象。

注意几个常见边界：

1. **代理对象与目标对象不是同一个角色。** 调用者拿到的可能是代理对象；代理对象再把调用交给目标对象。
2. **同类内部调用通常绕过代理。** 例如 `this.otherMethod()` 是目标对象内部直接调用，不会重新经过 Spring 代理，因此另一个方法上的 `@Transactional` 等代理增强可能不生效。
3. **不是所有方法都能被代理增强。** 例如基于 CGLIB 的代理无法重写 `final` 方法；Spring AOP 也不是任意字节码位置都能拦截。
4. `@Transactional` 的实际生效还取决于事务管理器、代理是否建立、调用方式和事务配置，不能仅凭注解存在就断定事务一定生效。

### 4.5 反射与动态代理的区别

| 比较 | 反射 | 动态代理 |
|---|---|---|
| 核心问题 | 运行时如何知道并操作一个类或对象？ | 如何让调用先经过一个可增强的代理对象？ |
| 常见 API / 技术 | `Class`、`Field`、`Method`、`Constructor` | JDK `Proxy`、`InvocationHandler`、CGLIB |
| 典型用途 | 动态创建对象、读写属性、调用方法 | 事务、日志、权限等方法拦截与增强 |
| 两者关系 | 可以参与代理调用中的方法执行 | 可以结合反射，但代理生成不等于反射 |

简要记忆：**反射解决“动态地检查和操作对象”；动态代理解决“在对象调用前后插入一层处理”。**

### 4.6 `@Bean` 方法与 Spring MVC 请求处理

`@Bean` 方法：

```java
@Configuration
public class AppConfig {
    @Bean
    public UserService userService() {
        return new UserService();
    }
}
```

Spring 会解析配置类中的 `@Bean` 方法，并调用方法取得 Bean 实例。方法解析和调用可能涉及反射等机制；实际行为还受到配置类增强、Bean 作用域和容器管理规则的影响。

Spring MVC 请求处理：

对于 `@GetMapping`、`@PostMapping` 等控制器方法，Spring MVC 会建立 URL 与处理方法之间的映射。请求到来后，`DispatcherServlet` 协调查找对应的 `HandlerMethod`，再经过参数解析、方法调用和返回值处理等流程完成请求。这里会用到注解元数据分析和方法调用机制，反射是相关底层技术之一。

## 5. LinkForge 中的例子：Mapper 接口为什么能注入？

项目中可能有类似代码：

```java
@Mapper
public interface ShortLinkMapper extends BaseMapper<ShortLink> {
}
```

接口不能直接通过 `new` 实例化，但 MyBatis-Spring 会为 Mapper 接口创建代理对象，并将其注册到 Spring 容器。于是 Service 可以通过构造器注入它：

```java
@Service
public class ShortLinkService {
    private final ShortLinkMapper mapper;

    public ShortLinkService(ShortLinkMapper mapper) {
        this.mapper = mapper;
    }
}
```

调用 `mapper.selectById(...)` 时，实际接收调用的是 Mapper 代理，再由 MyBatis 处理映射和 SQL 执行。

这里涉及多个组件的分工：

- Spring：管理 Bean、解析依赖并完成注入。
- MyBatis-Spring：创建并注册 Mapper 代理。
- MyBatis：处理 Mapper 方法与 SQL 映射、执行数据库操作。
- 反射等机制：参与框架对类型、方法、注解和对象属性的分析与操作。

## 6. 正常业务开发需要自己使用反射吗？

通常不需要。

### 业务开发中

大多数时候直接创建对象、调用方法，或者使用 Spring 注入的 Bean 即可：

```java
userService.createUser();
```

开发者使用的是 Spring 封装好的能力，Spring 在内部间接使用反射等机制。

### 框架和通用工具开发中

如果要编写能够处理任意类型对象的通用程序，反射就很有价值。例如：

- 通用对象打印器：读取任意对象的字段和值。
- 序列化工具：把 Java 对象转换为 JSON。
- ORM 框架：根据实体类信息映射数据库字段。
- 测试框架：发现并执行测试方法。
- 依赖注入框架：分析类的依赖并创建对象。

因此，反射是更偏向框架、工具库和基础设施开发的能力，而不是日常业务代码必须频繁使用的工具。

## 7. 反射的代价与限制

1. **额外开销：** 反射调用通常比直接调用涉及更多运行时检查和处理。不过现代 JVM 对反射也有优化，不能简单认为反射一定会成为业务性能瓶颈。
2. **编译期检查较弱：** 通过字符串查找方法或字段时，名称写错可能直到运行期才暴露，例如 `NoSuchMethodException`。
3. **可读性和维护成本：** 反射代码比普通方法调用更间接，过度使用会增加理解成本。
4. **封装性风险：** 强行访问私有字段可能破坏对象自身的不变量和封装边界。
5. **模块访问限制：** Java 模块系统可能阻止对其他模块内部成员的深度反射访问。

原则：业务代码优先使用普通 Java 语法和明确的依赖关系；只有在确实需要动态、通用处理能力时，才考虑直接使用反射。

## 8. 学习要求与源码入口

对于 Spring Boot 初学者，建议达到“理解原理、能读懂常见用法”的程度，不必一开始研究 JVM 如何优化反射调用。

| 知识点 | 建议掌握程度 |
|---|---|
| 反射的定义和用途 | 能解释运行时动态获取和操作类信息 |
| `Class`、`Field`、`Method`、`Constructor` | 知道各自用途，能读懂常见 API |
| 反射与注解的关系 | 理解框架如何读取注解元数据 |
| 反射与 IoC/DI 的关系 | 能解释 Spring 如何创建 Bean、注入依赖 |
| 动态代理与 AOP | 能区分反射和代理，理解事务增强的大致流程 |
| 反射底层实现和性能优化 | 暂时作为进阶内容 |

后续阅读 Spring Framework 源码时，可以关注：

| 类 / 接口 | 关注点 |
|---|---|
| `ClassPathScanningCandidateComponentProvider` | 组件扫描 |
| `MetadataReader` | 读取类元数据 |
| `BeanDefinition` | Bean 定义信息 |
| `DefaultListableBeanFactory` | Bean 注册与依赖查找 |
| `AbstractAutowireCapableBeanFactory` | Bean 实例化、属性填充和初始化等流程 |
| `AutowiredAnnotationBeanPostProcessor` | 处理 `@Autowired` 等注解 |
| `BeanPostProcessor` | Bean 初始化前后的扩展处理 |
| `JdkDynamicAopProxy` / `CglibAopProxy` | AOP 代理实现 |

## 9. 最后总结

- **普通 Java 开发：** 直接操作已知类型的对象，通常不需要手写反射。
- **框架开发：** 需要在不知道业务类具体结构的情况下，动态分析和操作对象，因此会使用反射等机制。
- **Spring：** 通过注解元数据、BeanDefinition、BeanFactory、后置处理器和代理等机制管理 Bean；反射是其中的重要底层技术之一，但不是全部。
- **动态代理：** 通过代理对象拦截方法调用，为业务方法增加事务、日志等逻辑；JDK 动态代理基于接口，CGLIB 通过生成子类实现。
- **学习重点：** 不必把反射当成每天都要使用的 API，而要理解它为什么能让 Spring 自动创建对象、注入依赖和调用方法。

> [!tip] 一句话记忆
> **业务代码直接使用对象；框架利用反射等机制动态管理对象，并可通过代理拦截调用、增强行为。**
