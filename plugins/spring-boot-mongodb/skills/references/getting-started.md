# Getting Started with Spring Data MongoDB

Reference: Spring Data MongoDB 5.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/mongodb/reference/mongodb/getting-started.html

## Starter Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

For reactive MongoDB:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb-reactive</artifactId>
</dependency>
```

## Spring Boot Auto-Configuration

```yaml
spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/mydb
      # or individual properties:
      host: localhost
      port: 27017
      database: mydb
      username: user
      password: pass
      authentication-database: admin
```

Additional options:
```yaml
spring:
  data:
    mongodb:
      auto-index-creation: true
      uuid-representation: standard
      field-naming-strategy: org.springframework.data.mapping.model.SnakeCaseFieldNamingStrategy
```

## Manual Configuration (Java)

### Imperative

```java
@Configuration
public class MongoConfig extends AbstractMongoClientConfiguration {

    @Override
    public String getDatabaseName() {
        return "database";
    }

    @Override
    protected void configureClientSettings(MongoClientSettings.Builder builder) {
        builder.applyToClusterSettings(settings ->
            settings.hosts(List.of(new ServerAddress("localhost", 27017))));
    }

    @Override
    protected String getMappingBasePackage() {
        return "com.example.domain";
    }

    @Override
    protected void configureConverters(MongoConverterConfigurationAdapter adapter) {
        adapter.registerConverter(new CustomReadConverter());
        adapter.registerConverter(new CustomWriteConverter());
    }
}
```

### Reactive

```java
@Configuration
public class ReactiveMongoConfig extends AbstractReactiveMongoConfiguration {

    @Override
    public String getDatabaseName() {
        return "database";
    }

    @Override
    protected void configureClientSettings(MongoClientSettings.Builder builder) {
        builder.applyToClusterSettings(settings ->
            settings.hosts(List.of(new ServerAddress("localhost", 27017))));
    }
}
```

## MongoClientFactoryBean

```java
@Configuration
public class AppConfig {

    @Bean
    public MongoClientFactoryBean mongo() {
        MongoClientFactoryBean mongo = new MongoClientFactoryBean();
        mongo.setHost("localhost");
        mongo.setPort(27017);
        return mongo;
    }
}
```

## URI-Based Configuration

```java
@Configuration
public class MongoUriConfig extends AbstractMongoClientConfiguration {

    @Override
    public String getDatabaseName() {
        return "database";
    }

    @Override
    protected void configureClientSettings(MongoClientSettings.Builder builder) {
        builder.applyConnectionString(new ConnectionString("mongodb://user:pass@localhost:27017/database?retryWrites=true"));
    }
}
```

## Connection Pool Settings

```java
@Override
protected void configureClientSettings(MongoClientSettings.Builder builder) {
    builder.applyToConnectionPoolSettings(settings ->
        settings.maxSize(100)
            .minSize(10)
            .maxConnectionLifeTime(30, TimeUnit.MINUTES)
            .maxConnectionIdleTime(10, TimeUnit.MINUTES)
            .maxWaitTime(5, TimeUnit.SECONDS));
}
```

## Hello World

```java
MongoOperations mongoOps = new MongoTemplate(MongoClients.create(), "database");
mongoOps.insert(new Person("Joe", 34));
Person found = mongoOps.query(Person.class)
    .matching(where("name").is("Joe"))
    .firstValue();
mongoOps.dropCollection("person");
```

## Enable MongoDB Repositories

```java
@Configuration
@EnableMongoRepositories("com.example.repositories")
class ApplicationConfig extends AbstractMongoClientConfiguration {
    @Override
    protected String getDatabaseName() { return "e-store"; }
}
```

## Enable Reactive MongoDB Repositories

```java
@Configuration
@EnableReactiveMongoRepositories("com.example.repositories")
class ApplicationConfig extends AbstractReactiveMongoConfiguration {
    @Override
    protected String getDatabaseName() { return "e-store"; }
}
```

## Key Properties Reference

| Property | Default | Description |
|---|---|---|
| `spring.data.mongodb.uri` | — | MongoDB connection URI |
| `spring.data.mongodb.host` | localhost | MongoDB server host |
| `spring.data.mongodb.port` | 27017 | MongoDB server port |
| `spring.data.mongodb.database` | — | Database name |
| `spring.data.mongodb.username` | — | Login user |
| `spring.data.mongodb.password` | — | Login password |
| `spring.data.mongodb.authentication-database` | — | Authentication database |
| `spring.data.mongodb.auto-index-creation` | false | Enable auto index creation |
| `spring.data.mongodb.uuid-representation` | java_legacy | UUID representation |
| `spring.data.mongodb.replica-set-name` | — | Replica set name |
| `spring.data.mongodb.gridfs.database` | — | GridFS database name |
| `spring.data.mongodb.gridfs.bucket` | fs | GridFS bucket name |
