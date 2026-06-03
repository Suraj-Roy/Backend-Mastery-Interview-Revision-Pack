# Module 04 — Exception Handling

---

## 1. CORE REFRESHER

### The Throwable Hierarchy

```
java.lang.Throwable
├── java.lang.Error                  ← serious JVM-level failures; do NOT catch
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   ├── AssertionError
│   └── VirtualMachineError
└── java.lang.Exception              ← application-level problems
    ├── Checked exceptions           ← must declare or handle (compile-enforced)
    │   ├── IOException
    │   ├── SQLException
    │   ├── ClassNotFoundException
    │   └── ... (any Exception subclass that is NOT RuntimeException)
    └── java.lang.RuntimeException   ← unchecked; compiler does NOT enforce handling
        ├── NullPointerException
        ├── IllegalArgumentException
        ├── IllegalStateException
        ├── IndexOutOfBoundsException
        ├── ClassCastException
        ├── UnsupportedOperationException
        └── ...
```

**Error**: signals a serious JVM or system failure the application cannot reasonably recover from. Never catch `Error` (except in frameworks like test runners that must continue after `AssertionError`). Never catch `Throwable` broadly in application code.

**Checked Exception**: the compiler requires you either `catch` it or declare it with `throws`. Models conditions the caller is expected to handle: file not found, network unavailable, invalid SQL. Introduced by Java because these are foreseeable and recoverable failure modes in external systems.

**Unchecked Exception (RuntimeException and subclasses)**: signals programming errors — bugs. The caller is not expected to recover; they should fix the code. `NullPointerException` means a null wasn't checked; `IllegalArgumentException` means a contract was violated by the caller.

### Checked vs Unchecked — The Design Debate

**Pro-checked** (original Java design): forces API callers to consider failure paths; improves reliability of systems that interact with I/O. You can't accidentally ignore an `IOException`.

**Against-checked** (dominant modern view, supported by C#, Kotlin, most modern JVM languages):
- Checked exceptions bleed into every layer of an abstraction stack (forces `throws IOException` from DAO to service to controller).
- They make functional interfaces (`Runnable`, `Function`, `Callable`) painful — lambdas cannot throw checked exceptions.
- They are frequently misused: `catch (Exception e) {}` (swallowing) or `throws Exception` (over-declaring).
- Spring Framework, Hibernate, and most modern Java frameworks convert checked exceptions to `RuntimeException` subclasses (e.g., `DataAccessException`).

**Modern best practice**: Use unchecked exceptions for almost everything. Use checked exceptions only when the caller has a genuinely reasonable and common recovery path. `FileNotFoundException` is a legitimate checked exception; `RecordNotFoundException` is a `RuntimeException`.

### try-with-resources and AutoCloseable

`try-with-resources` (Java 7+) automatically calls `close()` on any resource declared in the `try(...)` header when the block exits — whether normally, via `return`, or via exception.

**Requirements**: the resource must implement `java.lang.AutoCloseable` (one method: `void close() throws Exception`). `java.io.Closeable` is a subinterface that narrows `close()` to `throws IOException`.

```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    // use conn, ps
} // ps.close() called, then conn.close() — reverse declaration order
// Expected: both resources closed even if an exception is thrown mid-block
```

Resources are closed in **reverse declaration order**. If `close()` itself throws, and an exception is already in flight from the block body, the close exception is **suppressed** (attached to the primary exception). Retrieve with `primaryException.getSuppressed()`.

**`finally` block vs try-with-resources ordering**:
- `finally` runs AFTER the resource `close()` calls. So the order is: body exits → resources closed (reverse order) → `finally` block runs.
- If `finally` contains a `return` statement, it overrides any pending exception or return value from the `try` block — this is the classic "what prints?" trap.

### `finally` + `return` — the trap

```java
int example() {
    try {
        return 1;
    } finally {
        return 2; // finally's return OVERRIDES the try's return
    }
}
// example() returns 2, not 1
// The pending return value 1 is silently discarded — NEVER put return in finally
```

```java
int example2() {
    try {
        throw new RuntimeException("try");
    } finally {
        return 3; // finally's return SWALLOWS the exception
    }
}
// example2() returns 3 — the RuntimeException is silently lost. Extremely dangerous.
```

**Rule**: never put `return`, `break`, `continue`, or `throw` in a `finally` block. These control-flow statements suppress exceptions from the `try`/`catch` block.

### `finally` execution guarantees

`finally` runs even when:
- A `return` statement is in the `try` block.
- An exception is thrown in `try`.
- `catch` throws a different exception.

`finally` does NOT run when:
- `System.exit()` is called.
- The JVM is killed (`kill -9`).
- The thread is a daemon and all non-daemon threads have finished.

### Custom Exceptions

**When to create a custom exception**:
1. You want a domain-meaningful name that communicates intent: `PaymentDeclinedException`, `OrderNotFoundException`, `InsufficientInventoryException`.
2. You need to carry domain-specific data (error codes, entity IDs) beyond a message string.
3. You want to define a stable exception hierarchy for an API (allows callers to catch `OrderException` and get all order-related failures).

**When NOT to create a custom exception**:
- Just to rename an existing standard exception with no added meaning.
- When a standard exception (`IllegalArgumentException`, `IllegalStateException`) communicates the problem perfectly.

```java
// Domain exception with extra data
public class OrderNotFoundException extends RuntimeException {
    private final long orderId;

    public OrderNotFoundException(long orderId) {
        super("Order not found: " + orderId);
        this.orderId = orderId;
    }

    // Exception chaining — wraps the cause
    public OrderNotFoundException(long orderId, Throwable cause) {
        super("Order not found: " + orderId, cause);
        this.orderId = orderId;
    }

    public long getOrderId() { return orderId; }
}
```

### Exception Chaining

Preserve the original cause by passing it to the exception constructor. Without chaining, the root cause is lost — debugging becomes guesswork.

```java
try {
    repository.findById(id);
} catch (DataAccessException e) {
    throw new OrderNotFoundException(id, e); // chain: e is the cause
}
// getCause() → DataAccessException, which wraps the original SQLException
```

### Best Practices (the non-negotiables)

1. **Never swallow exceptions**: `catch (Exception e) {}` silently hides bugs. At minimum log at `ERROR` level and rethrow or wrap.
2. **Never catch `Exception` or `Throwable` broadly** in business logic — you'll accidentally swallow `OutOfMemoryError`, `StackOverflowError`, `NullPointerException`.
3. **Fail fast**: validate inputs at the boundary with `IllegalArgumentException` or `Objects.requireNonNull()`. Don't let invalid state propagate deep into the system.
4. **Catch specific, throw specific**: catch `SQLException`, not `Exception`. Rethrow as a more meaningful domain exception.
5. **Don't use exceptions for flow control**: checking `contains()` before `get()` is O(n) sometimes, but using exceptions as branching (`try { map.get(k).doSomething() } catch (NPE)`) is a performance and readability disaster.
6. **Log once, at the boundary**: if you log an exception and rethrow it, the caller logs it again — duplicate stack traces. Log at the highest layer that makes a recovery decision.
7. **Always preserve the cause**: wrap exceptions with `new MyException("msg", cause)`, never drop the cause.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**Checked vs unchecked**
"Checked exceptions are enforced at compile time — if a method can throw one, you must either catch it or declare it in your method signature. Unchecked RuntimeExceptions are not enforced; they represent bugs or programming errors that the caller isn't expected to recover from. The modern consensus is to prefer unchecked exceptions because checked exceptions leak through abstraction layers and are frequently misused — Spring converts everything to unchecked DataAccessException for exactly this reason."

**try-with-resources**
"try-with-resources automatically calls close() on any resource you declare in the try header when the block exits, regardless of whether it exits normally or with an exception. The resources close in reverse order of declaration. If close() itself throws and an exception was already in flight, the close exception gets attached as a suppressed exception — you don't lose it, but it doesn't hide the primary failure. It replaced the old try-catch-finally pattern for resource cleanup and eliminated a whole class of resource-leak bugs."

**finally + return trap**
"The finally block always runs before the method actually returns. If finally has its own return statement, it overrides whatever value the try block was about to return — and worse, it swallows any pending exception. You should never put a return, throw, or break in a finally block. This is a classic interview trick question."

**When to create a custom exception**
"I create a custom exception when I need a domain-meaningful name that tells callers exactly what went wrong, or when I need to carry extra context like an entity ID or error code. I extend RuntimeException unless there is a compelling reason for the caller to be forced to handle it at compile time — which is rare in service code. I always include a constructor that accepts a cause to preserve the exception chain."

---

## 3. INTERVIEW Q&A

**[Junior] Q1. What is the difference between Error and Exception?**
A: Both extend `Throwable`, but `Error` represents serious JVM-level or system-level failures that the application cannot reasonably recover from (`OutOfMemoryError`, `StackOverflowError`). `Exception` represents application-level failures. You should never catch `Error` in application code; catching `Exception` should be done carefully and specifically.

**[Junior] Q2. What is the difference between checked and unchecked exceptions?**
A: Checked exceptions (subclasses of `Exception` but not `RuntimeException`) are enforced by the compiler — you must declare or catch them. They model foreseeable, recoverable failures in external systems. Unchecked exceptions (subclasses of `RuntimeException`) are not compiler-enforced; they model programming errors (bugs) the caller isn't expected to recover from.

**[Junior] Q3. What does try-with-resources do and what interface must resources implement?**
A: It automatically calls `close()` on declared resources when the block exits. Resources must implement `AutoCloseable` (or its subinterface `Closeable`). Multiple resources are declared in a single `try(...)` block and closed in reverse declaration order.

**[Junior] Q4. Does `finally` always run?**
A: Almost always — it runs even on a `return` in the `try` block, or on an exception. It does NOT run if `System.exit()` is called, the JVM is killed externally, or the thread is a daemon and the JVM shuts down.

**[Junior] Q5. What is exception chaining and why is it important?**
A: Chaining means passing the original (`cause`) exception to the new exception's constructor, so the full stack trace is preserved. Without it, if you catch `SQLException` and throw `OrderNotFoundException`, the original database error is lost. With chaining, `getCause()` leads to the root cause — critical for debugging.

**[Mid] Q6. What prints in this code?**
```java
int f() {
    try { return 1; }
    finally { return 2; }
}
```
A: `2`. The `finally` block executes before the method returns, and its `return 2` overrides the pending `return 1`. The value 1 is discarded silently. This is why `return` in `finally` is dangerous and should never be used.

**[Mid] Q7. What happens if both the try block throws an exception and close() throws in try-with-resources?**
A: The exception from the `try` block is the primary exception and propagates normally. The exception from `close()` is attached to it as a suppressed exception — accessible via `primaryException.getSuppressed()`. This is better than the old `finally` approach where the close exception would replace the primary exception, losing the original error.

**[Mid] Q8. Why do frameworks like Spring convert checked exceptions to unchecked?**
A: Checked exceptions force every layer (DAO, service, controller) to declare `throws IOException` or `throws SQLException` or catch them, polluting the API surface. They also cannot be thrown from lambdas or functional interfaces. Spring wraps JDBC exceptions in `DataAccessException` (unchecked) so business logic can remain clean and exception handling can be cross-cutting (e.g., handled globally by a `@ControllerAdvice` in Spring MVC).

**[Mid] Q9. What is the difference between `Closeable` and `AutoCloseable`?**
A: `AutoCloseable` (Java 7) declares `void close() throws Exception` — the broadest possible signature. `Closeable` (Java 5, updated) extends `AutoCloseable` and narrows it to `void close() throws IOException`. Implement `Closeable` for I/O resources (streams, connections). Implement `AutoCloseable` for resources whose close operation might throw non-I/O exceptions. Both work with try-with-resources.

**[Mid] Q10. When should you NOT create a custom exception?**
A: When a standard exception communicates the problem perfectly. `IllegalArgumentException` for invalid method arguments, `IllegalStateException` for invalid object state, `UnsupportedOperationException` for unimplemented operations, `NullPointerException` (via `Objects.requireNonNull`) for null parameters. Creating `InvalidArgumentException` as a thin wrapper around `IllegalArgumentException` adds no value and increases codebase noise.

**[Senior] Q11. What are the consequences of catching `Exception` broadly?**
A: (1) You accidentally catch `RuntimeException` subclasses like `NullPointerException`, `OutOfMemoryError` (which is actually `Error` but indicates you are catching too broadly), masking bugs. (2) You prevent the exception from propagating to the layer that can actually handle it. (3) Combined with swallowing (empty catch body or just logging), it creates silent failures that are nearly impossible to debug in production. (4) It violates the principle of specific exception handling, which prevents recovery logic from knowing what actually went wrong.

**[Senior] Q12. Explain the trade-off between using exceptions for control flow vs explicit checks.**
A: Exceptions carry significant overhead: JVM must capture a stack trace (configurable — `-XX:-OmitStackTraceInFastThrow` affects this), allocate the exception object, and unwind the call stack. For expected/frequent conditions (e.g., "record not found" in a read-heavy query), using `Optional<T>` or returning `null` and checking explicitly is far more performant. Use exceptions for truly exceptional, unexpected failure cases. The rule: if the condition occurs often in normal operation, it's not exceptional — model it differently.

**[Senior] Q13. How does `-XX:OmitStackTraceInFastThrow` affect exception behaviour?**
A: When the JIT detects a specific exception site is thrown frequently (e.g., a `NullPointerException` in a hot loop), it may reuse a pre-allocated exception with an empty stack trace to reduce overhead. The exception is thrown, but `getStackTrace()` returns an empty array — the stack trace is missing. This means log entries show `NullPointerException` with no location. `-XX:-OmitStackTraceInFastThrow` disables this JIT optimisation, restoring full stack traces at the cost of performance. Extremely important to know when debugging NPEs in production that have empty stack traces.

**[Senior] Q14. Design a custom exception hierarchy for an order management service.**
A: Start with a root domain exception: `OrderException extends RuntimeException` (all order-related failures). Branch by category: `OrderNotFoundException extends OrderException` (404 semantics), `OrderValidationException extends OrderException` (400 semantics, carries a `List<ValidationError>`), `OrderPaymentException extends OrderException` (payment-specific, carries a `PaymentErrorCode`). The hierarchy lets callers catch `OrderException` to handle all order failures generically, or catch specific subclasses for fine-grained handling. In a Spring Boot REST API, a `@ControllerAdvice` maps each type to an HTTP status code without if/else chains.

**[Senior] Q15. What is the multi-catch syntax and when is it useful?**
A: Java 7 allows `catch (IOException | SQLException e)` to handle multiple exception types with one handler. The caught variable is implicitly `final`. Useful when the handling logic is identical for two otherwise unrelated exception types. Importantly, you cannot multi-catch exceptions where one is a supertype of the other — the compiler rejects it as the narrower type is redundant.

```java
try {
    riskyOperation();
} catch (IOException | SQLException e) {
    log.error("Data access failed", e);  // e is effectively final
    throw new DataLayerException("Operation failed", e);
}
```

**[Senior] Q16. How do suppressed exceptions work and why were they added?**
A: Before Java 7, if `close()` in a `finally` block threw an exception while another exception was already propagating, the `finally` exception replaced the original, permanently losing it. `try-with-resources` stores the secondary exception via `addSuppressed(Throwable)` on the primary exception. You retrieve them with `getSuppressed()`. This preserves the original failure while not hiding the close failure. Logging frameworks like Logback know to print suppressed exceptions in the stack trace.

---

## 4. GOTCHAS & TRAPS

**Trap: "What prints?" with finally + return**
```java
static int count() {
    int x = 0;
    try {
        x = 1;
        return x;       // x=1 is saved as pending return value
    } finally {
        x = 2;          // mutates local x, but pending return value was already captured
        // no return here
    }
}
// Prints: 1
// The pending return value (1) was captured when "return x" was evaluated.
// finally mutates x locally but DOES NOT change the captured return value.
// If finally had "return x;" it would return 2.
```
Key distinction: `finally` mutating a local variable does NOT change the return value unless it has its own `return` statement.

**Trap: Exception swallowing in catch-and-rethrow**
```java
// WRONG — loses cause:
try { dao.save(entity); }
catch (DataAccessException e) {
    throw new ServiceException("Save failed"); // cause is lost
}

// CORRECT — preserves cause:
catch (DataAccessException e) {
    throw new ServiceException("Save failed", e);
}
```

**Trap: Catching Throwable or Error**
```java
// WRONG:
try { someOperation(); }
catch (Throwable t) { log.error("Error", t); } // catches OutOfMemoryError, VirtualMachineError
// After OOM, the JVM may be in an unrecoverable state; logging may itself fail or corrupt state.
```
Only framework-level shutdown hooks and test runners may catch `Throwable`. Application code never should.

**Trap: Checked exception from a lambda**
```java
List<String> files = List.of("a.txt", "b.txt");
// WRONG — Files.readString throws checked IOException, not allowed in Function:
// files.stream().map(f -> Files.readString(Path.of(f))).toList();

// Option 1 — wrap in try-catch inside lambda (ugly but valid):
files.stream().map(f -> {
    try { return Files.readString(Path.of(f)); }
    catch (IOException e) { throw new UncheckedIOException(e); }
}).toList();

// Option 2 — use a utility wrapper:
@FunctionalInterface
interface ThrowingFunction<T, R> {
    R apply(T t) throws Exception;
}
```

**Trap: Multi-resource try-with-resources — which closes first?**
```java
try (A a = new A(); B b = new B()) { ... }
// Close order: b.close() THEN a.close() — reverse of declaration
// If b.close() throws, a.close() still runs — TWO close exceptions possible;
// the second is suppressed
```

**Trap: Finally vs catch in exception propagation**
```java
try {
    throw new IllegalStateException("original");
} catch (IllegalStateException e) {
    throw new RuntimeException("from catch"); // this is now the active exception
} finally {
    // No return/throw here → "from catch" propagates
    // If finally threw: would suppress "from catch"
}
// Result: RuntimeException("from catch") propagates
```

---

## 5. COMPARISON TABLES

### Checked vs Unchecked

| Aspect | Checked Exception | Unchecked (RuntimeException) |
|---|---|---|
| Compiler enforcement | Yes — must declare or catch | No |
| Extends | `Exception` (not RuntimeException) | `RuntimeException` |
| Models | Foreseeable external failures | Programming errors / bugs |
| Lambda-friendly | No — cannot throw from `Function`, `Runnable` | Yes |
| Spring approach | Wraps in `DataAccessException` (unchecked) | Used directly |
| Examples | `IOException`, `SQLException` | `NPE`, `IllegalArgumentException` |

### try-catch-finally vs try-with-resources

| Aspect | try-catch-finally | try-with-resources |
|---|---|---|
| Resource closing | Manual (`finally` block) | Automatic (`close()` on exit) |
| Close order | Whatever you write | Reverse declaration order |
| Exception if close() throws | Replaces primary exception | Suppressed (attached to primary) |
| Null resource check | Manual | Auto — null resources are skipped |
| Requires | Nothing | `AutoCloseable` implementation |
| Verbosity | High | Low |
| Leak risk | High (if you forget the finally) | None |

### Exception Types — What to Catch

| Situation | Throw | Catch |
|---|---|---|
| Null argument | `NullPointerException` (or `Objects.requireNonNull`) | Don't — fix the caller |
| Invalid argument | `IllegalArgumentException` | Don't — fix the caller |
| Invalid object state | `IllegalStateException` | Don't — fix the code |
| Entity not found | `EntityNotFoundException extends RuntimeException` | In REST handler → 404 |
| External I/O failure | `UncheckedIOException` (wrapping `IOException`) | At integration boundary |
| Unrecoverable | `Error` subclass | Never in app code |

---

## 6. CODE SNIPPETS

### Throwable hierarchy and instanceof checks

```java
try {
    int[] arr = new int[Integer.MAX_VALUE]; // OutOfMemoryError
} catch (OutOfMemoryError e) {
    // WRONG — never do this in production code
    System.out.println("OOM caught: " + e.getMessage());
}
// Correct: let OOM propagate; use JVM flags (-Xmx, heap dumps) to diagnose
```

### try-with-resources — suppressed exceptions

```java
class FailingResource implements AutoCloseable {
    private final String name;
    FailingResource(String name) { this.name = name; System.out.println("Open: " + name); }
    @Override public void close() throws Exception {
        System.out.println("Close: " + name);
        throw new Exception("close failed: " + name);
    }
}

try (FailingResource a = new FailingResource("A");
     FailingResource b = new FailingResource("B")) {
    throw new RuntimeException("body failed");
} catch (RuntimeException e) {
    System.out.println("Primary: " + e.getMessage());
    for (Throwable s : e.getSuppressed()) System.out.println("Suppressed: " + s.getMessage());
}
// Expected output:
// Open: A
// Open: B
// Close: B
// Close: A
// Primary: body failed
// Suppressed: close failed: B
// Suppressed: close failed: A
```

### finally + return trap — the two cases

```java
// Case 1: finally mutates variable (no return in finally)
static int test1() {
    int x = 0;
    try { x = 1; return x; }
    finally { x = 2; } // x is changed locally; return value already captured as 1
}
System.out.println(test1()); // 1

// Case 2: finally has return — overrides try's return
static int test2() {
    try { return 1; }
    finally { return 2; }
}
System.out.println(test2()); // 2

// Case 3: finally swallows exception with return
static int test3() {
    try { throw new RuntimeException("gone"); }
    finally { return 3; } // exception is silently swallowed
}
System.out.println(test3()); // 3, RuntimeException is lost
```

### Custom exception hierarchy — Spring Boot 3

```java
// Base domain exception
public class AppException extends RuntimeException {
    private final String errorCode;
    public AppException(String errorCode, String message) {
        super(message); this.errorCode = errorCode;
    }
    public AppException(String errorCode, String message, Throwable cause) {
        super(message, cause); this.errorCode = errorCode;
    }
    public String getErrorCode() { return errorCode; }
}

// Specific exception with domain data
public class OrderNotFoundException extends AppException {
    private final long orderId;
    public OrderNotFoundException(long orderId) {
        super("ORDER_NOT_FOUND", "Order not found: " + orderId);
        this.orderId = orderId;
    }
    public long getOrderId() { return orderId; }
}

// Spring Boot global handler
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleOrderNotFound(OrderNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse(ex.getErrorCode(), ex.getMessage()));
    }

    @ExceptionHandler(AppException.class)
    public ResponseEntity<ErrorResponse> handleAppException(AppException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(new ErrorResponse(ex.getErrorCode(), ex.getMessage()));
    }
}
// GET /orders/999 → 404 {"errorCode":"ORDER_NOT_FOUND","message":"Order not found: 999"}
```

### Fail-fast validation with custom exception

```java
@Service
public class OrderService {

    public Order createOrder(CreateOrderRequest req) {
        Objects.requireNonNull(req, "Request must not be null");
        if (req.items().isEmpty()) {
            throw new IllegalArgumentException("Order must contain at least one item");
        }
        if (req.customerId() <= 0) {
            throw new IllegalArgumentException("Invalid customer ID: " + req.customerId());
        }
        // proceed knowing inputs are valid
        return orderRepository.save(Order.from(req));
    }
}
```

### Exception chaining — PostgreSQL + Spring Boot 3

```java
@Repository
public class OrderRepository {

    public Order findById(long id) {
        try {
            return jdbcTemplate.queryForObject(
                "SELECT * FROM orders WHERE id = ?",
                orderRowMapper, id);
        } catch (EmptyResultDataAccessException e) {
            throw new OrderNotFoundException(id); // wraps nothing — not a system error
        } catch (DataAccessException e) {
            throw new OrderNotFoundException(id, e); // chains underlying DB error
        }
    }
}
// Stack trace: OrderNotFoundException → DataAccessException → underlying SQLException
// getCause() chain preserved for debugging
```

---

## 7. RED FLAGS

**Red flag: Empty catch block.**
```java
try { riskyOp(); } catch (Exception e) {}
```
This is the single most dangerous pattern in Java. Exceptions disappear silently; bugs become intermittent mysteries. At minimum: `log.error("Operation failed", e); throw new RuntimeException(e);`. A candidate who writes this is a maintenance liability.

**Red flag: `catch (Exception e)` for everything.**
Demonstrates either laziness or misunderstanding. The stronger answer: catch the most specific exception type possible. If you don't know what exceptions a method throws, check the Javadoc or source. Catching `Exception` prevents meaningful recovery and hides bugs.

**Red flag: Losing the cause when wrapping exceptions.**
```java
// WRONG:
throw new ServiceException("Failed to save order"); // cause dropped
// RIGHT:
throw new ServiceException("Failed to save order", e);
```
This shows the candidate doesn't debug production issues. A missing cause means a missing root-cause stack trace in logs.

**Red flag: "Use checked exceptions for everything important."**
A dated Java 1.x mindset. Modern Java, Kotlin, C#, Go, and virtually every new language moved away from pervasive checked exceptions. Spring, Hibernate, and the Java community at large use unchecked. The candidate should be able to articulate the trade-off, not just repeat the "checked = important" heuristic.

**Red flag: `return` in a `finally` block.**
Either the candidate has never seen this trap or doesn't understand it. In production code it silently discards exceptions and return values. Any Spring Boot code that catches an exception, logs it, then returns a value from `finally` has a bug.

**Red flag: `throws Exception` on every method signature.**
This is the worst of checked exceptions: it forces every caller to handle `Exception` (or declare it), defeats the purpose of checked exceptions entirely (you learn nothing about what can go wrong), and is the flag of someone who suppresses compiler errors rather than thinking about exception design.

**Red flag: Creating custom exceptions that extend `Exception` (checked) when there's no recovery path.**
A `UserNotFoundException` that extends `Exception` forces every service method to declare `throws UserNotFoundException`, polluting the codebase. Unless callers have distinct recovery logic, this should extend `RuntimeException`.

---

## 8. CHEAT SHEET

```
HIERARCHY:
  Throwable
  ├── Error       = JVM failure; NEVER catch in app code
  └── Exception
      ├── checked = compiler-enforced; declare throws OR catch; models external failures
      └── RuntimeException (unchecked) = bugs; no compiler enforcement; prefer in modern code

try-with-resources:
  requires AutoCloseable (close() throws Exception)
  Closeable extends AutoCloseable (close() throws IOException)
  close() order = REVERSE of declaration
  exception during close() → SUPPRESSED (getPrimaryException().getSuppressed())
  finally still runs AFTER close() calls

finally:
  ALWAYS runs (except System.exit(), JVM kill, daemon shutdown)
  return/throw/break in finally → OVERRIDES try/catch control flow
  finally mutating a variable ≠ changing the captured return value
  NEVER put return/throw in finally

EXCEPTION CHAINING:
  throw new MyException("msg", cause);  // always pass cause
  e.getCause()  → immediate cause
  e.getSuppressed() → array of suppressed (close failures in TWR)

CUSTOM EXCEPTION:
  extend RuntimeException (prefer)
  or extend Exception only when caller genuinely recovers
  include (String message) and (String message, Throwable cause) constructors
  carry domain data as final fields

BEST PRACTICES:
  - Never swallow: catch, log, rethrow or wrap
  - Never catch Exception broadly in business logic
  - Never catch Error
  - Fail fast: validate at entry, throw early
  - Catch specific, wrap with cause, throw domain exception
  - Log once at the boundary that makes recovery decisions
  - Don't use exceptions for normal control flow (use Optional / return codes)

SPRING BOOT:
  @ControllerAdvice + @ExceptionHandler → global REST error mapping
  DataAccessException (unchecked) wraps all Spring JDBC/JPA exceptions
```

---

## 9. RAPID-FIRE

1. **Q: What is the parent of all exceptions and errors in Java?** A: `java.lang.Throwable`.
2. **Q: What is the difference between `Error` and `Exception`?** A: `Error` = JVM/system failure, do not catch. `Exception` = application-level problem, can be caught.
3. **Q: Does `finally` run if `System.exit()` is called?** A: No.
4. **Q: What interface must a class implement to be used in try-with-resources?** A: `AutoCloseable`.
5. **Q: In try-with-resources with two resources, which closes first?** A: The last declared — close order is reverse of declaration.
6. **Q: What happens if both the try body and `close()` throw?** A: The body exception is primary; the close exception is suppressed (accessible via `getSuppressed()`).
7. **Q: What does `return` in a `finally` block do?** A: Overrides any return value or pending exception from the `try`/`catch` block — extremely dangerous.
8. **Q: What is exception chaining?** A: Passing the original cause to the new exception constructor so the root cause stack trace is preserved.
9. **Q: Should `UserNotFoundException` extend `Exception` or `RuntimeException`?** A: `RuntimeException` — callers don't have a meaningful recovery path; forcing `throws` pollutes the API.
10. **Q: Name two things you should never do with exceptions.** A: (1) Catch and swallow silently. (2) Drop the cause when wrapping.
11. **Q: What replaces manual `close()` in `finally` blocks?** A: `try-with-resources`.
12. **Q: Can a lambda throw a checked exception?** A: Not directly — standard functional interfaces (`Function`, `Runnable`) don't declare checked throws. Wrap in try-catch inside the lambda or use `UncheckedIOException`.
13. **Q: What annotation enables global exception handling in Spring Boot?** A: `@RestControllerAdvice` (or `@ControllerAdvice` + `@ExceptionHandler`).
14. **Q: What is `OmitStackTraceInFastThrow`?** A: A JIT optimisation that reuses pre-allocated exceptions with empty stack traces for frequently-thrown exceptions. Disable with `-XX:-OmitStackTraceInFastThrow` to restore stack traces for debugging.
15. **Q: What is the multi-catch syntax?** A: `catch (IOException | SQLException e)` — handles multiple unrelated exception types in one block; `e` is implicitly final.
