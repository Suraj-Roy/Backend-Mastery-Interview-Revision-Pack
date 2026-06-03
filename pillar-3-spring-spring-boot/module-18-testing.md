# Module 18 — Testing (Spring Boot)

---

## 1. CORE REFRESHER

**The Test Pyramid**
The test pyramid describes the relative count and granularity of tests:

```
       /\
      /  \      E2E / Integration (few, slow, high confidence)
     /    \
    /------\    Slice / Component tests (moderate, medium speed)
   /        \
  /----------\  Unit tests (many, fast, isolated)
```

- **Unit tests**: test a single class in isolation; all dependencies mocked. Milliseconds each. The bulk of your suite.
- **Integration / slice tests**: test a component with its real collaborators (DB, HTTP layer). Seconds each.
- **End-to-end tests**: test the full system. Slowest; fewest. Expensive to maintain.

The pyramid inverts in poorly-maintained codebases (many slow E2E tests, few unit tests) — the "ice cream cone" anti-pattern. Goal: fast feedback from a large unit test base, with selective integration coverage for critical paths.

**JUnit 5 Essentials**
JUnit 5 = JUnit Platform + JUnit Jupiter (API) + JUnit Vintage (JUnit 3/4 runner).

Key annotations:
- `@Test` — marks a test method.
- `@BeforeEach` / `@AfterEach` — setup/teardown per test method.
- `@BeforeAll` / `@AfterAll` — once per test class; method must be `static` unless `@TestInstance(PER_CLASS)`.
- `@ParameterizedTest` + `@ValueSource` / `@CsvSource` / `@MethodSource` — data-driven tests.
- `@ExtendWith(MockitoExtension.class)` — integrates Mockito into JUnit 5 without `@RunWith`.
- `@Nested` — inner classes for grouping related tests; shares outer class setup.
- `@DisplayName("...")` — human-readable test name in reports.
- `@Disabled` — skip a test with a reason.
- `@TempDir` — injects a temporary directory, cleaned up after the test.

Assertions: `assertEquals`, `assertThrows`, `assertAll`, `assertThat` (from AssertJ, preferred for readability).

AssertJ over JUnit assertions: `assertThat(result).isEqualTo(expected)` vs `assertEquals(expected, actual)` — AssertJ produces better failure messages and is more fluent.

**Mockito — Mock vs Spy**
- **Mock** (`@Mock` / `Mockito.mock()`): a completely fake object; all methods return default values (`null`, `0`, `false`, empty collections) unless stubbed. Use for dependencies you want to control fully.
- **Spy** (`@Spy` / `Mockito.spy()`): a partial mock wrapping a real object; real methods are called unless overridden with `doReturn`. Use when you want to verify interactions on a real object or stub only a few methods.

Common operations:
```java
when(mock.method(arg)).thenReturn(value);         // stub
when(mock.method(arg)).thenThrow(new Exception()); // throw
verify(mock).method(arg);                          // verify called once
verify(mock, times(2)).method(any());              // verify N times
verify(mock, never()).method(any());               // verify never called
verifyNoMoreInteractions(mock);                    // no other calls
```

**Argument Captors**
When you need to assert on the argument passed to a mock (not just verify it was called):
```java
ArgumentCaptor<Order> captor = ArgumentCaptor.forClass(Order.class);
verify(orderRepository).save(captor.capture());
Order savedOrder = captor.getValue();
assertThat(savedOrder.getStatus()).isEqualTo(OrderStatus.PENDING);
```

**What to mock — the decision rule**
Mock infrastructure that has side effects (DB, HTTP calls, queues, email) and external dependencies you do not own. Do not mock: value objects, entities, simple utility classes, the class under test itself. A test that mocks everything except the class under test ensures the class's logic is isolated. If you need to write 15 when() stubs, the class likely has too many dependencies (design smell).

---

**Spring Test Slice Annotations — what each loads**

`@SpringBootTest`:
- Loads the **full** application context — all beans, auto-configurations, embedded server if configured.
- Slowest; use sparingly for true integration tests that need the whole system.
- With `webEnvironment = RANDOM_PORT`: starts a real embedded Tomcat; use `TestRestTemplate` or `WebTestClient`.
- With `webEnvironment = MOCK` (default): loads the context with a mock servlet environment; use `MockMvc`.

`@WebMvcTest(ControllerClass.class)`:
- Loads **only the web layer**: controllers, `@ControllerAdvice`, filters, `WebMvcConfigurer`.
- Does **not** load: services, repositories, `@Component`, `@Service`, `@Repository` beans.
- All service dependencies must be `@MockBean`.
- Use `MockMvc` for requests. Fast — just the HTTP layer.

`@DataJpaTest`:
- Loads **only JPA-related beans**: entities, repositories, `DataSource`, Hibernate.
- Does **not** load: controllers, services, `@Component` beans.
- By default uses an **in-memory H2 database** and rolls back each test.
- Use `@AutoConfigureTestDatabase(replace = Replace.NONE)` + Testcontainers for real-DB tests.
- Transactional by default (rolls back).

`@DataRedisTest`, `@DataMongoTest`, `@RestClientTest` — analogous slices for Redis, MongoDB, RestTemplate clients.

`@MockBean`:
- Creates a Mockito mock and registers it as a Spring bean in the application context.
- Use in slice tests to mock beans that the slice does not load (e.g., mock service in `@WebMvcTest`).
- Causes Spring to reload the context — minimize MockBean usage to avoid slow test suites.

---

**Testcontainers — why it beats H2**
H2 is an in-memory database that mimics SQL but has its own dialect. PostgreSQL-specific features (JSONB, window functions, CTEs, `RETURNING`, `ON CONFLICT`, PostgreSQL sequences) do not work in H2. Tests that pass on H2 can fail against real PostgreSQL. Testcontainers starts a real Docker container of your target DB for tests, giving byte-for-byte identical query behavior to production.

```java
// Costs ~2-3s startup per test suite run (not per test)
// Works with @DataJpaTest via @AutoConfigureTestDatabase(replace = Replace.NONE)
```

Testcontainers integrations: `@Testcontainers` + `@Container` (JUnit 5 extension) or the Spring Boot 3.1+ `@ServiceConnection` for zero-config.

**What makes a test valuable vs brittle**
- **Valuable**: tests behavior (what the system does), not implementation (how it does it). Survives internal refactoring. Uses realistic inputs. Covers meaningful edge cases.
- **Brittle**: verifies internal method calls (`verify(service, times(3)).internalMethod()`), tightly couples to implementation details, breaks on any refactor even if behavior is preserved, uses fragile string matching on logs.
- Guideline: test public contracts, not private internals. If you cannot test behavior through the public API, the design may need improvement (e.g., an internal method is doing too much and should be extracted).

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**Test pyramid**
"The test pyramid is a guideline for test distribution. At the base: many fast unit tests that test one class in isolation with everything else mocked. In the middle: fewer integration or slice tests that verify a component with its real collaborators — the web layer, the database, the message broker. At the top: a small number of end-to-end tests that verify critical user journeys. The pyramid shape means most feedback comes from fast unit tests; slow integration tests only run what unit tests cannot cover."

**What to mock**
"I mock dependencies that have side effects or are external — databases, HTTP services, queues, email. I mock to isolate the class under test so that test failures tell me exactly what broke. I do not mock value objects, simple utilities, or the class I'm testing. If I need a dozen when() stubs, that's usually a signal that the class under test has too many responsibilities, not that I need more mocks."

**@WebMvcTest vs @DataJpaTest vs @SpringBootTest**
"@WebMvcTest loads only the HTTP layer — controllers and filters. It's fast and good for testing request mapping, validation, and error handling. Services are MockBeans. @DataJpaTest loads only the JPA layer — repositories and entities. It's good for testing query correctness and database behavior. By default it uses H2, but I replace that with Testcontainers to test against real PostgreSQL. @SpringBootTest loads the full context. I use it for end-to-end integration tests that need the whole application wired together."

**Testcontainers vs H2**
"H2 is a different database that approximates SQL. PostgreSQL-specific syntax — JSONB operators, CTEs, window functions, ON CONFLICT, sequences — either doesn't work or behaves differently. Tests that pass on H2 can fail in production against PostgreSQL. Testcontainers runs an actual PostgreSQL Docker container for the test suite. It's slower to start (a few seconds per suite, not per test) but gives you byte-for-byte production fidelity."

---

## 3. INTERVIEW Q&A

**[Junior]** What is the test pyramid and why does it matter?
> The pyramid defines the relative count of tests at each granularity: many unit tests (fast, isolated, cheap), fewer integration tests (slower, realistic), very few E2E tests (slowest, most expensive). It matters because test suites that invert the pyramid (mostly E2E tests) are slow, expensive to maintain, and give late feedback. The pyramid structure maximizes fast feedback while retaining meaningful integration coverage.

**[Junior]** What is the difference between a mock and a spy in Mockito?
> A mock is a fully synthetic object — all methods return null/0/false by default unless stubbed. A spy wraps a real object — methods call through to the real implementation unless overridden with `doReturn`. Mocks are for pure isolation; spies are for partial testing where most real behavior is wanted but a few methods need stubbing or verification.

**[Junior]** What does `@MockBean` do and when is it needed?
> `@MockBean` creates a Mockito mock and registers it as a Spring bean, replacing any existing bean of the same type in the application context. It is needed in slice tests (`@WebMvcTest`, `@DataJpaTest`) when the slice does not load certain beans — for example, a `@WebMvcTest` does not load services, so all service dependencies of the controller must be `@MockBean`.

**[Mid]** When would you use @WebMvcTest, @DataJpaTest, and @SpringBootTest?
> `@WebMvcTest` for testing a controller's HTTP behavior: request mapping, validation, status codes, error handling — without loading services or DB. `@DataJpaTest` for testing repository queries and JPA entity behavior against a real database (H2 by default, Testcontainers for production parity). `@SpringBootTest` for testing the full application context — use sparingly for integration tests that span multiple layers and cannot be covered by slices.

**[Mid]** Why is Testcontainers preferred over H2 for integration tests?
> H2 is a different SQL dialect. PostgreSQL-specific features (JSONB, `ON CONFLICT DO UPDATE`, window functions, `RETURNING`, sequences, custom functions) either do not exist in H2 or behave differently. Using H2 produces a false sense of security — tests pass but fail in production. Testcontainers runs the exact target database version in Docker. Startup cost is ~2-3 seconds per suite, not per test — the container is shared across all tests via a static `@Container` field.

**[Mid]** What is an Argument Captor and when do you use it?
> An `ArgumentCaptor` captures the actual argument passed to a mock method so you can assert on its properties. Use it when you need to verify not just that a method was called but what value was passed — for example, verifying that `orderRepository.save()` was called with an order in `PENDING` status. Without a captor, you can only verify the call itself or use `eq()` matchers for exact equality.

**[Mid]** What makes a test brittle?
> A brittle test breaks when implementation details change, even if observable behavior is unchanged. Signs: tests that verify private method calls, tests that mock internal collaborators of the SUT rather than external dependencies, tests that assert on internal state via reflection, and tests that are tightly coupled to exact method invocation counts on internal methods. Brittle tests slow down refactoring because every internal change requires updating tests.

**[Senior]** How do you decide what to mock?
> The rule: mock at architectural boundaries. Mock anything outside the class under test that has side effects (DB, network, file system, clock, queue) or is non-deterministic. Do not mock domain objects, value types, or simple utilities — those should run as real code. If mocking requires extensive setup, it signals the class under test violates the Single Responsibility Principle. Tests should read as behavior specifications; if the mocking setup dominates the test, the design is wrong.

**[Senior]** How would you set up a @DataJpaTest with Testcontainers for PostgreSQL?
> Annotate the test class with `@DataJpaTest` and `@AutoConfigureTestDatabase(replace = Replace.NONE)` (disables H2 replacement). Declare a static `PostgreSQLContainer` field annotated with `@Container` and `@Testcontainers`. Use `@DynamicPropertySource` to override `spring.datasource.url/username/password` with the container's values. Spring Boot 3.1+ supports `@ServiceConnection` on the `@Container` field which eliminates the `@DynamicPropertySource` boilerplate entirely.

**[Senior]** How do you test a service that sends emails and writes to the database?
> Unit test the service logic in isolation: mock the `EmailService` and `Repository`. Verify the mock interactions with `verify()`. Capture arguments where needed. In a separate integration test using `@SpringBootTest` + Testcontainers for DB + a fake SMTP server (GreenMail, WireMock, or Mailhog), verify end-to-end that the email is sent and the DB record is written correctly. This separation gives fast feedback on logic (unit) and confidence on infrastructure wiring (integration).

**[Senior]** What is wrong with testing private methods and how do you get coverage on complex internal logic?
> Private methods are implementation details — they exist to break up complex code within a class. Testing them directly couples tests to the internal structure. If a private method is complex enough to warrant its own test, that is a signal it should be extracted into a separate class with its own public contract. Coverage on private logic is obtained indirectly through the public methods that invoke them. If the logic is untestable through the public interface, the class boundary is wrong.

---

## 4. GOTCHAS & TRAPS

**Trap: "@SpringBootTest is required for everything — it's the most complete."**
@SpringBootTest is the slowest option. Loading the full context for every test creates a slow feedback loop. Slice tests (@WebMvcTest, @DataJpaTest) are faster and more targeted. Reserve @SpringBootTest for true integration tests that must span multiple layers.

**Trap: "@MockBean causes Spring to reload the context."**
Yes. Each unique set of @MockBean declarations causes Spring to create a new application context. Adding a new @MockBean in one test class can break context caching for all other test classes, turning a fast suite slow. Minimize @MockBean; where possible, provide mocks via @Bean in a shared @TestConfiguration.

**Trap: "H2 tests passing means my PostgreSQL queries are correct."**
No. H2 emulates SQL but has dialect differences. PostgreSQL-specific syntax will fail in production. Always run repository tests against real PostgreSQL via Testcontainers for any query that uses PostgreSQL features.

**Trap: "I should verify every method call with verify()."**
Verifying every call couples tests to implementation. If you refactor to use a different internal path, tests break even though behavior is preserved. Verify only what the test is specifically about — externally observable interactions (saves, publishes, sends).

**Trap: "Integration tests with @Transactional auto-rollback prove the query is correct."**
Rollback hides commit-time failures. Constraints enforced at commit time (deferred constraints, some FK checks) are not triggered by a rolled-back transaction. For critical constraint tests, explicitly commit by running outside @Transactional or using `@Commit`.

**Trap: "Mockito @InjectMocks handles all dependency injection."**
`@InjectMocks` uses constructor injection, setter injection, or field injection in that order — if constructor injection fails, it silently falls back to field injection. If a required dependency is missed, the test may run with a null dependency and fail with NPE rather than a clear error. Prefer explicit constructor injection in production code and use constructor-based mock setup in tests.

---

## 5. COMPARISON TABLES

### Spring Test Slice Annotations

| Annotation          | Loads                     | Excludes                     | DB           | Use For                        |
|---------------------|---------------------------|------------------------------|--------------|--------------------------------|
| @SpringBootTest     | Full context              | Nothing                      | Full         | Full integration, multi-layer  |
| @WebMvcTest         | Web layer only            | Service, Repo, Component     | None         | Controller, validation, errors |
| @DataJpaTest        | JPA layer only            | Web, Service, Component      | H2 (default) | Repository queries, mappings   |
| @DataRedisTest      | Redis layer only          | Web, Service, JPA            | None         | Redis repository operations    |
| @RestClientTest     | RestTemplate/WebClient    | Web, Service, Repo           | None         | HTTP client tests with WireMock|

### Mock vs Spy

| Aspect              | Mock                          | Spy                                |
|---------------------|-------------------------------|------------------------------------|
| Real methods called | No (returns defaults)         | Yes (unless stubbed with doReturn) |
| Default return      | null / 0 / false / empty      | Real method result                 |
| Stub syntax         | when(...).thenReturn(...)     | doReturn(...).when(spy).method()   |
| Use case            | Full isolation of dependencies| Partial mock of real object        |

### Test Value Indicators

| Characteristic        | Valuable Test        | Brittle Test                      |
|-----------------------|----------------------|-----------------------------------|
| Tests                 | Observable behavior  | Internal implementation           |
| Survives refactoring  | Yes                  | Often breaks                      |
| Failure message       | Clear, meaningful    | Obscure (implementation detail)   |
| Dependency on mocks   | At boundaries only   | Excessive, internal               |
| Maintenance cost      | Low                  | High                              |

### H2 vs Testcontainers

| Aspect               | H2 (in-memory)           | Testcontainers (PostgreSQL)       |
|----------------------|--------------------------|-----------------------------------|
| Startup time         | Instant                  | ~2-3s (once per suite)            |
| Production parity    | Low (dialect differences)| Exact match                       |
| PostgreSQL features  | Missing / different      | Full                              |
| Suitable for         | Quick dialect-neutral tests | Any PostgreSQL-specific queries |
| CI requirement       | None                     | Docker daemon                     |

---

## 6. CODE SNIPPETS

### Mockito Unit Test with ArgumentCaptor

```java
// OrderServiceTest.java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @Mock
    private InventoryService inventoryService;

    @Mock
    private NotificationService notificationService;

    @InjectMocks
    private OrderService orderService;

    @Test
    @DisplayName("createOrder: saves order with PENDING status and notifies customer")
    void createOrder_savesWithPendingStatusAndNotifies() {
        // Given
        CreateOrderRequest request = new CreateOrderRequest("CUST-001", List.of(
            new OrderLineRequest("SKU-123", 2)
        ));
        when(inventoryService.isAvailable("SKU-123", 2)).thenReturn(true);
        when(orderRepository.save(any(Order.class))).thenAnswer(inv -> {
            Order o = inv.getArgument(0);
            o.setId(UUID.randomUUID());
            return o;
        });

        // When
        OrderDto result = orderService.createOrder(request);

        // Then — verify order was saved with correct status
        ArgumentCaptor<Order> captor = ArgumentCaptor.forClass(Order.class);
        verify(orderRepository).save(captor.capture());
        Order savedOrder = captor.getValue();

        assertThat(savedOrder.getStatus()).isEqualTo(OrderStatus.PENDING);
        assertThat(savedOrder.getCustomerRef()).isEqualTo("CUST-001");
        assertThat(savedOrder.getItems()).hasSize(1);

        // Verify notification was sent with correct order ID
        verify(notificationService).sendOrderConfirmation(eq(result.id()), eq("CUST-001"));
        // EXPECTED OUTPUT: test passes; no DB, no HTTP called
    }

    @Test
    @DisplayName("createOrder: throws InsufficientStockException when item unavailable")
    void createOrder_throwsWhenStockUnavailable() {
        // Given
        CreateOrderRequest request = new CreateOrderRequest("CUST-001", List.of(
            new OrderLineRequest("SKU-999", 10)
        ));
        when(inventoryService.isAvailable("SKU-999", 10)).thenReturn(false);

        // When + Then
        assertThatThrownBy(() -> orderService.createOrder(request))
            .isInstanceOf(InsufficientStockException.class)
            .hasMessageContaining("SKU-999");

        // Verify no order was saved
        verify(orderRepository, never()).save(any());
        // EXPECTED OUTPUT: InsufficientStockException thrown; orderRepository.save never called
    }

    @ParameterizedTest
    @CsvSource({
        "0, false",    // zero quantity invalid
        "1, true",     // minimum valid
        "100, true",   // maximum valid
        "101, false"   // over limit invalid
    })
    @DisplayName("validateQuantity: boundary cases")
    void validateQuantity_boundaryBehavior(int quantity, boolean expectedValid) {
        assertThat(orderService.isValidQuantity(quantity)).isEqualTo(expectedValid);
        // EXPECTED OUTPUT: runs 4 times; passes for values 1-100, fails for 0 and 101
    }
}
```

### @DataJpaTest with Testcontainers

```java
// OrderRepositoryTest.java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class OrderRepositoryTest {

    // Shared container — started once per test class, not per test
    @Container
    @ServiceConnection  // Spring Boot 3.1+: auto-configures DataSource from container
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:16-alpine")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");

    @Autowired
    private OrderRepository orderRepository;

    @Autowired
    private TestEntityManager entityManager;

    @Test
    @DisplayName("findByStatusWithCustomer: loads customer in single query (no N+1)")
    void findByStatus_loadsCustomerInSingleQuery() {
        // Given — persist test data
        Customer customer = new Customer();
        customer.setEmail("alice@example.com");
        customer.setName("Alice");
        entityManager.persist(customer);

        Order order = new Order();
        order.setStatus(OrderStatus.PENDING);
        order.setReference("ORD-001");
        order.setCustomer(customer);
        entityManager.persist(order);
        entityManager.flush();
        entityManager.clear();  // clear context to ensure we're hitting the DB

        // When
        List<Order> orders = orderRepository.findByStatusWithCustomer(OrderStatus.PENDING);

        // Then
        assertThat(orders).hasSize(1);
        Order found = orders.get(0);
        assertThat(found.getReference()).isEqualTo("ORD-001");

        // Customer is loaded — no LazyInitializationException
        assertThat(found.getCustomer().getEmail()).isEqualTo("alice@example.com");
        // EXPECTED OUTPUT: 1 order, customer loaded; single JOIN query (verify with show_sql)
    }

    @Test
    @DisplayName("existsByReference: returns false for missing reference")
    void existsByReference_returnsFalse_whenNotFound() {
        boolean exists = orderRepository.existsByReference("DOES-NOT-EXIST");
        assertThat(exists).isFalse();
        // EXPECTED OUTPUT: false; SQL: SELECT 1 FROM orders WHERE reference = 'DOES-NOT-EXIST' LIMIT 1
    }

    @Test
    @DisplayName("findByStatusNative: paginated native query returns correct total")
    void findByStatusNative_returnsCorrectPage() {
        // Given — save 25 PENDING orders
        for (int i = 0; i < 25; i++) {
            Order o = new Order();
            o.setStatus(OrderStatus.PENDING);
            o.setReference("ORD-" + i);
            entityManager.persist(o);
        }
        entityManager.flush();

        // When — request page 0, size 10
        Page<Order> page = orderRepository.findByStatusNative(
            "PENDING", PageRequest.of(0, 10));

        // Then
        assertThat(page.getTotalElements()).isEqualTo(25);
        assertThat(page.getTotalPages()).isEqualTo(3);
        assertThat(page.getContent()).hasSize(10);
        // EXPECTED OUTPUT: page with 10 items, totalElements=25, totalPages=3
    }
}
```

### @WebMvcTest Controller Slice Test

```java
// OrderControllerTest.java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private OrderService orderService;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    @DisplayName("POST /v1/orders: returns 201 with Location header on success")
    void createOrder_returns201WithLocation() throws Exception {
        UUID orderId = UUID.randomUUID();
        OrderDto orderDto = new OrderDto(orderId, OrderStatus.PENDING, "CUST-001");
        when(orderService.create(any(CreateOrderRequest.class), any()))
            .thenReturn(orderDto);

        CreateOrderRequest request = new CreateOrderRequest("CUST-001",
            List.of(new OrderLineRequest("SKU-123", 2)));

        mockMvc.perform(post("/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(header().string("Location", containsString(orderId.toString())))
            .andExpect(jsonPath("$.id").value(orderId.toString()))
            .andExpect(jsonPath("$.status").value("PENDING"));
        // EXPECTED OUTPUT: HTTP 201, Location: /v1/orders/<uuid>, body with id and status
    }

    @Test
    @DisplayName("POST /v1/orders: returns 422 for missing customerRef")
    void createOrder_returns422ForInvalidInput() throws Exception {
        // customerRef is @NotBlank in CreateOrderRequest
        String body = """
            {"items": [{"sku": "SKU-1", "quantity": 1}]}
            """;  // missing customerRef

        mockMvc.perform(post("/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(body))
            .andExpect(status().isUnprocessableEntity())
            .andExpect(jsonPath("$.status").value(422))
            .andExpect(jsonPath("$.errors[0].field").value("customerRef"));
        // EXPECTED OUTPUT: HTTP 422, RFC 9457 body with field error on customerRef
    }

    @Test
    @DisplayName("GET /v1/orders/{id}: returns 404 when not found")
    void getById_returns404WhenNotFound() throws Exception {
        UUID id = UUID.randomUUID();
        when(orderService.findById(id)).thenThrow(new EntityNotFoundException("Order not found"));

        mockMvc.perform(get("/v1/orders/{id}", id))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.status").value(404));
        // EXPECTED OUTPUT: HTTP 404, problem detail body
    }
}
```

---

## 7. RED FLAGS

**Red flag:** "I write @SpringBootTest for all tests — it's the safest."
**Stronger:** @SpringBootTest loads the full application context, including database connections, all beans, and auto-configurations. Running it for every test turns a 30-second suite into a 5-minute suite. Use @WebMvcTest for controller tests and @DataJpaTest for repository tests — they are faster by 10-100x and more targeted in their failure signals.

**Red flag:** "I mock everything including the class I'm testing."
**Stronger:** You never mock the class under test. Mocking it means you are not testing it at all — you are testing that Mockito returns what you told it to return. Mock only external dependencies of the SUT.

**Red flag:** "My tests pass with H2 so my PostgreSQL queries are fine."
**Stronger:** H2 is a different SQL engine. PostgreSQL-specific syntax, functions, and constraint behaviors differ or are absent. Tests passing on H2 give false confidence. Use Testcontainers with real PostgreSQL for any test that touches the database.

**Red flag:** "I use verify() for every mock interaction to ensure correctness."
**Stronger:** Verifying every internal call couples tests to the implementation. This means any refactoring — even one that improves the code without changing behavior — breaks tests. Verify only interactions that represent the observable contract of the method under test (e.g., "the order was saved", "the event was published"). Internal steps are tested by the outcome.

**Red flag:** "I put @Transactional on integration tests so they clean up after themselves."
**Stronger:** @Transactional on @SpringBootTest rolls back after each test, which hides commit-time constraint violations and makes the tests less realistic. For @DataJpaTest, rollback is appropriate. For @SpringBootTest integration tests that test real flows, use Testcontainers with `@Sql` for cleanup or truncation scripts.

**Red flag:** "I test private methods using reflection to get full coverage."
**Stronger:** Private methods are implementation details. Testing them via reflection makes tests fragile and tightly coupled to internal structure. If the logic is complex enough to test directly, it should be extracted into a new class with a public interface. Coverage on private logic comes through the public methods that invoke them.

---

## 8. CHEAT SHEET

```
TEST PYRAMID (bottom to top, most to fewest):
  Unit tests      → 1 class, all deps mocked, milliseconds, many
  Slice tests     → 1 layer (web/db), partial context, seconds, moderate
  Integration     → multi-layer or full context, real deps, seconds-minutes, few
  E2E             → full system, real services, slowest, fewest

JUNIT 5 KEY ANNOTATIONS:
  @Test  @BeforeEach  @AfterEach  @BeforeAll  @AfterAll
  @ParameterizedTest + @ValueSource / @CsvSource / @MethodSource
  @ExtendWith(MockitoExtension.class)  @Nested  @DisplayName  @Disabled

MOCKITO:
  @Mock   = fully fake object (nulls/0/false unless stubbed)
  @Spy    = wraps real object (calls through unless doReturn overridden)
  when(mock.x()).thenReturn(y)     stub
  verify(mock).x()                 verify called once
  verify(mock, never()).x()        verify never called
  ArgumentCaptor<T>                capture arg for assertion

SPRING TEST SLICES:
  @WebMvcTest       → controller + filters only; mock services with @MockBean
  @DataJpaTest      → JPA + repos only; H2 by default; use NONE + Testcontainers
  @SpringBootTest   → full context; use sparingly for true integration tests
  @MockBean         → Mockito mock registered as Spring bean; causes context reload

TESTCONTAINERS (PostgreSQL):
  @Testcontainers on class
  @Container static PostgreSQLContainer<?>
  @ServiceConnection (Boot 3.1+) = zero-config DataSource wiring
  @AutoConfigureTestDatabase(replace = NONE) = disable H2 replacement

WHAT TO MOCK:
  MOCK:  DB, HTTP, queues, email, clock, random, external services
  DON'T: value objects, entities, simple utils, the class under test

BRITTLE TEST SIGNALS:
  Verifying internal method calls (not public contract)
  Testing private methods via reflection
  Assertions on Log output
  Tightly coupled to method invocation count
```

---

## 9. RAPID-FIRE

Q: What does the test pyramid recommend?
A: Many fast unit tests at the base; fewer slice/integration tests in the middle; very few E2E tests at the top.

Q: What is the difference between @Mock and @Spy?
A: Mock is fully fake (returns nulls/defaults); Spy wraps a real object and calls through unless stubbed.

Q: What does @WebMvcTest load?
A: Only the web layer — controllers, filters, @ControllerAdvice. Services and repos must be @MockBean.

Q: What does @DataJpaTest load?
A: Only the JPA layer — entities and repositories. Uses H2 by default.

Q: How do you run @DataJpaTest against real PostgreSQL?
A: @AutoConfigureTestDatabase(replace=NONE) + Testcontainers PostgreSQLContainer + @ServiceConnection.

Q: What does @MockBean do differently from @Mock?
A: @MockBean registers the mock as a Spring bean in the application context, replacing the real bean.

Q: What is an ArgumentCaptor used for?
A: Capturing arguments passed to mock methods so you can assert on their properties.

Q: What does @SpringBootTest(webEnvironment=RANDOM_PORT) do?
A: Starts a real embedded Tomcat on a random port; use TestRestTemplate or WebTestClient.

Q: Why is H2 insufficient for PostgreSQL-specific query tests?
A: H2 is a different SQL engine — PostgreSQL-specific syntax and features (JSONB, ON CONFLICT, window functions) differ or are absent.

Q: What is wrong with testing private methods via reflection?
A: Couples tests to implementation; extract complex private logic into a testable class instead.

Q: What does @Transactional on a @DataJpaTest do?
A: Each test runs in a transaction that is rolled back after the test — automatic cleanup.

Q: What makes a test brittle?
A: Testing implementation details (internal method calls, private state) rather than observable behavior.

Q: What does verify(mock, never()).method() assert?
A: That method() was never called on the mock during the test.

Q: What annotation integrates Mockito with JUnit 5?
A: @ExtendWith(MockitoExtension.class).

Q: What does @ServiceConnection do with Testcontainers in Spring Boot 3.1+?
A: Automatically configures the DataSource URL/credentials from the container — no @DynamicPropertySource needed.
