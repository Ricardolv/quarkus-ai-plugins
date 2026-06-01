# Authorization — Roles, Permissions, and Policies (Quarkus)

This reference focuses on **authorization** (who can access what), independent of how the user is authenticated (OIDC/JWT/basic/etc).

## Method / Endpoint Annotations (JAX-RS + CDI)

### Deny by default for JAX-RS (recommended for APIs)

```properties
quarkus.security.jaxrs.deny-unannotated-endpoints=true
```

### Common annotations

```java
import io.quarkus.security.Authenticated;
import io.quarkus.security.PermissionsAllowed;
import jakarta.annotation.security.DenyAll;
import jakarta.annotation.security.PermitAll;
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/api")
public class ApiResource {

  @GET
  @Path("/public")
  @PermitAll
  public String publicEndpoint() {
    return "ok";
  }

  @GET
  @Path("/any-authenticated")
  @Authenticated
  public String authenticated() {
    return "ok";
  }

  @GET
  @Path("/admin")
  @RolesAllowed("admin")
  public String adminOnly() {
    return "ok";
  }

  @GET
  @Path("/forbidden")
  @DenyAll
  public String forbidden() {
    return "nope";
  }
}
```

## Permission-Based Authorization (`@PermissionsAllowed`)

`@PermissionsAllowed` authorizes any authenticated user with the given permission(s), based on the permissions granted to the current `SecurityIdentity`.

```java
import io.quarkus.security.PermissionsAllowed;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;

@Path("/crud")
public class CrudResource {

  @POST
  @Path("/create")
  @PermissionsAllowed("create")
  public String create() {
    return "created";
  }

  @POST
  @Path("/modify")
  @PermissionsAllowed(value = {"create", "update"}, inclusive = true)
  public String createAndUpdate() {
    return "modified";
  }
}
```

## Path-Based Permissions (`quarkus.http.auth.permission.*`)

Use this when you need **path/method-level policies**, for example:
- serving static files publicly while securing APIs
- permitting `/login` and `/j_security_check` while securing everything else
- applying different policies to different URL trees

```properties
# Permit GET access to public paths
quarkus.http.auth.permission.permit1.paths=/public/*,/css/*,/js/*,/robots.txt
quarkus.http.auth.permission.permit1.policy=permit
quarkus.http.auth.permission.permit1.methods=GET,HEAD

# Deny access to a specific path
quarkus.http.auth.permission.deny1.paths=/forbidden
quarkus.http.auth.permission.deny1.policy=deny
```

### Role policies (role-based path authorization)

```properties
# Define a role policy
quarkus.http.auth.policy.role-policy1.roles-allowed=user,admin

# Apply it to paths
quarkus.http.auth.permission.roles1.paths=/api/*,/other/*
quarkus.http.auth.permission.roles1.policy=role-policy1
```

### Mapping roles to permissions (for `@PermissionsAllowed`)

You can assign permissions to roles via auth policies:

```properties
quarkus.http.auth.policy.role-policy1.permissions.user=see:all
quarkus.http.auth.policy.role-policy1.permissions.admin=create,update,read
```

## Common Pitfalls

- **Mixing policy approaches without intent**: prefer annotations for JAX-RS APIs; use path policies for login/static assets and coarse routing rules.
- **Unannotated endpoints**: if you enable `deny-unannotated-endpoints`, remember to annotate endpoints explicitly (`@PermitAll`, `@Authenticated`, `@RolesAllowed`, etc.).
- **Permissions in reactive/IO thread**: if you plan to use permission checks on the IO thread, review proactive authentication behavior and avoid blocking work in permission checkers.
