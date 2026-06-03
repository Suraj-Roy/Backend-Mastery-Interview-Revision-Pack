# Module 16 — Hibernate Deep Dive (Senior Differentiator)

---

## 1. CORE REFRESHER

Hibernate is the JPA provider almost every Spring Boot application uses. Understanding what happens beneath the Spring Data abstraction is what separates senior candidates from mid-level ones. These topics appear in virtually every senior backend interview.

**The Persistence Context (First-Level Cache)**
The persistence context is Hibernate's unit-of-work: a scoped, identity-mapped cache keyed on entity class + primary key. In Spring, it is bound to the current transaction by default (transaction-scoped persistence context). Every `EntityManager` has one.

Key behaviors:
- Loading the same entity twice within a transaction returns the **same Java object** — no second SELECT.
- All changes to managed entities are tracked automatically (**dirty checking**) and written on flush.
- The context is cleared when the transaction commits and the `EntityManager` is closed.

**Entity States**
An entity exists in one of four states with respect to the persistence context:

| State      | In persistence context | Has DB identity | Changes tracked |
|------------|------------------------|-----------------|-----------------|
| Transient  | No                     | No              | No              |
| Managed    | Yes                    | Yes (usually)   | Yes             |
| Detached   | No                     | Yes             | No              |
| Removed    | Yes                    | Yes             | Yes (DELETE pending) |

- `new Order()` → **Transient**
- After `entityManager.persist(order)` or `repository.save()` with new entity → **Managed**
- After transaction ends → **Detached** (entity still has ID but is no longer tracked)
- After `entityManager.remove(order)` → **Removed** (DELETE issued on flush)
- `entityManager.merge(detached)` → copies detached state onto a new managed instance

**Dirty Checking**
At flush time, Hibernate compares each managed entity's current field values against the snapshot taken when the entity was loaded. If any field differs, it issues an UPDATE. This happens automatically — you never call `save()` on an entity you loaded and modified within the same transaction.

**Flush timing**
- `FlushMode.AUTO` (default): Hibernate flushes before queries that might be affected by pending changes, and on transaction commit.
- `FlushMode.COMMIT`: Hibernate only flushes on commit — can cause issues where a query within the same transaction doesn't see pending writes.
- Manual flush: `entityManager.flush()` — necessary when you need DB state visible to subsequent native queries in the same transaction.

---

**THE N+1 PROBLEM — most-asked JPA topic**

**What it is:**
When you load N parent entities and then access a lazy collection on each, Hibernate fires 1 query to load the parents plus N queries to load each child collection — N+1 total queries.

```
SELECT * FROM orders                        -- 1 query, returns 50 orders
SELECT * FROM order_items WHERE order_id=1  -- query #2
SELECT * FROM order_items WHERE order_id=2  -- query #3
...
SELECT * FROM order_items WHERE order_id=50 -- query #51
-- TOTAL: 51 queries for 50 orders
```

**Root cause:** The `@OneToMany(fetch = LAZY)` association is a Hibernate proxy. Accessing it triggers a SELECT. In a loop over 50 parents, you trigger 50 SELECTs.

**THE FOUR FIXES:**

**Fix 1: JOIN FETCH (JPQL)**
```java
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.status = :status")
List<Order> findWithItems(@Param("status") OrderStatus status);
// SQL: SELECT o.*, oi.* FROM orders o INNER JOIN order_items oi ON ...
// TOTAL: 1 query
```
Limitation: Cannot use with `Pageable` (causes in-memory pagination). Cannot JOIN FETCH multiple collections in one query (MultipleBagFetchException for List; use Set or separate queries).

**Fix 2: @EntityGraph**
```java
@EntityGraph(attributePaths = {"items", "customer"})
@Query("SELECT o FROM Order o WHERE o.status = :status")
List<Order> findWithItemsAndCustomer(@Param("status") OrderStatus status);
// SQL: LEFT OUTER JOIN order_items + LEFT OUTER JOIN customers
// TOTAL: 1 query; works with Pageable (Spring Data applies it correctly)
```
Preferred over JOIN FETCH when you need pagination or multiple associations.

**Fix 3: Batch Fetching (Hibernate-level)**
```java
// On the entity:
@OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
@BatchSize(size = 25)
private List<OrderItem> items;
// or globally: spring.jpa.properties.hibernate.default_batch_fetch_size=25
```
When N lazy collections are triggered, Hibernate batches them into `SELECT ... WHERE order_id IN (id1, id2, ..., id25)`. Reduces 50 queries to `ceil(50/25) = 2` queries. Good default for `@ManyToMany`. Does not require query changes.

**Fix 4: Projection / DTO Query**
```java
@Query("SELECT new com.example.OrderSummary(o.id, o.status, COUNT(i)) " +
       "FROM Order o LEFT JOIN o.items i GROUP BY o.id, o.status")
List<OrderSummary> findOrderSummaries();
// SQL: SELECT o.id, o.status, COUNT(i.id) FROM orders o LEFT JOIN order_items i ...
// TOTAL: 1 query; no entity hydration; best performance
```
Best for read-only use cases — does not load full entities, avoids the object graph entirely.

---

**LAZY vs EAGER and LazyInitializationException**
`LazyInitializationException: could not initialize proxy — no Session` is thrown when you access a lazy association outside an active persistence context (after the transaction ends). Common causes:
- Accessing lazy field in a web layer after the service method's transaction closed.
- Serializing an entity with Jackson — Jackson touches every field, triggering lazy loads outside a session.

Fixes:
- Fetch what you need within the transaction (JOIN FETCH / @EntityGraph).
- Use DTOs — never serialize managed entities. Map to DTO inside transaction.
- `@Transactional(readOnly = true)` on the service method that includes the access.
- `spring.jpa.open-in-view=true` (Spring Boot default!) keeps the session open for the entire HTTP request — convenient but dangerous: lazy loads are triggered in the view layer, causing silent N+1 in controllers. **Turn this off**: `spring.jpa.open-in-view=false`.

**Second-Level Cache**
The first-level cache is per-persistence-context (per transaction). The second-level cache is shared across all sessions, per EntityManagerFactory. Requires a provider (Ehcache, Caffeine, Infinispan) and explicit opt-in per entity with `@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)`. Not enabled by default. Useful for rarely-changed reference data (enums as entities, country lists). Invalidation on write is the core complexity.

**Optimistic vs Pessimistic Locking**
- **Optimistic locking** (`@Version`): No DB lock held. A numeric or timestamp version column is added. On UPDATE, Hibernate appends `WHERE version = :expectedVersion`. If another transaction incremented the version first, the update affects 0 rows — Hibernate throws `OptimisticLockException`. The caller must catch and retry. Zero contention overhead at the DB level; fails loudly under high contention.
- **Pessimistic locking** (`LockModeType.PESSIMISTIC_WRITE`): Issues `SELECT ... FOR UPDATE`. DB holds a row lock until transaction ends. Prevents concurrent reads and writes. Use for high-contention data (inventory counters, account balances) where you cannot tolerate retries or conflict.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**The persistence context**
"The persistence context is Hibernate's identity map for a single unit of work — usually scoped to one transaction. Every entity you load becomes managed: Hibernate snapshots its state and tracks changes. When you flush, it compares current values to the snapshot and issues UPDATE statements for anything that changed. You never need to call save() after modifying a loaded entity."

**The N+1 problem**
"N+1 happens when you load N parent entities with lazy collections, then iterate over them and access each collection. Hibernate fires one query per parent to load the children — one for the parents plus N for the collections. The fix I reach for first is JOIN FETCH in the query, which tells Hibernate to load children in the same SQL JOIN. For paginated results I use @EntityGraph instead because JOIN FETCH breaks SQL-level pagination. For a global improvement without changing queries I set a default_batch_fetch_size — Hibernate groups the lazy loads into IN queries."

**LazyInitializationException**
"This happens when you access a lazy proxy after the persistence context is closed — the Hibernate session is gone, so it cannot fire the query. The right fix is to load what you need inside the transaction, either with JOIN FETCH or by mapping to a DTO before returning. The wrong fix is to enable open-in-view, which keeps the session alive for the whole HTTP request and hides the problem while creating silent N+1 queries in controllers."

**Optimistic vs Pessimistic Locking**
"Optimistic locking uses a @Version column and no DB lock — it assumes conflicts are rare. On commit, Hibernate checks the version; if another transaction changed it, you get an OptimisticLockException and retry. Pessimistic uses SELECT FOR UPDATE, holding a row lock for the transaction duration. I default to optimistic; I switch to pessimistic for operations where retrying has business consequences, like decrementing inventory."

---

## 3. INTERVIEW Q&A

**[Junior]** What is dirty checking in Hibernate?
> When an entity is in the managed state, Hibernate takes a snapshot of its fields when first loaded. At flush time, Hibernate compares current values against the snapshot. If any field differs, it generates an UPDATE statement. You never need to explicitly call `save()` on entities you've modified within an active transaction — the changes are detected and flushed automatically.

**[Junior]** What is the difference between transient, managed, detached, and removed states?
> Transient: object exists in Java but has no database identity and is not tracked. Managed: attached to persistence context, changes are tracked and flushed. Detached: has a DB identity but the persistence context no longer tracks it — changes are lost unless you call merge. Removed: marked for deletion, DELETE issued on next flush.

**[Junior]** What causes a LazyInitializationException?
> Accessing a lazily-loaded association (a Hibernate proxy) after the persistence context / session has closed. The proxy needs an open session to issue the SELECT, and none is available. Common in web apps when an entity is returned from a service method (transaction ended) and the controller or serializer touches a lazy field.

**[Mid]** Explain the N+1 problem with a concrete example.
> Load 50 orders: 1 SELECT. Iterate and call `order.getItems()` on each: 50 SELECTs. Total: 51. With 10,000 orders in a batch job, that is 10,001 queries. Hibernate's JDBC driver sends them individually — at 1ms each, that is 10 seconds. JOIN FETCH collapses them to one SQL join. @EntityGraph does the same while supporting pagination. Batch fetching groups the lazy loads into INs — 50 queries → 2 queries with batchSize=25.

**[Mid]** Why can't you use JOIN FETCH with Pageable?
> JOIN FETCH multiplies rows at the SQL level (one order with 5 items becomes 5 rows). `LIMIT`/`OFFSET` applied to these multiplied rows paginates items, not orders — you might get half an order on one page. Hibernate detects this, logs a `HHH90003004` warning, fetches all rows, and paginates in memory. Fix: use `@EntityGraph`, or two queries (ID-only page query + IN-clause JOIN FETCH for the page's IDs).

**[Mid]** What does `@Version` do and when would you use it?
> Adds a version column (int or timestamp) to the entity. Hibernate appends `AND version = :v` to every UPDATE. If a concurrent transaction already incremented the version, zero rows are updated and Hibernate throws `OptimisticLockException`. Use it for any entity that multiple users or threads can modify concurrently — user profiles, orders, product stock — where conflicts are rare but must be detected.

**[Mid]** What is the difference between first-level and second-level cache?
> First-level is per-persistence-context (per transaction) — it is always active and not configurable. Loading the same entity twice in one transaction returns the same instance without a second query. Second-level is per-EntityManagerFactory (process-wide, shared across transactions) — requires explicit configuration (Ehcache, Caffeine), explicit opt-in per entity, and careful invalidation on writes. It benefits read-heavy, rarely-updated reference data.

**[Senior]** You have a batch job loading 10,000 orders with items. Walk me through your approach to avoid N+1.
> First, disable open-in-view. For the batch job: if ordering all at once, use JOIN FETCH with a SET collection type (not List, to avoid MultipleBagFetchException) or @EntityGraph. If paginating the batch, use a two-query approach: first query fetches a page of order IDs (Pageable, no fetch join), second query uses `WHERE id IN (:ids)` with JOIN FETCH for the full graph. Set `default_batch_fetch_size` as a safety net for any remaining lazy associations. Measure with a JDBC proxy (datasource-proxy or p6spy) to verify query count before and after.

**[Senior]** What is the difference between `merge` and `persist` in JPA?
> `persist` takes a transient entity, makes it managed, and schedules an INSERT. Calling persist on a detached entity throws an exception. `merge` takes either a transient or detached entity, copies its state onto a managed entity (possibly loading the existing record), and returns the managed copy. The passed-in detached object remains detached — always use the returned instance. merge is for re-attaching entities that crossed a transaction boundary (e.g., DTOs converted back to entities in a new transaction).

**[Senior]** How does Hibernate decide when to flush, and how can this cause bugs?
> Default FlushMode is AUTO: Hibernate flushes before executing a query that might be affected by pending changes (to ensure consistency), and before transaction commit. The bug scenario: you modify a managed entity, then issue a native query in the same transaction. With FlushMode.AUTO, the native query does not trigger an auto-flush (Hibernate cannot inspect native SQL for affected tables). You call `entityManager.flush()` explicitly before the native query to ensure DB consistency. Another bug: FlushMode.COMMIT skips the pre-query flush entirely, so within-transaction queries return stale data.

**[Senior]** When would you choose pessimistic locking over optimistic?
> Optimistic is the default: zero DB overhead, fails only on commit under conflict, good when conflicts are rare (most web apps). Pessimistic with `SELECT ... FOR UPDATE` is correct when: retry cost is high (you have already done expensive computation), contention is high (inventory last-item race), or business logic cannot be idempotent (monetary transfers). Pessimistic locking must be kept short to avoid lock waits cascading. Using SKIP LOCKED (`LockModeType.PESSIMISTIC_WRITE` + `javax.persistence.lock.timeout=0`) for queue-style polling is a valid PostgreSQL pattern.

---

## 4. GOTCHAS & TRAPS

**Trap: "Calling save() on a managed entity is necessary to persist changes."**
No. Dirty checking handles it. Calling `repository.save()` on a managed entity with an ID triggers a `merge()` internally, which is harmless but redundant. The extra call is a code smell that signals misunderstanding of the persistence context.

**Trap: "EAGER fetch prevents N+1."**
EAGER means "always load," not "load in one query." Hibernate may still issue N separate SELECTs for EAGER associations unless you use JOIN FETCH. EAGER + no JOIN FETCH = N+1, always.

**Trap: "I got MultipleBagFetchException — JPA can't load two collections."**
Hibernate forbids JOIN FETCHing two List/Bag collections simultaneously (ambiguous result set). Fix: change one or both to `Set<>`. Or split into two queries. Or use @EntityGraph with subgraphs.

**Trap: "open-in-view=true keeps things simple."**
It keeps the Hibernate session alive for the entire HTTP request cycle, including the controller and serialization phases. Any lazy access anywhere in that pipeline fires a SELECT — usually undiscovered until production load. Turn it off (`spring.jpa.open-in-view=false`) and force explicit loading decisions.

**Trap: "I put @Transactional on the repository method."**
Spring Data repositories are already transactional. Adding @Transactional to the repository interface or its methods can override the transaction settings unexpectedly, especially if the caller's transaction should propagate. Transaction management belongs at the service layer.

**Trap: "Optimistic lock throws an exception immediately after the conflicting write."**
No. The exception is thrown at flush/commit time, not at the point of the field mutation. The detection happens when Hibernate issues the UPDATE with `AND version = expected_version` and finds 0 rows updated.

---

## 5. COMPARISON TABLES

### Entity States

| State     | In PC | Has ID | Tracked | Transition To Managed |
|-----------|-------|--------|---------|----------------------|
| Transient | No    | No     | No      | persist()            |
| Managed   | Yes   | Yes*   | Yes     | (already managed)    |
| Detached  | No    | Yes    | No      | merge()              |
| Removed   | Yes   | Yes    | Yes     | (scheduled DELETE)   |

*ID assigned after INSERT flush for IDENTITY strategy.

### N+1 Fix Comparison

| Fix              | Query Count | Works With Pageable | Code Change | Multiple Collections |
|------------------|-------------|---------------------|-------------|----------------------|
| JOIN FETCH       | 1           | No (in-memory page) | @Query      | Set only (not List)  |
| @EntityGraph     | 1           | Yes                 | Annotation  | Multiple supported   |
| Batch Fetching   | ceil(N/size)| Yes                 | Config/annotation | Yes (per collection) |
| DTO Projection   | 1           | Yes                 | @Query      | Via aggregation      |

### Optimistic vs Pessimistic Locking

| Aspect              | Optimistic (@Version)          | Pessimistic (FOR UPDATE)       |
|---------------------|--------------------------------|--------------------------------|
| DB lock held        | No                             | Yes (row lock)                 |
| Conflict detected   | At commit                      | At SELECT time (blocks)        |
| Under low contention| Zero overhead                  | Slight overhead                |
| Under high contention| Many retries / failures       | Serialized (no wasted work)    |
| Exception type      | OptimisticLockException        | LockTimeoutException           |
| Use case            | General updates                | Inventory, account balances    |

### Flush Modes

| Mode         | Flushes Before Query | Flushes on Commit | Risk                           |
|--------------|----------------------|-------------------|--------------------------------|
| AUTO         | Yes (JPQL queries)   | Yes               | Native queries bypass auto-flush |
| COMMIT       | No                   | Yes               | Queries see stale data in same TX |
| MANUAL       | No                   | No                | You control entirely            |
| ALWAYS       | Yes (all queries)    | Yes               | Over-flushes; performance hit  |

---

## 6. CODE SNIPPETS

### N+1 Reproduction and Four Fixes

```java
// SETUP: Order has a @OneToMany(fetch=LAZY) List<OrderItem> items

// ====== PROBLEM: N+1 ======
List<Order> orders = orderRepository.findAll();  // 1 SELECT: SELECT * FROM orders
for (Order o : orders) {
    System.out.println(o.getItems().size());     // N SELECTs: SELECT * FROM order_items WHERE order_id=?
}
// EXPECTED OUTPUT (with logging: show_sql=true):
// Hibernate: select o.* from orders o
// Hibernate: select oi.* from order_items oi where oi.order_id=1
// Hibernate: select oi.* from order_items oi where oi.order_id=2
// ... (50 extra queries for 50 orders = 51 total)

// ====== FIX 1: JOIN FETCH ======
@Query("SELECT DISTINCT o FROM Order o JOIN FETCH o.items")
List<Order> findAllWithItems();
// EXPECTED OUTPUT (1 query):
// Hibernate: select distinct o.*, oi.* from orders o inner join order_items oi on o.id=oi.order_id

// ====== FIX 2: @EntityGraph ======
@EntityGraph(attributePaths = "items")
List<Order> findAll();  // override base method
// EXPECTED OUTPUT (1 query):
// Hibernate: select o.*, oi.* from orders o left outer join order_items oi on o.id=oi.order_id

// ====== FIX 3: Batch Fetching ======
// application.properties:
// spring.jpa.properties.hibernate.default_batch_fetch_size=25

// OR on the entity mapping:
@OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
@BatchSize(size = 25)
private List<OrderItem> items;

// EXPECTED OUTPUT (ceil(50/25) = 2 queries for 50 orders):
// Hibernate: select oi.* from order_items oi where oi.order_id in (?,?,?,...) -- 25 IDs
// Hibernate: select oi.* from order_items oi where oi.order_id in (?,?,?,...) -- 25 IDs

// ====== FIX 4: DTO Projection ======
@Query("SELECT new com.example.dto.OrderSummaryDto(o.id, o.status, COUNT(i)) " +
       "FROM Order o LEFT JOIN o.items i GROUP BY o.id, o.status")
List<OrderSummaryDto> findOrderSummaries();
// EXPECTED OUTPUT (1 query, no entity hydration):
// Hibernate: select o.id, o.status, count(i.id) from orders o left join order_items i ... group by o.id, o.status
```

### @Version Optimistic Locking

```java
@Entity
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private Long id;

    private String name;
    private int stockQuantity;

    @Version
    private Long version;  // Hibernate manages this column automatically
}

// Service layer — handling the conflict:
@Transactional
public void decrementStock(Long productId, int qty) {
    Product product = productRepository.findById(productId)
        .orElseThrow(() -> new EntityNotFoundException("Product " + productId));
    if (product.getStockQuantity() < qty) {
        throw new InsufficientStockException();
    }
    product.setStockQuantity(product.getStockQuantity() - qty);
    // On flush: UPDATE products SET stock_quantity=?, version=version+1 WHERE id=? AND version=?
    // If version mismatch: 0 rows updated -> Hibernate throws OptimisticLockException
}

// EXPECTED SQL (with version=3):
// UPDATE products SET stock_quantity=9, version=4 WHERE id=1 AND version=3
// If another thread already updated: 0 rows affected -> OptimisticLockException
```

### Two-Query Pagination (JOIN FETCH + Pageable fix)

```java
// Step 1: fetch page of IDs only
@Query("SELECT o.id FROM Order o WHERE o.status = :status")
Page<Long> findIdsByStatus(@Param("status") OrderStatus status, Pageable pageable);
// EXPECTED OUTPUT: Page<Long> with correct totalElements from COUNT(*)

// Step 2: fetch full graph for only those IDs
@Query("SELECT DISTINCT o FROM Order o JOIN FETCH o.items WHERE o.id IN :ids")
List<Order> findByIdsWithItems(@Param("ids") List<Long> ids);
// EXPECTED OUTPUT: N entities with items loaded in 1 JOIN query (N = page size, e.g. 20)

// Service usage:
Page<Long> idPage = orderRepository.findIdsByStatus(status, pageable);
List<Order> orders = orderRepository.findByIdsWithItems(idPage.getContent());
// TOTAL: 2 queries regardless of dataset size; pagination is correct
```

---

## 7. RED FLAGS

**Red flag:** "I call `save()` after every field modification to make sure changes are saved."
**Stronger:** Changes to managed entities are detected by dirty checking and flushed automatically on transaction commit. Calling save() on managed entities is redundant. Understanding this demonstrates you know how the persistence context works.

**Red flag:** "I turned on open-in-view to fix LazyInitializationException."
**Stronger:** open-in-view masks the root cause and introduces silent N+1 queries in the presentation layer. The correct fix is to load required associations within the transaction using JOIN FETCH or @EntityGraph, then return DTOs — not entities — to the controller.

**Red flag:** "EAGER loading fixes N+1."
**Stronger:** EAGER means Hibernate always loads the association, but it may still use N separate SELECTs. N+1 is a fetch strategy problem, not a timing problem. JOIN FETCH or @EntityGraph forces a SQL JOIN — that is the actual fix.

**Red flag:** "I use `@Transactional` on repository methods to ensure consistency."
**Stronger:** Spring Data repositories are already transactional. Transaction boundaries belong at the service layer to span multiple repository calls atomically. Annotating repository methods overrides the defaults and can break propagation.

**Red flag:** "Optimistic locking fails immediately when a conflict happens."
**Stronger:** The OptimisticLockException is thrown at flush/commit time, not when the field is set. Hibernate appends `AND version = ?` to the UPDATE SQL; if zero rows are updated, it throws. The application must catch this exception and retry the entire operation from a fresh read.

**Red flag:** "I use `List<>` with multiple JOIN FETCHes."
**Stronger:** Hibernate disallows fetching multiple bag (List) collections simultaneously — this causes MultipleBagFetchException. Use `Set<>` for collections you plan to JOIN FETCH, or separate the fetches into distinct queries.

---

## 8. CHEAT SHEET

```
PERSISTENCE CONTEXT:
  Scope: one transaction (default transaction-scoped)
  First-level cache: same entity class + ID = same Java instance (no 2nd SELECT)
  Dirty checking: automatic field diff at flush time
  Flush triggers: before JPQL queries (AUTO), on commit

ENTITY STATES:
  Transient  → persist()  → Managed
  Managed    → transaction ends → Detached
  Detached   → merge()    → Managed (new managed copy returned)
  Managed    → remove()   → Removed → DELETE on flush

N+1 (most-asked JPA topic):
  CAUSE: lazy collection accessed in a loop = 1 SELECT per parent
  FIX 1: JOIN FETCH in @Query (1 SQL join; NO Pageable)
  FIX 2: @EntityGraph on repository method (LEFT JOIN; YES Pageable)
  FIX 3: @BatchSize(size=N) or default_batch_fetch_size=N (IN clause batching)
  FIX 4: DTO projection via constructor expression (no entity, best perf)
  TWO-QUERY: page of IDs (pageable) → IN-clause JOIN FETCH for that page

LazyInitializationException:
  CAUSE: lazy proxy accessed after session closed
  BAD FIX: open-in-view=true (silent N+1, don't do it)
  GOOD FIX: fetch in @Query / @EntityGraph + return DTO

LOCKING:
  @Version (optimistic): no DB lock; version column; fails at commit; retry
  PESSIMISTIC_WRITE: SELECT FOR UPDATE; row lock; blocks concurrent access

FLUSH MODES:
  AUTO (default): flush before JPQL queries + on commit
  COMMIT: flush only on commit (native queries see stale data)
  Manual flush: entityManager.flush() before native queries

SECOND-LEVEL CACHE:
  Shared across transactions; not enabled by default
  Requires provider (Ehcache/Caffeine) + @Cache on entity
  Good for: read-heavy, rarely-changed reference data

DANGEROUS DEFAULTS:
  spring.jpa.open-in-view=true  ← set to FALSE
  @ManyToOne default = EAGER    ← override to LAZY
  MultipleBagFetchException     ← use Set<>, not List<> for multiple JOIN FETCHes
```

---

## 9. RAPID-FIRE

Q: What is the persistence context?
A: A transaction-scoped first-level cache that tracks managed entities and auto-flushes changes.

Q: What is dirty checking?
A: Hibernate compares entity state to load-time snapshot at flush; issues UPDATE if changed.

Q: Do you need to call save() after modifying a managed entity?
A: No — dirty checking handles it automatically.

Q: What triggers LazyInitializationException?
A: Accessing a lazy proxy after the Hibernate session / persistence context has closed.

Q: What is the worst fix for LazyInitializationException?
A: open-in-view=true — causes silent N+1 in the presentation layer.

Q: How does JOIN FETCH differ from EAGER fetch?
A: JOIN FETCH forces a SQL JOIN in one query; EAGER may still fire N separate SELECTs.

Q: Why can't you use JOIN FETCH with Pageable?
A: JOIN FETCH multiplies rows; SQL LIMIT paginates rows not entities — Hibernate falls back to in-memory pagination.

Q: What is the solution for JOIN FETCH + Pageable?
A: Two queries: page of IDs with Pageable, then IN-clause JOIN FETCH for those IDs. Or @EntityGraph.

Q: What does @BatchSize(size=25) do?
A: Batches lazy loads into IN clauses — 50 lazy selects become ceil(50/25)=2 queries.

Q: What exception does @Version throw on conflict?
A: OptimisticLockException — thrown at commit time, not when the field is set.

Q: When is pessimistic locking better than optimistic?
A: High contention, retrying is costly, or the operation cannot be idempotent (e.g., inventory decrement).

Q: What is MultipleBagFetchException?
A: Hibernate cannot JOIN FETCH two List/Bag collections simultaneously — use Set<> instead.

Q: What is the second-level cache?
A: A cross-transaction, process-wide cache for entities — needs explicit provider and @Cache annotation.

Q: What does FlushMode.COMMIT risk?
A: Queries within the same transaction see stale data because pending changes aren't flushed before the query.

Q: What SQL does optimistic locking add to UPDATE?
A: AND version = :expectedVersion — if 0 rows updated, Hibernate throws OptimisticLockException.
