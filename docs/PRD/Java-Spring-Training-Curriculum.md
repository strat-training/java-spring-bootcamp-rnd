# Java & Spring Training Curriculum
### Beginner to Advanced · Self-Paced · 1-on-1

| | |
|---|---|
| **Audience** | One trainee, beginner level (some programming exposure helps, but is not required) |
| **Format** | Self-paced, self-contained. No trainer help needed to finish a module. |
| **Length** | 6 weeks · 12 modules · about 120 hours (about 20 hours a week) |
| **Main reference** | *Java Spring Framework 6 with Spring Boot 3* |
| **End goal** | Be ready to build the capstone project (given separately by the trainer in its own repository) |

---

## Table of Contents

1. [How to Use This Curriculum](#1-how-to-use-this-curriculum)
2. [Tools and Versions](#2-tools-and-versions)
3. [The Practice Project: LibraryHub](#3-the-practice-project-libraryhub)
4. [Schedule at a Glance](#4-schedule-at-a-glance)
5. [Modules](#5-modules)
   - [Module 1 – Java Basics and Setup](#module-1--java-basics-and-setup)
   - [Module 2 – Object-Oriented Programming](#module-2--object-oriented-programming)
   - [Module 3 – Core APIs: Strings, Exceptions, Collections, Generics](#module-3--core-apis-strings-exceptions-collections-generics)
   - [Module 4 – Modern Java: Lambdas, Streams, Records](#module-4--modern-java-lambdas-streams-records)
   - [Module 5 – Advanced Java: Files and Concurrency](#module-5--advanced-java-files-and-concurrency)
   - [Module 6 – Maven and Unit Testing](#module-6--maven-and-unit-testing)
   - [Module 7 – Java Database Connectivity (JDBC)](#module-7--java-database-connectivity-jdbc)
   - [Module 8 – Hibernate ORM](#module-8--hibernate-orm)
   - [Module 9 – Spring Core with Java-Based Configuration](#module-9--spring-core-with-java-based-configuration)
   - [Module 10 – Spring Boot and REST APIs](#module-10--spring-boot-and-rest-apis)
   - [Module 11 – Spring Data JPA, Transactions, and Testing](#module-11--spring-data-jpa-transactions-and-testing)
   - [Module 12 – Security, Monitoring, and Capstone Readiness](#module-12--security-monitoring-and-capstone-readiness)
6. [Final Assessment](#6-final-assessment)
7. [Progress Tracker](#7-progress-tracker)
8. [Appendix A – Quiz Answer Key](#appendix-a--quiz-answer-key)
9. [Appendix B – Getting Unstuck Without a Trainer](#appendix-b--getting-unstuck-without-a-trainer)
10. [Appendix C – Glossary](#appendix-c--glossary)

---

## 1. How to Use This Curriculum

Each module has the same parts:

| Part | What it is |
|---|---|
| **Learning objectives** | What you should be able to do when you finish |
| **Topics** | What to study |
| **Learning materials** | Where to read and watch. Always start with the main reference book, then the official docs. |
| **Hands-on lab** | Add a new feature to the practice project (LibraryHub) |
| **Practice exercises** | Small extra tasks to build skill |
| **Checkpoint** | A short quiz plus a practical task. Pass it before you move on. |

**Suggested daily rhythm (about 4 hours):**

1. **Read and watch** (1 hour) – learning materials.
2. **Type along** (1 hour) – type the examples yourself. Do not copy and paste.
3. **Build** (1.5 hours) – work on the lab.
4. **Review** (30 minutes) – write 3–5 lines in your `LEARNING-LOG.md`: what you learned, what was hard, what you still don't get.

**Rules for self-study:**

- **Pass each checkpoint before moving on.** Passing means 80% or more on the quiz and all "must have" items in the practical task.
- **Commit to Git every day.** Use clear messages, like `feat(m7): add JDBC book repository`.
- **Tag each finished module.** Example: `git tag m07-done`. This lets the trainer review your progress later.
- **Check the answer key only after you try.** The quiz answers are in [Appendix A](#appendix-a--quiz-answer-key).
- **Stuck for more than 30 minutes?** Follow [Appendix B](#appendix-b--getting-unstuck-without-a-trainer).

---

## 2. Tools and Versions

All tools are free. No Docker and no paid licenses are needed.

| Tool | Version | Notes |
|---|---|---|
| **JDK** | Java 25 (LTS) – Eclipse Temurin | Java 21 LTS also works for everything here |
| **IDE** | IntelliJ IDEA (free edition) **or** VS Code + "Extension Pack for Java" | Pick one and stay with it |
| **Build tool** | Apache Maven 3.9.x | Use the Maven Wrapper (`mvnw`) from Module 6 on |
| **Spring Boot** | **3.5.16** | Last release of the Spring Boot 3 line |
| **Spring Framework** | 6.2.x | Managed by Spring Boot 3.5.16 – do not pin it by hand |
| **Hibernate ORM** | 6.6.x | Managed by Spring Boot 3.5.16 |
| **Database** | H2 (file mode and in-memory) | Runs inside your app. Nothing to install. |
| **Testing** | JUnit 5, AssertJ, Mockito | Managed by Spring Boot 3.5.16 |
| **API testing** | Bruno | Free, open source, works offline |
| **Version control** | Git + GitHub | One repository for the practice project |

> ⚠️ **Version note – please read.**
> The trainee is asked to learn on **Spring Framework 6 and Spring Boot 3**, so this curriculum pins those versions. Be aware:
> - Free (open source) support for **Spring Boot 3.5 and Spring Framework 6.2 ended on 30 June 2026**. 3.5.16 was the final free patch.
> - The newer line is **Spring Boot 4 / Spring Framework 7** (first released November 2025; latest is 4.1.x).
> - About 90% of what you learn here carries over to Boot 4 unchanged. Module 12 has a short "bridge to Boot 4" lesson that covers the main differences.
> - If the capstone repository uses Boot 4, follow the capstone's versions.

**One place to manage versions (from Module 6 on):** even before you use Spring Boot, import the Spring Boot BOM (bill of materials) in your `pom.xml`. Then you never type version numbers for Spring, Hibernate, H2, or JUnit:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>3.5.16</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

---

## 3. The Practice Project: LibraryHub

You build **one project** across all 12 modules. It starts small and grows. This shows you *why* each new tool exists: you feel the pain first, then learn the fix.

**LibraryHub** is a system for a small library. Members borrow books and return them. Librarians add books and see overdue loans.

**Main things (entities):**

| Entity | Main fields |
|---|---|
| `Book` | id, isbn, title, author, publishedYear, totalCopies, availableCopies |
| `Member` | id, name, email, joinedOn, status (ACTIVE / SUSPENDED) |
| `Loan` | id, book, member, borrowedOn, dueOn, returnedOn |

**Business rules (used in many labs):**

1. A member can have at most **3 active loans**.
2. A loan is due **14 days** after borrowing.
3. A book can only be borrowed if `availableCopies > 0`.
4. A **suspended** member cannot borrow.
5. Late return fee: **₱10 per day late**.

**How LibraryHub grows:**

```
M1–M2   Console app, plain classes
M3–M4   In-memory collections, streams for reports
M5      Save/load to files, concurrent borrowing
M6      Maven project + unit tests
M7      Data stored in H2 using JDBC
M8      Data stored using Hibernate entities
M9      Wired together by the Spring container (Java config)
M10     REST API with Spring Boot
M11     Spring Data JPA, transactions, full test suite
M12     Security, monitoring, packaged and ready  →  Capstone
```

---

## 4. Schedule at a Glance

| Week | Module | Theme | Hours |
|---|---|---|---|
| 1 | M1 – Java Basics and Setup | Core Java | 10 |
| 1 | M2 – Object-Oriented Programming | Core Java | 10 |
| 2 | M3 – Core APIs | Core Java | 10 |
| 2 | M4 – Modern Java | Core Java | 10 |
| 3 | M5 – Advanced Java | Advanced Java | 10 |
| 3 | M6 – Maven and Unit Testing | Build and test | 10 |
| 4 | M7 – JDBC | Data access | 10 |
| 4 | M8 – Hibernate ORM | Data access | 10 |
| 5 | M9 – Spring Core (Java config) | Spring | 10 |
| 5 | M10 – Spring Boot and REST | Spring Boot | 10 |
| 6 | M11 – Spring Data JPA and Testing | Spring Boot | 10 |
| 6 | M12 – Security, Monitoring, Readiness | Spring Boot | 10 |
| | **Total** | | **120** |

**Self-paced:** if a module takes longer, that is fine. Depth matters more than speed. If you already know Java well, take the Module 1–4 checkpoints first. If you pass, skip ahead.

---

## 5. Modules

---

### Module 1 – Java Basics and Setup

**Week 1 · ~10 hours**

#### Learning objectives
By the end, you can:
- Install the JDK and IDE, and run Java from the command line and the IDE.
- Explain what the JDK, JRE, JVM, and bytecode are.
- Use variables, primitive types, operators, `if`/`switch`, and loops.
- Write and call static methods.
- Read input from the keyboard and print output.

#### Topics
1. How Java works: source code → `javac` → bytecode → JVM
2. Installing Temurin JDK 25, setting `JAVA_HOME`, checking with `java -version`
3. Your first program: `main` method, `javac`, `java`, and running single-file programs (`java Hello.java`)
4. Primitive types (`int`, `long`, `double`, `boolean`, `char`) and `String`
5. Type casting and `var`
6. Operators: arithmetic, comparison, logical, ternary
7. Control flow: `if`/`else`, `switch` (old style and new arrow style), `for`, enhanced `for`, `while`, `do-while`, `break`, `continue`
8. Arrays (one and two dimensions)
9. Static methods, parameters, return values, method overloading
10. `Scanner` for input; `printf` and `String.formatted()` for output
11. Git basics: `init`, `add`, `commit`, `push`, `.gitignore`

#### Learning materials
- **Main reference:** the Java fundamentals chapters of *Java Spring Framework 6 with Spring Boot 3*
- dev.java Learn – "Getting Started" and "Language Basics": https://dev.java/learn/
- Oracle Java Tutorials – Language Basics: https://docs.oracle.com/javase/tutorial/java/nutsandbolts/
- Git Handbook: https://docs.github.com/en/get-started/using-git/about-git

#### Hands-on lab: LibraryHub v0.1 – Console Menu
Create a GitHub repository named `libraryhub`. Build a console menu program:

```
=== LibraryHub ===
1. Add book
2. List books
3. Search by title
4. Exit
```

- Store up to 50 books in **arrays** (`String[] titles`, `String[] authors`, `int[] copies`).
- Put each menu action in its own static method.
- Show a clear message for bad input (for example, a letter where a number is expected).

**Done when:**
- [ ] The program runs from the command line and from the IDE
- [ ] All four menu options work
- [ ] Bad input does not crash the program
- [ ] Code is pushed to GitHub with at least 3 commits

#### Practice exercises
1. FizzBuzz from 1 to 100.
2. A method that checks if a number is prime.
3. Reverse an array in place.
4. A simple grade calculator: read 5 scores, print the average and the letter grade (use the new `switch`).
5. Print a multiplication table using nested loops.

#### Checkpoint 1
**Quiz (pass: 8 of 10)**
1. What does `javac` produce?
2. What is the difference between the JDK and the JRE?
3. What is the default value of an `int` field? Of a local `int` variable?
4. What does `5 / 2` give in Java? What about `5 / 2.0`?
5. What is the difference between `==` and `.equals()` for strings?
6. When does a `do-while` loop differ from a `while` loop?
7. What is method overloading?
8. Write the new arrow-style `switch` that returns `"Weekend"` for `SAT` and `SUN`, and `"Weekday"` otherwise.
9. What is the index of the last element of an array of length `n`?
10. What does `var` do? Can you write `var x;` with no value?

**Practical task (45 min):** Without notes, write a program that reads numbers until the user types `0`, then prints the count, sum, smallest, and largest.
- *Must have:* correct results; handles "first number is 0" without crashing.

---

### Module 2 – Object-Oriented Programming

**Week 1 · ~10 hours**

#### Learning objectives
- Design classes with fields, constructors, and methods.
- Use encapsulation, inheritance, polymorphism, and abstraction.
- Choose between an abstract class and an interface.
- Use `enum`, `static`, and `final` correctly.
- Organize code into packages.

#### Topics
1. Classes and objects; the `new` keyword; references vs. values
2. Constructors, `this`, constructor chaining
3. Access modifiers: `private`, default, `protected`, `public`
4. Encapsulation: getters, setters, and why not every field needs a setter
5. Inheritance: `extends`, `super`, method overriding, `@Override`
6. Polymorphism: a parent type holding a child object
7. Abstract classes and interfaces (including `default` and `static` methods)
8. `Object` methods: `toString()`, `equals()`, `hashCode()`
9. `static` and `final` (fields, methods, classes)
10. Enums with fields and methods
11. Packages and imports
12. Design basics: composition over inheritance; the SOLID principles (simple overview)

#### Learning materials
- **Main reference:** the object-oriented programming chapters
- dev.java – "Classes and Objects", "Interfaces", "Inheritance": https://dev.java/learn/
- Oracle Tutorials – Object-Oriented Programming Concepts: https://docs.oracle.com/javase/tutorial/java/concepts/

#### Hands-on lab: LibraryHub v0.2 – Real Objects
Refactor v0.1 to use classes instead of parallel arrays.

- Create packages: `com.libraryhub.model`, `com.libraryhub.service`, `com.libraryhub.app`.
- `model`: `Book`, `Member`, `Loan`, and enum `MemberStatus { ACTIVE, SUSPENDED }`.
- `Book` keeps `availableCopies` private. Change it only through `borrowCopy()` and `returnCopy()`.
- Create an interface `FeePolicy` with `long computeFee(int daysLate)`. Implement `StandardFeePolicy` (₱10 per day) and `NoFeePolicy` (always 0, for staff).
- `service`: `LibraryService` with `addBook`, `registerMember`, `borrow(memberId, bookId)`, `returnBook(loanId)`.
- Override `equals`/`hashCode` on `Book` using `isbn`.

**Done when:**
- [ ] No public fields anywhere
- [ ] Business rules 2, 3, and 4 are enforced in `LibraryService` (rule 1 comes in M3)
- [ ] The fee policy can be swapped without changing `LibraryService` code
- [ ] Menu now also has "Register member", "Borrow", "Return"

#### Practice exercises
1. Shape hierarchy: abstract `Shape` with `area()`; `Circle`, `Rectangle`, `Triangle`. Print total area of a list of shapes.
2. A `BankAccount` class that never allows a negative balance.
3. An enum `Planet` with mass and radius, plus a method for surface gravity.
4. Explain in 3 sentences in your log: why does overriding `equals` mean you must also override `hashCode`?

#### Checkpoint 2
**Quiz (pass: 8 of 10)**
1. Name the four pillars of OOP.
2. Can a class extend two classes? Can it implement two interfaces?
3. What is the difference between overloading and overriding?
4. When would you pick an abstract class over an interface?
5. What happens if you call `super()` in a constructor? Where must it be?
6. What does `final` mean on a class? On a method? On a variable?
7. If `a.equals(b)` is true, what must be true of their hash codes?
8. Which access modifier lets only classes in the same package see a member?
9. What does `static` mean for a field?
10. Give one benefit of composition over inheritance.

**Practical task (60 min):** Design a `Vehicle` system: abstract `Vehicle`, subclasses `Car` and `Motorcycle`, and an interface `Rentable` with `dailyRate()`. Write a `main` that puts mixed vehicles in one array and prints each rate using polymorphism.
- *Must have:* private fields, constructors, `@Override`, and no `instanceof` checks to compute rates.

---

### Module 3 – Core APIs: Strings, Exceptions, Collections, Generics

**Week 2 · ~10 hours**

#### Learning objectives
- Work with `String`, `StringBuilder`, and the date/time API.
- Handle errors with checked and unchecked exceptions, and create your own.
- Pick the right collection (`List`, `Set`, `Map`, `Queue`) for a job.
- Write and use generic classes and methods.

#### Topics
1. `String` is immutable; common methods; `StringBuilder`; text blocks (`"""`)
2. Wrapper classes and autoboxing; `Integer` caching pitfall
3. `java.time`: `LocalDate`, `LocalDateTime`, `Duration`, `Period`, `ChronoUnit`
4. Exceptions: the hierarchy (`Throwable` → `Exception` / `Error`), checked vs. unchecked
5. `try`/`catch`/`finally`, multi-catch, try-with-resources
6. Custom exceptions and when to use them
7. Collections Framework: `ArrayList`, `LinkedList`, `HashSet`, `LinkedHashSet`, `TreeSet`, `HashMap`, `LinkedHashMap`, `TreeMap`, `ArrayDeque`, `PriorityQueue`
8. `Comparable` vs. `Comparator`
9. `List.of`, `Map.of` (unmodifiable collections); sequenced collections (`getFirst()`, `getLast()`, `reversed()`)
10. Generics: generic classes, generic methods, bounded types (`<T extends Number>`), wildcards (`? extends`, `? super`)
11. Big-O basics for common collection operations

#### Learning materials
- **Main reference:** the chapters on exception handling, collections, and generics
- dev.java – "The Collections Framework" and "Generics": https://dev.java/learn/
- Oracle Tutorials – Exceptions: https://docs.oracle.com/javase/tutorial/essential/exceptions/
- dev.java – "The Date Time API": https://dev.java/learn/date-time/

#### Hands-on lab: LibraryHub v0.3 – Collections and Errors
- Replace arrays with collections: `Map<Long, Book>`, `Map<Long, Member>`, `List<Loan>`.
- Use `LocalDate` for `borrowedOn`, `dueOn`, `returnedOn`. Compute `daysLate` with `ChronoUnit.DAYS.between`.
- Create custom unchecked exceptions in `com.libraryhub.exception`: `BookNotFoundException`, `MemberNotFoundException`, `NoCopiesAvailableException`, `LoanLimitExceededException`, `MemberSuspendedException`.
- Enforce **rule 1** (max 3 active loans).
- The menu catches these exceptions and shows a friendly message.
- Create a generic `InMemoryRepository<T, ID>` with `save`, `findById` (returns `Optional<T>`), `findAll`, `deleteById`. Use it for books and members.

**Done when:**
- [ ] All 5 business rules are enforced
- [ ] Every error path shows a clear message and the app keeps running
- [ ] `InMemoryRepository` has no casts and no raw types
- [ ] Books list can be sorted by title or by year (two `Comparator`s)

#### Practice exercises
1. Count word frequency in a paragraph using `Map<String, Integer>`. Print the top 5.
2. Remove duplicates from a list while keeping the order.
3. Write a generic method `<T extends Comparable<T>> T max(List<T> list)`.
4. Write a method that parses a date string and throws your own `InvalidDateException` with a helpful message.

#### Checkpoint 3
**Quiz (pass: 8 of 10)**
1. Why is `String` immutable, and why does that matter?
2. Checked vs. unchecked exception: what is the difference? Give one example of each.
3. What does try-with-resources need from a class to work?
4. `HashSet` vs. `TreeSet`: what is the main difference?
5. What is the time cost of `get(i)` in `ArrayList` vs. `LinkedList`?
6. `Comparable` vs. `Comparator`: when do you use each?
7. What happens if you call `add()` on `List.of(1, 2, 3)`?
8. What does `<? extends Number>` let you do, and not do?
9. Which `java.time` class would you use for "a date with no time"?
10. Why should you not catch `Exception` everywhere?

**Practical task (60 min):** Build a `TaskManager` that stores tasks (title, priority, due date). Support: add, list by priority (highest first), list overdue tasks, and throw a custom exception when adding a task with a past due date.
- *Must have:* correct collection choices, a `Comparator`, a custom exception.

---

### Module 4 – Modern Java: Lambdas, Streams, Records

**Week 2 · ~10 hours**

#### Learning objectives
- Write lambdas and method references.
- Use the main functional interfaces (`Function`, `Predicate`, `Consumer`, `Supplier`).
- Process data with the Stream API, including grouping and collecting.
- Use `Optional` well.
- Use modern language features: records, sealed types, pattern matching.

#### Topics
1. Functional interfaces and `@FunctionalInterface`
2. Lambda syntax; method references (`Book::getTitle`, `String::toUpperCase`)
3. `java.util.function`: `Function`, `BiFunction`, `Predicate`, `Consumer`, `Supplier`, `UnaryOperator`
4. Streams: `filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`, `skip`
5. Terminal operations: `collect`, `forEach`, `reduce`, `count`, `anyMatch`, `findFirst`
6. `Collectors`: `toList`, `toMap`, `groupingBy`, `partitioningBy`, `counting`, `summingInt`, `joining`
7. `Stream.toList()`; primitive streams (`IntStream`, `mapToInt`, `sum`, `average`)
8. `Optional`: `map`, `orElse`, `orElseThrow`, `ifPresent` – and what *not* to do
9. Records: compact constructors, validation inside records
10. Sealed interfaces and classes (`sealed`, `permits`)
11. Pattern matching: `instanceof` patterns, `switch` patterns, record patterns
12. Unnamed variables (`_`)

#### Learning materials
- **Main reference:** the chapters on lambdas, streams, and modern Java features
- dev.java – "Lambda Expressions", "The Stream API", "Records", "Pattern Matching": https://dev.java/learn/
- JEP index for features from Java 17 to 25 (read the summaries only): https://openjdk.org/jeps/0

#### Hands-on lab: LibraryHub v0.4 – Reports
Add a "Reports" menu powered only by streams (no `for` loops):

1. **Overdue loans** – active loans where `dueOn` is before today, sorted by most days late.
2. **Books by author** – `Map<String, List<String>>` of author → titles.
3. **Top 3 most borrowed books** (count all loans per book).
4. **Total fees collected** from returned late loans.
5. **Members with no loans**.

Also:
- Turn `Loan` into a **record** if it fits your design (hint: `returnedOn` changes, so think about it – write your decision in the log).
- Create a sealed interface `LoanResult` with records `Borrowed(Loan loan)` and `Rejected(String reason)`. `LibraryService.tryBorrow(...)` returns `LoanResult`. The menu uses a `switch` pattern to print the result.

**Done when:**
- [ ] All 5 reports work and use streams
- [ ] `LoanResult` is sealed and handled with a `switch` that has no `default`
- [ ] No `Optional.get()` without a check

#### Practice exercises
1. From a list of employees (record with name, department, salary): average salary per department, highest paid per department, and names joined by commas.
2. Flatten `List<List<Integer>>` into one sorted list without duplicates.
3. Model shapes as a sealed interface with records, and compute area with a `switch` pattern.
4. Rewrite three loops from your M3 code using streams. Note in your log if the stream version is clearer or not.

#### Checkpoint 4
**Quiz (pass: 8 of 10)**
1. What makes an interface "functional"?
2. Which functional interface takes a `T` and returns a `boolean`?
3. Are streams lazy? What does that mean?
4. Can you reuse a stream after a terminal operation?
5. `map` vs. `flatMap`: what is the difference?
6. Write a stream that groups a `List<String>` by string length.
7. Why should you avoid `Optional` as a method parameter or field?
8. What does a record generate for you automatically?
9. What does `sealed` add that a normal interface does not?
10. Why is a `switch` over a sealed type safer without a `default` branch?

**Practical task (45 min):** Given a list of `Order(id, customer, items, total, status)` records, write streams to: (a) total revenue of `COMPLETED` orders, (b) customer with the most orders, (c) map of status → count.
- *Must have:* only streams and collectors; correct results on a test list of 10 orders you create.

---

### Module 5 – Advanced Java: Files and Concurrency

**Week 3 · ~10 hours**

#### Learning objectives
- Read and write files with `java.nio.file`.
- Explain threads, race conditions, and how to prevent them.
- Use `ExecutorService`, `CompletableFuture`, and virtual threads.
- Know the basics of JVM memory and garbage collection.

#### Topics
1. `Path`, `Files.readAllLines`, `Files.writeString`, `Files.lines` (with try-with-resources)
2. Reading and writing CSV by hand
3. Threads: `Thread`, `Runnable`, life cycle, `join`
4. Race conditions and shared state
5. `synchronized`, `ReentrantLock`, `AtomicInteger`, `volatile`
6. Thread-safe collections: `ConcurrentHashMap`, `CopyOnWriteArrayList`
7. `ExecutorService`, `Future`, `Callable`
8. `CompletableFuture`: `supplyAsync`, `thenApply`, `thenCombine`, `exceptionally`
9. **Virtual threads** (`Executors.newVirtualThreadPerTaskExecutor()`) – when they help and when they do not
10. JVM basics: heap vs. stack, garbage collection (overview only), `OutOfMemoryError` vs. `StackOverflowError`
11. Annotations and reflection basics (what they are – needed to understand Spring later)

#### Learning materials
- **Main reference:** the chapters on file handling, multithreading, and annotations
- dev.java – "Java I/O" and "Concurrency": https://dev.java/learn/
- Oracle Docs – Virtual Threads: https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html
- Oracle Tutorials – Annotations: https://docs.oracle.com/javase/tutorial/java/annotations/

#### Hands-on lab: LibraryHub v0.5 – Files and Safe Borrowing
1. **Save and load:** On exit, save books, members, and loans to `data/books.csv`, `data/members.csv`, `data/loans.csv`. On start, load them. A missing file means "start empty", not a crash.
2. **Concurrency test:** Write a `BorrowStressTest` (a plain `main` for now) that starts 100 virtual threads. All try to borrow the **same** book that has 5 copies.
   - Run it first **without** any locking. Record what goes wrong (more than 5 loans? negative copies?).
   - Fix it (use `synchronized` or a lock in the right place). Run again. Exactly 5 loans must succeed.
   - Write in your log: what was the race, and why does your fix work?
3. **Import:** Add menu option "Import books from CSV" that reads a file of 1,000 books (generate it with a small program).

**Done when:**
- [ ] Data survives a restart
- [ ] Stress test always gives exactly 5 successful loans after the fix (run it 10 times)
- [ ] All file code uses try-with-resources or `Files` helpers

#### Practice exercises
1. Count lines, words, and characters in a large text file.
2. Use `CompletableFuture` to "fetch" three fake prices (each with `Thread.sleep`) in parallel and print the lowest.
3. Compare the time to run 10,000 sleeping tasks on a fixed pool of 10 platform threads vs. virtual threads. Log the result.
4. Write a custom annotation `@Audited` and use reflection to list all methods that have it.

#### Checkpoint 5
**Quiz (pass: 8 of 10)**
1. What is a race condition?
2. What does `synchronized` guarantee?
3. Why is `count++` not thread-safe?
4. When would you use `ConcurrentHashMap` instead of `HashMap`?
5. What does `ExecutorService.shutdown()` do?
6. What is the main benefit of virtual threads?
7. Do virtual threads make CPU-heavy work faster? Why or why not?
8. What lives on the heap? What lives on the stack?
9. What is `Files.lines()` and why must you close it?
10. What is an annotation retention policy, and which one does runtime reflection need?

**Practical task (60 min):** Build a "ticket counter" with 50 tickets and 200 concurrent buyers (virtual threads). Exactly 50 purchases must succeed. Print how many failed.
- *Must have:* correct count every run; no `Thread.sleep` used as a "fix".

---

### Module 6 – Maven and Unit Testing

**Week 3 · ~10 hours**

#### Learning objectives
- Explain what Maven does and read a `pom.xml`.
- Manage dependencies, scopes, plugins, and the build life cycle.
- Write unit tests with JUnit 5, AssertJ, and Mockito.
- Build a runnable JAR.

#### Topics
1. Why build tools exist; Maven vs. Gradle (overview)
2. Standard folder layout: `src/main/java`, `src/test/java`, `src/main/resources`
3. `pom.xml`: `groupId`, `artifactId`, `version`, `packaging`, `properties`
4. Dependencies, transitive dependencies, `mvn dependency:tree`
5. Scopes: `compile`, `provided`, `runtime`, `test`
6. Build life cycle: `validate`, `compile`, `test`, `package`, `verify`, `install`
7. Plugins: compiler, surefire, jar, exec
8. BOMs and `dependencyManagement` (import the Spring Boot BOM – see [Section 2](#2-tools-and-versions))
9. Maven Wrapper (`mvnw`) and `.gitignore` for `target/`
10. Multi-module projects (overview)
11. JUnit 5: `@Test`, `@BeforeEach`, `@DisplayName`, `@ParameterizedTest`, `@Nested`
12. AssertJ assertions; testing exceptions with `assertThatThrownBy`
13. Mockito: `@Mock`, `when(...).thenReturn(...)`, `verify(...)`
14. Test naming and the Arrange–Act–Assert pattern

#### Learning materials
- **Main reference:** the Maven chapter
- Maven in 5 Minutes: https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html
- Maven Getting Started Guide: https://maven.apache.org/guides/getting-started/
- JUnit 5 User Guide: https://junit.org/junit5/docs/current/user-guide/
- AssertJ: https://assertj.github.io/doc/
- Mockito: https://site.mockito.org/

#### Hands-on lab: LibraryHub v1.0 – Maven Project with Tests
1. Convert LibraryHub to a Maven project (`groupId: com.libraryhub`, `artifactId: libraryhub`). Add the Maven Wrapper.
2. Set Java version with `<maven.compiler.release>25</maven.compiler.release>`.
3. Import the Spring Boot 3.5.16 BOM. Add `junit-jupiter`, `assertj-core`, `mockito-junit-jupiter` (test scope) **without versions**.
4. Extract a `BookRepository` interface. `LibraryService` now depends on the interface, not on `InMemoryRepository` directly (pass it in through the constructor).
5. Write tests for `LibraryService`:
   - Each of the 5 business rules has at least one passing test and one failing-case test.
   - Use a `@ParameterizedTest` for fee calculation (0, 1, 7, 30 days late).
   - Use Mockito to mock `BookRepository` in at least one test.
6. Configure the build to make a runnable JAR. Run it with `java -jar target/libraryhub-1.0.jar`.

**Done when:**
- [ ] `./mvnw clean verify` passes from a fresh clone
- [ ] At least 15 tests; all green
- [ ] No dependency versions typed by hand except the BOM
- [ ] `target/` is in `.gitignore`

#### Practice exercises
1. Run `./mvnw dependency:tree` and explain one transitive dependency in your log.
2. Make a test fail on purpose and read the Surefire report.
3. Add a JaCoCo plugin and view your coverage report (aim for 80%+ on the service package).

#### Checkpoint 6
**Quiz (pass: 8 of 10)**
1. What are Maven coordinates?
2. What is a transitive dependency?
3. What does the `test` scope mean?
4. Which life cycle phase runs unit tests?
5. What problem does a BOM solve?
6. Why commit the Maven Wrapper?
7. What is the difference between `@BeforeEach` and `@BeforeAll`?
8. How do you test that a method throws an exception with AssertJ?
9. What does `verify(mock).save(any())` check?
10. Why should a unit test not depend on another test's result?

**Practical task (60 min):** From an empty folder, create a Maven project for a `Calculator` class with `add`, `divide` (throws on divide by zero), and `average(List<Integer>)`. Write tests including a parameterized test.
- *Must have:* `./mvnw test` passes; exception case tested.

---

### Module 7 – Java Database Connectivity (JDBC)

**Week 4 · ~10 hours**

#### Learning objectives
- Write SQL for tables, keys, and joins.
- Connect to a database with JDBC and run queries safely.
- Use `PreparedStatement` to prevent SQL injection.
- Manage transactions by hand.
- Explain why a connection pool is needed.

#### Topics
1. SQL refresher: `CREATE TABLE`, primary and foreign keys, `INSERT`, `SELECT`, `UPDATE`, `DELETE`, `JOIN`, `GROUP BY`, indexes
2. H2 database: in-memory vs. file mode, the H2 web console
3. JDBC architecture: `DriverManager`, `Connection`, `Statement`, `PreparedStatement`, `ResultSet`
4. Mapping a `ResultSet` row to a Java object
5. **SQL injection** – what it is and why `PreparedStatement` stops it
6. Generated keys (`Statement.RETURN_GENERATED_KEYS`)
7. Transactions: `setAutoCommit(false)`, `commit`, `rollback`
8. Batch inserts
9. `DataSource` and connection pooling (HikariCP)
10. Running a `schema.sql` file at start-up
11. The DAO / Repository pattern

#### Learning materials
- **Main reference:** the JDBC chapter
- Oracle JDBC Tutorial: https://docs.oracle.com/javase/tutorial/jdbc/basics/
- H2 Database – Quickstart: https://www.h2database.com/html/quickstart.html
- OWASP – SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- HikariCP README: https://github.com/brettwooldridge/HikariCP

#### Hands-on lab: LibraryHub v1.1 – Real Database
1. Add `com.h2database:h2` and `com.zaxxer:HikariCP` (no versions – BOM manages them).
2. Write `src/main/resources/schema.sql` with tables `book`, `member`, `loan` (with foreign keys and a unique constraint on `book.isbn`).
3. Create `JdbcBookRepository`, `JdbcMemberRepository`, `JdbcLoanRepository` that implement your repository interfaces. Use **only** `PreparedStatement`.
4. **Borrow is a transaction:** insert the loan and decrease `available_copies` in one transaction. If either fails, roll back both.
5. Use a `HikariDataSource` (file mode: `jdbc:h2:./data/libraryhub`).
6. Remove the CSV save/load from M5 (the database replaces it). Keep the CSV *import* feature, using a **batch insert**.
7. Tests: use an in-memory H2 (`jdbc:h2:mem:test;DB_CLOSE_DELAY=-1`) for repository tests.

**Done when:**
- [ ] No string concatenation in any SQL with user input
- [ ] A forced failure during borrow (throw after the insert) leaves the database unchanged – prove it with a test
- [ ] Importing 1,000 books uses batching
- [ ] Repository tests pass against in-memory H2

#### Practice exercises
1. Write a query: top 5 members by number of loans (use `JOIN` and `GROUP BY`).
2. Try an SQL injection on a test method that uses `Statement` with string concatenation (`' OR '1'='1`). Then fix it with `PreparedStatement`. Log both results.
3. Time 1,000 inserts one-by-one vs. batched. Log the difference.

#### Checkpoint 7
**Quiz (pass: 8 of 10)**
1. What does a foreign key enforce?
2. Why is `PreparedStatement` safer than `Statement`?
3. What does `setAutoCommit(false)` do?
4. When should you call `rollback()`?
5. What happens if you forget to close a `Connection`?
6. What is a connection pool, and why use one?
7. How do you get the auto-generated ID after an insert?
8. What is the difference between H2 in-memory and file mode?
9. What is the DAO / Repository pattern for?
10. Name two pain points of plain JDBC that an ORM tries to solve.

**Practical task (60 min):** Create a `product` and `order_item` table. Write a JDBC method `placeOrder(productId, qty)` that lowers stock and inserts an order item in **one** transaction, and throws if stock is too low.
- *Must have:* `PreparedStatement`, transaction with rollback, a test that proves rollback works.

---

### Module 8 – Hibernate ORM

**Week 4 · ~10 hours**

#### Learning objectives
- Explain Object-Relational Mapping (ORM) and JPA vs. Hibernate.
- Map entities and relationships with Jakarta Persistence annotations.
- Use `Session` / `EntityManager` to save, load, update, and delete.
- Write JPQL queries.
- Spot and fix the N+1 query problem.

#### Topics
1. ORM: what it is; JPA (the standard) vs. Hibernate (the implementation)
2. Jakarta Persistence (`jakarta.persistence.*`) – note the `javax` → `jakarta` change
3. Setting up Hibernate with **Java-based configuration** (no XML): build a `SessionFactory` in code
4. Entity mapping: `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@Enumerated`
5. Relationships: `@ManyToOne`, `@OneToMany`, `@OneToOne`, `@ManyToMany`; owning side and `mappedBy`
6. Cascade types and `orphanRemoval`
7. Fetch types: `LAZY` vs. `EAGER`; `LazyInitializationException`
8. Entity states: transient, managed, detached, removed
9. Persistence context, dirty checking, and `flush`
10. JPQL and named queries; parameters
11. The **N+1 problem** and fixes: `JOIN FETCH`, entity graphs, batch size
12. `show_sql` / `format_sql` for learning; schema generation (`hbm2ddl.auto`) and why not to use `update` in production
13. Optimistic locking with `@Version`

#### Learning materials
- **Main reference:** the Hibernate chapters
- Hibernate ORM 6.6 – Introduction guide: https://docs.jboss.org/hibernate/orm/6.6/introduction/html_single/Hibernate_Introduction.html
- Hibernate ORM 6.6 – User Guide (reference): https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html
- Vlad Mihalcea – N+1 query problem: https://vladmihalcea.com/n-plus-1-query-problem/

#### Hands-on lab: LibraryHub v1.2 – Hibernate
1. Add `org.hibernate.orm:hibernate-core` (version from BOM).
2. Create a `HibernateConfig` class that builds the `SessionFactory` **in Java** (using `Configuration` and properties set in code). No `hibernate.cfg.xml`.
3. Turn `Book`, `Member`, `Loan` into entities:
   - `Loan` → `@ManyToOne(fetch = LAZY)` to `Book` and to `Member`
   - `Member` → `@OneToMany(mappedBy = "member")` loans
   - `Member.status` → `@Enumerated(EnumType.STRING)`
   - `Book` → `@Version` field for optimistic locking
4. Create `HibernateBookRepository`, `HibernateMemberRepository`, `HibernateLoanRepository` implementing the same interfaces as M7. `LibraryService` should not change at all – this proves your interface design works.
5. Write the "overdue loans with member name and book title" report as JPQL.
6. **N+1 hunt:** Turn on `show_sql`. Load all loans and print each member's name. Count the queries. Fix it with `JOIN FETCH`. Log the before/after query counts.

**Done when:**
- [ ] Swapping JDBC repos for Hibernate repos needs zero changes in `LibraryService`
- [ ] No `LazyInitializationException` in any menu option
- [ ] N+1 fix is shown in your log with query counts
- [ ] All service tests still pass

#### Practice exercises
1. Add a `Category` entity with `@ManyToMany` to `Book`. Query "all books in category X".
2. Show dirty checking: load a book, change its title, commit – with no `update()` call. Check the SQL log.
3. Trigger an `OptimisticLockException` by updating the same book from two sessions.

#### Checkpoint 8
**Quiz (pass: 8 of 10)**
1. What is the difference between JPA and Hibernate?
2. In a two-way relationship, which side is the "owner"?
3. What does `mappedBy` mean?
4. What is the default fetch type for `@ManyToOne`? For `@OneToMany`?
5. What causes a `LazyInitializationException`?
6. What is dirty checking?
7. Describe the N+1 problem in one sentence. Name one fix.
8. Why is `hbm2ddl.auto=update` risky in production?
9. What does `@Version` protect against?
10. JPQL queries use entity names or table names?

**Practical task (60 min):** Map `Author` (one) → `Book` (many) with Hibernate. Write a JPQL query for "authors with more than 2 books" and load authors with their books in **one** query.
- *Must have:* correct mapping with `mappedBy`; proof (SQL log) that only one query runs.

---

### Module 9 – Spring Core with Java-Based Configuration

**Week 5 · ~10 hours**

#### Learning objectives
- Explain Inversion of Control (IoC) and Dependency Injection (DI).
- Configure a Spring app using **only Java-based configuration** (`@Configuration` + `@Bean`) and component scanning.
- Control bean scopes, life cycle, profiles, and external properties.
- Use `JdbcTemplate` and Spring's declarative transactions.
- Explain the basics of AOP and proxies.

#### Topics
1. The problem: `new` everywhere and hard-wired dependencies
2. IoC container: `ApplicationContext`, `AnnotationConfigApplicationContext`
3. **Java-based configuration:** `@Configuration`, `@Bean`, `@ComponentScan`, `@Import`
4. Stereotypes: `@Component`, `@Service`, `@Repository`, `@Controller`
5. Dependency injection types: constructor (preferred), setter, field (avoid) – and why
6. Resolving more than one bean: `@Primary`, `@Qualifier`
7. Bean scopes: singleton, prototype (and web scopes – overview)
8. Bean life cycle: `@PostConstruct`, `@PreDestroy`, `initMethod`/`destroyMethod`
9. `@PropertySource`, `Environment`, `@Value`
10. Profiles: `@Profile`, activating profiles
11. Spring JDBC: `DataSource` bean, `JdbcTemplate`, `RowMapper`
12. Transactions: `PlatformTransactionManager`, `@EnableTransactionManagement`, `@Transactional`
13. AOP basics: aspect, advice, pointcut; `@Aspect`, `@Around`; how Spring uses proxies (and the self-call trap)
14. Spring Expression Language (SpEL) – overview

#### Learning materials
- **Main reference:** the Spring Core, IoC/DI, and Java-based configuration chapters of *Java Spring Framework 6 with Spring Boot 3*
- Spring Framework 6.2 Reference – Core Technologies: https://docs.spring.io/spring-framework/reference/6.2/core.html
  - Read: "The IoC Container" → "Java-based Container Configuration"
- Spring Framework 6.2 Reference – Data Access (JDBC, Transactions): https://docs.spring.io/spring-framework/reference/6.2/data-access.html
- Spring Framework 6.2 Reference – AOP: https://docs.spring.io/spring-framework/reference/6.2/core/aop.html

#### Hands-on lab: LibraryHub v2.0 – Spring Container
Add `spring-context`, `spring-jdbc`, `spring-orm`, `spring-aspects` (versions from BOM). **No Spring Boot yet.**

1. Create `AppConfig` with `@Configuration`, `@ComponentScan("com.libraryhub")`, `@EnableTransactionManagement`, `@PropertySource("classpath:application.properties")`.
2. Create `DataConfig` with `@Bean` methods for: `DataSource` (Hikari, values from properties), `JdbcTemplate`, and a `PlatformTransactionManager`.
3. Rewrite the JDBC repositories using `JdbcTemplate` and `RowMapper` (much shorter than M7 – compare line counts in your log).
4. Mark `LibraryService` as `@Service`; repositories as `@Repository`. Use **constructor injection only**.
5. Replace the manual commit/rollback in `borrow` with `@Transactional`. Prove rollback still works with a test.
6. `FeePolicy`: register both implementations as beans. Use `@Primary` on `StandardFeePolicy`. Use `@Profile("staff")` to switch to `NoFeePolicy`.
7. Create a `@Aspect` `TimingAspect` that logs how long each `LibraryService` method takes.
8. The `main` method now just creates `AnnotationConfigApplicationContext(AppConfig.class)` and gets the menu bean.
9. Tests: use `@SpringJUnitConfig(AppConfig.class)` with a `test` profile that uses in-memory H2.

**Done when:**
- [ ] No XML configuration anywhere
- [ ] No `new` for services or repositories outside `@Bean` methods
- [ ] `@Transactional` rollback is proven by a test
- [ ] Running with `-Dspring.profiles.active=staff` charges no fees
- [ ] Timing logs appear for service methods

#### Practice exercises
1. Show the difference between singleton and prototype: get the same bean twice and compare with `==`.
2. Call a `@Transactional` method from another method in the **same** class. Observe that the transaction does not start. Explain why in your log (proxy self-call).
3. Use `@Value("${library.max-loans:3}")` to make the loan limit configurable.

#### Checkpoint 9
**Quiz (pass: 8 of 10)**
1. What is Inversion of Control?
2. Why is constructor injection preferred over field injection?
3. What is the difference between `@Component` and `@Bean`?
4. What does `@Configuration` add compared with a plain class holding `@Bean` methods?
5. What is the default bean scope?
6. Two beans implement the same interface. Name two ways to choose one.
7. What does `@Profile` do?
8. How does Spring make `@Transactional` work behind the scenes?
9. Why doesn't `@Transactional` work on a self-call?
10. What is a pointcut?

**Practical task (60 min):** Without Spring Boot, build a tiny notification app: interface `Notifier` with `EmailNotifier` and `SmsNotifier`. Use Java config to pick one by profile, and inject a `@Value` sender name from a properties file.
- *Must have:* pure Java config, constructor injection, profile switch works.

---

### Module 10 – Spring Boot and REST APIs

**Week 5 · ~10 hours**

#### Learning objectives
- Explain what Spring Boot adds on top of Spring (starters, auto-configuration, embedded server).
- Build a REST API with proper HTTP methods, status codes, and JSON.
- Validate input and return clear, consistent error responses.
- Configure the app with `application.yml`, profiles, and `@ConfigurationProperties`.

#### Topics
1. Spring Boot: starters, auto-configuration, embedded Tomcat, `@SpringBootApplication`
2. Spring Initializr (https://start.spring.io) – pick **Spring Boot 3.5.x**
3. `application.properties` vs. `application.yml`; profile-specific files; `@ConfigurationProperties` (with records)
4. Spring MVC basics: `DispatcherServlet`, `@RestController`, `@RequestMapping`
5. `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`
6. `@PathVariable`, `@RequestParam`, `@RequestBody`, `ResponseEntity`
7. REST design: resource names, HTTP status codes (200, 201, 204, 400, 404, 409, 422)
8. DTOs (use records) vs. entities – why not expose entities
9. Bean Validation: `spring-boot-starter-validation`, `@Valid`, `@NotBlank`, `@Email`, `@Positive`, `@Size`
10. Error handling: `@RestControllerAdvice`, `@ExceptionHandler`, **`ProblemDetail`** (RFC 9457 error format)
11. Jackson basics: JSON naming, dates (`LocalDate`)
12. Pagination with query params (`page`, `size`)
13. Calling other APIs with `RestClient` (overview)
14. API docs with springdoc-openapi (Swagger UI) – optional
15. Logging with SLF4J + Logback; log levels per package
16. Spring Boot DevTools for fast restarts

#### Learning materials
- **Main reference:** the Spring Boot and Spring MVC / REST chapters
- Spring Boot 3.5 Reference: https://docs.spring.io/spring-boot/3.5/index.html
  - Read: "Developing with Spring Boot", "Core Features → Externalized Configuration", "Web → Servlet Web Applications"
- Spring Framework 6.2 – Web MVC: https://docs.spring.io/spring-framework/reference/6.2/web/webmvc.html
- Spring Guide – Building a RESTful Web Service: https://spring.io/guides/gs/rest-service
- Spring Guide – Validating Form Input: https://spring.io/guides/gs/validating-form-input
- Bruno docs: https://docs.usebruno.com/

#### Hands-on lab: LibraryHub v3.0 – REST API
Create a **new** Spring Boot 3.5.x project (`libraryhub-api`) with starters: Web, Validation, JDBC, H2, DevTools. Move your model, service, and `JdbcTemplate` repositories in.

**Endpoints:**

| Method | Path | Purpose | Success |
|---|---|---|---|
| GET | `/api/books?title=&page=&size=` | List/search books | 200 |
| GET | `/api/books/{id}` | Get one book | 200 / 404 |
| POST | `/api/books` | Add book | 201 + `Location` header |
| PUT | `/api/books/{id}` | Update book | 200 / 404 |
| DELETE | `/api/books/{id}` | Delete book | 204 / 404 / 409 if on loan |
| POST | `/api/members` | Register member | 201 |
| PATCH | `/api/members/{id}/status` | Suspend / activate | 200 |
| POST | `/api/loans` | Borrow `{memberId, bookId}` | 201 / 409 / 422 |
| POST | `/api/loans/{id}/return` | Return a book | 200 with fee |
| GET | `/api/loans/overdue` | Overdue report | 200 |

**Requirements:**
- Request and response bodies are **records** (DTOs). Entities never leave the service layer.
- Validation on all request DTOs (for example: ISBN not blank, copies ≥ 1, valid email).
- One `@RestControllerAdvice` maps your custom exceptions to `ProblemDetail` responses with the right status.
- `@ConfigurationProperties(prefix = "library")` record holding `maxLoans`, `loanDays`, `feePerDay`.
- `application-dev.yml` (H2 file + H2 console on) and `application-test.yml` (H2 in-memory).
- A Bruno collection in `/bruno` covering every endpoint, including error cases. Commit it.

**Done when:**
- [ ] Every endpoint works in Bruno, including at least one error case each
- [ ] Error responses are all `ProblemDetail` JSON with a clear `detail` message
- [ ] No entity classes appear in controller method signatures
- [ ] Business rule values come from `application.yml`, not hard-coded

#### Practice exercises
1. Add springdoc-openapi and check your API in Swagger UI.
2. Add a `GET /api/members/{id}/loans` endpoint.
3. Use `RestClient` to call a free public API (for example, Open Library's ISBN lookup) to auto-fill a book's title. Handle the "not found" case.

#### Checkpoint 10
**Quiz (pass: 8 of 10)**
1. What does `@SpringBootApplication` combine?
2. What is auto-configuration?
3. What is a "starter"?
4. Which status code for: created, no content, not found, conflict?
5. `@PathVariable` vs. `@RequestParam`: when do you use each?
6. Why use DTOs instead of returning entities?
7. What happens when `@Valid` fails on a `@RequestBody`?
8. What is `ProblemDetail`?
9. `@ConfigurationProperties` vs. `@Value`: why prefer the first for groups of settings?
10. Which is safer for updates: PUT or PATCH semantics? Explain the difference.

**Practical task (90 min):** From start.spring.io, build a "Todo API" with CRUD endpoints, validation, and `ProblemDetail` errors, using an in-memory `Map` store. Test it in Bruno.
- *Must have:* correct status codes; validation errors return 400 with field details.

---

### Module 11 – Spring Data JPA, Transactions, and Testing

**Week 6 · ~10 hours**

#### Learning objectives
- Replace hand-written repositories with Spring Data JPA.
- Write derived queries, `@Query` methods, pagination, and projections.
- Use `@Transactional` correctly in a Boot app (propagation, read-only, rollback rules).
- Manage the schema with Flyway.
- Write slice tests and integration tests.

#### Topics
1. `spring-boot-starter-data-jpa`: what it auto-configures (DataSource, EntityManager, transactions)
2. `JpaRepository`, `CrudRepository`, `ListCrudRepository`
3. Derived query methods (`findByTitleContainingIgnoreCase`)
4. `@Query` with JPQL and native SQL; `@Modifying`
5. Paging and sorting: `Pageable`, `Page<T>`, `Sort`
6. Projections (interface and record/DTO projections)
7. `@EntityGraph` to avoid N+1
8. Auditing: `@CreatedDate`, `@LastModifiedDate`, `@EnableJpaAuditing`
9. `@Transactional` in depth: `readOnly`, propagation (`REQUIRED`, `REQUIRES_NEW`), rollback rules for checked exceptions
10. Open Session in View: what it is and why to turn it off (`spring.jpa.open-in-view=false`)
11. Flyway database migrations (`V1__init.sql`, `V2__...`) and `ddl-auto=validate`
12. Testing pyramid: unit vs. slice vs. integration
13. `@WebMvcTest` + `MockMvc` + `@MockitoBean` (note: `@MockitoBean` replaces the older `@MockBean`, which is deprecated in Boot 3.4+)
14. `@DataJpaTest`
15. `@SpringBootTest` with a random port and `TestRestTemplate` or `RestClient`
16. Test data setup: `@Sql`, builders

#### Learning materials
- **Main reference:** the Spring Data JPA and testing chapters
- Spring Data JPA Reference: https://docs.spring.io/spring-data/jpa/reference/
- Spring Boot 3.5 – Data (SQL databases, Flyway): https://docs.spring.io/spring-boot/3.5/reference/data/sql.html
- Spring Boot 3.5 – Testing: https://docs.spring.io/spring-boot/3.5/reference/testing/index.html
- Spring Guide – Accessing Data with JPA: https://spring.io/guides/gs/accessing-data-jpa
- Spring Guide – Testing the Web Layer: https://spring.io/guides/gs/testing-web
- Flyway docs: https://documentation.red-gate.com/flyway

#### Hands-on lab: LibraryHub v3.1 – Spring Data JPA and Full Tests
1. Add Data JPA and Flyway. Remove the `JdbcTemplate` repositories.
2. Move your M8 entity mappings into the Boot project. Create `BookRepository extends JpaRepository<Book, Long>` (and the same for members and loans).
3. Write `V1__init.sql` for the schema and `V2__seed_data.sql` with 20 books and 5 members. Set `spring.jpa.hibernate.ddl-auto=validate` and `spring.jpa.open-in-view=false`.
4. Replace your custom search with derived queries and `Pageable`. `GET /api/books` returns a page.
5. Overdue report → `@Query` returning a **record projection** `OverdueLoanView(String memberName, String bookTitle, LocalDate dueOn, long daysLate)`.
6. Use `@EntityGraph` on the "loans for member" query. Confirm one SQL query in the log.
7. Add auditing (`createdAt`, `updatedAt`) to `Book`.
8. Service methods: reads are `@Transactional(readOnly = true)`; `borrow` and `returnBook` are `@Transactional`.
9. **Tests (target: 30+):**
   - Unit tests for `LibraryService` (Mockito, no Spring)
   - `@DataJpaTest` for custom queries
   - `@WebMvcTest` for `LoanController`, including validation and `ProblemDetail` errors
   - One `@SpringBootTest` end-to-end test: register member → add book → borrow → return late → check the fee

**Done when:**
- [ ] Schema comes only from Flyway; Hibernate only validates
- [ ] No N+1 queries in any endpoint (check the SQL log)
- [ ] `./mvnw verify` passes with 30+ tests across all three test types
- [ ] Coverage on service package is 80%+

#### Practice exercises
1. Add `V3__add_category.sql` and map `Category` (from M8 practice). Confirm Flyway applies it.
2. Write a `REQUIRES_NEW` audit log: every borrow attempt (success or failure) is saved to an `audit_log` table, even when the borrow rolls back.
3. Write a test that proves two concurrent borrows of the last copy cannot both succeed (`@Version` or a pessimistic lock).

#### Checkpoint 11
**Quiz (pass: 8 of 10)**
1. What does `JpaRepository` give you for free?
2. Write a derived query method for "members with status X, joined after date Y".
3. When do you need `@Modifying`?
4. What does `readOnly = true` do?
5. By default, does `@Transactional` roll back on a checked exception?
6. What is `REQUIRES_NEW` useful for?
7. Why turn off Open Session in View?
8. Why use Flyway instead of `ddl-auto=update`?
9. `@WebMvcTest` vs. `@SpringBootTest`: what does each load?
10. What does `@MockitoBean` do?

**Practical task (90 min):** Add a "reservation" feature: a member can reserve a book with no copies left; when a copy is returned, the first reservation becomes a loan automatically. Include a Flyway migration, repository, service logic, endpoint, and tests.
- *Must have:* migration, transactional service method, at least one `@WebMvcTest` and one `@DataJpaTest`.

---

### Module 12 – Security, Monitoring, and Capstone Readiness

**Week 6 · ~10 hours**

#### Learning objectives
- Secure a REST API with Spring Security (authentication and role-based access).
- Store passwords safely.
- Add health checks and metrics with Actuator.
- Package and run the app for different environments.
- Know the main changes between Spring Boot 3 and Spring Boot 4.

#### Topics
1. Spring Security 6 architecture: filter chain, `SecurityFilterChain` bean (Java config – no `WebSecurityConfigurerAdapter`, which was removed)
2. Authentication vs. authorization
3. HTTP Basic for APIs; stateless sessions
4. `UserDetailsService`, `PasswordEncoder` (BCrypt), users stored in the database
5. Role-based rules: `requestMatchers(...).hasRole(...)`; method security with `@PreAuthorize`
6. CORS and CSRF – what they are and when CSRF can be turned off for a stateless API
7. JWT and OAuth2 Resource Server – overview and when to use them
8. Testing security: `@WithMockUser`, `spring-security-test`
9. Actuator: `/actuator/health`, `/info`, `/metrics`; exposing endpoints safely
10. Custom health indicator
11. Logging for production: structured logging (JSON) in Boot 3.4+
12. Packaging: executable JAR, `--spring.profiles.active=prod`, environment variables
13. Clean code and layering review: controller → service → repository; package-by-feature
14. **Bridge to Spring Boot 4** (reading only): Spring Framework 7, Jakarta EE 11, Jackson 3, JSpecify null-safety, built-in API versioning, `@Retryable` in core, modular auto-configuration. Read the "Spring Boot 4.0 Migration Guide" summary.

#### Learning materials
- **Main reference:** the Spring Security and Actuator chapters
- Spring Security Reference (6.5 – the version used by Boot 3.5): https://docs.spring.io/spring-security/reference/6.5/index.html
  - Read: "Servlet Applications → Architecture", "Authentication → Username/Password", "Authorization → Authorize HTTP Requests"
- Spring Guide – Securing a Web Application: https://spring.io/guides/gs/securing-web
- Spring Boot 3.5 – Actuator: https://docs.spring.io/spring-boot/3.5/reference/actuator/index.html
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- Spring Boot 4.0 Migration Guide: https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide

#### Hands-on lab: LibraryHub v4.0 – Secure and Ready
1. Add Security and Actuator starters.
2. Add an `app_user` table (Flyway `V4`) with username, BCrypt password hash, role (`LIBRARIAN` or `MEMBER`). Seed one of each (store the hash, never the plain password).
3. Implement `UserDetailsService` backed by JPA.
4. `SecurityFilterChain` rules:

   | Endpoint | Access |
   |---|---|
   | `GET /api/books/**` | Anyone (no login) |
   | `POST/PUT/DELETE /api/books/**` | `LIBRARIAN` |
   | `/api/members/**` | `LIBRARIAN` |
   | `POST /api/loans`, `POST /api/loans/{id}/return` | `LIBRARIAN` or `MEMBER` |
   | `GET /api/loans/overdue` | `LIBRARIAN` |
   | `/actuator/health` | Anyone |
   | Other `/actuator/**` | `LIBRARIAN` |

5. Stateless sessions, HTTP Basic, CSRF off for the API (write the reason in a code comment).
6. Add a custom `HealthIndicator` that reports `DOWN` if more than 50% of books have zero copies.
7. Add an `application-prod.yml` that reads the database URL and credentials from environment variables.
8. Security tests: anonymous user gets 401 on a protected endpoint; `MEMBER` gets 403 on a librarian endpoint; `LIBRARIAN` gets 200.
9. Update the Bruno collection with auth.
10. Write a `README.md`: what the app does, how to run it (dev and prod), how to run tests, the API list, and known limits.
11. Final cleanup: remove dead code, fix warnings, make sure `./mvnw clean verify` passes from a fresh clone.

**Done when:**
- [ ] All access rules in the table are proven by tests
- [ ] No plain-text passwords anywhere in the repository
- [ ] `/actuator/health` shows your custom indicator
- [ ] App runs with `java -jar` using the `prod` profile and environment variables
- [ ] README lets a stranger run the project in under 10 minutes
- [ ] Git tag `v4.0` created

#### Practice exercises
1. Add method security: only the member who owns a loan (or a librarian) can return it. Use `@PreAuthorize`.
2. Read the Boot 4 migration guide and list in your log 5 things you would need to change to upgrade LibraryHub.
3. (Stretch) Replace HTTP Basic with JWT using the OAuth2 Resource Server starter and a locally signed key.

#### Checkpoint 12
**Quiz (pass: 8 of 10)**
1. Authentication vs. authorization: what is the difference?
2. In Spring Security 6, how do you define security rules?
3. Why use BCrypt instead of SHA-256 for passwords?
4. What is the difference between a 401 and a 403?
5. When is it safe to turn off CSRF protection?
6. What does `@PreAuthorize("hasRole('LIBRARIAN')")` do?
7. Which Actuator endpoint is safe to expose publicly, and which are not?
8. How do you pass a database password to a prod app without putting it in Git?
9. Name three big changes in Spring Boot 4 compared with Boot 3.
10. What does `@WithMockUser(roles = "MEMBER")` do in a test?

**Practical task:** The Final Assessment (below) replaces this module's practical task.

---

## 6. Final Assessment

Take this after passing Checkpoint 12. Allow **one full day (about 6–8 hours)**. Work alone with no AI help and no copying from LibraryHub (reading official docs is fine).

### Part A – Written review (1 hour)
Answer in your own words (half a page each) in `FINAL-ASSESSMENT.md`:
1. Walk through what happens from the moment an HTTP `POST /api/loans` arrives to the moment the database row is saved. Name every layer and Spring feature involved.
2. Compare JDBC, Hibernate, and Spring Data JPA. When might you still use `JdbcTemplate` in a Spring Boot app?
3. Explain how `@Transactional` works and describe two ways it can silently fail.
4. Explain the N+1 problem and how you found and fixed it in LibraryHub.

### Part B – Build task (5–6 hours)
Build **"EventHub"**, a small event-booking API, from an empty folder:

- Entities: `Event` (title, venue, startsAt, capacity, seatsLeft), `Attendee` (name, email), `Booking` (event, attendee, bookedAt, status)
- Rules: no booking if `seatsLeft = 0`; an attendee cannot book the same event twice; cancelling gives the seat back; cannot book an event that already started
- Must use: Spring Boot 3.5.x, Maven, Spring Data JPA, H2, Flyway, validation, `ProblemDetail` errors, Spring Security (ORGANIZER and ATTENDEE roles), Actuator health
- At least 15 tests (unit, `@WebMvcTest`, `@DataJpaTest`, one `@SpringBootTest`)
- README and a Bruno collection

### Scoring rubric (self-score first, then the trainer reviews)

| Area | Weight | 4 – Excellent | 3 – Good | 2 – Needs work | 1 – Not met |
|---|---|---|---|---|---|
| **Correctness** | 25% | All rules work, all edge cases handled | All rules work, small gaps | Some rules missing | App does not run |
| **Code design** | 20% | Clean layers, DTOs, constructor injection, small methods | Mostly clean | Mixed layers, entities in controllers | No clear structure |
| **Data layer** | 15% | Correct mappings, migrations, no N+1, transactions right | Minor issues | Uses `ddl-auto=update` or N+1 present | Broken mappings |
| **Testing** | 15% | 15+ meaningful tests across all types, all pass | 10–14 tests | Few tests or failing tests | No tests |
| **Security** | 10% | Roles enforced and tested, hashed passwords | Roles enforced, not tested | Partly secured | Not secured |
| **API quality** | 10% | Correct verbs, status codes, validation, `ProblemDetail` | Small inconsistencies | Wrong status codes often | Not RESTful |
| **Docs and Git** | 5% | Clear README, clean commit history | Basic README | Hard to run | None |

**Pass mark:** weighted average of **3.0 or higher**, with no area scored 1.

**Ready for capstone when:** all 12 checkpoints are passed, LibraryHub v4.0 is tagged, and the Final Assessment is passed.

---

## 7. Progress Tracker

Copy this table into your repository as `PROGRESS.md` and update it as you go.

| Module | Started | Finished | Quiz score | Practical passed | Git tag | Notes |
|---|---|---|---|---|---|---|
| M1 Java Basics | | | /10 | ☐ | `m01-done` | |
| M2 OOP | | | /10 | ☐ | `m02-done` | |
| M3 Core APIs | | | /10 | ☐ | `m03-done` | |
| M4 Modern Java | | | /10 | ☐ | `m04-done` | |
| M5 Advanced Java | | | /10 | ☐ | `m05-done` | |
| M6 Maven & Testing | | | /10 | ☐ | `m06-done` | |
| M7 JDBC | | | /10 | ☐ | `m07-done` | |
| M8 Hibernate | | | /10 | ☐ | `m08-done` | |
| M9 Spring Core | | | /10 | ☐ | `m09-done` | |
| M10 Spring Boot & REST | | | /10 | ☐ | `m10-done` | |
| M11 Spring Data & Testing | | | /10 | ☐ | `m11-done` | |
| M12 Security & Readiness | | | /10 | ☐ | `v4.0` | |
| Final Assessment | | | Rubric: /4 | ☐ | `final` | |

---

## Appendix A – Quiz Answer Key

> Try every quiz first. Mark your own answers, then read the key. If you got one wrong, go back to the topic before moving on.

### Checkpoint 1
1. Bytecode (`.class` files) that the JVM runs.
2. The JDK has the tools to build Java (compiler, etc.) plus the runtime. The JRE is only the runtime. Modern JDKs no longer ship a separate JRE.
3. A field defaults to `0`. A local variable has **no** default – you must set it before use or the code will not compile.
4. `5 / 2` is `2` (integer division). `5 / 2.0` is `2.5`.
5. `==` checks if two references point to the same object. `.equals()` checks if the text is the same. Always use `.equals()` for strings.
6. `do-while` always runs the body at least once.
7. Several methods with the same name but different parameter lists.
8. ```java
   String type = switch (day) {
       case SAT, SUN -> "Weekend";
       default -> "Weekday";
   };
   ```
9. `n - 1`.
10. `var` lets the compiler infer the type of a local variable. No – `var x;` does not compile because there is nothing to infer from.

### Checkpoint 2
1. Encapsulation, inheritance, polymorphism, abstraction.
2. No – only one class. Yes – many interfaces.
3. Overloading: same name, different parameters, same class (decided at compile time). Overriding: a subclass replaces a parent method with the same signature (decided at run time).
4. When subclasses share state (fields) or common code, and they are truly "a kind of" the parent.
5. It calls the parent constructor. It must be the first statement (Java 25 allows some statements before it, as long as they do not use `this`).
6. Class: cannot be extended. Method: cannot be overridden. Variable: cannot be reassigned.
7. Their hash codes must be equal.
8. Default (package-private – no modifier).
9. The field belongs to the class, not to each object. All objects share one copy.
10. Any one: more flexible (swap parts at run time); avoids deep, fragile class trees; easier to test.

### Checkpoint 3
1. It can be safely shared, cached (string pool), and used as a map key; it is thread-safe. Changes create new strings, so use `StringBuilder` when building text in a loop.
2. Checked: the compiler forces you to handle or declare it (e.g., `IOException`). Unchecked: extends `RuntimeException`, not forced (e.g., `NullPointerException`, `IllegalArgumentException`).
3. The class must implement `AutoCloseable`.
4. `HashSet` has no order and is faster (O(1)). `TreeSet` keeps items sorted (O(log n)).
5. `ArrayList.get(i)` is O(1). `LinkedList.get(i)` is O(n).
6. `Comparable`: the class's one natural order (inside the class). `Comparator`: any number of extra orders, defined outside the class.
7. It throws `UnsupportedOperationException`.
8. You can **read** items as `Number`. You cannot **add** items (except `null`), because the exact type is unknown.
9. `LocalDate`.
10. It hides bugs, catches things you cannot handle, and makes errors hard to find. Catch the specific exceptions you can handle.

### Checkpoint 4
1. It has exactly one abstract method.
2. `Predicate<T>`.
3. Yes. Intermediate operations do nothing until a terminal operation runs.
4. No – it throws `IllegalStateException`.
5. `map` turns each item into one item. `flatMap` turns each item into a stream and flattens all of them into one stream.
6. `list.stream().collect(Collectors.groupingBy(String::length));`
7. `Optional` was designed as a return type. As a field it is not serializable and adds overhead; as a parameter it makes calls awkward. Use overloads or `null` checks instead.
8. A canonical constructor, private final fields, accessor methods, `equals`, `hashCode`, and `toString`.
9. It limits which classes can implement or extend it, so the compiler knows the full list.
10. The compiler checks that every allowed type is handled. If someone adds a new type later, the `switch` fails to compile instead of failing silently at run time.

### Checkpoint 5
1. When two or more threads use shared data at the same time and the result depends on timing.
2. Only one thread at a time runs the block for that lock, and changes are visible to the next thread that takes the lock.
3. It is three steps (read, add, write). Two threads can read the same value and both write the same result.
4. When many threads read and write the map at the same time.
5. It stops accepting new tasks and lets running tasks finish.
6. You can run a very large number of blocking tasks (like waiting for I/O) cheaply, with simple blocking code.
7. No. They help with **waiting** (I/O), not with **computing**. CPU work is limited by CPU cores.
8. Heap: objects. Stack: method calls, local variables, and references.
9. It returns a lazy stream of lines that keeps the file open. Close it (try-with-resources) or the file handle leaks.
10. It controls how long an annotation is kept. Runtime reflection needs `RetentionPolicy.RUNTIME`.

### Checkpoint 6
1. `groupId`, `artifactId`, `version` – they uniquely identify a project or library.
2. A dependency of your dependency, pulled in automatically.
3. The library is only available when compiling and running tests, not in the final app.
4. `test`.
5. It keeps versions of related libraries in one place so they work together, and you do not type versions yourself.
6. Everyone (and every build server) uses the same Maven version without installing it.
7. `@BeforeEach` runs before every test. `@BeforeAll` runs once before all tests in the class (and must be `static` by default).
8. `assertThatThrownBy(() -> service.borrow(1L, 2L)).isInstanceOf(NoCopiesAvailableException.class);`
9. That `save` was called once on the mock, with any argument.
10. Tests can run in any order. Shared state makes tests flaky and hard to debug.

### Checkpoint 7
1. That a value in one table must exist in another table (no orphan rows).
2. Values are sent separately from the SQL, so user input can never change the query. It is also faster when reused.
3. It starts a manual transaction – changes are not saved until you call `commit()`.
4. When any step in the transaction fails, to undo all changes.
5. The connection stays open. Soon the database or pool runs out of connections and the app hangs.
6. A set of ready-to-use open connections that are reused. Opening a new connection is slow.
7. Use `prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)` then `getGeneratedKeys()`.
8. In-memory data disappears when the app stops. File mode saves data to disk.
9. To keep all database code in one place, behind an interface, so the rest of the app does not depend on SQL details.
10. Any two: lots of repeated code; manual mapping of rows to objects; manual handling of relationships; SQL is tied to one database.

### Checkpoint 8
1. JPA is the standard (a set of interfaces and rules). Hibernate is one implementation of it (with extra features).
2. The side that holds the foreign key – usually the `@ManyToOne` side.
3. "This side is not the owner; the relationship is mapped by the field named here on the other side."
4. `@ManyToOne`: `EAGER`. `@OneToMany`: `LAZY`. (Best practice: set `@ManyToOne` to `LAZY` yourself.)
5. Reading a lazy relationship after the session/persistence context is closed.
6. Hibernate notices changes to managed entities and writes them to the database automatically on flush/commit.
7. Loading N parent rows causes 1 query plus N extra queries for their children. Fix: `JOIN FETCH` (or entity graph, or batch fetching).
8. It can make wrong or partial schema changes, never drops old columns, and gives no history or review. Use migrations (Flyway).
9. Lost updates when two users change the same row at the same time.
10. Entity names (and field names), not table names.

### Checkpoint 9
1. The framework creates and connects your objects, instead of your code doing it with `new`.
2. Dependencies are clear and required, fields can be `final`, and the class is easy to test without Spring.
3. `@Component` marks your own class for scanning. `@Bean` is a method in a config class that creates an object – useful for third-party classes you cannot annotate.
4. Spring makes the class a proxy so that calling one `@Bean` method from another returns the same singleton, not a new object.
5. Singleton.
6. Any two: `@Primary`, `@Qualifier`, `@Profile`, or inject by a specific type.
7. Registers a bean only when that profile is active.
8. It wraps the bean in a proxy that starts the transaction before the method and commits or rolls back after.
9. A call inside the same class does not go through the proxy, so the transaction logic never runs.
10. An expression that picks which methods an advice applies to.

### Checkpoint 10
1. `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`.
2. Spring Boot creates beans for you based on what is on the classpath and your properties (for example, a `DataSource` when H2 is present).
3. A dependency that brings in a set of libraries for one purpose (for example, `spring-boot-starter-web`).
4. Created: 201. No content: 204. Not found: 404. Conflict: 409.
5. `@PathVariable` for which resource (`/books/5`). `@RequestParam` for filters and options (`?title=java`).
6. To control what is sent, avoid leaking internal fields, avoid lazy-loading errors and loops in JSON, and let the API and database change separately.
7. Spring throws `MethodArgumentNotValidException`; by default, the response is 400 Bad Request.
8. A standard JSON format for API errors (RFC 9457), with fields like `type`, `title`, `status`, `detail`, `instance`.
9. Type-safe, grouped, validated, easy to test, and IDE auto-complete works.
10. PUT replaces the whole resource (missing fields may be cleared). PATCH changes only the fields sent. Neither is "safer" by itself – PATCH avoids accidentally wiping fields; PUT is simpler and idempotent.

### Checkpoint 11
1. CRUD methods, paging and sorting, `findAll`, `count`, `existsById`, batch save/delete, and flush.
2. `List<Member> findByStatusAndJoinedOnAfter(MemberStatus status, LocalDate date);`
3. For `@Query` methods that run `UPDATE` or `DELETE`.
4. Tells the database and Hibernate no writes will happen, so Hibernate skips dirty checking (faster), and some databases optimize.
5. No. It rolls back on unchecked exceptions and errors only. Use `rollbackFor` for checked ones.
6. Saving something (like an audit log) that must stay even if the outer transaction rolls back.
7. It keeps the database connection open during view rendering, hides lazy-loading mistakes, and can cause hidden queries.
8. Versioned, reviewable, repeatable schema changes that work the same in every environment.
9. `@WebMvcTest`: only the web layer (controllers, advice, converters). `@SpringBootTest`: the full application.
10. Replaces a bean in the Spring test context with a Mockito mock.

### Checkpoint 12
1. Authentication: who are you? Authorization: what are you allowed to do?
2. By declaring a `SecurityFilterChain` `@Bean` that uses the `HttpSecurity` builder.
3. BCrypt is slow on purpose and adds a salt, which makes brute-force attacks much harder. SHA-256 is fast, which helps attackers.
4. 401: not logged in (or bad credentials). 403: logged in, but not allowed.
5. For a stateless API that does not use cookies for authentication (for example, HTTP Basic or tokens in headers).
6. Only users with role `LIBRARIAN` can call the method; others get 403.
7. `health` (with details hidden) is usually safe. `env`, `beans`, `heapdump`, `configprops`, `loggers` should not be public.
8. Environment variables (or a secrets manager), referenced in `application-prod.yml` as `${DB_PASSWORD}`.
9. Any three: Spring Framework 7; Jakarta EE 11; Jackson 3; JSpecify null-safety annotations; built-in API versioning; retry support in core; modular auto-configuration; Hibernate 7.
10. Runs the test as if a logged-in user with role `MEMBER` made the request.

---

## Appendix B – Getting Unstuck Without a Trainer

Follow these steps **in order** when stuck:

1. **Read the full error message.** Scroll to the first `Caused by:` line – that is usually the real problem.
2. **Make it smaller.** Comment out code until the error goes away, then add it back piece by piece.
3. **Use the debugger.** Set a breakpoint, step through, and watch variables. Do not guess.
4. **Check the official docs** for the exact class or annotation (links are in each module).
5. **Search the exact error text** (remove your own class names) with the version, e.g. `"LazyInitializationException" spring boot 3`.
6. **Check versions.** Many problems come from mixing `javax.*` and `jakarta.*` imports, or from old tutorials (Spring Boot 2 / Spring 5). If a tutorial uses `javax.persistence` or `WebSecurityConfigurerAdapter`, it is too old.
7. **Write it down.** Explain the problem in your `LEARNING-LOG.md` as if to someone else. Often this alone shows the answer.
8. **Still stuck after 2 hours?** Note it as a "blocker" in `PROGRESS.md`, skip to the next part of the module, and come back later.

**Common traps in this stack:**

| Symptom | Likely cause |
|---|---|
| `NoSuchBeanDefinitionException` | Class not in a scanned package, or missing `@Component`/`@Service` |
| `@Transactional` has no effect | Self-call, or method is not `public` |
| `LazyInitializationException` | Accessing a lazy field outside a transaction – use `JOIN FETCH` or a DTO query |
| Infinite JSON / `StackOverflowError` | Returning entities with two-way relationships – use DTOs |
| `Schema-validation: missing table` | Flyway migration missing or not applied |
| 401 on every request after adding Security | Default security is on – define your `SecurityFilterChain` |
| 403 on `POST` with a valid user | CSRF is still on |

---

## Appendix C – Glossary

| Term | Meaning |
|---|---|
| **AOP** | Aspect-Oriented Programming – adding behavior (like logging or transactions) around methods without changing them |
| **Bean** | An object created and managed by the Spring container |
| **BOM** | Bill of Materials – a Maven file that sets compatible versions for many libraries |
| **DI** | Dependency Injection – giving an object what it needs from outside instead of it creating them |
| **DTO** | Data Transfer Object – a simple object for moving data in and out of the API |
| **Entity** | A Java class mapped to a database table |
| **IoC** | Inversion of Control – the framework controls object creation, not your code |
| **JDBC** | Java Database Connectivity – Java's low-level API for talking to databases |
| **JPA** | Jakarta Persistence – the Java standard for ORM |
| **JPQL** | A query language like SQL, but for entities |
| **N+1 problem** | One query to load a list, then one more query per item |
| **ORM** | Object-Relational Mapping – mapping objects to database tables |
| **Persistence context** | The set of entities Hibernate is currently tracking |
| **Profile** | A named set of configuration (dev, test, prod) |
| **Proxy** | A wrapper object Spring puts around a bean to add behavior |
| **Starter** | A Spring Boot dependency that pulls in everything for one feature |
| **Transaction** | A group of database changes that all succeed or all fail together |
| **Virtual thread** | A lightweight thread managed by the JVM, good for many waiting tasks |

---

*End of curriculum. When all checkpoints and the Final Assessment are passed, the trainee is ready to start the capstone project from the trainer's repository.*
