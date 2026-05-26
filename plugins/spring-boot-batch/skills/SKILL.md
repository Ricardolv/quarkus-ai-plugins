---
name: spring-boot-batch
description: Expert guidance for building batch processing applications with Spring Boot and Spring Batch. Use when creating Job/Step configurations with chunk-oriented or tasklet-based processing; implementing ItemReader, ItemProcessor, and ItemWriter for file, database, or message I/O; setting up flat file, JSON, or XML reading/writing; configuring skip, retry, and commit interval policies; controlling job flow with conditional, sequential, or parallel steps; scaling batch jobs with multi-threaded steps, partitioning, or remote chunking; integrating with Spring Integration for event-driven launching; monitoring jobs with Micrometer and Java Flight Recorder; or testing batch components with Spring Batch test utilities. Follows Spring Batch 6.0 conventions.
---

# Spring Boot Batch

## Overview

Expert guidance for building batch processing applications with **Spring Boot 4** and **Spring Batch 6.0.3**. Spring Batch provides a lightweight, comprehensive framework for developing robust batch applications essential for daily enterprise operations — from simple file-to-database loads to complex, high-volume data transformations.

**Key Capabilities:**
- Chunk-oriented processing (read-process-write) and `Tasklet`-based steps
- `Job`, `Step`, `JobInstance`, `JobExecution`, `StepExecution` domain model
- `JobLauncher`, `JobOperator`, `JobRepository` infrastructure
- Flat file reading/writing (`FlatFileItemReader`, `FlatFileItemWriter`, `FieldSet`)
- JSON reading/writing (`JsonItemReader`, `JsonFileItemWriter`)
- XML reading/writing (`StaxEventItemReader`, `StaxEventItemWriter`)
- Database reading/writing (`JdbcCursorItemReader`, `JpaPagingItemReader`, `JdbcBatchItemWriter`, `JpaItemWriter`)
- `ItemProcessor` with chaining, filtering, and validation
- Skip, retry, and rollback policies
- Commit interval and transaction management
- Conditional, sequential, and parallel step flows
- Multi-threaded steps, partitioning, and remote chunking
- Late binding of job/step attributes
- Spring Batch Integration (event-driven job launching, async processors)
- Micrometer metrics and Java Flight Recorder observability
- Job registry, `JobScope`/`StepScope`, and late binding
- Comprehensive metadata schema (`BATCH_JOB_INSTANCE`, `BATCH_STEP_EXECUTION`, etc.)
- Common batch patterns (driving queries, validating input, handling large files)
- Testing with `JobLauncherTestUtils`, `StepScopeTestExecutionListener`, `JobRepositoryTestUtils`

## When to Use

**Setup & Configuration:**
- "Create a new batch-processing job with Spring Boot 4"
- "Configure a JobRepository with a data source"
- "Set up the Spring Batch metadata tables"
- "Enable batch processing with @EnableBatchProcessing"
- "Use JobScope or StepScope for late-bound attributes"

**Jobs & Steps:**
- "Define a chunk-oriented step with reader, processor, and writer"
- "Create a Tasklet-based step for single-operation tasks"
- "Control step flow with conditional transitions (on/to/from/stop/fail/end)"
- "Configure commit interval and transaction attributes"
- "Set up restart, skip, and retry logic for fault tolerance"
- "Inherit step configuration from a parent step"
- "Register ItemStream listeners with a step"

**Item Readers & Writers:**
- "Read a CSV file with FlatFileItemReader and FieldSetMapper"
- "Write records to a CSV file with FlatFileItemWriter and LineAggregator"
- "Read JSON data with JsonItemReader"
- "Read from a database with JdbcCursorItemReader or JpaPagingItemReader"
- "Write to a database with JdbcBatchItemWriter or JpaItemWriter"
- "Process items with ItemProcessor chaining and filtering"
- "Skip malformed records during read or write"
- "Create custom ItemReader or ItemWriter"

**Scaling & Performance:**
- "Run a Step with multiple threads"
- "Partition a Step for parallel processing by region or range"
- "Use remote chunking to distribute work across processes"
- "Configure retry with exponential backoff"
- "Use RepeatOperations for efficient polling"

**Integration:**
- "Launch batch jobs from Spring Integration messages"
- "Process items asynchronously with AsyncItemProcessor / AsyncItemWriter"
- "Provide feedback with Spring Integration informational messages"
- "Externalize batch execution to remote workers"

**Monitoring:**
- "Monitor batch metrics with Micrometer"
- "Record batch execution with Java Flight Recorder"
- "Query the batch metadata tables for job status"
- "Use JobExplorer to inspect job executions programmatically"

**Testing:**
- "Test a Step with StepScopeTestExecutionListener"
- "Write a unit test for ItemReader, ItemProcessor, or ItemWriter"
- "Test job flow end-to-end"
- "Clean up test data with JobRepositoryTestUtils"

## Getting Started

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-batch</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<!-- For flat file I/O -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableBatchProcessing
public class BatchApplication {

    public static void main(String[] args) {
        SpringApplication.run(BatchApplication.class, args);
    }
}

@Configuration
public class BatchConfig {

    @Bean
    public Job importUserJob(JobRepository jobRepository,
                             Step step1,
                             JobCompletionNotificationListener listener) {
        return new JobBuilder("importUserJob", jobRepository)
            .listener(listener)
            .start(step1)
            .build();
    }

    @Bean
    public Step step1(JobRepository jobRepository,
                      PlatformTransactionManager transactionManager,
                      ItemReader<Person> reader,
                      ItemProcessor<Person, Person> processor,
                      ItemWriter<Person> writer) {
        return new StepBuilder("step1", jobRepository)
            .<Person, Person>chunk(10, transactionManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .build();
    }
}
```

## References

This skill bundles the following reference files:

- **[getting-started.md](./references/getting-started.md)** — Setup, @EnableBatchProcessing, JobRepository, JobLauncher, first chunk-oriented job, metadata schema, configuration properties
- **[jobs-steps.md](./references/jobs-steps.md)** — Job and Step configuration, chunk-oriented processing, TaskletStep, commit interval, skip/retry logic, transaction attributes, step flow (conditional, sequential, parallel), parent step inheritance, ItemStream registration, late binding, JobScope/StepScope, JobOperator, JobExplorer
- **[readers-writers.md](./references/readers-writers.md)** — ItemReader, ItemProcessor, ItemWriter interfaces and all bundled implementations: flat files (FieldSet, FixedLength, Delimited), JSON, XML, database (JDBC cursor/paging, JPA, Hibernate, StoredProcedure), multi-file input, custom readers/writers, ItemProcessor chaining, filtering, validation, reusing existing services, process indicator pattern
- **[enterprise.md](./references/enterprise.md)** — Multi-threaded steps, parallel steps, partitioning, remote chunking, repeat/retry policies, Spring Batch Integration (job launching gateway, async processors, externalizing execution), Micrometer metrics, Java Flight Recorder, common batch patterns (driving queries, large file handling, input validation, footers, multi-line records)
- **[testing.md](./references/testing.md)** — Unit testing ItemReaders/ItemProcessors/ItemWriters, integration testing with JobLauncherTestUtils, StepScopeTestExecutionListener, JobRepositoryTestUtils, testing end-to-end job flows, testing skip/retry scenarios, testing conditional flows

## Related Skills

- **spring-boot-expert** — General Spring Boot guidance including basic batch setup
- **spring-boot-async-expert** — Asynchronous processing patterns that complement batch jobs
- **spring-boot-statemachine** — State machine modeling (useful for workflow-driven batch orchestration)
