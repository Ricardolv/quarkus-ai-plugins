# JWT RBAC — Quarkus Security (`quarkus-smallrye-jwt`)

Use this when you want to secure endpoints with signed JWTs and map claims (like `groups`) to roles.

## Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-jwt</artifactId>
</dependency>
```

## Minimal Verification Configuration

### Verify with a PEM public key on the classpath

```properties
mp.jwt.verify.publickey.location=publicKey.pem
mp.jwt.verify.issuer=https://issuer.example.com

# Native image: include the PEM resource
quarkus.native.resources.includes=publicKey.pem
```

### Verify with a remote JWKS endpoint

```properties
mp.jwt.verify.publickey.location=https://issuer.example.com/.well-known/jwks.json
mp.jwt.verify.issuer=https://issuer.example.com
```

If your JWKS is HTTPS-based and you build a native executable, you may need:

```properties
quarkus.ssl.native=true
```

## Securing Endpoints

```java
import io.quarkus.security.Authenticated;
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.jwt.JsonWebToken;
import jakarta.inject.Inject;

@Path("/api")
@Authenticated
public class ProtectedResource {

  @Inject
  JsonWebToken accessToken;

  @GET
  @Path("/me")
  public String me() {
    return accessToken.getName();
  }

  @GET
  @Path("/admin")
  @RolesAllowed("admin")
  public String admin() {
    return "ok";
  }
}
```

## Claim Injection (`@Claim`)

```java
import org.eclipse.microprofile.jwt.Claim;
import jakarta.inject.Inject;

@Inject
@Claim("email")
String email;
```

## Role / Group Mapping Notes

- `@RolesAllowed("admin")` checks roles on the current `SecurityIdentity`.
- For MP JWT, roles are commonly sourced from a `groups` claim, but the exact claim name depends on your issuer and configuration.
- For OIDC tokens, you may instead prefer `quarkus-oidc` which integrates with provider metadata and user info.

## Common Pitfalls

- **Issuer mismatch**: `mp.jwt.verify.issuer` must match the token issuer.
- **Key location not found**: ensure PEM/JWK URL is reachable and present in the correct runtime profile.
- **Hardcoded keys**: keep key material out of source control; prefer externalized config and secrets management.
