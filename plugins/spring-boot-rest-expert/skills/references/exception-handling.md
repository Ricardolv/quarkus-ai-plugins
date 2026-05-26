# Exception Handling

Reference: Spring Boot 4.0.6 — Spring Framework 7.0 — Spring MVC
Source: https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html

## ProblemDetail (RFC 9457)

Spring Framework 7 supports the "Problem Details for HTTP APIs" specification (RFC 9457) through `ProblemDetail` and `ErrorResponse`.

Enable ProblemDetail support in Spring Boot:

```yaml
spring:
  mvc:
    problemdetails:
      enabled: true
```

```java
// ProblemDetail structure
{
    "type": "https://example.com/errors/not-found",
    "title": "Not Found",
    "status": 404,
    "detail": "Book with id 42 not found",
    "instance": "/api/books/42"
}
```

## @ExceptionHandler in Controllers

Handle exceptions within a single controller:

```java
@RestController
@RequestMapping("/api/books")
public class BookController {

    @GetMapping("/{id}")
    public Book getById(@PathVariable Long id) {
        return bookService.findById(id)
            .orElseThrow(() -> new BookNotFoundException(id));
    }

    @ExceptionHandler
    public ProblemDetail handle(BookNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }
}
```

## @ControllerAdvice (Global Exception Handling)

Handle exceptions across all controllers:

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BookNotFoundException.class)
    public ProblemDetail handleNotFound(BookNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("Book Not Found");
        pd.setType(URI.create("https://api.example.com/errors/book-not-found"));
        return pd;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST, "Validation failed");
        pd.setTitle("Validation Error");
        pd.setProperty("errors", ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(e -> Map.of("field", e.getField(), "message", e.getDefaultMessage()))
            .toList());
        return pd;
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleGeneric(Exception ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR, "An unexpected error occurred");
        pd.setTitle("Internal Server Error");
        return pd;
    }
}
```

## ResponseEntityExceptionHandler

Extend this base class to handle all Spring MVC built-in exceptions:

```java
@ControllerAdvice
public class CustomExceptionHandler extends ResponseEntityExceptionHandler {

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers,
            HttpStatusCode status, WebRequest request) {

        ProblemDetail pd = ProblemDetail.forStatusAndDetail(status,
            "Validation failed: " + ex.getMessage());
        pd.setProperty("errors", ex.getBindingResult()
            .getFieldErrors().stream()
            .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
            .toList());
        return handleExceptionInternal(ex, pd, headers, status, request);
    }
}
```

## Non-Standard Fields in ProblemDetail

Add custom properties:

```java
ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "error");
pd.setProperty("timestamp", Instant.now());
pd.setProperty("errorId", UUID.randomUUID().toString());
return pd;
```

## i18n for Error Messages

Spring MVC resolves message codes for ProblemDetail via MessageSource:

```properties
# messages.properties
problemDetail.title.com.example.BookNotFoundException=Book Not Found
problemDetail.detail.com.example.BookNotFoundException=The book with id {0} was not found
```

## Exception Hierarchy

| Exception | Default Status |
|---|---|
| `MethodArgumentNotValidException` | 400 BAD_REQUEST |
| `MissingServletRequestParameterException` | 400 BAD_REQUEST |
| `HttpMessageNotReadableException` | 400 BAD_REQUEST |
| `TypeMismatchException` | 400 BAD_REQUEST |
| `HttpRequestMethodNotSupportedException` | 405 METHOD_NOT_ALLOWED |
| `HttpMediaTypeNotSupportedException` | 415 UNSUPPORTED_MEDIA_TYPE |
| `HttpMediaTypeNotAcceptableException` | 406 NOT_ACCEPTABLE |
| `MissingPathVariableException` | 500 INTERNAL_SERVER_ERROR |
| `NoResourceFoundException` | 404 NOT_FOUND |
| `MissingRequestHeaderException` | 400 BAD_REQUEST |
| `ConversionNotSupportedException` | 500 INTERNAL_SERVER_ERROR |
| `HttpMessageNotWritableException` | 500 INTERNAL_SERVER_ERROR |

## Custom Exceptions with ErrorResponse

```java
public class BookNotFoundException extends RuntimeException implements ErrorResponse {

    private final Long bookId;

    public BookNotFoundException(Long bookId) {
        super("Book not found: " + bookId);
        this.bookId = bookId;
    }

    @Override
    public HttpStatusCode getStatusCode() {
        return HttpStatus.NOT_FOUND;
    }

    @Override
    public ProblemDetail getBody() {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(getStatusCode(), getMessage());
        pd.setTitle("Book Not Found");
        pd.setProperty("bookId", bookId);
        return pd;
    }
}
```

## Client-Side Error Handling

```java
try {
    Book book = restClient.get()
        .uri("/api/books/{id}", 42)
        .retrieve()
        .body(Book.class);
} catch (RestClientResponseException ex) {
    ProblemDetail pd = ex.getResponseBodyAs(ProblemDetail.class);
    // handle
}
```
