# Redis Streams

Reference: Spring Data Redis 4.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/redis/reference/redis/redis-streams.html

## Appending Records

```java
// String record
StringRecord record = StreamRecords.string(Collections.singletonMap("key", "value"))
    .withStreamKey("my-stream");
RecordId id = template.opsForStream().add(record);

// Object record (complex type)
ObjectRecord<String, User> record = StreamRecords.newRecord()
    .in("user-logon")
    .ofObject(new User("night", "angel"));
template.opsForStream().add(record);

// Raw bytes via connection
RedisConnection con = …
ByteRecord raw = StreamRecords.rawBytes(…).withStreamKey("my-stream");
con.xAdd(raw);
```

## Reading Synchronously

```java
// Read from start
List<MapRecord<String, String, String>> messages = template.opsForStream()
    .read(StreamOffset.fromStart("my-stream"));

// Read latest with count and block
List<MapRecord<String, String, String>> messages = template.opsForStream()
    .read(StreamReadOptions.empty().count(2).block(Duration.ofSeconds(5)),
        StreamOffset.latest("my-stream"));

// Read from consumer group
List<MapRecord<String, String, String>> messages = template.opsForStream()
    .read(Consumer.from("my-group", "my-consumer"),
        StreamReadOptions.empty().count(2),
        StreamOffset.create("my-stream", ReadOffset.lastConsumed()));
```

## StreamMessageListenerContainer (Imperative)

```java
// Listener
class MyListener implements StreamListener<String, MapRecord<String, String, String>> {
    @Override
    public void onMessage(MapRecord<String, String, String> message) {
        System.out.println("Stream: " + message.getStream());
        System.out.println("Id: " + message.getId());
        System.out.println("Body: " + message.getValue());
    }
}

// Container setup
StreamMessageListenerContainerOptions<String, MapRecord<String, String, String>> options =
    StreamMessageListenerContainerOptions.builder()
        .pollTimeout(Duration.ofMillis(100))
        .batchSize(10)
        .build();

StreamMessageListenerContainer<String, MapRecord<String, String, String>> container =
    StreamMessageListenerContainer.create(connectionFactory, options);
container.start();

// Register subscription
Subscription sub = container.receive(
    StreamOffset.fromStart("my-stream"),
    new MyListener());

// Consumer group subscription
Subscription sub = container.receive(
    Consumer.from("my-group", "my-consumer"),
    StreamOffset.create("my-stream", ReadOffset.lastConsumed()),
    new MyListener());

// Auto-acknowledge
Subscription sub = container.receiveAutoAck(
    Consumer.from("my-group", "my-consumer"),
    StreamOffset.create("my-stream", ReadOffset.lastConsumed()),
    new MyListener());
```

## StreamReceiver (Reactive)

```java
StreamReceiverOptions<String, MapRecord<String, String, String>> options =
    StreamReceiverOptions.builder()
        .pollTimeout(Duration.ofMillis(100))
        .build();

StreamReceiver<String, MapRecord<String, String, String>> receiver =
    StreamReceiver.create(connectionFactory, options);

// Consume stream
Flux<MapRecord<String, String, String>> messages =
    receiver.receive(StreamOffset.fromStart("my-stream"));

messages.doOnNext(msg -> {
    System.out.println("Id: " + msg.getId());
    System.out.println("Body: " + msg.getValue());
}).subscribe();

// Consumer group
Flux<MapRecord<String, String, String>> messages =
    receiver.receive(Consumer.from("my-group", "my-consumer"),
        StreamOffset.create("my-stream", ReadOffset.lastConsumed()));
```

## Acknowledgment

```java
// Manual acknowledgment
container.receive(
    Consumer.from("my-group", "my-consumer"),
    StreamOffset.create("my-stream", ReadOffset.lastConsumed()),
    msg -> {
        // process message
        template.opsForStream().acknowledge("my-group", msg);  // XACK
    });

// Auto-acknowledge
container.receiveAutoAck(
    Consumer.from("my-group", "my-consumer"),
    StreamOffset.create("my-stream", ReadOffset.lastConsumed()),
    msg -> { /* process */ });
```

## ReadOffset Strategies

| Strategy | Standalone | Consumer Group |
|---|---|---|
| `ReadOffset.latest()` | Read latest message | Read latest message |
| `ReadOffset.from("id")` | Read after specific ID | Read after specific ID |
| `ReadOffset.lastConsumed()` | Same as latest | Last consumed per consumer group |

```java
StreamOffset.latest("my-stream")               // XREAD $ STREAM my-stream ...
StreamOffset.fromStart("my-stream")             // XREAD STREAM my-stream 0-0
StreamOffset.from("my-stream", "0-0")
StreamOffset.create("my-stream", ReadOffset.lastConsumed())
```

## Serialization

| Stream Property | Template Serializer |
|---|---|
| Stream key | `keySerializer` |
| Field names (Map key) | `hashKeySerializer` |
| Field values (Map value) | `hashValueSerializer` |

## Object Records

```java
// Append
ObjectRecord<String, User> record = StreamRecords.newRecord()
    .in("user-logon")
    .ofObject(new User("night", "angel"));
template.opsForStream().add(record);

// Read back
List<ObjectRecord<String, User>> records = template.opsForStream()
    .read(User.class, StreamOffset.fromStart("user-logon"));

// With custom HashMapper
template.opsForStream(new Jackson2HashMapper(true)).add(record);
```

## Batch Processing

```java
StreamReadOptions readOptions = StreamReadOptions.empty()
    .count(100)                           // max 100 messages per read
    .block(Duration.ofSeconds(2));         // block up to 2 seconds
```

## Managing Streams

```java
// Trim stream
template.opsForStream().trim("my-stream", 1000);       // XTRIM MAXLEN 1000
template.opsForStream().trim("my-stream", 1000, true); // XTRIM MAXLEN ~1000 (approx)

// Get stream length
Long len = template.opsForStream().length("my-stream");
```

## Consumer Group Management

```java
// Create group
template.opsForStream().createGroup("my-stream", "my-group");

// Create group starting from latest
template.opsForStream().createGroup("my-stream", "my-group", ReadOffset.latest());

// Delete group
template.opsForStream().deleteGroup("my-stream", "my-group");

// Delete consumer
template.opsForStream().deleteConsumer("my-stream", "my-group", "my-consumer");

// Pending entries
PendingMessages pending = template.opsForStream()
    .pending("my-stream", Consumer.from("my-group", "my-consumer"));
```
