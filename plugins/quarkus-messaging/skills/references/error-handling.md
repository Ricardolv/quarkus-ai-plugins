# Error Handling — Quarkus Messaging

## Failure Strategies Overview

When a `@Incoming` method throws or a `Uni` fails, SmallRye applies the configured failure strategy.

| Strategy | Behaviour |
|---|---|
| `fail` | Propagates the failure — application stops consuming (default for Kafka) |
| `ignore` | Logs the failure and continues with the next message |
| `dead-letter-queue` | Publishes the failed message to a DLQ topic/queue |

## Dead Letter Queue (Kafka)

```properties
mp.messaging.incoming.orders.connector=smallrye-kafka
mp.messaging.incoming.orders.topic=orders
mp.messaging.incoming.orders.failure-strategy=dead-letter-queue
mp.messaging.incoming.orders.dead-letter-queue.topic=orders-dlq
mp.messaging.incoming.orders.dead-letter-queue.key.serializer=org.apache.kafka.common.serialization.StringSerializer
mp.messaging.incoming.orders.dead-letter-queue.value.serializer=org.apache.kafka.common.serialization.StringSerializer
```

```java
@ApplicationScoped
public class OrderConsumer {

    @Incoming("orders")
    public void process(Order order) {
        if (order.amount() < 0) {
            throw new IllegalArgumentException("Negative amount");  // → goes to DLQ
        }
        orderService.save(order);
    }
}
```

Failed messages land in `orders-dlq` with headers:
- `dead-letter-reason` — exception message
- `dead-letter-cause` — stack trace (truncated)
- `dead-letter-topic` — original topic
- `dead-letter-offset` / `dead-letter-partition`

## Dead Letter Queue (AMQP / RabbitMQ)

```properties
# AMQP 1.0
mp.messaging.incoming.payments.connector=smallrye-amqp
mp.messaging.incoming.payments.failure-strategy=dead-letter-queue
mp.messaging.incoming.payments.dead-letter-queue.address=payments-dlq

# RabbitMQ
mp.messaging.incoming.payments.connector=smallrye-rabbitmq
mp.messaging.incoming.payments.failure-strategy=dead-letter-queue
mp.messaging.incoming.payments.dead-letter-queue.exchange.name=payments-dlx
mp.messaging.incoming.payments.dead-letter-queue.routing-key=dead
```

## @Retry — Automatic Retries

```java
import io.smallrye.faulttolerance.api.Retry;

@ApplicationScoped
public class PaymentConsumer {

    @Incoming("payments")
    @Retry(delay = 200, maxRetries = 3, jitter = 50)
    public void process(Payment payment) {
        externalPaymentGateway.charge(payment);   // retried up to 3 times
    }
}
```

Combine `@Retry` with DLQ: after all retries exhausted, the message goes to DLQ:

```properties
mp.messaging.incoming.payments.failure-strategy=dead-letter-queue
mp.messaging.incoming.payments.dead-letter-queue.topic=payments-dlq
```

## Manual nack — Fine-Grained Control

```java
import org.eclipse.microprofile.reactive.messaging.Message;
import org.eclipse.microprofile.reactive.messaging.Acknowledgment;

@ApplicationScoped
public class OrderConsumer {

    @Incoming("orders")
    @Acknowledgment(Acknowledgment.Strategy.MANUAL)
    public Uni<Void> process(Message<Order> message) {
        return orderService.validate(message.getPayload())
            .chain(valid -> {
                if (!valid) {
                    // nack sends to DLQ if failure-strategy=dead-letter-queue
                    return message.nack(new ValidationException("Invalid order"));
                }
                return orderService.save(message.getPayload())
                    .chain(message::ack);
            });
    }
}
```

## Exactly-Once with KafkaTransactions

Prevents duplicate processing and duplicate output on failures:

```properties
# Incoming: disable auto-commit
mp.messaging.incoming.prices-in.connector=smallrye-kafka
mp.messaging.incoming.prices-in.topic=prices
mp.messaging.incoming.prices-in.enable.auto.commit=false
mp.messaging.incoming.prices-in.commit-strategy=ignore
mp.messaging.incoming.prices-in.failure-strategy=ignore

# Outgoing: pooled transactional producer
mp.messaging.outgoing.prices-out.connector=smallrye-kafka
mp.messaging.outgoing.prices-out.topic=prices-enriched
mp.messaging.outgoing.prices-out.pooled-producer=true
```

```java
import io.smallrye.reactive.messaging.kafka.transactions.KafkaTransactions;
import io.smallrye.reactive.messaging.kafka.KafkaRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Incoming;
import org.eclipse.microprofile.reactive.messaging.Message;
import org.eclipse.microprofile.reactive.messaging.OnOverflow;

@ApplicationScoped
public class ExactlyOnceProcessor {

    @Inject
    @Channel("prices-out")
    @OnOverflow(value = OnOverflow.Strategy.BUFFER, bufferSize = 500)
    KafkaTransactions<Integer> txProducer;

    @Incoming("prices-in")
    public Uni<Void> processExactlyOnce(
            Message<ConsumerRecords<String, Integer>> batch) {

        return txProducer.withTransactionAndAck(batch, emitter -> {
            for (ConsumerRecord<String, Integer> record : batch.getPayload()) {
                emitter.send(KafkaRecord.of(record.key(), record.value() + 1));
            }
            return Uni.createFrom().voidItem();
        });
    }
}
```

## Ignore Strategy — Skip Bad Messages

```properties
mp.messaging.incoming.events.failure-strategy=ignore
```

```java
@Incoming("events")
public void handle(Event event) {
    try {
        process(event);
    } catch (Exception e) {
        log.warn("Skipping malformed event: {}", e.getMessage());
        // method returns normally → message is acked; failure-strategy=ignore for unhandled exceptions
    }
}
```

## Custom Failure Handler (Kafka)

```java
import io.smallrye.reactive.messaging.kafka.DeserializationFailureHandler;
import jakarta.enterprise.context.ApplicationScoped;
import io.quarkus.arc.Unremovable;

@ApplicationScoped
@Unremovable
@io.smallrye.common.annotation.Identifier("my-failure-handler")
public class MyDeserializationFailureHandler
        implements DeserializationFailureHandler<Order> {

    @Override
    public Order handleDeserializationFailure(String topic, boolean isKey,
            String deserializer, byte[] data, Exception ex, Headers headers) {
        log.error("Deserialization failed for topic {}: {}", topic, ex.getMessage());
        return null;   // returning null skips the message
    }
}
```

```properties
mp.messaging.incoming.orders.value.deserializer=...
mp.messaging.incoming.orders.value-deserialization-failure-handler=my-failure-handler
```

## Common Pitfalls

- **DLQ topic not pre-created** — Kafka does not auto-create topics by default in production; create `orders-dlq` manually or via `quarkus.kafka.devservices.topic-partitions` in dev
- **`@Retry` without DLQ** — retries exhaust and then the default `fail` strategy halts the consumer; always pair `@Retry` with `failure-strategy=dead-letter-queue`
- **Exactly-once without `commit-strategy=ignore`** — if `enable.auto.commit` is not disabled on the incoming channel, offsets are committed independently of the transaction, breaking the guarantee
- **Manual nack without error propagation** — calling `message.nack(ex)` with `failure-strategy=fail` (default) stops the consumer stream; set `failure-strategy=dead-letter-queue` to reroute instead
