# Module 02 — Object-Oriented Programming

---

## 1. CORE REFRESHER

### The Four Pillars

**Encapsulation** — bundling data (fields) and the behaviour that operates on it (methods) inside a class, and restricting direct access to internal state via access modifiers. The field is private; the contract is the public API. Benefit: you can change the implementation without breaking callers.

**Abstraction** — exposing *what* an object does, hiding *how* it does it. Achieved via interfaces and abstract classes. A `PaymentProcessor` interface exposes `charge(amount)` without revealing whether it calls Stripe, PayPal, or a bank API.

**Inheritance** — a subclass acquires the state and behaviour of its parent, enabling code reuse and IS-A modelling. Java supports single-class inheritance; a class can extend exactly one parent (`extends Object` implicitly if nothing else specified).

**Polymorphism** — the same interface used to refer to objects of different concrete types; the correct method is selected at runtime. Enables the Open/Closed principle: add new behaviour by adding new types, not modifying existing code.

**Abstraction vs Encapsulation — the confusion**: Encapsulation is a *mechanism* (hiding implementation details behind an API using access modifiers). Abstraction is a *concept* (what the object does, not how). You use encapsulation to *achieve* abstraction. An interface is pure abstraction; `private` fields are encapsulation.

### Overloading vs Overriding

**Overloading** (ad-hoc polymorphism, compile-time dispatch):
- Same method name, different parameter list (type, number, or order of types).
- Resolved at **compile time** based on the *declared* (static) type of the reference.
- Return type alone cannot differentiate overloads.
- `@Override` annotation does NOT apply.

**Overriding** (subtype polymorphism, runtime dispatch):
- Same method name, same parameter list, same or covariant return type, in a subclass.
- Resolved at **runtime** via the vtable (virtual method table) based on the *actual* (dynamic) type of the object.
- Access modifier can be widened (not narrowed); checked exceptions can be narrowed (not broadened).
- Mark with `@Override` — the compiler catches mistakes.
- `static`, `final`, and `private` methods cannot be overridden (they're not virtual).

```java
class Printer {
    void print(String s)  { System.out.println("String: " + s); }
    void print(int n)     { System.out.println("int: " + n);    } // overload
}
class ColorPrinter extends Printer {
    @Override
    void print(String s)  { System.out.println("COLOR: " + s); } // override
}

Printer p = new ColorPrinter();
p.print("hello"); // COLOR: hello  — runtime dispatch (override)
p.print(42);      // int: 42       — resolved at compile time (overload on Printer)
```

### Interface vs Abstract Class

**Abstract class**:
- Can have state (instance fields), constructors, concrete methods, and abstract methods.
- A class can extend exactly **one** abstract class.
- Use when: you have a partial implementation to share + an IS-A relationship + shared mutable state makes sense.
- Example: `HttpServlet` provides lifecycle scaffolding; subclasses implement `doGet`/`doPost`.

**Interface** (Java 8+):
- Can have: abstract methods, `default` (concrete) methods, `static` methods, `private` methods (Java 9+).
- Cannot have instance state (only `public static final` constants).
- A class can implement **multiple** interfaces.
- Use when: you're defining a capability/contract that unrelated classes can share, or when you want maximum flexibility and multiple-type inheritance.
- Example: `Serializable`, `Comparable<T>`, `Runnable`, `AutoCloseable`.

**Decision rule**: If you need shared state or partial implementation, lean toward abstract class. If you need a contract that diverse, unrelated types can satisfy, use interface. When in doubt in modern Java, prefer interface — you can evolve it with `default` methods without breaking implementors.

| | Abstract Class | Interface |
|---|---|---|
| Instance fields | Yes | No (constants only) |
| Constructors | Yes | No |
| Multiple inheritance | No (one parent) | Yes (many interfaces) |
| Concrete methods | Yes | Yes (via `default`) |
| Access modifiers on methods | Any | `public` / `private` only |

### Composition vs Inheritance — "Favour Composition"

**Inheritance** creates tight coupling: the subclass depends on every implementation detail of the parent. Changes to the parent silently break the child (the *fragile base class problem*). It also forces an IS-A relationship for code-reuse purposes, which is often not semantically correct.

**Composition** — "has-a" — gives a class a reference to another object and delegates work to it. The composed object can be swapped (polymorphically or via injection). Coupling is only to the composed object's interface.

```java
// Inheritance (tight coupling):
class Stack<T> extends ArrayList<T> {
    // Inherits removeIf, set, add(index,elem) — semantically wrong for a stack
}

// Composition (loose coupling):
class Stack<T> {
    private final Deque<T> storage = new ArrayDeque<>();
    public void push(T item) { storage.push(item); }
    public T    pop()        { return storage.pop(); }
    // Only exposes the stack interface
}
```

"Favour composition over inheritance" (GoF, *Effective Java* Item 18) because:
1. You control the API surface — no unwanted method inheritance.
2. You can change the implementation at runtime (strategy pattern).
3. Changes to the delegate don't silently break your class.
4. You avoid the fragile base class problem.

### SOLID Principles

**S — Single Responsibility Principle**: A class should have one reason to change.
Real example: Separate `OrderService` (business logic) from `OrderRepository` (persistence) from `OrderEmailNotifier` (notification). Bundling all three creates a class that must change whenever business rules, DB schema, *or* email templates change.

**O — Open/Closed Principle**: Open for extension, closed for modification.
Real example: A `DiscountCalculator` using a strategy interface `DiscountPolicy` — adding a new discount type means adding a new `DiscountPolicy` implementation, not editing `DiscountCalculator`. No existing tests break.

**L — Liskov Substitution Principle**: Subtypes must be substitutable for their base type without altering program correctness.
Real example: If `Rectangle` has `setWidth`/`setHeight`, a `Square` subclass that enforces `width == height` violates LSP — code that sets width to 5 and height to 10 expecting area 50 will get 100 with a `Square`. The `Square`-IS-A-`Rectangle` inheritance is wrong; they should both implement a `Shape` interface.

**I — Interface Segregation Principle**: Clients should not be forced to depend on methods they don't use.
Real example: Instead of a fat `UserManager` interface with `createUser`, `deleteUser`, `getUserProfile`, `resetPassword`, `auditUser` — split into `UserCreationService`, `UserProfileService`, `UserSecurityService`. A read-only consumer doesn't need to depend on mutation methods.

**D — Dependency Inversion Principle**: High-level modules should not depend on low-level modules; both should depend on abstractions.
Real example: `OrderService` depends on `PaymentGateway` (interface), not `StripePaymentGateway` (concrete class). Spring's dependency injection wires the concrete class at runtime. Swapping to `PayPalPaymentGateway` requires no change to `OrderService`.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**Encapsulation vs Abstraction**
"Encapsulation is the mechanism — hiding fields behind private access and exposing a clean public API. Abstraction is the concept — defining *what* a thing does without committing to *how*. Encapsulation is how we implement abstraction: by hiding the internals, we force callers to think in terms of the interface, not the implementation."

**Overloading vs Overriding**
"Overloading is resolved by the compiler at compile time based on the parameter types you write — it's just multiple methods with the same name. Overriding is resolved at runtime based on the actual type of the object — the JVM looks up the vtable. The annotation @Override protects you; if the signature doesn't match, you get a compile error rather than silently creating a new overload."

**Interface vs Abstract Class**
"I reach for an interface when I'm defining a capability that unrelated types might share — like `Comparable` or `AutoCloseable`. I reach for an abstract class when I have real shared implementation or state that subclasses need to inherit. In modern Java I default to interfaces because `default` methods let you evolve the contract without breaking implementors."

**Composition vs Inheritance**
"Inheritance gives you the parent's entire implementation whether you want it or not. That's the fragile base class problem — a change upstream silently breaks you. Composition lets you take exactly the behaviour you need, hide everything else, and swap implementations at runtime. Effective Java says favour composition, and I follow that: I only use inheritance when the IS-A relationship is genuinely true and stable."

**SOLID in one sentence each**
- S: One class, one reason to change.
- O: Add features by adding code, not editing existing code.
- L: Subtypes must honour the contracts callers rely on.
- I: Don't make a client depend on a method it will never call.
- D: Depend on the interface, not the concrete class; let a container wire the implementation.

---

## 3. INTERVIEW Q&A

**[Junior] Q1. What are the four pillars of OOP?**
A: Encapsulation (hide state, expose behaviour), Abstraction (model what, hide how), Inheritance (IS-A hierarchy, code reuse), Polymorphism (same interface, different implementations resolved at runtime). Every answer should include a concrete one-line example for at least two of them.

**[Junior] Q2. What is the difference between overloading and overriding?**
A: Overloading = same name, different parameter list, resolved at compile time. Overriding = same name + same signature in a subclass, resolved at runtime via virtual dispatch. `@Override` enforces the contract at compile time. Static/final/private methods can be overloaded but not overridden.

**[Junior] Q3. Can an interface have concrete method implementations?**
A: Yes, since Java 8, via `default` methods. This allows adding new methods to interfaces without breaking existing implementors. Java 9 also added `private` interface methods to share utility code between default methods. Interfaces still cannot have instance fields or constructors.

**[Junior] Q4. What does `@Override` actually do?**
A: It's a compiler annotation that instructs `javac` to verify that the annotated method genuinely overrides a method in a superclass or interface. If the signature doesn't match — e.g., you accidentally overloaded instead of overriding — it's a compile error. Without `@Override` the mistake compiles silently as a new overload.

**[Junior] Q5. What is an abstract class?**
A: A class declared `abstract` that cannot be instantiated directly. It can have abstract methods (no body, must be implemented by concrete subclasses) and concrete methods. It models an incomplete type that subclasses complete. Example: `AbstractList<E>` implements most of `List<E>` and leaves `get(int)` and `size()` abstract.

**[Mid] Q6. Why does the Liskov Substitution Principle matter in practice?**
A: LSP ensures that code written against a base type (or interface) works correctly with any subtype, without needing `instanceof` checks or casts. Violating it — like `Square` overriding `Rectangle.setWidth` in a way that changes height — forces callers to know about the concrete type, destroying polymorphism and making extension impossible without modifying existing code.

**[Mid] Q7. When would you choose composition over inheritance?**
A: Almost always for code reuse. Use inheritance only when a genuine, stable IS-A relationship exists and you want to participate in the parent's polymorphic hierarchy. Use composition when you want to reuse logic from another class without exposing its entire API, when the delegate might change, or when multiple-inheritance of behaviour is needed (a class can compose many objects; it can only extend one class).

**[Mid] Q8. Explain the Dependency Inversion Principle and how Spring Boot implements it.**
A: High-level modules (business logic) should depend on abstractions (interfaces), not concrete implementations. Spring's IoC container wires the concrete implementation at startup based on configuration or classpath scanning. `OrderService` declares `private final PaymentGateway gateway` — the concrete `StripeGateway` is injected by Spring. Swapping implementations requires changing a `@Bean` or `@Profile`, not touching `OrderService`.

**[Mid] Q9. What is the fragile base class problem?**
A: When a subclass inherits the implementation of a parent, it becomes coupled to every implementation detail — not just the declared contract. A parent class change (e.g., an optimised method that internally calls a method the subclass overrides) can silently break the subclass. This is why Joshua Bloch says: if you're not designing for inheritance, prohibit it with `final`.

**[Mid] Q10. Can you override a static method?**
A: No. Static methods belong to the class, not the instance; they are not virtual. If a subclass declares a static method with the same signature, it *hides* the parent's method, not overrides it. The resolution is compile-time based on the declared type. `@Override` on a static method is a compile error.

**[Senior] Q11. How would you model a coffee machine using OOP? Talk me through your design.**
A: Start by identifying abstractions: `Beverage` (what gets produced), `Ingredient` (water, milk, coffee), `BrewingUnit` (behaviour). Use an interface `BeverageRecipe` with `List<Ingredient> getIngredients()` and `Beverage brew(BrewingUnit)`. Concrete implementations: `EspressoRecipe`, `LatteRecipe`. A `CoffeeMachine` composes a `BrewingUnit` and a `RecipeRegistry`. Adding a new beverage = new class implementing `BeverageRecipe`; `CoffeeMachine` is untouched (OCP). Show SOLID: SRP (machine orchestrates, recipes define, unit brews), OCP (new recipes without modifying machine), DIP (machine depends on `BeverageRecipe` interface, not concrete classes).

**[Senior] Q12. What is the difference between static and dynamic dispatch in Java?**
A: Static dispatch = compile time. Used for overloaded methods, static methods, and constructors — the compiler selects the method based on the declared type. Dynamic dispatch = runtime. Used for overridden instance methods — the JVM selects the method based on the actual type of the object via the vtable. Double dispatch (Visitor pattern) simulates selecting based on the types of two objects by using two levels of virtual dispatch.

**[Senior] Q13. How does Java achieve polymorphism under the hood?**
A: Each class has a **vtable** (virtual method table) — an array of method pointers for overridable methods. Each object instance holds a pointer to its class's vtable. When an overridden method is called on a reference, the JVM follows the vtable pointer to find the actual method to execute. Final methods, static methods, and private methods are excluded from the vtable (they use direct invocation). The JIT can *devirtualise* calls when it proves only one implementation exists, inlining the call for maximum performance.

**[Senior] Q14. Explain interface default methods and the diamond problem.**
A: If two interfaces provide `default` methods with the same signature, a class implementing both gets a compile error: it must explicitly override the method and can call either parent's default with `InterfaceA.super.methodName()`. This is the "diamond problem" for interfaces. Java sidesteps the full diamond problem because interfaces cannot have state, so only behaviour is ambiguous — and the compiler forces you to resolve it explicitly.

**[Senior] Q15. What are the practical risks of deep inheritance hierarchies?**
A: (1) Fragile base class — changes propagate unexpectedly. (2) Tight coupling to parent internals. (3) Hard to read: understanding a class requires reading all its ancestors. (4) Difficult to test: can't easily substitute the parent. (5) Violates ISP if the hierarchy forces unrelated methods. (6) Makes refactoring expensive — moving a method up or down requires verifying all descendants. Prefer flat hierarchies (at most two levels) plus composition.

---

## 4. GOTCHAS & TRAPS

**Trap: "Polymorphism is about overloading."**
Overloading is *compile-time* and is not polymorphism in the OOP sense. Interviewers are probing for runtime/subtype polymorphism (vtable dispatch). Overloading is sometimes called ad-hoc polymorphism but mention that qualification.

**Trap: Overriding with a covariant return type.**
```java
class Animal { Animal create() { return new Animal(); } }
class Dog extends Animal {
    @Override Dog create() { return new Dog(); } // Valid: Dog IS-A Animal (covariant)
}
```
Many candidates think the return type must be identical. Covariant return types (subtype returns) are valid since Java 5.

**Trap: Can you override a `private` method?**
No. Private methods are not inherited; they are not in the vtable. Declaring the same signature in a subclass creates a *new* private method, not an override. `@Override` on a private method is a compile error.

**Trap: Interface vs abstract class for a template method pattern.**
A `default` method in an interface can implement the template method pattern, but abstract classes are more natural when you need protected helper methods with access to instance state. The interview expects you to articulate the trade-off, not just say "both work."

**Trap: "Composition means aggregation."**
Composition (object creates and owns a collaborator — lifecycle tied) vs Aggregation (object holds a reference to a collaborator it doesn't own — lifecycle independent). Both are "has-a" but the ownership semantics differ. UML distinguishes them with a filled vs hollow diamond. Many candidates conflate them.

**Trap: Calling `this()` or `super()` in constructors.**
`super()` must be the first statement in a constructor. If you don't write it, the compiler inserts `super()` implicitly (the no-arg parent constructor). If the parent has no no-arg constructor, you must explicitly call the right parent constructor or the code won't compile.

---

## 5. COMPARISON TABLES

### Overloading vs Overriding

| Aspect | Overloading | Overriding |
|---|---|---|
| Resolution time | Compile time | Runtime |
| Parameter list | Must differ | Must be identical |
| Return type | Can differ (not alone) | Same or covariant |
| Access modifier | Can differ freely | Can only be widened |
| `@Override` | Not applicable | Recommended (enforced) |
| Static methods | Can be overloaded | Cannot be overridden (hidden) |
| Inheritance | Not required | Required |

### Interface vs Abstract Class

| Feature | Interface | Abstract Class |
|---|---|---|
| Instance fields | No | Yes |
| Constructors | No | Yes |
| Multiple inheritance | Yes (many) | No (one) |
| Default methods | Yes (Java 8+) | N/A — just concrete methods |
| Access on methods | public / private | Any |
| Use when | Capability contract, unrelated types | Partial implementation, shared state |

### Composition vs Inheritance

| Aspect | Inheritance | Composition |
|---|---|---|
| Relationship | IS-A | HAS-A |
| Coupling | Tight (to implementation) | Loose (to interface) |
| Flexibility | Fixed at compile time | Swappable at runtime |
| API exposure | Inherits everything | You choose what to expose |
| Multiple sources | One parent only | Compose many objects |
| Fragile base class | Yes | No |

### SOLID — One-Line Summary

| Principle | Key idea | Violation smell |
|---|---|---|
| SRP | One reason to change | God class, mixed concerns |
| OCP | Extend without modifying | `switch` on type, `instanceof` chains |
| LSP | Subtypes honour base contracts | Subclass throws where parent didn't; restricts behaviour |
| ISP | Small, focused interfaces | Fat interface; methods that throw `UnsupportedOperationException` |
| DIP | Depend on abstractions | `new ConcreteImpl()` deep in business logic |

---

## 6. CODE SNIPPETS

### Overloading vs Overriding — compile-time vs runtime dispatch

```java
class Base {
    void show(Object o) { System.out.println("Base.show(Object)"); }
    void show(String s) { System.out.println("Base.show(String)"); } // overload
}
class Child extends Base {
    @Override
    void show(Object o) { System.out.println("Child.show(Object)"); } // override
}

Base b = new Child();
b.show(new Object()); // Child.show(Object)  — runtime dispatch (override)
b.show("hello");      // Base.show(String)   — compile-time dispatch (overload, declared type is Base)
// If b were declared as Child: Child.show(Object) for Object, Base.show(String) for String
```

### Interface default method diamond resolution

```java
interface A { default String greet() { return "Hello from A"; } }
interface B { default String greet() { return "Hello from B"; } }

class C implements A, B {
    @Override
    public String greet() {
        return A.super.greet() + " + " + B.super.greet(); // explicit resolution required
    }
}
// new C().greet() → "Hello from A + Hello from B"
```

### Composition — strategy pattern (favoured over inheritance)

```java
@FunctionalInterface
interface DiscountPolicy {
    double apply(double price);
}

class OrderService {
    private final DiscountPolicy discountPolicy;

    OrderService(DiscountPolicy discountPolicy) {
        this.discountPolicy = discountPolicy;
    }

    double finalPrice(double price) {
        return discountPolicy.apply(price);
    }
}

var service = new OrderService(price -> price * 0.9);  // 10% off
System.out.println(service.finalPrice(100.0));         // 90.0
```

### SOLID — DIP with Spring Boot 3

```java
// Abstraction
public interface PaymentGateway {
    PaymentResult charge(Money amount);
}

// Low-level detail
@Component
@Profile("stripe")
public class StripeGateway implements PaymentGateway {
    @Override
    public PaymentResult charge(Money amount) { /* Stripe API */ return PaymentResult.success(); }
}

// High-level module — depends on abstraction only
@Service
public class OrderService {
    private final PaymentGateway paymentGateway; // injected by Spring

    public OrderService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }

    public void placeOrder(Order order) {
        paymentGateway.charge(order.total()); // Works with any PaymentGateway impl
    }
}
// Swap @Profile("stripe") → @Profile("paypal") in config; OrderService unchanged
```

### LSP violation — Square extends Rectangle

```java
class Rectangle {
    int width, height;
    void setWidth(int w)  { this.width  = w; }
    void setHeight(int h) { this.height = h; }
    int area() { return width * height; }
}

class Square extends Rectangle {           // LSP VIOLATION
    @Override void setWidth(int w)  { width = height = w; }
    @Override void setHeight(int h) { width = height = h; }
}

Rectangle r = new Square();
r.setWidth(5);
r.setHeight(10);
System.out.println(r.area()); // 100, NOT 50 — caller assumption violated
```

---

## 7. RED FLAGS

**Red flag: "The four pillars are classes, objects, methods, and constructors."**
Those are language features, not OOP principles. Demonstrates rote repetition without understanding. The four pillars are Encapsulation, Abstraction, Inheritance, Polymorphism — and the candidate should be able to say why each matters.

**Red flag: Confusing overloading with overriding.**
"Overriding is when you have the same method name" — insufficient. Not distinguishing compile-time from runtime resolution is a serious gap. Any senior candidate who cannot name `@Override` and explain why it prevents bugs is weak on fundamentals.

**Red flag: "Always use inheritance for code reuse."**
This is the fragile base class trap. The correct answer is to prefer composition, cite Effective Java or the GoF principle, and explain *why*: tight coupling, fragile base class, inability to inherit from multiple sources.

**Red flag: Saying `default` interface methods were added in Java 11.**
They were added in **Java 8**. Off-by-three-versions on a headline feature is a red flag on whether the candidate tracks language evolution.

**Red flag: Describing SOLID as "just design patterns."**
SOLID is a set of *design principles*, not patterns (which are GoF/solutions to recurring problems). Conflating them suggests the candidate has heard the terms but hasn't applied them.

**Red flag: Not being able to explain a Liskov violation with a concrete example.**
LSP is the hardest of the five to articulate. Candidates who just say "subtypes should be replaceable" without an example like `Square/Rectangle` or a real-world one from their own code are demonstrating surface-level knowledge.

---

## 8. CHEAT SHEET

```
4 PILLARS:
  Encapsulation = hide state, expose API (private fields, public methods)
  Abstraction   = what, not how (interface / abstract class)
  Inheritance   = IS-A, extends one class, reuses state+behaviour
  Polymorphism  = same ref, different runtime type, vtable dispatch

OVERLOADING  = compile-time, different params, same class
OVERRIDING   = runtime, same signature, subclass, @Override

INTERFACE vs ABSTRACT CLASS:
  Interface:       no state, no constructors, multiple, default methods (Java 8+)
  Abstract class:  state OK, constructors, single, concrete + abstract methods
  Rule: prefer interface; use abstract when partial impl + shared state needed

COMPOSITION > INHERITANCE:
  Inheritance = tight coupling, fragile base class, single parent
  Composition = loose coupling, swappable, multiple collaborators

SOLID:
  S = one reason to change
  O = extend (new class) not modify (existing code)
  L = subtype honours base type's contract
  I = small interfaces, no forced dependencies
  D = depend on abstractions; DI framework wires the impl

STATIC dispatch: overloads, static methods → compile time
DYNAMIC dispatch: overridden instance methods → runtime via vtable

CANNOT override: private, static, final methods
COVARIANT return: subtype can return narrower type (valid override, Java 5+)
super() call: must be first line in constructor
```

---

## 9. RAPID-FIRE

1. **Q: What is encapsulation in one sentence?** A: Hiding internal state and exposing behaviour through a controlled public API.
2. **Q: Overloading — compile time or runtime?** A: Compile time.
3. **Q: Overriding — compile time or runtime?** A: Runtime (virtual dispatch via vtable).
4. **Q: Can a class implement multiple interfaces?** A: Yes.
5. **Q: Can a class extend multiple classes?** A: No — single inheritance only.
6. **Q: Can an interface have a constructor?** A: No.
7. **Q: Can you override a `static` method?** A: No — you hide it. `@Override` is a compile error on a static method.
8. **Q: What is the fragile base class problem?** A: Changes to a parent class silently break subclasses that depend on its implementation details.
9. **Q: Which SOLID principle does Spring's DI primarily implement?** A: Dependency Inversion (D).
10. **Q: What does `@Override` catch?** A: A mismatch in method signature — prevents accidentally creating an overload instead of an override.
11. **Q: Interface `default` methods were added in which Java version?** A: Java 8.
12. **Q: Give one reason to prefer composition over inheritance.** A: Loose coupling — you only expose the API you choose, and the implementation can be swapped at runtime.
13. **Q: What is covariant return type?** A: An overriding method returns a subtype of the parent's return type — valid since Java 5.
14. **Q: What does LSP say about exceptions?** A: An overriding method cannot throw new or broader checked exceptions than the parent declares.
15. **Q: What is the diamond problem in Java interfaces?** A: Two interfaces define the same `default` method; the implementing class must explicitly resolve which to use with `InterfaceX.super.method()`.
