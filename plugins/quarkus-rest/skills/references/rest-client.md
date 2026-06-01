# REST Client Reactive — Quarkus

## Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-rest-client</artifactId>
</dependency>
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-rest-client-jackson</artifactId>
</dependency>
```

## Declarative Client Interface

```java
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.MediaType;
import java.util.List;

@Path("/products")
@RegisterRestClient(configKey = "product-api")      // matches quarkus.rest-client.product-api.*
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public interface ProductClient {

    @GET
    Uni<List<Product>> listAll();

    @GET
    @Path("/{id}")
    Uni<Product> findById(@PathParam("id") Long id);

    @GET
    List<Product> findByCategory(@QueryParam("category") String category);  // blocking

    @POST
    Uni<Product> create(Product product);

    @DELETE
    @Path("/{id}")
    Uni<Void> delete(@PathParam("id") Long id);
}
```

## Configuration

```properties
# application.properties
quarkus.rest-client.product-api.url=https://api.example.com
quarkus.rest-client.product-api.scope=jakarta.inject.Singleton

# Timeouts (milliseconds)
quarkus.rest-client.product-api.connect-timeout=5000
quarkus.rest-client.product-api.read-timeout=10000

# TLS
quarkus.rest-client.product-api.trust-store=classpath:/truststore.jks
quarkus.rest-client.product-api.trust-store-password=${TRUSTSTORE_PASSWORD}
```

## Injection

```java
import org.eclipse.microprofile.rest.client.inject.RestClient;
import jakarta.inject.Inject;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class OrderService {

    @Inject
    @RestClient
    ProductClient productClient;

    public Uni<Order> createOrder(Long productId) {
        return productClient.findById(productId)
            .onItem().ifNull().failWith(() -> new NotFoundException("Product not found"))
            .map(p -> new Order(p));
    }
}
```

## Path & Query Parameters

```java
@Path("/extensions")
@RegisterRestClient(configKey = "quarkus-api")
public interface ExtensionsClient {

    @GET
    @Path("/stream/{stream}")
    Uni<Set<Extension>> getByStream(@PathParam("stream") String stream,
                                    @QueryParam("id") String id);

    @GET
    Uni<Set<Extension>> getByIdAsUni(@QueryParam("id") String id);
}
```

## Header Propagation

```java
@Path("/secure-api")
@RegisterRestClient(configKey = "secure-api")
@RegisterClientHeaders                               // propagate headers from incoming request
public interface SecureApiClient {

    @GET
    @Path("/data")
    Uni<Data> getData(@HeaderParam("Authorization") String authHeader);
}
```

For custom header factory:

```java
import org.eclipse.microprofile.rest.client.ext.ClientHeadersFactory;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class AuthHeaderFactory implements ClientHeadersFactory {

    @Override
    public MultivaluedMap<String, String> update(
            MultivaluedMap<String, String> incomingHeaders,
            MultivaluedMap<String, String> clientOutgoingHeaders) {
        clientOutgoingHeaders.add("Authorization", "Bearer " + resolveToken());
        return clientOutgoingHeaders;
    }
}
```

## Programmatic Client (QuarkusRestClientBuilder)

```java
import io.quarkus.rest.client.reactive.QuarkusRestClientBuilder;
import io.vertx.core.http.HttpClientOptions;

ProductClient client = QuarkusRestClientBuilder.newBuilder()
    .baseUri(URI.create("https://api.example.com"))
    .connectTimeout(5, TimeUnit.SECONDS)
    .readTimeout(10, TimeUnit.SECONDS)
    .httpClientOptions(new HttpClientOptions().setSsl(true))
    .build(ProductClient.class);
```

## Error Handling

```java
@ApplicationScoped
public class CatalogService {

    @Inject @RestClient ProductClient client;

    public Uni<Product> safeGet(Long id) {
        return client.findById(id)
            .onFailure(WebApplicationException.class).recoverWithItem(ex -> {
                if (ex.getResponse().getStatus() == 404) return null;
                throw ex;
            })
            .onFailure().retry().atMost(3);
    }
}
```

## Response Inspection with RestResponse

```java
@Path("/products")
@RegisterRestClient(configKey = "product-api")
public interface ProductClient {

    @GET
    @Path("/{id}")
    Uni<RestResponse<Product>> findByIdWithResponse(@PathParam("id") Long id);
}

// Usage
client.findByIdWithResponse(42L)
    .map(response -> {
        if (response.getStatus() == 200) return response.getEntity();
        throw new RuntimeException("Unexpected: " + response.getStatus());
    });
```

## Dev & Test Configuration

```properties
# Override URL in tests with Quarkus Wiremock or TestContainers
%test.quarkus.rest-client.product-api.url=http://localhost:${quarkus.wiremock.server-port}
```

## Common Pitfalls

- **Missing `@RestClient` on injection point** — results in `NullPointerException` at runtime; always pair `@Inject` with `@RestClient`
- **configKey mismatch** — `@RegisterRestClient(configKey = "product-api")` must match `quarkus.rest-client.product-api.*`
- **Blocking return type in reactive pipeline** — use `Uni<T>` on the interface or annotate the calling method with `@Blocking`
- **SSL without trust store** — add `quarkus.rest-client.<key>.trust-store` or disable verification in dev only with `quarkus.tls.trust-all=true`
