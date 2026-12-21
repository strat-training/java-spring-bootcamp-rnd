# Module 8: Hibernate ORM Brief

**Week:** 4 of 6 · **Builds on:** Module 7 · **Feeds into:** Module 9

## Objective

By the end of this stage, the developer can explain Object-Relational Mapping and the JPA/Hibernate
relationship, map entities and relationships with Jakarta Persistence annotations, use a Hibernate session
to save, load, update and delete, write JPQL queries, and spot and fix the N+1 query problem. LibraryHub's
JDBC repositories (v1.1) are replaced with Hibernate repositories behind the same interfaces (v1.2).

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 8.1 | ORM and JPA vs. Hibernate | What ORM solves; JPA as the standard, Hibernate as one implementation; the `javax` → `jakarta` package change | What actually changed in the `jakarta.persistence.*` packages besides the name? |
| 8.2 | Java-based Hibernate configuration | Building a `SessionFactory` in code, with no XML configuration file | What does a `SessionFactory` hold onto that makes it expensive to create more than once per application? |
| 8.3 | Entity mapping | `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@Enumerated` | What happens if two entities map to the same table without a shared identifier strategy? |
| 8.4 | Relationships | `@ManyToOne`, `@OneToMany`, `@OneToOne`, `@ManyToMany`; owning side vs. `mappedBy`; cascade types and `orphanRemoval` | Which side of a bidirectional relationship actually issues the foreign-key `UPDATE`, and how would a mismatch between the two sides show up at runtime? |
| 8.5 | Fetching and entity lifecycle | `LAZY` vs. `EAGER`; `LazyInitializationException`; entity states (transient, managed, detached, removed); persistence context, dirty checking, `flush` | What is the exact boundary at which a lazy field stops being loadable — what has to still be open? |
| 8.6 | JPQL and the N+1 problem | JPQL and named queries; the N+1 problem and its fixes (`JOIN FETCH`, entity graphs, batch size) | Of the three named fixes for N+1, which one changes the shape of the result set and which ones don't? |
| 8.7 | Schema generation and locking | `show_sql`/`format_sql`; `hbm2ddl.auto` and why `update` is unsafe in production; optimistic locking with `@Version` | What specific failure mode does `hbm2ddl.auto=update` create that a migration tool avoids? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Hibernate ORM | 6.6.x, version managed by the Spring Boot BOM imported in Module 6 — no version typed by hand |
| Package namespace | `jakarta.persistence.*`, not `javax.persistence.*` — this module runs after the `javax` → `jakarta` change |
| Configuration | Java-based only (a `SessionFactory` built in code); no `hibernate.cfg.xml` |

## Labs

### Lab 8.1: LibraryHub v1.2 — Hibernate

| Step | What the developer does |
| --- | --- |
| 1 | Adds the Hibernate ORM dependency (version from the BOM) |
| 2 | Builds a Hibernate configuration class that constructs the `SessionFactory` in Java, with properties set in code — no XML configuration file |
| 3 | Turns `Book`, `Member` and `Loan` into entities: `Loan` holds a lazy `@ManyToOne` to `Book` and to `Member`; `Member` holds the inverse `@OneToMany` side; `Member.status` is mapped as a string-backed enum; `Book` gets a version field for optimistic locking |
| 4 | Implements Hibernate-backed repositories for books, members and loans against the same repository interfaces used in Module 7 |
| 5 | Writes the "overdue loans with member name and book title" report as a JPQL query |
| 6 | Hunts for an N+1 query: turns on SQL logging, loads all loans and prints each member's name, counts the queries, then fixes it with `JOIN FETCH` and logs the before/after query counts |
| **Acceptance** | Swapping the JDBC repositories for Hibernate repositories requires zero changes inside `LibraryService` — this is the proof that the Module 6/7 interface design holds up under a technology swap. No menu option triggers a `LazyInitializationException`. The N+1 fix is shown in the log with before/after query counts. All service tests from earlier modules still pass unchanged |

### Lab 8.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Maps a one-to-many relationship from an author entity to a book entity with Hibernate |
| 2 | Writes a JPQL query for "authors with more than 2 books", loading each matching author together with their books in one query |
| **Acceptance** | The mapping is correct, with the relationship's owning side and `mappedBy` set appropriately. SQL logging proves only one query runs for the author-with-books load |

## Deliverable

- [ ] `libraryhub` repository updated to LibraryHub v1.2
- [ ] Git tag `m08-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module, including the N+1 before/after query counts
- [ ] `PROGRESS.md` row for Module 8

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| The lab fixes the N+1 hunt with `JOIN FETCH` specifically — what made that the right call here over an entity graph or a batch-size setting, for this particular report? | The curriculum names the fix; understanding why it beats the alternatives here is what makes the choice teachable, not just followable |
| `Book` gets a `@Version` field for optimistic locking in this module — should any other entity carry one too, given which entities LibraryHub actually updates concurrently? | The curriculum scopes `@Version` to `Book` only; the developer should be able to justify that scope rather than assume it's complete |
