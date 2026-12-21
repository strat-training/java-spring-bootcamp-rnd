# Module 3: Core APIs Brief

**Week:** 2 of 6 · **Builds on:** Module 2 · **Feeds into:** Module 4

## Objective

By the end of this stage, the developer works confidently with `String`, `StringBuilder` and the
`java.time` API; handles errors with checked and unchecked exceptions, including custom ones; picks the
right collection (`List`, `Set`, `Map`, `Queue`) for a job; and writes generic classes and methods.
LibraryHub moves to collections and real dates (v0.3), all five business rules are enforced for the first
time, and a generic in-memory repository replaces the first ad-hoc storage.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 3.1 | Strings and text | `String` immutability, common methods, `StringBuilder`, text blocks | Why does repeated string concatenation in a loop behave differently in terms of cost from using `StringBuilder`? |
| 3.2 | Wrapper types | Autoboxing, wrapper classes, the `Integer` caching pitfall | What specific comparison goes wrong because of `Integer` caching, and at what value does it stop being safe to rely on? |
| 3.3 | Dates and times | `LocalDate`, `LocalDateTime`, `Duration`, `Period`, `ChronoUnit` | Which `java.time` type represents "a date with no time", and why does that distinction matter for a due date? |
| 3.4 | Exceptions | The `Throwable` hierarchy, checked vs. unchecked, `try`/`catch`/`finally`, multi-catch, try-with-resources, custom exceptions | What must a class provide to work with try-with-resources? |
| 3.5 | Collections Framework | `ArrayList`, `LinkedList`, `HashSet`, `LinkedHashSet`, `TreeSet`, `HashMap`, `LinkedHashMap`, `TreeMap`, `ArrayDeque`, `PriorityQueue` | For a list that is read far more often than it is modified, what cost difference exists between `ArrayList` and `LinkedList` for random access? |
| 3.6 | Ordering collections | `Comparable` vs. `Comparator`; `List.of`/`Map.of`; sequenced collections (`getFirst()`, `getLast()`, `reversed()`) | What happens when `add()` is called on a list produced by `List.of(...)`? |
| 3.7 | Generics | Generic classes and methods, bounded types (`<T extends Number>`), wildcards (`? extends`, `? super`) | What can a caller do, and not do, with a parameter typed `List<? extends Number>`? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| JDK / IDE / VCS | Same as Module 1 |
| Package layout | New package `com.libraryhub.exception` for custom exceptions |

## Labs

### Lab 3.1: LibraryHub v0.3 — Collections and Errors

| Step | What the developer does |
| --- | --- |
| 1 | Replaces arrays with collections: a map of books by ID, a map of members by ID, a list of loans |
| 2 | Switches `Loan` date fields to `LocalDate`, computing days-late with `ChronoUnit` |
| 3 | Creates custom unchecked exceptions in `com.libraryhub.exception` covering: book not found, member not found, no copies available, loan-limit exceeded, and suspended-member |
| 4 | Enforces business rule 1 (at most 3 active loans per member) — the last of the five rules to come online |
| 5 | Makes the menu catch these exceptions and show a friendly message instead of crashing |
| 6 | Builds a generic repository type (save, find-by-ID returning `Optional`, find-all, delete-by-ID) and uses it for both books and members |
| **Acceptance** | All 5 business rules are enforced. Every error path shows a clear message and the app keeps running. The generic repository has no casts and no raw types. The book list can be sorted by title or by year using two different `Comparator`s |

### Lab 3.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Builds a task manager storing tasks with a title, priority and due date, supporting: add, list by priority (highest first), and list overdue tasks |
| 2 | Throws a custom exception when a task is added with a due date already in the past |
| **Acceptance** | The developer can name the access pattern (how tasks are added, ordered by priority, and filtered for overdue) and explain why the chosen collection type serves it without a full re-sort or a full linear scan on every one of those three operations. A `Comparator` drives the priority ordering. The custom exception is used for the past-due-date case |

## Deliverable

- [ ] `libraryhub` repository updated to v0.3
- [ ] Git tag `m03-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module
- [ ] `PROGRESS.md` row for Module 3

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| Now that all 5 business rules are enforced, which ones were already correct from Module 2 and which needed the collections-based rewrite to even be checkable (e.g., counting active loans)? | Separates "always worked" from "only works now" in the write-up's evidence |
| Should the custom exceptions be checked or unchecked, given the curriculum calls for them but the menu is expected to recover from every one of them anyway? | The curriculum specifies unchecked; the developer should be able to say why that fits a UI-facing error path better than checked |
