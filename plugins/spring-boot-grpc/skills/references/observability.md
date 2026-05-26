# Observability Reference

Reference: Spring Boot 4 — Spring gRPC
Source: https://docs.spring.io/spring-grpc/reference/getting-started.html

## Metrics

Spring gRPC auto-configures Micrometer metrics through `grpc-java`'s built-in metrics support. The following metrics are available via Actuator:

- `grpc.server.calls.started` — gRPC server calls started
- `grpc.server.calls.sent_total` — Messages sent
- `grpc.server.calls.received_total` — Messages received
- `grpc.client.calls.*` — Client-side equivalents

## Prometheus

Expose gRPC metrics to Prometheus via the Actuator Prometheus endpoint:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,prometheus
```

gRPC metrics appear under `grpc_*` prefixes at `/actuator/prometheus`.

## Health Checks

The gRPC health check service (`grpc.health.v1.Health`) is auto-configured when:

```yaml
spring:
  grpc:
    server:
      health:
        enabled: true
```

- Responds with `SERVING` per service name
- Integrates with the Spring Boot Actuator health endpoint
- Clients can use health checking for connection management
- Health status reflects the server's overall readiness

## Tracing

Integration with Micrometer Tracing:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
```

gRPC calls propagate trace context through gRPC metadata. The tracing interceptor is automatically configured when Micrometer Tracing is on the classpath.

```yaml
management:
  tracing:
    sampling:
      probability: 0.1
```

For OpenTelemetry-native gRPC tracing:

```xml
<dependency>
    <groupId>io.grpc</groupId>
    <artifactId>grpc-opentelemetry</artifactId>
</dependency>
```

This enables the `grpc-java` OpenTelemetry plugin for full trace propagation across gRPC boundaries.

## Logging

gRPC uses `io.grpc` as its logger. Enable debug logging:

```yaml
logging:
  level:
    io.grpc: DEBUG
    org.springframework.grpc: DEBUG
```

For structured gRPC logging in production, implement a server interceptor:

```java
@GrpcServerInterceptor
public class LoggingInterceptor implements ServerInterceptor {

    private static final Logger log = LoggerFactory.getLogger(LoggingInterceptor.class);

    @Override
    public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(
            ServerCall<ReqT, RespT> call, Metadata headers,
            ServerCallHandler<ReqT, RespT> next) {

        String method = call.getMethodDescriptor().getFullMethodName();
        log.info("gRPC call: {}", method);
        long start = System.nanoTime();

        ServerCall<ReqT, RespT> wrapped = new ForwardingServerCall.SimpleForwardingServerCall<>(call) {
            @Override
            public void close(Status status, Metadata trailers) {
                log.info("gRPC completed: {} {} ({} ms)",
                    method, status.getCode(),
                    TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start));
                super.close(status, trailers);
            }
        };

        return next.startCall(wrapped, headers);
    }
}
```
