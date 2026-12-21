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
| `.claude/commands/trainee-task-planner.md` | The `/trainee-task-planner` command: turns one stage's `brief.md` into its `tasks.md` |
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

This repository has two distinct audiences, and they do different things:

- **A developer going through a module** reads `modules/README.md`, then that stage's `brief.md` and
  `tasks.md`. They build the stage's lab themselves, use `tasks.md` as a checklist while they work, and
  validate their own build against the brief's Acceptance criteria and the tasks' Verify section — by
  running the stress test, running the build, reading the SQL log, whatever the clause actually says to
  check. Nobody hands them a passing grade; they confirm it themselves as they go. **A developer never
  runs `/trainee-task-planner` or anything below this point** — `tasks.md` is already sitting in their
  module folder, generated ahead of time.
- **The ECL/Managers who build and maintain the curriculum content** are the only ones who touch
  `docs/build-to-teach.md`, write or edit a `brief.md`, or run `/trainee-task-planner`. Everything in the
  rest of this README (the next two sections) is written for them.

## Creating learning material (the Build-to-Teach playbook)

This section is for the ECL/Managers authoring or updating the curriculum — not for a developer working
through a module (that's `modules/README.md`). All of `modules/` was generated this way, from
`docs/build-to-teach.md`. To add a stage, regenerate one, or raise the bar on an existing one, follow the
same playbook rather than hand-editing `tasks.md`:

1. **Source check (mandatory, before writing anything).** Read the source curriculum and the
   solution-design doc and check them against the playbook's table — stage breakdown, objective, scope
   and key concepts, time budget, stack constraints, labs, deliverable, open questions, instructor
   dependence. Anything missing, thin, or ambiguous gets raised, never invented. This repository's own
   source docs already carry everything needed for all twelve stages, including the open design points
   (e.g. the Module 5 concurrency fix, the Module 10 repository-layout and error-code questions) — those
   stay open in the brief rather than being resolved.
2. **Generate `brief.md` + `write-up-template.md` for a stage (playbook Prompt 1).** One folder per
   stage, each with: an objective, a scope table (subjects, key concepts, a research question per
   subject — no invented per-topic time split beyond what the source gives), a stack-constraints table,
   one lab table per lab (steps + an Acceptance row, drawn from the curriculum's own "Hands-on lab" and
   "Done when" sections, rewritten in third person), a deliverable checklist (artifacts only — no
   restated acceptance criteria), and a "Still open / ask yourself" table for anything the curriculum
   deliberately leaves for the developer to decide. No code, no solutions, no quiz questions, no answer
   key. `write-up-template.md` is `docs/templates/write-up-template.md` with only its fill-ins replaced.
3. **`/trainee-task-planner` is already in this repo (playbook Prompt 2).** Nothing to set up — it's
   reusable across any Build-to-Teach course.
4. **Generate `tasks.md` for a stage (playbook Prompt 3).** Run `/trainee-task-planner
   modules/<stage-folder>`. It reads the brief and produces a ticket-ready checklist — one research task
   per scope subject, one build task per lab step, one verify task per Acceptance clause — through an
   EVALUATE → PLAN → APPLY → VALIDATE cycle, stopping for approval after EVALUATE and PLAN.
5. **Generate `tasks.md` for every remaining stage (playbook Prompt 4).** Run the full cycle per stage
   with no pausing, using an already-generated `tasks.md` as the shape precedent so every stage matches
   (same ID scheme: `R-<subject>`, `B-<lab>.<step>`, `V-<lab>.<clause>`; same section layout). This
   repository generated Module 1's `tasks.md` first to set that precedent, then ran the remaining eleven
   stages in parallel, each reading the precedent file plus its own `brief.md`.
6. **Raise the bar on a stage later (playbook Prompt 6).** Edit `brief.md` first (the curriculum
   document), then `write-up-template.md` to match, then re-run `/trainee-task-planner re-plan
   modules/<stage-folder>` as a full rewrite of `tasks.md` — never hand-patch `tasks.md` against a brief
   that no longer matches it.

## Validating learning material

This is also ECL/Manager territory — checking that the *curriculum content itself* is complete and
leak-free before it ever reaches a developer. It is a different thing from a developer validating their
own build against a brief's Acceptance criteria, which happens per stage as described above.

- **Per-stage VALIDATE (built into `/trainee-task-planner`).** Every `tasks.md` is checked against its
  own `brief.md` before the command finishes: every research question, lab step, and Acceptance clause
  maps to a task; every traceability-table ID resolves; no setup/diagram/deliverable/write-up tasks
  crept in; and a dedicated re-read confirms no task leaks an answer — no code, no named API/library
  that resolves a question the brief left open for the developer.
- **Spot-check count (playbook Prompt 5).** `grep -c '^\- \[ \]' modules/*/tasks.md` gives a quick task
  count per stage as a sanity check.
- **Re-read the riskiest stages by hand.** For any stage whose brief leaves a genuinely open design
  question (a concurrency model, an ID scheme, an error-code mapping), read its `tasks.md` directly
  rather than trusting a summary — confirm the open question is restated, not resolved.
- **Cross-reference check.** `grep -rn "final-assessment\|capstone" modules/` should only ever turn up
  explanatory mentions that something is out of scope — never a folder, a link, or a task that assumes
  either exists inside this repository.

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
