# Module 15 — Spring Data JPA

---

## 1. CORE REFRESHER

Spring Data JPA is an abstraction layer over JPA (Java Persistence API), which itself is a specification implemented by Hibernate. Spring Data reduces boilerplate by generating repository implementations from method name conventions and interface declarations.

**Entity mapping essentials**
- `@Entity` + `@Table(name = "...")` — marks the class as a JPA entity.
- `@Id` + `@GeneratedValue` — defines the primary key; common strategies: `IDENTITY` (DB auto-increment, PostgreSQL `SERIAL`/`BIGSERIAL`), `SEQUENCE` (DB sequence, preferred for batch inserts because Hibernate can pre-allocate IDs), `UUID`.
- `@Column` — maps to a column; `nullable`, `unique`, `length`, `columnDefinition` are the useful attributes.
- `@Transient` — field is not persisted.
- Always override `equals`/`hashCode` based on the natural business key or ID, not on all fields. Using Lombok `@EqualsAndHashCode` on all fields causes bugs with lazy proxies.

**Relationship mappings — the owning side rule**
- `@OneToMany` / `@ManyToOne` — in a bidirectional relationship, `@ManyToOne` is the **owning side** (holds the foreign key column). `@OneToMany` uses `mappedBy` to reference the field in the owning side.
- `@ManyToMany` — requires a join table. One side owns the join table (has `@JoinTable`); the other uses `mappedBy`. Inserts and deletes on the join table are only triggered through the owning side.
- `@OneToOne` — the side with `@JoinColumn` is the owning side.
- **The owning side controls persistence of the relationship.** If you only set the `@OneToMany` (inverse) side, the foreign key is not written to the DB.

**Fetch type defaults (interview trap)**
- `@OneToMany` — default **LAZY**
- `@ManyToMany` — default **LAZY**
- `@ManyToOne` — default **EAGER**
- `@OneToOne` — default **EAGER**

The EAGER defaults on `@ManyToOne` and `@OneToOne` are the root cause of unexpected N+1 and over-fetching. Explicitly set `fetch = FetchType.LAZY` on `@ManyToOne` unless you have a proven reason to eager-load.

**Cascading**
`CascadeType.ALL` on a `@OneToMany` means persist/merge/remove/detach/refresh all propagate to children. `CascadeType.REMOVE` on a `@ManyToMany` is dangerous — deleting the parent deletes all associated entities, which may be shared. Use `orphanRemoval = true` on `@OneToMany` to automatically delete orphaned children when removed from the collection.

**Derived query methods**
Spring Data generates SQL from method names on the `JpaRepository`. The naming convention is `find/read/get/count/exists` + `By` + field path + optional keyword.

- `findByEmail(String email)` → `SELECT * FROM users WHERE email = ?`
- `findByLastNameAndActive(String lastName, boolean active)` → `WHERE last_name = ? AND active = ?`
- `findTop5ByOrderByCreatedAtDesc()` → `SELECT * ... ORDER BY created_at DESC LIMIT 5`
- `countByStatus(Status status)` → `SELECT COUNT(*) WHERE status = ?`
- `existsByEmail(String email)` → `SELECT 1 WHERE email = ?` (returns boolean)
- `deleteByStatus(Status status)` — must be in a `@Transactional` method.

Derived methods are readable for simple queries; anything with more than two conditions should be a `@Query`.

**@Query — JPQL vs native**
- `@Query("SELECT u FROM User u WHERE u.email = :email")` — JPQL (works across DB dialects, references entity/field names).
- `@Query(value = "SELECT * FROM users WHERE email = :email", nativeQuery = true)` — raw SQL (PostgreSQL-specific; use when JPQL cannot express the query).
- Use `:paramName` for named parameters with `@Param` annotation.
- JPQL `JOIN FETCH` inside `@Query` is the primary fix for N+1 (covered deeply in Module 16).

**Specifications / Criteria API for dynamic queries**
When filters are optional (e.g., a search endpoint with 10 optional parameters), `Specification<T>` lets you compose predicates dynamically without string concatenation. Repository must extend `JpaSpecificationExecutor<T>`.

```java
Specification<Product> spec = Specification
    .where(hasCategory(category))
    .and(hasPriceAbove(minPrice))
    .and(isActive());
repository.findAll(spec, pageable);
```

Each `Specification` is a function `(root, query, criteriaBuilder) -> Predicate`. Return `null` (or `cb.conjunction()`) to skip the predicate when the filter is absent.

**Pagination + sorting**
- `PagingAndSortingRepository` / `JpaRepository` support `Pageable` parameter.
- `PageRequest.of(page, size, Sort.by("createdAt").descending())`
- `Page<T>` contains `content`, `totalElements`, `totalPages`, `number`.
- `Slice<T>` skips the `COUNT(*)` query — useful for "load more" UI patterns.
- For native queries with pagination, supply `countQuery` attribute on `@Query`.

**Auditing**
Enable with `@EnableJpaAuditing` on a config class. On entity:
- `@CreatedDate`, `@LastModifiedDate` — populated automatically (fields must be `Instant` or `LocalDateTime`).
- `@CreatedBy`, `@LastModifiedBy` — populated from `AuditorAware<T>` bean (return `Optional` of the current user).
- Annotate entity with `@EntityListeners(AuditingEntityListener.class)`.

**N+1 lead-in**
Every `@OneToMany` with `FetchType.LAZY` (the default) that you access outside the original query fires one additional SELECT per parent row. This is the N+1 problem. The full treatment is Module 16, but the root is here: lazy collections are proxies that trigger a new query when accessed. The fix starts with `JOIN FETCH` in `@Query`.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**Owning side of a relationship**
"In a bidirectional JPA relationship, the owning side is the entity that holds the foreign key column in the database — for a one-to-many that is always the many side, the `@ManyToOne`. JPA only writes the foreign key when you set the owning side. If you only add the child to the `@OneToMany` collection on the parent without also setting the `@ManyToOne` reference on the child, the FK column stays null."

**Derived query methods**
"Spring Data JPA reads the method name and generates the JPQL at startup. It is a DSL: `findBy` introduces predicates, field names map to entity properties, and keywords like `And`, `Or`, `Between`, `Like` compose conditions. I use them for simple lookups; once I need more than two conditions or optional filters I switch to `@Query` or Specifications to keep things readable."

**Fetch type defaults**
"`@ManyToOne` and `@OneToOne` are EAGER by default — Hibernate loads the associated entity in the same query whether you asked for it or not. `@OneToMany` and `@ManyToMany` are LAZY. The EAGER defaults are a trap because they cause over-fetching and are the gateway to N+1 problems. My default is to set `@ManyToOne` to LAZY and fetch explicitly when I need the association."

**Specifications**
"Specifications let you build queries from optional predicates at runtime without concatenating JPQL strings. Each specification is a predicate factory; you compose them with `and`, `or`, `not`. If a filter parameter is null, you return a conjunction (no-op predicate) and that condition is skipped. The result is type-safe and composable."

---

## 3. INTERVIEW Q&A

**[Junior]** What is the difference between JPA and Hibernate?
> JPA is a specification (javax.persistence / jakarta.persistence) that defines annotations and APIs for ORM. Hibernate is the most popular implementation of that spec. Spring Data JPA uses Hibernate as the default JPA provider. You program to the JPA spec (annotations, EntityManager) but Hibernate does the actual SQL generation and execution.

**[Junior]** What is the owning side of a JPA relationship and why does it matter?
> The owning side is the entity whose table holds the foreign key column. For `@OneToMany`/`@ManyToOne`, the `@ManyToOne` side is always the owner. It matters because JPA only writes the FK when you set the owning side. Adding a child only to the `@OneToMany` collection without setting the `@ManyToOne` back-reference results in a null FK column in the database — a common silent bug.

**[Junior]** What are the fetch type defaults for each relationship annotation?
> `@ManyToOne` → EAGER, `@OneToOne` → EAGER, `@OneToMany` → LAZY, `@ManyToMany` → LAZY. The EAGER defaults on `@ManyToOne` and `@OneToOne` are widely considered a design mistake — they load associated data unconditionally. Always override to LAZY unless profiling proves the eager load is an optimization.

**[Junior]** What does `@Transient` do?
> Marks a field as not persisted to the database. It is not included in INSERT, UPDATE, or SELECT statements. Use it for computed properties derived from persistent fields.

**[Mid]** When would you use a derived query method vs `@Query`?
> Derived methods for simple, stable conditions (one or two equality/range checks). `@Query` when: the query has more than two predicates, you need JOIN FETCH for performance, you need aggregation, you need PostgreSQL-specific syntax, or the generated SQL would be unreadable. Specifications when filters are optional/dynamic.

**[Mid]** What is the difference between `Page<T>` and `Slice<T>`?
> `Page<T>` executes an additional `COUNT(*)` query to determine `totalElements` and `totalPages`. `Slice<T>` skips the count query and only knows whether a next page exists (`hasNext()`). Use `Slice` for infinite scroll or "load more" patterns where total count is not needed, for better performance on large tables.

**[Mid]** How do you implement dynamic filtering with multiple optional parameters?
> Use the Specifications API (`JpaSpecificationExecutor`). Each filter parameter becomes a `Specification` that returns `null` or `cb.conjunction()` when the parameter is absent. Compose with `Specification.where().and().and()`. This avoids string-based JPQL construction and keeps each filter independently testable.

**[Mid]** How does JPA auditing work in Spring Boot?
> Add `@EnableJpaAuditing` to a config class. Annotate entity with `@EntityListeners(AuditingEntityListener.class)`. Use `@CreatedDate` / `@LastModifiedDate` on `Instant` or `LocalDateTime` fields — Spring populates them on insert and update. For user-aware auditing, implement `AuditorAware<String>` returning `Optional.of(currentUser)` and add `@CreatedBy` / `@LastModifiedBy` fields.

**[Mid]** What is `CascadeType.REMOVE` and when is it dangerous?
> It propagates `EntityManager.remove()` from parent to children. Dangerous on `@ManyToMany` because the associated entities may be shared between multiple parents — cascading remove deletes them all. Safe on `@OneToMany` where children are exclusively owned. Prefer `orphanRemoval = true` on `@OneToMany` for child lifecycle management; it is more explicit.

**[Senior]** How would you implement a search endpoint with 8 optional filters, pagination, and sorting?
> Extend `JpaSpecificationExecutor<Product>` on the repository. Create a `ProductSpecifications` utility class with static factory methods, each returning a `Specification<Product>` that checks if the parameter is non-null before constructing the predicate. In the service, compose with `Specification.where(...).and(...).and(...)`, skipping null specs. Pass the resulting `Specification` and `Pageable` to `findAll(spec, pageable)`. For sorting on JOINed fields, use `CriteriaQuery.orderBy` within a specification or map sort aliases in the controller.

**[Senior]** A `@Query` with `JOIN FETCH` and a `Pageable` parameter throws a warning about applying pagination in memory. Why and how do you fix it?
> Hibernate cannot apply SQL `LIMIT`/`OFFSET` when `JOIN FETCH` is in the query because the join multiplies rows (one order with 3 items appears 3 times). Hibernate fetches ALL rows and applies pagination in-memory — `HHH90003004` warning. Fix: use a two-query approach. First query fetches IDs with pagination (no JOIN FETCH, just the filtering + ordering). Second query uses `WHERE id IN (:ids)` with JOIN FETCH to load the full object graph for only that page. Alternatively, use `@EntityGraph` on the repository method, which Spring Data applies correctly for paginated queries.

**[Senior]** Why is it a bad idea to use `CascadeType.ALL` everywhere?
> `CascadeType.ALL` includes `MERGE` and `REMOVE`, which can cause unintended cascading merges of detached entities (overwriting DB state) and accidental deletion of entities. It is also verbose — explicitly listing needed cascade types (`PERSIST`, `MERGE`) makes the intent clear. For shared entities in `@ManyToMany`, `CascadeType.REMOVE` is outright dangerous.

---

## 4. GOTCHAS & TRAPS

**Trap: "Setting only the parent side of a bidirectional relationship"**
Adding a `Child` to `parent.getChildren()` without setting `child.setParent(parent)` means the FK column is null — the `@OneToMany` side is inverse (mappedBy). Fix: set both sides, or use a helper method `parent.addChild(child)` that sets both.

**Trap: "FetchType.EAGER guarantees one query"**
No. Hibernate may still issue separate SELECT statements for EAGER associations (N+1) unless you use `JOIN FETCH`. EAGER means "always load" not "load in one query."

**Trap: "Spring Data deletes via derived query without @Transactional"**
`deleteBy*` methods must be called within a transaction. Without `@Transactional` on the calling service method, Spring Data will throw an exception or silently fail depending on the configuration.

**Trap: "Native query pagination is automatic"**
For `@Query(nativeQuery = true)` with `Pageable`, you must provide a `countQuery` attribute — Spring Data cannot derive the count query from arbitrary native SQL.

**Trap: "UUID as primary key with IDENTITY generation strategy"**
`@GeneratedValue(strategy = GenerationType.IDENTITY)` does not work for UUID. Use `@UuidGenerator` (Hibernate 6+) or `@GeneratedValue(generator = "UUID")` with the appropriate generator. Or generate the UUID in Java and assign it before persist.

**Trap: "Lombok @Data on entities"**
`@Data` generates `equals`/`hashCode` using all fields, which breaks Hibernate lazy proxy equality (proxy != entity for the same DB row) and causes `StackOverflowError` on bidirectional relationships (circular toString). Use `@Getter` + `@Setter` + manually implement `equals`/`hashCode` based on ID.

---

## 5. COMPARISON TABLES

### Fetch Type Defaults

| Annotation    | Default Fetch | Recommended Override |
|---------------|---------------|----------------------|
| @ManyToOne    | EAGER         | LAZY                 |
| @OneToOne     | EAGER         | LAZY                 |
| @OneToMany    | LAZY          | Keep LAZY            |
| @ManyToMany   | LAZY          | Keep LAZY            |

### Query Approach Selection

| Scenario                               | Best Approach        |
|----------------------------------------|----------------------|
| 1-2 field equality/range lookup        | Derived query method |
| Complex fixed query, JOIN FETCH needed | @Query (JPQL)        |
| PostgreSQL-specific function/syntax    | @Query (nativeQuery) |
| Multiple optional filter parameters    | Specification        |
| Aggregation + grouping                 | @Query or native     |

### Page vs Slice

| Feature              | Page<T>        | Slice<T>       |
|----------------------|----------------|----------------|
| COUNT(*) query       | Yes            | No             |
| totalElements field  | Yes            | No             |
| hasNext()            | Yes            | Yes            |
| Use case             | Numbered pages | Infinite scroll|
| Performance          | Slower (2 queries) | Faster (1 query) |

### Cascade Types

| CascadeType | Propagates         | Safe on @OneToMany | Dangerous on @ManyToMany |
|-------------|--------------------|--------------------|--------------------------|
| PERSIST     | save/persist       | Yes                | No                       |
| MERGE       | merge/update       | Yes                | Sometimes                |
| REMOVE      | delete             | Yes (owned only)   | Yes — deletes shared entities |
| REFRESH     | refresh from DB    | Yes                | Yes                      |
| DETACH      | detach from context| Rarely needed      | Rarely needed            |
| ALL         | All of above       | Use cautiously     | Dangerous                |

---

## 6. CODE SNIPPETS

### Entity with Auditing and Correct Relationship Mapping

```java
@Entity
@Table(name = "orders")
@EntityListeners(AuditingEntityListener.class)
@Getter @Setter
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
    @SequenceGenerator(name = "order_seq", sequenceName = "order_seq", allocationSize = 50)
    private Long id;

    @Column(nullable = false)
    private String reference;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private OrderStatus status;

    // Owning side is OrderItem (@ManyToOne) — mappedBy refers to OrderItem.order
    @OneToMany(mappedBy = "order", cascade = CascadeType.PERSIST, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    @ManyToOne(fetch = FetchType.LAZY)  // explicitly LAZY — overriding default EAGER
    @JoinColumn(name = "customer_id")
    private Customer customer;

    @CreatedDate
    @Column(updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    // Helper: keeps both sides in sync
    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);  // sets the owning side — FK is written
    }
}
```

### Repository with Derived Method, @Query, and Specification Support

```java
public interface OrderRepository extends JpaRepository<Order, Long>,
                                         JpaSpecificationExecutor<Order> {

    // Derived method — generates: SELECT o FROM Order o WHERE o.status = ?1
    List<Order> findByStatus(OrderStatus status);
    // EXPECTED OUTPUT: list of orders where status = given value

    // JPQL with JOIN FETCH — loads customer in same query, fixes N+1
    @Query("SELECT o FROM Order o JOIN FETCH o.customer WHERE o.status = :status")
    List<Order> findByStatusWithCustomer(@Param("status") OrderStatus status);
    // EXPECTED OUTPUT: list of orders + customer data in single SQL join

    // Pageable support with count query for native
    @Query(value = "SELECT * FROM orders WHERE status = :status",
           countQuery = "SELECT COUNT(*) FROM orders WHERE status = :status",
           nativeQuery = true)
    Page<Order> findByStatusNative(@Param("status") String status, Pageable pageable);
    // EXPECTED OUTPUT: Page object with content, totalElements, totalPages

    boolean existsByReference(String reference);
    // EXPECTED OUTPUT: true/false — single SELECT 1 WHERE reference = ?

    @Transactional
    void deleteByStatusAndCreatedAtBefore(OrderStatus status, Instant cutoff);
    // EXPECTED OUTPUT: DELETE FROM orders WHERE status = ? AND created_at < ?
}
```

### Dynamic Specification

```java
public class OrderSpecifications {

    public static Specification<Order> hasStatus(OrderStatus status) {
        return (root, query, cb) ->
            status == null ? null : cb.equal(root.get("status"), status);
    }

    public static Specification<Order> createdAfter(Instant from) {
        return (root, query, cb) ->
            from == null ? null : cb.greaterThanOrEqualTo(root.get("createdAt"), from);
    }

    public static Specification<Order> forCustomer(Long customerId) {
        return (root, query, cb) ->
            customerId == null ? null : cb.equal(root.join("customer").get("id"), customerId);
    }
}

// Usage in service:
Specification<Order> spec = Specification
    .where(OrderSpecifications.hasStatus(status))
    .and(OrderSpecifications.createdAfter(from))
    .and(OrderSpecifications.forCustomer(customerId));

Page<Order> results = orderRepository.findAll(spec,
    PageRequest.of(0, 20, Sort.by("createdAt").descending()));
// EXPECTED OUTPUT: Page<Order> filtered by only the non-null parameters
```

---

## 7. RED FLAGS

**Red flag:** "I always put `@ManyToOne` as EAGER because I usually need the data."
**Stronger:** EAGER load happens for every query against the owning entity, even when you do not need the association. It couples load behavior to the mapping rather than the use case, triggers the N+1 pattern when combined with collections, and cannot be overridden in JPQL. Default to LAZY; fetch explicitly with JOIN FETCH or @EntityGraph when you need it.

**Red flag:** "I use `CascadeType.ALL` to save time."
**Stronger:** CascadeType.ALL is a shortcut that includes REMOVE and MERGE, both of which can cause data loss or unintended overwrites. On `@ManyToMany` it will delete shared entities. List the specific cascade types you need.

**Red flag:** "I use derived query methods for all queries."
**Stronger:** Derived methods become unreadable beyond two conditions (`findByStatusAndCustomer_CityAndCreatedAtAfterAndPriceGreaterThan...`). They also generate suboptimal SQL for complex conditions and do not support JOIN FETCH. Use `@Query` for anything non-trivial.

**Red flag:** "Hibernate generates the same SQL for EAGER and JOIN FETCH."
**Stronger:** No. EAGER triggers a separate SELECT per associated entity unless you explicitly JOIN FETCH. JOIN FETCH is a JPQL directive that forces a SQL JOIN and loads the association in one query. EAGER + no JOIN FETCH = N+1.

**Red flag:** "I add `@Transactional` to every repository method."
**Stronger:** Spring Data JPA repository methods are already transactional by default. Adding `@Transactional` to every service method or worse to repository interfaces is cargo-cult and can interfere with transaction propagation. Apply `@Transactional` at the service layer for operations that span multiple repository calls.

---

## 8. CHEAT SHEET

```
FETCH DEFAULTS (memorize):
  @ManyToOne  → EAGER  (bad default — always override to LAZY)
  @OneToOne   → EAGER  (override to LAZY unless always needed)
  @OneToMany  → LAZY   (correct default)
  @ManyToMany → LAZY   (correct default)

OWNING SIDE = side with the FK column = @ManyToOne side
  mappedBy = name of the field in the OWNING side entity
  FK is only written when you set the OWNING side

CASCADE:
  PERSIST / MERGE = safe on @OneToMany (owned children)
  REMOVE          = safe on @OneToMany with orphanRemoval, DANGEROUS on @ManyToMany
  orphanRemoval=true  = delete child when removed from parent collection

GENERATION STRATEGIES:
  IDENTITY  = DB auto-increment (PostgreSQL SERIAL) — bad for batch insert
  SEQUENCE  = DB sequence with allocationSize — good for batch insert
  UUID      = use @UuidGenerator (Hibernate 6+)

QUERY HIERARCHY:
  Simple lookup       → derived method  (findByEmailAndActive)
  Fixed complex query → @Query JPQL     (JOIN FETCH lives here)
  PostgreSQL-specific → @Query native + countQuery
  Optional filters    → Specification + JpaSpecificationExecutor

PAGINATION:
  Page<T>  = content + totalElements + totalPages (2 queries)
  Slice<T> = content + hasNext() (1 query, no COUNT)
  PageRequest.of(page, size, Sort.by("field").descending())

AUDITING:
  @EnableJpaAuditing on @Configuration
  @EntityListeners(AuditingEntityListener.class) on entity
  @CreatedDate / @LastModifiedDate on Instant fields
  @CreatedBy / @LastModifiedBy + AuditorAware<T> bean

N+1 ENTRY POINT:
  @OneToMany LAZY accessed outside query = 1 SELECT per parent row
  Fix: JOIN FETCH in @Query (Module 16)
```

---

## 9. RAPID-FIRE

Q: What is the owning side of a @OneToMany / @ManyToOne relationship?
A: The @ManyToOne side — it holds the FK column.

Q: What does `mappedBy` do?
A: Marks the inverse (non-owning) side; tells JPA the FK is owned by the other entity's field.

Q: What is the default fetch type for @ManyToOne?
A: EAGER — and you should almost always override it to LAZY.

Q: What is the default fetch type for @OneToMany?
A: LAZY.

Q: How do you handle multiple optional filter parameters in a query?
A: Specification<T> with JpaSpecificationExecutor; each spec returns null predicate when param is absent.

Q: What is the difference between Page<T> and Slice<T>?
A: Page fires a COUNT(*) query; Slice does not — use Slice for infinite scroll.

Q: What annotation enables automatic timestamp population?
A: @CreatedDate / @LastModifiedDate with @EnableJpaAuditing.

Q: When is a derived query method insufficient?
A: When you need JOIN FETCH, aggregation, optional filters, or more than two predicates.

Q: What does orphanRemoval = true do?
A: Deletes a child entity from the DB when it is removed from the parent collection.

Q: Why is @Data dangerous on JPA entities?
A: Generates equals/hashCode on all fields — breaks lazy proxy equality and causes circular toString on bidirectional relationships.

Q: How do you sequence IDs efficiently for batch inserts?
A: Use GenerationType.SEQUENCE with allocationSize matching your batch size.

Q: How do you write a native query with pagination?
A: @Query(nativeQuery=true) with a separate countQuery attribute.

Q: What does CascadeType.REMOVE do on @ManyToMany?
A: Deletes the associated entities — dangerous because they may be shared.

Q: Which side of @ManyToMany owns the join table?
A: The side annotated with @JoinTable; the other side uses mappedBy.
