---
name: quarkus-rest
description: >
  Expert guidance for building REST APIs with Quarkus 3.36.0 using RESTEasy Reactive (Quarkus REST).
  Use when creating JAX-RS resource classes with @Path, @GET, @POST, @PUT, @DELETE, @PATCH;
  choosing between reactive (Uni/Multi) and imperative return types; implementing exception mappers
  with @ServerExceptionMapper; configuring ContainerRequestFilter/@ServerRequestFilter for
  cross-cutting concerns; consuming external APIs with REST Client Reactive (@RegisterRestClient);
  applying Bean Validation (@Valid); or documenting APIs with SmallRye OpenAPI.
  Do not use for GraphQL, gRPC, or non-Quarkus frameworks.
---

# Quarkus REST Expert

## Overview

Expert guidance for **Quarkus 3.36.0** REST APIs using **RESTEasy Reactive** (the `quarkus-rest` extension). RESTEasy Reactive is non-blocking by default, runs on Vert.x event loop, and supports both Mutiny reactive types and plain Java return types.

**Extension:** `io.quarkus:quarkus-rest` (JSON: add `io.quarkus:quarkus-rest-jackson`)

**Key Capabilities:**
- JAX-RS resource classes with `@Path`, `@GET`, `@POST`, `@PUT`, `@DELETE`, `@PATCH`
- Reactive (`Uni<T>`, `Multi<T>`) and imperative (plain POJO) return types
- Path parameters (`@PathParam`), query parameters (`@QueryParam`), headers (`@HeaderParam`)
- Content negotiation (`@Produces`, `@Consumes`, multiple media types)
- Exception handling with `@ServerExceptionMapper` and global `ExceptionMapper<T>`
- Request/response filters with `@ServerRequestFilter` / `@ServerResponseFilter`
- REST Client Reactive for outbound HTTP with `@RegisterRestClient`
- Bean Validation with `@Valid` and `@Validated`
- OpenAPI documentation via SmallRye OpenAPI (`quarkus-smallrye-openapi`)
- `RestResponse<T>` for fine-grained HTTP response control

## When to Use

**Resource creation:**
- "Create a CRUD REST endpoint for a Product entity"
- "Add a reactive GET endpoint returning Uni<List<Item>>"
- "How do I return 201 Created with a Location header?"

**Exception handling:**
- "Map a custom exception to a 404 response"
- "Return RFC 9457 Problem Details on validation errors"

**Filters & interceptors:**
- "Add a request filter to log all incoming requests"
- "Implement a response filter to add security headers"

**REST Client:**
- "Call an external payment API from my Quarkus service"
- "Configure timeout and retry for an outbound REST call"

**Validation & OpenAPI:**
- "Validate request body fields with Bean Validation"
- "Add OpenAPI documentation to my endpoints"

## Getting Started

```xml
<!-- pom.xml -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-rest</artifactId>
</dependency>
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-rest-jackson</artifactId>
</dependency>
```

```java
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import jakarta.enterprise.context.ApplicationScoped;
import io.smallrye.mutiny.Uni;

@Path("/products")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
@ApplicationScoped
public class ProductResource {

    @GET
    public Uni<List<Product>> list() {
        return productService.listAll();
    }

    @GET
    @Path("/{id}")
    public Uni<Product> get(@PathParam("id") Long id) {
        return productService.findById(id);
    }

    @POST
    public Uni<RestResponse<Product>> create(@Valid Product product) {
        return productService.persist(product)
            .map(p -> RestResponse.status(Response.Status.CREATED, p));
    }
}
```

## Instructions

### 1. Classify the Request

Map the user request to one or more categories:
- **Resource design** — @Path hierarchy, HTTP method selection, REST response codes
- **Reactive vs imperative** — Uni/Multi vs plain return type
- **Exception handling** — @ServerExceptionMapper, ExceptionMapper<T>, Problem Details
- **Filters** — @ServerRequestFilter, @ServerResponseFilter, ContainerRequestFilter
- **REST Client** — @RegisterRestClient, @RestClient, programmatic QuarkusRestClientBuilder
- **Validation** — @Valid on params/body, ConstraintViolationException handling
- **OpenAPI** — @Operation, @APIResponse, @Schema, SmallRye OpenAPI config

### 2. Load Relevant Reference Files

- **Resource routing and HTTP methods** → `references/resource-and-routing.md`
- **Exception handling and error responses** → `references/exception-handling.md`
- **Outbound HTTP calls** → `references/rest-client.md`
- **Filters and interceptors** → `references/filters-and-interceptors.md`
- **Validation and API docs** → `references/validation-and-openapi.md`

### 3. Apply RESTEasy Reactive Best Practices

- Always annotate resource classes with `@ApplicationScoped` (prevents proxy-per-request overhead)
- Prefer `Uni<T>` return types for endpoints that perform I/O — keeps the event loop free
- Use `Multi<T>` for streaming responses (Server-Sent Events or newline-delimited JSON)
- Use `RestResponse<T>` instead of `jakarta.ws.rs.core.Response` for type safety
- Keep resources thin — delegate business logic to `@ApplicationScoped` services
- Use `@ServerExceptionMapper` at the resource class level for scoped error handling, or a standalone `@Provider` class for global mappers
- For blocking operations inside a reactive endpoint, annotate the method with `@Blocking`

### 4. Validate Before Returning

- Check that `@PathParam` names match the `{placeholder}` in `@Path`
- Verify `@Produces`/`@Consumes` annotations match the actual serialization libraries present
- Ensure `@Valid` is on the parameter, not the method
- Confirm blocking calls are wrapped with `@Blocking` or moved to a worker thread
- Check REST Client `configKey` matches the property prefix in `application.properties`

## References

- **[resource-and-routing.md](./references/resource-and-routing.md)** — @Path, HTTP methods, path/query/header params, RestResponse, content negotiation, streaming
- **[exception-handling.md](./references/exception-handling.md)** — @ServerExceptionMapper, ExceptionMapper, Problem Details (RFC 9457), WebApplicationException hierarchy
- **[rest-client.md](./references/rest-client.md)** — @RegisterRestClient, @RestClient injection, Uni return types, config properties, QuarkusRestClientBuilder, TLS, timeout
- **[filters-and-interceptors.md](./references/filters-and-interceptors.md)** — @ServerRequestFilter, @ServerResponseFilter, ContainerRequestFilter, ContainerResponseFilter, ordering, suspend/resume
- **[validation-and-openapi.md](./references/validation-and-openapi.md)** — @Valid, @Validated, ConstraintViolationException, @Operation, @APIResponse, @Schema, SmallRye OpenAPI config

## Related Skills

- **quarkus-security** — Securing REST endpoints with OIDC/JWT and @RolesAllowed
- **quarkus-expert** — CDI Arc scopes, Dev Services, native build hints
- **quarkus-graphql** — GraphQL API alternative to REST
