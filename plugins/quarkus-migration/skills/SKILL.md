---
name: quarkus-migration
description: >
  Expert guidance for migrating Spring Boot applications to Quarkus 3.36.0.
  Use when planning a phased migration (dependency/BOM swap, annotation translation, configuration
  migration, persistence migration to Panache, security migration to OIDC/JWT/Quarkus Security, and
  testing migration to @QuarkusTest); mapping Spring annotations and concepts to Quarkus/CDI
  equivalents; migrating Spring Data (JPA/MongoDB/Redis) to Quarkus data access patterns; migrating
  Spring Security configuration (SecurityFilterChain, Resource Server, method security) to Quarkus
  Security; or translating Spring test patterns and Testcontainers usage to Quarkus Dev Services and
  Quarkus test utilities. Do not use for pure Spring Boot-only work.
---

# Quarkus Migration Expert

## Overview

Expert guidance for **migrating Spring Boot → Quarkus 3.36.0** (Jakarta EE 10 baseline). This skill focuses on an incremental, low-risk migration approach, translating Spring idioms to native Quarkus patterns:

- **Dependencies**: Spring starters → Quarkus extensions + `io.quarkus.platform:quarkus-bom:3.36.0`
- **DI & stereotypes**: Spring components → **CDI / Arc** (`jakarta.inject.Inject`, `@ApplicationScoped`)
- **Web**: Spring MVC → **Quarkus REST** (JAX-RS / RESTEasy Reactive)
- **Persistence**: Spring Data → **Panache** (Hibernate ORM Panache / MongoDB Panache) or native clients
- **Security**: Spring Security → **Quarkus Security** (OIDC/JWT, annotations, permission policies)
- **Testing**: Spring test annotations → `@QuarkusTest`, `@InjectMock`, Dev Services, `@QuarkusTestResource`

## When to Use

- "Migrate my Spring Boot app to Quarkus — what steps should I follow?"
- "What is the Quarkus/CDI equivalent of `@Service`, `@Autowired`, `@RestController`, `@ConfigurationProperties`?"
- "How do I migrate Spring Data JPA repositories to Panache?"
- "How do I migrate Spring Security `SecurityFilterChain` to Quarkus OIDC/JWT?"
- "How do I replace `@SpringBootTest` + `@MockBean` + Testcontainers with Quarkus testing?"

## Instructions

### 1. Classify the Request

Classify the user's request into one or more types:

- **Dependency/BOM migration**
- **Annotation translation (Spring → Quarkus/CDI)**
- **Configuration migration** (Spring properties/profiles → MicroProfile Config + `%dev/%test/%prod`)
- **Persistence migration** (Spring Data → Panache / Quarkus clients)
- **Security migration** (Spring Security → Quarkus Security, OIDC/JWT, method security)
- **Testing migration**
- **Phased migration planning** (incremental rollout / Strangler Fig)

### 2. Load Relevant Reference Files

- **Mapping Spring concepts/annotations** → `references/spring-to-quarkus-mapping.md`
- **Data access migration** → `references/data-migration.md`
- **Security migration** → `references/security-migration.md`
- **Testing migration** → `references/testing-migration.md`

### 3. Apply Migration Best Practices

- Prefer an **incremental migration**:
  - start with dependency swap + build/test green
  - migrate one vertical slice (one bounded context) at a time
  - keep a stable external contract (APIs/events) during transition
- For large apps, recommend **Strangler Fig**: run Spring Boot and Quarkus side-by-side behind a gateway/proxy and migrate endpoints/domain areas iteratively.
- If teams cannot migrate all Spring APIs immediately, mention Quarkus **Spring compatibility** extensions (`quarkus-spring-*`) as a temporary bridge, and strongly prefer migrating to native Quarkus APIs as the end state. (Always validate support status for the target Quarkus version.)

### 4. Validate Before Returning

- **Dependencies**: scan for lingering `org.springframework.*` dependencies and decide whether they are (a) removed, (b) replaced, or (c) explicitly covered by a compatibility extension.
- **DI**: ensure remaining `@Autowired` is migrated to `@Inject` (constructor injection preferred).
- **Jakarta namespaces**: ensure `jakarta.*` imports in Quarkus code (not `javax.*`).
- **Runtime model**: avoid assuming Spring-style runtime reflection; call out Quarkus build-time wiring and native-image implications when relevant.

## References

- **[spring-to-quarkus-mapping.md](./references/spring-to-quarkus-mapping.md)** — Spring → Quarkus/CDI mapping table (annotations, config, web, lifecycle)
- **[data-migration.md](./references/data-migration.md)** — Spring Data JPA/MongoDB/Redis → Panache / Quarkus RedisDataSource
- **[security-migration.md](./references/security-migration.md)** — Spring Security → Quarkus Security, OIDC/JWT, method security mapping
- **[testing-migration.md](./references/testing-migration.md)** — Spring tests → @QuarkusTest, @InjectMock, Dev Services, Testcontainers patterns

## Related Skills

- **quarkus-rest** — migrating Spring MVC controllers to JAX-RS resources
- **quarkus-security** — OIDC/JWT setup, roles/permissions, testing secured endpoints
- **quarkus-expert** — CDI Arc, configuration, Dev Services, native build hints
