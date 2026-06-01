# Testing — Quarkus Expert

## Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-junit5</artifactId>
  <scope>test</scope>
</dependency>
<!-- Mockito integration for @InjectMock -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-junit5-mockito</artifactId>
  <scope>test</scope>
</dependency>
<!-- RestAssured for HTTP assertions -->
<dependency>
  <groupId>io.rest-assured</groupId>
  <artifactId>rest-assured</artifactId>
  <scope>test</scope>
</dependency>
```

## @QuarkusTest — Full Integration Tests

`@QuarkusTest` starts the **full Quarkus application** (including Dev Services containers) once per test class. The same application instance is shared across all test methods in the class.

```java
import io.quarkus.test.junit.QuarkusTest;
import org.junit.jupiter.api.Test;

import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.*;

@QuarkusTest
class ProductResourceTest {

    @Test
    void listProductsReturnsEmptyArray() {
        given()
            .when().get("/products")
            .then()
                .statusCode(200)
                .body("$", hasSize(0));
    }

    @Test
    void createProductReturns201() {
        given()
            .contentType("application/json")
            .body("""
                {"name": "Widget", "price": 9.99}
                """)
            .when().post("/products")
            .then()
                .statusCode(201)
                .body("name", equalTo("Widget"))
                .body("price", equalTo(9.99f));
    }
}
```

RestAssured is automatically configured to point to the Quarkus test server port (`%test.quarkus.http.test-port`, default random).

### @TestHTTPEndpoint — Avoid Hardcoding Paths

```java
import io.quarkus.test.common.http.TestHTTPEndpoint;

@QuarkusTest
@TestHTTPEndpoint(ProductResource.class)  // RestAssured base URL = /products
class ProductResourceTest {

    @Test
    void list() {
        given().when().get().then().statusCode(200);   // GET /products
    }

    @Test
    void getById() {
        given().when().get("/42").then().statusCode(404);   // GET /products/42
    }
}
```

## @InjectMock — Replace CDI Beans with Mockito Mocks

```java
import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.mockito.Mockito.*;

@QuarkusTest
class OrderServiceTest {

    @InjectMock
    PaymentGateway paymentGateway;   // replaces the real CDI bean

    @InjectMock
    InventoryService inventoryService;

    @BeforeEach
    void setup() {
        when(inventoryService.isAvailable("WIDGET-1")).thenReturn(true);
        when(paymentGateway.charge(any())).thenReturn(new ChargeResult("ch_123", "succeeded"));
    }

    @Test
    void placeOrderSucceeds() {
        given()
            .contentType("application/json")
            .body("""{"productId":"WIDGET-1","quantity":2}""")
            .when().post("/orders")
            .then()
                .statusCode(201);

        verify(paymentGateway, times(1)).charge(any());
    }
}
```

`@InjectMock` only works with **proxy-scoped beans** (`@ApplicationScoped`, `@RequestScoped`). It does not work with `@Singleton` beans.

## @QuarkusMock — Programmatic Mock Replacement

```java
import io.quarkus.test.junit.QuarkusMock;
import org.junit.jupiter.api.BeforeAll;

@QuarkusTest
class EmailServiceTest {

    @BeforeAll
    static void setup() {
        EmailClient mock = Mockito.mock(EmailClient.class);
        Mockito.when(mock.send(any())).thenReturn(true);
        QuarkusMock.installMockForType(mock, EmailClient.class);
    }
}
```

## @TestProfile — Isolated Config per Test Class

```java
import io.quarkus.test.junit.QuarkusTestProfile;
import io.quarkus.test.junit.TestProfile;
import java.util.Map;
import java.util.Set;

public class SlowPathTestProfile implements QuarkusTestProfile {

    @Override
    public Map<String, String> getConfigOverrides() {
        return Map.of(
            "payment.timeout-ms", "100",         // fast timeout for tests
            "feature.retry.enabled", "false"
        );
    }

    // Extra CDI beans active only in this profile
    @Override
    public Set<Class<?>> getEnabledAlternatives() {
        return Set.of(StubPaymentGateway.class);
    }

    // Custom application.properties file
    @Override
    public String getConfigProfile() {
        return "slow-path-test";   // loads application-slow-path-test.properties
    }
}

@QuarkusTest
@TestProfile(SlowPathTestProfile.class)
class SlowPathTest {
    // uses the profile's config overrides
}
```

Note: each unique `@TestProfile` causes Quarkus to restart the application. Minimize the number of different profiles to keep the test suite fast.

## @ConfigOverride — Per-Test Config Changes (Quarkus 3.x)

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.junit.TestProfile;
import io.smallrye.config.SmallRyeConfig;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;

// For simple per-test config overrides without a full profile,
// use QuarkusTestProfile with getConfigOverrides() OR override via system property:
@QuarkusTest
class FeatureFlagTest {

    @Test
    void featureDisabled() {
        // Use QuarkusTestProfile for config isolation
        // or inject the config and assert current values
    }
}
```

For per-test method config overrides, use `@io.quarkus.test.junit.TestProfile` with method-level granularity or Quarkus `@WithTestResource`.

## @QuarkusTestResource — Lifecycle-Aware Test Resources

Start/stop external services (Wiremock, custom containers) alongside the Quarkus app.

```java
import io.quarkus.test.common.QuarkusTestResource;
import io.quarkus.test.common.QuarkusTestResourceLifecycleManager;
import com.github.tomakehurst.wiremock.WireMockServer;

import java.util.Map;

public class WireMockPaymentResource implements QuarkusTestResourceLifecycleManager {

    private WireMockServer wireMock;

    @Override
    public Map<String, String> start() {
        wireMock = new WireMockServer(8089);
        wireMock.start();
        // Return config overrides applied before the app starts
        return Map.of("payment.gateway-url", "http://localhost:8089");
    }

    @Override
    public void stop() {
        wireMock.stop();
    }
}
```

```java
@QuarkusTest
@QuarkusTestResource(WireMockPaymentResource.class)
class PaymentIntegrationTest {
    // Quarkus starts after WireMock is up; payment.gateway-url points to WireMock
}
```

### @WithTestResource (Quarkus 3.x Alias)

```java
import io.quarkus.test.common.WithTestResource;

@QuarkusTest
@WithTestResource(WireMockPaymentResource.class)   // same as @QuarkusTestResource
class PaymentTest { ... }
```

## @QuarkusIntegrationTest — Packaged Artifact Tests

Runs tests against the **already-packaged** artifact (JAR or native binary). No CDI context available in the test — use HTTP only.

```java
import io.quarkus.test.junit.QuarkusIntegrationTest;

@QuarkusIntegrationTest   // requires mvn package to have run first
class ProductResourceIT {

    @Test
    void healthCheck() {
        given().when().get("/q/health/live").then().statusCode(200);
    }
}
```

Run with: `./mvnw verify` (integration test phase) or `./mvnw verify -Dnative` for native.

## @TestTransaction — Database Rollback per Test

Roll back database changes after each test method, keeping tests isolated:

```java
import io.quarkus.test.TestTransaction;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;

@QuarkusTest
class ProductRepositoryTest {

    @Inject
    ProductRepository repository;

    @Test
    @TestTransaction   // transaction is rolled back after this method
    void saveAndFind() {
        Product p = new Product("Widget", new BigDecimal("9.99"));
        repository.persist(p);
        assertThat(repository.count()).isEqualTo(1L);
    }   // <-- rollback here; next test starts with empty table

    @Test
    @TestTransaction
    void countStartsAtZero() {
        assertThat(repository.count()).isEqualTo(0L);   // previous test was rolled back
    }
}
```

## Reactive Testing — @RunOnVertxContext

For tests that return `Uni` or run on the Vert.x event loop:

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.vertx.RunOnVertxContext;
import io.quarkus.test.vertx.UniAsserter;
import org.junit.jupiter.api.Test;

@QuarkusTest
class ReactiveProductServiceTest {

    @Inject
    ReactiveProductService service;

    @Test
    @RunOnVertxContext   // executes the test on the Vert.x event loop
    void findByIdReactive(UniAsserter asserter) {
        asserter.assertThat(
            () -> service.findById(1L),
            product -> assertThat(product.getName()).isEqualTo("Widget")
        );
    }
}
```

## Testing with @Inject in @QuarkusTest

CDI injection works normally inside `@QuarkusTest` test classes:

```java
@QuarkusTest
class GreetingServiceTest {

    @Inject
    GreetingService greetingService;

    @Test
    void greetReturnsExpectedMessage() {
        String result = greetingService.greet("Alice");
        assertThat(result).isEqualTo("Hello, Alice!");
    }
}
```

## Testing Config with application.properties

Use the `%test` profile to provide test-specific values:

```properties
# src/test/resources/application.properties  (or src/main/resources with %test prefix)
%test.quarkus.datasource.db-kind=postgresql
# Dev Services provides the URL — no need to set quarkus.datasource.jdbc.url in test
%test.quarkus.hibernate-orm.database.generation=drop-and-create
%test.quarkus.hibernate-orm.sql-load-script=test-data/import.sql

%test.greeting.message=Hi
%test.payment.timeout-ms=500
```

## Common Pitfalls

- **Static RestAssured port** — do not hardcode `RestAssured.port = 8080` in `@BeforeAll`; Quarkus assigns a random test port. Use `@TestHTTPEndpoint` or rely on the auto-configured port.
- **`@InjectMock` on `@Singleton` fails** — `@Singleton` beans have no proxy and cannot be replaced by `@InjectMock`. Change the scope to `@ApplicationScoped` for beans you need to mock.
- **Forgetting `@Transactional` on setup methods** — `@BeforeEach` methods that write to the DB need `@Transactional` (or use a service that is already transactional), otherwise the inserts may not be visible.
- **Shared state between tests** — `@QuarkusTest` reuses the application instance. Static fields and DB state persist between test methods unless you use `@TestTransaction` or clean up in `@AfterEach`.
- **Multiple `@TestProfile` classes slow the suite** — each distinct profile causes a full Quarkus restart. Consolidate profiles where possible, or accept the extra startup cost.
- **`@QuarkusIntegrationTest` cannot use `@InjectMock`** — there is no CDI container in integration tests; mocking must be done at the HTTP/network layer (Wiremock, test doubles).
- **`@RunOnVertxContext` test hangs** — ensure the `UniAsserter` parameter is used and all assertions are inside the `asserter` lambda; failing to call `asserter.assertThat(...)` leaves the test waiting indefinitely.
- **Dev Services not starting in tests** — if a connection URL is configured in `application.properties` (even without a `%test` prefix), Dev Services are suppressed. Add a `%test` profile override or remove the URL.
