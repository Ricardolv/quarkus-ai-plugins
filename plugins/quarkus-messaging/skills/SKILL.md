---
name: quarkus-messaging
description: >
  Expert guidance for reactive messaging in Quarkus 3.36.0 using SmallRye Reactive Messaging.
  Use when defining message consumers with @Incoming; publishing with @Outgoing or Emitter<T>;
  configuring Kafka connectors (topics, consumer groups, serialization, Dev Services/Redpanda);
  setting up AMQP 1.0 or RabbitMQ connectors; wiring reactive pipelines with Multi/Uni;
  handling failures with Dead Letter Queue, @Retry, and nack strategies; implementing
  exactly-once semantics with KafkaTransactions; or adding observability with Micrometer
  and OpenTelemetry. Follows SmallRye Reactive Messaging conventions.
---

# Quarkus Messaging — SmallRye Reactive Messaging

## Overview

Expert guidance for event-driven architectures in **Quarkus 3.36.0** using **SmallRye Reactive Messaging**. Supports Kafka, RabbitMQ, AMQP 1.0, MQTT, and in-memory channels with a unified `@Incoming` / `@Outgoing` programming model.

**Key Capabilities:**
- `@Incoming` / `@Outgoing` annotations for declarative message wiring
- `Emitter<T>` / `@Channel` for programmatic publishing
- `Multi<T>` and `Uni<T>` return types for reactive pipelines
- `@Blocking` for blocking consumer methods
- Kafka connector: topics, consumer groups, partitions, offsets, serialization
- RabbitMQ connector: exchanges, queues, routing keys
- AMQP 1.0 connector: queues, addresses
- Dead Letter Queue, `@Retry`, manual `nack`, exactly-once with `KafkaTransactions`
- Acknowledgment strategies: `POST_PROCESSING`, `PRE_PROCESSING`, `MANUAL`, `NONE`
- Kafka Dev Services (Redpanda container, auto-topic creation)
- Micrometer metrics + OpenTelemetry tracing

## When to Use

**Consumer setup:**
- "Consume messages from a Kafka topic"
- "Process RabbitMQ messages reactively"
- "Create a message processor that transforms and re-publishes"

**Publisher setup:**
- "Send an event to Kafka when an order is created"
- "Inject an Emitter to publish from a REST endpoint"

**Error handling:**
- "Configure Dead Letter Queue for failed messages"
- "Retry processing up to 3 times before sending to DLQ"

**Advanced:**
- "Implement exactly-once semantics with Kafka transactions"
- "Configure multiple consumer groups for the same topic"

## Getting Started

```xml
<!-- pom.xml — choose broker connector(s) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-messaging-kafka</artifactId>
</dependency>
<!-- or: quarkus-messaging-rabbitmq, quarkus-messaging-amqp -->
```

```java
import org.eclipse.microprofile.reactive.messaging.Incoming;
import org.eclipse.microprofile.reactive.messaging.Outgoing;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class PriceProcessor {

    @Incoming("prices-in")      // reads from the "prices-in" channel
    @Outgoing("prices-out")     // writes to the "prices-out" channel
    public double process(double price) {
        return price * 1.10;    // add 10% markup
    }
}
```

```properties
# application.properties
mp.messaging.incoming.prices-in.connector=smallrye-kafka
mp.messaging.incoming.prices-in.topic=raw-prices
mp.messaging.incoming.prices-in.value.deserializer=org.apache.kafka.common.serialization.DoubleDeserializer

mp.messaging.outgoing.prices-out.connector=smallrye-kafka
mp.messaging.outgoing.prices-out.topic=marked-up-prices
mp.messaging.outgoing.prices-out.value.serializer=org.apache.kafka.common.serialization.DoubleSerializer
```

## Instructions

### 1. Classify the Request

- **Consumer** — `@Incoming`, acknowledgment strategy, blocking consumers
- **Producer** — `@Outgoing`, `Emitter<T>`, `@Channel`, `@OnOverflow`
- **Processor** — `@Incoming` + `@Outgoing` pipeline, `Multi<T>` transformation
- **Kafka config** — connector properties, serialization, consumer groups, Dev Services
- **AMQP/RabbitMQ config** — connector properties, exchange/queue wiring
- **Error handling** — DLQ, `@Retry`, manual `nack`, failure strategies
- **Exactly-once** — `KafkaTransactions`, transactional producers
- **Observability** — Micrometer, OpenTelemetry, channel metrics

### 2. Load Relevant Reference Files

- **Kafka consumers and producers** → `references/kafka.md`
- **AMQP 1.0 and RabbitMQ** → `references/amqp-rabbitmq.md`
- **Reactive stream wiring, Emitter, Multi/Uni pipelines** → `references/reactive-streams.md`
- **DLQ, retry, nack, failure strategies** → `references/error-handling.md`
- **Micrometer metrics and OpenTelemetry** → `references/observability.md`

### 3. Apply SmallRye Reactive Messaging Best Practices

- Always annotate messaging beans with `@ApplicationScoped`
- Use `Uni<Void>` return type for async consumers that don't produce output
- Annotate blocking consumers (JDBC, synchronous libs) with `@Blocking`
- Default acknowledgment strategy is `POST_PROCESSING` — change to `MANUAL` only when you need fine-grained control
- Use `@Channel` + `Emitter<T>` to publish from REST endpoints or services; inject as a field (not constructor)
- For Kafka, prefer JSON serialization with `io.quarkus:quarkus-messaging-kafka` + Jackson serializer
- In dev/test mode, Kafka Dev Services (Redpanda) starts automatically — no Kafka installation needed
- Never block the event loop thread in `@Incoming` methods without `@Blocking`

### 4. Validate Before Returning

- Check that channel names in `@Incoming`/`@Outgoing` match the `mp.messaging.*` property keys exactly
- Verify serializer/deserializer class names are fully qualified
- Confirm `@Blocking` is present when the method calls blocking I/O
- For exactly-once, verify `enable.auto.commit=false` and `commit-strategy=ignore` on the incoming channel

## References

- **[kafka.md](./references/kafka.md)** — Kafka connector setup, consumer groups, JSON serialization, Dev Services, batch processing, partitioned processing
- **[amqp-rabbitmq.md](./references/amqp-rabbitmq.md)** — AMQP 1.0 connector, RabbitMQ connector, exchange/queue configuration, routing keys
- **[reactive-streams.md](./references/reactive-streams.md)** — @Incoming/@Outgoing wiring, Emitter<T>, @Channel, Multi/Uni in pipelines, @OnOverflow, backpressure
- **[error-handling.md](./references/error-handling.md)** — Failure strategies, Dead Letter Queue, @Retry, manual nack, KafkaTransactions exactly-once
- **[observability.md](./references/observability.md)** — Micrometer channel metrics, OpenTelemetry message tracing, health checks

## Related Skills

- **quarkus-expert** — CDI scopes, Dev Services overview
- **quarkus-rest** — Publishing messages from REST endpoints with Emitter
- **quarkus-security** — Securing message consumers with identity propagation
