# Backend Mastery — Interview Revision Pack

Java · Spring Boot · Microservices · System Design

Each module follows the same 9-section contract:
**Core Refresher → Spoken Answers → Q&A (Junior/Mid/Senior) → Gotchas → Tables → Code → Red Flags → Cheat Sheet → Rapid-Fire**

---

## Suggested Revision Order

**Full pass:** Pillars 1 → 2 → 3 → 4 → Mock

**Time-crunch (highest-yield):** 03 · 05 · 07 · 12 · 13 · 16 · 22 · 23

---

## Pillar 1 — Core Java

| # | Module | Key Topics |
|---|--------|------------|
| 01 | [Java Fundamentals](pillar-1-core-java/module-01-java-fundamentals.md) | JVM/JRE/JDK, bytecode, pass-by-value trap, String pool, stack vs heap |
| 02 | [OOP](pillar-1-core-java/module-02-oop.md) | 4 pillars, overloading vs overriding, interface vs abstract, SOLID, composition |
| 03 | [Collections](pillar-1-core-java/module-03-collections.md) | HashMap internals, treeification, ConcurrentHashMap, fail-fast/fail-safe, time complexity |
| 04 | [Exception Handling](pillar-1-core-java/module-04-exception-handling.md) | Checked vs unchecked, Throwable hierarchy, try-with-resources, finally+return traps |
| 05 | [Multithreading & Concurrency](pillar-1-core-java/module-05-multithreading-concurrency.md) | JMM, volatile vs synchronized, deadlock, CAS, CompletableFuture, Virtual Threads |
| 06 | [Modern Java (8→21)](pillar-1-core-java/module-06-modern-java.md) | Lambdas, Streams, Optional, records, sealed classes, pattern matching, var |
| 07 | [JVM Internals](pillar-1-core-java/module-07-jvm-internals.md) | Class loading, GC algorithms, G1/ZGC, JIT, metaspace, memory leak diagnosis |
| 08 | [Design Patterns](pillar-1-core-java/module-08-design-patterns.md) | Singleton, Factory, Builder, Strategy, Observer, Decorator, Chain of Responsibility |

---

## Pillar 2 — Data Layer

| # | Module | Key Topics |
|---|--------|------------|
| 09 | [SQL + PostgreSQL](pillar-2-data-layer/module-09-sql-postgresql.md) | Joins, window functions, CTEs, indexes, isolation levels, MVCC, ACID |
| 10 | [JDBC](pillar-2-data-layer/module-10-jdbc.md) | PreparedStatement, SQL injection, batch processing, HikariCP, transactions |

---

## Pillar 3 — Spring & Spring Boot

| # | Module | Key Topics |
|---|--------|------------|
| 11 | [Maven & Gradle](pillar-3-spring-spring-boot/module-11-maven-gradle.md) | Lifecycle phases, dependency scopes, BOM, conflict resolution |
| 12 | [Spring Core](pillar-3-spring-spring-boot/module-12-spring-core.md) | IoC/DI, bean lifecycle, scopes, constructor injection, @Qualifier/@Primary |
| 13 | [Spring Boot](pillar-3-spring-spring-boot/module-13-spring-boot.md) | Auto-configuration internals, starters, config precedence, Actuator, profiles |
| 14 | [REST API Development](pillar-3-spring-spring-boot/module-14-rest-api.md) | Idempotency, status codes, PUT vs PATCH, versioning, pagination, error design |
| 15 | [Spring Data JPA](pillar-3-spring-spring-boot/module-15-spring-data-jpa.md) | Entity mapping, relationships, derived queries, Pageable, fetch defaults, auditing |
| 16 | [Hibernate Deep Dive](pillar-3-spring-spring-boot/module-16-hibernate-deep-dive.md) | Persistence context, entity states, N+1 (4 fixes), LazyInitializationException, @Version |
| 17 | [Spring Security](pillar-3-spring-spring-boot/module-17-spring-security.md) | Filter chain, JWT auth, OAuth2, RBAC vs ABAC, CSRF, CORS, SecurityFilterChain |
| 18 | [Testing](pillar-3-spring-spring-boot/module-18-testing.md) | Test pyramid, Mockito, @WebMvcTest/@DataJpaTest/@SpringBootTest, Testcontainers |

---

## Pillar 4 — Distributed Systems

| # | Module | Key Topics |
|---|--------|------------|
| 19 | [Redis](pillar-4-distributed-systems/module-19-redis.md) | Data types, cache patterns, stampede/avalanche/penetration, Redlock, rate limiting |
| 20 | [Kafka](pillar-4-distributed-systems/module-20-kafka.md) | Log/partition/offset, acks, consumer groups, ordering, delivery semantics, EOS |
| 21 | [Docker](pillar-4-distributed-systems/module-21-docker.md) | Layers, multi-stage Dockerfile, volumes, Compose, JVM container flags |
| 22 | [Microservices](pillar-4-distributed-systems/module-22-microservices.md) | When NOT to use, Saga, Outbox, Resilience4j, CAP, service discovery, observability |
| 23 | [System Design](pillar-4-distributed-systems/module-23-system-design.md) | 8-step framework + 5 worked designs: URL shortener, rate limiter, notifications, chat, payments |
| 24 | [Production Engineering](pillar-4-distributed-systems/module-24-production-engineering.md) | Structured logging, metrics, distributed tracing, ELK, liveness vs readiness, CI/CD |
| 25 | [Mock Interview](pillar-4-distributed-systems/module-25-mock-interview.md) | 15 cross-pillar questions, Uber system design, top 10 failure reasons, night-before checklist |

---

## Quick Reference

### Numbers Every Candidate Must Know
| Fact | Value |
|------|-------|
| HashMap default load factor | 0.75 |
| HashMap treeification threshold | 8 entries per bucket |
| Integer cache range | -128 to 127 |
| G1GC default since | JDK 9 |
| Spring singleton scope | Per ApplicationContext (not JVM) |
| HikariCP default pool size | 10 |
| Kafka default replication factor | 1 (set 3 in prod) |
| BCrypt default rounds | 10 |
| JWT parts | Header.Payload.Signature (Base64url) |
| HTTP idempotent methods | GET, HEAD, PUT, DELETE, OPTIONS |

### The 8 Most Common Interview Fails
1. Saying "Java is pass-by-reference" for objects
2. Not knowing HashMap treeifies at 8 — just saying "linked list"
3. Confusing `volatile` (visibility) with `synchronized` (atomicity)
4. Not knowing Spring singleton ≠ JVM Singleton pattern
5. Describing N+1 without knowing how to fix it
6. Saying "use microservices" without knowing when NOT to
7. Kafka ordering answer: "Kafka guarantees order" — not globally, per-partition only
8. Spring Security 6: still referencing `WebSecurityConfigurerAdapter` (removed)
