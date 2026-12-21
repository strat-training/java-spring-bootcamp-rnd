# Module 2: Object-Oriented Programming Brief

**Week:** 1 of 6 · **Builds on:** Module 1 · **Feeds into:** Module 3

## Objective

By the end of this stage, the developer designs classes with fields, constructors and methods; applies
encapsulation, inheritance, polymorphism and abstraction; chooses correctly between an abstract class and
an interface; and uses `enum`, `static` and `final` with intent. LibraryHub moves from parallel arrays to
real objects (v0.2), with its loan-fee logic behind a swappable interface.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 2.1 | Classes and construction | Classes and objects, `new`, references vs. values, constructors, `this`, constructor chaining | What does Java actually copy when a reference is assigned to a second variable? |
| 2.2 | Access and encapsulation | `private`, default, `protected`, `public`; getters/setters and why not every field needs a setter | When is a getter alone, with no setter, the right design for a field? |
| 2.3 | Inheritance and polymorphism | `extends`, `super`, method overriding, `@Override`; a parent-type reference holding a child object | What breaks if a subclass overrides a method but changes its visibility to more restrictive? |
| 2.4 | Abstraction | Abstract classes vs. interfaces, including `default` and `static` interface methods | Given two designs — one abstract class, one interface — for the same problem, what decides which to use? |
| 2.5 | Object identity | `Object` methods: `toString()`, `equals()`, `hashCode()` | Why does overriding `equals()` without also overriding `hashCode()` break hash-based collections? |
| 2.6 | `static`, `final`, enums | `static` and `final` fields/methods/classes; enums with fields and methods | What changes about an enum once it has its own fields and methods instead of just constant names? |
| 2.7 | Packages and design basics | Packages and imports; composition over inheritance; SOLID principles overview | When does composition clearly beat inheritance for a relationship that looks like "is-a" at first glance? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| JDK / IDE / VCS | Same as Module 1 |
| Package layout | `com.libraryhub.model`, `com.libraryhub.service`, `com.libraryhub.app` |

## Labs

### Lab 2.1: LibraryHub v0.2 — Real Objects

| Step | What the developer does |
| --- | --- |
| 1 | Refactors v0.1 from parallel arrays to classes, organized into `com.libraryhub.model`, `com.libraryhub.service`, `com.libraryhub.app` |
| 2 | Builds `model` classes `Book`, `Member`, `Loan`, and an enum `MemberStatus { ACTIVE, SUSPENDED }` |
| 3 | Keeps `Book.availableCopies` private, changed only through `borrowCopy()` and `returnCopy()` methods |
| 4 | Defines an interface `FeePolicy` with a fee-computation method, and implements two versions: a standard paid-fee policy and a no-fee policy (for staff) |
| 5 | Builds `LibraryService` in `service` with operations to add a book, register a member, borrow, and return |
| 6 | Overrides `equals`/`hashCode` on `Book` using its ISBN |
| **Acceptance** | No public fields anywhere in the model. Business rules 2 (14-day due date), 3 (borrow only if copies available) and 4 (suspended member cannot borrow) are enforced inside `LibraryService` — rule 1 (3-loan cap) is deferred to Module 3. The fee policy can be swapped without changing any `LibraryService` code. The menu gains "Register member", "Borrow" and "Return" options |

### Lab 2.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Designs a small vehicle system: an abstract base type, two concrete subclasses, and an interface exposing a daily-rental-rate method |
| 2 | Writes a `main` that holds mixed vehicle instances in one array and prints each one's rate purely through polymorphism |
| **Acceptance** | All fields are private with constructors setting them. Overriding methods are marked `@Override`. No `instanceof` check is used anywhere to decide which rate to compute |

## Deliverable

- [ ] `libraryhub` repository updated to LibraryHub v0.2
- [ ] Git tag `m02-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module
- [ ] `PROGRESS.md` row for Module 2

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| Business rule 1 (3 active loans) is explicitly deferred past this module — where will the loan count be tracked once it is enforced in Module 3? | Deciding this now avoids a rework of the `Loan`/`Member` relationship next module |
| Is an interface or an abstract class the right shape for `FeePolicy`, given it needs no shared state or default behavior yet? | The curriculum specifies an interface; the developer should be able to justify why, not just follow it |
