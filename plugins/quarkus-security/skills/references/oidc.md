# OIDC — Quarkus Security (`quarkus-oidc`)

## Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-oidc</artifactId>
</dependency>
```

## OIDC for Services (Bearer Token Authentication)

Use this when your app is a REST API that accepts `Authorization: Bearer <token>`.

```properties
# application.properties
quarkus.oidc.application-type=service

# OIDC provider (Keycloak example)
quarkus.oidc.auth-server-url=http://localhost:8180/realms/my-realm
quarkus.oidc.client-id=my-service
quarkus.oidc.credentials.secret=${OIDC_CLIENT_SECRET}

# Good default: deny unannotated JAX-RS endpoints
quarkus.security.jaxrs.deny-unannotated-endpoints=true
```

```java
import io.quarkus.security.Authenticated;
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/api")
@Authenticated
public class SecureResource {

  @GET
  @Path("/admin")
  @RolesAllowed("admin")
  public String admin() {
    return "ok";
  }
}
```

## OIDC for Web Apps (Authorization Code Flow)

Use this when Quarkus should redirect users to the OIDC provider to log in and create a session cookie.

```properties
quarkus.oidc.application-type=web-app
quarkus.oidc.auth-server-url=http://localhost:8180/realms/my-realm
quarkus.oidc.client-id=frontend
quarkus.oidc.credentials.secret=${OIDC_CLIENT_SECRET}

# Protect paths (example: everything requires authentication)
quarkus.http.auth.permission.authenticated.paths=/*
quarkus.http.auth.permission.authenticated.policy=authenticated
```

### PKCE (when required by the provider)

```properties
quarkus.oidc.authentication.pkce-required=true
quarkus.oidc.authentication.state-secret=${OIDC_STATE_SECRET_32_CHARS}
```

## Hybrid Apps (Web + API)

If you serve HTML pages and also expose REST APIs, and you want:
- authorization code flow when no bearer token is present
- bearer token auth when `Authorization: Bearer ...` is present

```properties
quarkus.oidc.application-type=hybrid
```

## Tenants (Multi-tenancy)

You can configure additional named tenants:

```properties
quarkus.oidc."tenant-a".auth-server-url=https://issuer-a/realms/a
quarkus.oidc."tenant-a".client-id=service-a
quarkus.oidc."tenant-a".credentials.secret=${TENANT_A_SECRET}

quarkus.oidc."tenant-b".auth-server-url=https://issuer-b/realms/b
quarkus.oidc."tenant-b".client-id=service-b
quarkus.oidc."tenant-b".credentials.secret=${TENANT_B_SECRET}
```

How a tenant is selected depends on your application design (for example, host-based selection, path-based selection, or custom tenant resolution).

## Dev Services for Keycloak (dev/test)

If you run in **dev**/**test** mode with `quarkus-oidc` and you do **not** set `quarkus.oidc.auth-server-url`,
Quarkus can start a Keycloak container automatically (Dev Services for Keycloak).

- Keep real issuer configuration under `%prod.` so Dev Services stays active in dev:

```properties
%prod.quarkus.oidc.auth-server-url=https://keycloak.my-company.com/realms/prod
```

- Disable Keycloak Dev Services explicitly (if you don’t want a container):

```properties
quarkus.keycloak.devservices.enabled=false
```

## Common Pitfalls

- **Hardcoded secrets**: avoid literals in `quarkus.oidc.credentials.*`; use `${ENV_VAR}`.
- **Wrong application type**: `service` for APIs (bearer tokens); `web-app` for redirects + session cookies.
- **Over-reliance on path policies**: for JAX-RS APIs, prefer annotations + `deny-unannotated-endpoints` when possible.
