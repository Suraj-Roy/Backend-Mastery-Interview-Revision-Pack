# Module 17 — Spring Security

---

## 1. CORE REFRESHER

Spring Security is a filter-chain-based framework. Every HTTP request passes through a chain of `javax.servlet.Filter` implementations before reaching your controller. Spring Security installs its own chain via a `DelegatingFilterProxy` that delegates to a `FilterChainProxy`.

**The filter chain model**
A `SecurityFilterChain` is an ordered list of `SecurityFilter` beans. The most important filters in execution order:

1. `SecurityContextPersistenceFilter` — loads/saves `SecurityContext` from storage (session or no-op for stateless).
2. `UsernamePasswordAuthenticationFilter` — handles form login POST.
3. `BearerTokenAuthenticationFilter` — handles JWT/OAuth2 bearer tokens.
4. `BasicAuthenticationFilter` — HTTP Basic.
5. `SecurityContextHolderAwareRequestFilter` — wraps request with security-aware methods.
6. `AnonymousAuthenticationFilter` — sets anonymous principal if no auth yet.
7. `ExceptionTranslationFilter` — catches `AccessDeniedException` (→ 403) and `AuthenticationException` (→ 401).
8. `AuthorizationFilter` — evaluates access rules (replaces `FilterSecurityInterceptor` in Spring Security 6).

`SecurityContextHolder` holds the `Authentication` object for the current thread (ThreadLocal). After the filter chain, the context is cleared.

**Authentication vs Authorization**
- **Authentication**: establishing who you are. Produces an `Authentication` object with principal + credentials + granted authorities. Handled by `AuthenticationManager` → `AuthenticationProvider` → `UserDetailsService`.
- **Authorization**: deciding what you can do. Handled by `AuthorizationManager` / `AccessDecisionManager` using the granted authorities from the Authentication.

**Spring Security 6 / Spring Boot 3 — no more WebSecurityConfigurerAdapter**
`WebSecurityConfigurerAdapter` was deprecated in Spring Security 5.7 and removed in 6.0. Configuration is now done by declaring `SecurityFilterChain` beans. Multiple beans are allowed and matched by request matcher.

```java
@Bean
public SecurityFilterChain apiSecurityFilterChain(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/auth/**").permitAll()
            .anyRequest().authenticated())
        .build();
}
```

---

**JWT — Structure, Validation, Refresh**

**Structure**: three Base64URL-encoded parts separated by dots: `header.payload.signature`
- Header: `{"alg":"HS256","typ":"JWT"}`
- Payload: claims — `sub` (subject/user ID), `iat` (issued at), `exp` (expiry), `roles`, custom claims.
- Signature: `HMAC(base64(header) + "." + base64(payload), secret)` or RSA/ECDSA for asymmetric.

**Validation steps** (do all of these):
1. Parse the token — check it is well-formed (three parts, valid Base64).
2. Verify the signature against the secret/public key.
3. Check `exp` claim — reject expired tokens.
4. Check `iss` (issuer) if present.
5. Check `aud` (audience) if present.
6. Optionally check token is not in a revocation list (Redis blocklist).

**Where to store JWTs on the client**
- `localStorage` — XSS-vulnerable (JS can read it).
- `sessionStorage` — XSS-vulnerable.
- `httpOnly` cookie — not accessible by JS; vulnerable to CSRF (but CSRF is mitigatable). Preferred for browser clients.
- In-memory (SPA variable) — safest against XSS; lost on page refresh; requires a silent refresh mechanism.

**Refresh token pattern**
Access tokens are short-lived (5–15 min). Refresh tokens are long-lived (days/weeks), stored as httpOnly cookie or server-side session. On access token expiry, the client uses the refresh token to obtain a new access token without re-login. Refresh tokens must be rotatable (single-use) to detect theft.

---

**CSRF**
Cross-Site Request Forgery: a malicious site tricks the user's browser into sending an authenticated request to your API using stored cookies. CSRF protection (synchronizer token pattern) is needed when your app uses **cookie-based authentication**. For stateless JWT APIs where the token is sent in the `Authorization` header, CSRF protection is unnecessary because cross-site requests cannot set custom headers. Spring Security disables CSRF by default in its OAuth2/stateless configurations; you must disable it explicitly for stateless JWT APIs.

**CORS**
Cross-Origin Resource Sharing: browser policy preventing JS on `https://app.com` from calling `https://api.com`. Configure via `CorsConfigurationSource` or `@CrossOrigin`. Never use `allowedOrigins("*")` with `allowCredentials(true)` — the browser blocks it and it defeats same-origin protection. CORS is a browser enforcement mechanism; it does not protect server-to-server calls.

**Password encoding**
- **BCrypt**: adaptive, salt included in hash, work factor (`strength`) default 10. CPU-intensive by design.
- **Argon2**: memory-hard, recommended by OWASP for new systems. Available in Spring Security via `Argon2PasswordEncoder`.
- **PBKDF2**: FIPS-compliant, slower than BCrypt/Argon2 at equivalent security.
- **Never**: MD5, SHA-1, SHA-256 without salt (fast, GPU-crackable), plaintext.
- `DelegatingPasswordEncoder` is the Spring Security default — supports multiple encodings with a `{bcrypt}`, `{argon2}` prefix prefix, enabling migration between algorithms.

**RBAC vs ABAC**
- **RBAC** (Role-Based Access Control): `ROLE_ADMIN` can delete, `ROLE_USER` can read. Static role-to-permission mapping. Simple to implement; coarse-grained.
- **ABAC** (Attribute-Based Access Control): decisions based on subject attributes (department, clearance), resource attributes (classification, owner), and environment (time, IP). Fine-grained, auditable; complex to implement. Use when "user can only access records they created" requirements appear.

**Method security**
Enable with `@EnableMethodSecurity` (Spring Security 6; replaces `@EnableGlobalMethodSecurity`).
- `@PreAuthorize("hasRole('ADMIN')")` — checked before method executes.
- `@PostAuthorize("returnObject.ownerId == authentication.principal.id")` — checked after, on return value.
- `@PreFilter` / `@PostFilter` — filter collections before/after.
- Uses Spring Expression Language (SpEL).

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**The filter chain**
"Spring Security wraps your servlet application in a chain of filters. Every HTTP request walks through them in order. The key filter is ExceptionTranslationFilter, which maps authentication failures to 401 and authorization failures to 403. The AuthorizationFilter near the end evaluates your access rules. If authentication succeeds, the Authentication object is stored in SecurityContextHolder so any code in the request thread can access the current user."

**Authentication vs Authorization**
"Authentication is identity verification — proving you are who you claim to be. The result is an Authentication object containing the principal and their granted authorities. Authorization is what you are allowed to do, evaluated against those authorities. They are deliberately separate: Spring Security authenticates first, then authorizes. This separation is why you can plug in different authentication mechanisms — JWT, OAuth2, LDAP — without changing your authorization rules."

**Stateless JWT setup**
"For a stateless JWT API, I set session creation to STATELESS so Spring never creates an HttpSession. I disable CSRF because there are no cookies — the JWT is sent in the Authorization header, which cross-site requests cannot forge. I add a custom filter before UsernamePasswordAuthenticationFilter that reads the bearer token, validates the signature and expiry, builds an Authentication object, and puts it in the SecurityContextHolder. From that point, authorization rules work exactly the same as session-based auth."

**CSRF on/off decision**
"CSRF attacks exploit cookie-based authentication — the browser automatically sends cookies. If your API is stateless and clients send the JWT in the Authorization header, there is nothing for CSRF to exploit because a malicious page cannot set the Authorization header. So I disable CSRF on stateless APIs. If the API uses httpOnly cookies for JWT storage, CSRF is back in scope and I re-enable the double-submit cookie or synchronizer token pattern."

---

## 3. INTERVIEW Q&A

**[Junior]** What is the role of `SecurityContextHolder`?
> It is a ThreadLocal store holding the `SecurityContext` for the current request thread. After authentication, Spring Security stores the `Authentication` object here. Any code running within the request can call `SecurityContextHolder.getContext().getAuthentication()` to get the current principal. The context is cleared after the request completes.

**[Junior]** What is the difference between `@PreAuthorize` and `@Secured`?
> `@Secured` accepts role names directly (`@Secured("ROLE_ADMIN")`) with no SpEL support. `@PreAuthorize` supports full Spring Expression Language: `@PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")` — enabling ownership checks and complex expressions. Use `@PreAuthorize` for anything non-trivial; `@Secured` is limited and largely superseded.

**[Junior]** Why should you never store passwords as MD5 or SHA-256?
> These are fast hashing algorithms. A GPU can compute billions of MD5 hashes per second, making dictionary and brute-force attacks trivial against a leaked hash. BCrypt and Argon2 are intentionally slow and memory-hard, making brute-force computationally infeasible. BCrypt strength 10 takes ~100ms per hash — negligible for login, prohibitive for mass cracking.

**[Mid]** How do you configure Spring Security for a stateless JWT API in Spring Boot 3?
> Declare a `SecurityFilterChain` bean. Set `sessionCreationPolicy(STATELESS)`. Disable CSRF. Add a `JwtAuthenticationFilter` (custom `OncePerRequestFilter`) before `UsernamePasswordAuthenticationFilter` that extracts the bearer token, validates it, and populates `SecurityContextHolder`. Configure `authorizeHttpRequests` rules. No `WebSecurityConfigurerAdapter` — it was removed in Spring Security 6.

**[Mid]** When do you need CSRF protection on a REST API and when do you not?
> CSRF is needed when the API uses **cookie-based authentication** (the browser automatically includes cookies in cross-origin requests, which is the CSRF attack vector). For stateless APIs where the JWT is sent in the `Authorization` header, CSRF protection is unnecessary — cross-site requests cannot set custom headers. Disable it with `.csrf(AbstractHttpConfigurer::disable)` for stateless JWT APIs.

**[Mid]** What is the difference between `httpOnly` cookie and `localStorage` for JWT storage?
> `httpOnly` cookies cannot be read by JavaScript — immune to XSS token theft. They are sent automatically by the browser, which requires CSRF protection. `localStorage` is accessible by JS — any XSS vulnerability can steal the token. `localStorage` does not require CSRF protection because the token is not auto-sent. For security, `httpOnly` cookies are preferred for browser clients; the CSRF risk is mitigated by the double-submit cookie pattern or `SameSite=Strict`.

**[Mid]** What is the refresh token pattern and why are short-lived access tokens preferred?
> Access tokens are short-lived (5–15 min) to limit exposure window if stolen — a stolen token is self-expiring. Refresh tokens are long-lived and used only to obtain new access tokens; they are stored securely (httpOnly cookie or server-side) and never sent to resource servers. When the access token expires, the client exchanges the refresh token for a new access token silently. Refresh tokens must be rotatable (invalidated after each use) with the old token invalidated to detect theft.

**[Senior]** Walk through how a JWT is validated in your filter.
> 1) Extract the `Authorization: Bearer <token>` header. 2) Split on `.` and decode — check three parts exist and are valid Base64URL. 3) Verify the signature: for HS256, HMAC the header+payload with the secret and compare to the decoded signature; for RS256, verify with the public key. 4) Check `exp` > now. 5) Check `iss` matches expected issuer. 6) Check `aud` if the API has an audience claim. 7) Optionally check a Redis blocklist for revoked tokens (needed if you support logout). 8) Extract claims, build `UsernamePasswordAuthenticationToken`, set authorities from `roles` claim, set in `SecurityContextHolder`. 9) If any step fails, do not set the context — let `ExceptionTranslationFilter` return 401.

**[Senior]** How would you implement token revocation for JWT?
> JWTs are stateless by design — once issued, valid until expiry. Revocation requires state. Options: 1) Short expiry (~5 min) — tokens expire quickly enough that "revocation" is near-instantaneous at the cost of frequent refresh. 2) Blocklist in Redis — store revoked JTI (JWT ID) claims with TTL equal to token's remaining lifetime. On each request, check if JTI is in the blocklist. Adds Redis lookup per request but is the standard approach for logout. 3) Refresh token rotation — revoke the refresh token server-side; access tokens remain valid until expiry (acceptable for short lifetimes).

**[Senior]** What is `@EnableMethodSecurity` and what did it replace?
> `@EnableMethodSecurity` (Spring Security 6) replaces `@EnableGlobalMethodSecurity(prePostEnabled=true, securedEnabled=true)`. Key differences: pre/post authorization is enabled by default (no need to set `prePostEnabled=true`), it uses `AuthorizationManager` instead of `AccessDecisionManager` (more composable), and it adds `@AuthorizeReturnObject` support. The expressions in `@PreAuthorize` are evaluated by the same authorization infrastructure as HTTP rules.

**[Senior]** What is CORS and how is it different from CSRF?
> CORS is a browser policy that restricts JS on one origin from calling a different origin. It is enforced by the browser; server-to-server calls are unaffected. Configure CORS to tell the browser which origins are allowed. CSRF is an attack where a malicious page tricks the browser into sending an authenticated request to your API. CORS and CSRF are often confused: CORS controls which origins can make requests; CSRF protection prevents unwanted authenticated requests from any origin. A misconfigured CORS (`allowedOrigins("*")` with credentials) is itself a security vulnerability.

**[Senior]** Describe the difference between RBAC and ABAC and when you would choose each.
> RBAC assigns roles to users; permissions are mapped to roles. Simple to implement (`hasRole('MANAGER')`), clear to audit, coarse-grained. ABAC evaluates attributes: user attributes (department, clearance level), resource attributes (owner, classification), and environment (time, location). ABAC is necessary for row-level security — "a user can only read records belonging to their tenant" or "managers can only approve reports from their department." I start with RBAC; when requirements cannot be expressed as static roles (data ownership, multi-tenant isolation, field-level permissions), I move to ABAC using `@PostAuthorize` or a dedicated policy engine.

---

## 4. GOTCHAS & TRAPS

**Trap: "I disable CSRF on all endpoints to simplify things."**
If any endpoint uses cookie-based auth (including form login or session), disabling CSRF opens a real vulnerability. CSRF must be disabled only for endpoints that use Authorization-header-based auth. If mixing both, configure CSRF selectively by request matcher.

**Trap: "CORS and CSRF solve the same problem."**
No. CORS restricts which origins the browser allows to make calls — browser enforcement. CSRF prevents unwanted requests that the browser will willingly send (with cookies). A misconfigured CORS that allows all origins with credentials makes CSRF worse, not better.

**Trap: "JWTs are secure by default — anyone who has the token can authenticate."**
JWTs are not encrypted by default (JWS, not JWE). The payload is Base64-encoded and readable by anyone. Do not put sensitive data (passwords, PII, full account numbers) in JWT claims — only put identifiers and authorization data.

**Trap: "I extend WebSecurityConfigurerAdapter."**
Removed in Spring Security 6 / Spring Boot 3. Will not compile. Declare `SecurityFilterChain` beans instead.

**Trap: "BCrypt strength 10 is too slow — I'll use 8."**
BCrypt strength 10 (~100ms) is the minimum acceptable. Strength 8 is significantly weaker. Hardware speeds up every year; OWASP recommends adjusting the strength upward over time, not downward.

**Trap: "I store the JWT in localStorage — it's simpler."**
localStorage is readable by any JS on the page. XSS vulnerabilities — including from CDN dependencies — can steal the token. Use httpOnly cookies with SameSite=Strict for browser clients.

**Trap: "Roles in Spring Security must be prefixed with ROLE_."**
When using `hasRole('ADMIN')`, Spring Security automatically prepends `ROLE_`. When using `hasAuthority('ROLE_ADMIN')`, it does not. Mixing the two causes silent authorization failures. Be consistent: use `hasRole` with unprefixed strings, or `hasAuthority` with full strings.

---

## 5. COMPARISON TABLES

### Authentication Mechanisms

| Mechanism         | Stateful | Token location      | CSRF needed | Refresh mechanism |
|-------------------|----------|---------------------|-------------|-------------------|
| HTTP Session      | Yes      | Session cookie      | Yes         | None (session is continuous) |
| JWT (header)      | No       | Authorization header| No          | Refresh token     |
| JWT (httpOnly cookie) | No   | Cookie (auto-sent)  | Yes         | Refresh token     |
| HTTP Basic        | No       | Authorization header| No          | None (credentials sent each time) |
| OAuth2 opaque token | No     | Authorization header| No          | Refresh token     |

### Password Encoding Algorithms

| Algorithm  | Salt   | Speed     | Memory-hard | OWASP Recommendation |
|------------|--------|-----------|-------------|----------------------|
| Plaintext  | No     | Instant   | No          | Never                |
| MD5        | No     | Very fast | No          | Never                |
| SHA-256    | No*    | Fast      | No          | Never (without slow KDF) |
| BCrypt     | Yes    | Slow      | No          | Acceptable (min strength 10) |
| Argon2id   | Yes    | Slow      | Yes         | Preferred (OWASP 2023+) |
| PBKDF2     | Yes    | Slow      | No          | FIPS contexts        |

### RBAC vs ABAC

| Aspect          | RBAC                          | ABAC                              |
|-----------------|-------------------------------|-----------------------------------|
| Decision input  | User roles                    | User + resource + env attributes  |
| Granularity     | Coarse (by role)              | Fine (row-level, field-level)     |
| Complexity      | Low                           | High                              |
| Spring tooling  | hasRole(), @Secured           | @PostAuthorize, policy engine     |
| Use case        | General access control        | Multi-tenant, ownership rules     |

### SecurityFilterChain Key Filters (Order)

| Filter                            | Purpose                                          |
|-----------------------------------|--------------------------------------------------|
| SecurityContextPersistenceFilter  | Loads/saves SecurityContext from session/store   |
| UsernamePasswordAuthenticationFilter | Handles form login                            |
| BearerTokenAuthenticationFilter   | Validates JWT/OAuth2 bearer token                |
| AnonymousAuthenticationFilter     | Sets anonymous principal if no auth yet          |
| ExceptionTranslationFilter        | AuthenticationException→401, AccessDeniedException→403 |
| AuthorizationFilter               | Evaluates authorizeHttpRequests rules            |

---

## 6. CODE SNIPPETS

### Stateless JWT SecurityFilterChain (Spring Security 6 / Spring Boot 3)

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthFilter;
    private final UserDetailsService userDetailsService;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            // Disable CSRF — stateless JWT sent via Authorization header
            .csrf(AbstractHttpConfigurer::disable)

            // CORS — configure allowed origins
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))

            // No session — stateless API
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

            // Authorization rules
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/products/**").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())

            // Add JWT filter before UsernamePasswordAuthenticationFilter
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)

            // Custom 401 / 403 handlers
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(
                    (req, res, e) -> res.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Unauthorized"))
                .accessDeniedHandler(
                    (req, res, e) -> res.sendError(HttpServletResponse.SC_FORBIDDEN, "Forbidden")))
            .build();
        // EXPECTED OUTPUT: Spring Security filter chain registered; stateless, no session
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(10);  // strength 10 = ~100ms per encode
        // EXPECTED OUTPUT: BCrypt hash starting with "$2a$10$..."
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("https://app.example.com"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        config.setAllowCredentials(true);  // required for httpOnly cookie approach
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
        // EXPECTED OUTPUT: CORS headers added to responses for matching origins
    }
}
```

### JWT Authentication Filter

```java
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        final String authHeader = request.getHeader("Authorization");

        // Skip filter if no Bearer token present
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        final String jwt = authHeader.substring(7);

        try {
            final String username = jwtService.extractUsername(jwt);  // validates exp, sig

            // Only authenticate if not already authenticated
            if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);

                if (jwtService.isTokenValid(jwt, userDetails)) {
                    UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                            userDetails,
                            null,                          // credentials — null post-auth
                            userDetails.getAuthorities()); // roles from UserDetails
                    authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request));
                    SecurityContextHolder.getContext().setAuthentication(authToken);
                    // EXPECTED OUTPUT: Authentication set; request proceeds as authenticated
                }
            }
        } catch (JwtException e) {
            // Invalid token — do not set authentication; ExceptionTranslationFilter sends 401
            SecurityContextHolder.clearContext();
        }

        filterChain.doFilter(request, response);
    }
}
```

### Method Security with Ownership Check

```java
@Service
@RequiredArgsConstructor
public class DocumentService {

    private final DocumentRepository documentRepository;

    // Only admin or the document owner can delete
    @PreAuthorize("hasRole('ADMIN') or @documentService.isOwner(#documentId, authentication)")
    @Transactional
    public void delete(UUID documentId) {
        documentRepository.deleteById(documentId);
        // EXPECTED OUTPUT: deletes if caller is ADMIN or document owner; 403 otherwise
    }

    // Called by SpEL — must be public, Spring AOP proxied
    public boolean isOwner(UUID documentId, Authentication auth) {
        return documentRepository.existsByIdAndOwnerEmail(documentId,
            ((UserDetails) auth.getPrincipal()).getUsername());
    }

    // Only the owner can see their own document (post-execution check on return value)
    @PostAuthorize("returnObject.ownerEmail == authentication.name")
    public Document findById(UUID documentId) {
        return documentRepository.findById(documentId)
            .orElseThrow(() -> new EntityNotFoundException("Document not found"));
        // EXPECTED OUTPUT: returns document only if returnObject.ownerEmail matches authenticated user
    }
}
```

---

## 7. RED FLAGS

**Red flag:** "I disable CSRF to make the API simpler."
**Stronger:** CSRF should be disabled only for stateless APIs using the Authorization header. For any session-cookie or httpOnly-cookie based auth, disabling CSRF is a real vulnerability. The decision is based on the auth mechanism, not on preference for simplicity.

**Red flag:** "I extend WebSecurityConfigurerAdapter."
**Stronger:** WebSecurityConfigurerAdapter was removed in Spring Security 6. Spring Boot 3 requires `SecurityFilterChain` beans. Using the old approach will not compile. This signals the candidate has not worked with a Spring Boot 3 codebase.

**Red flag:** "I store JWTs in localStorage — it's the standard approach."
**Stronger:** localStorage is vulnerable to XSS. httpOnly cookies are immune to JS-based token theft. The trade-off is CSRF risk, which is mitigable. OWASP recommends httpOnly cookies for browser clients. localStorage is acceptable only for non-browser environments (mobile, server-to-server).

**Red flag:** "I use BCrypt with strength 4 in production because BCrypt 10 is too slow."
**Stronger:** BCrypt strength 10 (~100ms) is the minimum acceptable. Strength 4 hashes in microseconds and provides negligible protection against offline attacks. The 100ms cost is per-login, not per-request — it is not a performance bottleneck for any reasonable auth flow.

**Red flag:** "Roles and authorities are the same thing in Spring Security."
**Stronger:** Authorities are the generic concept — any string. Roles are a convention: authorities prefixed with `ROLE_`. `hasRole('ADMIN')` checks for authority `ROLE_ADMIN`. `hasAuthority('ADMIN')` checks for authority `ADMIN` exactly. Mixing the two without understanding the prefix causes authorization failures.

**Red flag:** "I put the user's password in the JWT claims so I can validate it."**
**Stronger:** Never put sensitive data in JWT claims. The payload is only Base64-encoded — not encrypted. Anyone who receives the token can decode and read every claim. JWTs should contain only non-sensitive identifiers and authorization data (user ID, email, roles).

---

## 8. CHEAT SHEET

```
FILTER CHAIN ORDER (key filters):
  SecurityContextPersistenceFilter
  → BearerTokenAuthenticationFilter / UsernamePasswordAuthenticationFilter
  → AnonymousAuthenticationFilter
  → ExceptionTranslationFilter  (AuthenticationException→401, AccessDeniedException→403)
  → AuthorizationFilter         (evaluates authorizeHttpRequests rules)

SPRING SECURITY 6 CONFIG:
  No WebSecurityConfigurerAdapter (removed)
  Use @Bean SecurityFilterChain
  Use @EnableMethodSecurity (not @EnableGlobalMethodSecurity)

STATELESS JWT CHECKLIST:
  .csrf(disable)                            ← Authorization header, no cookies
  .sessionManagement(STATELESS)             ← no HttpSession created
  .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
  .authorizeHttpRequests(...)

JWT STRUCTURE: header.payload.signature (Base64URL)
JWT CLAIMS: sub, iat, exp, iss, aud, jti (+ custom)
JWT STORAGE: httpOnly cookie (safest, needs CSRF) | in-memory (refresh-aware) | localStorage (XSS risk)
JWT VALIDATION: signature → exp → iss → aud → blocklist

CSRF: needed for cookie-based auth; not needed for Authorization-header JWT
CORS: browser-only; allowedOrigins("*") + allowCredentials(true) = BLOCKED by browser

PASSWORD ENCODING:
  BCrypt strength 10 = ~100ms (minimum acceptable)
  Argon2id = OWASP preferred (memory-hard)
  DelegatingPasswordEncoder = default in Spring Security (supports migration)
  NEVER: MD5, SHA-256 bare, plaintext

RBAC: hasRole('ADMIN') → checks for ROLE_ADMIN authority
ABAC: @PreAuthorize SpEL | @PostAuthorize on return value | policy engine

METHOD SECURITY:
  @PreAuthorize  = before method, SpEL, can use #params
  @PostAuthorize = after method, checks returnObject
  @PreFilter / @PostFilter = on collection params/returns
```

---

## 9. RAPID-FIRE

Q: What does SecurityContextHolder store?
A: The Authentication object for the current request thread — principal, credentials, authorities.

Q: What replaced WebSecurityConfigurerAdapter in Spring Security 6?
A: SecurityFilterChain @Bean declarations.

Q: What is the difference between authentication and authorization?
A: Authentication = who you are; authorization = what you are allowed to do.

Q: When do you disable CSRF?
A: When using stateless JWT via Authorization header — there is no cookie to forge.

Q: What does ExceptionTranslationFilter do?
A: Maps AuthenticationException to 401 and AccessDeniedException to 403.

Q: What is the minimum acceptable BCrypt strength?
A: 10 (~100ms per hash).

Q: Where is it safest to store JWTs in a browser?
A: httpOnly cookie — JS cannot access it (immune to XSS theft).

Q: What does @PreAuthorize("hasRole('ADMIN')") actually check?
A: Whether the authenticated user has the authority ROLE_ADMIN.

Q: What annotation enables @PreAuthorize in Spring Security 6?
A: @EnableMethodSecurity on a @Configuration class.

Q: What is the difference between hasRole and hasAuthority?
A: hasRole prepends ROLE_ automatically; hasAuthority checks the exact string.

Q: What does SessionCreationPolicy.STATELESS do?
A: Prevents Spring Security from creating or using an HttpSession.

Q: How do you implement JWT revocation?
A: Store the revoked JWT ID (jti) in Redis with TTL; check on each request. Or use short expiry.

Q: What is the difference between CORS and CSRF?
A: CORS restricts which origins browsers allow to make requests; CSRF prevents unwanted authenticated requests leveraging cookies.

Q: What is DelegatingPasswordEncoder?
A: Spring Security's default encoder — stores algorithm prefix in the hash string, enabling migration between algorithms.

Q: What is ABAC and when do you need it over RBAC?
A: Attribute-based access control — needed for row-level permissions (user can only access their own data) that roles alone cannot express.
