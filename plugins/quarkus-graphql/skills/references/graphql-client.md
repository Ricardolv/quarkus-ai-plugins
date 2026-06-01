# GraphQL Client — Quarkus GraphQL

## Extension Dependency

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-graphql-client</artifactId>
</dependency>
```

## @GraphQLClientApi — Typesafe Client

Annotate a Java interface with `@GraphQLClientApi` to generate a CDI-injectable GraphQL client. Method names map to GraphQL operation names by default.

```java
import io.smallrye.graphql.client.typesafe.api.GraphQLClientApi;
import io.smallrye.mutiny.Uni;
import java.util.List;

@GraphQLClientApi(configKey = "bookstore")
public interface BookstoreClient {

    // Maps to: query { books { id title isbn author { name } } }
    List<Book> books();

    // Async variant — preferred for non-blocking callers
    Uni<List<Book>> booksAsync();

    // Maps to: query { bookById(id: $id) { ... } }
    Book bookById(Long id);

    Uni<Book> bookByIdAsync(Long id);
}
```

## Configuration

```properties
# application.properties
quarkus.smallrye-graphql-client.bookstore.url=https://api.bookstore.example.com/graphql

# Optional: set default headers (e.g., API key)
quarkus.smallrye-graphql-client.bookstore.header.X-Api-Key=my-secret-key

# Optional: timeout
quarkus.smallrye-graphql-client.bookstore.timeout=10S
```

The `configKey` in `@GraphQLClientApi(configKey = "bookstore")` must match the property prefix `quarkus.smallrye-graphql-client.bookstore.*`.

## Injection

```java
import jakarta.inject.Inject;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class BookImportService {

    @Inject
    BookstoreClient bookstoreClient;

    public Uni<List<Book>> importAll() {
        return bookstoreClient.booksAsync();
    }
}
```

## @Query(value="operationName") — Custom Operation Names

When the Java method name differs from the GraphQL operation name, use `@Query` or `@Mutation` to specify the exact name:

```java
import org.eclipse.microprofile.graphql.Query;
import org.eclipse.microprofile.graphql.Mutation;
import org.eclipse.microprofile.graphql.Name;

@GraphQLClientApi(configKey = "bookstore")
public interface BookstoreClient {

    @Query("bookById")                        // explicit operation name
    Book fetchBook(@Name("id") Long bookId);  // @Name maps Java param → GraphQL arg

    @Mutation("createBook")
    Uni<Book> addBook(CreateBookInput input);

    @Mutation("deleteBook")
    Uni<Boolean> removeBook(Long id);
}
```

## @NameMapping — Field Name Mismatch

Use `@NameMapping` when a GraphQL field name does not match the Java field name in your POJO:

```java
import io.smallrye.graphql.client.typesafe.api.NameMapping;

public class BookDetails {

    private Long id;
    private String title;

    @NameMapping("publishedYear")    // GraphQL field "publishedYear" → Java field "year"
    private int year;

    @NameMapping("authorInfo")       // GraphQL field "authorInfo" → Java field "author"
    private Author author;
}
```

## Return Type Mapping

SmallRye automatically deserializes GraphQL responses into Java POJOs or records:

| Client method return type | Behaviour                                         |
|---------------------------|---------------------------------------------------|
| `Book`                    | Synchronous; blocks calling thread                |
| `Uni<Book>`               | Async; completes on the Mutiny event scheduler    |
| `List<Book>`              | Synchronous list                                  |
| `Uni<List<Book>>`         | Async list                                        |
| `Multi<Book>`             | Subscription (see below)                          |

## Subscription via Client — Multi<T>

Declare a `Multi<T>` return type on the interface method to create a GraphQL subscription:

```java
import io.smallrye.mutiny.Multi;
import org.eclipse.microprofile.graphql.Subscription;

@GraphQLClientApi(configKey = "market-service")
public interface MarketClient {

    @Query
    PriceUpdate latestPrice(String symbol);

    @Subscription
    Multi<PriceUpdate> priceUpdates(String symbol);

    @Subscription
    Multi<OrderCreated> orderCreated();
}
```

Usage:

```java
@ApplicationScoped
public class MarketConsumer {

    @Inject MarketClient marketClient;

    public void startListening() {
        marketClient.priceUpdates("AAPL")
            .subscribe().with(
                update -> log.info("Price: {}", update.price()),
                err    -> log.error("Stream error", err),
                ()     -> log.info("Stream completed")
            );
    }
}
```

## Dynamic Client — DynamicGraphQLClient

Use `DynamicGraphQLClient` when the GraphQL operation is composed at runtime and a typed interface is not practical:

```java
import io.smallrye.graphql.client.dynamic.api.DynamicGraphQLClient;
import io.smallrye.graphql.client.dynamic.api.DynamicGraphQLClientBuilder;
import io.smallrye.graphql.client.Response;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;

@ApplicationScoped
public class DynamicBookClient {

    private DynamicGraphQLClient client;

    @PostConstruct
    void init() {
        client = DynamicGraphQLClientBuilder.newBuilder()
            .url("https://api.bookstore.example.com/graphql")
            .header("Authorization", "Bearer " + getToken())
            .build();
    }

    @PreDestroy
    void destroy() throws Exception {
        client.close();
    }

    public Uni<Response> fetchBook(Long id) {
        String query = """
            query BookById($id: BigInteger) {
              bookById(id: $id) {
                id
                title
                author {
                  name
                }
              }
            }
            """;
        return Uni.createFrom().completionStage(
            client.executeAsync(query, Map.of("id", id))
        );
    }
}
```

Parse the response:

```java
Response response = await(dynamicBookClient.fetchBook(42L));
if (response.hasData()) {
    JsonObject bookJson = response.getData().getJsonObject("bookById");
    // manually map to POJO
}
if (response.hasErrors()) {
    response.getErrors().forEach(e -> log.error("Error: {}", e.getMessage()));
}
```

## Complete Example — BookstoreClient

```java
package com.example.graphql.client;

import io.smallrye.graphql.client.typesafe.api.GraphQLClientApi;
import io.smallrye.graphql.client.typesafe.api.NameMapping;
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.Uni;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import org.eclipse.microprofile.graphql.*;
import java.util.List;

// --- Domain POJOs ---

public record Book(Long id, String title, String isbn, Author author) {}
public record Author(Long id, String name) {}

public record CreateBookInput(
    @NotBlank String title,
    @NotBlank String isbn,
    @NotNull  Long authorId
) {}

// --- Typesafe client interface ---

@GraphQLClientApi(configKey = "bookstore")
public interface BookstoreClient {

    // Queries — sync and async variants
    List<Book> books();
    Uni<List<Book>> booksAsync();

    @Query("bookById")
    Book fetchBook(@Name("id") Long bookId);

    @Query("bookById")
    Uni<Book> fetchBookAsync(@Name("id") Long bookId);

    @Query("booksByAuthor")
    Uni<List<Book>> fetchByAuthor(@Name("authorId") Long authorId);

    // Mutations
    @Mutation("createBook")
    Uni<Book> addBook(CreateBookInput input);

    @Mutation("updateBook")
    Uni<Book> modifyBook(Long id, CreateBookInput input);

    @Mutation("deleteBook")
    Uni<Boolean> removeBook(Long id);

    // Subscription
    @Subscription
    Multi<Book> bookCreated();
}
```

```properties
# application.properties
quarkus.smallrye-graphql-client.bookstore.url=https://api.bookstore.example.com/graphql
quarkus.smallrye-graphql-client.bookstore.header.Accept=application/json
```

```java
// Inject and use
@ApplicationScoped
public class BookSyncService {

    @Inject BookstoreClient client;

    public Uni<Book> createAndFetch(CreateBookInput input) {
        return client.addBook(input)
            .flatMap(created -> client.fetchBookAsync(created.id()));
    }

    public void listenForNewBooks() {
        client.bookCreated()
            .subscribe().with(
                book -> log.info("New book published: {}", book.title())
            );
    }
}
```

## Testing the Client

In tests, point the client at the local Quarkus test server:

```properties
# src/test/resources/application.properties
quarkus.smallrye-graphql-client.bookstore.url=http://localhost:${quarkus.http.test-port}/graphql
```

Use `@QuarkusTest` — the client is injected like any CDI bean:

```java
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;
import static org.assertj.core.api.Assertions.assertThat;

@QuarkusTest
class BookstoreClientTest {

    @Inject BookstoreClient client;

    @Test
    void fetchesBookById() {
        Book book = client.fetchBook(1L);
        assertThat(book).isNotNull();
        assertThat(book.title()).isNotBlank();
    }

    @Test
    void asyncFetchReturnsList() {
        List<Book> books = client.booksAsync().await().indefinitely();
        assertThat(books).isNotEmpty();
    }
}
```

For mocking the downstream service, use WireMock:

```java
import com.github.tomakehurst.wiremock.WireMockServer;
import io.quarkus.test.common.QuarkusTestResource;

@QuarkusTest
@QuarkusTestResource(WireMockExtensions.class)
class BookstoreClientMockedTest {

    @Inject BookstoreClient client;

    @Test
    void handlesDownstreamError() {
        // WireMock configured to return a GraphQL error response
        assertThatThrownBy(() -> client.fetchBook(999L))
            .isInstanceOf(GraphQLClientException.class);
    }
}
```

## Common Pitfalls

- **`configKey` mismatch** — the `configKey` in `@GraphQLClientApi` must exactly match the infix in `quarkus.smallrye-graphql-client.<configKey>.url`; a mismatch silently uses no URL and throws at runtime
- **Sync methods blocking the event loop** — calling a synchronous client method (returning `Book`, not `Uni<Book>`) from a reactive context blocks the event loop; always prefer `Uni<T>` return types and use `.await().indefinitely()` only in tests
- **Missing `@Name` on method parameters** — without `@Name`, the Java parameter name is used as the GraphQL argument name; if the names differ, the server receives the wrong argument name and returns null or an error
- **`@Subscription` method returning `Uni<T>` or `List<T>`** — subscription methods must return `Multi<T>`; other return types cause a client-side exception when the method is invoked
- **Not closing `DynamicGraphQLClient`** — the dynamic client holds open WebSocket and HTTP connections; always close it in a `@PreDestroy` method or use try-with-resources
- **Field name mismatches silently mapping to null** — if a GraphQL field name differs from the Java field name and `@NameMapping` is absent, the field deserializes as null without a warning; always check schema field names against POJO field names
