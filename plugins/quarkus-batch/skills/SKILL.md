---
name: quarkus-batch
description: >
  Expert guidance for batch processing in Quarkus 3.36.0 using the Jakarta Batch
  specification (JBeret implementation). Use when defining jobs with XML or programmatic
  configuration; implementing chunk-oriented steps with ItemReader/ItemProcessor/ItemWriter;
  creating batchlet steps for non-chunk processing; configuring job parameters and
  checkpoint strategies; partitioning steps for parallel processing with PartitionMapper
  and PartitionReducer; triggering jobs with JobOperator; or testing batch jobs with
  @QuarkusTest. CDI (@Named, @Inject) is used for artifact discovery.
---

# Quarkus Batch — Jakarta Batch (JBeret)

## Overview

Expert guidance for batch processing in **Quarkus 3.36.0** using the **Jakarta Batch** specification, implemented by **JBeret**. Provides chunk-oriented (read-process-write) and tasklet-style (batchlet) processing with CDI integration, checkpointing, partitioning, and job management via `JobOperator`.

**Key Capabilities:**
- Job definitions via XML (`src/main/resources/META-INF/batch-jobs/*.xml`) or programmatic API
- Chunk-oriented steps: `ItemReader` → `ItemProcessor` → `ItemWriter` with configurable commit intervals
- Batchlet steps for single-task operations (file moves, SQL procedures, etc.)
- Checkpoint / restart: jobs resume from the last checkpoint on failure
- Job parameters passed at launch time
- Partition: `PartitionMapper` + `PartitionReducer` for parallel processing across partitions
- `JobOperator` API to start, stop, restart, and query jobs
- `@Named` + `@Dependent` for CDI-managed batch artifacts
- Integration with `@Scheduled` for cron-triggered batch jobs
- `@QuarkusTest` + `JobOperator` for integration testing

## When to Use

- "Process a CSV file with millions of rows in chunks of 100"
- "Run a nightly ETL job reading from a database and writing to another"
- "Partition a large dataset across 8 parallel threads"
- "Trigger a batch job from a REST endpoint or cron schedule"
- "Restart a failed batch job from its last checkpoint"

## Getting Started

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-batch</artifactId>
</dependency>
```

**Job XML** (`src/main/resources/META-INF/batch-jobs/import-job.xml`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<job id="import-job" xmlns="https://jakarta.ee/xml/ns/jakartaee" version="2.0">
  <step id="import-step">
    <chunk item-count="100">
      <reader ref="csvItemReader"/>
      <processor ref="productProcessor"/>
      <writer ref="productWriter"/>
    </chunk>
  </step>
</job>
```

```java
import jakarta.batch.api.chunk.ItemReader;
import jakarta.enterprise.context.Dependent;
import jakarta.inject.Named;

@Named("csvItemReader")           // must match ref in job XML
@Dependent                        // required CDI scope for batch artifacts
public class CsvItemReader implements ItemReader {

    @Inject CsvFileService csv;

    @Override
    public void open(Serializable checkpoint) { csv.open(checkpoint); }

    @Override
    public Object readItem() { return csv.readNext(); }  // null signals end

    @Override
    public Serializable checkpointInfo() { return csv.getCurrentPosition(); }

    @Override
    public void close() { csv.close(); }
}
```

## Instructions

### 1. Classify the Request

- **Job definition** — job XML, job parameters, step sequencing, flow/decision
- **Chunk step** — ItemReader, ItemProcessor, ItemWriter, commit interval, skip/retry
- **Batchlet step** — single-task implementation, stop/interrupt handling
- **Partitioning** — PartitionMapper, PartitionReducer, parallel execution
- **Job management** — JobOperator.start/stop/restart, JobExecution, StepExecution
- **Scheduling** — @Scheduled + JobOperator, Quartz integration
- **Testing** — @QuarkusTest, job launch, execution status assertions

### 2. Load Relevant Reference Files

- **Job definitions, steps, job parameters, JobOperator** → `references/jobs-and-steps.md`
- **ItemReader / ItemProcessor / ItemWriter implementations** → `references/readers-writers-processors.md`
- **Partitioning and flow control** → `references/partitioning-and-flows.md`
- **Testing batch jobs** → `references/testing.md`

### 3. Apply Quarkus Batch Best Practices

- Always annotate batch artifacts (`ItemReader`, `ItemWriter`, `ItemProcessor`, `Batchlet`) with `@Named("refName")` and `@Dependent`
- Use CDI `@Inject` freely inside batch artifacts — JBeret resolves them via the CDI container
- Set an explicit `item-count` on every chunk step; the default (10) is rarely optimal for production workloads
- Implement `checkpointInfo()` and `open(Serializable checkpoint)` for restartability — use the current record position or cursor
- For blocking/long-running jobs triggered from a REST endpoint, wrap `JobOperator.start()` in `Uni.createFrom().item(...).runSubscriptionOn(Infrastructure.getDefaultWorkerPool())`
- Use `@JobScoped` (JBeret extension) beans for state shared across all artifacts within a single job execution

### 4. Validate Before Returning

- Confirm `@Named` value on each artifact matches the `ref` attribute in the job XML exactly
- Verify `@Dependent` scope is used (not `@ApplicationScoped`) — batch runtime creates/destroys artifacts per step
- Check that `readItem()` returns `null` to signal end-of-data (not throw an exception)
- Ensure job XML is in `src/main/resources/META-INF/batch-jobs/`

## References

- **[jobs-and-steps.md](./references/jobs-and-steps.md)** — Job XML structure, step types, job parameters, JobOperator API, job/step execution status
- **[readers-writers-processors.md](./references/readers-writers-processors.md)** — ItemReader/ItemWriter/ItemProcessor interfaces, checkpoint strategy, skip/retry policies, custom implementations
- **[partitioning-and-flows.md](./references/partitioning-and-flows.md)** — PartitionMapper, PartitionReducer, PartitionCollector, flow elements, decision elements, split (parallel steps)
- **[testing.md](./references/testing.md)** — @QuarkusTest with batch, JobOperator in tests, asserting execution status, Dev Services for datasources

## Related Skills

- **quarkus-expert** — CDI scopes, @Scheduled, Dev Services
- **quarkus-mongodb** — Using MongoDB as a source/sink in batch readers/writers
- **quarkus-messaging** — Comparing batch vs streaming approaches for large data volumes
