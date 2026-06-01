# Validation and OpenAPI — Quarkus REST

## Bean Validation Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-hibernate-validator</artifactId>
</dependency>
```

## @Valid on Resource Methods

```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.*;

@POST
public Uni<Product> create(@Valid Product product) { ... }

@PUT
@Path("/{id}")
public Uni<Product> update(@PathParam("id") @Min(1) Long id,
                           @Valid Product product) { ... }
```

## Constraint Annotations on POJO

```java
import jakarta.validation.constraints.*;
import jakarta.validation.Valid;

public class Product {

    @NotNull
    @Size(min = 1, max = 100)
    public String name;

    @NotNull
    @DecimalMin("0.01")
    @DecimalMax("999999.99")
    public BigDecimal price;

    @NotNull
    @Min(0)
    public Integer stock;

    @Email
    public String contactEmail;

    @Valid                         // cascade validation to nested objects
    @NotNull
    public Category category;
}
```

## Constraint on Path/Query Parameters

```java
@GET
@Path("/{id}")
public Uni<Product> get(@PathParam("id") @Min(1) Long id) { ... }

@GET
public Uni<List<Product>> search(
    @QueryParam("page") @Min(0) @DefaultValue("0") int page,
    @QueryParam("size") @Min(1) @Max(100) @DefaultValue("20") int size) { ... }
```

## ConstraintViolationException — Default Handling

By default, Quarkus returns `400 Bad Request` with a text body. To return structured JSON:

```java
import jakarta.validation.ConstraintViolationException;
import jakarta.ws.rs.ext.ExceptionMapper;
import jakarta.ws.rs.ext.Provider;
import jakarta.ws.rs.core.Response;
import jakarta.ws.rs.core.MediaType;

@Provider
public class ValidationExceptionMapper implements ExceptionMapper<ConstraintViolationException> {

    @Override
    public Response toResponse(ConstraintViolationException ex) {
        List<Map<String, String>> errors = ex.getConstraintViolations().stream()
            .map(cv -> Map.of(
                "field",   cv.getPropertyPath().toString(),
                "message", cv.getMessage()
            ))
            .sorted(Comparator.comparing(m -> m.get("field")))
            .toList();

        return Response.status(400)
            .type(MediaType.APPLICATION_JSON)
            .entity(Map.of("errors", errors))
            .build();
    }
}
```

## Custom Constraint

```java
import jakarta.validation.*;
import java.lang.annotation.*;

@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = SkuValidator.class)
public @interface ValidSku {
    String message() default "Invalid SKU format";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class SkuValidator implements ConstraintValidator<ValidSku, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value != null && value.matches("[A-Z]{3}-\\d{6}");
    }
}
```

---

## SmallRye OpenAPI

### Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-openapi</artifactId>
</dependency>
```

Endpoints:
- **Spec (JSON):** `GET /q/openapi`
- **Spec (YAML):** `GET /q/openapi?format=yaml`
- **Swagger UI:** `http://localhost:8080/q/swagger-ui` (dev mode only by default)

### API-Level Annotations

```java
import org.eclipse.microprofile.openapi.annotations.OpenAPIDefinition;
import org.eclipse.microprofile.openapi.annotations.info.Info;
import org.eclipse.microprofile.openapi.annotations.info.Contact;

@OpenAPIDefinition(
    info = @Info(
        title = "Product API",
        version = "1.0.0",
        description = "REST API for product catalogue management",
        contact = @Contact(email = "api@example.com")
    )
)
@ApplicationScoped
public class ProductApplication extends Application {}
```

### Operation and Response Annotations

```java
import org.eclipse.microprofile.openapi.annotations.*;
import org.eclipse.microprofile.openapi.annotations.responses.*;
import org.eclipse.microprofile.openapi.annotations.media.*;
import org.eclipse.microprofile.openapi.annotations.parameters.*;

@GET
@Path("/{id}")
@Operation(summary = "Get product by ID", description = "Returns a single product")
@APIResponses({
    @APIResponse(responseCode = "200",
                 description = "Product found",
                 content = @Content(schema = @Schema(implementation = Product.class))),
    @APIResponse(responseCode = "404", description = "Product not found")
})
public Uni<Product> get(
    @Parameter(description = "Product identifier", required = true, example = "42")
    @PathParam("id") Long id) { ... }
```

### Schema Annotation on POJO

```java
import org.eclipse.microprofile.openapi.annotations.media.Schema;

@Schema(description = "Product entity for the catalogue")
public class Product {

    @Schema(description = "Unique identifier", readOnly = true, example = "42")
    public Long id;

    @Schema(description = "Product name", required = true, minLength = 1, maxLength = 100,
            example = "Running Shoes")
    public String name;

    @Schema(description = "Price in EUR", required = true, minimum = "0.01",
            example = "79.99")
    public BigDecimal price;
}
```

### application.properties for OpenAPI

```properties
# Swagger UI in all profiles (default: dev only)
quarkus.swagger-ui.always-include=true

# Change OpenAPI endpoint path
quarkus.smallrye-openapi.path=/openapi

# Static title/version override
quarkus.smallrye-openapi.info-title=Product API
quarkus.smallrye-openapi.info-version=1.0.0

# Sort operations alphabetically
quarkus.smallrye-openapi.operation-id-strategy=method
```

### Tags for Grouping

```java
import org.eclipse.microprofile.openapi.annotations.tags.Tag;

@Path("/products")
@Tag(name = "Products", description = "Product catalogue operations")
@ApplicationScoped
public class ProductResource { ... }
```

## Common Pitfalls

- **`@Valid` on method instead of parameter** — validation won't trigger; place it on the parameter: `create(@Valid Product p)`
- **Missing `quarkus-hibernate-validator`** — `@Valid` is silently ignored without the extension
- **OpenAPI spec not showing custom schemas** — add `@Schema` on the POJO; without it, only field names are inferred
- **Swagger UI hidden in prod** — set `quarkus.swagger-ui.always-include=true` if needed in non-dev environments (consider security implications)
