# gRPC Server — Quarkus gRPC

## @GrpcService

Annotate a class that extends the Mutiny-generated `ImplBase` with `@GrpcService`. No scope annotation is needed — Quarkus manages lifecycle.

```java
import io.quarkus.grpc.GrpcService;
import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;

@GrpcService
public class ProductService extends MutinyProductServiceGrpc.MutinyProductServiceImplBase {

    @Inject ProductRepository repo;

    @Override
    public Uni<ProductResponse> getProduct(ProductRequest request) {
        return repo.findById(request.getId())
            .map(p -> ProductResponse.newBuilder()
                .setId(p.id())
                .setName(p.name())
                .setPrice(p.price().doubleValue())
                .build());
    }
}
```

CDI injection works normally inside `@GrpcService` beans — inject repositories, services, config, etc.

---

## RPC Patterns

### Unary (single request → single response)

```protobuf
rpc GetProduct (ProductRequest) returns (ProductResponse);
```

```java
@Override
public Uni<ProductResponse> getProduct(ProductRequest request) {
    return repo.findById(request.getId())
        .map(p -> toResponse(p));
}
```

### Server Streaming (single request → stream of responses)

```protobuf
rpc ListProducts (ListRequest) returns (stream ProductResponse);
```

```java
@Override
public Multi<ProductResponse> listProducts(ListRequest request) {
    return repo.streamByCategory(request.getCategory())
        .map(p -> toResponse(p));
}
```

### Client Streaming (stream of requests → single response)

```protobuf
rpc ImportProducts (stream ProductRequest) returns (ImportResult);
```

```java
@Override
public Uni<ImportResult> importProducts(Multi<ProductRequest> requests) {
    return requests
        .onItem().transformToUniAndConcatenate(req ->
            repo.save(fromRequest(req)).replaceWithVoid()
        )
        .collect().asList()
        .map(saved -> ImportResult.newBuilder()
            .setCount(saved.size())
            .build());
}
```

### Bidirectional Streaming (stream of requests → stream of responses)

```protobuf
rpc ProcessOrders (stream OrderRequest) returns (stream OrderResponse);
```

```java
@Override
public Multi<OrderResponse> processOrders(Multi<OrderRequest> requests) {
    return requests
        .onItem().transformToUniAndMerge(req ->
            orderService.process(req)
                .map(result -> OrderResponse.newBuilder()
                    .setOrderId(req.getOrderId())
                    .setStatus(result.status())
                    .build())
        );
}
```

---

## Blocking Operations

If the service implementation does blocking I/O (e.g., JDBC), annotate the method or the class:

```java
import io.smallrye.common.annotation.Blocking;

@GrpcService
public class LegacyService extends MutinyLegacyGrpc.MutinyLegacyImplBase {

    @Inject LegacyJdbcRepo repo;

    @Override
    @Blocking
    public Uni<LegacyResponse> getData(LegacyRequest request) {
        // Runs on worker thread pool, not event loop
        return Uni.createFrom().item(() -> {
            LegacyData data = repo.findBlocking(request.getId());
            return toResponse(data);
        });
    }
}
```

---

## Error Status Codes

Use `io.grpc.StatusRuntimeException` to return gRPC status errors:

```java
import io.grpc.Status;
import io.grpc.StatusRuntimeException;

@Override
public Uni<ProductResponse> getProduct(ProductRequest request) {
    return repo.findById(request.getId())
        .onItem().ifNull().failWith(() ->
            new StatusRuntimeException(
                Status.NOT_FOUND.withDescription("Product " + request.getId() + " not found")
            )
        )
        .map(p -> toResponse(p));
}
```

Common status codes:

| Code | Use case |
|---|---|
| `Status.OK` | Success (implicit) |
| `Status.NOT_FOUND` | Entity does not exist |
| `Status.INVALID_ARGUMENT` | Malformed request |
| `Status.ALREADY_EXISTS` | Duplicate creation |
| `Status.PERMISSION_DENIED` | Authorization failure |
| `Status.UNAUTHENTICATED` | Missing credentials |
| `Status.INTERNAL` | Unexpected server error |
| `Status.UNAVAILABLE` | Service temporarily down |
| `Status.DEADLINE_EXCEEDED` | Request timed out |

---

## Server Interceptors

Interceptors run before the service method and can abort, enrich, or log calls.

```java
import io.grpc.Metadata;
import io.grpc.ServerCall;
import io.grpc.ServerCallHandler;
import io.grpc.ServerInterceptor;
import io.quarkus.grpc.GlobalInterceptor;
import jakarta.enterprise.context.ApplicationScoped;

@GlobalInterceptor          // applied to all services
@ApplicationScoped
public class AuthInterceptor implements ServerInterceptor {

    static final Metadata.Key<String> AUTH_HEADER =
        Metadata.Key.of("authorization", Metadata.ASCII_STRING_MARSHALLER);

    @Override
    public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(
            ServerCall<ReqT, RespT> call,
            Metadata headers,
            ServerCallHandler<ReqT, RespT> next) {

        String token = headers.get(AUTH_HEADER);
        if (token == null || !token.startsWith("Bearer ")) {
            call.close(Status.UNAUTHENTICATED.withDescription("Missing bearer token"), new Metadata());
            return new ServerCall.Listener<>() {};
        }
        return next.startCall(call, headers);
    }
}
```

Apply only to a specific service with `@RegisterInterceptor`:

```java
import io.quarkus.grpc.RegisterInterceptor;

@GrpcService
@RegisterInterceptor(AuthInterceptor.class)
public class SecureService extends MutinySecureGrpc.MutinySecureImplBase { ... }
```

---

## Accessing Request Metadata

```java
import io.grpc.Context;
import io.grpc.Contexts;
import io.grpc.Metadata;

// In an interceptor, store metadata in the gRPC Context:
static final Context.Key<String> USER_ID = Context.key("userId");

@Override
public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(
        ServerCall<ReqT, RespT> call, Metadata headers, ServerCallHandler<ReqT, RespT> next) {
    String userId = extractUserIdFromToken(headers.get(AUTH_HEADER));
    Context ctx = Context.current().withValue(USER_ID, userId);
    return Contexts.interceptCall(ctx, call, headers, next);
}

// In the service, retrieve from context:
@Override
public Uni<ProfileResponse> getProfile(ProfileRequest request) {
    String userId = USER_ID.get();
    return profileRepo.findByUserId(userId).map(p -> toResponse(p));
}
```

---

## Common Pitfalls

- **Using `@ApplicationScoped` instead of `@GrpcService`** — `@GrpcService` sets the correct gRPC-managed lifecycle; mixing scopes causes interceptors to skip or state to leak between calls
- **Returning `null` from an override** — return `Uni.createFrom().item(response)` even for trivially empty responses; returning `null` causes a `NullPointerException` in the Mutiny pipeline
- **Blocking call on event loop** — calling JDBC or file I/O inside a Mutiny pipeline without `@Blocking` blocks the Vert.x event loop; always annotate blocking methods
- **Not converting domain exceptions to `StatusRuntimeException`** — uncaught exceptions become `Status.UNKNOWN` with no useful message for the client; always map to the correct status code
- **Client streaming not consuming all items** — if `importProducts` returns before consuming the full `Multi<Request>`, the client hangs; always `.collect().asList()` or drain the multi
- **Interceptor order** — multiple interceptors are applied in reverse registration order; use `@Priority` to control ordering
