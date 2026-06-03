# Module 10 — JDBC

---

## 1. CORE REFRESHER

### The Connection Flow
JDBC (Java Database Connectivity) is a Java API (java.sql.*) that provides a standard interface to relational databases through a driver. The runtime objects form a hierarchy:

```
DriverManager / DataSource
       |
   Connection         ← represents one physical DB connection
       |
Statement / PreparedStatement / CallableStatement
       |
   ResultSet           ← cursor over the returned rows
```

**DriverManager** (legacy, direct): loads the JDBC driver class, calls `DriverManager.getConnection(url, user, password)`. In Java 6+ the driver is auto-registered via SPI (`META-INF/services/java.sql.Driver`), so `Class.forName(...)` is no longer necessary.

**DataSource** (production): a factory that can pool connections and is the standard in any framework. HikariCP, PgJDBC's built-in pooling, etc., implement DataSource. Spring's JdbcTemplate, JNDI lookups, and all ORMs operate against a DataSource.

**Connection lifecycle:** `getConnection()` → execute statements → `commit()` or `rollback()` → `close()`. Connections are expensive; never create them per-request without a pool.

### Statement vs PreparedStatement
This is the headline interview topic for JDBC.

**Statement** — SQL is sent as a plain string on every execution. The database parses, plans, and executes the full SQL each time.

**PreparedStatement** — SQL is sent once with `?` placeholders and the database compiles and caches the execution plan. Subsequent calls supply parameter values. This gives two critical advantages:

1. **Performance**: The plan compilation step is paid once, not on every execution. For repeated queries (which is the majority of application traffic), this is a significant saving. PostgreSQL's JDBC driver sends a named prepared statement after 5 identical executions by default (`prepareThreshold=5`).

2. **SQL Injection prevention**: Parameter values are bound as data, never interpolated into the SQL string. The parser already has the query structure locked in; malicious input in a parameter cannot change the SQL structure.

```java
// VULNERABLE — never do this
String sql = "SELECT * FROM users WHERE name = '" + userInput + "'";
Statement s = conn.createStatement();
ResultSet rs = s.executeQuery(sql);
// if userInput = "'; DROP TABLE users; --" → catastrophic

// SAFE and performant
String sql = "SELECT * FROM users WHERE name = ?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, userInput);
ResultSet rs = ps.executeQuery();
```

**CallableStatement** — wraps stored procedure calls: `{call proc_name(?, ?)}`. Rarely the focus in modern interviews.

### Transaction Control
By default, JDBC connections operate in **autocommit=true** mode: every statement is its own transaction, committed immediately. For multi-statement transactions you must:

1. Disable autocommit: `conn.setAutoCommit(false)`.
2. Execute your statements.
3. Call `conn.commit()` on success or `conn.rollback()` on failure.
4. Always re-enable or close the connection cleanly.

```java
conn.setAutoCommit(false);
try {
    // both writes are in the same transaction
    ps1.executeUpdate();
    ps2.executeUpdate();
    conn.commit();
} catch (SQLException e) {
    conn.rollback();
    throw e;
} finally {
    conn.setAutoCommit(true);  // restore for pool reuse
}
```

**Savepoints** — intermediate rollback points within a transaction:

```java
Savepoint sp = conn.setSavepoint("after_insert");
try {
    riskyStatement.executeUpdate();
    conn.commit();
} catch (SQLException e) {
    conn.rollback(sp);   // only rollback to savepoint, not entire tx
    // handle partial failure, then commit what succeeded
    conn.commit();
}
```

**Isolation level**: set with `conn.setTransactionIsolation(Connection.TRANSACTION_REPEATABLE_READ)`. Constants map directly to SQL isolation levels.

### Batch Processing
Sending rows one at a time incurs one network round-trip per row. Batching groups multiple statements into a single network call.

- `ps.addBatch()` — queues the current parameter set.
- `ps.executeBatch()` — sends all queued statements to the DB in one call. Returns an array of update counts.
- Wrap in a transaction: batch + single commit is far faster than autocommit on each row.
- Call `ps.clearBatch()` if reusing the PreparedStatement after `executeBatch()`.

Typical improvement: inserting 10,000 rows drops from ~10 seconds (one-at-a-time) to ~0.2 seconds (single batch in a transaction).

### Connection Pooling
Opening a physical TCP connection to PostgreSQL involves OS-level socket creation, TLS handshake (if configured), and PostgreSQL authentication — typically 5–50 ms. At 100 requests/second, this cost is prohibitive.

A connection pool maintains a set of pre-opened connections. `getConnection()` checks out an idle connection from the pool; `close()` returns it (does not close the physical connection).

**HikariCP** is the standard in the Java ecosystem — it is the default pool in Spring Boot. Key configuration:

| Property | Default | Notes |
|---|---|---|
| `maximumPoolSize` | 10 | Tune based on DB + CPU; don't set it to 1000 |
| `minimumIdle` | same as maximumPoolSize | Keep pool warm |
| `connectionTimeout` | 30 000 ms | How long to wait for an idle connection from pool |
| `idleTimeout` | 600 000 ms | How long an idle connection stays in pool |
| `maxLifetime` | 1 800 000 ms | Max connection age (should be less than DB's timeout) |
| `keepaliveTime` | 0 (disabled) | Sends keepalive to prevent firewall drops |
| `connectionTestQuery` | auto (JDBC 4+) | Set only for old drivers; JDBC 4+ uses `isValid()` |

**Sizing rule of thumb**: for PostgreSQL, a common formula is `max_pool_size = (num_cpu_cores * 2) + num_disk_spindles`. Most applications do well with 10–20 connections. Setting the pool larger than the DB can handle causes contention.

### Resource Cleanup with try-with-resources
Connection, Statement, PreparedStatement, and ResultSet all implement `AutoCloseable`. Always use try-with-resources to guarantee closure even on exceptions. Failure to close ResultSet or Statement causes resource leaks; failure to close Connection in a pooled app causes pool exhaustion.

```java
String sql = "SELECT id, name FROM employees WHERE dept_id = ?";
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setInt(1, deptId);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            int id     = rs.getInt("id");
            String name = rs.getString("name");
            // process row
        }
    }
} // conn and ps automatically closed; conn returned to pool
```

Note: close resources in reverse order of creation (innermost first). try-with-resources handles this automatically when you nest try blocks or list resources in order.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**PreparedStatement vs Statement:**
"A Statement sends raw SQL to the database on every call. The database has to parse and plan it every time. A PreparedStatement separates the SQL structure from the data: the query is compiled once with placeholders, and on each execution you only send the parameter values. This gives two benefits: the plan is cached so repeated executions are faster, and because parameter values are never interpolated into the SQL string, SQL injection is not possible."

**Why you never open raw connections in production:**
"Opening a real connection to PostgreSQL takes tens of milliseconds — TCP handshake, authentication, SSL negotiation. A connection pool maintains a set of already-open connections. Your code checks one out, uses it, and returns it; the physical TCP connection stays open for the next caller. Without a pool, a service handling hundreds of requests per second would spend most of its time just establishing connections."

**Transaction control in JDBC:**
"By default, JDBC auto-commits every single statement. That means if you have two related writes and the second one fails, the first has already been committed — you have partial data. You turn off autocommit to group statements into a unit of work: if all succeed you commit, if any fail you roll back the entire group, leaving the database in a consistent state."

**Batch processing:**
"Instead of sending one INSERT at a time and waiting for a round-trip response for each, you queue up a batch of inserts with addBatch() and then send them all at once with executeBatch(). Combined with a single transaction, this reduces both network round trips and the number of transaction commits, which can speed up bulk inserts by an order of magnitude."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is the JDBC driver and why is it needed?**
JDBC defines a standard API in java.sql. The driver is the vendor-specific implementation that translates JDBC calls into the database's wire protocol. For PostgreSQL, the driver is `org.postgresql.Driver` (artifact: `org.postgresql:postgresql`). Without the driver, Java has no way to speak PostgreSQL's protocol. In modern Java (6+), the driver registers itself automatically via the ServiceLoader mechanism — you just add it to the classpath.

**[Junior] Q2: What is a ResultSet and how do you iterate it?**
ResultSet is a cursor over the rows returned by a query. It starts positioned before the first row. You call `rs.next()` in a while loop; it returns true and advances the cursor for each row, and returns false when there are no more rows. You read column values with typed getters: `rs.getInt("col")`, `rs.getString(2)` (1-based index). A ResultSet must be closed when done — use try-with-resources.

**[Junior] Q3: What happens if you forget to close a Connection?**
In a connection pool, the physical TCP connection is never returned to the pool — it is checked out indefinitely. Once all pool connections are leaked this way, subsequent `getConnection()` calls block until `connectionTimeout` expires and then throw an exception. The application effectively stops being able to talk to the database. In production this manifests as `SQLTimeoutException: Timeout waiting for connection from pool`.

**[Junior] Q4: What is the difference between execute(), executeQuery(), and executeUpdate()?**
`executeQuery()` runs a SELECT and returns a ResultSet. `executeUpdate()` runs an INSERT, UPDATE, DELETE, or DDL statement and returns an int (the row count affected). `execute()` is the general form that handles both — it returns a boolean: true if the first result is a ResultSet, false if it is an update count. Use the specific methods when you know the statement type.

**[Junior] Q5: What is autocommit in JDBC?**
When autocommit is true (the default), every SQL statement is automatically wrapped in its own transaction and committed immediately after execution. Set it to false to manage transaction boundaries manually with explicit commit() and rollback() calls.

**[Mid] Q6: Explain SQL injection and how PreparedStatement prevents it.**
SQL injection occurs when user input is concatenated directly into a SQL string, allowing an attacker to inject SQL syntax. Example: input `'; DROP TABLE users; --` terminates the original query and appends a destructive statement. PreparedStatement sends the SQL template to the database first and the parameter values separately. The database parser processes the SQL structure with `?` placeholders before any parameter values arrive — by the time the value is bound, the parser already knows it is a data literal, not SQL syntax. The value cannot escape its positional binding.

**[Mid] Q7: How does HikariCP differ from creating a new Connection each time?**
HikariCP maintains a pool of pre-opened connections. `dataSource.getConnection()` checks out an idle connection in microseconds. `connection.close()` returns it to the pool rather than closing the TCP connection. Additional features: connection validation before checkout (to detect stale connections), maximum lifetime rotation (to avoid hitting DB-side idle timeouts), connection timeout with clear exception when the pool is exhausted, and JMX/Micrometer metrics. Spring Boot auto-configures HikariCP when it is on the classpath; you configure it via `spring.datasource.hikari.*` properties.

**[Mid] Q8: When would you use batch processing and what are the pitfalls?**
Use batch processing when inserting, updating, or deleting a large number of rows — anything above a few hundred rows benefits significantly. Pitfalls: (1) Keep batches inside a transaction — autocommit with each batch call defeats the purpose. (2) Batch size matters — very large batches (>10,000 rows) can exhaust memory or cause long transaction locks; batch in chunks of 500–1000. (3) Check individual results: `executeBatch()` returns an int[] of update counts; a value of `Statement.EXECUTE_FAILED` (-3) means that specific statement failed. (4) PostgreSQL JDBC driver has a `reWriteBatchedInserts=true` URL parameter that rewrites individual INSERTs into a single multi-row INSERT — enable it for PostgreSQL.

**[Mid] Q9: What is a savepoint and give a practical use case?**
A savepoint marks a named point within a transaction to which you can roll back without rolling back the entire transaction. Practical use: processing a list of records where some may violate a unique constraint. Rather than aborting the whole batch on the first duplicate, you wrap each insert in a savepoint: on success continue, on constraint violation roll back to the savepoint and log the failure, then continue with the next record. All successful inserts remain in the transaction and are committed at the end.

**[Mid] Q10: What is the difference between TYPE_FORWARD_ONLY and TYPE_SCROLL_INSENSITIVE ResultSets?**
`TYPE_FORWARD_ONLY` (default) allows only sequential forward iteration — `rs.next()` only. It is the most efficient; the driver can stream results from the server. `TYPE_SCROLL_INSENSITIVE` allows random access (`rs.absolute(n)`, `rs.previous()`) but takes a snapshot of the data at query time (insensitive to subsequent changes). `TYPE_SCROLL_SENSITIVE` reflects live DB changes but is rarely useful or well-supported. Use forward-only unless you specifically need random access, as scrollable ResultSets typically buffer all rows in memory.

**[Mid] Q11: How do you configure JDBC in a Spring Boot 3.x application?**
Spring Boot auto-configures a DataSource from `application.properties`:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/mydb
spring.datasource.username=app
spring.datasource.password=secret
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.hikari.maximum-pool-size=20
```
HikariCP is the default pool. Spring Boot creates the DataSource bean, which can be injected anywhere. For JdbcTemplate, Spring Boot also auto-configures that bean — inject `JdbcTemplate` directly.

**[Senior] Q12: Explain the N+1 query problem in the context of JDBC and how to solve it.**
The N+1 problem: you fetch N parent rows with one query, then issue one query per parent to fetch its children — N+1 total queries. Example: load 100 orders (1 query), then load line items for each order (100 queries) = 101 queries. At scale this is catastrophic. Solutions: (1) JOIN in the original query and reconstruct the object graph in Java. (2) Use a second query with `WHERE order_id IN (...)` to fetch all children in one query, then associate in memory. (3) Use an ORM with proper fetch strategy (JOIN FETCH in JPQL, or batch fetching). In raw JDBC, always prefer the IN-clause approach over per-row queries.

**[Senior] Q13: What is the prepareThreshold in PostgreSQL JDBC and how does it affect performance?**
The PostgreSQL JDBC driver does not immediately create a server-side prepared statement on the first `prepareStatement()` call. Instead, it sends the query as a simple text query for the first `prepareThreshold` executions (default: 5). On the 5th execution, the driver sends a `Parse` message to create a named server-side prepared statement; subsequent executions use the cached plan via `Bind/Execute` messages. This avoids the cost of creating server-side prepared statements for queries executed only once. For batch inserts or frequently-repeated queries, set `prepareThreshold=1` in the JDBC URL to force immediate plan caching.

**[Senior] Q14: How do you handle connection leaks in production? How do you detect them?**
Detection: HikariCP has `leakDetectionThreshold` — set it to, say, 10 seconds. If a connection is held for longer than this threshold without being returned, HikariCP logs a warning with the stack trace of the code that checked it out. Monitoring: track `hikaricp.connections.active` and `hikaricp.connections.pending` via Micrometer/Actuator. If active connections monotonically grow toward `maximumPoolSize`, there is a leak. Prevention: always use try-with-resources for Connection, PreparedStatement, and ResultSet. In Spring, using JdbcTemplate or a transactional service method ensures Spring manages connection lifecycle. A common source of leaks: catching an exception and returning without closing, or calling a method that throws an unchecked exception after `getConnection()` but before the try-with-resources block closes it.

**[Senior] Q15: How does Spring's @Transactional interact with JDBC connection management?**
Spring's transaction management uses the `PlatformTransactionManager`. For JDBC/DataSource, it uses `DataSourceTransactionManager`. When a `@Transactional` method is entered, Spring: (1) calls `dataSource.getConnection()`, (2) sets `autoCommit=false`, (3) binds the connection to the current thread via `TransactionSynchronizationManager`. Any `JdbcTemplate` call within the same thread retrieves this bound connection rather than checking out a new one — this is how multiple JdbcTemplate calls within a single `@Transactional` method participate in the same transaction. On method exit: commit (normal return) or rollback (exception). The connection is then unbound and returned to the pool.

---

## 4. GOTCHAS & TRAPS

**Trap: Calling close() on Connection before closing ResultSet/Statement**
Closing a Connection does implicitly close its Statements and ResultSets in most drivers, but best practice is explicit and ordered closure (innermost resource first). In try-with-resources, list resources in the order you want them closed (last-declared is closed first in Java's TWR).

**Trap: Using Statement for queries with user input**
Any String-concatenation SQL with user data is injectable. Even "safe" cases (like an integer parameter) can break if the column type changes or the input source changes. Always use PreparedStatement.

**Trap: Forgetting conn.setAutoCommit(true) when returning a connection to the pool**
If you disable autocommit and then close (return) the connection without restoring the setting, the next borrower from the pool gets a connection with autocommit disabled, causing unexpected behavior. HikariCP resets connection state on return by default (`autoCommit` is reset to the DataSource-configured value), but relying on the pool to clean up is fragile — restore state explicitly.

**Trap: Calling executeBatch() outside a transaction**
Without an explicit transaction, each statement in the batch is auto-committed individually. This defeats the performance purpose of batching (which saves on commit overhead) and does not provide atomicity.

**Trap: rs.getInt() returns 0 for NULL**
`rs.getInt("col")` returns 0 when the column is NULL — not an exception, not -1, just 0. To detect NULLs, call `rs.wasNull()` immediately after the getter, or use `rs.getObject("col", Integer.class)` which returns null for SQL NULL.

**Trap: Keeping a ResultSet or Connection open across a long computation**
Holding a ResultSet open holds the server-side cursor and a connection from the pool. Holding a Connection across an expensive computation (external API call, heavy computation) starves the pool. Retrieve all needed data, close the ResultSet and Connection, then process.

**Trap: reWriteBatchedInserts not enabled for PostgreSQL**
PostgreSQL JDBC driver, by default, sends batch inserts as individual protocol messages. Adding `reWriteBatchedInserts=true` to the connection URL causes the driver to merge multiple INSERTs into a single multi-row INSERT statement — significantly faster. This is not enabled by default and is easy to forget.

---

## 5. COMPARISON TABLES

### Statement vs PreparedStatement vs CallableStatement

| Feature | Statement | PreparedStatement | CallableStatement |
|---|---|---|---|
| SQL structure | New string each call | Compiled once, reused | Stored procedure wrapper |
| Performance | Re-parsed every time | Plan cached after threshold | Depends on proc |
| SQL Injection safe? | No | Yes (bound parameters) | Yes |
| Supports batching? | Yes (addBatch(String)) | Yes (addBatch() on params) | Limited |
| Use case | DDL, one-off queries | All parameterized queries | Stored procedure calls |

### execute() vs executeQuery() vs executeUpdate()

| Method | Returns | Use for |
|---|---|---|
| executeQuery() | ResultSet | SELECT |
| executeUpdate() | int (row count) | INSERT, UPDATE, DELETE, DDL |
| execute() | boolean | Either; true = ResultSet, false = update count |
| executeBatch() | int[] | Batch of statements |

### Connection Pooling: Raw vs HikariCP

| Aspect | Raw DriverManager | HikariCP |
|---|---|---|
| Connection cost | ~5–50ms per connection | ~microseconds (checkout) |
| Pool management | None | Min/max idle, eviction |
| Connection validation | None | isValid() / testQuery |
| Leak detection | None | leakDetectionThreshold |
| Metrics | None | Micrometer integration |
| Production ready? | No | Yes |

### autocommit=true vs false

| | autocommit=true (default) | autocommit=false |
|---|---|---|
| Each statement | Own transaction, committed immediately | Part of current transaction |
| Rollback possible? | No | Yes |
| Batch transaction? | Not without explicit control | Yes |
| Risk of partial writes | High (multi-statement logic) | Managed by explicit commit/rollback |

---

## 6. CODE/SNIPPETS

### Full PreparedStatement + Batch Insert Example

```java
import java.sql.*;
import javax.sql.DataSource;

public class EmployeeRepository {

    private final DataSource dataSource;

    public EmployeeRepository(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    // Single parameterized query — SQL injection safe
    public Employee findById(int id) throws SQLException {
        String sql = "SELECT id, name, salary FROM employees WHERE id = ?";
        try (Connection conn = dataSource.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next()) {
                    return new Employee(
                        rs.getInt("id"),
                        rs.getString("name"),
                        rs.getBigDecimal("salary")
                    );
                }
                return null;
            }
        }
        // EXPECTED OUTPUT: Employee{id=1, name='Alice', salary=120000.00}
    }

    // Batch insert inside an explicit transaction
    public void insertBatch(List<Employee> employees) throws SQLException {
        String sql = "INSERT INTO employees (name, dept_id, salary) VALUES (?, ?, ?)";
        try (Connection conn = dataSource.getConnection()) {
            conn.setAutoCommit(false);
            try (PreparedStatement ps = conn.prepareStatement(sql)) {
                int count = 0;
                for (Employee emp : employees) {
                    ps.setString(1, emp.name());
                    ps.setInt(2, emp.deptId());
                    ps.setBigDecimal(3, emp.salary());
                    ps.addBatch();
                    count++;
                    if (count % 500 == 0) {       // flush every 500 rows
                        ps.executeBatch();
                        ps.clearBatch();
                    }
                }
                ps.executeBatch();                  // flush remainder
                conn.commit();
            } catch (SQLException e) {
                conn.rollback();
                throw e;
            } finally {
                conn.setAutoCommit(true);
            }
        }
        // EXPECTED OUTPUT: all employees inserted atomically; no partial writes on failure
    }
}
```

### Transaction with Savepoint

```java
public void processOrdersWithSavepoint(List<Order> orders, Connection conn) throws SQLException {
    conn.setAutoCommit(false);
    int successCount = 0;
    int failCount = 0;
    try {
        for (Order order : orders) {
            Savepoint sp = conn.setSavepoint("order_" + order.id());
            try {
                insertOrder(conn, order);
                successCount++;
            } catch (SQLException e) {
                conn.rollback(sp);   // only this order rolled back
                failCount++;
                // log and continue
            }
        }
        conn.commit();
        System.out.printf("Inserted %d, failed %d%n", successCount, failCount);
        // EXPECTED OUTPUT: Inserted 97, failed 3
    } catch (Exception e) {
        conn.rollback();
        throw e;
    }
}
```

### HikariCP Configuration (Spring Boot application.properties)

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/mydb?reWriteBatchedInserts=true
spring.datasource.username=app
spring.datasource.password=secret
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1800000
spring.datasource.hikari.leak-detection-threshold=10000

# EXPECTED BEHAVIOUR:
# Pool maintains 5–20 connections.
# getConnection() waits up to 30s before throwing SQLTimeoutException.
# Connections held > 10s trigger a leak-detection log with acquiring stack trace.
# reWriteBatchedInserts rewrites individual INSERTs into multi-row form at driver level.
```

### Null Handling with wasNull()

```java
try (ResultSet rs = ps.executeQuery()) {
    while (rs.next()) {
        int score = rs.getInt("score");           // returns 0 if NULL
        boolean isNull = rs.wasNull();            // true if last read was SQL NULL
        Integer safeScore = isNull ? null : score;

        // Alternatively, use getObject with type for clean null handling:
        Integer safeScore2 = rs.getObject("score", Integer.class); // returns null for SQL NULL
        // EXPECTED OUTPUT: score=null (not score=0) when DB column is NULL
    }
}
```

---

## 7. RED FLAGS

**Red flag: "I use Statement for all my queries."**
Stronger answer: Statement should never be used for queries that include user-supplied input — it is the root cause of SQL injection. Use PreparedStatement for all parameterized queries. The only legitimate use of Statement is for dynamic DDL statements or truly one-time queries where no user input is involved.

**Red flag: "I open a new connection for every request."**
Stronger answer: Opening a raw connection is expensive (10–50ms). In production, every application uses a connection pool. HikariCP is the standard in the Spring/Java ecosystem. `getConnection()` from a pool is a sub-millisecond operation. Spring Boot auto-configures HikariCP from application.properties — you just inject DataSource or JdbcTemplate.

**Red flag: "I don't need to close resources explicitly, the GC handles it."**
Stronger answer: The GC finalizer may eventually close JDBC resources, but finalization timing is non-deterministic. Between GC runs, open ResultSets and Statements accumulate, holding server-side cursors. Open Connections are never returned to the pool, starving other threads. Use try-with-resources — it is not optional.

**Red flag: "Batch processing just means calling execute() multiple times in a loop."**
Stronger answer: Calling execute() in a loop still sends one statement per round trip. True batch processing uses addBatch() to queue statements and executeBatch() to send them all in a single network call. Combined with disabling autocommit, a single batch + single commit can be 50–100x faster than individual execute + autocommit per row.

**Red flag: Confusing `rs.getInt()` returning 0 with the actual value 0.**
Stronger answer: `rs.getInt()` returns 0 both when the column value is 0 and when it is SQL NULL. Always check `rs.wasNull()` after reading a nullable numeric column, or use `rs.getObject("col", Integer.class)` which returns Java null for SQL NULL.

**Red flag: "I set HikariCP's maximumPoolSize to 200 to handle high traffic."**
Stronger answer: More pool connections does not mean better throughput. PostgreSQL processes connections with worker processes; too many concurrent connections cause CPU context-switching overhead. The database itself has a `max_connections` limit. In practice, applications often perform best with 10–20 pool connections. If you need more throughput, add PgBouncer in transaction-mode pooling in front of PostgreSQL rather than increasing the application-side pool.

---

## 8. CHEAT SHEET

```
JDBC CLASS HIERARCHY
  DataSource → Connection → PreparedStatement → ResultSet
  Always use DataSource (pool) in production, never DriverManager

STATEMENT TYPES
  Statement          → raw SQL, no params, injection risk
  PreparedStatement  → parameterized, plan-cached, injection-safe ← USE THIS
  CallableStatement  → stored procedures

PREPARED STATEMENT KEY FACTS
  ? placeholders, 1-based index (setString(1, ...), setInt(2, ...))
  PostgreSQL: plan cached after prepareThreshold=5 executions (default)
  Set prepareThreshold=1 in URL for batch-heavy workloads

TRANSACTION CONTROL
  conn.setAutoCommit(false)  → start manual transaction
  conn.commit()              → persist all changes
  conn.rollback()            → undo all changes
  conn.rollback(savepoint)   → undo to savepoint only
  ALWAYS restore setAutoCommit(true) before returning to pool

BATCH PROCESSING
  ps.addBatch()        → queue current parameters
  ps.executeBatch()    → send all queued to DB; returns int[]
  ps.clearBatch()      → reset queue
  Wrap in transaction for atomicity + performance
  Chunk size: 500–1000 rows per flush
  PostgreSQL URL param: reWriteBatchedInserts=true

NULL HANDLING
  rs.getInt() → returns 0 for SQL NULL (silent!)
  rs.wasNull() → true if last getter returned NULL
  rs.getObject("col", Integer.class) → returns Java null for SQL NULL

HIKARICP DEFAULTS (Spring Boot)
  maximumPoolSize  = 10
  connectionTimeout = 30 000ms (30s)
  idleTimeout      = 600 000ms (10min)
  maxLifetime      = 1 800 000ms (30min)
  leakDetectionThreshold = 0 (disabled by default, set to ~10000 in prod)
  reWriteBatchedInserts: NOT in HikariCP, add to JDBC URL

RESOURCE CLEANUP
  try (Connection c = ds.getConnection();
       PreparedStatement ps = c.prepareStatement(sql)) {
      try (ResultSet rs = ps.executeQuery()) { ... }
  }  // auto-closed in reverse order

COMMON EXCEPTIONS
  SQLTimeoutException        → pool exhausted (connection leak likely)
  PSQLException: duplicate key → constraint violation (handle per-row with savepoint)
  PSQLException: connection closed → stale connection from pool (set maxLifetime < DB timeout)
```

---

## 9. RAPID-FIRE

1. **What is the main advantage of PreparedStatement over Statement?** → Plan is compiled once (performance) and parameters are bound as data (SQL injection prevention).
2. **What does autocommit=true mean in JDBC?** → Every statement is automatically wrapped in its own transaction and committed immediately.
3. **What does connection.close() do when using a pool?** → Returns the connection to the pool; does not close the underlying TCP connection.
4. **How do you send 10,000 inserts efficiently with JDBC?** → Use PreparedStatement with addBatch(), flush with executeBatch() in chunks of 500–1000, all inside a single transaction.
5. **What is HikariCP's default maximumPoolSize?** → 10.
6. **What does rs.getInt() return for a NULL column?** → 0 — check rs.wasNull() or use rs.getObject("col", Integer.class).
7. **What exception indicates pool exhaustion?** → SQLTimeoutException with the message "Timeout waiting for connection from pool".
8. **How do you set transaction isolation level in JDBC?** → conn.setTransactionIsolation(Connection.TRANSACTION_REPEATABLE_READ) before any statements.
9. **What is a savepoint?** → A named intermediate rollback target within a transaction; set with conn.setSavepoint(), rollback with conn.rollback(savepoint).
10. **Why should you use try-with-resources for JDBC?** → Guarantees Connection, PreparedStatement, and ResultSet are closed in order, preventing resource and pool leaks.
11. **What is the reWriteBatchedInserts JDBC URL parameter?** → PostgreSQL-specific; rewrites individual INSERT batch calls into a single multi-row INSERT, significantly improving batch insert performance.
12. **What is a CallableStatement?** → A JDBC statement for calling stored procedures, using syntax `{call proc(?, ?)}`.
13. **What is the N+1 query problem?** → Fetching N parent rows then issuing one query per row to fetch children — N+1 total queries. Fix with JOIN or IN-clause batch fetch.
14. **What does prepareThreshold=5 mean for PostgreSQL JDBC?** → The driver uses simple text queries for the first 5 executions, then creates a server-side prepared statement for plan caching on the 5th.
15. **How does Spring's @Transactional interact with connection pooling?** → Spring binds one connection to the current thread on method entry; all JdbcTemplate calls within the transaction reuse that bound connection, then it is committed/rolled back and returned to the pool on method exit.
