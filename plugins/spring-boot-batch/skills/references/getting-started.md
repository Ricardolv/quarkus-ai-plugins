# Getting Started with Spring Batch 6.0

## Overview

Spring Batch 6.0.3 provides a lightweight, comprehensive framework for building robust batch applications. This reference covers project setup, the domain model, infrastructure, and your first batch job.

## Dependency Setup

### Spring Boot Starter

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-batch</artifactId>
</dependency>
```

This starter pulls in:
- `spring-boot-starter` — Spring Boot auto-configuration
- `spring-batch-core` — Core batch framework (`Job`, `Step`, `JobLauncher`, `JobRepository`)
- `spring-batch-infrastructure` — Item readers, writers, repeat, retry infrastructure
- `spring-batch-integration` — Spring Integration support (optional, included transitively)

### Database Driver

Spring Batch requires a relational database for its metadata tables. Add your preferred driver:

```xml
<!-- H2 for development/testing -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- PostgreSQL for production -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

### Gradle

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-batch'
    runtimeOnly 'com.h2database:h2'
    testImplementation 'org.springframework.batch:spring-batch-test'
}
```

## @EnableBatchProcessing

The `@EnableBatchProcessing` annotation on a `@Configuration` class triggers auto-configuration of the batch infrastructure:

```java
@SpringBootApplication
@EnableBatchProcessing
public class BatchApplication {
    public static void main(String[] args) {
        SpringApplication.run(BatchApplication.class, args);
    }
}
```

This annotation automatically provides:
- `JobRepository` — Persistence for batch metadata
- `JobLauncher` — Starts jobs
- `JobRegistry` — Registers jobs
- `PlatformTransactionManager` — Transaction management for steps
- `JobBuilderFactory` — Builder for creating jobs
- `StepBuilderFactory` — Builder for creating steps

Alternatively, configure manually:

```java
@Configuration
public class BatchInfrastructureConfig {

    @Bean
    public JobRepository jobRepository(DataSource dataSource,
                                       PlatformTransactionManager transactionManager) {
        return new JobRepositoryFactoryBean()
            .setDataSource(dataSource)
            .setTransactionManager(transactionManager)
            .setDatabaseType(DatabaseType.POSTGRES.getProductName())
            .getObject();
    }

    @Bean
    public JobLauncher jobLauncher(JobRepository jobRepository) {
        return new TaskExecutorJobLauncher() {{
            setJobRepository(jobRepository);
            setTaskExecutor(new SimpleAsyncTaskExecutor());
        }};
    }
}
```

## Domain Model

### Core Concepts

```
Job (container for Steps)
 ├── JobInstance (logical run, identified by JobParameters)
 │    └── JobExecution (single attempt to run the Job)
 │         ├── Status (COMPLETED, FAILED, STARTED, etc.)
 │         ├── StartTime / EndTime
 │         ├── ExitStatus (exit code returned to caller)
 │         └── ExecutionContext (persistent key/value state)
 └── Step (phase of a Job)
      └── StepExecution (single attempt to run the Step)
           ├── ReadCount / WriteCount / CommitCount / RollbackCount
           ├── ReadSkipCount / ProcessSkipCount / WriteSkipCount / FilterCount
           └── ExecutionContext

ItemReader → [ItemProcessor] → ItemWriter
```

### JobInstance

A `JobInstance` is the logical run of a job, identified by `Job` + identifying `JobParameters`. Each day's run of a daily job is a separate `JobInstance`.

### JobParameters

Parameters that identify and distinguish `JobInstance` runs:

```java
JobParameters params = new JobParametersBuilder()
    .addString("inputFile", "data/input.csv")
    .addDate("runDate", new Date())
    .addLong("version", 1L)
    .addDouble("threshold", 0.5)
    .toJobParameters();
```

Parameters can be **identifying** (contribute to `JobInstance` identity) or **non-identifying**:

```java
// Non-identifying parameter (does not affect JobInstance identity)
new JobParametersBuilder()
    .addString("inputFile", "data/input.csv", false)  // false = non-identifying
    .toJobParameters();
```

### JobExecution

A single attempt to run a `Job`. If the job fails and is restarted, a new `JobExecution` is created but the same `JobInstance` is used.

### StepExecution

A single attempt to execute a `Step`. Tracks read/write/commit/rollback/skip counts.

### ExecutionContext

Key/value bag persisted between executions for restart state:

```java
// In ItemReader or ItemStream:
executionContext.putLong("linesRead", currentLineCount);

// On restart
long linesRead = executionContext.getLong("linesRead");
```

## Metadata Schema

Spring Batch requires the following tables (auto-created for embedded databases):

| Table | Purpose |
|-------|---------|
| `BATCH_JOB_INSTANCE` | JobInstance records |
| `BATCH_JOB_EXECUTION_PARAMS` | Job parameters |
| `BATCH_JOB_EXECUTION` | JobExecution records |
| `BATCH_STEP_EXECUTION` | StepExecution records |
| `BATCH_STEP_EXECUTION_CONTEXT` | Step-level ExecutionContext |
| `BATCH_JOB_EXECUTION_CONTEXT` | Job-level ExecutionContext |

For production, use the provided schema scripts:
- `org/springframework/batch/core/schema-postgresql.sql`
- `org/springframework/batch/core/schema-mysql.sql`
- `org/springframework/batch/core/schema-oracle.sql`

## Your First Batch Job

### Domain Classes

```java
// Input record (from CSV)
public class PersonInput {
    private String firstName;
    private String lastName;

    // getters and setters
}

// Output record (to database)
@Entity
public class Person {
    @Id @GeneratedValue
    private Long id;
    private String firstName;
    private String lastName;
    private String fullName;

    // getters and setters
}
```

### ItemReader (Flat File)

```java
@Bean
public FlatFileItemReader<PersonInput> reader() {
    return new FlatFileItemReaderBuilder<PersonInput>()
        .name("personItemReader")
        .resource(new ClassPathResource("sample-data.csv"))
        .delimited()
        .names("firstName", "lastName")
        .targetType(PersonInput.class)
        .build();
}
```

### ItemProcessor

```java
@Component
public class PersonItemProcessor implements ItemProcessor<PersonInput, Person> {

    @Override
    public Person process(PersonInput input) {
        Person person = new Person();
        person.setFirstName(input.getFirstName());
        person.setLastName(input.getLastName());
        person.setFullName(input.getFirstName() + " " + input.getLastName());
        return person;
    }
}
```

### ItemWriter (JPA)

```java
@Bean
public JpaItemWriter<Person> writer(EntityManagerFactory entityManagerFactory) {
    return new JpaItemWriterBuilder<Person>()
        .entityManagerFactory(entityManagerFactory)
        .build();
}
```

### Job Configuration

```java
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
                      ItemReader<PersonInput> reader,
                      ItemProcessor<PersonInput, Person> processor,
                      ItemWriter<Person> writer) {
        return new StepBuilder("step1", jobRepository)
            .<PersonInput, Person>chunk(10, transactionManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .build();
    }
}
```

### Job Completion Listener

```java
@Component
public class JobCompletionNotificationListener
        implements JobExecutionListener {

    @Override
    public void beforeJob(JobExecution jobExecution) {
        System.out.println("Job started: " + jobExecution.getJobInstance().getJobName());
    }

    @Override
    public void afterJob(JobExecution jobExecution) {
        if (jobExecution.getStatus() == BatchStatus.COMPLETED) {
            System.out.println("Job completed successfully");
        }
    }
}
```

### Running the Job

```bash
# Runs on application startup by default when using CommandLineRunner
mvn spring-boot:run

# Or via JobLauncher
@Autowired
private JobLauncher jobLauncher;

@Autowired
private Job importUserJob;

public void runJob() {
    JobParameters params = new JobParametersBuilder()
        .addString("inputFile", "data/input.csv")
        .toJobParameters();
    jobLauncher.run(importUserJob, params);
}
```

## Configuration Properties

```properties
# Spring Batch
spring.batch.job.enabled=true               # Auto-run jobs on startup
spring.batch.job.names=importUserJob        # Comma-separated job names to auto-run
spring.batch.jdbc.initialize-schema=always  # EMBEDDED, ALWAYS, NEVER
spring.batch.jdbc.schema=classpath:org/springframework/batch/core/schema-postgresql.sql

# DataSource (for JobRepository)
spring.datasource.url=jdbc:postgresql://localhost:5432/batchdb
spring.datasource.username=user
spring.datasource.password=pass
spring.datasource.driver-class-name=org.postgresql.Driver
```

## JobLauncher

```java
// Synchronous (blocks until job completes)
@Autowired
private JobLauncher jobLauncher;

JobExecution execution = jobLauncher.run(job, params);

// Asynchronous (returns immediately)
TaskExecutorJobLauncher asyncLauncher = new TaskExecutorJobLauncher();
asyncLauncher.setJobRepository(jobRepository);
asyncLauncher.setTaskExecutor(new SimpleAsyncTaskExecutor());
asyncLauncher.afterPropertiesSet();
JobExecution execution = asyncLauncher.run(job, params);
```
