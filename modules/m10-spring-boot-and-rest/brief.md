# Module 10: Spring Boot and REST APIs Brief

**Week:** 5 of 6 · **Builds on:** Module 9 · **Feeds into:** Module 11

## Objective

By the end of this stage, the developer can explain what Spring Boot adds on top of plain Spring
(starters, auto-configuration, the embedded server), build a REST API with the correct HTTP methods,
status codes and JSON shapes, validate input with clear and consistent error responses, and configure the
app with `application.yml`, profiles and `@ConfigurationProperties`. LibraryHub moves into a new Spring
Boot 3.5.x project, `libraryhub-api`, exposed over REST as v3.0.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 10.1 | Spring Boot fundamentals | Starters, auto-configuration, embedded Tomcat, `@SpringBootApplication`, Spring Initializr | What does `@SpringBootApplication` expand into, and what would break first if one of those pieces were removed by hand? |
| 10.2 | External configuration | `application.properties` vs. `application.yml`, profile-specific files, `@ConfigurationProperties` with records | Why does `@ConfigurationProperties` on a record need a constructor-binding setup that a `@Value` field does not? |
| 10.3 | Spring MVC basics | `DispatcherServlet`, `@RestController`, `@RequestMapping`, `@GetMapping`/`@PostMapping`/`@PutMapping`/`@PatchMapping`/`@DeleteMapping` | What is the actual path a request takes from `DispatcherServlet` to a controller method? |
| 10.4 | Request and response handling | `@PathVariable`, `@RequestParam`, `@RequestBody`, `ResponseEntity` | When does a value belong in the path versus a query parameter, for a resource like a book search? |
| 10.5 | REST design and DTOs | Resource naming, HTTP status codes (200, 201, 204, 400, 404, 409, 422), DTOs as records vs. entities | Beyond hiding internal fields, what specifically goes wrong if an entity with a lazy relationship is returned directly as a response body? |
| 10.6 | Validation and error handling | Bean Validation (`spring-boot-starter-validation`, `@Valid`, `@NotBlank`, `@Email`, `@Positive`, `@Size`), `@RestControllerAdvice`, `@ExceptionHandler`, `ProblemDetail` (RFC 9457) | What does a `ProblemDetail` response look like for a validation failure versus a business-rule failure, and what should differ between the two? |
| 10.7 | JSON, pagination, outbound calls | Jackson basics (naming, dates), pagination with `page`/`size` query params, calling another API with `RestClient` | What should the API return when a page number past the last page is requested — an empty page, or an error? |
| 10.8 | Operability | springdoc-openapi/Swagger UI (optional), SLF4J + Logback logging and log levels per package, Spring Boot DevTools | Which log level is appropriate for a rejected business rule (like a suspended member trying to borrow) — and why not a higher or lower one? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Project | A **new** Spring Boot 3.5.x project, `libraryhub-api`, created from Spring Initializr with starters: Web, Validation, JDBC, H2, DevTools |
| Migration | The model, service, and `JdbcTemplate` repositories move from the `libraryhub` project into this new one |
| Profiles | `application-dev.yml` (H2 file mode, H2 console on) and `application-test.yml` (H2 in-memory) |
| API testing | Bruno, with a collection committed in `/bruno` |

## Labs

### Lab 10.1: LibraryHub v3.0 — REST API

**Endpoints to build:**

| Method | Path | Purpose | Success |
| --- | --- | --- | --- |
| GET | `/api/books?title=&page=&size=` | List/search books | 200 |
| GET | `/api/books/{id}` | Get one book | 200 |
| POST | `/api/books` | Add book | 201 + `Location` header |
| PUT | `/api/books/{id}` | Update book | 200 |
| DELETE | `/api/books/{id}` | Delete book | 204 |
| POST | `/api/members` | Register member | 201 |
| PATCH | `/api/members/{id}/status` | Suspend / activate | 200 |
| POST | `/api/loans` | Borrow `{memberId, bookId}` | 201 |
| POST | `/api/loans/{id}/return` | Return a book | 200, with the computed fee |
| GET | `/api/loans/overdue` | Overdue report | 200 |

| Step | What the developer does |
| --- | --- |
| 1 | Creates the `libraryhub-api` project and moves the model, service and repositories in |
| 2 | Builds the endpoints above, with request and response bodies as records (DTOs) — entities never leave the service layer |
| 3 | Adds validation on every request DTO (for example: ISBN not blank, copies at least one, a valid email) |
| 4 | Adds one `@RestControllerAdvice` mapping the custom business exceptions to `ProblemDetail` responses, choosing the right status code for each failure case (the endpoint-level success codes are listed above; the failure-code mapping per business rule is this lab's design work — see Still open) |
| 5 | Adds a `@ConfigurationProperties` record (prefix `library`) holding `maxLoans`, `loanDays` and `feePerDay`, read from `application.yml` rather than hard-coded |
| 6 | Adds the `dev` and `test` profile configuration files |
| 7 | Builds a Bruno collection in `/bruno` covering every endpoint, including at least one error case per endpoint, and commits it |
| **Acceptance** | Every endpoint works in Bruno, including at least one error case each. Every error response is `ProblemDetail` JSON with a clear `detail` message. No entity class appears in any controller method signature. Business-rule values come from `application.yml`, not hard-coded |

### Lab 10.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | From start.spring.io, builds a "Todo API" with CRUD endpoints, validation and `ProblemDetail` errors, backed by an in-memory `Map` store |
| 2 | Tests it in Bruno |
| **Acceptance** | Correct status codes throughout. Validation errors return 400 with field-level details |

## Deliverable

- [ ] `libraryhub-api` project containing LibraryHub v3.0
- [ ] `/bruno` collection covering every endpoint, including error cases, committed
- [ ] Git tag `m10-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module
- [ ] `PROGRESS.md` row for Module 10

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| Is `libraryhub-api` a new folder inside the existing `libraryhub` repository, or a brand-new GitHub repository? Where do the `m10-done` through `m12-done` tags then live? | The curriculum describes one repository overall but introduces a second project here without saying how the two relate. The developer's choice affects every remaining module's Git history |
| Which failure on `POST /api/loans` maps to 409 and which maps to 422 — no copies left vs. a loan-limit or suspended-member rejection? | The endpoint table lists both codes as possible outcomes but does not say which business rule produces which. The developer designs and justifies the mapping, and applies it consistently across the other endpoints too |
