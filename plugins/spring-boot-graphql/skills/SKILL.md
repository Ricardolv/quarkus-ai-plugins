---
name: spring-boot-graphql
description: Expert guidance for building GraphQL APIs with Spring Boot 4 using Spring for GraphQL. Use when designing GraphQL schemas; implementing annotated controllers with @QueryMapping, @MutationMapping, or @SubscriptionMapping; integrating Spring Data repositories with Querydsl or Query by Example; configuring HTTP/WebSocket/RSocket transports; applying Spring Security to GraphQL endpoints; creating GraphQL clients; writing tests with GraphQlTester; setting up GraphiQL; enabling observability with Micrometer; implementing batch loading with DataLoader; handling pagination with the Cursor Connection spec; or managing GraphQL exceptions. Follows Spring for GraphQL patterns and GraphQL best practices.
---

# Spring Boot GraphQL

## Overview

Expert guidance for building GraphQL APIs with **Spring Boot 4** and **Spring for GraphQL** (v2.0.3). Covers the full API lifecycle: schema design, annotated data fetchers, data integration, transports, security, client consumption, testing, observability, and production readiness.

**Key Capabilities:**
- GraphQL schema definition and type system
- Annotated controllers (@QueryMapping, @MutationMapping, @SubscriptionMapping, @BatchMapping)
- Data integration with Querydsl and Query by Example
- Transport configuration (HTTP, WebSocket, RSocket)
- Web and WebSocket interceptors
- Spring Security and method-level security
- GraphQL client with GraphQlClient (HTTP sync/non-blocking, WebSocket, RSocket)
- Testing with GraphQlTester
- Code generation
- GraphiQL IDE setup
- Observability with Micrometer
- Batch loading with DataLoader
- Pagination (Cursor Connections, scrolling, sorting)
- Exception handling and error resolution
- Transaction management

## When to Use

**Schema & Setup:**
- "Design a GraphQL schema for..."
- "Set up Spring for GraphQL with Spring Boot"
- "Configure schema files and type definitions"

**Controller Development:**
- "Create a @QueryMapping for..."
- "Implement a mutation with @MutationMapping"
- "Add a subscription with @SubscriptionMapping"
- "Batch load related entities with @BatchMapping"
- "Map nested fields with @SchemaMapping"

**Data Integration:**
- "Connect a Spring Data repository to GraphQL"
- "Use Querydsl with GraphQL for filtering"
- "Auto-register repositories with @GraphQlRepository"
- "Implement pagination with Cursor Connections"

**Security & Observability:**
- "Secure GraphQL with Spring Security"
- "Add metrics and tracing to GraphQL"
- "Set up GraphiQL for development"

**Client & Testing:**
- "Create a GraphQL client with HttpGraphQlClient"
- "Test GraphQL requests with GraphQlTester"
- "Write subscription tests with StepVerifier"

## Instructions

### 1. Analyze the Request

Identify the task type: schema design, controller implementation, data integration, transport configuration, security, client usage, testing, or observability.

### 2. Load Relevant Reference Documentation

- **Schema and setup** → `references/getting-started.md`
- **Controller development** → `references/annotated-controllers.md`
- **Data integration** → `references/data-integration.md`
- **Security and transports** → `references/security-and-transports.md`
- **Client** → `references/client.md`
- **Testing** → `references/testing.md`
- **Observability/GraphiQL** → `references/observability-and-graphiql.md`

### 3. Implement Following Best Practices

- Define schema in `.graphqls` files under `graphql/**`
- Use annotated controllers for data fetchers (not raw RuntimeWiring)
- Keep controllers thin; delegate business logic to services
- Use `@BatchMapping` for N+1 prevention in entity relationships
- Use `@GraphQlExceptionHandler` for centralized error handling
- Enable GraphiQL only in development
- Use HTTP transport for queries/mutations, WebSocket for subscriptions
- Apply method-level security (`@PreAuthorize`) on @QueryMapping methods
- Use `@Transactional` at the service layer for mutation atomicity
- Test through `GraphQlTester` (HttpGraphQlTester, ExecutionGraphQlServiceTester)

### 4. Validate

- Verify schema fields match controller method return types
- Check that batch loading handles keys with proper equals/hashCode
- Ensure subscription endpoints use WebSocket or SSE transport
- Confirm error types are mapped appropriately (BAD_REQUEST, NOT_FOUND, etc.)
- Verify pagination arguments (first/after, last/before) are handled correctly

## Bundled Resources

**`references/getting-started.md`** - Project setup, schema files, starter configuration, GraphQL Java runtime wiring, schema inspection, and properties reference.

**`references/annotated-controllers.md`** - @Controller, @QueryMapping, @MutationMapping, @SubscriptionMapping, @SchemaMapping, @BatchMapping, @Argument binding, validation, exception handling with @GraphQlExceptionHandler, interface mappings, namespacing, and local context.

**`references/data-integration.md`** - QuerydslDataFetcher, QueryByExampleDataFetcher, @GraphQlRepository auto-registration, projections, scrolling/keyset pagination, sort strategies, and transaction management patterns.

**`references/security-and-transports.md`** - HTTP/WebSocket/RSocket transport configuration, WebGraphQlInterceptor, WebSocketGraphQlInterceptor, request header interceptor, timeout interceptor, Spring Security integration, method security, and authentication interceptor.

**`references/client.md`** - HttpSyncGraphQlClient, HttpGraphQlClient, WebSocketGraphQlClient, RSocketGraphQlClient, request execution (retrieve/execute), subscriptions, client interceptors, DGS codegen, ArgumentValue support, and document sources.

**`references/testing.md`** - GraphQlTester contract, HttpGraphQlTester, WebSocketGraphQlTester, RSocketGraphQlTester, ExecutionGraphQlServiceTester, WebGraphQlTester, subscription testing, error filtering, document sources, and JsonPath assertions.

**`references/observability-and-graphiql.md`** - Micrometer observations for requests, data fetchers, and DataLoaders, GraphiQL stock page and custom build configuration, and connection type definition configurer.
