# Module 1: Java Basics and Setup — Tasks

**Objective:** Get a working Java 25 toolchain, explain the JDK/JRE/JVM/bytecode relationship, and build
LibraryHub v0.1 — a console menu backed by parallel arrays.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-1.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-1.1.2`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 1.1 How Java runs | R-1.1 | — | — |
| 1.2 Types and variables | R-1.2 | — | — |
| 1.3 Operators and control flow | R-1.3 | — | — |
| 1.4 Arrays | R-1.4 | — | — |
| 1.5 Static methods | R-1.5 | — | — |
| 1.6 Input and output | R-1.6 | — | — |
| 1.7 Git basics | R-1.7 | — | — |
| Lab 1.1 — LibraryHub v0.1 | — | B-1.1.1 – B-1.1.5 | V-1.1.1 – V-1.1.4 |
| Lab 1.2 — Checkpoint practical | — | B-1.2.1 | V-1.2.1 – V-1.2.2 |

## Research

- [ ] **R-1.1** — Research what changes between `java Hello.java` (single-file source-code execution) and
  the traditional compile-then-run flow that makes a separate `javac` step optional for a quick run.
  (Subject 1.1)
- [ ] **R-1.2** — Research when `var` makes a line harder to read instead of easier. (Subject 1.2)
- [ ] **R-1.3** — Research one case where the arrow-style `switch` will not compile, that the old style
  allows. (Subject 1.3)
- [ ] **R-1.4** — Research what exception Java throws on an out-of-bounds array access, and at what
  point in execution it happens. (Subject 1.4)
- [ ] **R-1.5** — Research what makes an overloaded method call ambiguous at compile time. (Subject 1.5)
- [ ] **R-1.6** — Research what `Scanner` does when the next token doesn't match the type being read, and
  how a program should recover from that. (Subject 1.6)
- [ ] **R-1.7** — Research what belongs in `.gitignore` for a plain Java project with no build tool yet.
  (Subject 1.7)

## Build

### Lab 1.1 — LibraryHub v0.1: Console Menu

- [ ] **B-1.1.1** — Create a GitHub repository named `libraryhub`. (Step 1)
- [ ] **B-1.1.2** — Build the console menu with its four options: add book, list books, search by title,
  exit. (Step 2)
- [ ] **B-1.1.3** — Store up to 50 books using parallel arrays (title, author, copies). (Step 3)
- [ ] **B-1.1.4** — Put each menu action in its own static method. (Step 4)
- [ ] **B-1.1.5** — Show a clear message for bad input instead of crashing. (Step 5)

### Lab 1.2 — Checkpoint practical

- [ ] **B-1.2.1** — Without referring to notes, write a program that reads numbers from the keyboard until
  the user enters `0`, then prints the count, sum, smallest and largest of the numbers entered. (Step 1)

## Verify

### Lab 1.1 — LibraryHub v0.1: Console Menu

- [ ] **V-1.1.1** — Verify the program runs from both the command line and the IDE. Checks `DoD-1.1.1`.
  Validates B-1.1.2.
- [ ] **V-1.1.2** — Verify all four menu options work correctly. Checks `DoD-1.1.2`. Validates B-1.1.2,
  B-1.1.4.
- [ ] **V-1.1.3** — Verify bad input does not crash the program. Checks `DoD-1.1.3`. Validates B-1.1.5,
  R-1.6.
- [ ] **V-1.1.4** — Verify the code is pushed to GitHub with at least 3 commits. Checks `DoD-1.1.4`.
  Validates B-1.1.1, R-1.7.

### Lab 1.2 — Checkpoint practical

- [ ] **V-1.2.1** — Verify the program gives correct results on a self-designed test case. Checks
  `DoD-1.2.1`. Validates B-1.2.1.
- [ ] **V-1.2.2** — Verify the case where the first number entered is `0` is handled without crashing.
  Checks `DoD-1.2.2`. Validates B-1.2.1.
