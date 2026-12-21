# M2 Write-Up: Object-Oriented Programming

> **Instructions for the developer:**
> Copy this file to `write-up.md` in this folder and fill it in as the work goes, not at the end. A
> write-up finished after the build already works tends to be thin, and it is both the checkpoint
> evidence and the draft teaching content for the next cohort. Write it so a developer starting this
> stage next cohort could follow the same path. Delete all blockquotes (like this one) before
> submitting. **Never paste credentials, tokens, or key material.**

## 1. Deliverable & Evidence
> Link the code and provide the exact output proving it works, based on the Definition of Done (DoD) IDs
> from the brief. Paste real output, trimmed to the relevant lines and redacted, or link a screenshot.

**Repository:** [Link here]
**Overview:** [One or two sentences, in the developer's own words, on what was built in this stage]
**Deliverable:** LibraryHub v0.2 — real objects with a swappable `FeePolicy`, in the `libraryhub`
repository.

*   **DoD-2.1.2 (business rules 2–4 enforced in `LibraryService`):** The output of a manual run that
    triggers each of the three enforced rules and shows the service rejecting it
    *   *Output/Evidence:*
*   **DoD-2.1.3 (fee policy swappable without changing `LibraryService`):** A diff or note showing the
    swap happening at the point the policy is chosen, with no edits inside `LibraryService`
    *   *Output/Evidence:*
*   **DoD-2.2.2 (no `instanceof` used to pick a vehicle's rate):** The `main` method's output for the
    checkpoint practical, alongside the relevant method signatures
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next developer)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that
> order. Use the developer's own output and logs to show reasoning, not just a list of commands. Assume
> the reader is a peer who has not started this stage yet.

**Guide scope:** From the v0.1 console menu to real objects (`Book`, `Member`, `Loan`), encapsulated
state, and a swappable fee policy.

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **Where will the active-loan count live once business rule 1 is enforced next module, and why place
    it there now rather than later?**
*   **Why an interface rather than an abstract class for `FeePolicy`, given it needs no shared state yet?**
*   **What was the deciding factor in the vehicle checkpoint between an abstract class and an interface
    for `Rentable`?**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the developer's own words, based on how it was actually
> used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** `equals()`/`hashCode()` consistency, encapsulation (why `availableCopies`
stays private), or enums with their own fields and methods.

## 4. AI Collaboration Log
> Be specific, and answer each prompt below in as many lines as it needs. Only if no AI was used at all,
> say so in one line and skip the rest.

*   **Tools & Scope:** Which AI tool(s) were used, and for roughly what portion of the work?
*   **Prompt Examples:** Give 2 to 3 concrete examples of what the developer asked for.
*   **Course Correction:** Describe at least one moment the tool's first suggestion was wrong,
    inefficient, or did not fit the design. What was wrong, how was it noticed, and what was done instead?
*   **Human Intervention:** What was accepted largely as-is, and what did the developer rewrite or
    redesign personally?

## 5. Retrospective & Self-Assessment
> Reflect on the friction faced, how the work grades against the DoD, and what would change.

*   **Friction Log (What tripped the developer up):** Where was the most time spent, and why? What did
    not behave as expected the first time? Keep the exact error texts, the cause, and how each was
    resolved, including dead ends and how the developer got unstuck.
*   **What I'd do differently:** If the developer started this stage over today, what is the single
    biggest change to the approach?
*   **DoD Self-Assessment:** Rate the work honestly against every DoD ID in the stage (Met, Partly Met,
    Not Met) and against the stage rubric.
*   **Blind Spots:** Name any part of the work the developer would struggle to explain cold right now,
    without re-reading it first.
