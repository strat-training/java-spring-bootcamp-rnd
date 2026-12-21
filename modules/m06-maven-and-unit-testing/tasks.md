# Module 6: Maven and Unit Testing — Tasks

**Objective:** Convert LibraryHub into a Maven project with a BOM-managed, reproducible build, put a
repository interface in front of its storage, and back it with a real JUnit 5 / AssertJ / Mockito test
suite producing a runnable JAR — LibraryHub v1.0.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-6.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-6.1.4`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 6.1 Why build tools exist | R-6.1 | — | — |
| 6.2 Project coordinates and dependencies | R-6.2 | — | — |
| 6.3 Build life cycle and plugins | R-6.3 | — | — |
| 6.4 BOMs and reproducible builds | R-6.4 | — | — |
| 6.5 JUnit 5 and AssertJ | R-6.5 | — | — |
| 6.6 Mockito and test structure | R-6.6 | — | — |
| Lab 6.1 — LibraryHub v1.0 | — | B-6.1.1 – B-6.1.6 | V-6.1.1 – V-6.1.4 |
| Lab 6.2 — Checkpoint practical | — | B-6.2.1 – B-6.2.2 | V-6.2.1 – V-6.2.2 |

## Research

- [ ] **R-6.1** — Research what a build tool does that copying `.class` files around by hand cannot.
  (Subject 6.1)
- [ ] **R-6.2** — Research one transitive dependency this project pulls in that was never declared
  directly, and why it's needed. (Subject 6.2)
- [ ] **R-6.3** — Research which build life-cycle phase actually runs the unit tests, and what runs
  before it that a test could silently depend on. (Subject 6.3)
- [ ] **R-6.4** — Research what problem importing a BOM solves that pinning each dependency's version by
  hand does not. (Subject 6.4)
- [ ] **R-6.5** — Research the difference in when `@BeforeEach` and `@BeforeAll` each run, and why that
  matters for test independence. (Subject 6.5)
- [ ] **R-6.6** — Research what mocking `BookRepository` lets a `LibraryService` test avoid that a real
  repository would force it to deal with. (Subject 6.6)

## Build

### Lab 6.1 — LibraryHub v1.0: Maven Project with Tests

- [ ] **B-6.1.1** — Convert LibraryHub into a Maven project (`groupId: com.libraryhub`,
  `artifactId: libraryhub`) and add the Maven Wrapper. (Step 1)
- [ ] **B-6.1.2** — Set the Java release version in the POM to 25. (Step 2)
- [ ] **B-6.1.3** — Import the Spring Boot 3.5.16 BOM, then add JUnit Jupiter, AssertJ and Mockito (test
  scope) with no version numbers of their own. (Step 3)
- [ ] **B-6.1.4** — Extract a `BookRepository` interface; change `LibraryService` to depend on the
  interface, passed in through its constructor, rather than the concrete in-memory repository directly.
  (Step 4)
- [ ] **B-6.1.5** — Write tests for `LibraryService`: each of the 5 business rules gets at least one
  passing-case and one failing-case test; fee calculation gets a parameterized test across several
  days-late values; at least one test mocks `BookRepository` with Mockito. (Step 5)
- [ ] **B-6.1.6** — Configure the build to produce a runnable JAR and confirm it runs with `java -jar`.
  (Step 6)

### Lab 6.2 — Checkpoint practical

- [ ] **B-6.2.1** — From an empty folder, create a Maven project for a small calculator class with
  addition, division (throwing on divide-by-zero), and an averaging operation over a list. (Step 1)
- [ ] **B-6.2.2** — Write tests for it, including a parameterized test. (Step 2)

## Verify

### Lab 6.1 — LibraryHub v1.0: Maven Project with Tests

- [ ] **V-6.1.1** — Verify `./mvnw clean verify` passes from a fresh clone. Checks `DoD-6.1.1`. Validates
  B-6.1.1, B-6.1.2, B-6.1.3.
- [ ] **V-6.1.2** — Verify there are at least 15 tests, all green. Checks `DoD-6.1.2`. Validates B-6.1.5,
  R-6.5, R-6.6.
- [ ] **V-6.1.3** — Verify no dependency version is typed by hand except the BOM's own. Checks
  `DoD-6.1.3`. Validates B-6.1.3, R-6.4.
- [ ] **V-6.1.4** — Verify `target/` is excluded from version control. Checks `DoD-6.1.4`. Validates
  B-6.1.1.

### Lab 6.2 — Checkpoint practical

- [ ] **V-6.2.1** — Verify `./mvnw test` passes. Checks `DoD-6.2.1`. Validates B-6.2.1, B-6.2.2.
- [ ] **V-6.2.2** — Verify the divide-by-zero case is tested. Checks `DoD-6.2.2`. Validates B-6.2.2.
