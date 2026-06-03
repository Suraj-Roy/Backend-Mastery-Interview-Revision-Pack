# Module 19 — Redis
## Pillar 4: Distributed Systems | Java 21 · Spring Boot 3.x · Redis 7.x

---

## 1. CORE REFRESHER

Redis is a single-threaded, in-memory data structure store that operates at sub-millisecond latency. "Single-threaded" means the command execution loop is single-threaded; I/O and background tasks use additional threads since Redis 6.

### Data Types — Know When to Use Each

| Type | Internal Encoding (small/large) | Sweet Spot |
|---|---|---|
| String | embstr / raw | Counters, cached JSON blobs, simple flags |
| Hash | listpack / hashtable | Object fields, avoids key explosion (use instead of 100 string keys) |
| List | listpack / quicklist | Message queues (RPUSH/BLPOP), activity feeds |
| Set | listpack / hashtable | Unique tags, social graph intersections (SINTER) |
| Sorted Set | listpack / skiplist+hashtable | Leaderboards, windowed rate limiting, scheduled jobs |
| Bitmap | string (bit-level) | Daily active users, feature flags per user ID |
| HyperLogLog | string | Approximate cardinality (±0.81%), ~12 KB regardless of set size |
| Stream | Stream (radix tree) | Event log, consumer groups, at-least-once delivery |

**Key rule:** Choose the type whose native operations match your access pattern. Storing a JSON blob as a String is fine for reads; use Hash when you need field-level updates to avoid read-modify-write cycles.

### Caching Patterns

**Cache-Aside (Lazy Loading)**
- App reads cache → miss → reads DB → writes to cache → returns.
- Pros: only hot data lives in cache; failure of Redis degrades gracefully.
- Cons: first read always slow (cold start); risk of stale data between DB write and TTL expiry.
- Default choice for read-heavy workloads.

**Write-Through**
- App writes to cache and DB synchronously on every write.
- Pros: cache always has fresh data; no cold-start penalty on next read.
- Cons: wasted writes for data that is never read; increases write latency.

**Write-Behind (Write-Back)**
- App writes to cache; cache asynchronously flushes to DB (via queue/listener).
- Pros: extremely low write latency.
- Cons: data loss if Redis crashes before flush; complex consistency story.

**Refresh-Ahead**
- Background thread proactively refreshes keys before they expire.
- Reduces cache miss spikes but requires predicting access patterns.

### Cache Invalidation and TTL

TTL is the primary weapon. Set it as short as the business can tolerate. Explicit invalidation (DEL / UNLINK) is used when a DB write is authoritative. UNLINK is the async, non-blocking version of DEL — critical for large keys.

Key naming convention: `service:entity:id` → `user:profile:42`. Enables namespace scanning and atomic group invalidation.

### The Three Cache Failure Modes

**Cache Stampede (Thundering Herd)**
- Trigger: popular key expires; thousands of requests hit DB simultaneously.
- Fix 1: probabilistic early expiry — before TTL hits zero, a fraction of requests recompute the value; others serve stale.
- Fix 2: mutex/distributed lock (SETNX with expiry) — only one caller rebuilds; rest wait or serve stale.
- Fix 3: background refresh (Refresh-Ahead) so the key never fully expires under load.

**Cache Avalanche**
- Trigger: a large batch of keys expire at the same moment (e.g., after a cache flush or deployment), flooding DB.
- Fix: add random jitter to TTL values (`baseTTL + random(0..30s)`). Stagger your population.

**Cache Penetration**
- Trigger: attacker or bug queries keys that will never exist in DB (e.g., negative IDs). Every request bypasses cache and hits DB.
- Fix 1: cache negative results with a short TTL (`null` → cache `""` for 30 s).
- Fix 2: Bloom Filter at the edge — Redis supports Bloom Filter via RedisBloom module (now part of Redis Stack). Query the filter first; if "definitely not present", return 404 without DB hit.

### Distributed Locks

**SETNX pattern (single-node)**
```
SET lock:resource clientId NX PX 30000
```
`NX` = only set if not exists. `PX 30000` = expire in 30 000 ms. The expiry prevents deadlock if the client crashes. Client must check that the lock value matches its own ID before releasing (GET + DEL must be atomic — use a Lua script).

**Redlock (multi-node)**
- Algorithm by Salvatore Sanfilippo for N (typically 5) independent Redis masters.
- Client tries to acquire the lock on all N nodes within `validity time`. If it acquires `floor(N/2)+1` nodes, the lock is valid.
- **Controversy (Martin Kleppmann):** Redlock is not safe under certain conditions — clock drift, GC pauses, or network partitions can cause two clients to hold the lock simultaneously. His recommendation: use a fencing token (a monotonically increasing number from a sequencer) alongside the lock, so the storage layer can reject stale writes.
- Antirez's rebuttal: the attack requires very unlikely timing; for most practical systems Redlock is sufficient.
- **Interview answer:** Acknowledge both sides. For truly safety-critical locking, use ZooKeeper or etcd which give stronger guarantees via consensus protocols.

### Pub/Sub vs Streams

**Pub/Sub**
- Fire-and-forget. No persistence. If a subscriber is offline, it misses the message. At-most-once.
- Use for: live notifications, chat, where missing a message is acceptable.

**Streams (Redis 5.0+)**
- Persistent, append-only log. Consumer groups with explicit acknowledgement (XACK). Pending Entry List (PEL) tracks unacknowledged messages. At-least-once.
- Use for: event sourcing, task queues, anywhere you need replay or guaranteed delivery.
- `XADD mystream * field value` appends an entry with auto-generated ID (`<ms>-<seq>`).

### Rate Limiting via Redis

**Fixed Window:** INCR + EXPIRE. Allows burst at window boundary.

**Sliding Window (Sorted Set):**
```
ZADD key <timestamp> <requestId>
ZREMRANGEBYSCORE key 0 <now - windowMs>
count = ZCARD key
```
Accurate but O(log N) per request.

**Token Bucket / Leaky Bucket:** Implemented via Lua script that atomically reads current tokens, adds elapsed token generation, caps at bucket max, and decrements. Lua is the idiomatic way to make multi-command sequences atomic without MULTI/EXEC overhead.

### Persistence

**RDB (Snapshotting)**
- Point-in-time snapshots at configurable intervals (`save 900 1` = after 900 s if 1 key changed).
- Compact files, fast restarts. Risk: data loss between snapshots (minutes of writes).

**AOF (Append-Only File)**
- Logs every write command. `appendfsync always` → fsync on every command (safest, slowest). `appendfsync everysec` → fsync every second (default, at most 1 s of data loss). `appendfsync no` → OS decides.
- Larger files; AOF rewrite (`BGREWRITEAOF`) compacts the log.

**AOF + RDB Hybrid (default in Redis 7):** RDB snapshot embedded at the start of the AOF file. Fast restart + minimal data loss.

**Eviction Policies (when maxmemory is reached):**
- `noeviction` — return error (default, dangerous for caches).
- `allkeys-lru` — evict least-recently used among all keys. **Best for general cache.**
- `volatile-lru` — LRU but only among keys with TTL.
- `allkeys-lfu` — evict least-frequently used (Redis 4+, better than LRU for skewed access).
- `volatile-ttl` — evict key with shortest TTL first.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**"How do you keep cache and DB consistent?"**
"In most systems I default to cache-aside with a carefully chosen TTL — it's simple and degrades gracefully if Redis is unavailable. On a write I delete the cache key rather than updating it, to avoid a race between concurrent writers. If I need stronger consistency — say, user balance — I use a write-through pattern inside a transaction boundary, or I lean on an event-driven approach where a DB change event triggers cache invalidation. The honest answer is that perfect consistency between cache and DB is only achievable at the cost of write latency, so the right answer depends on the business tolerance for stale data."

**"What is the thundering herd problem and how do you fix it?"**
"When a hot cached key expires, every concurrent request gets a miss and fires a DB query at the same instant. I handle this with a mutex: the first thread to detect the miss acquires a short-lived Redis lock using SET NX with an expiry, rebuilds the value, and releases the lock. Other threads either spin briefly or serve the slightly stale value that was there before expiry — the latter being safer under high load."

**"When would you use a Redis Stream over Pub/Sub?"**
"Pub/Sub is fire-and-forget — if my consumer is down it misses messages. I use Streams when I need at-least-once delivery, replay capability, or multiple independent consumer groups each maintaining their own position in the log. Streams are essentially Kafka-lite inside Redis — you pay for them in memory rather than disk."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What makes Redis fast?**
Data lives entirely in memory; no disk I/O on the hot path. The event loop is single-threaded so there are no lock contention costs between command executions. Data structures are carefully implemented (e.g., listpack for small collections avoids pointer overhead). Network: multiplexed I/O with epoll.

**[Junior] Q2: What is TTL and why is it important in caching?**
TTL (Time To Live) is the number of seconds after which Redis automatically expires and deletes a key. It is the primary mechanism to prevent stale data and to bound memory usage. Without TTL, a cache is a memory leak. Setting TTL too long risks serving outdated data; too short causes excessive DB load.

**[Junior] Q3: What is the difference between DEL and UNLINK?**
DEL is synchronous — the key's memory is freed immediately in the event loop, which can block the loop for large keys (e.g., a Hash with millions of fields). UNLINK is asynchronous — it unlinks the key from the keyspace immediately (so subsequent lookups see it as gone) but schedules the actual memory reclamation in a background thread. Use UNLINK for large keys to avoid latency spikes.

**[Junior] Q4: What eviction policy would you choose for a pure cache?**
`allkeys-lfu` for workloads with highly skewed access (some keys are very hot); `allkeys-lru` is the traditional choice and safe default. Avoid `noeviction` for caches — it causes Redis to return errors when memory is exhausted rather than dropping cold data.

**[Junior] Q5: What is SETNX used for?**
SETNX (Set if Not eXists) is the primitive for distributed locking. If the key doesn't exist, it is set and the command returns 1 (lock acquired). If it does exist, it returns 0 (lock held by another process). Modern usage combines it with `SET key value NX PX milliseconds` to set expiry atomically, avoiding the classic SETNX + EXPIRE race condition.

**[Mid] Q6: Describe the cache-aside pattern and its failure modes.**
Application checks cache on read. On miss, reads DB and populates cache. On write, either updates cache or (preferred) invalidates the key and lets the next read repopulate. Failure modes: (1) stale reads if DB is updated without invalidating cache; (2) thundering herd on key expiry; (3) cache penetration if non-existent keys are queried; (4) cold start on deployment if cache is empty.

**[Mid] Q7: How does write-through differ from write-behind in terms of consistency and risk?**
Write-through: both cache and DB are written synchronously on every mutation. Cache is always consistent; higher write latency; wastes writes for data rarely read. Write-behind: write to cache only, flush to DB asynchronously. Lowest write latency; risk of data loss if Redis crashes before flush; DB may be temporarily stale. Write-behind is suitable when write throughput matters more than durability (e.g., aggregating click counts).

**[Mid] Q8: How do you prevent cache penetration?**
Two main techniques: (1) Cache negative results — when a DB lookup returns nothing, write a sentinel value (empty string, `"NULL"`) to the cache with a short TTL (30–60 s). Subsequent requests for the same non-existent key hit cache instead of DB. (2) Bloom Filter — store a probabilistic set of all valid keys. Before any DB query, check the filter; a definite "no" means skip the DB entirely. False positives are possible (key appears valid but isn't) but false negatives are impossible. RedisBloom (Redis Stack) provides `BF.ADD` / `BF.EXISTS`.

**[Mid] Q9: Explain RDB vs AOF persistence and when you would choose each.**
RDB: periodic binary snapshots. Fast restart, compact file, risk of data loss up to the snapshot interval. Good for backups and when some data loss is acceptable. AOF: logs every write command. `everysec` mode risks at most 1 second of data loss. Larger files, slower startup than RDB. Good for minimal data loss requirements. Hybrid mode (default since Redis 7): RDB embedded in AOF — combines fast startup with near-continuous durability. In production, always enable both or use hybrid.

**[Mid] Q10: What is a Redis Pipeline and when should you use it?**
Pipelining batches multiple commands into one network round-trip without waiting for individual responses. Useful when you have many independent commands (e.g., setting 100 keys on startup). Responses come back in order. Differs from MULTI/EXEC (transaction) — pipeline has no atomicity guarantee. In Spring Data Redis: `redisTemplate.executePipelined(...)`.

**[Mid] Q11: How does a Redis consumer group work in Streams?**
A consumer group is a named pointer into a Stream that tracks the last-delivered message ID per group. Multiple consumers in a group each pull different messages (competing consumers model). After processing, a consumer calls `XACK streamKey groupName messageId` to remove the message from the Pending Entry List. Unacknowledged messages can be reclaimed with `XCLAIM` after a timeout — enabling at-least-once delivery. Multiple groups on the same stream each independently consume all messages (fan-out).

**[Senior] Q12: Describe the Redlock algorithm and its controversy.**
Redlock acquires a lock with a unique value on `floor(N/2)+1` of N independent Redis masters within a validity window (total elapsed time must be less than lock expiry minus clock drift buffer). It provides mutual exclusion even if minority nodes fail. The controversy (Kleppmann 2016): under GC pauses or clock drift, a client can hold a lock past its expiry while believing it still valid, allowing two clients to hold the lock simultaneously. His solution is a fencing token — a monotonically increasing number returned with the lock — that the resource server checks to reject stale writes. Antirez countered that the attack requires unusual timing, and that for most real systems Redlock is sufficient. Interview stance: for correctness-critical distributed locks, prefer etcd or ZooKeeper (Raft/ZAB consensus). For best-effort coordination (e.g., deduplication), Redlock is pragmatic.

**[Senior] Q13: How would you implement a sliding window rate limiter in Redis?**
Use a Sorted Set per user/IP. Score = request timestamp in milliseconds. On each request: (1) ZADD the new request; (2) ZREMRANGEBYSCORE to remove entries older than `now - windowMs`; (3) ZCARD to get the current count; (4) compare against limit. Wrap steps 1–4 in a Lua script for atomicity. Alternatively, use the Redis Cell module (`CL.THROTTLE`) which implements GCRA (Generic Cell Rate Algorithm) natively. The Lua approach is O(log N + M) where M is the number of removed entries; for small windows and reasonable traffic this is negligible.

**[Senior] Q14: How would you design a cache warm-up strategy for a high-traffic service after a restart?**
Options: (1) Lazy warm-up — accept cold start latency; rely on cache-aside to repopulate naturally. Simple but exposes DB to full traffic initially. (2) Active warm-up — on startup, pre-populate the most accessed keys (determined from access logs or a separate analytics layer) before accepting traffic. (3) Read-through with a request queue — new instances register as "warming" in a load balancer health check and only receive a small traffic fraction until cache hit rate exceeds a threshold. (4) Redis persistence — use RDB snapshots so the cache survives restarts with populated data; risk is serving stale data if the snapshot is old. Best practice: combine persistence for baseline data and active warm-up for the top-N hottest keys.

**[Senior] Q15: What are the consistency risks in a write-invalidate vs write-update pattern?**
Write-invalidate (delete cache key on DB write): a small window exists where cache is empty between deletion and next read populating it (thundering herd). Lower risk of stale data compared to write-update. Preferred in most systems. Write-update (update cache key on DB write): race condition — two concurrent writers can leave the cache with an older value if the second write's cache update arrives before the first's, but the first's DB write commits last. This is the classic "lost update" in cache. Write-invalidate avoids this because after deletion the next read always fetches from DB. The only safe write-update pattern requires atomic compare-and-swap semantics, e.g., using a version number stored in the cache value.

**[Senior] Q16: How does Redis handle memory fragmentation?**
Redis allocates memory via jemalloc. Over time, as keys are deleted and new ones of different sizes are added, the allocator may hold pages with sparse utilization — this is fragmentation. `mem_fragmentation_ratio` in `INFO memory` above 1.5 is a concern. Redis 4+ added active defragmentation (`activedefrag yes`), which incrementally rewrites fragmented allocations during idle time. It runs in the event loop so it's CPU-bounded; configure `active-defrag-ignore-bytes` and `active-defrag-enabled` thresholds carefully to avoid impacting latency.

---

## 4. GOTCHAS & TRAPS

**Trap: "Redis is ACID-compliant."**
Wrong. Redis MULTI/EXEC provides atomicity (all commands run or none) and isolation, but not durability by default (AOF fsync is not per-transaction) and not full consistency in the ACID sense. It's better described as "transactional" in a limited sense. Also: if a command in a MULTI/EXEC block has a type error, the other commands still execute — there is no rollback.

**Trap: "SETNX then EXPIRE is safe for distributed locks."**
No. Between SETNX and EXPIRE, the process can crash, leaving the key with no expiry (permanent lock). Always use `SET key value NX PX milliseconds` which is atomic.

**Trap: "A Sorted Set leaderboard has O(1) reads."**
ZRANGE and ZRANK are O(log N). For large leaderboards, pagination is essential. Storing a full leaderboard update as a pipeline of ZADD commands is O(M log N) where M is the number of updates.

**Trap: "Pub/Sub is reliable for microservice events."**
Pub/Sub is at-most-once with no persistence. If a subscriber restarts, it misses all messages published during the outage. Use Streams or Kafka for reliable event delivery.

**Trap: "Redis is single-threaded so it never blocks."**
The command execution thread is single-threaded. A slow command (KEYS *, SORT on large set, LRANGE on 10M element list) blocks the entire server. Never use KEYS * in production — use SCAN with a COUNT hint instead. Same trap: DEL on a large key blocks; use UNLINK.

**Trap: "Setting a high maxmemory with noeviction is safe."**
With `noeviction`, when Redis hits maxmemory it returns COMMAND_ERROR for all write commands. Applications must handle this gracefully or face cascading failures. For caches, always set an eviction policy.

**Trap: "Lua scripts run transactionally so they're safe for any multi-step operation."**
Lua scripts are atomic in Redis (no other command runs during script execution). However, they can block the event loop if the script takes too long. Redis will kill a script exceeding `lua-time-limit` (default 5000 ms) — but only after it completes a read-only operation check, and it does so by returning an error for other clients, not killing the script mid-run.

---

## 5. COMPARISON TABLES

### Caching Patterns

| Pattern | Write Path | Read Path | Consistency | Complexity | Use When |
|---|---|---|---|---|---|
| Cache-Aside | App writes DB only | App checks cache, then DB on miss | Eventual (TTL-bound) | Low | Read-heavy, DB is source of truth |
| Write-Through | App writes cache + DB | App reads cache | Strong | Medium | Read-heavy + fresh data needed |
| Write-Behind | App writes cache only | App reads cache | Eventual (async flush) | High | Write-heavy, some loss tolerable |
| Refresh-Ahead | Background refresh | App reads cache | Near-real-time | High | Predictable hot keys |

### Persistence Modes

| Mode | Data Loss Risk | Restart Speed | File Size | Use Case |
|---|---|---|---|---|
| RDB only | Up to snapshot interval | Fastest | Small | Backups, acceptable loss |
| AOF (everysec) | Up to 1 second | Slow (replay) | Large | Minimal loss |
| AOF (always) | Near zero | Slowest | Largest | Financial data |
| Hybrid (RDB+AOF) | Up to 1 second | Fast | Medium | Production default |

### Pub/Sub vs Streams

| Feature | Pub/Sub | Streams |
|---|---|---|
| Persistence | None | Yes (in-memory, trimable) |
| Delivery | At-most-once | At-least-once (with ACK) |
| Consumer groups | No | Yes |
| Replay | No | Yes (seek by ID) |
| Message retention | None | Configurable (`MAXLEN`) |
| Use case | Live notifications | Event sourcing, task queues |

### Eviction Policies

| Policy | Evicts From | Algorithm | Best For |
|---|---|---|---|
| noeviction | — | None | Persistent stores (not caches) |
| allkeys-lru | All keys | LRU | General cache |
| volatile-lru | Keys with TTL | LRU | Mixed store+cache |
| allkeys-lfu | All keys | LFU | Skewed access patterns |
| volatile-ttl | Keys with TTL | Shortest TTL first | Expiry-driven workloads |

---

## 6. CODE & SNIPPETS

### Spring Boot 3 — Cache-Aside with RedisTemplate

```java
@Service
@RequiredArgsConstructor
public class UserCacheService {

    private final RedisTemplate<String, String> redisTemplate;
    private final UserRepository userRepository;
    private final ObjectMapper objectMapper;

    private static final Duration TTL = Duration.ofMinutes(10);

    public UserDto getUser(long userId) throws JsonProcessingException {
        String key = "user:profile:" + userId;

        String cached = redisTemplate.opsForValue().get(key);
        if (cached != null) {
            // EXPECTED OUTPUT (cache hit): returns UserDto deserialized from Redis
            return objectMapper.readValue(cached, UserDto.class);
        }

        // Cache miss — load from DB
        UserDto user = userRepository.findById(userId)
                .map(UserDto::from)
                .orElseThrow(() -> new NotFoundException(userId));

        // Populate cache; cache negative results with shorter TTL
        redisTemplate.opsForValue().set(key,
                objectMapper.writeValueAsString(user), TTL);

        return user;
        // EXPECTED OUTPUT (cache miss): DB hit, user written to Redis, UserDto returned
    }

    public void invalidateUser(long userId) {
        redisTemplate.unlink("user:profile:" + userId); // async delete
        // EXPECTED OUTPUT: key removed from Redis asynchronously; next read hits DB
    }
}
```

### Distributed Lock with Spring Data Redis

```java
@Component
@RequiredArgsConstructor
public class RedisLock {

    private final StringRedisTemplate redisTemplate;

    public boolean tryAcquire(String resource, String clientId, Duration expiry) {
        Boolean acquired = redisTemplate.opsForValue()
                .setIfAbsent("lock:" + resource, clientId, expiry);
        return Boolean.TRUE.equals(acquired);
        // EXPECTED OUTPUT: true if lock acquired, false if already held
    }

    // Release only if we own the lock (Lua for atomicity)
    private static final RedisScript<Long> RELEASE_SCRIPT = RedisScript.of("""
            if redis.call('get', KEYS[1]) == ARGV[1] then
                return redis.call('del', KEYS[1])
            else
                return 0
            end
            """, Long.class);

    public boolean release(String resource, String clientId) {
        Long result = redisTemplate.execute(RELEASE_SCRIPT,
                List.of("lock:" + resource), clientId);
        return Long.valueOf(1L).equals(result);
        // EXPECTED OUTPUT: 1 if released, 0 if not owner (lock expired or stolen)
    }
}
```

### Sliding Window Rate Limiter (Lua)

```java
@Component
@RequiredArgsConstructor
public class RateLimiter {

    private final StringRedisTemplate redisTemplate;

    // Atomic sliding window: removes old entries, adds new, checks count
    private static final RedisScript<Long> RATE_LIMIT_SCRIPT = RedisScript.of("""
            local key = KEYS[1]
            local now = tonumber(ARGV[1])
            local window = tonumber(ARGV[2])
            local limit = tonumber(ARGV[3])
            local reqId = ARGV[4]
            redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
            local count = redis.call('ZCARD', key)
            if count < limit then
                redis.call('ZADD', key, now, reqId)
                redis.call('EXPIRE', key, math.ceil(window / 1000))
                return 1
            end
            return 0
            """, Long.class);

    public boolean isAllowed(String userId, int limitPerMinute) {
        long now = System.currentTimeMillis();
        Long result = redisTemplate.execute(RATE_LIMIT_SCRIPT,
                List.of("rate:" + userId),
                String.valueOf(now),
                String.valueOf(60_000),
                String.valueOf(limitPerMinute),
                UUID.randomUUID().toString());
        return Long.valueOf(1L).equals(result);
        // EXPECTED OUTPUT: true = request allowed; false = rate limit exceeded
    }
}
```

### application.yml — Redis Config (Spring Boot 3)

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      password: ${REDIS_PASSWORD}
      lettuce:
        pool:
          max-active: 8      # max connections in pool
          max-idle: 8
          min-idle: 2
          max-wait: 100ms    # block time before ConnectionException
      timeout: 2000ms        # command timeout
```

---

## 7. RED FLAGS

**Red flag:** "I use `KEYS *` to find all user keys."
Why it's wrong: KEYS * is O(N) and blocks the single-threaded event loop for the entire key scan. On a 1M key instance this can block for hundreds of milliseconds, causing latency spikes for all other commands.
Stronger answer: "I use `SCAN 0 MATCH user:* COUNT 100` which iterates in O(1) per call and yields results across multiple calls without blocking."

**Red flag:** "I store the entire application object graph as a single JSON blob in one Redis key."
Why it's weak: A large JSON blob means every field update requires deserializing, modifying, and re-serializing the entire object — O(N) network and CPU cost. Concurrent updates race.
Stronger answer: "I model it as a Hash so field-level updates are O(1) with HSET, and I can read individual fields with HGET without fetching the entire object."

**Red flag:** "Redis is a database replacement."
Why it's wrong: Redis is primarily an in-memory store. Without careful AOF configuration, it is not durable enough to be the sole store for critical data. Memory is expensive compared to disk.
Stronger answer: "Redis is a complement to a durable database — I use it as a cache, session store, or real-time data layer, with the primary DB as the source of truth."

**Red flag:** "I use MULTI/EXEC for all atomic operations."
Why it's weak: MULTI/EXEC doesn't support conditional logic inside the transaction. WATCH + MULTI/EXEC implements optimistic locking but requires retry loops. For most multi-step atomic operations, a Lua script is simpler and more efficient.
Stronger answer: "For atomic read-modify-write, I use a Lua script. MULTI/EXEC is useful for batching independent writes but doesn't give me conditional logic."

**Red flag:** "Setting TTL to a very high value is fine — it just means data lives longer."
Why it's wrong: Long TTLs increase risk of serving stale data, consume memory for infrequently accessed keys, and mask bugs in invalidation logic.
Stronger answer: "TTL should be the minimum the business can tolerate for staleness. I start short and increase only if DB load becomes problematic. I pair TTL with explicit invalidation on writes."

---

## 8. CHEAT SHEET

```
REDIS 7 QUICK REFERENCE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DATA TYPES      String · Hash · List · Set · ZSet · Bitmap · HLL · Stream
LOCK COMMAND    SET key val NX PX 30000          (atomic: NX + expiry)
SCAN            SCAN cursor MATCH pattern COUNT hint   (non-blocking iteration)
DEL vs UNLINK   DEL = sync (blocks loop)  UNLINK = async (bg free)
PIPELINE        batch commands, 1 RTT, no atomicity
MULTI/EXEC      atomic batch, no rollback on type errors, no conditional logic
LUA SCRIPT      atomic + conditional, runs in event loop, avoid slow scripts

EVICTION DEFAULTS
  maxmemory-policy   noeviction (change to allkeys-lru for caches!)
  maxmemory          0 = no limit (dangerous in production)

PERSISTENCE DEFAULTS (Redis 7 standalone)
  save 3600 1 / 300 100 / 60 10000  (RDB snapshots)
  appendonly no                      (AOF off by default)
  aof-use-rdb-preamble yes           (hybrid mode when AOF enabled)

SENTINEL         HA for single-shard; automatic failover; 3+ sentinel nodes
CLUSTER          Sharding across 16384 hash slots; min 3 masters + 3 replicas

KEY FAILURE MODES
  Stampede  → mutex lock or probabilistic expiry
  Avalanche → jitter on TTL
  Penetration → cache nulls or Bloom Filter

CACHE PATTERNS (write side)
  Cache-Aside: write DB only, invalidate cache
  Write-Through: write cache + DB synchronously
  Write-Behind: write cache, flush DB async

SORTED SET COMPLEXITY
  ZADD O(log N)  ZRANGE O(log N + M)  ZRANK O(log N)

SPRING BOOT 3 DEPS
  spring-boot-starter-data-redis   (Lettuce client, default)
  spring-boot-starter-cache + @EnableCaching + @Cacheable
```

---

## 9. RAPID-FIRE

1. **What thread model does Redis use?** Single-threaded event loop for command execution; background threads for I/O and persistence since Redis 6.
2. **What does NX mean in SET?** Only set the key if it does Not eXist.
3. **What is the default eviction policy?** `noeviction` — Redis returns errors on write when maxmemory is reached.
4. **What is a HyperLogLog used for?** Approximate cardinality counting with ~0.81% error and constant 12 KB memory.
5. **What's wrong with KEYS * in production?** It's O(N) and blocks the entire event loop; use SCAN instead.
6. **What is the PEL in Redis Streams?** Pending Entry List — tracks messages delivered to a consumer group but not yet acknowledged.
7. **How do you make a multi-step Redis operation atomic?** Use a Lua script (atomic, conditional) or MULTI/EXEC (atomic, no conditionals).
8. **What is cache penetration?** Repeated queries for keys that will never exist, bypassing cache and hitting DB every time.
9. **How does TTL jitter prevent cache avalanche?** Adding random offset to TTL spreads key expiries over time, preventing mass simultaneous DB hits.
10. **What is Redlock?** A distributed lock algorithm using N independent Redis masters requiring majority quorum.
11. **When would you use a Sorted Set for rate limiting?** Sliding window — store request timestamps as scores, remove old ones, count current window size.
12. **What does BGREWRITEAOF do?** Triggers a background rewrite of the AOF file to compact it by replacing command history with current key values.
13. **What is `appendfsync everysec`?** AOF fsync runs every second — risks at most 1 second of data loss, default when AOF is enabled.
14. **What is the difference between a consumer group and Pub/Sub?** Consumer groups are persistent, support ACK, allow replay, and deliver each message to only one consumer in the group. Pub/Sub is ephemeral and broadcasts to all subscribers.
15. **What does `allkeys-lfu` evict?** The least-frequently used key across all keys, not just those with TTL.
