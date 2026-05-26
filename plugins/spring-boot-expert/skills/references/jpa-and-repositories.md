# JPA and Repositories Reference

Reference: Spring Boot 4.0.6 — Spring Data JPA, Hibernate 6.6
Source: https://docs.spring.io/spring-boot/reference/data/sql.html
Source: https://docs.spring.io/spring-data/jpa/reference/

## Entity Annotations and Best Practices

### Basic Entity Pattern

```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false, unique = true, length = 100)
    private String email;

    @Column(name = "full_name", nullable = false)
    private String fullName;

    @CreationTimestamp
    private Instant createdAt;

    @UpdateTimestamp
    private Instant updatedAt;

    @Version
    private Long version;

    protected User() {}

    public User(String email, String fullName) {
        this.email = email;
        this.fullName = fullName;
    }

    // getters
}
```

### Field-Level Annotations

| Annotation | Purpose |
|---|---|
| `@CreationTimestamp` | Sets on persist (Hibernate-specific) |
| `@UpdateTimestamp` | Sets on each update (Hibernate-specific) |
| `@Version` | Optimistic locking |
| `@Enumerated(EnumType.STRING)` | Store enum as string |
| `@Column(columnDefinition = "TEXT")` | Override DDL type |
| `@Lob` | Large object |
| `@Transient` | Not persisted |
| `@Formula("(select ...)")` | Derived (read-only) column |

### UUID Primary Keys

```java
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;
```

Requires Hibernate 6+. Stores as BINARY(16) or UUID column depending on dialect.

### Entity Lifecycle Callbacks

```java
@PrePersist
void prePersist() { /* before INSERT */ }

@PostPersist
void postPersist() { /* after INSERT */ }

@PreUpdate
void preUpdate() { /* before UPDATE */ }

@PostUpdate
void postUpdate() { /* after UPDATE */ }

@PreRemove
void preRemove() { /* before DELETE */ }

@PostRemove
void postRemove() { /* after DELETE */ }

@PostLoad
void postLoad() { /* after SELECT */ }
```

## Relationship configurations

### @OneToOne

```java
@Entity
public class Profile {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;
}
```

**Bidirectional:**

```java
@Entity
public class User {
    @OneToOne(mappedBy = "user", cascade = CascadeType.ALL,
              orphanRemoval = true, fetch = FetchType.LAZY)
    private Profile profile;
}
```

### @OneToMany / @ManyToOne

```java
@Entity
public class Order {
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL,
               orphanRemoval = true, fetch = FetchType.LAZY)
    private List<OrderItem> items = new ArrayList<>();
}
```

**Always use a default empty collection** to avoid null checks.

**Always use** `mappedBy` to indicate the owning side (the `@ManyToOne` side).

```java
@Entity
public class OrderItem {
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;
}
```

### @ManyToMany

```java
@Entity
public class Student {
    @ManyToMany
    @JoinTable(name = "student_course",
               joinColumns = @JoinColumn(name = "student_id"),
               inverseJoinColumns = @JoinColumn(name = "course_id"))
    private Set<Course> courses = new HashSet<>();
}
```

Use `Set` instead of `List` for ManyToMany to avoid duplicate rows on cascade.

**With additional columns (use the join entity pattern):**

```java
@Entity
@Table(name = "enrollment")
public class Enrollment {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "student_id")
    private Student student;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "course_id")
    private Course course;

    private LocalDate enrolledAt;
}
```

## Inheritance Strategies

| Strategy | Table | Pros | Cons |
|---|---|---|---|
| `SINGLE_TABLE` | One table | Fast, no joins | Null columns, constraint issues |
| `JOINED` | One per class | Normalized | Multiple joins on query |
| `TABLE_PER_CLASS` | One per concrete | No nulls | Polymorphic queries are expensive |

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "type")
public abstract class Payment { /* ... */ }

@Entity
@DiscriminatorValue("CREDIT_CARD")
public class CreditCardPayment extends Payment { /* ... */ }
```

## Spring Data JPA Repositories

### Repository Hierarchy

```
Repository<T, ID> (marker)
  └─ CrudRepository<T, ID> (CRUD operations)
       └─ ListCrudRepository<T, ID> (returns List instead of Iterable)
            └─ JpaRepository<T, ID> (JPA-specific: flush, batch)
            └─ PagingAndSortingRepository<T, ID> (deprecated — use JpaRepository)
```

**Prefer `JpaRepository`** for full-featured access.

### Basic Repository

```java
public interface UserRepository extends JpaRepository<User, UUID> {
}
```

### Derived Query Methods

```java
Optional<User> findByEmail(String email);
List<User> findByFullNameContainingIgnoreCase(String name);
Page<User> findByCreatedAtAfter(Instant since, Pageable pageable);
List<User> findByActiveTrueOrderByFullNameAsc();
boolean existsByEmail(String email);
long countByActive(boolean active);
void deleteByEmail(String email);
```

### Query Keywords

| Keyword | Sample |
|---|---|
| `And` | `findByLastnameAndFirstname` |
| `Or` | `findByLastnameOrFirstname` |
| `Between` | `findByStartDateBetween` |
| `LessThan` | `findByAgeLessThan` |
| `GreaterThanEqual` | `findByAgeGreaterThanEqual` |
| `After`/`Before` | `findByStartDateAfter` |
| `IsNull`/`IsNotNull` | `findByEmailIsNull` |
| `Like`/`NotLike` | `findByNameLike` |
| `StartingWith`/`EndingWith` | `findByNameStartingWith` |
| `Containing` (ignore case) | `findByNameContainingIgnoreCase` |
| `In`/`NotIn` | `findByAgeIn` |
| `True`/`False` | `findByActiveTrue` |
| `OrderBy` | `findByAgeOrderByLastnameDesc` |

### @Query

```java
public interface OrderRepository extends JpaRepository<Order, UUID> {

    @Query("""
        SELECT o FROM Order o
        JOIN FETCH o.items
        WHERE o.status = :status
        ORDER BY o.createdAt DESC
        """)
    List<Order> findByStatusWithItems(@Param("status") OrderStatus status);

    @Query("""
        SELECT new com.example.dto.OrderSummary(
            o.id, o.total, o.createdAt, COUNT(i)
        )
        FROM Order o
        JOIN o.items i
        GROUP BY o.id, o.total, o.createdAt
        """)
    List<OrderSummary> findAllSummaries();

    @Modifying
    @Query("UPDATE Order o SET o.status = :status WHERE o.id = :id")
    int updateStatus(@Param("id") UUID id, @Param("status") OrderStatus status);

    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("DELETE FROM Order o WHERE o.createdAt < :cutoff")
    int deleteOlderThan(@Param("cutoff") Instant cutoff);
}
```

### Native Queries

```java
@Query(value = "SELECT * FROM orders WHERE status = :status AND total > :min",
       nativeQuery = true)
List<Order> findNative(@Param("status") String status, @Param("min") BigDecimal min);
```

## Projections

### Interface Projection (Closed — only fetched fields)

```java
public interface UserSummary {
    String getEmail();
    String getFullName();
}
```

```java
List<UserSummary> findByActiveTrue();
```

### Dynamic Projection

```java
<T> List<T> findByActiveTrue(Class<T> type);
```

```java
List<UserSummary> users = repository.findByActiveTrue(UserSummary.class);
List<User> fullUsers = repository.findByActiveTrue(User.class);
```

### DTO Projection via JPQL

```java
public record UserDTO(String email, String fullName, Instant createdAt) {}

@Query("SELECT new com.example.dto.UserDTO(u.email, u.fullName, u.createdAt) FROM User u")
List<UserDTO> findAllDTOs();
```

## Specifications (Criteria API)

```java
public class UserSpecs {

    public static Specification<User> hasEmail(String email) {
        return (root, query, cb) ->
            email == null ? null : cb.equal(root.get("email"), email);
    }

    public static Specification<User> createdAfter(Instant since) {
        return (root, query, cb) ->
            since == null ? null : cb.greaterThan(root.get("createdAt"), since);
    }

    public static Specification<User> active() {
        return (root, query, cb) -> cb.isTrue(root.get("active"));
    }
}
```

```java
userRepository.findAll(Specification
    .where(UserSpecs.hasEmail("test@example.com"))
    .and(UserSpecs.active()));
```

Enable on repository:

```java
public interface UserRepository extends JpaRepository<User, UUID>,
                                        JpaSpecificationExecutor<User> {
}
```

## QueryDSL

```java
@SpringBootApplication
public class Application {
    // JPAQueryFactory is auto-configured if QueryDSL is on classpath
}

// Usage:
@Repository
public class CustomUserRepository {

    private final JPAQueryFactory queryFactory;

    public CustomUserRepository(JPAQueryFactory queryFactory) {
        this.queryFactory = queryFactory;
    }

    public List<User> findActiveUsersSince(Instant since) {
        QUser user = QUser.user;
        return queryFactory.selectFrom(user)
            .where(user.active.isTrue()
                .and(user.createdAt.after(since)))
            .orderBy(user.createdAt.desc())
            .fetch();
    }
}
```

```groovy
implementation 'com.querydsl:querydsl-jpa:5.1.0'
annotationProcessor 'com.querydsl:querydsl-apt:5.1.0:jakarta'
```

## Schema Generation with Flyway/Liquibase

### Flyway

```properties
spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
spring.flyway.baseline-on-migrate=true
```

```sql
-- V1__create_users_table.sql
CREATE TABLE users (
    id BINARY(16) PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    full_name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP,
    version BIGINT NOT NULL DEFAULT 0
);
```

### Liquibase

```yaml
spring:
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.yaml
```

### Validation

```properties
spring.jpa.hibernate.ddl-auto=validate
```

Use `validate` in production — never `update` or `create-drop`.

## Auditing

```java
@Configuration
@EnableJpaAuditing(dateTimeProviderRef = "auditingDateTimeProvider")
public class JpaConfig {

    @Bean
    DateTimeProvider auditingDateTimeProvider() {
        return () -> Optional.of(Instant.now());
    }
}
```

```java
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Order {

    @CreatedDate
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    @CreatedBy
    private String createdBy;

    @LastModifiedBy
    private String lastModifiedBy;
}
```

## Transactions

```java
@Service
@Transactional(readOnly = true)
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public Optional<User> findById(UUID id) {
        return userRepository.findById(id);
    }

    @Transactional
    public User create(CreateUserRequest request) {
        return userRepository.save(new User(request.email(), request.fullName()));
    }
}
```

### Transaction Propagation

| Propagation | Behavior |
|---|---|
| `REQUIRED` (default) | Join current or create new |
| `REQUIRES_NEW` | Suspend current, create new |
| `NESTED` | Savepoint within current |
| `MANDATORY` | Fail if no current |
| `NEVER` | Fail if current |
| `SUPPORTS` | Optional |
| `NOT_SUPPORTED` | Suspend current |

### Transaction Rollback

```java
@Transactional(rollbackFor = DataIntegrityViolationException.class,
               noRollbackFor = BusinessException.class)
```

## N+1 Query Prevention

### Fetch Join

```java
@Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.id = :id")
Optional<Order> findByIdWithItems(@Param("id") UUID id);
```

### Entity Graph

```java
@Entity
@NamedEntityGraph(name = "Order.withItems", attributeNodes = @NamedAttributeNode("items"))
public class Order { /* ... */ }
```

```java
@EntityGraph("Order.withItems")
List<Order> findAll();
```

Or ad-hoc:

```java
@EntityGraph(attributePaths = {"items", "payment"})
List<Order> findAll();
```

### Batch Size

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=20
```

or on entity:

```java
@BatchSize(size = 20)
@OneToMany(mappedBy = "order")
private List<OrderItem> items;
```

## Pagination and Sorting

```java
Page<User> users = userRepository.findAll(
    PageRequest.of(0, 20, Sort.by("createdAt").descending()));
```

```java
@Query("SELECT u FROM User u WHERE u.active = true")
Page<User> findActiveUsers(Pageable pageable);
```

For count-query optimization (no count needed):

```java
@Query(value = "SELECT u FROM User u WHERE u.active = true",
       countQuery = "SELECT COUNT(u) FROM User u WHERE u.active = true")
Page<User> findActiveUsersWithCount(Pageable pageable);
```

### Slice (no count query — better for infinite scroll)

```java
Slice<User> findByEmailContaining(String email, Pageable pageable);
```

## Locking

### Optimistic Locking

```java
@Entity
public class Account {
    @Version
    private Long version;
}
```

### Pessimistic Locking

```java
public interface AccountRepository extends JpaRepository<Account, UUID> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT a FROM Account a WHERE a.id = :id")
    Optional<Account> findByIdForUpdate(@Param("id") UUID id);
}
```

## Multi-Database Configuration

```java
@Configuration
public class DataSourceConfig {

    @Primary
    @Bean
    @ConfigurationProperties("spring.datasource.primary")
    DataSource primaryDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean
    @ConfigurationProperties("spring.datasource.secondary")
    DataSource secondaryDataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

```properties
spring.datasource.primary.url=jdbc:postgresql://localhost:5432/primary
spring.datasource.primary.username=app
spring.datasource.secondary.url=jdbc:postgresql://localhost:5432/reporting
spring.datasource.secondary.username=reporter
```
