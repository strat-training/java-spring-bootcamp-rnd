# M11 Write-Up: Spring Data JPA, Transactions, and Testing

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
**Deliverable:** LibraryHub v3.1 — Spring Data JPA repositories, a Flyway-managed schema, and a 30+ test
suite spanning unit, slice, and integration tests.

*   **DoD-11.1.6 (no N+1 pattern in any endpoint):** The SQL log before and after applying `@EntityGraph`
    to the "loans for a member" query, showing the query count drop
    *   *Output/Evidence:*
*   **DoD-11.1.8 (30+ tests across all three test types, 80%+ service coverage):** The build output
    showing total test count by type and the coverage report's service-package percentage
    *   *Output/Evidence:*
*   **DoD-11.2.3 (reservation feature covered by a `@WebMvcTest` and a `@DataJpaTest`):** The two tests'
    names and their pass output
    *   *Output/Evidence:*

## 2. How to build it (teach it to the next developer)
> Write a guide covering the scope below, in the order the work was tackled and with the reason for that
> order. Use the developer's own output and logs to show reasoning, not just a list of commands. Assume
> the reader is a peer who has not started this stage yet.

**Guide scope:** From Module 10's `JdbcTemplate` repositories to Spring Data JPA, a Flyway-only schema,
and a full test pyramid.

## 3. Decisions & Core Concepts
> This section covers the *why* behind the build and the theory applied.

**Key Decisions**
> Design choices and trade-offs, including any alternative that was considered and rejected.

*   **`@Version` optimistic locking or a pessimistic lock for the last-copy race — which was chosen for
    the reservation feature, and why does it fit this service's read/write pattern better than the
    alternative?**
*   **What single scenario did the one end-to-end `@SpringBootTest` cover, and what made it the scenario
    worth testing at that level rather than at the unit or slice level?**
*   **Where did the derived query stop being readable enough, if anywhere, forcing a move to `@Query`?**

**Concepts Applied**
> Pick 2 to 3 of the ideas below. Explain each in the developer's own words, based on how it was actually
> used in this stage, as if teaching someone who has never seen it.

**Ideas this stage covers:** record projections, Open Session in View and why it was turned off, or
`@Transactional` propagation and rollback rules.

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
