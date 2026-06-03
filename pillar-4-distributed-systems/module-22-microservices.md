# Module 22 — Microservices Architecture
## Pillar 4: Distributed Systems | Java 21 · Spring Boot 3.x · Resilience4j 2.x — SENIOR-DEFINING MODULE

---

## 1. CORE REFRESHER

### Monolith vs Microservices — The Honest Trade-off

The single most important thing to know: **microservices are not always better.** Interviewers specifically test whether you know when NOT to use them.

**Monolith strengths:**
- Single codebase, single deployment unit — operationally simple.
- Transactions are local (ACID). Joins are trivial. No network hops between components.
- Refactoring is cheap — compiler enforces contracts across modules.
- Fast to build in early-stage products where requirements are still evolving.
- Observability is straightforward — one log stream, one trace.

**Microservices strengths:**
- Independent deployability — team A deploys without coordinating with team B.
- Independent scalability — scale only the bottleneck service.
- Technology heterogeneity — each service can choose its own stack.
- Fault isolation — a crash in the recommendation service doesn't take down checkout.
- Enables large organisations to work in parallel (Conway's Law: system structure mirrors team structure).

**Microservices costs (the part candidates skip):**
- Distributed system complexity: network failures, partial failures, eventual consistency.
- Operational overhead: N services × (deployment pipeline + monitoring + logging + tracing).
- Distributed transactions: no shared database; Saga patterns required.
- Testing complexity: contract testing, integration testing across service boundaries.
- Latency: in-process calls become network calls (1–10 ms overhead per hop).
- Data duplication: services own their data, so shared reads require APIs or event-driven denormalisation.

**When NOT to use microservices:**
- Team size < ~8–10 engineers (monolith or modular monolith is faster).
- Domain not yet understood (premature decomposition leads to wrong service boundaries that are expensive to fix).
- Strong consistency is required across what would be separate services (e.g., financial double-entry).
- Operational maturity is low — no container orchestration, no distributed tracing, no CI/CD.

The pragmatic answer: start with a well-structured modular monolith. Extract to microservices along bounded context lines when team/scale pressure makes independent deployability worthwhile.

### Bounded Context and Service Decomposition

Services should map to bounded contexts (DDD). A bounded context has its own ubiquitous language, its own data model, and its own consistency boundary. The "right" decomposition is when each service can be deployed independently without requiring coordinated changes in other services. Warning sign: if every new feature requires changing 3+ services simultaneously, the decomposition is wrong.

**Decomposition strategies:**
- By business capability (e.g., OrderService, InventoryService, PaymentService).
- By sub-domain (DDD strategic design).
- Strangler Fig pattern — incrementally migrate from monolith by routing requests to new services while the monolith handles the rest.

### Service Discovery

In a dynamic environment (containers, autoscaling), service instances come and go. Hard-coded IPs don't work.

**Client-side discovery (Ribbon/LoadBalancerClient):** Client queries a service registry (Eureka, Consul) for available instances and applies load-balancing itself. Decentralised, resilient to registry outage (client caches), but every client needs registry integration.

**Server-side discovery (via API Gateway or load balancer):** Client calls a stable endpoint; the gateway queries the registry and routes. Simpler clients. In Kubernetes, this is the default model — kube-proxy and CoreDNS provide service discovery; services have stable DNS names (`http://order-service.namespace.svc.cluster.local`). Spring Cloud Kubernetes uses Kubernetes Services directly, eliminating Eureka.

### API Gateway

The API Gateway is the single entry point for all clients. Responsibilities:
- **Routing:** Route requests to the appropriate microservice.
- **Auth/AuthZ:** Validate JWT tokens (Spring Cloud Gateway + OAuth2 Resource Server), API keys.
- **Rate limiting:** Throttle per-client or per-route (Spring Cloud Gateway Redis rate limiter).
- **SSL termination:** Offload TLS from backend services.
- **Request/Response transformation:** Add/remove headers, translate protocols.
- **Circuit breaking:** Protect backends from traffic spikes (Spring Cloud Gateway + Resilience4j).
- **Observability:** Centralised request logging and tracing entry point.

What the gateway should NOT do: business logic, data aggregation, complex orchestration — that belongs in services or a BFF (Backend for Frontend) layer.

**BFF Pattern:** One gateway per client type (mobile, web, third-party). Each BFF tailors the API shape for its client, avoiding over-fetching/under-fetching without bloating a shared gateway.

### Centralised Configuration

**Spring Cloud Config Server:** serves externally stored configuration (Git repo, Vault, filesystem) to all services at startup. Services reference `spring.config.import=configserver:http://config-server:8888`. Config changes require either service restart or Spring Cloud Bus (Kafka/RabbitMQ) to push `/actuator/refresh` to all instances.

**Kubernetes ConfigMaps and Secrets:** K8s-native alternative. ConfigMaps mounted as environment variables or files. Secrets (base64-encoded, optionally encrypted at rest) for sensitive values. External Secrets Operator syncs from Vault/AWS SSM.

**Key principle:** Configuration that varies by environment (dev/staging/prod) should never be in the image. It must be injected at runtime.

### Resilience — The Five Patterns

**Circuit Breaker (Resilience4j `@CircuitBreaker`):**
Three states: CLOSED (normal), OPEN (fast-fail), HALF_OPEN (probe). In CLOSED, calls go through; failure rate is tracked over a sliding window. When failure rate exceeds threshold (default 50% over 100 calls), circuit OPENS — all calls fail immediately without hitting the downstream service (fail-fast). After `waitDurationInOpenState` (default 60 s), circuit moves to HALF_OPEN and allows a configured number of probe calls. If probes succeed, circuit CLOSES; if they fail, it re-OPENS. This prevents a slow/failed downstream from consuming all threads and cascading failure.

**Retry (`@Retry`):**
Retry transient failures (network blip, 503) with exponential backoff and jitter. Set a maximum attempts limit (default 3). Use with circuit breaker: retry first; if repeated retries still fail, the circuit breaker opens. Critical: only retry idempotent operations. Retrying a payment creation without idempotency key is a disaster.

**Bulkhead (`@Bulkhead`):**
Limits the number of concurrent calls to a downstream service. Two implementations: semaphore (thread-count limit in the same thread pool) and thread pool (dedicated thread pool per dependency). If the limit is exceeded, calls fail immediately. Prevents one slow dependency from exhausting all threads and starving other dependencies — the defining feature of bulkhead vs circuit breaker.

**Rate Limiter (`@RateLimiter`):**
Limits calls per time period from the service outward (or inward at the gateway). Prevents overwhelming a rate-limited external API.

**Timeout:**
Every external call must have a timeout. Without a timeout, a single hung downstream can hold a thread indefinitely, eventually exhausting the thread pool. In Spring WebClient (reactive): `.timeout(Duration.ofSeconds(3))`. In RestTemplate (sync): `requestFactory.setReadTimeout(3000)`. In `@CircuitBreaker`: combined with `slowCallRateThreshold` and `slowCallDurationThreshold` to treat slow calls as failures.

**Resilience4j order of decoration (onion model):** Retry wraps CircuitBreaker wraps Bulkhead wraps TimeLimiter wraps RateLimiter. Retry is outermost so it can retry across circuit states.

### Inter-Service Communication

**Synchronous (REST / gRPC):**
- Request-response, immediate result.
- Tight temporal coupling: caller blocks until the callee responds.
- Failure propagation: if callee is down, caller fails.
- Use when: caller needs the result to proceed (e.g., auth check, price lookup).
- Spring: `WebClient` (reactive, preferred), `RestClient` (new in Spring Boot 3.2, blocking), `OpenFeign`.

**Asynchronous (Events via Kafka, RabbitMQ):**
- Fire-and-forget (from caller's perspective). Caller does not block.
- Temporal decoupling: callee can be down; events queue up.
- No direct failure propagation: callee failure doesn't block caller.
- Harder to trace, debug, and test. Eventually consistent.
- Use when: caller doesn't need an immediate result (e.g., send email after order placed, update inventory asynchronously).

**The trade-off:** Sync = simpler developer model + tight coupling + cascading failure risk. Async = resilient + decoupled + eventual consistency + debugging complexity. A mature microservices system uses both; the art is choosing the right one per interaction.

### Distributed Transactions and the Saga Pattern

The core problem: a business operation that spans multiple services (e.g., place order = create order + reserve inventory + charge payment). Each service has its own database. You cannot use a single ACID transaction across service boundaries.

**Two-Phase Commit (2PC):** A distributed lock coordinator ensures all participants commit or all rollback. Problems: blocking (coordinator failure leaves participants in locked state), scalability killer, not supported by most modern datastores. Do not use in microservices.

**Saga Pattern:** A long-running transaction decomposed into a sequence of local transactions. Each local transaction publishes an event or sends a command to trigger the next step. If a step fails, compensating transactions are executed to undo the previous steps.

**Choreography-based Saga:**
- Services react to events from the event bus. No central coordinator.
- `OrderService` emits `OrderCreated` → `InventoryService` listens, reserves stock, emits `StockReserved` → `PaymentService` listens, charges, emits `PaymentCompleted` → `OrderService` confirms.
- On failure: `PaymentService` emits `PaymentFailed` → `InventoryService` listens, releases stock, emits `StockReleased` → `OrderService` cancels order.
- Pros: loose coupling, no SPOF coordinator.
- Cons: hard to trace the overall flow; cyclic dependencies between services if complex compensations; no single place to inspect saga state.

**Orchestration-based Saga:**
- A central Saga orchestrator (often the initiating service or a dedicated workflow service) sends commands to participants and handles the responses.
- `OrderSagaOrchestrator` → sends `ReserveStockCommand` to Inventory → receives `StockReserved` → sends `ChargePaymentCommand` to Payment → receives `PaymentCompleted` → sends `ConfirmOrderCommand`.
- On failure: orchestrator sends compensating commands in reverse.
- Pros: flow visible in one place; easier to reason about; easier to add new steps.
- Cons: orchestrator is a coordination bottleneck; couples orchestrator to all participants.
- Axon Framework, Temporal.io, and AWS Step Functions implement orchestrated sagas.

**Outbox Pattern (solves the dual-write problem):**
The dual-write problem: service writes to DB and publishes an event — if the service crashes between the DB write and the Kafka publish, the event is lost (or vice versa). The outbox pattern: write the event to an `outbox` table in the same local transaction as the domain write. A separate relay process (e.g., Debezium CDC) reads the outbox table and publishes to Kafka. The relay guarantees at-least-once delivery. The event store and domain update are atomic because they share a single local transaction.

```
DB Transaction:
  INSERT INTO orders ...
  INSERT INTO outbox (event_type, payload) VALUES ('OrderCreated', '...')
  COMMIT
→ Debezium picks up outbox row via CDC
→ Publishes to Kafka
→ Marks outbox row as processed (or deletes)
```

### Idempotency

In a distributed system, operations are retried. Every state-mutating operation must be idempotent: applying it twice must have the same effect as applying it once. Mechanism: include an `idempotency-key` in the request header (a UUID generated by the client). The service stores the key + result in a deduplication store (Redis, DB unique constraint). On duplicate, return the stored result without reprocessing. Critical for: payments, order creation, any saga compensating transaction.

### CAP Theorem Applied

A distributed system can guarantee at most two of: Consistency, Availability, Partition tolerance. Since network partitions are a fact of life, you choose between CP (consistent but may reject requests during partition) or AP (available but may return stale data during partition).

**Real examples:**
- ZooKeeper, etcd, Consul: CP — stop accepting writes during partition, but what's readable is consistent. Good for coordination, leader election.
- Cassandra, DynamoDB (default), Couchbase: AP — always available, eventual consistency. Good for user data, timelines.
- Most relational databases (single node): C + A (no partition tolerance by design).
- Kafka (with acks=all + ISR): CP — sacrifices availability (pauses writes) when ISR shrinks below min.insync.replicas.

**PACELC extension (relevant for Senior):** Even when the system is running normally (no partition), there's a latency vs consistency trade-off. Cassandra: EL — low latency, eventual consistency. HBase: EC — higher latency, strong consistency.

### Observability — The Three Pillars

Observability is not optional in microservices — without it, debugging distributed failures is guesswork.

**Metrics (Micrometer → Prometheus → Grafana):**
- Quantitative measurements over time: request rate, error rate, latency percentiles (p50/p95/p99), JVM heap, GC pause.
- Spring Boot 3 Actuator + Micrometer: expose `/actuator/prometheus` with `management.endpoints.web.exposure.include=prometheus`.
- Key metric for SLO alerting: error rate (5xx / total) and p99 latency.

**Logs (SLF4J → Logback/Log4j2 → ELK/Loki):**
- Structured JSON logging: `logging.structured.format.console=ecs` (Spring Boot 3.4+) or Logstash encoder. JSON enables log parsing and filtering.
- Correlation ID: inject `traceId` and `spanId` from Spring Cloud Sleuth (now Micrometer Tracing) into MDC so every log line carries the distributed trace context. All logs from one request, across all services, share the same `traceId`.

**Traces (Micrometer Tracing → Zipkin / Jaeger / Grafana Tempo):**
- A trace is a DAG of spans representing one end-to-end request across services. Each span has start/end time, service name, operation name, status, tags.
- `spring-boot-starter-actuator` + `io.micrometer:micrometer-tracing-bridge-otel` + `io.opentelemetry.instrumentation:opentelemetry-spring-boot-starter` wires OpenTelemetry automatically in Spring Boot 3.
- `management.tracing.sampling.probability=1.0` for dev; 0.1 for production (sample 10%).
- Alerts: trace error spans, high-latency spans.

**The fourth pillar (increasingly expected): Events / Continuous Profiling** — async events (Kafka dead-letter counts, saga failure events) and profiling (async-profiler, Pyroscope) round out production observability.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**"How do you handle a distributed transaction across microservices?"**
"I avoid distributed transactions whenever possible by reconsidering the service boundary — if two things need to be atomic, they often belong in the same service. When a cross-service transaction is genuinely needed, I use the Saga pattern. For simple, linear flows I prefer orchestration: a saga orchestrator sends commands to each service in sequence and handles compensation if any step fails. The compensations must be explicitly designed — they're not rollbacks in the ACID sense, they're business-level undo operations. To solve the dual-write problem — ensuring an event is always published when the DB is written — I use the Outbox pattern: the event is written to an outbox table in the same local transaction, and a CDC relay like Debezium delivers it to Kafka. This gives me atomicity within a single service and at-least-once delivery across the system."

**"How do you stop one slow service cascading failure across the whole system?"**
"The primary tool is the circuit breaker. Every synchronous call to an external service is wrapped in a Resilience4j circuit breaker. When the downstream failure rate or slow-call rate exceeds a threshold, the circuit opens and all calls to that service fail fast — returning a fallback response immediately instead of holding a thread open. This prevents thread pool exhaustion in the caller. I also add a bulkhead to cap the number of concurrent calls to any one dependency — if its thread pool is full, new calls fail immediately rather than queuing up and blocking the whole service. Finally, every external call has an explicit timeout. Together: timeout prevents individual thread starvation, bulkhead bounds concurrent exposure, and circuit breaker stops all calls once the downstream is clearly degraded. Retry is added on top but only for idempotent operations and with exponential backoff so we don't amplify load on a struggling service."

**"When would you NOT use microservices?"**
"When the team is small — say, under 8 engineers — the coordination overhead of microservices eats more time than the independent deployability gains. When the domain isn't understood yet, premature decomposition creates wrong boundaries that are expensive to fix. When you need strong consistency across what would be separate services — for example, a double-entry bookkeeping system where every debit must have a matching credit in the same transaction. And when the operational maturity isn't there: no distributed tracing, no container orchestration, no mature CI/CD. In those cases I'd start with a well-structured modular monolith, using internal package boundaries that mirror future service boundaries. Migration to microservices is much easier from a well-structured monolith than from a big ball of mud."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is the difference between a monolith and microservices?**
A monolith deploys all functionality as a single unit with a single shared database; all code runs in one process. Microservices split the application into independently deployable services, each owning its data. Monoliths are simpler to build and operate initially; microservices enable independent scaling, deployment, and technology choices at the cost of distributed systems complexity.

**[Junior] Q2: What is an API Gateway?**
A single entry point for all client requests. It handles cross-cutting concerns: routing to backend services, authentication/authorization (token validation), rate limiting, SSL termination, and optionally request transformation. It shields clients from the internal topology of the microservices architecture. Common implementations: Spring Cloud Gateway, Kong, AWS API Gateway, NGINX.

**[Junior] Q3: What is service discovery and why is it needed?**
In dynamic environments, service instances have ephemeral IPs (containers are rescheduled, autoscaling changes instance counts). Service discovery allows services to find each other by name rather than hard-coded IP. A registry (Eureka, Consul, Kubernetes DNS) maps service names to healthy instance addresses. Client-side discovery: the client queries the registry and load-balances itself. Server-side: a proxy (Kubernetes Service/kube-proxy) queries the registry on the client's behalf.

**[Junior] Q4: What is a circuit breaker and what problem does it solve?**
A circuit breaker monitors calls to a downstream service. When the failure rate exceeds a threshold, it "opens" and subsequent calls fail immediately (fast-fail) rather than waiting for a timeout. This prevents threads in the caller from piling up waiting for a dead downstream, which would exhaust the caller's thread pool and cause it to fail too. After a cool-down period, the circuit transitions to half-open and probes the downstream with a few test calls; if they succeed, the circuit closes and normal traffic resumes.

**[Junior] Q5: What is centralised configuration and why does it matter?**
Centralised configuration externalises all environment-specific properties (database URLs, feature flags, API keys) from the service's deployable artifact. Configuration lives in a config server (Spring Cloud Config, Consul K/V, Kubernetes ConfigMap). Benefits: one place to change and audit configuration; no rebuild required for config changes; secrets are never baked into images; multiple environments (dev/staging/prod) use the same image with different injected config.

**[Mid] Q6: Explain the Saga pattern and compare choreography vs orchestration.**
A Saga is a sequence of local transactions, each in a single service, that together implement a distributed business transaction. If any step fails, compensating transactions undo the prior steps.

Choreography: each service reacts to events from the previous step; no coordinator. Loose coupling, but flow is implicit and spread across services — hard to visualise and debug.

Orchestration: a central orchestrator explicitly tells each service what to do and handles the response. The flow is visible in one place; easier to add steps or compensations. The orchestrator becomes a coordination dependency.

Choose choreography for simple, linear flows with few compensation paths. Choose orchestration for complex flows, many participants, or when visibility of saga state is needed (usually the better choice for multi-step business processes).

**[Mid] Q7: What is the Outbox pattern and what problem does it solve?**
The dual-write problem: a service must atomically write to its database AND publish a domain event to Kafka. If the service crashes between the DB write and the Kafka publish, either the DB is updated with no event, or an event is published for a transaction that was rolled back. The Outbox pattern: write the domain event to an `outbox` table in the same local database transaction as the domain object. A separate process (CDC via Debezium, polling publisher) reads unprocessed outbox rows and publishes them to Kafka, then marks them as processed. Atomicity is guaranteed by the local DB transaction; at-least-once delivery is guaranteed by the relay.

**[Mid] Q8: What is a bulkhead and how does it differ from a circuit breaker?**
Bulkhead: limits the number of concurrent calls to a dependency by allocating a fixed semaphore count or thread pool per dependency. If the limit is reached, new calls are rejected immediately. Prevents a slow dependency from consuming all threads and starving other operations. Circuit breaker: monitors the failure/slowness rate; when it exceeds a threshold, it stops all calls to that dependency until it recovers. The distinction: bulkhead limits concurrency (resource protection); circuit breaker limits calls after failure detection (recovery). They are complementary — use both.

**[Mid] Q9: When would you use synchronous REST vs asynchronous events for inter-service communication?**
Synchronous REST: when the caller needs an immediate result to proceed (e.g., retrieving user profile to render a page, checking inventory before confirming an order, authenticating a request). Simple developer model. Risk: temporal coupling and cascading failure if downstream is slow.

Asynchronous events: when the caller doesn't need to wait for the result (e.g., sending a confirmation email, updating a search index, notifying analytics). Resilient to downstream outages — messages queue up. Risk: eventual consistency, harder to debug, requires idempotent consumers.

Rule: use sync for queries and operations that block the user; use async for side effects and background processes.

**[Mid] Q10: What is idempotency and how do you implement it in a microservice?**
Idempotency: performing the same operation multiple times has the same result as performing it once. Essential because operations are retried in distributed systems (network retries, Kafka consumer reprocessing). Implementation: client sends an `Idempotency-Key` header (UUID). Service checks a deduplication store (Redis key, DB unique constraint on idempotency key) before processing. If the key exists, return the cached response. If not, process, store the result, and return. The deduplication store entry should have a TTL (e.g., 24 hours) to bound memory. Scope: idempotency key is unique per client per operation type; sharing a key across different operation types is wrong.

**[Senior] Q11: Explain CAP theorem and how it applies to your technology choices.**
CAP: a distributed system can provide at most two of Consistency (every read reflects the latest write), Availability (every request gets a non-error response), and Partition tolerance (system continues despite network splits). Partition tolerance is non-negotiable in practice — networks fail. So the real choice is CP vs AP.

CP (e.g., etcd, ZooKeeper, HBase): rejects requests when unable to guarantee consistency during a partition. Right for coordination, distributed locking, leader election — where wrong data is worse than no data.

AP (e.g., Cassandra, DynamoDB default, Couchbase): stays available during partitions, serves potentially stale data. Right for user profiles, shopping carts, timelines — where availability matters more than perfect consistency.

In practice: most microservices use AP data stores and design for eventual consistency at the business level. Strong consistency requirements (payments, inventory atomicity) are contained within a single service with a CP database.

**[Senior] Q12: How does the Strangler Fig pattern work for migrating a monolith?**
Named after a fig tree that grows around another tree and eventually replaces it. Process: (1) Place a proxy/facade in front of the monolith. (2) Identify a bounded context to extract — ideally one with clear inputs/outputs and minimal internal coupling. (3) Build the new microservice. (4) Route traffic for that bounded context from the proxy to the new service. (5) Delete the corresponding code from the monolith. (6) Repeat. The monolith handles decreasing traffic; the strangler service(s) handle increasing traffic. At no point is there a big-bang cutover — each extraction is a small, reversible step. Risk mitigation: feature flags control routing; canary deployments test new service under real traffic before full cutover.

**[Senior] Q13: How do you design for observability in a microservices system?**
Three pillars: (1) Structured logs with a correlation ID (traceId) injected into MDC by Micrometer Tracing. Every log line from every service that participates in a request carries the same traceId — queryable in Kibana/Loki by traceId to reconstruct the full flow. (2) Distributed traces via OpenTelemetry/Micrometer Tracing → Jaeger or Grafana Tempo. A trace shows the end-to-end request as a DAG of spans across services — immediately pinpoints which service and which operation is slow. (3) Metrics via Micrometer → Prometheus → Grafana. RED metrics per service (Request rate, Error rate, Duration/latency percentiles). Alert on SLO breaches: error rate > 1%, p99 latency > 500 ms. In Spring Boot 3: actuator + micrometer-tracing-bridge-otel + opentelemetry auto-instrumentation. Enable exemplars to link a metric spike directly to a trace.

**[Senior] Q14: How do you handle service-to-service authentication in a zero-trust architecture?**
In zero-trust, no service is trusted by default, even within the cluster. Options: (1) mTLS (mutual TLS) — both caller and callee present certificates; a service mesh (Istio, Linkerd) manages certificate rotation and enforcement automatically without application code changes. (2) JWT-based service identity — each service has a client credential (client_id + client_secret or client certificate) and obtains a JWT from the OAuth2 authorization server (Keycloak, Okta). The JWT is validated by the downstream service using the auth server's JWKS public key. Spring Security Resource Server handles this with `spring-security-oauth2-resource-server`. (3) API keys — simpler, appropriate for internal non-sensitive endpoints; no revocation mechanism beyond key rotation. Best practice in Kubernetes: mTLS via service mesh for transport security + short-lived JWT for identity and authorization claims.

**[Senior] Q15: Design the resilience strategy for a checkout service that calls inventory, payment, and notification services.**
Inventory (synchronous, critical — checkout can't proceed without knowing stock is available):
- Timeout: 2 s.
- Retry: 2 retries, exponential backoff, only on 5xx.
- Circuit breaker: open at 50% failure rate, 60 s cooldown.
- Bulkhead: 20 concurrent calls max.
- Fallback: none (inventory check is mandatory — return "service unavailable" to client).

Payment (synchronous, critical — must succeed for order to complete):
- Idempotency key on every payment call.
- Timeout: 5 s (payment networks are slower).
- Retry: 1 retry only, idempotent (key ensures no double-charge).
- Circuit breaker: tight threshold — open after 30% failure over 20 calls.
- Fallback: none (must succeed).

Notification/email (asynchronous, non-critical — order is confirmed before email sent):
- Publish event to Kafka after DB write (outbox pattern).
- Notification service consumes from Kafka at its own pace.
- Kafka consumer retry handles transient failures.
- DLT for unprocessable messages.
- No circuit breaker needed on the async path from checkout's perspective.

**[Senior] Q16: What is the dual-write problem and how does the Transactional Outbox pattern solve it differently from Saga choreography?**
Dual-write: atomically writing to a DB and publishing to a message broker is impossible with two separate I/O calls — either can fail independently. Transactional Outbox solves it by reducing two I/O operations to one: the event is written to the DB (outbox table) in the same local transaction as the domain write. The relay then publishes the event from the DB. This is a local solution — it solves the dual-write within a single service. Saga choreography is an inter-service coordination pattern — it defines how multiple services react to events to implement a distributed workflow. They work at different layers and are complementary: use the Outbox pattern inside each saga step to ensure that each service reliably publishes its events to the Kafka-based saga.

---

## 4. GOTCHAS & TRAPS

**Trap: "Microservices are always better than monoliths."**
The right answer: microservices introduce distributed systems complexity that must be justified by scale, team size, or independent deployability needs. Premature microservices on a small team is a known anti-pattern that slows delivery. The interviewer is testing whether you understand trade-offs, not whether you can recite benefits.

**Trap: "Use 2PC for distributed transactions."**
2PC requires a distributed lock coordinator; participants block waiting for coordinator decisions. Coordinator failure leaves the system in a locked state. In practice, most modern databases and message brokers don't support XA protocol well. Answer: use Saga + Outbox.

**Trap: "Circuit breaker and retry are the same thing / do the same job."**
Retry handles transient, individual failures (network blip). Circuit breaker handles sustained, systemic failures (downstream is down or overloaded). Retry amplifies load on a struggling downstream; circuit breaker stops all traffic to it. Use both: retry first, with a limit; circuit breaker opens when the retry pattern consistently fails.

**Trap: "Choreography is always better because it's more decoupled."**
Choreography's decoupling comes at the cost of implicit flow — the saga state is distributed across event logs and services. For a 5-step saga with complex compensation paths, choreography becomes a debugging nightmare. Orchestration provides visibility and is usually the right choice for complex, multi-step business transactions.

**Trap: "The API Gateway should contain business logic."**
The gateway is a routing and cross-cutting concerns layer. Putting business logic in it creates a "smart pipe" anti-pattern — it couples the gateway to domain knowledge and makes it a bottleneck for feature changes. Business logic belongs in services.

**Trap: "Eventual consistency just means things will be consistent eventually — no design needed."**
Eventual consistency requires explicit design: compensating transactions for failures, idempotent consumers for duplicate events, version/timestamp conflict resolution, read-your-writes strategies (sticky sessions or synchronous read-after-write paths). "Eventually consistent" without a concrete consistency model is not an architecture — it's wishful thinking.

**Trap: "CAP means you can have any two — pick consistency and availability."**
You cannot avoid partition tolerance in a distributed system deployed across multiple nodes or networks. Partitions happen. The real choice is between CP and AP during a partition.

**Trap: "I'll use the outbox table but have the service poll it directly."**
Polling the outbox in-process (application polls its own DB for unpublished events) introduces a delay proportional to the poll interval and adds load to the DB. CDC (Debezium reading from the DB's change log / WAL) is more efficient and near-real-time without adding DB load. Use CDC in production.

---

## 5. COMPARISON TABLES

### Monolith vs Microservices

| Aspect | Modular Monolith | Microservices |
|---|---|---|
| Deployment | Single artifact | N independent artifacts |
| Transactions | ACID (local) | Saga / eventual consistency |
| Data sharing | Shared DB schema | API or events only |
| Scaling | Scale entire app | Scale individual services |
| Operational complexity | Low | High (N × deployment + observability) |
| Team size sweet spot | < 8–15 engineers | > 8 engineers, multiple teams |
| Refactoring | Compiler-enforced | Contract testing required |
| Use when | Unclear domain, small team | Clear bounded contexts, scale/team pressure |

### Sync vs Async Communication

| Aspect | Synchronous (REST/gRPC) | Asynchronous (Events) |
|---|---|---|
| Coupling | Temporal (caller waits) | None (caller doesn't wait) |
| Failure propagation | Immediate (caller fails) | Deferred (consumer retries) |
| Consistency | Immediate | Eventual |
| Use case | Queries, blocking operations | Side effects, background tasks |
| Debugging | Easy (request trace) | Harder (event trace + consumer lag) |
| Scalability | Limited by downstream response time | Consumer independently scalable |

### Resilience Patterns

| Pattern | What It Limits | When It Triggers | Recovery |
|---|---|---|---|
| Timeout | Single call duration | N ms elapsed | Caller gets timeout exception |
| Retry | Transient failures | Non-5xx transient error | Backoff + retry |
| Circuit Breaker | All calls to a service | Failure rate > threshold | Auto half-open after cooldown |
| Bulkhead | Concurrent calls to a service | Max concurrent reached | Immediate rejection |
| Rate Limiter | Calls per time window | Limit exceeded | Immediate rejection |

### Saga: Choreography vs Orchestration

| Aspect | Choreography | Orchestration |
|---|---|---|
| Coordination | Implicit (event reactions) | Explicit (central orchestrator) |
| Coupling | Low (services only know events) | Higher (orchestrator knows all steps) |
| Visibility | Distributed across event logs | Centralised in orchestrator state |
| SPOF | None | Orchestrator (mitigated by HA) |
| Debugging | Hard (follow events across services) | Easy (inspect orchestrator state) |
| Best for | Simple, linear flows | Complex flows, many participants |

### CAP Trade-offs

| System | CAP Classification | Partition Behaviour | Use Case |
|---|---|---|---|
| etcd / ZooKeeper | CP | Rejects writes to maintain consistency | Leader election, config |
| Cassandra | AP | Stays up, serves stale data | User data, timelines |
| DynamoDB (default) | AP | Stays up, eventually consistent | General-purpose |
| PostgreSQL (single node) | CA (no partition tolerance) | N/A | Relational transactional data |
| Kafka (acks=all, ISR) | CP | Blocks writes when ISR < min.insync | Event streaming with durability |

---

## 6. CODE & SNIPPETS

### Resilience4j — Circuit Breaker + Retry + Bulkhead (Spring Boot 3)

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        sliding-window-size: 20              # evaluate last 20 calls
        failure-rate-threshold: 50           # open if >= 50% failures
        slow-call-rate-threshold: 80         # treat slow calls as failures too
        slow-call-duration-threshold: 2s
        wait-duration-in-open-state: 60s
        permitted-number-of-calls-in-half-open-state: 5
        minimum-number-of-calls: 10          # need at least 10 before evaluating
  retry:
    instances:
      inventoryService:
        max-attempts: 3
        wait-duration: 500ms
        exponential-backoff-multiplier: 2    # 500ms, 1s, 2s
        retry-exceptions:
          - java.net.ConnectException
          - org.springframework.web.reactive.function.client.WebClientResponseException$ServiceUnavailable
        ignore-exceptions:
          - com.example.exceptions.BusinessException  # don't retry business errors
  bulkhead:
    instances:
      inventoryService:
        max-concurrent-calls: 20
        max-wait-duration: 0ms               # fail immediately if full
```

```java
@Service
@RequiredArgsConstructor
public class InventoryClient {

    private final WebClient inventoryWebClient;

    @CircuitBreaker(name = "inventoryService", fallbackMethod = "inventoryFallback")
    @Retry(name = "inventoryService")
    @Bulkhead(name = "inventoryService")
    public Mono<StockResponse> checkStock(String productId) {
        return inventoryWebClient
                .get()
                .uri("/stock/{productId}", productId)
                .retrieve()
                .onStatus(HttpStatusCode::is5xxServerError, resp ->
                        Mono.error(new ServiceUnavailableException("inventory")))
                .bodyToMono(StockResponse.class)
                .timeout(Duration.ofSeconds(2));
        // EXPECTED OUTPUT: StockResponse if call succeeds within 2s
        // EXPECTED OUTPUT on open circuit: falls through to inventoryFallback immediately
    }

    // Fallback receives the exception that triggered it
    private Mono<StockResponse> inventoryFallback(String productId,
            CallNotPermittedException ex) {
        log.warn("Circuit OPEN for inventory, product={}", productId);
        // Return safe default: treat as out-of-stock to protect downstream
        return Mono.just(StockResponse.unavailable(productId));
        // EXPECTED OUTPUT: StockResponse{available=false, reason="circuit-open"}
    }
}
```

### Outbox Pattern — Spring Boot 3 + Debezium

```java
// Domain write + outbox in one transaction
@Service
@RequiredArgsConstructor
@Transactional
public class OrderService {

    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public Order placeOrder(PlaceOrderCommand command) throws JsonProcessingException {
        // 1. Write domain entity
        Order order = Order.create(command);
        orderRepository.save(order);

        // 2. Write event to outbox — same transaction, ACID atomicity
        OutboxEvent event = OutboxEvent.builder()
                .id(UUID.randomUUID())
                .aggregateType("Order")
                .aggregateId(order.getId().toString())
                .eventType("OrderCreated")
                .payload(objectMapper.writeValueAsString(new OrderCreatedEvent(order)))
                .createdAt(Instant.now())
                .build();
        outboxRepository.save(event);

        return order;
        // EXPECTED OUTPUT: order saved + outbox row written atomically
        // Debezium CDC reads outbox table via WAL → publishes to Kafka "order.events" topic
        // If service crashes here: both writes rolled back, no partial state
    }
}

// Outbox table schema
/*
CREATE TABLE outbox (
    id           UUID PRIMARY KEY,
    aggregate_type VARCHAR(50) NOT NULL,
    aggregate_id   VARCHAR(255) NOT NULL,
    event_type     VARCHAR(100) NOT NULL,
    payload        JSONB NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at   TIMESTAMPTZ           -- set by Debezium connector, or null
);
*/
```

### Saga Orchestrator Skeleton (Spring Boot 3)

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class PlaceOrderSagaOrchestrator {

    private final InventoryClient inventoryClient;
    private final PaymentClient paymentClient;
    private final OrderRepository orderRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    @Transactional
    public void execute(PlaceOrderCommand command) {
        Order order = orderRepository.save(Order.create(command));

        // Step 1: Reserve inventory
        try {
            inventoryClient.reserve(command.items()); // sync call, throws on failure
        } catch (Exception e) {
            order.cancel("INVENTORY_FAILED");
            orderRepository.save(order);
            // EXPECTED OUTPUT: order cancelled, no payment attempted
            return;
        }

        // Step 2: Charge payment
        try {
            paymentClient.charge(command.paymentDetails(), command.idempotencyKey());
        } catch (Exception e) {
            // Compensate: release inventory
            inventoryClient.release(command.items()); // compensating transaction
            order.cancel("PAYMENT_FAILED");
            orderRepository.save(order);
            // EXPECTED OUTPUT: inventory released, order cancelled
            return;
        }

        // All steps succeeded
        order.confirm();
        orderRepository.save(order);
        kafkaTemplate.send("order-events", order.getId().toString(),
                toJson(new OrderConfirmedEvent(order)));
        // EXPECTED OUTPUT: order CONFIRMED, OrderConfirmed event published
    }
}
```

### Observability — Spring Boot 3 + Micrometer Tracing + Structured Logging

```yaml
# application.yml
management:
  tracing:
    sampling:
      probability: 1.0   # 100% in dev; 0.1 (10%) in production
  otlp:
    tracing:
      endpoint: http://tempo:4318/v1/traces   # Grafana Tempo
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics

# Structured JSON logging (Spring Boot 3.4+)
logging:
  structured:
    format:
      console: ecs   # Elastic Common Schema — includes traceId/spanId in each log line
```

```java
@RestController
@RequiredArgsConstructor
@Slf4j
public class OrderController {

    private final OrderService orderService;
    private final MeterRegistry meterRegistry;

    @PostMapping("/orders")
    public ResponseEntity<OrderResponse> placeOrder(
            @RequestBody PlaceOrderRequest req,
            @RequestHeader("Idempotency-Key") String idempotencyKey) {

        // traceId automatically in MDC via Micrometer Tracing
        log.info("Placing order customerId={}", req.customerId());
        // EXPECTED LOG OUTPUT: {"timestamp":"2026-06-03T10:00:00Z","level":"INFO",
        //   "message":"Placing order customerId=42","traceId":"abc123","spanId":"def456"}

        Timer.Sample sample = Timer.start(meterRegistry);
        try {
            Order order = orderService.placeOrder(req.toCommand(idempotencyKey));
            meterRegistry.counter("orders.created",
                    "status", "success").increment();
            sample.stop(meterRegistry.timer("orders.latency", "status", "success"));
            return ResponseEntity.ok(OrderResponse.from(order));
        } catch (Exception e) {
            meterRegistry.counter("orders.created",
                    "status", "error", "reason", e.getClass().getSimpleName()).increment();
            sample.stop(meterRegistry.timer("orders.latency", "status", "error"));
            throw e;
        }
        // EXPECTED OUTPUT: Prometheus metric orders_created_total{status="success"} incremented
        // EXPECTED OUTPUT: Timer orders_latency_seconds histogram updated
    }
}
```

### Idempotency Key Handler

```java
@Component
@RequiredArgsConstructor
public class IdempotencyService {

    private final StringRedisTemplate redis;
    private final ObjectMapper objectMapper;
    private static final Duration TTL = Duration.ofHours(24);

    public <T> Optional<T> getStoredResult(String key, Class<T> type)
            throws JsonProcessingException {
        String stored = redis.opsForValue().get("idem:" + key);
        if (stored == null) return Optional.empty();
        return Optional.of(objectMapper.readValue(stored, type));
        // EXPECTED OUTPUT: Optional.of(previousResult) on duplicate key
        // EXPECTED OUTPUT: Optional.empty() on first call
    }

    public <T> void store(String key, T result) throws JsonProcessingException {
        redis.opsForValue().set("idem:" + key,
                objectMapper.writeValueAsString(result), TTL);
        // EXPECTED OUTPUT: result cached in Redis with 24h TTL
    }
}
```

---

## 7. RED FLAGS

**Red flag:** "I'd use microservices from day one for any new project."
Why it's a concern: signals lack of experience with the real cost of distributed systems. Interviewers at senior level specifically probe this.
Stronger answer: "I start with a modular monolith structured around bounded contexts. I extract to microservices when there's a genuine operational driver — independent team deployability, wildly different scaling profiles, or technology heterogeneity requirements."

**Red flag:** "I'd use 2PC for distributed transactions."
Why it's wrong: 2PC is a blocking protocol that doesn't work across heterogeneous services and creates coordinator SPOF. Rarely practical outside of XA-capable databases in a data centre.
Stronger answer: "I use the Saga pattern — either choreography for simple flows or orchestration for complex ones. I pair it with the Outbox pattern to ensure reliable event publishing."

**Red flag:** "Circuit breaker and retry are basically the same."
Why it's wrong: they solve different problems at different scopes. Retry handles individual transient failures; circuit breaker handles sustained downstream degradation. Using only retry under sustained failure amplifies load on an already-struggling downstream.
Stronger answer: "Retry handles transient blips with bounded attempts and backoff. Circuit breaker detects sustained failure and stops all calls to protect both the downstream and the caller's thread pool. I use both — retry is the inner layer, circuit breaker is the outer."

**Red flag:** "Eventual consistency means I don't have to think about consistency — it'll sort itself out."
Why it's a red flag: it signals no real experience with distributed data problems — duplicate events causing double charges, read-your-writes failures, compensating transactions that aren't truly compensating.
Stronger answer: "Eventual consistency requires explicit design: idempotent event consumers, explicit compensation logic, and sometimes user-facing strategies like read-your-writes guarantees for critical paths. The 'eventual' part means I need to define my consistency model, not ignore it."

**Red flag:** "I'd put all cross-service logic in the API Gateway."
Why it's wrong: the API gateway is a routing and cross-cutting concerns layer. Business logic in the gateway violates separation of concerns and turns the gateway into a bottleneck for feature changes.
Stronger answer: "The gateway handles routing, auth, rate limiting, and SSL termination. Business logic and orchestration live in the services themselves, or in a dedicated orchestration service if multiple services need to be coordinated."

**Red flag:** "I use shared database tables across microservices for easy joins."
Why it's wrong: shared databases create tight coupling — schema changes in one service break others. This negates the independent deployability benefit of microservices.
Stronger answer: "Each microservice owns its schema. Cross-service data access goes through the owning service's API. Denormalised read models (maintained via events) are used for query performance instead of cross-service joins."

---

## 8. CHEAT SHEET

```
MICROSERVICES QUICK REFERENCE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHEN NOT TO USE MICROSERVICES
  Team < 8, domain unclear, strong ACID needed, no ops maturity → modular monolith first

SERVICE DECOMPOSITION
  Align to Bounded Contexts (DDD)
  Warning: feature spans 3+ services → wrong boundary

API GATEWAY RESPONSIBILITIES
  Routing · Auth/JWT validation · Rate limiting · SSL termination · Observability entry
  NOT: business logic, data aggregation

SERVICE DISCOVERY
  Kubernetes: CoreDNS, Service (ClusterIP) → http://service-name.namespace.svc.cluster.local
  External: Eureka (Spring Cloud), Consul
  Client-side: LoadBalancerClient  |  Server-side: K8s Service/kube-proxy

RESILIENCE4J ONION ORDER
  Retry(CircuitBreaker(Bulkhead(TimeLimiter(RateLimiter(call)))))
  — Retry is outermost, can retry across circuit states

CIRCUIT BREAKER STATES
  CLOSED → OPEN (failure rate > threshold) → HALF_OPEN (probe) → CLOSED or OPEN
  Default: 50% over 100 calls, 60s wait in OPEN, 5 probes in HALF_OPEN

SAGA PATTERN
  Choreography: services react to events — loose coupling, hard to visualise
  Orchestration: central orchestrator sends commands — visible flow, coordination dep

OUTBOX PATTERN
  Problem: write DB + publish event = dual-write risk
  Solution: write event to outbox table in same local transaction
  Relay: Debezium CDC reads WAL → publishes to Kafka → at-least-once delivery

IDEMPOTENCY
  Client sends Idempotency-Key (UUID)
  Service checks dedup store (Redis/DB) before processing
  On duplicate: return stored result, skip processing
  TTL on dedup store: 24h typical

INTER-SERVICE COMMS
  Sync (REST/gRPC)  → use when caller needs result NOW; temporal coupling
  Async (Kafka)     → use for side effects; temporal decoupling; eventual consistency

CAP THEOREM
  P is unavoidable → choose CP or AP
  CP: etcd, ZooKeeper, Kafka (acks=all) → rejects during partition
  AP: Cassandra, DynamoDB default → serves stale during partition

DISTRIBUTED TRANSACTION ALTERNATIVES
  2PC: DO NOT USE (blocking, SPOF, poor support)
  Saga: choreography or orchestration + compensating transactions
  Outbox: ensures reliable event publish within a service

OBSERVABILITY PILLARS
  Logs:    JSON + traceId/spanId in MDC (Micrometer Tracing → MDC auto-injection)
  Metrics: Micrometer → Prometheus → Grafana; RED metrics per service
  Traces:  OpenTelemetry / Micrometer Tracing → Jaeger / Grafana Tempo

SPRING BOOT 3 OBSERVABILITY DEPS
  spring-boot-starter-actuator
  micrometer-tracing-bridge-otel
  opentelemetry-spring-boot-starter (auto-instruments WebClient, JDBC, Kafka)
  micrometer-registry-prometheus

RESILIENCE4J SPRING BOOT 3 DEPS
  resilience4j-spring-boot3
  spring-boot-starter-aop  (required for @CircuitBreaker aspects)
```

---

## 9. RAPID-FIRE

1. **Name two reasons NOT to use microservices.** Small team (< 8), unclear domain boundaries, need for strong ACID across what would be separate services, low operational maturity.
2. **What does a circuit breaker do in OPEN state?** Fails all calls immediately (fast-fail) without hitting the downstream — prevents thread pool exhaustion in the caller.
3. **What is the difference between bulkhead and circuit breaker?** Bulkhead limits concurrent calls (resource protection); circuit breaker stops calls after sustained failure (recovery mechanism).
4. **What is the dual-write problem?** Atomically writing to DB and publishing to a message broker is not possible — either can fail independently, leaving inconsistent state.
5. **How does the Outbox pattern solve the dual-write problem?** Events are written to an outbox table in the same local DB transaction as the domain write; a CDC relay (Debezium) publishes them to Kafka separately.
6. **Choreography vs orchestration in Saga — which has a SPOF?** Orchestration has the orchestrator as a potential SPOF (mitigated by HA); choreography has no coordinator.
7. **What does CAP theorem say you must always choose?** Partition tolerance — since P is unavoidable in distributed systems, you choose between C (consistency) and A (availability) during a partition.
8. **What are the three pillars of observability?** Logs, Metrics, Traces.
9. **What is a BFF (Backend for Frontend)?** An API gateway variant per client type (mobile, web) that tailors the API to each client's needs without bloating a shared gateway.
10. **What must every synchronous service call have, no exceptions?** A timeout — without a timeout, a single hung downstream can hold a thread indefinitely.
11. **What is the Strangler Fig pattern?** Incrementally migrating a monolith by routing individual bounded contexts to new microservices via a proxy, one at a time, until the monolith is empty.
12. **What is `isolation.level=read_committed` for in Kafka consumers?** Consumers only read records from committed transactions — required for Kafka EOS (exactly-once) end-to-end.
13. **What is an idempotency key?** A client-generated UUID sent with state-mutating requests; the server uses it to detect and deduplicate retried requests.
14. **What kind of data store would you choose for service discovery coordination — CP or AP?** CP (etcd, Consul, ZooKeeper) — wrong data (stale registry) is worse than temporarily unavailable.
15. **Why is shared database across microservices an anti-pattern?** It creates schema coupling — changes by one service can break others, eliminating independent deployability.
