# Testing — Quarkus GraphQL

## Extension Setup for Tests

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-junit5</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>io.rest-assured</groupId>
  <artifactId>rest-assured</artifactId>
  <scope>test</scope>
</dependency>
```

## @QuarkusTest with RestAssured — HTTP Endpoint

GraphQL operations are sent as HTTP POST requests to `/graphql` with `Content-Type: application/json` and a JSON body containing the `query` string.

```java
import io.quarkus.test.junit.QuarkusTest;
import org.junit.jupiter.api.Test;

import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.*;

@QuarkusTest
class BookApiTest {

    @Test
    void queryAllBooks() {
        String query = """
            {
              "query": "{ books { id title isbn } }"
            }
            """;

        given()
            .contentType("application/json")
            .body(query)
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .body("data.books",          notNullValue())
            .body("data.books[0].id",    notNullValue())
            .body("data.books[0].title", not(emptyString()))
            .body("errors",              nullValue());   // no errors expected
    }
}
```

## Sending Queries with Variables

Use the `variables` field in the JSON body to pass operation variables:

```java
@Test
void queryBookById() {
    String body = """
        {
          "query": "query GetBook($id: BigInteger) { bookById(id: $id) { id title author { name } } }",
          "variables": { "id": 1 }
        }
        """;

    given()
        .contentType("application/json")
        .body(body)
    .when()
        .post("/graphql")
    .then()
        .statusCode(200)
        .body("data.bookById.title",       not(emptyString()))
        .body("data.bookById.author.name", not(emptyString()))
        .body("errors",                    nullValue());
}
```

## Testing Mutations

```java
@Test
void createBook() {
    String body = """
        {
          "query": "mutation CreateBook($input: CreateBookInput) { createBook(input: $input) { id title isbn } }",
          "variables": {
            "input": {
              "title": "Domain-Driven Design",
              "isbn": "9780321125217",
              "authorId": 1
            }
          }
        }
        """;

    given()
        .contentType("application/json")
        .body(body)
    .when()
        .post("/graphql")
    .then()
        .statusCode(200)
        .body("data.createBook.id",    notNullValue())
        .body("data.createBook.title", equalTo("Domain-Driven Design"))
        .body("errors",                nullValue());
}

@Test
void deleteBook() {
    String body = """
        {
          "query": "mutation { deleteBook(id: 1) }"
        }
        """;

    given()
        .contentType("application/json")
        .body(body)
    .when()
        .post("/graphql")
    .then()
        .statusCode(200)
        .body("data.deleteBook", equalTo(true));
}
```

## Asserting on Error Responses

GraphQL always returns HTTP 200; errors appear in `errors[]`:

```java
@Test
void returnsErrorForMissingBook() {
    String body = """
        {
          "query": "query { bookById(id: 99999) { id title } }"
        }
        """;

    given()
        .contentType("application/json")
        .body(body)
    .when()
        .post("/graphql")
    .then()
        .statusCode(200)                                          // always 200
        .body("data.bookById",         nullValue())              // null for the failed field
        .body("errors",                not(empty()))
        .body("errors[0].message",     containsString("not found"))
        .body("errors[0].extensions.code", equalTo("BOOK_NOT_FOUND"));
}
```

## Testing Bean Validation Errors

```java
@Test
void validationErrorOnCreateBook() {
    String body = """
        {
          "query": "mutation { createBook(input: { title: \\"\\" isbn: \\"bad\\" authorId: -1 }) { id } }"
        }
        """;

    given()
        .contentType("application/json")
        .body(body)
    .when()
        .post("/graphql")
    .then()
        .statusCode(200)
        .body("data.createBook", nullValue())
        .body("errors",          not(empty()))
        .body("errors.extensions.code", hasItem("VALIDATION_ERROR"));
}
```

## @InjectMock — Mocking the Service Layer

```java
import io.quarkus.test.InjectMock;
import io.smallrye.mutiny.Uni;
import org.mockito.Mockito;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

@QuarkusTest
class BookApiMockedTest {

    @InjectMock
    BookService bookService;

    @BeforeEach
    void setup() {
        when(bookService.findById(1L))
            .thenReturn(Uni.createFrom().item(
                new Book(1L, "Effective Java", "9780134685991", null)
            ));

        when(bookService.findById(99L))
            .thenReturn(Uni.createFrom().nullItem());
    }

    @Test
    void findsBookById() {
        String body = """
            { "query": "{ bookById(id: 1) { id title } }" }
            """;

        given()
            .contentType("application/json")
            .body(body)
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .body("data.bookById.title", equalTo("Effective Java"));
    }

    @Test
    void returnsNullForUnknownBook() {
        String body = """
            { "query": "{ bookById(id: 99) { id title } }" }
            """;

        given()
            .contentType("application/json")
            .body(body)
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .body("data.bookById", nullValue());
    }
}
```

## @TestTransaction — Database-Backed Resolver Tests

```java
import io.quarkus.test.TestTransaction;

@QuarkusTest
class BookApiDatabaseTest {

    @Test
    @TestTransaction   // rolls back after each test — leaves DB clean
    void persistAndQuery() {
        // Insert via mutation
        String createBody = """
            {
              "query": "mutation { createBook(input: { title: \\"Test Book\\" isbn: \\"9781234567890\\" authorId: 1 }) { id title } }"
            }
            """;

        Integer newId = given()
            .contentType("application/json")
            .body(createBody)
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .extract().path("data.createBook.id");

        // Verify via query
        String queryBody = String.format(
            """{ "query": "{ bookById(id: %d) { id title } }" }""", newId);

        given()
            .contentType("application/json")
            .body(queryBody)
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .body("data.bookById.title", equalTo("Test Book"));
    }
}
```

## Using the Typesafe Client in Tests

Point the client at the local test server:

```properties
# src/test/resources/application.properties
quarkus.smallrye-graphql-client.bookstore.url=\
  http://localhost:${quarkus.http.test-port}/graphql
```

```java
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;

@QuarkusTest
class BookClientIntegrationTest {

    @Inject BookstoreClient client;

    @Test
    void clientFetchesBookList() {
        List<Book> books = client.booksAsync().await().indefinitely();
        assertThat(books).isNotEmpty();
    }

    @Test
    void clientCreatesBook() {
        Book created = client.addBook(
            new CreateBookInput("Clean Architecture", "9780134494166", 1L)
        ).await().indefinitely();

        assertThat(created.id()).isNotNull();
        assertThat(created.title()).isEqualTo("Clean Architecture");
    }
}
```

## Testing Subscriptions with WebSocket Client

```java
import io.quarkus.test.common.http.TestHTTPResource;
import jakarta.websocket.*;
import org.junit.jupiter.api.Test;
import java.net.URI;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

import static org.assertj.core.api.Assertions.assertThat;

@QuarkusTest
class PriceSubscriptionTest {

    @TestHTTPResource("/graphql")
    URI graphqlUri;

    @Test
    void receivesSubscriptionEvents() throws Exception {
        CountDownLatch latch = new CountDownLatch(3);
        List<String> messages = new CopyOnWriteArrayList<>();

        WebSocketContainer container = ContainerProvider.getWebSocketContainer();
        Session session = container.connectToServer(new Endpoint() {

            @Override
            public void onOpen(Session s, EndpointConfig config) {
                s.addMessageHandler(String.class, msg -> {
                    messages.add(msg);
                    latch.countDown();
                });

                // Send connection_init (graphql-transport-ws protocol)
                s.getAsyncRemote().sendText("""
                    {"type":"connection_init","payload":{}}
                    """);

                // Subscribe
                s.getAsyncRemote().sendText("""
                    {
                      "id": "1",
                      "type": "subscribe",
                      "payload": {
                        "query": "subscription { priceUpdates(symbol: \\"AAPL\\") { symbol price } }"
                      }
                    }
                    """);
            }

            @Override
            public void onError(Session s, Throwable thr) {
                thr.printStackTrace();
            }
        }, ClientEndpointConfig.Builder.create().build(), graphqlUri);

        // Trigger price updates from a REST endpoint or direct service call
        // (inject a service or use RestAssured to POST to an ingestion endpoint)

        boolean received = latch.await(10, TimeUnit.SECONDS);
        session.close();

        assertThat(received).isTrue();
        assertThat(messages).hasSizeGreaterThanOrEqualTo(3);
    }
}
```

## Complete Example — BookApi Test Class

```java
package com.example.graphql;

import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;
import io.smallrye.mutiny.Uni;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.List;

import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

@QuarkusTest
class BookApiTest {

    @InjectMock
    BookService bookService;

    private final Book sampleBook = new Book(1L, "Effective Java", "9780134685991", null);
    private final Author sampleAuthor = new Author(1L, "Joshua Bloch");

    @BeforeEach
    void setup() {
        when(bookService.listAll())
            .thenReturn(Uni.createFrom().item(List.of(sampleBook)));

        when(bookService.findById(1L))
            .thenReturn(Uni.createFrom().item(sampleBook));

        when(bookService.findById(999L))
            .thenReturn(Uni.createFrom().nullItem());

        when(bookService.create(any()))
            .thenReturn(Uni.createFrom().item(sampleBook));
    }

    // --- Query tests ---

    @Test
    void listAllBooks() {
        given()
            .contentType("application/json")
            .body("""{ "query": "{ books { id title isbn } }" }""")
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .body("data.books",          hasSize(1))
            .body("data.books[0].title", equalTo("Effective Java"))
            .body("errors",              nullValue());
    }

    @Test
    void getBookById() {
        given()
            .contentType("application/json")
            .body("""
                {
                  "query": "query($id: BigInteger) { bookById(id: $id) { id title } }",
                  "variables": { "id": 1 }
                }
                """)
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .body("data.bookById.id",    equalTo(1))
            .body("data.bookById.title", equalTo("Effective Java"))
            .body("errors",              nullValue());
    }

    // --- Mutation test ---

    @Test
    void createBookReturnsCreatedBook() {
        given()
            .contentType("application/json")
            .body("""
                {
                  "query": "mutation($input: CreateBookInput) { createBook(input: $input) { id title } }",
                  "variables": { "input": { "title": "Effective Java", "isbn": "9780134685991", "authorId": 1 } }
                }
                """)
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .body("data.createBook.title", equalTo("Effective Java"))
            .body("errors",                nullValue());
    }

    // --- Error case test ---

    @Test
    void returnsErrorForMissingBook() {
        given()
            .contentType("application/json")
            .body("""
                {
                  "query": "query($id: BigInteger) { bookById(id: $id) { id title } }",
                  "variables": { "id": 999 }
                }
                """)
        .when()
            .post("/graphql")
        .then()
            .statusCode(200)
            .body("data.bookById", nullValue())
            .body("errors",        not(empty()));
    }
}
```

## JSON Path Reference for GraphQL Responses

| Path                         | Description                                   |
|------------------------------|-----------------------------------------------|
| `data`                       | Top-level data object                         |
| `data.operationName`         | Result of the named operation                 |
| `data.operationName.field`   | Specific field on the result                  |
| `data.operationName[0].field`| First item in a list result                   |
| `errors`                     | Array of error objects (null if no errors)    |
| `errors[0].message`          | Human-readable error message                  |
| `errors[0].path`             | Field path where the error occurred           |
| `errors[0].extensions.code`  | Custom `@ErrorCode` value                     |

## Common Pitfalls

- **Missing `Content-Type: application/json`** — without the correct content type header the `/graphql` endpoint returns 415 Unsupported Media Type; always set `.contentType("application/json")` in RestAssured
- **Asserting on `data` when errors occurred** — GraphQL returns 200 OK with both `data` (possibly null) and `errors`; always check `errors` is null before asserting on `data` to get useful failures
- **Not quoting strings in inline query bodies** — embedding variables directly in query strings instead of using the `variables` field leads to escaping hell; prefer the `"query"` + `"variables"` JSON structure
- **`@InjectMock` not replacing the CDI bean** — `@InjectMock` replaces the CDI bean used by the `@GraphQLApi` class; if the API class stores a reference at construction time (not via `@Inject` field), the mock is bypassed
- **Subscription test not triggering events** — WebSocket subscription tests require the server to emit events; inject the broadcaster or use a REST endpoint in the test to push data before asserting on received messages
- **`@TestTransaction` rolling back inserts before the query runs** — when both a mutation and query are in the same `@TestTransaction` test method, they share the transaction context and the insert is visible within the same test; across test methods, each `@TestTransaction` is independent
- **GraphQL variable type mismatch** — Quarkus uses `BigInteger` for `Long` fields by default in the schema; passing an integer variable as `Int` in tests may be rejected; use the exact scalar type shown in `/graphql/schema.graphql`
