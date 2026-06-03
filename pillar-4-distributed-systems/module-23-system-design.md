# Module 23 — System Design: Reusable Framework + Five Worked Examples

---

## 1. THE FRAMEWORK

Every system design interview follows the same skeleton. Internalize this order; deviating from it signals inexperience.

### Step 0 — Clarify Before Drawing (2-3 minutes)

Ask questions before touching the whiteboard. The interviewer is grading whether you can scope ambiguity.

- Who are the users? Internal tool, consumer app, B2B API?
- What is the read/write ratio?
- Is consistency or availability more important here?
- What scale are we targeting? (users, QPS, data size)
- Any regulatory or SLA constraints?
- Mobile-first or web-first? (affects CDN and payload decisions)

### Step 1 — Functional + Non-Functional Requirements

**Functional (what the system does):**
Write 3-5 bullet points. These become your API surface.

**Non-Functional (how well it does it):**
- Availability target (99.9% = 8.7 hrs/yr downtime; 99.99% = 52 min/yr)
- Latency target (p99 read < 100ms? p99 write < 200ms?)
- Consistency model (strong, eventual, read-your-writes)
- Durability (can we lose any writes?)
- Scale: DAU, peak QPS, data retention period

### Step 2 — Capacity + Back-of-Envelope Estimation

Do this out loud. Interviewers want to see your reasoning, not a perfect answer.

**Traffic:**
- Write QPS = DAU × avg_writes_per_day / 86,400
- Read QPS = DAU × avg_reads_per_day / 86,400
- Peak = 2–3× average

**Storage:**
- Daily write volume = write QPS × avg_record_size × 86,400
- 5-year storage = daily × 365 × 5

**Bandwidth:**
- Ingress = write QPS × avg_payload
- Egress = read QPS × avg_payload

**Memory (cache sizing):**
- Apply 80/20: cache top 20% of reads
- Cache size = 0.2 × daily read volume × avg_object_size

### Step 3 — API Design

Define endpoints before drawing boxes. This forces you to name the domain objects.

```
POST   /v1/{resource}           — create
GET    /v1/{resource}/{id}      — read
PUT    /v1/{resource}/{id}      — full replace
PATCH  /v1/{resource}/{id}      — partial update
DELETE /v1/{resource}/{id}      — soft or hard delete
GET    /v1/{resource}?cursor=X  — paginated list
```

Call out: authentication scheme (OAuth2 Bearer, API key), rate limiting headers (X-RateLimit-Remaining), idempotency keys on mutations (Idempotency-Key header).

### Step 4 — High-Level Architecture Diagram

Draw left to right: Client → [Load Balancer] → [Service Layer] → [Data Layer]

Always include:
- Client (web/mobile)
- CDN (for static assets / edge caching)
- API Gateway / Load Balancer
- Stateless application servers (horizontal scale)
- Primary data store
- Cache layer (Redis)
- Message queue (Kafka/SQS) if async processing exists
- Background workers
- Object storage (S3) for blobs

### Step 5 — Data Model + Storage Choice

**SQL when:**
- Relationships between entities matter
- ACID transactions are required (financial, booking, inventory)
- Schema is relatively stable
- Complex joins or aggregations

**NoSQL when:**
- Schema is flexible or document-shaped
- Horizontal write scale is mandatory (wide-column: Cassandra/DynamoDB)
- Key-value access pattern only (Redis, DynamoDB)
- Time-series data (InfluxDB, TimescaleDB)
- Graph traversal (Neo4j)

**State the trade-off explicitly.** "I'll use PostgreSQL for user accounts because we need ACID guarantees on registration and billing, and DynamoDB for session tokens because it's pure key-value with TTL and we need sub-10ms reads."

### Step 6 — Deep Dive on 1-2 Components

Pick the hardest parts. The interviewer will guide you here. Common deep-dive targets:
- How does the write path work under peak load?
- How do you handle hot partitions?
- How do you guarantee exactly-once delivery?
- What happens when the cache layer goes down?
- How do you handle distributed transactions?

### Step 7 — Scale: Caching, Sharding, Replication, Load Balancing, CDN, Queues

**Caching:**
- Read-through: app reads cache, on miss reads DB and populates cache
- Write-through: write to cache and DB synchronously (consistent, higher write latency)
- Write-behind (write-back): write to cache, async flush to DB (low latency, risk of loss)
- Cache-aside (lazy loading): most common; app manages cache explicitly
- Eviction: LRU for general use; LFU for frequency-skewed workloads

**Sharding (horizontal partitioning):**
- Hash-based: even distribution; range queries are expensive
- Range-based: range queries are efficient; risk of hot partitions (e.g., user IDs are sequential → new users always hit one shard)
- Directory-based: lookup table maps key to shard; flexible but the lookup table is a SPOF
- Consistent hashing: minimizes resharding impact; used by Cassandra, DynamoDB

**Replication:**
- Single-leader (primary/replica): strong consistency on reads from primary; replicas for read scale
- Multi-leader: write conflicts must be resolved; use for geo-distributed writes
- Leaderless (Dynamo model): W + R > N for quorum; tunable consistency

**Load Balancing:**
- Round-robin: even distribution, ignores server state
- Least connections: better for variable-duration requests
- Consistent hashing: session affinity without sticky sessions (used by L7 load balancers for cache servers)
- Health checks must accompany any LB

**CDN:**
- Serve static assets, cache API responses at edge for read-heavy public data
- Cache-Control headers govern TTL; use surrogate keys for cache invalidation

**Message Queues (Kafka):**
- Decouple producers from consumers; absorb traffic spikes
- Kafka: log-based, replayable, high throughput, ordered within partition
- SQS/RabbitMQ: at-least-once, simpler ops, lower throughput ceiling

### Step 8 — Bottlenecks + Trade-offs

Always close with: "Here are the top 3 bottlenecks and how I'd address them."

Common bottlenecks:
1. Single database writer → partition writes or use a distributed DB
2. Hot cache key → local in-process cache (Caffeine) in front of Redis; randomize TTL to avoid thundering herd
3. Synchronous external API calls → async with queue + callback / polling
4. Large blob reads through app tier → pre-signed S3 URLs; serve from CDN

Trade-off vocabulary the interviewer wants to hear:
- "I'm trading \_\_\_ for \_\_\_ because the requirement says \_\_\_ is more important."
- CAP theorem positioning: "This system is CP" or "This system is AP."
- "If consistency requirements change, we'd switch from eventual to quorum reads."

---

## 2. FIVE WORKED EXAMPLES

---

### Example 1 — URL Shortener

**Key trade-off the interviewer is testing:** Read-heavy global scale with a simple data model. They want to see CDN + cache thinking, ID generation strategy, and whether you over-engineer the storage.

**Functional Requirements:**
- POST /shorten → returns short URL (7-char alphanumeric = 62^7 ≈ 3.5 trillion URLs)
- GET /{shortCode} → 301/302 redirect to original URL
- Optional: analytics (click count, geo)
- Optional: custom aliases, expiry

**Non-Functional:**
- 100M DAU, 100:1 read/write
- Write: ~1,160 QPS; Read: ~116,000 QPS
- p99 redirect < 10ms (CDN or cache)
- High availability (99.99%)

**Estimation:**
- 1 URL record ≈ 500 bytes
- 100M URLs/day × 365 × 5 years × 500B = ~91 TB total
- Read bandwidth: 116,000 QPS × 500B ≈ 58 MB/s egress

**ID Generation Strategies (the core decision):**
1. MD5/SHA256 of long URL, take first 7 chars → collision risk, must handle
2. Auto-increment ID → encode to base62 → simple, but exposes sequence (enumerable)
3. Pre-generated random keys in a key-generation service (KGS) → safest, no collisions

**Preferred approach: KGS with pre-generated keys.** A dedicated service generates random 7-char keys, stores unused keys in a "not used" table, marks them used on assignment. Two tables: `key_db_unused`, `key_db_used`. KGS keeps a pool of keys in memory to serve without hitting DB on every request.

```
ASCII DIAGRAM — URL Shortener

 Client ──► CDN (edge cache, 301 redirects) ─────────────────────┐
   │                                                              │
   │ (cache miss)                                                 │
   ▼                                                              ▼
 API Gateway / Load Balancer                              [CDN returns cached redirect]
   │
   ├──► Shortener Service (stateless, N instances)
   │         │
   │         ├── Redis (shortCode → longURL, TTL 24h)
   │         │         │ (cache miss)
   │         │         ▼
   │         └── PostgreSQL (shortCode PK, longURL, userId, createdAt, expiresAt)
   │
   └──► Key Generation Service (KGS)
             │
             └── MySQL: key_unused, key_used tables
```

**Key Decisions:**
- 301 (permanent) vs 302 (temporary) redirect: 301 is cached by browser → reduces load; 302 forces client to always hit your server → better for analytics
- Store short→long; not long→short (lookup is always by short code)
- Partition PostgreSQL by first char of shortCode (26-62 shards)
- Redis TTL aligned with expected access patterns; eviction policy: allkeys-lru

**The trade-off being tested:** 301 caches at the CDN/browser level but breaks click analytics. The right answer is: "Use 302 if analytics matter; 301 if cost/latency matter. Make it configurable per customer."

---

### Example 2 — Rate Limiter

**Key trade-off the interviewer is testing:** Distributed state synchronization vs accuracy. They want to see algorithm knowledge (token bucket vs sliding window) and where to place the limiter.

**Functional Requirements:**
- Limit requests per user/IP/API key within a time window
- Return 429 Too Many Requests with Retry-After header
- Support per-endpoint and global limits
- Configurable rules without redeploy

**Non-Functional:**
- Sub-millisecond overhead on every request (must be in the hot path)
- Rules must propagate within seconds
- Accuracy: allow a small burst, but not 2× the limit

**Algorithms:**

| Algorithm | Memory | Burst Handling | Accuracy | Best For |
|---|---|---|---|---|
| Fixed Window Counter | Low | Allows 2× at boundary | Low | Simple, coarse limits |
| Sliding Window Log | High (stores timestamps) | Precise | High | Low-traffic, premium |
| Sliding Window Counter | Medium | Good | Medium-High | Most production systems |
| Token Bucket | Low | Controlled burst allowed | High | API gateways (AWS, Stripe) |
| Leaky Bucket | Low | No burst, smoothed output | High | Metered billing, egress |

**Chosen approach: Token Bucket in Redis with Lua script (atomic)**

```lua
-- Lua script executed atomically in Redis
-- KEYS[1] = rate_limit:{userId}:{endpoint}
-- ARGV[1] = tokens_to_consume, ARGV[2] = max_tokens, ARGV[3] = refill_rate/sec, ARGV[4] = now_ms

local key = KEYS[1]
local tokens = tonumber(redis.call('GET', key) or ARGV[2])
local last_refill = tonumber(redis.call('GET', key..':ts') or ARGV[4])
local now = tonumber(ARGV[4])
local elapsed = (now - last_refill) / 1000
local refill = elapsed * tonumber(ARGV[3])
tokens = math.min(tonumber(ARGV[2]), tokens + refill)
if tokens >= tonumber(ARGV[1]) then
    redis.call('SET', key, tokens - tonumber(ARGV[1]))
    redis.call('SET', key..':ts', now)
    return 1  -- allowed
else
    return 0  -- rejected
end
-- EXPECTED OUTPUT: 1 (allowed) or 0 (rejected)
```

```
ASCII DIAGRAM — Rate Limiter

  Request ──► API Gateway
                 │
                 ▼
          Rate Limiter Middleware
                 │
                 ├──► Redis Cluster (token bucket state per user+endpoint)
                 │         │
                 │    [Lua atomic script — GET/update/SET in one round-trip]
                 │
                 ├── ALLOWED ──► Route to Service
                 └── REJECTED ─► 429 + Retry-After header

  Config Service ──► Rules DB (MySQL) ──► Redis (rules cached, TTL 30s)
```

**Where to place the limiter:**
1. API Gateway level (Nginx, Kong, AWS API GW) — easiest, but per-service rules are harder
2. Middleware in each service — more granular, but duplicated logic
3. Sidecar proxy (Envoy, Istio) — best for microservices, no code changes

**The trade-off being tested:** Distributed rate limiting is only as accurate as your Redis sync latency. In a 3-datacenter setup, each DC running its own Redis means each region allows the full quota → user can get 3× quota globally. Solutions: (a) Route user to a "home" region for rate limit checks, (b) Use Redis Cluster with cross-region replication (adds latency), (c) Accept slight over-limit and use eventual consistency (most real systems do this).

---

### Example 3 — Notification System

**Key trade-off the interviewer is testing:** Fan-out on write vs fan-out on read for feed delivery, and reliability vs latency for push delivery.

**Functional Requirements:**
- Send push (FCM/APNs), email (SendGrid/SES), and SMS (Twilio) notifications
- Notification types: transactional (OTP, order confirmation), marketing (campaigns), in-app
- User can opt out per channel per notification type
- Retry on failure; no duplicate sends

**Non-Functional:**
- Transactional: deliver within 1 second, never lose
- Marketing: best-effort, lower priority, can be batched
- 10M users; peak 1M notifications/min during a flash sale

**Estimation:**
- 1M notif/min = 16,666 QPS
- Message size ≈ 1KB → 16.6 MB/s ingress to queue

```
ASCII DIAGRAM — Notification System

  Trigger Source (Order Service, Auth Service, Marketing Campaign)
         │
         ▼
  Notification Service (REST API)
         │
         ▼
  [Kafka Topic: notifications.raw]
         │
         ├──► Priority Router (reads user prefs from Redis, splits by priority)
         │         │
         │    ┌────┴────┐
         │    ▼         ▼
         │  [Kafka: notifications.transactional]  [Kafka: notifications.marketing]
         │
         ├──► Push Worker ──► FCM / APNs
         ├──► Email Worker ──► SendGrid / SES
         └──► SMS Worker   ──► Twilio
                    │
                    ▼
            [Kafka: notifications.dlq]  (failed after 3 retries)
                    │
                    ▼
            Dead Letter Processor (alert + manual review)

  User Preference DB (MySQL) ──► Redis (preference cache, TTL 5min)
  Notification Log DB (Cassandra): notifId, userId, channel, status, sentAt
```

**Key Decisions:**
- Idempotency: each notification gets a UUID; workers check Cassandra before sending; FCM/APNs are called with that UUID as the message ID
- Retry strategy: exponential backoff with jitter; max 3 retries; then DLQ
- Fan-out for campaigns: pre-segment audience into batches of 10K; enqueue batch jobs; workers fetch user IDs from segment and send. Never push 10M messages to Kafka at once.
- Opt-out: check preference in Redis on the hot path; async sync from MySQL

**The trade-off being tested:** Transactional notifications (OTP) need at-least-once with deduplication at the recipient gateway. Marketing notifications need at-most-once (you don't want to spam users). These are opposite contracts — the system must handle both, routed by notification type.

---

### Example 4 — Chat System

**Key trade-off the interviewer is testing:** Message ordering, real-time delivery (WebSocket management), and storage model for history retrieval.

**Functional Requirements:**
- 1:1 and group chat (up to 500 members)
- Real-time delivery; offline message queuing
- Message history with cursor-based pagination
- Read receipts, typing indicators
- Media attachments

**Non-Functional:**
- 50M DAU, each sends 40 messages/day
- Write QPS: ~23,000; Read QPS: ~460,000 (chat is read-heavy)
- Message delivery latency: < 100ms for online users
- Retention: last 2 years of messages

**Estimation:**
- 50M users × 40 msgs × 100B = 200 GB/day
- 2-year retention = ~146 TB

**The message storage problem:** You cannot use a single relational table for messages at this scale. The access pattern is: "give me the last N messages for conversation X, paginated by cursor." This is a time-series-like pattern.

**Storage: Cassandra**
- Partition key: `conversation_id`
- Clustering key: `message_id` (snowflake timestamp-based, ordered)
- This gives O(1) write and O(1) range read per conversation
- Hot partitions (very active group chats) are mitigated by partition pruning

```
ASCII DIAGRAM — Chat System

  Client A ──► WebSocket Server A ─────────────────────────────────────────┐
                    │                                                       │
                    ▼                                                       │
              [Kafka: chat.messages]                              WebSocket Server B ──► Client B
                    │                                                       ▲
                    ├──► Message Persistence Worker ──► Cassandra           │
                    │                                                       │
                    └──► Delivery Service                                   │
                              │                                             │
                              ├── Client B online? ──► Push via WS Server B ┘
                              └── Client B offline? ──► Push Notification Queue
                                                               │
                                                               ▼
                                                        FCM / APNs

  Presence Service ──► Redis (userId → wsServerId, TTL 30s, heartbeat refresh)
  Chat Service (REST) ──► Cassandra (message history)
  Media upload ──► S3 (pre-signed URL, client uploads directly)
```

**WebSocket Connection Management:**
- WebSocket servers are stateful (connections are pinned to one server)
- Use a Presence Service backed by Redis: `SET user:{id}:server ws-server-3 EX 30`
- When server A wants to send to user B: look up which server holds B's connection → publish message to that server via Redis pub/sub or Kafka partition keyed by wsServerId

**Message ID generation:** Use Snowflake IDs (Twitter) — 64-bit: 41-bit timestamp ms + 10-bit machine ID + 12-bit sequence. Monotonically increasing within a machine, globally unique, sortable by time.

**Group chat fan-out:**
- For groups ≤ 500: fan-out on write (write to each member's inbox at send time)
- For very large groups: fan-out on read (store one copy; each client pulls on open)

**The trade-off being tested:** Fan-out on write gives fast reads but expensive writes for large groups. Fan-out on read is cheap on writes but increases read latency. The interviewer wants you to state the threshold and justify it (WhatsApp uses fan-out on write for groups ≤ 256; Twitter uses fan-out on read for accounts with >1M followers).

**Read receipts + Typing indicators:**
- These are ephemeral and high-frequency — use WebSocket with Redis pub/sub
- Do NOT write typing indicators to Cassandra — that's a trap

---

### Example 5 — Payment / E-Commerce Checkout

**Key trade-off the interviewer is testing:** Idempotency, distributed transactions, and the consistency guarantees required for money movement. This is the most nuanced of all five.

**Functional Requirements:**
- User initiates checkout → reserve inventory → charge payment → confirm order
- Idempotent: retrying a checkout does not double-charge
- Refund flow
- Order history

**Non-Functional:**
- Consistency > availability for payment state
- Durability: zero write loss
- Latency: checkout < 3 seconds (payment gateway adds 1-2s)
- Compliance: PCI-DSS (no card numbers in your system)

**The Core Problem: Distributed Transactions**

You have three services: Inventory Service, Payment Service, Order Service. Each has its own DB. A traditional 2-phase commit (2PC) would lock all three during the transaction — catastrophic for availability. The solution is the Saga pattern.

**Saga Pattern — Choreography vs Orchestration:**

| | Choreography | Orchestration |
|---|---|---|
| How | Each service emits events; others react | Central orchestrator tells each service what to do |
| Coupling | Loose (event-driven) | Tighter (orchestrator knows all steps) |
| Debugging | Hard (trace across N services) | Easier (single orchestrator has full state) |
| Failure handling | Each service publishes compensating event | Orchestrator issues compensating commands |
| Best for | Simple flows (2-3 steps) | Complex flows (checkout, loan approval) |

**Use Orchestration for checkout** — the saga orchestrator holds the state machine.

**Idempotency Key Pattern:**

Every checkout request includes a client-generated `Idempotency-Key` (UUID). The checkout service stores:
```
idempotency_keys (key VARCHAR PK, request_hash, response JSON, status, created_at)
```
On receipt: check if key exists. If yes and request_hash matches → return stored response. If request_hash differs → return 422 (different request, same key). If not exists → process and store result atomically.

```
ASCII DIAGRAM — Payment Checkout

  Client ──► API Gateway ──► Checkout Orchestrator
                                    │
                          [Idempotency Check → idempotency_keys DB]
                                    │
                    ┌───────────────┼───────────────────┐
                    ▼               ▼                   ▼
              Inventory          Payment            Order
              Service            Service            Service
              (reserve)          (charge via        (create order
                │                 Stripe/           record in
                │                 Adyen)            CONFIRMED state)
                │                   │                   │
               MySQL              MySQL               PostgreSQL
          (inventory rows,    (payment_intents,    (orders, order_items)
           optimistic lock)    idempotency_keys)

  Compensating Transactions (Saga rollback):
    Payment fails → Inventory Service: release reservation
    Order creation fails → Payment Service: issue refund (Stripe refund API)

  Outbox Pattern: each service writes event to local `outbox` table in same DB transaction
  → Outbox Relay (Debezium CDC) → Kafka → downstream consumers
```

**Optimistic Locking for Inventory:**
```sql
-- Read inventory
SELECT quantity, version FROM inventory WHERE product_id = ? AND warehouse_id = ?
-- Reserve (fails if another transaction modified it first)
UPDATE inventory
   SET quantity = quantity - ?,
       version  = version + 1
 WHERE product_id = ? AND warehouse_id = ? AND version = ? AND quantity >= ?
-- If rowsAffected == 0: retry or return 409 Conflict
-- EXPECTED OUTPUT: rowsAffected = 1 (success) or 0 (conflict → retry)
```

**Outbox Pattern (guaranteed event delivery):**
The critical insight: writing to the queue and writing to the DB are two separate I/O operations. If the service crashes between them, you lose the event. Solution: write the event to an `outbox` table in the same ACID transaction as the business data. A separate relay (Debezium/CDC) reads the outbox and publishes to Kafka. Atomicity is guaranteed by the DB transaction; exactly-once to Kafka is handled by the relay.

**The trade-offs being tested:**
1. Why not 2PC? → Availability. 2PC holds locks across services; any participant timing out blocks the entire transaction.
2. Saga vs 2PC? → Sagas are eventually consistent but available. You accept that a failed checkout requires compensating actions (refund), not rollback.
3. Idempotency at every layer? → Yes. The checkout service is idempotent (idempotency key). The payment service call to Stripe uses the same key as Stripe's idempotency key. Inventory reservation uses optimistic locking.
4. What if the outbox relay is down? → Events queue in the outbox table. No data loss. The relay catches up when it recovers.

---

## 3. ESTIMATION CHEAT SHEET

Numbers every candidate must know cold. Being off by 1 order of magnitude in an estimation is a yellow flag.

### Time

| Operation | Approximate Latency |
|---|---|
| L1 cache hit | 0.5 ns |
| L2 cache hit | 7 ns |
| L3 cache hit | 20 ns |
| RAM access | 100 ns |
| SSD random read | 16,000 ns (16 µs) |
| HDD seek | 10,000,000 ns (10 ms) |
| Network: same datacenter | 500,000 ns (0.5 ms) |
| Network: cross-region (US-EU) | ~150 ms |
| Redis GET | ~0.5 ms |
| PostgreSQL indexed read (local) | 1–5 ms |
| DNS lookup | 20–120 ms |
| TCP handshake | 1 RTT |
| TLS handshake | 2 RTT |

### Data Sizes

| Item | Size |
|---|---|
| ASCII char | 1 byte |
| UTF-8 char (English) | 1 byte |
| UUID | 16 bytes |
| IPv4 address | 4 bytes |
| Tweet / short text | ~280 bytes |
| Average web page | ~2 MB |
| JPEG photo (phone) | 3–5 MB |
| 4K video, 1 hour | ~45 GB |
| MP3, 1 minute | ~1 MB |

### Scale Conversions

| | Value |
|---|---|
| 1 million requests/day | ~12 QPS |
| 1 billion requests/day | ~11,600 QPS |
| 1 MB/s | 86 GB/day |
| 1 GB/s | 86 TB/day |
| 1 KB/record × 1M records | 1 GB |
| 1 KB/record × 1B records | 1 TB |

### Availability / SLA

| SLA | Downtime per year | Downtime per month |
|---|---|---|
| 99% | 87.6 hours | 7.3 hours |
| 99.9% | 8.7 hours | 43.8 minutes |
| 99.99% | 52.6 minutes | 4.4 minutes |
| 99.999% | 5.26 minutes | 26.3 seconds |

### Throughput Benchmarks (rough, single machine)

| System | Throughput |
|---|---|
| Nginx (static files) | ~100,000 RPS |
| PostgreSQL (simple indexed reads) | ~10,000 QPS |
| PostgreSQL (complex joins) | ~1,000 QPS |
| Redis (GET/SET) | ~100,000 OPS |
| Kafka (single broker, single partition) | ~1M messages/sec (100-byte msgs) |
| MySQL InnoDB writes | ~5,000–10,000 TPS |

---

## 4. GOTCHAS & TRAPS

**"Just use a database for everything."**
The trap: candidates use PostgreSQL for session state, time-series metrics, and message queues. The right move: match the storage engine to the access pattern. State the trade-off explicitly when you choose a general-purpose DB.

**"Use microservices from the start."**
The trap: over-engineering a greenfield system. The right move: "I'd start with a modular monolith and extract services when we hit a scaling or team-ownership boundary. Premature decomposition creates distributed monolith hell."

**"Cache everything."**
Cache invalidation is one of the two hardest problems in CS. Always answer: what is the invalidation strategy? What is the TTL? What happens on cache miss under load (thundering herd)? Use probabilistic early expiration or mutex on cache miss for hot keys.

**"The interviewer asks about a system you've never designed."**
The framework still applies. Say "I haven't designed this specific system, but let me apply the standard framework." Interviewers are testing your process, not your memorized solutions.

**"Mentioning Kafka without justifying it."**
Every Kafka mention must answer: why async? What is the consumer group? How do you handle consumer lag? What is the retention policy? Otherwise it sounds like resume-driven development.

**"Strong consistency is always better."**
False. Strong consistency = higher latency + lower availability (CAP theorem). For a social feed, eventual consistency is fine and far cheaper. Reserve strong consistency for financial and inventory data.

**"UUID as primary key in PostgreSQL."**
UUID v4 as a PK causes B-tree index fragmentation because inserts are random. Use UUID v7 (time-ordered) or a BIGSERIAL (auto-increment) as the PK, with UUID as a separate indexed column for external exposure.

**"Horizontal scaling solves all problems."**
Session state, distributed locks, and transactions do not horizontally scale trivially. Always ask: what is stateful here? Handle stateful components separately.

---

## 5. RED FLAGS

**Red flag:** Drawing the architecture diagram before asking clarifying questions.
**Stronger version:** Spend 2-3 minutes on requirements. Say "Before I draw anything, let me make sure I understand the constraints."

**Red flag:** "I'd use a relational database" with no justification.
**Stronger version:** "I'll use PostgreSQL here because [relationships/ACID/known schema]. I'd reconsider if write volume exceeded X QPS or if the schema needed to be highly flexible."

**Red flag:** Designing a system that has no failure modes.
**Stronger version:** Proactively discuss: "What happens if Redis goes down? The cache-aside pattern means we fall back to Postgres — latency increases but we don't go down. We'd alert on elevated DB latency."

**Red flag:** Not knowing how Kafka achieves ordering.
**Stronger version:** "Kafka guarantees ordering within a partition. For ordered processing of all events for a given user, I partition by userId. Cross-partition ordering is not guaranteed."

**Red flag:** Proposing a distributed transaction (2PC) for a microservices checkout.
**Stronger version:** "2PC across services is dangerous because it holds locks and the coordinator is a SPOF. I'd use the Saga pattern with the Outbox pattern for reliable event delivery."

**Red flag:** Saying "we can always add a cache later" without specifying invalidation strategy.
**Stronger version:** Define the cache-aside pattern, TTL, and invalidation trigger upfront. Caching is an architectural decision, not a performance band-aid.

**Red flag:** No mention of monitoring, alerting, or observability.
**Stronger version:** "I'd instrument with Micrometer → Prometheus, add distributed tracing with OpenTelemetry, and set alerts on p99 latency and error rate. The SLO is X% of requests under Y ms."

---

## 6. RAPID-FIRE

Q: What does CAP theorem say?
A: A distributed system can guarantee at most two of: Consistency, Availability, Partition tolerance. Since partitions are inevitable in distributed systems, you choose CP or AP.

Q: When do you choose NoSQL over SQL?
A: When you need horizontal write scale, flexible schema, or a specific access pattern (key-value, wide-column, document, graph) that maps poorly to relational tables.

Q: What is consistent hashing?
A: A hashing scheme where adding or removing a node remaps only K/N keys (K = total keys, N = nodes) instead of all keys. Used in distributed caches and DHTs.

Q: How does a CDN help a system design?
A: Caches static assets and cacheable responses at edge nodes geographically close to users. Reduces origin server load and latency.

Q: What is the thundering herd problem?
A: When a cached key expires and many concurrent requests simultaneously miss and all hit the DB. Fix: mutex lock on cache miss + probabilistic early expiration.

Q: What is the Outbox pattern?
A: Write events to a local `outbox` table in the same DB transaction as business data, then relay them to a message queue asynchronously. Guarantees no event is lost even if the service crashes.

Q: What is a Saga?
A: A sequence of local transactions where each step publishes an event or command, and each step has a compensating transaction for rollback. Replaces 2PC in distributed systems.

Q: What is idempotency in APIs?
A: An operation is idempotent if calling it multiple times produces the same result as calling it once. GET, PUT, DELETE are idempotent. POST is not by default — make it so with idempotency keys.

Q: What is the difference between sharding and replication?
A: Sharding splits data horizontally across nodes (each node has a subset of data). Replication copies all data to multiple nodes (each node has the full dataset).

Q: What does a load balancer do at Layer 4 vs Layer 7?
A: Layer 4 routes based on TCP/UDP (IP + port). Layer 7 routes based on HTTP content (path, header, cookie). L7 enables smarter routing (canary deploys, path-based routing) but has higher overhead.

Q: How do you prevent a hot partition in Cassandra?
A: Choose a high-cardinality partition key, or add a shard suffix (e.g., `userId % 10`) to distribute writes across multiple partitions.

Q: What is write-through caching?
A: Write to cache and database simultaneously. Consistent but doubles write latency. Good for systems where cache hit rate on new data is high.

Q: What is a circuit breaker?
A: A pattern (Resilience4j) that stops calling a failing downstream service after N failures, returns a fallback, and retries after a timeout. Prevents cascade failures.

Q: What is the difference between a message queue and an event stream?
A: A message queue (RabbitMQ, SQS) delivers each message to one consumer and deletes it after consumption. An event stream (Kafka) persists events in a log; multiple consumer groups can independently replay from any offset.

Q: What is a read replica good for?
A: Scaling read throughput without scaling write throughput. Works only if reads can tolerate replication lag (eventual consistency).
