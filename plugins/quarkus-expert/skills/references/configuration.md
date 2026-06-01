# Configuration — Quarkus Expert

## Extension Setup

MicroProfile Config and SmallRye Config are included with every Quarkus application — no extra dependency needed. For YAML support add:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-config-yaml</artifactId>
</dependency>
```

## @ConfigProperty — Basic Injection

Inject individual config values with `@ConfigProperty`. Works in any CDI-managed bean.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.eclipse.microprofile.config.inject.ConfigProperty;

import java.util.List;
import java.util.Optional;

@ApplicationScoped
public class AppConfig {

    // Required — startup fails if key is absent
    @ConfigProperty(name = "app.name")
    String appName;

    // With default value
    @ConfigProperty(name = "app.max-retries", defaultValue = "3")
    int maxRetries;

    // Boolean flag
    @ConfigProperty(name = "app.feature.enabled", defaultValue = "false")
    boolean featureEnabled;

    // Optional — absent config yields Optional.empty()
    @ConfigProperty(name = "app.external-url")
    Optional<String> externalUrl;

    // List — comma-separated in properties file
    // app.allowed-origins=https://foo.com,https://bar.com
    @ConfigProperty(name = "app.allowed-origins")
    List<String> allowedOrigins;
}
```

```properties
# application.properties
app.name=My Quarkus App
app.max-retries=5
app.feature.enabled=true
app.allowed-origins=https://foo.com,https://bar.com
```

## @ConfigMapping — Typed Config Interfaces

Group related properties into a type-safe interface. Quarkus generates an implementation at build time.

```java
import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithDefault;
import io.smallrye.config.WithName;

import java.util.Optional;

@ConfigMapping(prefix = "payment")
public interface PaymentConfig {

    // Maps to payment.gateway-url
    String gatewayUrl();

    // Maps to payment.timeout-ms, default 5000
    @WithDefault("5000")
    int timeoutMs();

    // Maps to payment.api-key (explicit name override)
    @WithName("api-key")
    String apiKey();

    Optional<String> webhookSecret();

    // Nested interface maps to payment.retry.*
    Retry retry();

    interface Retry {
        @WithDefault("3")
        int maxAttempts();

        @WithDefault("1000")
        long backoffMs();
    }
}
```

```properties
# application.properties
payment.gateway-url=https://payments.example.com
payment.timeout-ms=3000
payment.api-key=sk_live_abc123
payment.retry.max-attempts=5
payment.retry.backoff-ms=500
```

```java
// Inject and use
@ApplicationScoped
public class PaymentService {

    @Inject
    PaymentConfig paymentConfig;

    public void charge() {
        String url = paymentConfig.gatewayUrl();
        int retries = paymentConfig.retry().maxAttempts();
        // ...
    }
}
```

### @WithConverter — Custom Type Conversion

```java
import io.smallrye.config.WithConverter;
import org.eclipse.microprofile.config.spi.Converter;

@ConfigMapping(prefix = "app")
public interface AppSettings {

    @WithConverter(DurationConverter.class)
    java.time.Duration cacheTtl();  // app.cache-ttl=PT10M
}

public class DurationConverter implements Converter<java.time.Duration> {
    @Override
    public java.time.Duration convert(String value) {
        return java.time.Duration.parse(value);
    }
}
```

## Config Profiles

Quarkus supports named profiles. The active profile is set via `quarkus.profile` or the `QUARKUS_PROFILE` env var. Built-in profiles: `dev`, `test`, `prod`.

```properties
# application.properties

# Applies in all profiles
quarkus.datasource.db-kind=postgresql

# Overrides only in %dev profile (quarkus:dev)
%dev.quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb_dev
%dev.quarkus.log.level=DEBUG

# Overrides only in %test profile (@QuarkusTest)
%test.quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/mydb_test
%test.quarkus.hibernate-orm.database.generation=drop-and-create

# Overrides only in %prod profile (packaged jar / native)
%prod.quarkus.datasource.jdbc.url=${DATABASE_URL}
%prod.quarkus.log.level=INFO
```

### Profile-Specific Files

Quarkus also loads `application-{profile}.properties` automatically:

```
src/main/resources/
  application.properties          # base
  application-staging.properties  # %staging profile
```

## Config Source Priority (Highest to Lowest)

| Priority | Source |
|---|---|
| 600 | System properties (`-Dkey=value`) |
| 500 | Environment variables (`KEY=value`) |
| 295 | `.env` file in project root |
| 260 | `application.properties` (profile-specific keys) |
| 250 | `application.properties` (default keys) |
| 100 | `META-INF/microprofile-config.properties` |

**Environment variable mapping:** `app.my-value` → `APP_MY_VALUE` (uppercase, dots/dashes → underscores).

```bash
# Override any property via env var at runtime
export QUARKUS_DATASOURCE_JDBC_URL=jdbc:postgresql://prod-db:5432/mydb
export APP_MAX_RETRIES=10
```

## application.properties vs application.yaml

Both formats are supported and can coexist (properties file wins on conflict).

```yaml
# application.yaml — requires quarkus-config-yaml extension
quarkus:
  datasource:
    db-kind: postgresql
    jdbc:
      url: jdbc:postgresql://localhost:5432/mydb

app:
  max-retries: 5
  allowed-origins:
    - https://foo.com
    - https://bar.com

"%dev":
  quarkus:
    log:
      level: DEBUG
```

## Additional Config Locations

```properties
# Load extra properties files at runtime
quarkus.config.locations=/etc/myapp/config.properties,/secrets/db.properties
```

## SmallRye Config Extensions

### Config from Kubernetes Secrets / ConfigMaps

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-kubernetes-config</artifactId>
</dependency>
```

```properties
quarkus.kubernetes-config.enabled=true
quarkus.kubernetes-config.secrets=my-app-secrets
quarkus.kubernetes-config.config-maps=my-app-config
```

### Config from HashiCorp Vault

```xml
<dependency>
  <groupId>io.quarkiverse.vault</groupId>
  <artifactId>quarkus-vault</artifactId>
</dependency>
```

```properties
quarkus.vault.url=https://vault.example.com
quarkus.vault.authentication.kubernetes.role=my-app
quarkus.vault.secret-config-kv-path=secret/myapp
```

## Runtime vs Build-Time Config Properties

Quarkus classifies config properties as **build-time** or **runtime**:

- **Build-time** — read during `mvn package`, baked into the artifact. Changing them requires a rebuild. Example: `quarkus.http.root-path`, most extension enable/disable flags.
- **Runtime** — read on startup. Can be overridden via env vars or system properties without rebuilding. Example: `quarkus.datasource.jdbc.url`, `quarkus.log.level`.

```properties
# Runtime-overridable — safe to set via env var in production
quarkus.datasource.jdbc.url=jdbc:postgresql://localhost/mydb
quarkus.log.level=INFO

# Build-time — changes require mvn package
quarkus.http.port=8080
quarkus.package.type=uber-jar
```

Quarkus prints a warning at startup if a runtime property value differs from the build-time value baked in.

## Programmatic Config Access

```java
import org.eclipse.microprofile.config.Config;
import org.eclipse.microprofile.config.ConfigProvider;

// Anywhere — not just CDI beans
Config config = ConfigProvider.getConfig();
String url = config.getValue("payment.gateway-url", String.class);
Optional<String> secret = config.getOptionalValue("payment.webhook-secret", String.class);
```

## Common Pitfalls

- **Typo in config key — no fail-fast** — if you mistype a `@ConfigProperty` key and there is a `defaultValue`, Quarkus silently uses the default. Use `@ConfigMapping` (validated at startup) for critical config.
- **Missing `%test` profile override** — production database URLs are picked up in tests unless overridden. Always add `%test.quarkus.datasource.jdbc.url` or rely on Dev Services.
- **`@ConfigProperty` in a `@Singleton` bean with no proxy** — injection works, but changes via `@ConfigOverride` in tests may not propagate. Prefer `@ApplicationScoped`.
- **Build-time property changed without rebuild** — runtime env var override of a build-time property is ignored in native mode and prints a warning in JVM mode.
- **List injection with a single value** — `List<String>` requires at least one comma or a single value; an empty string is injected as a list with one empty element. Use `Optional<List<String>>` to handle absence cleanly.
- **YAML list syntax** — in `application.yaml`, lists under a profile key require quoting the profile key as `"%dev"` (with quotes) because `%` is a special character in YAML.
