# Module 5: Advanced Java — Files and Concurrency Brief

**Week:** 3 of 6 · **Builds on:** Module 4 · **Feeds into:** Module 6

## Objective

By the end of this stage, the developer reads and writes files with `java.nio.file`, can explain what a
race condition is and how shared state causes one, and can run concurrent work with `ExecutorService`,
`CompletableFuture`, and virtual threads. LibraryHub gains durable storage (CSV) and survives a deliberate
concurrency stress test with business rule 3 (borrow only if `availableCopies > 0`) still holding under
load — v0.5.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 5.1 | Files with NIO | `Path`, `Files.readAllLines`, `Files.writeString`, `Files.lines` (with try-with-resources); reading and writing CSV by hand | What does `Files.lines()` return if the file is closed before the stream is fully consumed? |
| 5.2 | Threads and races | `Thread`, `Runnable`, thread life cycle, `join`; race conditions and shared state | What is the smallest possible program that reliably demonstrates a race condition, and why does it need more than one thread touching the same mutable field? |
| 5.3 | Concurrency primitives | `synchronized`, `ReentrantLock`, `AtomicInteger`, `volatile` | What does `volatile` guarantee that it does *not* protect against? |
| 5.4 | Thread-safe collections | `ConcurrentHashMap`, `CopyOnWriteArrayList` | When does `CopyOnWriteArrayList` become the wrong choice because of how often the list is written to? |
| 5.5 | Executors and async results | `ExecutorService`, `Future`, `Callable`; `CompletableFuture` (`supplyAsync`, `thenApply`, `thenCombine`, `exceptionally`) | What happens to an exception thrown inside a `CompletableFuture` chain if `exceptionally` is never called? |
| 5.6 | Virtual threads | `Executors.newVirtualThreadPerTaskExecutor()` — when they help and when they do not | For which kind of workload do virtual threads give no benefit over a small platform-thread pool? |
| 5.7 | JVM basics | Heap vs. stack; garbage collection (overview); `OutOfMemoryError` vs. `StackOverflowError` | What kind of code produces a `StackOverflowError` that a larger heap would not fix? |
| 5.8 | Annotations and reflection | What annotations and reflection are, and why Spring needs them later | What does an annotation's retention policy control, and which policy does *runtime* reflection require? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| JDK | Java 25 LTS (Temurin), same as prior modules. Virtual threads are a stable JDK 25/21 feature used here for the first time |
| Storage | Plain CSV files under a `data/` folder — no database yet |
| Repository | Same `libraryhub` repository as prior modules |

## Labs

### Lab 5.1: LibraryHub v0.5 — Files and Safe Borrowing

| Step | What the developer does |
| --- | --- |
| 1 | On exit, saves books, members and loans to CSV files under `data/`; on start, loads them back. A missing file means "start empty", not a crash |
| 2 | Writes a standalone stress test that starts 100 virtual threads, all trying to borrow the same book that has 5 copies, and runs it with no protection against concurrent access — recording what goes wrong (more loans than copies allow? a negative copy count?) |
| 3 | Fixes the borrowing path so that, under the same 100-virtual-thread stress test, exactly 5 loans succeed every time it is run |
| 4 | Adds a menu option to import 1,000 books from a generated CSV file |
| **Acceptance** | Data survives a restart. The stress test gives exactly 5 successful loans on every one of 10 runs, after the fix. All file code uses try-with-resources or the `Files` helper methods |

### Lab 5.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Builds a "ticket counter" with 50 tickets and 200 concurrent buyers (virtual threads), where exactly 50 purchases must succeed, and prints how many buyers failed |
| **Acceptance** | The count of successful purchases is exactly 50 on every run. `Thread.sleep` is not used as the fix for the race |

## Deliverable

- [ ] `libraryhub` repository updated to LibraryHub v0.5
- [ ] Git tag `m05-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module
- [ ] `PROGRESS.md` row for Module 5

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| Which concurrency primitive fixes the borrowing race, and exactly where in the borrow path does it need to sit? The curriculum deliberately leaves this open ("use `synchronized` or a lock in the right place") | Placing a lock too broadly can serialize unrelated borrows; placing it too narrowly can leave the race in place. The developer has to find the exact boundary of the shared state first |
| "A missing file means start empty" — does an empty-but-present CSV file get the same treatment as a genuinely missing one, or is that a different case? | Module 7 replaces this storage with a real database; being precise now about what "empty" means avoids carrying an ambiguity forward |
