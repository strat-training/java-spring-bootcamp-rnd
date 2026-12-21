# Module 7: Java Database Connectivity (JDBC) — Tasks

**Objective:** Connect LibraryHub to a real H2 database over JDBC, with the borrow operation running as a
single transaction and every query built with `PreparedStatement`.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-7.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-7.1.4`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 7.1 SQL and schema design | R-7.1 | — | — |
| 7.2 H2 database modes | R-7.2 | — | — |
| 7.3 JDBC architecture | R-7.3 | — | — |
| 7.4 SQL injection and `PreparedStatement` | R-7.4 | — | — |
| 7.5 Transactions by hand | R-7.5 | — | — |
| 7.6 Batch inserts | R-7.6 | — | — |
| 7.7 Connection pooling and the Repository pattern | R-7.7 | — | — |
| Lab 7.1 — LibraryHub v1.1 | — | B-7.1.1 – B-7.1.7 | V-7.1.1 – V-7.1.4 |
| Lab 7.2 — Checkpoint practical | — | B-7.2.1 – B-7.2.2 | V-7.2.1 – V-7.2.3 |

## Research

- [ ] **R-7.1** — Research what a foreign key actually enforces at write time, versus what a comment or
  naming convention only suggests. (Subject 7.1)
- [ ] **R-7.2** — Research what is lost by switching an H2 database from file mode to in-memory, beyond
  where the data lives. (Subject 7.2)
- [ ] **R-7.3** — Research what resource leaks if a `ResultSet` or `Connection` is never closed, and
  under what load that leak becomes visible. (Subject 7.3)
- [ ] **R-7.4** — Research why parameterizing values stops SQL injection where escaping characters by
  hand does not reliably. (Subject 7.4)
- [ ] **R-7.5** — Research at what exact point between two related writes a transaction's boundary must
  start, for a rollback to undo both cleanly. (Subject 7.5)
- [ ] **R-7.6** — Research at what batch size batching stops improving insert throughput, and why.
  (Subject 7.6)
- [ ] **R-7.7** — Research why opening a new connection per request does not scale, even though each
  individual connection works correctly. (Subject 7.7)

## Build

### Lab 7.1 — LibraryHub v1.1: Real Database

- [ ] **B-7.1.1** — Add the H2 and HikariCP dependencies, with no versions typed by hand. (Step 1)
- [ ] **B-7.1.2** — Write a startup schema script defining the `book`, `member` and `loan` tables, with
  foreign keys and a unique constraint on the book's ISBN. (Step 2)
- [ ] **B-7.1.3** — Build JDBC-backed repository implementations for books, members and loans against the
  existing repository interfaces, using only `PreparedStatement`. (Step 3)
- [ ] **B-7.1.4** — Make borrowing a single transaction: the loan insert and the copy-count decrease
  succeed or fail together. (Step 4)
- [ ] **B-7.1.5** — Connect through a pooled, file-mode data source. (Step 5)
- [ ] **B-7.1.6** — Remove the Module 5 CSV save/load, keeping the CSV import feature but switching it to
  a batch insert. (Step 6)
- [ ] **B-7.1.7** — Point repository tests at a separate in-memory H2 instance instead of the file-mode
  database. (Step 7)

### Lab 7.2 — Checkpoint practical

- [ ] **B-7.2.1** — Create a product table and an order-item table. (Step 1)
- [ ] **B-7.2.2** — Write a JDBC method that places an order: it lowers stock and inserts the order item
  in one transaction, and throws if stock is insufficient. (Step 2)

## Verify

### Lab 7.1 — LibraryHub v1.1: Real Database

- [ ] **V-7.1.1** — Verify no SQL built from string concatenation touches user input anywhere in the
  codebase. Checks `DoD-7.1.1`. Validates B-7.1.3, R-7.4.
- [ ] **V-7.1.2** — Verify a forced failure partway through a borrow (after the loan insert, before it
  completes) leaves the database completely unchanged. Checks `DoD-7.1.2`. Validates B-7.1.4, R-7.5.
- [ ] **V-7.1.3** — Verify importing 1,000 books uses batching, not one-by-one inserts. Checks
  `DoD-7.1.3`. Validates B-7.1.6, R-7.6.
- [ ] **V-7.1.4** — Verify repository tests pass against the in-memory H2 instance. Checks `DoD-7.1.4`.
  Validates B-7.1.7, R-7.2.

### Lab 7.2 — Checkpoint practical

- [ ] **V-7.2.1** — Verify the method uses `PreparedStatement` throughout. Checks `DoD-7.2.1`. Validates
  B-7.2.2, R-7.4.
- [ ] **V-7.2.2** — Verify the stock-lowering and the order-item insert share one transaction with a
  rollback path. Checks `DoD-7.2.2`. Validates B-7.2.2, R-7.5.
- [ ] **V-7.2.3** — Verify a test proves the rollback actually works. Checks `DoD-7.2.3`. Validates
  B-7.2.2.
