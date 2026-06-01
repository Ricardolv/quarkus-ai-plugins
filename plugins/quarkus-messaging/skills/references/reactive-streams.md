# Reactive Streams — Quarkus Messaging

## @Incoming / @Outgoing Wiring

SmallRye Reactive Messaging connects channels at build time. `@Incoming` reads from a channel; `@Outgoing` publishes to one.

### Consumer (no output)

```java
@ApplicationScoped
public class PriceConsumer {

    @Incoming("prices")
    public void consume(double price) { /* fire-and-forget */ }

    @Incoming("orders")
    public Uni<Void> consumeAsync(Order order) {
        return orderService.process(order);   // non-blocking
    }
}
```

### Producer (no input)

```java
@ApplicationScoped
public class PriceGenerator {

    @Outgoing("generated-prices")
    public Multi<Double> generate() {
        return Multi.createFrom().ticks().every(Duration.ofSeconds(1))
            .map(tick -> ThreadLocalRandom.current().nextDouble(0, 100));
    }
}
```

### Processor (input → output)

```java
@ApplicationScoped
public class EnrichmentProcessor {

    @Incoming("raw-events")
    @Outgoing("enriched-events")
    public EnrichedEvent enrich(RawEvent event) {
        return new EnrichedEvent(event, LocalDateTime.now());   // synchronous
    }

    @Incoming("orders")
    @Outgoing("invoices")
    public Uni<Invoice> processAsync(Order order) {
        return billingService.generateInvoice(order);           // async
    }
}
```

### Multi-to-Multi Stream Transformation

```java
@Incoming("prices")
@Outgoing("average-prices")
public Multi<Double> computeMovingAverage(Multi<Double> prices) {
    return prices
        .group().intoLists().of(10)                 // buffer 10 items
        .map(window -> window.stream()
            .mapToDouble(Double::doubleValue)
            .average().orElse(0.0));
}
```

## Emitter<T> — Programmatic Publishing

Inject `Emitter<T>` to publish from any CDI bean or REST resource:

```java
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;

@ApplicationScoped
public class OrderService {

    @Inject
    @Channel("orders-out")
    Emitter<Order> orderEmitter;

    // Fire-and-forget
    public void publish(Order order) {
        orderEmitter.send(order);
    }

    // Async with completion callback
    public CompletionStage<Void> publishAsync(Order order) {
        return orderEmitter.send(Message.of(order));
    }

    // Reactive (Uni)
    public Uni<Void> publishReactive(Order order) {
        return Uni.createFrom().completionStage(orderEmitter.send(Message.of(order)));
    }
}
```

### @MutinyEmitter — Reactive Emitter

```java
import io.smallrye.reactive.messaging.MutinyEmitter;

@Inject
@Channel("orders-out")
MutinyEmitter<Order> emitter;

public Uni<Void> publish(Order order) {
    return emitter.send(order);    // returns Uni<Void> natively
}
```

## @OnOverflow — Backpressure Strategy

Control what happens when the downstream consumer is slower than the producer:

```java
import org.eclipse.microprofile.reactive.messaging.OnOverflow;

@Inject
@Channel("high-volume")
@OnOverflow(value = OnOverflow.Strategy.BUFFER, bufferSize = 500)
Emitter<Event> emitter;
```

| Strategy | Behaviour |
|---|---|
| `BUFFER` | Buffer up to `bufferSize` items; drops oldest when full |
| `DROP` | Silently drop new items when buffer full |
| `FAIL` | Throw `BackPressureFailure` when buffer full |
| `LATEST` | Keep only the most recent item |
| `NONE` | No backpressure — use with caution |
| `UNBOUNDED_BUFFER` | Unlimited buffer — risk of OOM under sustained load |

## Acknowledgment Strategies

Control when a message is considered "processed":

```java
import org.eclipse.microprofile.reactive.messaging.Acknowledgment;

// Default: ack after method returns (or Uni/CompletionStage resolves)
@Incoming("orders")
@Acknowledgment(Acknowledgment.Strategy.POST_PROCESSING)
public Uni<Void> process(Order order) { ... }

// Ack before method runs (message is lost if method throws)
@Incoming("events")
@Acknowledgment(Acknowledgment.Strategy.PRE_PROCESSING)
public void handle(Event event) { ... }

// Manual ack — full control
@Incoming("payments")
@Acknowledgment(Acknowledgment.Strategy.MANUAL)
public Uni<Void> processPayment(Message<Payment> message) {
    return paymentService.process(message.getPayload())
        .chain(() -> message.ack())
        .onFailure().recoverWithUni(ex -> message.nack(ex));
}
```

## In-Memory Channels (No Broker)

Connect two beans within the same JVM using a simple channel name with no connector:

```java
@ApplicationScoped
public class Producer {

    @Outgoing("internal-events")
    public Multi<String> produce() {
        return Multi.createFrom().items("a", "b", "c");
    }
}

@ApplicationScoped
public class Consumer {

    @Incoming("internal-events")
    public void consume(String item) {
        System.out.println("Got: " + item);
    }
}
```

No `mp.messaging.*` configuration needed — SmallRye wires them automatically.

## Message<T> — Full Envelope Access

```java
@Incoming("orders")
public Uni<Void> consume(Message<Order> message) {
    Order order = message.getPayload();

    // Access metadata (connector-specific)
    message.getMetadata(IncomingKafkaRecordMetadata.class)
        .ifPresent(m -> log.info("offset={}", m.getOffset()));

    return doWork(order)
        .chain(message::ack)
        .onFailure().recoverWithUni(ex -> message.nack(ex));
}
```

## Common Pitfalls

- **Channel name typo** — a mismatch between `@Incoming("name")` and `mp.messaging.incoming.name.*` causes a startup failure with a clear error; double-check spelling
- **`Emitter<T>` injected in constructor** — field injection only; constructor injection causes `NullPointerException` because the emitter is not ready at construction time
- **`Multi<T>` producer called multiple times** — the `@Outgoing` method must return a single `Multi` (the stream), not be called per-message; it is invoked once at startup
- **Forgetting `@Blocking`** — any synchronous I/O (JPA, REST call via blocking client) in a `@Incoming` method starves the Vert.x event loop without `@Blocking`
