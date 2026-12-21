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

## Minimum reusable assets for a brand-new course or repo

1. The Build-to-Teach framework doc itself, unchanged.
2. `.claude/commands/trainee-task-planner.md` — copy as-is.
3. This playbook, for the prompts.

Everything else (`modules/` itself, each stage's `brief.md` / `write-up-template.md` / `tasks.md`) is
generated fresh per course from that course's own solution-design/architecture doc via Prompts 1–4.
