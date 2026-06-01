# Authentication — HTTP Basic, Form Auth, Mutual TLS, and Custom Identity (Quarkus)

This reference focuses on **authentication mechanisms** (how the user proves identity).

## HTTP Basic

Basic Auth can be used alone, or combined with other mechanisms. When combining, you often need to enable it explicitly:

```properties
quarkus.http.auth.basic=true
```

## Form-Based Authentication

Quarkus form auth stores the authenticated identity in an **encrypted cookie** (not a clustered HTTP session).

```properties
quarkus.http.auth.form.enabled=true
quarkus.http.auth.session.encryption-key=${SESSION_ENCRYPTION_KEY_AT_LEAST_16_CHARS}

quarkus.http.auth.form.login-page=login.html
quarkus.http.auth.form.landing-page=/
quarkus.http.auth.form.error-page=login.html
```

By default, the login form posts to `/j_security_check` with `j_username` and `j_password`.

### Common path policy for login endpoints

```properties
# Permit login page + form POST
quarkus.http.auth.permission.login.paths=/login,/login.html,/j_security_check
quarkus.http.auth.permission.login.policy=permit

# Secure everything else
quarkus.http.auth.permission.authenticated.paths=/*
quarkus.http.auth.permission.authenticated.policy=authenticated
```

## Mutual TLS (mTLS)

mTLS validates the client at the **TLS handshake** layer by requiring a client certificate.

```properties
quarkus.http.ssl.client-auth=required
quarkus.http.ssl.certificate.key-store-file=server-keystore.jks
quarkus.http.ssl.certificate.key-store-password=${KEYSTORE_PASSWORD}
quarkus.http.ssl.certificate.trust-store-file=server-truststore.jks
quarkus.http.ssl.certificate.trust-store-password=${TRUSTSTORE_PASSWORD}

# Optional hardening: HTTPS only
quarkus.http.insecure-requests=disabled
```

Notes:
- Use `quarkus.http.ssl.client-auth=request` if you want to accept connections without a client cert (useful when combining mTLS with other mechanisms).
- For more advanced multi-endpoint TLS/mTLS setups (including gRPC), use the TLS registry (`quarkus.tls.*`).

## Customizing the Identity (`SecurityIdentityAugmentor`)

Use `SecurityIdentityAugmentor` when you need to add roles/attributes (for example, from a database).

```java
import io.quarkus.security.identity.AuthenticationRequestContext;
import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.security.identity.SecurityIdentityAugmentor;
import io.quarkus.security.runtime.QuarkusSecurityIdentity;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class RolesAugmentor implements SecurityIdentityAugmentor {

  @Override
  public Uni<SecurityIdentity> augment(SecurityIdentity identity, AuthenticationRequestContext context) {
    if (identity.isAnonymous()) {
      return Uni.createFrom().item(identity);
    }
    return Uni.createFrom().item(() -> {
      QuarkusSecurityIdentity.Builder builder = QuarkusSecurityIdentity.builder(identity);
      builder.addRole("custom-role");
      return builder.build();
    });
  }
}
```

If you must do blocking work (DB calls), use `context.runBlocking(...)` and ensure request context is active where needed.

## Common Pitfalls

- **Hardcoded secrets** in auth configuration: use `${ENV_VAR}`.
- **Mixing multiple mechanisms** without explicit priorities/policies: ensure your path policies allow login and that mechanisms are enabled (for example `quarkus.http.auth.basic=true`).
- **mTLS + other auth**: `client-auth=required` rejects non-cert clients at TLS; use `request` if you need to support other mechanisms too.
