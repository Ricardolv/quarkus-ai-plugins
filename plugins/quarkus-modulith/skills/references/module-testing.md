# Module Testing — Multi-module Quarkus Projects

Testing a “modulith” is mainly about **keeping boundaries honest**:
- tests for module A shouldn’t depend on module B implementation
- mocks/fakes should replace cross-module adapters
- configuration should be scoped and predictable

## 1) Test the runnable `app` module (end-to-end)

Use `@QuarkusTest` in the `app` module for integration-style tests covering:
- REST/gRPC endpoints
- CDI wiring across modules
- database + messaging integration (Dev Services / Testcontainers)

This is the most realistic test shape, but it does not isolate a single bounded context.

## 2) Test a single module in isolation

There are two practical approaches:

### A) A dedicated `<module>-tests` module (recommended for strict isolation)

Create a test module that depends on:
- `<module>` (implementation) or `<module>-api` + `<module>`
- minimal Quarkus extensions required to boot the module (for example, `quarkus-arc`, `quarkus-junit5`, etc.)

This avoids accidentally pulling in other bounded contexts.

### B) Tests living in the module itself

This can work, but be careful:
- don’t depend on other modules’ implementations
- mock cross-module interfaces from `*-api`

## 3) Mocking cross-module dependencies

Prefer designing modules so external dependencies are injected via public interfaces in `*-api`.

In tests:

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.InjectMock;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;

@QuarkusTest
class OrdersServiceTest {

  @InjectMock
  PaymentsClient paymentsClient;   // interface from payments-api

  @Inject
  OrdersService ordersService;

  @Test
  void testOrderFlow() {
    // stub paymentsClient and verify ordersService behavior
  }
}
```

## 4) Test resources per module (`@QuarkusTestResource`)

If a module needs external infrastructure (DB, broker) but you want to keep the test scoped:
- use `@QuarkusTestResource` for the test class/module
- prefer Dev Services defaults where possible

## 5) Configuration scoping and includes

For multi-module tests, avoid surprises with config sources:

- Keep module test configuration under `src/test/resources/application.properties`
- If you need extra config files, include them explicitly:

```properties
quarkus.config.locations=classpath:orders-test.properties
```

## 6) Continuous testing in multi-module projects

Quarkus continuous testing can run tests from dependency modules too. You can control it with:

```properties
quarkus.test.only-test-application-module=true|false
quarkus.test.include-module-pattern=...
quarkus.test.exclude-module-pattern=...
```

## Common Pitfalls

- CDI beans not discovered from library modules (missing indexing / Jandex in Maven multi-module).
- Accidental coupling: tests in module A pulling module B implementation via transitive deps.
- Blocking work on event loop in tests (same rules as production).
