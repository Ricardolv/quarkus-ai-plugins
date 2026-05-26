# Client Reference

Reference: Spring Boot 4 — Spring for GraphQL 2.0.3
Source: https://docs.spring.io/spring-graphql/reference/client.html

## GraphQlClient

`GraphQlClient` defines a common workflow for GraphQL requests independent of transport. Transport-specific implementations:

| Client | Transport | I/O Model |
|---|---|---|
| `HttpSyncGraphQlClient` | HTTP (RestClient) | Blocking |
| `HttpGraphQlClient` | HTTP (WebClient) | Non-blocking |
| `WebSocketGraphQlClient` | WebSocket | Non-blocking, connection-oriented |
| `RSocketGraphQlClient` | RSocket | Non-blocking, connection-oriented |

## HttpSyncGraphQlClient (Blocking)

```java
RestClient restClient = RestClient.create("https://example.com/graphql");
HttpSyncGraphQlClient client = HttpSyncGraphQlClient.create(restClient);
```

## HttpGraphQlClient (Reactive)

```java
WebClient webClient = WebClient.create("https://example.com/graphql");
HttpGraphQlClient client = HttpGraphQlClient.create(webClient);
```

## WebSocketGraphQlClient

```java
String url = "wss://example.com/graphql";
WebSocketClient wsClient = new ReactorNettyWebSocketClient();
WebSocketGraphQlClient client = WebSocketGraphQlClient.builder(url, wsClient).build();
```

- Connection-oriented and multiplexed (single shared connection per server)
- Supports `keepAlive(Duration)` for ping messages
- Use `start()` / `stop()` for explicit lifecycle management

## RSocketGraphQlClient

```java
URI uri = URI.create("wss://localhost:8080/rsocket");
WebsocketClientTransport transport = WebsocketClientTransport.create(uri);
RSocketGraphQlClient client = RSocketGraphQlClient.builder()
    .clientTransport(transport)
    .build();
```

- Connection-oriented and multiplexed
- Single shared session per server

## Performing Requests

### Retrieve (Simplified)

```java
// Sync
Project project = client.document("{ project(slug: \"s\") { name } }")
    .retrieveSync("project")
    .toEntity(Project.class);

// Reactive
Mono<Project> project = client.document("{ project(slug: \"s\") { name } }")
    .retrieve("project")
    .toEntity(Project.class);
```

### Execute (Full Control)

```java
// Sync
ClientGraphQlResponse response = client.document(document).executeSync();
if (response.isValid()) {
    Project project = response.field("project").toEntity(Project.class);
}

// Reactive
Mono<Project> project = client.document(document)
    .execute()
    .map(response -> response.field("project").toEntity(Project.class));
```

### Subscriptions

```java
Flux<String> greetingFlux = client.document("subscription { greetings }")
    .retrieveSubscription("greeting")
    .toEntity(String.class);
```

Use `executeSubscription()` for full control over subscription responses.

## Document Source

Place `.graphql` or `.gql` files under `graphql-documents/` on the classpath:

```java
Project project = client.documentName("projectReleases")
    .variable("slug", "spring-framework")
    .retrieveSync("project")
    .toEntity(Project.class);
```

Customize `DocumentSource` via the client builder.

## Interceptors

### Sync Interceptor

```java
public class MyInterceptor implements SyncGraphQlClientInterceptor {
    @Override
    public ClientGraphQlResponse intercept(ClientGraphQlRequest request, Chain chain) {
        // modify request
        return chain.next(request);
    }
}
```

### Reactive Interceptor

```java
public class MyInterceptor implements GraphQlClientInterceptor {
    @Override
    public Mono<ClientGraphQlResponse> intercept(ClientGraphQlRequest request, Chain chain) {
        return chain.next(request);
    }

    @Override
    public Flux<ClientGraphQlResponse> interceptSubscription(ClientGraphQlRequest request, SubscriptionChain chain) {
        return chain.next(request);
    }
}
```

Register via the builder:

```java
HttpGraphQlClient client = HttpGraphQlClient.builder(webClient)
    .interceptor(new MyInterceptor())
    .build();
```

## DGS Codegen Integration

Use `DgsGraphQlClient` to wrap any `GraphQlClient` and use generated client API classes:

```java
DgsGraphQlClient dgsClient = DgsGraphQlClient.create(client);

List<Book> books = dgsClient
    .request(BookByIdGraphQLQuery.newRequest().id("42").build())
    .projection(new BooksProjectionRoot<>().id().name())
    .retrieveSync("books")
    .toEntityList(Book.class);
```

Supports multi-query batching with aliases.

## ArgumentValue Support

For partial updates distinguishing "omitted" vs "null":

```java
public record ProjectInput(String id, ArgumentValue<String> name) { }
```

Requires `GraphQlJacksonModule` in the ObjectMapper:

```java
@Bean
public GraphQlJacksonModule graphQLModule() {
    return new GraphQlJacksonModule();
}
```
