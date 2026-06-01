# Error Handling — Quarkus GraphQL

## GraphQL Partial Results

Unlike REST, GraphQL can return both `data` and `errors` in the same response. A resolver that partially succeeds returns data for the fields it resolved and error entries for the fields that failed:

```json
{
  "data": {
    "books": [
      { "id": 1, "title": "Effective Java", "author": { "name": "Bloch" } },
      { "id": 2, "title": "Clean Code",     "author": null }
    ]
  },
  "errors": [
    {
      "message": "Author not found for book id 2",
      "locations": [{ "line": 3, "column": 5 }],
      "path": ["books", 1, "author"],
      "extensions": { "code": "AUTHOR_NOT_FOUND" }
    }
  ]
}
```

## GraphQLException — Throwing a Client-Visible Error

`GraphQLException` produces a GraphQL error object in the response. Throw it from any resolver method:

```java
import io.smallrye.graphql.api.ErrorCode;
import org.eclipse.microprofile.graphql.GraphQLException;

@GraphQLApi
public class BookApi {

    @Query("bookById")
    public Uni<Book> getBook(Long id) {
        return bookService.findById(id)
            .onItem().ifNull().failWith(() ->
                new GraphQLException("Book not found: " + id));
    }
}
```

The exception message becomes the `message` field in the error object.

## @ErrorCode — Custom Error Code Extensions

Annotate an exception class with `@ErrorCode` to add a `code` extension to every GraphQL error produced by that exception. Clients use codes for programmatic error handling.

```java
import io.smallrye.graphql.api.ErrorCode;

@ErrorCode("BOOK_NOT_FOUND")
public class BookNotFoundException extends GraphQLException {
    public BookNotFoundException(Long id) {
        super("Book not found: " + id);
    }
}

@ErrorCode("AUTHOR_NOT_FOUND")
public class AuthorNotFoundException extends GraphQLException {
    public AuthorNotFoundException(Long id) {
        super("Author not found: " + id);
    }
}
```

Error response with code:

```json
{
  "errors": [{
    "message": "Book not found: 42",
    "extensions": { "code": "BOOK_NOT_FOUND", "exception": "BookNotFoundException" }
  }]
}
```

Usage in a resolver:

```java
@Query("bookById")
public Uni<Book> getBook(Long id) {
    return bookService.findById(id)
        .onItem().ifNull().failWith(() -> new BookNotFoundException(id));
}
```

## Multiple Errors in One Response

Wrap multiple validation issues in a `GraphQLException` list to return them all in one response:

```java
import org.eclipse.microprofile.graphql.GraphQLException;
import java.util.List;

@Mutation
public Uni<Order> placeOrder(OrderInput input) {
    List<GraphQLException.ExceptionWhileDataFetching> errors = validate(input);
    if (!errors.isEmpty()) {
        throw new GraphQLException("Validation failed", errors);
    }
    return orderService.create(input);
}
```

## ExceptionHandler — Global Error Mapping

Implement `io.smallrye.graphql.api.ErrorExtensionProvider` or the `ExceptionHandler` SPI to map arbitrary Java exceptions to GraphQL errors globally:

```java
import io.smallrye.graphql.spi.EventingService;
import graphql.execution.DataFetcherExceptionHandlerParameters;
import graphql.execution.DataFetcherExceptionHandlerResult;
import graphql.GraphQLError;
import graphql.GraphqlErrorBuilder;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class DomainExceptionHandler implements io.smallrye.graphql.spi.ExceptionHandler {

    @Override
    public DataFetcherExceptionHandlerResult handle(
            DataFetcherExceptionHandlerParameters params) {

        Throwable ex = params.getException();

        if (ex instanceof DomainException de) {
            GraphQLError error = GraphqlErrorBuilder.newError()
                .message(de.getMessage())
                .location(params.getSourceLocation())
                .path(params.getPath())
                .extensions(Map.of("code", de.getErrorCode(), "domain", de.getDomain()))
                .build();
            return DataFetcherExceptionHandlerResult.newResult(error).build();
        }

        // Delegate to default handling for unknown exceptions
        return DataFetcherExceptionHandlerResult.newResult(
            GraphqlErrorBuilder.newError()
                .message("Internal server error")
                .location(params.getSourceLocation())
                .path(params.getPath())
                .build()
        ).build();
    }
}
```

## Error Extensions — Additional Metadata

Pass extra metadata via the `extensions` map in `GraphQLException`:

```java
import org.eclipse.microprofile.graphql.GraphQLException;
import java.util.Map;

public class RateLimitException extends GraphQLException {

    public RateLimitException(int limit, int resetSeconds) {
        super("Rate limit exceeded");
        // GraphQLException does not natively carry extensions — use @ErrorCode
        // or a custom ExceptionHandler for rich extension maps
    }
}
```

For rich extension maps, use `GraphqlErrorBuilder` inside an `ExceptionHandler`:

```java
GraphQLError error = GraphqlErrorBuilder.newError()
    .message("Rate limit exceeded")
    .extensions(Map.of(
        "code",         "RATE_LIMITED",
        "limit",        100,
        "resetSeconds", 30
    ))
    .build();
```

## Hiding Internal Errors in Production

By default, Quarkus SmallRye GraphQL wraps unexpected Java exceptions and returns the message to clients. Control this with:

```properties
# application.properties

# Show runtime exception messages to clients (default: false in prod profile)
quarkus.smallrye-graphql.show-runtime-exception-message=false

# Comma-separated list of exception class names whose messages ARE shown
# (whitelist safe exceptions even when show-runtime-exception-message=false)
quarkus.smallrye-graphql.exception-whitelist=\
  com.example.BookNotFoundException,\
  com.example.ValidationException

# Comma-separated list of exception class names whose messages are HIDDEN
# (blacklist exceptions even when show-runtime-exception-message=true)
quarkus.smallrye-graphql.exception-blacklist=\
  java.sql.SQLException,\
  javax.persistence.PersistenceException
```

Profile-specific settings:

```properties
%prod.quarkus.smallrye-graphql.show-runtime-exception-message=false
%dev.quarkus.smallrye-graphql.show-runtime-exception-message=true
%test.quarkus.smallrye-graphql.show-runtime-exception-message=true
```

## Bean Validation — Automatic Conversion to GraphQL Errors

Place Bean Validation annotations on `@Input` POJO fields or resolver method parameters. SmallRye automatically converts `ConstraintViolationException` to GraphQL errors — no mapper needed:

```java
import jakarta.validation.constraints.*;
import org.eclipse.microprofile.graphql.Input;
import org.eclipse.microprofile.graphql.NonNull;

@Input("CreateBookInput")
public class CreateBookInput {

    @NotBlank(message = "Title must not be blank")
    @Size(max = 255, message = "Title must be 255 characters or fewer")
    public String title;

    @NotBlank(message = "ISBN must not be blank")
    @Pattern(regexp = "^[0-9]{13}$", message = "ISBN must be 13 digits")
    public String isbn;

    @NotNull(message = "Author ID is required")
    @Positive(message = "Author ID must be a positive number")
    public Long authorId;
}

@GraphQLApi
public class BookApi {

    @Mutation
    public Uni<Book> createBook(@Valid CreateBookInput input) {
        return bookService.create(input);
    }
}
```

Validation failure response:

```json
{
  "data": { "createBook": null },
  "errors": [
    {
      "message": "createBook.input.isbn: ISBN must be 13 digits",
      "extensions": { "code": "VALIDATION_ERROR", "violation.field": "isbn" }
    },
    {
      "message": "createBook.input.title: Title must not be blank",
      "extensions": { "code": "VALIDATION_ERROR", "violation.field": "title" }
    }
  ]
}
```

## Complete Example — Partial Results with Errors

```java
package com.example.graphql;

import io.smallrye.graphql.api.ErrorCode;
import io.smallrye.mutiny.Uni;
import org.eclipse.microprofile.graphql.*;
import jakarta.inject.Inject;
import java.util.List;

// Custom exceptions with error codes

@ErrorCode("BOOK_NOT_FOUND")
public class BookNotFoundException extends GraphQLException {
    public BookNotFoundException(Long id) {
        super("Book not found: " + id);
    }
}

@ErrorCode("AUTHOR_UNAVAILABLE")
public class AuthorUnavailableException extends GraphQLException {
    public AuthorUnavailableException(Long authorId) {
        super("Author data temporarily unavailable for id: " + authorId);
    }
}

// API with partial results

@GraphQLApi
public class BookApi {

    @Inject BookService bookService;
    @Inject AuthorService authorService;

    @Query("books")
    public Uni<List<Book>> getAllBooks() {
        return bookService.listAll();
    }

    @Query("bookById")
    public Uni<Book> getBook(Long id) {
        return bookService.findById(id)
            .onItem().ifNull().failWith(() -> new BookNotFoundException(id));
    }

    // @Source batch resolver — returns null for books whose author cannot be loaded
    // The null + error in errors[] gives clients a partial result
    public Uni<List<Author>> author(@Source List<Book> books) {
        return authorService.findByIds(
            books.stream().map(b -> b.authorId).toList()
        ).onFailure().recoverWithNull();
        // null items map to null fields + error entries in the GraphQL response
    }

    @Mutation
    public Uni<Book> createBook(@Valid CreateBookInput input) {
        return bookService.create(input);
    }
}
```

## Common Pitfalls

- **Exposing stack traces in production** — ensure `quarkus.smallrye-graphql.show-runtime-exception-message=false` in the prod profile; stack traces may contain sensitive infrastructure details
- **Not using `@ErrorCode` for client-facing errors** — without an error code, clients must parse the `message` string to distinguish error types; always annotate domain exceptions with `@ErrorCode`
- **Throwing `RuntimeException` instead of `GraphQLException`** — a plain `RuntimeException` is treated as an unexpected server error; the message may be hidden in production and no structured error code is produced
- **Returning `null` from a `@NonNull` resolver** — GraphQL propagates null errors upward, potentially nullifying the entire parent object; use nullable return types for fields that may legitimately be absent
- **Not setting the exception whitelist** — after enabling `show-runtime-exception-message=false`, domain exceptions that clients need to see will also have their messages hidden; add them to the whitelist
- **Ignoring the `errors` array in client code** — since GraphQL returns 200 OK even for errors, clients that only check the HTTP status code will silently miss errors; always check `errors` in addition to `data`
