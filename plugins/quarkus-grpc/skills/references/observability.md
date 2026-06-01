# Observability — Quarkus gRPC

## Health Check (grpc.health.v1)

Quarkus exposes the standard **gRPC Health Checking Protocol** service:
- Service: `grpc.health.v1.Health`
- Methods: `Check` (unary) and `Watch` (server streaming)

Clients can query:
- a specific service’s health (by passing its fully-qualified name), or
- the overall gRPC server health (by omitting the service name).

If you add `quarkus-smallrye-health`, Quarkus also contributes a gRPC readiness check to the HTTP health endpoint:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-smallrye-health</artifactId>
</dependency>
```

Then:
- HTTP health endpoint: `/q/health` (and `/q/health/ready`)

## Reflection Service (grpcurl support)

Quarkus supports the gRPC reflection service, which is extremely useful for tools like `grpcurl`.

- Enabled by default in **dev** mode.
- In **test/prod**, enable explicitly:

```properties
quarkus.grpc.server.enable-reflection-service=true
```

To add the reflection extension explicitly:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-grpc-reflection</artifactId>
</dependency>
```

## grpcurl Quick Commands

List available services (plaintext dev default):

```bash
grpcurl --plaintext localhost:9000 list
```

Invoke a unary call:

```bash
grpcurl --plaintext \
  -d '{"name":"World"}' \
  localhost:9000 hello.Greeter/SayHello
```

With TLS/mTLS, provide CA/client keys as needed (see `tls-and-security.md`).

## Metrics (Micrometer)

For Prometheus-format metrics endpoints:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-micrometer-registry-prometheus</artifactId>
</dependency>
```

Then:
- Metrics endpoint: `/q/metrics` (Prometheus scrape target)

If you need gRPC-specific metrics beyond the defaults, use:
- **server/client interceptors** to record counters/timers per method/status, or
- OpenTelemetry metrics (see below) if you already collect telemetry that way.

## Tracing (OpenTelemetry)

To enable distributed tracing export:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-opentelemetry</artifactId>
</dependency>
```

Typical configuration:

```properties
quarkus.otel.exporter.otlp.endpoint=${OTEL_EXPORTER_OTLP_ENDPOINT}
quarkus.otel.exporter.otlp.headers=${OTEL_EXPORTER_OTLP_HEADERS:}
quarkus.otel.service.name=my-service
```

Depending on transport and instrumentation, gRPC calls can be traced automatically; for richer domain tags or to ensure coverage, add a server interceptor to:
- add correlation IDs (from metadata)
- attach method/service attributes
- record error status codes and descriptions

## Production Readiness Notes

- If you rely on Kubernetes gRPC probes, consider the Quarkus Kubernetes guide settings (e.g., enabling gRPC probe actions) alongside `quarkus-smallrye-health`.
- Reflection is useful operationally but may be a security concern in prod; enable it intentionally and restrict network access accordingly.
