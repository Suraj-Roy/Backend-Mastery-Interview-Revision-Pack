# Module 11 — Maven & Gradle

---

## 1. CORE REFRESHER

### Maven Build Lifecycle
Maven defines three built-in lifecycles. The **default** lifecycle (the one that matters) has these key phases in order:

```
validate → compile → test → package → verify → install → deploy
```

Running a phase executes all preceding phases first. `mvn package` compiles, runs tests, then packages. `mvn install` does all of that plus installs the artifact to the local `~/.m2` repository.

Other lifecycle phases you will be asked about:
- `mvn clean` — deletes the `target/` directory (separate lifecycle).
- `mvn test-compile` — compiles test sources only.
- `mvn verify` — runs integration tests and checks (e.g., jacoco coverage thresholds).
- `mvn site` — generates project documentation site (separate lifecycle).

Each phase is bound to zero or more **plugin goals**. The `maven-compiler-plugin:compile` goal is bound to the `compile` phase by default. Plugins execute the actual work; phases are ordering anchors.

### Dependency Scopes

| Scope | Compile classpath | Test classpath | Runtime classpath | Packaged? |
|---|---|---|---|---|
| `compile` (default) | Yes | Yes | Yes | Yes |
| `provided` | Yes | Yes | No | No |
| `runtime` | No | Yes | Yes | Yes |
| `test` | No | Yes | No | No |
| `system` | Yes | Yes | No | No (local jar ref) |
| `import` | N/A | N/A | N/A | N/A (BOM only) |

`provided` — needed to compile but supplied by the container at runtime (servlet-api, lombok).
`runtime` — not needed to compile (interface only used) but needed at runtime (JDBC driver, SLF4J implementation).
`test` — only for tests (JUnit, Mockito, Testcontainers).

### Transitive Dependencies and Conflict Resolution
If A depends on B which depends on C, then A transitively depends on C. Maven resolves the dependency graph and includes C on A's classpath. This is powerful but causes **version conflicts** when two paths in the graph bring in different versions of the same artifact.

**Nearest-wins rule (Maven)**: The version chosen is the one at the *shortest path depth* from the root POM. If two paths have equal depth, the first-declared one wins. This is predictable but not always correct — you may need to explicitly declare the version you want in your POM to override a transitive choice.

**Dependency exclusion**: Use `<exclusion>` inside a `<dependency>` block to exclude a specific transitive artifact (e.g., exclude commons-logging when using SLF4J).

**Gradle's conflict resolution**: By default, Gradle chooses the highest version among all requested versions (not nearest-wins). This is generally safer but can break things when a library is incompatible with a newer version. Override with `resolutionStrategy.force('group:artifact:version')`.

### BOM (Bill of Materials)
A BOM is a special POM (packaging type `pom`) that declares a `<dependencyManagement>` section. It centralizes version decisions for a set of related artifacts. Consumers import it with `scope=import` in their `<dependencyManagement>`. They then declare dependencies without a version — the BOM supplies it.

Spring Boot's parent POM is effectively a BOM. `spring-boot-dependencies` manages hundreds of third-party library versions tested to work together. This is why a new Spring Boot project almost never declares explicit versions for common dependencies.

```xml
<!-- Maven: import a BOM -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.3.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- No version needed — BOM manages it -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

In Gradle, the equivalent is `platform('org.springframework.boot:spring-boot-dependencies:3.3.0')` in the dependencies block.

### Multi-Module Project Layout
A multi-module project has a root POM (packaging=`pom`) that lists child modules. Each child has its own `pom.xml` and the root coordinates the build.

```
my-project/
├── pom.xml                     ← root POM, packaging=pom, lists <modules>
├── my-api/
│   └── pom.xml                 ← parent = root POM
├── my-service/
│   └── pom.xml                 ← depends on my-api
└── my-web/
    └── pom.xml                 ← depends on my-service
```

Benefits: single `mvn install` builds all modules in dependency order; shared dependency management in the root BOM; `mvn -pl my-service -am` builds only a subset.

### Gradle vs Maven Key Differences
- **Build file**: Maven uses XML (`pom.xml`); Gradle uses Kotlin DSL (`build.gradle.kts`) or Groovy DSL (`build.gradle`) — imperative and programmable.
- **Incremental builds**: Gradle tracks task inputs/outputs and skips tasks whose inputs haven't changed. Maven has limited incremental support.
- **Caching**: Gradle has a build cache (local + remote); skips tasks with cached outputs. Significant for large monorepos.
- **Performance**: Gradle is typically faster for incremental builds; Maven is faster for clean builds of simple projects.
- **Convention**: Maven is more opinionated (fixed lifecycle); Gradle is more flexible but requires more configuration.
- **Spring Boot default**: Spring Initializr offers both; Gradle (Kotlin DSL) is increasingly the recommendation for new projects.

---

## 2. HOW TO EXPLAIN IT OUT LOUD

**Maven vs Gradle — which and why:**
"Both are solid choices, and most teams already have one established so the decision is rarely fresh. Maven has the edge in predictability and IDE support — its fixed lifecycle and XML structure mean everyone knows exactly what a build does and there are almost no surprises across team members. Gradle wins on performance in large or monorepo codebases: its incremental task execution and build cache mean you only recompile what changed. For a new greenfield Spring Boot project I'd choose Gradle with Kotlin DSL — you get type-safe build scripts, faster incremental builds, and it's what Spring's own projects use. For a team with existing Maven expertise and no performance complaints, there is no reason to switch."

**Dependency conflict resolution:**
"Maven uses nearest-wins: whichever version is closer to the root in the dependency tree wins. If two paths have equal depth, declaration order wins. This means a transitive version can quietly override your expected version. The right move is to explicitly declare the version you want in your own POM — that puts it at depth 1, winning over everything. Gradle by default picks the highest version, which avoids some problems but creates others when APIs change between versions."

---

## 3. INTERVIEW Q&A

**[Junior] Q1: What is the difference between mvn package and mvn install?**
`mvn package` compiles sources, runs tests, and produces the output artifact (JAR or WAR) in the `target/` directory. `mvn install` does everything `package` does and additionally copies the artifact to the local Maven repository at `~/.m2/repository`, making it available as a dependency for other local projects.

**[Junior] Q2: What is the purpose of the provided scope?**
`provided` means the dependency is available on the compile classpath (so the code compiles) but should not be packaged into the output artifact. The dependency will be supplied by the runtime container. Classic examples: `javax.servlet:servlet-api` (provided by Tomcat/Jetty), `lombok` (annotation processing only, not needed at runtime), and Java EE APIs when deploying to an application server.

**[Junior] Q3: What is a Maven wrapper (mvnw) and why is it in most repos?**
The Maven wrapper is a shell script (`mvnw` / `mvnw.cmd`) that downloads a specific Maven version declared in `.mvn/wrapper/maven-wrapper.properties` and runs the build with it. This guarantees that all developers and CI servers use the same Maven version without requiring Maven to be pre-installed. Spring Initializr includes it in every generated project.

**[Mid] Q4: How does Spring Boot manage versions for its dependencies?**
Spring Boot provides `spring-boot-starter-parent` (a parent POM) which inherits from `spring-boot-dependencies`. This BOM contains `<dependencyManagement>` entries for hundreds of tested-compatible library versions. When you add `spring-boot-starter-web` without a version, Maven/Gradle resolves the version from the BOM. This is why a new Spring Boot project "just works" without specifying versions for Jackson, SLF4J, Hibernate, etc.

**[Mid] Q5: What is the difference between dependencyManagement and dependencies in Maven?**
`<dependencies>` adds a dependency to the classpath of the current project. `<dependencyManagement>` declares version and scope information that will be *inherited* by child modules or used to resolve transitive versions, but does not add the dependency to the current project's classpath. It is purely a version-pinning mechanism. Child modules can declare the dependency without a version and inherit the managed version.

**[Mid] Q6: How do you exclude a transitive dependency in Maven?**
Add an `<exclusions>` block inside the `<dependency>` declaration:
```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```
The excluded artifact will not appear on the classpath from this dependency path. Use `mvn dependency:tree` to diagnose what is bringing in an unwanted transitive dependency.

**[Mid] Q7: What is the build cache in Gradle and why does it matter?**
Gradle's build cache stores the outputs of tasks (compiled classes, processed resources) keyed by a hash of all task inputs (source files, configuration, classpath). On a subsequent build, if all inputs are unchanged, Gradle skips the task and restores from cache. The cache can be shared remotely (a cache server), meaning a CI build that already compiled a module can share that output with a developer's local build. For large multi-module projects, this can reduce build times from minutes to seconds for incremental changes.

**[Senior] Q8: How do you resolve a version conflict in Maven where you need a specific transitive version?**
Three approaches: (1) **Direct declaration** — declare the desired artifact with the desired version in your own `<dependencies>`. Depth-1 always wins over any transitive depth. (2) **dependencyManagement override** — add the artifact to `<dependencyManagement>` with the desired version; Maven uses it as the authoritative version for all transitive paths. (3) **Exclusion + explicit** — exclude the transitive artifact from the dependency bringing in the wrong version, then add the correct version directly. Run `mvn dependency:tree` to verify the resolution.

---

## 4. GOTCHAS & TRAPS

**Trap: runtime scope driver not packaged**
If you declare a JDBC driver as `provided` instead of `runtime`, it compiles fine but fails at runtime with "No suitable driver found." Drivers are needed at runtime, not compile time — use `runtime` scope (or default `compile` if you are being lazy).

**Trap: Maven nearest-wins silently downgrading a dependency**
You add library X which requires jackson 2.17. An existing transitive dependency at depth 1 brings in jackson 2.14. Maven silently picks 2.14. X breaks at runtime with a method-not-found error. Detection: `mvn dependency:tree -Dincludes=com.fasterxml.jackson.core`. Fix: add the desired jackson version explicitly in `<dependencyManagement>` or directly in `<dependencies>`.

**Trap: test scope leaking into compilation**
Declaring JUnit or Mockito with `compile` scope (or no scope) packages them into your production JAR and exposes test framework classes to production code, bloating the artifact. Always use `test` scope for test libraries.

**Trap: mvn test running integration tests accidentally**
Maven's Surefire plugin runs `*Test.java` and `Test*.java` by convention. If you name integration tests `*IT.java` and use Failsafe plugin, they run in the `verify` phase. If all tests are named `*Test.java`, `mvn test` runs them all including slow integration tests. Follow the naming convention and use Failsafe.

---

## 5. COMPARISON TABLES

### Maven vs Gradle

| Aspect | Maven | Gradle |
|---|---|---|
| Build file | XML (pom.xml) | Kotlin/Groovy DSL |
| Lifecycle | Fixed phases | Flexible task graph |
| Incremental builds | Limited | First-class (input/output tracking) |
| Build cache | No | Yes (local + remote) |
| Conflict resolution | Nearest-wins | Highest-version (default) |
| Learning curve | Lower | Higher |
| IDE support | Excellent | Excellent |
| Spring Boot default | Yes (both supported) | Increasing preference |

### Maven Lifecycle Phases (default, key phases)

| Phase | What happens |
|---|---|
| validate | Validate POM structure |
| compile | Compile src/main/java |
| test | Run unit tests (Surefire) |
| package | Create JAR/WAR in target/ |
| verify | Run integration tests (Failsafe), checks |
| install | Copy artifact to ~/.m2 |
| deploy | Upload artifact to remote repository |

---

## 6. CODE/SNIPPETS

### Minimal Spring Boot 3.x pom.xml

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.0</version>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>my-service</artifactId>
    <version>1.0.0-SNAPSHOT</version>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <!-- No version: inherited from spring-boot-starter-parent BOM -->
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
            <!-- No version: BOM manages it -->
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <!-- Creates executable fat JAR on mvn package -->
            </plugin>
        </plugins>
    </build>
</project>
```

### Equivalent build.gradle.kts (Gradle Kotlin DSL)

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.3.0"
    id("io.spring.dependency-management") version "1.1.5"
}

group = "com.example"
version = "1.0.0-SNAPSHOT"
java.sourceCompatibility = JavaVersion.VERSION_21

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    runtimeOnly("org.postgresql:postgresql")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

// EXPECTED OUTPUT of `./gradlew build`:
// > Task :compileJava UP-TO-DATE       (cached, no source changes)
// > Task :test PASSED
// > Task :bootJar
// BUILD SUCCESSFUL in 4s
```

---

## 7. RED FLAGS

**Red flag: "I just use compile scope for everything."**
Stronger answer: Scope leakage into the production artifact is wasteful and can cause conflicts. Compile is correct for APIs your code depends on at both compile and runtime. Use `runtime` for implementations not referenced in source (JDBC drivers), `test` for testing libraries, and `provided` for container-provided APIs. Spring Boot starters generally handle this correctly — follow their lead.

**Red flag: "mvn install is what I run to compile."**
Stronger answer: `mvn compile` compiles, `mvn test` compiles and tests, `mvn package` produces the artifact. `mvn install` does all of that AND writes to your local Maven cache. In a CI environment, prefer `mvn verify` (runs all checks without polluting the shared local cache) or configure a proper artifact repository.

**Red flag: "I don't know what a BOM is; I just copy versions from the internet."**
Stronger answer: A BOM (Bill of Materials) is a POM with a `<dependencyManagement>` section that centralizes tested-compatible version sets. Spring Boot's BOM manages hundreds of dependencies. Using `spring-boot-starter-parent` or importing `spring-boot-dependencies` means you almost never need to specify a version for common libraries, and Spring guarantees the versions work together for a given Boot version.

---

## 8. CHEAT SHEET

```
MAVEN LIFECYCLE (default, key phases in order)
  compile → test → package → verify → install → deploy
  mvn clean package   → clean target/, compile, test, JAR
  mvn clean verify    → full build + integration tests (CI standard)
  mvn install         → + copy to ~/.m2
  mvn -DskipTests     → skip test execution (not compilation)

DEPENDENCY SCOPES
  compile   → compile + runtime + test classpath, packaged (default)
  runtime   → runtime + test classpath, packaged (JDBC driver)
  provided  → compile + test classpath, NOT packaged (servlet-api, lombok)
  test      → test classpath only, NOT packaged (JUnit, Mockito)

CONFLICT RESOLUTION
  Maven:  nearest-wins (shortest path from root POM wins)
  Gradle: highest-version wins (default)
  Fix in Maven: declare desired version in <dependencyManagement> or directly

BOM USAGE (Maven)
  <dependencyManagement><dependency><scope>import</scope><type>pom</type>
  Child modules declare dependency without version → BOM supplies it
  spring-boot-starter-parent IS a BOM (wraps spring-boot-dependencies)

GRADLE SCOPES (roughly equivalent)
  implementation  ≈ compile
  runtimeOnly     ≈ runtime
  compileOnly     ≈ provided
  testImplementation ≈ test

USEFUL COMMANDS
  mvn dependency:tree                  → show full dep tree
  mvn dependency:tree -Dincludes=g:a   → filter for specific artifact
  mvn help:effective-pom               → show fully resolved POM
  gradle dependencies --configuration runtimeClasspath → dep tree
  gradle build --scan                  → full build analysis (Develocity)

MULTI-MODULE
  Root POM: <packaging>pom</packaging>, lists <modules>
  Child POMs: <parent> pointing to root
  mvn -pl module-name -am → build module + its dependencies only
```

---

## 9. RAPID-FIRE

1. **What does mvn package do?** → Compiles, runs tests, and creates the JAR/WAR in target/.
2. **What scope should a JDBC driver be?** → runtime (not needed at compile time, needed at runtime, not provided by a container).
3. **What is the provided scope used for?** → Dependencies available at compile time but supplied by the container at runtime (servlet-api, lombok).
4. **What is Maven's conflict resolution strategy?** → Nearest-wins — the version at the shortest path from the root POM is chosen.
5. **What is a BOM?** → A POM of type pom that centralizes `<dependencyManagement>` version entries; consumers import it to get consistent, tested-compatible versions.
6. **What does mvn install do that mvn package does not?** → Copies the artifact to the local ~/.m2 repository so other local projects can depend on it.
7. **What is the difference between Maven and Gradle conflict resolution?** → Maven picks nearest version; Gradle picks highest version.
8. **What scope should JUnit be?** → test.
9. **What is the Maven wrapper?** → A script (mvnw) that downloads and runs a specific Maven version, ensuring consistent builds without pre-installed Maven.
10. **What is Gradle's build cache?** → A store of task outputs keyed by input hash; allows skipping tasks whose inputs haven't changed, shareable across CI and local machines.
11. **What command shows the full dependency tree in Maven?** → mvn dependency:tree
12. **What is spring-boot-starter-parent?** → A Maven parent POM that provides the spring-boot-dependencies BOM, sensible compiler defaults, and plugin configuration for Spring Boot projects.
