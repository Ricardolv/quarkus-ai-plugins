---
name: quarkus-redis
description: >
  Expert guidance for Redis integration in Quarkus 3.36.0 using the type-safe Redis Data Source APIs
  (`RedisDataSource` / `ReactiveRedisDataSource`). Use when implementing cache-like value access, hashes/lists/sets/sorted
  sets/geo commands, Pub/Sub messaging, Redis Streams consumer groups, or application-level caching with
  `@CacheResult`/`@CacheInvalidate` backed by Redis. Reactive-first where applicable; avoid blocking Redis calls on the
  event loop.
---

# Quarkus Redis Expert

## Overview

Expert guidance for Redis access in **Quarkus 3.36.0**, covering:
- **Type-safe Redis commands** via `RedisDataSource` (imperative) and `ReactiveRedisDataSource` (reactive Mutiny)
- **Redis data structures** (values, hashes, lists, sets, sorted sets, geo)
- **Pub/Sub** with `PubSubCommands` / `ReactivePubSubCommands`
- **Redis Streams** (`XADD`, `XREAD`, `XREADGROUP`, consumer groups)
- **Caching** with `quarkus-cache` annotations and the **Redis cache backend**
- **Dev Services** for Redis and production configuration patterns

**Extensions (most common):**

```xml
<!-- Type-safe Redis Data Source APIs (imperative + reactive) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-redis-client</artifactId>
</dependency>
```

```xml
<!-- Cache annotations (@CacheResult, @CacheInvalidate...) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-cache</artifactId>
</dependency>
```

```xml
<!-- Use Redis as a Quarkus Cache backend (optional, preview) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-redis-cache</artifactId>
</dependency>
```

## When to Use

**Data source operations:**
- "Store JSON objects in Redis with a type-safe API"
- "Use hashes/lists/sets/sorted sets/geo commands"
- "Implement counters, TTLs, or key-level expiration"

**Reactive Redis:**
- "Use `Uni`/`Multi` for Redis I/O in a reactive service"
- "Avoid blocking calls on the Vert.x event loop"
- "Compose Redis calls with pipelining patterns"

**Pub/Sub & Streams:**
- "Publish/subscribe notifications in Redis"
- "Consume Redis Streams with consumer groups"
- "Acknowledge messages and handle retries"

**Caching:**
- "Cache a method result with `@CacheResult`"
- "Invalidate cache entries on writes"
- "Back a cache with Redis for multi-instance deployments"

## Getting Started

### Minimal Redis Configuration

For dev/test, **Dev Services** can start Redis automatically if you do **not** configure a host. For production, set it under `%prod.`:

```properties
%prod.quarkus.redis.hosts=redis://redis:6379
```

### Minimal Data Source Usage

```java
import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.value.ValueCommands;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class GreetingCache {
    private final ValueCommands<String, String> values;

    public GreetingCache(RedisDataSource ds) {
        this.values = ds.value(String.class);
    }

    public String get(String key) {
        return values.get(key);
    }

    public void set(String key, String value) {
        values.set(key, value);
    }
}
```

## Instructions

### 1. Classify the Request

Map the user request to one or more categories:
- **RedisDataSource (type-safe API)** — values/hashes/lists/sets/sorted sets/geo, TTL, counters
- **ReactiveRedisDataSource** — `Uni`/`Multi`, non-blocking pipelines, throughput
- **Pub/Sub** — publish/subscribe, pattern subscribe, lifecycle management
- **Streams** — `XADD`/`XREAD`/`XREADGROUP`, consumer groups, acknowledgments, retries
- **Caching** — `@CacheResult`/`@CacheInvalidate*`, choosing Caffeine vs Redis backend, TTL configuration
- **Testing / local dev** — Dev Services Redis, test isolation, profiles

### 2. Load Relevant Reference Files

- **Typed command groups (values/hashes/lists/sets/sorted-set/geo)** → `./references/data-source.md`
- **Reactive Redis patterns (`Uni`/`Multi`, pipelining)** → `./references/reactive.md`
- **Pub/Sub** → `./references/pubsub.md`
- **Streams + consumer groups** → `./references/streams.md`
- **Cache annotations + Redis backend config** → `./references/caching.md`

### 3. Apply Quarkus Redis Best Practices

- Prefer the **type-safe Data Source** APIs (`RedisDataSource` / `ReactiveRedisDataSource`) over raw string serialization.
- In reactive apps, **don’t call blocking Redis APIs** from the event loop; use `ReactiveRedisDataSource`.
- Keep production Redis config under `%prod.` so **Dev Services stays enabled** in dev/test.
- For Pub/Sub subscribers, manage lifecycle explicitly (subscribe on startup, unsubscribe on shutdown).
- Be explicit about serialization: complex types rely on JSON codecs (Jackson) unless you provide a custom codec.

### 4. Validate Before Returning

- Confirm the correct dependency: `quarkus-redis-client` (and `quarkus-redis-cache` only if using Redis cache backend).
- Ensure reactive vs imperative choice matches the app’s execution model (don’t mix blocking into reactive flows).
- Verify Redis connection config: `quarkus.redis.hosts` (and optionally named clients via `quarkus.redis.<name>.hosts`).
- For caching, confirm the cache backend selection (`quarkus.cache.type` or per-cache overrides) matches intent.

## References

- **[data-source.md](./references/data-source.md)** — typed command groups (values/hashes/lists/sets/sorted-set/geo), TTL
- **[reactive.md](./references/reactive.md)** — `ReactiveRedisDataSource`, `Uni`/`Multi`, composition and pipelining
- **[pubsub.md](./references/pubsub.md)** — publish/subscribe patterns and lifecycle
- **[streams.md](./references/streams.md)** — Redis Streams, consumer groups, acknowledgments
- **[caching.md](./references/caching.md)** — Quarkus cache annotations, Redis backend config, TTL

## Related Skills

- **quarkus-rest** — expose Redis-backed resources via REST
- **quarkus-messaging** — when you need Kafka/AMQP instead of Redis Pub/Sub
- **quarkus-security** — securing endpoints that use Redis-backed state
