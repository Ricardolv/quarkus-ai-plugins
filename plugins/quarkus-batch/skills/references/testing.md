# Testing — Quarkus Batch

## Extension Setup for Tests

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-junit5</artifactId>
  <scope>test</scope>
</dependency>
```

## Basic @QuarkusTest with JobOperator

```java
import io.quarkus.test.junit.QuarkusTest;
import jakarta.batch.operations.JobOperator;
import jakarta.batch.runtime.BatchRuntime;
import jakarta.batch.runtime.BatchStatus;
import jakarta.batch.runtime.JobExecution;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;

import java.util.Properties;
import java.util.concurrent.TimeUnit;

import static org.assertj.core.api.Assertions.assertThat;
import static org.awaitility.Awaitility.await;

@QuarkusTest
class ProductImportJobTest {

    private final JobOperator operator = BatchRuntime.getJobOperator();

    @Test
    void importJobCompletesSuccessfully() throws Exception {
        Properties params = new Properties();
        params.setProperty("inputFile", "test-data/products.csv");

        long executionId = operator.start("product-import", params);

        // Poll until job finishes (batch jobs are async)
        await().atMost(30, TimeUnit.SECONDS)
            .pollInterval(500, TimeUnit.MILLISECONDS)
            .until(() -> isTerminal(operator.getJobExecution(executionId).getBatchStatus()));

        JobExecution execution = operator.getJobExecution(executionId);
        assertThat(execution.getBatchStatus()).isEqualTo(BatchStatus.COMPLETED);
    }

    private boolean isTerminal(BatchStatus status) {
        return status == BatchStatus.COMPLETED
            || status == BatchStatus.FAILED
            || status == BatchStatus.STOPPED
            || status == BatchStatus.ABANDONED;
    }
}
```

## Injecting and Mocking CDI Beans

```java
@QuarkusTest
class OrderProcessingJobTest {

    private final JobOperator operator = BatchRuntime.getJobOperator();

    @InjectMock
    OrderRepository orderRepository;           // mock the datasource

    @InjectMock
    ExternalPricingService pricingService;

    @BeforeEach
    void setup() {
        when(orderRepository.findPending(any()))
            .thenReturn(List.of(
                new Order("ORD-001", new BigDecimal("99.99")),
                new Order("ORD-002", new BigDecimal("149.50"))
            ));
        when(pricingService.calculateTax(any()))
            .thenReturn(new BigDecimal("10.00"));
    }

    @Test
    void jobProcessesAllOrders() throws Exception {
        long execId = operator.start("order-processing", new Properties());

        await().atMost(15, TimeUnit.SECONDS)
            .until(() -> operator.getJobExecution(execId).getBatchStatus() == BatchStatus.COMPLETED);

        // Verify all orders were processed
        verify(pricingService, times(2)).calculateTax(any());
    }
}
```

## Asserting Step Metrics

```java
@Test
void verifyReadAndWriteCounts() throws Exception {
    long execId = operator.start("product-import", new Properties());

    await().atMost(30, TimeUnit.SECONDS)
        .until(() -> operator.getJobExecution(execId).getBatchStatus() == BatchStatus.COMPLETED);

    List<StepExecution> steps = operator.getStepExecutions(execId);
    assertThat(steps).hasSize(1);

    StepExecution step = steps.get(0);
    long readCount  = getMetric(step, Metric.MetricType.READ_COUNT);
    long writeCount = getMetric(step, Metric.MetricType.WRITE_COUNT);
    long skipCount  = getMetric(step, Metric.MetricType.READ_SKIP_COUNT);

    assertThat(readCount).isEqualTo(1000L);
    assertThat(writeCount).isEqualTo(995L);
    assertThat(skipCount).isEqualTo(5L);
}

private long getMetric(StepExecution step, Metric.MetricType type) {
    return Arrays.stream(step.getMetrics())
        .filter(m -> m.getType() == type)
        .mapToLong(Metric::getValue)
        .findFirst()
        .orElse(0L);
}
```

## Testing Restart Behavior

```java
@Test
void jobRestartsFromCheckpoint() throws Exception {
    // Simulate failure in first run
    when(orderRepository.saveAll(any()))
        .thenThrow(new RuntimeException("DB error"))  // fail first time
        .thenCallRealMethod();                         // succeed on restart

    long firstExecId = operator.start("order-processing", new Properties());
    await().atMost(15, TimeUnit.SECONDS)
        .until(() -> operator.getJobExecution(firstExecId).getBatchStatus() == BatchStatus.FAILED);

    // Restart from checkpoint
    long restartExecId = operator.restart(firstExecId, new Properties());
    await().atMost(15, TimeUnit.SECONDS)
        .until(() -> operator.getJobExecution(restartExecId).getBatchStatus() == BatchStatus.COMPLETED);

    assertThat(operator.getJobExecution(restartExecId).getBatchStatus())
        .isEqualTo(BatchStatus.COMPLETED);
}
```

## Dev Services for Datasources in Tests

When `quarkus-agroal` (or any Panache extension) is present, Quarkus Dev Services starts a containerized database automatically for tests:

```properties
# application.properties (test profile)
%test.quarkus.datasource.db-kind=postgresql
# No URL needed — Dev Services provides it automatically

# Pre-populate test data
%test.quarkus.hibernate-orm.database.generation=drop-and-create
%test.quarkus.hibernate-orm.sql-load-script=test-data/import.sql
```

## Using @QuarkusTestProfile for Isolated Batch Tests

```java
import io.quarkus.test.junit.QuarkusTestProfile;
import io.quarkus.test.junit.TestProfile;
import java.util.Map;

public class BatchTestProfile implements QuarkusTestProfile {
    @Override
    public Map<String, String> getConfigOverrides() {
        return Map.of(
            "quarkus.batch.repository.type", "jdbc",    // use in-memory H2 for speed
            "quarkus.datasource.db-kind", "h2",
            "quarkus.datasource.jdbc.url", "jdbc:h2:mem:batchtest"
        );
    }
}

@QuarkusTest
@TestProfile(BatchTestProfile.class)
class FastBatchTest { ... }
```

## Common Pitfalls

- **Not awaiting job completion** — `operator.start()` returns immediately; always poll `getBatchStatus()` with a timeout before asserting results
- **`@InjectMock` not working for `@Dependent` batch artifacts** — Quarkus creates batch artifacts via CDI; `@InjectMock` replaces the CDI bean, which is then injected correctly into the artifact
- **Job XML not found in tests** — ensure `src/main/resources/META-INF/batch-jobs/*.xml` is on the test classpath; Maven/Gradle include `src/main/resources` in the test classpath by default
- **Batch repository storing state between tests** — the in-memory JBeret repository accumulates execution history per JVM; use `@QuarkusTestProfile` to isolate or clear state between test runs
- **`operator.restart()` on a COMPLETED job** — only FAILED or STOPPED executions are restartable; attempting to restart a COMPLETED job throws `JobRestartException`
