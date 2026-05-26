# Testing Reference

Reference: Spring Boot 4 — Spring for GraphQL 2.0.3
Source: https://docs.spring.io/spring-graphql/reference/testing.html

## Dependency

```xml
<dependency>
    <groupId>org.springframework.graphql</groupId>
    <artifactId>spring-graphql-test</artifactId>
    <scope>test</scope>
</dependency>
```

## GraphQlTester

`GraphQlTester` is a transport-independent contract for testing GraphQL requests. Build with transport-specific extensions.

## HttpGraphQlTester

### With WebFlux (no live server)

```java
WebTestClient client = WebTestClient
    .bindToApplicationContext(context)
    .configureClient()
    .baseUrl("/graphql")
    .build();

HttpGraphQlTester tester = HttpGraphQlTester.create(client);
```

### With Spring MVC (no live server)

```java
WebTestClient client = MockMvcWebTestClient
    .bindToApplicationContext(context)
    .configureClient()
    .baseUrl("/graphql")
    .build();

HttpGraphQlTester tester = HttpGraphQlTester.create(client);
```

### With live server

```java
WebTestClient client = WebTestClient
    .bindToServer()
    .baseUrl("http://localhost:8080/graphql")
    .build();

HttpGraphQlTester tester = HttpGraphQlTester.create(client);
```

## WebSocketGraphQlTester

```java
String url = "http://localhost:8080/graphql";
WebSocketClient client = new ReactorNettyWebSocketClient();
WebSocketGraphQlTester tester = WebSocketGraphQlTester.builder(url, client).build();
```

Connection oriented and multiplexed. Call `stop()` to close the connection.

## RSocketGraphQlTester

```java
URI url = URI.create("wss://localhost:8080/rsocket");
WebsocketClientTransport transport = WebsocketClientTransport.create(url);
RSocketGraphQlTester tester = RSocketGraphQlTester.builder()
    .clientTransport(transport)
    .build();
```

## ExecutionGraphQlServiceTester

Test directly against the service without a transport:

```java
ExecutionGraphQlService service = ...
ExecutionGraphQlServiceTester tester = ExecutionGraphQlServiceTester.create(service);
```

Customize `ExecutionInput` via the builder:

```java
ExecutionGraphQlServiceTester tester = ExecutionGraphQlServiceTester.builder(service)
    .configureExecutionInput((input, builder) ->
        builder.executionId(ExecutionId.generate()).build())
    .build();
```

## WebGraphQlTester

Test through the interceptor chain:

```java
WebGraphQlHandler handler = ...
WebGraphQlTester tester = WebGraphQlTester.create(handler);
```

Set HTTP request details via the builder:

```java
WebGraphQlTester tester = WebGraphQlTester.builder(handler)
    .headers((headers) -> headers.setBasicAuth("joe", "..."))
    .build();
```

## Performing Requests

### Basic Query Test

```java
String document = """
    {
        project(slug:"spring-framework") {
            releases { version }
        }
    }
    """;

tester.document(document)
    .execute()
    .path("project.releases[*].version")
    .entityList(String.class)
    .hasSizeGreaterThan(1);
```

### Document Name and Variables

Place documents in `src/main/resources/graphql-test/`:

```java
tester.documentName("projectReleases")
    .variable("slug", "spring-framework")
    .execute()
    .path("project.releases[*].version")
    .entityList(String.class)
    .hasSizeGreaterThan(1);
```

### Fragments

Load reusable fragments from separate files:

```java
tester.documentName("projectReleases")
    .fragmentName("releases")
    .execute()
    .path("project.releases[*].version")
    .entityList(String.class)
    .hasSizeGreaterThan(1);
```

### Nested Paths

```java
tester.document(document)
    .execute()
    .path("project", (proj) -> proj
        .path("name").entity(String.class).isEqualTo("spring-framework")
        .path("releases[*].version").entityList(String.class).hasSizeGreaterThan(1));
```

### Mutations

Use `executeAndVerify` to check for no errors:

```java
tester.document(mutation).executeAndVerify();
```

## Subscription Testing

```java
Flux<String> greetingFlux = tester.document("subscription { greetings }")
    .executeSubscription()
    .toFlux("greetings", String.class);

StepVerifier.create(greetingFlux)
    .expectNext("Hi")
    .expectNext("Bonjour")
    .expectNext("Hola")
    .verifyComplete();
```

Subscriptions work with `WebSocketGraphQlTester`, `ExecutionGraphQlServiceTester`, and `WebGraphQlTester`.

## Error Handling

### Error Filter

Suppress expected errors to inspect data:

```java
tester.document(query)
    .execute()
    .errors()
    .filter((error) -> error.getMessage().equals("ignored error"))
    .verify()
    .path("project.name").entity(String.class).isEqualTo("spring");
```

### Error Expect

Assert that an error is present:

```java
tester.document(query)
    .execute()
    .errors()
    .expect((error) -> error.getMessage().equals("expected error"))
    .verify();
```

### Error Satisfy

Inspect all errors via Consumer:

```java
tester.document(query)
    .execute()
    .errors()
    .satisfy((errors) ->
        assertThat(errors).anyMatch(e -> e.getMessage().contains("ignored")));
```

## Builder-Level Configuration

```java
GraphQlTester tester = GraphQlTester.builder(transport)
    .documentSource(new ResourceDocumentSource(new ClassPathResource("graphql-test/")))
    .errorFilter((error) -> error.getMessage().equals("ignored error"))
    .responseTimeout(Duration.ofSeconds(5))
    .build();
```
