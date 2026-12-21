# Module 4: Modern Java Brief

**Week:** 2 of 6 · **Builds on:** Module 3 · **Feeds into:** Module 5

## Objective

By the end of this stage, the developer writes lambdas and method references, uses the core
`java.util.function` interfaces, processes data with the Stream API including grouping and collecting,
uses `Optional` without its common misuses, and applies records, sealed types and pattern matching.
LibraryHub gains a stream-only reporting menu (v0.4), and borrowing returns a sealed result type instead
of throwing for every rejection.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 4.1 | Functional interfaces and lambdas | `@FunctionalInterface`, lambda syntax, method references (`Book::getTitle`, `String::toUpperCase`) | What's the difference in how the JVM represents a lambda versus an anonymous inner class, and does it matter for this module's work? |
| 4.2 | The `java.util.function` toolkit | `Function`, `BiFunction`, `Predicate`, `Consumer`, `Supplier`, `UnaryOperator` | When does writing a custom functional interface beat reusing one of these? |
| 4.3 | Stream pipelines | `filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`, `skip`; terminal operations `collect`, `forEach`, `reduce`, `count`, `anyMatch`, `findFirst` | What makes a stream pipeline fail to compile when a checked exception is thrown inside a lambda, and what are the ways around it? |
| 4.4 | Collectors and primitive streams | `Collectors.toList/toMap/groupingBy/partitioningBy/counting/summingInt/joining`; `Stream.toList()`; `IntStream`, `mapToInt`, `sum`, `average` | What's the difference between `Collectors.toMap` with and without a merge function, and when does the no-merge-function version throw? |
| 4.5 | `Optional` | `map`, `orElse`, `orElseThrow`, `ifPresent` — and what not to do with it | Why is `Optional` discouraged as a field type or a method parameter, even though nothing stops it compiling? |
| 4.6 | Records | Compact constructors, validation inside a record | What does the compiler generate automatically for a record, and what can a compact constructor still customize? |
| 4.7 | Sealed types and pattern matching | Sealed interfaces/classes (`sealed`, `permits`); `instanceof` patterns, `switch` patterns, record patterns | What does `sealed` plus `permits` buy over a plain interface, given Java already prevents unrelated classes from accidentally implementing it? |
| 4.8 | Unnamed variables | The `_` placeholder | Where does `_` help readability, versus where does it just hide a bug? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| JDK / IDE / VCS | Same as Module 1 |
| Project shape | Still a plain Java app, no build tool yet (Maven arrives in Module 6); reports run against the in-memory collections built in Module 3 |

## Labs

### Lab 4.1: LibraryHub v0.4 — Stream-Only Reports

| Step | What the developer does |
| --- | --- |
| 1 | Adds a "Reports" menu option producing five reports, each written only with streams (no `for` loops): overdue loans sorted by days late (most late first); books grouped by author; the top 3 most-borrowed books; total fees collected from returned late loans; members with no loans |
| 2 | Decides whether `Loan` should become a record, given that `returnedOn` changes after a `Loan` is created, and records the decision and the reasoning behind it in the log |
| 3 | Introduces a sealed interface representing the outcome of a borrow attempt, with one implementation for a successful borrow and one for a rejection carrying a reason, and changes the borrow operation to return it instead of only throwing |
| 4 | Has the menu print the borrow outcome using a `switch` over the sealed type |
| **Acceptance** | All five reports work and are implemented only with streams. The sealed borrow-result type is handled by a `switch` with no `default` branch. No `Optional.get()` call appears anywhere without a prior presence check |

### Lab 4.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Creates a self-designed test list of 10 order records (id, customer, items, total, status) and writes streams to compute: the total revenue of completed orders, the customer with the most orders, and a map of status to count |
| **Acceptance** | Only streams and collectors are used — no imperative loops. Results are correct against the developer's own 10-order test list |

## Deliverable

- [ ] `libraryhub` repository updated to LibraryHub v0.4
- [ ] Git tag `m04-done` pushed
- [ ] `LEARNING-LOG.md` entries, including the `Loan`-as-record decision and reasoning
- [ ] `PROGRESS.md` row for Module 4

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| Should `Loan` become a record, given that `returnedOn` changes after the loan is created? | The curriculum deliberately leaves this open ("think about it") rather than prescribing an answer — the developer's reasoning is part of the deliverable, not just the choice |
| How should the rejection reason carried by the sealed borrow-result type be worded, so the menu layer can display it without re-deriving or hard-coding the business rule that caused it? | Nothing in the source specifies a format for rejection reasons; a poor choice here leaks business logic into the presentation layer |
