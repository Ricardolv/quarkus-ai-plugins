# Advanced Topics: Federation, Data Loaders, Metrics, Subscriptions

Reference: DGS Framework
Source: https://netflix.github.io/dgs/federation/

## Federation

Federation enables composing a single GraphQL schema from multiple DGS services.

### Defining a Federated Type

```graphql
type Query {
    shows(titleFilter: String): [Show]
}

type Show @key(fields: "id") {
    id: ID
    title: String
    releaseYear: Int
}
```

### Extending a Federated Type

```graphql
type Show @key(fields: "id") @extends {
    id: ID @external
    reviews: [Review]
}

type Review {
    starRating: Int
}
```

### Entity Fetcher

```java
@DgsEntityFetcher(name = "Show")
public Show movie(Map<String, Object> values) {
    return new Show((String) values.get("id"), null);
}
```

Methods annotated with `@DgsEntityFetcher` can return a concrete type, `CompletionStage<T>`, or Reactor `Mono<T>`. `Flux<T>` is not supported.

### Providing Data with Child Datafetcher

```java
@DgsData(parentType = "Show", field = "reviews")
public List<Review> reviews(DgsDataFetchingEnvironment dfe) {
    Show show = dfe.getSource();
    return reviews.get(show.getId());
}
```

### Testing Federated Queries

```java
@Test
void federatedQuery() {
    Map<String, Object> representation = new HashMap<>();
    representation.put("__typename", "Show");
    representation.put("id", "1");

    List<Map<String, Object>> representations = List.of(representation);
    Map<String, Object> variables = Map.of("representations", representations);

    List<Review> reviews = dgsQueryExecutor.executeAndExtractJsonPathAsObject(
        "query ($representations:[_Any!]!) { _entities(representations:$representations) {"
      + " ... on Show { reviews { starRating } } } }",
        "data['_entities'][0].reviews", variables, new TypeRef<>() {});
}

// Using builder API
@Test
void federatedWithBuilder() {
    EntitiesGraphQLQuery entitiesQuery = new EntitiesGraphQLQuery.Builder()
        .addRepresentationAsVariable(
            ShowRepresentation.newBuilder().id("1").build())
        .build();
    GraphQLQueryRequest request = new GraphQLQueryRequest(entitiesQuery,
        new EntitiesProjectionRoot().onShow().reviews().starRating());
    // ...
}
```

### Custom Federation Type Mapping

```java
@DgsComponent
public class FederationResolver extends DefaultDgsFederationResolver {

    private final Map<Class<?>, String> types = new HashMap<>();

    @PostConstruct
    public void init() {
        types.put(ShowId.class, "Show");
    }

    @Override
    public Map<Class<?>, String> typeMapping() {
        return types;
    }
}
```

## Data Loaders (N+1)

### Problem

Querying a list of movies with directors causes N+1 calls: 1 query for movies, N queries for each director.

### Implementing a BatchLoader

```java
@DgsDataLoader(name = "directors")
public class DirectorsDataLoader
        implements BatchLoader<String, Director> {

    @Autowired
    DirectorServiceClient directorServiceClient;

    @Override
    public CompletionStage<List<Director>> load(List<String> keys) {
        return CompletableFuture.supplyAsync(
            () -> directorServiceClient.loadDirectors(keys));
    }
}
```

### Using a Data Loader

```java
@DgsData(parentType = "Movie", field = "director")
public CompletableFuture<Director> director(DataFetchingEnvironment dfe) {
    DataLoader<String, Director> dataLoader = dfe.getDataLoader("directors");
    String id = dfe.getArgument("directorId");
    return dataLoader.load(id);
}
```

### Type-Safe Data Loader Access

```java
@DgsData(parentType = "Movie", field = "director")
public CompletableFuture<Director> director(DgsDataFetchingEnvironment dfe) {
    DataLoader<String, Director> dataLoader =
        dfe.getDataLoader(DirectorsDataLoader.class);
    return dataLoader.load(dfe.getArgument("directorId"));
}
```

### MappedBatchLoader (Optional Keys)

```java
@DgsDataLoader(name = "directors")
public class DirectorsDataLoader
        implements MappedBatchLoader<String, Director> {

    @Override
    public CompletionStage<Map<String, Director>> load(Set<String> keys) {
        return CompletableFuture.supplyAsync(
            () -> directorServiceClient.loadDirectors(keys));
    }
}
```

### Data Loader with Try (Partial Results)

```java
@DgsDataLoader(name = "directors")
public class DirectorsDataLoader
        implements BatchLoader<String, Try<Director>> {

    @Override
    public CompletionStage<List<Try<Director>>> load(List<String> keys) {
        return CompletableFuture.supplyAsync(() ->
            keys.stream()
                .map(key -> Try.tryCall(() ->
                    directorServiceClient.loadDirector(key)))
                .collect(Collectors.toList()));
    }
}
```

### Lambda Data Loader

```java
@DgsComponent
public class ExampleBatchLoaderFromField {

    @DgsDataLoader(name = "directors")
    public BatchLoader<String, Director> directorBatchLoader =
        keys -> CompletableFuture.supplyAsync(
            () -> directorServiceClient.loadDirectors(keys));
}
```

### Scheduled Dispatch with Dispatch Predicates

```java
@DgsDataLoader(name = "messagesWithScheduledDispatch")
public class MessageDataLoaderWithDispatchPredicate
        implements BatchLoader<String, String> {

    @DgsDispatchPredicate
    DispatchPredicate pred =
        DispatchPredicate.dispatchIfLongerThan(Duration.ofSeconds(2));

    @Override
    public CompletionStage<List<String>> load(List<String> keys) { ... }
}
```

### Ticker Mode (Chained Data Loaders)

```yaml
dgs:
  graphql:
    dataloader:
      ticker-mode-enabled: true
      schedule-duration: 10ms
```

Ticker mode eliminates the need for manual `dispatch()` calls when chaining data loaders.

### Thread Pool Optimization

```java
@Configuration
public class SlowDataLoaderConfiguration {

    @Bean(name = "SlowDataLoaderThreadPool")
    Executor slowDataLoaderExecutor() {
        return Executors.newCachedThreadPool();
    }
}

@DgsDataLoader(name = "slow")
public class SlowDataLoader implements MappedBatchLoader<String, Snail> {

    @Autowired
    @Qualifier("SlowDataLoaderThreadPool")
    Executor dedicatedExecutor;

    @Override
    public CompletionStage<Map<String, Snail>> load(Set<String> keys) {
        return CompletableFuture.supplyAsync(
            () -> loadSlowData(keys), dedicatedExecutor);
    }
}
```

### Caching

```java
@DgsDataLoader(name = "directors", caching = true)
class DirectorsBatchLoader implements BatchLoader<String, Director> { ... }
```

Caching is disabled by default in DGS v1, enabled by default in v2.

### Batch Size

```java
@DgsDataLoader(name = "directors", maxBatchSize = 50)
class DirectorsBatchLoader implements BatchLoader<String, Director> { ... }
```

### Data Loader Scope

Data loaders span only a single request by default.

## Micrometer Metrics

### DGS Metrics

```xml
<dependency>
    <groupId>com.netflix.graphql.dgs</groupId>
    <artifactId>graphql-dgs-spring-boot-micrometer</artifactId>
</dependency>
```

### Metrics Exported

| Metric | Type | Description |
|---|---|---|
| `gql.query` | Timer | GraphQL query execution time |
| `gql.resolver` | Timer | Data fetcher resolution time |
| `gql.error` | Counter | GraphQL error count |
| `gql.dataLoader` | Timer | Data loader execution time |

### Configuration

```yaml
management:
  metrics:
    dgs-graphql:
      enabled: true
      instrumentation:
        enabled: true
      data-loader-instrumentation:
        enabled: true
      tag-customizers:
        outcome:
          enabled: true
      query-signature:
        enabled: true
        caching:
          enabled: true
      autotime:
        percentiles: [0.95, 0.99, 0.50]
        percentiles-histogram: false
```

## Extended Scalars

Auto-registered when `graphql-dgs-extended-scalars` is on the classpath:

```graphql
scalar DateTime
scalar Date
scalar Time
scalar LocalTime
scalar PositiveInt
scalar NegativeInt
scalar NonPositiveInt
scalar NonNegativeInt
scalar PositiveFloat
scalar NegativeFloat
scalar NonPositiveFloat
scalar NonNegativeFloat
scalar Long
scalar Short
scalar Byte
scalar BigDecimal
scalar BigInteger
scalar Char
scalar Object
scalar Json
scalar Url
scalar Locale
scalar UUID
scalar CountryCode
scalar Currency
```

Individual scalars can be disabled:

```yaml
dgs:
  graphql:
    extensions:
      scalars:
        chars:
          enabled: false
        time-dates:
          enabled: false
```

## Extended Validation

Enabled by default when `graphql-dgs-extended-validation` is on classpath. Provides validation directives:

```graphql
type Query {
    hello(firstName: String @Size(min: 1, max: 10) @NotEmpty): String
}
```

## Subscriptions

```java
@DgsComponent
public class ShowSubscription {

    @DgsSubscription
    public Publisher<Show> shows() {
        return Sinks.many().replay().all();
    }
}
```

## File Uploads

DGS supports file uploads via multipart requests. Configure the schema:

```graphql
scalar Upload

type Mutation {
    uploadFile(file: Upload!): Boolean
}
```

## Security

Use Spring Security annotations:

```java
@DgsQuery
@PreAuthorize("hasRole('ADMIN')")
public List<Show> shows() { ... }
```

## Relay Pagination

Use the `Connection` and `Edge` types from `graphql-java`:

```java
@DgsQuery
public Connection<Show> shows(@InputArgument int first,
                              @InputArgument String after) {
    // Use relay connection building
}
```

## Operation Caching

```yaml
dgs:
  graphql:
    preparsed-document-provider:
      enabled: true
      maximum-cache-size: 2000
      cache-validity-duration: PT1H
```

## Custom Directives

```graphql
directive @uppercase on FIELD_DEFINITION
```

Implement using `graphql-java` `SchemaDirectiveWiring` mechanism.

## Virtual Threads

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

## Hot Reloading Schemas

Schemas in `src/main/resources/schema/` are hot-reloaded during development.

## Dynamic Schemas

Schema can be constructed programmatically and registered via `DgsSchemaProvider` with `dgs.graphql.schema-locations` or custom providers.
