# Module 11: Spring Data JPA, Transactions, and Testing Brief

**Week:** 6 of 6 · **Builds on:** Module 10 · **Feeds into:** Module 12

## Objective

By the end of this stage, the developer replaces hand-written repositories with Spring Data JPA, writes
derived queries, `@Query` methods, pagination and projections, applies `@Transactional` correctly in a
Boot app (propagation, read-only, rollback rules), manages the schema with Flyway instead of letting
Hibernate generate it, and writes a full pyramid of tests — unit, slice, and integration. LibraryHub
becomes v3.1: Spring Data JPA repositories, Flyway-managed schema, and 30+ tests across all three test
types.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 11.1 | Spring Data JPA repositories | `spring-boot-starter-data-jpa` auto-configuration, `JpaRepository`, `CrudRepository`, `ListCrudRepository` | What does `spring-boot-starter-data-jpa` auto-configure that a hand-written `JdbcTemplate` repository had to set up manually? |
| 11.2 | Derived and custom queries | Derived query methods (e.g. `findByTitleContainingIgnoreCase`), `@Query` with JPQL and native SQL, `@Modifying` | When does a derived query method's name become unreadable enough that `@Query` is the better choice? |
| 11.3 | Paging, sorting, projections | `Pageable`, `Page<T>`, `Sort`; interface and record/DTO projections | What does a record projection avoid loading that a full entity fetch would not? |
| 11.4 | N+1 avoidance and auditing | `@EntityGraph`; `@CreatedDate`, `@LastModifiedDate`, `@EnableJpaAuditing` | How would the developer confirm, from the SQL log, that an `@EntityGraph` query really ran as one query instead of several? |
| 11.5 | `@Transactional` in depth | `readOnly`, propagation (`REQUIRED`, `REQUIRES_NEW`), rollback rules for checked vs. unchecked exceptions | By default, does a checked exception roll back a `@Transactional` method — and what has to change for it to? |
| 11.6 | Open Session in View | What OSIV is, what `spring.jpa.open-in-view=false` changes, and what breaks when it's turned off without adjustment | What hidden query, visible only with OSIV left on, would turning it off expose during development? |
| 11.7 | Flyway migrations | Versioned migration files, `ddl-auto=validate` vs. `update` | What happens if two migration files are given the same version number? |
| 11.8 | Testing pyramid | Unit vs. slice vs. integration tests; `@WebMvcTest` + `MockMvc` + `@MockitoBean`; `@DataJpaTest`; `@SpringBootTest` with a random port; test data setup (`@Sql`, builders) | What does `@WebMvcTest` load that `@SpringBootTest` does not, and why does that make it faster? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Dependencies | Spring Data JPA starter and Flyway, both version-managed by the Spring Boot BOM already imported in Module 6 |
| Schema ownership | The schema comes only from Flyway migrations; Hibernate is set to validate the schema against the entities, never to generate or update it |
| Persistence context | Open Session in View is turned off, so no entity's lazy fields may be touched outside a transaction boundary |
| `@MockitoBean` | Boot 3.4+ deprecated the older `@MockBean` in favor of `@MockitoBean` for replacing a bean with a Mockito mock inside a test context |

## Labs

### Lab 11.1: LibraryHub v3.1 — Spring Data JPA and Full Tests

| Step | What the developer does |
| --- | --- |
| 1 | Adds Spring Data JPA and Flyway, and removes the `JdbcTemplate` repositories from Module 10 |
| 2 | Moves the Module 8 entity mappings into the Boot project and creates `JpaRepository`-based repositories for books, members and loans |
| 3 | Writes an initial-schema migration and a seed-data migration (20 books, 5 members), and sets Hibernate's schema mode to validate-only with Open Session in View turned off |
| 4 | Replaces the custom book search with a derived query and pagination, so `GET /api/books` returns a page |
| 5 | Rewrites the overdue-loans report as a `@Query` returning a record projection with member name, book title, due date and days late |
| 6 | Applies `@EntityGraph` to the "loans for a member" query and confirms in the SQL log that it now runs as one query |
| 7 | Adds created/updated auditing timestamps to `Book` |
| 8 | Marks read-only service methods `@Transactional(readOnly = true)`, and the borrow/return methods `@Transactional` |
| 9 | Builds a test suite of 30 or more tests spanning: unit tests for `LibraryService` with Mockito (no Spring context), `@DataJpaTest` for the custom queries, `@WebMvcTest` for the loan controller including validation and `ProblemDetail` error cases, and one `@SpringBootTest` end-to-end test covering register → add book → borrow → return late → fee charged |
| 10 | Confirms a code-coverage tool is configured for the project and generates a coverage report for the service package — reusing Module 6's setup if that stage's "Still open" question was resolved toward setting it up then, or configuring it now if it wasn't |
| **Acceptance** | The schema comes only from Flyway; Hibernate only validates it. No endpoint produces an N+1 query pattern in the SQL log. The full build passes with 30 or more tests spanning all three test types. Coverage on the service package is 80% or higher |

### Lab 11.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Adds a reservation feature: a member can reserve a book that has no copies left; when a copy is returned, the earliest reservation automatically becomes a loan |
| 2 | Implements it with a Flyway migration, a repository, transactional service logic, and an endpoint |
| 3 | Writes tests covering the new behavior |
| **Acceptance** | The feature includes a Flyway migration and a transactional service method. At least one `@WebMvcTest` and one `@DataJpaTest` cover it |

## Deliverable

- [ ] `libraryhub-api` repository (or project) updated to LibraryHub v3.1
- [ ] Git tag `m11-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module
- [ ] `PROGRESS.md` row for Module 11

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| Proving that two concurrent borrows of the last copy can't both succeed can be done with `@Version` optimistic locking or a pessimistic lock — the curriculum names both without choosing. Which fits this service's read/write pattern better, and why? | The choice affects both the reservation feature's correctness under concurrency and what the test proving it has to simulate |
| The curriculum's own example end-to-end `@SpringBootTest` covers one path (register → add book → borrow → return late → fee). What other single scenario is valuable enough to deserve its own end-to-end test, versus being covered at the unit or slice level instead? | Keeps the 30+ test target meaningful rather than padded with redundant coverage at the same level |
