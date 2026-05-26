# Spring Integration Reference

Reference: Spring Boot 4.0.6 — Spring Integration
Source: https://docs.spring.io/spring-boot/reference/messaging/spring-integration.html

## Dependencies

```groovy
implementation 'org.springframework.boot:spring-boot-starter-integration'
```

## Core Concepts

Spring Integration provides Enterprise Integration Patterns (EIP) over messaging:

- **Message** — Data + headers
- **Channel** — Pipe for messages
- **Endpoint** — Processor (transformer, filter, router, splitter, aggregator, service activator)
- **Gateway** — Entry point for request/reply
- **Channel Adapter** — Connects to external system

## @EnableIntegration

Spring Boot automatically enables Spring Integration when the starter is on the classpath:

```java
// Auto-configured — no manual annotation needed
```

## Message Channels

### DirectChannel (default)

```java
@Bean
public MessageChannel requestChannel() {
    return new DirectChannel();
}
```

### QueueChannel

```java
@Bean
public QueueChannel bufferedChannel() {
    return new QueueChannel(100); // bounded
}
```

### PublishSubscribeChannel

```java
@Bean
public PublishSubscribeChannel eventBus() {
    return new PublishSubscribeChannel();
}
```

### ExecutorChannel

```java
@Bean
public ExecutorChannel asyncChannel(Executor executor) {
    return new ExecutorChannel(executor);
}
```

## Integration Flows

### DSL (Java DSL)

```java
@Configuration
public class OrderIntegrationConfig {

    @Bean
    public IntegrationFlow orderFlow() {
        return IntegrationFlow.from("order.input.channel")
            .filter(Order.class, order -> order.amount() > 0, f -> f.discardChannel("invalid.orders"))
            .transform(Order.class, this::enrichOrder)
            .route(Order.class, order -> order.priority().isHigh()
                ? "high.priority.channel"
                : "normal.priority.channel")
            .get();
    }

    private Order enrichOrder(Order order) {
        return new Order(order.id(), order.amount(), order.priority(),
            userService.getUserRegion(order.userId()));
    }
}
```

### Flow with Service Activator

```java
@Bean
public IntegrationFlow processingFlow() {
    return IntegrationFlow.from("process.channel")
        .handle("orderService", "processOrder")
        .channel("result.channel")
        .get();
}
```

### Flow with Splitter and Aggregator

```java
@Bean
public IntegrationFlow batchFlow() {
    return IntegrationFlow.from("batch.channel")
        .split(BatchOrder.class, BatchOrder::orders)
        .handle("orderService", "processSingleOrder")
        .aggregate(a -> a
            .releaseStrategy(g -> g.size() == g.getSequenceSize())
            .correlationStrategy(m -> m.getHeaders().get("batchId")))
        .channel("batch.result.channel")
        .get();
}
```

## Gateways

### Java DSL Gateway

```java
@Component
public class OrderGateway {

    private final MessagingGateway<Order> gateway;

    public OrderGateway() {
        this.gateway = new MessagingGateway<>();
    }

    public OrderResult submitOrder(Order order) {
        return gateway.request(order);
    }
}
```

### Interface-based Gateway

```java
@MessagingGateway(defaultRequestChannel = "order.input.channel")
public interface OrderMessagingGateway {

    @Gateway(replyChannel = "order.result.channel")
    OrderResult submitOrder(Order order);

    @Gateway(requestChannel = "order.status.channel")
    OrderStatus checkStatus(Long orderId);
}
```

## Channel Adapters

### Inbound Adapter (polling)

```java
@Bean
public IntegrationFlow fileReadingFlow() {
    return IntegrationFlow.from(
            Files.inboundAdapter(new File("/tmp/input"))
                .patternFilter("*.csv"),
            e -> e.poller(Pollers.fixedDelay(5000)))
        .handle("fileProcessor", "processFile")
        .get();
}
```

### Outbound Adapter

```java
@Bean
public IntegrationFlow jdbcOutboundFlow() {
    return IntegrationFlow.from("db.write.channel")
        .handle(Jdbc.outboundAdapter(dataSource)
            .sql("INSERT INTO orders (id, amount, status) VALUES (:payload.id, :payload.amount, :payload.status)"))
        .get();
}
```

## Transformers

### JSON Transformer

```java
@Bean
public IntegrationFlow jsonTransformFlow() {
    return IntegrationFlow.from("json.input")
        .transform(Transformers.fromJson(Order.class))
        .handle("orderService", "processOrder")
        .get();
}
```

### Custom Transformer

```java
@Bean
public IntegrationFlow customTransformFlow() {
    return IntegrationFlow.from("transform.input")
        .transform(Order.class, order ->
            new EnrichedOrder(order.id(), order.amount(), enrichMetadata(order)))
        .get();
}
```

## Routers

### Header-based Router

```java
@Bean
public IntegrationFlow routingFlow() {
    return IntegrationFlow.from("router.input")
        .route("headers['type']", mapping ->
            mapping
                .channelMapping("create", "order.create.channel")
                .channelMapping("update", "order.update.channel")
                .channelMapping("delete", "order.delete.channel")
                .resolutionRequired(false))
        .get();
}
```

### Payload-based Router

```java
@Bean
public IntegrationFlow orderRoutingFlow() {
    return IntegrationFlow.from("order.input")
        .route(Order.class, order -> order.region(),
            mapping -> mapping
                .subFlowMapping("US", sf -> sf.handle("usOrderService", "process"))
                .subFlowMapping("EU", sf -> sf.handle("euOrderService", "process"))
                .defaultOutputChannel("order.default.channel"))
        .get();
}
```

## Poller Configuration

```properties
spring.integration.poller.fixed-delay=1000
spring.integration.poller.max-messages-per-poll=10
spring.integration.poller.receive-timeout=5000
```

## Error Handling

### Error Channel

```java
@Bean
public IntegrationFlow errorFlow() {
    return IntegrationFlow.from("errorChannel")
        .handle(ErrorMessage.class, (msg, h) -> {
            log.error("Integration error: {}", msg.getPayload().getMessage());
            notificationService.sendAlert(msg.getPayload().getMessage());
            return null;
        })
        .get();
}
```

### Per-flow Error Channel

```java
@Bean
public IntegrationFlow safeFlow() {
    return IntegrationFlow.from("input.channel")
        .errorChannel("errorChannel") // redirect errors to global error channel
        .handle("someService", "riskyOperation")
        .get();
}
```

### Expression Advising

```java
@Bean
public IntegrationFlow retryFlow() {
    return IntegrationFlow.from("retry.input")
        .handle("unstableService", "call",
            e -> e.advice(RetryInterceptorBuilder.stateless()
                .backOffOptions(1000, 2, 10000)
                .maxAttempts(5)
                .build()))
        .get();
}
```

## Monitoring

### IntegrationGraphController

Spring Boot Actuator exposes an `integrationgraph` endpoint:

```
GET /actuator/integrationgraph
```

Includes all channels, endpoints, and their current state.

### JMX Exposure

If `spring-integration-jmx` is on the classpath, message processing statistics are published over JMX automatically.

## RSocket Integration

```properties
spring.integration.rsocket.server.message-mapping-enabled=true
spring.rsocket.server.port=7000
```

```java
@Bean
public IntegrationFlow rsocketFlow() {
    return IntegrationFlow.from("rsocket.input")
        .handle("orderService", "process")
        .get();
}
```

## Testing Spring Integration

```java
@SpringBootTest
@AutoConfigureMockMvc
class OrderIntegrationFlowTest {

    @Autowired
    private MockIntegrationContext mockContext;

    @Test
    void testOrderFlow() {
        mockContext.substituteMessageHandlerFor("order.service.channel",
            m -> results.add((Order) m.getPayload()));

        messageChannel.send(MessageBuilder.withPayload(new Order(1L, 100)).build());

        assertThat(results).hasSize(1);
    }
}
```
