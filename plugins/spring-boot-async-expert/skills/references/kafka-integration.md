# Kafka Integration Reference

Reference: Spring Boot 4.0.6 — Apache Kafka Support
Source: https://docs.spring.io/spring-boot/reference/messaging/kafka.html

## Dependencies

```groovy
implementation 'org.springframework.boot:spring-boot-starter-kafka'
```

## Configuration

```properties
spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.consumer.group-id=myGroup
spring.kafka.consumer.auto-offset-reset=earliest
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.springframework.kafka.support.serializer.JsonSerializer
```

## Sending Messages

### KafkaTemplate

`KafkaTemplate` is auto-configured and can be injected directly:

```java
@Service
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public OrderEventPublisher(KafkaTemplate<String, OrderEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void orderCreated(Order order) {
        OrderEvent event = new OrderEvent(order.getId(), order.getStatus());
        kafkaTemplate.send("orders", order.getId().toString(), event);
    }
}
```

### Transactional Producer

```properties
spring.kafka.producer.transaction-id-prefix=tx-
```

When set, a `KafkaTransactionManager` is auto-configured and associated with the `KafkaTemplate`.

## Receiving Messages

### @KafkaListener

```java
@Component
public class OrderConsumer {

    private final InventoryService inventoryService;

    public OrderConsumer(InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }

    @KafkaListener(topics = "orders", groupId = "inventory-group")
    public void onOrderCreated(OrderEvent event,
                               @Header(KafkaHeaders.RECEIVED_KEY) String key) {
        inventoryService.reserveInventory(event.orderId());
    }
}
```

### Batch Listeners

```java
@KafkaListener(topics = "orders", groupId = "batch-group")
public void onOrdersBatch(List<OrderEvent> events,
                          @Header(KafkaHeaders.RECEIVED_KEY) List<String> keys) {
    events.forEach(event -> inventoryService.reserveInventory(event.orderId()));
}
```

### Custom Listener Container Factory

```java
@Configuration(proxyBeanMethods = false)
public class KafkaConfig {

    @Bean
    KafkaListenerContainerFactory<ConcurrentMessageListenerContainer<String, OrderEvent>>
    customFactory(ConsumerFactory<String, OrderEvent> consumerFactory) {
        ConcurrentKafkaListenerContainerFactory<String, OrderEvent> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory);
        factory.setConcurrency(3);
        factory.setBatchListener(true);
        factory.getContainerProperties().setIdleBetweenPolls(1000);
        return factory;
    }
}
```

## Topic Configuration

### Declarative Topics

```java
@Bean
public NewTopic ordersTopic() {
    return TopicBuilder.name("orders")
        .partitions(6)
        .replicas(3)
        .compact()
        .build();
}

@Bean
public NewTopic eventsTopic() {
    return TopicBuilder.name("events")
        .partitions(3)
        .replicas(1)
        .build();
}
```

### Partition Assignment

```java
@Bean
public NewTopic partitionedTopic() {
    return TopicBuilder.name("transactions")
        .partitions(12)
        .replicas(3)
        .config(TopicConfig.RETENTION_MS_CONFIG, "604800000") // 7 days
        .build();
}
```

## Serdes (Serialization/Deserialization)

### JSON Serializer

```properties
spring.kafka.producer.value-serializer=org.springframework.kafka.support.serializer.JsonSerializer
spring.kafka.consumer.value-deserializer=org.springframework.kafka.support.serializer.JacksonJsonDeserializer
spring.kafka.consumer.properties[spring.json.value.default.type]=com.example.OrderEvent
spring.kafka.consumer.properties[spring.json.trusted.packages]=com.example
```

### Custom Serde

```java
@Bean
public JsonSerde<OrderEvent> orderEventSerde(ObjectMapper objectMapper) {
    return new JsonSerde<>(OrderEvent.class, objectMapper);
}
```

## Kafka Streams

### Enable Kafka Streams

```java
@Configuration(proxyBeanMethods = false)
@EnableKafkaStreams
public class KafkaStreamsConfig {

    @Bean
    public KStream<String, OrderEvent> orderStream(StreamsBuilder streamsBuilder) {
        KStream<String, OrderEvent> stream = streamsBuilder.stream("orders");
        stream
            .filter((key, event) -> event.status().equals("APPROVED"))
            .to("approved-orders",
                Produced.with(Serdes.String(), new JsonSerde<>(OrderEvent.class)));
        return stream;
    }
}
```

### Configuration

```properties
spring.kafka.streams.application-id=order-streams
spring.kafka.streams.auto-startup=true
```

## Error Handling

### CommonErrorHandler

```java
@Bean
public CommonErrorHandler kafkaErrorHandler() {
    DefaultErrorHandler handler = new DefaultErrorHandler(
        new DeadLetterPublishingRecoverer(kafkaTemplate),
        new FixedBackOff(1000L, 3)
    );
    handler.addNotRetryableExceptions(ValidationException.class);
    return handler;
}
```

### @RetryableTopic (Spring Kafka 3.x+)

```java
@RetryableTopic(
    attempts = "4",
    backoff = @Backoff(delay = 1000, multiplier = 2),
    dltTopicSuffix = "-dead-letter"
)
@KafkaListener(topics = "orders")
public void onOrderCreated(OrderEvent event) {
    // processing
}
```

## Testing with Embedded Kafka

```java
@SpringBootTest
@EmbeddedKafka(topics = "orders", bootstrapServersProperty = "spring.kafka.bootstrap-servers")
class OrderConsumerTest {

    @Test
    void testConsume() {
        // test logic
    }
}
```

## Additional Properties

Any Kafka property not directly supported can be set:

```properties
spring.kafka.properties[prop.one]=first
spring.kafka.consumer.properties[prop.three]=third
spring.kafka.producer.properties[prop.four]=fourth
```

## Key Properties Reference

| Property | Default | Description |
|---|---|---|
| `spring.kafka.bootstrap-servers` | `localhost:9092` | Comma-delimited list of broker addresses |
| `spring.kafka.consumer.group-id` | | Consumer group ID |
| `spring.kafka.consumer.auto-offset-reset` | `latest` | What to do when no offset is present |
| `spring.kafka.producer.acks` | `all` | Producer acknowledgment mode |
| `spring.kafka.producer.retries` | `2147483647` | Maximum retry count |
| `spring.kafka.listener.concurrency` | | Number of concurrent threads |
| `spring.kafka.streams.application-id` | `spring.application.name` | Kafka Streams application ID |
