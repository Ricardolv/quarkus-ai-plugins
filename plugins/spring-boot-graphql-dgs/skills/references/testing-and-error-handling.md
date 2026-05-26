# Testing and Error Handling

Reference: DGS Framework
Source: https://netflix.github.io/dgs/query-execution-testing/

## Testing with DgsQueryExecutor

### Setup

```groovy
dependencies {
    testImplementation 'com.netflix.graphql.dgs:dgs-starter-test'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

### Basic Test

```java
@SpringBootTest(classes = {ShowsDataFetcher.class})
@EnableDgsTest
class ShowsDataFetcherTest {

    @Autowired
    DgsQueryExecutor dgsQueryExecutor;

    @Test
    void shows() {
        List<String> titles = dgsQueryExecutor.executeAndExtractJsonPath(
            "{ shows { title releaseYear }}",
            "data.shows[*].title");
        assertThat(titles).contains("Ozark");
    }
}
```

`@EnableDgsTest` is a test slice that starts only necessary DGS autoconfiguration, keeping tests fast. For web-layer tests, use `@EnableDgsMockMvcTest` instead.

### Extract Complex Types

```java
List<Show> shows = dgsQueryExecutor.executeAndExtractJsonPathAsObject(
    "{ shows { title releaseYear }}",
    "data.shows[*]",
    new TypeRef<>() {});
```

### Building Queries with GraphQLQueryRequest

```java
@Test
void showsWithQueryApi() {
    GraphQLQueryRequest queryRequest = new GraphQLQueryRequest(
        new ShowsGraphQLQuery.Builder().titleFilter("Oz").build(),
        new ShowsProjectionRoot().title()
    );
    List<String> titles = dgsQueryExecutor.executeAndExtractJsonPath(
        queryRequest.serialize(), "data.shows[*].title");
    assertThat(titles).containsExactly("Ozark");
}
```

## Mocking External Services

```java
@SpringBootTest(classes = {ShowsDataFetcher.class})
@EnableDgsTest
class ShowsDataFetcherTest {

    @Autowired
    DgsQueryExecutor dgsQueryExecutor;

    @MockBean
    ShowsService showsService;

    @BeforeEach
    void before() {
        Mockito.when(showsService.shows())
            .thenAnswer(invocation -> List.of(new Show("mock title", 2020)));
    }

    @Test
    void showsWithMock() {
        List<String> titles = dgsQueryExecutor.executeAndExtractJsonPath(
            "{ shows { title }}", "data.shows[*].title");
        assertThat(titles).containsExactly("mock title");
    }
}
```

## Testing Exceptions

```java
@Test
void showsWithException() {
    Mockito.when(showsService.shows())
        .thenThrow(new RuntimeException("nothing to see here"));

    ExecutionResult result = dgsQueryExecutor.execute("{ shows { title releaseYear }}");
    assertThat(result.getErrors()).isNotEmpty();
    assertThat(result.getErrors().get(0).getMessage())
        .isEqualTo("java.lang.RuntimeException: nothing to see here");
}
```

## Testing with MockMvc and HttpGraphQlTester

```java
@SpringBootTest(classes = {ShowsDataFetcher.class})
@EnableDgsMockMvcTest
@AutoConfigureHttpGraphQlTester
class SmokeTest {

    @Autowired
    private HttpGraphQlTester graphQlTester;

    @Test
    void testShows() {
        var query = """
            query { shows { title } }
            """;
        graphQlTester.document(query)
            .execute()
            .path("shows[*].title")
            .entityList(String.class)
            .containsExactly("The Last Dance", "Cheer", "GLOW");
    }
}
```

### Testing with MockMvc Directly

```java
@SpringBootTest
@AutoConfigureMockMvc
class SmokeTestWithRequest {

    @Autowired MockMvc mockMvc;
    @Autowired ObjectMapper objectMapper;

    record GraphqlRequest(String query) {}

    @Test
    void showsSmokeTest() throws Exception {
        var query = "{ shows { title } }";
        mockMvc.perform(post("/graphql")
                .content(objectMapper.writeValueAsBytes(new GraphqlRequest(query)))
                .contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("data.shows").isArray());
    }
}
```

## Error Handling

### Default Error Mapping

| Exception | GraphQL Error Type |
|---|---|
| `RuntimeException` | `INTERNAL` |
| `AccessDeniedException` | `PERMISSION_DENIED` |
| `DgsEntityNotFoundException` | `NOT_FOUND` |

### @ControllerAdvice with @GraphQlExceptionHandler

```java
@ControllerAdvice
public class ControllerExceptionHandler {

    @GraphQlExceptionHandler
    public GraphQLError handle(IllegalArgumentException ex) {
        return GraphQLError.newError()
            .errorType(ErrorType.BAD_REQUEST)
            .message("Handled an IllegalArgumentException!")
            .build();
    }
}
```

### DataFetcherExceptionHandler

```java
@Component
public class MyExceptionHandler implements DataFetcherExceptionHandler {

    @Override
    public CompletableFuture<DataFetcherExceptionHandlerResult> handleException(
            DataFetcherExceptionHandlerParameters handlerParameters) {

        if (handlerParameters.getException() instanceof RuntimeException) {
            Map<String, Object> debugInfo = new HashMap<>();
            debugInfo.put("somefield", "somevalue");

            GraphQLError error = TypedGraphQLError.newInternalErrorBuilder()
                .message("This custom thing went wrong!")
                .debugInfo(debugInfo)
                .path(handlerParameters.getPath())
                .build();

            DataFetcherExceptionHandlerResult result =
                DataFetcherExceptionHandlerResult.newResult()
                    .error(error)
                    .build();
            return CompletableFuture.completedFuture(result);
        }

        return new DefaultDataFetcherExceptionHandler()
            .handleException(handlerParameters);
    }
}
```

### Subscription Error Handling

```java
@Component
public class MySubscriptionExceptionResolver
        implements SubscriptionExceptionResolver {

    @Override
    public Mono<List<GraphQLError>> resolveException(Throwable exception) {
        if (exception instanceof MyCustomSubscriptionException) {
            return Mono.just(List.of(GraphQLError.newError()
                .message("My custom error: " + exception.getMessage())
                .errorType(ErrorType.INTERNAL)
                .build()));
        }
        return Mono.just(List.of(
            GraphqlErrorBuilder.newError()
                .message(exception.getMessage())
                .build()));
    }
}
```

## Error Specification

### GraphQLError

| Field | Type | Description |
|---|---|---|
| `message` | `String!` | Developer-facing error description |
| `locations` | `[Location]` | Code location (line/column) |
| `path` | `[String | Int]` | Response field path |
| `extensions` | `TypedError` | Additional error metadata |

### ErrorType Enum

| Type | HTTP Analog | Description |
|---|---|---|
| `BAD_REQUEST` | 400 | Request malformed |
| `FAILED_PRECONDITION` | 400/500 | System state violation |
| `INTERNAL` | 500 | Unexpected internal error |
| `NOT_FOUND` | 404 | Resource not found |
| `PERMISSION_DENIED` | 403 | Access denied |
| `UNAUTHENTICATED` | 401 | Missing authentication |
| `UNAVAILABLE` | 503 | Service unavailable |
| `UNKNOWN` | 520 | Unknown error |
