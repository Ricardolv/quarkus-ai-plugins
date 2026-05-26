# Jobs & Steps Configuration

## Overview

Spring Batch's `Job` is a container for `Step` instances. A `Step` can be **chunk-oriented** (read-process-write in transactions) or **tasklet-based** (single operation). This reference covers configuring both, along with flow control, restart, skip, retry, late binding, and metadata access.

## Job Configuration

### Simple Job with Sequential Steps

```java
@Bean
public Job footballJob(JobRepository jobRepository,
                       Step playerLoad,
                       Step gameLoad,
                       Step playerSummarization) {
    return new JobBuilder("footballJob", jobRepository)
        .start(playerLoad)
        .next(gameLoad)
        .next(playerSummarization)
        .build();
}
```

### Conditional Step Flow

```java
@Bean
public Job conditionalJob(JobRepository jobRepository,
                          Step stepA,
                          Step stepB,
                          Step stepC,
                          Step stepD) {
    return new JobBuilder("conditionalJob", jobRepository)
        .start(stepA)
        .on("FAILED").to(stepB)      // If stepA fails, run stepB
        .from(stepA).on("COMPLETED").to(stepC) // If stepA completes, run stepC
        .from(stepA).on("*").to(stepD)          // Any other exit status -> stepD
        .end()
        .build();
}
```

### Decision-Based Flow

```java
public class CustomDecider implements JobExecutionDecider {
    @Override
    public FlowExecutionStatus decide(JobExecution jobExecution, StepExecution stepExecution) {
        String status = someCondition() ? "EVEN" : "ODD";
        return new FlowExecutionStatus(status);
    }
}

@Bean
public Job decisionJob(JobRepository jobRepository,
                       Step startStep,
                       Step evenStep,
                       Step oddStep) {
    return new JobBuilder("decisionJob", jobRepository)
        .start(startStep)
        .next(new CustomDecider())
        .on("EVEN").to(evenStep)
        .from(new CustomDecider()).on("ODD").to(oddStep)
        .end()
        .build();
}
```

### Job Stop / Fail / End

```java
// Stop — job can be restarted later
.from(stepA).on("FAILED").stop()

// Fail — job cannot be restarted
.from(stepA).on("ERROR").fail()

// End — job completes with no further steps, not restartable
.from(stepA).on("COMPLETED").end()
```

### Job Listeners

```java
@Bean
public Job importJob(JobRepository jobRepository, Step step1) {
    return new JobBuilder("importJob", jobRepository)
        .listener(new JobExecutionListener() {
            @Override
            public void beforeJob(JobExecution je) { /* ... */ }
            @Override
            public void afterJob(JobExecution je) { /* ... */ }
        })
        .start(step1)
        .build();
}
```

## Chunk-Oriented Step

The most common step type. Reads items in chunks and writes them in a single transaction.

```java
@Bean
public Step chunkStep(JobRepository jobRepository,
                      PlatformTransactionManager transactionManager,
                      ItemReader<String> reader,
                      ItemProcessor<String, String> processor,
                      ItemWriter<String> writer) {
    return new StepBuilder("chunkStep", jobRepository)
        .<String, String>chunk(50, transactionManager)  // 50 items per transaction
        .reader(reader)
        .processor(processor)
        .writer(writer)
        .faultTolerant()                                 // Enable skip/retry
        .skipLimit(10)                                   // Max 10 skipped items
        .skip(FlatFileParseException.class)              // Skip on parse errors
        .noSkip(DataIntegrityViolationException.class)   // Never skip this
        .retryLimit(3)                                   // Retry up to 3 times
        .retry(DeadlockLoserDataAccessException.class)   // Retry on deadlock
        .noRollback(ValidationException.class)           // Don't rollback for this
        .build();
}
```

### Commit Interval

Controls how many items are processed in a single transaction:

```java
// 1 item per transaction (small, safe)
.chunk(1, transactionManager)

// 1000 items per transaction (higher throughput)
.chunk(1000, transactionManager)
```

Lower commit intervals = more frequent saves, better restart, lower throughput.
Higher commit intervals = better throughput, more data loss on failure.

### Transaction Attributes

```java
@Bean
public Step step(JobRepository jobRepository,
                 PlatformTransactionManager transactionManager,
                 ItemReader<Foo> reader,
                 ItemWriter<Foo> writer) {
    return new StepBuilder("step", jobRepository)
        .<Foo, Foo>chunk(100, transactionManager)
        .reader(reader)
        .writer(writer)
        .transactionAttributes(new DefaultTransactionAttribute() {{
            setTimeout(30);                       // 30 second timeout
            setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);
            setIsolationLevel(TransactionDefinition.ISOLATION_READ_COMMITTED);
        }})
        .build();
}
```

### Configuring Skip Logic

```java
@Bean
public Step skipStep(JobRepository jobRepository,
                     PlatformTransactionManager transactionManager,
                     ItemReader<String> reader,
                     ItemWriter<String> writer) {
    return new StepBuilder("skipStep", jobRepository)
        .<String, String>chunk(10, transactionManager)
        .reader(reader)
        .writer(writer)
        .faultTolerant()
        .skipLimit(20)                              // Max 20 total skipped items
        .skip(FlatFileParseException.class)          // Skip malformed records
        .skip(ConstraintViolationException.class)    // Skip constraint violations
        .noSkip(DataIntegrityViolationException.class) // Never skip these
        .build();
}
```

### Configuring Retry Logic

```java
@Bean
public Step retryStep(JobRepository jobRepository,
                      PlatformTransactionManager transactionManager,
                      ItemReader<String> reader,
                      ItemWriter<String> writer) {
    return new StepBuilder("retryStep", jobRepository)
        .<String, String>chunk(10, transactionManager)
        .reader(reader)
        .writer(writer)
        .faultTolerant()
        .retryLimit(3)
        .retry(DeadlockLoserDataAccessException.class)
        .retry(OptimisticLockingFailureException.class)
        .noRetry(FileNotFoundException.class)        // Non-recoverable
        .backOffPolicy(new ExponentialBackOffPolicy() {{
            setInitialInterval(1000);
            setMultiplier(2.0);
            setMaxInterval(30000);
        }})
        .build();
}
```

### Intercepting Step Execution

```java
@Bean
public Step interceptStep(JobRepository jobRepository,
                          PlatformTransactionManager transactionManager,
                          ItemReader<String> reader,
                          ItemWriter<String> writer) {
    return new StepBuilder("interceptStep", jobRepository)
        .<String, String>chunk(10, transactionManager)
        .reader(reader)
        .writer(writer)
        .listener(new ChunkListener() {
            @Override
            public void beforeChunk(ChunkContext context) { /* ... */ }
            @Override
            public void afterChunk(ChunkContext context) { /* ... */ }
            @Override
            public void afterChunkError(ChunkContext context) { /* ... */ }
        })
        .listener(new ItemReadListener<String>() {
            @Override
            public void beforeRead() { }
            @Override
            public void afterRead(String item) { }
            @Override
            public void onReadError(Exception ex) { }
        })
        .build();
}
```

### Registering ItemStream with a Step

```java
@Bean
public Step streamStep(JobRepository jobRepository,
                       PlatformTransactionManager transactionManager,
                       ItemReader<Foo> reader,
                       ItemWriter<Foo> writer,
                       FooStream fooStream) {
    return new StepBuilder("streamStep", jobRepository)
        .<Foo, Foo>chunk(100, transactionManager)
        .reader(reader)
        .writer(writer)
        .stream(fooStream)  // Register custom ItemStream for open/update/close lifecycle
        .build();
}
```

## TaskletStep

For single-operation steps (e.g., cleanup, stored procedure execution, file deletion):

```java
@Bean
public Step cleanupStep(JobRepository jobRepository,
                        PlatformTransactionManager transactionManager) {
    return new StepBuilder("cleanupStep", jobRepository)
        .tasklet(new Tasklet() {
            @Override
            public RepeatStatus execute(StepContribution contribution,
                                        ChunkContext chunkContext) {
                boolean deleted = cleanTempFiles();
                return deleted ? RepeatStatus.FINISHED : RepeatStatus.CONTINUABLE;
            }
        }, transactionManager)
        .build();
}
```

Repeat continuously until returning `FINISHED`:

```java
@Component
public class PollingTasklet implements Tasklet {
    @Override
    public RepeatStatus execute(StepContribution contribution,
                                ChunkContext chunkContext) {
        List<Message> messages = pollForMessages();
        if (messages.isEmpty()) {
            return RepeatStatus.CONTINUABLE;  // Will be called again
        }
        processMessages(messages);
        return RepeatStatus.FINISHED;
    }
}
```

## Parent Step Inheritance

```java
@Bean
public Step parentStep(JobRepository jobRepository,
                       PlatformTransactionManager transactionManager,
                       ItemReader<Foo> reader,
                       ItemWriter<Foo> writer) {
    return new StepBuilder("parentStep", jobRepository)
        .<Foo, Foo>chunk(100, transactionManager)
        .reader(reader)
        .writer(writer)
        .build();
}

// Child step inherits from parent, overrides specific settings
@Bean
public Step childStep(JobRepository jobRepository,
                      PlatformTransactionManager transactionManager,
                      ItemReader<Foo> specificReader) {
    return new StepBuilder("childStep", jobRepository)
        .<Foo, Foo>chunk(50, transactionManager)  // Override commit interval
        .reader(specificReader)                    // Override reader
        .writer(writer)                            // Inherit writer from parent? No, must declare
        .build();
}
```

## Late Binding with JobScope / StepScope

Use `@JobScope` and `@StepScope` for late-bound bean attributes resolved at runtime:

```java
@StepScope
@Component
public class QueryReader implements ItemReader<Foo> {

    @Value("#{jobParameters['startDate']}")
    private String startDate;

    @Value("#{jobParameters['endDate']}")
    private String endDate;

    @Override
    public Foo read() {
        // Use startDate/endDate in query
        return null;
    }
}
```

```java
@Bean
@StepScope
public FlatFileItemReader<Person> reader(@Value("#{jobParameters['inputFile']}") String inputFile) {
    return new FlatFileItemReaderBuilder<Person>()
        .name("personReader")
        .resource(new FileSystemResource(inputFile))
        .delimited()
        .names("firstName", "lastName")
        .targetType(Person.class)
        .build();
}
```

## JobOperator

Provides a simple interface for starting, stopping, restarting, and abandoning jobs:

```java
@Autowired
private JobOperator jobOperator;

public void manageJobs() throws Exception {
    // Start a job
    JobExecution exec = jobOperator.start("importUserJob",
        "inputFile=data/input.csv,runDate=2026-05-26");

    // Stop a running job
    jobOperator.stop(exec.getExecutionId());

    // Restart a failed job
    jobOperator.restart(exec.getExecutionId());

    // Abandon a failed execution (mark as abandoned, not restartable)
    jobOperator.abandon(exec.getExecutionId());

    // Start next instance (increment job parameters)
    jobOperator.startNextInstance("importUserJob");
}
```

## JobExplorer

Query batch metadata programmatically:

```java
@Autowired
private JobExplorer jobExplorer;

public void exploreJobs() {
    // Get all job instances for a job name
    List<JobInstance> instances = jobExplorer.getJobInstances("importUserJob", 0, 10);

    // Get job executions for an instance
    List<JobExecution> executions = jobExplorer.getJobExecutions(instance);

    // Get step executions for a job execution
    Collection<StepExecution> stepExecutions = jobExplorer.getStepExecutions(execution.getExecutionId());

    // Get running jobs
    Set<JobExecution> running = jobExplorer.findRunningJobExecutions("importUserJob");
}
```

## Parallel Steps

Execute steps in parallel using a flow:

```java
@Bean
public Job parallelJob(JobRepository jobRepository,
                       Step stepA,
                       Step stepB,
                       Step stepC) {
    Flow flow1 = new FlowBuilder<Flow>("flow1")
        .start(stepA)
        .next(stepB)
        .build();

    return new JobBuilder("parallelJob", jobRepository)
        .start(flow1)
        .split(new SimpleAsyncTaskExecutor())
        .add(flow1, new FlowBuilder<Flow>("flow2").start(stepC).build())
        .end()
        .build();
}
```

## Restart Configuration

```java
// Prevent restart (job cannot be restarted after completion/failure)
@Bean
public Job nonRestartableJob(JobRepository jobRepository, Step step) {
    return new JobBuilder("nonRestartableJob", jobRepository)
        .preventRestart()
        .start(step)
        .build();
}

// Start from beginning on restart (ignore previous execution context)
@Bean
public Step restartFromStartStep(JobRepository jobRepository,
                                 PlatformTransactionManager transactionManager,
                                 ItemReader<Foo> reader,
                                 ItemWriter<Foo> writer) {
    return new StepBuilder("restartFromStartStep", jobRepository)
        .<Foo, Foo>chunk(10, transactionManager)
        .reader(reader)
        .writer(writer)
        .allowStartIfComplete(true)   // Always execute, even if previously completed
        .startLimit(5)                // Max 5 attempts
        .build();
}
```
