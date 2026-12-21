# Module 9: Spring Core with Java-Based Configuration — Tasks

**Objective:** Configure LibraryHub inside a Spring IoC container using only Java-based configuration —
no Spring Boot yet — with constructor injection, profiles, declarative transactions, and a timing aspect.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-9.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-9.1.2`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 9.1 Why a container | R-9.1 | — | — |
| 9.2 Java-based configuration | R-9.2 | — | — |
| 9.3 Dependency injection | R-9.3 | — | — |
| 9.4 Bean scope and lifecycle | R-9.4 | — | — |
| 9.5 Externalized configuration and profiles | R-9.5 | — | — |
| 9.6 Spring JDBC | R-9.6 | — | — |
| 9.7 Declarative transactions | R-9.7 | — | — |
| 9.8 AOP basics | R-9.8 | — | — |
| Lab 9.1 — LibraryHub v2.0 | — | B-9.1.1 – B-9.1.8 | V-9.1.1 – V-9.1.5 |
| Lab 9.2 — Checkpoint practical | — | B-9.2.1 – B-9.2.2 | V-9.2.1 – V-9.2.3 |

## Research

- [ ] **R-9.1** — Research what the IoC container actually does differently from a factory class the
  developer could write by hand. (Subject 9.1)
- [ ] **R-9.2** — Research when `@Bean` is the only option, where a stereotype annotation can't be used
  instead. (Subject 9.2)
- [ ] **R-9.3** — Research what specifically breaks or becomes harder to test when a dependency is
  field-injected instead of constructor-injected. (Subject 9.3)
- [ ] **R-9.4** — Research whether the container ever calls a prototype-scoped bean's `@PreDestroy`
  method. (Subject 9.4)
- [ ] **R-9.5** — Research how Spring decides which profile-specific bean wins if more than one profile is
  active at once. (Subject 9.5)
- [ ] **R-9.6** — Research what `JdbcTemplate` handles automatically that the Module 7 hand-written JDBC
  code had to do manually. (Subject 9.6)
- [ ] **R-9.7** — Research why a checked exception, by default, does not trigger a `@Transactional`
  rollback. (Subject 9.7)
- [ ] **R-9.8** — Research why calling an `@Transactional`- or `@Aspect`-advised method from another
  method in the same class skips the proxy entirely. (Subject 9.8)

## Build

### Lab 9.1 — LibraryHub v2.0: Spring Container

- [ ] **B-9.1.1** — Create an `AppConfig` configuration class enabling component scanning over the
  LibraryHub base package, transaction management, and a classpath properties source. (Step 1)
- [ ] **B-9.1.2** — Create a `DataConfig` configuration class providing beans for the `DataSource`
  (Hikari, values from properties), a `JdbcTemplate`, and a `PlatformTransactionManager`. (Step 2)
- [ ] **B-9.1.3** — Rewrite the JDBC repositories from Module 7 using `JdbcTemplate` and `RowMapper`, and
  compare the resulting line count against the Module 7 version in the log. (Step 3)
- [ ] **B-9.1.4** — Mark `LibraryService` as a service stereotype and the repositories as repository
  stereotypes, wiring every dependency through the constructor only. (Step 4)
- [ ] **B-9.1.5** — Replace the manual commit/rollback in the borrow operation with a declarative
  transaction, and prove rollback still works with a test. (Step 5)
- [ ] **B-9.1.6** — Register both `FeePolicy` implementations as beans, marking the standard paid policy
  as the default and switching to the no-fee policy only under a `staff` profile. (Step 6)
- [ ] **B-9.1.7** — Build a timing aspect that logs how long each `LibraryService` method takes. (Step 7)
- [ ] **B-9.1.8** — Write tests that boot the Spring context with a `test` profile backed by in-memory H2.
  (Step 8)

### Lab 9.2 — Checkpoint practical

- [ ] **B-9.2.1** — Without Spring Boot, build a small notification app: an interface with two
  implementations, one email-based and one SMS-based. (Step 1)
- [ ] **B-9.2.2** — Use Java configuration to select an implementation by active profile, and inject a
  sender name from a properties file. (Step 2)

## Verify

### Lab 9.1 — LibraryHub v2.0: Spring Container

- [ ] **V-9.1.1** — Verify no XML configuration exists anywhere in the project. Checks `DoD-9.1.1`.
  Validates B-9.1.1, B-9.1.2.
- [ ] **V-9.1.2** — Verify nothing outside a `@Bean` method calls `new` for a service or repository.
  Checks `DoD-9.1.2`. Validates B-9.1.4.
- [ ] **V-9.1.3** — Verify a test proves the `@Transactional` rollback still works. Checks `DoD-9.1.3`.
  Validates B-9.1.5, R-9.7.
- [ ] **V-9.1.4** — Verify running the app with the `staff` profile active charges no fees. Checks
  `DoD-9.1.4`. Validates B-9.1.6, R-9.5.
- [ ] **V-9.1.5** — Verify timing logs appear for service method calls. Checks `DoD-9.1.5`. Validates
  B-9.1.7, R-9.8.

### Lab 9.2 — Checkpoint practical

- [ ] **V-9.2.1** — Verify the configuration is pure Java, with no XML. Checks `DoD-9.2.1`. Validates
  B-9.2.2.
- [ ] **V-9.2.2** — Verify the chosen implementation is wired through its constructor. Checks `DoD-9.2.2`.
  Validates B-9.2.1.
- [ ] **V-9.2.3** — Verify switching the active profile actually switches which implementation runs.
  Checks `DoD-9.2.3`. Validates B-9.2.2, R-9.5.
