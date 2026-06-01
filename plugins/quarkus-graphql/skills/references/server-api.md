# Server API — Quarkus GraphQL

## Extension Dependency

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-graphql</artifactId>
</dependency>
```

## @GraphQLApi — Declaring a GraphQL API Bean

`@GraphQLApi` marks a CDI bean as a GraphQL resolver container. It replaces `@Path` from JAX-RS. No explicit CDI scope is needed — SmallRye registers it as `@ApplicationScoped` automatically.

```java
import org.eclipse.microprofile.graphql.GraphQLApi;
import org.eclipse.microprofile.graphql.Query;
import org.eclipse.microprofile.graphql.Mutation;
import jakarta.inject.Inject;

@GraphQLApi
public class BookApi {

    @Inject
    BookService bookService;
}
```

## @Query and @Mutation

Use `@Query` for read operations and `@Mutation` for writes. The optional `value` attribute sets the operation name in the schema; without it the method name is used.

```java
import org.eclipse.microprofile.graphql.Query;
import org.eclipse.microprofile.graphql.Mutation;
import io.smallrye.mutiny.Uni;
import java.util.List;

@GraphQLApi
public class BookApi {

    @Inject BookService bookService;

    // schema: query { books: [Book] }
    @Query("books")
    public Uni<List<Book>> getAllBooks() {
        return bookService.listAll();
    }

    // schema: query { bookById(id: BigInteger): Book }
    @Query
    public Uni<Book> bookById(Long id) {
        return bookService.findById(id);
    }

    // schema: mutation { createBook(book: BookInput): Book }
    @Mutation
    public Uni<Book> createBook(Book book) {
        return bookService.persist(book);
    }

    // schema: mutation { deleteBook(id: BigInteger): Boolean }
    @Mutation
    public Uni<Boolean> deleteBook(Long id) {
        return bookService.delete(id);
    }
}
```

## Return Types

SmallRye GraphQL supports plain POJOs, Java records, `Uni<T>`, and `List<T>`:

| Java return type      | Schema type         | Notes                                      |
|-----------------------|---------------------|--------------------------------------------|
| `Book`                | `Book`              | Synchronous, resolved on event loop        |
| `Uni<Book>`           | `Book`              | Reactive, preferred for I/O               |
| `List<Book>`          | `[Book]`            | Synchronous list                           |
| `Uni<List<Book>>`     | `[Book]`            | Reactive list, preferred for I/O          |
| `Optional<Book>`      | `Book` (nullable)   | Absent → null in response                 |

Records are fully supported and their components map to GraphQL fields:

```java
public record Book(Long id, String title, String isbn, Author author) {}
public record Author(Long id, String name) {}
```

## @DefaultValue — Optional Arguments

```java
import org.eclipse.microprofile.graphql.DefaultValue;

@Query("books")
public Uni<List<Book>> getBooks(
        @DefaultValue("0")  int page,
        @DefaultValue("20") int size) {
    return bookService.listPaged(page, size);
}
```

## @Name — Renaming Fields and Arguments in the Schema

`@Name` decouples the Java identifier from the GraphQL schema name:

```java
import org.eclipse.microprofile.graphql.Name;

@Query("bookById")
public Uni<Book> getBook(@Name("id") Long bookId) {  // argument named "id" in schema
    return bookService.findById(bookId);
}

public class Book {
    private Long id;

    @Name("title")                       // Java field "bookTitle" → schema field "title"
    private String bookTitle;
}
```

## @Description — Schema Documentation

```java
import org.eclipse.microprofile.graphql.Description;

@GraphQLApi
@Description("Operations for managing the book catalog")
public class BookApi {

    @Query("bookById")
    @Description("Fetch a single book by its unique identifier")
    public Uni<Book> getBook(Long id) {
        return bookService.findById(id);
    }
}

@Description("A book in the catalog")
public class Book {

    @Description("Unique identifier")
    private Long id;

    @Description("Full title of the book")
    private String title;
}
```

## @Input — Dedicated Input Types

A class annotated with `@Input` is registered only as a GraphQL input type, preventing it from being inferred as an output type. Use this when input and output shapes differ.

```java
import org.eclipse.microprofile.graphql.Input;

@Input("CreateBookInput")
public class CreateBookRequest {
    @NotBlank public String title;
    @NotBlank public String isbn;
    public Long authorId;
}

@GraphQLApi
public class BookApi {

    @Mutation
    public Uni<Book> createBook(CreateBookRequest input) {
        return bookService.create(input);
    }
}
```

## Custom Scalars — @Scalar and ScalarCoercing

Register a custom scalar by implementing `ScalarCoercing` and annotating the type with `@Scalar`.

### Date scalar (java.time.LocalDate)

```java
import io.smallrye.graphql.api.Scalar;
import io.smallrye.graphql.spi.ScalarCoercing;
import graphql.language.StringValue;
import graphql.schema.CoercingParseLiteralException;
import graphql.schema.CoercingParseValueException;
import graphql.schema.CoercingSerializeException;
import java.time.LocalDate;
import java.time.format.DateTimeParseException;

@Scalar("Date")
public class DateScalar implements ScalarCoercing<LocalDate, String> {

    @Override
    public String serialize(LocalDate dataFetcherResult) throws CoercingSerializeException {
        return dataFetcherResult.toString();   // ISO-8601: "2024-03-15"
    }

    @Override
    public LocalDate parseValue(Object input) throws CoercingParseValueException {
        try {
            return LocalDate.parse(input.toString());
        } catch (DateTimeParseException e) {
            throw new CoercingParseValueException("Invalid Date: " + input);
        }
    }

    @Override
    public LocalDate parseLiteral(Object input) throws CoercingParseLiteralException {
        if (input instanceof StringValue sv) {
            return parseValue(sv.getValue());
        }
        throw new CoercingParseLiteralException("Expected StringValue for Date scalar");
    }
}
```

### UUID scalar

```java
import io.smallrye.graphql.api.Scalar;
import io.smallrye.graphql.spi.ScalarCoercing;
import java.util.UUID;

@Scalar("UUID")
public class UUIDScalar implements ScalarCoercing<UUID, String> {

    @Override
    public String serialize(UUID value) {
        return value.toString();
    }

    @Override
    public UUID parseValue(Object input) {
        try {
            return UUID.fromString(input.toString());
        } catch (IllegalArgumentException e) {
            throw new io.smallrye.graphql.api.scalar.CoercingException("Invalid UUID: " + input);
        }
    }

    @Override
    public UUID parseLiteral(Object input) {
        if (input instanceof graphql.language.StringValue sv) {
            return parseValue(sv.getValue());
        }
        throw new io.smallrye.graphql.api.scalar.CoercingException("Expected StringValue for UUID");
    }
}
```

## @Source — N+1 Batch Resolution

`@Source` moves a child-field resolver out of the parent POJO and into the `@GraphQLApi` class. SmallRye **batches all parent objects from a single request** into one resolver call, eliminating the N+1 problem.

The first parameter must be the parent type; SmallRye passes the full list when the field is requested on multiple parents.

```java
@GraphQLApi
public class BookApi {

    @Inject BookService bookService;
    @Inject AuthorService authorService;
    @Inject ReviewService reviewService;

    @Query("books")
    public Uni<List<Book>> getAllBooks() {
        return bookService.listAll();   // returns Books WITHOUT author loaded
    }

    // Called ONCE with ALL books from the query — not once per book
    public Uni<List<Author>> author(@Source List<Book> books) {
        List<Long> authorIds = books.stream()
            .map(Book::getAuthorId)
            .distinct()
            .toList();
        return authorService.findByIds(authorIds)
            .map(authors -> {
                Map<Long, Author> byId = authors.stream()
                    .collect(Collectors.toMap(Author::getId, a -> a));
                return books.stream()
                    .map(b -> byId.get(b.getAuthorId()))
                    .toList();
            });
    }

    // Batch resolver for reviews count
    public Uni<List<Integer>> reviewCount(@Source List<Book> books) {
        List<Long> ids = books.stream().map(Book::getId).toList();
        return reviewService.countByBookIds(ids);
    }
}
```

The field names `author` and `reviewCount` become fields on the `Book` type in the schema automatically.

## @Blocking — Blocking I/O in Resolvers

By default, resolvers run on the Vert.x event loop. Annotate methods that perform blocking operations (e.g., synchronous JDBC) with `@Blocking` to move execution to a worker thread:

```java
import io.smallrye.common.annotation.Blocking;

@GraphQLApi
public class BookApi {

    @Query("books")
    @Blocking   // runs on worker thread — safe for blocking JDBC calls
    public List<Book> getAllBooks() {
        return bookService.listAllBlocking();   // uses blocking Panache or JDBC
    }
}
```

Do **not** combine `@Blocking` with `Uni`/`Multi` return types — reactive methods are already dispatched correctly by the Mutiny scheduler.

## @NonNull — Nullability Control

By default, SmallRye infers nullability from Java types. Use `@NonNull` to mark a field or argument as non-nullable in the schema:

```java
import org.eclipse.microprofile.graphql.NonNull;

public class Book {
    private Long id;

    @NonNull
    private String title;       // schema: title: String!

    private String subtitle;    // schema: subtitle: String (nullable)
}

@Query
public Uni<@NonNull Book> bookById(Long id) {   // return type: Book! (never null)
    return bookService.findById(id);
}
```

## Schema and UI Endpoints

| URL                          | Description                                      |
|------------------------------|--------------------------------------------------|
| `/graphql`                   | GraphQL HTTP endpoint (POST)                     |
| `/graphql/schema.graphql`    | SDL schema (GET) — available in all profiles     |
| `/q/graphql-ui`              | GraphiQL interactive UI (dev mode only)          |

Enable the UI in non-dev profiles (not recommended for production):

```properties
quarkus.smallrye-graphql.ui.always-include=true
```

## Complete Example — Book/Author API

```java
package com.example.graphql;

import org.eclipse.microprofile.graphql.*;
import io.smallrye.common.annotation.Blocking;
import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

// --- Domain model ---

@Description("A book in the catalog")
public class Book {
    public Long id;
    @NonNull public String title;
    public String isbn;
    public Long authorId;   // FK — author loaded via @Source batch resolver
}

@Input("CreateBookInput")
public class CreateBookInput {
    @NotBlank public String title;
    @NotBlank public String isbn;
    public Long authorId;
}

@Description("An author")
public class Author {
    public Long id;
    @NonNull public String name;
    public String bio;
}

// --- API class ---

@GraphQLApi
@Description("Book catalog operations")
public class BookApi {

    @Inject BookService bookService;
    @Inject AuthorService authorService;

    @Query("books")
    @Description("List all books, optionally filtered by author")
    public Uni<List<Book>> getAllBooks(@DefaultValue("0") int page,
                                      @DefaultValue("20") int size) {
        return bookService.listPaged(page, size);
    }

    @Query("bookById")
    @Description("Fetch a single book by ID")
    public Uni<Book> getBook(Long id) {
        return bookService.findById(id);
    }

    @Mutation
    @Description("Add a new book to the catalog")
    public Uni<Book> createBook(@Valid CreateBookInput input) {
        return bookService.create(input);
    }

    @Mutation
    @Description("Update an existing book")
    public Uni<Book> updateBook(Long id, @Valid CreateBookInput input) {
        return bookService.update(id, input);
    }

    @Mutation
    public Uni<Boolean> deleteBook(Long id) {
        return bookService.delete(id);
    }

    // N+1 batch resolver — called once with all books in the response
    public Uni<List<Author>> author(@Source List<Book> books) {
        List<Long> ids = books.stream().map(b -> b.authorId).distinct().toList();
        return authorService.findByIds(ids).map(authors -> {
            Map<Long, Author> byId = authors.stream()
                .collect(Collectors.toMap(a -> a.id, a -> a));
            return books.stream().map(b -> byId.get(b.authorId)).toList();
        });
    }
}
```

## Common Pitfalls

- **Missing `@GraphQLApi`** — `@Query`/`@Mutation` methods on a plain CDI bean are silently ignored; the class must be annotated with `@GraphQLApi`
- **`@Source` without a list parameter** — the batch resolver signature must use `List<ParentType>` as the first parameter; using a single parent type triggers per-item resolution (N+1)
- **Combining `@Blocking` with `Uni` return types** — SmallRye will attempt to execute the method on a worker thread while Mutiny also manages threading; omit `@Blocking` on reactive methods
- **Input type appearing as output type** — if a class is used both as an argument and returned from a query, the schema generation may fail; use `@Input` to create a separate input-only type
- **Nullable non-primitive fields not handled** — if a `@Source` batch resolver returns a list with `null` entries (when a parent has no related entity), ensure the schema field is nullable and the client handles nulls
- **GraphiQL UI not loading** — the UI is only available in dev mode by default; do not rely on it in test or production profiles unless `quarkus.smallrye-graphql.ui.always-include=true` is set
