# Module 01 — Java Fundamentals

---

## 1. CORE REFRESHER

### JDK / JRE / JVM

- **JVM** (Java Virtual Machine) — a runtime process that executes bytecode. Platform-specific (one per OS/arch). Handles memory management, JIT compilation, garbage collection.
- **JRE** (Java Runtime Environment) — JVM + the standard class library (`rt.jar` / modular JARs in Java 9+). Enough to *run* a Java application.
- **JDK** (Java Development Kit) — JRE + compiler (`javac`), archiver (`jar`), debugger (`jdb`), `javadoc`, and profiling tools. Required to *develop* Java applications.
- Since Java 11, standalone JRE distributions were dropped; `jlink` lets you bundle a minimal custom runtime.

### Compilation and Bytecode

1. `javac` compiles `.java` source → `.class` files containing **bytecode** (platform-neutral instruction set for the JVM).
2. At runtime the JVM interprets bytecode OR compiles hot methods to native code via the **JIT compiler** (C1 = client/fast startup, C2 = server/optimised throughput; Java 21 uses tiered compilation by default).
3. **Class loading** is lazy and happens in three phases:
   - **Loading** — `ClassLoader` reads the `.class` binary and creates a `Class` object in the method area (Metaspace since Java 8).
   - **Linking** — *Verification* (bytecode safety), *Preparation* (allocate static fields with defaults), *Resolution* (resolve symbolic references).
   - **Initialization** — runs static initialisers and `<clinit>` blocks in top-down order.
4. Delegation model: `BootstrapClassLoader` → `PlatformClassLoader` → `AppClassLoader`. A loader asks its parent first; loads the class itself only if the parent cannot. This prevents user code from shadowing `java.lang.String`.

### Primitives vs Wrappers and Autoboxing

- Eight primitives: `byte` (8 bit), `short` (16), `int` (32), `long` (64), `float` (32 IEEE-754), `double` (64 IEEE-754), `char` (16, unsigned), `boolean` (JVM-size-unspecified, typically 1 byte).
- Each has a wrapper: `Integer`, `Long`, `Double`, etc. Wrappers are objects on the heap; they add `null`-ability and fit collections.
- **Autoboxing** — compiler inserts `Integer.valueOf(i)` calls silently. `Integer.valueOf(int)` caches values **-128 to 127** (the *Integer cache*). Values outside that range allocate a new object every call.
- **Critical autoboxing pitfalls**:
  - Comparing with `==` outside the cache range gives `false` even for equal values.
  - Unboxing a `null` wrapper throws `NullPointerException` — very common in production bugs.
  - Autoboxing inside tight loops creates massive garbage: use `int[]` or `IntStream` instead.
  - `Long sum = 0L; for (long i = 0; i < N; i++) sum += i;` — the `+=` unboxes then re-boxes on every iteration.

### Pass-by-Value — The Classic Trap

**Java is always pass-by-value.** Period. There is no pass-by-reference.

- For a **primitive**, the value itself is copied. Changes inside the method do not affect the caller's variable.
- For an **object**, the *reference* (memory address / pointer) is copied. Both the caller and callee hold separate copies of the reference pointing to the *same heap object*. Mutating the object through the callee's reference is visible to the caller — but reassigning the callee's reference variable does nothing to the caller's.

```java
void swap(StringBuilder a, StringBuilder b) {
    StringBuilder tmp = a;
    a = b;          // Only reassigns the local copy — caller unchanged
    b = tmp;
}

void append(StringBuilder sb) {
    sb.append("!"); // Mutates the heap object — caller DOES see this
}
// Expected output: swap() has NO effect on caller; append() DOES mutate caller's object
```

### String Immutability and the String Pool

- `String` is `final` and its internal `byte[]` (`char[]` before Java 9) is private with no mutation methods. Immutability enables safe sharing, hash caching, and thread safety.
- **String pool** (inside heap, in the *string constant pool* area) — literals like `"hello"` are interned automatically. Two literals with the same content refer to the *same* object.
- `new String("hello")` always allocates a **new heap object**, bypassing the pool.
- `String.intern()` manually puts a string into the pool (or returns the existing pool entry). Rarely needed in application code; primarily a memory-tuning trick.
- Since Java 9: **Compact Strings** — if all characters fit in Latin-1, the backing array uses 1 byte/char instead of 2. Saves ~40% memory for typical ASCII-heavy workloads.

```java
String a = "hello";
String b = "hello";
String c = new String("hello");
String d = c.intern();

System.out.println(a == b);       // true  — same pool entry
System.out.println(a == c);       // false — c is a new heap object
System.out.println(a == d);       // true  — d is the interned pool entry
System.out.println(a.equals(c));  // true  — content comparison
```

### String vs StringBuilder vs StringBuffer

| | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| Mutability | Immutable | Mutable | Mutable |
| Thread-safe | Yes (immutable) | No | Yes (synchronized) |
| Performance | Slow for concat loops | Fast | ~25–30% slower than SB |
| Since | Java 1.0 | Java 5 | Java 1.0 |

- `"a" + "b" + "c"` — the compiler folds compile-time constants. A loop with `+` creates a new `StringBuilder` per iteration in older bytecode; Java 9+ uses `invokedynamic` / `StringConcatFactory`, still allocates per iteration.
- In real single-threaded code, always prefer `StringBuilder`. `StringBuffer` is effectively legacy.

### == vs equals()

- `==` compares **identity** (same memory address for objects, same bit pattern for primitives).
- `equals()` compares **logical equality** as defined by the class. `Object.equals()` defaults to `==`.
- **Contract for `equals()`**: reflexive, symmetric, transitive, consistent, and `x.equals(null)` must return `false`.
- Always override `hashCode()` when you override `equals()`. Objects that are `equals` must have the same `hashCode`. Failure breaks `HashMap`, `HashSet`, `LinkedHashSet`, and all hash-based structures.

### Stack vs Heap — Where Variables Live

- **Stack** — per-thread, LIFO, holds *stack frames*. Each frame contains: local variables (primitives stored by value, object references stored as addresses), operand stack, return address, and reference to the constant pool. Fast allocation (pointer bump); automatically freed when the method returns. Default thread stack size: 512 KB–1 MB (JVM-specific).
- **Heap** — shared across all threads, holds all object instances and arrays. Managed by GC. Divided into Young Generation (Eden + two Survivor spaces) and Old Generation (Tenured). Java 21 default GC: **ZGC** (since Java 15 production-ready; G1 remains common default on many distributions).
- **Metaspace** (Java 8+, replaced PermGen) — native memory, stores class metadata. Not bounded by heap size; set with `-XX:MaxMetaspaceSize`.
- A **local variable of reference type** lives on the stack; the *object it points to* lives on the heap.
- **Escape analysis** allows the JIT to allocate short-lived objects on the stack (scalar replacement) — no heap allocation, no GC pressure. Java 21 virtual threads rely heavily on this.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**JDK vs JRE vs JVM**
"The JVM is the engine that runs bytecode; the JRE packages the JVM with the standard library so you can run Java programs; the JDK adds the compiler and dev tools on top so you can also build them. Since Java 11, the JRE is no longer shipped separately — you either use the full JDK or build a custom runtime with jlink."

**Java is always pass-by-value**
"Java copies the value of the variable every time. For primitives that's the number itself; for objects that's the reference — the address. So inside a method you can mutate the object the reference points to, and the caller will see it, but if you reassign the reference itself, the caller's variable is untouched."

**String immutability and the pool**
"String objects can never change after creation — there are no setters and the backing array is private. The JVM keeps a pool of string literals so identical literals share one object. You only get a new heap String when you explicitly call `new String(...)`, and you can bring it back into the pool with `intern()`."

**== vs equals()**
"Double-equals checks identity — are these two references pointing to the same object in memory? `equals()` checks logical equality as the class defines it. For anything that isn't a primitive, you almost always want `equals()`. The trap is forgetting to override `hashCode()` whenever you override `equals()`, which silently breaks all hash-based collections."

**Stack vs Heap**
"Each thread gets its own stack of frames; when a method is called a new frame is pushed, when it returns the frame is popped and all locals vanish. Every object you create with `new` lives on the shared heap and stays until GC collects it. A reference variable itself is a stack local — a small number holding a heap address."

---

## 3. INTERVIEW Q&A

**[Junior] Q1. What is the difference between the JDK, JRE, and JVM?**
A: JVM = bytecode execution engine. JRE = JVM + standard class library (enough to run apps). JDK = JRE + compiler + dev tools (needed to build apps). Since Java 11 Oracle stopped shipping a standalone JRE; `jlink` creates custom runtimes.

**[Junior] Q2. What are the eight primitive types in Java and their sizes?**
A: `byte` 8-bit, `short` 16-bit, `int` 32-bit, `long` 64-bit, `float` 32-bit IEEE-754, `double` 64-bit IEEE-754, `char` 16-bit unsigned, `boolean` (JVM-defined, logical 1-bit). Wrappers exist for each; they live on the heap and support `null`.

**[Junior] Q3. What does "Java is pass-by-value" mean for objects?**
A: When you pass an object, Java copies the *reference* (address), not the object itself. The callee can mutate the object's state through that copy — the caller sees those mutations. But reassigning the callee's local reference variable does nothing to the caller's variable; you're only changing a local copy of the address.

**[Junior] Q4. Why is String immutable and what is the String pool?**
A: `String` is immutable for safety (can be shared across threads without synchronisation), security (class names, file paths can't be changed after loading), and hash caching (`hashCode` is computed once). The pool de-duplicates string literals; two literals with the same characters resolve to the same `String` instance. `new String("x")` bypasses the pool; `.intern()` re-enters it.

**[Junior] Q5. When should you use StringBuilder instead of string concatenation?**
A: Whenever you're building a string in a loop or appending more than a handful of fragments. Each `+` with a String creates an intermediate object; `StringBuilder.append()` uses a resizable char array and avoids intermediate allocations. For a simple two-string concat the compiler may optimise it anyway, but in a loop always use `StringBuilder` explicitly.

**[Mid] Q6. Explain the Integer cache and an autoboxing pitfall it creates.**
A: `Integer.valueOf(int)` caches `Integer` objects for values -128 to 127 (configurable up to 127 via `XX:AutoBoxCacheMax`). Within that range, boxing the same value twice returns the *same* object, so `==` returns `true`. Outside that range, each call returns a new object, so `Integer a = 200; Integer b = 200; a == b` is `false`. The trap: comparing autoboxed values with `==` instead of `.equals()` works accidentally inside the cache range but silently breaks outside it.

**[Mid] Q7. What contract must you honour when overriding equals()?**
A: Reflexive (`x.equals(x)` is true), Symmetric (`x.equals(y)` ↔ `y.equals(x)`), Transitive (if x=y and y=z then x=z), Consistent (repeated calls return the same result if no state changes), and `x.equals(null)` returns `false`. You must also override `hashCode()`: equal objects must have equal hash codes. Breaking the hashCode contract silently corrupts `HashMap` and `HashSet` behaviour.

**[Mid] Q8. What is the difference between stack memory and heap memory?**
A: Stack is per-thread, holds method frames (locals, operand stack, return address), is LIFO, and is freed automatically on method return — no GC involvement. Heap is shared across all threads, holds all object instances and arrays, and is managed by GC. Local reference variables live on the stack; the objects they point to live on the heap.

**[Mid] Q9. Describe the class loading process and delegation model.**
A: Three phases: Loading (reads `.class`, creates `Class` object in Metaspace), Linking (Verify bytecode safety → Prepare static fields with defaults → Resolve symbolic references), Initialization (runs static blocks and `<clinit>`). Delegation: `AppClassLoader` asks `PlatformClassLoader`, which asks `BootstrapClassLoader`; if a parent can load, it does. This prevents user-defined classes from shadowing core Java classes.

**[Mid] Q10. What changed between PermGen and Metaspace?**
A: PermGen (before Java 8) was a fixed-size region inside the JVM heap holding class metadata; running out caused `OutOfMemoryError: PermGen space`. Metaspace (Java 8+) stores class metadata in **native memory**, outside the heap. It auto-grows by default (limit with `-XX:MaxMetaspaceSize`). Fewer `OutOfMemoryError`s from class metadata, but unchecked growth is possible with heavy class-loading frameworks.

**[Senior] Q11. How does the JIT compiler decide what to compile and at what level?**
A: Java 21 uses tiered compilation (C1 + C2). Level 0: interpreter. Level 1–3: C1 (client compiler) — progressively more profiling, fast code. Level 4: C2 (server compiler) — aggressive optimisations (inlining, loop unrolling, escape analysis, dead code elimination). A method enters C1 after ~200 invocations and C2 after ~10,000 (thresholds are JVM-heuristic). Methods too large or deoptimised fall back. GraalVM's compiler can replace C2 with higher-quality AOT or JIT compilation.

**[Senior] Q12. What is escape analysis and how does it affect object allocation?**
A: Escape analysis (JIT-level) determines whether an object's reference can escape the creating method (stored in a field, returned, passed to another thread). If it cannot escape, the JIT can:
- **Stack allocate** it (no heap pressure, no GC).
- **Scalar replace** it (decompose the object into individual fields, held in registers/stack slots — object never materialised at all).
This is why small DTO/record objects in tight loops can have near-zero GC overhead if escape analysis fires. Java 21 virtual threads exploit this for carrier-thread-stack compression.

**[Senior] Q13. Why can unboxing a null wrapper throw NullPointerException and how do you defend against it?**
A: When the compiler unboxes a `Integer` to `int` it inserts `.intValue()`. If the `Integer` is `null`, the call throws `NullPointerException`. Defences: (a) use primitive types whenever possible; (b) always null-check before unboxing; (c) use `Objects.requireNonNullElse(val, 0)` or Optional; (d) when storing in collections, validate that you never insert `null` unless the API contract allows it. In Spring Data JPA projections returning `Integer` for aggregate columns, this is a frequent runtime surprise.

**[Senior] Q14. Describe Compact Strings (Java 9) and when they do not help.**
A: Java 9 stores strings as `byte[]` with an encoding flag (LATIN1 or UTF16). If all code points fit in Latin-1 (U+0000–U+00FF) each character uses 1 byte instead of 2, halving memory for ASCII-heavy applications. Compact Strings do NOT help when the string contains any code point above U+00FF (e.g. Chinese, emoji, mathematical symbols) — the full UTF-16 path is used for the entire string.

**[Senior] Q15. What happens to `String.intern()` under high concurrency?**
A: The string pool is a hash table in native memory protected by a lock. Under high concurrent `intern()` calls the lock becomes a bottleneck. Java 7+ moved the pool to the heap (GC-able), reducing `OutOfMemoryError` risk, but the lock contention remains. Prefer explicit deduplication patterns (a `ConcurrentHashMap<String,String>` interner) or rely on G1's **String Deduplication** (`-XX:+UseStringDeduplication`) which works asynchronously without locking the pool.

---

## 4. GOTCHAS & TRAPS

**Trap: "Java passes objects by reference."**
Wrong. Java passes a *copy of the reference* by value. Test interviewees by showing a swap method that reassigns local parameters — ask if the caller's variables change. The correct answer: no, because only the local copies of the references are swapped.

**Trap: `Integer a = 1000; Integer b = 1000; System.out.println(a == b);`**
Prints `false`. Both are outside the -128..127 cache; `==` compares references. Prints `true` if values are in range. Many candidates know the cache exists but pick the wrong boundary.

**Trap: What does `new String("hello")` do to the String pool?**
It creates a new object on the heap *and*, because the literal `"hello"` is used, it also ensures `"hello"` is in the pool — but the variable points to the *heap copy*, not the pool entry. Many candidates say "it adds to the pool" which is partially right but misses that the variable itself bypasses the pool.

**Trap: Unboxing in a ternary:**
```java
Integer x = null;
int result = (true) ? x : 0; // NPE — x is unboxed to int
```
The ternary's type is widened to `int` when one branch is `int`, forcing unboxing of `x`.

**Trap: String concatenation in a loop with `+=`.**
```java
String s = "";
for (int i = 0; i < 10_000; i++) s += i; // O(n²) — new String each iteration
```
Every `+=` allocates a new `String` of growing length. With `StringBuilder` it is O(n).

**Trap: "Where does a static variable live?"**
In Metaspace (class metadata area), not on the stack or heap. Its value (if it's a reference) points to a heap object, but the reference slot itself is in Metaspace with the class. Many candidates say "the heap" — partially correct for objects, wrong for the reference itself.

---

## 5. COMPARISON TABLES

### JDK vs JRE vs JVM

| Component | Contains | Use |
|---|---|---|
| JVM | Bytecode interpreter, JIT, GC, runtime | Execute bytecode |
| JRE | JVM + standard library | Run Java apps |
| JDK | JRE + javac, jar, jdb, javadoc, jlink | Develop & build Java apps |

### String vs StringBuilder vs StringBuffer

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutable | No | Yes | Yes |
| Thread-safe | Yes (immutable) | No | Yes (every method `synchronized`) |
| Performance | Slow for repeated concat | Fastest | ~20–30% slower than SB |
| Null append | N/A | Appends "null" literal | Same |
| Introduced | Java 1.0 | Java 5 | Java 1.0 |

### Stack vs Heap

| Attribute | Stack | Heap |
|---|---|---|
| Scope | Per-thread | Shared (all threads) |
| Stores | Frames, locals, refs | Objects, arrays |
| Lifetime | Frame pops on return | Until GC collects |
| Size | Small (512 KB–1 MB default) | Large (set by `-Xmx`) |
| Allocation speed | Instant (pointer bump) | Slower (GC managed) |
| Overflow | `StackOverflowError` | `OutOfMemoryError` |

### Primitives vs Wrappers

| Aspect | Primitive | Wrapper |
|---|---|---|
| Null-able | No | Yes |
| Stored in collections | No (need wrapper) | Yes |
| Memory | Value inline | Object overhead (~16 bytes) |
| Default value (field) | 0 / false | `null` |
| Autoboxing overhead | None | Cache hit or new object |
| Comparison | `==` is value | `==` is identity; use `.equals()` |

---

## 6. CODE SNIPPETS

### Pass-by-value with objects

```java
public class PassByValueDemo {
    static void reassign(StringBuilder ref) {
        ref = new StringBuilder("REPLACED"); // Only local ref changes
    }
    static void mutate(StringBuilder ref) {
        ref.append(" MUTATED"); // Same heap object
    }
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("original");
        reassign(sb);
        System.out.println(sb); // original
        mutate(sb);
        System.out.println(sb); // original MUTATED
    }
}
// Expected output:
// original
// original MUTATED
```

### Integer cache boundary

```java
Integer a = 127;  Integer b = 127;
Integer c = 128;  Integer d = 128;
System.out.println(a == b); // true  (cached)
System.out.println(c == d); // false (not cached)
System.out.println(c.equals(d)); // true (value equality)
```

### String pool behaviour

```java
String s1 = "java";
String s2 = "java";
String s3 = new String("java");
String s4 = s3.intern();

System.out.println(s1 == s2);       // true
System.out.println(s1 == s3);       // false
System.out.println(s1 == s4);       // true
System.out.println(s3 == s4);       // false
System.out.println(s1.equals(s3));  // true
```

### Autoboxing NPE in ternary

```java
Integer val = null;
// int r = true ? val : 0; // Uncomment → NullPointerException at runtime
// Correct defence:
int r = (val != null) ? val : 0;
System.out.println(r); // 0
```

### hashCode + equals contract violation

```java
record Point(int x, int y) {} // Java 16+ record: auto-generates equals/hashCode

// Broken manual class (WRONG — never do this):
class BrokenPoint {
    int x, y;
    BrokenPoint(int x, int y) { this.x = x; this.y = y; }
    @Override public boolean equals(Object o) {
        if (!(o instanceof BrokenPoint bp)) return false;
        return x == bp.x && y == bp.y;
    }
    // hashCode NOT overridden — uses Object.hashCode() (identity-based)
}

Set<BrokenPoint> set = new HashSet<>();
set.add(new BrokenPoint(1, 2));
System.out.println(set.contains(new BrokenPoint(1, 2))); // false! hashCode mismatch
```

---

## 7. RED FLAGS

**Red flag: "Java is pass-by-reference for objects."**
This is the single most common wrong answer on this topic. It shows a fundamental misunderstanding. The stronger answer explicitly says "a copy of the reference is passed by value" and demonstrates understanding of what this means: mutation visible, reassignment not.

**Red flag: "String is thread-safe because it's in the pool."**
String is thread-safe because it is *immutable* — its state cannot change. The pool is a detail, not the reason. Being in the pool or not doesn't affect thread safety.

**Red flag: Using `==` to compare String values in code or tests.**
```java
// Wrong:
if (username == "admin") { ... }
// Right:
if ("admin".equals(username)) { ... }  // also null-safe
```
Putting the literal first avoids NPE if `username` is null — a small but noteworthy production habit.

**Red flag: "Just use StringBuffer to be safe."**
StringBuffer's synchronisation overhead is pointless in single-threaded code (which is almost all string building). Shows cargo-cult thinking rather than understanding. Use `StringBuilder` unless you have a genuine shared-mutable-string scenario (which itself is rare).

**Red flag: Saying PermGen and Metaspace are the same thing.**
Demonstrates the candidate has not kept up with changes since Java 8. Metaspace is in native memory, not the heap; it auto-resizes; it does not have the same OOM failure mode.

**Red flag: Not knowing that `hashCode()` must be overridden with `equals()`.**
This breaks HashMap, HashSet, and every hash-based structure silently — a critical production bug category. Inability to articulate the contract is a definitive signal for mid/senior hires.

---

## 8. CHEAT SHEET

```
JVM  = bytecode engine
JRE  = JVM + stdlib  (run only)
JDK  = JRE + javac + tools  (develop)
Metaspace = native mem, class metadata, Java 8+ (replaced PermGen)

PRIMITIVES: byte(8) short(16) int(32) long(64) float(32) double(64) char(16) boolean(?)
WRAPPERS: cached range = -128 to 127 (Integer, Byte, Short, Long, Char 0-127)

PASS BY VALUE: always. object → copy of reference. primitive → copy of value.

STRING:
  immutable, final class
  pool = interned literals, share same object
  new String("x") → bypasses pool
  intern()        → returns pool entry
  Compact Strings (Java 9): Latin-1 → 1 byte/char

STRING BUILDER vs BUFFER:
  StringBuilder  = fast, NOT thread-safe  (prefer this)
  StringBuffer   = slow, thread-safe (synchronized)

== vs equals():
  ==       → identity (same object address)
  equals() → logical equality (class-defined)
  ALWAYS override hashCode() when overriding equals()
  equals contract: reflexive, symmetric, transitive, consistent, non-null

STACK: per-thread | frames+locals+refs | auto freed on return | StackOverflowError
HEAP:  shared     | objects+arrays     | GC managed          | OutOfMemoryError

JIT tiers: 0=interpret → 1-3=C1 (fast) → 4=C2 (optimised)
Escape analysis → stack alloc / scalar replace (no heap, no GC)
```

---

## 9. RAPID-FIRE

1. **Q: JVM, JRE, or JDK — which one runs bytecode?** A: JVM.
2. **Q: How many primitive types in Java?** A: 8.
3. **Q: Is Java pass-by-reference for objects?** A: No — always pass-by-value; for objects, the reference is copied.
4. **Q: What range does the Integer cache cover?** A: -128 to 127.
5. **Q: Does `new String("hello")` add to the String pool?** A: The literal "hello" is pooled, but the `new` object is NOT; the variable points to the heap copy.
6. **Q: `StringBuilder` vs `StringBuffer` — which is faster?** A: `StringBuilder` (no synchronisation).
7. **Q: What happens when you unbox a null Integer?** A: `NullPointerException`.
8. **Q: What replaces PermGen in Java 8+?** A: Metaspace (native memory).
9. **Q: Can you override `equals()` without overriding `hashCode()`?** A: You can, but you must not — it breaks all hash-based collections.
10. **Q: Where do local variables live?** A: On the thread's stack (inside the method's frame).
11. **Q: Where do objects created with `new` live?** A: On the heap.
12. **Q: What does `intern()` do?** A: Returns the canonical pool entry for the string, adding it if absent.
13. **Q: What error signals stack overflow (e.g., infinite recursion)?** A: `StackOverflowError`.
14. **Q: What is Compact Strings (Java 9)?** A: Uses 1 byte per character for Latin-1 strings instead of 2, halving memory for ASCII content.
15. **Q: Does `==` work correctly for String comparison?** A: Only by accident for pool entries; always use `.equals()` for content comparison.
