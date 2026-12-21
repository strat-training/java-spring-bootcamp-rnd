# Module 1: Java Basics and Setup Brief

**Week:** 1 of 6 · **Builds on:** none (course entry point) · **Feeds into:** Module 2

## Objective

By the end of this stage, the developer has a working Java 25 toolchain, can explain what the JDK, JRE,
JVM and bytecode each are, and can write a small Java program using variables, primitive types, operators,
control flow, arrays and static methods — reading input from the keyboard and printing formatted output.
That program is LibraryHub v0.1: a console menu backed by parallel arrays.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 1.1 | How Java runs | Source → `javac` → bytecode → JVM; JDK vs. JRE vs. JVM; installing Temurin JDK 25, `JAVA_HOME`, `java -version` | What changed with single-file source-code programs (`java Hello.java`) that makes `javac` optional for quick runs? |
| 1.2 | Types and variables | Primitive types (`int`, `long`, `double`, `boolean`, `char`) and `String`; type casting; `var` | When does `var` make a line harder to read instead of easier? |
| 1.3 | Operators and control flow | Arithmetic, comparison, logical and ternary operators; `if`/`else`; old- and arrow-style `switch`; `for`, enhanced `for`, `while`, `do-while`, `break`, `continue` | What is one case where the arrow-style `switch` will not compile, that the old style allows? |
| 1.4 | Arrays | One- and two-dimensional arrays | What exception does Java throw on an out-of-bounds array access, and at what point does it happen? |
| 1.5 | Static methods | Parameters, return values, method overloading | What makes an overloaded call ambiguous at compile time? |
| 1.6 | Input and output | `Scanner` for input; `printf` and `String.formatted()` for output | What does `Scanner` do when the next token doesn't match the type being read, and how should a program recover from that? |
| 1.7 | Git basics | `init`, `add`, `commit`, `push`, `.gitignore` | What belongs in `.gitignore` for a plain Java project with no build tool yet? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| JDK | Java 25 LTS (Eclipse Temurin). Java 21 LTS also works for everything in this module |
| IDE | IntelliJ IDEA (free edition) or VS Code with the Extension Pack for Java — pick one and stay with it for the rest of the program |
| Version control | Git and GitHub; one repository, `libraryhub`, used from this module through Module 9 |
| Cost | Free tools only; no Docker, no paid licenses |

## Labs

### Lab 1.1: LibraryHub v0.1 — Console Menu

| Step | What the developer does |
| --- | --- |
| 1 | Creates a GitHub repository named `libraryhub` |
| 2 | Builds a console menu with four options: add book, list books, search by title, exit |
| 3 | Stores up to 50 books using parallel arrays (title, author, copies) |
| 4 | Puts each menu action in its own static method |
| 5 | Shows a clear message for bad input (for example, a letter typed where a number is expected) instead of crashing |
| **Acceptance** | The program runs from both the command line and the IDE. All four menu options work. Bad input does not crash the program. The code is pushed to GitHub with at least 3 commits |

### Lab 1.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Without referring to notes, writes a program that reads numbers from the keyboard until the user enters `0`, then prints the count, sum, smallest and largest of the numbers entered |
| **Acceptance** | Results are correct on at least one self-designed test case. The case where the very first number entered is `0` is handled without crashing |

## Deliverable

- [ ] `libraryhub` GitHub repository containing LibraryHub v0.1
- [ ] Git tag `m01-done` pushed
- [ ] `LEARNING-LOG.md` entry for each day spent on this module (what was learned, what was hard, what is still unclear)
- [ ] `PROGRESS.md` row for Module 1 (start/finish dates, notes)

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| Arrays cap LibraryHub at 50 books for this stage — does the design make that limit obvious to whoever uses the menu, or does it fail silently past 50? | Module 3 replaces arrays with collections; today's choice shows up in how painful that refactor is |
| How deep should the daily `LEARNING-LOG.md` entries be? | Avoids over- or under-investing in the write-up before the pattern is set for later modules |
