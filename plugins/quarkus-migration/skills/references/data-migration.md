## Data Migration (Spring Data → Quarkus)

This reference covers migrating:

- **Spring Data JPA → Hibernate ORM Panache** (imperative) or **Hibernate Reactive Panache** (reactive)
- **Spring Data MongoDB → MongoDB Panache** (imperative/reactive)
- **Spring Data Redis → Quarkus Redis client** (`RedisDataSource` / `ReactiveRedisDataSource`)

### 1) Spring Data JPA → Panache (Hibernate ORM)

#### Dependency mapping

- Spring: Spring Boot Data JPA starter
- Quarkus (typical):
  - `io.quarkus:quarkus-hibernate-orm-panache`
  - `io.quarkus:quarkus-jdbc-postgresql` (or your JDBC driver)

#### Repository pattern mapping

Spring Data commonly uses interfaces like:

- `JpaRepository<Entity, Id>`
- derived query methods (`findByStatusAndType(...)`)
- `Pageable`/`Page<T>`

In Quarkus Panache you usually choose **one of two styles**:

1) **Active Record**: entity extends `PanacheEntity` / `PanacheEntityBase`
2) **Repository**: CDI bean implements `PanacheRepository<Entity>`

**Spring repository → Panache repository** (conceptual mapping):

- `interface FooRepository extends JpaRepository<Foo, Long>` → `@ApplicationScoped class FooRepository implements PanacheRepository<Foo>`
- `findAll(Pageable)` → `findAll().page(Page.of(pageIndex, pageSize)).list()`
- derived query methods → `find("status = ?1 and type = ?2", status, type)`

#### Transactions

- Spring: `@Transactional` (org.springframework.transaction.annotation.Transactional)
- Quarkus: `@Transactional` (jakarta.transaction.Transactional)

Use `jakarta.transaction.Transactional` for imperative persistence. For reactive persistence, use the reactive transaction patterns provided by Hibernate Reactive.

#### Migration checklist (JPA)

- Convert repository interfaces to:
  - Panache repositories, **or**
  - entities with Panache active-record helpers
- Replace derived query methods with explicit Panache queries (`find`, `count`, `delete`)
- Replace `Pageable` usage with `io.quarkus.panache.common.Page`
- Ensure correct Quarkus datasource configuration and dialect auto-detection

### 2) Spring Data MongoDB → MongoDB Panache

#### Dependency mapping

- Spring: Spring Boot MongoDB starter
- Quarkus (typical):
  - `io.quarkus:quarkus-mongodb-panache`
  - For reactive: `io.quarkus:quarkus-mongodb-panache` + reactive APIs (Reactive Panache types)

#### Concept mapping

| Spring Data Mongo | Quarkus MongoDB Panache |
|---|---|
| `@Document` | `@MongoEntity` (optional) |
| `MongoRepository<T, ID>` | `PanacheMongoRepository<T>` |
| `ReactiveMongoRepository` | `ReactivePanacheMongoRepository<T>` |
| `MongoTemplate` | `MongoClient` / `ReactiveMongoClient` |

Migration tip: if you previously relied on `MongoTemplate` for aggregations, you can keep low-level access via `MongoClient` while still using Panache for common CRUD.

### 3) Spring Data Redis → Quarkus Redis client

#### Dependency mapping

- Spring: Spring Boot Data Redis starter
- Quarkus:
  - `io.quarkus:quarkus-redis-client`
  - Optional caching: `io.quarkus:quarkus-cache` (Caffeine by default; can be backed by Redis depending on setup)

#### API mapping

| Spring Data Redis | Quarkus |
|---|---|
| `RedisTemplate<K,V>` | `RedisDataSource` typed commands (`ds.value(MyType.class)`, `ds.hash(...)`, etc.) |
| `ReactiveRedisTemplate` | `ReactiveRedisDataSource` (Mutiny `Uni` / `Multi`) |
| Spring Cache (`@Cacheable`) | Quarkus Cache (`@CacheResult`, `@CacheInvalidate`, `@CacheInvalidateAll`) |

### 4) Migration strategy (recommended)

- **Phase 1**: keep your database technology the same; migrate framework and wiring first
- **Phase 2**: migrate repository/service layers to Panache incrementally (one aggregate at a time)
- **Phase 3**: only after functional parity, consider deeper refactors (reactive persistence, schema optimizations)

### 5) Common pitfalls

- Mixing blocking persistence calls inside reactive REST endpoints (use reactive persistence or offload with `@Blocking`)
- Assuming Spring-derived query method generation exists (Panache uses explicit queries)
- Carrying over `@EntityScan`, `@EnableJpaRepositories`, `@EnableMongoRepositories` (not needed in Quarkus)
