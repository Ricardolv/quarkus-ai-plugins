# RabbitMQ Integration Reference

Reference: Spring Boot 4.0.6 — AMQP
Source: https://docs.spring.io/spring-boot/reference/messaging/amqp.html

## Dependencies

```groovy
implementation 'org.springframework.boot:spring-boot-starter-amqp'
```

## Configuration

```properties
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=admin
spring.rabbitmq.password=secret
spring.rabbitmq.virtual-host=/
```

### Alternative: AMQP URI

```properties
spring.rabbitmq.addresses=amqp://admin:secret@localhost:5672/vhost
```

When using `addresses`, `host` and `port` are ignored. If `amqps` protocol is used, SSL is enabled automatically.

## Sending Messages

### AmqpTemplate / RabbitTemplate

`AmqpTemplate` is auto-configured and can be injected directly:

```java
@Service
public class OrderMessagePublisher {

    private final RabbitTemplate rabbitTemplate;

    public OrderMessagePublisher(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void sendOrder(Order order) {
        rabbitTemplate.convertAndSend("order.exchange", "order.created", order);
    }
}
```

### RabbitMessagingTemplate

```java
private final RabbitMessagingTemplate messagingTemplate;

public void send(Order order) {
    messagingTemplate.convertAndSend("order.queue", order);
}
```

## Receiving Messages

### @RabbitListener

```java
@Component
public class OrderConsumer {

    private final InventoryService inventoryService;

    public OrderConsumer(InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }

    @RabbitListener(queues = "order.queue")
    public void handleOrder(Order order) {
        inventoryService.reserveInventory(order.id());
    }
}
```

### Declaring Queues, Exchanges, and Bindings

```java
@Configuration(proxyBeanMethods = false)
public class RabbitMQConfig {

    @Bean
    Queue orderQueue() {
        return QueueBuilder.durable("order.queue")
            .deadLetterExchange("order.dlx")
            .deadLetterRoutingKey("order.dead")
            .ttl(30_000) // 30 seconds
            .build();
    }

    @Bean
    TopicExchange orderExchange() {
        return ExchangeBuilder.topicExchange("order.exchange")
            .durable(true)
            .build();
    }

    @Bean
    Binding orderBinding(Queue orderQueue, TopicExchange orderExchange) {
        return BindingBuilder.bind(orderQueue)
            .to(orderExchange)
            .with("order.#");
    }

    @Bean
    Queue deadLetterQueue() {
        return QueueBuilder.durable("order.dlq").build();
    }

    @Bean
    Binding deadLetterBinding(Queue deadLetterQueue, TopicExchange orderExchange) {
        return BindingBuilder.bind(deadLetterQueue)
            .to(orderExchange)
            .with("order.dead");
    }
}
```

## Advanced Exchange Types

### Direct Exchange

```java
@Bean
DirectExchange directExchange() {
    return new DirectExchange("my.direct");
}

@Bean
Binding binding(Queue queue, DirectExchange exchange) {
    return BindingBuilder.bind(queue).to(exchange).with("routing.key");
}
```

### Fanout Exchange

```java
@Bean
FanoutExchange fanoutExchange() {
    return new FanoutExchange("broadcast.events");
}

@Bean
Binding fanoutBinding1(Queue queue1, FanoutExchange exchange) {
    return BindingBuilder.bind(queue1).to(exchange);
}

@Bean
Binding fanoutBinding2(Queue queue2, FanoutExchange exchange) {
    return BindingBuilder.bind(queue2).to(exchange);
}
```

### Headers Exchange

```java
@Bean
HeadersExchange headersExchange() {
    return new HeadersExchange("my.headers");
}

@Bean
Binding headersBinding(Queue queue, HeadersExchange exchange) {
    return BindingBuilder.bind(queue)
        .to(exchange)
        .where("type").matches("order");
}
```

## Listener Container Factory

### Custom Factory

```java
@Configuration(proxyBeanMethods = false)
public class RabbitConfig {

    @Bean
    public SimpleRabbitListenerContainerFactory myFactory(
            SimpleRabbitListenerContainerFactoryConfigurer configurer,
            ConnectionFactory connectionFactory) {
        SimpleRabbitListenerContainerFactory factory =
            new SimpleRabbitListenerContainerFactory();
        configurer.configure(factory, connectionFactory);
        factory.setPrefetchCount(10);
        factory.setConcurrentConsumers(3);
        factory.setMaxConcurrentConsumers(10);
        factory.setMessageConverter(new Jackson2JsonMessageConverter());
        return factory;
    }
}
```

### Using the custom factory

```java
@RabbitListener(queues = "order.queue", containerFactory = "myFactory")
public void handleOrder(Order order) { }
```

## Retry and Error Handling

### Template Retry

```properties
spring.rabbitmq.template.retry.enabled=true
spring.rabbitmq.template.retry.initial-interval=2s
spring.rabbitmq.template.retry.multiplier=1.5
spring.rabbitmq.template.retry.max-attempts=5
```

### Listener Retry

```properties
spring.rabbitmq.listener.simple.retry.enabled=true
spring.rabbitmq.listener.simple.retry.max-attempts=3
spring.rabbitmq.listener.simple.retry.initial-interval=2s
spring.rabbitmq.listener.simple.retry.multiplier=2
```

### Programmatic Retry + Dead Letter

```java
@Bean
public MessageRecoverer messageRecoverer(RabbitTemplate rabbitTemplate) {
    return new RepublishMessageRecoverer(
        rabbitTemplate, "order.dlx", "order.dead"
    );
}
```

### Reject and DontRequeue

By default, `RejectAndDontRequeueRecoverer` is used when retries are exhausted.
For custom recovery:

```java
@Bean
public MessageRecoverer customRecoverer() {
    return new RejectAndDontRequeueRecoverer();
}
```

## RPC with RabbitMQ

```java
@Service
public class OrderRpcClient {

    private final RabbitTemplate rabbitTemplate;

    public OrderRpcClient(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public OrderStatus checkStatus(Long orderId) {
        return (OrderStatus) rabbitTemplate.convertSendAndReceive(
            "rpc.exchange", "rpc.order.status", orderId
        );
    }
}
```

## Message Converter

```java
@Bean
public MessageConverter messageConverter(ObjectMapper objectMapper) {
    Jackson2JsonMessageConverter converter = new Jackson2JsonMessageConverter(objectMapper);
    converter.setCreateMessageIds(true);
    return converter;
}
```

## ConnectionFactory Customization

```java
@Bean
public ConnectionFactoryCustomizer connectionFactoryCustomizer() {
    return (factory) -> {
        factory.setChannelRpcTimeout(Duration.ofSeconds(10));
        factory.setConnectionTimeout(Duration.ofSeconds(5));
    };
}
```

## Stream Support

```properties
spring.rabbitmq.stream.name=my-stream
```

```java
@Bean
RabbitStreamTemplate myStreamTemplate(
        RabbitStreamTemplateConfigurer configurer,
        Environment environment) {
    RabbitStreamTemplate template = new RabbitStreamTemplate();
    configurer.configure(template, environment);
    return template;
}
```

## Key Properties Reference

| Property | Default | Description |
|---|---|---|
| `spring.rabbitmq.host` | `localhost` | RabbitMQ host |
| `spring.rabbitmq.port` | `5672` | RabbitMQ port |
| `spring.rabbitmq.username` | `guest` | Login username |
| `spring.rabbitmq.password` | - | Login password |
| `spring.rabbitmq.virtual-host` | `/` | Virtual host |
| `spring.rabbitmq.template.retry.enabled` | `false` | Enable template retry |
| `spring.rabbitmq.listener.simple.retry.enabled` | `false` | Enable listener retry |
| `spring.rabbitmq.listener.simple.concurrency` | `1` | Min consumer count |
| `spring.rabbitmq.listener.simple.max-concurrency` | `1` | Max consumer count |
| `spring.rabbitmq.listener.simple.prefetch` | `250` | Messages per consumer |
