# Module 24 — Production Engineering: Observability, CI/CD, and Debugging in Java/Spring Boot

---

## 1. CORE REFRESHER

Production engineering in a Java backend interview means one thing: can you answer "a request is slow in production — walk me through how you debug it?" If you cannot tell a coherent story through logs → metrics → traces, you will not get a senior role. Every concept in this module connects to that narrative.

### The Three Pillars of Observability

**Logs** — discrete, structured, timestamped records of what happened. Best for answering "what did this specific request do?" Cannot aggregate across requests efficiently. Key requirement: structured (JSON), not printf strings.

**Metrics** — numeric aggregations over time. Best for answering "is the system behaving normally right now?" You cannot drill into a single request, but you can see trends, p99 latency, error rates, throughput. Low-cardinality labels; cardinality explosion (a label with 1M unique values) kills Prometheus.

**Traces** — causal chains of operations spanning services. Best for answering "which step in the distributed call graph is slow?" A trace contains spans; each span is one unit of work (HTTP call, DB query, Kafka consume).

The three pillars are complementary. Start with metrics (alert fires → something is wrong), move to traces (which service/call is slow?), then to logs (what happened in that specific transaction?).

### Structured Logging + Correlation IDs

**Correlation ID (also: trace ID, request ID):** A UUID generated at the entry point of a request (API Gateway or the first service) and propagated to every downstream call via HTTP header (`X-Correlation-ID`, or the W3C Trace Context `traceparent` header). Every log line emitted during that request includes this ID. This transforms a sea of logs into a traceable request timeline.

**Structured logging means JSON output, not human strings.** Every log line is a parseable JSON object with standard fields:

```json
{
  "timestamp": "2026-06-03T10:23:45.123Z",
  "level": "ERROR",
  "service": "order-service",
  "traceId": "4bf92f3577b34da6",
  "spanId": "00f067aa0ba902b7",
  "userId": "usr_9283",
  "orderId": "ord_7712",
  "message": "Payment charge failed",
  "errorCode": "CARD_DECLINED",
  "durationMs": 243
}
```

Why: Kibana/Splunk/CloudWatch Logs can query `traceId = "4bf92f3577b34da6"` and return every log line from every service for one request, in timestamp order. With printf logs you are `grep`-ing in the dark.

### Spring Boot Logging Setup (Logback + Logstash Encoder)

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
```

```xml
<!-- logback-spring.xml -->
<configuration>
    <springProfile name="prod">
        <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <includeMdcKeyName>traceId</includeMdcKeyName>
                <includeMdcKeyName>spanId</includeMdcKeyName>
                <includeMdcKeyName>userId</includeMdcKeyName>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="STDOUT"/>
        </root>
    </springProfile>
</configuration>
```

**MDC (Mapped Diagnostic Context):** A thread-local map (SLF4J `MDC` class) that is automatically injected into every log line on that thread. Set correlation ID in a servlet filter; clear it in `finally` to prevent leakage.

```java
// CorrelationIdFilter.java — runs on every request
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CorrelationIdFilter extends OncePerRequestFilter {

    private static final String HEADER = "X-Correlation-ID";

    @Override
    protected void doFilterInternal(HttpServletRequest req,
                                    HttpServletResponse res,
                                    FilterChain chain)
            throws ServletException, IOException {

        String correlationId = Optional.ofNullable(req.getHeader(HEADER))
                .filter(s -> !s.isBlank())
                .orElse(UUID.randomUUID().toString());

        MDC.put("correlationId", correlationId);
        res.setHeader(HEADER, correlationId);     // echo back to caller
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.clear();                          // CRITICAL: prevent leak on thread-pool reuse
        }
    }
}
// EXPECTED OUTPUT (log line): {"correlationId":"a3f2...", "level":"INFO", "message":"Order created", ...}
```

**Virtual threads (Java 21) caveat:** With Project Loom virtual threads, MDC is still per-virtual-thread. But when you use `@Async` or `CompletableFuture.supplyAsync()`, the new thread does NOT inherit MDC automatically. Use `MDC.getCopyOfContextMap()` and restore it in the new thread, or use Micrometer's `ContextSnapshot` API.

---

### Metrics with Micrometer → Prometheus → Grafana

**Micrometer** is the metrics facade for JVM applications (the "SLF4J of metrics"). Spring Boot 3.x auto-configures Micrometer. You add `micrometer-registry-prometheus` and Actuator; `/actuator/prometheus` exposes metrics in Prometheus text format.

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true   # enables p50/p95/p99 histograms
      percentiles:
        http.server.requests: [0.5, 0.95, 0.99]
  endpoint:
    health:
      show-details: when-authorized
```

**Custom metrics:**

```java
@Service
public class OrderService {

    private final Counter orderCreatedCounter;
    private final Timer checkoutTimer;
    private final Gauge pendingOrdersGauge;
    private final AtomicInteger pendingOrders = new AtomicInteger(0);

    public OrderService(MeterRegistry registry) {
        this.orderCreatedCounter = Counter.builder("orders.created")
                .description("Total orders successfully created")
                .tag("region", "us-east-1")
                .register(registry);

        this.checkoutTimer = Timer.builder("checkout.duration")
                .description("Checkout end-to-end latency")
                .publishPercentiles(0.5, 0.95, 0.99)
                .register(registry);

        this.pendingOrdersGauge = Gauge.builder("orders.pending", pendingOrders, AtomicInteger::get)
                .description("Orders awaiting payment confirmation")
                .register(registry);
    }

    public Order createOrder(CreateOrderRequest request) {
        return checkoutTimer.record(() -> {              // wraps execution and records duration
            pendingOrders.incrementAndGet();
            try {
                Order order = processOrder(request);    // actual business logic
                orderCreatedCounter.increment();
                return order;
            } finally {
                pendingOrders.decrementAndGet();
            }
        });
    }
}
// EXPECTED OUTPUT in /actuator/prometheus:
// checkout_duration_seconds{quantile="0.99"} 0.243
// orders_created_total{region="us-east-1"} 15234.0
// orders_pending 7.0
```

**Four Golden Signals (Google SRE):** The only four metrics that matter for a service:
1. **Latency** — p99 response time (distinguish successful vs error latency)
2. **Traffic** — requests per second
3. **Errors** — error rate (5xx / total)
4. **Saturation** — how full is the system? (CPU, memory, DB connection pool, queue depth)

**Cardinality warning:** Never use high-cardinality values as metric tags. `tag("userId", userId)` creates one time series per user — Prometheus will OOM. Use low-cardinality tags: `status`, `region`, `method`, `endpoint` (bucketed, not raw paths).

---

### Distributed Tracing with OpenTelemetry

**OpenTelemetry (OTel)** is the CNCF standard for distributed tracing (and increasingly metrics + logs). Spring Boot 3.x integrates via Micrometer Tracing (`spring-boot-starter-actuator` + `micrometer-tracing-bridge-otel`).

```xml
<!-- pom.xml -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```yaml
# application.yml
management:
  tracing:
    sampling:
      probability: 0.1   # sample 10% of traces in production; 1.0 for dev
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
```

**How it works:**
1. Spring Boot auto-instruments Spring MVC (inbound HTTP), RestTemplate/WebClient (outbound HTTP), Kafka consumer/producer, and JDBC.
2. Each instrumented operation creates a **span** with: name, start/end time, parent span ID, attributes (HTTP method, status code, DB query).
3. Spans are grouped into a **trace** by a shared `traceId`.
4. Spans are sent to an **OTel Collector** which can fan out to Jaeger, Zipkin, Tempo, or Datadog.

**Manual span creation (for non-auto-instrumented operations):**

```java
@Service
public class InventoryService {

    private final Tracer tracer;

    public InventoryService(Tracer tracer) {
        this.tracer = tracer;
    }

    public boolean reserveStock(String productId, int quantity) {
        Span span = tracer.nextSpan()
                .name("inventory.reserve")
                .tag("product.id", productId)
                .tag("quantity", String.valueOf(quantity))
                .start();

        try (Tracer.SpanInScope ignored = tracer.withSpan(span)) {
            // business logic here — any logs emitted include this span's traceId
            boolean reserved = doReserveStock(productId, quantity);
            span.tag("reserved", String.valueOf(reserved));
            return reserved;
        } catch (Exception e) {
            span.error(e);
            throw e;
        } finally {
            span.end();     // always end the span
        }
    }
}
// EXPECTED OUTPUT in Jaeger: span "inventory.reserve" with product.id=SKU-123, duration=4ms
```

**W3C Trace Context header:** The `traceparent` HTTP header (format: `00-{traceId}-{spanId}-{flags}`) is the standard for propagating trace context across service boundaries. Micrometer Tracing propagates this automatically for instrumented HTTP clients.

---

### The ELK Stack

**Elasticsearch + Logstash + Kibana** (or the modern equivalent: OpenSearch, or Elastic + Filebeat/Fluentd instead of Logstash).

**Data flow:**
```
App (Logback JSON) → stdout → [Container Runtime] → Filebeat/Fluentd (log shipper)
    → Logstash (parse, enrich, filter) → Elasticsearch (index + store)
    → Kibana (query, dashboards, alerts)
```

**Filebeat vs Logstash:** Filebeat is a lightweight log shipper (runs as a sidecar or DaemonSet). Logstash is a heavy-weight processor with plugins for parsing, filtering, and routing. In Kubernetes, typically: Filebeat DaemonSet → Logstash → Elasticsearch.

**Kibana KQL query to find all logs for one request:**
```
traceId: "4bf92f3577b34da6" AND level: ERROR
```

**Index lifecycle management (ILM):** Elasticsearch indices grow unboundedly. ILM policies roll over indices (hot → warm → cold → delete) based on age or size. Production must have an ILM policy; forgetting this fills disk and crashes Elasticsearch. That is a common gotcha.

---

### Health Checks: Liveness vs Readiness vs Startup

Spring Boot Actuator exposes three probes, designed for Kubernetes but useful everywhere.

| Probe | Endpoint | Meaning | K8s Action on Failure |
|---|---|---|---|
| Liveness | `/actuator/health/liveness` | Is the process alive and not deadlocked? | Kill and restart the pod |
| Readiness | `/actuator/health/readiness` | Is the service ready to accept traffic? | Remove from load balancer (but don't restart) |
| Startup | `/actuator/health/startup` | Has the app finished its slow startup? | Don't check liveness/readiness yet |

**Critical distinction:** A service can be **live but not ready**. If the DB connection pool is exhausted, the process is alive (no deadlock) but should not receive new requests. Liveness and readiness probes are separate; mixing them is a common mistake that causes unnecessary pod restarts.

```yaml
# application.yml — enable K8s probes
management:
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

```java
// Custom readiness indicator: "not ready if DB pool is exhausted"
@Component
public class DatabaseReadinessIndicator implements HealthIndicator {

    private final DataSource dataSource;

    public DatabaseReadinessIndicator(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public Health health() {
        try (Connection conn = dataSource.getConnection()) {
            return Health.up()
                    .withDetail("db", "reachable")
                    .build();
        } catch (SQLException e) {
            return Health.down()
                    .withDetail("db", "unreachable")
                    .withException(e)
                    .build();
        }
    }
}
// EXPECTED OUTPUT: GET /actuator/health/readiness → 200 {"status":"UP"} or 503 {"status":"DOWN"}
```

**Startup probe:** If your app takes 60 seconds to start (cache warm-up, schema migration), set a generous `initialDelaySeconds` on the startup probe. This prevents liveness from killing the pod before it finishes starting.

---

### CI/CD Pipeline Shape

A sane pipeline for a Spring Boot service. This is not a tutorial — it is the structure an interviewer expects you to describe fluently.

```
ASCII DIAGRAM — CI/CD Pipeline

  Developer push to feature branch
         │
         ▼
  [CI: Pull Request Pipeline]
    1. Compile + unit tests (mvn test)        — fast: < 2 min
    2. Integration tests (Testcontainers)     — medium: 3-5 min
    3. Static analysis (SpotBugs, Checkstyle) — fast: < 1 min
    4. Security scan (Trivy, Snyk)            — fast: < 2 min
    5. Build Docker image                     — medium: 1-3 min
    6. Push to registry (staging tag)
         │
         ▼ [PR merged to main]

  [CD: Deployment Pipeline]
    1. Tag release (semantic version)
    2. Build release image
    3. Deploy to STAGING
       a. Run smoke tests (health check, critical paths)
       b. Run performance tests (Gatling/k6) — gate on p99 regression
    4. Manual approval gate (for production)
    5. Deploy to PRODUCTION
       a. Canary deploy: 5% of traffic → new version
       b. Monitor error rate + latency for 10 min
       c. Automatic rollback if error rate > 1%
       d. Progressive rollout: 5% → 25% → 100%
    6. Post-deploy: smoke test + notify team

  Rollback:
    Kubernetes: kubectl rollout undo deployment/order-service
    Automated: Argo Rollouts / Flagger monitors Prometheus metrics
```

**Key CI/CD principles:**
- `main` branch is always deployable. Trunk-based development (short-lived feature branches, merge daily).
- Fail fast: unit tests run before integration tests. Never wait 10 minutes to find a compile error.
- Immutable artifacts: the same Docker image tagged with the git SHA is promoted from staging to production. Never rebuild for production.
- Canary before full rollout: the most important safeguard. Route a small % of traffic to the new version first.
- Feature flags (LaunchDarkly, Unleash): decouple deploy from release. Deploy the code, enable the feature for 1% of users.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**"What is the difference between metrics and traces?"**
"Metrics are numeric aggregations — they tell me my p99 latency is 450ms right now. Traces tell me *why* — they show the full call graph for a specific request and reveal that 380ms of that 450ms is a slow database query in the inventory service. You use metrics to detect problems and traces to diagnose them."

**"How do you propagate a correlation ID across microservices?"**
"The first service generates a UUID and stores it in the SLF4J MDC, which injects it into every log line. It also puts it in the outgoing HTTP header — either a custom X-Correlation-ID header or the W3C traceparent standard. Each downstream service reads the header on entry, puts it in its own MDC, and forwards it on every outbound call. The MDC must be cleared in a finally block on every thread to prevent leakage when threads are pooled."

**"A request is slow in production — walk me through how you debug it."**
See Section 3 below.

**"What is the difference between liveness and readiness probes?"**
"Liveness asks 'is the process healthy?' — if it fails, Kubernetes restarts the pod. Readiness asks 'is this pod ready to serve traffic?' — if it fails, the pod is removed from the load balancer but not restarted. If your database connection pool is exhausted, the process is alive but not ready. Conflating the two is a serious mistake because it causes unnecessary pod restarts instead of graceful traffic shedding."

**"What does a CI/CD pipeline look like?"**
"Unit tests run first because they're fast. Then integration tests with Testcontainers. Then the Docker image is built and pushed. The same image is promoted to staging, never rebuilt for production. In production we do a canary deploy — route 5% of traffic, watch Prometheus for error rate and latency regressions, and only roll forward if the metrics look clean."

---

## 3. THE SLOW REQUEST DEBUGGING NARRATIVE

This is the most common senior-level production question. Deliver this as a story, not a list.

**"A request is slow in production. Walk me through how you find out why."**

"My first move is metrics. I open Grafana and look at the Four Golden Signals for the affected service: latency histogram, error rate, throughput, and resource saturation. I want to know: is this one endpoint slow or all of them? Is it affecting all users or specific ones? Is latency elevated or is it correlated with an error rate spike?

Suppose p99 latency on POST /checkout jumped from 300ms to 2.4 seconds 15 minutes ago. I look at the timeline — did a deploy happen? Did traffic spike? Did a downstream dependency degrade?

Next I go to distributed traces. In Grafana Tempo or Jaeger I filter for traces on POST /checkout with duration > 1 second. I open one of the slow traces and look at the span waterfall. I'm looking for which span is consuming the time. Suppose I see: the checkout service span is 2.4s, and within it the 'payment-service.charge' span is 2.1s. That points to the payment service or the network call to it.

I switch to logs. I search in Kibana for `service: payment-service AND level: ERROR` in the last 20 minutes. I see connection timeout errors to the Stripe API. I look at the payment service metrics — its external call p99 latency jumped at the same time.

Now I cross-reference with Stripe's status page. There's a partial outage on their end affecting the EU region. My service's circuit breaker for Stripe should have tripped after 5 consecutive failures, but I see in the metrics that it did not — the circuit breaker was misconfigured with a threshold of 50 failures before opening.

My immediate action: manually open the circuit breaker (Resilience4j allows this via Actuator endpoint). This returns a fast 503 to users instead of waiting 2.1 seconds for a timeout. I create a P1 incident ticket, notify the payments team, and update the circuit breaker configuration to trip on 5 failures instead of 50.

The root cause: an upstream dependency outage combined with an incorrectly configured circuit breaker. The fix: lower the threshold, add a test that validates circuit breaker behavior under failure injection (Chaos Engineering)."

This narrative covers: metrics → traces → logs → correlation → root cause → immediate mitigation → fix.

---

## 4. INTERVIEW Q&A

**[Junior] What is structured logging and why does it matter?**
Structured logging formats log output as key-value pairs (JSON) rather than free text. It matters because log aggregation tools (ELK, Splunk) can index and query structured fields. `grep` on free text fails when log format varies; querying `traceId = "X"` on structured logs returns all related events in milliseconds.

**[Junior] What does Spring Boot Actuator expose?**
Health check endpoints (`/actuator/health`), metrics (`/actuator/prometheus`, `/actuator/metrics`), environment info, thread dumps, heap dumps, and more. Configured via `management.endpoints.web.exposure.include`. In production, expose only `health` and `prometheus` publicly; protect the rest behind an auth filter or internal network.

**[Junior] What is an MDC and what problem does it solve?**
Mapped Diagnostic Context is a thread-local key-value store provided by SLF4J. It solves the problem of correlating log lines across a single request in a multi-threaded server: by putting a correlation ID in the MDC at request entry, every log line emitted on that thread automatically includes it without passing it through every method signature.

**[Junior] What is the difference between a Counter, Gauge, and Timer in Micrometer?**
Counter: monotonically increasing, counts events (requests, errors). Never decrements. Gauge: current value, can go up or down (queue depth, active connections, JVM heap used). Timer: measures duration and count; automatically records p50/p95/p99 if configured with percentiles. Use Timer for latency, Counter for event frequency, Gauge for instantaneous state.

**[Mid] What is the difference between logs, metrics, and traces?**
See Section 1 and the spoken answer above. Key additions: logs are high-cardinality (one per event, unbounded), metrics are low-cardinality (aggregated over time windows), traces are medium-cardinality (sampled). They are complementary, not substitutes.

**[Mid] How do you avoid cardinality explosion in Prometheus?**
Never use high-cardinality values as label values: no userId, sessionId, URL path with IDs embedded, or timestamp. Use low-cardinality labels: `method` (GET/POST), `status` (200/500), `region`, `endpoint` (template path, not actual path). Each unique combination of label values creates a separate time series; Prometheus stores all in memory.

**[Mid] How does distributed tracing work across service boundaries?**
The originating service generates a traceId and spanId, stored in the W3C `traceparent` header. Each downstream service reads this header, creates a child span with the same traceId and a new spanId (parent = caller's spanId), and propagates the header further. The result is a tree of spans sharing one traceId, representing the full causal chain of a request.

**[Mid] What is sampling in distributed tracing and why is it necessary?**
In production, tracing every request (100% sampling) creates enormous volume and adds latency overhead. Sampling records only a fraction (e.g., 1-10%) of traces. Strategies: head-based sampling (decide at trace start, random or rate-limited), tail-based sampling (buffer the trace, decide after completion — can sample 100% of errors). Use tail-based sampling with an OTel Collector to ensure all slow or errored traces are captured.

**[Mid] What is a Readiness probe? When should it return DOWN?**
A readiness probe signals whether a pod should receive traffic. Return DOWN (HTTP 503) when: the DB connection pool is exhausted, a critical dependency is unavailable, the application is performing a data migration or cache warm-up, or the application is under graceful shutdown and has stopped accepting new connections. Never use readiness for "is my CPU high?" — that is a scaling problem, not a readiness problem.

**[Mid] How do you implement graceful shutdown in Spring Boot?**
Set `server.shutdown=graceful` in application.yml. Spring Boot 2.3+ will: (1) stop accepting new requests when shutdown is signaled (SIGTERM), (2) wait for in-flight requests to complete, up to `spring.lifecycle.timeout-per-shutdown-phase` (default 30s). In Kubernetes, the pod's readiness probe should fail before SIGTERM is sent (done by removing the pod from the endpoints — which takes a few seconds for kube-proxy to propagate, hence you often add a `preStop` hook with a short sleep).

**[Senior] How would you set up alerting for a Spring Boot service in Grafana?**
Define SLOs first: e.g., 99.9% of requests under 500ms, error rate below 0.1%. Create Prometheus recording rules to compute error budget burn rate. Alert on: (a) error budget burn rate > 5× normal in the last 5 minutes (fast burn → page immediately), (b) burn rate > 2× for 30 minutes (slow burn → ticket). Never alert on raw metrics without SLO context — it leads to alert fatigue. Use Grafana's alert rules with multi-condition evaluation and silence windows for maintenance.

**[Senior] What is the ELK stack, and what are its operational challenges?**
Elasticsearch + Logstash + Kibana (or Filebeat as the shipper). Elasticsearch is a distributed search engine built on Lucene. Operational challenges: (1) Index lifecycle management — without ILM, indices grow unboundedly and fill disk. (2) Shard sizing — too many small shards wastes JVM heap; too few large shards slow searches. Rule: 20-50 GB per primary shard. (3) Cardinality in field mappings — high-cardinality keyword fields consume excessive memory in Elasticsearch's field data cache. (4) Backpressure — if Elasticsearch is slow, Logstash queues grow; ensure Logstash has a persistent queue configured to avoid log loss on spike.

**[Senior] How does the circuit breaker pattern prevent cascade failures?**
When service A calls service B, if B starts failing, A's threads block waiting for timeouts, exhausting A's thread pool, which then makes A fail for its callers. A circuit breaker (Resilience4j) wraps the call with a state machine: CLOSED (normal) → OPEN (after N failures: fail fast, no actual call) → HALF_OPEN (after timeout: allow one probe call). In OPEN state, A returns a fallback immediately instead of blocking, preserving thread capacity and giving B time to recover. Spring Boot 3.x uses Resilience4j via `spring-cloud-circuitbreaker`.

**[Senior] What is OpenTelemetry and why did it supersede Zipkin/Jaeger native agents?**
OpenTelemetry is a CNCF project that provides a vendor-neutral standard for telemetry instrumentation (traces, metrics, logs). Before OTel, each tracing backend (Zipkin, Jaeger, Datadog, Dynatrace) required its own SDK and agent. This created vendor lock-in: switching backends required code changes. OTel separates instrumentation (OTel SDK) from export (OTLP exporter → collector → any backend). Instrument once, route to any backend. Spring Boot 3.x + Micrometer Tracing builds on OTel natively.

**[Senior] How do you handle log volume at scale without losing critical events?**
Use log sampling: emit all ERROR and WARN level logs; sample INFO at 10%. Use structured logging so samplers can be precise. In Kubernetes, use a buffering log shipper (Fluentd with persistent buffer, or Filebeat with a dedicated buffer volume) to absorb spikes without dropping. In Logstash, enable persistent queues. In Elasticsearch, size ingest capacity for peak write throughput, not average. Store logs in S3 Glacier after 30 days for compliance at a fraction of the cost.

---

## 5. GOTCHAS & TRAPS

**"Log everything at DEBUG in production."**
The trap: disk I/O from verbose logging can degrade application throughput significantly. The right move: log INFO in production; use dynamic log level changes (Spring Boot Actuator's `/actuator/loggers` endpoint, or Logback's JMX support) to temporarily enable DEBUG for specific packages without restart.

**"Use userId as a Prometheus metric tag."**
This creates one time series per user — Prometheus OOMs with millions of users. The right move: use low-cardinality tags. If you need per-user analysis, use logs.

**"Liveness probe checks the database."**
If the DB goes down, every pod gets restarted simultaneously — cascading failure. Liveness should only check that the JVM is alive and not deadlocked. DB connectivity belongs in the readiness probe.

**"Tracing adds no overhead."**
100% trace sampling adds approximately 1-5% CPU overhead and doubles network I/O to the OTel collector. In high-throughput systems, use 1-10% sampling with tail-based sampling to capture all errors. The overhead is real and should be benchmarked.

**"The health check endpoint is not a security surface."**
`/actuator/env` exposes environment variables including secrets. `/actuator/heapdump` exposes the full heap. Expose only `health` and `prometheus` externally. Secure all other Actuator endpoints behind an internal network or authentication. Default in Spring Boot 3.x: only `health` and `info` are exposed on web; others require explicit enablement.

**"CI/CD means just running tests on push."**
A mature pipeline gates on: test pass, coverage threshold (JaCoCo), static analysis (SpotBugs), security vulnerabilities (Trivy/Snyk), performance regression (p99 latency vs baseline in Gatling), and canary health metrics. Missing any of these is a risk surface.

**"Correlation ID and Trace ID are the same thing."**
In basic setups, yes. In OpenTelemetry, the traceId is the W3C 128-bit trace ID, and the correlation ID may be a business-level request ID that spans multiple traces (e.g., a checkout flow spanning 3 HTTP requests). Use MDC for both; propagate both.

---

## 6. COMPARISON TABLES

### Logs vs Metrics vs Traces

| | Logs | Metrics | Traces |
|---|---|---|---|
| Format | Structured events (JSON) | Numeric time-series | Spans with parent-child relationships |
| Cardinality | High (one per event) | Low (aggregated) | Medium (sampled) |
| Best for | "What happened in request X?" | "Is the system healthy right now?" | "Which call in the chain is slow?" |
| Storage | Elasticsearch, S3 | Prometheus TSDB | Jaeger, Tempo, Zipkin |
| Spring Boot tooling | Logback + MDC | Micrometer + Actuator | Micrometer Tracing + OTel |
| Query language | KQL (Kibana), Lucene | PromQL | Trace search by service/latency/error |
| Retention | 30–90 days hot, S3 cold | 15 days (Prometheus default) | 7 days (trace backends) |

### Liveness vs Readiness vs Startup

| | Liveness | Readiness | Startup |
|---|---|---|---|
| Question | Is the process alive? | Can it serve traffic? | Has it finished starting? |
| Failure action | Kill + restart pod | Remove from LB endpoints | Block liveness/readiness checks |
| Check should include | Deadlock detection | DB pool, critical deps | Startup tasks completion |
| Spring Boot path | `/actuator/health/liveness` | `/actuator/health/readiness` | `/actuator/health/startup` |
| Enabled by | `livenessstate.enabled=true` | `readinessstate.enabled=true` | Custom indicator |

### Log Shippers

| | Filebeat | Fluentd | Fluentbit | Logstash |
|---|---|---|---|---|
| Language | Go | Ruby | C | JRuby |
| Resource usage | Very low | Medium | Very low | High |
| Processing | Basic | Rich plugins | Basic | Very rich |
| Use case | Sidecar/DaemonSet shipper | Kubernetes DaemonSet, complex routing | Edge/IoT, sidecar | Central aggregator |
| Persistent buffer | Yes (registry) | Yes (file buffer) | Yes | Yes (persistent queue) |

### Circuit Breaker States (Resilience4j)

| State | Behavior | Transition |
|---|---|---|
| CLOSED | All calls pass through; failures counted | → OPEN when failure rate > threshold |
| OPEN | All calls fail fast (no actual call); fallback returned | → HALF_OPEN after `waitDurationInOpenState` |
| HALF_OPEN | Limited calls allowed through as probe | → CLOSED if success rate OK; → OPEN if failures |

---

## 7. CODE SNIPPETS

### Custom Health Indicator with Kafka

```java
@Component
public class KafkaHealthIndicator implements HealthIndicator {

    private final KafkaAdmin kafkaAdmin;

    public KafkaHealthIndicator(KafkaAdmin kafkaAdmin) {
        this.kafkaAdmin = kafkaAdmin;
    }

    @Override
    public Health health() {
        try {
            // Attempt to describe cluster — fails if broker is unreachable
            Map<String, Object> config = kafkaAdmin.getConfigurationProperties();
            return Health.up()
                    .withDetail("brokers", config.get("bootstrap.servers"))
                    .build();
        } catch (Exception e) {
            return Health.down()
                    .withDetail("error", e.getMessage())
                    .build();
        }
    }
}
// EXPECTED OUTPUT: GET /actuator/health → {"components":{"kafka":{"status":"UP","details":{"brokers":"localhost:9092"}}}}
```

### Resilience4j Circuit Breaker on a Service Call

```java
@Service
public class PaymentClient {

    private final CircuitBreaker circuitBreaker;
    private final RestClient restClient;

    public PaymentClient(CircuitBreakerRegistry registry, RestClient.Builder builder) {
        this.circuitBreaker = registry.circuitBreaker("stripe-payment");
        this.restClient = builder.baseUrl("https://api.stripe.com").build();
    }

    public PaymentResult charge(ChargeRequest request) {
        return CircuitBreaker.decorateSupplier(circuitBreaker, () ->
                restClient.post()
                        .uri("/v1/charges")
                        .body(request)
                        .retrieve()
                        .body(PaymentResult.class)
        ).get();
    }

    // Fallback registered in @ControllerAdvice or via Resilience4j's fallback mechanism
    public PaymentResult chargeFallback(ChargeRequest request, Exception e) {
        log.error("Circuit breaker OPEN — returning fallback for charge", e);
        return PaymentResult.queued(request.idempotencyKey()); // queue for async retry
    }
}
// EXPECTED OUTPUT (circuit OPEN): PaymentResult{status=QUEUED, idempotencyKey="idem_abc123"}
//   and log: "Circuit breaker OPEN — returning fallback for charge"
```

### Micrometer Timer via AOP (non-intrusive)

```java
@Aspect
@Component
public class TimingAspect {

    private final MeterRegistry registry;

    public TimingAspect(MeterRegistry registry) {
        this.registry = registry;
    }

    @Around("@annotation(timed)")
    public Object timeMethod(ProceedingJoinPoint pjp, Timed timed) throws Throwable {
        Timer.Sample sample = Timer.start(registry);
        String exceptionClass = "none";
        try {
            return pjp.proceed();
        } catch (Exception e) {
            exceptionClass = e.getClass().getSimpleName();
            throw e;
        } finally {
            sample.stop(Timer.builder(timed.value())
                    .tag("exception", exceptionClass)
                    .tag("method", pjp.getSignature().getName())
                    .register(registry));
        }
    }
}

// Usage:
@Timed("inventory.reserve")
public boolean reserveStock(String productId, int quantity) { ... }
// EXPECTED OUTPUT in /actuator/prometheus:
// inventory_reserve_seconds_count{exception="none",method="reserveStock"} 1042.0
// inventory_reserve_seconds{exception="none",method="reserveStock",quantile="0.99"} 0.008
```

---

## 8. RED FLAGS

**Red flag:** "I'd add a log.info() for every method call."
**Stronger version:** Log at the right level: DEBUG for trace-level diagnostic detail (disabled in production), INFO for significant business events (order created, payment charged), WARN for recoverable anomalies (retry attempt), ERROR for failures requiring attention. Verbosity is a performance and cost concern; log strategically.

**Red flag:** Describing metrics as "I'd log the request count every minute."
**Stronger version:** Use Micrometer Counters/Timers; Prometheus scrapes `/actuator/prometheus` every 15 seconds; Grafana queries Prometheus via PromQL. Logging request counts conflates the concerns of logging and metrics.

**Red flag:** "I'd use Zipkin" without knowing it's been largely superseded by OpenTelemetry.
**Stronger version:** "I'd use OpenTelemetry with the Spring Boot 3.x + Micrometer Tracing integration. OTel is vendor-neutral — I can route to Jaeger, Grafana Tempo, or Datadog without changing instrumentation code."

**Red flag:** "We'll add monitoring after launch."
**Stronger version:** Monitoring is part of the definition of done. Acceptance criteria for a feature include: Grafana dashboard showing latency and error rate, alert rule for SLO breach, runbook for the alert.

**Red flag:** Not mentioning graceful shutdown.
**Stronger version:** Describe `server.shutdown=graceful`, the lifecycle timeout, and the Kubernetes `preStop` hook to absorb the kube-proxy propagation delay before SIGTERM arrives.

**Red flag:** Saying "Prometheus stores data forever."
**Stronger version:** Prometheus has a default `--storage.tsdb.retention.time=15d`. For long-term retention, use Thanos or Cortex (remote write to object storage). This is a standard production concern.

---

## 9. CHEAT SHEET

```
STRUCTURED LOGGING
  Format          : JSON (Logback + logstash-logback-encoder 7.4)
  Correlation ID  : MDC.put("correlationId", uuid) in servlet filter; MDC.clear() in finally
  Propagation     : X-Correlation-ID HTTP header (or W3C traceparent)

THREE PILLARS
  Logs    → Elasticsearch (ELK); query: KQL
  Metrics → Prometheus; query: PromQL; scrape interval: 15s
  Traces  → Jaeger / Grafana Tempo; standard: OpenTelemetry (OTLP)

MICROMETER
  Counter  : never decrements; use for events
  Gauge    : current value; use for queue depth, connections
  Timer    : duration + count; publishPercentiles(0.5, 0.95, 0.99)
  Endpoint : /actuator/prometheus
  Key rule : LOW-CARDINALITY tags only

FOUR GOLDEN SIGNALS (Google SRE)
  Latency    Errors    Traffic    Saturation

SPRING BOOT ACTUATOR
  Expose (safe): health, prometheus, info
  Protect:       env, heapdump, loggers, beans, threaddump
  Probes:        /actuator/health/liveness, /actuator/health/readiness

HEALTH PROBES
  Liveness  → JVM alive? Failure = pod restart
  Readiness → Ready for traffic? Failure = removed from LB
  Startup   → Startup complete? Blocks other probes until done

CIRCUIT BREAKER (Resilience4j)
  States: CLOSED → OPEN → HALF_OPEN
  Config: failureRateThreshold=50%, waitDurationInOpenState=60s

OPENTELEMETRY
  Dependency : micrometer-tracing-bridge-otel + opentelemetry-exporter-otlp
  Sampling   : management.tracing.sampling.probability=0.1 (prod)
  Header     : W3C traceparent: 00-{traceId}-{spanId}-{flags}

GRACEFUL SHUTDOWN
  Config: server.shutdown=graceful
  Timeout: spring.lifecycle.timeout-per-shutdown-phase=30s
  K8s: preStop hook sleep 5s to absorb kube-proxy lag

CI/CD STAGES (ordered)
  unit tests → integration tests (Testcontainers) → static analysis
  → security scan → build image → deploy staging → smoke test
  → perf test → manual gate → canary prod (5%) → rollout

ELK ILM PHASES
  hot (active write) → warm (read-only, replicas reduced)
  → cold (compressed, S3) → delete
```

---

## 10. RAPID-FIRE

Q: What does MDC stand for and what does it do?
A: Mapped Diagnostic Context — a thread-local key-value store that injects context (e.g., correlationId) into every log line on that thread without passing it through method arguments.

Q: What Prometheus metric type would you use for active HTTP connections?
A: Gauge — it can go up and down.

Q: What Prometheus metric type would you use for total HTTP requests served?
A: Counter — it only increases.

Q: What is the W3C traceparent header?
A: A standardized HTTP header (`00-{traceId}-{spanId}-{flags}`) for propagating distributed trace context across service boundaries.

Q: What does a circuit breaker return in OPEN state?
A: A fallback immediately — no actual call to the downstream service. Returns 503 or a cached/default response.

Q: What is the default Prometheus data retention?
A: 15 days (`--storage.tsdb.retention.time=15d`).

Q: Why should liveness probes not check the database?
A: A DB outage would cause all pods to restart simultaneously, cascading the failure. Liveness checks only JVM health; DB connectivity is a readiness concern.

Q: What is tail-based sampling?
A: Buffering the full trace before deciding whether to sample it — allows sampling 100% of slow or errored traces while dropping healthy ones.

Q: What is the Outbox pattern?
A: Write events to a local outbox table in the same DB transaction as business data; a relay reads and publishes them to a message broker. Guarantees no event is lost if the service crashes between the DB write and the queue write.

Q: What does `server.shutdown=graceful` do in Spring Boot?
A: Stops accepting new requests on shutdown signal and waits for in-flight requests to complete, up to the configured timeout (default 30s).

Q: Name the four Golden Signals.
A: Latency, Traffic, Errors, Saturation.

Q: What is a Span in distributed tracing?
A: A single unit of work with a name, start/end time, parent span ID, and attributes. Multiple spans sharing a traceId form a trace.

Q: What is the risk of using userId as a Prometheus label?
A: Cardinality explosion — one time series per user, causing Prometheus to OOM at scale.

Q: What does Filebeat do in an ELK stack?
A: Lightweight log shipper that reads log files (or container stdout) and forwards them to Logstash or Elasticsearch.

Q: How do you change the log level of a specific package at runtime without restart?
A: POST to `/actuator/loggers/{logger-name}` with body `{"configuredLevel": "DEBUG"}`.
