---
name: quarkus-modulith
description: >
  Expert guidance for building modular, multi-module Quarkus 3.36.0 applications.
  Use when designing multi-module Maven/Gradle layouts; splitting API vs implementation modules;
  enforcing CDI boundaries and preventing circular dependencies; integrating inter-module communication
  via Quarkus Event Bus (`@ConsumeEvent`) or Reactive Messaging; managing configuration per module
  (including `quarkus.config.locations`); enabling CDI bean discovery in library modules (Jandex);
  or testing modules in isolation with `@QuarkusTest` and `@QuarkusTestResource`.
  Do not use for Spring Modulith or Spring-specific modularity tooling.
---

# Quarkus Modulith / Modular Architecture Expert

## Overview

Quarkus does not provide a first-party “modulith” framework like Spring Modulith. In Quarkus 3.36.0,
modularity is primarily achieved by **project structure** + **dependency rules** + **clear boundaries**:

- Multi-module Maven/Gradle with **one runnable app module** and multiple library modules
- **API vs implementation split** per bounded context (`<module>-api` vs `<module>`)
- Enforced CDI boundaries (public interfaces + internal packages)
- Decoupled communication via **Event Bus** or **Reactive Messaging**
- Consistent configuration and testing strategy per module

## When to Use

- "Split my Quarkus app into bounded contexts / modules"
- "Create a multi-module Maven/Gradle structure with an app module"
- "Keep module boundaries: expose only public interfaces and events"
- "Use Event Bus for inter-module communication without direct coupling"
- "Test a single module in isolation with `@QuarkusTest`"
- "Load per-module config files with `quarkus.config.locations`"

## Instructions

### 1. Classify the Request

- **Project layout** — multi-module Maven/Gradle, app vs library modules, BOM management
- **Boundaries** — api/impl split, internal packages, dependency direction, avoid cycles
- **Inter-module communication** — Event Bus (`@ConsumeEvent`) vs messaging broker
- **Dev Services & config** — config source ordering, `quarkus.config.locations`, profiles
- **Testing** — per-module `@QuarkusTest`, `@QuarkusTestResource`, mocking inter-module dependencies

### 2. Load Relevant Reference Files

- **Project layout and boundaries** → `references/project-structure.md`
- **Event Bus communication** → `references/event-bus.md`
- **Module testing strategy** → `references/module-testing.md`

### 3. Apply Quarkus Modular Best Practices

- Keep **only one runnable module** (usually `app`) with the Quarkus packaging/tooling.
- Index CDI beans in library modules so Arc can discover them (Jandex for Maven multi-module).
- Prefer **API modules** for:
  - interfaces
  - DTOs
  - domain events
  - shared constants (addresses, channel names)
- Keep implementation beans under an `internal` package and expose only public APIs via interfaces.
- Prefer **events** (Event Bus / messaging) between modules over direct service injection if it creates cycles.

### 4. Validate Before Returning

- Check for **circular module dependencies** and break them (extract shared API, use events).
- Ensure internal types are not referenced from public APIs.
- Confirm CDI bean discovery for modules (indexing) is configured.
- Ensure config loading order is understood and deterministic (avoid surprise `application.properties` in deps unless intended).

## References

- **[project-structure.md](./references/project-structure.md)** — multi-module layout, api vs impl, BOM, indexing, config locations
- **[event-bus.md](./references/event-bus.md)** — `@ConsumeEvent`, send/publish/request patterns, blocking guidance
- **[module-testing.md](./references/module-testing.md)** — `@QuarkusTest` per module, test resources, mocking boundaries

## Related Skills

- **quarkus-messaging** — when module boundaries cross service/process boundaries (Kafka/AMQP) or you need DLQ/retries
- **quarkus-rest** — structuring REST endpoints per module and routing
- **quarkus-security** — securing admin and module endpoints, permissions, identity
