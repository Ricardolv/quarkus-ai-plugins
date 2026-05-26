# Advanced Redis Topics

Reference: Spring Data Redis 4.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/redis/reference/

## Redis Cache

```yaml
spring:
  cache:
    type: redis
  redis:
    cache:
      key-prefix: myapp:
      time-to-live: 60s
      cache-null-values: false
      use-key-prefix: true
```

```java
@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id")
    public Product getProduct(Long id) { ... }

    @CachePut(value = "products", key = "#product.id")
    public Product update(Product product) { ... }

    @CacheEvict(value = "products", key = "#id")
    public void delete(Long id) { ... }
}
```

### Customization

```java
@Bean
public RedisCacheManagerBuilderCustomizer cacheCustomizer() {
    return builder -> builder
        .withCacheConfiguration("products",
            RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(5))
                .disableCachingNullValues())
        .withCacheConfiguration("sessions",
            RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofHours(1))
                .prefixCacheNameWith("sess:"));
}
```

## Lua Scripting

```java
// Define script
DefaultRedisScript<Long> script = new DefaultRedisScript<>();
script.setScriptText("return redis.call('SET', KEYS[1], ARGV[1])");
script.setResultType(Long.class);

// Execute
Long result = template.execute(script, List.of("mykey"), "myvalue");

// Load and execute by SHA
String sha = template.execute(
    new DefaultRedisScript<>("return redis.sha1hex(…)"));
Long result = template.execute(script, sha, List.of("key"), "value");

// Atomic CAS operation
DefaultRedisScript<Boolean> cas = new DefaultRedisScript<>();
cas.setScriptText("""
    local current = redis.call('GET', KEYS[1])
    if current == ARGV[1] then
        redis.call('SET', KEYS[1], ARGV[2])
        return true
    end
    return false
""");
cas.setResultType(Boolean.class);

boolean updated = template.execute(cas, List.of("mykey"), "expected", "newValue");
```

### Script Location

```java
DefaultRedisScript<Long> script = new DefaultRedisScript<>();
script.setLocation(new ClassPathResource("scripts/increment.lua"));
script.setResultType(Long.class);
```

## Redis Transactions

```java
// Execute within a transaction (MULTI/EXEC)
List<Object> results = template.execute(new SessionCallback<List<Object>>() {
    @Override
    public List<Object> execute(RedisOperations operations) {
        operations.multi();
        operations.opsForValue().set("key1", "value1");
        operations.opsForValue().set("key2", "value2");
        operations.opsForHash().put("hash", "field", "value");
        return operations.exec();  // returns list of results
    }
});

// Discard
template.execute(new SessionCallback<Object>() {
    @Override
    public Object execute(RedisOperations operations) {
        operations.multi();
        operations.opsForValue().set("key", "value");
        operations.discard();
        return null;
    }
});

// Enable transaction support on template
template.setEnableTransactionSupport(true);
// Now @Transactional works with Redis
```

## Pipelining

```java
// Execute commands in pipeline (non-blocking, ordered results)
List<Object> results = template.executePipelined(
    new SessionCallback<Object>() {
        @Override
        public Object execute(RedisOperations operations) {
            operations.opsForValue().set("key1", "value1");
            operations.opsForValue().set("key2", "value2");
            operations.opsForValue().get("key1");
            return null;  // pipelined, results returned in order
        }
    });
```

## Redis Cluster

```yaml
spring:
  data:
    redis:
      cluster:
        nodes:
          - 127.0.0.1:6379
          - 127.0.0.1:6380
          - 127.0.0.1:6381
        max-redirects: 3
```

```java
@Bean
public RedisConnectionFactory connectionFactory() {
    RedisClusterConfiguration config = new RedisClusterConfiguration()
        .clusterNode("127.0.0.1", 6379)
        .clusterNode("127.0.0.1", 6380);
    return new LettuceConnectionFactory(config);
}
```

## Redis Sentinel

```yaml
spring:
  data:
    redis:
      sentinel:
        master: mymaster
        nodes:
          - 127.0.0.1:26379
          - 127.0.0.1:26380
```

```java
@Bean
public RedisConnectionFactory connectionFactory() {
    RedisSentinelConfiguration config = new RedisSentinelConfiguration()
        .master("mymaster")
        .sentinel("127.0.0.1", 26379)
        .sentinel("127.0.0.1", 26380);
    return new LettuceConnectionFactory(config);
}
```

## Connection Modes

| Mode | Configuration | Use Case |
|---|---|---|
| Standalone | Single host:port | Development, simple deployments |
| Replicated | Master + replicas | Read scaling |
| Cluster | Multiple nodes, sharding | High availability, horizontal scaling |
| Sentinel | Sentinel-monitored failover | HA with automatic failover |

## Observability (Micrometer)

```yaml
spring:
  data:
    redis:
      observe: true
```

Spring Data Redis instruments operations via Micrometer:

```java
// Automatic metrics:
// redis.commands (timer)
// Commands like GET, SET, etc. are automatically timed

// Custom observation
@Bean
public RedisObservationConvention customConvention() {
    return new DefaultRedisObservationConvention() {
        @Override
        public String getName() {
            return "custom.redis.operation";
        }
    };
}
```

## Support Classes

### Atomic Counters

```java
// RedisAtomicLong
RedisAtomicLong counter = new RedisAtomicLong("global-counter",
    Objects.requireNonNull(template.getConnectionFactory()));
counter.incrementAndGet();
counter.addAndGet(10);
counter.get();

// RedisAtomicDouble
RedisAtomicDouble dCounter = new RedisAtomicDouble("score",
    Objects.requireNonNull(template.getConnectionFactory()));
dCounter.addAndGet(5.5);
```

### List Operations

```java
// Right-based queue (blocking)
String msg = template.opsForList().rightPop("queue", Duration.ofSeconds(10));

// Right-pop-left-push (reliable queue)
template.opsForList().rightPopAndLeftPush("queue", "processing-queue");

// Left-pop from one, right-push to another
template.opsForList().rightPopAndLeftPush("src", "dst", Duration.ofSeconds(5));
```

## SSL / TLS

```yaml
spring:
  data:
    redis:
      ssl:
        enabled: true
```

```java
LettuceClientConfiguration config = LettuceClientConfiguration.builder()
    .useSsl()
    .build();
LettuceConnectionFactory factory = new LettuceConnectionFactory(
    new RedisStandaloneConfiguration("host", 6379), config);
```
