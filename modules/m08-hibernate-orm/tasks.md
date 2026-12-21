# Module 8: Hibernate ORM — Tasks

**Objective:** Explain ORM and the JPA/Hibernate relationship, map entities and relationships with
Jakarta Persistence annotations, write JPQL queries, and spot and fix the N+1 problem — replacing
LibraryHub's JDBC repositories with Hibernate repositories behind the same interfaces (v1.2).

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-8.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-8.1.2`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 8.1 ORM and JPA vs. Hibernate | R-8.1 | — | — |
| 8.2 Java-based Hibernate configuration | R-8.2 | — | — |
| 8.3 Entity mapping | R-8.3 | — | — |
| 8.4 Relationships | R-8.4 | — | — |
| 8.5 Fetching and entity lifecycle | R-8.5 | — | — |
| 8.6 JPQL and the N+1 problem | R-8.6 | — | — |
| 8.7 Schema generation and locking | R-8.7 | — | — |
| Lab 8.1 — LibraryHub v1.2 | — | B-8.1.1 – B-8.1.6 | V-8.1.1 – V-8.1.4 |
| Lab 8.2 — Checkpoint practical | — | B-8.2.1 – B-8.2.2 | V-8.2.1 – V-8.2.2 |

## Research

- [ ] **R-8.1** — Research what actually changed in the `jakarta.persistence.*` packages besides the
  name, compared with the old `javax.persistence.*`. (Subject 8.1)
- [ ] **R-8.2** — Research what a `SessionFactory` holds onto that makes it expensive to create more than
  once per application. (Subject 8.2)
- [ ] **R-8.3** — Research what happens if two entities map to the same table without a shared identifier
  strategy. (Subject 8.3)
- [ ] **R-8.4** — Research which side of a bidirectional relationship actually issues the foreign-key
  `UPDATE`, and how a mismatch between the two sides would show up at runtime. (Subject 8.4)
- [ ] **R-8.5** — Research the exact boundary at which a lazy field stops being loadable — what has to
  still be open for it to load successfully. (Subject 8.5)
- [ ] **R-8.6** — Research, of the three named fixes for N+1 (`JOIN FETCH`, entity graphs, batch size),
  which one changes the shape of the result set and which ones don't. (Subject 8.6)
- [ ] **R-8.7** — Research the specific failure mode that `hbm2ddl.auto=update` creates, that a migration
  tool avoids. (Subject 8.7)

## Build

### Lab 8.1 — LibraryHub v1.2: Hibernate

- [ ] **B-8.1.1** — Add the Hibernate ORM dependency, version managed by the BOM. (Step 1)
- [ ] **B-8.1.2** — Build a Hibernate configuration class that constructs the `SessionFactory` in Java,
  with properties set in code and no XML configuration file. (Step 2)
- [ ] **B-8.1.3** — Turn `Book`, `Member` and `Loan` into entities: `Loan` holds a lazy `@ManyToOne` to
  `Book` and to `Member`; `Member` holds the inverse `@OneToMany` side; `Member.status` is mapped as a
  string-backed enum; `Book` gets a version field for optimistic locking. (Step 3)
- [ ] **B-8.1.4** — Implement Hibernate-backed repositories for books, members and loans against the same
  repository interfaces used in Module 7. (Step 4)
- [ ] **B-8.1.5** — Write the "overdue loans with member name and book title" report as a JPQL query.
  (Step 5)
- [ ] **B-8.1.6** — Hunt for an N+1 query: turn on SQL logging, load all loans and print each member's
  name, count the queries, then fix it with `JOIN FETCH` and log the before/after query counts. (Step 6)

### Lab 8.2 — Checkpoint practical

- [ ] **B-8.2.1** — Map a one-to-many relationship from an author entity to a book entity with Hibernate.
  (Step 1)
- [ ] **B-8.2.2** — Write a JPQL query for "authors with more than 2 books", loading each matching author
  together with their books in one query. (Step 2)

## Verify

### Lab 8.1 — LibraryHub v1.2: Hibernate

- [ ] **V-8.1.1** — Verify swapping the JDBC repositories for the Hibernate repositories requires zero
  changes inside `LibraryService`. Checks `DoD-8.1.1`. Validates B-8.1.4.
- [ ] **V-8.1.2** — Verify no menu option triggers a `LazyInitializationException`. Checks `DoD-8.1.2`.
  Validates B-8.1.3, R-8.5.
- [ ] **V-8.1.3** — Verify the N+1 fix is shown in the log with before/after query counts. Checks
  `DoD-8.1.3`. Validates B-8.1.6, R-8.6.
- [ ] **V-8.1.4** — Verify all service tests from earlier modules still pass unchanged. Checks
  `DoD-8.1.4`. Validates B-8.1.3, B-8.1.4.

### Lab 8.2 — Checkpoint practical

- [ ] **V-8.2.1** — Verify the mapping is correct, with the relationship's owning side and `mappedBy` set
  appropriately. Checks `DoD-8.2.1`. Validates B-8.2.1, R-8.4.
- [ ] **V-8.2.2** — Verify SQL logging proves only one query runs for the author-with-books load. Checks
  `DoD-8.2.2`. Validates B-8.2.2, R-8.6.
