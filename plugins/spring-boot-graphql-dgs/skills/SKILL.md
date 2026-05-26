---
name: spring-boot-graphql-dgs
description: Expert guidance for building GraphQL services with Spring Boot and Netflix DGS Framework. Use when creating GraphQL schemas and data fetchers with @DgsComponent/@DgsQuery/@DgsMutation; implementing child datafetchers for N+1 prevention; configuring DGS code generation from .graphqls schemas; writing query/mutation tests with DgsQueryExecutor; setting up federation with @DgsEntityFetcher; implementing data loaders for batching; configuring custom scalars and extended validation; enabling DGS Micrometer metrics; or handling errors with @ControllerAdvice. Follows DGS Framework conventions.
---

# Spring Boot GraphQL DGS

## Overview

Expert guidance for building GraphQL services with **Spring Boot 4** and the **Netflix DGS (Domain Graph Service) Framework**. DGS provides an annotation-based programming model for schema-first GraphQL development, with built-in support for federation, data loaders, code generation, and observability.

The DGS Framework is built on top of Spring for GraphQL and is maintained by Netflix.

**Key Capabilities:**
- Schema-first development with `.graphqls` files
- `@DgsComponent`, `@DgsQuery`, `@DgsMutation`, `@DgsSubscription` annotations
- `@DgsData` for field-level data fetchers with parent type support
- Child datafetchers for selective field resolution
- Code generation from schema (Java/Kotlin types, DgsConstants, Query API)
- Data loaders for N+1 problem prevention
- Federation support with `@DgsEntityFetcher` and `@key` directive
- Error handling with `@ControllerAdvice` and `DataFetcherExceptionHandler`
- DGS Micrometer metrics (`gql.query`, `gql.resolver`, `gql.dataLoader`)
- GraphiQL query editor (built-in)
- Extended scalars and validation
- Subscriptions, file uploads, security, and relay pagination

## When to Use

**Setup & Configuration:**
- "Create a new GraphQL service with Spring Boot and DGS"
- "Configure DGS schema locations, GraphiQL, or introspection"
- "Set up DGS with Spring Web or WebFlux"

**Data Fetching:**
- "Implement a @DgsQuery data fetcher for a GraphQL query"
- "Create child datafetchers with @DgsData for specific fields"
- "Use @InputArgument to get query parameters"
- "Access HTTP headers with @RequestHeader in data fetchers"

**Code Generation:**
- "Set up DGS Gradle code generation from schema files"
- "Generate Java types, DgsConstants, and Query API"
- "Configure type mappings for existing Java classes"

**Testing:**
- "Write unit tests for DGS data fetchers with DgsQueryExecutor"
- "Mock external services in DGS tests"
- "Test exceptions and error handling"

**Federation:**
- "Define a federated type with @key"
- "Implement @DgsEntityFetcher for _entities queries"
- "Extend types across DGS services"

**Data Loaders:**
- "Implement a BatchLoader to solve N+1 problems"
- "Use MappedBatchLoader for optional keys"
- "Configure dispatch predicates and ticker mode"

**Advanced:**
- "Add custom scalars and extended validation"
- "Enable DGS Micrometer metrics"
- "Handle GraphQL errors with @ControllerAdvice"
- "Implement subscriptions and file uploads"
- "Set up relay pagination"

## Instructions

### 1. Analyze the Request

Identify the task type: schema design, data fetcher implementation, code generation, testing, federation, data loaders, error handling, or advanced features.

### 2. Load Relevant Reference Documentation

- **Setup, configuration, and mutations** → `references/getting-started.md`
- **Data fetching (queries, child fetchers, input arguments)** → `references/data-fetching.md`
- **Code from schema generation** → `references/code-generation.md`
- **Testing and error handling** → `references/testing-and-error-handling.md`
- **Advanced topics (federation, data loaders, metrics, subscriptions)** → `references/advanced-topics.md`

### 3. Implement Following Best Practices

- Use schema-first approach: design `.graphqls` before writing data fetchers
- Prefer `@DgsQuery`/`@DgsMutation` shorthands over `@DgsData` for root fields
- Use child datafetchers for expensive fields that shouldn't always be resolved
- Always use DGS Code Generation for type safety and compile-time checks
- Use data loaders with `@DgsDataLoader` to prevent N+1 queries
- Use `DgsDataFetchingEnvironment` for type-safe data loader access
- Implement `@DgsEntityFetcher` for federated types
- Keep data fetchers focused; delegate business logic to services
- Use `@InputArgument` for input type conversion
- Configure `dgs.graphql.dataloader.ticker-mode-enabled=true` for chained data loaders
- Enable `dgs.graphql.preparsed-document-provider.enabled=true` for operation caching

### 4. Validate

- Verify schema files are in `src/main/resources/schema/`
- Check `@DgsData` parentType and field match schema definitions
- Ensure data loaders return `CompletableFuture` for batching
- Verify federation `@key` directives match across DGS services
- Confirm code generation output is on the classpath (build/generated)
- Test with `DgsQueryExecutor` for unit-level coverage
- Validate GraphiQL is accessible at `/graphiql`
- Check `gql.*` metrics are emitted when micrometer is enabled

## Bundled Resources

**`references/getting-started.md`** - Project setup with BOM, starter dependencies (dgs-starter, spring-boot-starter-web), schema files, @DgsComponent/@DgsQuery/@DgsMutation annotations, GraphiQL, configuration properties, and mutations with @InputArgument.

**`references/data-fetching.md`** - @DgsData annotation with parentType/field, @DgsQuery/@DgsMutation/@DgsSubscription shorthands, child datafetchers, @InputArgument with types, @RequestHeader/@RequestParam/@CookieValue, DgsDataFetchingEnvironment, DgsRequestData, custom context with DgsCustomContextBuilder, and @DgsData.List for multiple field resolution.

**`references/code-generation.md`** - Gradle codegen plugin setup, generated types (POJOs, DgsConstants, Query API), type mappings, Client API generation with GraphQLQueryRequest and projections, JSpecify null-safety annotations, sparse updates with trackInputFieldSet, custom annotations with @annotate directive, and codegen configuration reference.

**`references/testing-and-error-handling.md`** - DgsQueryExecutor testing, @EnableDgsTest test slice, JSON path extraction, mocking services with @MockBean, building queries with GraphQLQueryRequest, testing with MockMvc/HttpGraphQlTester, GraphQL error specification, @ControllerAdvice with @GraphQlExceptionHandler, DataFetcherExceptionHandler, and SubscriptionExceptionResolver.

**`references/advanced-topics.md`** - Federation (@key, @extends, @external, @DgsEntityFetcher), data loaders (@DgsDataLoader, BatchLoader, MappedBatchLoader, dispatch predicates, ticker mode), Micrometer metrics (gql.query, gql.resolver, gql.dataLoader), extended scalars and validation, subscriptions, file uploads, security, relay pagination, custom directives, operation caching, and virtual threads.
