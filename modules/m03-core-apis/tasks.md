# Module 3: Core APIs — Tasks

**Objective:** Move LibraryHub to collections and real dates, bring all five business rules online for
the first time, and replace ad-hoc storage with a generic in-memory repository.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from. Note: `brief.md`'s "Still open" items (which business rules only became
checkable with this rewrite, and why the custom exceptions should be unchecked) are for the write-up, not
this checklist — they are not restated as tasks below.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-3.4`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-3.1.3`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 3.1 Strings and text | R-3.1 | — | — |
| 3.2 Wrapper types | R-3.2 | — | — |
| 3.3 Dates and times | R-3.3 | — | — |
| 3.4 Exceptions | R-3.4 | — | — |
| 3.5 Collections Framework | R-3.5 | — | — |
| 3.6 Ordering collections | R-3.6 | — | — |
| 3.7 Generics | R-3.7 | — | — |
| Lab 3.1 — LibraryHub v0.3 | — | B-3.1.1 – B-3.1.6 | V-3.1.1 – V-3.1.4 |
| Lab 3.2 — Checkpoint practical | — | B-3.2.1 – B-3.2.2 | V-3.2.1 – V-3.2.3 |

## Research

- [ ] **R-3.1** — Research why repeated string concatenation in a loop costs differently than using
  `StringBuilder`. (Subject 3.1)
- [ ] **R-3.2** — Research what specific comparison goes wrong because of `Integer` caching, and at what
  value it stops being safe to rely on. (Subject 3.2)
- [ ] **R-3.3** — Research which `java.time` type represents "a date with no time", and why that
  distinction matters for a due date. (Subject 3.3)
- [ ] **R-3.4** — Research what a class must provide to work with try-with-resources. (Subject 3.4)
- [ ] **R-3.5** — Research the cost difference between `ArrayList` and `LinkedList` for random access, for
  a list read far more often than it is modified. (Subject 3.5)
- [ ] **R-3.6** — Research what happens when `add()` is called on a list produced by `List.of(...)`.
  (Subject 3.6)
- [ ] **R-3.7** — Research what a caller can and cannot do with a parameter typed
  `List<? extends Number>`. (Subject 3.7)

## Build

### Lab 3.1 — LibraryHub v0.3: Collections and Errors

- [ ] **B-3.1.1** — Replace arrays with collections: a map of books by ID, a map of members by ID, a list
  of loans. (Step 1)
- [ ] **B-3.1.2** — Switch `Loan` date fields to `LocalDate`, computing days-late with `ChronoUnit`. (Step 2)
- [ ] **B-3.1.3** — Create custom unchecked exceptions in `com.libraryhub.exception` covering: book not
  found, member not found, no copies available, loan-limit exceeded, and suspended-member. (Step 3)
- [ ] **B-3.1.4** — Enforce business rule 1 (at most 3 active loans per member). (Step 4)
- [ ] **B-3.1.5** — Make the menu catch these exceptions and show a friendly message instead of crashing.
  (Step 5)
- [ ] **B-3.1.6** — Build a generic repository type (save, find-by-ID returning `Optional`, find-all,
  delete-by-ID) and use it for both books and members. (Step 6)

### Lab 3.2 — Checkpoint practical

- [ ] **B-3.2.1** — Build a task manager storing tasks with a title, priority and due date, supporting:
  add, list by priority (highest first), and list overdue tasks. (Step 1)
- [ ] **B-3.2.2** — Throw a custom exception when a task is added with a due date already in the past.
  (Step 2)

## Verify

### Lab 3.1 — LibraryHub v0.3: Collections and Errors

- [ ] **V-3.1.1** — Verify all 5 business rules are enforced. Checks `DoD-3.1.1`. Validates B-3.1.3,
  B-3.1.4.
- [ ] **V-3.1.2** — Verify every error path shows a clear message and the app keeps running. Checks
  `DoD-3.1.2`. Validates B-3.1.3, B-3.1.5, R-3.4.
- [ ] **V-3.1.3** — Verify the generic repository has no casts and no raw types. Checks `DoD-3.1.3`.
  Validates B-3.1.6, R-3.7.
- [ ] **V-3.1.4** — Verify the book list can be sorted by title or by year using two different
  `Comparator`s. Checks `DoD-3.1.4`. Validates B-3.1.1, R-3.6.

### Lab 3.2 — Checkpoint practical

- [ ] **V-3.2.1** — Verify the developer can name the access pattern (add, priority-ordered listing,
  overdue filtering) and explain why the chosen collection serves all three without a full re-sort or a
  full linear scan on every call. Checks `DoD-3.2.1`. Validates B-3.2.1, R-3.5.
- [ ] **V-3.2.2** — Verify a `Comparator` drives the priority ordering. Checks `DoD-3.2.2`. Validates
  B-3.2.1, R-3.6.
- [ ] **V-3.2.3** — Verify the custom exception is used for the past-due-date case. Checks `DoD-3.2.3`.
  Validates B-3.2.2, B-3.1.3.
