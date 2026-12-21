# Module 9: Spring Core with Java-Based Configuration Brief

**Week:** 5 of 6 · **Builds on:** Module 8 · **Feeds into:** Module 10

## Objective

By the end of this stage, the developer can explain Inversion of Control and Dependency Injection,
configure a Spring application using only Java-based configuration and component scanning, control bean
scopes, lifecycle, profiles and external properties, use `JdbcTemplate` and declarative transactions, and
explain the basics of AOP and proxies. LibraryHub moves into a Spring IoC container for the first time
(v2.0) — still with no Spring Boot.

## Scope

| # | Subject | Key concepts and terms | Research |
| --- | --- | --- | --- |
| 9.1 | Why a container | The problem of `new` everywhere and hard-wired dependencies; the IoC container (`ApplicationContext`, `AnnotationConfigApplicationContext`) | What does the container actually do differently from a factory class the developer writes by hand? |
| 9.2 | Java-based configuration | `@Configuration`, `@Bean`, `@ComponentScan`, `@Import`; stereotypes `@Component`, `@Service`, `@Repository`, `@Controller` | When would `@Bean` be the only option, where a stereotype annotation can't be used instead? |
| 9.3 | Dependency injection | Constructor, setter and field injection, and why constructor injection is preferred; resolving more than one candidate bean with `@Primary` and `@Qualifier` | What specifically breaks or becomes harder to test when a dependency is field-injected instead of constructor-injected? |
| 9.4 | Bean scope and lifecycle | Singleton and prototype scopes (web scopes, overview only); `@PostConstruct`, `@PreDestroy`, `initMethod`/`destroyMethod` | What happens to a prototype-scoped bean's `@PreDestroy` method — does the container ever call it? |
| 9.5 | Externalized configuration and profiles | `@PropertySource`, `Environment`, `@Value`; `@Profile` and activating profiles | How does Spring decide which profile-specific bean wins if more than one profile is active at once? |
| 9.6 | Spring JDBC | `DataSource` bean, `JdbcTemplate`, `RowMapper` | What does `JdbcTemplate` handle automatically that the Module 7 hand-written JDBC code had to do manually? |
| 9.7 | Declarative transactions | `PlatformTransactionManager`, `@EnableTransactionManagement`, `@Transactional` | Why does a checked exception, by default, not trigger a `@Transactional` rollback? |
| 9.8 | AOP basics | Aspect, advice, pointcut; `@Aspect`, `@Around`; how Spring builds proxies, including the self-call trap; Spring Expression Language (overview) | Why does calling an `@Transactional` or `@Aspect`-advised method from another method in the same class skip the proxy entirely? |

**Time budget:** ~10 hours total for the module (the curriculum doesn't break hours out per topic).

## Stack constraints

| Constraint | Detail |
| --- | --- |
| Dependencies | `spring-context`, `spring-jdbc`, `spring-aspects` — all version-managed by the Spring Boot BOM imported in Module 6. No Spring Boot starter yet |
| Configuration | Java-based configuration only (`@Configuration` classes). No XML configuration files anywhere |
| Container bootstrap | The application's `main` method constructs an `AnnotationConfigApplicationContext` directly and retrieves beans from it |
| Repository | Same `libraryhub` repository used since Module 1 |

## Labs

### Lab 9.1: LibraryHub v2.0 — Spring Container

| Step | What the developer does |
| --- | --- |
| 1 | Creates an `AppConfig` configuration class enabling component scanning over the LibraryHub base package, transaction management, and a classpath properties source |
| 2 | Creates a `DataConfig` configuration class providing beans for the `DataSource` (Hikari, values from properties), a `JdbcTemplate`, and a `PlatformTransactionManager` |
| 3 | Rewrites the JDBC repositories from Module 7 using `JdbcTemplate` and `RowMapper`, and compares the resulting line count in the log |
| 4 | Marks `LibraryService` as a service stereotype and the repositories as repository stereotypes, wiring every dependency through the constructor only |
| 5 | Replaces the manual commit/rollback in the borrow operation with a declarative transaction, and proves rollback still works with a test |
| 6 | Registers both `FeePolicy` implementations as beans, marking the standard paid policy as the default and switching to the no-fee policy only under a `staff` profile |
| 7 | Builds a timing aspect that logs how long each `LibraryService` method takes |
| 8 | Writes tests that boot the Spring context with a `test` profile backed by in-memory H2 |
| **Acceptance** | No XML configuration exists anywhere in the project. Nothing outside a `@Bean` method calls `new` for a service or repository. A test proves the `@Transactional` rollback still works. Running the app with the `staff` profile active charges no fees. Timing logs appear for service method calls |

### Lab 9.2: Checkpoint practical

| Step | What the developer does |
| --- | --- |
| 1 | Without Spring Boot, builds a small notification app: an interface with two implementations, one email-based and one SMS-based |
| 2 | Uses Java configuration to select an implementation by active profile, and injects a sender name from a properties file |
| **Acceptance** | Configuration is pure Java, with no XML. The chosen implementation is wired through its constructor. Switching the active profile actually switches which implementation runs |

## Deliverable

- [ ] `libraryhub` repository updated to LibraryHub v2.0
- [ ] Git tag `m09-done` pushed
- [ ] `LEARNING-LOG.md` entries for this module, including the JDBC-vs-`JdbcTemplate` line-count comparison and the self-call observation
- [ ] `PROGRESS.md` row for Module 9

## Still open / ask yourself

| Question | Why it matters |
| --- | --- |
| The original curriculum lists `spring-orm` as a dependency for this module, but no lab step actually uses it — it's left out of this brief's Stack Constraints table above. Does a step in this module (or a later one) earn it a place, or does it stay dropped? | An unjustified dependency is dead weight either way; the developer should be able to account for whichever call is made |
| The `AppConfig` annotation list doesn't name `@EnableAspectJAutoProxy` anywhere, but the timing aspect needs proxying turned on to run at all — does the developer need to add it explicitly, or does something else already enable it? | If the aspect silently never fires, the "timing logs appear" acceptance criterion is not actually met, even though everything else compiles and runs |
| Business rule 1 (3 active loans) still isn't wired to configuration yet — the practice exercises hint at a configurable `@Value` limit, but the lab itself doesn't require it. Does the developer pull that forward into this module, or leave it for Module 10? | Decides whether "library.max-loans" shows up as a property now or later |
