# M12 Write-Up: Security, Monitoring, and Capstone Readiness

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
**Deliverable:** LibraryHub v4.0 — secured, observable, and packaged for prod — in the `libraryhub`
repository. This is the final learning-lab deliverable of this curriculum; anything past this point
(assessment, capstone) is out of scope for this repository.

*   **DoD-12.1.1 (every access rule proven by a test):** The test run output covering all seven rows of
    the access-rule table (anonymous, `MEMBER`, and `LIBRARIAN` cases)
    *   *Output/Evidence:*
*   **DoD-12.1.3 (`/actuator/health` shows the custom indicator):** The actual `/actuator/health` response
    body, both in the healthy state and in a deliberately triggered `DOWN` state
    *   *Output/Evidence:*
*   **DoD-12.1.2 (no plain-text passwords anywhere in the repository):** A search (for example
    `git grep`) over the repository showing only hashes, never a literal password, plus the seed data used
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next developer)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that
> order. Use the developer's own output and logs to show reasoning, not just a list of commands. Assume
> the reader is a peer who has not started this stage yet.

**Guide scope:** From an unsecured v3.1 API to a role-secured, health-monitored, environment-configured
v4.0 ready for production packaging.

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **What is this developer's own policy on AI-assistant use for this module, given the curriculum never
    states one — and was it applied the same way in earlier modules?**
*   **How was "more than 50% of books have zero copies" interpreted for the custom health indicator — all
    books, or only books with at least one active loan — and why?**
*   **Where exactly does the reasoning for turning CSRF off live, and what would have to change about this
    API before that reasoning no longer holds?**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the developer's own words, based on how it was actually
> used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** the Spring Security filter chain, BCrypt password hashing, or which Actuator
endpoints are safe to expose publicly and which are not.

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
