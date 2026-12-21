# Build-to-Teach Prompt Playbook

A reusable, copy-paste prompt sequence for turning any course's solution-design doc into a Build-to-Teach
`modules/` structure. Replace every `< … >` placeholder before sending. Each prompt is in its own block —
copy the whole block, fill in the placeholders, send as-is.

## Delivery assumption — always applies

This is a **self-paced bootcamp with no instructor files**. Whatever the source doc says about live
sessions, trainers or instructors, build every stage on these rules, and never ask the user to confirm them:

- The trainee works alone from `brief.md`, `tasks.md` and `write-up-template.md`. Nothing else is handed
  over: no starter code, reference solutions, sample output, screenshots, per-trainee files or
  instructor checklists.
- No stage waits on a person. Do not write "the instructor confirms", "once the trainer approves" or any
  other live gate unless the user names that gate. Put every checkable condition in the stack constraints
  or the lab step, make it a self-check the trainee applies before acting, and make the evidence of it
  part of a DoD clause, which is reviewed afterwards.
- A missing prerequisite never falls back to "the trainer supplies output". The trainee explains the
  intended flow from public documentation instead, and that explanation is the evidence.
- Instructor material in the source doc (reference configurations, answer keys, preparation checklists,
  instructor-provided fallbacks) stays out of `brief.md`, `tasks.md` and the write-up template. If a stage
  cannot work without it, list that as a gap in the source check and ask the user. Do not invent a
  substitute.
- Setup that the sandbox administrator does once for the whole cohort (accounts, roles, shared projects)
  may be named as a prerequisite. It is not an instructor file.

## What this produces

```
modules/
  README.md                          — the cycle, explained to trainees
  m01-<stage-name>/
    brief.md                         — trainer-authored curriculum handoff (no lessons, no answers)
    write-up-template.md             — blank; the trainee writes this AS they build
    tasks.md                         — generated checklist bridging the two (/trainee-task-planner)
  m02-<stage-name>/
    ...
  capstone/
    ...
```

Plus one reusable piece of repo infrastructure: `.claude/commands/trainee-task-planner.md`.

---

## Before Prompt 1 — Source check (mandatory)

Before writing any brief, read the source doc and check it against this list. For every item that is
missing, thin, or corrupt (garbled text, truncated sentences, out-of-order steps), **stop and ask the
user** — list all gaps in one message and wait for the answers. Never fill a gap with invented content.

| Needed for the brief | Look for in the source | If missing |
| --- | --- | --- |
| Stage breakdown | Modules, sessions, or weeks | Ask the user for the stage list |
| Objective | A per-stage outcome statement | Ask |
| Scope and key concepts | Subjects, topics, concept/term tables | Ask |
| Time budget | Hours per subject | Ask whether a time budget is wanted and what it is |
| Stack constraints | Runtime, tools, versions, data rules | Ask |
| Labs | Hands-on exercises, labs, or exercises with acceptance criteria | **Labs are a decision for the user, never the agent.** If the source has them, that is a definite sign the stage needs labs: tell the user and ask them to confirm how they are shaped. If it has none, ask whether labs are wanted. Do not decide to include or exclude them yourself |
| Deliverable | The named artifact(s) and what they must contain | Ask |
| Open questions | Choices the source leaves to the trainee or trainer | Ask which ones to leave open |
| Instructor dependence | Reference solutions, sample output, instructor-provided files, live confirmations | Do not carry them over (see Delivery assumption). If the stage fails without them, ask |

## Brief format rules

- Voice: third person ("the trainee"), never "you".
- Self-paced: no step, constraint, fallback or acceptance clause depends on an instructor, a trainer, or a
  file the trainer provides (see Delivery assumption). A check the trainee applies themselves is written as
  a condition ("only if the plan shows ...") and its evidence is part of a DoD clause.
- Tables, not bullet lists, for scope (with time and key concepts), stack constraints, labs, and open
  questions. Labs get one table per lab, with Step and What the trainee does columns and a final
  **Acceptance** row.
- The Deliverable is a short checkbox list of what the deliverable must contain (artifacts and sections),
  not a paragraph.
- No repetition: each fact appears once. Acceptance criteria live in the labs and are not restated in a
  separate definition-of-done or in the Deliverable. The Deliverable lists artifacts only. A stage with
  no labs uses a definition-of-done table instead.
- Lab steps and acceptance rows come from the source doc, rewritten in third person. No code, no
  solutions, and nothing invented.
- DoD ID convention (the same in every stage and course): a stage with labs uses `DoD-<lab>.<n>`, the
  n-th clause of that lab's Acceptance row, derived from the brief and never typed into it. A stage
  without labs uses a flat `DoD-01`, `DoD-02`, ... list in its definition-of-done table. The verify task
  `V-<lab>.<n>` checks `DoD-<lab>.<n>`, and the write-up's evidence and self-assessment cite the same IDs.
- write-up-template.md is copied from the master at `docs/templates/write-up-template.md`. Only the
  fill-ins change; all other text is identical in every stage.

---

## Prompt 1 — Generate the brief + write-up-template structure

Run once per new course, after the source check above has no open gaps.

**Placeholders:** `<FRAMEWORK_DOC_PATH>`, `<SOURCE_DOC_PATH>`

```
Read <FRAMEWORK_DOC_PATH> and <SOURCE_DOC_PATH>. Run the source check first and ask me about every gap
before writing. Then create training modules under modules/ following the Build-to-Teach framework and
the brief format rules: one folder per stage (from the course's own module/session breakdown), each
containing:
- brief.md — the trainer's curriculum handoff: objective, scope table, stack constraints table, labs
  (one table per lab, with an Acceptance row, when the labs decision above says so), the deliverable as a
  checkbox list, and open questions. No code and no solutions — the trainee designs and builds this
  themselves.
- write-up-template.md — copied from the master at docs/templates/write-up-template.md with only its
  fill-ins replaced (deliverable, guide scope, design questions, concept topics, DoD evidence requests).
  The trainee fills it in as they build, not after.

Treat the course as self-paced with no instructor files, as the Delivery assumption section says: no
live gates, no trainer-provided files, no "the trainer supplies output" fallbacks.

Also add modules/README.md explaining the cycle: trainer hands over the brief -> trainee builds and
writes up the stage together -> both get reviewed together -> trainee revises -> the finished pair goes
into the content library for the next cohort.
```

---

## Prompt 2 — Create `/trainee-task-planner`

Run once per repo. **Skip this and just copy `.claude/commands/trainee-task-planner.md` into the new
repo instead** if it already exists somewhere you have access to — the command has nothing
course-specific in it.

```
Create a command, /trainee-task-planner, that reads a training stage's brief.md and produces an ordered
checklist (tasks.md) for a solo trainee that tracks only the research, the lab build steps, and the
definition-of-done verification: one research task per subject, one build task per lab step, one verify
task per Acceptance clause. No setup, diagram, deliverable, confirm-with-trainer, or write-up tasks. The course is self-paced with no instructor files, so no task
waits for an instructor or relies on a trainer-provided file.
Follow an
EVALUATE -> PLAN -> APPLY -> VALIDATE cycle, stopping for approval after EVALUATE and PLAN. The
non-negotiable rule: tasks must never leak answers — no code, no named library/API/algorithm, no design
choice that resolves a question the brief deliberately leaves open for the trainee to reason through.
VALIDATE must re-check every research question, lab step, and Acceptance clause against the generated
checklist, confirm no extra task types crept in, plus a dedicated re-read for leaked answers.
```

---

## Prompt 3 — Generate `tasks.md` for one stage

Run first, before the bulk prompt, to confirm the shape.

**Placeholder:** `<STAGE_FOLDER>` (e.g. `modules/m03-modules-and-npm`)

```
/trainee-task-planner <STAGE_FOLDER>
```

Advance through the gates it stops at with `/plan`, `/apply`, `/validate` (or "continue") at each one.

---

## Prompt 4 — Generate `tasks.md` for every remaining stage

```
run /trainee-task-planner for all remaining stages
```

Execute as one forked subagent per remaining stage, in parallel. Give each fork this prompt:

**Placeholders:** `<STAGE_FOLDER>`, `<PRECEDENT_TASKS_FILE>` (an already-generated `tasks.md` to match
the shape of), `<STAGE_SPECIFIC_SENSITIVITY>` (optional — name any open design question in this stage's
brief that must not be answered, e.g. "this stage's brief leaves a concurrency/ID-generation question
open — do not name a specific technique in any task")

```
Run `/trainee-task-planner <STAGE_FOLDER>` end to end — EVALUATE, PLAN, APPLY, VALIDATE, all four steps,
no pausing for approval (the request to run this for all remaining stages is itself the approval). Use
<PRECEDENT_TASKS_FILE> as the shape precedent: same section headings, same task
granularity. Tasks are ticket-ready with IDs and a traceability table: one research task per subject
(R-), one build task per lab step (B-<lab>.<step>), and one verify task per clause of each lab's
Acceptance row (V-<lab>.<clause>) naming the DoD ID it checks and the R- and B- tasks it validates. Do
not write setup, diagram, deliverable, confirm-with-trainer, or write-up tasks. Cite the lab step
instead of restating it. Tasks must never leak answers — no code, no named library/API/algorithm that
resolves a design question the brief leaves open for the trainee. The course is self-paced with no
instructor files: no task waits for an instructor or relies on a trainer-provided file.
<STAGE_SPECIFIC_SENSITIVITY>

Write <STAGE_FOLDER>/tasks.md, then run the full VALIDATE coverage check against this stage's own
brief.md. Fix any gaps found, then re-check until clean.

Report back under 200 words: task count and section breakdown, any coverage gaps found and fixed, and
confirmation the no-leaked-answers check passed.
```

---

## Prompt 5 — Spot-check the riskiest stages

No prompt needed — read the generated files yourself. For any stage whose brief leaves a genuinely open
design question (a concurrency model, an ID scheme, a topic/feature choice), re-read its `tasks.md`
directly rather than trusting a subagent's self-report. For everything else, a count check is enough:

```
grep -c '^\- \[ \]' modules/*/tasks.md
```

---

## Prompt 6 — Raise the bar for a stage later

A three-step sequence, not a single prompt — `tasks.md` gets regenerated from an updated brief, not
hand-patched.

**Placeholders:** `<STAGE_FOLDER>`, `<HARDER_REQUIREMENT>` (describe what's raising the bar, e.g. "a
more challenging task, since the developer will use ai-assisted development")

**6a — trigger the update:**

```
update <STAGE_FOLDER> to <HARDER_REQUIREMENT>
```

This should result in `brief.md` being edited first (the curriculum document — raised scope, any new
policy, an updated rubric), then `write-up-template.md` edited to match (a reflection section for
whatever the new policy requires evidence of).

**6b — regenerate the task list against the updated brief:**

```
/trainee-task-planner re-plan <STAGE_FOLDER>
```

Go through its EVALUATE/PLAN/APPLY/VALIDATE gates as a full rewrite of `tasks.md`.

---

## Prompt 7 — Generate the repository's root README

Run once per course, after every stage's `brief.md` / `write-up-template.md` / `tasks.md` exists under
`modules/`. This README is the one place that states — explicitly, not implicitly — that this repository
has two different audiences who are not supposed to do the same things.

**Placeholders:** `<COURSE_NAME>`, `<PRACTICE_PROJECT_NAME>`, `<SOURCE_DOC_PATH>`,
`<SOLUTION_DESIGN_DOC_PATH>` (omit if the course has none), `<FRAMEWORK_DOC_PATH>` (this playbook's own
path in the repo), `<PLANNER_COMMAND_NAME>` (e.g. `/trainee-task-planner`), `<CURRICULUM_AUTHOR_ROLE>`
(whoever authors and maintains the content — "the ECL/Managers," "the trainers," "the content team," in
this org's own words), `<OUT_OF_SCOPE_NOTE>` (optional — anything explicitly excluded from this repo,
like a capstone or final assessment handed over elsewhere)

```
Write the root README.md for this repository. It has two distinct audiences and the README must say so
explicitly, because conflating them is the most common mistake:

- A developer going through a module reads modules/README.md, then that stage's brief.md and tasks.md.
  They build the stage's lab themselves and validate their own work against the brief's Acceptance
  criteria and the tasks' Verify section, by actually running whatever each clause says to check —
  nobody hands them a passing grade. A developer never runs <PLANNER_COMMAND_NAME> and never follows the
  "Creating learning material" / "Validating learning material" sections below — tasks.md is already in
  their module folder, generated ahead of time.
- <CURRICULUM_AUTHOR_ROLE> are the only ones who touch <FRAMEWORK_DOC_PATH>, write or edit a brief.md, or
  run <PLANNER_COMMAND_NAME>. State this as plainly as the point above, in the same section.

Structure the README as:
1. A short intro: this repo turns <SOURCE_DOC_PATH> into a Build-to-Teach learning lab for
   <PRACTICE_PROJECT_NAME>, organized as stages under modules/, each with a brief (no answers), a
   generated task checklist, and a write-up template the developer fills in as they build. <OUT_OF_SCOPE_NOTE>
2. "What's in this repository" — a table of every path that matters: <SOURCE_DOC_PATH>,
   <SOLUTION_DESIGN_DOC_PATH> if one exists, <FRAMEWORK_DOC_PATH>, the template brief/write-up-template
   precedents, the planner command file, and modules/ itself.
3. A table of every stage: stage ID, theme/title, week (if the course has one), and what
   <PRACTICE_PROJECT_NAME> reaches by the end of that stage (a version tag, a feature list — whatever the
   course's own increments are called).
4. "How to use this repository" — the two-audience split above, verbatim in spirit.
5. "Creating learning material (the Build-to-Teach playbook)" — headed with an explicit "this section is
   for <CURRICULUM_AUTHOR_ROLE>, not a developer working through a module" line, then the playbook steps
   from <FRAMEWORK_DOC_PATH> (the mandatory source check, Prompt 1, Prompt 2, Prompt 3, Prompt 4, Prompt
   6) rewritten as what actually happened in this repository — name the real stage count, the real file
   paths, and whether one stage was generated first as the shape precedent before the rest ran in
   parallel. State a process or a number only after confirming it against this repository's own history —
   never describe a generation process this repository didn't actually use.
6. "Validating learning material" — also headed as <CURRICULUM_AUTHOR_ROLE>'s territory, explicitly
   distinguished from a developer's own per-stage self-validation described in section 4. List: the
   VALIDATE step built into <PLANNER_COMMAND_NAME>, the grep spot-check from this playbook's Prompt 5, and
   a reminder to re-read any stage with a genuinely open design question by hand rather than trusting a
   summary.
7. "Ground rules" — a short bullet list: no finished solutions anywhere beyond what the source curriculum
   itself already names, no answer key or quiz bank reproduced, self-paced (no step assumes a live
   instructor — see the Delivery assumption section above), open design questions stay open across
   brief/tasks/write-up rather than being resolved for the developer, and any documentation heuristic
   lives once in modules/README.md, never as a per-brief reading list.

Verify every factual claim against the actual repository before writing it — the stage count, the file
paths, which stage was generated first versus in parallel, whatever this repo's own tooling setup looks
like. Never state a process, a path, or a number you haven't confirmed on disk.
```

---

## Minimum reusable assets for a brand-new course or repo

1. The Build-to-Teach framework doc itself, unchanged.
2. `.claude/commands/trainee-task-planner.md` — copy as-is.
3. This playbook, for the prompts.

Everything else (`modules/` itself, each stage's `brief.md` / `write-up-template.md` / `tasks.md`) is
generated fresh per course from that course's own solution-design/architecture doc via Prompts 1–4.
