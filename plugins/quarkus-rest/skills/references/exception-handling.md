# Exception Handling — Quarkus REST (RESTEasy Reactive)

## @ServerExceptionMapper — Resource-Scoped Handler

Place inside the resource class to handle exceptions thrown by that resource only:

```java
import org.jboss.resteasy.reactive.server.ServerExceptionMapper;
import org.jboss.resteasy.reactive.RestResponse;
import jakarta.ws.rs.core.Response;

@Path("/cheeses/{cheese}")
@ApplicationScoped
public class CheeseResource {

    @ServerExceptionMapper
    public RestResponse<String> handle(UnknownCheeseException ex) {
        return RestResponse.status(Response.Status.NOT_FOUND, "Unknown cheese: " + ex.name);
    }

    @GET
    public String findCheese(@PathParam("cheese") String cheese) {
        return cheeseService.find(cheese);   // throws UnknownCheeseException if not found
    }
}
```

## Global ExceptionMapper — Provider-Based

Implement `ExceptionMapper<T>` and annotate with `@Provider` for application-wide handling:

```java
import jakarta.ws.rs.ext.ExceptionMapper;
import jakarta.ws.rs.ext.Provider;
import jakarta.ws.rs.core.Response;

@Provider
public class GlobalExceptionMapper implements ExceptionMapper<RuntimeException> {

    @Override
    public Response toResponse(RuntimeException exception) {
        return Response.status(500)
            .entity(Map.of("error", exception.getMessage()))
            .type(MediaType.APPLICATION_JSON)
            .build();
    }
}
```

## @UnwrapException — Controlling Unwrapping Strategy

```java
import org.jboss.resteasy.reactive.server.model.UnwrapException;
import org.jboss.resteasy.reactive.server.model.ExceptionUnwrapStrategy;

@UnwrapException(value = {WebApplicationException.class},
                 strategy = ExceptionUnwrapStrategy.UNWRAP_IF_NO_EXACT_MATCH)
public class Mappers {

    @ServerExceptionMapper
    public Response handleRuntime(RuntimeException ex) {
        return Response.status(500).build();
    }

    @ServerExceptionMapper
    public Response handleJson(JsonProcessingException ex) {
        return Response.status(400).entity("Invalid JSON").build();
    }
}
```

Strategies:
- `UNWRAP_IF_NO_EXACT_MATCH` — unwrap only when no exact mapper is found (recommended)
- `ALWAYS` — always unwrap before mapper lookup

## WebApplicationException Hierarchy

Quarkus RESTEasy Reactive maps JAX-RS exceptions automatically:

| Exception | Status |
|---|---|
| `BadRequestException` | 400 |
| `NotAuthorizedException` | 401 |
| `ForbiddenException` | 403 |
| `NotFoundException` | 404 |
| `NotAllowedException` | 405 |
| `NotAcceptableException` | 406 |
| `NotSupportedException` | 415 |
| `InternalServerErrorException` | 500 |
| `ServiceUnavailableException` | 503 |

```java
@GET
@Path("/{id}")
public Product get(@PathParam("id") Long id) {
    return repo.findById(id)
        .orElseThrow(() -> new NotFoundException("Product " + id + " not found"));
}
```

## Problem Details — RFC 9457

Enable Quarkus built-in Problem Details support:

```properties
# application.properties
quarkus.rest.problem-details.enabled=true
```

With this enabled, `WebApplicationException` subclasses are automatically serialized as:

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "Product 42 not found",
  "instance": "/products/42"
}
```

For custom Problem Details:

```java
import org.jboss.resteasy.reactive.RestResponse;

@ServerExceptionMapper
public RestResponse<Map<String, Object>> handleDomain(DomainException ex) {
    return RestResponse.status(
        Response.Status.UNPROCESSABLE_ENTITY,
        Map.of(
            "type",   "https://example.com/errors/domain-error",
            "title",  "Domain Constraint Violation",
            "status", 422,
            "detail", ex.getMessage()
        )
    );
}
```

## Validation Exception Handling

`ConstraintViolationException` is thrown automatically when `@Valid` fails:

```java
@Provider
public class ValidationExceptionMapper implements ExceptionMapper<ConstraintViolationException> {

    @Override
    public Response toResponse(ConstraintViolationException ex) {
        List<Map<String, String>> errors = ex.getConstraintViolations().stream()
            .map(cv -> Map.of(
                "field",   cv.getPropertyPath().toString(),
                "message", cv.getMessage()
            ))
            .toList();
        return Response.status(400)
            .entity(Map.of("errors", errors))
            .type(MediaType.APPLICATION_JSON)
            .build();
    }
}
```

## Reactive Exception Handling

In Uni pipelines, wrap failures explicitly:

```java
@GET
@Path("/{id}")
public Uni<Product> get(@PathParam("id") Long id) {
    return productService.findById(id)
        .onItem().ifNull().failWith(() -> new NotFoundException("Product " + id));
}
```

## Priority / Ordering

When multiple mappers could match, the most specific type wins. Use `@Priority` for tie-breaking:

```java
@Provider
@Priority(1)   // lower value = higher priority
public class SpecificExceptionMapper implements ExceptionMapper<SpecificException> { ... }
```
