# Event Bus — Inter-module Communication in Quarkus

Use the Quarkus Event Bus when modules need to communicate **asynchronously** without direct dependency on each other’s implementations.

## Basics

- **`send`**: point-to-point (one consumer, round-robin if multiple)
- **`publish`**: pub/sub (all consumers)
- **`request`**: request/reply (returns a `Uni<T>`)

## Recommended Modulith Pattern

- Define **addresses** and **payload types** in `*-api` modules
- Implement **consumers** in implementation modules
- Keep payloads stable (versioned events if needed)

Example: `orders-api`:

```java
package com.myco.orders.api;

public final class OrdersAddresses {
  public static final String ORDER_TRANSITION = "orders.transition";
  public static final String ORDER_QUERY_STATE = "orders.query.state";
  private OrdersAddresses() {}
}
```

```java
package com.myco.orders.api;

public record OrderTransitionCommand(String orderId, String targetState) {}
```

## Consuming Events (`@ConsumeEvent`)

By default, `@ConsumeEvent` runs on the Vert.x event loop and must be non-blocking.

```java
import com.myco.orders.api.OrderTransitionCommand;
import com.myco.orders.api.OrdersAddresses;
import io.quarkus.vertx.ConsumeEvent;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class OrdersTransitionConsumer {

  @ConsumeEvent(OrdersAddresses.ORDER_TRANSITION)
  public void onTransition(OrderTransitionCommand cmd) {
    // non-blocking work only
  }
}
```

If you need blocking work (DB, HTTP), use `blocking = true`:

```java
@ConsumeEvent(value = OrdersAddresses.ORDER_TRANSITION, blocking = true)
public void onTransitionBlocking(OrderTransitionCommand cmd) {
  // safe for blocking I/O
}
```

## Sending / Requesting (`EventBus`)

```java
import com.myco.orders.api.OrderTransitionCommand;
import com.myco.orders.api.OrdersAddresses;
import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.core.eventbus.EventBus;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrdersGateway {

  @Inject
  EventBus bus;

  public void transition(OrderTransitionCommand cmd) {
    bus.send(OrdersAddresses.ORDER_TRANSITION, cmd);
  }

  public Uni<String> currentState(String orderId) {
    return bus.<String>request(OrdersAddresses.ORDER_QUERY_STATE, orderId)
        .onItem().transform(msg -> msg.body());
  }
}
```

## Best Practices

- **Avoid circular dependencies**: consumers live in implementation modules; addresses/payloads live in `*-api`.
- **Idempotency**: event delivery can be repeated; make transitions idempotent or guarded by optimistic locking.
- **Payload discipline**:
  - keep payloads small and stable
  - don’t publish internal entity types
- **Don’t use Event Bus across services**: it is in-process. For cross-service boundaries, use Kafka/AMQP.

## Troubleshooting

- If events silently don’t arrive, confirm the consumer bean is discovered (indexing / Jandex in multi-module builds).
- If you see blocked event loop warnings, ensure blocking code is not running on the event loop (use `blocking = true`).
