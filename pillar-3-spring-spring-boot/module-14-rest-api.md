# Module 14 — REST API Design

---

## 1. CORE REFRESHER

REST (Representational State Transfer) is an architectural style defined by Roy Fielding in 2000. It is not a protocol; it is a set of constraints. Meeting all six constraints makes a system RESTful; most production APIs are "REST-ish."

**The six constraints**
- **Client-server** — concerns separated; client holds UI state, server holds resource state.
- **Stateless** — every request contains all information the server needs. No session stored server-side. This is the constraint that kills server-side HttpSession in REST APIs.
- **Cacheable** — responses must declare whether they are cacheable so clients or intermediaries can reuse them.
- **Uniform interface** — resource identification via URI, manipulation via representations, self-descriptive messages, HATEOAS (hypermedia as engine of application state).
- **Layered system** — client cannot tell whether it talks to origin server or a gateway.
- **Code on demand (optional)** — server can return executable code (e.g., JavaScript).

**Idempotency — the classic trap**
An operation is idempotent if calling it N times produces the same server state as calling it once.

| Method  | Safe? | Idempotent? |
|---------|-------|-------------|
| GET     | Yes   | Yes         |
| HEAD    | Yes   | Yes         |
| OPTIONS | Yes   | Yes         |
| PUT     | No    | Yes         |
| DELETE  | No    | Yes         |
| POST    | No    | **No**      |
| PATCH   | No    | **No**\*    |

\*PATCH is not idempotent by spec — a PATCH that increments a counter produces different state on each call. A PATCH that sets a field to a value is idempotent in practice, but the spec does not guarantee it.

**PUT vs PATCH vs POST**
- **POST** — create a new resource; the server assigns the ID. Not idempotent.
- **PUT** — full replacement of a known resource at a known URI. Idempotent. Omitted fields are cleared.
- **PATCH** — partial update. Only supplied fields change. Not idempotent per spec.

**HTTP status codes — the ones interviewers probe**
- `200 OK` — success with a body.
- `201 Created` — resource created; include `Location` header pointing to the new resource.
- `204 No Content` — success, no body (DELETE, PUT with no body response).
- `400 Bad Request` — malformed syntax, missing required field, type mismatch. Client's fault, syntactic.
- `401 Unauthorized` — no valid credentials supplied (misleading name; means "unauthenticated").
- `403 Forbidden` — authenticated but not authorized.
- `404 Not Found` — resource does not exist (or you choose to hide 403 as 404 for security).
- `405 Method Not Allowed` — endpoint exists but HTTP method is not supported.
- `409 Conflict` — state conflict (duplicate key, optimistic lock failure, state machine violation).
- `410 Gone` — resource existed and was permanently deleted (use over 404 if you track deletions).
- `422 Unprocessable Entity` — syntactically valid but semantically wrong (e.g., `endDate < startDate`). Preferred over 400 for business-rule violations.
- `429 Too Many Requests` — rate limit hit; include `Retry-After` header.
- `500 Internal Server Error` — unhandled server fault; never leak stack traces.
- `503 Service Unavailable` — downstream dependency down; include `Retry-After`.

**Pagination, filtering, sorting**
- Use query parameters: `GET /orders?page=0&size=20&sort=createdAt,desc`
- Return metadata: `totalElements`, `totalPages`, `number` (current page), `size`.
- Cursor-based pagination (keyset) is preferred for large or real-time datasets — avoids the "drifting page" problem when rows are inserted between requests.
- Filter via query params: `GET /products?category=ELECTRONICS&minPrice=100`
- Never filter in a POST body — breaks caching and REST semantics.

**API versioning strategies**
- **URI versioning** (`/v1/orders`) — most common, cache-friendly, obvious. Couples version to URL, bloats routing.
- **Request header** (`API-Version: 2`) — clean URIs, harder to test in browser, requires custom header parsing.
- **Accept/Content-Type media type** (`Accept: application/vnd.myapi.v2+json`) — most RESTfully pure, lowest adoption, complex content negotiation.
- **Query parameter** (`?version=2`) — simplest to implement, poorest caching semantics.

**HATEOAS**
Hypermedia links in responses tell clients what actions are available next. Adopted by Spring HATEOAS. Almost universally skipped in production because client frameworks do not consume it. Know the concept; acknowledge the trade-off.

**Idempotency keys**
For non-idempotent operations (POST payments), clients generate a UUID idempotency key sent as a header (`Idempotency-Key: <uuid>`). The server stores the key + response; replays the stored response if the key is seen again. This makes a POST safe to retry.

**Good error-response design**
Standardize on RFC 9457 (Problem Details for HTTP APIs):
```json
{
  "type": "https://api.example.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "endDate must be after startDate",
  "instance": "/orders/checkout",
  "traceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```
Never return raw stack traces, database error messages, or internal class names.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**Statelessness**
"Every HTTP request carries all the information the server needs — credentials, context, identifiers — because the server stores no session. This means any instance behind a load balancer can serve any request, which is exactly why stateless APIs scale horizontally without sticky sessions."

**Idempotency**
"An operation is idempotent if you can repeat it any number of times and the server ends up in the same state as after the first call. GET, PUT, and DELETE are idempotent; POST is not. PATCH is not idempotent by the HTTP spec because nothing stops a PATCH from being an increment operation."

**400 vs 401 vs 403 vs 422**
"400 is a malformed request — wrong syntax or missing fields. 401 means no credentials were sent or they are invalid — the client needs to authenticate first. 403 means authenticated but not permitted. 422 is for semantically invalid input that passes parsing — the fields are there, the types are right, but the business rules fail."

**PUT vs PATCH**
"PUT replaces the entire resource — if you omit a field, that field is cleared. PATCH updates only the fields you send. For partial updates, PATCH is correct. The key interview trap is that PUT is idempotent and PATCH is not per the spec."

**Versioning trade-offs**
"URI versioning is the pragmatic choice — it is visible, cache-friendly, and easy to route. Header or media-type versioning is cleaner architecturally but adds friction for client developers and tooling. I start with URI versioning and revisit if the API surface grows enough to need fine-grained negotiation."

---

## 3. INTERVIEW Q&A

**[Junior]** What does it mean for a REST API to be stateless?
> The server holds no client session state between requests. Every request must be self-contained: it includes authentication credentials, resource identifiers, and all parameters needed to process it. Benefits: horizontal scalability, no sticky sessions, simpler server design.

**[Junior]** Which HTTP methods are idempotent?
> GET, HEAD, OPTIONS, PUT, and DELETE. POST and PATCH are not. Common trap: DELETE is idempotent because deleting an already-deleted resource leaves the server in the same state (resource absent) — the response code may differ (404 vs 204) but the server state does not change.

**[Junior]** When do you use 201 vs 200 for a successful POST?
> Use 201 Created when a new resource is created. Include a `Location` header with the URI of the new resource. Use 200 OK when a POST triggers an action (e.g., triggering a report, logging in) that does not create a new addressable resource.

**[Junior]** What is the difference between PUT and PATCH?
> PUT is a full replacement — the request body represents the complete new state of the resource. Omitted fields are cleared. PATCH is a partial update — only the provided fields change. PUT is idempotent; PATCH is not per spec.

**[Mid]** When would you return 409 vs 422?
> 409 Conflict is for state conflicts — a duplicate unique key, an optimistic lock failure, or a state machine violation (e.g., trying to cancel an already-shipped order). 422 Unprocessable Entity is for semantic validation failures where the input is structurally valid but violates business rules (e.g., end date before start date). The distinction: 409 is about resource state, 422 is about input semantics.

**[Mid]** How do you design pagination for a large dataset?
> For most cases use offset pagination with `page`, `size`, and `sort` query parameters, returning a standard envelope with `totalElements`, `totalPages`, `number`, `content`. For large or high-write datasets, offset pagination causes drift (rows inserted shift pages). Keyset/cursor pagination uses the last-seen ID or sort value as a cursor, is O(1) on DB regardless of page depth, and is stable under concurrent writes.

**[Mid]** What are the trade-offs of URI versioning vs header versioning?
> URI versioning is cache-friendly, self-documenting, easy to route at the gateway, and testable in a browser. The downside is it embeds version into URLs creating apparent resource duplication. Header versioning keeps URIs clean and is more RESTfully pure, but requires custom header handling, is harder to test manually, and proxies may cache incorrectly. Most teams choose URI versioning for pragmatic reasons.

**[Mid]** What does an idempotency key solve and how do you implement it?
> It makes non-idempotent operations (POST payment) safe to retry without double-execution. The client generates a UUID, sends it as `Idempotency-Key` header. The server stores the key + response in a durable store (Redis or DB) with a TTL. On duplicate receipt, it returns the stored response without re-executing business logic.

**[Mid]** How do you design a good error response?
> Use RFC 9457 Problem Details: `type` (error URI), `title` (human-readable), `status` (HTTP code), `detail` (specific message), `instance` (request URI), plus custom fields like `traceId` or `errors` array for field-level validation. Never leak stack traces, SQL errors, or internal paths.

**[Senior]** A client retries a POST /orders request and creates a duplicate order. How do you prevent this?
> Require an `Idempotency-Key` header on all mutating POST endpoints. Store the key with the response in Redis (TTL ~24h). On receipt, check the store first — if found, return the cached response. If not, execute, store, and respond. The implementation must be atomic: use a Redis SET NX or a DB row with a unique constraint on the key to prevent race conditions between concurrent retries.

**[Senior]** How would you handle API versioning for a public API used by hundreds of clients?
> Maintain two live major versions simultaneously with a documented sunset timeline (minimum 12 months notice). Use URI versioning for discoverability. Track per-client usage of deprecated endpoints via API gateway metrics. Provide migration guides and changelogs. Use an API gateway to route versions and enforce sunset policies (return `Deprecation` and `Sunset` headers per RFC 8594). Never break the version contract — additive changes (new fields, new endpoints) are non-breaking.

**[Senior]** A PATCH /users/{id} request partially updates a user. What HTTP status do you return if the user is not found vs if a business rule fails?
> 404 Not Found if the user does not exist. 422 Unprocessable Entity if the user exists but the update violates a business rule (e.g., trying to lower an account balance below the required minimum). 409 Conflict if another concurrent update has already modified the record (optimistic lock failure). Each code gives the client different retry semantics: 404 → don't retry the same ID, 409 → retry with fresh data, 422 → fix the input.

**[Senior]** How does REST's uniform interface constraint relate to API design quality?
> The uniform interface forces all interactions through a small set of standard methods (GET/POST/PUT/PATCH/DELETE) applied to resources identified by URI. This means the semantics of any operation are predictable without reading documentation — a client that knows HTTP knows the rough contract. It also enables generic intermediaries (caches, gateways) to process requests. Violating it — e.g., POST /getUser or encoding verbs in URLs — breaks client expectations and tooling.

**[Senior]** HATEOAS is part of the uniform interface constraint. Why do most teams skip it?
> HATEOAS requires clients to discover available actions by following hypermedia links in responses rather than hardcoding URLs. The theory is correct: server can change URLs without breaking clients. In practice, most clients are SPAs or mobile apps built against a fixed URL contract; no client framework dynamically follows HATEOAS links. The overhead of generating and maintaining links outweighs the benefit when both client and server are owned by the same team and versioned together. Public APIs with unpredictable client diversity benefit most.

---

## 4. GOTCHAS & TRAPS

**Trap: "Is DELETE idempotent if the second call returns 404?"**
Yes. Idempotency is about server state, not response code. After the first DELETE the resource is gone; after the second DELETE the resource is still gone — same state. The 404 is an acceptable response. Weak answer: "No, because you get a different status code."

**Trap: "Is PATCH idempotent?"**
Not per spec. PATCH bodies can contain incremental operations (`increment count by 1`), making repeated calls produce different states. A PATCH that sets fields to absolute values is idempotent in practice, but you cannot rely on this. The HTTP spec explicitly does not grant PATCH idempotency.

**Trap: "Should you use 403 or 404 when a resource exists but the caller can't access it?"**
Security-conscious APIs return 404 to avoid leaking existence of resources the caller should not know about. 403 is correct when the existence of the resource is not sensitive. Returning 403 can be an information leak.

**Trap: "PUT /users/123 with a partial body — what happens to missing fields?"**
They are cleared/nulled. PUT is a full replacement. Many developers accidentally use PUT thinking it behaves like PATCH. If you want partial update, use PATCH.

**Trap: "POST is not idempotent, so retrying it is always unsafe"**
Correct by default, but idempotency keys make POST effectively idempotent. Knowing this pattern — and that payment systems require it — is a differentiator.

**Trap: "422 and 400 are interchangeable"**
They are not. 400 = malformed request (missing required field, wrong type, unparseable JSON). 422 = valid structure but semantically wrong. Some frameworks (Spring Validation) return 400 for all validation failures; for rigorous APIs you should distinguish them.

**Trap: "Versioning via query params is the same as URI versioning"**
Query params are not part of the resource identifier in strict REST; proxies and caches may ignore them. URI versioning is explicit and cache-safe.

---

## 5. COMPARISON TABLES

### HTTP Method Properties

| Method  | Safe | Idempotent | Has Request Body | Has Response Body |
|---------|------|------------|------------------|-------------------|
| GET     | Yes  | Yes        | No (technically allowed, ignored) | Yes |
| POST    | No   | No         | Yes              | Yes               |
| PUT     | No   | Yes        | Yes              | Optional          |
| PATCH   | No   | No         | Yes              | Optional          |
| DELETE  | No   | Yes        | Optional         | Optional          |
| HEAD    | Yes  | Yes        | No               | No (headers only) |
| OPTIONS | Yes  | Yes        | No               | Yes               |

### Pagination Strategies

| Strategy      | Use Case                      | DB Cost              | Consistency Under Writes |
|---------------|-------------------------------|----------------------|--------------------------|
| Offset/limit  | Small datasets, admin UIs     | O(offset+limit)      | Drifts (rows shift pages)|
| Keyset/cursor | Large, high-write, feeds      | O(1) with index      | Stable                   |
| Seek method   | Fixed sort order, reporting   | O(1) with index      | Stable                   |

### API Versioning Strategies

| Strategy          | Cache Friendly | URI Cleanliness | Browser Testable | Adoption |
|-------------------|---------------|-----------------|------------------|----------|
| URI (/v1/...)     | Yes           | Low             | Yes              | Very high|
| Query param       | Low (varies)  | Medium          | Yes              | Medium   |
| Request header    | No            | High            | No               | Low      |
| Media type        | No            | High            | No               | Very low |

### Status Code Decision Tree

| Situation                              | Code |
|----------------------------------------|------|
| Successful read                        | 200  |
| Resource created                       | 201  |
| Action succeeded, no body              | 204  |
| Malformed syntax / missing field       | 400  |
| No credentials / invalid token        | 401  |
| Valid credentials, no permission       | 403  |
| Resource not found                     | 404  |
| Method not allowed on endpoint         | 405  |
| State conflict / duplicate / lock      | 409  |
| Semantically invalid (business rule)   | 422  |
| Rate limit exceeded                    | 429  |
| Unhandled server error                 | 500  |
| Dependency unavailable                 | 503  |

---

## 6. CODE SNIPPETS

### Clean REST Controller with Correct Status Codes

```java
// OrderController.java
@RestController
@RequestMapping("/v1/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    // GET /v1/orders?page=0&size=20&sort=createdAt,desc
    @GetMapping
    public ResponseEntity<Page<OrderSummaryDto>> list(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(defaultValue = "createdAt,desc") String[] sort) {

        Pageable pageable = PageRequest.of(page, size,
            Sort.by(Sort.Direction.fromString(sort[1]), sort[0]));
        return ResponseEntity.ok(orderService.findAll(pageable));
        // EXPECTED OUTPUT: HTTP 200 with body:
        // {"content":[...],"totalElements":47,"totalPages":3,"number":0,"size":20}
    }

    // POST /v1/orders  -> 201 + Location header
    @PostMapping
    public ResponseEntity<OrderDto> create(
            @Valid @RequestBody CreateOrderRequest request,
            @RequestHeader(value = "Idempotency-Key", required = false) String idempotencyKey) {

        OrderDto order = orderService.create(request, idempotencyKey);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(order.id())
            .toUri();
        return ResponseEntity.created(location).body(order);
        // EXPECTED OUTPUT: HTTP 201
        // Location: /v1/orders/8a3f2c10-...
        // Body: {"id":"8a3f2c10-...","status":"PENDING",...}
    }

    // GET /v1/orders/{id}
    @GetMapping("/{id}")
    public ResponseEntity<OrderDto> getById(@PathVariable UUID id) {
        return ResponseEntity.ok(orderService.findById(id));
        // EXPECTED OUTPUT: HTTP 200 or 404 if not found (thrown as exception)
    }

    // PUT /v1/orders/{id}  -- full replacement
    @PutMapping("/{id}")
    public ResponseEntity<OrderDto> replace(
            @PathVariable UUID id,
            @Valid @RequestBody ReplaceOrderRequest request) {
        return ResponseEntity.ok(orderService.replace(id, request));
        // EXPECTED OUTPUT: HTTP 200 with complete updated resource
    }

    // PATCH /v1/orders/{id}  -- partial update
    @PatchMapping("/{id}")
    public ResponseEntity<OrderDto> update(
            @PathVariable UUID id,
            @Valid @RequestBody PatchOrderRequest request) {
        return ResponseEntity.ok(orderService.patch(id, request));
        // EXPECTED OUTPUT: HTTP 200 with updated fields merged
    }

    // DELETE /v1/orders/{id}
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable UUID id) {
        orderService.delete(id);
        return ResponseEntity.noContent().build();
        // EXPECTED OUTPUT: HTTP 204 No Content (even if already deleted -> 404)
    }
}
```

### RFC 9457 Problem Details Error Handler

```java
// GlobalExceptionHandler.java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ProblemDetail> handleValidation(
            MethodArgumentNotValidException ex, HttpServletRequest req) {

        ProblemDetail problem = ProblemDetail.forStatus(HttpStatus.UNPROCESSABLE_ENTITY);
        problem.setType(URI.create("https://api.example.com/errors/validation-failed"));
        problem.setTitle("Validation Failed");
        problem.setInstance(URI.create(req.getRequestURI()));
        problem.setProperty("errors", ex.getBindingResult().getFieldErrors()
            .stream()
            .map(e -> Map.of("field", e.getField(), "message", e.getDefaultMessage()))
            .toList());
        return ResponseEntity.unprocessableEntity().body(problem);
        // EXPECTED OUTPUT HTTP 422:
        // {"type":"https://api.example.com/errors/validation-failed",
        //  "title":"Validation Failed","status":422,
        //  "errors":[{"field":"endDate","message":"must be after startDate"}]}
    }

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<ProblemDetail> handleNotFound(
            EntityNotFoundException ex, HttpServletRequest req) {

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        problem.setInstance(URI.create(req.getRequestURI()));
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(problem);
        // EXPECTED OUTPUT HTTP 404:
        // {"title":"Not Found","status":404,"detail":"Order 999 not found",
        //  "instance":"/v1/orders/999"}
    }
}
```

---

## 7. RED FLAGS

**Red flag:** "POST and PUT are the same — both create resources."
**Stronger:** POST creates a resource at a server-assigned URI; PUT creates or replaces a resource at a client-specified URI. POST is not idempotent; PUT is. They have different semantics and different retry implications.

**Red flag:** "PATCH is idempotent because it only updates some fields."
**Stronger:** The HTTP spec does not grant PATCH idempotency. Whether a specific PATCH implementation is idempotent depends entirely on the operation semantics — set-to-value patches are idempotent in practice, increment-by patches are not.

**Red flag:** "I always use 400 for validation errors."
**Stronger:** 400 is for malformed requests — unparseable syntax, missing required fields, wrong types. 422 is for structurally valid requests that fail business validation. The distinction matters because they signal different fixes to the client.

**Red flag:** "I'd use 403 when the user is not logged in."
**Stronger:** 401 when no valid credentials exist (the client needs to authenticate). 403 when authenticated but not permitted. These have different client retry behaviors — 401 typically triggers a re-login flow, 403 means no amount of re-authentication will help.

**Red flag:** "For versioning I'd just use query parameters — it's the simplest."
**Stronger:** Query parameter versioning has caching semantics issues because proxies and CDNs may ignore query params for cache keying. URI versioning is the pragmatic standard: explicit, cache-safe, and tool-friendly.

**Red flag:** "I'd return 200 when creating a resource."
**Stronger:** 201 Created with a `Location` header pointing to the new resource. This allows clients to retrieve the created resource without requiring them to parse the response body for the ID.

---

## 8. CHEAT SHEET

```
REST CONSTRAINTS: Client-Server | Stateless | Cacheable | Uniform Interface | Layered | Code-on-Demand (optional)

IDEMPOTENT METHODS:  GET  HEAD  OPTIONS  PUT  DELETE
NOT IDEMPOTENT:      POST  PATCH

PUT   = full replacement, idempotent, clears omitted fields
PATCH = partial update, NOT idempotent per spec
POST  = create (server assigns ID), not idempotent

STATUS CODES (interview set):
  200 OK              | success + body
  201 Created         | + Location header
  204 No Content      | success, no body
  400 Bad Request     | malformed / missing field (syntax)
  401 Unauthorized    | unauthenticated (misleading name)
  403 Forbidden       | authenticated, no permission
  404 Not Found       | resource absent
  409 Conflict        | state conflict / duplicate / lock
  422 Unprocessable   | valid syntax, business rule fail
  429 Too Many Req    | rate limited, add Retry-After
  500 Server Error    | unhandled; never leak stack trace
  503 Unavailable     | dependency down, add Retry-After

PAGINATION PARAMS:   page=0  size=20  sort=field,dir
PAGINATION RESPONSE: totalElements  totalPages  number  content

VERSIONING RANKING:  URI (/v1/) > Header > MediaType > QueryParam

ERROR RESPONSE:  RFC 9457 — type, title, status, detail, instance, traceId

IDEMPOTENCY KEY: UUID in header, store in Redis NX with TTL, replay on duplicate

HATEOAS: hypermedia links in response; correct per spec; skipped in practice
```

---

## 9. RAPID-FIRE

Q: What does stateless mean in REST?
A: No server-side session; every request is self-contained.

Q: Is DELETE idempotent?
A: Yes — repeated calls leave the resource absent; state is the same.

Q: Is PATCH idempotent?
A: Not per spec; depends on operation semantics.

Q: What status code for a created resource?
A: 201 with a Location header.

Q: Difference between 401 and 403?
A: 401 = not authenticated; 403 = authenticated but not authorized.

Q: When would you use 409?
A: Duplicate key, optimistic lock conflict, state machine violation.

Q: When would you use 422 instead of 400?
A: Semantically invalid input (business rule failure); 400 is for malformed syntax.

Q: What does PUT do to omitted fields?
A: Clears them — PUT is a full replacement.

Q: How do you make POST retryable?
A: Idempotency key header, server stores key+response, replays on duplicate.

Q: What is HATEOAS?
A: Hypermedia links in responses enabling client navigation; correct per REST spec but rarely implemented.

Q: Best versioning strategy for a public API?
A: URI versioning (/v1/, /v2/) — cache-friendly and self-documenting.

Q: What header accompanies 429?
A: Retry-After.

Q: What RFC governs structured error responses?
A: RFC 9457 (Problem Details for HTTP APIs).

Q: What is the difference between offset and cursor pagination?
A: Offset drifts under concurrent writes and degrades at depth; cursor is stable and O(1) with an index.

Q: What HTTP methods are safe?
A: GET, HEAD, OPTIONS — they do not modify server state.
