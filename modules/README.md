# Java & Spring Bootcamp — Build-to-Teach Modules

This folder turns the *Java & Spring Training Curriculum* (`docs/PRD/Java-Spring-Training-Curriculum.md`,
summarized in `docs/arch-docs/Java & Spring Training Curriculum — Solution Design.md`) into a
**Build-to-Teach** cycle for senior developers.

The original curriculum already contains finished lessons, step-by-step labs, a quiz bank, and an
answer key — it was written for a beginner working alone. That finished material is deliberately **not**
reproduced here. Each module folder instead gives a senior developer the same scope, stack constraints,
lab targets and acceptance criteria the curriculum defines, with the steps and answers stripped out. The
developer designs and builds the module the same way the original author did — and in doing so, produces
the write-up that becomes next cohort's teaching material.

## The cycle

1. **Brief handed over.** `brief.md` in a module folder states the objective, the scope, the stack
   constraints, the lab targets and their acceptance criteria, the deliverable, and any design questions
   the curriculum leaves open. No lesson content, no code, no solutions.
2. **Build and write up together.** The developer builds the module's increment of LibraryHub and fills
   in `write-up-template.md` *as they go*, not after — it is both their Definition-of-Done evidence and
   the draft lesson for whoever teaches this module next.
3. **Review together.** The build and the write-up are reviewed against the brief's acceptance criteria
   and the rubric below.
4. **Revise.** The developer addresses review feedback.
5. **Into the content library.** The finished brief + write-up pair becomes part of the reusable
   curriculum content for the next person who takes this module.

No step in this cycle waits on a live session with anyone. The program is self-paced: everything a
developer needs to finish a module is in that module's `brief.md`, `tasks.md`, and their own research —
never a trainer-supplied file, reference solution, or sample output.

## Structure

```
modules/
  README.md
  m01-java-basics-and-setup/
    brief.md
    write-up-template.md
    tasks.md
  m02-object-oriented-programming/
    ...
  ...
  m12-security-monitoring-and-readiness/
    ...
```

Twelve modules, in the same order and six-week cadence as the source curriculum. This repository is a
learning lab only, scoped to those twelve modules. The curriculum's Final Assessment and the capstone
project both come after Module 12 — both stay out of scope here; the capstone is handed over separately,
in its own repository.

`tasks.md` (the ticket-ready checklist bridging `brief.md` and `write-up-template.md`) is generated ahead
of time by the ECL/Managers who maintain this curriculum, using `/trainee-task-planner`. It's already in
each module folder — a developer works through it, they don't generate it.

## One project, twelve stages

Every module adds to the same practice project, **LibraryHub** — a small library system (`Book`,
`Member`, `Loan`) enforcing five business rules (a 3-loan cap, a 14-day due date, copies-available checks,
a suspended-member block, and a ₱10/day late fee). Only the outer layer changes each stage; the service
and repository interfaces stay in place, which is what lets later modules swap one data-access technology
for another without rewriting the business logic. The five business rules are proven once in Module 2–3
and then re-proven as each new layer goes underneath them.

## Review rubric

The same rubric, adapted from the curriculum's own scoring criteria, applies to every module's review —
weighted most heavily toward the module's own focus, lightly elsewhere:

| Area | What a strong result looks like |
| --- | --- |
| Correctness | The business rules affected by this module's lab all work, including the edge cases named in the lab's acceptance criteria |
| Code design | Clean layers, DTOs where applicable, constructor injection, small methods, no leaked implementation details across the service boundary |
| Data layer (from Module 7 on) | Correct mappings and migrations, no unexplained N+1 queries, transaction boundaries where the brief calls for them |
| Testing (from Module 6 on) | Tests match the module's test-type requirements and all pass |
| Security (Module 12) | Roles enforced and tested, passwords hashed, no secrets committed |
| API quality (Module 10 on) | Correct verbs, status codes, validation, and `ProblemDetail` error responses |
| Docs and Git | Clear commit history, a daily `LEARNING-LOG.md` entry, an up-to-date `PROGRESS.md` row, and the module's Git tag pushed |

Pass mark for a module: every Definition-of-Done item in its `brief.md` is met.

## Getting unstuck

No brief hands out a reading list — finding the right documentation is part of the work. One heuristic
is worth stating once, since it's an ecosystem trap rather than a research-skill gap: a tutorial, Stack
Overflow answer, or snippet that imports `javax.persistence`/`javax.servlet`, uses
`WebSecurityConfigurerAdapter`, or otherwise reads like Spring Boot 2 is out of date for this stack (Boot
3, Jakarta EE). Treat that as a signal to keep searching, not a sign the build is broken.

## What stays out of every brief and write-up

- Finished code or configuration beyond the names of classes/interfaces the lab requires
- The curriculum's own quiz questions or its answer key
- Any step that assumes a trainer, mentor, or instructor is available to unblock the developer live —
  if the curriculum names one, the brief turns it into a self-check instead
