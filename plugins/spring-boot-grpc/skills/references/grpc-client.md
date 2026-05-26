# gRPC Client Reference

Reference: Spring Boot 4 — Spring gRPC
Source: https://docs.spring.io/spring-grpc/reference/client.html

## @GrpcClient

Inject a gRPC client stub into any Spring bean:

```java
import org.springframework.grpc.client.GrpcClient;

@Service
public class GreetingClient {

    @GrpcClient("greet")
    private GreetingServiceGrpc.GreetingServiceBlockingStub blockingStub;

    public String greet(String name) {
        GreetResponse response = blockingStub.greet(
            GreetRequest.newBuilder().setName(name).build());
        return response.getMessage();
    }
}
```

The `@GrpcClient("greet")` value references a named channel defined in configuration.

## Stub Variants

### Blocking Stub

```java
@GrpcClient("greet")
private GreetingServiceGrpc.GreetingServiceBlockingStub stub;
```
Synchronous, blocking calls. The simplest to use. Throws `StatusRuntimeException` on error.

### Reactive Stub

```java
@GrpcClient("greet")
private GreetingServiceGrpc.GreetingServiceReactorStub stub;
```
Returns Reactor `Mono`/`Flux`:

```java
public Mono<String> greetReactive(String name) {
    return stub.greet(Mono.just(
        GreetRequest.newBuilder().setName(name).build()))
        .map(GreetResponse::getMessage);
}
```

Requires `reactor-core` on the classpath (auto-configured by the starter).

### ListenableFuture Stub

```java
@GrpcClient("greet")
private GreetingServiceGrpc.GreetingServiceFutureStub stub;
```
Returns `com.google.common.util.concurrent.ListenableFuture`:

```java
public ListenableFuture<GreetResponse> greetFuture(String name) {
    return stub.greet(GreetRequest.newBuilder().setName(name).build());
}
```

## Client Configuration

```yaml
spring:
  grpc:
    client:
      greet:                              # matches @GrpcClient("greet")
        address: static://localhost:9090
        negotiation-type: TLS
      other-service:
        address: dns://service-discovery:8080
        default-load-balancing-policy: round_robin
```

### Address Formats

| Scheme | Example | Description |
|--------|---------|-------------|
| `static://` | `static://localhost:9090` | Single fixed address |
| `dns://` | `dns://service-discovery:8080` | DNS-based resolution |
| `in-process://` | `in-process://mytest` | InProcess transport (testing) |

### Target Resolution

Use `spring.grpc.client.<name>.target` for a full gRPC target string:

```yaml
spring:
  grpc:
    client:
      greet:
        target: localhost:9090
```

Equivalent to `address: static://localhost:9090`.

## Client Interceptors

```java
import io.grpc.ClientInterceptor;
import org.springframework.grpc.client.GrpcClientInterceptor;

@GrpcClientInterceptor(channelNames = "greet")
public class LoggingClientInterceptor implements ClientInterceptor {

    @Override
    public <ReqT, RespT> ClientCall<ReqT, RespT> interceptCall(
            MethodDescriptor<ReqT, RespT> method,
            CallOptions callOptions, Channel next) {

        System.out.println("Client calling: " + method.getFullMethodName());
        return next.newCall(method, callOptions);
    }
}
```

Use `channelNames` to limit interceptor to specific channels, or omit it for all channels.

## SSL/TLS for Clients

```yaml
spring:
  grpc:
    client:
      greet:
        negotiation-type: TLS
        ssl:
          trust-cert: classpath:ca.crt
          # client-cert: classpath:client.crt     # mTLS
          # client-key: classpath:client.pem       # mTLS
```

- `negotiation-type: TLS` enables TLS
- `PLAINTEXT` (default) sends unencrypted data
- For mTLS, provide `client-cert` and `client-key`

## Load Balancing

```yaml
spring:
  grpc:
    client:
      greet:
        address: dns://my-service:9090
        default-load-balancing-policy: round_robin
```

Built-in policies: `pick_first` (default), `round_robin`. Custom policies can be configured.

## Client Configuration Properties

```yaml
spring:
  grpc:
    client:
      <name>:                               # arbitrary name matching @GrpcClient
        address:                            # URI for the channel
        target:                             # full gRPC target string
        negotiation-type: PLAINTEXT         # PLAINTEXT or TLS
        default-load-balancing-policy:      # pick_first, round_robin, etc.
        ssl:
          trust-cert:                       # CA cert for TLS
          client-cert:                      # client cert for mTLS
          client-key:                       # client key for mTLS
```
