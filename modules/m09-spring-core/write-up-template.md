# M9 Write-Up: Spring Core with Java-Based Configuration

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
**Deliverable:** LibraryHub v2.0 — wired into a Spring IoC container with Java-based configuration, no
Spring Boot yet, in the `libraryhub` repository.

*   **DoD-9.1.3 (`@Transactional` rollback proven by a test):** The test and its output showing the
    borrow operation rolling back cleanly on a forced failure
    *   *Output/Evidence:*
*   **DoD-9.1.4 (`staff` profile charges no fees):** The run output (or log) with `staff` active, showing
    a late return that charges nothing
    *   *Output/Evidence:*
*   **DoD-9.2.2 (profile switch actually changes the wired implementation):** The notification app's
    output under each profile, showing a different `Notifier` implementation responding each time
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next developer)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that
> order. Use the developer's own output and logs to show reasoning, not just a list of commands. Assume
> the reader is a peer who has not started this stage yet.

**Guide scope:** From the Module 8 Hibernate repositories to a Spring-managed container — `AppConfig`,
`DataConfig`, constructor-injected beans, a declarative transaction, a profile-switched fee policy, and a
timing aspect.

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **Why does calling an `@Transactional` (or `@Aspect`-advised) method from another method in the same
    class skip the proxy entirely, and what did that mean for how `LibraryService` is structured?**
*   **The original curriculum lists `spring-orm` as a dependency, but no lab step uses it, so this stage's
    Stack Constraints leave it out — was that the right call, or did a step end up giving it a real job?**
*   **Did `@EnableAspectJAutoProxy` need to be added explicitly for the timing aspect to actually run, or
    was proxying already enabled by something else?**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the developer's own words, based on how it was actually
> used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** constructor injection vs. field injection, resolving multiple candidate
beans with `@Primary`/`@Qualifier`, or singleton vs. prototype bean scope.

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
