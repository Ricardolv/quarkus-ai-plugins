# Data Integration Reference

Reference: Spring Boot 4 — Spring for GraphQL 2.0.3
Source: https://docs.spring.io/spring-graphql/reference/data.html

## Querydsl Integration

Use Querydsl for type-safe, dynamic query predicates. Declare a `QuerydslPredicateExecutor` repository:

```java
public interface AccountRepository extends Repository<Account, Long>,
        QuerydslPredicateExecutor<Account> {
}
```

Create a DataFetcher:

```java
// Single result
DataFetcher<Account> dataFetcher =
    QuerydslDataFetcher.builder(repository).single();

// Multi-result
DataFetcher<Iterable<Account>> dataFetcher =
    QuerydslDataFetcher.builder(repository).many();

// Paginated (scrolling)
DataFetcher<Iterable<Account>> dataFetcher =
    QuerydslDataFetcher.builder(repository).scrollable();
```

Register via `RuntimeWiringConfigurer`. Builds a Querydsl `Predicate` from GraphQL arguments automatically.

### Customizations

Use `QuerydslBinderCustomizer` to customize argument-to-predicate binding beyond the default "equals":

```java
QuerydslDataFetcher.builder(repository)
    .customizer(new MyBinderCustomizer())
    .single();
```

### Projections

Apply Spring Data projections:

```java
interface AccountProjection {
    String getName();
    String getIdentifier();
}

QuerydslDataFetcher.builder(repository)
    .projectAs(AccountProjection.class)
    .many();
```

### Build Setup

```xml
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-apt</artifactId>
    <version>${querydsl.version}</version>
    <classifier>jakarta</classifier>
    <scope>provided</scope>
</dependency>
```

## Query by Example Integration

Use a `QueryByExampleExecutor` repository:

```java
public interface AccountRepository extends Repository<Account, Long>,
        QueryByExampleExecutor<Account> {
}
```

Create a DataFetcher:

```java
DataFetcher<Account> single = QueryByExampleDataFetcher.builder(repository).single();
DataFetcher<Iterable<Account>> many = QueryByExampleDataFetcher.builder(repository).many();
DataFetcher<Iterable<Account>> scrollable = QueryByExampleDataFetcher.builder(repository).scrollable();
```

Supports projections via `.projectAs(TargetType.class)`. Works with JPA, MongoDB, Neo4j, Redis, and R2DBC (reactive).

## @GraphQlRepository Auto-Registration

Annotate a repository to auto-register it as a DataFetcher:

```java
@GraphQlRepository
public interface BookRepository extends Repository<Book, Long>,
        QuerydslPredicateExecutor<Book> {
}
```

The `typeName` attribute maps to the GraphQL type name. Auto-registration supports single, multi, and paginated queries. Auto-detects `QuerydslBinderCustomizer` and `QueryByExampleBuilderCustomizer` implementations on the repository.

## Pagination: Scrolling

Spring for GraphQL provides built-in `ConnectionAdapter` implementations for Spring Data's `Window` and `Slice`:

```java
CursorStrategy<ScrollPosition> strategy = CursorStrategy.withEncoder(
    new ScrollPositionCursorStrategy(),
    CursorEncoder.base64());

ConnectionFieldTypeVisitor.create(List.of(
    new WindowConnectionAdapter(strategy),
    new SliceConnectionAdapter(strategy)));
```

The Boot Starter auto-configures connection types, `CursorStrategy<ScrollPosition>` with Base64 encoding, and `ConnectionFieldTypeVisitor` when Spring Data is on the classpath.

### Keyset Position

For `KeysetScrollPosition`, configure `ScrollPositionCursorStrategy` with a `CursorStrategy<Map<String, Object>>`:

```java
@Bean
public EncodingCursorStrategy<ScrollPosition> cursorStrategy() {
    ScrollPositionCursorStrategy cursorStrategy =
        new ScrollPositionCursorStrategy(new JsonKeysetCursorStrategy(codecConfigurer));
    return CursorStrategy.withEncoder(cursorStrategy, CursorEncoder.base64());
}
```

### Controller Method with Pagination

```java
@Controller
public class BookController {

    @QueryMapping
    public Window<Book> books(ScrollSubrange subrange) {
        ScrollPosition position = subrange.position().orElse(ScrollPosition.offset());
        int count = subrange.count().orElse(20);
        // ...
    }
}
```

## Sort

Enable `Sort` as a controller method argument by declaring a `SortStrategy` bean. The Boot Starter auto-configures this when Spring Data is present.

## Transaction Management

### Controller-Level @Transactional

```java
@Controller
public class AccountController {

    @MutationMapping
    @Transactional
    public Account addAccount(@Argument AccountInput input) {
        // transaction spans this method only
    }
}
```

### Transactional Instrumentation

For spanning transactions across multiple data fetchers in a request, use a custom `ExecutionStrategy` or GraphQL Java `Instrumentation`. This requires `DataFetcher` invocations to execute serially on the same thread.

**Recommendation:** Use `@Transactional` on controller methods for mutations. This gives clear transaction boundaries without instrumenting the GraphQL engine.

## Selection Set vs Projections

GraphQL selection sets and Spring Data projections play complementary roles. By default, Querydsl/QueryByExample integrations turn the GraphQL selection set into property path hints for the data store. For transforming the data model, use Spring Data interface projections (closed/open) or DTO projections (e.g., Java records).
