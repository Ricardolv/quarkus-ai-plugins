---
name: quarkus-expert
description: >
  General Quarkus 3.x expertise across the full framework. Use when selecting Quarkus extensions;
  working with CDI Arc (scopes, qualifiers, interceptors, CDI events, Instance<T>);
  configuring applications with MicroProfile Config and @ConfigMapping; using Dev Services
  (automatic Testcontainers for dev/test); building native executables with GraalVM and
  @RegisterForReflection; writing tests with @QuarkusTest, @InjectMock, @TestProfile, and
  @QuarkusIntegrationTest; or answering general Quarkus architecture and best-practice questions.
  Also use for cross-cutting concerns that span multiple Quarkus skills (config, CDI, observability).
  Do not use for domain-specific skills that have dedicated plugins (REST, batch, messaging, security).
---

# Quarkus Expert

## Overview

General expertise for **Quarkus 3.x** — the Kubernetes-native Java framework built on Vert.x, Netty, and GraalVM. Quarkus unifies reactive and imperative programming, performs most framework wiring at **build time** (via Jandex and the Quarkus build system), and ships Dev Services for zero-config local development.

**Key pillars covered by this skill:**
- **CDI Arc** — build-time CDI, scopes, qualifiers, interceptors, decorators, CDI events
- **Configuration** — MicroProfile Config, `@ConfigProperty`, `@ConfigMapping`, profiles, config sources
- **Dev Services** — automatic Testcontainers for databases, Kafka, Keycloak, Redis, and more
- **Native build** — GraalVM native compilation, reflection registration, resource inclusion
- **Testing** — `@QuarkusTest`, `@QuarkusIntegrationTest`, `@InjectMock`, `@TestProfile`, `@TestTransaction`

**Quarkus version:** 3.x (Jakarta EE 10, `jakarta.*` packages)

## When to Use

**Extension selection & architecture:**
- "Which Quarkus extension should I use for X?"
- "How do I structure a multi-module Quarkus project?"
- "What is the difference between imperative and reactive in Quarkus?"

**CDI & dependency injection:**
- "What scope should I use for a stateless service?"
- "How do I create a custom CDI qualifier?"
- "How do I fire and observe CDI events?"
- "Why is my bean being removed at build time?"

**Configuration:**
- "How do I inject a config property as a list?"
- "How do I create a typed config interface with @ConfigMapping?"
- "How do I override config for tests?"

**Dev Services:**
- "Why is Quarkus starting a container automatically in dev mode?"
- "How do I pin the PostgreSQL Dev Services image to version 16?"
- "How do I share a Dev Services container across projects?"

**Native compilation:**
- "How do I build a native executable?"
- "Getting ClassNotFoundException at native runtime — how do I fix it?"
- "How do I include a JSON resource file in the native image?"

**Testing:**
- "How do I mock a CDI bean in a @QuarkusTest?"
- "How do I run tests against the packaged native binary?"
- "How do I isolate config for a single test class?"

## Getting Started

```xml
<!-- Core BOM — manages all Quarkus extension versions -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.quarkus.platform</groupId>
      <artifactId>quarkus-bom</artifactId>
      <version>3.15.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<!-- Testing -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-junit5</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-junit5-mockito</artifactId>
  <scope>test</scope>
</dependency>
```

```java
// Minimal CDI service — the most common Quarkus building block
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@ApplicationScoped
public class GreetingService {

    @ConfigProperty(name = "greeting.message", defaultValue = "Hello")
    String message;

    public String greet(String name) {
        return message + ", " + name + "!";
    }
}
```

## Instructions

### 1. Classify the Request

Map the user request to one or more areas:
- **CDI & beans** — scopes, qualifiers, interceptors, decorators, events, build-time removal
- **Configuration** — @ConfigProperty, @ConfigMapping, profiles, config source priority
- **Dev Services** — automatic containers, image overrides, shared services, disabling
- **Native build** — @RegisterForReflection, resources, proxy registration, build commands
- **Testing** — @QuarkusTest, @QuarkusIntegrationTest, @InjectMock, @TestProfile, @TestTransaction

### 2. Load Relevant Reference Files

- **CDI scopes, qualifiers, interceptors, events** → `references/cdi-arc.md`
- **MicroProfile Config, @ConfigMapping, profiles** → `references/configuration.md`
- **Automatic containers in dev/test** → `references/dev-services.md`
- **GraalVM native compilation** → `references/native-build.md`
- **@QuarkusTest, mocking, profiles** → `references/testing.md`

### 3. Apply Quarkus Best Practices

- Prefer `@ApplicationScoped` for stateless services — it uses a proxy and is safe for injection everywhere
- Use `@Singleton` only when you explicitly need no proxy (slightly faster, but cannot be mocked with `@InjectMock`)
- Keep business logic in `@ApplicationScoped` services; keep REST resources and CLI commands thin
- Use `@ConfigMapping` for groups of related config properties instead of many `@ConfigProperty` fields
- Let Dev Services handle containers in dev/test — only configure JDBC URLs for production
- Register third-party classes for reflection with `@RegisterForReflection(targets = {...})` on any source class
- Write `@QuarkusTest` for integration-level tests; use `@InjectMock` sparingly to avoid over-mocking

### 4. Validate Before Returning

- Confirm `jakarta.*` imports (not `javax.*`) for Jakarta EE APIs
- Verify CDI scope matches the intended lifecycle and proxy requirements
- Check that `@ConfigMapping` prefix matches the property key prefix in `application.properties`
- Ensure `@RegisterForReflection` is present for any class accessed via reflection in native mode
- Confirm test annotations come from `io.quarkus.test.junit` (not plain JUnit 5)

## References

- **[cdi-arc.md](./references/cdi-arc.md)** — Scopes, @Inject, @Qualifier, @Produces, @Interceptor, @Decorator, CDI events, @Unremovable, Instance<T>, build-time wiring
- **[configuration.md](./references/configuration.md)** — @ConfigProperty, @ConfigMapping, config profiles, config source priority, SmallRye Config extensions, runtime vs build-time properties
- **[dev-services.md](./references/dev-services.md)** — Automatic Testcontainers for databases/Kafka/Keycloak/Redis, image overrides, shared services, port fixation, disabling Dev Services
- **[native-build.md](./references/native-build.md)** — Native build commands, @RegisterForReflection, resource inclusion, @RegisterForProxy, native tests, container image build
- **[testing.md](./references/testing.md)** — @QuarkusTest, @QuarkusIntegrationTest, RestAssured, @InjectMock, @TestProfile, @TestTransaction, reactive test patterns

## Related Skills

- **quarkus-rest** — REST APIs with RESTEasy Reactive, JAX-RS resources, REST Client
- **quarkus-batch** — Jakarta Batch jobs with JBeret, ItemReader/ItemWriter/ItemProcessor
- **quarkus-security** — OIDC, JWT, @RolesAllowed, Keycloak integration
- **quarkus-messaging** — Reactive Messaging with Kafka/AMQP via SmallRye
