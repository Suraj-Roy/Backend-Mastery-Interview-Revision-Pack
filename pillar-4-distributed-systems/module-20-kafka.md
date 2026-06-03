# Module 20 — Apache Kafka
## Pillar 4: Distributed Systems | Java 21 · Spring Boot 3.x · Kafka 3.x (KRaft mode)

---

## 1. CORE REFRESHER

Kafka is a distributed, durable, ordered commit log. It is fundamentally different from a traditional message queue: messages are retained after consumption, consumers control their own position (offset), and the log is the source of truth.

### The Log Model

A **topic** is a named, append-only log. Producers append records; consumers read from any offset. Records are never deleted by consumers — they expire by age (`retention.ms`, default 7 days) or size (`retention.bytes`). This is the foundational property: Kafka decouples producers from consumers in both time and throughput.

**Partition:** The unit of parallelism and ordering. A topic is split into N partitions; each partition is an independent ordered log. A record is assigned to a partition by the producer (via key hash, round-robin, or custom partitioner). Ordering is guaranteed only within a single partition, not across partitions. This is the most-tested interview concept.

**Offset:** A monotonically increasing integer identifying each record's position within its partition. Consumers track their position by committing offsets.

**Segment:** Each partition is stored as a series of segment files on disk. Kafka does not seek into B-trees; it appends to the active segment and reads sequentially. Sequential disk I/O combined with OS page cache makes Kafka faster than most databases for log reads.

### Replication and ISR

Each partition has one **leader** and N-1 **followers** (replicas). All reads and writes go through the leader. Followers pull from the leader.

**ISR (In-Sync Replicas):** The set of replicas that are caught up with the leader (within `replica.lag.time.max.ms`, default 30 s). If a follower falls behind, it is removed from ISR. A leader election can only produce a new leader from the ISR (unless `unclean.leader.election.enable=true`, which risks data loss — keep this false in production).

`min.insync.replicas` (default 1): the minimum number of replicas (including leader) that must acknowledge a write for it to be considered successful when `acks=all`. Setting this to 2 with a replication factor of 3 means: even if one replica is down, writes succeed; if two are down, writes block. This is the durability knob.

### Producers

**acks** — the most important producer config:
- `acks=0` — fire-and-forget. No acknowledgement. Highest throughput, data loss on broker failure. Use for metrics/logs where loss is acceptable.
- `acks=1` — leader acknowledges after writing to its own log. Data loss if leader crashes before follower replication. Default in Kafka < 3.0.
- `acks=all` (or `-1`) — leader waits for all ISR replicas to acknowledge. No data loss if min.insync.replicas is set correctly. Required for exactly-once semantics.

**Idempotent Producer (`enable.idempotence=true`):**
Each record is tagged with a Producer ID (PID) and a monotonically increasing sequence number per partition. If the broker receives a duplicate (due to producer retry), it deduplicates using the sequence number. This provides exactly-once within a single partition per producer session. Automatically sets `acks=all`, `max.in.flight.requests.per.connection=5`, `retries=Integer.MAX_VALUE`. Default `true` since Kafka 3.0.

**Batching:** Producers accumulate records in a batch before sending. `linger.ms` (default 0 ms): wait up to N ms to fill the batch. `batch.size` (default 16 KB): max batch size. Increasing both improves throughput at the cost of latency.

**Compression:** `compression.type` (none/gzip/snappy/lz4/zstd). Applied per batch. Zstd gives best compression ratio; LZ4 gives best compression speed. Enable for high-throughput topics.

### Consumers and Consumer Groups

A **consumer group** is identified by `group.id`. Kafka distributes partitions across consumers in a group: each partition is assigned to exactly one consumer in the group at any time. This is the competing-consumers pattern.

If consumers < partitions: some consumers read multiple partitions. If consumers > partitions: excess consumers are idle (no partition to read). Size consumer groups to match partition count for maximum parallelism.

**Offset Commit Strategies:**
- `enable.auto.commit=true` (default): offsets committed every `auto.commit.interval.ms` (default 5000 ms). At-least-once — a record can be processed twice if the consumer crashes between processing and the next auto-commit. Can also lose records (at-most-once) if auto-commit fires before processing completes.
- Manual commit (`enable.auto.commit=false`): `commitSync()` blocks until the broker acknowledges; `commitAsync()` does not block. For at-least-once, call `commitSync()` after processing the record.
- `commitSync()` after processing: at-least-once (process, then mark done).
- `commitSync()` before processing: at-most-once (mark done first, then process — if crash, record is skipped).

**Rebalancing:** When a consumer joins or leaves a group, Kafka triggers a rebalance — all consumers stop consuming (Stop-The-World in the default eager protocol) while partitions are reassigned. Cooperative Sticky Rebalancing (default since Kafka 3.1 with `ConsumerPartitionAssignor`) avoids a full stop — only partitions that need to move are revoked.

Partition assignment strategies: `RangeAssignor` (default), `RoundRobinAssignor`, `StickyAssignor`, `CooperativeStickyAssignor`. Use `CooperativeStickyAssignor` in production.

### Delivery Semantics

**At-most-once:** Commit offset before processing. If consumer crashes after commit but before processing, the record is lost. Use when loss is acceptable (metrics).

**At-least-once:** Commit offset after successful processing. If consumer crashes after processing but before commit, the record is reprocessed. Requires idempotent consumers. Default target for most systems.

**Exactly-once (EOS):**
Achieved via **Kafka Transactions** (`transactional.id` on producer). A transactional producer groups writes across multiple partitions (and offset commits) into an atomic transaction: either all succeed or none are committed. The consumer sets `isolation.level=read_committed` to only read committed records.

EOS end-to-end: producer is idempotent + transactional; consumer reads committed only; downstream writes are part of the same transaction. This is the Kafka Streams EOS model. For simple consume-transform-produce pipelines, this is achievable with `spring-kafka`'s `KafkaTransactionManager`.

Cost of EOS: ~5–10% throughput overhead due to 2-phase commit coordination.

### Rebalancing and the Rebalance Protocol (Deep Dive)

Default (Eager): on any group change, all consumers revoke all partitions. Group coordinator collects all member metadata, runs the assignor, sends new assignments. STW pause. Duration depends on `max.poll.interval.ms` (default 5 minutes) — if a consumer doesn't poll within this window, it is considered dead and triggers a rebalance.

Key consumer configs related to stability:
- `session.timeout.ms` (default 45 s in Kafka 3.x): heartbeat timeout; if broker doesn't receive heartbeat, consumer is considered dead.
- `heartbeat.interval.ms` (default 3 s): frequency of heartbeats (should be ~1/3 of session.timeout.ms).
- `max.poll.interval.ms` (default 300 s): max time between `poll()` calls. If your processing takes longer than this, Kafka kicks the consumer out of the group. Increase for slow processing jobs.

### Log Compaction

Setting `cleanup.policy=compact` on a topic keeps only the latest record per key. All older records with the same key are removed during compaction. Used for changelog topics (Kafka Streams state store backups, CDC). A tombstone (record with null value) signals deletion of a key.

### Kafka 3.x KRaft Mode

Since Kafka 3.3, KRaft (Kafka Raft Metadata) mode is production-ready and ZooKeeper is fully removed in Kafka 4.0. The controller quorum (3 or 5 nodes) manages metadata using the Raft consensus protocol internally. This eliminates ZooKeeper operational overhead but changes the controller election mechanism.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**"How does Kafka guarantee ordering?"**
"Kafka guarantees ordering within a single partition. If you need total ordering across all messages for a topic, you use a single partition — but that gives you no parallelism. In practice, you choose your partition key to group messages that must be ordered together onto the same partition. For example, if I'm processing order events and I need all events for order ID 42 to be processed in sequence, I use order ID as the partition key. That way all events for the same order land on the same partition and are consumed in order by a single consumer. Across different orders, events can be processed in parallel on different partitions."

**"At-least-once vs exactly-once — when do you need each?"**
"At-least-once means a record may be processed more than once if a consumer crashes after processing but before committing its offset. This is the right default for most systems as long as your downstream operation is idempotent — writing to a database by primary key, for example, is naturally idempotent. Exactly-once is needed when the operation is not idempotent and duplicate processing causes real harm — like debiting a bank account or sending an email. Kafka achieves exactly-once with transactional producers and `isolation.level=read_committed` on consumers. The cost is roughly 5–10% throughput overhead. I reach for at-least-once with idempotent consumers first; exactly-once only when the business consequence of duplicates is unacceptable."

**"How does a consumer group rebalance work?"**
"When a consumer joins, leaves, or crashes, the group coordinator triggers a rebalance. In the traditional eager protocol, all consumers immediately stop fetching and revoke their partition assignments. The coordinator then runs the configured partition assignor and sends new assignments to all consumers. There's a full stop-the-world gap — no consumption during rebalance. To minimize this, I use the CooperativeStickyAssignor: only partitions that need to move are revoked; the rest keep processing. For Kubernetes deployments, I also tune session.timeout.ms and max.poll.interval.ms carefully to avoid spurious rebalances during rolling deploys."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is a Kafka partition and why does it matter?**
A partition is an ordered, immutable, append-only log that is the fundamental unit of parallelism in Kafka. Each partition is consumed by at most one consumer per consumer group. More partitions = more parallelism (up to the consumer group size) but also more overhead (file handles, replication traffic, rebalance complexity). A topic's partition count is set at creation and can only be increased, not decreased.

**[Junior] Q2: What is an offset?**
An offset is a monotonically increasing integer that identifies the position of a record within a partition. Offset 0 is the first record. Consumers track their progress by committing the offset of the last successfully processed record. A consumer can seek to any offset — beginning, end, or a specific position — which is what enables replay.

**[Junior] Q3: What is the difference between a topic and a partition?**
A topic is a logical name for a stream of records. A partition is the physical unit of storage and parallelism within a topic. A topic with 3 partitions is stored as 3 independent ordered logs, typically spread across different brokers. Producers write to a topic (routed to a partition); consumers read from partitions.

**[Junior] Q4: What does `auto.offset.reset` do?**
It controls what a consumer does when it has no committed offset for a partition (new consumer group or offset expired). `earliest` — start reading from the beginning of the log. `latest` (default) — start reading only new records produced after the consumer joined. `none` — throw an exception. For data-pipeline consumers that should replay history, use `earliest`.

**[Junior] Q5: How does Kafka differ from a traditional message queue (e.g., RabbitMQ)?**
Traditional queues: message is deleted after consumption; no replay; typically 1 consumer per message. Kafka: message is retained after consumption (retention period); any consumer can read from any offset; multiple independent consumer groups each get all messages (fan-out). Kafka is a commit log, not a queue. This enables replay, time-travel debugging, and multiple independent processing pipelines on the same data.

**[Mid] Q6: Explain `acks=all` and `min.insync.replicas` together.**
`acks=all` means the producer waits for all in-sync replicas (ISR) to acknowledge the write before considering it successful. `min.insync.replicas=2` means at least 2 replicas must be in the ISR for a write to succeed. With replication factor 3 and `min.insync.replicas=2`: if one broker dies, writes still succeed (2 remaining replicas both in ISR). If two die, writes fail (only 1 ISR member, below the minimum). This combination prevents data loss at the cost of reduced availability when brokers fail.

**[Mid] Q7: How does an idempotent producer work?**
When `enable.idempotence=true`, the broker assigns a Producer ID (PID) to each producer instance. The producer attaches a sequence number (per PID per partition) to every record. If the broker receives a record with a sequence number it has already committed (due to producer retry after network timeout), it deduplicates and returns success without writing the duplicate. This guarantees exactly-once within a single producer session and single partition, without application-level deduplication.

**[Mid] Q8: What happens during a consumer group rebalance?**
The group coordinator (a broker) orchestrates the rebalance. Trigger: consumer joins/leaves/crashes or topic metadata changes. Process (eager protocol): all consumers send `JoinGroup` requests, revoke all partition assignments, wait for the coordinator to elect a group leader, the leader runs the partition assignor, sends the plan back via `SyncGroup`. All consumers receive new assignments and resume consumption. Gap: no consumption during the entire rebalance. With CooperativeStickyAssignor, only moved partitions are revoked; stable consumers keep processing.

**[Mid] Q9: What is the difference between `commitSync` and `commitAsync`?**
`commitSync()`: blocks the consumer thread until the broker acknowledges the offset commit. Retries on retriable errors. Guarantees the commit happened before execution continues. Use at end of batch processing. `commitAsync()`: non-blocking; takes an optional callback for errors. Does not retry automatically (retrying async commits can cause out-of-order offsets). Use for high-throughput scenarios where occasional missed commits are acceptable (at-least-once is still achieved because the consumer will reprocess on restart). Best practice: `commitAsync()` in the poll loop, `commitSync()` in the close/shutdown handler.

**[Mid] Q10: How would you handle a poison pill (unprocessable record) in a consumer?**
Options: (1) Log and skip — commit the offset, move on. Acceptable for non-critical data. (2) Dead Letter Topic (DLT) — publish the failed record to a `topic.DLT` topic for offline analysis; commit the original offset. Spring Kafka's `@RetryableTopic` / `DeadLetterPublishingRecoverer` implements this out of the box. (3) Retry with backoff — republish to a retry topic with a delay (Spring Kafka non-blocking retry). (4) Circuit breaker — stop processing the partition after N consecutive failures. Never block the consumer indefinitely or throw unchecked exceptions — this causes endless reprocessing of the same record.

**[Mid] Q11: What is log compaction and when would you use it?**
Log compaction retains only the latest record per key in a partition, deleting older records with the same key. Used for: change data capture (CDC) state topics, Kafka Streams changelog backups, any case where you need a topic to hold the "current state" of each entity rather than full history. A null-value record (tombstone) causes the key to be deleted from the compacted log. Important: compaction runs asynchronously and does not guarantee immediate removal; a brief period of duplicates is possible during reads.

**[Senior] Q12: Explain Kafka's exactly-once semantics end-to-end.**
EOS requires three components: (1) Idempotent producer — deduplicates retried records via PID + sequence number. (2) Transactional producer — groups writes across multiple partitions and offset commits into atomic transactions using a 2-phase commit. The `transactional.id` must be unique per producer instance (but stable across restarts — use a meaningful ID like `app-name-partition-N`). (3) `isolation.level=read_committed` on consumers — consumers only see records from committed transactions, preventing reads of "dirty" (uncommitted) records. In Spring Kafka: set `enable.idempotence=true`, `transactional.id` prefix, wrap in `KafkaTransactionManager`, and set `isolation.level=read_committed` on the consumer factory. Cost: ~5–10% throughput reduction due to 2-phase commit overhead.

**[Senior] Q13: How does Kafka ensure durability and what are the risks of `unclean.leader.election.enable=true`?**
Durability is guaranteed by replication to ISR + flushing to disk on replicas. With `acks=all` and `min.insync.replicas=2`, a write is durable as long as at least 2 replicas survive. `unclean.leader.election.enable=true` allows a broker that was NOT in the ISR (i.e., behind the leader) to be elected as the new leader when the ISR is empty (all ISR members are down). This restores availability but sacrifices durability — the new leader may be missing records that were committed by the old leader. Never enable in financial or audit systems. Default is `false` in Kafka 3.x.

**[Senior] Q14: How would you design for ordering guarantees when you need both parallelism and per-entity ordering?**
Partition by entity ID (e.g., user ID, order ID) so all events for the same entity land on the same partition and are consumed sequentially by a single consumer. This gives per-entity ordering with full parallelism across entities. Failure modes: (1) Hot partitions — if a small number of entity IDs generate disproportionate volume, their partitions become bottlenecks. Solution: detect hot keys and split them across multiple virtual partitions with application-level sequencing. (2) Consumer rebalance — during rebalance, a partition may temporarily be consumed by a different consumer. Use idempotent processing to handle the brief duplication window.

**[Senior] Q15: How does Kafka compare to traditional message brokers for event sourcing?**
Kafka's retention model makes it a natural fit for event sourcing: the partition is the event store; consumers replay from offset 0 to reconstruct state. Traditional brokers delete messages after consumption, requiring a separate event store. Kafka compaction can approximate a state store (latest event per key) while the full log provides audit history. Downsides vs purpose-built event stores: Kafka lacks per-aggregate streams (one topic, key-partitioned, is the closest approximation); querying history requires consuming the entire log or maintaining a projection; no native support for optimistic concurrency per aggregate. For true event sourcing at scale, EventStoreDB provides aggregate-level streams with versioning, but Kafka is a pragmatic choice when the team already operates it.

**[Senior] Q16: What is the ISR shrinkage problem and how do you monitor for it?**
ISR shrinkage occurs when replicas fall behind the leader (network congestion, GC pause, disk I/O saturation) and are removed from the ISR. If ISR shrinks to 1 (just the leader) while `min.insync.replicas=2`, all produces block until a replica catches up. Monitor: `kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions` — alert at > 0. `kafka.controller:type=KafkaController,name=OfflinePartitionsCount` — alert at > 0. Root cause is usually a broker with elevated GC pause or disk saturation. Remediation: identify the lagging replica with `kafka-topics.sh --describe`, investigate the broker's GC logs and disk I/O.

---

## 4. GOTCHAS & TRAPS

**Trap: "Kafka guarantees ordering across all partitions of a topic."**
Wrong. Ordering is per-partition only. If you send events for the same entity to different partitions (e.g., round-robin, no key), they can be consumed out of order. The correct answer: use a consistent partition key to co-locate related events.

**Trap: "Consumer groups give each consumer all messages."**
Wrong. In a consumer group, each partition is assigned to exactly one consumer. Each consumer gets a subset of partitions, not all messages. If you need all consumers to receive all messages (fan-out), use separate consumer groups.

**Trap: "auto.commit is safe for at-least-once delivery."**
Subtle and wrong. Auto-commit fires on a timer, not after processing. If auto-commit fires, then the consumer crashes before processing those records, the offsets are committed but the records are lost — that's at-most-once. For at-least-once, disable auto-commit and commit manually after processing.

**Trap: "Increasing partition count scales linearly."**
Not always. Adding partitions increases parallelism but also: more file handles on brokers, longer rebalance times, more metadata in ZooKeeper/KRaft, and if the producer uses keyed partitioning, existing keys are re-routed to new partitions — breaking ordering for inflight records. Partition count cannot be decreased.

**Trap: "A topic with one partition guarantees strict global ordering."**
True, but at the cost of no horizontal scalability — all producers and the one consumer are serialized. Any throughput or availability requirement usually breaks this constraint.

**Trap: "`acks=1` is safe enough."**
`acks=1` can lose data. The leader writes to its local log and responds immediately. If the leader then crashes before any follower replicates, the record is lost when a follower becomes the new leader. Use `acks=all` with `min.insync.replicas=2` for durability.

**Trap: "Kafka is a database."**
Kafka is a log. It has no indexes, no query language, no secondary lookups. You read sequentially by offset. For queryable state, you project Kafka events into a database (read model) or use Kafka Streams / ksqlDB.

---

## 5. COMPARISON TABLES

### acks Modes

| acks | Durability | Latency | Throughput | Use Case |
|---|---|---|---|---|
| 0 | None (fire-and-forget) | Lowest | Highest | Metrics, logs where loss ok |
| 1 | Leader-level | Low | High | General use (weaker guarantee) |
| all (-1) | ISR-replicated | Higher | Lower | Financial, audit, EOS required |

### Delivery Semantics

| Semantic | How Achieved | Duplicate Possible? | Loss Possible? | Use Case |
|---|---|---|---|---|
| At-most-once | Commit before process | No | Yes | Metrics, fire-and-forget |
| At-least-once | Commit after process + idempotent consumer | Yes | No | Most business events |
| Exactly-once | Idempotent + transactional producer + read_committed | No | No | Payments, ledgers |

### Offset Commit Strategies

| Strategy | Risk | Use Case |
|---|---|---|
| auto.commit=true | At-most-once (commit before processing completes) | Simple, loss-tolerant |
| manual commitSync() after processing | At-least-once | Most business logic |
| manual commitAsync() in loop | At-least-once (missing retries) | High throughput |
| Transactional (EOS) | Exactly-once | Payment, deduplication-critical |

### Kafka vs RabbitMQ

| Aspect | Kafka | RabbitMQ |
|---|---|---|
| Model | Commit log | Message queue |
| Message retention | By time/size (default 7 days) | Deleted on ACK |
| Replay | Yes | No |
| Throughput | Millions/s | Hundreds of thousands/s |
| Consumer model | Pull (poll) | Push |
| Ordering | Per-partition | Per-queue |
| Fan-out | Multiple consumer groups | Exchange + multiple queues |
| Best for | Event streaming, audit, replay | Task queues, RPC, routing |

### Rebalance Protocols

| Protocol | Partition Revocation | STW Gap | Available Since |
|---|---|---|---|
| Eager (default pre-3.1) | All partitions revoked | Full | Kafka 2.x |
| Cooperative Sticky | Only moved partitions revoked | Minimal | Kafka 2.4 (default 3.1) |

---

## 6. CODE & SNIPPETS

### Spring Boot 3 — Producer Configuration

```java
@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String, String> producerFactory(KafkaProperties props) {
        Map<String, Object> config = new HashMap<>(props.buildProducerProperties(null));
        // Idempotent producer: deduplicates retried records
        config.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        // Idempotence forces: acks=all, max.in.flight=5, retries=MAX
        config.put(ProducerConfig.LINGER_MS_CONFIG, 5);          // batch for 5ms
        config.put(ProducerConfig.BATCH_SIZE_CONFIG, 32_768);    // 32 KB batch
        config.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "lz4");
        return new DefaultKafkaProducerFactory<>(config);
    }

    @Bean
    public KafkaTemplate<String, String> kafkaTemplate(
            ProducerFactory<String, String> pf) {
        return new KafkaTemplate<>(pf);
    }
}
```

### Producing with Partition Key (Ordering Guarantee)

```java
@Service
@RequiredArgsConstructor
public class OrderEventProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;
    private final ObjectMapper objectMapper;

    public void publishOrderEvent(OrderEvent event) throws JsonProcessingException {
        // orderId as key → all events for same order go to same partition
        String key = String.valueOf(event.orderId());
        String payload = objectMapper.writeValueAsString(event);

        CompletableFuture<SendResult<String, String>> future =
                kafkaTemplate.send("order-events", key, payload);

        future.whenComplete((result, ex) -> {
            if (ex != null) {
                log.error("Failed to send orderId={}", event.orderId(), ex);
            } else {
                // EXPECTED OUTPUT: partition=2, offset=1042 (depends on key hash)
                log.info("Sent orderId={} to partition={} offset={}",
                        event.orderId(),
                        result.getRecordMetadata().partition(),
                        result.getRecordMetadata().offset());
            }
        });
    }
}
```

### Consumer with Manual Commit (At-Least-Once)

```java
@Component
public class OrderEventConsumer {

    @KafkaListener(
        topics = "order-events",
        groupId = "order-processor",
        containerFactory = "kafkaListenerContainerFactory"
    )
    public void consume(ConsumerRecord<String, String> record,
                        Acknowledgment ack) {
        try {
            processOrder(record.value());
            ack.acknowledge(); // commit offset after successful processing
            // EXPECTED OUTPUT: offsets committed after processOrder() returns
        } catch (NonRetriableException e) {
            log.error("Poison pill at offset={}, skipping", record.offset(), e);
            ack.acknowledge(); // skip, or route to DLT
        }
        // If processOrder throws retriable exception: do NOT ack → record redelivered
    }

    private void processOrder(String payload) { /* ... */ }
}
```

### Consumer Factory — Manual Commit + CooperativeSticky

```java
@Bean
public ConsumerFactory<String, String> consumerFactory(KafkaProperties props) {
    Map<String, Object> config = new HashMap<>(props.buildConsumerProperties(null));
    config.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
    config.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed"); // EOS consumer
    config.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
            CooperativeStickyAssignor.class.getName()); // minimal rebalance STW
    config.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, 300_000); // 5 min default
    config.put(ConsumerConfig.SESSION_TIMEOUT_MS_CONFIG, 45_000);
    return new DefaultKafkaConsumerFactory<>(config);
}

@Bean
public ConcurrentKafkaListenerContainerFactory<String, String>
        kafkaListenerContainerFactory(ConsumerFactory<String, String> cf) {
    var factory = new ConcurrentKafkaListenerContainerFactory<String, String>();
    factory.setConsumerFactory(cf);
    factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL);
    factory.setConcurrency(3); // 3 threads → up to 3 partitions per instance
    return factory;
    // EXPECTED OUTPUT: factory configured for manual ack, cooperative sticky, 3 threads
}
```

### application.yml — Kafka Config (Spring Boot 3)

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      acks: all
      enable-idempotence: true
      retries: 2147483647
      max-in-flight-requests-per-connection: 5
    consumer:
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      auto-offset-reset: earliest
      enable-auto-commit: false
      group-id: my-service
    listener:
      ack-mode: MANUAL
```

---

## 7. RED FLAGS

**Red flag:** "Kafka guarantees ordering of all messages in a topic."
Why it's wrong: ordering is per-partition only. A candidate who doesn't know this will design systems that silently process events out of order.
Stronger answer: "Kafka guarantees ordering within a partition. I ensure related events that must be ordered are keyed identically so they land on the same partition."

**Red flag:** "I use auto-commit for at-least-once delivery."
Why it's wrong: auto-commit is timer-based and can commit before processing completes, causing at-most-once loss on crash.
Stronger answer: "I disable auto-commit and call `ack.acknowledge()` or `commitSync()` only after the record has been fully processed and any downstream writes are durable."

**Red flag:** "I'll just use `acks=1` — it's fast enough."
Why it's a concern: `acks=1` loses data when the leader fails before followers replicate. Acceptable only for truly loss-tolerant data.
Stronger answer: "For any business-critical data I use `acks=all` with `min.insync.replicas=2` and a replication factor of 3. The latency cost is acceptable given the durability guarantee."

**Red flag:** "I set partition count to 100 for maximum parallelism."
Why it's wrong: over-partitioning increases broker file handles, rebalance duration, and metadata overhead. Partitions that have no active consumers are wasteful.
Stronger answer: "I size partitions based on target throughput divided by throughput per partition, plus headroom. Typically I start with the number of consumers per group and multiply by 2–3 for future scaling."

**Red flag:** "Consumer groups let all consumers see all messages."
Why it's wrong: within a consumer group, each partition is consumed by one consumer. Fan-out requires separate consumer groups.
Stronger answer: "Within a consumer group, Kafka distributes partitions across consumers — each partition goes to one consumer. For fan-out to multiple independent processing pipelines, I create separate consumer groups, each with their own offset tracking."

---

## 8. CHEAT SHEET

```
KAFKA 3.x QUICK REFERENCE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ORDERING           Per-partition only (NOT per-topic)
PARTITION KEY      Hash(key) % numPartitions → always same partition for same key

PRODUCER acks
  acks=0   fire-and-forget, max throughput, data loss possible
  acks=1   leader ack only, loss if leader crashes before replication
  acks=all all ISR must ack, required for EOS, default since Kafka 3.0

IDEMPOTENT PRODUCER
  enable.idempotence=true (default Kafka 3.0)
  Forces: acks=all, retries=MAX_INT, max.in.flight=5
  Deduplication: PID + sequence number per partition

DURABILITY KNOBS
  replication.factor=3  (never < 3 in production)
  min.insync.replicas=2 (with acks=all: 1 broker can fail safely)
  unclean.leader.election.enable=false  (never enable in prod)

CONSUMER OFFSETS
  auto.commit=false + ack after processing = at-least-once (default target)
  commit before processing = at-most-once
  transactional + read_committed = exactly-once

CONSUMER CONFIG
  group.id              identifies the consumer group
  auto.offset.reset     earliest | latest (default) | none
  max.poll.interval.ms  300000 ms default (increase for slow processing)
  session.timeout.ms    45000 ms default (Kafka 3.x)
  heartbeat.interval.ms 3000 ms default (~1/3 of session.timeout)

REBALANCE
  Eager (old default): full STW, all partitions revoked
  CooperativeStickyAssignor: only moved partitions revoked (default Kafka 3.1)

DELIVERY SEMANTICS
  at-most-once  → commit before process
  at-least-once → commit after process + idempotent consumer
  exactly-once  → idempotent producer + transactions + read_committed

RETENTION
  retention.ms=604800000 (7 days default)
  retention.bytes=-1 (unlimited default)
  cleanup.policy=delete|compact|delete,compact

LOG COMPACTION
  cleanup.policy=compact → latest value per key retained
  Tombstone: record with null value → key deleted from compacted log

TOPIC LIMITS
  Partition count: can only increase, never decrease
  Replication factor: cannot be changed without kafka-reassign-partitions

SPRING KAFKA KEY BEANS
  KafkaTemplate          → send()
  @KafkaListener         → consume
  KafkaTransactionManager → EOS transaction coordination
  DeadLetterPublishingRecoverer → DLT routing
  @RetryableTopic        → non-blocking retry with DLT

METRICS TO MONITOR
  UnderReplicatedPartitions = 0 always
  OfflinePartitionsCount = 0 always
  ConsumerLag per group/partition → alert on growing lag
```

---

## 9. RAPID-FIRE

1. **What is the unit of parallelism in Kafka?** The partition — each partition can be consumed by at most one consumer per consumer group.
2. **Is ordering guaranteed across partitions?** No. Ordering is guaranteed only within a single partition.
3. **What does `acks=all` mean?** The producer waits for all in-sync replicas to acknowledge the write before considering it successful.
4. **What is an ISR?** In-Sync Replicas — the set of replicas that are caught up with the leader within `replica.lag.time.max.ms`.
5. **Why is `auto.commit=true` risky?** It commits offsets on a timer, potentially before processing completes, causing at-most-once semantics on crash.
6. **What is a consumer group?** A named group of consumers that together consume a topic, with each partition assigned to exactly one consumer in the group.
7. **What triggers a rebalance?** A consumer joins, leaves, or crashes; `max.poll.interval.ms` is exceeded; topic metadata changes.
8. **What does `enable.idempotence=true` do?** Tags records with PID + sequence number; broker deduplicates retried records — exactly-once per partition per producer session.
9. **What is the default `auto.offset.reset`?** `latest` — new consumer groups only read records produced after joining.
10. **What is a transactional producer used for?** Atomically writing to multiple partitions and committing consumer offsets — enabling exactly-once end-to-end.
11. **What is `isolation.level=read_committed`?** Consumer only reads records from committed transactions; ignores uncommitted/aborted records.
12. **What is `min.insync.replicas`?** Minimum number of ISR replicas that must acknowledge a write when `acks=all`; below this threshold, produces fail.
13. **What does log compaction do?** Retains only the latest record per key in a partition; used for state changelog topics.
14. **What is `max.poll.interval.ms`?** Maximum time between `poll()` calls before the broker considers the consumer dead and triggers a rebalance.
15. **Name two partition assignment strategies.** `RoundRobinAssignor` (even distribution) and `CooperativeStickyAssignor` (minimal STW rebalance, default in Kafka 3.1+).
