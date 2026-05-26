# Enterprise Batch Patterns & Observability

## Overview

This reference covers scaling strategies (partitioning, remote chunking, multi-threaded steps), repeat/retry policies, Spring Batch Integration, observability with Micrometer and Java Flight Recorder, and common batch patterns.

## Multi-Threaded Steps

Run a step with multiple threads using a configured `TaskExecutor`:

```java
@Bean
public Step multiThreadedStep(JobRepository jobRepository,
                              PlatformTransactionManager transactionManager,
                              ItemReader<Foo> reader,
                              ItemWriter<Foo> writer) {
    return new StepBuilder("multiThreadedStep", jobRepository)
        .<Foo, Foo>chunk(100, transactionManager)
        .reader(reader)
        .writer(writer)
        .taskExecutor(new SimpleAsyncTaskExecutor())  // Multi-threaded
        .throttleLimit(6)                              // Max 6 concurrent threads
        .build();
}
```

**Important:** The `ItemReader` must be thread-safe. Use `SynchronizedItemStreamReader` or a synchronized wrapper:

```java
@Bean
public SynchronizedItemStreamReader<Foo> synchronizedReader(ItemReader<Foo> delegate) {
    return new SynchronizedItemStreamReaderBuilder<Foo>()
        .delegate(delegate)
        .build();
}
```

## Parallel Steps

Execute multiple steps in parallel within a single job:

```java
@Bean
public Job parallelStepsJob(JobRepository jobRepository,
                            JobExplorer jobExplorer,
                            Step stepA,
                            Step stepB,
                            Step stepC) {
    Flow flow1 = new FlowBuilder<Flow>("flow1")
        .start(stepA)
        .build();

    Flow flow2 = new FlowBuilder<Flow>("flow2")
        .start(stepB)
        .next(stepC)
        .build();

    return new JobBuilder("parallelStepsJob", jobRepository)
        .start(flow1)
        .split(new SimpleAsyncTaskExecutor())
        .add(flow2)
        .end()
        .build();
}
```

## Partitioning

Partition a step across multiple worker threads, each processing a subset of data. Best for **data-parallel** workloads.

### Master Step Configuration

```java
@Bean
public Step partitionerMasterStep(JobRepository jobRepository,
                                  PlatformTransactionManager transactionManager,
                                  Partitioner partitioner,
                                  Step slaveStep) {
    return new StepBuilder("masterStep", jobRepository)
        .partitioner(slaveStep.getName(), partitioner)
        .step(slaveStep)
        .gridSize(4)                                       // 4 partitions
        .taskExecutor(new SimpleAsyncTaskExecutor())
        .build();
}
```

### Partitioner Implementation

```java
@Component
public class RangePartitioner implements Partitioner {

    @Override
    public Map<String, ExecutionContext> partition(int gridSize) {
        Map<String, ExecutionContext> partitions = new HashMap<>();
        int range = 1000 / gridSize;

        for (int i = 0; i < gridSize; i++) {
            ExecutionContext ctx = new ExecutionContext();
            ctx.putInt("min", i * range);
            ctx.putInt("max", (i == gridSize - 1) ? 1000 : (i + 1) * range - 1);
            partitions.put("partition-" + i, ctx);
        }
        return partitions;
    }
}
```

### Slave Step (reads partition-specific data)

```java
@Bean
@StepScope
public JdbcCursorItemReader<Foo> partitionedReader(
        @Value("#{stepExecutionContext['min']}") Integer min,
        @Value("#{stepExecutionContext['max']}") Integer max) {
    return new JdbcCursorItemReaderBuilder<Foo>()
        .name("partitionedReader")
        .dataSource(dataSource)
        .sql("SELECT * FROM foo WHERE id BETWEEN ? AND ?")
        .preparedStatementSetter(new ArgumentPreparedStatementSetter(min, max))
        .rowMapper((rs, rowNum) -> { /* map */ })
        .build();
}
```

## Remote Chunking

Distribute processing across remote workers using middleware (JMS, AMQP, Kafka).

### Master (Manager)

```java
@Bean
public Step remoteChunkingMasterStep(JobRepository jobRepository,
                                     PlatformTransactionManager transactionManager,
                                     ItemReader<Foo> reader) {
    return new StepBuilder("masterStep", jobRepository)
        .<Foo, Foo>chunk(100, transactionManager)
        .reader(reader)
        .writer(chunkMessageChannelItemWriter())
        .build();
}

@Bean
public ChunkMessageChannelItemWriter<Foo> chunkMessageChannelItemWriter() {
    ChunkMessageChannelItemWriter<Foo> writer = new ChunkMessageChannelItemWriter<>();
    writer.setMessagingOperations(integrationTemplate());
    writer.setReplyChannel(new DirectChannel());
    return writer;
}
```

### Slave (Worker)

```java
@Bean
public Step remoteChunkingSlaveStep(JobRepository jobRepository,
                                    PlatformTransactionManager transactionManager,
                                    ItemWriter<Foo> writer) {
    return new StepBuilder("slaveStep", jobRepository)
        .<Foo, Foo>chunk(100, transactionManager)
        .reader(chunkMessageChannelItemReader())
        .writer(writer)
        .build();
}

@Bean
public ChunkMessageChannelItemReader<Foo> chunkMessageChannelItemReader() {
    ChunkMessageChannelItemReader<Foo> reader = new ChunkMessageChannelItemReader<>();
    reader.setMessagingOperations(integrationTemplate());
    return reader;
}
```

## Repeat & Retry

### RepeatOperations

```java
// Repeat a task with configurable completion policy
RepeatTemplate template = new RepeatTemplate();
template.setCompletionPolicy(new SimpleCompletionPolicy(100));  // Max 100 iterations
template.setExceptionHandler(new SimpleLimitExceptionHandler(3)); // 3 failures max

template.iterate(context -> {
    // Repeatable task
    return RepeatStatus.CONTINUABLE;
});
```

### RetryTemplate

```java
RetryTemplate template = new RetryTemplate();

// Exponential backoff
ExponentialBackOffPolicy backoff = new ExponentialBackOffPolicy();
backoff.setInitialInterval(1000);
backoff.setMultiplier(2);
backoff.setMaxInterval(30000);
template.setBackOffPolicy(backoff);

// Retry on specific exceptions
SimpleRetryPolicy retryPolicy = new SimpleRetryPolicy();
retryPolicy.setMaxAttempts(3);
retryPolicy.setRetryableExceptions(
    Map.of(DeadlockLoserDataAccessException.class, true));
template.setRetryPolicy(retryPolicy);

template.execute(context -> {
    // Retryable operation
    return someDatabaseCall();
});
```

### Retry in Steps

```java
@Bean
public Step retryStep(JobRepository jobRepository,
                      PlatformTransactionManager transactionManager,
                      ItemReader<Foo> reader,
                      ItemWriter<Foo> writer) {
    return new StepBuilder("retryStep", jobRepository)
        .<Foo, Foo>chunk(10, transactionManager)
        .reader(reader)
        .writer(writer)
        .faultTolerant()
        .retryLimit(3)
        .retry(DeadlockLoserDataAccessException.class)
        .backOffPolicy(new ExponentialBackOffPolicy() {{
            setInitialInterval(1000);
            setMultiplier(2.0);
            setMaxInterval(30000);
        }})
        .build();
}
```

## Spring Batch Integration

### Job Launching Gateway

Launch batch jobs from Spring Integration messages:

```java
@Bean
public IntegrationFlow jobLaunchingFlow(JobLaunchingGateway gateway) {
    return IntegrationFlow.from("jobRequests")
        .handle(gateway)
        .channel("jobResponses")
        .get();
}

@Bean
public JobLaunchingGateway jobLaunchingGateway(JobLauncher jobLauncher) {
    return new JobLaunchingGateway(jobLauncher);
}
```

### Asynchronous Processors

Process items asynchronously using `AsyncItemProcessor` / `AsyncItemWriter`:

```java
@Bean
public AsyncItemProcessor<Foo, Foo> asyncProcessor(
        ItemProcessor<Foo, Foo> delegate,
        TaskExecutor taskExecutor) {
    AsyncItemProcessor<Foo, Foo> processor = new AsyncItemProcessor<>();
    processor.setDelegate(delegate);
    processor.setTaskExecutor(taskExecutor);
    return processor;
}

@Bean
public AsyncItemWriter<Foo> asyncWriter(ItemWriter<Foo> delegate) {
    AsyncItemWriter<Foo> writer = new AsyncItemWriter<>();
    writer.setDelegate(delegate);
    return writer;
}

// In step:
.stepBuilder("asyncStep", jobRepository)
    .<Foo, Foo>chunk(100, transactionManager)
    .reader(reader)
    .processor(asyncProcessor)   // Async
    .writer(asyncWriter)         // Must be paired with AsyncItemProcessor
    .build();
```

### Externalizing Execution

Send chunks to external processes for execution via messaging middleware (JMS, AMQP, Kafka).

### Informational Messages

Provide feedback during job execution via Spring Integration:

```java
@Bean
public IntegrationFlow jobNotificationFlow() {
    return IntegrationFlow.from("jobNotifications")
        .handle(message -> {
            JobExecution jobExec = (JobExecution) message.getPayload();
            System.out.println("Job " + jobExec.getJobId() + " is " + jobExec.getStatus());
        })
        .get();
}

// In Job listener:
@Override
public void afterJob(JobExecution je) {
    messagingTemplate.convertAndSend("jobNotifications", je);
}
```

## Observability

### Micrometer Metrics

Spring Batch automatically publishes Micrometer metrics when Micrometer is on the classpath:

```properties
management.endpoints.web.exposure.include=metrics,prometheus
```

Key batch metrics:

| Metric | Type | Description |
|--------|------|-------------|
| `spring.batch.job` | Timer | Job execution duration |
| `spring.batch.step` | Timer | Step execution duration |
| `spring.batch.item.read` | Counter | Items read count |
| `spring.batch.item.write` | Counter | Items written count |
| `spring.batch.item.process` | Counter | Items processed count |
| `spring.batch.chunk.write` | Timer | Chunk write duration |

### Java Flight Recorder (JFR)

Spring Batch 6.0 supports Java Flight Recorder events for detailed profiling:

```properties
# Enable JFR events
spring.batch.job.jfr.enabled=true

# JFR events are automatically recorded when JFR is active
```

JFR records the following batch events:
- `JobExecutionEvent` — Job start/end, status, parameters
- `StepExecutionEvent` — Step start/end, status, read/write counts
- `ChunkExecutionEvent` — Chunk processing details

### JobExplorer (Programmatic Monitoring)

```java
@Autowired
private JobExplorer jobExplorer;

public void monitorJobs() {
    // Last 5 executions
    List<JobInstance> instances = jobExplorer.getJobInstances("importUserJob", 0, 5);

    for (JobInstance instance : instances) {
        List<JobExecution> executions = jobExplorer.getJobExecutions(instance);
        for (JobExecution exec : executions) {
            System.out.printf("Job %s [%s]: %s%n",
                exec.getJobId(), exec.getStartTime(), exec.getStatus());

            Collection<StepExecution> steps = jobExplorer.getStepExecutions(exec.getExecutionId());
            for (StepExecution step : steps) {
                System.out.printf("  Step %s: read=%d, write=%d, commit=%d, skip=%d%n",
                    step.getStepName(),
                    step.getReadCount(),
                    step.getWriteCount(),
                    step.getCommitCount(),
                    step.getSkipCount());
            }
        }
    }
}
```

## Common Batch Patterns

### Driving Query Pattern

Use a driving query to identify IDs that need processing, then process in detail:

```java
// Step 1: Read IDs
@Bean
public JdbcCursorItemReader<Long> idReader(DataSource dataSource) {
    return new JdbcCursorItemReaderBuilder<Long>()
        .name("idReader")
        .dataSource(dataSource)
        .sql("SELECT id FROM orders WHERE processed = false")
        .rowMapper((rs, rowNum) -> rs.getLong("id"))
        .build();
}

// Step 2: Read detail for each ID
@Bean
@StepScope
public JdbcCursorItemReader<Order> orderDetailReader(
        DataSource dataSource,
        @Value("#{stepExecutionContext['id']}") Long orderId) {
    return new JdbcCursorItemReaderBuilder<Order>()
        .name("orderDetailReader")
        .dataSource(dataSource)
        .sql("SELECT * FROM orders WHERE id = ?")
        .preparedStatementSetter(new ArgumentPreparedStatementSetter(orderId))
        .rowMapper((rs, rowNum) -> { /* map Order */ })
        .build();
}
```

### Handling Large Files

- Use `commit-interval` of 500-5000 for large files
- Set `fetchSize` on JDBC readers to avoid memory issues
- Use partitioning for very large datasets (>10M records)
- Use process indicator pattern for restartability
- Set `saveState=true` (default) to track position in ExecutionContext

### Input Validation

```java
@Bean
public ValidatingItemProcessor<Person> validator() {
    ValidatingItemProcessor<Person> processor = new ValidatingItemProcessor<>(
        new BeanValidatingValidator<>()
    );
    processor.setFilter(true);  // Skip invalid items
    return processor;
}
```

### Multi-Line Records

```java
// Custom reader that groups multi-line input into a single record
public class MultiLineTradeReader implements ItemReader<Trade> {

    private final FlatFileItemReader<Trade> delegate;

    @Override
    public Trade read() {
        Trade trade = delegate.read();
        if (trade == null) return null;

        // Read continuation lines for multi-line records
        String footer = delegate.read();
        trade.setFooter(footer);
        return trade;
    }
}
```

### Handling Footers

```java
@Bean
public FlatFileItemWriter<Person> writerWithFooter() {
    return new FlatFileItemWriterBuilder<Person>()
        .name("personWriter")
        .resource(new FileSystemResource("output.csv"))
        .delimited()
        .names("firstName", "lastName")
        .footerCallback(writer -> {
            writer.write("TOTAL," + totalCount);
        })
        .build();
}
```
