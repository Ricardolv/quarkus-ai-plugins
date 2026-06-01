# Reactive Redis — `ReactiveRedisDataSource`

Use `io.quarkus.redis.datasource.ReactiveRedisDataSource` when:
- you’re in a **reactive** Quarkus app (RESTEasy Reactive endpoints, reactive messaging, etc.)
- you need **non-blocking** Redis calls returning `Uni<T>` / `Multi<T>`

The imperative `RedisDataSource` is blocking and should not run on the event loop.

## Basic pattern

```java
import io.quarkus.redis.datasource.ReactiveRedisDataSource;
import io.quarkus.redis.datasource.value.ReactiveValueCommands;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class ReactiveCounterService {
    private final ReactiveValueCommands<String, Long> values;

    public ReactiveCounterService(ReactiveRedisDataSource ds) {
        this.values = ds.value(Long.class);
    }

    public Uni<Long> increment(String key) {
        return values.incr(key);
    }

    public Uni<Long> get(String key) {
        return values.get(key).onItem().ifNull().continueWith(0L);
    }
}
```

## Composing operations (pipelining-style)

Redis itself can pipeline commands; from the application side you typically **compose** `Uni`s so the flow stays non-blocking:

```java
public Uni<Void> putWithTtl(String key, Person value) {
    return values.set(key, value)
        .chain(() -> keys.expire(key, 60))
        .replaceWithVoid();
}
```

Where:
- `values` comes from `ds.value(Person.class)`
- `keys` comes from `ds.key()`

## Choosing the right group (reactive)

Reactive groups mirror the imperative ones:
- `ds.value(...)` → `ReactiveValueCommands<K, V>`
- `ds.hash(...)` → `ReactiveHashCommands<K, F, V>`
- `ds.pubsub(...)` → `ReactivePubSubCommands<V>`
- `ds.stream(...)` → `ReactiveStreamCommands<K, F, V>`

## Multiple Redis instances (named clients)

Configure named clients:

```properties
quarkus.redis.primary.hosts=redis://primary:6379
quarkus.redis.secondary.hosts=redis://secondary:6379
```

Inject the right one with `@RedisClientName`:

```java
import io.quarkus.redis.RedisClientName;
import io.quarkus.redis.datasource.ReactiveRedisDataSource;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class MultiRedisExample {
    @Inject
    @RedisClientName("primary")
    ReactiveRedisDataSource primary;
}
```

## Common pitfalls

- **Accidentally blocking**: don’t call `RedisDataSource` from a reactive endpoint. Use `ReactiveRedisDataSource` or move the call to a worker thread.
- **Chatty round-trips**: if you need multiple values, prefer Redis commands that fetch them in one shot (e.g., multi-get style operations in the relevant group) instead of N sequential calls.
- **Serialization surprises**: complex types are commonly JSON-encoded; verify object mapper compatibility and keep cached DTOs stable.
