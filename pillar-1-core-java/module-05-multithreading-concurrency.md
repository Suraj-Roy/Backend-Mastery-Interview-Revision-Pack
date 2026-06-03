# Module 05 — Multithreading & Concurrency
**Pillar 1 · Core Java | Senior-Defining Topic**

---

## 1. CORE REFRESHER

### Thread Creation — Three Entry Points
Java gives you three abstractions to put work on a thread:

- **`Runnable`** — a `void` task with no return value, no checked exception. Use when you fire-and-forget.
- **`Callable<V>`** — returns a result of type `V` and can throw a checked exception. Used with `ExecutorService.submit()`.
- **`Thread`** — the OS-level unit. You can subclass it or hand it a `Runnable`. Directly creating `Thread` objects is almost always wrong in production; hand work to a pool instead.

Rule of thumb: prefer `Callable` + `ExecutorService` over raw threads. Prefer `CompletableFuture` or virtual threads (Java 21) over both.

### ExecutorService & Thread Pool Model
`ExecutorService` decouples task submission from execution policy. Key factory methods in `Executors`:

| Factory | Behaviour |
|---|---|
| `newFixedThreadPool(n)` | `n` live threads, unbounded queue — can OOM under sustained load |
| `newCachedThreadPool()` | Threads created on demand, reused if idle < 60 s — unbounded thread count |
| `newSingleThreadExecutor()` | Serial FIFO queue; guarantees ordering |
| `newScheduledThreadPool(n)` | Delay / periodic tasks |
| `newVirtualThreadPerTaskExecutor()` | Java 21; one virtual thread per submitted task |

**Pool sizing heuristic (Brian Goetz):**
- CPU-bound tasks → `threads ≈ Runtime.getRuntime().availableProcessors() + 1`
- I/O-bound tasks → `threads ≈ N_cpu × (1 + wait_time / compute_time)` — can be much larger
- With virtual threads the question becomes moot for I/O-bound work.

Always **shut down** executor services: `shutdown()` (graceful) then `awaitTermination()`, or `shutdownNow()` (interrupts workers). Failing to do so is a resource leak.

### Java Memory Model (JMM)
The JMM defines when writes made by one thread are **visible** to another. Without synchronisation, the JVM and CPU are free to:
- Reorder instructions (compiler, JIT, CPU out-of-order execution)
- Cache field values in registers or L1/L2 cache without flushing to main memory

Two key properties:
- **Visibility** — does a thread see the most recent write?
- **Atomicity** — does an operation complete without interleaving?

### volatile — Visibility, Not Atomicity
`volatile` guarantees that every read of the variable goes to main memory and every write is flushed immediately. It **does not** make compound operations (check-then-act, read-modify-write) atomic. Classic bug: `volatile int count; count++` is still a race condition because `++` is three bytecodes (read, increment, write).

Use `volatile` for a single boolean flag (`volatile boolean running`) or a reference swap where the value published is always fully constructed.

### synchronized — Visibility + Atomicity
`synchronized` on a block or method acquires a monitor lock. It guarantees both visibility (all writes before the unlock are visible after the next lock on the same monitor) and atomicity (only one thread executes the block at a time). The cost: contention causes threads to block (OS park/unpark — expensive).

### Happens-Before
The JMM defines happens-before (HB) as the formal guarantee that one action's effects are visible to another. Key HB rules:
- **Program order** — each action in a thread HB every subsequent action in that thread.
- **Monitor unlock HB subsequent lock** on the same monitor.
- **volatile write HB subsequent volatile read** of the same field.
- **`Thread.start()` HB** every action in the started thread.
- **All actions in a thread HB** `Thread.join()` returns to the joining thread.
- **`CompletableFuture` completion HB** any dependent stage.

If you cannot draw a HB chain between a write and a read, you have a data race.

### Race Conditions
A race condition is a correctness bug that depends on the relative timing of threads. Two canonical forms:
- **Check-Then-Act** (e.g., `if (map.containsKey(k)) map.get(k)` — another thread can remove between check and act)
- **Read-Modify-Write** (e.g., `count++` without synchronisation)

### Deadlock — 4 Necessary Conditions (Coffman)
1. **Mutual exclusion** — resource held exclusively
2. **Hold and wait** — thread holds one lock and waits for another
3. **No preemption** — locks cannot be forcibly taken
4. **Circular wait** — T1 waits for T2's lock, T2 waits for T1's lock

**Prevention strategies:**
- Acquire locks in a **consistent global order** — eliminates circular wait
- Use **`tryLock(timeout)`** from `ReentrantLock` — detect and back off
- Prefer **lock-free** data structures (`ConcurrentHashMap`, atomics)
- Prefer **`java.util.concurrent`** higher-level primitives over raw `synchronized`

### Lock / ReentrantLock vs synchronized

| Aspect | `synchronized` | `ReentrantLock` |
|---|---|---|
| API | language keyword | explicit object |
| Try-lock | no | `tryLock()`, `tryLock(time, unit)` |
| Interruptible wait | no | `lockInterruptibly()` |
| Multiple conditions | one (`wait/notify`) | multiple `Condition` objects |
| Fairness | no | optional `new ReentrantLock(true)` |
| Performance (low contention) | similar | similar |
| Forgetting to unlock | impossible (compiler) | possible — always use `try/finally` |

`ReadWriteLock` / `ReentrantReadWriteLock` allows multiple concurrent readers but exclusive writers — ideal when reads dominate.

### Atomic Classes & CAS
`java.util.concurrent.atomic` — `AtomicInteger`, `AtomicLong`, `AtomicReference`, `AtomicStampedReference`.

These use **Compare-And-Swap (CAS)** — a single CPU instruction (`CMPXCHG`). CAS(address, expectedValue, newValue): atomically writes `newValue` only if the current value equals `expectedValue`, and reports success/failure. No OS lock is acquired. The thread spins on failure — efficient under low contention, degrades under high contention (spin-wait CPU waste). `LongAdder`/`LongAccumulator` shard the counter across cells to reduce contention for pure increment workloads.

**ABA problem:** CAS sees A→A and considers it unchanged, but another thread did A→B→A. Fix: `AtomicStampedReference` (adds a version stamp).

### ConcurrentHashMap Internals (Java 8+)
Backed by an array of `Node[]`. Locking is per-bucket (bin) using `synchronized` on the first node. For empty bins, `CAS` is used to insert the first node — no lock acquired. For bins that grow beyond a threshold (8 elements), the bin is converted from a linked list to a **red-black tree** (`TreeBin`), giving O(log n) worst-case lookup instead of O(n). Resize uses a cooperative transfer protocol where multiple threads help migrate bins.

`size()` is an approximation under concurrency. `mappingCount()` is preferred for large maps. The `putIfAbsent` / `computeIfAbsent` operations are atomic per-key.

### CompletableFuture Composition
`CompletableFuture<T>` implements both `Future<T>` and `CompletionStage<T>`. Key methods:

- `supplyAsync(Supplier, executor)` — async task with result
- `thenApply(fn)` — transform result (like `map`), same thread or pool
- `thenCompose(fn)` — flat-map, fn returns another `CompletableFuture`
- `thenCombine(other, fn)` — combine two independent futures
- `allOf(futures...)` — wait for all
- `anyOf(futures...)` — first to complete
- `exceptionally(fn)` — recover from exception
- `handle(fn)` — called whether complete or exceptional
- `join()` / `get()` — block for result (`join` wraps checked exceptions in `CompletionException`)

Default executor is `ForkJoinPool.commonPool()`. Always supply a custom executor for I/O tasks to avoid starving CPU-bound work on the common pool.

### Virtual Threads (Java 21 — GA)
Virtual threads are lightweight threads managed by the JVM, not the OS. A carrier thread (platform thread from a small pool) mounts a virtual thread, runs it until it blocks (e.g., on I/O, `sleep`, `synchronized`), then unmounts it and picks up another virtual thread. Millions of virtual threads can coexist with minimal memory overhead (~1 KB stack on creation vs ~1 MB for platform threads).

**What problem they solve:** Thread-per-request model was capped by platform thread count (typically hundreds to a few thousand). Virtual threads remove that ceiling for I/O-bound workloads without reactive/async programming.

**When NOT to use virtual threads:**
- CPU-bound tasks — still limited by core count; no benefit, slight overhead
- Tasks that hold `synchronized` blocks over blocking I/O — currently cause **pinning** (carrier thread is blocked too; JDK team is fixing this — `ReentrantLock` does not pin)
- Thread pools with virtual threads are an anti-pattern — use `newVirtualThreadPerTaskExecutor()` and let the JVM schedule
- Libraries relying on `ThreadLocal` for pooling (e.g., connection pools) must be audited — virtual threads make `ThreadLocal` state cheap to create but expensive if used for pooling assumptions

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**"What is the Java Memory Model?"**
"The JMM defines the rules under which one thread's writes are guaranteed to be visible to another thread. Without synchronisation, the JVM and CPU can reorder operations and cache values, so a write on Thread A might never be seen by Thread B. The JMM uses the happens-before relationship — if action A happens-before action B, then A's effects are visible to B. Volatile writes, monitor unlocks, and thread starts all establish happens-before edges."

**"What's the difference between volatile and synchronized?"**
"Volatile guarantees visibility for a single variable — reads always go to main memory, writes are immediately flushed. But it doesn't make compound operations atomic. Synchronized gives you both visibility and atomicity — the lock ensures only one thread executes the block, and the unlock flushes all writes so the next thread to acquire the lock sees a consistent state."

**"How do virtual threads differ from platform threads?"**
"Platform threads are a thin wrapper over OS threads — each costs about a megabyte of stack and context-switching involves the OS scheduler. Virtual threads are JVM-managed; they're mounted onto a small pool of carrier threads and unmounted when they block on I/O. You can have millions of them. The key trade-off is that CPU-bound work doesn't benefit, and you need to avoid holding synchronized locks over blocking calls to prevent carrier thread pinning."

**"How do you prevent deadlock?"**
"The cleanest prevention is imposing a global lock ordering — if every thread acquires lock A before lock B, circular wait is impossible. For more dynamic cases, ReentrantLock.tryLock with a timeout lets threads detect contention and back off. The deeper fix is to minimise lock scope and prefer lock-free data structures from java.util.concurrent."

**"What is CAS and why does it matter?"**
"CAS — Compare-And-Swap — is a single atomic CPU instruction: it reads a memory location, compares it to an expected value, and writes a new value only if the comparison succeeds. The AtomicInteger family uses this to implement thread-safe counters and references without OS locks. Under low contention it's much faster than synchronized. The downside is spin-retrying under high contention, which is why LongAdder exists for high-frequency counter updates."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is the difference between a process and a thread?**
A: A process is an independent program instance with its own memory space. Threads share the memory space of their parent process, which makes communication between threads cheaper but requires synchronisation to avoid data corruption. A JVM process can have many threads; threads within it share the heap but each has its own stack and program counter.

**[Junior] Q2: Why should you use ExecutorService instead of creating threads manually?**
A: Raw thread creation is expensive (each platform thread allocates ~1 MB stack, involves an OS syscall) and uncontrolled (no cap on thread count means OOM under load). ExecutorService pools and reuses threads, caps concurrency, queues excess tasks, and provides lifecycle management (`shutdown`, `awaitTermination`). It also makes it easy to swap execution policies without changing task code.

**[Junior] Q3: What does `synchronized` guarantee?**
A: Two things: (1) mutual exclusion — only one thread executes the block at a time, preventing race conditions on the enclosed state; (2) visibility — when a thread exits a synchronized block, all its writes are flushed to main memory; when another thread enters a synchronized block on the same monitor, it reads fresh values. This is why synchronising on different monitors is a common bug — you get neither guarantee between them.

**[Junior] Q4: What is a race condition? Give an example.**
A: A race condition is when the correctness of a program depends on the timing/interleaving of multiple threads. Classic example: two threads both read `balance = 100`, both compute `100 - 50 = 50`, and both write back `50`. The account ends up at 50 instead of 0 — one withdrawal is lost. Fix: `synchronized` on the balance update, or use `AtomicInteger`.

**[Junior] Q5: What is `ThreadLocal` used for?**
A: `ThreadLocal<T>` gives each thread its own isolated copy of a variable. Common use: storing a database connection, `SimpleDateFormat`, or a per-request context (user ID, trace ID) without passing it as a parameter. Pitfall: thread pools reuse threads, so `ThreadLocal` values persist across tasks. Always call `remove()` when the task ends to prevent stale data and memory leaks.

**[Mid] Q6: Explain the happens-before rules for volatile.**
A: A write to a volatile variable happens-before every subsequent read of that same variable. "Subsequent" means that in execution order (wall-clock), the read occurs after the write. This means that not only is the volatile field's value visible, but all writes the writing thread made before the volatile write are also visible to the reading thread. This is why a volatile flag can safely publish a fully-constructed object — if all fields are written before the volatile flag is set to `true`, and the reading thread checks the flag first, it sees a consistent object.

**[Mid] Q7: How does `ReentrantLock` differ from `synchronized`, and when would you choose it?**
A: Both provide mutual exclusion and memory visibility. `ReentrantLock` adds: `tryLock()` (non-blocking attempt), `tryLock(time, unit)` (timeout — good for deadlock avoidance), `lockInterruptibly()` (allows a waiting thread to be interrupted), and multiple `Condition` objects for fine-grained wait/signal. Choose `ReentrantLock` when you need any of those features. In low-contention code, `synchronized` is simpler and the JIT can apply lock elision; prefer it by default.

**[Mid] Q8: What is the ABA problem in CAS, and how does Java address it?**
A: CAS checks if a value equals an expected value before writing. If Thread A reads value A, gets suspended, Thread B changes A→B→A, then Thread A resumes and CAS sees A and succeeds — even though the state logically changed twice. In some data structures (e.g., lock-free stacks), this can cause corruption. Java's `AtomicStampedReference` pairs each reference with an integer stamp (version counter). CAS requires both the reference and stamp to match, so the A→B→A sequence produces a different stamp and CAS correctly fails.

**[Mid] Q9: How does ConcurrentHashMap achieve thread safety without a single global lock?**
A: In Java 8+, CHM uses an array of bins. Reads are unsynchronized and rely on `volatile` array references. Writes use CAS for inserting into an empty bin and `synchronized` on the first node of a non-empty bin — so only threads writing to the same bin contend. This gives effective parallelism equal to the number of bins (default 16). Resize is also distributed: a thread resizing the table sets a `sizeCtl` marker and other writers help transfer existing bins to the new table cooperatively.

**[Mid] Q10: What is a `CountDownLatch` and when would you use it instead of `join()`?**
A: `CountDownLatch(n)` lets one or more threads wait until a set of n operations completes. Any thread calls `countDown()` when it finishes a phase; waiting threads block on `await()` until the count reaches zero. Unlike `join()`, the latch decouples waiting from threads — the countdown can come from a single thread calling it n times, from n tasks submitted to a pool, or from a mix. Use it for "start a set of tasks and wait for all to complete a phase" scenarios. `CyclicBarrier` is the analogous tool for repeated rendezvous points.

**[Senior] Q11: Describe the four Coffman conditions for deadlock and how you would break each one in a real system.**
A: (1) Mutual exclusion — some resources must be exclusive (can't always eliminate). Alternative: use lock-free data structures where possible. (2) Hold and wait — eliminate by acquiring all needed locks atomically at once (often impractical) or by releasing all held locks before waiting. (3) No preemption — eliminated by `tryLock(timeout)`: if a thread can't acquire within the timeout, it releases what it holds and retries. (4) Circular wait — eliminated by imposing a total ordering on lock acquisition (always lock Account with lower ID first). In practice, combining consistent lock ordering with `tryLock` timeouts and preferring `java.util.concurrent` constructs over bare `synchronized` is the standard approach.

**[Senior] Q12: Explain the Java Memory Model's treatment of final fields and safe publication.**
A: The JMM gives a special guarantee for `final` fields: after an object's constructor completes, the final fields' values are guaranteed to be visible to any thread that obtains a reference to the object — even without synchronisation — provided the reference itself doesn't escape the constructor (e.g., no `this` escape). For non-final fields, safe publication requires one of: storing the reference in a `volatile` or `static` field initialised at class-load time, storing it in a field that is written in a `synchronized` block and later read in a `synchronized` block on the same monitor, or using `AtomicReference`. Immutable objects (all fields final) are always safely published.

**[Senior] Q13: What are the trade-offs of `ForkJoinPool` vs a fixed thread pool for CPU-bound divide-and-conquer tasks?**
A: `ForkJoinPool` implements **work-stealing**: each worker thread has a deque of tasks; idle threads steal from the tail of busy threads' deques. This keeps all cores busy when tasks have uneven sizes, which is common in recursive divide-and-conquer (e.g., parallel merge sort, `RecursiveTask`). A fixed thread pool uses a single shared queue — if some tasks produce many small subtasks, threads can block waiting for the queue, wasting CPU. The trade-off: ForkJoinPool has higher per-task overhead for trivial tasks; a fixed pool is simpler and lower-overhead for uniformly-sized tasks. `Stream.parallel()` and `CompletableFuture.supplyAsync()` default to `ForkJoinPool.commonPool()`.

**[Senior] Q14: How do virtual threads interact with synchronized blocks, and what is "pinning"?**
A: When a virtual thread blocks on I/O or calls `LockSupport.park()`, the JVM unmounts it from its carrier thread, freeing the carrier for other virtual threads. But when a virtual thread enters a `synchronized` block and then blocks inside it (e.g., makes a blocking JDBC call), the JVM currently cannot unmount it — the carrier is **pinned** and unavailable until the virtual thread exits the synchronized block. This degrades throughput to platform-thread levels. Mitigation: replace `synchronized` with `ReentrantLock` around blocking I/O calls (ReentrantLock uses `park()` and does not pin). JDK developers are working to eliminate pinning in a future release. You can detect pinning with `-Djdk.tracePinnedThreads=full`.

**[Senior] Q15: Design a thread-safe lazy singleton without using synchronized on the getInstance method.**
A: Use the **Initialization-on-demand holder** (Bill Pugh) idiom or an enum. The holder idiom: a private static inner class holds the instance; the class is not loaded until `getInstance()` is first called, at which point the JVM initialises it — class initialisation is guaranteed by the JVM spec to be thread-safe without explicit synchronisation. The `volatile` double-checked locking pattern is also correct in Java 5+ but more fragile (easy to get wrong). The enum singleton is the most robust: serialization, reflection attacks, and class loading are all handled by the JVM. (See Code section for both.)

**[Senior] Q16: What is the difference between `CompletableFuture.thenApply` and `thenCompose`?**
A: `thenApply(fn)` is like `map`: fn takes the result and returns a plain value, producing a `CompletableFuture<B>` wrapping that value. `thenCompose(fn)` is like `flatMap`: fn takes the result and returns a `CompletableFuture<B>`, and the outer future completes when the inner future completes — you avoid a `CompletableFuture<CompletableFuture<B>>`. Use `thenCompose` when the next step is itself an async operation (e.g., another `CompletableFuture` returned from a service call); use `thenApply` when the transformation is synchronous.

**[Senior] Q17: Explain `Semaphore` and give a production use case.**
A: `Semaphore(n)` maintains n permits. `acquire()` blocks until a permit is available and decrements the count; `release()` increments it. It controls how many threads can access a resource concurrently. Production use: throttling outbound HTTP calls to an external API (rate-limit: max 10 concurrent requests). Unlike a fixed thread pool (which queues tasks), a semaphore lets the calling thread do other work while waiting, giving finer control. Also used to implement bounded blocking collections and connection pools.

**[Senior] Q18: What does `StampedLock` offer over `ReadWriteLock`?**
A: `StampedLock` adds **optimistic reads**: `tryOptimisticRead()` returns a stamp without acquiring any lock; the thread reads the data, then calls `validate(stamp)`. If no write occurred, validation succeeds and no lock was ever taken — zero contention. If validation fails (a write happened), the thread falls back to a full read lock. This makes read-heavy workloads significantly faster under low-write contention. Trade-offs: `StampedLock` is not reentrant (unlike `ReentrantReadWriteLock`), doesn't support `Condition`, and its API is more complex and easier to misuse.

---

## 4. GOTCHAS & TRAPS

**Trap: "volatile makes operations atomic."**
Wrong. `volatile long counter; counter++` is three bytecodes. Two threads can both read stale values. Right answer: `volatile` gives visibility for individual reads/writes of the variable itself; use `AtomicLong` for read-modify-write atomicity.

**Trap: "synchronized(this) and synchronized(SomeClass.class) are equivalent."**
No. `synchronized(this)` locks on the instance — different instances don't block each other. `synchronized(SomeClass.class)` locks on the class object — all instances and static methods block together. A class could have both, on different monitors, protecting different state.

**Trap: "I used a ConcurrentHashMap so my code is thread-safe."**
CHM operations are individually atomic, but sequences of operations are not. `if (!map.containsKey(k)) map.put(k, v)` is a check-then-act — another thread can insert between the two calls. Use `map.computeIfAbsent(k, fn)` instead, which is atomic.

**Trap: "Double-checked locking without volatile."**
Pre-Java 5, the classic DCL was broken — the JMM allowed the assignment `instance = new Singleton()` to be partially visible (reference non-null before constructor completed). Post-Java 5 with `volatile` on the field, DCL is correct. But the Initialization-on-demand holder is simpler and preferred.

**Trap: "I can interrupt a thread by calling thread.stop()."**
`Thread.stop()` is deprecated and unsafe — it releases all monitors on the thread, which can leave guarded objects in an inconsistent state. The correct pattern is to set a `volatile boolean` flag the thread checks, or call `thread.interrupt()` and have the thread check `Thread.interrupted()` or handle `InterruptedException`.

**Trap: "Virtual threads are faster because they're lighter."**
Virtual threads are lighter (lower memory, no OS scheduling overhead), which enables higher **throughput** for I/O-bound workloads — but each individual task doesn't run faster. CPU-bound tasks see no speedup and incur slight overhead. Framing virtual threads as "faster" signals a misunderstanding.

**Trap: Ignoring `InterruptedException`.**
Catching `InterruptedException` and doing nothing (`catch (InterruptedException e) {}`) clears the interrupt flag and hides the signal. The right moves: (a) rethrow it, or (b) re-set the flag with `Thread.currentThread().interrupt()` before returning, so callers can check it.

---

## 5. COMPARISON TABLES

### Concurrency Constructs

| Construct | Visibility | Atomicity | Blocking | Reentrant | Notes |
|---|---|---|---|---|---|
| `volatile` | Yes | Single R/W only | No | N/A | No compound ops |
| `synchronized` | Yes | Yes | Yes (OS block) | Yes | Simplest; JIT can elide |
| `ReentrantLock` | Yes | Yes | Yes | Yes | tryLock, conditions |
| `AtomicInteger` | Yes | CAS-based | No (spin) | N/A | Fast under low contention |
| `StampedLock` | Yes | Yes | Optional | No | Optimistic reads |

### Thread Pool Types

| Pool | Thread Count | Queue | Best For |
|---|---|---|---|
| `newFixedThreadPool(n)` | Fixed n | Unbounded `LinkedBlockingQueue` | Known concurrency ceiling |
| `newCachedThreadPool()` | 0 to Integer.MAX_VALUE | `SynchronousQueue` | Many short-lived tasks |
| `newSingleThreadExecutor()` | 1 | Unbounded | Ordered serial processing |
| `newVirtualThreadPerTaskExecutor()` | Unbounded VT | None | I/O-bound, high-concurrency |
| `ForkJoinPool` | CPU count | Work-stealing deques | CPU-bound divide-and-conquer |

### CompletableFuture Methods

| Method | Input → Output | Async? | Use When |
|---|---|---|---|
| `thenApply(fn)` | T → U | Optional (`thenApplyAsync`) | Synchronous transform |
| `thenCompose(fn)` | T → CF\<U\> | Optional | Chaining async stages |
| `thenCombine(cf, fn)` | (T, U) → V | Optional | Two independent futures |
| `exceptionally(fn)` | Throwable → T | No | Recover from exception |
| `handle(fn)` | (T, Throwable) → U | Optional | Always-run handler |
| `allOf(cfs...)` | — → CF\<Void\> | — | Wait for all |
| `anyOf(cfs...)` | — → CF\<Object\> | — | First to complete |

---

## 6. CODE / SNIPPETS

### Deadlock Example and Fix

```java
// DEADLOCK: Two threads lock accounts in opposite order
public class DeadlockExample {
    record Account(int id, double balance) {}

    static final Object lockA = new Object();
    static final Object lockB = new Object();

    // Thread 1: locks A then B
    static void transfer1() {
        synchronized (lockA) {
            System.out.println("T1 holds A, waiting for B");
            synchronized (lockB) {
                System.out.println("T1 transferred");
            }
        }
    }

    // Thread 2: locks B then A — circular wait!
    static void transfer2() {
        synchronized (lockB) {
            System.out.println("T2 holds B, waiting for A");
            synchronized (lockA) {
                System.out.println("T2 transferred");
            }
        }
    }
    // EXPECTED OUTPUT: program hangs indefinitely (deadlock)
}

// FIX: Consistent lock ordering using account ID
public class DeadlockFixed {
    record Account(int id, double balance) {}

    void transfer(Account from, Account to, double amount) {
        Account first  = from.id() < to.id() ? from : to;
        Account second = from.id() < to.id() ? to   : from;
        synchronized (first) {
            synchronized (second) {
                // safe — always acquired in ID order
                System.out.printf("Transferred %.2f from %d to %d%n",
                    amount, from.id(), to.id());
            }
        }
    }
    // EXPECTED OUTPUT: Transferred 100.00 from 1 to 2
}
```

### Thread-Safe Singleton — Holder Idiom vs Enum

```java
// Initialization-on-demand holder (Bill Pugh)
public class HolderSingleton {
    private HolderSingleton() {}

    private static final class Holder {
        static final HolderSingleton INSTANCE = new HolderSingleton();
        // Class Holder is loaded only when getInstance() is first called.
        // JVM class-init is inherently thread-safe — no synchronized needed.
    }

    public static HolderSingleton getInstance() {
        return Holder.INSTANCE;
    }
}

// Enum singleton — safest against reflection and serialization attacks
public enum EnumSingleton {
    INSTANCE;
    public void doWork() { System.out.println("working"); }
}

// Usage:
EnumSingleton.INSTANCE.doWork();
// EXPECTED OUTPUT: working
```

### CompletableFuture Pipeline

```java
import java.util.concurrent.*;

public class CfPipeline {
    public static void main(String[] args) throws Exception {
        ExecutorService io = Executors.newVirtualThreadPerTaskExecutor();

        CompletableFuture<String> pipeline = CompletableFuture
            .supplyAsync(() -> {
                // simulate DB call
                return "user:42";
            }, io)
            .thenApply(id -> id.toUpperCase())                   // sync transform
            .thenCompose(id -> CompletableFuture.supplyAsync(    // async next stage
                () -> "Profile[" + id + "]", io))
            .exceptionally(ex -> "fallback-profile");            // recover

        System.out.println(pipeline.join());
        io.shutdown();
    }
    // EXPECTED OUTPUT: Profile[USER:42]
}
```

### AtomicInteger vs volatile Counter Race

```java
import java.util.concurrent.atomic.AtomicInteger;

public class CounterRace {
    static volatile int broken = 0;
    static final AtomicInteger safe = new AtomicInteger(0);

    public static void main(String[] args) throws InterruptedException {
        Thread[] threads = new Thread[1000];
        for (int i = 0; i < 1000; i++) {
            threads[i] = Thread.ofVirtual().start(() -> {
                broken++; // RACE: not atomic
                safe.incrementAndGet(); // atomic CAS
            });
        }
        for (Thread t : threads) t.join();
        System.out.println("broken (volatile): " + broken); // < 1000 often
        System.out.println("safe (atomic):     " + safe.get());
    }
    // EXPECTED OUTPUT:
    // broken (volatile): 987   (varies — almost always less than 1000)
    // safe (atomic):     1000
}
```

### Virtual Thread — High-Concurrency I/O Simulation

```java
import java.util.concurrent.*;

public class VirtualThreadDemo {
    public static void main(String[] args) throws Exception {
        long start = System.currentTimeMillis();
        try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
            var futures = new java.util.ArrayList<Future<?>>();
            for (int i = 0; i < 10_000; i++) {
                int taskId = i;
                futures.add(exec.submit(() -> {
                    Thread.sleep(100); // simulates I/O wait
                    return taskId;
                }));
            }
            for (var f : futures) f.get();
        }
        System.out.println("10,000 tasks in " + (System.currentTimeMillis() - start) + " ms");
    }
    // EXPECTED OUTPUT: 10,000 tasks in ~110 ms
    // (with a fixed pool of 100, same code takes ~10,100 ms)
}
```

---

## 7. RED FLAGS

**Red flag: "I use synchronized on every method to be safe."**
Signals cargo-cult thinking. Over-synchronisation serialises all work, kills throughput, and can cause deadlock. Stronger answer: "I identify the minimum shared mutable state, protect only that, use concurrent collections to eliminate most synchronisation needs, and measure contention before adding locks."

**Red flag: "volatile and synchronized do the same thing."**
Fundamental misunderstanding of the JMM. Signals the candidate hasn't needed to reason about concurrent visibility. Stronger: articulate the visibility-only vs visibility+atomicity distinction and give the `volatile counter++` bug as proof.

**Red flag: "I haven't used virtual threads — they're not production ready."**
Virtual threads were GA in Java 21 (September 2023). Saying this in 2025 signals outdated knowledge. Stronger: "Virtual threads are GA in Java 21. I'd use them for I/O-bound workloads and avoid them for CPU-bound tasks or synchronized blocks wrapping blocking I/O due to carrier pinning."

**Red flag: "I use a new thread for every task."**
No awareness of thread lifecycle cost or pool benefits. Stronger: "Thread creation is expensive — I use ExecutorService with an appropriately sized pool, or virtual threads for high-concurrency I/O."

**Red flag: Swallowing InterruptedException silently.**
```java
// WRONG:
try { Thread.sleep(1000); } catch (InterruptedException e) { /* ignore */ }

// RIGHT:
try { Thread.sleep(1000); } catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // restore flag
    // handle or rethrow
}
```

**Red flag: "ConcurrentHashMap is fully thread-safe so I don't need to worry about atomicity."**
Individual operations are thread-safe; multi-operation sequences are not. Use `compute`, `merge`, `computeIfAbsent` for atomic compound operations.

---

## 8. CHEAT SHEET

```
THREAD BASICS
  Thread states: NEW → RUNNABLE → (BLOCKED|WAITING|TIMED_WAITING) → TERMINATED
  Platform thread stack: ~1 MB  |  Virtual thread initial stack: ~1 KB
  Thread.sleep() — releases CPU, keeps locks  |  Object.wait() — releases lock

JMM QUICK RULES
  volatile write HB volatile read (same var)
  unlock HB next lock (same monitor)
  Thread.start() HB all actions in child thread
  All actions in child thread HB Thread.join() returns
  final fields: safely visible after constructor (no escape)

volatile   = visibility only, single R/W atomic
synchronized = visibility + atomicity, reentrant, OS-block on contention
AtomicXxx  = CAS-based, no OS lock, spins on contention, fast at low load
LongAdder  = sharded AtomicLong, best for high-concurrency pure increment

DEADLOCK: 4 CONDITIONS
  mutual exclusion | hold-and-wait | no preemption | circular wait
  PREVENT: lock ordering + tryLock(timeout) + prefer j.u.c.

POOL SIZING
  CPU-bound : N_cores + 1
  I/O-bound : N_cores × (1 + W/C)  — or just use virtual threads

KEY CLASSES
  ExecutorService, ForkJoinPool, CompletableFuture
  ReentrantLock, ReentrantReadWriteLock, StampedLock
  CountDownLatch (one-time), CyclicBarrier (repeatable), Semaphore
  ConcurrentHashMap, CopyOnWriteArrayList, LinkedBlockingQueue
  AtomicInteger, AtomicReference, AtomicStampedReference, LongAdder

COMPLETABLEFUTURE
  thenApply   = map (sync transform)
  thenCompose = flatMap (async chain)
  thenCombine = zip two independent futures
  allOf / anyOf — wait for set

VIRTUAL THREADS (Java 21)
  GA in JDK 21  |  Carrier pool = platform threads (default N_cores)
  Pinning: caused by synchronized block + blocking I/O → use ReentrantLock
  Anti-pattern: pooling virtual threads
  Detect pinning: -Djdk.tracePinnedThreads=full

ConcurrentHashMap
  Lock granularity: per-bin (not global)
  Empty bin insert: CAS (no lock)
  Non-empty bin insert: synchronized on first node
  Bin → TreeBin at 8 elements (O(log n))
```

---

## 9. RAPID-FIRE

1. Q: What two properties does `synchronized` guarantee?
   A: Visibility and atomicity (mutual exclusion).

2. Q: Can two threads deadlock on a single lock?
   A: No — a single lock cannot create circular wait; deadlock requires at least two locks.

3. Q: What is the default garbage collector in Java 21?
   A: G1GC (Garbage-First).

4. Q: What happens if you call `Future.get()` and the task threw an exception?
   A: `get()` throws `ExecutionException`; call `.getCause()` to retrieve the original exception.

5. Q: What is the initial capacity and load factor of `ConcurrentHashMap`?
   A: Initial capacity 16, load factor 0.75 (same as `HashMap`).

6. Q: Does `volatile` prevent instruction reordering?
   A: Yes — a `volatile` read/write acts as a memory fence, preventing certain reorderings around it.

7. Q: What's wrong with `Executors.newCachedThreadPool()` under sustained load?
   A: Thread count is unbounded — can create thousands of threads, exhausting memory.

8. Q: Name one situation where `CopyOnWriteArrayList` is better than `Collections.synchronizedList`.
   A: Many reads, very few writes — COW avoids locking on reads entirely.

9. Q: What does `Thread.join()` do?
   A: Blocks the calling thread until the target thread terminates.

10. Q: What is work-stealing in `ForkJoinPool`?
    A: Idle threads steal tasks from the tail of busy threads' deques, keeping all cores active.

11. Q: Can a `ReentrantLock` be acquired by a thread that already holds it?
    A: Yes — it is reentrant; the hold count increments. Must `unlock()` as many times as `lock()`.

12. Q: What is the difference between `shutdown()` and `shutdownNow()` on an `ExecutorService`?
    A: `shutdown()` stops accepting new tasks, waits for running tasks to complete. `shutdownNow()` attempts to interrupt running tasks and returns the list of unstarted tasks.

13. Q: Why should you avoid `ThreadLocal` with virtual threads in pooling scenarios?
    A: Virtual threads are created per-task; using `ThreadLocal` for expensive resources (like DB connections) creates a new resource per virtual thread, defeating connection pooling.

14. Q: What is `Phaser` and how does it differ from `CyclicBarrier`?
    A: Both are multi-party barriers. `Phaser` is more flexible: parties can register/deregister dynamically, it supports multiple phases, and it can be hierarchical. `CyclicBarrier` has a fixed party count.

15. Q: What does "pinning" mean in the context of virtual threads?
    A: A virtual thread is pinned when it blocks inside a `synchronized` block or native method — the carrier thread cannot be reused while the virtual thread is blocked.
