---
name: spring-boot-rest-expert
description: >
  Expert guidance for Spring MVC REST API development in Spring Boot 4.
  Use when selecting between @RestController, @Controller, functional endpoints, or WebFlux;
  tracing request-to-response lifecycle; designing exception handling with @ControllerAdvice;
  implementing API versioning (Spring Boot 4); using RestClient or HTTP Service Clients;
  configuring content negotiation, validation, or HATEOAS.
  Do not use for GraphQL, non-Spring frameworks, or frontend concerns.
---

# Spring Boot REST Expert

## Instructions

### 1. Classify the Request

Map the user request to one or more categories:
- **Controller selection** (@RestController vs @Controller vs functional endpoints vs WebFlux)
- **Lifecycle tracing** (filter → interceptor → controller advice → handler → response)
- **Exception handling** (@ControllerAdvice, ProblemDetail, exception hierarchy)
- **API versioning** (URL path, header, content negotiation, Spring Boot 4 built-in)
- **HTTP clients** (RestClient vs WebClient vs RestTemplate vs HTTP Service Clients)
- **Validation** (@Valid, @Validated, custom validators, groups)
- **Content negotiation** (JSON, XML, custom media types)
- **HATEOAS** (EntityModel, CollectionModel, Link, RepresentationModelAssembler)

### 2. Read the Reference File(s)

Load the minimum needed context:
- `references/controller-selection-matrix.md` for controller pattern choice
- `references/lifecycle-and-handlers.md` for request lifecycle and handler method patterns
- `references/exception-handling.md` for @ControllerAdvice and ProblemDetail
- `references/api-versioning.md` for Spring Boot 4 API versioning
- `references/http-clients.md` for RestClient and HTTP Service Clients

### 3. Choose the Minimal Implementation

- Prefer @RestController for JSON APIs over @Controller + @ResponseBody
- Use ProblemDetail (RFC 9457) for standardized error responses
- Use constructor injection with record DTOs for immutable request/response models
- Keep controllers thin — delegate business logic to services
- Use RestClient for new HTTP client code (Spring Boot 4 replaces RestTemplate)

### 4. Produce an Answer Grounded in Spring MVC Flow

Return:
- Recommended controller pattern
- Handler method signature and annotations
- Error handling strategy
- Concise code skeleton
- Risks and tests to add

### 5. Validate Before Finalizing

Check for common regressions:
- Accidentally bypassing security or validation hooks
- Mixing WebFlux and Servlet stack
- Leaking entity objects through the API (always use DTOs)
- Missing @ResponseStatus on exception handlers
- Forgetting content negotiation configuration

## Error Handling

1. If the user cannot provide the Spring Boot version, default to 4.0.x patterns and mark assumptions.
2. When multiple patterns appear valid, recommend the simplest approach first and explain tradeoffs.

## Output Rules

- Cite exact annotation names and Spring class names
- State assumptions when Spring Boot version is unknown
- Keep responses focused on Spring MVC internals and actionable code changes
