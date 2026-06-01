---
name: quarkus-graphql
description: >
  Expert guidance for building GraphQL APIs with Quarkus 3.36.0 using SmallRye GraphQL.
  Use when creating GraphQL API classes with @GraphQLApi; defining queries and mutations
  with @Query and @Mutation; implementing subscriptions with @Subscription returning Multi<T>;
  preventing N+1 with @Source batch resolvers; consuming GraphQL services with the
  typesafe @GraphQLClientApi client; configuring custom scalars with @Scalar; handling
  GraphQL errors with GraphQLException and ExceptionHandler; applying Bean Validation
  constraints on GraphQL inputs; or testing GraphQL endpoints with @QuarkusTest and
  RestAssured. Reactive-first (Uni/Multi) where applicable.
  Do not use for REST, gRPC, or non-Quarkus frameworks.
---

# Quarkus GraphQL Expert

## Overview

Expert guidance for **Quarkus 3.36.0** GraphQL APIs using **SmallRye GraphQL** (the `quarkus-smallrye-graphql` extension). SmallRye GraphQL is annotation-driven, CDI-integrated, and supports both reactive (Uni/Multi) and blocking resolvers.

**Extension:** `io.quarkus:quarkus-smallrye-graphql`

**Key Capabilities:**
- `@GraphQLApi` CDI beans as the entry point for all GraphQL operations
- `@Query`, `@Mutation`, and `@Subscription` method annotations
- Reactive return types: `Uni<T>`, `Multi<T>` (SmallRye Mutiny)
- `@Source` annotation for batch N+1 prevention
- `@Blocking` for resolvers that perform blocking I/O
- Custom scalars via `@Scalar` and `ScalarCoercing<T,S>`
- `@Input` for dedicated input types; `@Name` and `@Description` for schema control
- GraphQL subscriptions over WebSocket or SSE
- Typesafe GraphQL client with `@GraphQLClientApi`
- Dynamic `DynamicGraphQLClient` for runtime-composed queries
- GraphQL error handling: `GraphQLException`, `@ErrorCode`, `ExceptionHandler`
- Bean Validation constraints (`@NotNull`, `@Size`) auto-converted to GraphQL errors
- GraphiQL UI at `/q/graphql-ui` in dev mode
- Schema introspection endpoint at `/graphql/schema.graphql`

## When to Use

**Server API:**
- "Create a GraphQL API for a Book/Author domain with queries and mutations"
- "Add a reactive @Query returning Uni<List<Book>>"
- "How do I prevent N+1 queries for author fields on a book list?"

**Subscriptions:**
- "Stream real-time price updates to clients via GraphQL subscriptions"
- "How do I broadcast events to all connected WebSocket clients?"

**Error handling:**
- "Return a partial GraphQL response with errors for some items"
- "Map a domain exception to a GraphQL error with a custom error code"

**GraphQL client:**
- "Call an external GraphQL API from my Quarkus service"
- "How do I use the typesafe GraphQL client with Uni return types?"

**Testing:**
- "Write a @QuarkusTest for my GraphQL query endpoint"
- "How do I test a GraphQL mutation with variables?"

## Getting Started

```xml
<!-- pom.xml -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-graphql</artifactId>
</dependency>
```

```java
import org.eclipse.microprofile.graphql.GraphQLApi;
import org.eclipse.microprofile.graphql.Query;
import org.eclipse.microprofile.graphql.Mutation;
import jakarta.inject.Inject;
import io.smallrye.mutiny.Uni;
import java.util.List;

@GraphQLApi
public class BookApi {

    @Inject
    BookService bookService;

    @Query("books")
    public Uni<List<Book>> getAllBooks() {
        return bookService.listAll();
    }

    @Query("bookById")
    public Uni<Book> getBook(Long id) {
        return bookService.findById(id);
    }

    @Mutation
    public Uni<Book> createBook(Book book) {
        return bookService.persist(book);
    }
}
```

## Instructions

### 1. Classify the Request

Map the user request to one or more categories:
- **Server API** — @GraphQLApi, @Query, @Mutation, input types, custom scalars, @Source, schema customization
- **Subscriptions** — @Subscription, Multi<T>, WebSocket/SSE transport, broadcast patterns
- **Error handling** — GraphQLException, @ErrorCode, ExceptionHandler, Bean Validation errors
- **GraphQL client** — @GraphQLClientApi, DynamicGraphQLClient, config properties
- **Testing** — @QuarkusTest, RestAssured POST to /graphql, subscription WebSocket tests

### 2. Load Relevant Reference Files

- **@GraphQLApi, @Query, @Mutation, @Source, custom scalars** → `references/server-api.md`
- **@Subscription, Multi<T>, WebSocket/SSE** → `references/subscriptions.md`
- **GraphQLException, @ErrorCode, ExceptionHandler, error config** → `references/error-handling.md`
- **@GraphQLClientApi, DynamicGraphQLClient** → `references/graphql-client.md`
- **@QuarkusTest, RestAssured, subscription tests** → `references/testing.md`

### 3. Apply SmallRye GraphQL Best Practices

- Annotate `@GraphQLApi` classes without an explicit CDI scope — SmallRye registers them as `@ApplicationScoped` automatically
- Prefer `Uni<T>` return types on queries and mutations that perform I/O to keep the event loop free
- Use `@Blocking` only when a resolver calls blocking APIs (e.g., JDBC without Panache reactive); never annotate reactive `Uni`-returning methods with `@Blocking`
- Use `@Source` for child fields to avoid N+1 — SmallRye batches all parent objects into a single resolver call
- Keep `@GraphQLApi` classes thin; delegate business logic to `@ApplicationScoped` services
- Use `@Name` to decouple Java method/field names from the GraphQL schema
- Throw `GraphQLException` (not `RuntimeException`) for client-visible errors; use `@ErrorCode` to let clients distinguish error types
- Use `@Input` on POJOs that are only used as GraphQL input arguments to prevent them from appearing as output types

### 4. Validate Before Returning

- Confirm `@GraphQLApi` is present — without it, `@Query` and `@Mutation` methods are ignored
- Verify `@Subscription` methods return `Multi<T>`, not `Uni<T>` or `List<T>`
- Check that `@Source` resolver method signature places the parent type as the first parameter
- Ensure `@Blocking` is not combined with reactive `Uni`/`Multi` return types
- Confirm `@GraphQLClientApi(configKey="…")` matches the property key in `application.properties`
- Check that input POJOs do not have conflicting output type registrations (use `@Input` when needed)

## References

- **[server-api.md](./references/server-api.md)** — @GraphQLApi, @Query, @Mutation, @Source N+1 batching, custom scalars, @Blocking, @Name, @Description, schema endpoints
- **[subscriptions.md](./references/subscriptions.md)** — @Subscription, Multi<T>, WebSocket/SSE transport, broadcast patterns, connection auth
- **[error-handling.md](./references/error-handling.md)** — GraphQLException, @ErrorCode, ExceptionHandler, partial results, Bean Validation errors, prod config
- **[graphql-client.md](./references/graphql-client.md)** — @GraphQLClientApi, DynamicGraphQLClient, config properties, Uni/Multi return types, testing
- **[testing.md](./references/testing.md)** — @QuarkusTest + RestAssured, query/mutation/error test patterns, subscription WebSocket testing, @InjectMock

## Related Skills

- **quarkus-rest** — REST API alternative to GraphQL
- **quarkus-expert** — CDI Arc scopes, Dev Services, native build hints
- **quarkus-security** — Securing GraphQL endpoints with OIDC/JWT and @RolesAllowed
