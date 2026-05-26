# Controller Selection Matrix

Reference: Spring Boot 4.0.6 — Spring Framework 7.0 — Spring MVC
Source: https://docs.spring.io/spring-framework/reference/web/webmvc.html

## Decision Matrix

| Criteria | @RestController | @Controller | Functional Endpoints | WebFlux |
|---|---|---|---|---|
| Response body | Automatic (@ResponseBody implied) | Requires @ResponseBody | Explicit handler functions | Automatic |
| View rendering | No | Yes (JSP, Thymeleaf) | Manual | No |
| JSON/XML API | Best choice | Works with @ResponseBody | Possible | Best choice (reactive) |
| Blocking I/O | Yes (Servlet) | Yes (Servlet) | Yes (Servlet) | No (reactive) |
| Streaming | Servlet async | Servlet async | Servlet async | Native (Flux) |
| Annotations | @GetMapping, @PostMapping, etc. | Same | None (RouterFunctions) | Same + reactive types |
| Virtual threads | Yes (Spring Boot 4) | Yes | Yes | Not needed |
| Testability | MockMvc | MockMvc | MockMvc | WebTestClient |
| Best for | REST APIs, JSON/XML | Server-rendered HTML | Simple routes | Event-driven, streaming |

## @RestController (Recommended for REST APIs)

```java
@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService bookService;

    public BookController(BookService bookService) {
        this.bookService = bookService;
    }

    @GetMapping
    public List<Book> getAll() { ... }

    @GetMapping("/{id}")
    public Book getById(@PathVariable Long id) { ... }

    @PostMapping
    public Book create(@RequestBody @Valid BookDTO dto) { ... }

    @PutMapping("/{id}")
    public Book update(@PathVariable Long id, @RequestBody @Valid BookDTO dto) { ... }

    @DeleteMapping("/{id}")
    @ResponseStatus(NO_CONTENT)
    public void delete(@PathVariable Long id) { ... }
}
```

- `@RestController` = `@Controller` + `@ResponseBody` on every method
- Jackson serializes return values to JSON/XML automatically
- Use `ResponseEntity` for full HTTP response control (status, headers, body)

## @Controller (Server-Rendered Views)

```java
@Controller
@RequestMapping("/books")
public class BookController {

    @GetMapping
    public String list(Model model) {
        model.addAttribute("books", bookService.findAll());
        return "books/list";  // view template name
    }
}
```

- Returns view name (resolved by ViewResolver)
- Use `@ResponseBody` on individual methods for JSON responses

## Functional Endpoints

```java
@Configuration
public class BookRouter {

    @Bean
    public RouterFunction<ServerResponse> bookRoutes(BookHandler handler) {
        return route()
            .GET("/api/books", handler::getAll)
            .GET("/api/books/{id}", handler::getById)
            .POST("/api/books", handler::create)
            .build();
    }
}

@Component
class BookHandler {
    public ServerResponse getAll(ServerRequest request) { ... }
    public ServerResponse getById(ServerRequest request) { ... }
    public ServerResponse create(ServerRequest request) { ... }
}
```

- No annotations — uses `RouterFunction` and `HandlerFunction`
- Good for simple, programmatic route definitions
- Supports nested routes, filters, and CORS configuration

## WebFlux (Reactive)

```java
@RestController
@RequestMapping("/api/books")
public class BookReactiveController {

    @GetMapping
    public Flux<Book> getAll() { ... }

    @GetMapping("/{id}")
    public Mono<Book> getById(@PathVariable String id) { ... }

    @PostMapping
    public Mono<Book> create(@RequestBody @Valid BookDTO dto) { ... }
}
```

- Reactive stack: returns `Mono<T>` / `Flux<T>`
- Non-blocking I/O throughout
- Do NOT mix with Servlet stack (WebMvc)
- Best for streaming, long-lived connections, high concurrency

## Selection Guidelines

| Scenario | Choose |
|---|---|
| JSON REST API | @RestController |
| HTML views + some JSON | @Controller + @ResponseBody on JSON methods |
| Simple CRUD with minimal logic | @RestController |
| Complex routing logic | Functional endpoints |
| File uploads / multipart | @RestController (MultipartFile) |
| Server-Sent Events | WebFlux or @RestController with async |
| High-throughput streaming | WebFlux |
| Existing Servlet infrastructure | @RestController |
| Virtual threads (Java 21+) | @RestController with `spring.threads.virtual.enabled=true` |
