# Module 12: Security, Monitoring, and Capstone Readiness — Tasks

**Objective:** Secure LibraryHub with Spring Security and role-based access, store passwords safely, add
Actuator health checks, and package the app for different environments — reaching LibraryHub v4.0.

There is no solutions file for this stage. This checklist guides the work; it does not contain it. See
`brief.md` for the full scope, stack constraints, lab steps, Acceptance criteria and open questions this
checklist is built from.

## ID scheme

| Prefix | Meaning |
| --- | --- |
| `R-<subject>` | Research task tied to a Scope subject (e.g. `R-12.3`) |
| `B-<lab>.<step>` | Build task tied to one numbered step in a lab (e.g. `B-12.1.4`) |
| `V-<lab>.<clause>` | Verify task tied to one Acceptance clause, checking the matching `DoD-<lab>.<clause>` |

## Traceability

| Source | Research | Build | Verify |
| --- | --- | --- | --- |
| 12.1 Spring Security 6 architecture | R-12.1 | — | — |
| 12.2 Authentication and authorization | R-12.2 | — | — |
| 12.3 Access control | R-12.3 | — | — |
| 12.4 CORS and CSRF | R-12.4 | — | — |
| 12.5 Token-based auth (overview) | R-12.5 | — | — |
| 12.6 Testing security | R-12.6 | — | — |
| 12.7 Observability | R-12.7 | — | — |
| 12.8 Production packaging | R-12.8 | — | — |
| 12.9 Layering review and the Boot 4 bridge | R-12.9 | — | — |
| Lab 12.1 — LibraryHub v4.0 | — | B-12.1.1 – B-12.1.11 | V-12.1.1 – V-12.1.6 |

Module 12 has a single lab. In the curriculum, its usual checkpoint practical is replaced by the Final
Assessment; like the capstone, that stage sits outside this repository's scope.

## Research

- [ ] **R-12.1** — Research why `WebSecurityConfigurerAdapter` was removed rather than
  deprecated-and-kept. (Subject 12.1)
- [ ] **R-12.2** — Research why BCrypt is deliberately slow, and why that matters specifically for
  password storage. (Subject 12.2)
- [ ] **R-12.3** — Research the practical difference between enforcing a rule at the filter-chain level
  versus with `@PreAuthorize` on a method. (Subject 12.3)
- [ ] **R-12.4** — Research what attack CSRF protection stops, and why that attack does not apply to a
  token/Basic-auth stateless API. (Subject 12.4)
- [ ] **R-12.5** — Research what would have to change in this app's security config to move from HTTP
  Basic to a bearer token. (Subject 12.5)
- [ ] **R-12.6** — Research how `@WithMockUser` differs from actually logging in through the
  `UserDetailsService`. (Subject 12.6)
- [ ] **R-12.7** — Research which Actuator endpoints leak information an attacker could use, and why they
  are not safe to expose publicly. (Subject 12.7)
- [ ] **R-12.8** — Research why database credentials should be read from environment variables instead of
  a committed `application-prod.yml` value. (Subject 12.8)
- [ ] **R-12.9** — Research which Spring Boot 4 change would actually force a code change in LibraryHub,
  versus which are additive and optional. (Subject 12.9)

## Build

### Lab 12.1 — LibraryHub v4.0: Secure and Ready

- [ ] **B-12.1.1** — Add the Security and Actuator starters. (Step 1)
- [ ] **B-12.1.2** — Add an `app_user` table via a new Flyway migration (username, BCrypt password hash,
  role `LIBRARIAN` or `MEMBER`); seed one of each, storing only the hash. (Step 2)
- [ ] **B-12.1.3** — Implement `UserDetailsService` backed by JPA. (Step 3)
- [ ] **B-12.1.4** — Define a `SecurityFilterChain` enforcing the brief's access-rule table. (Step 4)
- [ ] **B-12.1.5** — Use stateless sessions and HTTP Basic, with CSRF turned off and the reason recorded
  in the code. (Step 5)
- [ ] **B-12.1.6** — Add a custom `HealthIndicator` that reports `DOWN` when more than half of all books
  have zero copies available. (Step 6)
- [ ] **B-12.1.7** — Add an `application-prod.yml` that reads the database URL and credentials from
  environment variables. (Step 7)
- [ ] **B-12.1.8** — Write security tests proving: an anonymous user gets 401 on a protected endpoint, a
  `MEMBER` gets 403 on a librarian-only endpoint, and a `LIBRARIAN` gets 200. (Step 8)
- [ ] **B-12.1.9** — Update the Bruno collection to include authentication. (Step 9)
- [ ] **B-12.1.10** — Write a `README.md` covering what the app does, how to run it in dev and prod, how
  to run the tests, the API list, and known limits. (Step 10)
- [ ] **B-12.1.11** — Do a final cleanup pass: remove dead code, fix warnings, and confirm a full build
  passes from a fresh clone. (Step 11)

## Verify

### Lab 12.1 — LibraryHub v4.0: Secure and Ready

- [ ] **V-12.1.1** — Verify every access rule in the brief's table is proven by a test. Checks
  `DoD-12.1.1`. Validates B-12.1.4, B-12.1.8, R-12.3.
- [ ] **V-12.1.2** — Verify no plain-text password appears anywhere in the repository. Checks
  `DoD-12.1.2`. Validates B-12.1.2, B-12.1.3, R-12.2.
- [ ] **V-12.1.3** — Verify `/actuator/health` shows the custom indicator. Checks `DoD-12.1.3`. Validates
  B-12.1.6, R-12.7.
- [ ] **V-12.1.4** — Verify the app runs via the packaged JAR using the `prod` profile and environment
  variables. Checks `DoD-12.1.4`. Validates B-12.1.7, R-12.8.
- [ ] **V-12.1.5** — Verify the README lets a stranger run the project in under 10 minutes. Checks
  `DoD-12.1.5`. Validates B-12.1.10.
- [ ] **V-12.1.6** — Verify Git tag `v4.0` is created. Checks `DoD-12.1.6`. Validates B-12.1.11.
