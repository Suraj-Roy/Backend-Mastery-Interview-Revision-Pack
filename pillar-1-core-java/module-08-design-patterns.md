# Module 08 — Design Patterns
**Pillar 1 · Core Java | Applied to Spring & JDK**

---

## 1. CORE REFRESHER

### How Interviewers Actually Ask About Design Patterns
The textbook question "explain the Singleton pattern" is rare at mid-to-senior level. The real questions are:
- "Walk me through how Spring manages bean lifecycle — what pattern does that resemble?"
- "How would you add new behaviour to a third-party class you can't modify?"
- "What pattern did you use to replace a chain of if-else business rules?"
- "How do you make a unit-testable service that can swap implementations without changing the caller?"

Knowing the UML diagram is table stakes. Knowing **where a pattern lives in code you already use** and **what smell prompts you to reach for it** is what separates strong answers.

### Pattern Taxonomy (GoF)
- **Creational**: how objects are constructed — Singleton, Factory Method, Abstract Factory, Builder, Prototype
- **Structural**: how objects are composed — Adapter, Decorator, Facade, Proxy, Composite, Bridge, Flyweight
- **Behavioral**: how objects communicate — Strategy, Observer, Chain of Responsibility, Command, Template Method, Iterator, State, Visitor

---

### Singleton
**Intent:** Ensure a class has exactly one instance and provide a global access point to it.

**Thread-safe variants — ranked by robustness:**

1. **Enum singleton** (best): the JVM guarantees one instance per enum constant across serialisation, reflection, and class loading. Reflection attacks (`setAccessible`) cannot create a second instance — the JVM blocks `newInstance` on enum types.

2. **Initialization-on-demand holder** (Bill Pugh): lazy, thread-safe without explicit synchronisation, exploits JVM class initialisation guarantee. First call to `getInstance()` triggers class loading of the inner `Holder` class, which initialises `INSTANCE`.

3. **Double-checked locking** with `volatile` field (Java 5+): correct, but the `volatile` keyword is required to prevent the JIT from publishing a partially-constructed object. More fragile than the holder idiom — easy to omit `volatile`.

4. **Synchronized `getInstance()`**: correct but serialises every call, even after initialisation — avoid.

**Where Spring uses it:** Every `@Singleton`-scoped (default) Spring bean is a Singleton within the `ApplicationContext`. Spring's `BeanFactory` itself is a Singleton instance.

**Smell that says "reach for Singleton":** you have a stateless service, a registry, or a connection pool that must be shared globally — and creating multiple instances would be incorrect or wasteful.

**Smell that says "reconsider":** global state makes tests hard to isolate. In Spring applications, you rarely implement Singleton yourself — Spring's IoC container manages it. Explicit Singleton is mainly for non-Spring contexts or JVM-wide state (e.g., Metrics registries).

---

### Factory Method
**Intent:** Define an interface for creating an object but let subclasses decide which class to instantiate. Defers instantiation to subclasses.

**One-line intent:** "I tell you what to create, you decide how."

**Where the JDK uses it:** `Collection.iterator()` — each collection returns its own concrete `Iterator` implementation. `LoggerFactory.getLogger(...)` in SLF4J — returns a `Logger` bound to the active logging framework. `Calendar.getInstance()`.

**Where Spring uses it:** `FactoryBean<T>` — Spring's extension point for complex bean creation. `SqlSessionFactoryBean` in MyBatis-Spring, `LocalContainerEntityManagerFactoryBean` in Spring Data JPA — Spring calls `getObject()` to retrieve the actual bean, abstracting multi-step initialisation.

**Smell:** you have a method that creates objects of different types based on a parameter, and the caller shouldn't care which concrete type it gets. Or construction logic is complex enough that it shouldn't live in the constructor.

---

### Abstract Factory
**Intent:** Provide an interface for creating **families** of related objects without specifying their concrete classes.

**One-line intent:** "Factory of factories — ensures the products work together."

**Where the JDK uses it:** `javax.xml.parsers.DocumentBuilderFactory` — creates `DocumentBuilder` instances for a specific XML parsing implementation. `java.sql.Connection` acts as an abstract factory: `connection.createStatement()`, `connection.prepareStatement()` — concrete implementations differ per JDBC driver but the factory (`Connection`) is consistent.

**Where Spring uses it:** `ApplicationContext` is conceptually an abstract factory — it creates and wires beans from a consistent configuration. The Spring Data `Repository` infrastructure creates repository implementations for different stores (JPA, MongoDB, Redis) from the same `@Repository` interface — you switch the factory by changing the store dependency.

**Smell:** your code creates groups of objects that must be compatible — UI widget families (Windows buttons + scrollbars must match), or persistence implementations that must use the same transaction manager.

**Factory Method vs Abstract Factory in one sentence:** Factory Method is one method creating one product; Abstract Factory is one interface creating a family of related products.

---

### Builder
**Intent:** Separate the construction of a complex object from its representation so the same construction process can create different representations.

**One-line intent:** "Assemble a complex object step by step."

**Where the JDK uses it:** `StringBuilder`, `ProcessBuilder`, `HttpClient.newBuilder()` (Java 11+), `Stream.Builder`.

**Where Spring uses it:** `UriComponentsBuilder`, `MockMvcRequestBuilders` in Spring Test, `SecurityFilterChain` DSL in Spring Security 6 (`http.authorizeHttpRequests(auth -> auth.requestMatchers(...).permitAll())`).

**Lombok:** `@Builder` generates the Builder pattern for any class, making it pervasive in modern Spring Boot codebases.

**Smell:** a constructor with more than 3-4 parameters, especially if some are optional or of the same type. The telescoping constructor anti-pattern (`new Order(id, null, null, 5, true)`) is the trigger. Also when you need to construct the same object type in different configurations (e.g., a test Order vs a production Order).

**When NOT to use:** for simple two-field value objects — it's over-engineering. Use records instead.

---

### Strategy
**Intent:** Define a family of algorithms, encapsulate each one, and make them interchangeable. Strategy lets the algorithm vary independently of clients that use it.

**One-line intent:** "Swap the algorithm without changing the object using it."

**Where the JDK uses it:** `Comparator<T>` — the sorting algorithm (`Collections.sort`, `List.sort`) is fixed, but the comparison strategy is injected. `ExecutorService` — the thread execution strategy is swapped without changing the task. `javax.crypto.Cipher` — encryption algorithm is selected via name string.

**Where Spring uses it:** `AuthenticationProvider` in Spring Security — multiple implementations (LDAP, JDBC, JWT) can be registered; `ProviderManager` tries each in order. `ResourceLoader`, `MessageSource` — different implementations provide different resolution strategies. `PlatformTransactionManager` (`JpaTransactionManager`, `DataSourceTransactionManager`) — the transaction management strategy is injected into `@Transactional`.

**Smell:** a class has a large `switch` or `if-else` block selecting between algorithms based on a type/enum. Adding a new algorithm requires modifying the class. Replace each branch with a Strategy implementation and inject the right one.

**Modern Java:** lambdas make Strategy trivially lightweight — `Comparator` is just a `Strategy<T>` with a functional interface. Any `@FunctionalInterface` is a one-method Strategy.

---

### Observer (Publish-Subscribe variant)
**Intent:** Define a one-to-many dependency so that when one object changes state, all its dependents are notified automatically.

**One-line intent:** "Don't call me, I'll call you."

**Where the JDK uses it:** `java.util.EventListener` and the entire Swing event model. `java.beans.PropertyChangeSupport`. `java.util.Observable` (deprecated Java 9) — replaced by reactive streams.

**Where Spring uses it:** `ApplicationEventPublisher` / `ApplicationEvent` — publish-subscribe within the ApplicationContext. `@EventListener` registers a method as an observer. `@TransactionalEventListener` — observe events but only handle them after the publishing transaction commits. Kafka/RabbitMQ message listeners in Spring Messaging are Observer at the distributed level.

**Smell:** you have a tight coupling where object A directly calls object B (and C, D...) to notify them of a change. Adding a new recipient requires modifying A. Replace with an event/listener model so A just publishes and new observers register independently.

**Trade-off:** Observers are decoupled from publishers but the indirect call chain makes debugging harder. In distributed systems, at-least-once delivery and idempotency become concerns.

---

### Decorator
**Intent:** Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

**One-line intent:** "Wrap an object to add behaviour without changing it or its callers."

**Where the JDK uses it:** `java.io.InputStream` hierarchy — `FileInputStream` is the core; `BufferedInputStream(new FileInputStream(...))` adds buffering; `GZIPInputStream(new BufferedInputStream(...))` adds decompression. Each decorator wraps the previous and adds a responsibility.

**Where Spring uses it:** `HttpServletRequestWrapper` — decorate a request to override `getParameter()` or add attributes. Spring Security's filter chain wraps `HttpServletRequest` with security context decorators. `TransactionAwareDataSourceProxy` — wraps a `DataSource` to make it transaction-aware.

**Decorator vs Inheritance:** Inheritance is static and applies to all instances of the subclass. Decorator is dynamic (decided at runtime) and can be composed in arbitrary combinations (buffered + gzip + cipher). Use Decorator when: (1) you can't subclass (third-party final class), (2) you want to combine behaviours flexibly.

**Smell:** you have a class you need to add optional behaviours to (logging, caching, retry, authentication) and creating a subclass per combination leads to a class explosion.

---

### Adapter
**Intent:** Convert the interface of a class into another interface that clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces.

**One-line intent:** "I speak your language — I'll translate."

**Where the JDK uses it:** `Arrays.asList()` — adapts an array to the `List` interface. `Collections.enumeration(List)` / `Collections.list(Enumeration)` — adapts between old-style `Enumeration` and modern `Collection`. `InputStreamReader` — adapts byte-oriented `InputStream` to character-oriented `Reader`.

**Where Spring uses it:** Spring MVC's `HandlerAdapter` — adapts different controller types (`@Controller`, `HttpRequestHandler`, `Servlet`) to a common `handle(request, response)` interface so the `DispatcherServlet` doesn't care about the controller's specific type. `WebMvcConfigurer` adapts user configuration to Spring MVC's internal configurers.

**Adapter vs Facade:** Adapter converts one interface to another expected by a client; Facade creates a new simplified interface over a complex subsystem. Adapter doesn't simplify — it translates.

**Smell:** you have a legacy class (or third-party library) with the right behaviour but the wrong method signatures. Instead of modifying it (or wrapping everything with if-else casts), write an Adapter that implements the interface your code expects and delegates to the legacy class.

---

### Facade
**Intent:** Provide a unified, simplified interface to a complex subsystem.

**One-line intent:** "One knob, not twenty."

**Where the JDK uses it:** `java.net.URL` — hides the complexity of network connections, streams, and protocol handlers behind a simple `openStream()`. `javax.faces.context.FacesContext` — single entry point to the full JSF infrastructure.

**Where Spring uses it:** `JdbcTemplate` — facades the raw JDBC API (connection management, statement creation, exception translation, result set mapping). `RestTemplate` / `RestClient` — facades HTTP client complexity. `SimpMessagingTemplate` in Spring WebSocket — facades the messaging broker interaction. In a layered Spring Boot app, the Service layer is itself a Facade over the domain and persistence layers.

**Smell:** a caller needs to orchestrate 5-7 lower-level objects in a specific sequence to accomplish one task. Extract that sequence into a Facade method. The caller now depends on one thing instead of seven.

**Facade vs Decorator:** Facade creates a new simpler interface; Decorator enhances an existing interface. Facade reduces API surface; Decorator adds to it.

---

### Chain of Responsibility
**Intent:** Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle the request. Chain the receiving objects and pass the request along the chain until one handles it.

**One-line intent:** "Pass it down the line until someone handles it."

**Where the JDK uses it:** Java's exception handling mechanism — `catch` blocks form a chain, trying each type from innermost to outermost. Logging frameworks (`java.util.logging`): a log record passes up the logger hierarchy, each logger/handler deciding whether to handle it.

**Where Spring uses it:** Spring Security's `FilterChain` — each `Filter` either handles the request or calls `chain.doFilter()` to pass it to the next filter. Spring MVC's `HandlerInterceptor` chain — `preHandle`, `postHandle`, `afterCompletion` are called sequentially. Spring's `HandlerExceptionResolver` list — each resolver is tried in order.

**Smell:** a sequence of validation/transformation/handling steps where each step is independent and the set of steps is likely to change. Replace with a chain where each handler checks if it can handle the request and either processes it or delegates.

**Modern Java variant:** a chain of `Optional` operations, `filter` predicates, or a `List<Handler>` with a loop. Sometimes the "chain" is just `Predicate.and()` or a composed `Function`.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**"Where have you used the Strategy pattern?"**
"In a payment processing service, we had five payment gateways, each with different API signatures. The original code was a large switch on the payment type. I extracted a PaymentStrategy interface with a single process method, created one implementation per gateway, and had the service inject the right one based on configuration. Adding a new gateway became adding one class and a Spring bean — no changes to the service. Spring's AuthenticationProvider uses exactly this pattern."

**"Where does Spring use the Observer pattern?"**
"Spring's ApplicationEventPublisher is a publish-subscribe mechanism. When something significant happens — say, a user registers — the service publishes a UserRegisteredEvent. Email confirmation, audit logging, and welcome-offer services all listen with @EventListener. They register independently; the publishing service doesn't know or care who's listening. @TransactionalEventListener is the interesting variant — it delays handling until the publishing transaction commits, so you don't send the welcome email if the registration rolls back."

**"How does the Decorator pattern appear in Spring?"**
"Spring Security uses it extensively. Your HttpServletRequest gets wrapped in a SecurityContextHolderAwareRequestWrapper, which adds methods like isUserInRole() by delegating to the security context. The original request is unchanged; the decorator adds the security-aware behaviour transparently to every filter and controller downstream. The JDK's InputStream hierarchy is the textbook version — FileInputStream, then BufferedInputStream, then GZIPInputStream — each adding a layer without modifying the wrapped object."

**"What is the Facade pattern and where have you used it?"**
"A Facade hides the complexity of a subsystem behind a single simple interface. JdbcTemplate is the classic example — it wraps raw JDBC's five-step ceremony (get connection, create statement, execute, iterate result set, close in finally) into one method call with exception translation. In our codebase, our OrderService was a facade: callers called placeOrder() and the service orchestrated inventory reservation, payment, shipping estimate, and notification without the caller knowing about any of those subsystems."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What problem does the Singleton pattern solve, and why is enum the recommended implementation?**
A: Singleton ensures exactly one instance of a class and provides a global access point. Enum is the recommended implementation because: (1) the JVM guarantees exactly one instance per enum constant across serialisation — no need to implement `readResolve()`; (2) reflection cannot call `newInstance()` on an enum type — the JVM rejects it; (3) thread safety is guaranteed by class initialisation. The common mistake is the synchronized `getInstance()` method, which is correct but serialises every call.

**[Junior] Q2: What is the Builder pattern and when would you use Lombok's @Builder?**
A: Builder separates step-by-step construction from the final object. Use it when: a constructor has more than 3-4 parameters, especially optional ones or multiple of the same type — the caller shouldn't need to remember parameter order. Lombok's `@Builder` generates the full Builder implementation at compile time. `@Builder.Default` provides default values for omitted fields. Caveat: generated builders don't validate the object — add a compact constructor (for records) or a `build()` method with validation if invariants must be enforced.

**[Junior] Q3: Explain the Adapter pattern with an example from the JDK.**
A: The Adapter converts one interface into another that a client expects, letting incompatible interfaces work together. `Arrays.asList(array)` adapts an array to the `List<T>` interface — the array doesn't change, but you can now call `List` methods on it. `InputStreamReader` adapts a byte-stream `InputStream` to the character-stream `Reader` interface, translating bytes to characters using a specified charset. The pattern is used whenever you have the right behaviour in the wrong interface.

**[Mid] Q4: Describe three different thread-safe Singleton implementations, ranked by preference.**
A: (1) **Enum singleton** — best: JVM guarantees safety against serialisation and reflection; zero explicit synchronisation. (2) **Initialization-on-demand holder** — inner static class; lazy; no synchronisation needed because class initialisation is thread-safe per JVM spec. (3) **Double-checked locking with volatile** — correct in Java 5+ with `volatile` on the field; without `volatile`, the JVM can publish a partially-constructed instance. The synchronized `getInstance()` method is a fourth, functionally correct but performance-degrading option.

**[Mid] Q5: What is the difference between Factory Method and Abstract Factory?**
A: Factory Method is a single method (often overridden by subclasses) that creates one type of product — the subclass decides the concrete type. It's about one product, one creation point. Abstract Factory is an interface or class with multiple factory methods that together create a family of related products — it ensures the products are compatible (same "product line"). Use Factory Method when you need to delegate creation of one type to a subclass; use Abstract Factory when you need to create groups of objects that must be used together.

**[Mid] Q6: Where does Spring use the Chain of Responsibility pattern, and how do you add a step to the chain?**
A: Spring Security's `FilterChain` is the canonical example. Each `Filter` either handles the request (and may stop the chain) or calls `chain.doFilter()` to pass it to the next filter. To add a step, you implement `Filter`, configure it as a Spring bean, and use `http.addFilterBefore(myFilter, SomeExistingFilter.class)` in the `SecurityFilterChain` configuration. Spring MVC's `HandlerInterceptorAdapter` chain is another instance — register interceptors via `WebMvcConfigurer.addInterceptors()`.

**[Mid] Q7: Explain the Observer pattern and the trade-offs of Spring's ApplicationEvent vs direct method calls.**
A: ApplicationEvent (Observer) decouples publishers from subscribers — the publishing service doesn't import or call subscriber classes. Adding a new subscriber is an additive change (open/closed principle). Trade-offs vs direct calls: (1) harder to trace execution flow — there's no direct call in the stack trace; (2) event handlers may run synchronously (default) or asynchronously (`@Async`), changing transactional semantics; (3) `@TransactionalEventListener` is subtler — it defers handling to after the transaction commits, which is correct for things like sending emails but can be surprising. Direct calls are simpler for critical, sequenced operations; events are better for cross-cutting notifications.

**[Mid] Q8: When does the Decorator pattern offer an advantage over subclassing?**
A: Three scenarios: (1) the class is `final` or from a third-party library you can't subclass; (2) you want to compose multiple behaviours at runtime — with subclassing you'd need one subclass per combination (`BufferedGZIPInputStream`, `BufferedCipherInputStream`, etc., combinatorial explosion); (3) you want to add behaviour to specific instances, not all instances of a class. The Decorator adds behaviour without changing the decorated object's class or modifying existing code — closed for modification, open for extension.

**[Senior] Q9: How would you use the Strategy pattern to replace a large if-else pricing rule in a Spring service?**
A: Define a `PricingStrategy` interface with a method like `Optional<Price> apply(Order order)`. Implement one class per rule (e.g., `BulkDiscountStrategy`, `LoyaltyDiscountStrategy`, `SeniorDiscountStrategy`). Register each as a Spring bean with a `@Component` annotation and optionally `@Order` for priority. In the `PricingService`, inject `List<PricingStrategy>` — Spring populates this with all implementations in order. The service iterates the list, applying the first matching strategy (Chain of Responsibility variant) or accumulating them (summing discounts). Adding a new rule is adding one class and one bean — the service is untouched. For Spring Boot auto-configuration, strategies can be loaded via `spring.factories` or `@Conditional` annotations.

**[Senior] Q10: Describe how Spring's DispatcherServlet uses the Adapter pattern in request handling.**
A: DispatcherServlet needs to handle multiple controller types: annotated `@Controller` classes, `HttpRequestHandler` implementations, legacy `Servlet` instances, etc. Each has a different method signature. The `HandlerAdapter` interface unifies them: `HandlerAdapter.handle(request, response, handler)`. Each controller type has a corresponding adapter: `RequestMappingHandlerAdapter` for `@Controller`, `HttpRequestHandlerAdapter` for `HttpRequestHandler`, etc. DispatcherServlet asks each adapter `supports(handler)` and delegates to the first matching one. Adding new controller types means adding a new HandlerAdapter — DispatcherServlet doesn't change.

**[Senior] Q11: How does the Facade pattern relate to layering in a typical Spring Boot application?**
A: Each layer is a Facade over the layer below. The Service layer (annotated `@Service`) is a Facade: it exposes use-case operations to the Controller layer while hiding the complexity of coordinating Repositories, domain objects, external service clients, and transaction management. The Controller sees a single `OrderService.placeOrder(dto)` — it doesn't know about inventory, payment, or email internals. Similarly, `JdbcTemplate` is a Facade over JDBC, and `RestTemplate` is a Facade over `HttpClient`. The principle: each layer has a simpler interface than the one it wraps.

**[Senior] Q12: Explain where the Template Method pattern appears in Spring, and how it relates to inheritance vs composition.**
A: Template Method defines the skeleton of an algorithm in a base class, deferring certain steps to subclasses. Spring's `AbstractBeanFactory`, `JdbcTemplate` (fixed JDBC steps, overridable `mapRow`), `AbstractMessageConverterMethodArgumentResolver` in Spring MVC, and `WebMvcConfigurerAdapter` all use this. The `JdbcTemplate` is interesting: `query(sql, RowMapper)` is the template — connection, statement, iteration are fixed; `RowMapper.mapRow()` is the customisable step. Spring evolved away from subclass-based Template Method (e.g., old `JdbcDaoSupport.extends`) toward composition with lambdas — `query(sql, (rs, rowNum) -> ...)` is Template Method expressed via a functional interface rather than inheritance.

**[Senior] Q13: How do you ensure a Decorator correctly handles all methods of the underlying interface, especially in large interfaces?**
A: Two approaches: (1) **Delegation with a base decorator class**: create an abstract `AbstractDecorator` that implements every method by delegating to the wrapped instance. Concrete decorators extend this and override only the methods they modify. This is how `ServletRequestWrapper` and `HttpServletRequestWrapper` work in the Servlet API — you extend `HttpServletRequestWrapper` and override only what you need. (2) **Dynamic proxies**: `java.lang.reflect.Proxy` and `java.lang.reflect.InvocationHandler` — the handler intercepts all method calls and can selectively add behaviour. Spring AOP uses this approach for `@Transactional`, `@Cacheable`, etc. — it creates a proxy that wraps the target bean and intercepts calls to add cross-cutting behaviour without changing the target class.

**[Senior] Q14: What is the Composite pattern, and where does Spring use it?**
A: Composite lets clients treat individual objects and compositions of objects uniformly by implementing the same interface. Spring's `CompositeHandlerInterceptor`, `CompositeMessageConverter`, `CompositeAuthenticationProvider`, and `CompositeMeterRegistry` (Micrometer) all implement this. The client calls one method on the composite; the composite delegates to all children. In Spring Security, `AuthenticationManager` can be a `ProviderManager` (composite of `AuthenticationProvider`s), and `ProviderManager` can have a parent `ProviderManager` — a tree of composites.

**[Senior] Q15: How would you implement a Chain of Responsibility for input validation in Spring Boot, and what are the trade-offs vs Bean Validation?**
A: Implement a `ValidationHandler` interface with `validate(request)` and `setNext(handler)`. Chain: `NotNullHandler → LengthHandler → BusinessRuleHandler`. Trade-offs vs Bean Validation (`@Valid`, `@NotBlank`): Chain of Responsibility can carry state between handlers, short-circuit with custom logic, produce enriched error objects, and run handlers that aren't expressible as annotations (e.g., "check that the referenced entity exists in DB"). Bean Validation is declarative, framework-standard, and works with Spring MVC's automatic binding without boilerplate — it's the right choice for field-level structural constraints. Chain of Responsibility is better for cross-field or stateful business rule validation where annotation expressions become unreadable. In practice, use both: Bean Validation for field constraints, then pass the validated object to a service that runs business rules.

---

## 4. GOTCHAS & TRAPS

**Trap: "The Singleton pattern means one instance globally."**
In Java, "global" is per class loader. In an application server running multiple applications (each with its own class loader), a Singleton produces one instance per application — not one per JVM. In an OSGi environment, it's one per bundle. Know this before claiming a Singleton guarantees global uniqueness.

**Trap: Implementing Singleton with `static synchronized getInstance()`.**
Correct but costly — every call acquires a lock even after initialisation. The Bill Pugh holder idiom is zero-cost post-initialisation. The wrong answer to "how do you make it lazy and thread-safe" is "I'll add synchronized" — the strong answer includes the holder or volatile DCL.

**Trap: "Factory and Abstract Factory are the same pattern."**
Factory Method is about one product, delegation to subclasses. Abstract Factory is about families of related products from a consistent factory object. Conflating them signals shallow pattern knowledge.

**Trap: "Decorator and Proxy are different names for the same thing."**
Decorator adds behaviour at runtime without changing the interface, at the caller's explicit request. Proxy controls access — it can add logging, security, lazy loading, or remoting transparently. Both wrap an object, but Proxy is usually created transparently (the caller doesn't know), while Decorator is composed explicitly. Spring AOP creates proxies; `BufferedInputStream` is a decorator.

**Trap: "Strategy requires an abstract class."**
In modern Java, any functional interface is a one-method Strategy. You don't need a class hierarchy — pass a lambda. `List.sort(Comparator.comparing(Person::getName))` is Strategy expressed in one line.

**Trap: Overusing Observer (events).**
Firing an event for every state change in a monolith makes the call graph invisible, breaks debuggability, and makes transactional reasoning hard. Use events for truly decoupled cross-cutting notifications; use direct calls for sequenced, transactionally bound operations.

**Trap: "Builder should always be used for objects with many fields."**
Builder is expensive to maintain if fields change often — you must update the builder. Records are better for simple immutable data with few fields. Builder is warranted when: optional fields are many, construction has preconditions, or you need a fluent DSL-style API.

---

## 5. COMPARISON TABLES

### Creational Patterns

| Pattern | Decides What To Create | Decides How To Create | Use When |
|---|---|---|---|
| Factory Method | Subclass | Subclass | Subclasses should control product type |
| Abstract Factory | Client config | Factory object | Creating families of related products |
| Builder | Client | Builder object | Complex construction with optional parts |
| Singleton | N/A (always same) | Class itself | Exactly one instance required |
| Prototype | Client | Clone | Cloning is cheaper than construction |

### Structural Patterns

| Pattern | Changes Interface? | Changes Behaviour? | Transparent to Caller? |
|---|---|---|---|
| Adapter | Yes (converts) | No (same logic) | Usually not |
| Decorator | No (same interface) | Yes (adds behaviour) | Often no — caller composes |
| Proxy | No (same interface) | Yes (controls access) | Usually yes — caller unaware |
| Facade | Yes (simplifies) | Orchestrates | Yes |
| Composite | No (same interface) | Delegates to children | Yes |

### Singleton Implementations

| Variant | Lazy? | Thread-safe? | Serialisation-safe? | Reflection-safe? |
|---|---|---|---|---|
| Enum | No (at class init) | Yes | Yes | Yes |
| Holder idiom | Yes | Yes | No (unless `readResolve`) | No (unless guarded) |
| Volatile DCL | Yes | Yes | No | No |
| Synchronized getInstance | Yes | Yes | No | No |
| Static field init | No | Yes | No | No |

### Strategy vs Template Method vs Command

| Pattern | Who defines algorithm skeleton? | What varies? | Modern Java form |
|---|---|---|---|
| Strategy | Client context | Entire algorithm (injected) | `@FunctionalInterface` + lambda |
| Template Method | Abstract superclass | Steps within the skeleton | Hook methods in abstract class |
| Command | Command interface | Encapsulated action + receiver | `Runnable` / `Callable` |

---

## 6. CODE / SNIPPETS

### Singleton — All Three Robust Variants

```java
// 1. Enum singleton (PREFERRED)
public enum MetricsRegistry {
    INSTANCE;
    private final Map<String, Long> counters = new ConcurrentHashMap<>();
    public void increment(String key) { counters.merge(key, 1L, Long::sum); }
    public long get(String key)       { return counters.getOrDefault(key, 0L); }
}
// Usage:
MetricsRegistry.INSTANCE.increment("orders");
// EXPECTED OUTPUT: no exception; thread-safe; reflection-safe

// 2. Initialization-on-demand holder (lazy, no explicit sync)
public class ConnectionPool {
    private ConnectionPool() {}

    private static final class Holder {
        static final ConnectionPool INSTANCE = new ConnectionPool();
        // Loaded only when Holder is referenced — i.e., first call to getInstance()
    }

    public static ConnectionPool getInstance() {
        return Holder.INSTANCE;
    }
}

// 3. Double-checked locking (requires volatile)
public class ConfigManager {
    private static volatile ConfigManager instance; // volatile is REQUIRED

    private ConfigManager() {}

    public static ConfigManager getInstance() {
        if (instance == null) {                    // first check (no lock)
            synchronized (ConfigManager.class) {
                if (instance == null) {            // second check (under lock)
                    instance = new ConfigManager();
                }
            }
        }
        return instance;
    }
}
// EXPECTED: no NPE, no partial construction visible across threads
```

### Strategy Pattern — Payment Gateway

```java
// Strategy interface (could be a @FunctionalInterface for simple cases)
public interface PaymentStrategy {
    boolean supports(String method);
    PaymentResult process(PaymentRequest req);
}

@Component
public class StripeStrategy implements PaymentStrategy {
    public boolean supports(String method) { return "STRIPE".equals(method); }
    public PaymentResult process(PaymentRequest req) {
        System.out.println("Processing via Stripe: " + req.amount());
        return new PaymentResult(true, "stripe-txn-001");
    }
}

@Component
public class PayPalStrategy implements PaymentStrategy {
    public boolean supports(String method) { return "PAYPAL".equals(method); }
    public PaymentResult process(PaymentRequest req) {
        System.out.println("Processing via PayPal: " + req.amount());
        return new PaymentResult(true, "paypal-txn-002");
    }
}

@Service
public class PaymentService {
    private final List<PaymentStrategy> strategies; // Spring injects all beans

    public PaymentService(List<PaymentStrategy> strategies) {
        this.strategies = strategies;
    }

    public PaymentResult pay(PaymentRequest req) {
        return strategies.stream()
            .filter(s -> s.supports(req.method()))
            .findFirst()
            .map(s -> s.process(req))
            .orElseThrow(() -> new UnsupportedOperationException(
                "No strategy for: " + req.method()));
    }
}

record PaymentRequest(String method, double amount) {}
record PaymentResult(boolean success, String transactionId) {}

// EXPECTED OUTPUT (for "STRIPE" payment):
// Processing via Stripe: 99.99
```

### Decorator Pattern — Retry Decorator

```java
// Decorating a service with retry logic without modifying the service
public interface OrderService {
    Order findById(Long id);
}

@Service
public class OrderServiceImpl implements OrderService {
    public Order findById(Long id) {
        System.out.println("Fetching order " + id);
        return new Order(id, "CONFIRMED");
    }
}

public class RetryDecorator implements OrderService {
    private final OrderService delegate;
    private final int maxRetries;

    public RetryDecorator(OrderService delegate, int maxRetries) {
        this.delegate = delegate;
        this.maxRetries = maxRetries;
    }

    public Order findById(Long id) {
        int attempts = 0;
        while (true) {
            try {
                return delegate.findById(id);
            } catch (RuntimeException e) {
                if (++attempts >= maxRetries) throw e;
                System.out.println("Retrying... attempt " + attempts);
            }
        }
    }
}

record Order(Long id, String status) {}

// In practice, Spring's @Retryable annotation generates this decorator via AOP proxy
// EXPECTED OUTPUT (no exception):
// Fetching order 42
```

### Chain of Responsibility — Validation Pipeline

```java
public interface ValidationHandler {
    ValidationResult handle(OrderRequest request);
}

@Component @Order(1)
public class NullCheckHandler implements ValidationHandler {
    public ValidationResult handle(OrderRequest req) {
        if (req == null || req.items() == null || req.items().isEmpty()) {
            return ValidationResult.fail("Order or items must not be empty");
        }
        return ValidationResult.pass();
    }
}

@Component @Order(2)
public class InventoryHandler implements ValidationHandler {
    public ValidationResult handle(OrderRequest req) {
        boolean available = req.items().stream()
            .allMatch(item -> item.quantity() > 0);
        return available
            ? ValidationResult.pass()
            : ValidationResult.fail("Insufficient inventory");
    }
}

@Service
public class OrderValidationService {
    private final List<ValidationHandler> chain; // injected in @Order

    public OrderValidationService(List<ValidationHandler> chain) {
        this.chain = chain;
    }

    public ValidationResult validate(OrderRequest req) {
        for (ValidationHandler handler : chain) {
            ValidationResult result = handler.handle(req);
            if (!result.valid()) return result; // short-circuit on failure
        }
        return ValidationResult.pass();
    }
}

record OrderRequest(List<OrderItem> items) {}
record OrderItem(String sku, int quantity) {}
record ValidationResult(boolean valid, String message) {
    static ValidationResult pass() { return new ValidationResult(true, null); }
    static ValidationResult fail(String msg) { return new ValidationResult(false, msg); }
}

// EXPECTED OUTPUT for empty items list:
// ValidationResult[valid=false, message=Order or items must not be empty]
```

### Observer — Spring Application Events

```java
// Event (data carrier — record is idiomatic in Java 21)
public record UserRegisteredEvent(Long userId, String email) {}

// Publisher
@Service
public class UserRegistrationService {
    private final ApplicationEventPublisher publisher;

    public UserRegistrationService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    @Transactional
    public void register(String email) {
        Long userId = 42L; // simulate DB save
        System.out.println("User saved: " + userId);
        publisher.publishEvent(new UserRegisteredEvent(userId, email));
        // @TransactionalEventListener handlers fire AFTER this transaction commits
    }
}

// Observer — fires only after commit
@Component
public class WelcomeEmailListener {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onUserRegistered(UserRegisteredEvent event) {
        System.out.println("Sending welcome email to: " + event.email());
    }
}

@Component
public class AuditLogListener {
    @EventListener
    public void onUserRegistered(UserRegisteredEvent event) {
        System.out.println("Audit log: user created " + event.userId());
    }
}

// EXPECTED OUTPUT (in transaction):
// User saved: 42
// Audit log: user created 42
// (after commit:)
// Sending welcome email to: alice@example.com
```

---

## 7. RED FLAGS

**Red flag: "I use Singleton for all my service classes because it's efficient."**
Confusing Spring's bean scope (which is Singleton by default and managed by the container) with implementing the Singleton pattern manually. In Spring, you don't implement Singleton — you let the container manage it. Manually implementing Singleton in a Spring bean is cargo-culting. Stronger: "In Spring applications, I rely on the container's default Singleton scope. I'd only implement the pattern manually for non-Spring contexts or JVM-wide shared state."

**Red flag: Describing Factory Method without mentioning the subclass/override mechanism.**
"Factory method is just a static method that creates objects" — that's a static factory, not the GoF Factory Method pattern. The defining feature is that the factory method is defined in a base type and overridden in subclasses to vary the product. Stronger: describe a concrete example like `Collection.iterator()` where subclasses return their own iterators.

**Red flag: "I wrap every call to a third-party service in a Decorator."**
Shows pattern over-engineering. Decorator is for adding optional, composable behaviour. For a single fixed cross-cutting concern (logging, retry, metrics), Spring AOP (`@Aspect`) is a cleaner solution — it doesn't require you to implement the interface and wire manually. Stronger: "For cross-cutting concerns like retry or metrics, I'd use Spring's @Retryable or Micrometer integration. I'd reach for an explicit Decorator when I need runtime composition or when I'm working outside Spring."

**Red flag: Describing Observer as "just events" without explaining the decoupling purpose.**
Missing the point — the value is decoupling the publisher from subscriber, enabling independent scaling and extension. Stronger: articulate that the publisher doesn't import subscribers, so you can add/remove listeners without modifying the publishing code — open/closed principle in practice.

**Red flag: Choosing Facade when Adapter is needed (or vice versa).**
Facade simplifies a complex subsystem with a new interface. Adapter translates between two existing incompatible interfaces. A common mistake: calling a translation layer a "Facade" when it's really an Adapter. Stronger: "Adapter is about interface translation — making a square peg fit a round hole. Facade is about simplification — hiding complexity behind a single knob."

**Red flag: Implementing Strategy with an abstract class and empty methods.**
Unnecessary coupling to inheritance. Java's `@FunctionalInterface` makes Strategy a first-class language feature — no abstract class needed. Stronger: "For a single-method strategy, I'd use a functional interface and let callers pass lambdas. For multi-method strategies with shared state or default behaviour, I'd consider an interface with default methods before reaching for an abstract class."

---

## 8. CHEAT SHEET

```
CREATIONAL PATTERNS
  Singleton  : one instance; BEST = enum; Holder idiom = lazy + safe; DCL = volatile needed
  Factory Mth: subclass decides the concrete product type (Collection.iterator)
  Abstr.Fact : family of related products (JDBC Connection creating Statements)
  Builder    : step-by-step assembly, optional fields (Lombok @Builder, HttpClient.newBuilder())

STRUCTURAL PATTERNS
  Adapter    : converts interface A → interface B (Arrays.asList, InputStreamReader,
               Spring HandlerAdapter)
  Decorator  : same interface, wraps to add behaviour (InputStream chain,
               Spring HttpServletRequestWrapper)
  Facade     : new simplified interface over subsystem (JdbcTemplate, RestTemplate,
               Spring Service layer)
  Proxy      : same interface, controls access transparently (Spring AOP, @Transactional)
  Composite  : uniform treatment of leaf and tree nodes (Spring CompositeAuthenticationProvider)

BEHAVIOURAL PATTERNS
  Strategy   : inject the algorithm (Comparator, PlatformTransactionManager,
               AuthenticationProvider)
  Observer   : publish-subscribe; publisher unaware of subscribers
               (Spring ApplicationEventPublisher, @EventListener, @TransactionalEventListener)
  Chain of   : pass request along chain until handled
  Resp.        (Spring Security FilterChain, HandlerInterceptor, HandlerExceptionResolver)
  Template   : skeleton in base, steps overridable (JdbcTemplate RowMapper,
  Method       AbstractBeanFactory)
  Command    : encapsulate action as object (Runnable, Spring @Scheduled, undo/redo)

SPRING PATTERN MAP
  @Service               → Facade over persistence + domain
  @Repository            → DAO + Adapter (JPA to domain model)
  @Aspect / @Transactional → Proxy (dynamic AOP proxy wraps bean)
  ApplicationContext     → Abstract Factory + Singleton registry
  FilterChain            → Chain of Responsibility
  HandlerAdapter         → Adapter (controller types → DispatcherServlet interface)
  FactoryBean<T>         → Factory Method
  @EventListener         → Observer
  Template classes       → Facade + Template Method (JdbcTemplate, RestTemplate)

SINGLETON QUICK COMPARE
  Enum         : lazy? No  | serial-safe? Yes | reflect-safe? Yes  (BEST)
  Holder idiom : lazy? Yes | serial-safe? No  | reflect-safe? No   (SECOND)
  Volatile DCL : lazy? Yes | serial-safe? No  | reflect-safe? No   (FRAGILE)

SMELLS → PATTERNS
  Large if/switch on type        → Strategy
  Adding feature to immutable/3rd-party class  → Decorator
  Complex construction, many optional fields   → Builder
  Many objects must be compatible              → Abstract Factory
  One class orchestrates many subsystems       → Facade
  Sequential handlers, short-circuit possible  → Chain of Responsibility
  A→B→C→D notifications, want loose coupling  → Observer
  Subclasses differ only in one algorithm step → Template Method
```

---

## 9. RAPID-FIRE

1. Q: Why is enum the safest Singleton implementation?
   A: The JVM prevents reflection from creating additional instances and handles serialisation correctly by default.

2. Q: Name one place Spring uses the Facade pattern.
   A: `JdbcTemplate` — hides raw JDBC complexity behind simple `query`, `update`, `execute` methods.

3. Q: What is the defining feature of Factory Method vs a plain static factory?
   A: Factory Method is defined in an interface/abstract class and overridden in subclasses to vary the created type; a static factory is just a static method, no polymorphism.

4. Q: What smell suggests using the Decorator pattern?
   A: You need to add optional, composable behaviour to a class you can't modify, without subclassing per combination.

5. Q: Where does Spring use Chain of Responsibility?
   A: Spring Security's `FilterChain` — each filter processes or passes the request to the next filter.

6. Q: What's the difference between `@EventListener` and `@TransactionalEventListener`?
   A: `@EventListener` fires immediately when the event is published; `@TransactionalEventListener` fires only after the publishing transaction commits (or rolls back, depending on `phase`).

7. Q: What does `List<PaymentStrategy>` injected into a Spring bean give you?
   A: Spring injects all beans implementing `PaymentStrategy` as a list — effectively a runtime-composable Strategy collection.

8. Q: Name the four Coffman conditions for deadlock.
   A: Mutual exclusion, hold-and-wait, no preemption, circular wait.

9. Q: What pattern does `HttpClient.newBuilder().timeout(Duration.ofSeconds(5)).build()` demonstrate?
   A: Builder — step-by-step construction of an immutable `HttpClient`.

10. Q: What is the GoF Proxy pattern, and how does Spring use it?
    A: Proxy wraps an object to control access, with the same interface. Spring creates JDK dynamic proxies (or CGLIB subclasses) to implement `@Transactional`, `@Cacheable`, and other AOP advice transparently — the caller holds a proxy reference without knowing it.

11. Q: What's the difference between Facade and Adapter?
    A: Adapter translates between two existing incompatible interfaces; Facade creates a new, simpler interface to hide subsystem complexity.

12. Q: What Spring class exemplifies the Abstract Factory pattern?
    A: `ApplicationContext` — it creates and wires beans, acting as a factory for the entire application's object graph.

13. Q: Name a JDK class that uses the Template Method pattern.
    A: `AbstractList` — `get(int)` and `size()` are abstract; `add`, `iterator`, `listIterator` are template methods that delegate to them.

14. Q: When would you choose Spring AOP over an explicit Decorator?
    A: When the cross-cutting behaviour needs to be applied to many classes transparently (no code changes to existing beans) and the invocation interception model (before/after/around) is sufficient — e.g., `@Transactional`, `@Cacheable`, `@Retryable`.

15. Q: Why is the Builder pattern often paired with validation, and where does this happen with records?
    A: The `build()` method is the single point where all fields are available, making it the right place to enforce invariants. With records, the compact constructor validates immediately when the record is constructed — achieving the same effect more concisely.
