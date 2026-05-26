# Security and Transports Reference

Reference: Spring Boot 4 — Spring for GraphQL 2.0.3
Source: https://docs.spring.io/spring-graphql/reference/transports.html
Source: https://docs.spring.io/spring-graphql/reference/security.html

## Transport Types

### HTTP Transport (Default)

GraphQL over HTTP via `GraphQlHttpHandler`. Available for both Spring MVC and WebFlux. Uses POST with `"application/json"` content type.

```yaml
spring:
  graphql:
    graphql:
      path: /graphql       # default endpoint
```

Clients can request `"application/graphql-response+json"` for spec-compliant responses, or the legacy `"application/json"`.

Responses use 4xx for parse/validation errors with the spec media type, and 200 for execution errors. With `"application/json"`, all responses are 200.

### Server-Sent Events (SSE)

`GraphQlSseHandler` for subscription responses over SSE. Clients send POST with `"text/event-stream"` Accept header.

### WebSocket Transport

`GraphQlWebSocketHandler` based on the `graphql-ws` protocol. Enable via property:

```yaml
spring:
  graphql:
    websocket:
      path: /graphql
```

Supports subscriptions, queries, and mutations. Available for both Spring MVC and WebFlux.

### RSocket Transport

`GraphQlRSocketHandler` for GraphQL over RSocket. Queries/mutations use `request-response`, subscriptions use `request-stream`.

```yaml
spring:
  graphql:
    rsocket:
      mapping: graphql
```

```java
@Controller
public class GraphQlRSocketController {

    private final GraphQlRSocketHandler handler;

    @MessageMapping("graphql")
    public Mono<Map<String, Object>> handle(Map<String, Object> payload) {
        return handler.handle(payload);
    }

    @MessageMapping("graphql")
    public Flux<Map<String, Object>> handleSubscription(Map<String, Object> payload) {
        return handler.handleSubscription(payload);
    }
}
```

## Web Interceptors

### WebGraphQlInterceptor

Intercept HTTP and WebSocket requests before and after GraphQL Java execution:

```java
class ResponseHeaderInterceptor implements WebGraphQlInterceptor {

    @Override
    public Mono<WebGraphQlResponse> intercept(WebGraphQlRequest request, Chain chain) {
        return chain.next(request).doOnNext((response) -> {
            String value = response.getExecutionInput().getGraphQLContext().get("cookieName");
            response.getResponseHeaders().add(HttpHeaders.SET_COOKIE,
                ResponseCookie.from("cookieName", value).toString());
        });
    }
}
```

### HttpRequestHeaderInterceptor

Copy HTTP headers to the GraphQL context:

```java
@Bean
public HttpRequestHeaderInterceptor headerInterceptor() {
    return HttpRequestHeaderInterceptor.builder()
        .mapHeader("myHeader")
        .build();
}
```

Access in controllers via `@ContextValue`:

```java
@QueryMapping
Person person(@ContextValue String myHeader) { ... }
```

### WebSocketGraphQlInterceptor

Extends `WebGraphQlInterceptor` with connection lifecycle callbacks:

```java
class MyWsInterceptor extends WebSocketGraphQlInterceptor {

    @Override
    public Mono<Void> onConnectionInit(WebSocketSessionInfo sessionInfo,
            Map<String, Object> connectionInitPayload) {
        // handle connection_init message
    }

    @Override
    public Mono<Void> onConnectionClosed(WebSocketSessionInfo sessionInfo) {
        // handle connection close
    }
}
```

### RSocketQlInterceptor

Similar to `WebGraphQlInterceptor` for RSocket requests.

### TimeoutWebGraphQlInterceptor

Set a request timeout:

```java
@Bean
public TimeoutWebGraphQlInterceptor timeoutWebGraphQlInterceptor() {
    return new TimeoutWebGraphQlInterceptor(Duration.ofSeconds(5));
}
```

## Security

### HTTP URL Security

Secure the GraphQL endpoint path:

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests((auth) -> auth
            .requestMatchers("/graphql").authenticated()
            .anyRequest().permitAll()
        )
        .httpBasic(Customizer.withDefaults());
    return http.build();
}
```

### Method-Level Security

Use `@PreAuthorize` or `@Secured` on controller methods:

```java
@Controller
public class BookController {

    @QueryMapping
    @PreAuthorize("hasRole('ADMIN')")
    public List<Book> books() { ... }

    @MutationMapping
    @PreAuthorize("isAuthenticated()")
    public Book addBook(@Argument BookInput input) { ... }
}
```

Context propagation makes Security context available at the data fetching level.

### AuthenticationPrincipal

Access the authenticated user:

```java
@QueryMapping
public String whoAmI(@AuthenticationPrincipal User user) {
    return user.getUsername();
}
```

### WebSocket Authentication

Use `AuthenticationWebSocketInterceptor` (WebMVC or WebFlux variant) to extract authentication from `connection_init` payload.

## File Upload

Spring for GraphQL does not directly support the `graphql-multipart-request-spec`. Use the `multipart-spring-graphql` library or follow Apollo best practices for file upload via separate REST endpoints combined with GraphQL mutations referencing uploaded file IDs.
