# Dev Services — Quarkus Expert

## What Are Dev Services?

Quarkus **Dev Services** automatically start Testcontainers-managed Docker containers for backing services (databases, message brokers, identity providers, caches) when running in **dev mode** (`quarkus:dev`) or **test mode** (`@QuarkusTest`). Zero configuration required — just add the extension and Quarkus does the rest.

**Requirements:**
- Docker (or Podman) running locally
- The relevant Quarkus extension on the classpath
- No explicit connection URL configured (presence of a URL disables Dev Services for that service)

## Supported Extensions and Default Images

| Service | Extension | Default Container Image |
|---|---|---|
| PostgreSQL | `quarkus-jdbc-postgresql` | `docker.io/postgres:17` |
| MySQL | `quarkus-jdbc-mysql` | `docker.io/mysql:8.4` |
| MariaDB | `quarkus-jdbc-mariadb` | `docker.io/mariadb:11.4` |
| MongoDB | `quarkus-mongodb-client` | `docker.io/mongo:7` |
| Redis | `quarkus-redis-client` | `docker.io/redis:7` |
| Kafka | `quarkus-kafka-client` or `quarkus-smallrye-reactive-messaging-kafka` | `docker.io/vectorized/redpanda` |
| RabbitMQ / AMQP | `quarkus-smallrye-reactive-messaging-amqp` | `docker.io/rabbitmq:3.12-management` |
| Keycloak | `quarkus-oidc` | `quay.io/keycloak/keycloak:24` |
| Elasticsearch | `quarkus-elasticsearch-rest-client` | `docker.elastic.co/elasticsearch/elasticsearch:8.13.4` |
| Infinispan | `quarkus-infinispan-client` | `quay.io/infinispan/server:15` |
| Vault | `quarkus-vault` | `docker.io/hashicorp/vault:1.17` |

## How Dev Services Work

1. Quarkus detects no explicit service URL in config.
2. At startup (dev/test), Quarkus pulls the configured container image and starts a container.
3. Quarkus injects the connection details (URL, port, credentials) into the application config automatically.
4. The container is **reused** across restarts in dev mode (container reuse enabled by default).
5. In test mode, containers are shared across test classes in the same JVM run by default.

No code changes needed — the running application behaves as if a real service is available.

## Disabling Dev Services

```properties
# Disable for a specific datasource
quarkus.datasource.devservices.enabled=false

# Disable for a named datasource
quarkus.datasource."analytics".devservices.enabled=false

# Disable Kafka Dev Services
quarkus.kafka.devservices.enabled=false

# Disable Keycloak Dev Services
quarkus.keycloak.devservices.enabled=false

# Disable all Dev Services globally
quarkus.devservices.enabled=false
```

Dev Services are also disabled automatically when a connection URL / host is already configured:

```properties
# This presence disables PostgreSQL Dev Services — Quarkus uses this URL instead
quarkus.datasource.jdbc.url=jdbc:postgresql://my-host:5432/mydb
```

## Overriding Container Images

```properties
# PostgreSQL — pin to a specific version
quarkus.datasource.devservices.image-name=docker.io/postgres:16

# MySQL
quarkus.datasource.devservices.image-name=docker.io/mysql:8.0

# MongoDB
quarkus.mongodb.devservices.image-name=docker.io/mongo:6

# Redis
quarkus.redis.devservices.image-name=docker.io/redis:7-alpine

# Kafka (Redpanda)
quarkus.kafka.devservices.image-name=docker.io/vectorized/redpanda:v23.2.18

# Keycloak
quarkus.keycloak.devservices.image-name=quay.io/keycloak/keycloak:23.0
```

## Fixing Ports for External Tools

By default, Dev Services assign random host ports. Fix them so external tools (DB clients, Kafka UI) can connect:

```properties
# Fix PostgreSQL port
quarkus.datasource.devservices.port=5432

# Fix Redis port
quarkus.redis.devservices.port=6379

# Fix Kafka port
quarkus.kafka.devservices.port=9092
```

## Shared Services Across Applications

When running multiple Quarkus apps locally, share a single Dev Services container to avoid resource duplication:

```properties
# Both applications use the same container when they share the service-name
quarkus.datasource.devservices.service-name=shared-postgres

# Kafka shared across multiple services
quarkus.kafka.devservices.service-name=shared-kafka
```

## Dev Services for Databases — Named Datasources

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-hibernate-orm</artifactId>
</dependency>
```

```properties
# Default datasource — Dev Services starts PostgreSQL automatically
quarkus.datasource.db-kind=postgresql

# Named datasource — also gets its own Dev Services container
quarkus.datasource."analytics".db-kind=postgresql
quarkus.datasource."analytics".devservices.image-name=docker.io/postgres:15
```

## Dev Services for Kafka

Quarkus uses **Redpanda** (a Kafka-compatible broker) as the default Dev Services image for Kafka:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-reactive-messaging-kafka</artifactId>
</dependency>
```

```properties
# No config needed — Redpanda starts automatically in dev/test mode

# Override to use a real Kafka image instead of Redpanda
quarkus.kafka.devservices.image-name=docker.io/confluentinc/cp-kafka:7.6.0

# Provide custom broker properties
quarkus.kafka.devservices.topic-partitions.orders=3
quarkus.kafka.devservices.topic-partitions.events=6
```

## Dev Services for Keycloak

Quarkus starts a Keycloak container and optionally imports a realm:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-oidc</artifactId>
</dependency>
```

```properties
# Import a custom realm JSON at startup
quarkus.keycloak.devservices.realm-path=quarkus-realm.json

# Create users in the default realm
quarkus.keycloak.devservices.users.alice=alice-password
quarkus.keycloak.devservices.users.bob=bob-password

# The dev console shows the Keycloak URL automatically
```

Place `quarkus-realm.json` in `src/main/resources/` or `src/test/resources/`.

## Dev Services for Redis

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-redis-client</artifactId>
</dependency>
```

```properties
# Dev Services starts Redis automatically
# Override image if needed:
quarkus.redis.devservices.image-name=docker.io/redis:7-alpine
quarkus.redis.devservices.port=6379
```

## Dev Services Configuration in Tests

Dev Services are active during `@QuarkusTest` runs. Customize via test profiles:

```java
import io.quarkus.test.junit.QuarkusTestProfile;
import java.util.Map;

public class IntegrationTestProfile implements QuarkusTestProfile {
    @Override
    public Map<String, String> getConfigOverrides() {
        return Map.of(
            // Use PostgreSQL 15 for integration tests
            "quarkus.datasource.devservices.image-name", "docker.io/postgres:15",
            "quarkus.datasource.devservices.port", "5433"
        );
    }
}
```

## Inspecting the Dev Services UI

In dev mode, open `http://localhost:8080/q/dev-ui` → **Dev Services** card to see all running containers, their ports, and configuration that was auto-applied.

## Common Pitfalls

- **Docker not running** — Dev Services silently fail or throw `ContainerLaunchException` if Docker/Podman is not available. Run `docker ps` to verify Docker is up before starting Quarkus in dev mode.
- **Port conflicts** — random port assignment usually avoids conflicts, but if you fix ports (`devservices.port`), ensure they are not already in use.
- **URL already configured suppresses Dev Services** — if you have `quarkus.datasource.jdbc.url` set (even in `%dev` profile), Dev Services will not start. Remove the URL to re-enable Dev Services.
- **Dev Services vs production config** — always override connection URLs in `%prod` profile to avoid accidentally connecting to a Dev Services container in production.
- **Image pull failures** — the first startup requires Docker Hub or registry access. Cache images with `docker pull` in CI pipelines; use `quarkus.datasource.devservices.reuse=true` to reuse containers across CI runs.
- **Redpanda not fully Kafka-compatible** — some Kafka features (e.g., transactions with exactly-once semantics) may behave differently on Redpanda. Override to a real Kafka image for exhaustive Kafka testing.
- **Container accumulation** — Dev Services containers are labeled and reused, but orphaned containers can accumulate over time. Run `docker container prune` periodically.
