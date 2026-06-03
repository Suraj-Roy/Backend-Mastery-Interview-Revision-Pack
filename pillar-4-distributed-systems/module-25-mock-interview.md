# Module 25 — Final Integration: Mock Interview

This file tests. It does not teach. If you cannot answer a question cold, that is the signal — go back to the relevant module, then return here.

---

## 1. MOCK INTERVIEW QUESTIONS

Each question is followed by a model answer and a one-line note on what the interviewer is actually probing for.

---

**Q1. What happens inside the JVM when you call `new HashMap<>()` and then add 17 entries?**

**Model Answer:**
`new HashMap<>()` allocates an array of 16 `Node<K,V>[]` (the default initial capacity) and sets the load factor to 0.75. Adding entries 1–12 hashes each key, computes `(n-1) & hash` to find the bucket index, and inserts as a linked list node. When the 13th entry is added (12 = 16 × 0.75 threshold), the map resizes: a new array of 32 buckets is allocated, all existing entries are rehashed and redistributed. The 13th, 14th, 15th, 16th, and 17th entries go into the new 32-bucket table. If any bucket's linked list grows to 8 nodes AND the table size is ≥ 64, that bucket is treeified to a red-black tree (O(log n) vs O(n) worst case).

**Probing for:** Deep JVM/collections knowledge; not just "it resizes" but when and how. Treeification detail separates strong candidates from memorizers.

---

**Q2. Explain the difference between `synchronized`, `ReentrantLock`, and `volatile`. When would you use each?**

**Model Answer:**
`volatile` guarantees visibility (writes are immediately visible to other threads) but not atomicity. Use it for a simple boolean flag (e.g., `running = false` to stop a thread) where you have one writer and multiple readers and no compound check-then-act.

`synchronized` provides mutual exclusion and visibility via monitor locks. It is re-entrant by default. Use it for simple critical sections where you don't need timed lock acquisition or interruptibility.

`ReentrantLock` provides the same guarantees as `synchronized` plus: timed `tryLock(timeout)`, interruptible lock acquisition (`lockInterruptibly()`), fairness policy (prevent starvation), and `Condition` objects for multiple wait sets. Use it when you need any of those advanced features or when profiling shows `synchronized` is a contention bottleneck (ReentrantLock can be faster under high contention with fairness=false).

For modern Java 21 code with virtual threads, prefer `synchronized` or higher-level concurrency utilities (`java.util.concurrent`) over raw `ReentrantLock` unless you specifically need its advanced features.

**Probing for:** Concurrency fundamentals. Interviewers want to hear "visibility but not atomicity" for volatile — that distinction is a shibboleth.

---

**Q3. You have a Spring Boot service where a `@Transactional` method calls another `@Transactional` method in the same class. The inner transaction is annotated with `REQUIRES_NEW`. Does it create a new transaction? Why or why not?**

**Model Answer:**
No, it does not. Spring's `@Transactional` is implemented via AOP proxy. When you call a method on `this` within the same class, you bypass the proxy and invoke the raw bean method directly. Spring never intercepts the call and never creates a new transaction. The inner method executes in the same transaction as the outer, regardless of the propagation level.

The fix: inject the bean into itself via `@Autowired` (not elegant) or refactor the inner method into a separate Spring-managed bean. With Spring Boot 3.x and `@EnableAspectJAutoProxy(exposeProxy = true)` plus `AopContext.currentProxy()`, you can retrieve the proxy, but the separate bean approach is cleaner.

**Probing for:** This is one of the most common Spring production bugs. Interviewers use it to separate "knows @Transactional" from "understands the proxy mechanism."

---

**Q4. Explain the N+1 query problem. How does it manifest with JPA and how do you fix it?**

**Model Answer:**
N+1 occurs when fetching a list of N entities triggers N additional queries to fetch each entity's lazy-loaded associations. Example: `List<Order> orders = orderRepo.findAll()` returns 100 orders; accessing `order.getItems()` on each triggers 100 separate SELECTs for line items — 101 total queries instead of 1.

Fix options:
1. `JOIN FETCH` in JPQL: `SELECT o FROM Order o JOIN FETCH o.items WHERE o.status = :status` — fetches orders + items in one query. Use for `@ManyToOne` and `@OneToOne`. For `@OneToMany` with multiple collections, JOIN FETCH causes a Cartesian product — use option 2.
2. `@EntityGraph(attributePaths = {"items"})` on the repository method — cleaner than JPQL for simple cases.
3. Batch loading: `@BatchSize(size = 50)` on the collection — Hibernate issues `WHERE id IN (...)` queries in batches instead of one-by-one.
4. For multiple collections: use `@Fetch(FetchMode.SUBSELECT)` or split into separate queries with `@EntityGraph` per collection.

Detection: enable `spring.jpa.show-sql=true` + `logging.level.org.hibernate.SQL=DEBUG` in development, or use `datasource-proxy` + `p6spy` in integration tests that assert on query count.

**Probing for:** Practical Hibernate knowledge. Nearly every production JPA application has N+1 bugs. Candidates who know the fix but not the detection are half-prepared.

---

**Q5. How does Kafka guarantee message ordering? What happens to ordering when you have 3 consumers in a consumer group reading from a topic with 3 partitions?**

**Model Answer:**
Kafka guarantees ordering only within a partition. Messages with the same partition key are always routed to the same partition, so they are consumed in the order they were produced.

With 3 consumers and 3 partitions, Kafka assigns one partition per consumer. Consumer 1 reads partition 0, Consumer 2 reads partition 1, Consumer 3 reads partition 2. Ordering is preserved within each partition-consumer pair. There is no ordering guarantee across partitions — Consumer 1 may consume message A from partition 0 before Consumer 2 consumes message B from partition 1, even if B was produced before A globally.

Practical implication: if you need all events for a given `orderId` to be processed in order, use `orderId` as the partition key. All events for that order go to the same partition, consumed by the same consumer, in order.

What happens if you add a 4th consumer to a 3-partition topic? One consumer sits idle with no partition assigned. Consumer group partition assignment is 1:1 — max parallelism = number of partitions.

**Probing for:** Whether the candidate understands the partition = unit of parallelism AND the ordering guarantee boundary. "Kafka guarantees order" is the wrong answer. "Within a partition" is the correct qualification.

---

**Q6. What is the difference between `EAGER` and `LAZY` loading in JPA? What is the default for `@OneToMany` and `@ManyToOne`?**

**Model Answer:**
`EAGER` loading fetches the associated entity in the same query (via JOIN or a secondary query) when the parent is fetched. `LAZY` loading defers fetching until the association is first accessed (via proxy).

Defaults: `@OneToMany` and `@ManyToMany` default to `LAZY`. `@ManyToOne` and `@OneToOne` default to `EAGER`.

The `@ManyToOne` EAGER default is a common trap: fetching a list of 1,000 `OrderItem` entities automatically JOINs in the `Order` for each one, even if you don't need the Order. Best practice: override all associations to `LAZY` and fetch eagerly only when needed via `JOIN FETCH` or `@EntityGraph`. Never rely on EAGER for `@OneToMany` — it will produce a Cartesian product.

Additionally: accessing a LAZY association outside a transaction (after the `EntityManager` is closed) throws `LazyInitializationException`. Fix: open a transaction, use `JOIN FETCH`, use a DTO projection, or enable `spring.jpa.open-in-view=false` and fix the actual transaction boundary (recommended — `open-in-view=true` is an anti-pattern that silently keeps the EntityManager open per HTTP request).

**Probing for:** Default fetch types + the LazyInitializationException trap + the open-in-view anti-pattern. All three together signal production experience.

---

**Q7. Redis is used in your system as a cache. Describe three failure scenarios and how your system behaves in each.**

**Model Answer:**
1. **Cache miss under normal load (individual key eviction / TTL expiry):** Cache-aside pattern — the application queries the DB on miss, populates the cache, and returns the result. Small latency increase, no outage.

2. **Redis node down (single node or master in a cluster):** Sentinel or Cluster mode handles failover. During failover (typically 15-30s with Redis Sentinel), all cache reads miss and hit the DB. If the DB cannot absorb the redirected load, this cascades. Mitigation: size the DB connection pool to handle peak cache-miss load; add circuit breakers on DB calls during Redis downtime.

3. **Cache stampede / thundering herd (popular key expires simultaneously):** Hundreds of concurrent requests miss the cache and all query the DB for the same key. Mitigation: (a) mutex — one request acquires a distributed lock, fetches from DB, populates cache; others wait or return stale; (b) probabilistic early expiration — refresh the cache slightly before TTL expires; (c) local in-process cache (Caffeine) as L1 in front of Redis absorbs stampedes at the single-instance level.

**Probing for:** Defensive design thinking. The question is about failure modes, not happy-path caching. Candidates who only describe the happy path are not production-ready.

---

**Q8. You have a microservice that calls three downstream services synchronously. What patterns would you apply to make it resilient?**

**Model Answer:**
1. **Circuit Breaker (Resilience4j):** Wrap each downstream call. If service B fails 50% of the time over a 10-second window, open the circuit and return a fallback. This prevents thread pool exhaustion in my service.

2. **Bulkhead:** Isolate each downstream call in its own thread pool (or semaphore-based bulkhead). If service C is slow and all threads are blocked waiting for it, service A and B calls still have capacity.

3. **Timeout:** Every HTTP call must have a connect timeout and a read timeout. Default RestTemplate/WebClient have no timeout — a hanging downstream service will hang your threads forever.

4. **Retry with exponential backoff and jitter:** For transient failures (network blip, 503). Max 3 retries; jitter prevents synchronized retry storms.

5. **Fallback:** If the circuit is OPEN, return a cached response, a degraded response, or a 503 with Retry-After. Never return an empty response silently — callers cannot distinguish an empty result from an error.

6. **Async where possible:** If the three calls are independent, execute them concurrently via `CompletableFuture.allOf()`. This cuts latency from sum(A+B+C) to max(A,B,C).

**Probing for:** Resilience pattern depth. Mentioning "circuit breaker" alone is table stakes. Bulkhead isolation, timeout configuration, and the async parallelism angle separate strong answers.

---

**Q9. What is the difference between Kafka's `at-least-once`, `at-most-once`, and `exactly-once` delivery semantics? Which does Kafka provide by default?**

**Model Answer:**
- **At-most-once:** Message may be lost, never duplicated. Producer sends and forgets (`acks=0`). Default for non-critical fire-and-forget metrics.
- **At-least-once:** Message is never lost, may be duplicated. Producer retries on failure (`acks=all`, retries > 0). Consumer commits offset only after processing. If the consumer crashes after processing but before committing, it re-processes the message on restart. This is Kafka's default for most production configurations.
- **Exactly-once:** Message is processed exactly once, no loss and no duplication. Requires: idempotent producer (`enable.idempotence=true`), transactional API (`producer.initTransactions()`, `beginTransaction()`, `commitTransaction()`), and consumer isolation level `read_committed`.

Default: Kafka provides at-least-once by default with `acks=1` (producer) and auto-commit enabled (consumer). For at-least-once without auto-commit: `enable.auto.commit=false`, commit after processing.

Exactly-once has performance overhead (~10-15%). Most systems achieve the same practical outcome with at-least-once + idempotent consumers (the consumer checks whether the event has been processed before acting, using the event ID).

**Probing for:** Exact semantics knowledge plus the realistic "idempotent consumer" alternative to EOS overhead. Candidates who say "Kafka guarantees exactly-once" without qualification are misremembering.

---

**Q10. What is the `CompletableFuture` API in Java? How is it different from a `Future`? Show how you'd run three independent calls in parallel and aggregate the results.**

**Model Answer:**
`Future<T>` (Java 5) represents an async computation but only supports blocking retrieval (`get()`) and cancellation (`cancel()`). You cannot compose or chain `Future` instances without blocking.

`CompletableFuture<T>` (Java 8) is a `Future` that is also a `CompletionStage`: it supports non-blocking composition (`thenApply`, `thenCompose`, `thenCombine`), exception handling (`exceptionally`, `handle`), and manual completion (`complete(value)`).

```java
// Run three independent service calls in parallel, aggregate results
CompletableFuture<UserProfile>   userFuture    = CompletableFuture.supplyAsync(
        () -> userService.getProfile(userId), executor);

CompletableFuture<List<Order>>   ordersFuture  = CompletableFuture.supplyAsync(
        () -> orderService.getRecentOrders(userId), executor);

CompletableFuture<LoyaltyPoints> loyaltyFuture = CompletableFuture.supplyAsync(
        () -> loyaltyService.getPoints(userId), executor);

CompletableFuture<DashboardData> dashboard = CompletableFuture
        .allOf(userFuture, ordersFuture, loyaltyFuture)
        .thenApply(v -> new DashboardData(
                userFuture.join(),    // join() is safe here — all futures are complete
                ordersFuture.join(),
                loyaltyFuture.join()
        ));

DashboardData result = dashboard.get(3, TimeUnit.SECONDS); // timeout the aggregate
// EXPECTED OUTPUT: DashboardData{user=..., orders=[...], loyalty=...}
//   Latency = max(user, orders, loyalty) instead of sum
```

Key points: always provide a named `executor` — `supplyAsync` without an executor uses the common ForkJoinPool, which is shared and can starve if blocking I/O is used. With Java 21 virtual threads, you can use `Executors.newVirtualThreadPerTaskExecutor()`.

**Probing for:** Async composition knowledge + the thread pool gotcha. "Just use `allOf`" without the executor caveat is a partial answer.

---

**Q11. What is Bean Validation (JSR 380) in Spring Boot and what happens if you forget `@Validated` on a class vs `@Valid` on a method parameter?**

**Model Answer:**
Bean Validation (Hibernate Validator is the reference implementation) validates annotated fields via `@NotNull`, `@Size`, `@Email`, `@Pattern`, etc. Spring Boot auto-configures it.

`@Valid` on a `@RequestBody` parameter in a `@RestController` triggers validation of the incoming request body. A constraint violation throws `MethodArgumentNotValidException`, which Spring's default error handling converts to a 400 response.

`@Validated` on a Spring bean class enables method-level validation (parameters and return values) via AOP. Without `@Validated` on the class, `@NotNull` annotations on method parameters are ignored at the Spring proxy level.

The common trap: annotating a method parameter with `@NotNull` on a `@Service` class but forgetting `@Validated` on the class. The validation silently does nothing. The fix: add `@Validated` to the class (or use it at the `@Controller` layer where Spring MVC handles it automatically via `@Valid`).

Another trap: `@Valid` and `@Validated` are not interchangeable on method parameters. `@Valid` triggers bean validation cascade (validates nested objects). `@Validated` enables group-based validation (`@Validated(OnCreate.class)`).

**Probing for:** Practical Spring validation pitfalls — the silent failure of missing `@Validated` is a real bug candidates have shipped.

---

**Q12. Describe how Spring Security's filter chain works. How would you secure one endpoint for `ROLE_ADMIN` only and leave all other endpoints requiring authentication?**

**Model Answer:**
Spring Security implements a `FilterChainProxy` — a servlet filter that delegates to a chain of `SecurityFilterChain` beans. Each filter in the chain handles one concern: `UsernamePasswordAuthenticationFilter` processes form login, `BearerTokenAuthenticationFilter` processes JWT tokens, `ExceptionTranslationFilter` converts `AuthenticationException` / `AccessDeniedException` to HTTP 401/403.

For a JWT-secured REST API in Spring Boot 3.x with Spring Security 6.x:

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity          // enables @PreAuthorize, @PostAuthorize
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http,
                                           JwtAuthConverter jwtConverter) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)         // stateless API — CSRF not applicable
            .sessionManagement(s -> s
                    .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/actuator/health").permitAll()
                    .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                    .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                    .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter))
            );
        return http.build();
    }
}
// EXPECTED OUTPUT: GET /api/v1/admin/users with ROLE_USER → 403 Forbidden
//                  GET /api/v1/admin/users with ROLE_ADMIN → 200 OK
//                  GET /actuator/health → 200 OK (no auth)
```

Key Security 6.x changes: `WebSecurityConfigurerAdapter` is removed; `authorizeRequests()` is replaced by `authorizeHttpRequests()`; lambda DSL is mandatory.

**Probing for:** Security 6.x API fluency + the CSRF/stateless nuance + the filter chain mental model. Candidates who describe Spring Security 4-style with `extends WebSecurityConfigurerAdapter` are showing outdated knowledge.

---

**Q13. What is the CAP theorem and how does it apply to choosing between PostgreSQL and Cassandra?**

**Model Answer:**
CAP theorem: a distributed data store can provide at most two of three guarantees simultaneously — Consistency (every read returns the latest write), Availability (every request gets a non-error response), and Partition tolerance (the system continues operating despite network partitions). Since network partitions are unavoidable in any distributed system, the real choice is between CP (consistency + partition tolerance) and AP (availability + partition tolerance).

PostgreSQL in a single-primary setup is effectively CP: during a network partition, replicas may be unreachable, and rather than return stale data, it returns an error or waits for the primary. It sacrifices availability to preserve consistency. This makes it correct for financial transactions, inventory, and any domain where seeing stale data is unacceptable.

Cassandra is AP by design: it is a leaderless, Dynamo-style system. During a partition, any node can accept a write and will reconcile later using last-write-wins (LWW) conflict resolution. Availability is preserved at the cost of potential stale reads. Consistency is tunable via `CONSISTENCY LEVEL` (ONE, QUORUM, ALL) — at `CONSISTENCY QUORUM` (W + R > N), you get strong consistency but at the cost of the availability benefit.

When to choose which: PostgreSQL for transactional data with complex relationships and ACID requirements. Cassandra for write-heavy workloads at global scale (time-series, event logs, chat messages, IoT telemetry) where eventual consistency is acceptable and horizontal write scale is the primary requirement.

**Probing for:** Nuanced CAP positioning — not just "CP vs AP" but why, what "partition" means in practice, and whether the candidate knows Cassandra's tunable consistency. "Cassandra is eventually consistent" without mentioning QUORUM is an incomplete answer.

---

**Q14. How does garbage collection work in Java 21? What is ZGC and when would you use it over G1GC?**

**Model Answer:**
Java 21's default GC is G1GC (Generational Garbage Collector). The heap is divided into regions (default ~1-32 MB each) tagged as Eden, Survivor, Old, or Humongous. Young generation collection (minor GC) is frequent and fast (sub-50ms). G1 performs mixed GCs to collect Old generation regions incrementally, targeting a pause time goal (`-XX:MaxGCPauseMillis=200`). G1GC is a good default for most server applications.

ZGC (Z Garbage Collector) is a fully concurrent GC introduced in JDK 15 (production-ready) and made generational in JDK 21 (`-XX:+UseZGC` + `-XX:+ZGenerational`). ZGC achieves sub-millisecond pause times regardless of heap size (tested on heaps > 1TB). It does most of its work concurrently with application threads using load barriers. Trade-off: higher CPU overhead (10-20% more than G1GC) due to concurrent work.

Use ZGC when: your application has strict p99/p999 latency SLAs that GC pauses violate (e.g., trading systems, real-time gaming, interactive APIs where > 50ms pauses are unacceptable). Use G1GC when: you want predictable throughput with acceptable latency, or CPU budget is tight.

Java 21 also introduced virtual threads (Project Loom), which changes GC pressure patterns: millions of virtual threads means more objects but they are typically short-lived, which actually benefits generational GCs.

**Probing for:** GC maturity — not just naming the GCs but understanding the trade-off (pause time vs CPU overhead) and when each applies. Generational ZGC in Java 21 is a specific current detail that separates up-to-date candidates.

---

**Q15. Walk me through exactly what happens when a Spring Boot application starts, from `main()` to the first HTTP request being served.**

**Model Answer:**
1. `SpringApplication.run(App.class, args)` creates a `SpringApplication` instance, infers the application type (SERVLET, REACTIVE, NONE), and loads `SpringApplicationRunListeners` from `spring.factories`.
2. `ApplicationContext` is created — for a web application, a `AnnotationConfigServletWebServerApplicationContext`.
3. Environment is prepared: `application.yml` / `application.properties` are loaded, `@PropertySource` files, system properties, environment variables are merged in priority order.
4. `@ComponentScan` scans the base package for `@Component`, `@Service`, `@Repository`, `@Controller`, `@Configuration` classes.
5. All `@Configuration` classes are processed; `@Bean` methods are registered as `BeanDefinition` objects.
6. Auto-configuration: `spring.factories` / `AutoConfiguration.imports` is read; all `@AutoConfiguration` classes are loaded conditionally (`@ConditionalOnMissingBean`, `@ConditionalOnClass`, etc.). This is where `DataSourceAutoConfiguration`, `JpaAutoConfiguration`, `SecurityAutoConfiguration`, etc. are evaluated.
7. Bean instantiation: `BeanFactory` instantiates beans in dependency order. Constructor injection is resolved. `@PostConstruct` methods run.
8. `ApplicationRunner` / `CommandLineRunner` beans execute (e.g., cache warm-up, schema validation).
9. The embedded web server (Tomcat by default) starts, binds to port 8080 (or configured port), registers the `DispatcherServlet`.
10. `ApplicationReadyEvent` is published; readiness probe returns UP.
11. Incoming HTTP request → `DispatcherServlet` → `HandlerMapping` maps URL to `@RequestMapping` method → `HandlerAdapter` invokes it → `MessageConverter` serializes the response → 200 returned.

**Probing for:** Depth of Spring Boot internals knowledge. The auto-configuration mechanism, bean lifecycle ordering, and the `ApplicationReadyEvent` vs `ApplicationStartedEvent` distinction are shibboleth details. Candidates who say "Spring scans and starts" are describing < 10% of what happens.

---

## 2. ONE FULL SYSTEM DESIGN PROMPT

### "Design a ride-sharing backend (Uber/Lyft style)"

**Clarifying Questions to Ask:**
- What features are in scope? (ride request, driver matching, live tracking, payments, ratings?)
- Scale: how many cities, DAU, concurrent rides?
- Consistency for what? (matching must be consistent; location updates can be eventual)
- Driver and rider apps — mobile-first?

**Assumed Scope:** Rider requests a ride → system finds nearest available driver → driver accepts → live location tracking during ride → payment on completion. Scale: 5M DAU, 500K concurrent rides at peak.

---

**Step 1 — Requirements**

Functional:
- Rider: request ride, see nearby drivers, track driver in real time, pay on completion
- Driver: go online/offline, accept/decline trips, navigate to pickup
- Matching: find nearest available driver within N km
- Pricing: surge pricing based on supply/demand
- Payment: charge rider, pay driver

Non-Functional:
- Location updates: every 4 seconds from active driver apps → 500K drivers × 15/min = 7,500 QPS write
- Matching latency: < 5 seconds from request to match
- Ride tracking: < 5 second delay on location
- Payments: ACID, no double-charge
- Availability: 99.99% for ride request flow

---

**Step 2 — Estimation**

- Active drivers: 500K; location update every 4s → 125,000 location writes/sec
- Location record: 64 bytes (driverId, lat, lng, timestamp) → 8 MB/s write throughput
- Ride records: 500K rides/day × 1KB = 500 MB/day → manageable in PostgreSQL
- Trip tracking events: 500K rides × 15 min avg × 15 updates/min = 112.5M events/day

---

**Step 3 — API Design**

```
POST /v1/rides/request        body: {riderId, pickupLat, pickupLng, destLat, destLng}
GET  /v1/rides/{rideId}       → ride status, driver location, ETA
POST /v1/rides/{rideId}/cancel
POST /v1/drivers/location     body: {driverId, lat, lng, timestamp}  (called every 4s)
POST /v1/drivers/availability body: {driverId, status: ONLINE|OFFLINE}
POST /v1/rides/{rideId}/complete → triggers payment
GET  /v1/rides/{rideId}/fare  → estimated fare with surge multiplier
```

---

**Step 4 — High-Level Architecture**

```
ASCII DIAGRAM — Ride-Sharing Backend

  [Rider App]                             [Driver App]
       │                                       │
       │ HTTPS                                 │ HTTPS + WebSocket
       ▼                                       ▼
  API Gateway / Load Balancer ──────────────────────────────────
       │                                       │
       ├──► Ride Service ─────────┐            ├──► Location Service
       │    (stateless, N nodes)  │            │    (stateless, N nodes)
       │    PostgreSQL (rides,     │            │    Redis Geo (driverId → lat/lng)
       │    ride_state machine)    │            │    [GEOADD / GEORADIUS]
       │                          │            │
       │                          ▼            │
       │                   [Kafka: ride.events] ◄──── Location updates
       │                          │
       │              ┌───────────┴────────────┐
       │              ▼                        ▼
       │        Matching Service          Notification Service
       │        (reads Redis Geo,         (WebSocket push to rider:
       │         queries nearby drivers,   "driver found, ETA 4 min")
       │         respects driver status)   FCM/APNs for background
       │              │
       │              ▼
       │        Driver Offer Service
       │        (sends offer to driver via WebSocket)
       │        (driver has 10s to accept or decline → next driver)
       │
       ├──► Surge Pricing Service
       │    (reads supply/demand ratio per hexagonal cell)
       │    (H3 or S2 spatial indexing)
       │
       └──► Payment Service
            (triggered on ride complete)
            (Stripe API, idempotency key = rideId)
            (Saga: charge rider → pay driver → mark ride PAID)

  Real-time tracking:
    Driver App → Location Service → Redis (lat/lng) → Rider polls GET /rides/{id} every 4s
    OR: Driver App → WebSocket → push to Rider App (lower latency, higher complexity)
```

---

**Step 5 — Data Model + Storage Choices**

**Driver Location: Redis with Geo commands**
- `GEOADD drivers:online {lng} {lat} {driverId}` — O(log N)
- `GEORADIUS drivers:online {lng} {lat} 5 km ASC COUNT 10` — returns nearest 10 drivers
- TTL: if a driver stops sending location updates for > 30s, a background job marks them offline (remove from geo set)
- Why Redis and not PostGIS? Location updates at 125K/sec are write-heavy and real-time. Redis handles this with sub-millisecond writes. PostGIS is excellent for complex spatial queries but not for this write rate.

**Rides: PostgreSQL**
- ACID transactions for ride state machine (REQUESTED → MATCHING → ACCEPTED → IN_PROGRESS → COMPLETED → PAID)
- Relations matter: ride → rider, ride → driver, ride → route points, ride → payment
- Partition by `created_at` month for archival; active rides fit in memory

**Ride route / trip telemetry: Cassandra or TimescaleDB**
- High write volume (112.5M events/day), append-only, queried by rideId + time range
- Partition key: `rideId`; clustering key: `timestamp`

**Payments: PostgreSQL (separate DB)**
- ACID, isolated from rides DB to allow independent scaling and PCI scope

---

**Step 6 — Deep Dive: Matching Service**

The matching service is the heart of the system. It must:
1. Find available drivers within N km using Redis GEORADIUS
2. Respect driver status (ONLINE, ON_TRIP, OFFLINE)
3. Send the offer to the nearest driver
4. If the driver declines or doesn't respond in 10s, offer to the next candidate
5. Update driver status atomically when accepted (prevent two rides from matching the same driver)

**Race condition on driver assignment:**
Two simultaneous ride requests may both select driver D as the nearest available driver. Fix: use Redis atomic operations. When the Matching Service selects driver D, it does:

```lua
-- Redis Lua script: atomic "claim driver"
local status = redis.call('GET', 'driver:' .. KEYS[1] .. ':status')
if status == 'AVAILABLE' then
    redis.call('SET', 'driver:' .. KEYS[1] .. ':status', 'OFFERED')
    redis.call('EXPIRE', 'driver:' .. KEYS[1] .. ':status', 10)
    return 1   -- claimed
else
    return 0   -- already claimed by another request
end
-- EXPECTED OUTPUT: 1 (driver claimed) or 0 (try next driver)
```

If the script returns 0, the Matching Service moves to the next candidate. This atomic Lua script ensures exactly one ride claims the driver.

---

**Step 7 — Scale Considerations**

- **Location Service:** Stateless. Redis Cluster handles 125K writes/sec across 6 shards easily.
- **Matching Service:** CPU-bound (geometry calculations). Scale horizontally; no state.
- **WebSocket for driver offers:** WebSocket servers are stateful. Use Redis pub/sub to route offers to the correct WebSocket server holding the driver's connection (same pattern as Chat module).
- **Surge pricing:** Compute supply/demand ratio per H3 hexagonal cell every 60 seconds. Publish to Redis. Ride Request Service reads surge multiplier from Redis before fare estimation.
- **Kafka for ride events:** Decouples the ride lifecycle from downstream consumers (analytics, driver payout calculation, fraud detection). Partition by `rideId` for ordered processing per ride.

---

**Key Trade-offs**

1. **Redis Geo vs PostGIS for driver locations:** Redis wins on write throughput and operational simplicity for pure proximity queries. PostGIS wins if you need complex spatial queries (polygon containment, routing). The high write rate (125K/sec) makes Redis the right choice.

2. **WebSocket for live tracking vs polling:** WebSocket gives < 1s update latency but requires stateful servers and a routing layer (Redis pub/sub). Polling (every 4s) is simpler, scales trivially, and works fine for the stated requirement (< 5s delay). Start with polling; add WebSocket push when latency data shows users care.

3. **Matching consistency:** If a driver accepts two rides simultaneously (race condition), one rider gets no driver. The Redis atomic Lua script prevents this but adds a Redis round-trip per candidate. For correctness on money-equivalent commitments (a driver's time), the extra latency is correct.

4. **Saga for payment:** Charging the rider and paying the driver are two separate operations. Use a Saga: (1) charge rider via Stripe, (2) credit driver payout account, (3) mark ride PAID. Compensating transaction: if step 2 fails, issue a refund to the rider via Stripe refund API. Use the Outbox pattern for guaranteed event delivery.

---

## 3. THE TOP 10 REASONS STRONG-ON-PAPER CANDIDATES FAIL

**1. They answer a different question than the one asked.**
The interviewer asked about your approach to debugging a slow endpoint. You described your past project's architecture. Active listening is a technical skill. Fix: pause, repeat the question back silently, answer what was asked.

**2. They can't explain their own resume.**
"You listed Kafka on your CV — how does a consumer group work?" Silence. If you touched a technology for 3 months, you should own it well enough to explain its core mechanics. Don't list anything you can't field a follow-up question on. Fix: for every technology on your resume, prepare to explain the core concept, a problem it solved, and one thing that surprised you about it.

**3. They give textbook definitions instead of trade-offs.**
"What is the CAP theorem?" → "It says you can only have two of three: consistency, availability, partition tolerance." Correct but weak. Strong answers apply the trade-off: "For this system I'd choose AP because..." Fix: for every concept, know when to use it, when not to, and what you sacrifice.

**4. They over-engineer the system design.**
Jumping to Kafka, Kubernetes, and multi-region replication for a system that serves 10K DAU. This signals poor judgment about appropriate complexity. Fix: start simple and explicitly say "I'm starting simple and will scale out as constraints demand." Earn complexity by justifying it with numbers.

**5. They don't know their numbers.**
"We'd cache the results." "How big is the cache?" "...it depends." Every claim needs a backing estimate. Fix: internalize the Estimation Cheat Sheet from Module 23. Practice back-of-envelope math out loud.

**6. They are silent when stuck.**
An interviewer sitting in silence for 30 seconds while you stare at the whiteboard is the worst possible signal. Fix: narrate your thinking out loud even when you don't have the answer. "I'm not certain about the exact default, but my reasoning is X because Y. Let me think through Z." Interviewers are assessing your thought process, not just your conclusion.

**7. They can't translate experience into answers.**
Asked "how do you ensure data consistency in a distributed system?" they say "I've worked with distributed systems at scale." That is not an answer. Fix: turn experience into answers. "In my last role, we used the Outbox pattern to ensure exactly-once Kafka delivery because..."

**8. They reject interviewer hints.**
The interviewer says "have you considered using a queue here?" and you say "I don't think we need that." You just told the interviewer their suggestion was wrong. Fix: treat hints as information. "That's a good point — a queue here would decouple the write from the notification and let us absorb traffic spikes. Let me incorporate that."

**9. They can't code under pressure.**
They know the concept but freeze when asked to write a `CompletableFuture` chain or a Spring Security config. Fix: write code for every concept in your prep. Not reading — writing, without autocomplete. A blank IDE window, 10 minutes, implement X.

**10. They don't ask good questions at the end.**
"No questions, thanks." This signals disinterest or poor preparation. Fix: prepare 3 genuine questions about the team, the engineering challenges, or the tech stack. "What is the biggest technical debt item the team is working through?" is a strong question that signals maturity.

---

## 4. LAST-MINUTE CHECKLIST

### The Night Before

**Review (spend 10-15 min on each):**
- [ ] Java memory model: volatile, happens-before, synchronized
- [ ] HashMap internals: initial capacity (16), load factor (0.75), treeification threshold (8)
- [ ] @Transactional propagation types: REQUIRED, REQUIRES_NEW, SUPPORTS, NEVER
- [ ] The N+1 problem and JOIN FETCH vs @BatchSize
- [ ] Kafka partition ordering guarantee (within partition only)
- [ ] Redis eviction policies: noeviction, allkeys-lru, volatile-lru, allkeys-lfu
- [ ] CAP theorem applied to PostgreSQL (CP) vs Cassandra (AP)
- [ ] Circuit breaker state machine: CLOSED → OPEN → HALF_OPEN
- [ ] The system design framework: 8 steps in order
- [ ] One number each: HashMap default capacity, Redis default max memory policy (noeviction), Kafka default retention (7 days), PostgreSQL default isolation level (READ COMMITTED)

**Practice out loud:**
- [ ] "Walk me through a slow-request debugging story" (Module 24)
- [ ] "Design a URL shortener" — the full framework, spoken, 25 minutes
- [ ] One Java concurrency concept explained as if to a colleague

**Do not:**
- Cram new topics the night before. Your recall of half-understood new material is worse than not knowing it.
- Skip sleep. Cognitive performance on whiteboard problems under sleep deprivation is measurably worse.

---

### In the Room (or on the call)

**Do say:**
- "Let me make sure I understand the requirements before I start drawing." (Every system design, every time.)
- "I'm making an assumption here — [assumption]. Is that valid?" (Shows structured thinking.)
- "I see a trade-off between X and Y. Given [stated requirement], I'll choose X because [reason]." (The sentence every senior interviewer wants to hear.)
- "Here's a potential bottleneck I see: [describe it] — here's how I'd address it." (Proactive, not reactive.)
- "I'm not certain of the exact [default / number / API], but based on [reasoning], I'd estimate [X]." (Intellectual honesty > bluffing.)

**Do not say:**
- "We'd just use microservices." (Vague. Why? Which services? What are the boundaries?)
- "That's a simple problem." (Condescending. No production problem is simple.)
- "I'd Google that." (Obviously true. Don't say it.)
- "We always did it this way at [previous company]." (Justification by authority. Explain the reasoning.)
- "It depends." (Without following up with "it depends on X, and if X is true then A, if not then B." "It depends" alone is not an answer.)
- "I'd just add more servers." (Horizontal scaling is not a solution to every problem. State what you're scaling and why it helps.)

**Before you leave:**
- State your trade-offs explicitly: "The biggest trade-off in my design is X. If [requirement Y] changed, I'd revisit [component Z]."
- Ask one substantive technical question.
- Thank them for the specific problem — not generically, but reference something specific from the conversation.

---

### Signal Calibration

| What you do | What the interviewer hears |
|---|---|
| Ask clarifying questions before drawing | Senior engineer instincts |
| Narrate your thinking when stuck | Strong communicator |
| Proactively mention failure modes | Production experience |
| State "I'm choosing X over Y because Z" | Clear engineering judgment |
| Cite specific numbers and defaults | Deep technical preparation |
| Change your answer when shown a better approach | Collaborative and intellectually honest |
| Defend a wrong answer when corrected | Ego problem → no-hire signal |
| Say "I don't know" and reason toward an answer | Intellectual honesty → hire signal |
| Say "I don't know" and go silent | No signal → no-hire |
