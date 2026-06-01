# RedisDataSource — Type-safe command groups

This reference focuses on the **imperative** (blocking) Redis Data Source API:

- `io.quarkus.redis.datasource.RedisDataSource`
- Typed command groups such as `value(...)`, `hash(...)`, `list(...)`, `set(...)`, `sortedSet(...)`, `geo(...)`, `key()`

If you’re in a reactive pipeline, use `ReactiveRedisDataSource` instead. See `reactive.md`.

## Getting the right command group

The API is organized into **groups**. You pick a group and the value type(s) once, then reuse it:

```java
import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.hash.HashCommands;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class PersonIndex {
    private static final String KEY = "persons";

    private final HashCommands<String, String, Person> hash;

    public PersonIndex(RedisDataSource ds) {
        this.hash = ds.hash(Person.class);
    }

    public void put(String id, Person p) {
        hash.hset(KEY, id, p);
    }

    public Person get(String id) {
        return hash.hget(KEY, id);
    }
}
```

## Values (Redis Strings)

Values are for more than Java strings: use them for JSON objects, counters, and `byte[]`.

```java
import io.quarkus.redis.datasource.value.ValueCommands;

ValueCommands<String, BusinessObject> values = ds.value(BusinessObject.class);
values.set("bo:42", new BusinessObject("42"));
BusinessObject bo = values.get("bo:42");
```

Common patterns:
- **Counters**: `ValueCommands<String, Long> values = ds.value(Long.class); values.incr("counter:xyz");`
- **TTL (cache-like)**: `setex(key, seconds, value)` or `set(key, value, new SetArgs().ex(60))`
- **Binary**: `ds.value(byte[].class)` for images/blobs

## Hashes

Hashes are a good fit for grouping many fields under one key.

```java
import io.quarkus.redis.datasource.hash.HashCommands;

HashCommands<String, String, String> hash = ds.hash(String.class);
hash.hset("user:42", "email", "ana@example.com");
String email = hash.hget("user:42", "email");
```

## Lists / Sets / Sorted Sets

Use the data structure that matches your access pattern:
- **List**: ordered, duplicates allowed, push/pop
- **Set**: unique members, membership checks
- **Sorted Set**: ranking/leaderboards (score + member)

Example (sorted set leaderboard):

```java
import io.quarkus.redis.datasource.sortedset.SortedSetCommands;

SortedSetCommands<String, String> zset = ds.sortedSet(String.class);
zset.zadd("leaderboard", 10.5, "ana");
zset.zadd("leaderboard", 12.0, "bruno");
var top = zset.zrevrange("leaderboard", 0, 9);
```

## Geo

Geo commands let you store coordinates and query by distance.

```java
import io.quarkus.redis.datasource.geo.GeoCommands;
import io.quarkus.redis.datasource.geo.GeoPosition;

GeoCommands<String, String> geo = ds.geo(String.class);
geo.geoadd("stores", new GeoPosition(-46.6333, -23.5505), "sp");
// ... then use geodist / geosearch depending on needs
```

## Expiration, TTL, and key management

For key-level operations (expiration, TTL, exists), use the **key** group:

```java
import io.quarkus.redis.datasource.keys.KeyCommands;

KeyCommands<String> keys = ds.key();
keys.expire("bo:42", 60);
long ttlSeconds = keys.ttl("bo:42");
```

## Serialization notes (JSON, generics, codecs)

- Complex types are typically encoded as **JSON** (Jackson) by default.
- For **generics** (e.g., `List<Person>`), prefer `TypeReference`:

```java
import com.fasterxml.jackson.core.type.TypeReference;
import io.quarkus.redis.datasource.hash.HashCommands;

HashCommands<String, String, java.util.List<Person>> hash =
    ds.hash(new TypeReference<java.util.List<Person>>() {});
```

- For non-JSON encodings, provide a custom codec implementing `io.quarkus.redis.datasource.codecs.Codec`.

## Common pitfalls

- Using `RedisDataSource` inside reactive code paths (event loop) → switch to `ReactiveRedisDataSource`.
- Forgetting TTL/eviction strategy → values never expire unless you configure expiration or invalidation.
- Treating Redis as a relational store → model keys intentionally (prefixing, versioning, and clear ownership).
