# Performance Optimization Reference

Reference: Spring Boot 4.0.6 — Performance, Caching, Data Access
Source: https://docs.spring.io/spring-boot/reference/data/sql.html
Source: https://docs.spring.io/spring-boot/reference/io/caching.html

## Hibernate Query Optimization

### Fetch Joins

```java
// BAD — N+1 queries:
@Query("SELECT o FROM Order o WHERE o.status = :status")

// GOOD — single query with join fetch:
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.status = :status")
List<Order> findByStatusWithItems(@Param("status") OrderStatus status);
```

### Multiple Fetch Joins (use Entity Graph instead)

```java
@EntityGraph(attributePaths = {"items", "payment", "shippingAddress"})
@Query("SELECT o FROM Order o WHERE o.status = :status")
List<Order> findByStatusDetailed(@Param("status") OrderStatus status);
```

### Entity Graphs (Ad-hoc)

```java
public interface OrderRepository extends JpaRepository<Order, UUID> {

    @EntityGraph(attributePaths = {"items.product", "payment"})
    List<Order> findByCustomerId(UUID customerId);
}
```

### Batch Fetching

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=20
spring.jpa.properties.hibernate.batch_fetch_style=PADDED
```

Per-entity override:

```java
@BatchSize(size = 20)
@OneToMany(mappedBy = "order")
private List<OrderItem> items;
```

### Subselect Fetching

```java
@Fetch(FetchMode.SUBSELECT)
@OneToMany(mappedBy = "order")
private List<OrderItem> items;
```

**Warning:** Subselect fetches ALL collections, not just the current entity's.

## N+1 Detection and Prevention

### Detection

1. **Enable SQL logging** in dev:
   ```properties
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.format_sql=true
   ```

2. **Enable Hibernate query plan cache logging**:
   ```properties
   logging.level.org.hibernate.stat=DEBUG
   spring.jpa.properties.hibernate.generate_statistics=true
   ```

3. **Use Hibernate's N+1 detector**:
   ```properties
   spring.jpa.properties.hibernate.query.fail_on_pagination_over_collection_fetch=true
   ```

### Prevention Checklist

- [ ] `@OneToMany` is LAZY by default — do NOT set EAGER
- [ ] Use `JOIN FETCH` or `@EntityGraph` when traversing lazy associations
- [ ] Set `default_batch_fetch_size`
- [ ] Use DTO projections instead of entities for read-only queries
- [ ] Avoid serializing lazy associations in REST responses
- [ ] Use `@Transactional` to avoid LazyInitializationException

## Caching with Spring Cache

### Enable Caching

```java
@SpringBootApplication
@EnableCaching
public class Application { }
```

### @Cacheable

```java
@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id")
    public ProductDTO findById(UUID id) {
        return productRepository.findById(id)
                .map(ProductMapper::toDTO)
                .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
    }
}
```

### @CacheEvict

```java
@CacheEvict(value = "products", key = "#id")
public void update(UUID id, UpdateProductRequest request) {
    // update logic
}

@CacheEvict(value = "products", allEntries = true)
public void refreshCache() {
    // force refresh
}
```

### @CachePut

```java
@CachePut(value = "products", key = "#result.id()")
public ProductDTO create(CreateProductRequest request) {
    return productService.create(request);
}
```

### @Caching (multiple annotations)

```java
@Caching(
    cacheable = @Cacheable("products"),
    evict = {
        @CacheEvict("productLists"),
        @CacheEvict(value = "products", key = "#id")
    }
)
public ProductDTO getProduct(UUID id) { return /* ... */ }
```

### Conditional Caching

```java
@Cacheable(value = "products", condition = "#id != null", unless = "#result.stock() < 10")
public ProductDTO findById(UUID id) { /* ... */ }
```

## Redis Cache Configuration

### Dependencies

```groovy
implementation 'org.springframework.boot:spring-boot-starter-data-redis'
implementation 'org.springframework.boot:spring-boot-starter-cache'
```

### Configuration

```properties
spring.cache.type=redis
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.cache.redis.time-to-live=10m
spring.cache.redis.cache-null-values=false
spring.cache.redis.use-key-prefix=true
spring.cache.redis.key-prefix=myapp:
```

### Custom Redis Cache Manager

```java
@Configuration
public class RedisCacheConfig {

    @Bean
    RedisCacheManagerBuilderCustomizer cacheManagerCustomizer() {
        return builder -> builder
            .withCacheConfiguration("products",
                RedisCacheConfiguration.defaultCacheConfig()
                    .entryTtl(Duration.ofMinutes(30))
                    .disableCachingNullValues())
            .withCacheConfiguration("users",
                RedisCacheConfiguration.defaultCacheConfig()
                    .entryTtl(Duration.ofHours(1))
                    .prefixCacheNameWith("user:"));
    }
}
```

## Caffeine Cache (Local)

### Dependencies

```groovy
implementation 'org.springframework.boot:spring-boot-starter-cache'
implementation 'com.github.ben-manes.caffeine:caffeine'
```

### Configuration

```properties
spring.cache.type=caffeine
spring.cache.caffeine.spec=maximumSize=500,expireAfterWrite=10m
```

### Custom Caffeine Config

```java
@Configuration
public class CaffeineCacheConfig {

    @Bean
    Caffeine<Object, Object> caffeineConfig() {
        return Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterWrite(Duration.ofMinutes(30))
            .recordStats();
    }

    @Bean
    CacheManager cacheManager(Caffeine<Object, Object> caffeine) {
        var manager = new CaffeineCacheManager();
        manager.setCaffeine(caffeine);
        manager.setCacheNames(Set.of("products", "users", "lookups"));
        return manager;
    }
}
```

## Connection Pooling (HikariCP)

HikariCP is the default connection pool in Spring Boot 4.

### Configuration

```properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.connection-timeout=20000
spring.datasource.hikari.max-lifetime=1200000
spring.datasource.hikari.pool-name=MyAppPool
spring.datasource.hikari.connection-test-query=SELECT 1
```

### Pool Sizing Guidelines

| Metric | Recommended |
|---|---|
| `maximum-pool-size` | `(core_count * 2) + effective_spindle_count` |
| `minimum-idle` | Same as max for fixed pool, smaller for variable |
| `connection-timeout` | 20-30s (longer than slow query) |
| `max-lifetime` | Slightly less than database's wait_timeout |
| `leak-detection-threshold` | 60s (for debugging leaks) |

### Monitoring HikariCP

```properties
spring.datasource.hikari.pool-name=MyAppPool
logging.level.com.zaxxer.hikari=DEBUG
```

Or via Actuator:

```text
GET /actuator/metrics/hikaricp.connections.active
GET /actuator/metrics/hikaricp.connections.idle
GET /actuator/metrics/hikaricp.connections.pending
GET /actuator/metrics/hikaricp.connections.max
```

## Database Indexing

### When to Index

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_customer_status ON orders(customer_id, status);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
```

### Indexing Checklist

- [ ] Primary keys (auto-indexed)
- [ ] Foreign keys used in JOINs
- [ ] Columns in WHERE clauses
- [ ] Columns in ORDER BY (with matching sort order)
- [ ] Composite indexes for multi-column queries (column order matters: equality first, range last)
- [ ] Partial indexes for filtered queries: `WHERE status = 'ACTIVE'`

### Indexing via JPA

```java
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_customer", columnList = "customer_id"),
    @Index(name = "idx_orders_status_created", columnList = "status, createdAt DESC")
})
@Entity
public class Order { /* ... */ }
```

## Query Profiling

### Spring Data JPA Query Logging

```properties
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE
logging.level.org.hibernate.stat=DEBUG

spring.jpa.properties.hibernate.generate_statistics=true
spring.jpa.properties.hibernate.session.events.log=true
```

### Slow Query Log

```properties
spring.jpa.properties.hibernate.session_factory.statement_inspector=com.example.SlowQueryInspector
```

```java
@Component
public class SlowQueryInspector implements StatementInspector {

    private static final long SLOW_THRESHOLD_MS = 500;

    @Override
    public String inspect(String sql) {
        return sql; // can modify or wrap with timing logic
    }
}
```

### Database-Level Profiling

```sql
-- PostgreSQL
EXPLAIN ANALYZE SELECT * FROM orders WHERE status = 'PENDING';
```

```properties
# PostgreSQL slow query log
logging.level.org.springframework.jdbc.core=DEBUG
```

## DTO Projections for Read Performance

### Interface Projection

```java
public interface UserSummary {
    String getEmail();
    String getFullName();
}

List<UserSummary> findByActiveTrue();
```

### JPQL Constructor Expression

```java
@Query("""
    SELECT new com.example.dto.UserDTO(
        u.id, u.email, u.fullName, u.createdAt)
    FROM User u
    """)
List<UserDTO> findAllDTOs();
```

### Record Projection

```java
public record UserListDTO(UUID id, String email, String fullName) {}

@Query("""
    SELECT new com.example.dto.UserListDTO(
        u.id, u.email, u.fullName)
    FROM User u
    """)
List<UserListDTO> findAllListDTOs();
```

## Read-Only Transactions

```java
@Service
@Transactional(readOnly = true)
public class ProductService {

    public List<ProductDTO> findAll() {
        return productRepository.findAll(); // no flush, no dirty checking
    }
}
```

## Prepared Statement Caching

```properties
spring.datasource.hikari.data-source-properties.cachePrepStmts=true
spring.datasource.hikari.data-source-properties.prepStmtCacheSize=250
spring.datasource.hikari.data-source-properties.prepStmtCacheSqlLimit=2048
spring.datasource.hikari.data-source-properties.useServerPrepStmts=true
```

## Second-Level Cache (Hibernate)

### Dependencies

```groovy
implementation 'org.hibernate.orm:hibernate-jcache'
implementation 'org.ehcache:ehcache:3.10.8'
```

### Configuration

```properties
spring.jpa.properties.hibernate.cache.use_second_level_cache=true
spring.jpa.properties.hibernate.cache.region.factory_class=jcache
spring.jpa.properties.hibernate.javax.cache.provider=org.ehcache.jsr107.EhcacheCachingProvider
```

### Entity Caching

```java
@Entity
@Cacheable
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class Product { /* ... */ }
```

## Connection and Query Timeouts

```properties
# JDBC
spring.datasource.hikari.connection-timeout=5000

# JPA Query timeout
spring.jpa.properties.jakarta.persistence.query.timeout=5000

# Transaction timeout
@Transactional(timeout = 10) // seconds

# Read timeout (RestClient/RestTemplate)
spring.mvc.async.request-timeout=5000
```

## Profiling with Micrometer

```java
@Configuration
public class MetricsConfig {

    @Bean
    TimedAspect timedAspect(MeterRegistry registry) {
        return new TimedAspect(registry);
    }
}
```

```java
@Service
public class ProductService {

    @Timed(value = "product.search", percentiles = {0.5, 0.95, 0.99})
    public Page<ProductDTO> search(String query, Pageable pageable) {
        // ...
    }
}
```

Exposed at `/actuator/metrics/product.search`.
