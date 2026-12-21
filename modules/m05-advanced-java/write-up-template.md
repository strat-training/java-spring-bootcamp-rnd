# M5 Write-Up: Advanced Java — Files and Concurrency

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
**Deliverable:** LibraryHub v0.5 — CSV persistence across restarts and a safe, race-free borrowing path
under concurrent load, in the `libraryhub` repository.

*   **DoD-5.1.2 (stress test gives exactly 5 successful loans on every one of 10 runs):** The console
    output of all 10 runs after the fix, showing the loan count each time
    *   *Output/Evidence:*
*   **DoD-5.1.1 (data survives a restart):** Before/after output showing the same books, members and
    loans present after the app is stopped and started again
    *   *Output/Evidence:*
*   **DoD-5.2.1 (exactly 50 ticket purchases succeed every run):** The checkpoint practical's output
    across at least 3 runs, showing the success and failure counts each time
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next developer)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that
> order. Use the developer's own output and logs to show reasoning, not just a list of commands. Assume
> the reader is a peer who has not started this stage yet.

**Guide scope:** From the v0.4 in-memory app to CSV persistence across restarts and a borrowing path that
holds up under 100 concurrent virtual threads.

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **What did the unprotected stress test actually produce (how many loans, what did `availableCopies`
    look like afterward), what was the race, and why does the chosen fix close it without serializing
    unrelated borrows?**
*   **Where exactly does the fix sit in the borrow path, and what was ruled out before landing there?**
*   **What does "a missing file means start empty" turn out to mean for a CSV file that exists but is
    empty, versus one that is genuinely absent?**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the developer's own words, based on how it was actually
> used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** try-with-resources for file handling, the difference between virtual threads
and platform threads for this kind of workload, or what a thread-safe collection buys you that a regular
one does not.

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
