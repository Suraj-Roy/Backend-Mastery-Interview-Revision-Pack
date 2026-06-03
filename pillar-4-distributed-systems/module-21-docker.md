# Module 21 — Docker
## Pillar 4: Distributed Systems | Java 21 · Spring Boot 3.x · Docker 26.x

---

## 1. CORE REFRESHER

### Image vs Container

**Image:** A read-only, layered filesystem snapshot defined by a Dockerfile. Immutable. Portable. Each instruction in the Dockerfile (`FROM`, `COPY`, `RUN`, `ENV`) that mutates the filesystem creates a new read-only layer stacked on the previous one. Images are stored in a registry (Docker Hub, ECR, GCR, Artifact Registry).

**Container:** A running (or stopped) instance of an image. Docker adds a thin, writable layer on top of the image layers. All runtime changes (new files, log output, temp data) go into this writable layer, which is discarded when the container is removed. Multiple containers can share the same image layers, saving disk space — those layers are copy-on-write (CoW).

The distinction matters in interviews: "the image is the recipe; the container is the meal." You build an image once and run many containers from it.

### Layers and the Build Cache

Each Dockerfile instruction that produces a filesystem change creates a layer. Docker caches layers: if a layer's instruction and its inputs have not changed since the last build, Docker reuses the cached layer. If any layer changes, all subsequent layers are invalidated.

**Consequence for Java builds:** The most expensive layer is typically `RUN mvn package` or `RUN gradle build` — it downloads all dependencies. If you `COPY . .` before this step, every source file change (including README edits) busts the dependency download layer. The fix is to copy dependency descriptors first, run dependency resolution, then copy source.

**Correct layer ordering for cache efficiency:**
1. `COPY pom.xml .` (or `build.gradle`)
2. `RUN mvn dependency:go-offline` (download and cache dependencies)
3. `COPY src ./src` (source changes only invalidate from here)
4. `RUN mvn package -DskipTests`

### Multi-Stage Builds

A multi-stage Dockerfile uses multiple `FROM` statements. Each `FROM` begins a new stage; you can `COPY --from=<stage>` to pull artifacts across stages. Earlier stages are discarded from the final image unless referenced with `--from`.

**Why multi-stage for Spring Boot:**
The JDK (required to compile) is ~300–600 MB. The JRE needed to run the compiled JAR is much smaller. Without multi-stage, every image you ship includes the full JDK — a security liability (more attack surface) and a size waste. With multi-stage: stage 1 uses a full JDK to build; stage 2 uses a minimal JRE or custom JLink image to run.

Additionally, Spring Boot 3 produces a layered JAR by default. The layers tool (`java -Djarmode=layertools`) extracts the JAR into distinct directories (dependencies, spring-boot-loader, snapshot-dependencies, application) ordered by change frequency. Copying them as separate Docker layers means only the `application` layer (your code) is rebuilt on most CI pushes — the much larger `dependencies` layer is cache-hit.

### Volumes vs Bind Mounts

**Volume:** Managed by Docker (`docker volume create`). Stored in Docker's own storage area (`/var/lib/docker/volumes/`). Independent of the host filesystem path. Portable across hosts when combined with volume drivers. Preferred for persistent container data (database files, upload storage).

**Bind Mount:** Maps a specific host directory or file into the container. `docker run -v /host/path:/container/path`. Host and container see the same files in real time. Used in development to mount source code into a running container for hot reload. Not portable (depends on a specific host path). Can expose sensitive host directories if misconfigured.

**tmpfs Mount:** Memory-backed, non-persistent. Useful for sensitive data (secrets, tokens) that must not be written to disk.

**Rule of thumb:** Production persistent data → volumes. Development code sharing → bind mounts. Secrets in containers → tmpfs or secret management (Docker Swarm secrets, Kubernetes secrets).

### Networking Basics

**Bridge network (default):** Containers on the same bridge network communicate by container name. Containers on different networks are isolated. Docker Compose creates a project-specific bridge network automatically; all services in the `docker-compose.yml` join it and can reach each other by service name.

**Host network:** Container shares the host's network stack. No network isolation. Useful for performance-critical network applications on Linux; not available on Docker Desktop (Mac/Windows).

**None:** No network access. Maximum isolation.

**Port publishing:** `EXPOSE` in Dockerfile is documentation only (does not actually publish). `-p 8080:8080` or `ports: "8080:8080"` in Compose maps host port to container port.

**DNS in Compose:** Service name acts as hostname. `http://postgres:5432` from the app container resolves to the `postgres` service container. This is the mechanism Spring Boot uses to connect to databases in local dev (`spring.datasource.url=jdbc:postgresql://postgres:5432/mydb`).

### Image Size and Optimisation

1. **Use a minimal base image.** `eclipse-temurin:21-jre-alpine` (~100 MB) vs `eclipse-temurin:21-jdk` (~400 MB). For production consider distroless (`gcr.io/distroless/java21`) — no shell, no package manager, minimal attack surface.
2. **Multi-stage build** removes the build toolchain (Maven, Gradle, JDK) from the final image.
3. **Exploit layered JARs** so the large dependency layer is cache-hit on most builds.
4. **Combine RUN commands** with `&&` to reduce layer count: `RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*`.
5. **Use `.dockerignore`** to exclude `target/`, `.git/`, `*.md` from the build context — large build contexts slow the daemon.
6. **Non-root user.** Run as a non-root user for security: `RUN addgroup -S appgroup && adduser -S appuser -G appgroup` then `USER appuser`.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**"Why use a multi-stage Dockerfile?"**
"A multi-stage build lets me use a full JDK image to compile and package the application, then copy only the compiled artifact into a minimal JRE-only base image for the final production image. The JDK can be hundreds of megabytes and includes compilers and tools that have no business being in a production container — they increase attack surface and pull size. The final image is typically 80–90% smaller. For Spring Boot specifically, I also use layered JAR extraction so only the application code layer is rebuilt on CI when I push a code change, keeping build times fast."

**"What is the difference between a volume and a bind mount?"**
"A volume is managed entirely by Docker — I create it with `docker volume create`, Docker stores it in its own data area, and it persists independently of any container lifecycle. It's portable and the right choice for production database files or user uploads. A bind mount maps a specific host filesystem path directly into the container, so both sides see the same files in real time. I use bind mounts in development to mount my source code or config files into a running container for hot reload, but I'd never use them in production for data persistence because they depend on a specific host path."

**"How do containers on a Docker Compose network find each other?"**
"Docker Compose creates an isolated bridge network for the project and registers each service's name as a DNS entry on that network. So if my `docker-compose.yml` has a service named `postgres`, any other service in the same Compose file can reach it via the hostname `postgres`. Spring Boot's `application.yml` would have `spring.datasource.url: jdbc:postgresql://postgres:5432/mydb`. No IP addresses needed — Docker handles the DNS resolution automatically."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is the difference between an image and a container?**
An image is a read-only, immutable, layered filesystem built from a Dockerfile. A container is a running process that uses an image as its filesystem base, with a thin writable layer on top for runtime changes. Multiple containers can run from the same image simultaneously, each with their own writable layer. When a container is deleted, its writable layer is discarded; the underlying image is unchanged.

**[Junior] Q2: What does `EXPOSE` do in a Dockerfile?**
`EXPOSE` is documentation — it tells users and tooling which port the application listens on, but it does not actually publish or open that port on the host. Publishing happens at runtime with `-p host:container` or in Compose with `ports`. Not including `EXPOSE` doesn't prevent publishing; it just means the intent is undocumented.

**[Junior] Q3: What is a `.dockerignore` file and why does it matter?**
`.dockerignore` lists files and directories to exclude from the build context sent to the Docker daemon. Without it, `COPY . .` sends everything including `target/` (compiled JARs), `.git/` (full repository history), and `node_modules/`. Large build contexts slow every build because the entire context is transferred to the daemon before any layer is processed. `.dockerignore` is equivalent to `.gitignore` for Docker.

**[Junior] Q4: What is the difference between `CMD` and `ENTRYPOINT`?**
`ENTRYPOINT` sets the executable that always runs. `CMD` provides default arguments to the entrypoint (or the default command if no entrypoint is set). If both are set, `CMD` arguments are passed to the `ENTRYPOINT` executable. When running a container, any arguments on the command line override `CMD` but not `ENTRYPOINT`. For a Spring Boot app: `ENTRYPOINT ["java"]` and `CMD ["-jar", "app.jar"]` — you can override the JAR name without changing the entrypoint. Always use JSON array (exec) form, not shell form — shell form wraps the command in `/bin/sh -c`, preventing signal forwarding.

**[Junior] Q5: What is Docker Compose used for?**
Docker Compose defines and runs multi-container applications from a single `docker-compose.yml` file. It handles: creating a shared network, starting services in dependency order (via `depends_on`), mapping ports, mounting volumes, and injecting environment variables. It is the standard tool for local development of microservices — run `docker compose up` to start the entire stack (app + database + Redis + etc.) with one command.

**[Mid] Q6: How does Docker layer caching work, and how do you optimise it for Java builds?**
Docker caches each instruction layer. If the instruction and all its inputs are identical to a previous build, the cached layer is reused. Invalidating any layer busts all layers after it. For Java: `COPY . .` before `RUN mvn package` means every source change (even a comment) triggers a full Maven dependency download. Optimise by copying `pom.xml` first, running `mvn dependency:go-offline`, then copying source. Dependencies are downloaded once and cached; subsequent builds only re-run compilation.

**[Mid] Q7: Explain multi-stage builds and their benefit for Spring Boot.**
Multi-stage: multiple `FROM` statements in one Dockerfile; each stage is independent; `COPY --from=stage` transfers artifacts between stages; earlier stages are not in the final image. For Spring Boot: Stage 1 (builder) uses `eclipse-temurin:21-jdk` to compile and `mvn package`. Stage 2 (runtime) uses `eclipse-temurin:21-jre-alpine` and copies only the JAR. Final image has no Maven, no JDK, no source code — just the JRE and the application. Typical size reduction: 400 MB → 120 MB. Security benefit: smaller attack surface.

**[Mid] Q8: What is a Docker volume and when would you use one?**
A Docker volume is a named, Docker-managed storage unit persisted outside the container's writable layer. It survives container removal and replacement. Use volumes for: database data files (PostgreSQL `pgdata`), file uploads, any state that must outlive a container's lifecycle. In production with orchestration (Kubernetes), volumes are backed by cloud storage (EBS, GCS Persistent Disk). Volumes are preferred over bind mounts in production because they're portable and Docker manages their lifecycle.

**[Mid] Q9: What networking mode does Docker Compose use by default?**
By default, Docker Compose creates a bridge network per project. All services in the Compose file are attached to this network. Services can communicate by service name (Docker handles internal DNS). The network is isolated from the host and from other Compose projects. Each service's ports are only reachable from outside if explicitly published with `ports`.

**[Mid] Q10: How do you pass secrets into a Docker container safely?**
Options (worst to best): (1) Environment variables — visible in `docker inspect`, process lists; avoid for sensitive secrets. (2) Build-time `--build-arg` — embedded in image layer history; never for secrets. (3) Mounted secret file — mount a file at a path the app reads at startup (not baked into the image). (4) Docker secrets (Swarm mode) — secrets are distributed securely to containers, mounted as tmpfs files at `/run/secrets/`. (5) External secret manager — Vault, AWS Secrets Manager, GCP Secret Manager — the app fetches secrets at runtime via API. In Kubernetes: use Kubernetes Secrets (base64-encoded, backed by etcd encryption at rest) mounted as volumes or synced via external-secrets operator.

**[Senior] Q11: How would you minimise Docker image size for a Spring Boot production image?**
Strategy: (1) Multi-stage build — builder stage uses JDK; runtime stage uses JRE. (2) Layered JAR extraction — split JAR into 4 layers (dependencies, spring-boot-loader, snapshot-dependencies, application); copy each as a separate Docker layer so CI rebuilds only the 1–5 MB application layer on code changes. (3) `eclipse-temurin:21-jre-alpine` (~100 MB) or distroless Java 21 (~80 MB) as base. (4) Non-root user — security baseline. (5) `.dockerignore` excludes build artifacts, VCS data. (6) `RUN` command consolidation and cache-busting (`rm -rf /var/lib/apt/lists/*`). Result: ~120–150 MB image vs ~500 MB naive image.

**[Senior] Q12: Walk through the layered JAR approach for Spring Boot 3.**
Spring Boot 3's Maven/Gradle plugin produces a layered JAR by default. Extract with `java -Djarmode=layertools -jar app.jar extract --destination extracted/`. This produces directories: `dependencies/` (stable third-party JARs), `spring-boot-loader/` (Spring Boot loader classes), `snapshot-dependencies/` (SNAPSHOT JARs), `application/` (your compiled classes and resources). In the Dockerfile, `COPY` each as a separate layer in order from most-stable to least-stable. On a typical code change, only the `application/` layer changes — CI pushes are fast because Docker reuses the cached `dependencies/` layer.

**[Senior] Q13: How does Docker handle networking between containers on different Compose projects?**
By default, each Compose project gets its own isolated bridge network. Containers in different projects cannot reach each other by service name. To connect them: (1) define a shared external network in both Compose files (`networks: shared: external: true`) and create it first with `docker network create shared`. (2) Use `--network host` for direct host network access (Linux only). (3) For production, use a service mesh (Istio, Linkerd) or the orchestration platform's networking (Kubernetes Services) instead of relying on Docker bridge networking.

---

## 4. GOTCHAS & TRAPS

**Trap: "EXPOSE publishes the port."**
Wrong. `EXPOSE` is metadata only. The port is not accessible from the host unless you use `-p` at runtime or `ports:` in Compose.

**Trap: "Running as root in a container is fine because it's isolated."**
Dangerous. Container isolation is not perfect — privileged containers, volume mounts, and kernel vulnerabilities can allow root container escape. Run as a non-root user. Use `USER appuser` in Dockerfile.

**Trap: "I'll use shell form for ENTRYPOINT: `ENTRYPOINT java -jar app.jar`."**
Shell form wraps the command in `/bin/sh -c java -jar app.jar`. The shell process (PID 1) does not forward signals (SIGTERM) to the Java process. On `docker stop`, the container waits the full 10-second grace period then gets SIGKILL — causing unclean JVM shutdown. Use exec form: `ENTRYPOINT ["java", "-jar", "app.jar"]`.

**Trap: "Docker Compose `depends_on` waits for the service to be ready."**
Wrong. `depends_on` waits for the container to start (i.e., Docker reports it running), not for the application inside to be healthy (e.g., Postgres accepting connections). Use `depends_on: condition: service_healthy` with a `healthcheck` defined on the dependency service, or implement retry logic in your application's startup.

**Trap: "Each `RUN apt-get install` creates a small layer, so many small RUN commands are fine."**
Wrong on two counts: more layers mean larger total image size because layer metadata overhead accumulates; and each `apt-get update` in a separate `RUN` may fetch a stale package list. Combine: `RUN apt-get update && apt-get install -y package && rm -rf /var/lib/apt/lists/*` in a single `RUN`.

**Trap: "I can store secrets in environment variables safely."**
Environment variables are exposed in `docker inspect`, `/proc/1/environ` (root-readable), and often in logs. They are not safe for high-value secrets. Use secrets management (Vault, cloud KMS) or Docker/Kubernetes secrets mounted as tmpfs files.

**Trap: "`docker commit` is a good way to build production images."**
`docker commit` creates an image from a running container's state. The result is opaque — no reproducibility, no layer audit trail, no cache efficiency. Always use Dockerfiles for reproducible, auditable builds.

---

## 5. COMPARISON TABLES

### Volume vs Bind Mount vs tmpfs

| Type | Managed By | Persistence | Portability | Use Case |
|---|---|---|---|---|
| Volume | Docker | Survives container removal | Portable | DB files, uploads, prod state |
| Bind Mount | Host FS | Depends on host path | Not portable | Dev code sharing, config injection |
| tmpfs | Memory | Lost on container stop | N/A | Secrets, temp data that must not persist |

### CMD vs ENTRYPOINT

| Aspect | CMD | ENTRYPOINT |
|---|---|---|
| Overridable at runtime? | Yes (any `docker run` argument) | Only with `--entrypoint` flag |
| Purpose | Default arguments / default command | Fixed executable |
| Shell vs Exec form | Both; exec form preferred | Both; exec form required for signal forwarding |
| Combined use | CMD provides args to ENTRYPOINT | ENTRYPOINT defines the binary |

### Image Base Options for Spring Boot 3

| Base Image | Size (approx) | Shell | Attack Surface | Use Case |
|---|---|---|---|---|
| eclipse-temurin:21-jdk | ~400 MB | bash | High (build tools) | Build stage only |
| eclipse-temurin:21-jre | ~220 MB | bash | Medium | General production |
| eclipse-temurin:21-jre-alpine | ~100 MB | sh | Low | Production (check musl compat) |
| gcr.io/distroless/java21 | ~80 MB | None | Minimal | Security-hardened production |

### Docker Compose `depends_on` Conditions

| Condition | Waits For |
|---|---|
| `service_started` (default) | Container is running (not app-ready) |
| `service_healthy` | Container healthcheck returns healthy |
| `service_completed_successfully` | Container exited with code 0 (init containers) |

---

## 6. CODE & SNIPPETS

### Multi-Stage Dockerfile — Spring Boot 3 with Layered JAR

```dockerfile
# ─── Stage 1: Build ───────────────────────────────────────────────────────────
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /build

# Copy dependency descriptors first → cache this layer independently of source
COPY pom.xml .
COPY .mvn/ .mvn/
COPY mvnw .
RUN chmod +x mvnw && ./mvnw dependency:go-offline -q
# EXPECTED OUTPUT: all Maven dependencies downloaded; this layer is cached until pom.xml changes

# Now copy source (invalidates only from here on source change)
COPY src ./src
RUN ./mvnw package -DskipTests -q
# EXPECTED OUTPUT: target/myapp-1.0.0.jar built

# Extract layered JAR for optimised Docker layers
RUN java -Djarmode=layertools -jar target/*.jar extract --destination /build/extracted
# EXPECTED OUTPUT: /build/extracted/{dependencies,spring-boot-loader,snapshot-dependencies,application}

# ─── Stage 2: Runtime ─────────────────────────────────────────────────────────
FROM eclipse-temurin:21-jre-alpine AS runtime

# Non-root user — security baseline
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
WORKDIR /app

# Copy layers from most-stable to least-stable (maximises cache hits)
COPY --from=builder /build/extracted/dependencies/ ./
COPY --from=builder /build/extracted/spring-boot-loader/ ./
COPY --from=builder /build/extracted/snapshot-dependencies/ ./
COPY --from=builder /build/extracted/application/ ./
# EXPECTED OUTPUT: /app has org/, BOOT-INF/, META-INF/ (Spring Boot exploded layout)

USER appuser

# Exec form — ensures SIGTERM reaches JVM, not swallowed by shell
ENTRYPOINT ["java", \
  "-XX:MaxRAMPercentage=75.0", \
  "-XX:+UseZGC", \
  "org.springframework.boot.loader.launch.JarLauncher"]

# EXPECTED OUTPUT: Spring Boot starts with ZGC, using max 75% of container memory limit
# Image size: ~120 MB (vs ~500 MB naive single-stage with JDK)
```

### Docker Compose — Spring Boot + PostgreSQL + Redis

```yaml
# docker-compose.yml
version: "3.9"

services:
  app:
    build:
      context: .
      target: runtime         # use the runtime stage only
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/mydb
      SPRING_DATASOURCE_USERNAME: myuser
      SPRING_DATASOURCE_PASSWORD: secret
      SPRING_DATA_REDIS_HOST: redis
    depends_on:
      postgres:
        condition: service_healthy   # wait for postgres healthcheck
      redis:
        condition: service_started
    networks:
      - backend

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data   # named volume — persists on docker compose down
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U myuser -d mydb"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    networks:
      - backend

volumes:
  pgdata:

networks:
  backend:
    driver: bridge

# EXPECTED OUTPUT:
#   docker compose up --build → builds app image, starts postgres, waits for healthy,
#   starts redis, starts app. App reaches postgres at "postgres:5432" and redis at "redis:6379"
```

### .dockerignore

```
target/
.git/
.github/
.mvn/wrapper/maven-wrapper.jar
**/*.md
**/*.log
.DS_Store
*.iml
.idea/
```

### JVM Flags for Containerised Spring Boot (Java 21)

```dockerfile
# Recommended JVM flags for containers
ENTRYPOINT ["java", \
  # Respect container memory limits (cgroup v2) — critical, prevents OOMKill
  "-XX:MaxRAMPercentage=75.0", \
  # ZGC: low-latency GC, good for containerised services with predictable response times
  "-XX:+UseZGC", \
  # Print GC logs to stdout for container log aggregation
  "-Xlog:gc*:stdout:time,uptime,level,tags", \
  # CDS (Class Data Sharing) archive for faster startup — pre-generate with -Xshare:dump
  "-Xshare:on", \
  "org.springframework.boot.loader.launch.JarLauncher"]
# EXPECTED OUTPUT: app starts with container-aware memory, ZGC, GC logs to stdout
# Without MaxRAMPercentage, JVM uses host memory sizing → OOMKill in low-memory containers
```

---

## 7. RED FLAGS

**Red flag:** "I use `docker commit` to create my production images."
Why it's wrong: images created via `docker commit` are opaque blobs — no reproducibility, no cache efficiency, no Dockerfile audit trail. Any CI system rebuild will produce a different result.
Stronger answer: "All images are built from version-controlled Dockerfiles in CI. Multi-stage builds ensure the build process is reproducible, auditable, and cache-efficient."

**Red flag:** "`EXPOSE 8080` makes the port accessible from my host."
Why it's wrong: `EXPOSE` is documentation metadata. Port access requires `-p 8080:8080` at runtime.
Stronger answer: "`EXPOSE` documents intent. I publish ports explicitly with `-p` in `docker run` or `ports:` in Compose."

**Red flag:** "I run the Java process as root inside the container — it's isolated anyway."
Why it's weak: container isolation has had exploitable vulnerabilities. Running as root amplifies the blast radius. Security auditors and container scanners will flag this.
Stronger answer: "I create a non-root system user in the Dockerfile and switch to it with `USER`. This follows the principle of least privilege and passes most container security scan policies."

**Red flag:** "I use `ENTRYPOINT java -jar app.jar` (shell form) for the Spring Boot startup command."
Why it's wrong: shell form runs `/bin/sh -c java -jar app.jar`. The shell is PID 1 and does not forward SIGTERM to Java. On `docker stop`, Java gets SIGKILL after the grace period — no clean shutdown, in-flight requests dropped, @PreDestroy not called.
Stronger answer: "I always use exec (JSON array) form: `ENTRYPOINT [\"java\", \"-jar\", \"app.jar\"]`. The Java process becomes PID 1 and receives signals directly."

**Red flag:** "I store my database password in ENV in the Dockerfile."
Why it's wrong: ENV values baked into a Dockerfile layer are visible in image history (`docker image history`), in the registry, and to anyone who pulls the image.
Stronger answer: "Secrets are never in Dockerfiles or Compose environment variables for production. I use Docker secrets, Kubernetes secrets with external-secrets operator, or a secrets manager like Vault or AWS Secrets Manager."

---

## 8. CHEAT SHEET

```
DOCKER QUICK REFERENCE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IMAGE vs CONTAINER
  Image: read-only, layered, immutable snapshot
  Container: running process + thin writable layer on top of image

LAYER CACHE RULES
  Any change to instruction or its inputs → invalidates all subsequent layers
  Order Dockerfile from: least-changing → most-changing
  Java optimal order: FROM → COPY pom.xml → RUN download deps → COPY src → RUN build

MULTI-STAGE BUILD (Spring Boot 3)
  Stage 1 (builder): eclipse-temurin:21-jdk → mvn package → java -Djarmode=layertools extract
  Stage 2 (runtime): eclipse-temurin:21-jre-alpine → COPY --from=builder → USER appuser

LAYERED JAR LAYERS (change frequency: low → high)
  dependencies/ → spring-boot-loader/ → snapshot-dependencies/ → application/
  On code change: only application/ layer rebuilds (< 5 MB typically)

BASE IMAGE SIZES (approx, Java 21)
  eclipse-temurin:21-jdk        ~400 MB  (builder only)
  eclipse-temurin:21-jre        ~220 MB
  eclipse-temurin:21-jre-alpine ~100 MB  (production default)
  distroless/java21              ~80 MB  (no shell, max security)

CMD vs ENTRYPOINT
  ENTRYPOINT: fixed executable, not overridable by docker run args
  CMD: default args; overridden by any docker run argument
  Use EXEC form (JSON array) for signal forwarding — REQUIRED for graceful shutdown

VOLUMES vs BIND MOUNTS
  Volume:     docker-managed, portable, persistent → production DB files
  Bind mount: host path mapped in, real-time sync → dev hot reload
  tmpfs:      memory-only, non-persistent → secrets, temp sensitive data

NETWORKING
  Default (bridge): containers isolated; same network talk by name
  Compose: auto-creates project bridge network; service names = DNS hostnames
  Host: shares host stack; Linux only; no isolation

SIGNALS & PID 1
  exec form ENTRYPOINT ["java", ...] → Java = PID 1 → receives SIGTERM → graceful shutdown
  shell form ENTRYPOINT java ...    → sh = PID 1 → SIGTERM lost → SIGKILL after grace period

JVM CONTAINER FLAGS
  -XX:MaxRAMPercentage=75.0   respect cgroup memory limit (CRITICAL)
  -XX:+UseZGC                 low-latency GC for services
  -Xlog:gc*:stdout            GC logs → container log aggregator

KEY COMPOSE SETTINGS
  depends_on condition: service_healthy  → wait for healthcheck (not just start)
  healthcheck test/interval/retries      → define on DB/Redis services
  volumes (named)                        → persist data across compose down

SECURITY CHECKLIST
  [ ] Non-root USER in Dockerfile
  [ ] No secrets in ENV / Dockerfile
  [ ] Exec form ENTRYPOINT
  [ ] .dockerignore excludes target/, .git/
  [ ] Minimal base image (JRE not JDK)
  [ ] Read-only filesystem where possible (--read-only)
```

---

## 9. RAPID-FIRE

1. **What is the difference between an image and a container?** Image is immutable read-only layers; container is a running process with a writable layer on top.
2. **Does `EXPOSE` open a port on the host?** No — it is documentation only. Use `-p` or `ports:` to publish.
3. **What is a multi-stage build?** A Dockerfile with multiple `FROM` statements; artifacts are copied between stages; earlier stages are excluded from the final image.
4. **Why use a multi-stage build for Java?** To keep the JDK (build tool) out of the production image; the final image only contains the JRE and the compiled JAR — smaller, fewer vulnerabilities.
5. **What is a layered JAR?** A Spring Boot JAR split into dependency/loader/snapshot/application layers so Docker can cache the large, stable dependency layer separately from the frequently-changing application code.
6. **What does `COPY pom.xml . && RUN mvn dependency:go-offline` before `COPY src .` achieve?** Dependencies are downloaded and cached in a separate layer; only a `pom.xml` change busts that layer, not every source change.
7. **What is the difference between a volume and a bind mount?** Volume: Docker-managed, portable, survives container removal — use for production data. Bind mount: host directory mapped in, real-time sync — use for dev hot reload.
8. **How do Compose services find each other by name?** Docker Compose creates a project bridge network; service names are registered as DNS hostnames on that network.
9. **Why is exec form ENTRYPOINT required for graceful shutdown?** Shell form makes `/bin/sh` PID 1, which doesn't forward SIGTERM to Java. Exec form makes Java PID 1, which receives and handles SIGTERM for graceful shutdown.
10. **What does `-XX:MaxRAMPercentage=75.0` do?** Tells the JVM to limit its heap to 75% of the container's memory limit (cgroup), preventing OOMKill from the container runtime.
11. **What does `depends_on: condition: service_healthy` do?** Waits until the dependency service's Docker healthcheck returns healthy before starting the dependent service.
12. **How do you exclude files from the Docker build context?** Add them to `.dockerignore` — equivalent to `.gitignore` for Docker builds.
13. **What does `docker compose down -v` do?** Stops and removes containers AND deletes named volumes — destroys all persisted data. Omit `-v` to preserve volumes.
14. **When would you use a tmpfs mount?** For sensitive runtime data (tokens, secrets) that must never be written to disk and is only needed for the lifetime of the container.
15. **What base image would you use for a Spring Boot 3 production container?** `eclipse-temurin:21-jre-alpine` for a good size/compatibility balance, or `gcr.io/distroless/java21` for maximum security hardening.
