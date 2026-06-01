# Observability — Quarkus Messaging

## Extensions Setup

```xml
<!-- Micrometer + Prometheus -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-micrometer-registry-prometheus</artifactId>
</dependency>

<!-- OpenTelemetry tracing -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-opentelemetry</artifactId>
</dependency>

<!-- SmallRye Health -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-health</artifactId>
</dependency>
```

## Micrometer Metrics

SmallRye Reactive Messaging automatically registers channel metrics when Micrometer is on the classpath. No code changes required.

### Available Metrics

| Metric name | Type | Description |
|---|---|---|
| `quarkus.messaging.message.count` | Counter | Total messages processed per channel |
| `quarkus.messaging.message.duration` | Timer | Processing time per channel |
| `quarkus.messaging.message.failures` | Counter | Failed messages per channel |
| `smallrye.messaging.outgoing.acked` | Counter | Messages acknowledged outgoing |
| `smallrye.messaging.outgoing.nacked` | Counter | Messages nacked outgoing |

Tags available: `channel`, `connector`.

### application.properties

```properties
# Expose metrics at /q/metrics (Prometheus format)
quarkus.micrometer.export.prometheus.enabled=true

# Enable per-channel metrics (enabled by default)
quarkus.messaging.metrics.enabled=true
```

### Kafka-Specific Metrics

Kafka consumer group lag is available via the Kafka connector:

```properties
# Enable Kafka consumer group metrics
mp.messaging.incoming.orders.health-readiness-enabled=true
mp.messaging.incoming.orders.health-liveness-enabled=true

# Consumer lag metric (requires kafka-clients metrics reporter)
mp.messaging.incoming.orders.checkpoint.unsynced-state-max-age.ms=10000
```

Access at `GET /q/metrics`:
```
# HELP quarkus_messaging_message_count_total
# TYPE quarkus_messaging_message_count_total counter
quarkus_messaging_message_count_total{channel="orders",result="success"} 1234.0
quarkus_messaging_message_count_total{channel="orders",result="failure"} 3.0
```

## OpenTelemetry Tracing

### Configuration

```properties
quarkus.otel.exporter.otlp.endpoint=http://jaeger:4317
quarkus.otel.service.name=order-processor

# Propagate trace context through Kafka headers (W3C TraceContext)
mp.messaging.incoming.orders.tracing-enabled=true
mp.messaging.outgoing.invoices.tracing-enabled=true
```

SmallRye automatically:
- Creates a span for each `@Incoming` message (child of the producer's span if headers carry context)
- Propagates trace context via `traceparent` Kafka headers
- Records span attributes: `messaging.system`, `messaging.destination`, `messaging.operation`

### Custom Span Attributes in Consumer

```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.instrumentation.annotations.WithSpan;

@ApplicationScoped
public class OrderConsumer {

    @Incoming("orders")
    @WithSpan("order.process")   // creates a child span with this name
    public Uni<Void> process(Order order) {
        Span.current().setAttribute("order.id", order.id());
        Span.current().setAttribute("order.amount", order.amount());
        return orderService.save(order);
    }
}
```

## Health Checks

SmallRye Reactive Messaging contributes channel readiness and liveness probes automatically.

```properties
# Include channel health in /q/health/ready
mp.messaging.incoming.orders.health-readiness-enabled=true
mp.messaging.outgoing.invoices.health-readiness-enabled=true

# Liveness: fail if channel is in error state
mp.messaging.incoming.orders.health-liveness-enabled=true
```

Access at:
- `GET /q/health/ready` — all channels must be connected
- `GET /q/health/live` — all channels must not be in error

### Custom Health Check

```java
import io.smallrye.health.api.AsyncHealthCheck;
import io.smallrye.mutiny.Uni;
import org.eclipse.microprofile.health.HealthCheck;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Readiness;
import jakarta.enterprise.context.ApplicationScoped;

@Readiness
@ApplicationScoped
public class KafkaLagHealthCheck implements HealthCheck {

    @Inject KafkaConsumerLagService lagService;

    @Override
    public HealthCheckResponse call() {
        long lag = lagService.getCurrentLag("orders");
        return HealthCheckResponse.named("kafka-consumer-lag")
            .status(lag < 10_000)
            .withData("lag", lag)
            .build();
    }
}
```

## Logging Consumed Messages

```java
import org.jboss.logging.Logger;

@ApplicationScoped
public class AuditingConsumer {

    private static final Logger log = Logger.getLogger(AuditingConsumer.class);

    @Incoming("orders")
    public Uni<Void> audit(Message<Order> message) {
        log.infof("Processing order id=%s amount=%.2f",
            message.getPayload().id(), message.getPayload().amount());

        return orderService.process(message.getPayload())
            .chain(message::ack)
            .onFailure().invoke(ex ->
                log.errorf(ex, "Failed to process order id=%s", message.getPayload().id()))
            .onFailure().recoverWithUni(ex -> message.nack(ex));
    }
}
```

## Common Pitfalls

- **Metrics missing** — ensure `quarkus-micrometer-registry-prometheus` (or another registry) is on the classpath; metrics are not registered without a `MeterRegistry` CDI bean
- **Tracing context lost** — if Kafka producer does not inject `traceparent` headers, consumer spans appear as root spans with no parent trace; ensure both producer and consumer have `tracing-enabled=true`
- **Health check flapping** — a channel marked `health-liveness-enabled=true` will fail the liveness probe on any transient broker disconnect; consider using readiness only for channels where restarts are acceptable
- **Missing channel name in metrics tags** — channels without a configured broker connector (in-memory) still emit metrics with `connector=in-memory`
