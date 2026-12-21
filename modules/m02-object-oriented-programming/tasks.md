# Module 2: Object-Oriented Programming — Tasks

**Objective:** Design classes with fields, constructors and methods; apply encapsulation, inheritance,
polymorphism and abstraction; and move LibraryHub from parallel arrays to real objects (v0.2) with a
swappable fee policy.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-2.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-2.1.2`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 2.1 Classes and construction | R-2.1 | — | — |
| 2.2 Access and encapsulation | R-2.2 | — | — |
| 2.3 Inheritance and polymorphism | R-2.3 | — | — |
| 2.4 Abstraction | R-2.4 | — | — |
| 2.5 Object identity | R-2.5 | — | — |
| 2.6 `static`, `final`, enums | R-2.6 | — | — |
| 2.7 Packages and design basics | R-2.7 | — | — |
| Lab 2.1 — LibraryHub v0.2 | — | B-2.1.1 – B-2.1.6 | V-2.1.1 – V-2.1.4 |
| Lab 2.2 — Checkpoint practical | — | B-2.2.1 – B-2.2.2 | V-2.2.1 – V-2.2.3 |

## Research

- [ ] **R-2.1** — Research what Java actually copies when a reference is assigned to a second variable.
  (Subject 2.1)
- [ ] **R-2.2** — Research when a getter alone, with no setter, is the right design for a field. (Subject
  2.2)
- [ ] **R-2.3** — Research what breaks if a subclass overrides a method but changes its visibility to more
  restrictive. (Subject 2.3)
- [ ] **R-2.4** — Research, given two designs for the same problem — one an abstract class, one an
  interface — what decides which to use. (Subject 2.4)
- [ ] **R-2.5** — Research why overriding `equals()` without also overriding `hashCode()` breaks
  hash-based collections. (Subject 2.5)
- [ ] **R-2.6** — Research what changes about an enum once it has its own fields and methods instead of
  just constant names. (Subject 2.6)
- [ ] **R-2.7** — Research when composition clearly beats inheritance for a relationship that looks like
  "is-a" at first glance. (Subject 2.7)

## Build

### Lab 2.1 — LibraryHub v0.2: Real Objects

- [ ] **B-2.1.1** — Refactor v0.1 from parallel arrays to classes, organized into `com.libraryhub.model`,
  `com.libraryhub.service` and `com.libraryhub.app`. (Step 1)
- [ ] **B-2.1.2** — Build the `model` classes `Book`, `Member`, `Loan`, and an enum `MemberStatus {
  ACTIVE, SUSPENDED }`. (Step 2)
- [ ] **B-2.1.3** — Keep `Book.availableCopies` private, changed only through `borrowCopy()` and
  `returnCopy()`. (Step 3)
- [ ] **B-2.1.4** — Define an interface `FeePolicy` with a fee-computation method, and implement a
  standard paid-fee version and a no-fee version (for staff). (Step 4)
- [ ] **B-2.1.5** — Build `LibraryService` with operations to add a book, register a member, borrow, and
  return. (Step 5)
- [ ] **B-2.1.6** — Override `equals`/`hashCode` on `Book` using its ISBN. (Step 6)

### Lab 2.2 — Checkpoint practical

- [ ] **B-2.2.1** — Design a vehicle system: an abstract base type, two concrete subclasses, and an
  interface exposing a daily-rental-rate method. (Step 1)
- [ ] **B-2.2.2** — Write a `main` that holds mixed vehicle instances in one array and prints each one's
  rate purely through polymorphism. (Step 2)

## Verify

### Lab 2.1 — LibraryHub v0.2: Real Objects

- [ ] **V-2.1.1** — Verify no public fields exist anywhere in the model. Checks `DoD-2.1.1`. Validates
  B-2.1.2, B-2.1.3, R-2.2.
- [ ] **V-2.1.2** — Verify business rules 2 (14-day due date), 3 (borrow only if copies available) and 4
  (suspended member cannot borrow) are enforced inside `LibraryService`, with rule 1 correctly left
  deferred. Checks `DoD-2.1.2`. Validates B-2.1.3, B-2.1.5.
- [ ] **V-2.1.3** — Verify the fee policy can be swapped without changing any `LibraryService` code.
  Checks `DoD-2.1.3`. Validates B-2.1.4, B-2.1.5, R-2.4.
- [ ] **V-2.1.4** — Verify the menu gains "Register member", "Borrow" and "Return" options. Checks
  `DoD-2.1.4`. Validates B-2.1.5.

### Lab 2.2 — Checkpoint practical

- [ ] **V-2.2.1** — Verify all fields are private, with constructors setting them. Checks `DoD-2.2.1`.
  Validates B-2.2.1, R-2.2.
- [ ] **V-2.2.2** — Verify overriding methods are marked `@Override`. Checks `DoD-2.2.2`. Validates
  B-2.2.1, R-2.3.
- [ ] **V-2.2.3** — Verify no `instanceof` check is used anywhere to decide which rate to compute. Checks
  `DoD-2.2.3`. Validates B-2.2.2, R-2.4.
