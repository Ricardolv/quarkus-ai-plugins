# Jobs and Steps — Quarkus Batch (Jakarta Batch / JBeret)

## Extension Setup

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-batch</artifactId>
</dependency>
```

## Job XML Location

Place job descriptors at:
```
src/main/resources/META-INF/batch-jobs/<job-id>.xml
```

The `id` attribute on `<job>` must match the filename (without `.xml`).

## Job XML Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<job id="product-import" xmlns="https://jakarta.ee/xml/ns/jakartaee" version="2.0">

  <!-- Optional: job-level properties -->
  <properties>
    <property name="inputFile" value="#{systemProperties['input.file']}"/>
  </properties>

  <!-- Step 1: chunk-oriented -->
  <step id="read-and-process" next="send-notification">
    <chunk item-count="100" skip-limit="10" retry-limit="3">
      <reader  ref="productReader"/>
      <processor ref="productProcessor"/>
      <writer  ref="productWriter"/>
      <skippable-exception-classes>
        <include class="com.example.SkippableException"/>
      </skippable-exception-classes>
      <retryable-exception-classes>
        <include class="java.net.SocketTimeoutException"/>
      </retryable-exception-classes>
    </chunk>
  </step>

  <!-- Step 2: batchlet (single task) -->
  <step id="send-notification">
    <batchlet ref="notificationBatchlet"/>
  </step>

</job>
```

## Job Parameters

Passed at launch time and accessible via `@BatchProperty` injection:

```java
import jakarta.batch.api.BatchProperty;
import jakarta.inject.Inject;
import jakarta.inject.Named;
import jakarta.enterprise.context.Dependent;

@Named("productReader")
@Dependent
public class ProductReader implements ItemReader {

    @Inject
    @BatchProperty(name = "inputFile")        // reads from job or step properties
    String inputFile;

    @Inject
    @BatchProperty(name = "batchSize")
    String batchSizeStr;                      // always String; parse manually

    // ...
}
```

## JobOperator API

```java
import jakarta.batch.operations.JobOperator;
import jakarta.batch.runtime.BatchRuntime;
import jakarta.batch.runtime.JobExecution;
import jakarta.batch.runtime.BatchStatus;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class BatchJobService {

    private final JobOperator operator = BatchRuntime.getJobOperator();

    // Start a job
    public long startImport(String inputFile) {
        Properties params = new Properties();
        params.setProperty("inputFile", inputFile);
        return operator.start("product-import", params);    // returns executionId
    }

    // Query execution status
    public BatchStatus getStatus(long executionId) {
        return operator.getJobExecution(executionId).getBatchStatus();
    }

    // Restart a failed job from last checkpoint
    public long restart(long executionId) {
        return operator.restart(executionId, new Properties());
    }

    // Stop a running job
    public void stop(long executionId) {
        operator.stop(executionId);
    }

    // List all executions for a job name
    public List<JobExecution> getExecutions(String jobName) {
        return operator.getJobExecutions(
            operator.getJobInstances(jobName, 0, Integer.MAX_VALUE).get(0));
    }
}
```

## BatchStatus Values

| Status | Meaning |
|---|---|
| `STARTING` | Job submitted, not yet running |
| `STARTED` | Job is actively running |
| `STOPPING` | Stop requested, not yet complete |
| `STOPPED` | Stopped by request (restartable) |
| `FAILED` | Terminated due to an error (restartable) |
| `COMPLETED` | Finished successfully |
| `ABANDONED` | Manually abandoned (not restartable) |

## Triggering from REST Endpoint (Reactive)

```java
import io.smallrye.mutiny.Uni;
import io.vertx.core.impl.cpu.CpuCoreSensor;
import io.smallrye.mutiny.infrastructure.Infrastructure;

@Path("/batch")
@ApplicationScoped
public class BatchResource {

    @Inject BatchJobService batchJobService;

    @POST
    @Path("/import")
    public Uni<Long> startImport(@QueryParam("file") String file) {
        // Run blocking JobOperator.start() on worker thread pool
        return Uni.createFrom().item(() -> batchJobService.startImport(file))
            .runSubscriptionOn(Infrastructure.getDefaultWorkerPool());
    }

    @GET
    @Path("/status/{id}")
    public String getStatus(@PathParam("id") long executionId) {
        return batchJobService.getStatus(executionId).toString();
    }
}
```

## Triggering from @Scheduled

```java
import io.quarkus.scheduler.Scheduled;

@ApplicationScoped
public class NightlyImportScheduler {

    @Inject BatchJobService batchJobService;

    @Scheduled(cron = "0 0 2 * * ?")        // every night at 02:00
    void runNightlyImport() {
        batchJobService.startImport("/data/nightly-feed.csv");
    }
}
```

## StepExecution Metrics

```java
import jakarta.batch.runtime.StepExecution;

List<StepExecution> steps = operator.getStepExecutions(executionId);
for (StepExecution step : steps) {
    Metric[] metrics = step.getMetrics();
    for (Metric m : metrics) {
        System.out.printf("%s = %d%n", m.getType(), m.getValue());
    }
}
```

Built-in metric types: `READ_COUNT`, `WRITE_COUNT`, `COMMIT_COUNT`, `ROLLBACK_COUNT`, `READ_SKIP_COUNT`, `PROCESS_SKIP_COUNT`, `FILTER_COUNT`, `WRITE_SKIP_COUNT`.

## Common Pitfalls

- **Job XML in wrong location** — must be `META-INF/batch-jobs/<id>.xml`; any other path is ignored by JBeret
- **`@Named` value mismatch** — `ref="productReader"` in XML must exactly match `@Named("productReader")` on the class
- **`@ApplicationScoped` instead of `@Dependent`** — batch runtime expects to control artifact lifecycle; `@Dependent` allows this; `@ApplicationScoped` causes stale state across job executions
- **Calling `JobOperator.start()` on event loop** — it's a blocking call; always run on a worker thread (see reactive example above)
- **Missing Properties object** — `operator.start("job-id", null)` throws NPE; always pass a `new Properties()` even if empty
