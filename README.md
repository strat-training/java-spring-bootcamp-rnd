# Java & Spring Bootcamp — R&D

This repository turns the *Java & Spring Training Curriculum* into a **Build-to-Teach** learning lab for
senior developers: twelve module stages, each with a brief (no answers), a generated task checklist, and
a write-up template the developer fills in as they build — producing both their own evidence of
completion and the next cohort's teaching material.

This is a **learning lab only**. The curriculum's Final Assessment and the capstone project both come
after Module 12, and neither is part of this repository — the capstone is handed over separately, in its
own repository, once all twelve modules are done.

## What's in this repository

| Path | What it holds |
| --- | --- |
| `docs/PRD/Java-Spring-Training-Curriculum.md` | The original curriculum: objectives, topics, full lab steps, "Done when" lists, a quiz bank and answer key — written for a beginner working alone |
| `docs/arch-docs/Java & Spring Training Curriculum — Solution Design.md` | A solution-design read of that curriculum: stack-version rationale, the LibraryHub business rules, gaps and open design questions, a traceability view across modules |
| `docs/build-to-teach.md` | The Build-to-Teach playbook — the prompt sequence this repository's `modules/` content was generated from |
| `docs/templates/brief.md` | A worked example brief from a prior course, kept as the format precedent for brief authoring |
| `docs/templates/write-up-template.md` | The master write-up template. Every stage's `write-up-template.md` is this file with only its fill-ins replaced — the rest is identical in every stage |
| `modules/` | The twelve module stages — see `modules/README.md` for the cycle a developer follows inside them |

## The 12 stages

| Stage | Theme | Week | LibraryHub reaches |
| --- | --- | --- | --- |
| M01 | Java Basics and Setup | 1 | v0.1 — console menu |
| M02 | Object-Oriented Programming | 1 | v0.2 — real objects, swappable `FeePolicy` |
| M03 | Core APIs (strings, exceptions, collections, generics) | 2 | v0.3 — collections, custom exceptions, generic `InMemoryRepository` |
| M04 | Modern Java (lambdas, streams, records) | 2 | v0.4 — stream-only reports, sealed `LoanResult` |
| M05 | Advanced Java (files and concurrency) | 3 | v0.5 — CSV persistence, a 100-thread borrow stress test |
| M06 | Maven and Unit Testing | 3 | v1.0 — Maven project, 15+ tests, a runnable JAR |
| M07 | JDBC | 4 | v1.1 — H2 database via JDBC repositories |
| M08 | Hibernate ORM | 4 | v1.2 — Hibernate repositories, N+1 fixed |
| M09 | Spring Core (Java-based configuration) | 5 | v2.0 — Spring container, no Boot yet |
| M10 | Spring Boot and REST APIs | 5 | v3.0 — a REST API, ten endpoints |
| M11 | Spring Data JPA, Transactions, and Testing | 6 | v3.1 — Spring Data JPA, Flyway, 30+ tests |
| M12 | Security, Monitoring, and Capstone Readiness | 6 | v4.0 — secured, observable, packaged |

Every stage builds the same practice project, LibraryHub, forward one increment. See
`modules/README.md` for the per-stage cycle (brief → build and write up → review → revise →
content library) and the shared review rubric.

## How to use this repository

Go through `modules/README.md`, then a stage's `brief.md` and `tasks.md`, in stage order. Build that
stage's lab yourself, using `tasks.md` as a checklist while you work. Validating a module is doing it:
you check your own build against the brief's Acceptance criteria and the tasks' Verify section by
actually running whatever each clause says to check — the stress test, the build, the SQL log, whatever
it is. That's the validation; nothing else needs to happen for a module to be done.

This content was authored following `docs/build-to-teach.md`, the Build-to-Teach playbook — see that file
for how a stage's `brief.md`, `write-up-template.md`, and `tasks.md` come to exist, and for how to add,
regenerate, or raise the bar on a stage.

## Ground rules

- No finished solutions anywhere in `brief.md`, `tasks.md`, or `write-up-template.md` — only class,
  interface, and endpoint names the curriculum itself already names.
- No quiz questions and no answer key. Each module's own checkpoint practical (with its Acceptance
  criteria) is the real gate, self-checked by the developer.
- Self-paced throughout: no step assumes a trainer, mentor, or instructor is available live. Where the
  curriculum names one, the brief turns it into a self-check instead.
- Where the curriculum deliberately leaves a design choice open, the brief, the tasks, and the write-up
  all leave it open too — restated, never resolved on the developer's behalf.
- No brief hands out a reading list. One documentation heuristic is stated once, in `modules/README.md`
  ("Getting unstuck"): a tutorial that imports `javax.persistence`/`javax.servlet`, uses
  `WebSecurityConfigurerAdapter`, or otherwise reads like Spring Boot 2 is out of date for this stack —
  that's an ecosystem trap worth naming once, not a research shortcut.
