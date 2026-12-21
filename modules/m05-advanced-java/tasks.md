# Module 5: Advanced Java — Files and Concurrency — Tasks

**Objective:** Read and write files with `java.nio.file`, understand race conditions and how to prevent
them, and run concurrent work with `ExecutorService`, `CompletableFuture`, and virtual threads. LibraryHub
gains durable CSV storage and survives a concurrency stress test on business rule 3 — v0.5.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-5.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-5.1.2`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 5.1 Files with NIO | R-5.1 | — | — |
| 5.2 Threads and races | R-5.2 | — | — |
| 5.3 Concurrency primitives | R-5.3 | — | — |
| 5.4 Thread-safe collections | R-5.4 | — | — |
| 5.5 Executors and async results | R-5.5 | — | — |
| 5.6 Virtual threads | R-5.6 | — | — |
| 5.7 JVM basics | R-5.7 | — | — |
| 5.8 Annotations and reflection | R-5.8 | — | — |
| Lab 5.1 — LibraryHub v0.5 | — | B-5.1.1 – B-5.1.4 | V-5.1.1 – V-5.1.3 |
| Lab 5.2 — Checkpoint practical | — | B-5.2.1 | V-5.2.1 – V-5.2.2 |

## Research

- [ ] **R-5.1** — Research what `Files.lines()` returns if the file is closed before the stream is fully
  consumed. (Subject 5.1)
- [ ] **R-5.2** — Research the smallest possible program that reliably demonstrates a race condition, and
  why it needs more than one thread touching the same mutable field. (Subject 5.2)
- [ ] **R-5.3** — Research what `volatile` guarantees, and what it does *not* protect against. (Subject
  5.3)
- [ ] **R-5.4** — Research when `CopyOnWriteArrayList` becomes the wrong choice because of how often the
  list is written to. (Subject 5.4)
- [ ] **R-5.5** — Research what happens to an exception thrown inside a `CompletableFuture` chain if
  `exceptionally` is never called. (Subject 5.5)
- [ ] **R-5.6** — Research which kind of workload gets no benefit from virtual threads over a small
  platform-thread pool. (Subject 5.6)
- [ ] **R-5.7** — Research what kind of code produces a `StackOverflowError` that a larger heap would not
  fix. (Subject 5.7)
- [ ] **R-5.8** — Research what an annotation's retention policy controls, and which policy runtime
  reflection requires. (Subject 5.8)

## Build

### Lab 5.1 — LibraryHub v0.5: Files and Safe Borrowing

- [ ] **B-5.1.1** — On exit, save books, members and loans to CSV files under `data/`; on start, load
  them back. A missing file means "start empty", not a crash. (Step 1)
- [ ] **B-5.1.2** — Write a standalone stress test that starts 100 virtual threads, all trying to borrow
  the same book that has 5 copies, with no protection against concurrent access, and record what goes
  wrong. (Step 2)
- [ ] **B-5.1.3** — Fix the borrowing path so that, under the same 100-virtual-thread stress test, exactly
  5 loans succeed every time it is run. Which concurrency primitive to use and exactly where in the borrow
  path it needs to sit is this stage's own design decision — see `brief.md`'s "Still open" table before
  starting this task. (Step 3)
- [ ] **B-5.1.4** — Add a menu option to import 1,000 books from a generated CSV file. (Step 4)

### Lab 5.2 — Checkpoint practical

- [ ] **B-5.2.1** — Build a "ticket counter" with 50 tickets and 200 concurrent buyers (virtual threads),
  where exactly 50 purchases must succeed, and print how many buyers failed. (Step 1)

## Verify

### Lab 5.1 — LibraryHub v0.5: Files and Safe Borrowing

- [ ] **V-5.1.1** — Verify data survives a restart. Checks `DoD-5.1.1`. Validates B-5.1.1.
- [ ] **V-5.1.2** — Verify the stress test gives exactly 5 successful loans on every one of 10 runs, after
  the fix. Checks `DoD-5.1.2`. Validates B-5.1.2, B-5.1.3, R-5.2, R-5.3.
- [ ] **V-5.1.3** — Verify all file code uses try-with-resources or the `Files` helper methods. Checks
  `DoD-5.1.3`. Validates B-5.1.1, R-5.1.

### Lab 5.2 — Checkpoint practical

- [ ] **V-5.2.1** — Verify the count of successful purchases is exactly 50 on every run. Checks
  `DoD-5.2.1`. Validates B-5.2.1.
- [ ] **V-5.2.2** — Verify `Thread.sleep` was not used as the fix for the race. Checks `DoD-5.2.2`.
  Validates B-5.2.1.
