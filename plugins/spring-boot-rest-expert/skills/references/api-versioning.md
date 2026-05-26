# API Versioning

Reference: Spring Boot 4.0.6 — Spring Framework 7.0 — Spring MVC
Source: https://docs.spring.io/spring-framework/reference/web/webmvc-versioning.html

## Overview

Spring Framework 7 introduced first-class API versioning support. It provides a standardized way to version REST APIs through `ApiVersionStrategy` with multiple resolution strategies (header, query parameter, media type, or URL path).

## Configuration

### Via application.properties

```yaml
spring:
  mvc:
    versioning:
      # Header-based versioning (e.g., API-Version: 1.0)
      header:
        name: API-Version
      # Query parameter versioning (e.g., ?version=1.0)
      # param:
      #   name: version
      # Media type versioning (e.g., Accept: application/vnd.api+json;version=1.0)
      # media-type:
      #   parameter-name: version
```

### Via Java Config (WebMvcConfigurer)

```java
@Configuration
public class ApiVersionConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer
            .headerVersion("API-Version")
            .parser(new SemanticApiVersionParser())
            .deprecationHandler(new StandardApiVersionDeprecationHandler())
            .versionRequired(true);
    }
}
```

### Via application properties (alternative)

```yaml
spring:
  mvc:
    versioning:
      header:
        name: API-Version
      default-version: 1.0
      version-required: false
      supported-versions: 1.0,2.0,3.0
```

## @RequestMapping with Version

```java
@RestController
@RequestMapping("/api/books")
public class BookController {

    @GetMapping("/{id}")
    public BookV1 getBookV1(@PathVariable Long id) {
        return new BookV1(id, "Title");
    }

    @GetMapping(value = "/{id}", version = "2.0+")
    public BookV2 getBookV2(@PathVariable Long id) {
        return new BookV2(id, "Title", "Genre", 2024);
    }
}
```

The `version` attribute supports:
- Exact: `"1.0"` — matches exactly version 1.0
- Range: `"1.0-2.0"` — matches versions 1.0 through 2.0
- Min: `"2.0+"` — matches version 2.0 and above
- Max: `"-2.0"` — matches up to and including 2.0

## ApiVersionResolver Strategies

| Strategy | Example |
|---|---|
| Header | `API-Version: 2.0` |
| Query Parameter | `?version=2.0` |
| Media Type | `Accept: application/json;version=2.0` |
| Path | `/v2/api/books` |

### Path-Based Versioning

```java
@Configuration
public class PathVersionConfig implements WebMvcConfigurer {

    @Override
    public void configureApiVersioning(ApiVersionConfigurer configurer) {
        configurer
            .pathVersion(0)  // first path segment
            .parser(new SemanticApiVersionParser());
    }
}
```

```java
@RestController
public class BookController {

    @GetMapping("/api/books")
    @RequestMapping(version = "1.0")
    public List<BookV1> getBooksV1() { ... }

    @GetMapping("/api/books")
    @RequestMapping(version = "2.0")
    public List<BookV2> getBooksV2() { ... }
}
```

## ApiVersionParser

Parse version strings into `Comparable<?>` values:

```java
@Bean
public SemanticApiVersionParser versionParser() {
    return new SemanticApiVersionParser();  // parses "1.2.3" → major=1, minor=2, patch=3
}
```

## ApiVersionDeprecationHandler

Send deprecation hints to clients via response headers:

```java
@Bean
public StandardApiVersionDeprecationHandler deprecationHandler() {
    StandardApiVersionDeprecationHandler handler = new StandardApiVersionDeprecationHandler();
    handler.setSunsetDate(LocalDate.of(2026, 12, 31));
    handler.setLink("https://docs.example.com/migration-v2");
    return handler;
}
```

Response headers:
```
Deprecation: true
Sunset: Wed, 31 Dec 2026 00:00:00 GMT
Link: <https://docs.example.com/migration-v2>; rel="deprecation"
```

## Client-Side Versioning

### RestClient

```java
RestClient client = RestClient.builder()
    .defaultVersion("1.0")
    .apiVersionInserter(ApiVersionInserter.fromHeader("API-Version").build())
    .build();

// Override per request
client.get()
    .uri("/api/books")
    .version("2.0")
    .retrieve()
    .body(BookV2.class);
```

### HttpServiceClient

```java
@HttpExchange("/api/books")
public interface BookClient {

    @GetExchange
    List<BookV1> getBooks();

    @GetExchange
    @ApiVersion("2.0")
    List<BookV2> getBooksV2();
}
```

## Functional Endpoints

```java
@Bean
public RouterFunction<ServerResponse> bookRoutes(BookHandler handler) {
    return route()
        .GET("/api/books", handler::getAll, builder -> builder.version("1.0"))
        .GET("/api/books", handler::getAllV2, builder -> builder.version("2.0"))
        .build();
}
```

## Important Notes

- Choose **one** versioning strategy — do **not** mix strategies (especially path + header)
- Path-based versioning cannot be combined with other strategies
- Versions not in `supported-versions` result in `400 BAD_REQUEST`
- When `version-required=false`, the most recent version is used as default
