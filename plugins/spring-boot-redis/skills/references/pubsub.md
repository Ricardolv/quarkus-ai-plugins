# Pub/Sub Messaging

Reference: Spring Data Redis 4.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/redis/reference/redis/pubsub.html

## Publishing Messages

```java
// Via RedisTemplate
template.convertAndSend("chatroom", "Hello from Spring!");
// Returns Long — number of clients that received the message

// Via RedisConnection (low-level)
RedisConnection con = …
con.pubSubCommands().publish("chatroom".getBytes(), "Hello".getBytes());
```

## Subscribing — MessageListener

```java
public class SimpleMessageListener implements MessageListener {

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String channel = new String(message.getChannel());
        String body = new String(message.getBody());
        System.out.println("Channel: " + channel + ", Message: " + body);
    }
}
```

## RedisMessageListenerContainer

```java
@Configuration
public class PubSubConfig {

    @Bean
    public RedisMessageListenerContainer container(RedisConnectionFactory factory,
                                                   MessageListenerAdapter listener) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(listener, ChannelTopic.of("chatroom"));
        container.addMessageListener(listener, PatternTopic.of("room:*"));
        container.setTaskExecutor(Executors.newFixedThreadPool(4));
        return container;
    }
}
```

## Topics

```java
// Exact channel
ChannelTopic.of("chatroom")
new ChannelTopic("chatroom")

// Pattern (glob-style)
PatternTopic.of("room:*")        // matches "room:1", "room:general", etc.
PatternTopic.of("news.*")
```

## MessageListenerAdapter (POJO Listeners)

```java
public class MessageDelegate {
    public void handleMessage(String message) { }
    public void handleMessage(Map message) { }
    public void handleMessage(byte[] message) { }
    public void handleMessage(Serializable message, String channel) { }
}

@Bean
public MessageListenerAdapter adapter(MessageDelegate delegate) {
    MessageListenerAdapter adapter = new MessageListenerAdapter(delegate, "handleMessage");
    adapter.setSerializer(new Jackson2JsonRedisSerializer<>(Object.class));
    return adapter;
}

@Bean
public MessageDelegate delegate() {
    return new MessageDelegate();
}

@Bean
public RedisMessageListenerContainer container(RedisConnectionFactory factory,
                                               MessageListenerAdapter adapter) {
    RedisMessageListenerContainer container = new RedisMessageListenerContainer();
    container.setConnectionFactory(factory);
    container.addMessageListener(adapter, ChannelTopic.of("chatroom"));
    return container;
}
```

## Multiple Listeners, Different Topics

```java
container.addMessageListener(adapter1, ChannelTopic.of("orders"));
container.addMessageListener(adapter1, PatternTopic.of("notifications.*"));
container.addMessageListener(adapter2, ChannelTopic.of("alerts"));
```

## XML Configuration

```xml
<redis:listener-container>
    <redis:listener ref="listener" method="handleMessage" topic="chatroom" />
    <redis:listener ref="listener" method="handleMessage" topic="room:*" />
</redis:listener-container>

<bean id="listener" class="com.example.MessageDelegate"/>
```

## SubscriptionListener (Notification Callbacks)

```java
public class AwareListener implements MessageListener, SubscriptionListener {

    @Override
    public void onMessage(Message message, byte[] pattern) { }

    @Override
    public void onSubscription(SubscriptionChannel subscription, SubscriptionMode mode) {
        // Called when subscription is confirmed
        System.out.println("Subscribed to " + subscription.getChannel());
    }

    @Override
    public void onUnsubscribe(SubscriptionChannel subscription, SubscriptionMode mode) {
        System.out.println("Unsubscribed from " + subscription.getChannel());
    }
}
```

## Error Handling

```java
container.setErrorHandler(e -> {
    System.err.println("Error in Pub/Sub listener: " + e.getMessage());
});

// Or via custom ErrorHandler bean
@Bean
public ErrorHandler redisErrorHandler() {
    return new LoggingErrorHandler();
}
```

## Reactive Pub/Sub

### ReactiveRedisMessageListenerContainer

```java
ReactiveRedisConnectionFactory factory = …
ReactiveRedisMessageListenerContainer container =
    new ReactiveRedisMessageListenerContainer(factory);

// Subscribe to channel
Flux<ChannelMessage<String, String>> stream =
    container.receive(ChannelTopic.of("my-channel"));

stream.doOnNext(msg -> {
    System.out.println("Message: " + msg.getMessage());
}).subscribe();

// With subscription confirmation
Mono<Flux<ChannelMessage<String, String>>> streamMono =
    container.receiveLater(ChannelTopic.of("my-channel"));

streamMono
    .doOnNext(inner -> System.out.println("Subscribed!"))
    .flatMapMany(Function.identity())
    .subscribe();
```

### Reactive Template Subscription

```java
// Simple subscription via template
template.listenToChannel("channel1", "channel2")
    .doOnNext(msg -> System.out.println("Got: " + msg.getMessage()))
    .take(Duration.ofSeconds(30))
    .subscribe();
```

## Channel vs Pattern

| Type | Class | Example | Matches |
|---|---|---|---|
| Exact | `ChannelTopic` | `"chatroom"` | Exactly `chatroom` |
| Pattern | `PatternTopic` | `"room:*"` | `room:1`, `room:general`, etc. |
| Combined | — | Both can be registered | — |

## Threading Notes

- `RedisMessageListenerContainer` uses a single connection shared across all listeners
- Messages are dispatched via the configured `TaskExecutor`
- Default executor uses `SimpleAsyncTaskExecutor` — configure a proper pool for production
- Reactive container uses driver threads, no external executor required
- Subscription commands are blocking — use container to avoid blocking the application
