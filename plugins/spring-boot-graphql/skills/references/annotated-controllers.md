# Annotated Controllers Reference

Reference: Spring Boot 4 — Spring for GraphQL 2.0.3
Source: https://docs.spring.io/spring-graphql/reference/controllers.html

## @Controller

Spring for GraphQL uses `@Controller` beans where handler methods are registered as `graphql.schema.DataFetcher` instances via `AnnotatedControllerConfigurer`.

## @QueryMapping

Bind a handler method to a field under the `Query` type:

```java
@Controller
public class BookController {

    @QueryMapping
    public Book bookById(@Argument Long id) {
        // ...
    }
}
```

The query name defaults to the method name. Override with `@QueryMapping("myQuery")`.

## @MutationMapping

Bind a handler method to a field under the `Mutation` type:

```java
@Controller
public class BookController {

    @MutationMapping
    public Book addBook(@Argument BookInput bookInput) {
        // ...
    }
}
```

## @SubscriptionMapping

Bind a handler method to a field under the `Subscription` type. Returns a reactive stream:

```java
@Controller
public class BookController {

    @SubscriptionMapping
    public Flux<Book> newPublications() {
        // return a stream of new books
    }
}
```

## @SchemaMapping

Map a handler method to any field in the schema, not limited to Query/Mutation/Subscription:

```java
@Controller
public class BookController {

    @SchemaMapping(typeName = "Book", field = "author")
    public Author getAuthor(Book book) {
        // ...
    }
}
```

The type name defaults to the simple class name of the source object. The field name defaults to the method name. Can also be used at class level:

```java
@Controller
@SchemaMapping(typeName = "Book")
public class BookController {
    // methods map to Book fields
}
```

## @BatchMapping

Batch load related entities to avoid the N+1 problem:

```java
@Controller
public class BookController {

    @BatchMapping
    public Mono<Map<Book, Author>> author(List<Book> books) {
        // load all authors for the given books at once
    }
}
```

- Default field name = method name, type name = simple class name of `List` element
- Can return `Mono<Map<K,V>>`, `Flux<V>` (ordered), `Map<K,V>`, or `Collection<V>`
- Keys must implement `hashCode` and `equals`
- Supports interface type mapping (overrides for specific subtypes)

## Supported Method Arguments

| Argument | Description |
|---|---|
| `@Argument` | Named field argument bound to a typed object |
| `@Argument Map<String, Object>` | Raw argument value |
| `@Arguments` | All field arguments bound to a typed object |
| `@ProjectedPayload` interface | Spring Data interface projection for arguments |
| Source parameter | Parent/container object of the field |
| `DataLoader<K,V>` | DataLoader from the DataLoaderRegistry for batch loading |
| `@ContextValue` | Value from the GraphQLContext |
| `@LocalContextValue` | Value from the local GraphQLContext |
| `GraphQLContext` | Direct access to context |
| `java.security.Principal` | Authenticated principal |
| `@AuthenticationPrincipal` | Principal from Spring Security |
| `DataFetchingFieldSelectionSet` | Selection set for the query |
| `Locale` | Locale from DataFetchingEnvironment |
| `DataFetchingEnvironment` | Direct access to environment |
| `Subrange`, `ScrollSubrange` | Pagination arguments |
| `Sort` | Sort details (requires SortStrategy bean) |

## @Argument Binding

```java
@MutationMapping
public Book addBook(@Argument BookInput bookInput) {
    // ...
}
```

Binding uses constructor-based or setter-based approach. Supports `nameResolver`, `fallBackOnDirectFieldAccess`, and `conversionService` customization.

## ArgumentValue

Distinguish between omitted and null:

```java
@MutationMapping
public void updateBook(ArgumentValue<String> title) {
    if (title.isOmitted()) {
        // field not provided
    } else {
        String value = title.value(); // may be null
    }
}
```

## Validation

Add `@Valid` to validate arguments with Bean Validation:

```java
@MutationMapping
public Book addBook(@Argument @Valid BookInput bookInput) {
    // ...
}
```

Requires a `javax.validation.Validator` bean (e.g., `LocalValidatorFactoryBean`).

## Exception Handling

Use `@GraphQlExceptionHandler` in controllers or `@ControllerAdvice`:

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @GraphQlExceptionHandler
    public GraphQLError handle(GraphqlErrorBuilder<?> errorBuilder, BindException ex) {
        return errorBuilder
                .errorType(ErrorType.BAD_REQUEST)
                .message(ex.getMessage())
                .build();
    }
}
```

Supported return types: `GraphQLError`, `Collection<GraphQLError>`, `void`, `Object`, `Mono<T>`.

## Namespacing

Organize operations under namespace types:

```graphql
type Query {
    music: MusicQueries
    users: UserQueries
}
```

Implement with `@SchemaMapping(typeName = "MusicQueries")` at class level and `@QueryMapping` for the root namespace field.

## Local Context

Pass additional data to child field data fetchers:

```java
@QueryMapping
public DataFetcherResult<Book> bookById(@Argument Long id) {
    GraphQLContext localContext = GraphQLContext.getDefault()
            .put("author", author);
    return DataFetcherResult.newResult()
            .data(book)
            .localContext(localContext)
            .build();
}

@SchemaMapping
public List<Book> related(Book book, @LocalContextValue Author author) {
    // access local context from parent
}
```
