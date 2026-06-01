## Security Migration (Spring Security → Quarkus Security)

This reference focuses on migrating common Spring Security patterns to **Quarkus 3.x Security**.

### 1) Conceptual differences

- Spring Security is often configured around a **filter chain** (`SecurityFilterChain`, `OncePerRequestFilter`) and a rich DSL.
- Quarkus favors:
  - **extensions** for authn/authz (`quarkus-oidc`, `quarkus-smallrye-jwt`)
  - **declarative authorization** via annotations (`@RolesAllowed`, `@Authenticated`, etc.)
  - optional **path-based permissions** via configuration (`quarkus.http.auth.permission.*`)

### 2) Typical migration targets

| Spring Security | Quarkus |
|---|---|
| OAuth2 Resource Server (JWT) | `quarkus-oidc` (bearer) or `quarkus-smallrye-jwt` |
| `SecurityFilterChain` DSL | `application.properties` + annotations / permission policies |
| `@PreAuthorize` / `@PostAuthorize` | Prefer `@RolesAllowed`, `@PermissionsAllowed`; keep fine-grained checks in application code when needed |
| `Authentication` / `SecurityContext` | `SecurityIdentity` (`io.quarkus.security.identity.SecurityIdentity`) |
| Custom auth provider | Custom `IdentityProvider` / augment with `SecurityIdentityAugmentor` |

### 3) Choosing OIDC vs JWT-only

#### Option A: OIDC (most common)

Use `quarkus-oidc` when you have an OIDC provider (Keycloak, Auth0, Okta, Cognito, etc.).

Typical config skeleton:

```properties
# application.properties (examples)
quarkus.oidc.auth-server-url=https://issuer.example/realms/my-realm
quarkus.oidc.client-id=my-service
quarkus.oidc.credentials.secret=${OIDC_CLIENT_SECRET}

# APIs typically run as bearer-only services
quarkus.oidc.application-type=service
```

Add endpoint protection:

```java
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/admin")
public class AdminResource {
  @GET
  @RolesAllowed("admin")
  public String ok() { return "ok"; }
}
```

#### Option B: JWT verification (no OIDC introspection)

Use `quarkus-smallrye-jwt` when you only need JWT verification with a public key / JWKS.

### 4) Mapping `SecurityFilterChain` intent

Most `SecurityFilterChain` configurations translate into one (or more) of:

- **Annotation-based security** (recommended for APIs)
- **Path-based permissions** (good for mixed public/private routes)
- **Authentication mechanism** selection (OIDC, JWT, basic, form)

Path-based policy example:

```properties
quarkus.http.auth.permission.public.paths=/q/health/*,/q/metrics/*
quarkus.http.auth.permission.public.policy=permit

quarkus.http.auth.permission.api.paths=/api/*
quarkus.http.auth.permission.api.policy=authenticated
```

### 5) Method security mapping

Spring:
- `@PreAuthorize("hasRole('ADMIN')")`
- `@Secured("ROLE_ADMIN")`

Quarkus:
- `@RolesAllowed("admin")` (role naming depends on token claim mapping)
- `@PermissionsAllowed("perm:write")` when using permissions

### 6) Deny-by-default (recommended for APIs)

To avoid accidentally exposing unannotated JAX-RS endpoints:

```properties
quarkus.security.jaxrs.deny-unannotated-endpoints=true
```

### 7) Migration checklist

- Identify whether the app is:
  - a browser app (code flow, sessions, CSRF concerns), or
  - an API (bearer-only, stateless)
- Choose **OIDC** vs **JWT-only** and remove Spring Security starters
- Translate filter-chain rules into:
  - path policies (`quarkus.http.auth.permission.*`) and/or
  - `@RolesAllowed` / `@Authenticated` annotations
- Replace `SecurityContextHolder` usage with injection of `SecurityIdentity` (or JAX-RS `SecurityContext` where applicable)
- Ensure role/group claim mapping matches your identity provider

### 8) Common pitfalls

- Keeping Spring Security dependencies while also enabling Quarkus OIDC/JWT (conflicts and confusion)
- Forgetting deny-by-default, leaving unannotated endpoints open
- Hardcoding secrets in `application.properties` (use `${ENV_VAR}` or secret managers)
