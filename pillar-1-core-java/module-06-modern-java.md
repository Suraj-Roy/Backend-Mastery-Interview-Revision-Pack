# Module 06 — Modern Java
**Pillar 1 · Core Java | Java 8 through Java 21**

---

## 1. CORE REFRESHER

### The "Why" Before the Syntax
Every Java release since 8 has moved the language toward **expressing intent, not mechanics**. The interview question is never just "what is a lambda" — it's "why did Java need it, what problem does it solve, and where does it fall short?" Frame every feature as a trade-off.

### Lambdas and Functional Interfaces
A lambda is an instance of a **functional interface** (any interface with exactly one abstract method, annotated `@FunctionalInterface` by convention). Java didn't add a new type; it extended the existing type system.

Key built-in functional interfaces in `java.util.function`:
- `Function<T,R>` — maps T to R (`apply`)
- `Predicate<T>` — boolean test (`test`)
- `Consumer<T>` — void side-effect (`accept`)
- `Supplier<T>` — produces T with no input (`get`)
- `BiFunction<T,U,R>`, `UnaryOperator<T>`, `BinaryOperator<T>` — variants

Why it matters: lambdas enabled the entire Streams API, `CompletableFuture` composition, and the cleaner collection methods (`forEach`, `removeIf`, `replaceAll`, `Map.compute`/`merge`). They don't introduce closures over mutable state — captured variables must be **effectively final** (the compiler enforces this).

A **method reference** is shorthand for a lambda that delegates to an existing method:
- `Class::staticMethod` — `Integer::parseInt`
- `instance::instanceMethod` — `System.out::println`
- `Class::instanceMethod` — `String::toLowerCase` (first arg becomes the receiver)
- `Class::new` — constructor reference

### Streams API — What Changed and Why It Matters
Before Java 8, transforming a collection required a `for` loop that mixed iteration mechanics with business logic. Streams separate the **what** from the **how**, and they make **lazy evaluation** and **parallel execution** a switch of one method call.

**Intermediate operations** (lazy — build a pipeline, no work done yet):
`filter`, `map`, `flatMap`, `distinct`, `sorted`, `peek`, `limit`, `skip`, `mapToInt`/`mapToLong`/`mapToDouble`

**Terminal operations** (eager — trigger the pipeline):
`collect`, `forEach`, `reduce`, `count`, `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`, `toList()` (Java 16+), `toArray`, `min`, `max`

**Lazy evaluation in practice:** `stream().filter(x -> expensiveTest(x)).findFirst()` only calls `expensiveTest` until one match is found — not on every element. This is fundamentally different from `List.removeIf`, which is eager.

**`flatMap` vs `map`:** `map` wraps each element in a new stream layer; `flatMap` merges those layers. Use `flatMap` when each element produces a variable-length sequence (e.g., splitting each sentence into words).

**Collectors:** `Collectors.groupingBy`, `partitioningBy`, `toMap`, `joining`, `counting`, `toUnmodifiableList`. `Collectors.teeing` (Java 12) applies two collectors simultaneously and merges results.

**When Streams hurt performance:**
- Small collections (< ~100 elements): object creation overhead dominates; a for-loop is faster
- Autoboxing: `stream().mapToInt(Integer::intValue).sum()` avoids boxing; `stream().reduce(0, Integer::sum)` boxes every element
- Stateful intermediate ops (`sorted`, `distinct`) on large streams consume memory
- `parallel()` has overhead from fork-join coordination — beneficial only for CPU-bound, large datasets with no shared mutable state. Never use `.parallel()` on ordered streams with side effects

### Optional — Correct Use vs Anti-patterns
`Optional<T>` is a container that may or may not hold a value. Its purpose: **eliminate null returns from APIs**, forcing callers to handle absence explicitly at the call site.

**Correct uses:**
- Return type of a method that may produce no result: `Optional<User> findById(Long id)`
- Chaining with `map`, `flatMap`, `filter`, `ifPresent`, `orElse`, `orElseGet`, `orElseThrow`

**Anti-patterns:**
- `Optional` as a field type — wastes memory, breaks serialisation
- `Optional` as a method parameter — caller can pass `Optional.empty()` instead of `null`, solving nothing; use overloading instead
- `if (opt.isPresent()) opt.get()` — verbose equivalent of a null check; use `opt.ifPresent(fn)` or `opt.map(fn).orElse(default)`
- `Optional.get()` without a guard — throws `NoSuchElementException`; defeats the purpose
- Wrapping exceptions: `Optional` is not an error-handling type; use exceptions for exceptional conditions

`Optional.ofNullable(val)` vs `Optional.of(val)` — `of` throws NPE if `val` is null; use `ofNullable` when the value might be null.

### Records (Java 16 GA)
Records are transparent carriers for immutable data. `record Point(int x, int y) {}` generates: canonical constructor, `x()`, `y()` accessors, `equals`, `hashCode`, `toString` — all derived from the components. You cannot add mutable instance fields; you can add static fields and methods, and you can add custom compact constructors for validation.

Why it matters for interviews: replaces Lombok `@Value` / `@Data` for DTOs, replaces boilerplate value objects. Key point — records are **shallowly immutable**: if a component is a mutable type (e.g., `List`), the record doesn't prevent mutation of that list.

### Sealed Classes (Java 17 GA)
`sealed interface Shape permits Circle, Rectangle, Triangle {}` restricts which classes can implement/extend the sealed type. All permitted subclasses must be in the same package (or module). Each permitted subclass must be `final`, `sealed`, or `non-sealed`.

Why it matters: enables **exhaustive pattern matching** — the compiler can verify you've handled every case in a `switch`. Without sealed classes, switch-on-type could have an unhandled subclass at runtime.

### Pattern Matching — instanceof (Java 16) and switch (Java 21 GA)
`instanceof` with binding: `if (obj instanceof String s) { s.toUpperCase(); }` — eliminates the explicit cast. The binding variable `s` is in scope only where the test could be true.

Pattern matching for `switch` (Java 21 GA):
```java
String describe(Object obj) {
    return switch (obj) {
        case Integer i when i < 0 -> "negative int";
        case Integer i            -> "non-negative int: " + i;
        case String s             -> "string of length " + s.length();
        case null                 -> "null";
        default                   -> "other";
    };
}
```
Guarded patterns (`when`) allow additional conditions. With sealed types, the `default` branch can be omitted if all cases are covered.

### var (Java 10)
Local variable type inference. `var list = new ArrayList<String>()` — the compiler infers `ArrayList<String>`. Only for local variables; not for fields, parameters, or return types. Does not mean `dynamic` — the type is fixed at compile time. Improves readability when the type is obvious from the right-hand side; hurts readability when it obscures the type (e.g., `var x = compute()` where `compute()` is opaque).

### Text Blocks (Java 15 GA)
```java
String json = """
        {
          "name": "Alice",
          "age": 30
        }
        """;
```
The opening `"""` must be followed by a newline. Trailing whitespace on the closing `"""` determines indentation stripping. Avoids `\n` and `\"` escapes. Useful for SQL, JSON, HTML in code.

### Virtual Threads (Java 21 GA) — the Modern Java Framing
See Module 05 for internals. From a Modern Java perspective: virtual threads complete the picture started by lambdas and streams — they make **blocking I/O idiomatic again** without the complexity of reactive frameworks. The evolution: Java 8 gave us async composition (`CompletableFuture`); Java 21 virtual threads let you write synchronous-looking code that scales like async.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**"What is lazy evaluation in streams and why does it matter?"**
"When you chain intermediate operations like filter and map, no work happens — you're building a pipeline description. The moment you call a terminal operation like collect or findFirst, the pipeline executes. This matters because findFirst short-circuits: it stops processing as soon as one element passes all the filters. If you did the same thing with a for-loop calling a collection method, you'd process everything first and then filter."

**"What's wrong with using Optional as a field?"**
"Optional is designed to be a return-type signal at an API boundary — it tells the caller 'this might be absent, handle it.' As a field it adds serialisation problems (Optional isn't Serializable), increases object size, and gives you none of the safety benefit because you can still store Optional.empty() and forget to check. Use null for absent fields in internal data structures and Optional only for return values where absence is a meaningful domain concept."

**"What problem do records solve?"**
"Records eliminate the boilerplate for pure data carriers. Before Java 16 you'd write a class with private final fields, constructor, getters, equals, hashCode, and toString — five or six sources of bugs and maintenance burden just to move data around. A record declares the shape once and the compiler generates everything. The key constraint is shallow immutability: you can't add mutable instance state, which is actually the right constraint for DTOs and value objects."

**"What's the difference between map and flatMap in streams?"**
"Map applies a function to each element and wraps the result in the stream, one-to-one. FlatMap applies a function that returns a stream for each element and then merges all those streams into one. The canonical example: you have a list of sentences, each sentence is a list of words — map gives you a Stream<String[]>, flatMap gives you a Stream<String> with all words in sequence."

**"What did sealed classes add to the language?"**
"Sealed classes give the compiler a closed set of subtypes for a given type. That makes switch expressions on those types exhaustive — the compiler will error if you miss a case. Without sealed classes, you couldn't safely switch on a type hierarchy because someone could add a new subclass at any time. It's the language's answer to algebraic data types in functional languages."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is a functional interface? Name three from the JDK.**
A: A functional interface has exactly one abstract method — it can have default and static methods. The `@FunctionalInterface` annotation is optional but enforced by the compiler if present. Three examples: `Runnable` (void, no args), `Comparable<T>` (no — has one abstract method but it's not in `java.util.function`; correct answer: `Function<T,R>`, `Predicate<T>`, `Supplier<T>`). Side note: `Runnable` and `Callable` are also functional interfaces but predate Java 8.

**[Junior] Q2: What does `effectively final` mean in the context of lambdas?**
A: A variable is effectively final if it is never reassigned after initialisation — the compiler verifies this even without an explicit `final` modifier. Lambdas (and anonymous classes) can capture local variables only if they are effectively final, because the lambda may outlive the stack frame that declared the variable. If the variable were mutable, the captured copy could diverge from the original, creating confusing behaviour.

**[Junior] Q3: What is the difference between `Optional.orElse()` and `Optional.orElseGet()`?**
A: `orElse(defaultValue)` evaluates `defaultValue` eagerly — even if the Optional is present. `orElseGet(supplier)` evaluates the supplier only when the Optional is empty. Use `orElseGet` when the fallback is expensive (e.g., a DB call, object construction) — `orElse` wastes work when the Optional has a value.

**[Junior] Q4: What is a terminal operation in the Streams API? Give two examples.**
A: A terminal operation triggers the execution of the stream pipeline and produces either a result or a side effect. After calling a terminal operation, the stream is consumed and cannot be reused. Examples: `collect(Collectors.toList())` produces a `List`; `count()` returns a `long`; `forEach(consumer)` applies a side-effect.

**[Junior] Q5: What does `record Point(int x, int y) {}` generate?**
A: A canonical constructor `Point(int x, int y)`, accessor methods `x()` and `y()` (not `getX()`/`getY()`), `equals()` comparing all components, `hashCode()` derived from all components, and `toString()` producing `Point[x=1, y=2]`. Records are implicitly `final` and extend `java.lang.Record`.

**[Mid] Q6: Explain `Collectors.groupingBy` and give a real use case.**
A: `groupingBy(classifier)` partitions stream elements into a `Map<K, List<V>>` where keys are produced by applying the classifier function. A downstream collector can further process each group. Example: group a list of orders by customer ID, counting orders per customer:
```java
Map<Long, Long> ordersPerCustomer = orders.stream()
    .collect(Collectors.groupingBy(Order::customerId, Collectors.counting()));
```
The overload `groupingBy(classifier, mapFactory, downstream)` lets you specify the map type (e.g., `TreeMap::new` for sorted keys).

**[Mid] Q7: When would you choose a parallel stream, and what are the risks?**
A: Parallel streams split the source, process partitions on `ForkJoinPool.commonPool()` threads, and merge results. Benefits appear when: the data set is large (general rule: > 10,000 elements), the per-element work is CPU-bound and non-trivial, and there is no shared mutable state. Risks: (1) thread-safety — side effects in lambdas (`forEach` writing to a shared list) are a race condition; (2) ordered streams with `findFirst`/`limit` cause overhead from re-establishing order; (3) `ArrayList` and arrays split well; `LinkedList` and `iterate()`-generated streams split poorly; (4) blocking operations inside a parallel stream starve the common pool. Profile before using `.parallel()`.

**[Mid] Q8: What sealed classes are, and how do they interact with pattern matching switch?**
A: A sealed class/interface explicitly lists its permitted direct subtypes. The compiler uses this knowledge so that a `switch` expression over a sealed type can be verified exhaustive — no `default` needed if all permitted subtypes are covered. If a new subtype is added to the `permits` clause without updating the switch, it's a compile error. This makes sealed types + pattern switch the Java idiom for algebraic data types / discriminated unions, commonly used for modelling domain results (e.g., `sealed interface Result<T> permits Success<T>, Failure`).

**[Mid] Q9: What is `var` and what are its limitations?**
A: `var` triggers local variable type inference — the compiler determines the static type from the initialiser. Limitations: cannot be used for fields, method parameters, or return types; the initialiser must be present and not be `null` (compiler can't infer from null); cannot be used in lambda parameters (exception: `(var x, var y) ->` is allowed in Java 11+ for annotation support). It does not weaken static typing — the type is fixed at compile time and all type-checking still applies.

**[Mid] Q10: What is the difference between `Stream.of()` and `Arrays.stream()` for arrays?**
A: For primitive arrays (e.g., `int[]`), `Stream.of(intArray)` returns `Stream<int[]>` — a single-element stream containing the array. `Arrays.stream(intArray)` returns `IntStream` with one element per value. For object arrays, they are equivalent. This is a common gotcha: iterating over an `int[]` with `Stream.of()` gives you one stream containing the entire array, not a stream of integers.

**[Senior] Q11: Explain how `flatMap` works with `Optional` and why it's needed.**
A: `Optional.map(fn)` wraps fn's return value in another Optional, potentially producing `Optional<Optional<T>>`. `Optional.flatMap(fn)` requires fn to return an `Optional<T>` and merges the layers — it returns the inner Optional directly or `Optional.empty()` if the outer is empty. This enables chaining of operations that each may return absent values:
```java
Optional<String> city = findUser(id)       // Optional<User>
    .flatMap(User::getAddress)             // Optional<Address>
    .map(Address::getCity);                // Optional<String>
```
Without `flatMap`, `map(User::getAddress)` would give `Optional<Optional<Address>>`.

**[Senior] Q12: What is the `Collector` contract and how would you write a custom one?**
A: A `Collector<T,A,R>` has five components: `supplier()` creates the mutable accumulation container `A`, `accumulator()` folds an element of `T` into `A`, `combiner()` merges two `A` containers (used in parallel), `finisher()` transforms `A` to final result `R`, and `characteristics()` declares hints (e.g., `CONCURRENT`, `UNORDERED`, `IDENTITY_FINISH`). Example: a collector that builds a `LinkedHashMap<K, V>` from stream entries. The `Collectors.of()` factory method takes these five functions, making custom collectors practical without implementing the full interface.

**[Senior] Q13: What changed with records and how do compact constructors work?**
A: A compact constructor omits the parameter list and the explicit assignment (`this.x = x`) — the compiler inserts the assignments at the end automatically. You use it for validation and normalisation:
```java
record Range(int lo, int hi) {
    Range {  // compact constructor
        if (lo > hi) throw new IllegalArgumentException("lo > hi");
        // compiler adds: this.lo = lo; this.hi = hi;
    }
}
```
Records cannot extend other classes (they implicitly extend `Record`), cannot be abstract, and can implement interfaces. You can add static factory methods and static fields but no instance state beyond the record components.

**[Senior] Q14: How does `Stream.iterate()` (Java 9 overload) differ from the Java 8 version?**
A: Java 8: `Stream.iterate(seed, f)` — infinite stream; must be combined with `limit()`. Java 9: `Stream.iterate(seed, predicate, f)` — finite stream that stops when the predicate is false, analogous to a for-loop `for (T x = seed; pred(x); x = f(x))`. The Java 9 overload avoids the footgun of forgetting `limit()` and is more readable for bounded sequences.

**[Senior] Q15: Explain text block indentation stripping rules.**
A: The compiler strips common leading whitespace by aligning to the least-indented non-blank line (excluding the closing `"""`). The position of the closing `"""` determines the baseline: if it's at column 8, eight spaces are stripped from every line. Trailing whitespace is stripped from each line. You can force a trailing newline by putting the closing `"""` on its own line, or suppress it by putting `"""` on the last content line. `\s` in a text block forces retention of trailing whitespace on a line; `\` at end of line suppresses the embedded newline.

**[Senior] Q16: What is the difference in behaviour between `toList()` (Java 16) and `Collectors.toList()`?**
A: `Stream.toList()` (Java 16 terminal op) returns an **unmodifiable** `List` — calls to `add`, `remove`, or `set` throw `UnsupportedOperationException`. `Collectors.toList()` returns a modifiable `ArrayList`. Both allow `null` elements. This is a subtle but important contract difference. If downstream code attempts to mutate the result, `toList()` will fail fast; `Collectors.toList()` silently succeeds. For immutable DTOs and return values, `toList()` is the safer default.

**[Senior] Q17: When would virtual threads NOT improve throughput over platform threads?**
A: (1) CPU-bound tasks — virtual threads don't add cores; the bottleneck is CPU, not thread count. (2) Tasks that hold `synchronized` locks over blocking I/O — carrier thread pinning means throughput is bounded by the carrier pool, not virtual thread count. (3) Very short-lived tasks with no I/O blocking — the virtual thread scheduling overhead exceeds the time saved. (4) Workloads already served adequately by a small fixed pool (e.g., 50 concurrent DB connections bounded by the pool) — the ceiling is the pool, not the threads.

---

## 4. GOTCHAS & TRAPS

**Trap: `Optional.orElse(expensiveMethod())`**
`expensiveMethod()` is called whether or not the Optional has a value. Use `orElseGet(this::expensiveMethod)`.

**Trap: Modifying a source collection during stream processing.**
Streams assume a non-interfering source. Modifying the underlying list inside a `forEach` lambda throws `ConcurrentModificationException` for `ArrayList` or produces undefined results for others.

**Trap: Assuming `findFirst()` and `findAny()` are equivalent.**
`findFirst()` returns the first element in encounter order (deterministic, even in parallel). `findAny()` may return any element — in sequential streams it's typically the first but it's not guaranteed. In parallel streams, `findAny()` is faster because it short-circuits without re-establishing order.

**Trap: Using `sorted()` before `filter()`.**
Sorting is O(n log n) and materialises the full stream. If you filter first, you sort a smaller set. Always `filter` before `sorted`.

**Trap: `record` field accessors are `x()` not `getX()`.**
Frameworks (Jackson, Hibernate) that expect JavaBean naming conventions (`getX()`) need configuration or custom serialisers to work with records out of the box. Jackson 2.12+ handles records natively with `@JsonAutoDetect` or module registration.

**Trap: `var` with diamond operator hides type information.**
`var list = new ArrayList<>()` infers `ArrayList<Object>` — the diamond alone can't infer the type parameter without more context. Be explicit: `var list = new ArrayList<String>()`.

**Trap: Sealed classes require all permits in the same compilation unit or module.**
You can't add a permitted subtype in a separate JAR at runtime. This is intentional — it's the whole point of the closed hierarchy.

**Trap: Pattern matching switch requires `null` case to be explicit in Java 21.**
If the selector can be null and you don't handle `case null`, a `NullPointerException` is thrown (same as classic switch). You must explicitly include `case null` or `case null, default`.

---

## 5. COMPARISON TABLES

### Stream Operations

| Operation | Type | Lazy? | Notes |
|---|---|---|---|
| `filter` | Intermediate | Yes | Predicate |
| `map` | Intermediate | Yes | 1-to-1 transform |
| `flatMap` | Intermediate | Yes | 1-to-n, merges streams |
| `sorted` | Intermediate | No (stateful) | Buffers entire stream |
| `distinct` | Intermediate | No (stateful) | Maintains seen-set |
| `limit(n)` | Intermediate | Yes (short-circuit) | |
| `peek` | Intermediate | Yes | For debugging only |
| `collect` | Terminal | — | Triggers pipeline |
| `forEach` | Terminal | — | Side-effect |
| `findFirst` | Terminal | Yes (short-circuit) | |
| `reduce` | Terminal | — | Fold |
| `count` | Terminal | — | |

### Optional Methods

| Method | Behaviour When Empty | Behaviour When Present |
|---|---|---|
| `get()` | Throws `NoSuchElementException` | Returns value |
| `orElse(v)` | Returns v (v always evaluated) | Returns value |
| `orElseGet(s)` | Invokes supplier | Returns value |
| `orElseThrow(ex)` | Throws supplied exception | Returns value |
| `map(fn)` | `Optional.empty()` | `Optional.of(fn(value))` |
| `flatMap(fn)` | `Optional.empty()` | Returns `fn(value)` (must be Optional) |
| `filter(pred)` | `Optional.empty()` | `empty` if pred false, else same Optional |
| `ifPresent(c)` | No-op | Invokes consumer |
| `isPresent()` | `false` | `true` (anti-pattern to use this directly) |

### Record vs Class vs Lombok @Value

| Aspect | `record` | Plain class | Lombok `@Value` |
|---|---|---|---|
| Boilerplate | None | Full | Annotation-generated |
| Immutability | Shallow (components) | As designed | All fields final |
| Custom constructor | Compact constructor | Any | `@Builder` separate |
| Inheritance | Cannot extend classes | Yes | Cannot extend (like record) |
| Accessor naming | `x()` | `getX()` | `getX()` |
| Serialisation | Needs Jackson config | Flexible | Works with standard configs |
| JVM support | Native — no annotation processor | Native | Requires annotation processor |

### Modern Java Features by Version

| Version | Key Feature |
|---|---|
| 8 | Lambdas, Streams, Optional, default methods, `java.time` |
| 9 | `Stream.iterate/takeWhile/dropWhile`, `Optional.ifPresentOrElse`, modules |
| 10 | `var` |
| 11 | `String` methods (`strip`, `lines`, `isBlank`), `var` in lambdas |
| 12 | `Collectors.teeing`, switch expressions (preview) |
| 14 | Records (preview), `instanceof` pattern matching (preview) |
| 15 | Text blocks (GA), sealed classes (preview) |
| 16 | Records (GA), `instanceof` pattern matching (GA), `Stream.toList()` |
| 17 | Sealed classes (GA) |
| 19–20 | Virtual threads (preview) |
| 21 | Virtual threads (GA), pattern matching switch (GA), sequenced collections |

---

## 6. CODE / SNIPPETS

### Stream Pipeline with Lazy Evaluation

```java
import java.util.List;
import java.util.stream.Collectors;

public class StreamDemo {
    static String expensiveTransform(String s) {
        System.out.println("  transforming: " + s);
        return s.toUpperCase();
    }

    public static void main(String[] args) {
        List<String> words = List.of("alpha", "bravo", "charlie", "delta");

        // findFirst short-circuits: only processes until first match
        String first = words.stream()
            .filter(w -> w.startsWith("c") || w.startsWith("d"))
            .map(StreamDemo::expensiveTransform)
            .findFirst()
            .orElse("none");

        System.out.println("Result: " + first);
    }
    // EXPECTED OUTPUT:
    //   transforming: charlie
    // Result: CHARLIE
    // Note: "delta" is never transformed — lazy evaluation + short-circuit
}
```

### groupingBy + downstream collectors

```java
import java.util.*;
import java.util.stream.*;

record Order(String customer, String product, double amount) {}

public class CollectorDemo {
    public static void main(String[] args) {
        var orders = List.of(
            new Order("Alice", "Laptop", 1200.0),
            new Order("Bob",   "Phone",   800.0),
            new Order("Alice", "Mouse",    50.0),
            new Order("Bob",   "Tablet",  600.0)
        );

        // Group by customer, sum amounts
        Map<String, Double> totalPerCustomer = orders.stream()
            .collect(Collectors.groupingBy(
                Order::customer,
                Collectors.summingDouble(Order::amount)
            ));
        System.out.println(new TreeMap<>(totalPerCustomer));
        // EXPECTED OUTPUT: {Alice=1250.0, Bob=1400.0}

        // Partition into expensive / cheap (> 700)
        Map<Boolean, List<Order>> partitioned = orders.stream()
            .collect(Collectors.partitioningBy(o -> o.amount() > 700));
        System.out.println("Expensive: " + partitioned.get(true).stream()
            .map(Order::product).toList());
        // EXPECTED OUTPUT: Expensive: [Laptop, Phone]
    }
}
```

### Sealed Classes + Pattern Switch

```java
public class ShapeDemo {
    sealed interface Shape permits Circle, Rectangle, Triangle {}
    record Circle(double radius) implements Shape {}
    record Rectangle(double w, double h) implements Shape {}
    record Triangle(double base, double height) implements Shape {}

    static double area(Shape s) {
        return switch (s) {
            case Circle c          -> Math.PI * c.radius() * c.radius();
            case Rectangle r       -> r.w() * r.h();
            case Triangle t        -> 0.5 * t.base() * t.height();
            // no default needed — sealed type, all cases covered
        };
    }

    public static void main(String[] args) {
        System.out.printf("%.2f%n", area(new Circle(5)));
        System.out.printf("%.2f%n", area(new Rectangle(4, 6)));
        System.out.printf("%.2f%n", area(new Triangle(3, 8)));
    }
    // EXPECTED OUTPUT:
    // 78.54
    // 24.00
    // 12.00
}
```

### Optional Chaining

```java
import java.util.Optional;

public class OptionalDemo {
    record Address(String city) {}
    record User(String name, Optional<Address> address) {}

    static Optional<User> findUser(int id) {
        return id == 1
            ? Optional.of(new User("Alice", Optional.of(new Address("London"))))
            : Optional.empty();
    }

    public static void main(String[] args) {
        // Correct: flatMap for Optional<Optional<T>> flattening
        String city1 = findUser(1)
            .flatMap(User::address)
            .map(Address::city)
            .orElse("Unknown");

        String city2 = findUser(99)
            .flatMap(User::address)
            .map(Address::city)
            .orElse("Unknown");

        System.out.println(city1);
        System.out.println(city2);
    }
    // EXPECTED OUTPUT:
    // London
    // Unknown
}
```

### Record with Compact Constructor

```java
public class RecordDemo {
    record Range(int lo, int hi) {
        Range {  // compact constructor
            if (lo > hi) throw new IllegalArgumentException(
                "lo (%d) > hi (%d)".formatted(lo, hi));
        }
    }

    public static void main(String[] args) {
        var r = new Range(1, 10);
        System.out.println(r);              // toString generated
        System.out.println(r.lo());         // accessor (not getLo())
        System.out.println(r.equals(new Range(1, 10)));

        try {
            new Range(10, 1);
        } catch (IllegalArgumentException e) {
            System.out.println("Caught: " + e.getMessage());
        }
    }
    // EXPECTED OUTPUT:
    // Range[lo=1, hi=10]
    // 1
    // true
    // Caught: lo (10) > hi (1)
}
```

---

## 7. RED FLAGS

**Red flag: "Streams are always faster than for-loops."**
Signals lack of profiling experience. Streams carry object creation overhead and are slower for small collections. Parallel streams are not always faster — coordination overhead can dominate. Stronger answer: "Streams improve readability and correctness. For performance, I profile: parallel streams help for CPU-bound work on large data sets; for small collections or hot paths, a plain loop may be faster."

**Red flag: Using `Optional.get()` without `isPresent()` / `ifPresent()`.**
Defeats the purpose of Optional — throws at runtime just like NPE. The whole point is to force handling at compile time. Stronger: always use `map`, `flatMap`, `orElse`, `orElseGet`, or `orElseThrow`.

**Red flag: "Records are just data classes, like POJOs."**
Misses the key constraint: records are immutable (shallow), can't extend classes, and the accessor naming is different. In a Spring context, this matters for Jackson, JPA (records don't work well as JPA entities — no no-arg constructor, no setters), and framework proxying.

**Red flag: Defining `@FunctionalInterface` with multiple abstract methods.**
Won't compile. Shows the candidate doesn't understand what the annotation enforces. Stronger: explain that `@FunctionalInterface` fails compilation if there is not exactly one abstract method, and clarify that default/static methods don't count.

**Red flag: Using `.parallel()` reflexively "for performance."**
In real codebases, careless `.parallel()` on streams that do I/O, use `ThreadLocal`, or have synchronised internals causes bugs that are hard to reproduce. Stronger: "I treat `.parallel()` as an optimisation to be applied after profiling, with a clear expectation of core-count speedup, no shared mutable state, and no I/O inside the stream."

**Red flag: "Sealed classes are like enums."**
They're related in spirit (finite type set) but mechanically different. Enums have singleton instances; sealed classes can have multiple instances with different fields. Sealed classes can be records, abstract classes, or interfaces. Stronger: explain the permitted subtype model and the exhaustive switch compiler verification.

---

## 8. CHEAT SHEET

```
LAMBDAS
  Functional interface = exactly 1 abstract method
  Captured variables must be effectively final
  Method ref forms: Class::static | obj::instance | Class::instance | Class::new

BUILT-IN FUNCTIONAL INTERFACES
  Function<T,R>   apply(T) -> R
  Predicate<T>    test(T)  -> boolean
  Consumer<T>     accept(T)-> void
  Supplier<T>     get()    -> T
  BiFunction<T,U,R>, UnaryOperator<T>, BinaryOperator<T>

STREAMS
  Intermediate (lazy): filter, map, flatMap, distinct, sorted, limit, skip, peek
  Terminal (eager):    collect, forEach, reduce, count, findFirst, findAny,
                       anyMatch, allMatch, noneMatch, toList(), min, max
  flatMap = map + flatten (use when fn returns Stream/Optional)
  sorted, distinct = stateful = buffer whole stream
  parallel() = ForkJoinPool.commonPool() — only for CPU-bound, large, side-effect-free

COLLECTORS
  toList()               → unmodifiable (Java 16+)
  Collectors.toList()    → mutable ArrayList
  groupingBy(fn)         → Map<K,List<T>>
  groupingBy(fn,ds)      → Map<K,R> with downstream
  partitioningBy(pred)   → Map<Boolean,List<T>>
  joining(delim)         → String
  counting()             → Long
  teeing(c1,c2,fn)       → merges two collectors (Java 12)

OPTIONAL
  of(v)         → NPE if null       | ofNullable(v) → safe
  orElse(v)     → eager evaluation  | orElseGet(s)  → lazy
  map(fn)       → Optional<R>       | flatMap(fn)   → Optional<R> (fn returns Optional)
  get()         → AVOID — use orElseThrow()
  FIELDS: No | PARAMS: No | RETURN TYPE: Yes

RECORDS (Java 16)
  Accessors: x(), not getX()
  Auto: constructor, equals, hashCode, toString
  Compact constructor: validation, normalisation
  Limitation: shallow immutability, no extends, not JPA entities

SEALED CLASSES (Java 17)
  sealed interface Foo permits A, B, C
  Permits: final | sealed | non-sealed subclasses
  Enables exhaustive switch — no default needed

PATTERN MATCHING
  instanceof String s → binding in scope where true
  switch: case Type t when guard → ... (Java 21 GA)
  Null: must handle case null explicitly

VAR (Java 10)
  Local variables only | type fixed at compile time
  var list = new ArrayList<>() → infers ArrayList<Object> (gotcha)

TEXT BLOCKS (Java 15)
  """ ... """ | indentation stripped to closing """ position
  \s = keep trailing space | \ = suppress newline

VIRTUAL THREADS (Java 21)
  Executors.newVirtualThreadPerTaskExecutor()
  Thread.ofVirtual().start(runnable)
  Pinning: synchronized + blocking I/O → use ReentrantLock
```

---

## 9. RAPID-FIRE

1. Q: What makes an interface a functional interface?
   A: Exactly one abstract method (default and static methods don't count).

2. Q: What does `Stream.of(1, 2, 3).filter(x -> x > 1).findFirst()` return?
   A: `Optional.of(2)` — filter passes 2 and findFirst short-circuits there.

3. Q: Is `toList()` on a stream the same as `collect(Collectors.toList())`?
   A: No — `toList()` (Java 16) returns an unmodifiable list; `Collectors.toList()` returns a mutable `ArrayList`.

4. Q: Can a record implement an interface?
   A: Yes. Records can implement any number of interfaces but cannot extend other classes.

5. Q: What is `Collectors.teeing`?
   A: Applies two collectors to the same stream simultaneously and merges their results with a merger function — in one pass over the data.

6. Q: What does `Optional.map(fn)` return if the Optional is empty?
   A: `Optional.empty()` — the function is never called.

7. Q: What does `Stream.iterate(1, n -> n * 2).limit(5).toList()` return?
   A: `[1, 2, 4, 8, 16]`.

8. Q: What is the accessor method for `record Person(String name) {}`?
   A: `person.name()` — not `getName()`.

9. Q: Can a sealed class have a permitted subclass in a different module?
   A: Yes, if both are in the same named module and the `permits` clause lists it. Not possible across JAR files in the unnamed module.

10. Q: What is the `when` keyword in pattern switch used for?
    A: It adds a guard condition to a pattern case: `case Integer i when i > 0 ->`.

11. Q: Why is `var x = null` a compile error?
    A: The compiler cannot infer the type from `null` alone — there is no type information.

12. Q: What does `.parallel()` use under the hood?
    A: `ForkJoinPool.commonPool()` by default.

13. Q: Name one scenario where `Collectors.joining` is useful.
    A: Concatenating a stream of strings with a delimiter: `stream.collect(Collectors.joining(", ", "[", "]"))`.

14. Q: What is the difference between `Stream.generate(supplier)` and `Stream.iterate(seed, fn)`?
    A: `generate` calls the supplier independently for each element (stateless); `iterate` applies the function to the previous result (stateful, ordered).

15. Q: Can text blocks contain `"""` inside them?
    A: Yes, by escaping one or more quotes: `\"\"\"` or by ensuring at most two consecutive unescaped quotes.
