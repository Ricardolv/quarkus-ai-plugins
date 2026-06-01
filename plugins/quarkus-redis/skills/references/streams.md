# Redis Streams — XADD/XREAD/XREADGROUP and consumer groups

Redis Streams are a good fit when you need:
- **durable** message delivery
- **consumer groups** (work distribution)
- **acknowledgements** and retry/claim patterns

In Quarkus, Streams commands live in the **stream group**:

- imperative: `StreamCommands<K, F, V>` from `RedisDataSource`
- reactive: `ReactiveStreamCommands<K, F, V>` from `ReactiveRedisDataSource`

## Getting a Streams command group

Most apps use string keys and string fields; pick the **value type** once:

```java
import io.quarkus.redis.datasource.ReactiveRedisDataSource;
import io.quarkus.redis.datasource.stream.ReactiveStreamCommands;

ReactiveStreamCommands<String, String, String> stream = reactiveDs.stream(String.class);
```

For imperative code:

```java
import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.stream.StreamCommands;

StreamCommands<String, String, String> stream = ds.stream(String.class);
```

## Producing — `XADD`

Add an entry with field/value pairs:

```java
import java.util.Map;

stream.xadd("orders", Map.of(
  "orderId", "o-123",
  "type", "CREATED"
));
```

For reactive, the call returns a `Uni<?>` (await/subscribe as appropriate).

## Consumer groups — create and read

### 1) Create a group (one-time init)

Create a consumer group for a stream (often on startup). The `from` parameter is typically:
- `"0"` to read from the beginning
- `"$"` to start from new messages only

```java
stream.xgroupCreate("orders", "orders-workers", "$");
```

### 2) Read as a consumer — `XREADGROUP`

To read new messages for the group, pass `">"` as the id:

```java
var messages = stream.xreadgroup("orders-workers", "worker-1", "orders", ">");
```

If you need to re-process pending messages, you can read from `"0"` (or inspect pending entries first).

## Acknowledging — `XACK`

After successful processing, acknowledge the message IDs so they leave the PEL (pending entries list):

```java
stream.xack("orders", "orders-workers", "1700000000000-0");
```

In reactive flows, a common pattern is:

```java
return stream.xreadgroup("orders-workers", "worker-1", "orders", ">")
  .onItem().transformToUni(messages ->
    process(messages)
      .chain(() -> ackAll(messages))
  );
```

## Retry / stuck message handling

Streams offer primitives to deal with failures:
- `XPENDING` to inspect pending messages
- `XCLAIM` / `XAUTOCLAIM` to transfer ownership of old pending messages to another consumer

Use these when consumers crash after receiving messages but before acknowledging.

## Common pitfalls

- **Forgetting to `XACK`** → messages remain pending and may be redelivered.
- **Using Pub/Sub when you need durability** → use Streams for at-least-once processing.
- **Blocking in reactive consumption** → keep handlers non-blocking or offload to worker threads.
- **No backpressure strategy** → bound batch sizes via `XReadGroupArgs`/`XReadArgs` when appropriate.
