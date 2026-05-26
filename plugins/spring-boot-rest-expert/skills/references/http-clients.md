# HTTP Clients Reference

Reference: Spring Boot 4.0.6 — Spring Framework 7.0
Source: https://docs.spring.io/spring-framework/reference/integration/rest-clients.html

## Client Comparison

| Client | Type | Status | I/O Model |
|---|---|---|---|
| RestClient | Synchronous, fluent API | **Recommended** (Boot 4) | Blocking |
| WebClient | Reactive, fluent API | Active | Non-blocking |
| HTTP Service Client | Declarative interface | **Recommended** (Boot 4) | Blocking/Reactive |
| RestTemplate | Template API | Deprecated | Blocking |

## RestClient (Recommended for Synchronous)

### Create

```java
// Simple
RestClient client = RestClient.create("https://api.example.com");

// Builder
RestClient client = RestClient.builder()
    .baseUrl("https://api.example.com")
    .defaultHeader("Authorization", "Bearer " + token)
    .defaultCookie("session", sessionId)
    .defaultVersion("1.0")
    .apiVersionInserter(ApiVersionInserter.fromHeader("API-Version").build())
    .requestInterceptor(new LoggingInterceptor())
    .requestFactory(new HttpComponentsClientHttpRequestFactory())
    .build();
```

### GET Request

```java
// Simple body
Book book = client.get()
    .uri("/books/{id}", 42)
    .retrieve()
    .body(Book.class);

// With ResponseEnity
ResponseEntity<List<Book>> response = client.get()
    .uri("/books?category={cat}", "fiction")
    .retrieve()
    .toEntityList(Book.class);

// Error handling
Book result = client.get()
    .uri("/books/{id}", id)
    .retrieve()
    .onStatus(HttpStatusCode::is4xxClientError, (request, response) -> {
        throw new CustomClientException(response.getStatusCode(), response.getHeaders());
    })
    .body(Book.class);
```

### POST Request

```java
Book created = client.post()
    .uri("/books")
    .contentType(MediaType.APPLICATION_JSON)
    .body(new BookDTO("Title", "Author"))
    .retrieve()
    .body(Book.class);

ResponseEntity<Void> response = client.post()
    .uri("/books")
    .body(new BookDTO("Title", "Author"))
    .retrieve()
    .toBodilessEntity();
```

### PUT / PATCH / DELETE

```java
client.put()
    .uri("/books/{id}", 42)
    .contentType(MediaType.APPLICATION_JSON)
    .body(new BookDTO("Updated Title", "Author"))
    .retrieve()
    .toBodilessEntity();

client.delete()
    .uri("/books/{id}", 42)
    .retrieve()
    .toBodilessEntity();
```

### Exchange (Full Control)

```java
ResponseEntity<Book> result = client.get()
    .uri("/books/{id}", 42)
    .exchange((request, response) -> {
        if (response.getStatusCode() == HttpStatus.NOT_FOUND) {
            return ResponseEntity.notFound().build();
        }
        Book body = objectMapper.readValue(response.getBody(), Book.class);
        return ResponseEntity.ok(body);
    });
```

### Spring Boot Starter

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-restclient</artifactId>
</dependency>
```

### RestClient Builder in Spring Boot

```java
@Bean
public RestClient restClient(RestClient.Builder builder) {
    return builder
        .baseUrl("https://api.example.com")
        .defaultHeader("Accept", "application/json")
        .build();
}
```

## WebClient (Reactive)

```java
WebClient client = WebClient.builder()
    .baseUrl("https://api.example.com")
    .defaultHeader("Accept", "application/json")
    .build();

Mono<Book> book = client.get()
    .uri("/books/{id}", 42)
    .retrieve()
    .bodyToMono(Book.class);

Flux<Book> books = client.get()
    .uri("/books")
    .retrieve()
    .bodyToFlux(Book.class);
```

### Synchronous Use with WebClient

```java
Book book = client.get()
    .uri("/books/{id}", 42)
    .retrieve()
    .body(Book.class);  // Spring Boot 4 synchronous shortcut
```

## HTTP Service Client (Declarative, Recommended)

Define an interface with `@HttpExchange`:

```java
@HttpExchange("/api/books")
public interface BookClient {

    @GetExchange
    List<Book> getAll();

    @GetExchange("/{id}")
    Book getById(@PathVariable Long id);

    @PostExchange
    Book create(@RequestBody BookDTO dto);

    @PutExchange("/{id}")
    Book update(@PathVariable Long id, @RequestBody BookDTO dto);

    @DeleteExchange("/{id}")
    void delete(@PathVariable Long id);
}
```

### Registration

```java
@Configuration
public class HttpClientConfig {

    @Bean
    public BookClient bookClient(RestClient.Builder builder) {
        RestClient restClient = builder.baseUrl("https://api.example.com").build();
        return HttpServiceProxyFactory
            .builderFor(RestClientAdapter.create(restClient))
            .build()
            .createClient(BookClient.class);
    }
}
```

### Auto-Discovery with @ImportHttpServices (Spring Boot 4)

```java
@Configuration
@ImportHttpServices(
    group = "books",
    basePackages = "com.example.clients"
)
public class HttpClientConfig {

    @Bean
    RestClient.Builder restClient() {
        return RestClient.builder();
    }
}
```

```yaml
spring:
  http:
    services:
      books:
        base-url: https://api.example.com
        connect-timeout: 5s
        read-timeout: 10s
```

### Reactive HTTP Service Client

```java
@HttpExchange("/api/books")
public interface ReactiveBookClient {

    @GetExchange
    Flux<Book> getAll();

    @GetExchange("/{id}")
    Mono<Book> getById(@PathVariable String id);
}

// Build with WebClientAdapter
ReactiveBookClient client = HttpServiceProxyFactory
    .builderFor(WebClientAdapter.create(webClient))
    .build()
    .createClient(ReactiveBookClient.class);
```

## Error Handling with RestClient

```java
try {
    Book book = client.get()
        .uri("/books/{id}", 42)
        .retrieve()
        .body(Book.class);
} catch (RestClientResponseException ex) {
    HttpStatusCode status = ex.getStatusCode();
    String body = ex.getResponseBodyAsString();
    ProblemDetail problem = ex.getResponseBodyAs(ProblemDetail.class);
}
```

## Configuration Properties

```yaml
spring:
  http:
    client:
      connect-timeout: 5s
      read-timeout: 10s
  http:
    services:
      <group>:
        base-url:
        connect-timeout:
        read-timeout:
```

## Migration from RestTemplate

| RestTemplate | RestClient Equivalent |
|---|---|
| `restTemplate.getForObject(url, Class)` | `restClient.get().uri(url).retrieve().body(Class)` |
| `restTemplate.postForObject(url, body, Class)` | `restClient.post().uri(url).body(body).retrieve().body(Class)` |
| `restTemplate.exchange(url, method, entity, Class)` | `restClient.method(method).uri(url).headers(h).body(b).retrieve().toEntity(Class)` |
| `restTemplate.getForEntity(url, Class)` | `restClient.get().uri(url).retrieve().toEntity(Class)` |
| `restTemplate.exchange(request, Class)` | `restClient.method(method).uri(url).body(body).retrieve().toEntity(Class)` |
