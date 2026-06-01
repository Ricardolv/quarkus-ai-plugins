# Resource and Routing — Quarkus REST (RESTEasy Reactive)

## Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-rest</artifactId>
</dependency>
<!-- JSON support -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-rest-jackson</artifactId>
</dependency>
```

## Basic Resource Class

```java
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import jakarta.enterprise.context.ApplicationScoped;

@Path("/fruits")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
@ApplicationScoped                        // always scope REST resources
public class FruitResource {

    @GET
    public List<Fruit> list() { ... }

    @GET
    @Path("/{name}")
    public Fruit get(@PathParam("name") String name) { ... }

    @POST
    public RestResponse<Fruit> create(Fruit fruit) { ... }

    @PUT
    @Path("/{id}")
    public Fruit update(@PathParam("id") Long id, Fruit fruit) { ... }

    @DELETE
    @Path("/{id}")
    @ResponseStatus(204)
    public void delete(@PathParam("id") Long id) { ... }
}
```

## Parameters

### Path Parameters
```java
@GET
@Path("/{category}/{id}")
public Item get(@PathParam("category") String category,
                @PathParam("id") Long id) { ... }
```

### Query Parameters
```java
@GET
public List<Item> search(
    @QueryParam("q") String query,
    @QueryParam("page") @DefaultValue("0") int page,
    @QueryParam("size") @DefaultValue("20") int size) { ... }
```

### Header Parameters
```java
@GET
public Response get(@HeaderParam("X-Correlation-Id") String correlationId) { ... }
```

### Request Body (JSON)
```java
@POST
public Uni<Item> create(@Valid Item item) { ... }  // @Valid triggers Bean Validation
```

## Reactive Return Types

Use `Uni<T>` for single async results, `Multi<T>` for streams:

```java
import io.smallrye.mutiny.Uni;
import io.smallrye.mutiny.Multi;

@GET
@Path("/{id}")
public Uni<Product> getOne(@PathParam("id") Long id) {
    return productService.findById(id);        // non-blocking I/O
}

@GET
@Path("/stream")
@Produces(MediaType.SERVER_SENT_EVENTS)
public Multi<Product> stream() {
    return productService.streamAll();
}
```

### Blocking Operations

If a method calls blocking code (JDBC, synchronous libraries), annotate with `@Blocking`:

```java
import io.smallrye.common.annotation.Blocking;

@GET
@Blocking
public List<Product> listBlocking() {
    return Product.listAll();   // uses Panache imperative (blocking)
}
```

## RestResponse — Type-Safe Responses

`RestResponse<T>` replaces raw `jakarta.ws.rs.core.Response` for type safety:

```java
import org.jboss.resteasy.reactive.RestResponse;
import org.jboss.resteasy.reactive.RestResponse.ResponseBuilder;

@POST
public Uni<RestResponse<Product>> create(@Valid Product product) {
    return productService.persist(product)
        .map(p -> ResponseBuilder.created(p, URI.create("/products/" + p.id)).build());
}

@DELETE
@Path("/{id}")
public RestResponse<Void> delete(@PathParam("id") Long id) {
    productService.delete(id);
    return RestResponse.noContent();
}
```

Common factory methods:
| Method | Status |
|---|---|
| `RestResponse.ok(entity)` | 200 |
| `RestResponse.created(entity, uri)` | 201 |
| `RestResponse.accepted()` | 202 |
| `RestResponse.noContent()` | 204 |
| `RestResponse.notFound()` | 404 |
| `RestResponse.status(status, entity)` | custom |

## Content Negotiation

```java
@GET
@Produces({MediaType.APPLICATION_JSON, MediaType.TEXT_PLAIN})
public Cheese get() {
    return new Cheese("Morbier");   // serialized based on Accept header
}

@PUT
@Consumes(MediaType.TEXT_PLAIN)
public Cheese putText(String name) { ... }

@PUT
@Consumes(MediaType.APPLICATION_JSON)
public Cheese putJson(Cheese cheese) { ... }
```

## Sub-Resources

```java
@Path("/orders")
@ApplicationScoped
public class OrderResource {

    @Path("/{orderId}/items")
    public OrderItemResource items(@PathParam("orderId") Long orderId) {
        return new OrderItemResource(orderId);
    }
}
```

## Multipart File Upload

```java
import org.jboss.resteasy.reactive.multipart.FileUpload;
import org.jboss.resteasy.reactive.RestForm;

@POST
@Path("/upload")
@Consumes(MediaType.MULTIPART_FORM_DATA)
public Uni<String> upload(@RestForm("file") FileUpload file) {
    Path uploadedPath = file.uploadedFile();
    return Uni.createFrom().item(file.fileName());
}
```

## Key application.properties

```properties
# Change root path (default is /)
quarkus.http.root-path=/api

# REST path prefix
quarkus.rest.path=/v1
```

## Common Pitfalls

- **Missing CDI scope** — resource without `@ApplicationScoped` creates a new instance per request (no proxy for reactive types)
- **Blocking call on event loop** — use `@Blocking` or reactive panache when accessing DB
- **@PathParam name mismatch** — `@Path("/{id}")` but `@PathParam("itemId")` fails silently at runtime
- **Returning `null`** from a Uni pipeline — use `Uni.createFrom().nullItem()` or map to `RestResponse.noContent()`
