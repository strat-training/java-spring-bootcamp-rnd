# Module 7: Java Database Connectivity (JDBC) Brief

**Week:** 4 of 6 · **Builds on:** Module 6 · **Feeds into:** Module 8

## Objective

By the end of this stage, the developer writes SQL for tables, keys and joins; connects to a database
with JDBC and runs queries safely; uses `PreparedStatement` to prevent SQL injection; manages transactions
by hand; and can explain why a connection pool is needed. LibraryHub moves its data out of memory and CSV
files and into a real H2 database (v1.1), with the borrow operation now a single database transaction.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 7.1 | SQL and schema design | `CREATE TABLE`, primary and foreign keys, `INSERT`/`SELECT`/`UPDATE`/`DELETE`, `JOIN`, `GROUP BY`, indexes | What does a foreign key actually enforce at write time, versus what a comment or naming convention only suggests? |
| 7.2 | H2 database modes | In-memory vs. file mode; the H2 web console | What is lost by switching an H2 database from file mode to in-memory, beyond where the data lives? |
| 7.3 | JDBC architecture | `DriverManager`, `Connection`, `Statement`, `PreparedStatement`, `ResultSet`; mapping a `ResultSet` row to a Java object | What resource leaks if a `ResultSet` or `Connection` is never closed, and under what load does that leak become visible? |
| 7.4 | SQL injection and `PreparedStatement` | What SQL injection is; why `PreparedStatement` stops it; generated keys (`Statement.RETURN_GENERATED_KEYS`) | Why does parameterizing values stop injection where escaping characters by hand does not reliably? |
| 7.5 | Transactions by hand | `setAutoCommit(false)`, `commit`, `rollback` | At what exact point between two related writes must a transaction's boundary start, for a rollback to undo both cleanly? |
| 7.6 | Batch inserts | Batch inserts vs. one-by-one inserts | At what batch size does batching stop improving insert throughput, and why? |
| 7.7 | Connection pooling and the Repository pattern | `DataSource`, HikariCP; running a `schema.sql` file at startup; the DAO/Repository pattern | Why does opening a new connection per request not scale, even though each individual connection works correctly? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Database | H2, file mode, data stored in a local `data/` path — version managed by the BOM, no version typed by hand |
| Connection pool | HikariCP — version managed by the BOM |
| Test database | A separate in-memory H2 instance for repository tests, distinct from the file-mode database the app itself uses |
| SQL access | `PreparedStatement` only — no `Statement` built from concatenated user input, anywhere |

## Labs

### Lab 7.1: LibraryHub v1.1 — Real Database

| Step | What the developer does |
| --- | --- |
| 1 | Adds the H2 and HikariCP dependencies, with no versions typed by hand |
| 2 | Writes a startup schema script defining the `book`, `member` and `loan` tables, with foreign keys and a unique constraint on the book's ISBN |
| 3 | Builds JDBC-backed repository implementations for books, members and loans against the existing repository interfaces, using only `PreparedStatement` |
| 4 | Makes borrowing a single transaction: the loan insert and the copy-count decrease succeed or fail together |
| 5 | Connects through a pooled, file-mode data source |
| 6 | Removes the Module 5 CSV save/load (the database now owns persistence), but keeps the CSV *import* feature, switching it to a batch insert |
| 7 | Points repository tests at a separate in-memory H2 instance instead of the file-mode database |
| **Acceptance** | No SQL built from string concatenation touches user input anywhere in the codebase. A test proves that a forced failure partway through a borrow (after the loan insert, before it completes) leaves the database completely unchanged. Importing 1,000 books uses batching, not one-by-one inserts. Repository tests pass against the in-memory H2 instance |

### Lab 7.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Creates a product table and an order-item table |
| 2 | Writes a JDBC method that places an order: it lowers stock and inserts the order item in one transaction, and throws if stock is insufficient |
| **Acceptance** | The method uses `PreparedStatement` throughout. The stock-lowering and the order-item insert share one transaction with a rollback path. A test proves the rollback actually works |

## Deliverable

- [ ] `libraryhub` repository updated to LibraryHub v1.1
- [ ] Git tag `m07-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module
- [ ] `PROGRESS.md` row for Module 7

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| Exactly where does the borrow transaction's boundary start and end — before the copy-count check, or only around the two writes? | Starting it too late can let a race slip through; starting it too early can hold a connection longer than needed |
| What batch size was chosen for the 1,000-book import, and what evidence justified that number over a smaller or larger one? | The curriculum asks for batching but doesn't name a size; an unjustified number is just a guess |
