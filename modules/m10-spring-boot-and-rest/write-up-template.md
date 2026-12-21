# M10 Write-Up: Spring Boot and REST APIs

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
**Deliverable:** LibraryHub v3.0 — a REST API (`libraryhub-api`) with validated DTOs and `ProblemDetail`
error responses, with a Bruno collection in `/bruno`.

*   **DoD-10.1.1 (every endpoint works in Bruno, including an error case each):** The Bruno collection
    export or a run summary showing every endpoint and its error case
    *   *Output/Evidence:*
*   **DoD-10.1.4 (business-rule values come from `application.yml`, not hard-coded):** The relevant
    `application.yml` section alongside the `@ConfigurationProperties` record it binds to
    *   *Output/Evidence:*
*   **DoD-10.2.2 (validation errors return 400 with field-level details):** The exact `ProblemDetail` JSON
    body returned by the Todo API checkpoint when an invalid request is sent
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next developer)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that
> order. Use the developer's own output and logs to show reasoning, not just a list of commands. Assume
> the reader is a peer who has not started this stage yet.

**Guide scope:** From the Spring container app (v2.0, no Boot) to a REST API (v3.0) with validated DTOs
and `ProblemDetail` error responses.

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **Which failure on `POST /api/loans` was mapped to 409 and which to 422, and why that split?**
*   **Is `libraryhub-api` a new folder in `libraryhub`, or a separate repository — and where do this
    module's and the next two modules' Git tags live as a result?**
*   **What decided which settings went into the `@ConfigurationProperties` record versus a plain
    `@Value`?**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the developer's own words, based on how it was actually
> used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** DTOs as records versus returning entities directly, pagination with `page`
and `size`, or choosing a log level for a rejected business rule.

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
