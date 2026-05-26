# Data Fetching

Reference: DGS Framework
Source: https://netflix.github.io/dgs/datafetching/

## @DgsData, @DgsQuery, @DgsMutation, @DgsSubscription

Use `@DgsData` on a method in a `@DgsComponent` class to make it a data fetcher. Parameters: `parentType` (the type containing the field) and `field` (the field name).

```java
@DgsComponent
public class ShowDataFetcher {

    @DgsData(parentType = "Query", field = "shows")
    public List<Show> shows() {
        return shows;
    }
}
```

If `field` is omitted, the method name is used. Shorthand annotations:

```java
// All equivalent:
@DgsData(parentType = "Query", field = "shows")
@DgsData(parentType = "Query")  // field derived from method name
@DgsQuery                        // parentType="Query", field from method name
@DgsQuery(field = "shows")       // explicit field
```

Similarly: `@DgsMutation` for `parentType = "Mutation"`, `@DgsSubscription` for `parentType = "Subscription"`.

## Child Datafetchers

Create separate data fetchers for expensive fields that shouldn't always resolve:

```java
@DgsQuery
public List<Show> shows() {
    return shows; // Loads shows without actors
}

@DgsData(parentType = "Show", field = "actors")
public List<Actor> actors(DgsDataFetchingEnvironment dfe) {
    Show show = dfe.getSource();
    return actorsService.forShow(show.getId());
}
```

The `actors` data fetcher only executes when the `actors` field is in the query. Use `dfe.getSource()` to get the parent object. The framework executes child datafetchers for each parent item — use data loaders to prevent N+1.

## Multiple @DgsData via @DgsData.List

```java
@DgsData.List({
    @DgsData(parentType = "Query", field = "movies"),
    @DgsData(parentType = "Query", field = "shows")
})
public List<Show> showsAndMovies() { ... }
```

Note: `@DgsQuery` and `@DgsMutation` can't be defined multiple times per method. Use `@DgsData` with explicit `parentType`.

## @InputArgument

```java
// Simple scalar
@DgsQuery
public List<Show> shows(@InputArgument String titleFilter) { ... }

// Complex input type
@DgsQuery
public List<Show> shows(@InputArgument ShowFilter filter) { ... }

// With explicit name
@DgsMutation
public Rating addRating(@InputArgument("input") RatingInput input) { ... }
```

### Lists in Input Arguments

```java
@DgsQuery
public String hello(@InputArgument(collectionType = Person.class) List<Person> people) { ... }
```

### Optional Input Arguments

```java
@DgsQuery
public List<Show> shows(
    @InputArgument(collectionType = ShowFilter.class) Optional<ShowFilter> filter) { ... }
```

### Nullability in Kotlin

```kotlin
fun hello(@InputArgument hello: String?)  // nullable must use String?
```

Input argument conversion uses GraphQL scalars, not Jackson JSON deserialization. Jackson annotations on Java types are not used.

## @RequestHeader, @RequestParam, @CookieValue

```java
@DgsQuery
public String hello(@RequestHeader String host) { ... }

@DgsQuery
public String hello(@RequestParam(defaultValue = "default") String param) { ... }

@DgsQuery
public String usingCookieWithDefault(@CookieValue(defaultValue = "default") String myCookie) {
    return myCookie;
}
```

Support `defaultValue` and `required` arguments. Use `Optional<String>` for optional values. `@RequestHeader` with `List` type retrieves multiple values.

## DgsDataFetchingEnvironment

Access the full GraphQL execution context:

```java
@DgsData(parentType = "Show", field = "actors")
public List<Actor> actors(DgsDataFetchingEnvironment dfe) {
    Show show = dfe.getSource();
    DataLoader<String, Actor> dataLoader = dfe.getDataLoader(DirectorsDataLoader.class);
    // or by name: dfe.getDataLoader("directors")
    return dataLoader.load(show.getId());
}
```

## DgsRequestData

Access HTTP request information:

```java
// WebMVC
DgsWebMvcRequestData requestData = (DgsWebMvcRequestData)
    dfe.getDgsContext().getRequestData();
ServletWebRequest webRequest = (ServletWebRequest) requestData.getWebRequest();

// WebFlux
DgsReactiveRequestData requestData = (DgsReactiveRequestData)
    dfe.getDgsContext().getRequestData();
ServerRequest serverRequest = requestData.getServerRequest();
```

## Custom Context

```java
@Component
public class MyContextBuilder implements DgsCustomContextBuilder<MyContext> {
    @Override
    public MyContext build() {
        return new MyContext();
    }
}

public class MyContext {
    private final String customState = "Custom state!";
    public String getCustomState() { return customState; }
}
```

With request access:

```java
@Component
public class MyContextBuilder implements DgsCustomContextBuilderWithRequest<MyContext> {
    @Override
    public MyContext build(Map<String, Object> extensions,
                          HttpHeaders headers, WebRequest webRequest) {
        return new MyContext();
    }
}
```

Using custom context in a data fetcher:

```java
@DgsQuery
public String withContext(DataFetchingEnvironment dfe) {
    MyContext customContext = DgsContext.getCustomContext(dfe);
    return customContext.getCustomState();
}
```

## Codegen Constants

Use generated constants instead of string literals:

```java
@DgsData(parentType = DgsConstants.QUERY_TYPE, field = DgsConstants.QUERY.Shows)
public List<Show> shows() { ... }
```

## Threading Model

Data fetchers run on the Servlet container thread pool by default. For JDK 21 Virtual Threads, set `spring.threads.virtual.enabled=true`. See advanced docs for more details.
