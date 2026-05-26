# Event-Driven Modules Reference

Reference: Spring Modulith 2.0.6 — Working with Application Events
Source: https://docs.spring.io/spring-modulith/reference/events.html

## Decoupling Modules with Events

Instead of direct bean dependencies between modules, use events:

```java
// Tight coupling — BAD for modularity
@Service
public class OrderManagement {
    private final InventoryManagement inventory;

    @Transactional
    public void complete(Order order) {
        // state transition
        inventory.updateStockFor(order);  // direct dependency on other module
    }
}

// Loose coupling — GOOD
@Service
public class OrderManagement {
    private final ApplicationEventPublisher events;

    @Transactional
    public void complete(Order order) {
        // state transition
        events.publishEvent(new OrderCompleted(order.getId()));
    }
}
```

## @ApplicationModuleListener

Shortcut combining `@Async`, `@Transactional(REQUIRES_NEW)`, and `@TransactionalEventListener`:

```java
@Component
class InventoryManagement {

    @ApplicationModuleListener
    void on(OrderCompleted event) {
        // runs asynchronously in a new transaction
        // automatically tracked in Event Publication Registry
    }
}
```

Equivalent to:

```java
@Async
@Transactional(propagation = Propagation.REQUIRES_NEW)
@TransactionalEventListener
void on(OrderCompleted event) { }
```

## Event Publication Registry

### How It Works

1. When an event is published inside a transaction, the registry writes entries for each transactional listener to an event publication log
2. Each listener is wrapped in an aspect that marks the entry as completed on success
3. On failure, the entry stays untouched for retry

### Lifecycle States (since 2.0)

```
PUBLISHED → PROCESSING → COMPLETED
                     → FAILED → RESUBMITTED → PROCESSING → ...
```

| State | Description |
|---|---|
| `PUBLISHED` | Stored, waiting to be processed |
| `PROCESSING` | Listener has claimed and is executing |
| `COMPLETED` | Listener finished successfully |
| `FAILED` | Listener threw exception, or marked stale |
| `RESUBMITTED` | Failed publication was resubmitted |

### Tracking Details

- `getLastResubmissionDate()` — when last resubmitted
- `getCompletionAttempts()` — how many times listener was invoked

### Staleness Monitor (since 2.0)

Automatically marks stuck publications as `FAILED` at a configurable interval:

```properties
spring.modulith.events.staleness.published=5m
spring.modulith.events.staleness.processing=1m
spring.modulith.events.staleness.resubmitted=10m
```

If all staleness durations are `0` (default), the monitor is disabled.

## Starters

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-starter-jpa</artifactId>
</dependency>
```

| Starter | Persistence | Notes |
|---|---|---|
| `spring-modulith-starter-jpa` | JPA | Uses JPA to persist event publications |
| `spring-modulith-starter-jdbc` | JDBC | Bypasses JPA provider; works with JPA apps too |
| `spring-modulith-starter-mongodb` | MongoDB | Requires replica set for transactions |
| `spring-modulith-starter-neo4j` | Neo4j | Used behind Spring Data Neo4j |

### JDBC Schema Initialization

```properties
spring.modulith.events.jdbc.schema-initialization.enabled=true
```

## Managing Event Publications

Add the events API artifact:

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-events-api</artifactId>
</dependency>
```

### CompletedEventPublications

```java
@Component
class EventHousekeeper {
    private final CompletedEventPublications completed;

    EventHousekeeper(CompletedEventPublications completed) {
        this.completed = completed;
    }

    @Scheduled(fixedRate = 60_000)
    void purgeOld() {
        completed.deletePublicationsOlderThan(Duration.ofMinutes(5));
    }
}
```

### IncompleteEventPublications

```java
@Component
class EventResubmitter {
    private final IncompleteEventPublications incomplete;

    EventResubmitter(IncompleteEventPublications incomplete) {
        this.incomplete = incomplete;
    }

    @Scheduled(fixedRate = 30_000)
    void resubmitStale() {
        incomplete.resubmitIncompletePublications(
            ResubmissionOptions.defaults()
                .withBatchSize(50)
                .withMinAge(Duration.ofMinutes(2)));
    }
}
```

### FailedEventPublications (since 2.0)

```java
@Component
class FailedEventHandler {
    private final FailedEventPublications failed;

    FailedEventHandler(FailedEventPublications failed) {
        this.failed = failed;
    }

    void resubmitFailed() {
        failed.resubmit(ResubmissionOptions.defaults()
            .withFilter(pub -> pub.getCompletionAttempts() < 3));
    }
}
```

### ResubmissionOptions

| Option | Default | Description |
|---|---|---|
| `withBatchSize(int)` | 100 | Publications per batch |
| `withMinAge(Duration)` | 0 | Minimum age of publication |
| `withFilter(Predicate)` | none | Custom filter (e.g. by event type or attempt count) |
| `withMaxInFlight(int)` | unlimited | Max concurrent resubmissions |

## Event Serialization

```java
// Jackson-based serializer is auto-configured
// Customize by providing your own ObjectMapper:
@Bean
ObjectMapper eventObjectMapper() {
    return Jackson2ObjectMapperBuilder.json()
        .modules(new JavaTimeModule())
        .build();
}
```

### Custom Clock

```java
@Bean
Clock myClock() {
    return Clock.fixed(Instant.parse("2025-01-01T00:00:00Z"), ZoneOffset.UTC);
}
```

## Completion Mode

```properties
spring.modulith.events.completion-mode=UPDATE  # default — keeps completed events
spring.modulith.events.completion-mode=DELETE  # removes on completion
spring.modulith.events.completion-mode=ARCHIVE # moves to archive table/collection
```

## Custom Event Publication Date

```java
@Bean
Clock customPublicationClock() {
    return Clock.systemUTC();
}
```

## Event Externalization

### Supported Brokers

| Broker | Artifact | Routing |
|---|---|---|
| Kafka | `spring-modulith-events-kafka` | Topic = routing target, message key = routing key |
| AMQP | `spring-modulith-events-amqp` | Routing target = AMQP routing key |
| JMS | `spring-modulith-events-jms` | No routing key support |
| Spring Messaging | `spring-modulith-events-messaging` | Resolves MessageChannel by bean name |

### Annotation-Based Externalization

```java
@Externalized("customer-created")  // simple — type name used as target
class CustomerCreated { }

@Externalized("customer-created::#{#this.getLastname()}")
class CustomerCreated {
    public String getLastname() { /* ... */ }
}

@Externalized("…::#{@keyResolver.resolve(#this)}")
class OrderCompleted { }
```

### Programmatic Externalization Configuration

```java
@Configuration
class ExternalizationConfig {

    @Bean
    EventExternalizationConfiguration eventExternalizationConfiguration() {
        return EventExternalizationConfiguration.externalizing()
            .select(EventExternalizationConfiguration.annotatedAsExternalized())
            .mapping(SomeEvent.class, event -> new ExternalMessage(event.getId()))
            .headers(event -> Map.of("source", "order-service"))
            .routeKey(OrderCompleted.class, OrderCompleted::getOrderId)
            .build();
    }
}
```

### Externalization Selection

```java
// Select by event type
.select(EventExternalizationConfiguration.select(OrderCompleted.class))

// Select by package
.select(EventExternalizationConfiguration.select("com.example.events"))

// Select by package and annotation
.select(EventExternalizationConfiguration.select("com.example.events",
    EventExternalizationConfiguration.annotatedAsExternalized()))
```

### Serialized Externalization

Prevents out-of-order event delivery by serializing broker interactions:

```properties
spring.modulith.events.externalization.serialize-externalization=true
```

## Testing Published Events

### PublishedEvents

```java
@ApplicationModuleTest
class OrderIntegrationTests {

    @Test
    void someTestMethod(PublishedEvents events) {
        var matching = events.ofType(OrderCompleted.class)
            .matching(OrderCompleted::getOrderId, reference.getId());
        assertThat(matching).hasSize(1);
    }
}
```

### AssertablePublishedEvents

```java
@ApplicationModuleTest
class OrderIntegrationTests {

    @Test
    void someTestMethod(AssertablePublishedEvents events) {
        assertThat(events)
            .contains(OrderCompleted.class)
            .matching(OrderCompleted::getOrderId, reference.getId());
    }
}
```

## Automatic Re-publication on Restart

```properties
spring.modulith.events.republish-outstanding-events-on-restart=true
```

Re-publishes all incomplete events when the application starts.
