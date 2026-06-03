# Module 13 — Spring Boot

---

## 1. CORE REFRESHER

### What Auto-Configuration Actually Does — The Headline Question
Auto-configuration is Spring Boot's mechanism for providing sensible default bean definitions based on what is on the classpath, without requiring the developer to write any explicit configuration. Understanding the *mechanism* (not just the effect) is what interviewers test at mid/senior level.

**The chain of how it works:**

1. `@SpringBootApplication` is a composed annotation that includes `@EnableAutoConfiguration`.
2. `@EnableAutoConfiguration` imports `AutoConfigurationImportSelector`.
3. At startup, `AutoConfigurationImportSelector` reads the list of auto-configuration candidate classes from:
   - **Spring Boot 2.7 and earlier**: `META-INF/spring.factories` under the key `org.springframework.boot.autoconfigure.EnableAutoConfiguration`.
   - **Spring Boot 3.x (the current version)**: `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` — a flat list of fully-qualified class names, one per line.
4. Each candidate class is a `@Configuration` class annotated with one or more `@Conditional` annotations. The conditionals determine whether the configuration actually activates.
5. Only the configurations whose conditions are satisfied become effective bean definitions.

**The key conditional annotations:**

| Annotation | Activates when |
|---|---|
| `@ConditionalOnClass(Foo.class)` | The class `Foo` is on the classpath |
| `@ConditionalOnMissingBean(Foo.class)` | No bean of type `Foo` exists yet |
| `@ConditionalOnProperty("spring.datasource.url")` | The property is set (and optionally equals a value) |
| `@ConditionalOnBean(Foo.class)` | A bean of type `Foo` exists |
| `@ConditionalOnWebApplication` | The context is a web application |
| `@ConditionalOnNotWebApplication` | The context is not a web application |
| `@ConditionalOnMissingClass` | A class is NOT on the classpath |

**Example — DataSource auto-configuration:**
`DataSourceAutoConfiguration` has `@ConditionalOnClass(DataSource.class)` and `@ConditionalOnMissingBean(DataSource.class)`. When you add `spring-boot-starter-data-jpa` (which pulls in HikariCP), `DataSource` is on the classpath — the first condition passes. Because you have not declared your own `DataSource` bean — the second condition passes. Spring Boot creates a HikariCP DataSource from `spring.datasource.*` properties. If you declare your own `@Bean DataSource`, the `@ConditionalOnMissingBean` fails and Spring Boot's auto-configuration backs off entirely. **This is the override mechanism: declare your own bean to disable auto-config.**

### Starters
A starter is a Maven/Gradle dependency artifact that pulls in a curated set of dependencies for a specific concern — nothing more. It contains no code itself (or minimal bootstrapping); it is a pom file (or Gradle module) with a `<dependencies>` section. The actual behavior comes from the auto-configuration on the classpath.

- `spring-boot-starter-web` → pulls in spring-webmvc, Jackson, Tomcat embedded, spring-boot-starter (which includes spring-boot-autoconfigure, spring-core, spring-context, logging, etc.)
- `spring-boot-starter-data-jpa` → pulls in spring-data-jpa, hibernate-core, spring-boot-starter-jdbc, HikariCP.
- `spring-boot-starter-test` → pulls in JUnit 5, Mockito, AssertJ, Spring Test, Spring Boot Test, Testcontainers integration.

Custom starters follow the naming convention `acme-spring-boot-starter` (third-party) vs `spring-boot-starter-acme` (Spring-official).

### Externalised Configuration and Property Precedence
Spring Boot resolves property values from multiple sources, in a strict priority order. Higher in the list overrides lower. The full order (Spring Boot 3.x, most relevant):

```
1.  Command-line arguments                          (--server.port=9090)
2.  SPRING_APPLICATION_JSON env var / system prop
3.  ServletConfig init parameters
4.  ServletContext init parameters
5.  JNDI attributes
6.  Java System properties                          (-Dserver.port=9090)
7.  OS environment variables                        (SERVER_PORT=9090)
8.  @TestPropertySource (tests only)
9.  @SpringBootTest properties attribute (tests only)
10. application-{profile}.properties/yml (outside jar)
11. application.properties/yml (outside jar)
12. @PropertySource on @Configuration classes
13. application-{profile}.properties/yml (inside jar)
14. application.properties/yml (inside jar)           ← default
15. @SpringBootApplication / @SpringBootTest defaults
```

Key points:
- Command-line arguments have the highest priority in production.
- Environment variables are higher priority than `application.properties`. This is why Kubernetes/Docker deployments override config via env vars.
- Profile-specific files (`application-prod.properties`) override the base `application.properties`.
- External config files (outside the jar, typically in a `config/` directory) override internal ones — this is how ops teams inject production config without rebuilding the JAR.

### Profiles
Profiles are named sets of configuration that activate conditionally.

- Activate a profile: `--spring.profiles.active=prod` (command-line), `SPRING_PROFILES_ACTIVE=prod` (env var), or `spring.profiles.active=prod` in application.properties.
- Profile-specific file: `application-prod.properties` or `application-prod.yml` — loaded only when `prod` profile is active.
- `@Profile("prod")` on a `@Bean` or `@Configuration` class — the bean/config only registers when the profile is active.
- Multiple profiles: `spring.profiles.active=prod,metrics` — comma-separated.
- Default profile: `default` — active when no other profile is set.
- Spring Boot 2.4+ introduced profile groups: `spring.profiles.group.production=prod,db-pool,monitoring`.

### @ConfigurationProperties vs @Value

| | @Value | @ConfigurationProperties |
|---|---|---|
| Binding style | Individual value injection | Entire prefix mapped to a POJO |
| Relaxed binding | No | Yes (camelCase ↔ kebab-case ↔ env var) |
| Type safety | Limited (SpEL possible) | Yes (full type conversion) |
| Validation | Not built-in | Works with Bean Validation (@NotNull, @Min…) |
| IDE support | Limited | Excellent (metadata, autocompletion) |
| Use case | One or two properties | Groups of related config |

```java
// @ConfigurationProperties — preferred for groups of related properties
@ConfigurationProperties(prefix = "app.mail")
@Validated
public class MailProperties {
    @NotBlank
    private String host;
    private int port = 25;     // default value
    private boolean tls = false;
    // getters and setters (or record)
}

// In application.properties:
// app.mail.host=smtp.example.com
// app.mail.port=587
// app.mail.tls=true
```

Register with `@EnableConfigurationProperties(MailProperties.class)` on a `@Configuration` class, or annotate the class with `@Component`.

`@Value` is appropriate for a single injected property, especially with a default: `@Value("${app.timeout:30}")`.

### Actuator
Spring Boot Actuator exposes operational endpoints over HTTP (and JMX). Add `spring-boot-starter-actuator`.

**Key endpoints** (exposed at `/actuator/...` by default):

| Endpoint | What it shows |
|---|---|
| `/actuator/health` | Application health status (UP/DOWN); aggregates health indicators |
| `/actuator/info` | Arbitrary application info (version, build, git commit) |
| `/actuator/metrics` | Micrometer metrics (counts, timers, gauges) |
| `/actuator/metrics/{name}` | Specific metric with tags |
| `/actuator/env` | Environment properties (all sources, with masking) |
| `/actuator/beans` | All beans in the context with dependencies |
| `/actuator/mappings` | All @RequestMapping routes |
| `/actuator/loggers` | Logger levels; can be changed at runtime via POST |
| `/actuator/threaddump` | Current thread dump |
| `/actuator/heapdump` | Heap dump download |
| `/actuator/shutdown` | Graceful shutdown (disabled by default) |
| `/actuator/prometheus` | Prometheus-format metrics (requires micrometer-registry-prometheus) |

**Security**: by default in Spring Boot 3.x, only `/health` and `/info` are exposed over HTTP. Expose additional endpoints explicitly:
```properties
management.endpoints.web.exposure.include=health,info,metrics,loggers,prometheus
management.endpoint.health.show-details=when-authorized
```
Never expose `env`, `beans`, or `heapdump` publicly — they contain sensitive information.

**Health indicators**: Spring Boot auto-configures health indicators for DataSource, Redis, RabbitMQ, Kafka, Elasticsearch, and others. Custom indicators implement `HealthIndicator`:
```java
@Component
public class ExternalApiHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        return externalApiIsUp() ? Health.up().build() : Health.down().withDetail("reason", "timeout").build();
    }
}
```

### Embedded Server Model
Spring Boot embeds a servlet container (Tomcat by default) directly in the JAR. The application packages as an executable fat JAR (`java -jar app.jar`). No application server is required. The embedded server lifecycle is managed by Spring Boot.

- Default: **Tomcat** (via `spring-boot-starter-web`).
- Alternatives: **Jetty** (`spring-boot-starter-jetty`), **Undertow** (`spring-boot-starter-undertow`). Exclude tomcat from the web starter and add the alternative.
- Reactive: **Reactor Netty** (via `spring-boot-starter-webflux`). Non-blocking.
- Port: `server.port=8080` (default); `server.port=0` for a random port (useful in tests).
- Context path: `server.servlet.context-path=/api`.

Tomcat thread model (Spring MVC): one thread per request from a configurable thread pool (`server.tomcat.threads.max`, default 200). Reactor Netty (WebFlux): event loop model, far fewer threads handle many concurrent requests.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**Explain auto-configuration internals:**
"When the application starts, @EnableAutoConfiguration tells Spring to load a list of auto-configuration candidate classes. In Spring Boot 3 this list is in a file called AutoConfiguration.imports on the classpath. Each candidate is a @Configuration class decorated with @Conditional annotations — things like ConditionalOnClass, which activates the config only if a certain class is on the classpath, and ConditionalOnMissingBean, which backs off if you've already defined your own bean of that type. So if you have the PostgreSQL driver and HikariCP on the classpath but no DataSource bean defined, the DataSource auto-configuration activates and creates one from your application.properties. As soon as you define your own DataSource bean, ConditionalOnMissingBean fails and Boot's auto-config steps aside. The whole system is designed so your explicit configuration always wins."

**@ConfigurationProperties vs @Value:**
"@Value injects a single property value by key. It's fine for one or two properties. @ConfigurationProperties maps an entire prefix in the properties file to a Java object — the binding is type-safe, supports validation annotations, uses relaxed binding so kebab-case, camelCase, and environment variable forms all map to the same field, and IDE tools provide autocompletion. For anything beyond a trivial property, @ConfigurationProperties is cleaner and safer."

**What does a Spring Boot starter actually contain?**
"A starter is essentially just a dependency aggregation artifact — a pom file that pulls in a set of related libraries. spring-boot-starter-web pulls in spring-webmvc, Jackson, embedded Tomcat, and the core boot libraries. The behavior itself — the auto-configuration, the beans that get created — comes from spring-boot-autoconfigure, which is on the classpath because the starter pulled it in. The starter's job is just to make one dependency declaration bring in everything you need for a feature."

**Profile-specific configuration:**
"You activate a profile with the spring.profiles.active property — typically set as an environment variable in production or passed on the command line. Spring Boot then loads application-{profile}.properties in addition to the base application.properties, with the profile-specific values overriding the base. You can also annotate @Bean methods or entire @Configuration classes with @Profile so they only register for specific environments."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What problem does Spring Boot solve compared to plain Spring Framework?**
Plain Spring Framework requires significant XML or Java configuration: you declare the ApplicationContext, configure a DispatcherServlet, set up a DataSource, configure transaction management, etc. Spring Boot eliminates most of this through auto-configuration: it detects what is on the classpath and provides sensible defaults. It also provides embedded servers (no need to deploy to an external Tomcat), opinionated starter dependencies (no need to choose compatible versions), and Actuator for production observability. The goal is to go from zero to a running application with minimal boilerplate.

**[Junior] Q2: What does @SpringBootApplication do?**
It is a composed annotation equivalent to three annotations in one: `@SpringBootConfiguration` (a specialization of `@Configuration` marking this as the primary configuration class), `@EnableAutoConfiguration` (triggers auto-configuration), and `@ComponentScan` (scans the package and sub-packages of the annotated class for `@Component` and stereotype annotations). The class annotated with `@SpringBootApplication` is typically in the root package of the project so that `@ComponentScan` picks up all application classes.

**[Junior] Q3: How do you set a property in Spring Boot and where should the file be placed?**
The primary configuration file is `application.properties` or `application.yml` in `src/main/resources`. This is included in the JAR and is the baseline configuration. For environment-specific overrides, place an `application.properties` file in a `config/` directory alongside the running JAR — Spring Boot finds it automatically and it takes precedence over the packaged version. For production secrets, use environment variables (e.g., `SPRING_DATASOURCE_PASSWORD`) which take precedence over properties files.

**[Junior] Q4: What is an embedded server and why is it useful?**
Spring Boot packages an HTTP server (Tomcat by default) directly inside the JAR file. You run `java -jar app.jar` and the server starts. No external Tomcat or other application server needs to be installed or configured. This simplifies deployment (one artifact, one command), improves reproducibility across environments, and is the foundation of container-based (Docker) deployments where the application is self-contained.

**[Junior] Q5: What is the difference between application.properties and application-prod.properties?**
`application.properties` is the baseline configuration loaded in all environments. `application-prod.properties` is only loaded when the `prod` profile is active (`spring.profiles.active=prod`). Profile-specific files override values from the base file — they add to or replace individual properties. If the same key appears in both, the profile-specific file's value wins.

**[Mid] Q6: How does @ConditionalOnMissingBean enable overriding auto-configuration?**
`@ConditionalOnMissingBean` on a `@Bean` method means: only create this bean if no bean of the specified type already exists in the ApplicationContext. Spring Boot's auto-configuration classes use this extensively. When Spring processes bean definitions, user-defined `@Configuration` classes are processed before auto-configuration candidates (because `@Import(AutoConfigurationImportSelector.class)` runs after normal component scanning). So by the time auto-configuration runs, your explicitly-defined beans are already registered. The `@ConditionalOnMissingBean` check finds them and the auto-configured bean is skipped.

**[Mid] Q7: What is the property precedence order? Give three practical examples.**
The full order is in Section 1. Practical examples: (1) `server.port` in application.properties is 8080; passing `--server.port=9090` on the command line overrides it to 9090 (command-line arguments win). (2) `spring.datasource.password=localpass` in application.properties; setting `SPRING_DATASOURCE_PASSWORD=prodpass` as an OS environment variable overrides it in production (env vars are higher priority). (3) `logging.level.com.example=INFO` in application.properties; `application-prod.properties` has `logging.level.com.example=WARN` — when the prod profile is active, WARN wins (profile-specific overrides base).

**[Mid] Q8: What is relaxed binding in @ConfigurationProperties?**
Relaxed binding means that `app.mail.smtp-host`, `app.mail.smtpHost`, and the environment variable `APP_MAIL_SMTP_HOST` all bind to the same Java field `smtpHost` in a `@ConfigurationProperties(prefix="app.mail")` class. Spring Boot normalizes the property name forms. This is important for Kubernetes/Docker where environment variables are typically uppercase with underscores but properties files use kebab-case. `@Value` does NOT support relaxed binding — the key must match exactly.

**[Mid] Q9: How do you expose custom metrics with Actuator?**
Inject Micrometer's `MeterRegistry` and register metrics programmatically:
```java
@Service
public class OrderService {
    private final Counter ordersPlaced;

    public OrderService(MeterRegistry registry) {
        this.ordersPlaced = Counter.builder("orders.placed")
            .description("Total orders placed")
            .register(registry);
    }

    public void placeOrder(Order order) {
        ordersPlaced.increment();
        // ...
    }
}
```
The metric `orders.placed` then appears at `/actuator/metrics/orders.placed`. With `micrometer-registry-prometheus` on the classpath and the Prometheus endpoint exposed, it appears in Prometheus format at `/actuator/prometheus`.

**[Mid] Q10: What is the difference between @Component and auto-configuration classes?**
`@Component` (and its stereotypes) are your application's own classes — they are picked up by `@ComponentScan` which scans your project's packages. Auto-configuration classes are provided by Spring Boot and third-party libraries — they are NOT in your project packages, so component scan would not find them. They are loaded separately by `AutoConfigurationImportSelector` reading the imports file. This two-track loading is intentional: your components are always loaded, while auto-configuration is conditional and designed to be overridden.

**[Senior] Q11: Explain the mechanism Spring Boot uses to load auto-configuration classes in Spring Boot 3.x.**
Spring Boot 3.x (built on Spring Framework 6) replaced `META-INF/spring.factories` with `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. This file contains fully-qualified class names of auto-configuration candidates, one per line. `AutoConfigurationImportSelector` reads this file via `ImportCandidates.load()`. Each listed class must be annotated with `@AutoConfiguration` (a composed annotation of `@Configuration` + `@AutoConfigurationBefore/After` ordering hints). The file-based approach is more performant than `spring.factories` (a properties file with a multi-valued key) and allows tooling to validate entries at build time. The switch was part of Spring Boot 3's alignment with AOT (Ahead-of-Time) compilation and GraalVM native image support.

**[Senior] Q12: How would you write a custom auto-configuration starter?**
Four steps: (1) Create an autoconfigure module with your `@AutoConfiguration` class using appropriate `@Conditional` annotations. (2) Create `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` listing your class. (3) Create a starter module (just a POM/Gradle file) that depends on your autoconfigure module and any required third-party libraries. (4) Optionally create `META-INF/spring-configuration-metadata.json` for IDE auto-completion of properties. Follow the naming convention: `acme-spring-boot-autoconfigure` and `acme-spring-boot-starter`. The starter module has no code — it is purely a dependency aggregator.

**[Senior] Q13: What is Spring Boot's AOT (Ahead-of-Time) processing and why does it matter for GraalVM native images?**
Spring Boot 3.x introduced an AOT processing phase (`spring-boot-maven-plugin:process-aot`) that runs at build time. It pre-computes bean definitions, resolves conditions, generates source code for bean factories, and registers reflection/proxy hints for GraalVM. Without AOT, Spring's dynamic behavior (reflection, classpath scanning, conditional evaluation) is incompatible with GraalVM's closed-world assumption — the native compiler must know all reachable code at build time. AOT processing produces a deterministic, reflection-minimal representation of the application that GraalVM can compile to a native binary. The tradeoff: the build takes longer; the startup time drops from seconds to milliseconds; memory footprint is dramatically lower. Most Spring Boot features work with native images; a few dynamic patterns (e.g., runtime classpath scanning, some reflection-heavy libraries) require manual hints.

**[Senior] Q14: How does @ConfigurationProperties validation work and why is it better than validating in @PostConstruct?**
Adding `@Validated` to a `@ConfigurationProperties` class and Bean Validation annotations to fields triggers validation during context startup, before any application code runs. A startup failure with a clear message is far better than a runtime failure in a `@PostConstruct` method or, worse, a NullPointerException at request time. It is also declarative: the validation rules are co-located with the property definition, not scattered in lifecycle methods. Example: `@NotBlank private String host` fails immediately at startup if `app.mail.host` is missing, with a message identifying exactly which property is missing.

**[Senior] Q15: Describe graceful shutdown in Spring Boot and how you enable it.**
Graceful shutdown allows in-flight requests to complete before the server stops. Enabled with:
```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
```
When the JVM receives a SIGTERM (e.g., Kubernetes pod termination), Spring Boot stops accepting new requests on the embedded server and waits up to the timeout for active requests to complete. After the timeout, it forces shutdown. Spring's `SmartLifecycle` beans participate in the ordered shutdown phase — beans with lower `getPhase()` values stop later (the server itself has a high phase to stop early, while background tasks with lower phases stop first). Without graceful shutdown, SIGTERM kills the process immediately, potentially losing in-flight requests.

---

## 4. GOTCHAS & TRAPS

**Trap: Thinking auto-configuration is magic you cannot inspect**
`DEBUG=true` in application.properties (or `--debug`) prints the auto-configuration report at startup — it shows every auto-configuration class, which conditions passed, and which did not (and why). This is the first debugging tool to use when auto-configuration does not behave as expected.

**Trap: Placing @SpringBootApplication in a subpackage**
`@SpringBootApplication` triggers `@ComponentScan` on its own package and sub-packages. If it is placed in `com.example.web` instead of `com.example`, beans in `com.example.service` and `com.example.repository` are not scanned. Always place the main class at the root package.

**Trap: spring.factories vs AutoConfiguration.imports in Spring Boot 3**
`spring.factories` is still read in Spring Boot 3 for backward compatibility, but it is deprecated for auto-configuration registration. If you write a custom starter, use `AutoConfiguration.imports`. Mixing the two in the same project for the same purpose can cause double-loading or missed loading. Upgrade old starters to the new format when migrating to Spring Boot 3.

**Trap: @Value not supporting relaxed binding**
`@Value("${app.mail.smtp-host}")` requires the property to be named exactly `app.mail.smtp-host`. Setting `APP_MAIL_SMTP_HOST` as an environment variable does NOT bind to it. Use `@ConfigurationProperties` for any property that might be sourced from environment variables.

**Trap: Exposing sensitive Actuator endpoints publicly**
`management.endpoints.web.exposure.include=*` exposes everything including `/actuator/env` (all property values, including passwords — partially masked but not completely), `/actuator/heapdump` (full heap memory dump), and `/actuator/beans` (full wiring information). Always restrict to the minimum needed and protect with Spring Security.

**Trap: Not configuring management.server.port**
By default, Actuator shares the application port. In a production environment where the application is behind a load balancer, Actuator endpoints are also reachable via the load balancer. Set `management.server.port=8081` to expose Actuator on a separate internal-only port.

**Trap: Profile not activating because of property file order**
If `spring.profiles.active` is set in `application.properties` but you also set it as an environment variable, the environment variable wins (higher precedence). In Spring Boot 2.4+, profile-specific files cannot themselves activate other profiles (the `spring.profiles.active` key in a profile-specific file is ignored). Use `spring.profiles.include` for composing profiles.

---

## 5. COMPARISON TABLES

### @Value vs @ConfigurationProperties

| Feature | @Value | @ConfigurationProperties |
|---|---|---|
| Binding | Single property | Entire prefix → POJO |
| Relaxed binding | No | Yes |
| Default value | Yes (`${key:default}`) | Yes (Java field initializer) |
| SpEL support | Yes | No |
| Type conversion | Limited | Full (Duration, DataSize, custom) |
| Bean Validation | No | Yes (with @Validated) |
| IDE metadata support | No | Yes (spring-configuration-processor) |
| Best for | 1-2 properties, SpEL | Groups of related config |

### Auto-Configuration Conditional Annotations

| Annotation | Condition |
|---|---|
| @ConditionalOnClass | Class present on classpath |
| @ConditionalOnMissingClass | Class absent from classpath |
| @ConditionalOnBean | Bean of type exists |
| @ConditionalOnMissingBean | Bean of type absent ← most common |
| @ConditionalOnProperty | Property is set (and optionally matches value) |
| @ConditionalOnWebApplication | Running as a web application |
| @ConditionalOnExpression | SpEL expression evaluates to true |
| @ConditionalOnResource | A classpath resource exists |

### Embedded Server Comparison

| Server | Starter to exclude tomcat | Thread model | Best for |
|---|---|---|---|
| Tomcat (default) | — | Thread per request (default 200) | Standard MVC |
| Jetty | spring-boot-starter-jetty | Thread per request | Lower memory, HTTP/2 |
| Undertow | spring-boot-starter-undertow | NIO (worker + I/O threads) | High throughput |
| Reactor Netty | spring-boot-starter-webflux | Event loop (non-blocking) | Reactive WebFlux |

### Spring Boot 2.x vs 3.x Key Changes

| Area | Spring Boot 2.x | Spring Boot 3.x |
|---|---|---|
| Java baseline | Java 8+ | Java 17+ |
| Spring Framework | 5.x | 6.x |
| Jakarta EE | javax.* | jakarta.* |
| Auto-config registration | spring.factories | AutoConfiguration.imports |
| AOT / Native image | Limited | First-class support |
| Micrometer Tracing | Spring Cloud Sleuth | Micrometer Tracing built-in |
| Security defaults | Spring Security 5 | Spring Security 6 (new defaults) |

---

## 6. CODE/SNIPPETS

### Auto-Configuration Debug Output
```bash
# Run with --debug to print the conditions evaluation report
java -jar app.jar --debug

# EXPECTED OUTPUT (excerpt):
# ============================
# CONDITIONS EVALUATION REPORT
# ============================
#
# Positive matches:
# -----------------
#    DataSourceAutoConfiguration matched:
#       - @ConditionalOnClass found required classes 'javax.sql.DataSource', ...
#       - @ConditionalOnMissingBean (types: javax.sql.DataSource) did not find any beans
#
# Negative matches:
# -----------------
#    MongoAutoConfiguration:
#       - @ConditionalOnClass did not find required class 'com.mongodb.MongoClient'
```

### @ConfigurationProperties with Validation

```java
// src/main/java/com/example/config/AppProperties.java
@ConfigurationProperties(prefix = "app")
@Validated
public class AppProperties {

    @NotBlank
    private String name;

    @Min(1) @Max(100)
    private int maxConnections = 10;

    @NotNull
    @DurationUnit(ChronoUnit.SECONDS)
    private Duration requestTimeout = Duration.ofSeconds(30);

    private final Cache cache = new Cache();

    public static class Cache {
        private boolean enabled = true;
        private Duration ttl = Duration.ofMinutes(5);
        // getters/setters
    }
    // getters/setters
}

// application.properties
// app.name=my-service
// app.max-connections=20
// app.request-timeout=60s
// app.cache.ttl=10m

// Register in @SpringBootApplication or a @Configuration class:
// @EnableConfigurationProperties(AppProperties.class)

// EXPECTED BEHAVIOUR: if app.name is missing, context fails at startup:
// Binding validation errors on app:
//   Field error in object 'app' on field 'name': rejected value [null]; must not be blank
```

### Custom Health Indicator

```java
@Component
public class PaymentServiceHealthIndicator implements HealthIndicator {

    private final PaymentGatewayClient client;

    public PaymentServiceHealthIndicator(PaymentGatewayClient client) {
        this.client = client;
    }

    @Override
    public Health health() {
        try {
            client.ping();
            return Health.up()
                .withDetail("url", client.getBaseUrl())
                .build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("error", e.getMessage())
                .build();
        }
    }
}

// GET /actuator/health
// EXPECTED OUTPUT:
// {
//   "status": "UP",
//   "components": {
//     "paymentService": {
//       "status": "UP",
//       "details": { "url": "https://api.stripe.com" }
//     },
//     "db": { "status": "UP" },
//     "diskSpace": { "status": "UP" }
//   }
// }
```

### Accessing the Auto-Configuration Conditions Report Programmatically

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(Application.class);
        app.setLogStartupInfo(true);  // default true
        ConfigurableApplicationContext ctx = app.run(args);

        // Auto-configuration report is also available as a bean:
        ConditionEvaluationReport report =
            ctx.getBean(ConditionEvaluationReport.class);
        report.getConditionAndOutcomesBySource().forEach((source, outcomes) -> {
            // inspect each auto-config class and its outcomes
        });
    }
    // EXPECTED BEHAVIOUR: report contains all positive and negative matches,
    // useful for debugging why a specific auto-configuration did or did not activate.
}
```

### Profile-Specific Beans

```java
@Configuration
public class DataSourceConfig {

    @Bean
    @Profile("!prod")                  // active for all profiles except prod
    public DataSource localDataSource() {
        return DataSourceBuilder.create()
            .url("jdbc:h2:mem:testdb")
            .build();
        // EXPECTED: used in dev/test; H2 in-memory DB
    }

    @Bean
    @Profile("prod")                   // active only in prod
    public DataSource productionDataSource(AppProperties props) {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(props.getDatasource().getUrl());
        config.setMaximumPoolSize(20);
        return new HikariDataSource(config);
        // EXPECTED: used in prod; reads from environment variables / external config
    }
}
```

### Graceful Shutdown Configuration

```properties
# application.properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s
server.port=8080

# EXPECTED BEHAVIOUR:
# On SIGTERM: server stops accepting new requests immediately.
# In-flight requests have up to 30s to complete.
# After 30s, process exits regardless.
# Kubernetes terminationGracePeriodSeconds should be > 30 + pre-stop hook delay.
```

---

## 7. RED FLAGS

**Red flag: "Auto-configuration is magic; I just add a starter and it works."**
Stronger answer: Auto-configuration is conditional bean registration. Each auto-configuration class has `@Conditional` annotations that check classpath, existing beans, and properties. You can inspect exactly which conditions passed or failed by running with `--debug`. Understanding the mechanism lets you override any auto-configured bean simply by declaring your own. It is not magic — it is a well-documented conditional configuration system.

**Red flag: "I override auto-configuration by putting my config class first."**
Stronger answer: Class ordering is not the override mechanism. `@ConditionalOnMissingBean` is. User-defined `@Configuration` classes are processed before auto-configuration candidates by design (component scan happens first). Your bean is registered; when auto-config runs, `@ConditionalOnMissingBean` finds your bean and skips the auto-configured one. The mechanism is conditional, not order-based.

**Red flag: "@Value supports relaxed binding."**
Stronger answer: It does not. `@Value` requires the exact property key as written. `@ConfigurationProperties` supports relaxed binding — the same property can be expressed as kebab-case, camelCase, or an uppercase environment variable and Spring normalizes all forms to the same field. This matters significantly in containerized environments.

**Red flag: "I expose all Actuator endpoints with management.endpoints.web.exposure.include=*"**
Stronger answer: This is a security risk in production. The `/env` endpoint exposes all property sources including partially-masked secrets. The `/heapdump` endpoint provides a full heap dump allowing extraction of secrets from memory. The `/beans` endpoint exposes internal application structure. In production, expose only what monitoring infrastructure needs (typically `/health`, `/info`, `/metrics`, `/prometheus`) and protect them with Spring Security or a separate management port.

**Red flag: "I use spring.profiles.active in application.properties to set the default profile."**
Stronger answer: Setting `spring.profiles.active` in `application.properties` hard-codes the profile, which means you cannot override it with an environment variable if the file ships in the JAR (because internal properties files are lower priority than env vars, but the profile activation from the internal file is processed early). The conventional approach is to not set `spring.profiles.active` in the packaged artifact — let deployment infrastructure (env var, command-line arg) specify the profile. Use `spring.profiles.default` to set a fallback if no profile is specified.

**Red flag: Describing the embedded server as "Tomcat replaces the JVM" or "Tomcat is packaged separately."**
Stronger answer: The embedded server is a library — just a JAR included in the fat JAR artifact. Spring Boot starts it programmatically as part of the ApplicationContext refresh. `java -jar app.jar` runs the `main()` method, which starts the Spring context, which starts the embedded server. The server is started and stopped under Spring's lifecycle management. The entire application, including server, is one process.

---

## 8. CHEAT SHEET

```
AUTO-CONFIGURATION MECHANISM
  @SpringBootApplication
    → @EnableAutoConfiguration
    → AutoConfigurationImportSelector
    → reads META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
    → each listed class is a @Configuration with @Conditional annotations
    → conditions evaluated; passing configs register their beans
    → @ConditionalOnMissingBean = "back off if user defined this bean"
  Debug: java -jar app.jar --debug  → prints conditions evaluation report

KEY CONDITIONALS
  @ConditionalOnClass        → class on classpath
  @ConditionalOnMissingBean  → no bean of type exists (← override hook)
  @ConditionalOnProperty     → property is set / has specific value
  @ConditionalOnWebApplication → web context

PROPERTY PRECEDENCE (highest wins)
  1. Command-line args       (--key=value)
  2. OS env vars             (SPRING_DATASOURCE_URL)
  3. application-{profile}.properties (outside jar)
  4. application.properties (outside jar)
  5. application-{profile}.properties (inside jar)
  6. application.properties (inside jar)  ← default

@VALUE vs @CONFIGURATIONPROPERTIES
  @Value                            @ConfigurationProperties(prefix=...)
  Single key injection              Entire prefix → POJO
  No relaxed binding                Relaxed binding (kebab ↔ camelCase ↔ ENV_VAR)
  No Bean Validation                @Validated + JSR-380 annotations
  SpEL supported                    No SpEL

PROFILES
  spring.profiles.active=prod        → activate via env var or CLI
  application-prod.properties        → loaded only when prod active
  @Profile("prod") on @Bean          → bean registered only when prod active
  spring.profiles.group.prod=db,log  → Boot 2.4+ profile groups

STARTERS = dependency aggregators (no code; just pull in libraries)
  spring-boot-starter-web         → spring-webmvc + Jackson + Tomcat
  spring-boot-starter-data-jpa    → spring-data-jpa + Hibernate + HikariCP
  spring-boot-starter-test        → JUnit 5 + Mockito + AssertJ + Spring Test

ACTUATOR KEY ENDPOINTS
  /actuator/health        → UP/DOWN (safe to expose)
  /actuator/metrics       → Micrometer metrics
  /actuator/prometheus    → Prometheus format (add micrometer-registry-prometheus)
  /actuator/loggers       → view/change log levels at runtime
  /actuator/env           → all properties — SENSITIVE, restrict access
  /actuator/heapdump      → heap dump — SENSITIVE, restrict access
  Expose: management.endpoints.web.exposure.include=health,info,metrics,prometheus
  Separate port: management.server.port=8081

EMBEDDED SERVER DEFAULTS
  Spring MVC:    Tomcat, port 8080, max 200 threads
  WebFlux:       Reactor Netty, event loop
  server.port=0  → random port (for tests)
  server.shutdown=graceful + spring.lifecycle.timeout-per-shutdown-phase=30s

SPRING BOOT 3.x NOTES
  Java 17+ required
  jakarta.* namespace (not javax.*)
  AutoConfiguration.imports replaces spring.factories for auto-config
  AOT processing for GraalVM native images: mvn spring-boot:process-aot
```

---

## 9. RAPID-FIRE

1. **What does @EnableAutoConfiguration do?** → Imports AutoConfigurationImportSelector which loads and conditionally activates auto-configuration classes from the classpath.
2. **How do you override a Spring Boot auto-configured bean?** → Declare your own @Bean of the same type; @ConditionalOnMissingBean in the auto-configuration will back off.
3. **Where does Spring Boot 3.x look for auto-configuration class names?** → META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports.
4. **What is @ConditionalOnMissingBean?** → Activates the bean definition only if no bean of the specified type is already registered — the hook for user override.
5. **Which property source has the highest precedence?** → Command-line arguments (--key=value).
6. **Does @Value support relaxed binding?** → No — key must match exactly.
7. **What is a Spring Boot starter?** → A dependency-only artifact (no code) that aggregates related libraries so one dependency declaration brings in everything needed for a feature.
8. **How do you activate a profile?** → spring.profiles.active=prod via command-line, environment variable, or application.properties.
9. **Which Actuator endpoints are safe to expose publicly?** → /health and /info; keep /env and /heapdump restricted.
10. **What is the default embedded server and its thread pool default?** → Tomcat; 200 threads maximum (server.tomcat.threads.max).
11. **What does running with --debug do for auto-configuration?** → Prints the conditions evaluation report showing which auto-configurations matched and which did not, and why.
12. **What is graceful shutdown and how do you enable it?** → Allows in-flight requests to complete before stopping; enabled with server.shutdown=graceful and a timeout.
13. **What Java version does Spring Boot 3.x require?** → Java 17 minimum.
14. **What is the difference between application.properties inside vs outside the JAR?** → External files (in config/ directory or current directory) have higher precedence than the packaged file, allowing ops to override config without rebuilding.
15. **How do you validate @ConfigurationProperties at startup?** → Add @Validated to the class and JSR-380 annotations (@NotBlank, @Min, etc.) to fields; Spring validates during context initialization and fails fast with a descriptive error.
