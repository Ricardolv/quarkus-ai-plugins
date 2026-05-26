# Error Handling Reference

Reference: Spring Boot 4.0.6 — Apache Kafka Support, AMQP, Task Execution and Scheduling
Source: https://docs.spring.io/spring-boot/reference/

## RetryTemplate

Spring Retry provides declarative retry support via `@Retryable` and programmatic `RetryTemplate`.

### Dependency

```groovy
implementation 'org.springframework.retry:spring-retry'
```

### @Retryable Annotation

```java
@Service
public class OrderService {

    @Retryable(
        retryFor = {RemoteAccessException.class, TimeoutException.class},
        maxAttempts = 3,
        backoff = @Backoff(delay = 1000, multiplier = 2, maxDelay = 10000)
    )
    public OrderResult processOrder(Order order) {
        return remoteClient.submit(order);
    }

    @Recover
    public OrderResult recover(RemoteAccessException e, Order order) {
        log.error("Failed to process order {} after retries", order.id(), e);
        return OrderResult.failed(order.id(), "Service unavailable");
    }
}
```

### Programmatic RetryTemplate

```java
@Configuration
public class RetryConfig {

    @Bean
    public RetryTemplate retryTemplate() {
        RetryTemplate template = new RetryTemplate();

        // Backoff policy
        ExponentialBackOffPolicy backOff = new ExponentialBackOffPolicy();
        backOff.setInitialInterval(1000);
        backOff.setMultiplier(2);
        backOff.setMaxInterval(10000);
        template.setBackOffPolicy(backOff);

        // Retry policy
        SimpleRetryPolicy retryPolicy = new SimpleRetryPolicy();
        retryPolicy.setMaxAttempts(5);
        template.setRetryPolicy(retryPolicy);

        return template;
    }
}
```

### Using RetryTemplate

```java
@Service
public class ResilientService {

    private final RetryTemplate retryTemplate;

    public ResilientService(RetryTemplate retryTemplate) {
        this.retryTemplate = retryTemplate;
    }

    public Data fetchData() {
        return retryTemplate.execute(context -> {
            log.info("Attempt {} of {}", context.getRetryCount() + 1,
                ((SimpleRetryPolicy) context.getRetryPolicy()).getMaxAttempts());
            return unreliableClient.fetch();
        }, context -> {
            log.warn("Final retry exhausted", context.getLastThrowable());
            return Data.empty();
        });
    }
}
```

## Kafka Error Handling

### DefaultErrorHandler

```java
@Bean
public CommonErrorHandler kafkaErrorHandler(KafkaTemplate<String, Object> kafkaTemplate) {
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
        kafkaTemplate,
        (record, ex) -> new TopicPartition(
            record.topic() + ".DLT",
            record.partition()
        )
    );

    DefaultErrorHandler handler = new DefaultErrorHandler(
        recoverer,
        new FixedBackOff(1000L, 3)
    );

    // Non-retryable exceptions
    handler.addNotRetryableExceptions(ValidationException.class, DeserializationException.class);

    // Retryable exceptions
    handler.addRetryableExceptions(NetworkException.class);

    return handler;
}
```

### @RetryableTopic (Spring Kafka 3.x+)

```java
@RetryableTopic(
    attempts = "4",
    backoff = @Backoff(delay = 1000, multiplier = 2),
    autoCreateTopics = "true",
    dltTopicSuffix = "-dead-letter",
    retryTopicSuffix = "-retry",
    sameIntervalTopic = "true"
)
@KafkaListener(topics = "orders")
public void onOrderCreated(OrderEvent event) {
    // processing
}
```

### SeekToCurrentErrorHandler

```java
@Bean
public CommonErrorHandler seekToCurrentErrorHandler() {
    SeekToCurrentErrorHandler handler = new SeekToCurrentErrorHandler(
        new DeadLetterPublishingRecoverer(kafkaTemplate),
        new FixedBackOff(0L, 0) // no retry, send directly to DLT
    );
    return handler;
}
```

### Kafka Listener Container Factory Configuration

```java
@Bean
public ConcurrentKafkaListenerContainerFactory<String, Object>
        kafkaListenerContainerFactory(ConsumerFactory<String, Object> consumerFactory,
                                      CommonErrorHandler errorHandler) {
    ConcurrentKafkaListenerContainerFactory<String, Object> factory =
        new ConcurrentKafkaListenerContainerFactory<>();
    factory.setConsumerFactory(consumerFactory);
    factory.setCommonErrorHandler(errorHandler);
    return factory;
}
```

## RabbitMQ Error Handling

### Listener Retry

```properties
spring.rabbitmq.listener.simple.retry.enabled=true
spring.rabbitmq.listener.simple.retry.max-attempts=3
spring.rabbitmq.listener.simple.retry.initial-interval=2s
spring.rabbitmq.listener.simple.retry.multiplier=2.0
spring.rabbitmq.listener.simple.retry.max-interval=10s
```

### MessageRecoverer

```java
@Bean
public MessageRecoverer messageRecoverer(RabbitTemplate rabbitTemplate) {
    // Republish to dead letter exchange after retries exhausted
    return new RepublishMessageRecoverer(
        rabbitTemplate,
        "order.dlx",
        "order.dead"
    );
}
```

### RejectAndDontRequeueRecoverer

```java
@Bean
public MessageRecoverer rejectRecoverer() {
    return new RejectAndDontRequeueRecoverer();
}
```

### Custom Recoverer

```java
@Component
public class LoggingMessageRecoverer implements MessageRecoverer {

    private static final Logger log = LoggerFactory.getLogger(LoggingMessageRecoverer.class);

    @Override
    public void recover(Message message, Throwable cause) {
        log.error("Message processing failed after retries: {}",
            new String(message.getBody()), cause);

        // Store failed message for later review
        failedMessageRepository.save(new FailedMessage(
            message.getMessageProperties().getMessageId(),
            message.getBody(),
            cause.getMessage()
        ));
    }
}
```

### Dead Letter Configuration

```java
@Bean
Queue orderQueue() {
    return QueueBuilder.durable("order.queue")
        .deadLetterExchange("order.dlx")
        .deadLetterRoutingKey("order.dead")
        .build();
}

@Bean
Queue deadLetterQueue() {
    return QueueBuilder.durable("order.dlq").build();
}

@Bean
DirectExchange deadLetterExchange() {
    return new DirectExchange("order.dlx");
}

@Bean
Binding deadLetterBinding(Queue deadLetterQueue, DirectExchange deadLetterExchange) {
    return BindingBuilder.bind(deadLetterQueue)
        .to(deadLetterExchange)
        .with("order.dead");
}
```

### RepublishToDlq with TTL for Re-queue

```java
@Bean
Queue retryQueue() {
    return QueueBuilder.durable("order.retry")
        .deadLetterExchange("order.exchange")
        .deadLetterRoutingKey("order.created")
        .ttl(30_000) // 30 seconds
        .build();
}
```

## @Async Error Handling

### CompletableFuture error propagation

```java
@Async
public CompletableFuture<Result> processAsync() {
    try {
        return CompletableFuture.completedFuture(doWork());
    } catch (Exception e) {
        log.error("Async processing failed", e);
        return CompletableFuture.failedFuture(e);
    }
}
```

### AsyncUncaughtExceptionHandler

```java
@Configuration
public class AsyncConfig implements AsyncConfigurer {

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) -> {
            log.error("Uncaught async exception in {}: {}",
                method.getName(), ex.getMessage(), ex);
            notificationService.sendAlert(
                "Async failure in " + method.getName() + ": " + ex.getMessage()
            );
        };
    }
}
```

## Transactional Outbox Pattern

Ensures message delivery consistency with database transactions:

```java
@Service
@Transactional
public class OrderService {

    private final OrderRepository orderRepository;
    private final OutboxEventRepository outboxRepository;

    public Order createOrder(CreateOrderRequest request) {
        Order order = orderRepository.save(new Order(request));

        outboxRepository.save(new OutboxEvent(
            EventType.ORDER_CREATED,
            objectMapper.writeValueAsString(order)
        ));

        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    outboxRepository.findAllByStatus(EventStatus.PENDING)
                        .forEach(event -> {
                            kafkaTemplate.send("orders", event.getPayload());
                            event.markPublished();
                        });
                }
            }
        );

        return order;
    }
}
```

## Circuit Breaker Integration

```java
@Bean
public IntegrationFlow circuitBreakingFlow() {
    return IntegrationFlow.from("input.channel")
        .handle("unstableService", "call",
            e -> e.advice(CircuitBreakerRetryInterceptorBuilder
                .stateless()
                .backOffOptions(1000, 2, 10000)
                .maxAttempts(3)
                .build()))
        .get();
}
```
