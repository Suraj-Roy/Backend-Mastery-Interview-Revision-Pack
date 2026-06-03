# Module 12 — Spring Core

---

## 1. CORE REFRESHER

### IoC and Dependency Injection
**Inversion of Control (IoC)** is a design principle: instead of your code creating its own dependencies, an external container creates them and provides them to your code. Control over object creation is *inverted* — it moves from the object itself to the container.

**Dependency Injection (DI)** is the primary mechanism Spring uses to implement IoC. The container reads the application configuration (annotations, XML, Java config), constructs objects, resolves their dependencies, and injects those dependencies before handing the objects to you.

The critical distinction: without IoC, `OrderService` creates its own `PaymentGateway`. With IoC, the container creates both and gives `PaymentGateway` to `OrderService`. `OrderService` declares *what it needs*, not *how to get it*.

```java
// Without IoC: OrderService controls its own dependency
public class OrderService {
    private PaymentGateway gateway = new StripeGateway(); // tightly coupled
}

// With IoC/DI: container injects the dependency
@Service
public class OrderService {
    private final PaymentGateway gateway;

    public OrderService(PaymentGateway gateway) {  // Spring injects this
        this.gateway = gateway;
    }
}
```

### ApplicationContext and BeanFactory
**BeanFactory** — the basic IoC container interface. Lazy: beans are instantiated on first `getBean()` call. Minimal features. In modern development, never used directly.

**ApplicationContext** — extends BeanFactory; the container you actually use. Key additions over BeanFactory:
- Eager initialization of singleton beans at startup.
- `ApplicationEvent` publishing and listener support.
- `MessageSource` (i18n).
- `BeanFactoryPostProcessor` and `BeanPostProcessor` auto-detection.
- AOP auto-proxy support.
- Annotation-based configuration support.

Common implementations:
- `AnnotationConfigApplicationContext` — pure Java config (`@Configuration` classes).
- `AnnotationConfigServletWebServerApplicationContext` — used by Spring Boot web apps.
- `ClassPathXmlApplicationContext` — legacy XML config.

In Spring Boot, `SpringApplication.run()` creates and refreshes the ApplicationContext automatically. You never call `new ApplicationContext(...)` directly.

### Bean Lifecycle (Full Sequence)
This is a favourite Senior interview question. Know every step.

```
1.  Instantiation          — Constructor called (or factory method)
2.  Populate Properties    — @Autowired fields/setters, @Value injected
3.  BeanNameAware          — setBeanName(String name)
4.  BeanFactoryAware       — setBeanFactory(BeanFactory factory)
5.  ApplicationContextAware — setApplicationContext(ctx)
6.  BeanPostProcessor.postProcessBeforeInitialization() — all BPPs, before init
7.  @PostConstruct         — custom init logic (JSR-250; preferred)
    InitializingBean.afterPropertiesSet() — legacy interface
    init-method attribute  — XML/Java config equivalent
8.  BeanPostProcessor.postProcessAfterInitialization() — all BPPs, after init
    (this is where AOP proxies are created)
--- Bean is now in use ---
9.  @PreDestroy            — called on context shutdown (singleton only)
    DisposableBean.destroy() — legacy interface
    destroy-method attribute
```

Key points:
- `@PostConstruct` and `@PreDestroy` are the recommended approach in modern Spring.
- AOP proxies are created in step 8 (postProcessAfterInitialization) by `AbstractAutoProxyCreator`, a BeanPostProcessor. This is why calling a self-method from within a bean bypasses the proxy.
- `@PreDestroy` is NOT called for prototype beans — the container does not manage their full lifecycle.

### Bean Scopes
| Scope | One instance per | Notes |
|---|---|---|
| `singleton` (default) | ApplicationContext | NOT the JVM Singleton pattern (see below) |
| `prototype` | `getBean()` call | New instance each time; container does not manage destroy |
| `request` | HTTP request | Web contexts only |
| `session` | HTTP session | Web contexts only |
| `application` | ServletContext lifetime | Web contexts only |
| `websocket` | WebSocket session | Web contexts only |

**Singleton in Spring vs Singleton Pattern**: Spring's singleton scope means one instance *per ApplicationContext*. If you create two ApplicationContexts (e.g., in tests), each has its own instance. The JVM Singleton Pattern (static instance, private constructor) is a JVM-wide guarantee. These are different things. Spring singletons are also NOT thread-safe by default — if your singleton bean holds mutable state accessed by multiple threads, you must synchronize it.

### The Singleton-injecting-Prototype Trap
A prototype bean injected into a singleton bean is only injected ONCE — at the singleton's initialization time. From that point, the singleton always uses the same prototype instance, defeating the purpose of prototype scope.

Solutions:
1. **`ApplicationContext.getBean()`** — inject the context and call getBean on each use (breaks IoC purity).
2. **`ObjectProvider<T>`** (preferred) — inject `ObjectProvider<PrototypeBean>` and call `.getObject()` each time needed; lazy and clean.
3. **`@Lookup` method injection** — Spring overrides the annotated method to return a new instance from the context each time.
4. **Scoped proxy** — `@Scope(value = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)` — the injected reference is a proxy that dispatches to a new instance on each invocation.

### Injection Styles: Constructor vs Setter vs Field
**Constructor injection** (recommended):
- Dependencies are declared final; the object is always fully initialized.
- Immutability: the object cannot be constructed in a partial state.
- Makes dependency requirements explicit.
- Enables immediate detection of circular dependencies at startup (rather than at runtime).
- As of Spring 4.3: if there is only one constructor, `@Autowired` is optional.

**Setter injection**:
- Optional dependencies that have defaults.
- Allows re-injection after construction (reconfiguration scenarios).
- Object can exist in partially-constructed state between construction and setting.

**Field injection** (`@Autowired` directly on a field):
- Concise but considered bad practice.
- Cannot make fields final.
- Makes it impossible to inject without Spring's container (breaks unit tests — you must use a Spring test or reflection to inject).
- Hides dependencies — they are not visible in the constructor signature.
- Spring's own documentation discourages it.

### @Component vs @Bean
| | `@Component` (+ stereotypes) | `@Bean` |
|---|---|---|
| Placed on | Class | Method inside a `@Configuration` class |
| Spring discovers via | Component scan | `@Configuration` class registration |
| Controls instantiation? | No (Spring calls the constructor) | Yes (you write the factory code) |
| Use for third-party classes? | No (you can't annotate classes you don't own) | Yes |
| Typical use | Your own service/repo/controller classes | SDK clients, DataSource, ObjectMapper, custom beans |

Stereotypes that are specializations of `@Component`: `@Service`, `@Repository`, `@Controller`, `@RestController`. They are functionally equivalent to `@Component` for most purposes, but carry semantic meaning and enable additional behavior (`@Repository` enables exception translation, `@Controller` maps request handlers).

### @Qualifier and @Primary
When multiple beans of the same type exist in the context, Spring cannot inject by type alone — it throws `NoUniqueBeanDefinitionException`.

- `@Primary` — marks one bean as the default choice when no qualifier is specified. Applied at the bean definition.
- `@Qualifier("beanName")` — injected at the injection point; selects a specific bean by name. Overrides `@Primary`.

### Circular Dependency Handling
A circular dependency (A needs B, B needs A) is a design smell that should be resolved by redesign (extracting a third component, introducing an event, etc.).

**With constructor injection**: Spring detects the cycle at startup and throws `BeanCurrentlyInCreationException` immediately. This is the correct behavior — fail fast.

**With field/setter injection**: Spring's `@Lazy` can break a cycle by deferring initialization of one bean. Do not treat this as a fix — treat it as a signal to restructure.

**In Spring Boot 2.6+**: circular dependencies via constructor injection fail by default. Field/setter circular dependencies also fail by default in Spring Boot 2.6+ (introduced `spring.main.allow-circular-references=true` flag to re-enable for legacy code, but this is a workaround, not a solution).

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**What is IoC and how is DI different?**
"IoC is the principle: instead of an object controlling how it gets its own dependencies, that control is handed to an external container. Dependency Injection is the specific technique Spring uses to implement it — the container looks at what a class declares it needs (through the constructor, setters, or field annotations), creates those dependencies, and injects them. The class just declares what it depends on; it never calls `new` on its dependencies."

**What is the difference between BeanFactory and ApplicationContext?**
"BeanFactory is the low-level interface — it can create beans on demand. ApplicationContext is a superset: it initializes all singleton beans eagerly at startup, supports event publishing, BeanPostProcessors, AOP, and message sources. In practice you never use BeanFactory directly; ApplicationContext is the container in every real Spring application."

**Why is constructor injection preferred over field injection?**
"Constructor injection lets you make fields final, so the object is fully initialized the moment the constructor returns — there's no window where it's only partially configured. It also makes dependencies visible in the class's public contract, which means you can instantiate the class in a plain unit test without Spring. Field injection hides the dependencies, prevents final fields, and forces you to use reflection or a Spring test runner just to create an instance. Spring's own documentation recommends constructor injection."

**What is the singleton-prototype injection trap?**
"If you inject a prototype bean into a singleton, Spring injects it once when the singleton is created. After that, the singleton always holds the same prototype instance — you effectively get singleton behavior. To actually get a new prototype instance each time, you inject an ObjectProvider and call getObject() on it, or use a scoped proxy, or annotate a @Lookup method that Spring will override to call the container on each invocation."

**Explain the bean lifecycle, particularly the role of BeanPostProcessors.**
"Spring instantiates the bean, injects its dependencies, then runs the Aware callbacks. Before any init methods run, every BeanPostProcessor in the context gets a chance to wrap or replace the bean via postProcessBeforeInitialization. Then init methods run (@PostConstruct, afterPropertiesSet, init-method). Then postProcessAfterInitialization runs — this is the step where Spring creates AOP proxies. So by the time a bean is returned to you from the context, it may already be wrapped in a proxy. That proxy is what gets stored in the context and injected elsewhere."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is a Spring bean?**
A bean is any object whose lifecycle — creation, dependency injection, initialization, and destruction — is managed by the Spring IoC container. You declare a class as a bean through annotation (`@Component` and its stereotypes), a `@Bean` factory method, or XML configuration. The container then instantiates and manages it according to its defined scope and lifecycle callbacks.

**[Junior] Q2: What does @Autowired do?**
`@Autowired` tells the Spring container to inject a dependency at the annotated point. Spring resolves the dependency by type: it looks in the ApplicationContext for a bean of the matching type and injects it. If multiple matching beans exist, it additionally tries to match by name. `@Autowired` can be placed on a constructor (recommended), a setter, or a field. On a single-constructor class in Spring 4.3+, it is implicit and can be omitted.

**[Junior] Q3: What is the default scope of a Spring bean?**
Singleton — one instance per ApplicationContext. This means the same object is returned every time `getBean()` is called for that bean, and it is injected into every other bean that depends on it.

**[Junior] Q4: What is the difference between @Component, @Service, and @Repository?**
All three are specializations of `@Component` and are detected by component scanning. `@Service` indicates a business service layer class (semantics only). `@Repository` additionally enables Spring's persistence exception translation — Spring wraps vendor-specific exceptions (e.g., `PSQLException`) into Spring's `DataAccessException` hierarchy. `@Controller` marks an MVC controller class and enables request mapping. Functionally, they all register a bean with the container.

**[Junior] Q5: What is @Configuration and how is it different from @Component?**
`@Configuration` marks a class as a source of `@Bean` factory method definitions. It is also a `@Component` (it gets scanned), but it has special CGLIB-proxy behavior: calls to `@Bean` methods from within the same `@Configuration` class are intercepted by the proxy and return the existing singleton bean from the context rather than creating a new instance. This is called "full" configuration mode. A plain `@Component` class with `@Bean` methods runs in "lite" mode — no proxy, so each call to a `@Bean` method creates a new instance.

**[Mid] Q6: Walk through the full bean lifecycle.**
See Section 1 (Bean Lifecycle). Key sequence: instantiation → property population → Aware callbacks → BPP.beforeInit → @PostConstruct → BPP.afterInit (AOP proxies here) → in-use → @PreDestroy (context shutdown, singleton only).

**[Mid] Q7: You inject a prototype bean into a singleton. What happens and how do you fix it?**
The prototype bean is injected once at singleton initialization. All subsequent uses of the singleton use that same instance — prototype semantics are lost. Fix: inject `ObjectProvider<PrototypeBean>` and call `.getObject()` on each use. Alternatively, use `@Scope(proxyMode = ScopedProxyMode.TARGET_CLASS)` on the prototype bean definition — the injected reference becomes a proxy that fetches a new instance from the context on each method call.

**[Mid] Q8: What is the difference between @Primary and @Qualifier?**
`@Primary` is a bean-level annotation that designates one bean as the default candidate when there are multiple beans of the same type. `@Qualifier` is used at the injection point to specify exactly which bean to inject by name. `@Qualifier` takes precedence over `@Primary`. If you have `StripeGateway` (primary) and `PayPalGateway`, injecting `PaymentGateway` without a qualifier gives you Stripe; `@Qualifier("payPalGateway")` gives you PayPal.

**[Mid] Q9: What happens when a circular dependency exists between two beans with constructor injection?**
Spring throws `BeanCurrentlyInCreationException` at startup. The container cannot create A because it needs B, which it also cannot create because it needs A. Spring detects this cycle and fails fast. This is the correct behavior — a circular dependency is almost always a design problem. Fix by extracting a third bean that both A and B depend on, using an event-driven approach, or restructuring the responsibilities.

**[Mid] Q10: What is a BeanPostProcessor and what is a BeanFactoryPostProcessor?**
`BeanPostProcessor` operates on bean *instances* after they are created. Its two methods, `postProcessBeforeInitialization` and `postProcessAfterInitialization`, are called for every bean in the context. Used for wrapping beans, creating proxies, etc. — AOP infrastructure uses it.

`BeanFactoryPostProcessor` operates on the bean *metadata* (BeanDefinitions) before any bean instances are created. It can modify bean definitions, change property values, etc. `PropertySourcesPlaceholderConfigurer` (which resolves `${...}` placeholders) is a BeanFactoryPostProcessor.

**[Mid] Q11: What does @PostConstruct do and when does it run?**
`@PostConstruct` (JSR-250, `jakarta.annotation.PostConstruct`) marks a method to be called after the bean is instantiated and all dependencies are injected, but before the bean is made available for use. It is the correct place for initialization logic that depends on injected fields (e.g., populating a cache, validating configuration). It runs after `BeanPostProcessor.postProcessBeforeInitialization` and before `BeanPostProcessor.postProcessAfterInitialization`.

**[Senior] Q12: Explain why self-invocation bypasses Spring AOP proxies.**
Spring AOP works by wrapping the bean in a proxy. When external code calls `bean.methodA()`, it calls the proxy, which applies advice (transaction, security, etc.) then delegates to the real object. When `methodA()` internally calls `this.methodB()`, `this` is the *real object*, not the proxy. The proxy is never involved. The advice on `methodB()` is not applied. This is the most common `@Transactional` bug: an outer non-transactional public method calls a `@Transactional` private/same-class method — the transaction annotation is ignored. Solution: restructure to call through the proxy (separate bean), or use `@Transactional` on the outer method, or use AspectJ load-time weaving instead of proxy-based AOP.

**[Senior] Q13: What is the difference between singleton scope in Spring and the Singleton design pattern?**
The Singleton design pattern guarantees one instance per JVM/ClassLoader, typically enforced with a private constructor and a static field. Spring's singleton scope guarantees one instance per ApplicationContext. In a test suite that creates a new `AnnotationConfigApplicationContext` per test class, each context has its own instance. In a web application with a parent and child context (classic Spring MVC), a bean defined in both contexts has two instances — one per context. Spring singletons are managed objects; they participate in injection and the full lifecycle. They are also not inherently thread-safe — mutable state in a singleton bean accessed by multiple threads requires explicit synchronization.

**[Senior] Q14: How does Spring Boot differ from Spring Framework in context initialization?**
Classic Spring Framework: you declare and refresh the ApplicationContext explicitly, often in a `web.xml` (ContextLoaderListener) or a test setup. Spring Boot: `SpringApplication.run(MyApp.class, args)` automates the entire process — it detects the classpath, selects the right ApplicationContext type (e.g., `AnnotationConfigServletWebServerApplicationContext` for a web app), performs auto-configuration (see Module 13), refreshes the context, starts the embedded server, and calls `CommandLineRunner`/`ApplicationRunner` beans. You deal only with your own beans.

**[Senior] Q15: What is the difference between @Bean in a @Configuration class vs @Bean in a @Component class (lite mode)?**
In a `@Configuration` class, Spring CGLIB-subclasses the class and intercepts `@Bean` method calls. If `beanA()` calls `beanB()` internally, the proxy intercepts the call and returns the existing singleton from the context instead of executing the method again. This ensures bean-scoping semantics are preserved even when Java methods are called directly. In a `@Component` class (lite mode), no proxy is created. If `beanA()` calls `beanB()`, it is a plain Java method call — it creates a new instance every time, bypassing scope. This is a subtle but important distinction for cases where one `@Bean` method calls another.

---

## 4. GOTCHAS & TRAPS

**Trap: @Transactional on a private method**
Spring AOP cannot proxy private methods — the proxy mechanism uses subclassing or JDK dynamic proxies, neither of which can override private methods. `@Transactional` on a private method is silently ignored. The method executes without a transaction. Always put `@Transactional` on public methods.

**Trap: @Transactional on a final class or method**
CGLIB-based proxies (used when the bean does not implement an interface) work by subclassing. A final class cannot be subclassed; a final method cannot be overridden. Spring cannot create a proxy for either. Result: `@Transactional` and other proxy-based annotations are silently ignored. Kotlin classes are final by default — use the `kotlin-spring` compiler plugin (Spring Initializr includes it) which applies `open` to Spring-annotated classes.

**Trap: Injecting a field but forgetting the prototype-in-singleton problem**
See Section 1. The object appears to work (no error) but always uses the same prototype instance. The bug is silent.

**Trap: Relying on bean initialization order without explicit dependencies**
Spring initializes singleton beans in a deterministic but not necessarily intuitive order. If bean A must be initialized after bean B (but A does not inject B), use `@DependsOn("beanB")` on A's definition. Without this, the order is implementation-defined.

**Trap: ApplicationContext.getBean() in application code**
Pulling beans from the context by calling `getBean()` is the Service Locator anti-pattern — it couples your code to Spring's API and makes dependencies invisible. The exception: framework/infrastructure code where injection is genuinely impossible (e.g., a Spring-unaware factory). In all normal application code, use constructor injection.

**Trap: @Scope("prototype") without a proxy on a singleton dependency**
When a singleton injects a prototype, you get the same prototype instance forever (see prototype trap). Even adding `@Scope("prototype")` to the target class definition does not fix this if the injection point is a constructor argument in a singleton — the prototype is injected once at singleton construction time.

---

## 5. COMPARISON TABLES

### Bean Scopes

| Scope | Instance count | Lifecycle managed? | @PreDestroy called? | Thread-safe? |
|---|---|---|---|---|
| singleton | 1 per ApplicationContext | Yes | Yes | Not guaranteed |
| prototype | New per getBean() | Partly (no destroy) | No | N/A (caller's concern) |
| request | 1 per HTTP request | Yes | Yes | Yes (single thread) |
| session | 1 per HTTP session | Yes | Yes | Potentially shared |

### Injection Styles

| Style | Fields final? | Testable without Spring? | Dependencies visible? | Recommendation |
|---|---|---|---|---|
| Constructor | Yes | Yes | Yes (constructor sig) | Preferred |
| Setter | No | Yes (call setter) | No | Optional deps only |
| Field | No | No (needs reflection) | No | Avoid |

### @Component Stereotypes

| Annotation | Layer | Extra behavior |
|---|---|---|
| @Component | Any | Base stereotype |
| @Service | Business logic | None beyond @Component |
| @Repository | Data access | Exception translation (DataAccessException) |
| @Controller | MVC presentation | Request mapping support |
| @RestController | REST API | @Controller + @ResponseBody |

### BeanFactory vs ApplicationContext

| Feature | BeanFactory | ApplicationContext |
|---|---|---|
| Bean initialization | Lazy (on getBean()) | Eager (at startup for singletons) |
| BeanPostProcessor auto-detection | Manual | Automatic |
| ApplicationEvent support | No | Yes |
| MessageSource (i18n) | No | Yes |
| AOP auto-proxy | No | Yes |
| Used in production? | Never directly | Always |

---

## 6. CODE/SNIPPETS

### Constructor Injection (Recommended Pattern)

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;
    private final ApplicationEventPublisher eventPublisher;

    // @Autowired optional since Spring 4.3 when only one constructor exists
    public OrderService(OrderRepository orderRepository,
                        PaymentGateway paymentGateway,
                        ApplicationEventPublisher eventPublisher) {
        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
        this.eventPublisher = eventPublisher;
    }

    // Unit test: call new OrderService(mockRepo, mockGateway, mockPublisher) — no Spring needed
}
// EXPECTED BEHAVIOUR: all fields are final; NPE impossible after construction;
// circular dependency with constructor injection fails at startup, not at runtime.
```

### Prototype Scope via ObjectProvider (Correct Fix)

```java
@Component
@Scope("prototype")
public class ReportGenerator {
    // heavyweight, stateful — new instance needed per use
}

@Service
public class ReportService {

    private final ObjectProvider<ReportGenerator> generatorProvider;

    public ReportService(ObjectProvider<ReportGenerator> generatorProvider) {
        this.generatorProvider = generatorProvider;
    }

    public Report generate(ReportRequest request) {
        ReportGenerator generator = generatorProvider.getObject(); // new instance each call
        return generator.generate(request);
    }
}
// EXPECTED BEHAVIOUR: each call to generate() gets a fresh ReportGenerator instance.
// Without ObjectProvider, the same instance would be used every time (prototype trap).
```

### @PostConstruct and @PreDestroy

```java
@Component
public class CacheWarmer {

    private final ProductRepository productRepository;
    private Map<Long, Product> cache;

    public CacheWarmer(ProductRepository productRepository) {
        this.productRepository = productRepository;
        // Cannot access productRepository here at constructor time for cache warming
        // because the bean may not be fully initialized yet in complex scenarios.
        // Use @PostConstruct instead.
    }

    @PostConstruct
    public void warmCache() {
        cache = productRepository.findAll()
            .stream()
            .collect(Collectors.toMap(Product::getId, p -> p));
        System.out.println("Cache warmed with " + cache.size() + " products");
        // EXPECTED OUTPUT: Cache warmed with 1500 products
    }

    @PreDestroy
    public void evictCache() {
        cache.clear();
        System.out.println("Cache evicted on shutdown");
        // EXPECTED OUTPUT: Cache evicted on shutdown
    }
}
```

### @Primary and @Qualifier

```java
@Component
public class StripePaymentGateway implements PaymentGateway { ... }

@Component
@Primary
public class PayPalPaymentGateway implements PaymentGateway { ... }

@Service
public class CheckoutService {

    private final PaymentGateway defaultGateway;     // gets PayPal (primary)
    private final PaymentGateway stripeGateway;      // gets Stripe (qualified)

    public CheckoutService(
            PaymentGateway defaultGateway,
            @Qualifier("stripePaymentGateway") PaymentGateway stripeGateway) {
        this.defaultGateway = defaultGateway;
        this.stripeGateway = stripeGateway;
    }
}
// EXPECTED BEHAVIOUR:
// defaultGateway → PayPalPaymentGateway (primary, no qualifier needed)
// stripeGateway  → StripePaymentGateway (matched by qualifier name)
```

### Bean Lifecycle Callbacks in Order

```java
@Component
public class LifecycleDemoBean implements BeanNameAware, InitializingBean, DisposableBean {

    @Autowired
    private SomeDependency dep;   // Step 2: populated after construction

    @Override
    public void setBeanName(String name) {
        System.out.println("3. BeanNameAware: " + name);
        // EXPECTED OUTPUT: 3. BeanNameAware: lifecycleDemoBean
    }

    @PostConstruct
    public void postConstruct() {
        System.out.println("7a. @PostConstruct");
        // EXPECTED OUTPUT: 7a. @PostConstruct
    }

    @Override
    public void afterPropertiesSet() {
        System.out.println("7b. InitializingBean.afterPropertiesSet");
        // EXPECTED OUTPUT: 7b. InitializingBean.afterPropertiesSet (runs after @PostConstruct)
    }

    @PreDestroy
    public void preDestroy() {
        System.out.println("9a. @PreDestroy");
    }

    @Override
    public void destroy() {
        System.out.println("9b. DisposableBean.destroy");
    }
}
// Note: @PostConstruct runs BEFORE InitializingBean.afterPropertiesSet (BPP before-init phase)
// Prefer @PostConstruct — it's JSR-250 standard, not Spring-specific.
```

---

## 7. RED FLAGS

**Red flag: "I use field injection because it's cleaner."**
Stronger answer: Field injection with `@Autowired` hides dependencies, prevents final fields, and breaks unit tests without Spring. Constructor injection is the recommended approach per Spring's own documentation: it makes dependencies visible, enforces complete initialization, supports immutability, and works with plain `new` in unit tests. The few extra lines are worth it.

**Red flag: "Spring's singleton is the same as the Singleton design pattern."**
Stronger answer: They are different. Spring's singleton scope means one instance per ApplicationContext. Two ApplicationContexts have two instances. Spring singletons are also mutable — they have no private constructor enforcement. The Singleton design pattern is a JVM-level guarantee. Spring's singleton beans are also not thread-safe by default.

**Red flag: "I can just use @Transactional on a private method to wrap it in a transaction."**
Stronger answer: `@Transactional` on a private method is silently ignored. Spring AOP works through proxies — proxies cannot override private methods. The method executes without any transaction. Put `@Transactional` on a public method, and if transaction logic for a helper is needed, extract it to a separate bean.

**Red flag: Not knowing the difference between @PostConstruct and the constructor for initialization.**
Stronger answer: The constructor runs before dependency injection. If your initialization logic reads injected fields (e.g., loading data using an injected repository), those fields are null in the constructor. `@PostConstruct` runs after all dependencies are injected — it is the correct place for initialization that depends on injected components.

**Red flag: "Circular dependencies are fine; Spring handles them."**
Stronger answer: Circular dependencies are a design smell indicating too-tight coupling. Spring detects constructor-injection cycles at startup and fails fast. Setter/field injection cycles are technically resolvable by Spring but introduce partial-initialization states. The solution is to redesign: extract a common dependency, use events, or split the classes. `spring.main.allow-circular-references=true` is a workaround for legacy code, not a solution.

**Red flag: "I call getBean() whenever I need a bean dynamically."**
Stronger answer: Calling `applicationContext.getBean()` is the Service Locator anti-pattern. It makes dependencies invisible, couples code to Spring's API, and is untestable without a real ApplicationContext. Use `ObjectProvider<T>` for optional or lazily-resolved beans, `@Autowired List<T>` for all beans of a type, and constructor injection for all normal dependencies. `getBean()` belongs in framework-level code, not application code.

---

## 8. CHEAT SHEET

```
IoC / DI
  IoC  = container controls object creation (inversion of control over "new")
  DI   = container injects dependencies into objects
  Never call "new" on dependencies inside a Spring bean

APPLICATIONCONTEXT vs BEANFACTORY
  BeanFactory    → lazy, minimal, not used directly
  ApplicationContext → eager singletons, BPP support, events, AOP → use this

BEAN LIFECYCLE (sequence)
  1. Constructor (instantiate)
  2. @Autowired fields/setters populated
  3. Aware callbacks (BeanNameAware, ApplicationContextAware, etc.)
  4. BPP.postProcessBeforeInitialization (all BPPs)
  5. @PostConstruct
  6. InitializingBean.afterPropertiesSet (if implemented)
  7. BPP.postProcessAfterInitialization ← AOP proxy created here
  -- in use --
  8. @PreDestroy (context shutdown; singleton only)
  9. DisposableBean.destroy (if implemented)

SCOPES
  singleton  = 1 per ApplicationContext (DEFAULT)
  prototype  = new instance per getBean(); destroy NOT called
  request/session = web only

SINGLETON GOTCHAS
  Spring singleton ≠ JVM Singleton pattern (per-container, not per-JVM)
  Not thread-safe by default — synchronize mutable state
  Prototype injected into singleton = only injected ONCE → singleton behaviour

PROTOTYPE FIX OPTIONS
  ObjectProvider<T>.getObject()            ← preferred
  @Scope(proxyMode = ScopedProxyMode.TARGET_CLASS)
  @Lookup method injection
  ApplicationContext.getBean() (avoid in app code)

INJECTION STYLE PREFERENCE
  Constructor → Setter (optional deps) → Field (avoid)
  Since Spring 4.3: @Autowired implicit on single-constructor classes
  Final fields only possible with constructor injection

@Component vs @Bean
  @Component   = annotate YOUR OWN class; Spring calls constructor
  @Bean        = method in @Configuration; YOU write instantiation code
  @Bean required for third-party classes you cannot annotate

@Primary vs @Qualifier
  @Primary → default bean when multiple candidates; on bean definition
  @Qualifier("name") → explicit selection at injection point; overrides @Primary

AOP PROXY TRAP
  this.method() inside a Spring bean bypasses the proxy
  @Transactional on self-called methods → IGNORED
  Fix: call through a separate bean, or use AspectJ weaving

@Configuration CGLIB PROXY
  @Configuration class → CGLIB proxied
  @Bean method calling another @Bean method → returns existing singleton (proxied)
  @Component with @Bean (lite mode) → no proxy → plain Java call → new instance each time

CIRCULAR DEPENDENCY
  Constructor injection → fails at startup (correct behaviour)
  Setter/field → Spring can resolve but is a design smell
  Fix: extract common dep, use events, refactor responsibilities
  spring.main.allow-circular-references=true → workaround only, not solution
```

---

## 9. RAPID-FIRE

1. **What is IoC?** → Inversion of Control: the container controls object creation and dependency injection instead of objects creating their own dependencies.
2. **What is the default bean scope?** → Singleton — one instance per ApplicationContext.
3. **What is the difference between ApplicationContext and BeanFactory?** → ApplicationContext extends BeanFactory with eager initialization, event support, BPP auto-detection, and AOP; BeanFactory is lazy and minimal.
4. **When does @PostConstruct run?** → After dependency injection, before the bean is made available; after BPP.beforeInit and before BPP.afterInit.
5. **When does @PreDestroy NOT get called?** → For prototype-scoped beans — Spring does not manage their destruction.
6. **Where are AOP proxies created in the lifecycle?** → In BeanPostProcessor.postProcessAfterInitialization (step 7/8).
7. **What is the prototype-in-singleton trap?** → A prototype bean injected into a singleton is only injected once; it behaves as a singleton. Fix with ObjectProvider.
8. **Why is field injection discouraged?** → Prevents final fields, hides dependencies, breaks unit testing without Spring.
9. **What does @Repository add over @Component?** → Exception translation — Spring wraps vendor-specific persistence exceptions into DataAccessException hierarchy.
10. **What is the difference between @Primary and @Qualifier?** → @Primary sets a default; @Qualifier at the injection point selects explicitly and overrides @Primary.
11. **What does CGLIB proxying of @Configuration classes achieve?** → Intercepting @Bean method calls to return the existing singleton from the context instead of creating new instances.
12. **What happens when two beans have a circular dependency with constructor injection?** → BeanCurrentlyInCreationException at startup — Spring fails fast.
13. **Why does @Transactional on a private method not work?** → AOP proxies cannot override private methods; the annotation is silently ignored.
14. **What is BeanFactoryPostProcessor?** → Processes bean metadata (BeanDefinitions) before bean instances are created; used for property placeholder resolution.
15. **Spring singleton vs Singleton pattern?** → Spring: one instance per ApplicationContext. Singleton pattern: one instance per JVM (static field, private constructor). Entirely different mechanisms.
