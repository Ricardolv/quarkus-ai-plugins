# Advanced MongoDB Topics

Reference: Spring Data MongoDB 5.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/mongodb/reference/

## Change Streams

```java
@Autowired MongoTemplate template;

// Watch a collection
Flux<ChangeStreamEvent<Person>> flux = template.changeStream(Person.class)
    .watchCollection("people")
    .listen()
    .doOnNext(event -> {
        System.out.println("Operation: " + event.getOperationType());
        System.out.println("Document: " + event.getBody());
    });

// With resume token
ChangeStreamIterable<Document> stream = template.getCollection("people")
    .watch()
    .resumeAfter(new Document("_data", resumeTokenBytes));

// With filter
Flux<ChangeStreamEvent<Person>> filtered = template.changeStream(Person.class)
    .watchCollection("people")
    .filter(new Document("$match", new Document("operationType", "insert")))
    .listen();
```

## Transactions

Requires MongoDB replica set (or standalone in MongoDB 6.0+).

```java
@Configuration
class MongoConfig extends AbstractMongoClientConfiguration {
    @Override
    protected void configureClientSettings(MongoClientSettings.Builder builder) {
        builder.applyToClusterSettings(settings ->
            settings.hosts(List.of(new ServerAddress("localhost", 27017))));
    }
}

@Service
public class PersonService {

    @Autowired
    private MongoTemplate template;

    @Transactional
    public void transferMoney(String fromId, String toId, BigDecimal amount) {
        template.updateFirst(
            query(where("id").is(fromId)),
            update("balance", new Update().inc("balance", amount.negate())),
            Account.class
        );
        template.updateFirst(
            query(where("id").is(toId)),
            update("balance", new Update().inc("balance", amount)),
            Account.class
        );
    }
}
```

## GridFS

```java
// Store file
GridFSFile stored = template.getGridFsTemplate()
    .store(new FileInputStream("/path/to/file"), "filename.txt", "text/plain");

// Store with metadata
GridFSFile stored = template.getGridFsTemplate()
    .store(contentStream, "image.png", "image/png", new Document("userId", "123"));

// Find files
List<GridFSFile> files = template.getGridFsTemplate()
    .find(query(where("metadata.userId").is("123")));

// Read file
GridFSFile file = template.getGridFsTemplate()
    .findOne(query(where("filename").is("image.png")));
Resource resource = template.getGridFsTemplate().getResource(file);

// Delete
template.getGridFsTemplate().delete(query(where("_id").is(fileId)));
```

## Auditing

```java
@Configuration
@EnableMongoAuditing(dateTimeProviderRef = "dateTimeProvider")
class MongoAuditingConfig {
    @Bean
    DateTimeProvider dateTimeProvider() {
        return () -> Optional.of(Instant.now());
    }
}

@Document
class Person {
    @Id String id;

    @CreatedBy String createdBy;
    @CreatedDate Instant createdAt;
    @LastModifiedBy String lastModifiedBy;
    @LastModifiedDate Instant lastModifiedAt;
}
```

## Lifecycle Events

```java
@Component
class PersonLifecycleEvents extends AbstractMongoEventListener<Person> {

    @Override
    public void onBeforeConvert(BeforeConvertEvent<Person> event) {
        // Before MappingMongoConverter converts domain → Document
    }

    @Override
    public void onBeforeSave(BeforeSaveEvent<Person> event) {
        // Before insert/save (Document is available)
        Document doc = event.getDocument();
        doc.put("lastModified", Instant.now());
    }

    @Override
    public void onAfterSave(AfterSaveEvent<Person> event) { }

    @Override
    public void onAfterLoad(AfterLoadEvent<Person> event) {
        // After reading from database, before conversion
    }

    @Override
    public void onAfterConvert(AfterConvertEvent<Person> event) { }

    @Override
    public void onAfterDelete(AfterDeleteEvent<Person> event) { }

    @Override
    public void onBeforeDelete(BeforeDeleteEvent<Person> event) { }
}

// Log all events
@Bean
LoggingEventListener<MongoMappingEvent> mappingEventsListener() {
    return new LoggingEventListener<>();
}
```

## Encryption

### Client-Side Encryption (CSFLE)

```java
// Configure encryption
Map<String, Map<String, Object>> kmsProviders = Map.of(
    "local", Map.of("key", localMasterKey)
);

AutoEncryptionSettings encryptionSettings = AutoEncryptionSettings.builder()
    .keyVaultNamespace("encryption.__keyVault")
    .kmsProviders(kmsProviders)
    .build();

MongoClientSettings settings = MongoClientSettings.builder()
    .applyToClusterSettings(b -> b.hosts(List.of(new ServerAddress("localhost", 27017))))
    .autoEncryptionSettings(encryptionSettings)
    .build();

MongoClient client = MongoClients.create(settings);
MongoTemplate template = new MongoTemplate(client, "database");
```

### Queryable Encryption

```java
@Document
class PatientRecord {
    @Id String id;
    String name;
    @Encrypted(algorithm = "AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic")
    String ssn;
    @Encrypted(algorithm = "AEAD_AES_256_CBC_HMAC_SHA_512-Random")
    String medicalHistory;
}
```

## Vector Search

Requires MongoDB Atlas with Atlas Search enabled.

```java
@Document
class Movie {
    @Id String id;
    String title;
    List<Double> plotEmbedding;  // vector field
}

// Using aggregation stage
Aggregation agg = newAggregation(
    Aggregation.stage("""
        { $vectorSearch: {
            "index": "plot_embedding_index",
            "path": "plotEmbedding",
            "queryVector": [0.1, 0.2, ...],
            "numCandidates": 100,
            "limit": 10
        }}
    """)
);

// Repository method with @Aggregation
@Aggregation(pipeline = {
    "{ '$vectorSearch': { 'index': ?2, 'path': ?3, 'queryVector': ?0, 'numCandidates': ?1, 'limit': ?4 } }"
})
List<Movie> findByVectorSearch(double[] queryVector, int numCandidates, String index, String path, int limit);
```

## Tailable Cursors (Capped Collections)

```java
@Document
class LogEvent {
    @Id String id;
    String message;
    Instant timestamp;
}

// Create capped collection
template.createCollection("log_events", CollectionOptions.empty()
    .capped()
    .size(10 * 1024 * 1024)    // 10MB
    .maxDocuments(1000000));

// Tailable cursor query
Flux<LogEvent> stream = template.query(LogEvent.class)
    .inCollection("log_events")
    .matching(query(where("timestamp").gt(lastTimestamp)))
    .tail();
```

## Sharding

```java
// Shard collection
template.execute((DbCallback<Void>) db -> {
    db.runCommand(new Document("shardCollection", "database.orders")
        .append("key", new Document("customerId", "hashed")));
    return null;
});
```

## JSON Schema Validation

```java
@Document(collection = "users")
@DocumentValidation(schema = """
    {
        "bsonType": "object",
        "required": ["name", "email"],
        "properties": {
            "name": { "bsonType": "string" },
            "email": { "bsonType": "string", "pattern": "^.+@.+$" }
        }
    }
""")
class User {
    @Id String id;
    String name;
    String email;
}
```

## Observability (Micrometer)

Spring Data MongoDB provides Micrometer observations:

```yaml
spring:
  data:
    mongodb:
      observe: true
```

```java
// Commands, queries, and operations are automatically instrumented:
// - mongodb.command (timer)
// - mongodb.query (timer)
// - mongodb.bulk.operation (timer)
// - mongodb.change.stream (timer, long task)
// - mongodb.transaction (timer)

// Custom observation tags
@Bean
MongoObservationConvention customConvention() {
    return new DefaultMongoObservationConvention() {
        @Override
        public Supplier<Observation.Context> getContextSupplier() {
            return MongoCommandContext::new;
        }
    };
}
```

## AOT Optimizations

Spring Data MongoDB supports Ahead-of-Time (AOT) optimizations for GraalVM native images:

```yaml
spring:
  data:
    mongodb:
      aot:
        enabled: true
```

Ensures domain types, converters, and repository implementations are pre-registered for native compilation.
