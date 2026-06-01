# Partitioning and Flows — Quarkus Batch

## Partitioning — Parallel Step Execution

Partitioning splits a step into multiple threads, each processing a subset of data. It's the primary mechanism for parallelism in Jakarta Batch.

### Job XML with Partition

```xml
<step id="parallel-import">
  <chunk item-count="100">
    <reader ref="partitionedReader"/>
    <writer ref="partitionedWriter"/>
  </chunk>
  <partition>
    <mapper  ref="rangePartitionMapper"/>
    <reducer ref="partitionReducer"/>
    <collector ref="partitionCollector"/>
    <analyzer ref="partitionAnalyzer"/>
  </partition>
</step>
```

### PartitionMapper — Defines the Partitions

```java
import jakarta.batch.api.partition.PartitionMapper;
import jakarta.batch.api.partition.PartitionPlan;
import jakarta.batch.api.partition.PartitionPlanImpl;
import jakarta.enterprise.context.Dependent;
import jakarta.inject.Named;
import jakarta.inject.Inject;

@Named("rangePartitionMapper")
@Dependent
public class RangePartitionMapper implements PartitionMapper {

    @Inject OrderRepository repo;

    @Override
    public PartitionPlan mapPartitions() throws Exception {
        long total = repo.count();
        int partitions = 8;
        long chunkSize = (total + partitions - 1) / partitions;

        Properties[] partitionProps = new Properties[partitions];
        for (int i = 0; i < partitions; i++) {
            Properties p = new Properties();
            p.setProperty("offset", String.valueOf(i * chunkSize));
            p.setProperty("limit", String.valueOf(chunkSize));
            p.setProperty("partitionId", String.valueOf(i));
            partitionProps[i] = p;
        }

        PartitionPlanImpl plan = new PartitionPlanImpl();
        plan.setPartitions(partitions);
        plan.setThreads(4);                 // max concurrent threads (≤ partitions)
        plan.setPartitionProperties(partitionProps);
        return plan;
    }
}
```

### Partitioned ItemReader

```java
@Named("partitionedReader")
@Dependent
public class PartitionedOrderReader implements ItemReader {

    @Inject OrderRepository repo;

    @Inject @BatchProperty(name = "offset") String offsetStr;
    @Inject @BatchProperty(name = "limit")  String limitStr;

    private Iterator<Order> iterator;

    @Override
    public void open(Serializable checkpoint) {
        long offset = Long.parseLong(offsetStr);
        long limit  = Long.parseLong(limitStr);
        int resumeFrom = checkpoint != null ? (int) checkpoint : 0;
        iterator = repo.findRange(offset + resumeFrom, limit - resumeFrom).iterator();
    }

    @Override
    public Object readItem() {
        return iterator.hasNext() ? iterator.next() : null;
    }

    @Override public Serializable checkpointInfo() { return null; }
    @Override public void close() {}
}
```

### PartitionCollector — Per-Partition Result

```java
import jakarta.batch.api.partition.PartitionCollector;

@Named("partitionCollector")
@Dependent
public class PartitionSummaryCollector implements PartitionCollector {

    @Inject StepContext stepContext;

    @Override
    public Serializable collectPartitionData() {
        // Called at each checkpoint and at the end of each partition
        return new PartitionSummary(stepContext.getMetrics());
    }
}
```

### PartitionAnalyzer — Aggregates Collector Results (Main Thread)

```java
import jakarta.batch.api.partition.PartitionAnalyzer;

@Named("partitionAnalyzer")
@Dependent
public class SummaryAnalyzer implements PartitionAnalyzer {

    private final List<PartitionSummary> summaries = new ArrayList<>();

    @Override
    public void analyzeCollectorData(Serializable data) {
        summaries.add((PartitionSummary) data);
    }

    @Override
    public void analyzeStatus(BatchStatus batchStatus, String exitStatus) {
        long total = summaries.stream().mapToLong(PartitionSummary::writeCount).sum();
        System.out.printf("All partitions done. Total writes: %d%n", total);
    }
}
```

### PartitionReducer — Final Aggregation

```java
import jakarta.batch.api.partition.PartitionReducer;

@Named("partitionReducer")
@Dependent
public class OrderPartitionReducer implements PartitionReducer {

    @Inject ReportService reportService;

    @Override
    public void beginPartitionedStep() { reportService.begin(); }

    @Override
    public void beforePartitionedStepCompletion() { reportService.consolidate(); }

    @Override
    public void rollbackPartitionedStep() { reportService.rollback(); }

    @Override
    public void afterPartitionedStepCompletion(PartitionStatus status) {
        reportService.finish(status == PartitionStatus.COMPLETED);
    }
}
```

---

## Flow — Sequential Step Grouping

Group steps into a named flow that can be referenced from multiple places:

```xml
<job id="complex-job">
  <flow id="import-flow" next="report-step">
    <step id="read-step" next="validate-step">
      <chunk item-count="100">
        <reader ref="dataReader"/>
        <writer ref="stagingWriter"/>
      </chunk>
    </step>
    <step id="validate-step">
      <batchlet ref="validationBatchlet"/>
    </step>
  </flow>
  <step id="report-step">
    <batchlet ref="reportBatchlet"/>
  </step>
</job>
```

---

## Split — Parallel Flows

Run multiple flows concurrently with `<split>`:

```xml
<job id="parallel-import">
  <split id="parallel-flows" next="merge-step">
    <flow id="orders-flow">
      <step id="import-orders">
        <chunk item-count="100">
          <reader ref="orderReader"/>
          <writer ref="orderWriter"/>
        </chunk>
      </step>
    </flow>
    <flow id="products-flow">
      <step id="import-products">
        <chunk item-count="100">
          <reader ref="productReader"/>
          <writer ref="productWriter"/>
        </chunk>
      </step>
    </flow>
  </split>
  <step id="merge-step">
    <batchlet ref="mergeBatchlet"/>
  </step>
</job>
```

---

## Decision — Conditional Step Routing

```xml
<job id="conditional-job">
  <step id="process-step" next="check-result">
    <chunk item-count="100">
      <reader ref="myReader"/>
      <writer ref="myWriter"/>
    </chunk>
  </step>
  <decision id="check-result" ref="resultDecider">
    <next on="SUCCESS"  to="success-step"/>
    <next on="PARTIAL"  to="retry-step"/>
    <fail on="FAILURE"  exit-status="FAILED"/>
  </decision>
  <step id="success-step">
    <batchlet ref="successBatchlet"/>
  </step>
  <step id="retry-step">
    <batchlet ref="retryBatchlet"/>
  </step>
</job>
```

```java
import jakarta.batch.api.Decider;
import jakarta.batch.runtime.StepExecution;

@Named("resultDecider")
@Dependent
public class ResultDecider implements Decider {

    @Override
    public String decide(StepExecution[] executions) {
        long failures = executions[0].getMetrics()[Metric.MetricType.WRITE_SKIP_COUNT.ordinal()].getValue();
        if (failures == 0) return "SUCCESS";
        if (failures < 100) return "PARTIAL";
        return "FAILURE";
    }
}
```

## Common Pitfalls

- **`threads` > `partitions`** — setting more threads than partitions wastes thread pool resources; keep `threads ≤ partitions`
- **Shared mutable state across partitions** — each partition runs in its own thread; use `PartitionCollector` + `PartitionAnalyzer` to aggregate results safely on the main thread
- **PartitionMapper not returning enough properties** — `partitionProps.length` must equal the partition count; mismatches cause `ArrayIndexOutOfBoundsException`
- **Split without merge step** — after a `<split>` completes, control must transfer to a step or end; without `next`, the job ends after the split
- **Decision returning an unmapped string** — if the `decide()` return value doesn't match any `on` attribute, the job fails with an unhandled transition error
