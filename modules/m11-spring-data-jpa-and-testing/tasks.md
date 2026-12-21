# Module 11: Spring Data JPA, Transactions, and Testing — Tasks

**Objective:** Replace hand-written repositories with Spring Data JPA, manage the schema with Flyway
instead of Hibernate generation, apply `@Transactional` correctly, and build a 30+ test pyramid across
unit, slice and integration tests. LibraryHub becomes v3.1.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-11.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-11.1.4`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 11.1 Spring Data JPA repositories | R-11.1 | — | — |
| 11.2 Derived and custom queries | R-11.2 | — | — |
| 11.3 Paging, sorting, projections | R-11.3 | — | — |
| 11.4 N+1 avoidance and auditing | R-11.4 | — | — |
| 11.5 `@Transactional` in depth | R-11.5 | — | — |
| 11.6 Open Session in View | R-11.6 | — | — |
| 11.7 Flyway migrations | R-11.7 | — | — |
| 11.8 Testing pyramid | R-11.8 | — | — |
| Lab 11.1 — LibraryHub v3.1 | — | B-11.1.1 – B-11.1.10 | V-11.1.1 – V-11.1.4 |
| Lab 11.2 — Checkpoint practical | — | B-11.2.1 – B-11.2.3 | V-11.2.1 – V-11.2.2 |

## Research

- [ ] **R-11.1** — Research what `spring-boot-starter-data-jpa` auto-configures that a hand-written
  `JdbcTemplate` repository had to set up manually. (Subject 11.1)
- [ ] **R-11.2** — Research when a derived query method's name becomes unreadable enough that `@Query`
  is the better choice. (Subject 11.2)
- [ ] **R-11.3** — Research what a record projection avoids loading that a full entity fetch would not.
  (Subject 11.3)
- [ ] **R-11.4** — Research how to confirm, from the SQL log, that an `@EntityGraph` query really ran as
  one query instead of several. (Subject 11.4)
- [ ] **R-11.5** — Research whether a checked exception rolls back a `@Transactional` method by default,
  and what has to change for it to. (Subject 11.5)
- [ ] **R-11.6** — Research what hidden query, visible only with Open Session in View left on, turning it
  off would expose during development. (Subject 11.6)
- [ ] **R-11.7** — Research what happens if two Flyway migration files are given the same version number.
  (Subject 11.7)
- [ ] **R-11.8** — Research what `@WebMvcTest` loads that `@SpringBootTest` does not, and why that makes
  it faster. (Subject 11.8)

## Build

### Lab 11.1 — LibraryHub v3.1: Spring Data JPA and Full Tests

- [ ] **B-11.1.1** — Add Spring Data JPA and Flyway, and remove the `JdbcTemplate` repositories from
  Module 10. (Step 1)
- [ ] **B-11.1.2** — Move the Module 8 entity mappings into the Boot project and create
  `JpaRepository`-based repositories for books, members and loans. (Step 2)
- [ ] **B-11.1.3** — Write an initial-schema migration and a seed-data migration (20 books, 5 members),
  and set Hibernate's schema mode to validate-only with Open Session in View turned off. (Step 3)
- [ ] **B-11.1.4** — Replace the custom book search with a derived query and pagination, so
  `GET /api/books` returns a page. (Step 4)
- [ ] **B-11.1.5** — Rewrite the overdue-loans report as a `@Query` returning a record projection with
  member name, book title, due date and days late. (Step 5)
- [ ] **B-11.1.6** — Apply `@EntityGraph` to the "loans for a member" query and confirm in the SQL log
  that it now runs as one query. (Step 6)
- [ ] **B-11.1.7** — Add created/updated auditing timestamps to `Book`. (Step 7)
- [ ] **B-11.1.8** — Mark read-only service methods `@Transactional(readOnly = true)`, and the
  borrow/return methods `@Transactional`. (Step 8)
- [ ] **B-11.1.9** — Build a test suite of 30 or more tests spanning: unit tests for `LibraryService`
  with Mockito (no Spring context), `@DataJpaTest` for the custom queries, `@WebMvcTest` for the loan
  controller including validation and `ProblemDetail` error cases, and one `@SpringBootTest` end-to-end
  test covering register → add book → borrow → return late → fee charged. (Step 9)
- [ ] **B-11.1.10** — Confirm a code-coverage tool is configured for the project and generate a coverage
  report for the service package — reusing Module 6's setup if it exists, or configuring it now if it
  does not. (Step 10)

### Lab 11.2 — Checkpoint practical

- [ ] **B-11.2.1** — Design the reservation feature: a member can reserve a book that has no copies left;
  when a copy is returned, the earliest reservation automatically becomes a loan. (Step 1)
- [ ] **B-11.2.2** — Implement the feature's repository, transactional service logic, and endpoint on top
  of a Flyway migration — including deciding and documenting how to prove the last-copy concurrency race
  is handled safely (the brief leaves open whether `@Version` optimistic locking or a pessimistic lock
  fits this service's read/write pattern better; decide and justify the choice rather than defaulting to
  one without reasoning about the fit). (Step 2)
- [ ] **B-11.2.3** — Write tests covering the new behavior. (Step 3)

## Verify

### Lab 11.1 — LibraryHub v3.1: Spring Data JPA and Full Tests

- [ ] **V-11.1.1** — Verify the schema comes only from Flyway migrations and Hibernate only validates it.
  Checks `DoD-11.1.1`. Validates B-11.1.1, B-11.1.3, R-11.7.
- [ ] **V-11.1.2** — Verify no endpoint produces an N+1 query pattern in the SQL log. Checks `DoD-11.1.2`.
  Validates B-11.1.6, R-11.4.
- [ ] **V-11.1.3** — Verify the full build passes with 30 or more tests spanning all three test types
  (unit, slice, integration). Checks `DoD-11.1.3`. Validates B-11.1.9, R-11.8.
- [ ] **V-11.1.4** — Verify coverage on the service package is 80% or higher. Checks `DoD-11.1.4`.
  Validates B-11.1.9, B-11.1.10.

### Lab 11.2 — Checkpoint practical

- [ ] **V-11.2.1** — Verify the reservation feature includes a Flyway migration and a transactional
  service method. Checks `DoD-11.2.1`. Validates B-11.2.2, R-11.7, R-11.5.
- [ ] **V-11.2.2** — Verify at least one `@WebMvcTest` and one `@DataJpaTest` cover the reservation
  feature. Checks `DoD-11.2.2`. Validates B-11.2.3, R-11.8.
