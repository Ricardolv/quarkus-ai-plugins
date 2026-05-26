# Request Lifecycle and Handler Methods

Reference: Spring Boot 4.0.6 — Spring Framework 7.0 — Spring MVC
Source: https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html

## Request Lifecycle

The DispatcherServlet processes HTTP requests through a well-defined sequence:

```
HTTP Request
    → Filters (security, logging, cors)
    → DispatcherServlet
        → HandlerMapping (selects controller)
        → HandlerAdapter (invokes controller method)
            → Interceptor.preHandle
            → @Controller method execution
                → Argument resolvers (parse request)
                → Method invocation
                → Return value handlers (serialize response)
            → Interceptor.postHandle
        → ViewResolver (if needed)
        → Interceptor.afterCompletion
    → HTTP Response
```

### 1. Filter Chain

```java
@Component
public class RequestLoggingFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
        // pre-processing
        chain.doFilter(request, response);
        // post-processing
    }
}
```

### 2. HandlerMapping

Spring Boot auto-configures several HandlerMappings:
- `RequestMappingHandlerMapping` — for annotated controllers
- `RouterFunctionMapping` — for functional endpoints
- `SimpleUrlHandlerMapping` — for static resources

### 3. Interceptor

```java
@Component
public class RequestTimingInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        request.setAttribute("startTime", System.currentTimeMillis());
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) {
        // post-processing
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
        long duration = System.currentTimeMillis() - (long) request.getAttribute("startTime");
        // log duration
    }
}
```

Register via `WebMvcConfigurer`:

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new RequestTimingInterceptor())
            .addPathPatterns("/api/**");
    }
}
```

### 4. Argument Resolution

Spring MVC resolves method arguments automatically based on type:

```java
@GetMapping("/{id}")
public Book getBook(
    @PathVariable Long id,           // path variable
    @RequestParam(required = false) String filter,  // query param
    @RequestHeader("Authorization") String token,   // header
    @RequestBody @Valid BookDTO dto, // request body
    @ModelAttribute SearchCriteria criteria,  // model attribute
    HttpServletRequest request,       // raw request
    Principal principal,              // security principal
    BindingResult bindingResult       // validation results
) { ... }
```

### 5. Return Value Handling

```java
@GetMapping("/{id}")
public Book get(@PathVariable Long id) { ... }  // → JSON body

@GetMapping
public ResponseEntity<List<Book>> getAll() {    // → full HTTP response
    return ResponseEntity.ok()
        .header("X-Total-Count", String.valueOf(count))
        .body(books);
}

@PostMapping
@ResponseStatus(HttpStatus.CREATED)             // → custom status
public Book create(@RequestBody @Valid BookDTO dto) { ... }

@DeleteMapping("/{id}")
public void delete(@PathVariable Long id) { ... }  // → 200 OK (empty body)
```

## Key Annotations

| Annotation | Purpose |
|---|---|
| `@RequestMapping` | Base mapping at class/method level |
| `@GetMapping` | HTTP GET shortcut |
| `@PostMapping` | HTTP POST shortcut |
| `@PutMapping` | HTTP PUT shortcut |
| `@DeleteMapping` | HTTP DELETE shortcut |
| `@PatchMapping` | HTTP PATCH shortcut |
| `@PathVariable` | URI template variable |
| `@RequestParam` | Query parameter |
| `@RequestHeader` | HTTP header |
| `@RequestBody` | Request body deserialization |
| `@ResponseStatus` | HTTP response status |
| `@ResponseBody` | Serialize return value to response |
| `@ModelAttribute` | Bind request params to an object |
| `@Valid` / `@Validated` | Trigger Bean Validation |
| `@CrossOrigin` | CORS configuration |

## Content Negotiation

Spring MVC supports multiple response formats:

```yaml
spring:
  mvc:
    contentnegotiation:
      favor-parameter: true
      parameter-name: format
      media-types:
        json: application/json
        xml: application/xml
```

```java
@GetMapping(value = "/{id}", produces = { "application/json", "application/xml" })
public Book getById(@PathVariable Long id) { ... }
```

Client selects via `Accept` header or `?format=json`.

## Asynchronous Requests

```java
@GetMapping("/async")
public CompletableFuture<Book> getAsync() {
    return CompletableFuture.supplyAsync(() -> bookService.findById(1L));
}

@GetMapping("/stream")
public void stream(SseEmitter emitter) {
    executorService.execute(() -> {
        try {
            emitter.send("data");
            emitter.complete();
        } catch (Exception e) {
            emitter.completeWithError(e);
        }
    });
}
```

- Use `Callable`, `CompletableFuture`, or `DeferredResult`
- Spring Boot 4 supports virtual threads: `spring.threads.virtual.enabled=true`
