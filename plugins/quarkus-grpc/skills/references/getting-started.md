# Getting Started — Quarkus gRPC

## Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-grpc</artifactId>
</dependency>
```

With the Quarkus Maven/Gradle build plugins, `.proto` files placed under `src/main/proto/` are compiled at build time and gRPC stubs are generated automatically. In the common case, you don’t need to add a separate `protoc` plugin configuration.

## Proto File Location

Place all `.proto` files under:
```
src/main/proto/
```

Proto files are compiled at build time and regenerated on each build. Generated sources land under the build output’s generated sources folders (for Maven: under `target/generated-sources/`).

## Minimal Proto File

```protobuf
syntax = "proto3";

// Required — controls the Java package of generated classes
option java_package = "com.example.grpc";
option java_outer_classname = "HelloProto";
// Optional — one class per message (avoids outer class nesting)
option java_multiple_files = true;

package hello;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

## Generated Stub Types

From the `Greeter` service above, Quarkus generates:

| Class | Use |
|---|---|
| `MutinyGreeterGrpc.MutinyGreeterImplBase` | Server — extend this to implement the service |
| `MutinyGreeterGrpc.MutinyGreeterStub` | Client — Mutiny-reactive stub for non-blocking calls |
| `GreeterGrpc.GreeterBlockingStub` | Client — synchronous/blocking stub |
| `GreeterGrpc.GreeterFutureStub` | Client — Guava ListenableFuture (rarely needed in Quarkus) |

Always prefer `MutinyGreeterStub` on the client side in reactive code paths.

## Minimal Server Implementation

```java
import io.quarkus.grpc.GrpcService;
import io.smallrye.mutiny.Uni;

@GrpcService
public class GreeterService extends MutinyGreeterGrpc.MutinyGreeterImplBase {

    @Override
    public Uni<HelloReply> sayHello(HelloRequest request) {
        return Uni.createFrom().item(
            HelloReply.newBuilder()
                .setMessage("Hello, " + request.getName() + "!")
                .build()
        );
    }
}
```

`@GrpcService` is the only annotation needed — it registers the bean with the gRPC server and handles lifecycle.

## Default Server Port

The gRPC server listens on port **9000** by default (separate from the HTTP server on 8080):

```properties
quarkus.grpc.server.port=9000
# HTTP/2 cleartext (no TLS) — fine for dev/test
quarkus.grpc.server.plain-text=true
```

## Running Two Servers (gRPC + HTTP)

By default Quarkus starts both:
- HTTP server on `:8080` (REST, health, metrics)
- gRPC server on `:9000`

Use a single server (gRPC over HTTP/2 on the same port) with:

```properties
quarkus.grpc.server.use-separate-server=false
# Now gRPC is available on :8080 alongside REST
```

## Maven Build Configuration (only if you need customization)

```xml
<plugin>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-maven-plugin</artifactId>
  <!-- Default src/main/proto is handled by Quarkus code generation -->
</plugin>
```

For additional proto source directories:

```xml
<plugin>
  <groupId>org.xolstice.maven.plugins</groupId>
  <artifactId>protobuf-maven-plugin</artifactId>
  <configuration>
    <protoSourceRoot>${project.basedir}/src/main/proto</protoSourceRoot>
    <additionalProtoPathElements>
      <additionalProtoPathElement>${project.basedir}/src/main/proto/shared</additionalProtoPathElement>
    </additionalProtoPathElements>
  </configuration>
</plugin>
```

## Testing a gRPC Service

```java
import io.quarkus.grpc.GrpcClient;
import io.quarkus.test.junit.QuarkusTest;
import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;

@QuarkusTest
class GreeterServiceTest {

    @GrpcClient("greeter")          // injects a test client pointing at the test server
    MutinyGreeterGrpc.MutinyGreeterStub client;

    @Test
    void sayHelloReturnsGreeting() {
        HelloReply reply = client.sayHello(
            HelloRequest.newBuilder().setName("World").build()
        ).await().indefinitely();

        assertThat(reply.getMessage()).isEqualTo("Hello, World!");
    }
}
```

```properties
# application.properties (test profile)
%test.quarkus.grpc.clients.greeter.host=localhost
%test.quarkus.grpc.clients.greeter.port=${quarkus.grpc.server.test-port:9000}
```

## Common Pitfalls

- **`option java_package` missing** — stubs land in the default package; always set it explicitly
- **Proto file not in `src/main/proto/`** — Quarkus only scans this directory by default; add extra paths via plugin config
- **`MutinyXxxImplBase` not found** — the generated class name is `Mutiny` + service name + `Grpc.Mutiny` + service name + `ImplBase`; check your build output under `target/generated-sources/` for exact names
- **Running `./mvnw compile` is needed** — IDE may not resolve generated classes until the project is compiled; run `./mvnw quarkus:dev` to trigger code gen
- **Port 9000 conflict** — if another service is on 9000 in dev, override with `quarkus.grpc.server.port=9001`
- **Separate server vs single server** — `use-separate-server=false` is required when deploying behind a single ingress/proxy that forwards both HTTP and gRPC traffic
