# Event-Driven Transitions — Quarkus Event Bus & Reactive Messaging

Use this pattern when state transitions are triggered by asynchronous events:
- domain events inside the same application
- commands/events from Kafka/RabbitMQ/AMQP
- schedules or external systems

## Option A: Quarkus Event Bus (`@ConsumeEvent`)

The Quarkus Event Bus is great for **in-process** async decoupling.

### Consumer: `@ConsumeEvent`

```java
import io.quarkus.vertx.ConsumeEvent;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class OrderTransitionConsumer {

  // Runs on the Vert.x event loop by default (must be non-blocking)
  @ConsumeEvent("order.transition")
  public void onTransition(OrderTransitionCommand cmd) {
    // validate + apply transition (prefer transactional service method)
  }
}
```

If your handler does blocking work (DB writes, HTTP calls), mark it as blocking:

```java
@ConsumeEvent(value = "order.transition", blocking = true)
public void onTransitionBlocking(OrderTransitionCommand cmd) {
  // safe for blocking I/O
}
```

### Sender: inject `EventBus`

```java
import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.core.eventbus.EventBus;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrderTransitionPublisher {

  @Inject
  EventBus bus;

  public void fireAndForget(OrderTransitionCommand cmd) {
    bus.send("order.transition", cmd);
  }

  public void broadcast(OrderTransitionCommand cmd) {
    bus.publish("order.transition", cmd);
  }

  public Uni<String> requestReply(String orderId) {
    return bus.<String>request("order.query.state", orderId)
        .onItem().transform(msg -> msg.body());
  }
}
```

## Option B: Reactive Messaging (`@Incoming`)

Use this when transitions come from a broker (Kafka/AMQP) and you need durability, retries, DLQ, etc.

```java
import org.eclipse.microprofile.reactive.messaging.Incoming;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class OrderEventsConsumer {

  @Incoming("order-events")
  public void onEvent(OrderEvent event) {
    // translate event -> transition command
  }
}
```

If the handler is blocking, use `@Blocking` or offload work explicitly (see the messaging skill for details).

## Patterns for Safe Transitions

### 1) Command → Transition method (single entry point)

Don’t scatter state updates across multiple handlers; funnel transitions through one transactional method.

### 2) Idempotency

Event delivery can be at-least-once. Recommended:
- store an event/command ID and ignore duplicates
- or use compare-and-swap updates (`WHERE state = expected`)

### 3) Outbox pattern for publishing downstream events

When a transition must publish an event:
- write transition + outbox record in the same DB transaction
- publish outbox asynchronously

## Common Pitfalls

- Blocking work on the event loop (Event Bus default): use `blocking = true` or an async approach.
- Missing concurrency controls: optimistic locking / idempotency is mandatory in event-driven designs.
- Overusing Event Bus for cross-service comms: use Kafka/AMQP for service boundaries; keep Event Bus in-process.
