# Controllers and REST Reference

Reference: Spring Boot 4.0.6 — Spring MVC, REST APIs
Source: https://docs.spring.io/spring-boot/reference/web/servlet.html
Source: https://docs.spring.io/spring-framework/reference/web.html

## @RestController and @RequestMapping

### Basic Pattern

```java
@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping
    public ResponseEntity<Page<UserDTO>> list(Pageable pageable) {
        return ResponseEntity.ok(userService.findAll(pageable));
    }

    @GetMapping("/{id}")
    public ResponseEntity<UserDTO> findById(@PathVariable UUID id) {
        return ResponseEntity.ok(userService.findById(id));
    }

    @PostMapping
    public ResponseEntity<UserDTO> create(@Valid @RequestBody CreateUserRequest request) {
        var user = userService.create(request);
        return ResponseEntity.created(URI.create("/api/v1/users/" + user.id()))
                .body(user);
    }

    @PutMapping("/{id}")
    public ResponseEntity<UserDTO> update(@PathVariable UUID id,
                                           @Valid @RequestBody UpdateUserRequest request) {
        return ResponseEntity.ok(userService.update(id, request));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable UUID id) {
        userService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### Request Mapping Annotations

| Annotation | HTTP Method |
|---|---|
| `@GetMapping` | GET |
| `@PostMapping` | POST |
| `@PutMapping` | PUT |
| `@PatchMapping` | PATCH |
| `@DeleteMapping` | DELETE |

### Handler Method Parameters

| Parameter | Description |
|---|---|
| `@PathVariable` | URI template variable |
| `@RequestParam` | Query parameter |
| `@RequestBody` | Request body |
| `@RequestHeader` | Header value |
| `@CookieValue` | Cookie value |
| `@ModelAttribute` | Form data / model binding |
| `@MatrixVariable` | Matrix URI variable |
| `Principal` | Current authenticated user |
| `HttpMethod` | Request method |
| `Locale` | Current locale |
| `TimeZone` | Current timezone |
| `ZoneId` | Current zone |
| `Pageable` | Pagination (Spring Data) |
| `@Value` | SpEL expression |

### @RequestMapping composition

```java
@RestController
@RequestMapping("/api/v1/users")
public class UserController { /* ... */ }
```

For sub-resources:

```java
@RestController
@RequestMapping("/api/v1/users/{userId}/orders")
public class UserOrderController { /* ... */ }
```

## DTOs and Bean Validation

### Record DTOs

```java
public record CreateUserRequest(
    @NotBlank @Email String email,
    @NotBlank String fullName,
    @Min(18) int age
) {}

public record UserDTO(
    UUID id,
    String email,
    String fullName,
    int age,
    Instant createdAt
) {}
```

### Validation Annotations (Jakarta Validation)

| Annotation | Purpose |
|---|---|
| `@NotBlank` | Not null and trimmed length > 0 (String) |
| `@NotEmpty` | Not null and size > 0 (String, Collection, Map, Array) |
| `@NotNull` | Not null |
| `@Size(min, max)` | Length/size bounds |
| `@Min` / `@Max` | Numeric minimum/maximum |
| `@Positive` / `@PositiveOrZero` | Positive value |
| `@Email` | Email format |
| `@Pattern(regexp)` | Regex match |
| `@Past` / `@PastOrPresent` | Date in the past |
| `@Future` / `@FutureOrPresent` | Date in the future |
| `@Digits(integer, fraction)` | Numeric precision |

### Group Validation

```java
public interface OnCreate {}
public interface OnUpdate {}

public record UserRequest(
    @Null(groups = OnCreate.class)
    @NotNull(groups = OnUpdate.class)
    UUID id,

    @NotBlank
    String email
) {}

// In controller:
@Validated(OnCreate.class) @RequestBody UserRequest request
```

### Custom Validator

```java
@Target(FIELD)
@Retention(RUNTIME)
@Constraint(validatedBy = UniqueEmailValidator.class)
@interface UniqueEmail {
    String message() default "Email already exists";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

@Component
class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {
    private final UserRepository userRepository;

    UniqueEmailValidator(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public boolean isValid(String email, ConstraintValidatorContext context) {
        return email != null && !userRepository.existsByEmail(email);
    }
}
```

### Validation on Trigger

```java
@PostMapping
public ResponseEntity<UserDTO> create(
        @Valid @RequestBody CreateUserRequest request,
        BindingResult bindingResult) {
    if (bindingResult.hasErrors()) {
        return ResponseEntity.badRequest().body(/* error response */);
    }
    // ...
}
```

Better — use `@ControllerAdvice` for centralized handling.

## Exception Handling with @ControllerAdvice

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse("NOT_FOUND", ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        var errors = ex.getBindingResult().getFieldErrors().stream()
                .map(e -> new FieldError(e.getField(), e.getDefaultMessage()))
                .toList();
        return ResponseEntity.badRequest()
                .body(new ErrorResponse("VALIDATION_ERROR", errors));
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ErrorResponse> handleIntegrity(DataIntegrityViolationException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(new ErrorResponse("CONFLICT", "Data integrity violation"));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneral(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(new ErrorResponse("INTERNAL_ERROR", "Unexpected error"));
    }
}

public record ErrorResponse(String code, Object message) {}
public record FieldError(String field, String message) {}
```

### Problem Details (RFC 9457 / RFC 7807)

Spring Boot 4 supports Problem Details for Spring MVC:

```java
@ControllerAdvice
public class ProblemDetailsExceptionHandler extends ResponseEntityExceptionHandler {

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex,
            HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        var body = ProblemDetail.forStatusAndDetail(status, "Validation failed");
        body.setProperty("errors", ex.getBindingResult().getFieldErrors().stream()
                .map(e -> new FieldError(e.getField(), e.getDefaultMessage()))
                .toList());
        return handleExceptionInternal(ex, body, headers, status, request);
    }
}
```

Enable Problem Details:

```properties
spring.mvc.problemdetails.enabled=true
```

### Error Response Patterns

| Status | When |
|---|---|
| `200 OK` | GET, PUT, PATCH success |
| `201 Created` | POST success (with Location header) |
| `204 No Content` | DELETE success |
| `400 Bad Request` | Validation failure, malformed input |
| `401 Unauthorized` | Authentication required |
| `403 Forbidden` | Insufficient permissions |
| `404 Not Found` | Resource not found |
| `409 Conflict` | Duplicate, version conflict |
| `422 Unprocessable Entity` | Business rule violation |
| `500 Internal Server Error` | Unexpected error |

## Response Entity

```java
@GetMapping
public ResponseEntity<Page<UserDTO>> list(Pageable pageable) {
    var users = userService.findAll(pageable);
    return ResponseEntity.ok(users);
}

@PostMapping
public ResponseEntity<UserDTO> create(@Valid @RequestBody CreateUserRequest request) {
    var user = userService.create(request);
    return ResponseEntity
            .created(URI.create("/api/v1/users/" + user.id()))
            .body(user);
}

@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(@PathVariable UUID id) {
    userService.delete(id);
    return ResponseEntity.noContent().build();
}
```

## Pagination and Sorting in REST

```java
@GetMapping
public ResponseEntity<Page<UserDTO>> list(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(defaultValue = "createdAt,desc") String[] sort) {

    var pageable = PageRequest.of(page, size, Sort.by(sort));
    var users = userService.findAll(pageable);
    return ResponseEntity.ok(users);
}
```

Or use Spring Data's `Pageable` directly:

```java
@GetMapping
public ResponseEntity<Page<UserDTO>> list(Pageable pageable) {
    return ResponseEntity.ok(userService.findAll(pageable));
}
```

`Pageable` resolves `?page=0&size=20&sort=createdAt,desc&sort=email,asc`

### Custom Page Response

```java
public record PageResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean first,
    boolean last
) {
    public static <T> PageResponse<T> from(Page<T> page) {
        return new PageResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isFirst(),
            page.isLast()
        );
    }
}
```

## RestClient (Spring Boot 4)

Spring Boot 4 introduces `RestClient` as the modern HTTP client replacing `RestTemplate`.

```java
@Configuration
public class RestClientConfig {

    @Bean
    public RestClient.Builder restClientBuilder() {
        return RestClient.builder()
                .baseUrl("https://api.example.com")
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .requestInterceptor(new MyClientInterceptor());
    }
}
```

### GET

```java
public UserDTO getUser(UUID id) {
    return restClient.get()
            .uri("/users/{id}", id)
            .retrieve()
            .body(UserDTO.class);
}
```

### POST

```java
public UserDTO createUser(CreateUserRequest request) {
    return restClient.post()
            .uri("/users")
            .body(request)
            .retrieve()
            .body(UserDTO.class);
}
```

### Error Handling

```java
public UserDTO getUser(UUID id) {
    return restClient.get()
            .uri("/users/{id}", id)
            .retrieve()
            .onStatus(HttpStatusCode::is4xxClientError, (req, resp) -> {
                throw new ExternalServiceException("Client error: " + resp.getStatusText());
            })
            .onStatus(HttpStatusCode::is5xxServerError, (req, resp) -> {
                throw new ExternalServiceException("Server error: " + resp.getStatusText());
            })
            .body(UserDTO.class);
}
```

### Exchange

```java
public Optional<UserDTO> getUserOptional(UUID id) {
    return restClient.get()
            .uri("/users/{id}", id)
            .exchange((request, response) -> {
                if (response.getStatusCode() == HttpStatus.NOT_FOUND) {
                    return Optional.empty();
                }
                var body = objectMapper.readValue(
                    response.getBody(), UserDTO.class);
                return Optional.of(body);
            });
}
```

## HTTP Service Clients (Boot 4)

Spring Boot 4 introduces declarative HTTP service clients:

```java
@HttpExchange("/api/v1/users")
public interface UserClient {

    @GetExchange
    Page<UserDTO> findAll(Pageable pageable);

    @GetExchange("/{id}")
    UserDTO findById(@PathVariable UUID id);

    @PostExchange
    UserDTO create(@RequestBody CreateUserRequest request);

    @PutExchange("/{id}")
    UserDTO update(@PathVariable UUID id, @RequestBody UpdateUserRequest request);

    @DeleteExchange("/{id}")
    void delete(@PathVariable UUID id);
}
```

```java
@Configuration
public class HttpClientConfig {

    @Bean
    UserClient userClient(RestClient.Builder builder) {
        RestClient restClient = builder.baseUrl("http://localhost:8080").build();
        return HttpServiceProxyFactory
                .builderFor(RestClientAdapter.create(restClient))
                .build()
                .createClient(UserClient.class);
    }
}
```

## API Versioning

### URI Path Versioning

```java
@RestController
@RequestMapping("/api/v1/users")
public class UserControllerV1 { /* ... */ }

@RestController
@RequestMapping("/api/v2/users")
public class UserControllerV2 { /* ... */ }
```

### Request Header Versioning

```java
@RequestMapping("/api/users")
public class UserController {

    @GetMapping(headers = "X-API-Version=1")
    public ResponseEntity<?> listV1() { /* ... */ }

    @GetMapping(headers = "X-API-Version=2")
    public ResponseEntity<?> listV2() { /* ... */ }
}
```

### Content Negotiation Versioning

```java
@GetMapping(produces = "application/vnd.example.v1+json")
public ResponseEntity<?> listV1() { /* ... */ }

@GetMapping(produces = "application/vnd.example.v2+json")
public ResponseEntity<?> listV2() { /* ... */ }
```

## HATEOAS

```java
@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    @GetMapping("/{id}")
    public EntityModel<UserDTO> findById(@PathVariable UUID id) {
        UserDTO user = userService.findById(id);
        return EntityModel.of(user,
                linkTo(methodOn(UserController.class).findById(id)).withSelfRel(),
                linkTo(methodOn(UserController.class).list(null)).withRel("users"),
                linkTo(methodOn(UserOrderController.class).listByUser(id, null)).withRel("orders"));
    }
}
```

```groovy
implementation 'org.springframework.boot:spring-boot-starter-hateoas'
```

## Async Controller Methods

```java
@GetMapping("/{id}")
public CompletableFuture<ResponseEntity<UserDTO>> findByIdAsync(@PathVariable UUID id) {
    return userService.findByIdAsync(id)
            .thenApply(ResponseEntity::ok);
}
```

Requires `@EnableAsync` and a configured `AsyncTaskExecutor`.

## File Upload

```java
@PostMapping("/upload")
public ResponseEntity<String> uploadFile(@RequestParam("file") MultipartFile file) {
    String filename = file.getOriginalFilename();
    byte[] content = file.getBytes();
    // process
    return ResponseEntity.ok("Uploaded: " + filename);
}
```

```properties
spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB
```

## Content Negotiation

```properties
spring.mvc.contentnegotiation.favor-parameter=true
spring.mvc.contentnegotiation.parameter-name=format
spring.mvc.contentnegotiation.media-types.yaml=text/yaml
```

Or programmatically:

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {
        configurer
            .favorParameter(true)
            .parameterName("format")
            .mediaType("json", MediaType.APPLICATION_JSON)
            .mediaType("xml", MediaType.APPLICATION_XML);
    }
}
```

## CORS

### Global CORS

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("https://myapp.com")
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);
    }
}
```

### Controller-Level CORS

```java
@RestController
@RequestMapping("/api/v1/users")
@CrossOrigin(origins = "https://myapp.com")
public class UserController { /* ... */ }
```
