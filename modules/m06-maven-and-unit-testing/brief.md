# Module 6: Maven and Unit Testing Brief

**Week:** 3 of 6 · **Builds on:** Module 5 · **Feeds into:** Module 7

## Objective

By the end of this stage, the developer can explain what Maven does and read a `pom.xml`, manage
dependencies, scopes, plugins and the build life cycle, and write unit tests with JUnit 5, AssertJ and
Mockito. LibraryHub becomes a Maven project with a dependency-free-of-hand-typed-versions build
(v1.0), a repository interface in front of its storage, and a real test suite producing a runnable JAR.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 6.1 | Why build tools exist | Maven vs. Gradle (overview); standard folder layout (`src/main/java`, `src/test/java`, `src/main/resources`) | What does a build tool do that copying `.class` files around by hand cannot? |
| 6.2 | Project coordinates and dependencies | `pom.xml` (`groupId`, `artifactId`, `version`, `packaging`, `properties`); dependencies and transitive dependencies; `mvn dependency:tree`; scopes (`compile`, `provided`, `runtime`, `test`) | What is one transitive dependency this project pulls in that was never declared directly, and why does it need it? |
| 6.3 | Build life cycle and plugins | `validate`, `compile`, `test`, `package`, `verify`, `install`; compiler, surefire, jar and exec plugins | Which life-cycle phase actually runs the unit tests, and what runs before it that a test could silently depend on? |
| 6.4 | BOMs and reproducible builds | BOMs and `dependencyManagement`; the Maven Wrapper (`mvnw`); `.gitignore` for `target/`; multi-module projects (overview) | What problem does importing a BOM solve that pinning each dependency's version by hand does not? |
| 6.5 | JUnit 5 and AssertJ | `@Test`, `@BeforeEach`, `@DisplayName`, `@ParameterizedTest`, `@Nested`; AssertJ assertions, including `assertThatThrownBy` | What is the difference in when `@BeforeEach` and `@BeforeAll` each run, and why does that matter for test independence? |
| 6.6 | Mockito and test structure | `@Mock`, `when(...).thenReturn(...)`, `verify(...)`; test naming and the Arrange–Act–Assert pattern | What does mocking `BookRepository` let a `LibraryService` test avoid that a real repository would force it to deal with? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| JDK / IDE / VCS | Same as prior modules |
| Build tool | Apache Maven 3.9.x, with the Maven Wrapper committed from this module on |
| Dependency management | From this module on, the project imports the Spring Boot 3.5.16 BOM in `dependencyManagement`. Every Spring, Hibernate, H2, JUnit, AssertJ and Mockito dependency after this point is declared with no version number typed by hand — the BOM supplies it |
| Testing | JUnit 5, AssertJ, Mockito — versions managed by the BOM, test scope |

## Labs

### Lab 6.1: LibraryHub v1.0 — Maven Project with Tests

| Step | What the developer does |
| --- | --- |
| 1 | Converts LibraryHub into a Maven project (`groupId: com.libraryhub`, `artifactId: libraryhub`) and adds the Maven Wrapper |
| 2 | Sets the Java release version in the POM to 25 |
| 3 | Imports the Spring Boot 3.5.16 BOM, then adds JUnit Jupiter, AssertJ and Mockito (test scope) with no version numbers of their own |
| 4 | Extracts a `BookRepository` interface; `LibraryService` is changed to depend on the interface (passed in through its constructor) rather than on the concrete in-memory repository directly |
| 5 | Writes tests for `LibraryService`: each of the 5 business rules gets at least one passing-case and one failing-case test; fee calculation is tested with a parameterized test across several days-late values; at least one test mocks `BookRepository` with Mockito |
| 6 | Configures the build to produce a runnable JAR and confirms it runs with `java -jar` |
| **Acceptance** | `./mvnw clean verify` passes from a fresh clone. There are at least 15 tests, all green. No dependency version is typed by hand except the BOM's own. `target/` is excluded from version control |

### Lab 6.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | From an empty folder, creates a Maven project for a small calculator class with addition, division (throwing on divide-by-zero) and an averaging operation over a list |
| 2 | Writes tests for it, including a parameterized test |
| **Acceptance** | `./mvnw test` passes. The divide-by-zero case is tested |

## Deliverable

- [ ] `libraryhub` repository updated to LibraryHub v1.0 (Maven project, repository interface, test suite, runnable JAR)
- [ ] Git tag `m06-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module
- [ ] `PROGRESS.md` row for Module 6

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| The curriculum lists a JaCoCo coverage report as an optional practice exercise here, but Module 11 later requires 80%+ coverage on the service package — should the developer set up JaCoCo now, as a required part of this module, rather than wait? | Setting it up early means coverage has been visible and tracked the whole time Module 11's target is building toward; setting it up only in Module 11 means discovering the gap late |
| How granular should the `BookRepository` interface be — one method per query LibraryService happens to need today, or a smaller set that covers the operations a future data-access technology will also need? | Modules 7–11 each swap the implementation behind this interface without changing `LibraryService`; an interface shaped around today's needs only may need to grow awkwardly later |
