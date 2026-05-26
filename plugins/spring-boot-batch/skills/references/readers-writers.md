# ItemReaders & ItemWriters

## Overview

Spring Batch provides rich I/O abstractions through `ItemReader`, `ItemProcessor`, and `ItemWriter`. This reference covers all bundled implementations for flat files, JSON, XML, databases, and how to create custom readers/writers.

## ItemReader Interface

```java
@FunctionalInterface
public interface ItemReader<T> {
    T read() throws Exception;
    // Return null when data is exhausted
}
```

Key contract: `read()` returns one item at a time, `null` when exhausted.

## ItemWriter Interface

```java
@FunctionalInterface
public interface ItemWriter<T> {
    void write(Chunk<? extends T> chunk) throws Exception;
}
```

Key contract: `write()` receives a `Chunk` (list of items) and writes them in a batch.

## ItemProcessor Interface

```java
@FunctionalInterface
public interface ItemProcessor<I, O> {
    O process(I item) throws Exception;
    // Return null to filter out the item
}
```

Key contract: Transform or validate. Return `null` to filter the item (not written).

## Flat File Reading/Writing

### Delimited File Reader (CSV)

```java
@Bean
@StepScope
public FlatFileItemReader<Person> reader(
        @Value("#{jobParameters['inputFile']}") String inputFile) {
    return new FlatFileItemReaderBuilder<Person>()
        .name("personReader")
        .resource(new FileSystemResource(inputFile))
        .delimited()
        .delimiter(",")                    // Default: comma
        .names("firstName", "lastName", "email", "age")
        .targetType(Person.class)
        .linesToSkip(1)                    // Skip header
        .strict(true)                      // Fail if file not found
        .maxItemCount(10000)               // Max items to read
        .build();
}
```

### Fixed-Width File Reader

```java
@Bean
public FlatFileItemReader<Order> fixedWidthReader() {
    return new FlatFileItemReaderBuilder<Order>()
        .name("orderReader")
        .resource(new FileSystemResource("orders.txt"))
        .fixedLength()
        .columns(new Range(1, 10), new Range(11, 20), new Range(21, 30))
        .names("orderId", "customerName", "amount")
        .targetType(Order.class)
        .build();
}
```

### Custom FieldSetMapper

```java
@Bean
public FlatFileItemReader<Person> readerWithMapper() {
    return new FlatFileItemReaderBuilder<Person>()
        .name("personReader")
        .resource(new FileSystemResource("data.txt"))
        .delimited()
        .names("firstName", "lastName")
        .fieldSetMapper(new FieldSetMapper<Person>() {
            @Override
            public Person mapFieldSet(FieldSet fieldSet) {
                Person p = new Person();
                p.setFirstName(fieldSet.readString("firstName"));
                p.setLastName(fieldSet.readString("lastName"));
                p.setFullName(fieldSet.readString("firstName") + " " + fieldSet.readString("lastName"));
                return p;
            }
        })
        .build();
}
```

### Delimited File Writer (CSV)

```java
@Bean
public FlatFileItemWriter<Person> csvWriter() {
    return new FlatFileItemWriterBuilder<Person>()
        .name("personWriter")
        .resource(new FileSystemResource("output.csv"))
        .delimited()
        .delimiter(",")
        .names("firstName", "lastName", "email")
        .shouldDeleteIfExists(true)
        .append(false)
        .headerCallback(writer -> writer.write("firstName,lastName,email"))
        .footerCallback(writer -> writer.write("END"))
        .build();
}
```

### Custom LineAggregator

```java
@Bean
public FlatFileItemWriter<Person> customWriter() {
    return new FlatFileItemWriterBuilder<Person>()
        .name("personWriter")
        .resource(new FileSystemResource("output.txt"))
        .lineAggregator(item ->
            item.getFirstName() + "|" + item.getLastName() + "|" + item.getEmail())
        .build();
}
```

### Multi-File Input

```java
@Bean
public MultiResourceItemReader<Person> multiFileReader() {
    return new MultiResourceItemReaderBuilder<Person>()
        .name("multiFileReader")
        .resources(new Resource[]{
            new FileSystemResource("data/file1.csv"),
            new FileSystemResource("data/file2.csv")
        })
        .delegate(flatFileReader())  // Delegate to FlatFileItemReader
        .strict(true)
        .build();
}
```

## JSON Reading/Writing

### JSON Item Reader

```java
@Bean
public JsonItemReader<Person> jsonReader() {
    return new JsonItemReaderBuilder<Person>()
        .name("personJsonReader")
        .resource(new FileSystemResource("data/people.json"))
        .jsonObjectMarshaller(new JacksonJsonObjectMarshaller<>())
        .targetType(Person.class)
        .build();
}
```

JSON format expected:

```json
[
  {"firstName": "John", "lastName": "Doe"},
  {"firstName": "Jane", "lastName": "Doe"}
]
```

### JSON File Item Writer

```java
@Bean
public JsonFileItemWriter<Person> jsonWriter() {
    return new JsonFileItemWriterBuilder<Person>()
        .name("personJsonWriter")
        .resource(new FileSystemResource("output.json"))
        .jsonObjectMarshaller(new JacksonJsonObjectMarshaller<>())
        .build();
}
```

## XML Reading/Writing

### XML Item Reader (StAX)

```java
@Bean
public StaxEventItemReader<Person> xmlReader() {
    return new StaxEventItemReaderBuilder<Person>()
        .name("personXmlReader")
        .resource(new FileSystemResource("data/people.xml"))
        .rootTagName("person")
        .addFragmentRootElementName("person")
        .unmarshaller(new Jackson2ObjectMapperFactoryBean<>().createInstance())
        .build();
}
```

XML format expected:

```xml
<records>
    <person>
        <firstName>John</firstName>
        <lastName>Doe</lastName>
    </person>
</records>
```

### XML Item Writer (StAX)

```java
@Bean
public StaxEventItemWriter<Person> xmlWriter() {
    return new StaxEventItemWriterBuilder<Person>()
        .name("personXmlWriter")
        .resource(new FileSystemResource("output.xml"))
        .marshaller(new Jackson2ObjectMapperFactoryBean<>().createInstance())
        .rootTagName("records")
        .overwriteOutput(true)
        .build();
}
```

## Database Reading

### JDBC Cursor ItemReader

Opens a single cursor and streams rows one at a time. Requires an open connection.

```java
@Bean
@StepScope
public JdbcCursorItemReader<Person> jdbcCursorReader(DataSource dataSource) {
    return new JdbcCursorItemReaderBuilder<Person>()
        .name("personReader")
        .dataSource(dataSource)
        .sql("SELECT id, first_name, last_name FROM people WHERE status = ?")
        .preparedStatementSetter(new ArgumentPreparedStatementSetter(new Object[] {"ACTIVE"}))
        .rowMapper((rs, rowNum) -> {
            Person p = new Person();
            p.setId(rs.getLong("id"));
            p.setFirstName(rs.getString("first_name"));
            p.setLastName(rs.getString("last_name"));
            return p;
        })
        .fetchSize(100)
        .build();
}
```

### JDBC Paging ItemReader

Uses multiple SQL queries with LIMIT/OFFSET. Better for restartability.

```java
@Bean
@StepScope
public JdbcPagingItemReader<Person> jdbcPagingReader(DataSource dataSource,
                                                      PagingQueryProvider provider) {
    return new JdbcPagingItemReaderBuilder<Person>()
        .name("personPagingReader")
        .dataSource(dataSource)
        .queryProvider(provider)
        .rowMapper((rs, rowNum) -> { /* map row */ })
        .pageSize(500)
        .build();
}

@Bean
public PagingQueryProvider pagingQueryProvider(DataSource dataSource) throws Exception {
    SqlPagingQueryProviderFactoryBean factory = new SqlPagingQueryProviderFactoryBean();
    factory.setDataSource(dataSource);
    factory.setSelectClause("SELECT id, first_name, last_name");
    factory.setFromClause("FROM people");
    factory.setWhereClause("WHERE status = 'ACTIVE'");
    factory.setSortKey("id");
    return factory.getObject();
}
```

### JPA Paging ItemReader

```java
@Bean
@StepScope
public JpaPagingItemReader<Person> jpaPagingReader(EntityManagerFactory emf) {
    return new JpaPagingItemReaderBuilder<Person>()
        .name("personJpaReader")
        .entityManagerFactory(emf)
        .queryString("SELECT p FROM Person p WHERE p.status = 'ACTIVE' ORDER BY p.id")
        .pageSize(500)
        .build();
}
```

### Repository ItemReader

```java
@Bean
@StepScope
public RepositoryItemReader<Person> repositoryReader(PersonRepository repository) {
    return new RepositoryItemReaderBuilder<Person>()
        .name("personRepoReader")
        .repository(repository)
        .methodName("findAll")
        .pageSize(100)
        .sorts(Map.of("id", Sort.Direction.ASC))
        .build();
}
```

## Database Writing

### JDBC Batch ItemWriter

```java
@Bean
public JdbcBatchItemWriter<Person> jdbcWriter(DataSource dataSource) {
    return new JdbcBatchItemWriterBuilder<Person>()
        .dataSource(dataSource)
        .sql("INSERT INTO people (first_name, last_name) VALUES (:firstName, :lastName)")
        .beanMapped()
        .assertUpdates(true)   // Fail if no rows affected
        .build();
}
```

### JPA Item Writer

```java
@Bean
public JpaItemWriter<Person> jpaWriter(EntityManagerFactory emf) {
    return new JpaItemWriterBuilder<Person>()
        .entityManagerFactory(emf)
        .usePersist(false)  // false = merge, true = persist
        .build();
}
```

## ItemProcessor Chaining

```java
@Component
public class CompositeProcessor implements ItemProcessor<Person, Person> {

    private final CompositeItemProcessor<Person, Person> delegate;

    public CompositeProcessor() {
        delegate = new CompositeItemProcessor<>(
            List.of(
                new ValidationProcessor(),
                new TransformationProcessor(),
                new EnrichmentProcessor()
            )
        );
    }

    @Override
    public Person process(Person item) {
        return delegate.process(item);
    }
}
```

### ValidatingItemProcessor

```java
@Bean
public ValidatingItemProcessor<Person> validatingProcessor() {
    ValidatingItemProcessor<Person> processor = new ValidatingItemProcessor<>(
        new BeanValidatingValidator<>()
    );
    processor.setFilter(true);  // Filter invalid items instead of throwing
    return processor;
}
```

### ItemProcessorAdapter (Reusing Existing Services)

```java
@Service
public class ExistingService {
    public Person transform(Person person) {
        person.setFullName(person.getFirstName() + " " + person.getLastName());
        return person;
    }
}

@Bean
public ItemProcessorAdapter<Person, Person> adapter(ExistingService service) {
    ItemProcessorAdapter<Person, Person> adapter = new ItemProcessorAdapter<>();
    adapter.setTargetObject(service);
    adapter.setTargetMethod("transform");
    return adapter;
}
```

## Custom ItemReader

```java
@Component
@StepScope
public class CustomServiceReader implements ItemReader<Message> {

    private final MessageService messageService;
    private Queue<Message> buffer = new LinkedList<>();
    private int count = 0;

    @Override
    public Message read() {
        if (buffer.isEmpty()) {
            buffer.addAll(messageService.fetchBatch());
        }
        Message msg = buffer.poll();
        count++;
        return msg;
    }
}
```

## Custom ItemWriter

```java
@Component
public class LoggingItemWriter implements ItemWriter<Person> {
    @Override
    public void write(Chunk<? extends Person> chunk) {
        for (Person p : chunk.getItems()) {
            System.out.println("Writing: " + p.getFullName());
        }
    }
}
```

## Process Indicator Pattern

Prevents re-processing already-processed records in case of restart. Add a `processed` flag to the record:

```java
// Read only unprocessed records
@Bean
public JdbcCursorItemReader<Person> unprocessedReader(DataSource dataSource) {
    return new JdbcCursorItemReaderBuilder<Person>()
        .name("unprocessedReader")
        .dataSource(dataSource)
        .sql("SELECT * FROM people WHERE processed = false")
        .rowMapper((rs, rowNum) -> { /* map row */ })
        .build();
}

// Mark as processed during write
@Bean
public JdbcBatchItemWriter<Person> markProcessedWriter(DataSource dataSource) {
    return new JdbcBatchItemWriterBuilder<Person>()
        .dataSource(dataSource)
        .sql("UPDATE people SET processed = true WHERE id = :id")
        .beanMapped()
        .build();
}
```

## ItemStream Interface

For readers/writers that need lifecycle callbacks (open, update, close):

```java
public class CustomFileReader implements ItemReader<Foo>, ItemStream {

    private int currentLine = 0;

    @Override
    public void open(ExecutionContext ctx) {
        if (ctx.containsKey("lineCount")) {
            currentLine = ctx.getInt("lineCount");  // Restore position
        }
    }

    @Override
    public void update(ExecutionContext ctx) {
        ctx.putInt("lineCount", currentLine);  // Persist position
    }

    @Override
    public void close() {
        // Release resources
    }

    @Override
    public Foo read() {
        currentLine++;
        return /* read next item or null */;
    }
}
```

## Complete List of Readers and Writers

### ItemReaders

| Implementation | Use Case |
|----------------|----------|
| `FlatFileItemReader` | Delimited, fixed-length, or custom flat files |
| `JsonItemReader` | JSON array files |
| `StaxEventItemReader` | XML files (fragment-based) |
| `MultiResourceItemReader` | Multiple files aggregated as a single input |
| `JdbcCursorItemReader` | Database cursor (single connection) |
| `JdbcPagingItemReader` | Database pages (multiple queries) |
| `JpaPagingItemReader` | JPA-based paging |
| `HibernateCursorItemReader` | Hibernate cursor |
| `HibernatePagingItemReader` | Hibernate paging |
| `RepositoryItemReader` | Spring Data repositories |
| `StoredProcedureItemReader` | Stored procedure result sets |
| `ListItemReader` | In-memory list (testing) |

### ItemWriters

| Implementation | Use Case |
|----------------|----------|
| `FlatFileItemWriter` | Delimited, formatted, or custom flat files |
| `JsonFileItemWriter` | JSON array output |
| `StaxEventItemWriter` | XML output |
| `JdbcBatchItemWriter` | JDBC batch inserts/updates |
| `JpaItemWriter` | JPA merge/persist |
| `HibernateItemWriter` | Hibernate save/update |
| `RepositoryItemWriter` | Spring Data repositories |
| `StoredProcedureItemWriter` | Stored procedure calls |
| `CompositeItemWriter` | Multiple writers for same items |
| `ClassifierCompositeItemWriter` | Route items to different writers by type |
| `ListItemWriter` | In-memory list (testing) |

### ItemProcessors

| Implementation | Use Case |
|----------------|----------|
| `ValidatingItemProcessor` | Bean Validation (JSR-380) |
| `CompositeItemProcessor` | Chain multiple processors |
| `ClassifierCompositeItemProcessor` | Route items to different processors |
| `ItemProcessorAdapter` | Adapt existing service methods |
| `PassThroughItemProcessor` | No-op (pass item through) |
