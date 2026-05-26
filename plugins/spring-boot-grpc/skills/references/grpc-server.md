# gRPC Server Reference

Reference: Spring Boot 4 — Spring gRPC
Source: https://docs.spring.io/spring-grpc/reference/server.html

## @GrpcService

Mark a service implementation with `@GrpcService` to register it with the gRPC server:

```java
import org.springframework.grpc.server.service.GrpcService;

@GrpcService
public class GreetingServiceImpl extends GreetingServiceGrpc.GreetingServiceImplBase {

    @Override
    public void greet(GreetRequest request, StreamObserver<GreetResponse> responseObserver) {
        String message = "Hello, " + request.getName() + "!";
        responseObserver.onNext(GreetResponse.newBuilder().setMessage(message).build());
        responseObserver.onCompleted();
    }
}
```

- The class must extend the generated `ImplBase` class
- Spring manages the lifecycle; constructor injection works normally
- Multiple `@GrpcService` beans are aggregated into the same server

## Streaming RPCs

### Server Streaming

```java
@Override
public void listItems(ListItemsRequest request, StreamObserver<ListItemsResponse> responseObserver) {
    for (int i = 0; i < request.getCount(); i++) {
        responseObserver.onNext(ListItemsResponse.newBuilder()
            .setItem("Item " + i).build());
    }
    responseObserver.onCompleted();
}
```

### Client Streaming

```java
@Override
public StreamObserver<UploadRequest> upload(StreamObserver<UploadResponse> responseObserver) {
    return new StreamObserver<>() {
        int total = 0;

        @Override
        public void onNext(UploadRequest value) {
            total += value.getData().size();
        }

        @Override
        public void onError(Throwable t) {
            // handle client error
        }

        @Override
        public void onCompleted() {
            responseObserver.onNext(UploadResponse.newBuilder().setSize(total).build());
            responseObserver.onCompleted();
        }
    };
}
```

### Bidirectional Streaming

```java
@Override
public StreamObserver<ChatMessage> chat(StreamObserver<ChatMessage> responseObserver) {
    return new StreamObserver<>() {
        @Override
        public void onNext(ChatMessage value) {
            responseObserver.onNext(ChatMessage.newBuilder()
                .setText("Echo: " + value.getText()).build());
        }

        @Override
        public void onError(Throwable t) { /* handle error */ }

        @Override
        public void onCompleted() {
            responseObserver.onCompleted();
        }
    };
}
```

## Server Transport Types

### Netty (default)

The default transport uses `grpc-netty`. Configure via:

```yaml
spring:
  grpc:
    server:
      port: 9090
```

Netty transport supports all gRPC features including streaming and TLS.

### Servlet

For deploying behind a Servlet container (embedded Tomcat, Jetty, Undertow):

```yaml
spring:
  grpc:
    server:
      servlet:
        enabled: true
```

- gRPC runs as a servlet mapped to `/grpc` by default
- Requires `spring-grpc-server-spring-boot-starter`
- Supports all gRPC features
- Shares port 8080 with the web application

### InProcess

For testing and inter-process communication within the same JVM:

```yaml
spring:
  grpc:
    server:
      in-process:
        name: mytest
```

- No network overhead
- No port needed
- Ideal for integration tests with `@AutoConfigureInProcessTransport`

## Server Interceptors

Interceptors wrap every gRPC request to the server:

```java
import io.grpc.ServerInterceptor;
import org.springframework.core.annotation.Order;
import org.springframework.grpc.server.GrpcServerInterceptor;

@Order(1)
@GrpcServerInterceptor
public class LoggingInterceptor implements ServerInterceptor {

    @Override
    public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(
            ServerCall<ReqT, RespT> call, Metadata headers,
            ServerCallHandler<ReqT, RespT> next) {

        System.out.println("gRPC call: " + call.getMethodDescriptor().getFullMethodName());
        return next.startCall(call, headers);
    }
}
```

Chain multiple interceptors with `@Order`. Interceptors apply to all `@GrpcService` beans.

## Exception Handling

Use `@GrpcAdvice` for centralized exception handling:

```java
import org.springframework.grpc.server.exception.GrpcAdvice;
import org.springframework.grpc.server.exception.GrpcExceptionHandler;

@GrpcAdvice
public class GrpcExceptionAdvice {

    @GrpcExceptionHandler(IllegalArgumentException.class)
    public StatusRuntimeException handleIllegalArg(IllegalArgumentException ex) {
        return Status.INVALID_ARGUMENT
            .withDescription(ex.getMessage())
            .asRuntimeException();
    }
}
```

Unhandled exceptions return `Status.INTERNAL` by default.

## SSL/TLS

```yaml
spring:
  grpc:
    server:
      ssl:
        enabled: true
        cert-chain: classpath:server.crt
        private-key: classpath:server.pem
        # private-key-password: changeit
```

- PEM-format certificate chain and private key
- Use `private-key-password` if the key is encrypted
- Without SSL/TLS, gRPC sends data in cleartext
- For mutual TLS, configure trust materials on the client side

## Spring Security Integration

Spring Security filters apply to gRPC requests when using Servlet transport. For Netty transport, use gRPC interceptors for authentication/authorization.

```java
@GrpcServerInterceptor
public class AuthInterceptor implements ServerInterceptor {

    private final JwtDecoder jwtDecoder;

    public AuthInterceptor(JwtDecoder jwtDecoder) {
        this.jwtDecoder = jwtDecoder;
    }

    @Override
    public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(
            ServerCall<ReqT, RespT> call, Metadata headers,
            ServerCallHandler<ReqT, RespT> next) {

        String token = headers.get(Metadata.Key.of("authorization", Metadata.ASCII_STRING_MARSHALLER));
        // validate token...
        return next.startCall(call, headers);
    }
}
```

## Health Checks

Spring gRPC exposes the standard gRPC Health Checking Protocol:

```yaml
spring:
  grpc:
    server:
      health:
        enabled: true
```

- Implements `grpc.health.v1.Health`
- Responds with `SERVING` when the server is healthy
- Integrates with Spring Boot Actuator health indicators

## Reflection

```yaml
spring:
  grpc:
    server:
      reflection:
        enabled: true
```

Enables `grpc.reflection.v1.ServerReflection` for tools like `grpcurl`. **Do not enable in production** unless protected by authentication.

## Server Configuration Properties

```yaml
spring:
  grpc:
    server:
      port: 9090                          # gRPC server port (default 9090)
      servlet:
        enabled: false                    # enable Servlet transport
      in-process:
        name:                             # InProcess server name
      ssl:
        enabled: false                    # enable TLS
        cert-chain:                       # PEM cert chain path
        private-key:                      # PEM private key path
        private-key-password:             # optional key passphrase
      health:
        enabled: true                     # health check service
      reflection:
        enabled: false                    # reflection service
      max-inbound-message-size: 4MB       # max incoming message
      max-inbound-metadata-size: 8KB      # max incoming metadata
```
