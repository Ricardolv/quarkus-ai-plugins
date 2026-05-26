---
name: spring-boot-modulith
description: >
  Build modular, domain-driven Spring Boot applications with Spring Modulith 2.0.
  Use this skill when designing application module structure, verifying package
  dependencies, implementing event-driven inter-module communication, testing
  modules in isolation, generating architectural documentation, or setting up
  production observability for modular applications.
  Trigger on: "structure this app into modules", "verify module dependencies",
  "decouple modules with events", "test a single application module",
  "generate module documentation", "set up modulith observability",
  "make this Spring Boot app more modular", "apply DDD with Modulith".
  Covers: ApplicationModules, @ApplicationModule, @NamedInterface, @Modulithic,
  structural verification, Event Publication Registry, event externalization
  (Kafka, AMQP, JMS), @ApplicationModuleListener, @ApplicationModuleTest,
  Scenario API, Moments, Documenter, Actuator, and observability.
---

# Spring Boot Modulith — Modular Application Design

## Project Configuration

Read the project's `CLAUDE.md` or `AGENTS.md` for the values below. If they are not set, use the defaults shown.

| Key | Default | Notes |
|---|---|---|
| **Spring Modulith version** | 2.0.6 | Compatible with Spring Boot 4.0.x |
| **Module detection strategy** | default | Direct sub-packages of main package; or `explicitly-annotated` |
| **Event persistence** | JPA | JPA (default), JDBC, MongoDB, or Neo4j |
| **Event completion mode** | UPDATE | UPDATE, DELETE, or ARCHIVE |
| **Docs output directory** | `target/spring-modulith-docs/` | Where Documenter writes C4 diagrams and canvases |

To configure this skill for your project, add a section like this to your `CLAUDE.md` or `AGENTS.md`:

```
## spring-boot-modulith
- Spring Modulith version: 2.0.6
- Module detection strategy: default
- Event persistence: JPA
- Event completion mode: UPDATE
```

---

## When to Use

- "Structure this Spring Boot app into logical modules"
- "Verify my application module dependencies"
- "Decouple modules using domain events"
- "Write an integration test for a single module"
- "Generate C4 component diagrams for my modules"
- "Set up event externalization to Kafka"
- "Run module-aware Flyway migrations"
- "Add Modulith Actuator endpoint"
- "Use the Moments API for time-based events"

---

## Core Concepts

### Application Modules

An application module is a unit of functionality consisting of:

- **Provided interface** — Public Spring beans and published events
- **Internal implementation** — Package-private or internal-package types
- **Required interface** — Dependencies on other modules' beans and events

### Module Detection

By default, each direct sub-package of the `@SpringBootApplication` class package is a module:

```
com.example.app
 ├─ Application.java          (@SpringBootApplication)
 ├─ inventory/                (module "inventory")
 │  ├─ InventoryManagement.java   (public API)
 │  └─ SomethingInternal.java     (package-private)
 └─ order/                    (module "order")
    ├─ OrderManagement.java
    └─ internal/
       └─ SomethingOrderInternal.java  (public but internal)
```

For advanced patterns (nested modules, open modules, explicit dependencies, named interfaces), see `references/module-fundamentals.md`.

---

## Instructions

Follow this workflow when handling Spring Modulith development requests:

### 1. Analyze the Request and Gather Context

**Identify the task type:**
- Module structure design (packages, dependencies, named interfaces)
- Structural verification (cycle detection, dependency rules)
- Event-driven communication (Event Publication Registry, externalization)
- Integration testing (@ApplicationModuleTest, Scenario API)
- Documentation generation (C4/UML diagrams, canvases)
- Runtime support (ApplicationModuleInitializer, Flyway migrations)
- Production features (Actuator, observability)

**Leverage available context:**
- Read existing package structure to understand the current module layout
- Check for existing `package-info.java` files
- Review current event handling approach

### 2. Load Relevant Reference Documentation

Based on the task type, reference the appropriate documentation:

- **Module structure design** -> `references/module-fundamentals.md`
  - Simple, advanced, nested, and open application modules
  - Named interfaces (@NamedInterface)
  - Explicit dependencies (@ApplicationModule.allowedDependencies)
  - @Modulithic customization
  - Custom module detection strategies

- **Structural verification** -> `references/verification.md`
  - Module-level cycle detection
  - API-only access enforcement
  - Custom verification options
  - jMolecules DDD/architecture rules
  - Handling violations

- **Event-driven communication** -> `references/event-driven-modules.md`
  - @ApplicationModuleListener
  - Event Publication Registry (lifecycle, staleness, resubmission)
  - Event externalization (Kafka, AMQP, JMS)
  - Programmatic externalization configuration
  - PublishedEvents / AssertablePublishedEvents

- **Integration testing** -> `references/integration-testing.md`
  - @ApplicationModuleTest bootstrap modes
  - MockitoBean for efferent dependencies
  - Scenario API (stimulus, expectation, verification)
  - Change-aware test execution (spring-modulith-junit)

- **Time-based events** -> `references/moments.md`
  - HourHasPassed, DayHasPassed, etc.
  - TimeMachine for integration testing
  - Granularity and locale configuration

- **Documentation generation** -> `references/documentation.md`
  - C4 and UML component diagrams (PlantUML)
  - Application Module Canvas
  - Aggregating document

- **Runtime and production** -> `references/runtime-and-production.md`
  - ApplicationModuleInitializer
  - Module-aware Flyway migrations
  - Modulith Actuator endpoint
  - Micrometer observability and tracing

### 3. Implement Following Spring Modulith Best Practices

**Module design:**
- Keep modules focused on a single domain concept
- Use events as the primary inter-module communication mechanism
- Prefer closed modules (default) over open modules
- Use named interfaces to expose SPI packages
- Declare explicit `allowedDependencies` to enforce boundaries

**Event-driven communication:**
- Use `@ApplicationModuleListener` instead of manual `@Async @TransactionalEventListener`
- Add the event publication registry starter for reliable delivery
- Choose completion mode based on operational needs
- Externalize events only when external systems need them
- Handle failed publications with resubmission

**Testing:**
- Prefer `STANDALONE` mode for focused module tests
- Use `Scenario` API for testing event-driven flows
- Mock cross-module bean dependencies with `@MockitoBean`
- Leverage change-aware test execution in CI

**Production:**
- Enable verification at startup in dev/test environments
- Expose the `modulith` Actuator endpoint
- Add observability for module interaction traces

### 4. Validate and Test

- Verify module structure with `ApplicationModules.of(…).verify()`
- Check for unintended circular dependencies
- Ensure event publications are properly persisted
- Verify externalization routing targets are correct
- Confirm integration tests pass in STANDALONE mode

---

## Bundled Resources

**references/** - Comprehensive Spring Modulith documentation loaded into context as needed

- **`references/module-fundamentals.md`** (~8k words)
  - Application module types (simple, advanced, nested, open)
  - Named interfaces and explicit dependencies
  - @Modulithic and custom detection strategies
  - Package-info.java examples

- **`references/verification.md`** (~5k words)
  - Structural verification (cycles, API access)
  - Custom VerificationOptions
  - jMolecules DDD/architectural rules
  - Violation handling

- **`references/event-driven-modules.md`** (~15k words)
  - @ApplicationModuleListener
  - Event Publication Registry lifecycle
  - Publication states and staleness
  - Event externalization (Kafka, AMQP, JMS)
  - Completed/Incomplete/FailedEventPublications

- **`references/integration-testing.md`** (~10k words)
  - @ApplicationModuleTest modes
  - Scenario API
  - Change-aware execution
  - Mockito integration

- **`references/moments.md`** (~4k words)
  - Passage of Time Events
  - TimeMachine
  - Configuration properties

- **`references/documentation.md`** (~6k words)
  - C4/UML component diagrams
  - Application Module Canvas
  - Aggregating document

- **`references/runtime-and-production.md`** (~8k words)
  - Runtime setup
  - ApplicationModuleInitializer
  - Module-aware Flyway migrations
  - Modulith Actuator
  - Observability and tracing

---

## Additional Notes

**Spring Modulith Version Compatibility:**
- Spring Modulith 2.0.6 targets Spring Boot 4.0.x
- Java 17+ baseline
- Use BOM for dependency management: `spring-modulith-bom:2.0.6`

**Common Pitfalls to Avoid:**
- Putting too many Spring beans in the module's base package (makes it hard to distinguish API vs internal)
- Forgetting to add `@ApplicationModule` to nested module packages
- Publishing domain events from entities without using the registry for reliability
- Expanding `@ApplicationModuleTest` scope instead of mocking cross-module dependencies
- Using open modules as a permanent solution (they're a migration aid)
