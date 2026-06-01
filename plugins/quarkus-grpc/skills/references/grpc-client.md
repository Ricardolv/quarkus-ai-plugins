# gRPC Client — Quarkus gRPC

## @GrpcClient Injection

Inject a client stub with `@GrpcClient`. The **client name** is used to look up configuration under `quarkus.grpc.clients.<client-name>.*`.

If you don’t provide an explicit name, Quarkus derives it from the **injection point name** (field/parameter name).

```java
import io.quarkus.grpc.GrpcClient;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class GreeterCaller {

    @GrpcClient("greeter")
    MutinyGreeterGrpc.MutinyGreeterStub mutinyClient;

    @GrpcClient("greeter")
    GreeterGrpc.GreeterBlockingStub blockingClient;
}
```

## Client Configuration (host/port/plaintext)

```properties
# application.properties
quarkus.grpc.clients.greeter.host=localhost
quarkus.grpc.clients.greeter.port=9000
quarkus.grpc.clients.greeter.plain-text=true
```

Notes:
- `plain-text=true` is the default unless SSL/TLS is configured.
- In production, prefer `plain-text=false` with proper TLS configuration (see `tls-and-security.md`).

## Deadlines (timeouts)

You can set a **default deadline** for all calls made through a given client:

```properties
quarkus.grpc.clients.greeter.deadline=2s
```

Or set it **per call** on the stub:

```java
import java.util.concurrent.TimeUnit;

HelloReply reply = mutinyClient
    .withDeadlineAfter(2, TimeUnit.SECONDS)
    .sayHello(HelloRequest.newBuilder().setName("World").build())
    .await().indefinitely();
```

Use deadlines to avoid “hanging” RPCs and to surface `DEADLINE_EXCEEDED` deterministically.

## Blocking vs Mutiny Stubs

- **Prefer `MutinyXxxStub`** for reactive code paths and to keep the event loop unblocked.
- Use **`XxxBlockingStub`** only in non-reactive code paths, or explicitly offload work to a worker thread pool.

If you must call a blocking stub from reactive code:

```java
import io.smallrye.mutiny.Uni;
import io.smallrye.mutiny.infrastructure.Infrastructure;

Uni<HelloReply> reply = Uni.createFrom().item(() ->
        blockingClient.sayHello(HelloRequest.newBuilder().setName("World").build())
    )
    .runSubscriptionOn(Infrastructure.getDefaultWorkerPool());
```

## Using TLS

To use TLS/mTLS on the client:
- Set `quarkus.grpc.clients.<name>.plain-text=false`
- Configure trust (and optionally client certs)

See **`tls-and-security.md`** for concrete configuration examples.

## Troubleshooting

- **Client can’t connect**: verify `host`, `port`, and whether the server is using a separate server (`quarkus.grpc.server.use-separate-server=true`) or shared port.
- **UNAVAILABLE**: often a wrong host/port, wrong plaintext vs TLS, or a proxy/ingress not supporting HTTP/2.
- **DEADLINE_EXCEEDED**: increase the deadline or optimize server-side work; confirm you didn’t accidentally set a global deadline too low.
