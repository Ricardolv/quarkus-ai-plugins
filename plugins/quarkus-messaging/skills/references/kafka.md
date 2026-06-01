# Kafka — Quarkus Messaging (SmallRye Reactive Messaging)

## Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-messaging-kafka</artifactId>
</dependency>
```

## Basic Consumer

```java
import org.eclipse.microprofile.reactive.messaging.Incoming;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class PriceConsumer {

    @Incoming("prices")
    public void consume(double price) {
        System.out.println("Received price: " + price);
    }
}
```

```properties
mp.messaging.incoming.prices.connector=smallrye-kafka
mp.messaging.incoming.prices.topic=prices-topic
mp.messaging.incoming.prices.group.id=price-consumer-group
mp.messaging.incoming.prices.value.deserializer=org.apache.kafka.common.serialization.DoubleDeserializer
```

## Basic Producer

```java
import org.eclipse.microprofile.reactive.messaging.Outgoing;
import io.smallrye.mutiny.Multi;
import jakarta.enterprise.context.ApplicationScoped;
import java.time.Duration;

@ApplicationScoped
public class PriceGenerator {

    @Outgoing("generated-prices")
    public Multi<Double> generate() {
        return Multi.createFrom().ticks().every(Duration.ofSeconds(1))
            .map(tick -> Math.random() * 100);
    }
}
```

```properties
mp.messaging.outgoing.generated-prices.connector=smallrye-kafka
mp.messaging.outgoing.generated-prices.topic=prices-topic
mp.messaging.outgoing.generated-prices.value.serializer=org.apache.kafka.common.serialization.DoubleSerializer
```

## JSON Serialization with Jackson

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-messaging-kafka</artifactId>
</dependency>
<!-- Jackson serializer is included automatically -->
```

```properties
mp.messaging.incoming.orders.connector=smallrye-kafka
mp.messaging.incoming.orders.topic=orders
mp.messaging.incoming.orders.value.deserializer=io.quarkus.kafka.client.serialization.JsonbDeserializer
mp.messaging.incoming.orders.orders.value.deserializer.order-type=com.example.Order

# Or using Jackson (preferred):
mp.messaging.incoming.orders.value.deserializer=io.quarkus.kafka.client.serialization.ObjectMapperDeserializer
mp.messaging.incoming.orders.value.deserializer.type=com.example.Order

mp.messaging.outgoing.orders-out.connector=smallrye-kafka
mp.messaging.outgoing.orders-out.topic=orders-processed
mp.messaging.outgoing.orders-out.value.serializer=io.quarkus.kafka.client.serialization.ObjectMapperSerializer
```

## Accessing Full Kafka Record (Key, Headers, Metadata)

```java
import io.smallrye.reactive.messaging.kafka.KafkaRecord;
import org.eclipse.microprofile.reactive.messaging.Message;
import org.apache.kafka.common.header.Headers;

@Incoming("orders")
public Uni<Void> consume(Message<Order> message) {
    Order order = message.getPayload();

    // Access Kafka-specific metadata
    message.getMetadata(IncomingKafkaRecordMetadata.class).ifPresent(meta -> {
        String topic = meta.getTopic();
        int partition  = meta.getPartition();
        long offset    = meta.getOffset();
        Headers headers = meta.getHeaders();
    });

    return message.ack();   // manual acknowledgment
}
```

## Emitter — Publishing from Business Logic

```java
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrderService {

    @Inject
    @Channel("orders-out")
    Emitter<Order> orderEmitter;

    public void placeOrder(Order order) {
        orderEmitter.send(order);   // fire-and-forget
    }

    public CompletionStage<Void> placeOrderAsync(Order order) {
        return orderEmitter.send(Message.of(order));    // returns completion stage
    }
}
```

## Blocking Consumer

```java
import io.smallrye.common.annotation.Blocking;

@ApplicationScoped
public class OrderProcessor {

    @Incoming("orders")
    @Blocking                           // runs on worker thread pool, not event loop
    public void process(Order order) {
        // safe to call blocking code (JPA, synchronous HTTP, etc.)
        orderRepository.save(order);
    }
}
```

## Processor — Consume and Re-Publish

```java
@ApplicationScoped
public class EnrichmentProcessor {

    @Incoming("raw-orders")
    @Outgoing("enriched-orders")
    public Uni<EnrichedOrder> enrich(Order order) {
        return catalogService.fetchDetails(order.productId())
            .map(details -> new EnrichedOrder(order, details));
    }
}
```

## Consumer Groups and Topic Partitions

```properties
mp.messaging.incoming.payments.connector=smallrye-kafka
mp.messaging.incoming.payments.topic=payments
mp.messaging.incoming.payments.group.id=payment-processor-v2

# Dev Services: pre-create topic with 3 partitions
quarkus.kafka.devservices.topic-partitions.payments=3

# Assign specific partitions (advanced)
mp.messaging.incoming.payments.partitions=0,1
```

## Kafka Dev Services (Redpanda)

No broker needed in dev/test — Quarkus starts a Redpanda container automatically:

```properties
# Enabled by default when quarkus-messaging-kafka is present
# Override to disable:
quarkus.kafka.devservices.enabled=false

# Use a specific Redpanda image version:
quarkus.kafka.devservices.image-name=docker.redpanda.com/redpandadata/redpanda:v23.3.0

# Pre-create topics in Dev Services:
quarkus.kafka.devservices.topic-partitions.orders=3
quarkus.kafka.devservices.topic-partitions.payments=1
```

## @Retry

```java
import io.smallrye.faulttolerance.api.Retry;

@Incoming("orders")
@Retry(delay = 200, maxRetries = 3)   // retries up to 3 times with 200ms delay
public void process(Order order) {
    externalService.call(order);       // retried on exception
}
```

## Common Pitfalls

- **Channel name ≠ topic name** — channel is the logical name in code; topic is the Kafka topic; they can differ (and often should)
- **Missing `group.id`** — without a consumer group, each restart creates a new anonymous group and reads from the beginning
- **Blocking on event loop** — missing `@Blocking` on a slow consumer causes event loop starvation and timeout errors
- **Serializer class not found** — use fully-qualified class name and verify the class is on the classpath
- **Auto-commit with manual ack** — do not mix `enable.auto.commit=true` (default) with `Acknowledgment.Strategy.MANUAL`; set `enable.auto.commit=false` when doing manual ack
