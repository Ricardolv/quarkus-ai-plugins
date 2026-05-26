# Testing

## Overview

Spring Batch provides dedicated testing utilities in the `spring-batch-test` module. This reference covers unit testing individual components and integration testing complete job flows.

## Dependencies

```xml
<dependency>
    <groupId>org.springframework.batch</groupId>
    <artifactId>spring-batch-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

```groovy
testImplementation 'org.springframework.batch:spring-batch-test'
testImplementation 'org.springframework.boot:spring-boot-starter-test'
```

## Unit Testing ItemReader

```java
class FlatFileItemReaderTest {

    @Test
    void shouldReadItemsFromCsv() {
        FlatFileItemReader<Person> reader = new FlatFileItemReaderBuilder<Person>()
            .name("personReader")
            .resource(new ClassPathResource("test-data.csv"))
            .delimited()
            .names("firstName", "lastName")
            .targetType(Person.class)
            .build();

        reader.open(new ExecutionContext());

        Person person1 = reader.read();
        assertThat(person1.getFirstName()).isEqualTo("John");
        assertThat(person1.getLastName()).isEqualTo("Doe");

        Person person2 = reader.read();
        assertThat(person2.getFirstName()).isEqualTo("Jane");

        reader.close();
    }

    @Test
    void shouldReturnNullWhenExhausted() {
        FlatFileItemReader<Person> reader = new FlatFileItemReaderBuilder<Person>()
            .name("emptyReader")
            .resource(new ByteArrayResource("".getBytes()))
            .targetType(Person.class)
            .build();

        reader.open(new ExecutionContext());
        assertThat(reader.read()).isNull();
        reader.close();
    }
}
```

## Unit Testing ItemProcessor

```java
class PersonItemProcessorTest {

    private final PersonItemProcessor processor = new PersonItemProcessor();

    @Test
    void shouldTransformPerson() {
        PersonInput input = new PersonInput();
        input.setFirstName("John");
        input.setLastName("Doe");

        Person result = processor.process(input);

        assertThat(result.getFullName()).isEqualTo("John Doe");
        assertThat(result.getFirstName()).isEqualTo("John");
    }

    @Test
    void shouldReturnNullForInvalidItem() {
        PersonInput input = new PersonInput();
        input.setFirstName("");
        input.setLastName("Doe");

        Person result = processor.process(input);

        assertThat(result).isNull();  // Filtered out
    }
}
```

## Unit Testing ItemWriter

```java
class JdbcBatchItemWriterTest {

    @Autowired
    private DataSource dataSource;

    @Test
    void shouldWriteBatch() {
        JdbcBatchItemWriter<Person> writer = new JdbcBatchItemWriterBuilder<Person>()
            .dataSource(dataSource)
            .sql("INSERT INTO people (first_name, last_name) VALUES (:firstName, :lastName)")
            .beanMapped()
            .build();

        Person p1 = new Person("John", "Doe");
        Person p2 = new Person("Jane", "Doe");

        writer.write(new Chunk<>(List.of(p1, p2)));

        List<Person> saved = jdbcTemplate.query(
            "SELECT * FROM people",
            (rs, row) -> new Person(rs.getString("first_name"), rs.getString("last_name")));

        assertThat(saved).hasSize(2);
    }
}
```

## Integration Testing with JobLauncherTestUtils

```java
@SpringBootTest
@JobScopeTest  // Enable JobScope/StepScope
class BatchJobIntegrationTest {

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    @Test
    void shouldCompleteJobSuccessfully() {
        // Given
        JobParameters params = new JobParametersBuilder()
            .addString("inputFile", "classpath:test-data.csv")
            .addString("runDate", "2026-05-26")
            .toJobParameters();

        // When
        JobExecution jobExecution = jobLauncherTestUtils.launchJob(params);

        // Then
        assertThat(jobExecution.getStatus()).isEqualTo(BatchStatus.COMPLETED);
        assertThat(jobExecution.getExitStatus().getExitCode())
            .isEqualTo(ExitStatus.COMPLETED.getExitCode());
    }

    @Test
    void shouldFailWithInvalidInput() {
        JobParameters params = new JobParametersBuilder()
            .addString("inputFile", "classpath:invalid-data.csv")
            .toJobParameters();

        JobExecution jobExecution = jobLauncherTestUtils.launchJob(params);

        assertThat(jobExecution.getStatus()).isEqualTo(BatchStatus.FAILED);
    }
}
```

## Testing Individual Steps

```java
@SpringBootTest
class StepIntegrationTest {

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    @Test
    void shouldExecuteStepSuccessfully() {
        JobExecution jobExecution = jobLauncherTestUtils.launchStep("step1");

        assertThat(jobExecution.getStatus()).isEqualTo(BatchStatus.COMPLETED);

        StepExecution stepExecution = jobExecution.getStepExecutions().iterator().next();
        assertThat(stepExecution.getReadCount()).isPositive();
        assertThat(stepExecution.getWriteCount()).isPositive();
        assertThat(stepExecution.getSkipCount()).isZero();
    }

    @Test
    void shouldSkipInvalidRecords() {
        JobExecution jobExecution = jobLauncherTestUtils.launchStep("stepWithSkip");

        StepExecution step = jobExecution.getStepExecutions().iterator().next();
        assertThat(step.getSkipCount()).isGreaterThan(0);
        assertThat(step.getWriteCount()).isEqualTo(3);  // Only 3 valid records
    }
}
```

## StepScopeTestExecutionListener

Enables `@StepScope` beans in tests (auto-configured with `@JobScopeTest`):

```java
@SpringBootTest
@JobScopeTest
class StepScopeTest {

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    @Test
    void shouldHandleLateBinding() {
        JobParameters params = new JobParametersBuilder()
            .addString("inputFile", "classpath:input.csv")
            .toJobParameters();

        // StepScope beans are resolved with the provided JobParameters
        JobExecution execution = jobLauncherTestUtils.launchStep("importStep", params);

        assertThat(execution.getStatus()).isEqualTo(BatchStatus.COMPLETED);
    }
}
```

## JobRepositoryTestUtils

Clean up test data between tests:

```java
@SpringBootTest
class BatchTestWithCleanup {

    @Autowired
    private JobRepositoryTestUtils jobRepositoryTestUtils;

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    @BeforeEach
    void setUp() {
        jobRepositoryTestUtils.removeJobExecutions();
    }

    @Test
    void shouldRunMultipleTimes() {
        JobParameters params1 = new JobParametersBuilder()
            .addString("runDate", "2026-05-26")
            .toJobParameters();

        JobExecution first = jobLauncherTestUtils.launchJob(params1);
        assertThat(first.getStatus()).isEqualTo(BatchStatus.COMPLETED);

        // Different JobParameters -> different JobInstance
        JobParameters params2 = new JobParametersBuilder()
            .addString("runDate", "2026-05-27")
            .toJobParameters();

        JobExecution second = jobLauncherTestUtils.launchJob(params2);
        assertThat(second.getStatus()).isEqualTo(BatchStatus.COMPLETED);
    }
}
```

## Testing Retry and Skip Scenarios

```java
@Test
void shouldRetryOnTransientError() {
    // Configure a reader that fails on the 3rd item
    ItemReader<String> reader = new ItemReader<>() {
        private int count = 0;

        @Override
        public String read() {
            count++;
            if (count == 3) {
                throw new DeadlockLoserDataAccessException("Deadlock", null);
            }
            return count <= 5 ? "item" + count : null;
        }
    };

    JobExecution execution = jobLauncherTestUtils.launchStep("retryStep");
    StepExecution step = execution.getStepExecutions().iterator().next();

    assertThat(step.getStatus()).isEqualTo(BatchStatus.COMPLETED);
    assertThat(step.getRollbackCount()).isGreaterThan(0);
    assertThat(step.getWriteCount()).isEqualTo(4);  // Items 1,2,4,5 (3 retried)
}

@Test
void shouldSkipAfterMaxRetries() {
    // Always failing reader
    ItemReader<String> failingReader = new ItemReader<>() {
        @Override
        public String read() {
            throw new FlatFileParseException("Parse error", new RuntimeException());
        }
    };

    // Step with skip limit 5 and skip on FlatFileParseException
    JobExecution execution = jobLauncherTestUtils.launchStep("skipStep");
    StepExecution step = execution.getStepExecutions().iterator().next();

    assertThat(step.getSkipCount()).isEqualTo(5);
    assertThat(step.getStatus()).isEqualTo(BatchStatus.COMPLETED);
}
```

## Testing Conditional Flow

```java
@SpringBootTest
class ConditionalFlowTest {

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    @Test
    void shouldExecuteFailurePath() {
        // The job has: stepA (always fails for test data) -> on("FAILED") -> stepB
        JobParameters params = new JobParametersBuilder()
            .addString("triggerFailure", "true")
            .toJobParameters();

        JobExecution execution = jobLauncherTestUtils.launchJob(params);

        // stepB was executed as failure handler
        assertThat(execution.getStatus()).isEqualTo(BatchStatus.COMPLETED);

        // Verify stepB executed
        StepExecution stepB = execution.getStepExecutions().stream()
            .filter(se -> se.getStepName().equals("stepB"))
            .findFirst()
            .orElseThrow(() -> new AssertionError("stepB should have run"));
        assertThat(stepB).isNotNull();
    }
}
```

## Meta-Inf / Auto-Configuration for Tests

```java
@SpringBootTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.ANY)
@JobScopeTest
class BatchConfigTest {
    // AutoConfigured with in-memory database for JobRepository
    // @JobScopeTest enables StepScope and JobScope resolution
}
```

## Configuration Test Context

```java
@SpringBootTest(classes = {BatchTestConfiguration.class})
class BatchJobTest {

    @TestConfiguration
    static class BatchTestConfiguration {
        @Bean
        public DataSource dataSource() {
            return new EmbeddedDatabaseBuilder()
                .setType(EmbeddedDatabaseType.H2)
                .addScript("classpath:org/springframework/batch/core/schema-h2.sql")
                .build();
        }

        @Bean
        public PlatformTransactionManager transactionManager(DataSource ds) {
            return new DataSourceTransactionManager(ds);
        }
    }

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    @Test
    void contextLoads() {
        assertThat(jobLauncherTestUtils).isNotNull();
    }
}
```
