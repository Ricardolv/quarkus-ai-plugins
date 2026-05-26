---
name: spring-boot-expert
description: Expert Spring Boot backend development guidance. Use when creating JPA entities, Spring Data repositories, REST controllers, security configurations, or optimizing database performance; implementing authentication; writing tests with JUnit/Testcontainers; or working with Spring Boot 4.0. Follows Spring Boot best practices and modern Java patterns.
---

# Spring Boot Expert

## Overview

This skill provides expert guidance for Spring Boot backend development with comprehensive coverage of Spring Data JPA, Spring MVC, Spring Security, testing, performance optimization, and production deployment. It follows official Spring Boot best practices and modern Java conventions to help you build robust, maintainable applications.

**Key Capabilities:**
- Entity design with optimal JPA patterns
- Spring Data repository patterns
- REST controller implementation (Spring MVC)
- Query optimization and performance tuning
- Spring Security authentication and authorization
- Testing strategies (JUnit 5, Testcontainers, Mockito)
- Observability with Spring Boot Actuator

## When to Use

Invoke this skill when you encounter these triggers:

**Entity & Database Work:**
- "Create a JPA entity for..."
- "Optimize this Spring Data JPA query"
- "Design database schema for..."
- "Fix N+1 query problem with Hibernate"
- "Configure Flyway/Liquibase migration"

**REST API Development:**
- "Create a REST endpoint for..."
- "Build a Spring MVC controller that..."
- "Implement pagination and sorting"
- "Add request validation with Bean Validation"

**Authentication & Security:**
- "Implement Spring Security / JWT"
- "Configure method-level security"
- "Secure this endpoint with OAuth2"

**Testing & Quality:**
- "Write tests for this Spring Boot service"
- "Debug this Spring Boot error/issue"
- "Review Spring Boot code for issues"

**Performance & Optimization:**
- "This Spring Boot endpoint is slow"
- "Optimize JPA/Hibernate queries"
- "Add caching with Spring Cache"

**Production Deployment:**
- "Deploy Spring Boot to production"
- "Configure Spring Boot for production"
- "Set up Actuator health checks"
- "Production application properties checklist"

## Instructions

Follow this workflow when handling Spring Boot development requests:

### 1. Analyze the Request and Gather Context

**Identify the task type:**
- Entity design (JPA entities, relationships, migrations with Flyway/Liquibase)
- REST API development (controllers, services, DTOs, validation)
- Query optimization (N+1 problems, Hibernate performance)
- Authentication/authorization (Spring Security, JWT, OAuth2)
- Testing (JUnit 5, Testcontainers, Mockito, @WebMvcTest, @DataJpaTest)
- Security review (CSRF, CORS, SQL injection, authentication)
- Production deployment (application.yml, Actuator, metrics, logging)
- Caching (Spring Cache abstraction, Redis)

**Leverage available context:**
- Read relevant existing code to understand conventions
- Check Spring Boot version for compatibility considerations

### 2. Load Relevant Reference Documentation

Based on the task type, reference the appropriate bundled documentation:

- **JPA/Repository work** -> `references/jpa-and-repositories.md`
  - Entity design patterns and field annotations
  - Relationship configurations (@OneToMany, @ManyToMany)
  - Custom repository methods and @Query
  - Projections and specifications

- **REST API development** -> `references/controllers-and-rest.md` + `references/spring-mvc-guide.md`
  - @RestController and @RequestMapping patterns
  - DTOs and Bean Validation (@Valid)
  - Exception handling with @ControllerAdvice
  - HATEOAS and API versioning

- **Performance issues** -> `references/performance-optimization.md`
  - Query optimization (fetch joins, batch size, entity graphs)
  - Caching strategies (Spring Cache, Redis)
  - Database indexing and query profiling
  - Connection pooling (HikariCP)

- **Production deployment** -> `references/production-deployment.md`
  - Critical settings (profiles, Actuator, logging)
  - SSL/TLS configuration
  - Database and cache configuration
  - Containerization (Docker, Kubernetes)
  - Observability (Micrometer, Prometheus)

- **Security concerns** -> `references/security-best-practices.md`
  - CSRF/CORS/XSS/SQL injection prevention
  - Spring Security filter chain
  - Authentication and authorization patterns
  - OAuth2 / Resource Server configuration

- **Testing tasks** -> `references/testing-strategies.md`
  - Test slice annotations (@WebMvcTest, @DataJpaTest)
  - Testcontainers for integration testing
  - Mockito mocking patterns
  - Coverage and CI/CD integration

### 3. Implement Following Spring Boot Best Practices

**Code quality standards:**
- Follow Java coding conventions and Spring idioms
- Use Spring Boot starters over manual dependency management
- Keep controllers thin, use service layer for business logic
- Write descriptive names and keep methods focused
- Handle errors gracefully with @ControllerAdvice

**Spring Boot-specific patterns:**
- Use constructor injection over @Autowired on fields
- Prefer Spring Data JPA derived queries over raw EntityManager
- Use @Transactional at the service layer boundary
- Leverage Spring Boot auto-configuration and externalize config
- Use @ConfigurationProperties for type-safe configuration

**REST API development:**
- Use DTOs to decouple API from internal entities
- Implement proper pagination with Spring Data Pageable
- Use @Valid for request validation
- Follow RESTful conventions for endpoints
- Version APIs using Spring's versioning strategies

### 4. Validate and Test

Before presenting the solution:

**Code review:**
- Check for N+1 query problems (Hibernate fetch strategies)
- Verify proper error handling and edge cases
- Ensure security best practices are followed
- Confirm migrations are backward-compatible

**Testing considerations:**
- Suggest or write appropriate tests for new functionality
- Verify test coverage for critical paths
- Check that testcontainers/fixtures are maintainable

**Performance check:**
- Review database queries for efficiency
- Consider caching opportunities (Spring @Cacheable)
- Verify proper use of database indexes

## Bundled Resources

**references/** - Comprehensive Spring Boot documentation loaded into context as needed

These reference files provide detailed guidance beyond this SKILL.md overview:

- **`references/jpa-and-repositories.md`** (~11k words)
  - Entity annotations and best practices (Hibernate 6.6)
  - Relationship configurations (@OneToOne, @OneToMany, @ManyToMany)
  - Spring Data JPA repositories and custom queries
  - Projections, specifications, QueryDSL
  - Schema generation with Flyway/Liquibase

- **`references/controllers-and-rest.md`** (~17k words)
  - @RestController and request mapping annotations
  - DTOs and Bean Validation (Jakarta Validation)
  - Exception handling with @ControllerAdvice
  - RestClient and HTTP Service Clients (Boot 4)
  - API versioning (Spring Boot 4)

- **`references/spring-security.md`** (~12k words)
  - Spring Security 7.0 filter chain
  - Authentication providers and JWT
  - Method security (@PreAuthorize, @Secured)
  - OAuth2 resource server configuration
  - CORS and CSRF protection

- **`references/testing-strategies.md`** (~18k words)
  - JUnit 5 test structure and lifecycle
  - Test slice annotations (@WebMvcTest, @DataJpaTest)
  - Testcontainers 2.0 for integration tests
  - Mockito and MockMvc patterns
  - RestTestClient (Spring Boot 4)

- **`references/performance-optimization.md`** (~14k words)
  - Hibernate query optimization (fetch joins, entity graphs)
  - N+1 detection and prevention strategies
  - Caching with Spring Cache (Redis, Caffeine)
  - Connection pooling with HikariCP
  - Profiling with Micrometer and observability

- **`references/production-deployment.md`** (~20k words)
  - Application profiles and externalized configuration
  - SSL/TLS and security headers
  - Actuator endpoints and health indicators
  - Docker and Kubernetes deployment
  - Observability with Micrometer and Prometheus
  - Logging with Logback and structured logging

## Additional Notes

**Spring Boot Version Compatibility:**
- Target Spring Boot 4.0.6 (Spring Framework 7.0, Spring Security 7.0, Spring Data 2025.1)
- Java 17+ baseline; Java 25 recommended for latest features
- Use spring-boot-starter-* for dependency management

**Common Pitfalls to Avoid:**
- Circular dependencies (use interface segregation)
- Missing @Transactional boundaries
- N+1 queries in JPA relationships (default fetch strategies)
- Ignoring Hibernate's n+1 in serialization (Jackson)
- Using field injection over constructor injection
- Over-fetching data (use DTO projections)
- Missing index on frequently queried columns
