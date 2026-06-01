# Pub/Sub — publish and subscribe

Quarkus exposes Redis Pub/Sub via the **pubsub group** of the data source:

- imperative: `PubSubCommands<V> pub = ds.pubsub(MyType.class);`
- reactive: `ReactivePubSubCommands<V> pub = reactiveDs.pubsub(MyType.class);`

Use Pub/Sub for **ephemeral notifications** (fan-out). If you need durability and replay, use **Redis Streams** instead (`streams.md`).

## Imperative Pub/Sub (type-safe)

Pattern:
- subscribe at startup (so your subscriber is active immediately)
- implement a `Consumer<V>` callback
- unsubscribe on shutdown

```java
import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.pubsub.PubSubCommands;
import jakarta.annotation.PreDestroy;
import jakarta.enterprise.context.ApplicationScoped;
import io.quarkus.runtime.Startup;

import java.util.function.Consumer;

public final class Notification {
    public String key;
    public String payload;
}

@ApplicationScoped
@Startup
public class NotificationSubscriber implements Consumer<Notification> {

    private final PubSubCommands<Notification> pub;
    private final PubSubCommands.RedisSubscriber subscriber;

    public NotificationSubscriber(RedisDataSource ds) {
        this.pub = ds.pubsub(Notification.class);
        this.subscriber = pub.subscribe("notifications", this);
    }

    @Override
    public void accept(Notification notification) {
        // Handle notification. Keep it fast; offload blocking work elsewhere.
    }

    @PreDestroy
    public void shutdown() {
        subscriber.unsubscribe();
    }
}
```

Publishing:

```java
import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.pubsub.PubSubCommands;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class NotificationPublisher {
    private final PubSubCommands<Notification> pub;

    public NotificationPublisher(RedisDataSource ds) {
        this.pub = ds.pubsub(Notification.class);
    }

    public void publish(Notification n) {
        pub.publish("notifications", n);
    }
}
```

## Reactive Pub/Sub

Reactive subscription returns a `Uni` with a subscriber handle. Your message callback must not block.

```java
import io.quarkus.redis.datasource.ReactiveRedisDataSource;
import io.quarkus.redis.datasource.pubsub.ReactivePubSubCommands;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import io.quarkus.runtime.Startup;

@ApplicationScoped
@Startup
public class ReactiveSubscriber {
    private final ReactivePubSubCommands<Notification> pub;
    private ReactivePubSubCommands.ReactiveRedisSubscriber subscriber;

    public ReactiveSubscriber(ReactiveRedisDataSource ds) {
        this.pub = ds.pubsub(Notification.class);
        this.pub.subscribe("notifications", n -> {
            // non-blocking handler
        }).subscribe().with(s -> this.subscriber = s);
    }

    public Uni<Void> publish(Notification n) {
        return pub.publish("notifications", n).replaceWithVoid();
    }
}
```

## Pattern subscriptions

If you need wildcard topics (e.g., `orders.*`), use the pattern subscription APIs from the pubsub commands group (pattern subscribe / psubscribe). Prefer explicit channel names when possible.

## Common pitfalls

- **Doing blocking work in the subscriber callback** → offload to a worker pool or enqueue to a messaging system.
- **Assuming delivery guarantees** → Pub/Sub does not persist messages; consumers that are offline miss messages.
- **Using Pub/Sub where Streams fit better** → if you need durability, retries, or consumer groups, use Streams.
