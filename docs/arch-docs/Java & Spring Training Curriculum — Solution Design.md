# Java & Spring Training Curriculum — Solution Design

Dec 21, 2026 · @Ryan Angelo

## Purpose and scope

The curriculum takes one beginner from a first Java program to a secured Spring Boot 3 REST API in 6 weeks (120 hours, self-paced). This design describes how it works as a system.

The source is the *Java & Spring Training Curriculum* markdown file. No separate PRD or BRD was provided, so every requirement here comes from that file. Anything this design adds that the curriculum does not say is marked **Proposed** and listed under Design decisions for the trainer to confirm.

- **In scope:** program structure, technology stack and versions, module design, the LibraryHub practice app, assessment, delivery model, risks.
- **Out of scope:** the capstone project (the trainer gives it separately, in its own repository), a chapter-by-chapter map to the main reference book, and trainer scheduling.
- **End goal:** the trainee is ready to build the capstone. Ready means all 12 checkpoints passed, LibraryHub v4.0 tagged, and the Final Assessment passed.

## Audience and prerequisites

The program is built for one beginner. Some programming exposure helps but is not required, and every module must be finishable without trainer help.

| Item | Design value |
| --- | --- |
| Audience | One trainee, beginner level |
| Format | Self-paced, 1-on-1, self-contained |
| Length | 6 weeks, 12 modules, about 120 hours (about 20 hours a week) |
| Daily rhythm | About 4 hours: read and watch 1 hour, type along 1 hour, build 1.5 hours, review 30 minutes |
| Main reference | *Java Spring Framework 6 with Spring Boot 3*, then official docs |
| Cost | All tools are free; no Docker and no paid licenses |
| Fast track | A trainee who already knows Java takes the Module 1–4 checkpoints first and skips ahead on a pass |
| Exit | Ready to build the capstone project, which the trainer gives separately in its own repository |

## Program timeline

The program runs two modules a week for six weeks, with a checkpoint gate after every module and a Final Assessment before the capstone.

*Diagram: Twelve modules in six weeks, each ending at a checkpoint gate (program timeline · 6 weeks, 12 modules, 12 gates)*

Weeks 1–2 cover core Java, week 3 advanced Java and Maven, week 4 data access, week 5 Spring Core and Spring Boot basics, and week 6 Spring Data JPA, security and readiness.

## Technology stack and versions

The Spring Boot 3.5.16 stack is consistent and its pinned versions check out, but Boot 3.5 is out of free support and Spring Boot 4.2.0 is now the latest stable release.

Spring’s [release post](https://spring.io/blog/2026/06/25/spring-boot-3-5-16-available-now/) calls 3.5.16 (25 June 2026) the last open-source release of the 3.5.x line. The curriculum states that free support ended on 30 June 2026. Its version note also says the latest Boot 4 line is 4.1.x, but Spring’s [docs banner](https://docs.spring.io/spring-boot/3.3.9/upgrading.html) now points to 4.2.0 as the latest stable version. This design keeps Boot 3.5.16 because the trainee is asked to learn Spring Framework 6 and Spring Boot 3. Module 12 adds a reading lesson on Boot 4 to close the gap.

| Area | Curriculum choice | Check on 21 Dec 2026 | Why it fits |
| --- | --- | --- | --- |
| JDK | Java 25 LTS (Eclipse Temurin); Java 21 “also works” | Boot 3.5.16 supports Java 17 up to 25 ([requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html)). On Java 21, unnamed variables (`_`) are still a preview feature, and flexible constructor bodies are final only in 25 ([Oracle](https://docs.oracle.com/en/java/javase/25/language/java-language-changes-summary.html)) | LTS release; covers the records, sealed types, pattern matching and virtual threads taught in M4 and M5 |
| IDE | IntelliJ IDEA free edition, or VS Code with Extension Pack for Java | Community Edition is no longer a separate download. The unified IntelliJ IDEA is free for commercial use, with Spring syntax highlighting and a Boot project wizard; other Spring tooling needs an Ultimate subscription ([JetBrains FAQ](https://lp.jetbrains.com/intellij-idea-unified-faq/)) | Free; the trainee picks one IDE and stays with it |
| Build tool | Maven 3.9.x, Maven Wrapper from M6 | Boot 3.5.16 needs Maven 3.6.3 or later | The wrapper gives everyone the same Maven version |
| Spring Boot | 3.5.16 | Last open-source release; latest stable is 4.2.0 | Matches the main reference book (Framework 6 and Boot 3) |
| Spring Framework | 6.2.x, set by the Boot BOM | Boot 3.5.16 manages 6.2.19 ([managed versions](https://docs.spring.io/spring-boot/3.5/appendix/dependency-versions/coordinates.html)) | No version typed by hand |
| Hibernate ORM | 6.6.x, set by the BOM | Managed version is 6.6.53.Final | Taught in M8, reused by Spring Data JPA in M11 |
| Database | H2, file mode and in-memory | Managed version is 2.3.232 | Runs inside the app; nothing to install |
| Connection pool | HikariCP | Managed version is 6.3.3 | Used from M7 on |
| Schema migration | Flyway (M11) | Managed version is 11.7.2 | Schema comes from migrations; Hibernate only validates |
| Testing | JUnit 5, AssertJ, Mockito | Managed versions are 5.12.2, 3.27.7 and 5.17.0 | One set of versions across all modules |
| API testing | Bruno | Not re-checked | Free, open source, works offline |
| Version control | Git and GitHub | Not re-checked | One repository; daily commits; one tag per module |

From Module 6 on, the project imports the Spring Boot BOM, so no Spring, Hibernate, H2 or JUnit version is typed by hand. A later move to Boot 4 then means changing one version number plus the code changes listed in Module 12.

## Module design map

Each module has the same six parts (objectives, topics, materials, lab, practice exercises, checkpoint). Every lab adds one feature to the same app, so the trainee feels a problem first and then learns the tool that fixes it.

| Module | Week | Core content | LibraryHub output | Checkpoint practical |
| --- | --- | --- | --- | --- |
| M1 Java Basics and Setup | 1 | JDK setup, types, control flow, arrays, static methods, Scanner, Git basics | v0.1 console menu using arrays | Read numbers until 0, print count, sum, min, max (45 min) |
| M2 Object-Oriented Programming | 1 | Classes, encapsulation, inheritance, interfaces, enums, packages, SOLID overview | v0.2 real objects, swappable `FeePolicy` | Vehicle system with polymorphism (60 min) |
| M3 Core APIs | 2 | Strings, `java.time`, exceptions, collections, generics | v0.3 collections, custom exceptions, generic `InMemoryRepository` | `TaskManager` with comparator and custom exception (60 min) |
| M4 Modern Java | 2 | Lambdas, streams, `Optional`, records, sealed types, pattern matching | v0.4 stream-only reports, sealed `LoanResult` | Order statistics with streams (45 min) |
| M5 Advanced Java | 3 | NIO files, threads, locks, executors, `CompletableFuture`, virtual threads, JVM basics, annotations | v0.5 CSV save/load, 100-thread borrow stress test | Ticket counter, 50 tickets and 200 buyers (60 min) |
| M6 Maven and Unit Testing | 3 | Maven, BOM, JUnit 5, AssertJ, Mockito | v1.0 Maven project, 15+ tests, runnable JAR | Calculator project with parameterized test (60 min) |
| M7 JDBC | 4 | SQL, JDBC, `PreparedStatement`, transactions, HikariCP | v1.1 H2 database through JDBC repositories | `placeOrder` in one transaction with rollback test (60 min) |
| M8 Hibernate ORM | 4 | JPA entities, relationships, JPQL, N+1, `@Version` | v1.2 Hibernate repositories, N+1 fix | Author-to-Book mapping, one query (60 min) |
| M9 Spring Core | 5 | IoC and DI, Java config, scopes, profiles, `JdbcTemplate`, `@Transactional`, AOP | v2.0 Spring container, no Boot | Notifier app with profile switch (60 min) |
| M10 Spring Boot and REST | 5 | Starters, MVC, DTO records, validation, `ProblemDetail`, `@ConfigurationProperties` | v3.0 REST API with 10 endpoints | Todo API tested in Bruno (90 min) |
| M11 Spring Data JPA, Transactions, Testing | 6 | `JpaRepository`, queries, projections, Flyway, slice and integration tests | v3.1 Spring Data JPA, Flyway, 30+ tests | Reservation feature end to end (90 min) |
| M12 Security, Monitoring, Capstone Readiness | 6 | Spring Security 6, BCrypt, Actuator, packaging, Boot 4 bridge | v4.0 secured, packaged, README | Replaced by the Final Assessment |

Every checkpoint has two parts: a 10-question quiz (pass at 8 of 10) and a practical task where all “must have” items are met. The trainee does not start the next module until both pass.

## LibraryHub architecture

Only the outer layers of LibraryHub change from stage to stage; the service and the repository interfaces stay in place. That is why the M8 lab can swap JDBC repositories for Hibernate ones without touching `LibraryService`.

*Diagram: Only the outer layers change; LibraryService stays in place (LibraryHub layers by stage · 4 stages, 5 layers)*

Each column is one stage of the app, read top to bottom. Tests (M6), the timing aspect (M9), validation, Spring Security and Actuator (M10–M12) sit on top of these layers and are not drawn.

## Business rules

LibraryHub has five business rules. Each one is built early and then re-proven as the technology under it changes, so the trainee sees the same behavior survive a new data layer and a new framework.

| Rule | First enforced | How it changes later | Proven by |
| --- | --- | --- | --- |
| 1. A member has at most 3 active loans | M3, `LoanLimitExceededException` | M9 practice reads the limit with `@Value`; M10 `maxLoans` in a `library` config record | M6 pass and fail tests |
| 2. A loan is due 14 days after borrowing | M2, in `LibraryService` (M3 moves dates to `LocalDate`) | M10 `loanDays` in config | M6 tests; M11 end-to-end test |
| 3. Borrow only if `availableCopies > 0` | M2, `Book.borrowCopy()` (M3 adds `NoCopiesAvailableException`) | M5 race fixed with locking; M7 loan insert and copy decrease in one transaction; M8 `@Version`; M11 `@Transactional` | M5 stress test: exactly 5 of 100 threads succeed; M7 forced-failure rollback test; M11 practice: concurrent last-copy test |
| 4. A suspended member cannot borrow | M2 (M3 adds `MemberSuspendedException`) | M10 `PATCH /api/members/{id}/status` suspends or activates | M6 tests |
| 5. Late fee is ₱10 per day late | M2, `FeePolicy` with `StandardFeePolicy` and `NoFeePolicy` | M9 `@Primary` and `@Profile("staff")`; M10 `feePerDay` in config | M6 parameterized test (0, 1, 7, 30 days late); M11 end-to-end late-return fee check |

## Assessment strategy

Quality is checked at three levels: every module, every lab, and one Final Assessment after Module 12.

| Gate | When | Pass rule | Who checks |
| --- | --- | --- | --- |
| Module quiz | End of each module | 8 of 10 correct | Trainee, using the answer key after trying |
| Practical task | End of each module | Every “must have” item met | Trainee |
| Lab “Done when” list | End of each module | Every box ticked and Git tag `mNN-done` pushed | Trainee; the trainer can review tags later |
| Final Assessment | After Checkpoint 12 | Weighted rubric score of 3.0 or higher, with no area scored 1 | Trainee scores first, then the trainer reviews |

**Test targets that grow with the app**

- M6: at least 15 tests; each of the 5 business rules has a passing and a failing-case test.
- M11: 30 or more tests across Mockito unit tests, `@DataJpaTest`, `@WebMvcTest`, and one `@SpringBootTest` end-to-end test; 80% or more coverage on the service package.
- M12: every access rule proven by a test (anonymous gets 401, `MEMBER` gets 403 on librarian endpoints, `LIBRARIAN` gets 200).
- Final Assessment: at least 15 tests across all four types.

**Final Assessment.** It takes one full day (about 6–8 hours) with no AI help and no copying from LibraryHub; reading official docs is allowed. Part A is a one-hour written review of four questions in `FINAL-ASSESSMENT.md`. Part B builds “EventHub”, a small event-booking API, from an empty folder in 5–6 hours. The trainee is ready for the capstone when all 12 checkpoints are passed, LibraryHub v4.0 is tagged, and the Final Assessment is passed.

| Rubric area | Weight | A score of 4 means |
| --- | --- | --- |
| Correctness | 25% | All rules work and all edge cases are handled |
| Code design | 20% | Clean layers, DTOs, constructor injection, small methods |
| Data layer | 15% | Correct mappings, migrations, no N+1, transactions right |
| Testing | 15% | 15+ meaningful tests across all types, all passing |
| Security | 10% | Roles enforced and tested, passwords hashed |
| API quality | 10% | Correct verbs, status codes, validation, `ProblemDetail` |
| Docs and Git | 5% | Clear README, clean commit history |

## Delivery model

The trainee leaves a trail in Git, a daily log and a progress tracker, so the trainer can review progress without being present for any module.

| Artifact | Purpose |
| --- | --- |
| `libraryhub` GitHub repository (M1–M9) and `libraryhub-api` Spring Boot project (from M10) | The one practice project; at least one commit a day with clear messages such as `feat(m7): add JDBC book repository` |
| `LEARNING-LOG.md` | 3–5 lines a day: what was learned, what was hard, what is still unclear |
| `PROGRESS.md` | Tracker with start and finish dates, quiz score, practical result, Git tag and notes for each module |
| Git tags `m01-done` to `m11-done`, `v4.0`, `final` | One tag per finished module, which the trainer can review later |
| `bruno/` collection | API tests for every endpoint, committed from Module 10 |
| `README.md` | Written in Module 12 so a stranger can run the project in under 10 minutes |
| `FINAL-ASSESSMENT.md` | The written part of the Final Assessment |

**Getting unstuck without a trainer.** After 30 minutes stuck, the trainee follows a fixed order: read the full error and find the first `Caused by:` line, shrink the problem, use the debugger, check the official docs, search the exact error text with the version, check for old `javax` or Spring Boot 2 advice, and write the problem down in the log. After 2 hours the trainee notes a blocker in `PROGRESS.md`, skips to the next part of the module, and comes back later.

**Trainer role.** The curriculum asks the trainer to give the capstone repository separately and to review the tags and the Final Assessment. It sets no review schedule; see Gaps in the source curriculum.

## Risks

The biggest risks are workload and unchecked gaps, not technology. Items marked Proposed are this design’s suggestions, not curriculum text.

| # | Risk | Why it matters | Fallback |
| --- | --- | --- | --- |
| 1 | Free support for the stack has ended | Boot 3.5 and Framework 6.2 get no more free patches, and Boot 4.2.0 is the latest stable release. The code is fine for learning but not for production | Keep the stack for training, teach the Boot 4 bridge in M12, and confirm the capstone’s Boot version before Module 10 |
| 2 | Too much material for a beginner | The 12 modules list 155 topics in 120 hours. M10 and M11 list 16 topics each, and M1 and M2 teach core Java to a possible first-timer in 20 hours. The Final Assessment adds about a full day (6–8 hours) beyond the 120 hours | The curriculum lets a module run long. Proposed: plan 1–2 weeks of float, and treat springdoc and the JWT stretch as skippable |
| 3 | Hibernate knowledge goes cold | M8 teaches Hibernate, then M9 and M10 use JDBC and `JdbcTemplate`, and M11 returns to the JPA mappings | Proposed: start M11 by re-reading the M8 log and N+1 notes before the lab |
| 4 | Self-checked gates can hide gaps | Quiz, practical and lab lists are all self-checked, so the trainer first sees the work at review time | Proposed: the trainer reads the tagged code at M4, M8 and M12 |
| 5 | Small gaps in lab text | M11 needs 80% coverage but JaCoCo is only an optional M6 exercise. M9 lists `spring-orm` but no step uses it. The M9 timing aspect needs `@EnableAspectJAutoProxy`, which the config list does not name | The trainer fixes the text (see Gaps in the source curriculum); the trainee logs a blocker in `PROGRESS.md` |
| 6 | Java 21 is not a full fallback | The curriculum says Java 21 works for everything, but unnamed variables (`_`, M4) are preview-only in Java 21 | Use Java 25 by default; on 21, enable preview for that one topic or skip it |
| 7 | The free IDE has fewer Spring tools | The free IntelliJ tier has Spring highlighting and the Boot wizard; other Spring tools need an Ultimate subscription | Tell the trainee in week 1; Maven builds and tests run the same in any IDE |
| 8 | No AI-use rule for the modules | Only the Final Assessment bans AI help. The “type it yourself, do not copy and paste” rule says nothing about AI tools | The trainer states the rule before Module 1 |

## Design decisions

Seven decisions come straight from the curriculum and are Accepted; seven are Proposed by this design and need the trainer’s answer.

| ID | Decision | Status | Basis |
| --- | --- | --- | --- |
| D1 | Teach on Spring Boot 3.5.16 and Framework 6.2, not Boot 4 | Accepted | Curriculum Section 2: the trainee is asked to learn Framework 6 and Boot 3 |
| D2 | Build one practice app, LibraryHub, across all 12 modules | Accepted | Curriculum Section 3: the trainee feels the problem before learning the fix |
| D3 | Data access goes JDBC, then Hibernate, then Spring JDBC, then Spring Data JPA | Accepted | Labs M7 to M11: each tool answers a pain of the one before |
| D4 | Java 25 LTS is the JDK; Java 21 is the fallback | Accepted | Curriculum Section 2 (see risk 6 for the Java 21 limit) |
| D5 | Import the Spring Boot BOM from Module 6 | Accepted | Curriculum Section 2: no version is typed by hand |
| D6 | A module passes only with a quiz score of 8 of 10 and every practical “must have” | Accepted | Curriculum Section 1 rules |
| D7 | H2 only, no Docker, no paid tools | Accepted | Curriculum Section 2 |
| D8 | Confirm the capstone’s Spring Boot version before Module 10 | Proposed | The curriculum says to follow the capstone’s versions but not when to learn them. Owner: trainer |
| D9 | The trainer reads tagged code at M4, M8 and M12 | Proposed | All gates are self-checked today (risk 4). Owner: trainer |
| D10 | Plan 1–2 weeks of float; springdoc and the JWT stretch are skippable | Proposed | Workload of 155 topics in 120 hours (risk 2). Owner: trainer |
| D11 | Start M11 with a refresher of the M8 log and N+1 notes | Proposed | M9 and M10 sit between Hibernate and Spring Data JPA (risk 3) |
| D12 | Make the M6 JaCoCo exercise required | Proposed | The M11 target of 80% service coverage needs it (risk 5) |
| D13 | The trainer states the AI-tool rule before Module 1 | Proposed | Only the Final Assessment bans AI help (risk 8). Owner: trainer |
| D14 | API error mapping: 404 unknown book or member, 409 no copies left, 422 loan limit or suspended member | Proposed | M10 lists 409 and 422 for `POST /api/loans` without saying which error maps to which. Owner: trainer |

## Gaps in the source curriculum

Ten small items in the curriculum text need the trainer’s attention; none of them blocks the design.

| # | Gap | Where | Suggested fix |
| --- | --- | --- | --- |
| 1 | Version note is out of date | Section 2 | It says the latest Boot is 4.1.x; Spring’s docs now name 4.2.0. Update the note |
| 2 | Java 21 claim is too broad | Section 2; M4 topic 12 | Say Java 21 works except for unnamed variables, which need preview mode on 21 |
| 3 | IDE name is outdated | Section 2 | Say “IntelliJ IDEA, free tier”; Community Edition is no longer a separate download |
| 4 | Repository layout after M10 is unclear | Section 2; M10 lab | Section 2 says one repository, but M10 creates a new `libraryhub-api` project. State whether it is a folder in `libraryhub` or a new repository, and where tags m10 to m12 live |
| 5 | Two small errors in the M9 lab | M9 lab steps 1 and 7 | Drop `spring-orm` (no step uses it) or add a step for it; name `@EnableAspectJAutoProxy` in the `AppConfig` list |
| 6 | JaCoCo is optional but needed | M6 practice 3; M11 “Done when” | Move the JaCoCo setup into the M6 lab, because M11 requires 80% coverage |
| 7 | HTTP status per error is not mapped | M10 endpoint table | Add a mapping table (see decision D14) |
| 8 | Reference book chapters are not named | “Main reference” line in every module | Add chapter numbers per module so the trainee can plan reading time |
| 9 | Trainer review has no schedule | Section 1 rules; Final Assessment | State when the trainer reviews tags and who signs off each checkpoint |
| 10 | Schedule leaves out the Final Assessment | Section 4 | Add it as its own line of about 6–8 hours |

## Sources

Pages opened on 21 Dec 2026 for the version check, plus the source document.

- Source document: *Java & Spring Training Curriculum* (uploaded markdown file)
- [Spring Boot 3.5.16 available now](https://spring.io/blog/2026/06/25/spring-boot-3-5-16-available-now/): release date and last open-source 3.5.x release
- [Spring Boot 3.5 system requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html): Java 17 to 25, Maven 3.6.3 or later, Framework 6.2.19 or later
- [Spring Boot 3.5 managed dependency versions](https://docs.spring.io/spring-boot/3.5/appendix/dependency-versions/coordinates.html): Hibernate, H2, HikariCP, Flyway, JUnit, AssertJ, Mockito
- [Spring Boot docs banner](https://docs.spring.io/spring-boot/3.3.9/upgrading.html): names 4.2.0 as the latest stable version (copy retrieved 20 Dec 2026)
- [Unified IntelliJ IDEA FAQ](https://lp.jetbrains.com/intellij-idea-unified-faq/): free and paid Spring features, Community Edition status
- [Oracle Java SE 25 language changes](https://docs.oracle.com/en/java/javase/25/language/java-language-changes-summary.html): when unnamed variables and flexible constructor bodies became final

The 30 June 2026 end-of-support date comes from the curriculum’s own version note; Spring’s post confirms 3.5.16 as the last open-source release but states no end date. Bruno and Git were not re-checked.
