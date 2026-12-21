# Module 12: Security, Monitoring, and Capstone Readiness Brief

**Week:** 6 of 6 · **Builds on:** Module 11 · **Feeds into:** none — this is the last stage in this
repository's scope. (The curriculum's Final Assessment and the capstone project both come after this
module, but neither is part of this learning-lab repository.)

## Objective

By the end of this stage, the developer secures a REST API with Spring Security — authenticating users
and enforcing role-based access — stores passwords safely, adds health checks and metrics with Actuator,
and packages the app to run under different environments. The developer can also explain, at a reading
level, the main changes between Spring Boot 3 and Spring Boot 4. LibraryHub reaches v4.0: secured,
observable, and packaged.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 12.1 | Spring Security 6 architecture | Filter chain, `SecurityFilterChain` bean, Java config only (no `WebSecurityConfigurerAdapter`, which was removed) | Why was `WebSecurityConfigurerAdapter` removed rather than deprecated-and-kept? |
| 12.2 | Authentication and authorization | The difference between the two; `UserDetailsService` backed by the database; `PasswordEncoder` (BCrypt) | Why is BCrypt deliberately slow, and why does that matter for password storage specifically? |
| 12.3 | Access control | HTTP Basic for a stateless API; role-based rules (`requestMatchers(...).hasRole(...)`); method security with `@PreAuthorize` | What is the practical difference between enforcing a rule at the filter-chain level versus with `@PreAuthorize` on a method? |
| 12.4 | CORS and CSRF | What each protects against; when CSRF can safely be turned off for a stateless API | What attack does CSRF protection stop, and why does that attack not apply to a token/Basic-auth stateless API? |
| 12.5 | Token-based auth (overview) | JWT and OAuth2 Resource Server — what they are and when they're used instead of HTTP Basic | What would have to change in this app's security config to move from HTTP Basic to a bearer token? |
| 12.6 | Testing security | `@WithMockUser`, `spring-security-test` | How does `@WithMockUser` differ from actually logging in through the `UserDetailsService`? |
| 12.7 | Observability | Actuator (`/actuator/health`, `/info`, `/metrics`), exposing endpoints safely, a custom health indicator | Which Actuator endpoints leak information an attacker could use, and why are they not safe to expose publicly? |
| 12.8 | Production packaging | Executable JAR, `--spring.profiles.active=prod`, environment variables, structured (JSON) logging | Why read database credentials from environment variables instead of a committed `application-prod.yml` value? |
| 12.9 | Layering review and the Boot 4 bridge | Controller → service → repository layering, package-by-feature; the reading-only bridge to Spring Boot 4 (Spring Framework 7, Jakarta EE 11, Jackson 3, JSpecify, built-in API versioning, core `@Retryable`, modular auto-configuration) | Of the Boot 4 changes, which one would actually force a code change in LibraryHub, versus which are additive and optional? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| New starters | Spring Security and Actuator, version-managed by the BOM |
| Session model | Stateless; HTTP Basic for authentication |
| CSRF | Off for this API, since it is stateless and does not rely on cookies for authentication — the reason is recorded in the code, not assumed |
| Passwords | Stored only as a BCrypt hash; the plain password is never persisted or logged |

## Labs

Module 12 has a single lab. In the curriculum, this module's checkpoint practical is replaced by the
Final Assessment — a separate written review and from-scratch build taken before the capstone. Both the
Final Assessment and the capstone sit outside this repository's scope; this lab's own Acceptance criteria
below are the gate for this stage here.

### Lab 12.1: LibraryHub v4.0 — Secure and Ready

| Step | What the developer does |
| --- | --- |
| 1 | Adds the Security and Actuator starters |
| 2 | Adds an `app_user` table via a new Flyway migration, with username, a BCrypt password hash, and a role (`LIBRARIAN` or `MEMBER`); seeds one of each, storing only the hash |
| 3 | Implements `UserDetailsService` backed by JPA |
| 4 | Defines a `SecurityFilterChain` enforcing the access rules below |
| 5 | Uses stateless sessions and HTTP Basic, with CSRF turned off and the reason recorded in the code |
| 6 | Adds a custom `HealthIndicator` that reports `DOWN` when more than half of all books have zero copies available |
| 7 | Adds an `application-prod.yml` that reads the database URL and credentials from environment variables |
| 8 | Writes security tests proving: an anonymous user gets 401 on a protected endpoint, a `MEMBER` gets 403 on a librarian-only endpoint, and a `LIBRARIAN` gets 200 |
| 9 | Updates the Bruno collection to include authentication |
| 10 | Writes a `README.md` covering what the app does, how to run it in dev and prod, how to run the tests, the API list, and known limits |
| 11 | Does a final cleanup pass: removes dead code, fixes warnings, and confirms a full build passes from a fresh clone |

**Access rules:**

| Endpoint | Access |
| --- | --- |
| `GET /api/books/**` | Anyone (no login) |
| `POST`/`PUT`/`DELETE /api/books/**` | `LIBRARIAN` |
| `/api/members/**` | `LIBRARIAN` |
| `POST /api/loans`, `POST /api/loans/{id}/return` | `LIBRARIAN` or `MEMBER` |
| `GET /api/loans/overdue` | `LIBRARIAN` |
| `/actuator/health` | Anyone |
| Other `/actuator/**` | `LIBRARIAN` |

**Acceptance:** Every access rule in the table above is proven by a test. No plain-text password appears
anywhere in the repository. `/actuator/health` shows the custom indicator. The app runs via the packaged
JAR using the `prod` profile and environment variables. The README lets a stranger run the project in
under 10 minutes. Git tag `v4.0` is created.

## Deliverable

- [ ] `libraryhub` repository updated to LibraryHub v4.0
- [ ] Git tag `v4.0` pushed
- [ ] Bruno collection updated with authentication
- [ ] `README.md` covering dev/prod running, tests, API list, known limits
- [ ] `LEARNING-LOG.md` entries for this module
- [ ] `PROGRESS.md` row for Module 12

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| The curriculum's "type it yourself, don't copy-paste" rule never mentions AI tools at all — what is this developer's own policy on AI-assistant use while building this module, and has it been applied consistently with earlier modules? | There is no instructor here to set this rule; the developer has to decide it and be able to account for it |
| "More than 50% of books have zero copies" — is that a fraction of the entire book catalog, or only of books that currently have at least one active loan? | The health indicator's behavior depends entirely on this definition, and the curriculum doesn't specify it |
