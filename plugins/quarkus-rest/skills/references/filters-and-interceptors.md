# Filters and Interceptors — Quarkus REST (RESTEasy Reactive)

Quarkus REST provides two filter APIs:
- **RESTEasy Reactive annotations** (`@ServerRequestFilter` / `@ServerResponseFilter`) — simpler, CDI-friendly
- **JAX-RS standard** (`ContainerRequestFilter` / `ContainerResponseFilter`) — portable across JAX-RS implementations

## @ServerRequestFilter — Inbound Requests

```java
import org.jboss.resteasy.reactive.server.ServerRequestFilter;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.ws.rs.container.ContainerRequestContext;
import java.util.Optional;

@ApplicationScoped
public class RequestLoggingFilter {

    @ServerRequestFilter
    public void logRequest(ContainerRequestContext ctx) {
        System.out.println("→ " + ctx.getMethod() + " " + ctx.getUriInfo().getPath());
    }
}
```

### Aborting a Request (Authentication / Rate Limiting)

```java
@ApplicationScoped
public class ApiKeyFilter {

    @ServerRequestFilter
    public Optional<RestResponse<Void>> checkApiKey(ContainerRequestContext ctx) {
        String key = ctx.getHeaderString("X-Api-Key");
        if (!isValid(key)) {
            return Optional.of(RestResponse.status(401));  // abort with 401
        }
        return Optional.empty();    // continue chain
    }
}
```

Returning `Optional<RestResponse<T>>`:
- `Optional.empty()` → continue to next filter / resource
- `Optional.of(response)` → abort and return that response immediately

### Reactive Filter (Uni)

```java
@ApplicationScoped
public class AsyncAuthFilter {

    @Inject TokenValidator tokenValidator;

    @ServerRequestFilter
    public Uni<Optional<RestResponse<Void>>> validateToken(ContainerRequestContext ctx) {
        String token = ctx.getHeaderString("Authorization");
        return tokenValidator.validate(token)
            .map(valid -> valid ? Optional.empty()
                                : Optional.of(RestResponse.status(Response.Status.UNAUTHORIZED)));
    }
}
```

## @ServerResponseFilter — Outbound Responses

```java
import org.jboss.resteasy.reactive.server.ServerResponseFilter;
import jakarta.ws.rs.container.ContainerResponseContext;

@ApplicationScoped
public class SecurityHeadersFilter {

    @ServerResponseFilter
    public void addSecurityHeaders(ContainerResponseContext ctx) {
        ctx.getHeaders().add("X-Content-Type-Options", "nosniff");
        ctx.getHeaders().add("X-Frame-Options", "DENY");
        ctx.getHeaders().add("Referrer-Policy", "strict-origin-when-cross-origin");
    }
}
```

## JAX-RS Standard ContainerRequestFilter / ContainerResponseFilter

```java
import jakarta.ws.rs.container.ContainerRequestFilter;
import jakarta.ws.rs.container.ContainerRequestContext;
import jakarta.ws.rs.ext.Provider;

@Provider
@Priority(Priorities.AUTHENTICATION)
public class JwtAuthFilter implements ContainerRequestFilter {

    @Override
    public void filter(ContainerRequestContext requestContext) {
        String auth = requestContext.getHeaderString("Authorization");
        if (auth == null || !auth.startsWith("Bearer ")) {
            requestContext.abortWith(Response.status(401).build());
        }
        // validate token ...
    }
}
```

```java
import jakarta.ws.rs.container.ContainerResponseFilter;
import jakarta.ws.rs.container.ContainerResponseContext;
import jakarta.ws.rs.ext.Provider;

@Provider
public class CorsFilter implements ContainerResponseFilter {

    @Override
    public void filter(ContainerRequestContext req, ContainerResponseContext res) {
        res.getHeaders().add("Access-Control-Allow-Origin", "*");
    }
}
```

## Filter Ordering / Priority

Filters run in priority order (lower value = earlier):

```java
import jakarta.annotation.Priority;

@ApplicationScoped
public class Filters {

    @ServerRequestFilter(priority = 100)   // runs first (lower = higher priority)
    public void correlationId(ContainerRequestContext ctx) {
        if (ctx.getHeaderString("X-Correlation-Id") == null) {
            ctx.getHeaders().add("X-Correlation-Id", UUID.randomUUID().toString());
        }
    }

    @ServerRequestFilter(priority = 200)   // runs after correlationId filter
    public void logRequest(ContainerRequestContext ctx) { ... }
}
```

Built-in priority constants from `jakarta.ws.rs.Priorities`:
| Constant | Value |
|---|---|
| `Priorities.SECURITY` | 1000 |
| `Priorities.HEADER_DECORATOR` | 3000 |
| `Priorities.ENTITY_CODER` | 4000 |
| `Priorities.USER` | 5000 |

## @NameBinding — Selective Filter Application

Apply a filter only to resources/methods annotated with a custom binding annotation:

```java
// 1. Define the name binding annotation
import jakarta.ws.rs.NameBinding;
import java.lang.annotation.*;

@NameBinding
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface Authenticated {}

// 2. Annotate the filter
@Provider
@Authenticated
public class AuthFilter implements ContainerRequestFilter { ... }

// 3. Annotate the resource (whole class or specific method)
@Path("/admin")
@Authenticated
@ApplicationScoped
public class AdminResource { ... }
```

## Reading/Writing Request Attributes (ResteasyReactiveRequestContext)

```java
import org.jboss.resteasy.reactive.server.core.ResteasyReactiveRequestContext;

@ServerRequestFilter
public void enrichContext(ContainerRequestContext ctx) {
    // store custom attribute for downstream use
    ctx.setProperty("userId", resolveUserId(ctx));
}

// In resource method
@GET
public String resource(@Context ContainerRequestContext ctx) {
    String userId = (String) ctx.getProperty("userId");
    ...
}
```

## CORS Configuration (Built-in)

Prefer Quarkus built-in CORS over a custom filter:

```properties
quarkus.http.cors=true
quarkus.http.cors.origins=https://app.example.com
quarkus.http.cors.methods=GET,POST,PUT,DELETE
quarkus.http.cors.headers=Content-Type,Authorization
quarkus.http.cors.access-control-max-age=24H
```

## Common Pitfalls

- **`@ServerRequestFilter` in a non-CDI class** — the filter won't be picked up; always add `@ApplicationScoped` to the enclosing class
- **Returning `void` when aborting** — return `Optional<RestResponse<T>>` to allow abort; `void` filters cannot abort
- **Blocking in a filter** — use the `Uni`-returning variant of `@ServerRequestFilter` for async work; never block the event loop
- **JAX-RS filter not applied** — missing `@Provider` annotation means the filter is not auto-discovered
