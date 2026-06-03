# Module 03 — Collections Framework

---

## 1. CORE REFRESHER

### The Four Core Interfaces

**`List<E>`** — ordered, index-based, duplicates allowed.
- `ArrayList<E>`: dynamic array, O(1) random access, O(n) insert/remove at arbitrary index, O(1) amortised add-to-end (resizes by 1.5×). Default initial capacity: 10.
- `LinkedList<E>`: doubly-linked list, O(1) insert/delete at head/tail via `Deque` methods, O(n) index access. Implements both `List` and `Deque`. Rarely the right choice for a plain list.
- `CopyOnWriteArrayList<E>`: thread-safe, creates a new array on every write. Read-heavy, rarely-written concurrent lists.

**`Set<E>`** — no duplicates; contract: no two elements where `e1.equals(e2)`.
- `HashSet<E>`: backed by `HashMap`, O(1) average for add/remove/contains. No order guaranteed.
- `LinkedHashSet<E>`: backed by `LinkedHashMap`, maintains insertion order, O(1) average.
- `TreeSet<E>`: backed by `TreeMap` (red-black tree), sorted by natural order or `Comparator`, O(log n) for all operations.

**`Queue<E>` / `Deque<E>`** — FIFO / double-ended queue.
- `ArrayDeque<E>`: resizable array-based deque. Preferred over `Stack` and `LinkedList` for stack/queue use. O(1) amortised at both ends.
- `PriorityQueue<E>`: min-heap, O(log n) offer/poll, O(1) peek. Does not guarantee FIFO for equal elements.
- `LinkedList<E>`: also implements `Deque` but slower than `ArrayDeque` due to node allocations.

**`Map<K,V>`** — key-value pairs, unique keys.
- `HashMap<K,V>`: hash table, O(1) average get/put, unordered. Default capacity 16, load factor 0.75.
- `LinkedHashMap<K,V>`: insertion-order (or access-order for LRU) iteration.
- `TreeMap<K,V>`: red-black tree, sorted keys, O(log n) all ops. Use `firstKey()`, `subMap()`, `floorKey()` for range queries.
- `Hashtable<K,V>`: legacy, fully synchronized, does not allow null keys or values. Replaced by `ConcurrentHashMap`.
- `ConcurrentHashMap<K,V>`: segment/node-level locking (Java 8+: CAS + `synchronized` on bin heads), high-concurrency, O(1) average, allows null values — no, neither null keys nor null values (throws NPE).

### ArrayList vs LinkedList — Why LinkedList Loses

`LinkedList` has higher theoretical insertion complexity (O(1) at head/tail vs O(n) worst-case for `ArrayList`), but in practice:
- `ArrayList` is cache-friendly (contiguous memory); `LinkedList` nodes scatter across the heap → cache misses dominate.
- `LinkedList` has 24-byte overhead per node (object header + two pointers) vs 4-byte reference per slot in `ArrayList`.
- Index access on `LinkedList` is O(n); `ArrayList` is O(1).
- Benchmark reality: `ArrayList` outperforms `LinkedList` for most real workloads including mid-list insertions once `n > ~1000`, due to cache effects.
- Use `LinkedList` only when you need a `Deque` (and even then, prefer `ArrayDeque`) or when you genuinely insert/delete at the head repeatedly and never index.

### HashMap Internals (Critical for Mid/Senior)

**Data structure**: an array of **bins** (`Node<K,V>[]` table). Default initial capacity: **16**. Default load factor: **0.75**.

**Put operation**:
1. Compute `hash(key)` — uses `key.hashCode()` XOR'd with itself right-shifted 16 bits (*hash spreading*) to distribute high-order bits.
2. `index = hash & (capacity - 1)` — bitwise AND (requires capacity = power of 2).
3. If bin is empty: place node directly.
4. If bin has entries: check for duplicate key (`==` or `.equals()`). If found, update value. If not found, append to chain.

**Collision handling**: **separate chaining**.
- Up to 7 entries per bin: singly-linked list, O(n) worst-case traversal.
- At **8 entries** (*treeification threshold*): convert bin from linked list to **red-black tree**, O(log n) worst case.
- If tree bin shrinks to **6 entries** (untreeify threshold), convert back to linked list.

**Resize (rehash)**:
- When `size > capacity × loadFactor` (e.g., 16 × 0.75 = 12): double capacity to 32, rehash all entries.
- Rehashing is O(n). Preallocate with `new HashMap<>(expectedSize / 0.75 + 1)` to avoid rehash in performance-sensitive code.

**`hashCode` / `equals` contract** (must memorise):
- If `a.equals(b)` → `a.hashCode() == b.hashCode()` (mandatory).
- If `a.hashCode() == b.hashCode()` → `a.equals(b)` may be true or false (hash collision is allowed).
- If you store mutable objects as keys and mutate them after insertion, the stored hash bucket is wrong → you can never find the key again (silent data loss).

### HashMap vs Hashtable vs ConcurrentHashMap

| Feature | `HashMap` | `Hashtable` | `ConcurrentHashMap` |
|---|---|---|---|
| Thread-safe | No | Yes (global lock) | Yes (fine-grained) |
| Null keys | 1 allowed | No | No |
| Null values | Allowed | No | No |
| Lock granularity | None | Whole map | Per-bin (CAS + node lock) |
| Performance | Best single-thread | Poor (lock contention) | Best multi-thread |
| `Iterator` | Fail-fast | Fail-fast (Enumeration) | Weakly consistent |
| Sorted | No | No | No |
| Since | Java 2 | Java 1.0 | Java 5 |

### TreeMap vs HashMap vs LinkedHashMap

| | `HashMap` | `LinkedHashMap` | `TreeMap` |
|---|---|---|---|
| Order | None | Insertion (or access) | Natural / Comparator |
| get/put/remove | O(1) avg | O(1) avg | O(log n) |
| Backing structure | Hash table | Hash table + doubly-linked list | Red-black tree |
| Range queries | No | No | Yes (`subMap`, `headMap`, `tailMap`) |
| Null keys | 1 | 1 | No (Comparator must handle or throw NPE) |
| Use case | General map | LRU cache, ordered output | Sorted data, range ops |

### Fail-Fast vs Fail-Safe Iterators

**Fail-fast**: thrown `ConcurrentModificationException` if the backing collection is structurally modified (add/remove) while iterating, except through the iterator's own `remove()`. Implementation: checks a `modCount` field. The exception is not guaranteed — it's best-effort.
- All `java.util` collections (`ArrayList`, `HashMap`, `HashSet`, etc.).

**Fail-safe** (weakly consistent): iterates over a copy or snapshot; modifications during iteration are not seen or not guaranteed; no exception thrown.
- All `java.util.concurrent` collections: `CopyOnWriteArrayList`, `ConcurrentHashMap`.

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
Iterator<String> it = list.iterator();
list.add("d");               // structural modification
it.next();                   // ConcurrentModificationException (fail-fast)

// Safe removal during iteration:
it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) it.remove(); // uses iterator's remove — OK
}
```

### Time Complexity Summary

| Operation | `ArrayList` | `LinkedList` | `HashMap` | `TreeMap` | `HashSet` | `TreeSet` |
|---|---|---|---|---|---|---|
| `add` / `put` | O(1) amort. | O(1) head/tail | O(1) avg | O(log n) | O(1) avg | O(log n) |
| `get` (index) | O(1) | O(n) | N/A | N/A | N/A | N/A |
| `get` (key) | N/A | N/A | O(1) avg | O(log n) | N/A | N/A |
| `contains` | O(n) | O(n) | O(1) avg | O(log n) | O(1) avg | O(log n) |
| `remove` (index) | O(n) | O(n) | N/A | N/A | N/A | N/A |
| `remove` (key/value) | O(n) | O(n) | O(1) avg | O(log n) | O(1) avg | O(log n) |
| Iteration | O(n) | O(n) | O(n+cap) | O(n) | O(n+cap) | O(n) |

"O(1) avg" for hash structures assumes a good hash function; worst case (all keys collide) is O(n) for list bins or O(log n) for tree bins.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**HashMap internals**
"HashMap is backed by an array of bins. When you put a key, it hashes the key and uses the hash to pick a bin — that's why get and put are O(1) average. Collisions are handled by chaining: multiple entries in the same bin form a linked list. Once a bin gets 8 entries, it converts to a red-black tree to keep worst-case lookups at O(log n) instead of O(n). When the map's size exceeds 75% of capacity, it doubles the array and rehashes everything."

**Why LinkedList is rarely the right answer**
"LinkedList has O(1) head/tail insertion in theory, but every node is a separate heap allocation and they scatter across memory. That kills CPU cache performance. ArrayList is a contiguous array, so even with O(n) shift operations it's often faster in practice due to cache locality. The only time I reach for LinkedList is when I need the Deque interface — and even then I prefer ArrayDeque."

**Fail-fast vs fail-safe**
"Fail-fast iterators throw ConcurrentModificationException if the collection is structurally modified during iteration by anything other than the iterator's own remove method — they do this by checking a modification counter. Fail-safe or weakly consistent iterators in java.util.concurrent operate on a snapshot or tolerate concurrent changes — no exception, but you might not see all mutations."

**hashCode/equals contract**
"If two objects are equal according to equals, they must return the same hashCode. That's the one-way contract. HashMap uses hashCode to find the bin and then equals to find the exact key. If you break this — say, override equals but forget hashCode — HashMap can't find your key because it looks in the wrong bin. Always override both."

---

## 3. INTERVIEW Q&A

**[Junior] Q1. What is the difference between `List`, `Set`, and `Map`?**
A: `List` is ordered, index-accessible, and allows duplicates. `Set` enforces uniqueness (no two elements where `equals` is true). `Map` stores key-value pairs with unique keys. They are distinct interfaces in the Collections Framework; `Map` does not extend `Collection`.

**[Junior] Q2. When would you use `ArrayList` over `LinkedList`?**
A: Almost always. `ArrayList` has O(1) random access, better cache locality, and lower memory overhead. `LinkedList` is only preferable if you are doing heavy head-insertion and absolutely never indexing, and even then `ArrayDeque` is usually better. For general-purpose lists, `ArrayList` is the default.

**[Junior] Q3. What is the default initial capacity and load factor of `HashMap`?**
A: Initial capacity: **16** (must be a power of 2). Load factor: **0.75**. Resize triggers when `size > 16 × 0.75 = 12`.

**[Junior] Q4. What is the difference between `HashMap` and `HashSet`?**
A: `HashSet<E>` is literally backed by a `HashMap<E, Object>` internally, with a dummy `Object` value. Adding an element to a `HashSet` is a `put` to the underlying `HashMap`. All uniqueness and hashing behaviour is the same.

**[Junior] Q5. Can `HashMap` have null keys?**
A: Yes — exactly one `null` key is allowed (it is stored in bin 0). Multiple null values are also allowed. `Hashtable` and `ConcurrentHashMap` do not allow null keys or null values.

**[Mid] Q6. Explain HashMap treeification.**
A: When more than **8** entries land in a single bin (due to hash collisions), the linked list is converted to a red-black tree. This prevents O(n) worst-case degradation when many keys have the same `hashCode`. The tree is converted back to a linked list if it shrinks to **6** entries (hysteresis prevents thrashing). Requires that keys implement `Comparable` or uses system identity for tree ordering when `Comparable` is absent.

**[Mid] Q7. What is the hashCode/equals contract and why does breaking it corrupt a HashMap?**
A: Equal objects must have equal hash codes. HashMap uses `hashCode` to select the bin array index, then `equals` to find the exact entry within the bin. If two objects are equal but have different hash codes, a lookup will probe the wrong bin and fail to find the key — even though the entry is there in a different bin. The map appears to contain entries it won't return, and `containsKey` returns `false` for a key you just put.

**[Mid] Q8. When would you use `TreeMap` over `HashMap`?**
A: When you need **sorted key order** or **range operations** — `firstKey()`, `lastKey()`, `subMap(from, to)`, `headMap(to)`, `tailMap(from)`, `floorKey()`, `ceilingKey()`. Example: implementing a leaderboard, a scheduling system, or a time-range cache. The O(log n) overhead is the cost of ordering.

**[Mid] Q9. What is `ConcurrentModificationException` and how do you avoid it?**
A: Thrown by fail-fast iterators when the collection's `modCount` changes during iteration (except via the iterator's own `remove()`). Avoid by: (1) using the iterator's `remove()` method; (2) using `removeIf()` (Java 8+, uses iterator internally); (3) iterating over a copy (`new ArrayList<>(original)`); (4) using `CopyOnWriteArrayList` for concurrent reads/writes; (5) using `ConcurrentHashMap.entrySet()` which is weakly consistent.

**[Mid] Q10. Why is `Hashtable` considered legacy and what replaces it?**
A: `Hashtable` was synchronised at every method with a global lock — every read and write blocks all threads. `ConcurrentHashMap` (Java 5+) uses CAS operations and per-bin locking (since Java 8: synchronized on the first node of each bin), allowing concurrent reads without locking and concurrent writes to different bins. Throughput is dramatically higher under contention. `Hashtable` also doesn't allow `null`; its `Enumeration`-based iteration is weaker than `Iterator`.

**[Senior] Q11. Describe the resize operation in HashMap and how to avoid it.**
A: When `size > capacity × loadFactor`, the internal array doubles (e.g., 16→32). All existing entries must be rehashed: for each entry, recompute `index = hash & (newCapacity - 1)`. Because capacity is a power of 2, each entry moves to either the same bin or `oldIndex + oldCapacity` (one bit shift), which is an optimisation Java uses to avoid recomputing hashes. Rehashing is O(n) and causes a latency spike. Avoid it by pre-sizing: `new HashMap<>(expectedEntries / 0.75 + 1)` or `HashMap.newHashMap(expectedEntries)` (Java 19+).

**[Senior] Q12. How does `ConcurrentHashMap` achieve thread safety without a global lock?**
A: In Java 8+: the table is a `volatile Node<K,V>[]`. For empty bins, insertion uses **CAS** (Compare-And-Swap — lock-free atomic operation). For non-empty bins, it `synchronized` on the head node of that specific bin. Reads (`get`) are non-blocking: they follow `volatile` reads on the node chain. The `size()` method uses a `baseCount` + `CounterCell[]` (striped counter) approach to avoid CAS contention on a single counter. Full table lock is only held during resize.

**[Senior] Q13. Explain the hashCode contract for mutable keys in a HashMap.**
A: If a mutable object is used as a `HashMap` key and its state — specifically the fields involved in `hashCode` computation — changes after insertion, the stored entry is now in the wrong bin. Any future `get`, `containsKey`, or `remove` with that key will look in the new-hash bin, find nothing, and fail silently. The entry is "lost" (it stays in the old bin, consuming memory). This is why effective Java items recommend using only immutable objects as HashMap keys.

**[Senior] Q14. What is an LRU cache and how do you implement one with `LinkedHashMap`?**
A: `LinkedHashMap` has an **access-order** mode (constructor flag `accessOrder = true`): on every `get` and `put`, the accessed entry moves to the tail of the internal doubly-linked list. Override `removeEldestEntry(eldest)` to return `true` when `size() > maxSize` — the map removes the least-recently-used head entry automatically.

```java
int MAX = 3;
Map<Integer, String> lru = new LinkedHashMap<>(MAX, 0.75f, true) {
    protected boolean removeEldestEntry(Map.Entry<Integer, String> eldest) {
        return size() > MAX;
    }
};
lru.put(1, "a"); lru.put(2, "b"); lru.put(3, "c");
lru.get(1);       // access 1 → moves to tail
lru.put(4, "d"); // triggers remove of eldest (2)
System.out.println(lru.keySet()); // [3, 1, 4]
```

**[Senior] Q15. What is the difference between `HashMap.size()` and iteration cost?**
A: `size()` is O(1) — stored as a field. Iterating all entries is O(n + capacity): the iterator must scan every slot of the internal array, including empty ones. With a large pre-allocated map that has few entries, iteration is slow relative to `size()`. This is why iterating a `HashMap` with high capacity and low fill feels slower than expected — and why `LinkedHashMap` has true O(n) iteration (it follows the doubly-linked list, skipping empty bins).

---

## 4. GOTCHAS & TRAPS

**Trap: Using a mutable object as a HashMap key.**
```java
List<Integer> key = new ArrayList<>(List.of(1, 2));
Map<List<Integer>, String> map = new HashMap<>();
map.put(key, "value");
key.add(3);                            // mutates the key
System.out.println(map.get(key));      // null — hash changed, entry is lost
```
The entry is still in the map consuming memory. It can never be retrieved or removed with normal operations. Always use immutable keys.

**Trap: "LinkedList is O(1) insert so it's better for frequent insertions."**
True in theory; false in practice for most n. CPU cache misses dominate. Benchmark before claiming. `ArrayList.add(0, element)` (O(n) shift) routinely beats `LinkedList.addFirst()` (O(1)) for n < ~1000 due to `System.arraycopy`'s vectorised memory moves.

**Trap: `ConcurrentHashMap` does not allow null keys or values.**
Many candidates know `HashMap` allows one null key. `ConcurrentHashMap` throws `NullPointerException` on null key or value — by design: a null return from `get()` would be ambiguous (key absent vs key mapped to null). This is a very common test question.

**Trap: `iterator.remove()` vs `collection.remove()` during iteration.**
```java
// WRONG — ConcurrentModificationException:
for (String s : list) {
    if (s.equals("x")) list.remove(s);
}
// RIGHT:
list.removeIf(s -> s.equals("x")); // Java 8+
// OR:
Iterator<String> it = list.iterator();
while (it.hasNext()) { if (it.next().equals("x")) it.remove(); }
```

**Trap: TreeMap with a Comparator that is inconsistent with equals.**
`TreeMap` uses its `Comparator` (or natural order) to determine equality for key lookup. If `comparator.compare(a, b) == 0` but `a.equals(b)` is `false`, then `TreeMap` treats `a` and `b` as the same key, but `HashSet` would treat them as different. Mixing these structures with the same key type produces inconsistent results.

**Trap: `fail-fast` is "guaranteed" to throw.**
The Java specification says `ConcurrentModificationException` is thrown on a "best-effort basis" — it is not guaranteed. Code that relies on the exception for correctness is broken; use explicit synchronisation or concurrent collections.

---

## 5. COMPARISON TABLES

### List Implementations

| Feature | `ArrayList` | `LinkedList` | `CopyOnWriteArrayList` |
|---|---|---|---|
| Backing | Dynamic array | Doubly-linked list | Array (copy on write) |
| Random access | O(1) | O(n) | O(1) |
| Insert at head | O(n) | O(1) | O(n) |
| Insert at tail | O(1) amort. | O(1) | O(n) |
| Memory per element | 4–8 bytes (ref) | 24 bytes (node) | 4–8 bytes |
| Thread-safe | No | No | Yes |
| Iterator | Fail-fast | Fail-fast | Snapshot (fail-safe) |

### Map Implementations

| Feature | `HashMap` | `LinkedHashMap` | `TreeMap` | `ConcurrentHashMap` |
|---|---|---|---|---|
| Order | None | Insertion/access | Sorted | None |
| Thread-safe | No | No | No | Yes |
| Null key | 1 | 1 | No | No |
| get/put | O(1) avg | O(1) avg | O(log n) | O(1) avg |
| Range ops | No | No | Yes | No |
| Iterator | Fail-fast | Fail-fast | Fail-fast | Weakly consistent |

### Fail-Fast vs Fail-Safe

| Aspect | Fail-Fast | Fail-Safe / Weakly Consistent |
|---|---|---|
| Exception on modify | `ConcurrentModificationException` | None |
| Operates on | Original collection | Snapshot or tolerates change |
| Reflects mutations | Throws instead | May or may not |
| Examples | `ArrayList`, `HashMap` iterators | `CopyOnWriteArrayList`, `ConcurrentHashMap` |
| Overhead | Low (modCount check) | Higher (copy or locking) |

---

## 6. CODE SNIPPETS

### hashCode/equals contract — correct implementation

```java
import java.util.Objects;

public final class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() {
        return Objects.hash(x, y); // consistent with equals
    }
}

Set<Point> set = new HashSet<>();
set.add(new Point(1, 2));
System.out.println(set.contains(new Point(1, 2))); // true
System.out.println(set.contains(new Point(1, 3))); // false
```

### HashMap pre-sizing to avoid rehash

```java
// Without pre-sizing: rehashes at 12, 24, 48... entries
Map<String, Integer> bad = new HashMap<>();

// With pre-sizing: no rehash for up to 1000 entries
int expected = 1000;
Map<String, Integer> good = new HashMap<>((int)(expected / 0.75) + 1);
// capacity = 1334, threshold = 1334 * 0.75 = 1000 — no resize until entry 1001
```

### Treeification and collision demonstration

```java
// Adversarial keys: all hash to same bucket (not recommended in real code)
record BadKey(int id) {
    @Override public int hashCode() { return 42; } // all same bucket!
    @Override public boolean equals(Object o) {
        return o instanceof BadKey bk && id == bk.id;
    }
}

Map<BadKey, String> map = new HashMap<>();
for (int i = 0; i < 12; i++) map.put(new BadKey(i), "v" + i);
// Bins 0–11 all hash to bucket 42 % 16
// After 8 entries in that bin → treeified to red-black tree (O(log n))
map.get(new BadKey(7)); // still works, now O(log n) in that bin
System.out.println(map.size()); // 12
```

### ConcurrentHashMap null trap

```java
Map<String, String> chm = new ConcurrentHashMap<>();
chm.put("key", "value");
// chm.put(null, "v");    // NullPointerException — null key not allowed
// chm.put("k", null);    // NullPointerException — null value not allowed

// Safe null-value pattern:
String result = chm.getOrDefault("missing", "default");
System.out.println(result); // default
```

### TreeMap range query

```java
TreeMap<Integer, String> scores = new TreeMap<>();
scores.put(10, "D"); scores.put(50, "C"); scores.put(70, "B"); scores.put(90, "A");

System.out.println(scores.floorKey(65));           // 50 — largest key ≤ 65
System.out.println(scores.ceilingKey(65));         // 70 — smallest key ≥ 65
System.out.println(scores.subMap(50, true, 90, false)); // {50=C, 70=B}
System.out.println(scores.headMap(70));            // {10=D, 50=C}
```

### Fail-fast iterator trap and fix

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c", "b"));

// WRONG:
// for (String s : list) if (s.equals("b")) list.remove(s); // ConcurrentModificationException

// CORRECT option 1 — removeIf (Java 8+):
list.removeIf("b"::equals);
System.out.println(list); // [a, c]

// CORRECT option 2 — explicit iterator:
List<String> list2 = new ArrayList<>(List.of("a", "b", "c", "b"));
Iterator<String> it = list2.iterator();
while (it.hasNext()) { if (it.next().equals("b")) it.remove(); }
System.out.println(list2); // [a, c]
```

---

## 7. RED FLAGS

**Red flag: "I use LinkedList when I need fast insertion."**
Without qualification this is wrong. Fast at which position? Head/tail insertions are O(1) but cache-unfriendly. Mid-list insertions still require O(n) traversal to find the index. The correct nuanced answer: "LinkedList's main value is as a Deque — I'd actually use ArrayDeque for that."

**Red flag: "ConcurrentHashMap is just a synchronized HashMap."**
This conflates it with `Hashtable` or `Collections.synchronizedMap()`. `ConcurrentHashMap` uses lock striping (per-bin locks + CAS), reads are non-blocking, and it has no global lock. A candidate who doesn't know this cannot design concurrent data layers.

**Red flag: Saying `HashMap` is O(1) always.**
O(1) is average-case assuming a good hash function. Worst case is O(n) (all keys hash to the same bin, pre-Java 8) or O(log n) (treeified bin, Java 8+). Interviewers at senior level expect this nuance.

**Red flag: Not knowing the treeification threshold.**
8 entries per bin triggers treeification; 6 entries triggers de-treeification. These are hardcoded constants in `HashMap.java`. Not knowing them (or the load factor 0.75) for a senior Java role signals shallow JDK knowledge.

**Red flag: "I'd use Hashtable for thread safety."**
`Hashtable` is a global-lock relic. For concurrent access use `ConcurrentHashMap`. For a case requiring a synchronized view of an existing map, `Collections.synchronizedMap()` exists but is still coarse-grained. A senior candidate should know all three options and recommend `ConcurrentHashMap`.

**Red flag: Iterating a Map and removing entries with `map.remove()` in a for-each loop.**
```java
// WRONG — CME:
for (Map.Entry<K,V> e : map.entrySet()) { if (condition) map.remove(e.getKey()); }
// RIGHT:
map.entrySet().removeIf(e -> condition(e));
```
If a candidate writes the wrong version in a coding round without catching themselves, it signals they've never debugged a CME in production.

---

## 8. CHEAT SHEET

```
LIST:
  ArrayList   = array, O(1) get, O(1) amort add-tail, O(n) mid-insert, NOT thread-safe
  LinkedList  = doubly-linked, O(1) head/tail, O(n) index, cache-unfriendly → rarely right
  ArrayDeque  = preferred stack/queue, O(1) both ends, beats LinkedList

SET:
  HashSet     = backed by HashMap, O(1) avg, no order
  LinkedHashSet = insertion order, O(1) avg
  TreeSet     = red-black tree, O(log n), sorted

MAP:
  HashMap     = capacity 16, load factor 0.75, resize at size > cap*LF
                hash → bin → linked list → tree at 8 entries
                1 null key OK, null values OK
  Hashtable   = global lock, NO null keys/values, LEGACY → don't use
  ConcurrentHashMap = per-bin lock + CAS, no global lock, NO null keys/values
  LinkedHashMap = insertion or access order (LRU), O(1) avg
  TreeMap     = red-black tree, O(log n), sorted keys, range ops

HASHCODE/EQUALS:
  a.equals(b) → a.hashCode() == b.hashCode()  [mandatory]
  a.hashCode()==b.hashCode() → a.equals(b)?    [not required]
  NEVER mutate HashMap keys after insertion

TREEIFICATION: bin list → tree at 8 entries; tree → list at 6 entries

ITERATOR:
  Fail-fast   = modCount check, CME if modified externally (java.util.*)
  Fail-safe   = snapshot / no-CME (java.util.concurrent.*)

COMPLEXITY (avg):
  ArrayList get: O(1)    HashMap get: O(1)    TreeMap get: O(log n)
  ArrayList add-tail: O(1) amort
  ArrayList add-mid:  O(n)
```

---

## 9. RAPID-FIRE

1. **Q: Default capacity of HashMap?** A: 16.
2. **Q: Default load factor of HashMap?** A: 0.75.
3. **Q: At how many entries does a HashMap bin treeify?** A: 8.
4. **Q: At how many entries does a tree bin de-treeify?** A: 6.
5. **Q: Can ConcurrentHashMap have null keys?** A: No — throws NullPointerException.
6. **Q: Does ConcurrentHashMap use a global lock?** A: No — per-bin locking plus CAS.
7. **Q: What iterator behaviour does ArrayList have?** A: Fail-fast (throws ConcurrentModificationException on external modification).
8. **Q: Which Map preserves insertion order?** A: LinkedHashMap.
9. **Q: Which Map keeps keys sorted?** A: TreeMap.
10. **Q: Why is LinkedList rarely the right choice for a List?** A: Cache-unfriendly node allocation; O(n) random access; higher per-element memory overhead.
11. **Q: What backs a HashSet internally?** A: A HashMap (elements are keys, a dummy Object is the value).
12. **Q: If two objects are equal, must their hashCodes be equal?** A: Yes — required by contract.
13. **Q: If two objects have the same hashCode, are they equal?** A: Not necessarily — hash collisions are allowed.
14. **Q: What replaces Hashtable?** A: ConcurrentHashMap for concurrent use; plain HashMap for single-threaded.
15. **Q: How do you safely remove elements while iterating a List?** A: Use `iterator.remove()` or `list.removeIf(predicate)`.
