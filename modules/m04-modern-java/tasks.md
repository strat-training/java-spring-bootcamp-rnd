# Module 4: Modern Java — Tasks

**Objective:** Write lambdas, method references, and stream pipelines; use `Optional` without its common
misuses; apply records, sealed types and pattern matching. LibraryHub gains a stream-only reporting menu
and a sealed borrow-result type (v0.4).

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

**Working ahead note:** Module 3's `write-up-template.md` is still the blank template at the time this
checklist was generated (every stage's `tasks.md` is being pre-generated before any stage is actually
built). This is expected for this pass, not a missed prerequisite — treat Module 3's artifact as "not yet
built" rather than as a gap in this checklist.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-4.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-4.1.2`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 4.1 Functional interfaces and lambdas | R-4.1 | — | — |
| 4.2 The `java.util.function` toolkit | R-4.2 | — | — |
| 4.3 Stream pipelines | R-4.3 | — | — |
| 4.4 Collectors and primitive streams | R-4.4 | — | — |
| 4.5 `Optional` | R-4.5 | — | — |
| 4.6 Records | R-4.6 | — | — |
| 4.7 Sealed types and pattern matching | R-4.7 | — | — |
| 4.8 Unnamed variables | R-4.8 | — | — |
| Lab 4.1 — LibraryHub v0.4 | — | B-4.1.1 – B-4.1.4 | V-4.1.1 – V-4.1.3 |
| Lab 4.2 — Checkpoint practical | — | B-4.2.1 | V-4.2.1 – V-4.2.2 |

## Research

- [ ] **R-4.1** — Research the difference in how the JVM represents a lambda versus an anonymous inner
  class, and whether it matters for this module's work. (Subject 4.1)
- [ ] **R-4.2** — Research when writing a custom functional interface beats reusing one of the
  `java.util.function` interfaces. (Subject 4.2)
- [ ] **R-4.3** — Research what makes a stream pipeline fail to compile when a checked exception is
  thrown inside a lambda, and the ways around it. (Subject 4.3)
- [ ] **R-4.4** — Research the difference between `Collectors.toMap` with and without a merge function,
  and when the no-merge-function version throws. (Subject 4.4)
- [ ] **R-4.5** — Research why `Optional` is discouraged as a field type or a method parameter, even
  though nothing stops it from compiling. (Subject 4.5)
- [ ] **R-4.6** — Research what the compiler generates automatically for a record, and what a compact
  constructor can still customize. (Subject 4.6)
- [ ] **R-4.7** — Research what `sealed` plus `permits` buys over a plain interface, given Java already
  prevents unrelated classes from accidentally implementing it. (Subject 4.7)
- [ ] **R-4.8** — Research where the `_` unnamed-variable placeholder helps readability, versus where it
  just hides a bug. (Subject 4.8)

## Build

### Lab 4.1 — LibraryHub v0.4: Stream-Only Reports

- [ ] **B-4.1.1** — Add a "Reports" menu option producing five reports, each written only with streams
  (no `for` loops): overdue loans sorted by days late (most late first); books grouped by author; the
  top 3 most-borrowed books; total fees collected from returned late loans; members with no loans.
  (Step 1)
- [ ] **B-4.1.2** — Decide whether `Loan` should become a record, given that `returnedOn` changes after a
  `Loan` is created — weigh it either way rather than assuming an answer — and record the decision and
  reasoning in the log. (Step 2)
- [ ] **B-4.1.3** — Introduce a sealed interface representing the outcome of a borrow attempt, with one
  implementation for a successful borrow and one for a rejection carrying a reason, and change the borrow
  operation to return it instead of only throwing for every rejection. How the rejection reason should be
  worded is a separate open question — see "Still open" in `brief.md`. (Step 3)
- [ ] **B-4.1.4** — Have the menu print the borrow outcome using a `switch` over the sealed type. (Step 4)

### Lab 4.2 — Checkpoint practical

- [ ] **B-4.2.1** — Create a self-designed test list of 10 order records (id, customer, items, total,
  status) and write streams to compute: the total revenue of completed orders, the customer with the most
  orders, and a map of status to count. (Step 1)

## Verify

### Lab 4.1 — LibraryHub v0.4: Stream-Only Reports

- [ ] **V-4.1.1** — Verify all five reports work and are implemented only with streams. Checks
  `DoD-4.1.1`. Validates B-4.1.1.
- [ ] **V-4.1.2** — Verify the sealed borrow-result type is handled by a `switch` with no `default`
  branch. Checks `DoD-4.1.2`. Validates B-4.1.3, B-4.1.4, R-4.7.
- [ ] **V-4.1.3** — Verify no `Optional.get()` call appears anywhere without a prior presence check.
  Checks `DoD-4.1.3`. Validates B-4.1.1, R-4.5.

### Lab 4.2 — Checkpoint practical

- [ ] **V-4.2.1** — Verify only streams and collectors are used, with no imperative loops. Checks
  `DoD-4.2.1`. Validates B-4.2.1.
- [ ] **V-4.2.2** — Verify results are correct against the developer's own 10-order test list. Checks
  `DoD-4.2.2`. Validates B-4.2.1.
