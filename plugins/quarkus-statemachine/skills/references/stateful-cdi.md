# Stateful CDI State Machine — In-Process Workflow Pattern

Use this pattern when:
- the workflow is **local** to one service
- the state space is small and transitions are well-defined
- you need strong transactional consistency with your persistence model

## Core Idea

- Model the lifecycle as an `enum State`
- Declare allowed transitions explicitly (for example, `Map<State, Set<State>>`)
- Apply transitions through a single service method that:
  - validates the transition
  - persists state in a transaction
  - optionally emits an event after commit

## Example: Enum State + Transition Rules

```java
public enum OrderState {
  NEW,
  RESERVED,
  PAID,
  SHIPPED,
  CANCELLED
}
```

```java
import java.util.EnumMap;
import java.util.EnumSet;
import java.util.Map;
import java.util.Set;

public final class OrderTransitions {

  public static final Map<OrderState, Set<OrderState>> ALLOWED = new EnumMap<>(OrderState.class);

  static {
    ALLOWED.put(OrderState.NEW, EnumSet.of(OrderState.RESERVED, OrderState.CANCELLED));
    ALLOWED.put(OrderState.RESERVED, EnumSet.of(OrderState.PAID, OrderState.CANCELLED));
    ALLOWED.put(OrderState.PAID, EnumSet.of(OrderState.SHIPPED));
    ALLOWED.put(OrderState.SHIPPED, EnumSet.noneOf(OrderState.class));
    ALLOWED.put(OrderState.CANCELLED, EnumSet.noneOf(OrderState.class));
  }

  private OrderTransitions() {}
}
```

## Applying a Transition (Transactional)

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class OrderWorkflow {

  @Transactional
  public void transition(Order order, OrderState target) {
    OrderState current = order.state;
    if (!OrderTransitions.ALLOWED.getOrDefault(current, Set.of()).contains(target)) {
      throw new IllegalStateException("Invalid transition " + current + " -> " + target);
    }

    order.state = target;
    // persist `order` using your persistence approach (Panache/JPA/etc)
    // emit domain event after commit (outbox pattern recommended for messaging)
  }
}
```

## Persistence Patterns

### 1) Store only the current state

Most common approach:
- table/document includes `state` column
- transition updates the row/document

### 2) Store state + history

If you need auditability:
- append a row per transition (history table)
- keep current state in the aggregate row for fast reads

### 3) Outbox for reliable events

If a transition must emit an event to Kafka/AMQP:
- write an outbox record in the **same transaction**
- a separate publisher forwards outbox → broker

## Concurrency & Idempotency

State machines tend to be hit by concurrent commands/events. Good defaults:

- **Optimistic locking**: add a version column/field and reject stale updates.
- **Idempotency key**: for external commands, store a command ID to prevent duplicates.
- **Compare-and-swap transitions**: update with `WHERE state = :expectedState` semantics.

## When This Pattern Is Not Enough

If the workflow spans long time (hours/days), needs timers, or must survive restarts with retries:
- prefer **Temporal** (see `temporal.md`)

If transitions are driven by many asynchronous sources (Kafka, HTTP, schedules):
- adopt an event-driven design (see `event-driven-transitions.md`)
