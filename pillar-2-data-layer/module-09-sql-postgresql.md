# Module 09 — SQL & PostgreSQL

---

## 1. CORE REFRESHER

### Joins
A JOIN combines rows from two or more tables based on a related column. The join type determines what happens to rows with no match.

- **INNER JOIN** — only rows where the ON condition is true in both tables.
- **LEFT JOIN (LEFT OUTER JOIN)** — all rows from the left table; NULL-filled columns from the right where no match exists.
- **RIGHT JOIN** — mirror of LEFT JOIN.
- **FULL OUTER JOIN** — all rows from both tables; NULLs on the unmatched side.
- **CROSS JOIN** — Cartesian product; no ON clause; O(n*m) rows.
- **SELF JOIN** — a table joined to itself using an alias; classic use: hierarchies, finding pairs.

**The ON-vs-WHERE trap in LEFT JOIN**: Filtering in the ON clause and in the WHERE clause behave differently. A condition in `ON` is evaluated *during the join* — rows that fail it still appear in the result with NULLs (because it is a LEFT JOIN). A condition in `WHERE` is applied *after* the join, turning the LEFT JOIN into an effective INNER JOIN by filtering out the NULL rows.

```sql
-- Keeps all departments, even those with no employee named 'Alice'
SELECT d.name, e.name
FROM departments d
LEFT JOIN employees e ON d.id = e.dept_id AND e.name = 'Alice';

-- Drops departments with no Alice — behaves like INNER JOIN
SELECT d.name, e.name
FROM departments d
LEFT JOIN employees e ON d.id = e.dept_id
WHERE e.name = 'Alice';
```

**Anti-join pattern** — rows in A that have NO match in B. Two idiomatic forms:

```sql
-- NOT EXISTS (preferred; readable, optimizer-friendly)
SELECT * FROM orders o
WHERE NOT EXISTS (SELECT 1 FROM invoices i WHERE i.order_id = o.id);

-- LEFT JOIN / IS NULL (equivalent)
SELECT o.* FROM orders o
LEFT JOIN invoices i ON i.order_id = o.id
WHERE i.order_id IS NULL;
```

### GROUP BY / HAVING
- `GROUP BY` collapses rows into groups; only aggregated expressions or grouped columns can appear in SELECT.
- `HAVING` filters *groups* after aggregation; `WHERE` filters *rows* before aggregation.
- Order of logical execution: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.

### Window Functions
Window functions compute a value across a set of rows related to the current row **without collapsing them into groups**. Syntax: `function() OVER (PARTITION BY ... ORDER BY ...)`.

| Function | Behaviour | Tie handling |
|---|---|---|
| `ROW_NUMBER()` | Unique sequential integer; no gaps | Ties get arbitrary order |
| `RANK()` | Same rank for ties; **gaps** after tied ranks | 1,1,3 |
| `DENSE_RANK()` | Same rank for ties; **no gaps** | 1,1,2 |
| `NTILE(n)` | Divides rows into n buckets | — |
| `LAG(col, n)` | Value n rows before | — |
| `LEAD(col, n)` | Value n rows ahead | — |
| `SUM() OVER (... ORDER BY ...)` | Running total | — |

**Top-N per group** is the canonical window function interview problem (see Section 6).

### CTEs (Common Table Expressions)
- Defined with `WITH name AS (...)`.
- Improve readability; can be referenced multiple times in the same query.
- In PostgreSQL, a non-recursive CTE is **inlined by the optimizer** by default (since PG 12). Add `MATERIALIZED` to force separate execution and cache the result.
- **Recursive CTE** uses `WITH RECURSIVE` and a `UNION ALL` between the anchor (base case) and the recursive member. Classic uses: tree traversal, sequence generation.

```sql
WITH RECURSIVE org_tree AS (
    -- anchor
    SELECT id, name, manager_id, 1 AS depth
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    -- recursive member
    SELECT e.id, e.name, e.manager_id, ot.depth + 1
    FROM employees e
    JOIN org_tree ot ON e.manager_id = ot.id
)
SELECT * FROM org_tree ORDER BY depth;
```

### Subquery vs Join Performance
- Modern query optimizers (PostgreSQL's planner) often transform correlated subqueries into joins internally.
- **EXISTS/NOT EXISTS** subqueries short-circuit and are typically efficient; preferred for semi-joins and anti-joins.
- Joining then filtering is generally better than a correlated subquery in SELECT (which re-executes per row).
- Use `EXPLAIN ANALYZE` to verify; never guess.

### Indexes
**B-tree** (default in PostgreSQL) — balanced tree; supports =, <, >, BETWEEN, LIKE 'prefix%'. O(log n) lookup.

**Composite index** — index on (col_a, col_b). Usable for queries that filter on col_a alone, or col_a + col_b. **Not** usable for col_b alone (leftmost prefix rule).

**Covering index** — an index that contains all columns needed by the query (via `INCLUDE` clause in PG). The query is answered entirely from the index without touching the heap.

**When indexes DON'T help (or hurt):**
- Low-cardinality columns (e.g., boolean) — sequential scan is cheaper below ~5–10% selectivity.
- Functions or casts on the indexed column: `WHERE UPPER(email) = ...` bypasses the index unless a functional index is created.
- `LIKE '%suffix'` — B-tree cannot use a leading wildcard.
- Very small tables — planner prefers sequential scan.
- Heavy write workloads — every write maintains all indexes; too many indexes slow INSERTs/UPDATEs.
- `NOT IN` with NULLs — silently returns no rows; use `NOT EXISTS` instead.

**Hash indexes** — O(1) equality lookups; no range support; not WAL-logged before PG 10. Rarely the right choice.
**GiST / GIN** — for full-text search, JSONB, geometric, and array types.

### Transactions and ACID
**ACID:**
- **Atomicity** — all-or-nothing; a partial failure rolls back all changes.
- **Consistency** — the DB moves from one valid state to another; constraints are never violated.
- **Isolation** — concurrent transactions do not see each other's intermediate states (to the degree specified by the isolation level).
- **Durability** — committed data survives crashes (written to WAL/disk).

**The four anomalies:**

| Anomaly | Description |
|---|---|
| Dirty read | Reading uncommitted data from another transaction |
| Non-repeatable read | Re-reading a row returns different data (another tx committed an UPDATE) |
| Phantom read | Re-running a range query returns different rows (another tx committed an INSERT/DELETE) |
| Serialization anomaly | Result of concurrent execution ≠ any serial execution |

**PostgreSQL isolation levels** (PG implements only three physically; READ UNCOMMITTED behaves as READ COMMITTED):

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Serialization Anomaly |
|---|---|---|---|---|
| READ UNCOMMITTED | Possible (PG: no) | Possible | Possible | Possible |
| READ COMMITTED (default) | No | Possible | Possible | Possible |
| REPEATABLE READ | No | No | No (PG) | Possible |
| SERIALIZABLE | No | No | No | No |

PostgreSQL's REPEATABLE READ also prevents phantom reads (unlike the SQL standard minimum). SERIALIZABLE uses SSI (Serializable Snapshot Isolation).

### MVCC (Multi-Version Concurrency Control)
PostgreSQL never overwrites rows in place. Every UPDATE writes a new row version (tuple) with an `xmin` (transaction ID that created it) and `xmax` (transaction ID that deleted/updated it). Readers see the snapshot valid at their transaction start; they never block writers, and writers never block readers. Dead tuple versions are cleaned up by `VACUUM`. This is why PostgreSQL can offer high read concurrency without read locks.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**Window functions vs GROUP BY:**
"GROUP BY collapses rows into one row per group — you lose individual row data. Window functions compute an aggregate value but keep every original row in the result set; each row also carries the computed value for its partition. That's why you can do things like show each employee's salary alongside the department average without losing the individual salary rows."

**LEFT JOIN ON vs WHERE trap:**
"In a LEFT JOIN, a filter in the ON clause is part of the join condition — rows that don't match still appear in the result with NULLs on the right side. A filter in WHERE runs after the join and discards those NULL rows, which effectively converts the LEFT JOIN into an INNER JOIN. If you want to filter the right table without losing left-side rows, put the condition in ON, not WHERE."

**MVCC:**
"PostgreSQL never overwrites data in place. When you UPDATE a row, it writes a new version of that row alongside the old one and marks the old one as expired. Readers see whichever version was current at the moment their transaction started. This means reads and writes don't block each other — readers don't take locks that would block writers. The tradeoff is table bloat over time, which VACUUM reclaims."

**B-tree composite index leftmost prefix:**
"A composite index on (last_name, first_name) is like a phone book. You can look up everyone with a given last name, or everyone with a given last name AND first name. But you can't efficiently look up everyone named 'John' across all last names — that requires scanning every page of the book. The index is only useful if your query includes the leftmost column."

**Serializable isolation:**
"Serializable guarantees that the result of running concurrent transactions is identical to some serial order of those same transactions. PostgreSQL achieves this with Serializable Snapshot Isolation: it tracks read/write dependencies and aborts a transaction if it detects a cycle that would make the outcome non-serializable. The tradeoff is occasional serialization failures that the application must retry."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is the difference between WHERE and HAVING?**
WHERE filters individual rows before any grouping occurs. HAVING filters groups after GROUP BY has been applied. You cannot reference aggregate functions like COUNT() or SUM() in a WHERE clause; use HAVING instead.

**[Junior] Q2: What does INNER JOIN return?**
Only the rows where the join condition is true in both tables. Rows in either table with no matching row in the other table are excluded entirely.

**[Junior] Q3: What is a PRIMARY KEY constraint?**
It is the combination of UNIQUE and NOT NULL on one or more columns. PostgreSQL automatically creates a B-tree index on the primary key. Each table can have only one primary key.

**[Junior] Q4: What is the difference between DELETE, TRUNCATE, and DROP?**
DELETE removes rows one at a time, fires row-level triggers, and can be rolled back (it is a DML statement). TRUNCATE removes all rows by deallocating data pages — much faster, minimal logging, but it cannot be filtered by a WHERE clause; in PostgreSQL it can be rolled back inside a transaction. DROP removes the entire table object including its definition — a DDL statement.

**[Junior] Q5: What is an index and when would you add one?**
An index is a separate data structure that maps column values to the physical locations of rows, allowing the database to find rows without a full table scan. Add an index when a column (or set of columns) is frequently used in WHERE clauses, JOIN conditions, or ORDER BY clauses on large tables, and when the column has sufficient cardinality. Avoid indexing columns that are written far more than they are read, or columns with very few distinct values.

**[Mid] Q6: Explain the ON-vs-WHERE trap in a LEFT JOIN with an example.**
Answered in the Core Refresher and How to Explain It Out Loud sections. Model answer: conditions in ON are evaluated during the join; a row that fails the ON condition still appears in the result (with NULLs on the right side) because the outer join preserves all left-side rows. A condition in WHERE is a post-join filter — it removes those NULL rows, making the query behave as an INNER JOIN. To filter the right table while preserving all left-side rows, put the filter in ON.

**[Mid] Q7: Write a query to find the top 3 earners per department.**
See Section 6 (Code/Snippets) for the full solution using ROW_NUMBER().

**[Mid] Q8: What is the difference between RANK(), DENSE_RANK(), and ROW_NUMBER()?**
All three assign a number to each row within a partition ordered by some column. ROW_NUMBER always assigns a unique integer with no ties. RANK gives tied rows the same number but skips subsequent numbers (1, 1, 3). DENSE_RANK gives tied rows the same number without skipping (1, 1, 2). Use ROW_NUMBER for pagination or deduplication, RANK/DENSE_RANK when the position in a ranking matters.

**[Mid] Q9: What is a covering index?**
A covering index satisfies a query entirely from the index structure without accessing the table heap. In PostgreSQL, you achieve this with `CREATE INDEX ... INCLUDE (col1, col2)` — the INCLUDE columns are stored in the leaf pages but not used for sorting or deduplication. A query that SELECTs only indexed and included columns triggers an "Index Only Scan," which is significantly faster than a heap fetch.

**[Mid] Q10: What are the four ACID properties? Pick one and explain how PostgreSQL implements it.**
Atomicity, Consistency, Isolation, Durability. For Atomicity: PostgreSQL uses a Write-Ahead Log (WAL). Every change is first written to the WAL on disk. If a transaction is rolled back or the server crashes mid-transaction, PostgreSQL replays the WAL to undo incomplete changes. For Durability: after a COMMIT, the WAL record is flushed to disk before the client receives acknowledgment, guaranteeing the change survives a crash.

**[Mid] Q11: What isolation level does PostgreSQL use by default, and what anomalies can still occur?**
READ COMMITTED. At this level, dirty reads are prevented but non-repeatable reads and phantom reads can occur. This means within a single transaction, re-reading the same row can return different values if another transaction committed an UPDATE in between, and a range query can return different row sets if another transaction committed INSERTs or DELETEs.

**[Senior] Q12: Explain MVCC and how it affects VACUUM.**
See Core Refresher. Dead tuple versions accumulate when transactions that could see them expire. VACUUM reclaims storage by removing tuples where `xmax` is a committed transaction that is older than the oldest active transaction's snapshot. AUTOVACUUM runs this automatically. If VACUUM falls behind — for example due to long-running transactions holding back the oldest snapshot (transaction ID horizon) — table bloat accumulates and in extreme cases transaction ID wraparound can occur, causing PostgreSQL to shut down writes as a safety measure.

**[Senior] Q13: When would you use a CTE versus a subquery, and does PostgreSQL 12+ change the answer?**
Before PostgreSQL 12, a non-recursive CTE was always materialized (executed once and cached as a temporary result set), acting as an optimization fence — the planner could not push predicates into it. From PostgreSQL 12, non-recursive CTEs are inlined by default, so the planner treats them like subqueries and can optimize across the boundary. Use `WITH ... AS MATERIALIZED (...)` when you want the old behavior (e.g., to avoid re-executing an expensive subquery called multiple times). Use a CTE for readability and recursive queries; use a subquery when a single reference inside a complex expression is clearer.

**[Senior] Q14: A query that was fast last month is now slow. Walk me through your diagnosis.**
First, run `EXPLAIN (ANALYZE, BUFFERS)` to get the actual execution plan with timing and I/O statistics. Check whether the planner chose a sequential scan where an index scan is expected — this can happen when statistics are stale (run `ANALYZE`). Check for poor cardinality estimates in the plan; PostgreSQL uses column statistics (collected by ANALYZE) to estimate row counts, and bad estimates lead to bad plan choices. Look for nested loop joins on large tables where a hash join would be cheaper. Check `pg_stat_user_tables` for dead tuple counts — a bloated table degrades performance; run VACUUM. Verify indexes exist and have not been accidentally dropped. Check `pg_stat_user_indexes` for unused indexes. Finally, check for lock contention with `pg_locks` and `pg_stat_activity`.

**[Senior] Q15: What is the difference between SERIALIZABLE and REPEATABLE READ in PostgreSQL?**
REPEATABLE READ uses snapshot isolation: each transaction sees a snapshot of the database as of its first query. It prevents dirty reads, non-repeatable reads, and phantom reads. However, it does not prevent all serialization anomalies — two transactions can each read data that depends on the other's output and both commit, producing a result impossible under any serial execution. SERIALIZABLE adds Serializable Snapshot Isolation (SSI): the database tracks read/write conflicts (specifically, dangerous read-write dependency cycles) and aborts one of the conflicting transactions with error code 40001 (serialization_failure). The application must catch this and retry. This provides true serializability at the cost of possible spurious rollbacks.

**[Senior] Q16: Explain the leftmost prefix rule for composite indexes and give an example where people get tripped up.**
A composite index on (a, b, c) can satisfy queries filtering on (a), (a, b), or (a, b, c). It cannot efficiently satisfy a query filtering only on (b), only on (c), or on (b, c) — the planner must scan the entire index. The common trap: creating an index on (created_at, user_id) to optimize `WHERE user_id = 5 ORDER BY created_at` — the query only specifies user_id, so the index is not used. The correct index is (user_id, created_at). Another trap: putting a low-cardinality column first. If the first column is a boolean, the index splits the data into two large halves and provides little benefit.

**[Senior] Q17: How does PostgreSQL handle a LIKE query — when does an index help?**
A B-tree index supports `LIKE 'prefix%'` (prefix search) because the prefix defines a contiguous range in the sorted index. It does NOT support `LIKE '%suffix'` or `LIKE '%middle%'` — no contiguous range can be defined. For case-insensitive prefix search, a functional index on `lower(column)` with `lower(column) LIKE lower('prefix%')` works. For arbitrary substring or full-text search, use a GIN index on a `tsvector` column with `to_tsvector` and `to_tsquery`.

**[Senior] Q18: What are transaction savepoints and when would you use them in Java?**
A savepoint marks an intermediate point within a transaction. You can roll back to the savepoint without aborting the entire transaction. In JDBC: `Savepoint sp = conn.setSavepoint("after_insert"); ... conn.rollback(sp);`. Useful when processing a batch of operations where some may fail non-fatally — you can rollback only the failed sub-operation and continue processing the rest within the same transaction. Also used by ORMs (including Hibernate) to recover from constraint violations inside a transaction without requiring the entire unit of work to be restarted.

---

## 4. GOTCHAS & TRAPS

**Trap: NULL comparisons**
`WHERE col = NULL` always returns false — NULL is not equal to anything, including itself. The correct form is `WHERE col IS NULL`. Similarly, `NOT IN (subquery)` returns no rows if the subquery returns any NULL. Use `NOT EXISTS` instead.

**Trap: COUNT(*) vs COUNT(col)**
`COUNT(*)` counts all rows. `COUNT(col)` counts rows where col is NOT NULL. Interviewers test this: "How many orders have a discount?" — `COUNT(discount)` is correct, not `COUNT(*)`.

**Trap: Filtering right table in WHERE after LEFT JOIN**
Covered in Section 1. The wrong move is moving a right-table filter to WHERE and wondering why you lost left-side rows.

**Trap: Implicit type casting blocking indexes**
`WHERE id = '42'` where id is INTEGER — PostgreSQL will cast the string literal to integer and use the index. The dangerous direction is the reverse: `WHERE varchar_col = 42` (passing an integer where the column is varchar) — PostgreSQL casts the column expression, disabling the index.

**Trap: BETWEEN is inclusive on both ends**
`BETWEEN 1 AND 10` is equivalent to `>= 1 AND <= 10`. For date ranges, `BETWEEN '2024-01-01' AND '2024-01-31'` includes all of January 31st at midnight only — records on Jan 31 with a time component after midnight are excluded. Use `>= '2024-01-01' AND < '2024-02-01'` for timestamp columns.

**Trap: GROUP BY with non-aggregated columns**
Selecting a column not in GROUP BY and not in an aggregate is an error in standard SQL and in PostgreSQL. MySQL historically allowed this (returning an arbitrary value), which masks bugs. Interviewers may ask why a query that works in MySQL fails in PostgreSQL.

**Trap: DISTINCT vs GROUP BY**
Both can deduplicate rows but they are not equivalent when aggregates are involved. `SELECT DISTINCT dept, salary` and `SELECT dept, salary GROUP BY dept, salary` produce the same result, but GROUP BY allows you to add aggregate columns. Using DISTINCT when you should use GROUP BY with aggregates is a common junior mistake.

**Trap: Index on a frequently-updated column**
Every UPDATE to an indexed column requires an index maintenance write. On a column like `last_seen_at` updated on every request, a B-tree index creates significant write amplification. Consider deferring updates, using a partial index, or removing the index entirely if reads are infrequent.

**Trap: EXPLAIN vs EXPLAIN ANALYZE**
`EXPLAIN` shows the estimated plan without executing the query. `EXPLAIN ANALYZE` actually executes it and shows real row counts and timings. For debugging performance, always use ANALYZE; without it, you are looking at guesses.

---

## 5. COMPARISON TABLES

### JOIN Types
| Join | Rows returned | NULL fill |
|---|---|---|
| INNER JOIN | Matching rows only | None |
| LEFT JOIN | All left rows | Right side if no match |
| RIGHT JOIN | All right rows | Left side if no match |
| FULL OUTER JOIN | All rows from both | Opposite side if no match |
| CROSS JOIN | Cartesian product (n*m) | None |

### Anomalies vs Isolation Levels (PostgreSQL)
| Isolation Level | Dirty Read | Non-Repeatable | Phantom | Serialization |
|---|---|---|---|---|
| READ COMMITTED | No | Yes | Yes | Yes |
| REPEATABLE READ | No | No | No (PG only) | Yes |
| SERIALIZABLE | No | No | No | No |

### Index Types in PostgreSQL
| Type | Use case | Supports range? |
|---|---|---|
| B-tree | Equality, range, sort, LIKE prefix | Yes |
| Hash | Equality only | No |
| GIN | JSONB, arrays, full-text search | Special |
| GiST | Geometric, full-text, range types | Special |
| BRIN | Very large tables with physically ordered data | Approximate |

### Subquery Forms
| Form | Correlated? | Short-circuits? | Typical use |
|---|---|---|---|
| IN (subquery) | No | No (evaluates all) | Semi-join; avoid with NULLs |
| EXISTS (subquery) | Yes | Yes | Semi-join; preferred |
| NOT EXISTS | Yes | Yes | Anti-join; preferred over NOT IN |
| Scalar subquery in SELECT | Yes | No | Single-value lookup; can be slow |
| CTE | No (PG 12+: inlined) | No | Readability; recursive traversal |

---

## 6. CODE/SNIPPETS

### Problem 1: Top-N Employees per Department (top 3 by salary)

```sql
-- Table: employees(id, name, dept_id, salary)
-- Table: departments(id, name)

WITH ranked AS (
    SELECT
        e.name        AS employee,
        d.name        AS department,
        e.salary,
        ROW_NUMBER() OVER (PARTITION BY e.dept_id ORDER BY e.salary DESC) AS rn
    FROM employees e
    JOIN departments d ON d.id = e.dept_id
)
SELECT employee, department, salary
FROM ranked
WHERE rn <= 3
ORDER BY department, salary DESC;

-- EXPECTED OUTPUT (sample data):
-- employee    | department  | salary
-- ------------+-------------+--------
-- Alice       | Engineering | 120000
-- Bob         | Engineering | 115000
-- Carol       | Engineering | 110000
-- Dave        | Marketing   |  95000
-- Eve         | Marketing   |  88000
-- Frank       | Marketing   |  82000
```

### Problem 2: Find Duplicate Emails

```sql
-- Table: users(id, email, created_at)

-- Approach 1: GROUP BY / HAVING (finds duplicate values)
SELECT email, COUNT(*) AS occurrences
FROM users
GROUP BY email
HAVING COUNT(*) > 1
ORDER BY occurrences DESC;

-- EXPECTED OUTPUT:
-- email              | occurrences
-- -------------------+------------
-- dupe@example.com   |           3
-- other@example.com  |           2

-- Approach 2: Return all rows that are duplicates (not just the value)
SELECT *
FROM users
WHERE email IN (
    SELECT email FROM users GROUP BY email HAVING COUNT(*) > 1
)
ORDER BY email, created_at;

-- EXPECTED OUTPUT: all rows sharing a duplicate email address, ordered for easy review
```

### Problem 3: Second-Highest Salary (handle ties correctly)

```sql
-- Table: employees(id, name, salary)

-- DENSE_RANK approach (correct with ties: 2nd distinct salary value)
SELECT DISTINCT salary AS second_highest
FROM (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS dr
    FROM employees
) ranked
WHERE dr = 2;

-- EXPECTED OUTPUT:
-- second_highest
-- --------------
--         95000

-- Alternative: OFFSET/LIMIT (simple but wrong with ties — may skip the true 2nd)
-- SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
-- Use DENSE_RANK instead.
```

### Problem 4: Running Total with Window Function

```sql
-- Table: transactions(id, user_id, amount, txn_date)

SELECT
    txn_date,
    amount,
    SUM(amount) OVER (ORDER BY txn_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
        AS running_total
FROM transactions
WHERE user_id = 42
ORDER BY txn_date;

-- EXPECTED OUTPUT:
-- txn_date   | amount | running_total
-- -----------+--------+--------------
-- 2024-01-05 |    100 |           100
-- 2024-01-12 |    250 |           350
-- 2024-01-20 |   -50  |           300
-- 2024-02-01 |    400 |           700
```

### Problem 5: Recursive CTE — Org Chart Depth

```sql
-- Table: employees(id, name, manager_id)
-- manager_id IS NULL for the CEO

WITH RECURSIVE hierarchy AS (
    SELECT id, name, manager_id, 0 AS depth, name::text AS path
    FROM employees
    WHERE manager_id IS NULL          -- anchor: CEO
    UNION ALL
    SELECT e.id, e.name, e.manager_id, h.depth + 1, h.path || ' > ' || e.name
    FROM employees e
    JOIN hierarchy h ON e.manager_id = h.id
)
SELECT depth, path
FROM hierarchy
ORDER BY path;

-- EXPECTED OUTPUT:
-- depth | path
-- ------+----------------------------------
--     0 | CEO
--     1 | CEO > Alice
--     2 | CEO > Alice > Bob
--     1 | CEO > Dave
```

---

## 7. RED FLAGS

**Red flag: "I'd use SELECT * in production queries."**
Stronger answer: SELECT * retrieves all columns, including large text/JSONB columns not needed by the caller. It prevents covering index scans, wastes network bandwidth, and breaks application code silently when columns are added or reordered. Always name the columns you need.

**Red flag: "NOT IN should work fine here" (when the subquery can return NULLs).**
Stronger answer: `NOT IN (subquery)` evaluates as `val != x1 AND val != x2 AND ...`. If any value is NULL, the AND chain includes `val != NULL` which is NULL (unknown), making the entire expression NULL — no rows are returned. Use `NOT EXISTS` which handles NULLs correctly.

**Red flag: "I'll just add an index to fix the slow query."**
Stronger answer: Indexes have write overhead and storage cost. Before adding one, run EXPLAIN ANALYZE to confirm an index would actually be used and would improve performance. Check whether the table statistics are stale, whether there is already an unused index on the column, or whether the query can be rewritten. Index after diagnosing.

**Red flag: "TRUNCATE can't be rolled back."**
Stronger answer: In PostgreSQL, TRUNCATE is transactional — it can be rolled back inside an open transaction. This is not true in all databases (e.g., MySQL/Oracle treat DDL as auto-committing), so the distinction matters in a PostgreSQL-specific interview.

**Red flag: Explaining MVCC as "PostgreSQL uses locks for concurrency."**
Stronger answer: PostgreSQL's primary concurrency mechanism for reads is MVCC — readers never block writers and writers never block readers. Each reader sees the snapshot current at its transaction start. Row-level locks are used for write-write conflicts (two transactions trying to UPDATE the same row), but the read/write interaction is handled through version visibility, not locks.

**Red flag: "REPEATABLE READ and SERIALIZABLE are basically the same."**
Stronger answer: REPEATABLE READ prevents dirty reads, non-repeatable reads, and phantom reads (in PostgreSQL), but it does not prevent all anomalies possible under concurrent execution — specifically, write skew and certain read-modify-write patterns can produce results impossible under any serial ordering. SERIALIZABLE uses SSI to detect and abort transactions involved in such dependency cycles.

---

## 8. CHEAT SHEET

```
JOIN TYPES
  INNER    → matching rows only
  LEFT     → all left + NULLs for unmatched right
  ANTI     → NOT EXISTS / LEFT JOIN WHERE right.id IS NULL

ON vs WHERE in LEFT JOIN
  ON  → join-time filter, preserves left rows (NULLs on right)
  WHERE → post-join filter, removes NULL rows → behaves like INNER JOIN

WINDOW FUNCTIONS
  ROW_NUMBER()   → unique, no ties
  RANK()         → ties allowed, gaps (1,1,3)
  DENSE_RANK()   → ties allowed, no gaps (1,1,2)
  SUM() OVER (ORDER BY x ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) → running total
  Top-N pattern  → ROW_NUMBER() in CTE, WHERE rn <= N

NULL RULES
  col = NULL  → always FALSE; use IS NULL
  NOT IN with NULL subquery → returns 0 rows; use NOT EXISTS
  COUNT(*)    → counts all rows
  COUNT(col)  → skips NULLs

EXECUTION ORDER
  FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

INDEX RULES (B-tree)
  Works: =, <, >, BETWEEN, LIKE 'prefix%', ORDER BY, composite leftmost prefix
  Fails: LIKE '%suffix', function on column, low cardinality, full wildcard
  Covering: INCLUDE(cols) → Index Only Scan
  Composite: (a,b,c) usable for (a), (a,b), (a,b,c) — not (b) or (c) alone

ISOLATION LEVELS (PG default = READ COMMITTED)
  READ COMMITTED   → prevents dirty reads only
  REPEATABLE READ  → also prevents non-repeatable + phantom (PG)
  SERIALIZABLE     → also prevents serialization anomalies (SSI; may abort)

ACID
  Atomicity   → WAL + rollback
  Consistency → constraints enforced
  Isolation   → MVCC + locks
  Durability  → WAL flushed on COMMIT

MVCC
  No-overwrite: UPDATE writes new tuple version
  Readers see snapshot from tx start
  VACUUM reclaims dead tuples
  Transaction ID wraparound → VACUUM must run regularly

USEFUL PG FUNCTIONS
  EXPLAIN (ANALYZE, BUFFERS) → actual plan + timing + I/O
  pg_stat_user_tables        → dead tuple counts
  pg_stat_user_indexes       → index usage counts
  ANALYZE                    → update column statistics
```

---

## 9. RAPID-FIRE

1. **What does a LEFT JOIN return that INNER JOIN does not?** → Rows from the left table with no match in the right table (NULLs on the right side).
2. **What is an anti-join?** → A query returning rows from table A that have no matching row in table B; implemented with NOT EXISTS or LEFT JOIN / IS NULL.
3. **RANK vs DENSE_RANK — what's different?** → RANK skips numbers after ties (1,1,3); DENSE_RANK does not (1,1,2).
4. **What does HAVING do that WHERE cannot?** → Filters groups after aggregation; can reference aggregate functions.
5. **When does a B-tree index NOT help a LIKE query?** → When the pattern starts with a wildcard: LIKE '%text'.
6. **What is a covering index?** → An index that satisfies a query entirely without accessing the table heap.
7. **What is the default isolation level in PostgreSQL?** → READ COMMITTED.
8. **What anomaly can still occur at READ COMMITTED?** → Non-repeatable reads and phantom reads.
9. **Why does NOT IN return no rows when the subquery has a NULL?** → NULL comparisons produce UNKNOWN, making the entire AND chain UNKNOWN.
10. **What is MVCC in one sentence?** → PostgreSQL stores multiple versions of each row so readers see a consistent snapshot without blocking writers.
11. **What does VACUUM do?** → Reclaims storage occupied by dead tuple versions created by UPDATE and DELETE.
12. **What is the leftmost prefix rule?** → A composite index (a,b,c) can only be used if the query filters on the leading column(s) starting from the left.
13. **What is a recursive CTE used for?** → Hierarchical or graph data traversal (org charts, bill of materials, path finding).
14. **What does EXPLAIN ANALYZE do that EXPLAIN alone does not?** → Actually executes the query and returns real row counts and execution times alongside the estimated plan.
15. **What prevents phantom reads at the SERIALIZABLE level?** → Serializable Snapshot Isolation (SSI) detects dangerous read-write dependency cycles and aborts one of the conflicting transactions.
