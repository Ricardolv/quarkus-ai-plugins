# Caching — `quarkus-cache` annotations with Redis backend

Quarkus provides **annotation-driven caching** via `quarkus-cache`:
- `@CacheResult` — cache method return value
- `@CacheInvalidate` — invalidate one cache key
- `@CacheInvalidateAll` — invalidate all entries for a cache
- `@CacheKey` — define which method parameters compose the cache key

By default, Quarkus Cache uses **Caffeine** (in-memory). For multi-instance deployments, you can use Redis as a backend via `quarkus-redis-cache` (preview).

## Dependencies

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-cache</artifactId>
</dependency>
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-redis-cache</artifactId>
</dependency>
```

## Basic usage

```java
import io.quarkus.cache.CacheInvalidate;
import io.quarkus.cache.CacheInvalidateAll;
import io.quarkus.cache.CacheKey;
import io.quarkus.cache.CacheResult;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class WeatherService {

    @CacheResult(cacheName = "weather-cache")
    public Weather get(@CacheKey String city, @CacheKey String unit) {
        return callExternalProvider(city, unit);
    }

    @CacheInvalidate(cacheName = "weather-cache")
    public void evict(String city, String unit) {
        // cache key is built from @CacheKey parameters
    }

    @CacheInvalidateAll(cacheName = "weather-cache")
    public void evictAll() {
    }
}
```

## Selecting Redis as cache backend

Depending on your setup, you can set Redis as:
- the **default** backend for all caches, or
- a **per-cache** backend override

Common configuration:

```properties
# Default cache backend (can be caffeine|redis|infinispan)
quarkus.cache.type=redis

# Or per-cache override:
# quarkus.cache.weather-cache.type=redis
```

## Redis backend configuration

The Redis cache backend uses the Redis client configuration (`quarkus.redis.*`), so either configure it explicitly or rely on **Dev Services** in dev/test.

### Production Redis connection

```properties
%prod.quarkus.redis.hosts=redis://redis:6379
```

### Cache entry TTL (recommended)

```properties
# Default configuration
quarkus.cache.redis.expire-after-write=10s

# Per-cache configuration
quarkus.cache.redis.weather-cache.expire-after-write=1h
```

If you don’t configure eviction (`expire-after-*`), entries may live indefinitely unless you invalidate them via annotations.

### Key/value types (serialization)

The backend stores values in Redis and may need explicit types for serialization/deserialization:

```properties
quarkus.cache.redis.key-type=java.lang.String
quarkus.cache.redis.value-type=org.acme.Weather

quarkus.cache.redis.weather-cache.key-type=java.lang.String
quarkus.cache.redis.weather-cache.value-type=org.acme.Weather
```

### Key prefix

By default, keys are stored as:

`cache:{cache-name}:{cache-key}`

You can override the prefix:

```properties
quarkus.cache.redis.prefix=my-cache-{cache-name}
```

### Using a separate Redis for cache

If you already have multiple named Redis clients, you can select which one backs the cache:

```properties
quarkus.cache.redis.client-name=my-redis-for-cache
```

## Common pitfalls

- **Using Redis backend without TTL** → memory growth and stale data; configure `expire-after-write` or invalidate.
- **Caching mutable entities** → cache stable DTOs; version fields if schemas evolve.
- **Over-caching** → cache only expensive, deterministic computations; avoid caching per-request secrets or identity-bound responses without including identity in the key.
