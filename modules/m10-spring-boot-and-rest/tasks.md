# Module 10: Spring Boot and REST APIs — Tasks

**Objective:** Build a Spring Boot REST API with correct HTTP methods, status codes, DTOs and
`ProblemDetail` error handling — LibraryHub moves into a new project, `libraryhub-api`, exposed as v3.0.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-10.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-10.1.2`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 10.1 Spring Boot fundamentals | R-10.1 | — | — |
| 10.2 External configuration | R-10.2 | — | — |
| 10.3 Spring MVC basics | R-10.3 | — | — |
| 10.4 Request and response handling | R-10.4 | — | — |
| 10.5 REST design and DTOs | R-10.5 | — | — |
| 10.6 Validation and error handling | R-10.6 | — | — |
| 10.7 JSON, pagination, outbound calls | R-10.7 | — | — |
| 10.8 Operability | R-10.8 | — | — |
| Lab 10.1 — LibraryHub v3.0 | — | B-10.1.1 – B-10.1.7 | V-10.1.1 – V-10.1.4 |
| Lab 10.2 — Checkpoint practical | — | B-10.2.1 – B-10.2.2 | V-10.2.1 – V-10.2.2 |

## Research

- [ ] **R-10.1** — Research what `@SpringBootApplication` expands into, and which piece would break first
  if removed by hand. (Subject 10.1)
- [ ] **R-10.2** — Research why `@ConfigurationProperties` on a record needs constructor-binding setup
  that a `@Value` field does not. (Subject 10.2)
- [ ] **R-10.3** — Research the actual path a request takes from `DispatcherServlet` to a controller
  method. (Subject 10.3)
- [ ] **R-10.4** — Research when a value belongs in the path versus a query parameter, for a resource
  like a book search. (Subject 10.4)
- [ ] **R-10.5** — Research what specifically goes wrong, beyond hiding internal fields, if an entity
  with a lazy relationship is returned directly as a response body. (Subject 10.5)
- [ ] **R-10.6** — Research what a `ProblemDetail` response looks like for a validation failure versus a
  business-rule failure, and what should differ between the two. (Subject 10.6)
- [ ] **R-10.7** — Research what the API should return when a page number past the last page is
  requested — an empty page, or an error. (Subject 10.7)
- [ ] **R-10.8** — Research which log level is appropriate for a rejected business rule (like a suspended
  member trying to borrow), and why not a higher or lower one. (Subject 10.8)

## Build

### Lab 10.1 — LibraryHub v3.0: REST API

- [ ] **B-10.1.1** — Create the `libraryhub-api` project and move the model, service and repositories
  into it. Decide, per the brief's open question, whether this lives as a new folder inside the existing
  `libraryhub` repository or as a separate repository, and where the `m10-done` through `m12-done` tags
  then live — the brief leaves this choice to the developer. (Step 1)
- [ ] **B-10.1.2** — Build the full endpoint list (books, members, loans — see the brief's endpoint
  table) with request and response bodies as DTOs; entities never leave the service layer. (Step 2)
- [ ] **B-10.1.3** — Add validation on every request DTO. (Step 3)
- [ ] **B-10.1.4** — Add one `@RestControllerAdvice` mapping the custom business exceptions to
  `ProblemDetail` responses. Decide and justify, per the brief's open question, which failure condition
  on `POST /api/loans` maps to 409 and which maps to 422, and apply that mapping consistently across the
  other endpoints — the brief leaves this choice to the developer. (Step 4)
- [ ] **B-10.1.5** — Add a `@ConfigurationProperties` record (prefix `library`) holding `maxLoans`,
  `loanDays` and `feePerDay`, read from `application.yml`. (Step 5)
- [ ] **B-10.1.6** — Add the `dev` and `test` profile configuration files. (Step 6)
- [ ] **B-10.1.7** — Build a Bruno collection in `/bruno` covering every endpoint, including at least one
  error case per endpoint, and commit it. (Step 7)

### Lab 10.2 — Checkpoint practical

- [ ] **B-10.2.1** — From start.spring.io, build a "Todo API" with CRUD endpoints, validation and
  `ProblemDetail` errors, backed by an in-memory `Map` store. (Step 1)
- [ ] **B-10.2.2** — Test it in Bruno. (Step 2)

## Verify

### Lab 10.1 — LibraryHub v3.0: REST API

- [ ] **V-10.1.1** — Verify every endpoint works in Bruno, including at least one error case each. Checks
  `DoD-10.1.1`. Validates B-10.1.2, B-10.1.7.
- [ ] **V-10.1.2** — Verify every error response is `ProblemDetail` JSON with a clear `detail` message.
  Checks `DoD-10.1.2`. Validates B-10.1.4, R-10.6.
- [ ] **V-10.1.3** — Verify no entity class appears in any controller method signature. Checks
  `DoD-10.1.3`. Validates B-10.1.2, R-10.5.
- [ ] **V-10.1.4** — Verify business-rule values come from `application.yml`, not hard-coded. Checks
  `DoD-10.1.4`. Validates B-10.1.5, B-10.1.6.

### Lab 10.2 — Checkpoint practical

- [ ] **V-10.2.1** — Verify correct status codes are returned throughout. Checks `DoD-10.2.1`. Validates
  B-10.2.1.
- [ ] **V-10.2.2** — Verify validation errors return 400 with field-level details. Checks `DoD-10.2.2`.
  Validates B-10.2.1, R-10.6.
