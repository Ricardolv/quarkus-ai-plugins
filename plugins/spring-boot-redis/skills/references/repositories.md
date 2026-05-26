# Redis Repositories

Reference: Spring Data Redis 4.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/redis/reference/redis/redis-repositories/usage.html

## @RedisHash Entity

```java
@RedisHash("people")
public class Person {

    @Id
    private String id;
    private String firstname;
    private String lastname;
    private Address address;

    @TimeToLive
    private Long ttl;        // seconds

    @Indexed
    private Integer age;

    @Reference
    private Person mother;   // stored as key reference, not embedded
}
```

## Enable Redis Repositories

```java
@Configuration
@EnableRedisRepositories(basePackages = "com.example.repositories")
public class RedisConfig {

    @Bean
    public RedisConnectionFactory connectionFactory() {
        return new LettuceConnectionFactory();
    }

    @Bean
    public RedisTemplate<?, ?> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<byte[], byte[]> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        return template;
    }
}
```

## Basic Repository

```java
public interface PersonRepository extends CrudRepository<Person, String> {

    // Derived query methods
    List<Person> findByLastname(String lastname);
    List<Person> findByFirstnameAndLastname(String firstname, String lastname);
    List<Person> findByAgeBetween(int min, int max);

    // Use @Query for Redis-specific queries
    @Query("{ 'firstname' : ?0 }")
    List<Person> findByFirstnameCustom(String firstname);
}
```

## CRUD Operations

```java
Person rand = new Person("rand", "al'thor");
rand.setAddress(new Address("emond's field", "andor"));

repo.save(rand);                      // creates hash with key "people:<id>"
Person found = repo.findById(rand.getId());
long count = repo.count();
repo.delete(rand);
repo.deleteById(rand.getId());
```

## Partial Updates

```java
PartialUpdate<Person> update = new PartialUpdate<>("e2c7dcee", Person.class)
    .set("firstname", "mat")
    .set("address.city", "emond's field")  // nested property
    .del("age")                            // remove field
    .refreshTtl(true);                     // update server TTL

template.update(update);
```

## @Reference

```java
@RedisHash("people")
public class Person {
    @Id String id;
    String name;

    @Reference
    private Person mother;

    @Reference
    private List<Person> children;
}
```

References store only the key (`keyspace:id`) in the hash. Referenced objects are not auto-persisted.

## Object-to-Hash Mapping

### Default (ObjectHashMapper)

```java
// Uses @RedisHash keyspace and @Id for key generation
// Properties are stored as hash fields
// Nested objects are flattened with dot notation by default
```

### JacksonHashMapper

```java
HashMapper<Object, String, Object> mapper = new Jackson2HashMapper(true);

// Or configure on repository
@Bean
public RedisMappingContext redisMappingContext() {
    return new RedisMappingContext();
}

@Bean
public RedisConverter redisConverter(RedisMappingContext mappingContext) {
    return new MappingRedisConverter(mappingContext);
}

@Bean
public ObjectHashMapper hashMapper(RedisConverter converter) {
    return new ObjectHashMapper(converter);
}
```

## Secondary Indexes

```java
@RedisHash("people")
public class Person {
    @Id String id;

    @Indexed
    private String email;

    @Indexed
    private Integer age;

    @Indexed
    private Boolean active;
}
```

Automatic index management:
- Index entries are created on save
- Index entries are removed on delete
- Query methods on indexed fields use Redis secondary indexes

## Time-To-Live (TTL)

```java
@RedisHash("people")
public class Person {
    @Id String id;

    @TimeToLive
    private Long expiration;  // seconds, null = no expiration
}

// Per-entity TTL
@RedisHash(value = "people", timeToLive = 3600)
public class Session {
    @Id String id;
}
```

## Redis-Specific Query Methods

```java
public interface PersonRepository extends CrudRepository<Person, String> {

    // Custom query with SpEL
    @Query("{ 'firstname' : ?#{[0]} }")
    List<Person> findByFirstname(String firstname);

    // Geo-spatial query
    List<Person> findByLocationNear(Point point, Distance distance);
}
```

## Query by Example

```java
Person probe = new Person();
probe.setFirstname("rand");

ExampleMatcher matcher = ExampleMatcher.matching()
    .withStringMatcher(StringMatcher.EXACT);

Example<Person> example = Example.of(probe, matcher);
List<Person> results = repo.findAll(example);
```

## Keyspaces

```java
// @RedisHash value defines the keyspace prefix
@RedisHash("people")
public class Person { }

// Stored as Redis keys:
// people:<id>           → Hash
// people:<id>:idx       → Index entries
// people:<email>        → Secondary index
```

## Repository Configuration with Sentinel

```java
@Configuration
@EnableRedisRepositories
public class RedisSentinelConfig {

    @Bean
    public RedisConnectionFactory connectionFactory() {
        RedisSentinelConfiguration sentinelConfig = new RedisSentinelConfiguration()
            .master("mymaster")
            .sentinel("127.0.0.1", 26379)
            .sentinel("127.0.0.1", 26380);
        return new LettuceConnectionFactory(sentinelConfig);
    }
}
```

## Key Anatomy

Given an entity with `@RedisHash("people")` and `id = "5d67b7e1"`:

| Key | Type | Value |
|---|---|---|
| `people:5d67b7e1` | HASH | Entity fields |
| `people:5d67b7e1:idx` | HASH | Index metadata |
| `people:email:user@example.com` | SET | IDs with matching email |
| `people:age:25` | SET | IDs with matching age |

## Key Repository Operations

```java
template.opsForSet().size("people:email:user@example.com");  // check index
template.delete("people:5d67b7e1");                          // remove entity + indexes
```
