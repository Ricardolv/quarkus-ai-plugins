# Testing — Quarkus Security

Quarkus provides explicit testing support for secured endpoints without needing a real IdP.

## Dependencies (test scope)

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-test-security</artifactId>
  <scope>test</scope>
</dependency>

<!-- Optional: populate OIDC/JWT token-specific metadata in tests -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-test-security-oidc</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-test-security-jwt</artifactId>
  <scope>test</scope>
</dependency>
```

## `@TestSecurity` — Set User + Roles (and optionally disable authorization)

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.security.TestSecurity;
import org.junit.jupiter.api.Test;

@QuarkusTest
public class SecuredResourceTest {

  @Test
  @TestSecurity(user = "alice", roles = {"user"})
  void userCanAccess() {
    // call endpoint and assert 200
  }

  @Test
  @TestSecurity(authorizationEnabled = false)
  void bypassAuthorization() {
    // call endpoint and assert 200, even if secured
  }
}
```

## OIDC-specific token claims: `@OidcSecurity`

```java
import io.quarkus.test.security.TestSecurity;
import io.quarkus.test.security.oidc.OidcSecurity;
import io.quarkus.test.security.oidc.Claim;
import org.junit.jupiter.api.Test;

@Test
@TestSecurity(user = "userOidc", roles = "viewer")
@OidcSecurity(claims = {
  @Claim(key = "email", value = "user@gmail.com")
})
void oidcClaimsAreAvailable() {
  // assert injected token claims / SecurityIdentity attributes
}
```

## JWT-specific token claims: `@JwtSecurity`

```java
import io.quarkus.test.security.TestSecurity;
import io.quarkus.test.security.jwt.JwtSecurity;
import io.quarkus.test.security.jwt.Claim;
import org.junit.jupiter.api.Test;

@Test
@TestSecurity(user = "userJwt", roles = "viewer")
@JwtSecurity(claims = {
  @Claim(key = "email", value = "user@gmail.com")
})
void jwtClaimsAreAvailable() {
  // assert injected token claims / JsonWebToken.getClaim("email")
}
```

## Notes / Pitfalls

- `@TestSecurity` works with `@QuarkusTest` (unit-style tests), not `@QuarkusIntegrationTest`.
- If you use `quarkus.security.jaxrs.deny-unannotated-endpoints=true`, your tests must hit endpoints that are explicitly annotated (`@PermitAll`, `@Authenticated`, `@RolesAllowed`, etc.) or use `@TestSecurity(authorizationEnabled = false)` where appropriate.
- If you mix `@TestSecurity` with HTTP Basic in tests, enable Basic explicitly in `%test`:

```properties
%test.quarkus.http.auth.basic=true
```
