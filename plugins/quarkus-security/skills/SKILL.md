---
name: quarkus-security
description: >
  Expert guidance for securing Quarkus 3.36.0 applications with Quarkus Security.
  Use when configuring OIDC authentication (Keycloak/any OIDC provider) with `quarkus-oidc`
  for bearer-token services or web-app code flow; using JWT RBAC with `quarkus-smallrye-jwt`;
  applying method and path authorization with `@RolesAllowed`, `@Authenticated`, and
  `@PermissionsAllowed`; enabling deny-by-default for JAX-RS endpoints; customizing identities
  with `SecurityIdentityAugmentor`; configuring HTTP Basic, form-based auth, or mutual TLS (mTLS);
  or writing security tests with `@TestSecurity`, `@OidcSecurity`, and `@JwtSecurity`.
  Do not use for Spring Security or non-Quarkus frameworks.
---

# Quarkus Security Expert

## Overview

Expert guidance for **Quarkus 3.36.0** security, covering:

- **OIDC authentication** (`quarkus-oidc`) for bearer-token APIs and web-app login (authorization code flow)
- **JWT RBAC** (`quarkus-smallrye-jwt`) for MP JWT-style bearer tokens with role/group mapping
- **Authorization** on endpoints and methods with `@RolesAllowed`, `@Authenticated`, `@PermitAll`, `@DenyAll`
- **Permission-based authorization** with `@PermissionsAllowed` and (optional) permission checkers
- **Defense-in-depth defaults** like `quarkus.security.jaxrs.deny-unannotated-endpoints=true`
- **Identity customization** with `SecurityIdentityAugmentor`
- **Testing** secured endpoints with Quarkus test security annotations

## Common Extensions

```xml
<!-- OIDC (bearer tokens and/or authorization code flow) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-oidc</artifactId>
</dependency>

<!-- JWT RBAC (MicroProfile JWT / SmallRye JWT) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-jwt</artifactId>
</dependency>
```

## When to Use

- "Secure my REST endpoints with Keycloak / OIDC"
- "Validate JWTs and use roles/groups in `@RolesAllowed`"
- "Use permissions instead of roles (`@PermissionsAllowed`)"
- "Enable deny-by-default so unannotated endpoints are not exposed"
- "Add custom roles/attributes to `SecurityIdentity` from a DB"
- "Write tests for secured endpoints without running Keycloak"
- "Enable mutual TLS (client certs) and map it to application roles"

## Instructions

### 1. Classify the Request

Map the user request to one or more categories:

- **OIDC / Keycloak setup** — bearer tokens, authorization code flow, PKCE, tenants
- **JWT RBAC** — verifying tokens, groups/roles, claim injection
- **Authentication mechanisms** — HTTP Basic, form auth, mutual TLS (mTLS), combining mechanisms
- **Authorization** — `@RolesAllowed`, `@Authenticated`, deny-by-default, path policies
- **Permissions** — `@PermissionsAllowed`, permission checkers, role→permission mapping
- **Identity customization** — `SecurityIdentityAugmentor`, adding roles/attributes
- **Testing** — `@TestSecurity`, `@OidcSecurity`, `@JwtSecurity`, test dependencies

### 2. Load Relevant Reference Files

- **OIDC / Keycloak** → `references/oidc.md`
- **JWT RBAC** → `references/jwt-rbac.md`
- **Roles / permissions / policies** → `references/authorization.md`
- **HTTP Basic / form / mTLS / custom mechanisms** → `references/authentication.md`
- **Testing secured endpoints** → `references/testing.md`

### 3. Apply Quarkus Security Best Practices

- Prefer **deny-by-default** for JAX-RS APIs when appropriate:

```properties
quarkus.security.jaxrs.deny-unannotated-endpoints=true
```

- Keep secrets out of source control:
  - Use `${ENV_VAR}` for `quarkus.oidc.credentials.secret` and other credentials.
- Avoid blocking I/O in security interceptors/augmentors unless you offload with
  `AuthenticationRequestContext#runBlocking(...)`.
- Prefer annotations for JAX-RS authorization; use `quarkus.http.auth.permission.*` when you need
  path/method-based policies (static assets, login endpoints, mixed mechanisms).

### 4. Validate Before Returning

- Confirm the correct extension(s) are present (`quarkus-oidc` and/or `quarkus-smallrye-jwt`).
- Verify that role/group claim mapping matches the chosen provider (Keycloak vs generic JWT).
- Ensure security defaults won’t accidentally block required public endpoints (health checks, login page, etc.).
- For mTLS, verify the truststore contains the expected client CA chain and the server rejects unknown clients.

## References

- **[oidc.md](./references/oidc.md)** — OIDC bearer and code flow, PKCE, tenants, Dev Services Keycloak
- **[jwt-rbac.md](./references/jwt-rbac.md)** — SmallRye JWT, `@Claim`, verification keys, issuer
- **[authorization.md](./references/authorization.md)** — `@RolesAllowed`, `@PermissionsAllowed`, path policies, deny-by-default
- **[authentication.md](./references/authentication.md)** — HTTP Basic, form auth, mutual TLS, custom identity
- **[testing.md](./references/testing.md)** — `@TestSecurity`, `@OidcSecurity`, `@JwtSecurity`, testing patterns

## Related Skills

- **quarkus-rest** — securing JAX-RS endpoints with Quarkus idioms
- **quarkus-grpc** — applying auth patterns in gRPC interceptors
- **quarkus-migration** — Spring Security → Quarkus Security mapping
