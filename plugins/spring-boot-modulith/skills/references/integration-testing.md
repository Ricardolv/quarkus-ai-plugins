# Integration Testing Reference

Reference: Spring Modulith 2.0.6 — Integration Testing Application Modules
Source: https://docs.spring.io/spring-modulith/reference/testing.html

## @ApplicationModuleTest

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-starter-test</artifactId>
  <scope>test</scope>
</dependency>
```

```java
package example.order;

@ApplicationModuleTest
class OrderIntegrationTests {
    // bootstraps only the order module
}
```

Log output:
```
… - Bootstrapping @ApplicationModuleTest for example.order in mode STANDALONE
… - ## example.order ##
… - > Logical name: order
… - > Base package: example.order
… - > Direct module dependencies: none
… - > Spring beans:
… -       + ….OrderManagement
… -       + ….internal.OrderInternal
… - Re-configuring auto-configuration and entity scan packages to: example.order.
```

## Bootstrap Modes

| Mode | Description |
|---|---|
| `STANDALONE` (default) | Only the current module |
| `DIRECT_DEPENDENCIES` | Current module + its direct dependencies |
| `ALL_DEPENDENCIES` | Current module + full dependency tree |

```java
@ApplicationModuleTest(mode = BootstrapMode.ALL_DEPENDENCIES)
class OrderIntegrationTests { }
```

### When to Use Each Mode

| Mode | Use Case |
|---|---|
| `STANDALONE` | Testing module logic in isolation; mock external dependencies |
| `DIRECT_DEPENDENCIES` | Testing integration with closely related modules |
| `ALL_DEPENDENCIES` | Smoke test; expensive but detects cross-module issues |

## Mocking Cross-Module Dependencies

When a module's beans reference beans from modules not included in the test, mock them:

```java
@ApplicationModuleTest
class InventoryIntegrationTests {

    @MockitoBean
    SomeOtherComponent someOtherComponent;

    @Test
    void testSomething() {
        given(someOtherComponent.perform()).willReturn("mocked");
        // ...
    }
}
```

**Best practice:** If you need many mocks, consider whether the module has too many efferent (outgoing) dependencies. Replace direct bean dependencies with events.

## Scenario API

Eases testing of event-driven module interactions:

```java
@ApplicationModuleTest
class SomeApplicationModuleTest {

    @Test
    void someModuleIntegrationTest(Scenario scenario) {
        // ...
    }
}
```

### Stimulus

```java
// Publish an event
scenario.publish(new MyApplicationEvent(…))

// Invoke a bean
scenario.stimulate(() -> someBean.someMethod(…))
```

Both happen inside a **new** transaction. State changes are NOT rolled back.

### Expectation and Verification

```java
// Expect an event as outcome
scenario.publish(new MyApplicationEvent(…))
    .andWaitForEventOfType(SomeOtherEvent.class)
    .matching(event -> event.getStatus() == Status.COMPLETED)
    .toArriveAndVerify(event -> {
        assertThat(event.getResult()).isNotNull();
    });

// Expect a state change
scenario.publish(new MyApplicationEvent(…))
    .andWaitForStateChange(() -> someBean.someMethod(…))
    .andVerify(result -> {
        assertThat(result).isNotNull();
    });
```

### Customization

```java
scenario.publish(new MyApplicationEvent(…))
    .customize(conditionFactory ->
        conditionFactory.atMost(Duration.ofSeconds(2)))
    .andWaitForEventOfType(SomeOtherEvent.class)
    .matching(event -> …)
    .toArrive();
```

### Global Customizers

```java
@ExtendWith(MyCustomizer.class)
class MyTests {

    @Test
    void myTestCase(Scenario scenario) { }

    static class MyCustomizer implements ScenarioCustomizer {
        @Override
        public Function<ConditionFactory, ConditionFactory> getDefaultCustomizer(
                Method method, ApplicationContext context) {
            return cf -> cf.atMost(Duration.ofSeconds(5));
        }
    }
}
```

### Test Data Cleanup

```java
scenario.publish(new MyApplicationEvent(…))
    .andCleanup(() -> someRepository.deleteAll())
    .andWaitForEventOfType(SomeOtherEvent.class)
    .toArrive();
```

## Change-Aware Test Execution

Add the JUnit extension to optimize CI test execution:

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-junit</artifactId>
  <scope>test</scope>
</dependency>
```

Tests are selected for execution if they reside in:
- A root module
- A module that has seen a change
- A module that transitively depends on a changed module

### When Optimization Backs Off

- Test runs from IDE
- Changes to build files (`pom.xml`, `build.gradle`, `gradle.properties`, `settings.gradle`)
- Changes to classpath resources
- No changes at all (typical CI build)

### CI Configuration

```properties
spring.modulith.test.reference-commit=<last-successful-build-commit-hash>
```

The build must check out all commits up to the reference commit.

### Custom File Modification Detection

```properties
spring.modulith.test.file-modification-detector=com.example.CustomDetector
```

```java
public class CustomDetector implements FileModificationDetector {
    @Override
    public Set<String> getModifiedFiles(Path projectRoot, String referenceCommit) {
        // custom detection logic
    }
}
```

## Shared Modules

Modules declared as `sharedModules` via `@Modulithic` are always included:

```java
@Modulithic(sharedModules = {"inventory", "payment"})
@SpringBootApplication
public class Application { }
```

These modules are bootstrapped in every `@ApplicationModuleTest`, regardless of mode.

## Debugging

Enable DEBUG logging to see module bootstrap details:

```properties
logging.level.org.springframework.modulith=DEBUG
```

## Complete Example

```java
@ApplicationModuleTest
class OrderModuleTest {

    @Autowired
    private OrderManagement orders;

    @MockitoBean
    private PaymentGateway paymentGateway;

    @Test
    void shouldCompleteOrder(Scenario scenario) {
        var order = orders.createOrder(new CreateOrderRequest("item-1", 2));

        scenario.publish(new OrderSubmitted(order.getId()))
            .andWaitForEventOfType(OrderCompleted.class)
            .matching(e -> e.getOrderId().equals(order.getId()))
            .toArriveAndVerify(event -> {
                assertThat(orders.findById(order.getId()))
                    .hasFieldOrPropertyWithValue("status", OrderStatus.COMPLETED);
            });
    }
}
```
