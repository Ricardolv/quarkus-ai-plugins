---
name: quarkus-grpc
description: >
  Expert guidance for implementing and consuming gRPC services in Quarkus 3.36.0 using the `quarkus-grpc` extension.
  Use when defining `.proto` schemas, generating stubs, implementing servers with `@GrpcService`,
  injecting clients with `@GrpcClient`, handling unary + streaming RPCs, writing interceptors,
  configuring TLS/mTLS, enabling health checks and reflection, or adding Micrometer/OpenTelemetry observability.
---

# Quarkus gRPC Expert

## Overview

Expert guidance for **Quarkus 3.36.0** gRPC service development using the `quarkus-grpc` extension (backed by `io.grpc` with Mutiny stubs). Quarkus generates reactive (Mutiny) and blocking stubs from `.proto` files at build time and wires them as CDI beans.

**Extension:** `io.quarkus:quarkus-grpc`

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-grpc</artifactId>
</dependency>
```

**Key Capabilities:**
- Proto-first workflow (`src/main/proto/*.proto`) with generated stubs
- gRPC server implementation with `@GrpcService` using Mutiny stubs
- Client injection with `@GrpcClient` (Mutiny stub and blocking stub)
- Unary, server-streaming, client-streaming, and bidirectional streaming RPCs
- Server/client interceptors and request metadata (headers)
- TLS and mutual TLS (mTLS), including TLS registry integration
- Health checks (`grpc.health.v1.Health`) and reflection service
- Basic observability patterns (health, reflection, metrics endpoints, tracing)

## When to Use

**Server implementation:**
- "Implement a gRPC service in Quarkus with `@GrpcService`"
- "Add server-streaming / bidi streaming RPCs"
- "Return gRPC errors with `StatusRuntimeException`"

**Client usage:**
- "Inject a gRPC client with `@GrpcClient`"
- "Configure host/port, plaintext vs TLS"
- "Set a deadline / timeout for a client call"

**Security & transport:**
- "Enable TLS/mTLS on the gRPC server"
- "Configure a client trust store / client certificate"
- "Add auth via server interceptors and metadata headers"

**Operations:**
- "Expose/verify gRPC health check"
- "Enable reflection for grpcurl"
- "Add metrics/tracing around gRPC calls"

## Getting Started (Quick Path)

```xml
<!-- pom.xml -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-grpc</artifactId>
</dependency>
```

Place proto files at `src/main/proto/*.proto`. Quarkus generates stubs at build time.

```protobuf
// src/main/proto/hello.proto
syntax = "proto3";
option java_package = "com.example.grpc";
option java_outer_classname = "HelloProto";
option java_multiple_files = true;

package hello;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest { string name = 1; }
message HelloReply   { string message = 1; }
```

```java
@GrpcService
public class GreeterService extends MutinyGreeterGrpc.MutinyGreeterImplBase {

    @Override
    public Uni<HelloReply> sayHello(HelloRequest request) {
        return Uni.createFrom().item(
            HelloReply.newBuilder()
                .setMessage("Hello " + request.getName())
                .build()
        );
    }
}
```

## Instructions

### 1. Classify the Request

- **Proto & build setup** — schema design, generated stubs, build integration
- **Server implementation** — `@GrpcService`, streaming patterns, status/error mapping
- **Client usage** — `@GrpcClient`, configuration keys, deadlines/timeouts
- **Interceptors & metadata** — auth, logging, correlation IDs, context propagation
- **TLS/mTLS** — server/client certificates, trust, TLS registry integration
- **Health & reflection** — `grpc.health.v1.Health`, reflection enablement
- **Observability** — metrics endpoints, tracing, troubleshooting with grpcurl

### 2. Load Relevant Reference Files

- **Proto setup, build basics, stub types** → `./references/getting-started.md`
- **Server implementation & streaming** → `./references/grpc-server.md`
- **Client injection & config** → `./references/grpc-client.md`
- **TLS/mTLS** → `./references/tls-and-security.md`
- **Health, reflection, metrics/tracing** → `./references/observability.md`

### 3. Apply Quarkus gRPC Best Practices

- Prefer **Mutiny stubs** (`MutinyXxxGrpc.*`) for reactive code paths.
- Unary RPCs return `Uni<Response>`. Streaming RPCs use `Multi`:
  - **Server streaming**: `Multi<Response> method(Request req)`
  - **Client streaming**: `Uni<Response> method(Multi<Request> reqs)`
  - **Bidi streaming**: `Multi<Response> method(Multi<Request> reqs)`
- Don’t call a **blocking stub** inside a Mutiny chain unless you offload work to a worker pool.
- Map domain errors to `StatusRuntimeException` with a useful status and description.

### 4. Validate Before Returning

- Ensure proto-generated types exist (run `./mvnw compile` / `./gradlew build` if IDE can’t resolve them yet).
- Verify `@GrpcClient("<name>")` matches `quarkus.grpc.clients.<name>.*` properties.
- Confirm plaintext vs TLS properties match the environment (dev/test/prod).
- For timeouts, prefer deadlines (`quarkus.grpc.clients.<name>.deadline` or per-call deadline).

## Anti-Patterns to Avoid

- Using `@ApplicationScoped` on a gRPC service — use `@GrpcService` only (it implies the correct scope)
- Calling `blockingStub.method()` inside a `Uni.chain()` or `Multi.onItem()` without offloading to a worker thread
- Missing `option java_package` in proto — causes stubs in the default package
- Forgetting the same proto generates both server and client stubs — don’t add extra grpc-java wiring unless you have a specific reason
- Using the wrong stub type: `MutinyStub` for reactive pipelines, `BlockingStub` only for non-reactive code paths

## References

- **[getting-started.md](./references/getting-started.md)** — extension setup, proto basics, generated stub types, ports, build integration
- **[grpc-server.md](./references/grpc-server.md)** — `@GrpcService`, streaming patterns, interceptors, status/error mapping
- **[grpc-client.md](./references/grpc-client.md)** — `@GrpcClient`, client configuration, deadlines, TLS basics
- **[tls-and-security.md](./references/tls-and-security.md)** — TLS/mTLS, server and client configuration, TLS registry integration
- **[observability.md](./references/observability.md)** — health protocol, reflection service, readiness probes, metrics/tracing pointers

## Related Skills

- **quarkus-rest** — REST/HTTP endpoints alongside gRPC
- **quarkus-security** — auth patterns (OIDC/JWT) that can feed gRPC interceptors
- **quarkus-expert** — CDI, configuration, Dev Services, native build guidance
