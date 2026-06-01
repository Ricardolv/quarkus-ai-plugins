# AMQP and RabbitMQ — Quarkus Messaging

## Extension Setup

```xml
<!-- AMQP 1.0 (ActiveMQ Artemis, Azure Service Bus, etc.) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-messaging-amqp</artifactId>
</dependency>

<!-- RabbitMQ (AMQP 0.9.1) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-messaging-rabbitmq</artifactId>
</dependency>
```

---

## AMQP 1.0

### Configuration

```properties
# Broker connection
amqp-host=localhost
amqp-port=5672
amqp-username=${AMQP_USER:guest}
amqp-password=${AMQP_PASSWORD:guest}

# Incoming channel
mp.messaging.incoming.prices.connector=smallrye-amqp
mp.messaging.incoming.prices.address=prices-queue      # AMQP address (queue/topic name)
mp.messaging.incoming.prices.durable=true

# Outgoing channel
mp.messaging.outgoing.orders.connector=smallrye-amqp
mp.messaging.outgoing.orders.address=orders-queue
mp.messaging.outgoing.orders.durable=true
```

### Consumer

```java
import org.eclipse.microprofile.reactive.messaging.Incoming;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class PriceConsumer {

    @Incoming("prices")
    public void onPrice(double price) {
        System.out.println("AMQP price received: " + price);
    }
}
```

### Processor — Consume and Re-Publish (Blocking)

```java
import org.eclipse.microprofile.reactive.messaging.Incoming;
import org.eclipse.microprofile.reactive.messaging.Outgoing;
import io.smallrye.reactive.messaging.annotations.Blocking;

@ApplicationScoped
public class QuoteProcessor {

    @Incoming("requests")
    @Outgoing("quotes")
    @Blocking
    public Quote process(String quoteRequestId) {
        // simulate work
        return new Quote(quoteRequestId, Math.random() * 100);
    }
}
```

### Emitter

```java
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;

@Path("/quotes")
@ApplicationScoped
public class QuoteResource {

    @Inject
    @Channel("quote-requests")
    Emitter<String> quoteRequestEmitter;

    @POST
    @Path("/request")
    public String requestQuote() {
        String id = UUID.randomUUID().toString();
        quoteRequestEmitter.send(id);
        return id;
    }
}
```

### Dev Services (AMQP)

Quarkus starts an Artemis broker container automatically in dev/test:

```properties
# Disable if you have a real broker:
quarkus.messaging.amqp.devservices.enabled=false

# Custom image:
quarkus.messaging.amqp.devservices.image-name=apache/activemq-artemis:2.31.0
```

---

## RabbitMQ (AMQP 0.9.1)

### Configuration

```properties
# Broker connection
rabbitmq-host=localhost
rabbitmq-port=5672
rabbitmq-username=${RABBITMQ_USER:guest}
rabbitmq-password=${RABBITMQ_PASSWORD:guest}

# Outgoing — publishes to an exchange
mp.messaging.outgoing.quote-requests.connector=smallrye-rabbitmq
mp.messaging.outgoing.quote-requests.exchange.name=quote-requests
mp.messaging.outgoing.quote-requests.exchange.type=direct
mp.messaging.outgoing.quote-requests.routing-key=new-request

# Incoming — reads from a queue
mp.messaging.incoming.quotes.connector=smallrye-rabbitmq
mp.messaging.incoming.quotes.queue.name=quotes
mp.messaging.incoming.quotes.exchange.name=quotes
mp.messaging.incoming.quotes.routing-key=#
```

### Producer (REST → RabbitMQ)

```java
@Path("/quotes")
@ApplicationScoped
public class QuotesResource {

    @Inject
    @Channel("quote-requests")
    Emitter<String> quoteRequestEmitter;

    @POST
    @Path("/request")
    @Produces(MediaType.TEXT_PLAIN)
    public String createRequest() {
        UUID uuid = UUID.randomUUID();
        quoteRequestEmitter.send(uuid.toString());
        return uuid.toString();
    }
}
```

### Consumer (RabbitMQ → Processing)

```java
@ApplicationScoped
public class QuoteProcessor {

    @Incoming("quote-requests")
    @Outgoing("quotes")
    @Blocking
    public Quote processRequest(String requestId) {
        return new Quote(requestId, (int)(Math.random() * 100));
    }
}
```

### Topic Exchange with Routing Keys

```properties
mp.messaging.outgoing.events.connector=smallrye-rabbitmq
mp.messaging.outgoing.events.exchange.name=domain-events
mp.messaging.outgoing.events.exchange.type=topic

# Override routing key per message using OutgoingRabbitMQMetadata
```

```java
import io.smallrye.reactive.messaging.rabbitmq.OutgoingRabbitMQMetadata;
import org.eclipse.microprofile.reactive.messaging.Message;
import org.eclipse.microprofile.reactive.messaging.Metadata;

@Inject @Channel("events") Emitter<OrderEvent> emitter;

public void publish(OrderEvent event) {
    OutgoingRabbitMQMetadata meta = OutgoingRabbitMQMetadata.builder()
        .withRoutingKey("order." + event.type())
        .build();
    emitter.send(Message.of(event, Metadata.of(meta)));
}
```

### Dev Services (RabbitMQ)

```properties
# Quarkus starts a RabbitMQ container automatically in dev/test
quarkus.messaging.rabbitmq.devservices.enabled=true   # default

# Custom image:
quarkus.messaging.rabbitmq.devservices.image-name=rabbitmq:3.12-management
```

## Common Pitfalls

- **AMQP vs RabbitMQ extension** — `quarkus-messaging-amqp` uses AMQP 1.0 (ActiveMQ, Azure); `quarkus-messaging-rabbitmq` uses AMQP 0.9.1; they are not interchangeable
- **Missing exchange declaration** — RabbitMQ connector does not auto-create exchanges by default; set `mp.messaging.outgoing.<ch>.exchange.declare=true` or declare via RabbitMQ management
- **Queue not bound to exchange** — in RabbitMQ, queues must be bound to an exchange with a routing key; the connector can auto-bind if `mp.messaging.incoming.<ch>.queue.name` and `routing-key` are set
- **AMQP durable vs transient** — `durable=true` survives broker restart; match producer and consumer settings or messages may be lost
- **Blocking processor without `@Blocking`** — the processor runs on the I/O thread by default; add `@Blocking` for any synchronous work
