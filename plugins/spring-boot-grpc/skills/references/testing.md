# Testing Reference

Reference: Spring Boot 4 — Spring gRPC
Source: https://docs.spring.io/spring-grpc/reference/getting-started.html

## InProcess Transport Testing

The recommended approach for testing gRPC services is using InProcess transport, which avoids network overhead and simplifies test setup.

### Auto-Configuration

```java
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.grpc.test.AutoConfigureInProcessTransport;

@SpringBootTest
@AutoConfigureInProcessTransport
class GreetingServiceTest {

    // test methods...
}
```

`@AutoConfigureInProcessTransport` configures an InProcess server and client channel. The server's `@GrpcService` beans are auto-discovered.

### Testing with a Client

```java
@SpringBootTest
@AutoConfigureInProcessTransport
class GreetingServiceTest {

    @GrpcClient("test")
    private GreetingServiceGrpc.GreetingServiceBlockingStub blockingStub;

    @Test
    void shouldGreet() {
        GreetResponse response = blockingStub.greet(
            GreetRequest.newBuilder().setName("World").build());
        assertThat(response.getMessage()).isEqualTo("Hello, World!");
    }
}
```

The `@GrpcClient("test")` client connects to the InProcess server automatically. The channel name matches the InProcess server name.

### Manual Channel Creation

For more control:

```java
import io.grpc.ManagedChannel;
import io.grpc.inprocess.InProcessChannelBuilder;
import io.grpc.inprocess.InProcessServerBuilder;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;

class GreetingServiceManualTest {

    private ManagedChannel channel;
    private GreetingServiceGrpc.GreetingServiceBlockingStub stub;

    @BeforeEach
    void setUp() {
        String serverName = InProcessServerBuilder.generateName();
        channel = InProcessChannelBuilder.forName(serverName).build();
        stub = GreetingServiceGrpc.newBlockingStub(channel);
    }

    @AfterEach
    void tearDown() {
        channel.shutdown();
    }
}
```

## Server Interceptor Testing

Test interceptors in isolation with a gRPC test server:

```java
import io.grpc.ServerInterceptors;
import io.grpc.inprocess.InProcessChannelBuilder;
import io.grpc.inprocess.InProcessServerBuilder;
import io.grpc.testing.GrpcCleanupRule;
import org.junit.Rule;
import org.junit.Test;

public class AuthInterceptorTest {

    @Rule
    public GrpcCleanupRule grpcCleanup = new GrpcCleanupRule();

    @Test
    void shouldRejectMissingAuth() throws Exception {
        String serverName = InProcessServerBuilder.generateName();

        grpcCleanup.register(InProcessServerBuilder.forName(serverName)
            .intercept(new AuthInterceptor())
            .addService(new GreetingServiceImpl())
            .directExecutor()
            .build()
            .start());

        GreetingServiceGrpc.GreetingServiceBlockingStub stub =
            GreetingServiceGrpc.newBlockingStub(
                grpcCleanup.register(InProcessChannelBuilder.forName(serverName).build()));

        assertThatThrownBy(() -> stub.greet(GreetRequest.newBuilder().setName("test").build()))
            .isInstanceOf(StatusRuntimeException.class)
            .hasMessageContaining("UNAUTHENTICATED");
    }
}
```

## Testing Client Interceptors

```java
@Test
void clientInterceptorShouldLogCalls() {
    String serverName = InProcessServerBuilder.generateName();

    grpcCleanup.register(InProcessServerBuilder.forName(serverName)
        .addService(new GreetingServiceImpl())
        .directExecutor()
        .build()
        .start());

    GreetingServiceGrpc.GreetingServiceBlockingStub stub =
        GreetingServiceGrpc.newBlockingStub(
            grpcCleanup.register(InProcessChannelBuilder.forName(serverName)
                .intercept(new LoggingClientInterceptor())
                .build()));

    GreetResponse response = stub.greet(GreetRequest.newBuilder().setName("test").build());
    assertThat(response.getMessage()).isEqualTo("Hello, test!");
}
```

## Integration Testing with Spring Boot

```java
@SpringBootTest
@AutoConfigureInProcessTransport
@AutoConfigureMockMvc
class GrpcIntegrationTest {

    @GrpcClient("test")
    private GreetingServiceGrpc.GreetingServiceBlockingStub grpcClient;

    @Autowired
    private MockMvc mockMvc;

    @Test
    void grpcAndRestTogether() {
        // gRPC call
        GreetResponse response = grpcClient.greet(
            GreetRequest.newBuilder().setName("test").build());
        assertThat(response.getMessage()).isEqualTo("Hello, test!");

        // REST call (if running on Servlet transport)
        // mockMvc...
    }
}
```

## Key Testing Tips

- Use `directExecutor()` to avoid thread management overhead in unit tests
- InProcess transport requires both server and client to reference the same server name
- `@AutoConfigureInProcessTransport` handles configuration automatically
- Test exception scenarios by throwing `StatusRuntimeException` from mocks
- For streaming tests, use `StreamObserver` mocks with Mockito `ArgumentCaptor`
