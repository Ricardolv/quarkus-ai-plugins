# RedisTemplate API

Reference: Spring Data Redis 4.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/redis/reference/redis/template.html

## Starter Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      database: 0
      username:
      password:
      timeout: 60s
      connect-timeout: 10s
      client-name:
      client-type: lettuce  # lettuce or jedis
      lettuce:
        pool:
          enabled: true
          max-active: 16
          max-idle: 8
          min-idle: 4
          max-wait: 5s
        shutdown-timeout: 100ms
      jedis:
        pool:
          enabled: true
          max-active: 16
          max-idle: 8
          min-idle: 4
          max-wait: 5s
```

## Connection Factories

```java
// Lettuce (default for Spring Boot)
LettuceConnectionFactory connectionFactory = new LettuceConnectionFactory("localhost", 6379);

// With connection pooling
@Bean
public LettuceConnectionFactory redisConnectionFactory() {
    LettucePoolingClientConfiguration config = LettucePoolingClientConfiguration.builder()
        .poolConfig(new GenericObjectPoolConfig())
        .build();
    return new LettuceConnectionFactory(new RedisStandaloneConfiguration("localhost", 6379), config);
}

// Jedis
JedisConnectionFactory connectionFactory = new JedisConnectionFactory();
connectionFactory.setHostName("localhost");
connectionFactory.setPort(6379);
```

## RedisTemplate Configuration

```java
@Bean
public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
    RedisTemplate<String, Object> template = new RedisTemplate<>();
    template.setConnectionFactory(connectionFactory);
    template.setKeySerializer(new StringRedisSerializer());
    template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
    template.setHashKeySerializer(new StringRedisSerializer());
    template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
    template.afterPropertiesSet();
    return template;
}
```

## StringRedisTemplate

```java
@Bean
public StringRedisTemplate stringRedisTemplate(RedisConnectionFactory factory) {
    return new StringRedisTemplate(factory);
}

// Usage
@Autowired StringRedisTemplate redis;
redis.opsForValue().set("key", "value");
String val = redis.opsForValue().get("key");
```

## Operational Views

### Value Operations (Strings)

```java
ValueOperations<String, String> v = template.opsForValue();
v.set("key", "value");
v.set("key", "value", Duration.ofSeconds(60)); // with TTL
v.setIfAbsent("key", "value");                 // SETNX
v.multiGet(List.of("k1", "k2"));               // MGET
v.increment("counter");                        // INCR
v.increment("counter", 5);                     // INCRBY
v.append("key", "suffix");                     // APPEND
v.get("key", 0, 3);                            // GETRANGE
String old = v.getAndSet("key", "newVal");     // GETSET
```

### Hash Operations

```java
HashOperations<String, String, Object> h = template.opsForHash();
h.put("hash", "field1", "value1");
h.putAll("hash", Map.of("f1", "v1", "f2", "v2"));
h.get("hash", "field1");
h.entries("hash");
h.keys("hash");
h.values("hash");
h.size("hash");
h.hasKey("hash", "field1");
h.increment("hash", "counter", 1);
h.delete("hash", "field1");
h.putIfAbsent("hash", "field", "value");
h.multiGet("hash", List.of("f1", "f2"));
```

### List Operations

```java
ListOperations<String, String> l = template.opsForList();
l.leftPush("list", "a");                         // LPUSH
l.leftPushAll("list", "b", "c");                 // LPUSH multiple
l.rightPush("list", "z");                        // RPUSH
l.leftPop("list");                               // LPOP
l.rightPop("list");                              // RPOP
l.rightPopAndLeftPush("src", "dst");             // RPOPLPUSH
l.range("list", 0, -1);                          // LRANGE
l.size("list");                                  // LLEN
l.set("list", 0, "newVal");                      // LSET
l.remove("list", 1, "value");                    // LREM
l.index("list", 0);                              // LINDEX
l.trim("list", 0, 10);                           // LTRIM
```

### Set Operations

```java
SetOperations<String, String> s = template.opsForSet();
s.add("set", "a", "b", "c");                     // SADD
s.members("set");                                 // SMEMBERS
s.isMember("set", "a");                           // SISMEMBER
s.size("set");                                    // SCARD
s.remove("set", "a");                             // SREM
s.pop("set");                                     // SPOP
s.move("set", "a", "otherSet");                   // SMOVE
s.intersect("set1", "set2");                      // SINTER
s.union("set1", "set2");                          // SUNION
s.difference("set1", "set2");                     // SDIFF
s.randomMember("set");                            // SRANDMEMBER
```

### ZSet Operations (Sorted Sets)

```java
ZSetOperations<String, String> z = template.opsForZSet();
z.add("zset", "a", 1.0);                          // ZADD
z.add("zset", Set.of(ZSetOperations.TypedTuple.of("b", 2.0)));
z.range("zset", 0, -1);                           // ZRANGE
z.reverseRange("zset", 0, -1);                    // ZREVRANGE
z.rangeByScore("zset", 0, 100);                   // ZRANGEBYSCORE
z.rank("zset", "a");                              // ZRANK
z.reverseRank("zset", "a");                       // ZREVRANK
z.score("zset", "a");                             // ZSCORE
z.incrementScore("zset", "a", 0.5);               // ZINCRBY
z.size("zset");                                   // ZCARD
z.count("zset", 0, 100);                          // ZCOUNT
z.remove("zset", "a");                            // ZREM
z.removeRange("zset", 0, 5);                      // ZREMRANGEBYRANK
```

### Geo Operations

```java
GeoOperations<String, String> g = template.opsForGeo();
g.add("geo", new Point(13.361389, 38.115556), "Palermo");
g.add("geo", new Point(15.087269, 37.502669), "Catania");

List<Point> pos = g.position("geo", "Palermo");
Distance dist = g.distance("geo", "Palermo", "Catania", Metrics.KILOMETERS);
GeoResults<GeoLocation<String>> near = g.radius("geo", 
    new Circle(new Point(15, 37), new Distance(200, Metrics.KILOMETERS)));
g.hash("geo", "Palermo");                         // GEOHASH
```

### HyperLogLog Operations

```java
HyperLogLogOperations<String, String> hll = template.opsForHyperLogLog();
hll.add("hll", "a", "b", "c");
hll.size("hll");                                   // PFCOUNT
hll.union("dest", "hll1", "hll2");                 // PFMERGE
```

### Stream Operations

```java
StreamOperations<String, ?, ?> stream = template.opsForStream();
// See streams.md for detailed stream operations
```

## Key-Bound Operations

```java
BoundValueOperations<String, String> bv = template.boundValueOps("key");
bv.set("value");
bv.append("suffix");
String val = bv.get();

BoundHashOperations<String, String, Object> bh = template.boundHashOps("key");
bh.put("field", "value");

BoundListOperations<String, String> bl = template.boundListOps("key");
bl.leftPush("a");

BoundSetOperations<String, String> bs = template.boundSetOps("key");
bs.add("a", "b");

BoundZSetOperations<String, String> bz = template.boundZSetOps("key");
bz.add("a", 1.0);

BoundGeoOperations<String, String> bg = template.boundGeoOps("key");
bg.add(new Point(13.36, 38.12), "Palermo");
```

## Key-Level Operations

```java
template.expire("key", Duration.ofSeconds(60));     // EXPIRE
template.expireAt("key", Instant.now().plusSeconds(60));
template.getExpire("key");                          // TTL
template.persist("key");                            // PERSIST
template.hasKey("key");                             // EXISTS
template.delete("key");                             // DEL
template.unlink("key");                             // UNLINK (async)
template.rename("oldKey", "newKey");                // RENAME
template.renameIfAbsent("oldKey", "newKey");        // RENAMENX
template.randomKey();                               // RANDOMKEY
template.keys("prefix*");                           // KEYS
template.scan(ScanOptions.scanOptions().match("prefix*").build());
template.type("key");                               // TYPE
template.move("key", 1);                            // MOVE to DB index
```

## Serializers

```java
// String
StringRedisSerializer.UTF_8
new StringRedisSerializer(StandardCharsets.UTF_8)

// JSON
new Jackson2JsonRedisSerializer<>(User.class)
new GenericJackson2JsonRedisSerializer()  // includes @class type info

// JDK (default - avoid in production)
new JdkSerializationRedisSerializer()

// Custom
new GenericToStringSerializer(Long.class)
new OxmSerializer()

// Byte array (raw)
// set enableDefaultSerializer to false and use byte[]
```

## ReactiveRedisTemplate

```java
@Bean
public ReactiveRedisTemplate<String, String> reactiveRedisTemplate(
        ReactiveRedisConnectionFactory factory) {
    return new ReactiveRedisTemplate<>(factory, RedisSerializationContext.string());
}

// Usage
@Autowired ReactiveRedisTemplate<String, String> template;
Mono<Boolean> set = template.opsForValue().set("foo", "bar");
Mono<String> get = template.opsForValue().get("foo");
```

## RedisCallback (Low-Level Access)

```java
template.execute((RedisCallback<Object>) connection -> {
    connection.set("key".getBytes(), "value".getBytes());
    Long size = connection.dbSize();
    connection.flushDb();
    return size;
});

// With StringRedisTemplate, cast to StringRedisConnection
stringTemplate.execute((RedisCallback<Object>) connection -> {
    ((StringRedisConnection) connection).set("key", "value");
    return null;
});
```

## Reactive Connection-Based Access

```java
template.execute(ReactiveRedisCallback.of(connection ->
    connection.stringCommands().set(
        ByteBuffer.wrap("key".getBytes()),
        ByteBuffer.wrap("value".getBytes())
    )
));
```
