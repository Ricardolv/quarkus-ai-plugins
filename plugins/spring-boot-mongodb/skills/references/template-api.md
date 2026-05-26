# MongoTemplate API

Reference: Spring Data MongoDB 5.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/mongodb/reference/mongodb/template-api.html

## MongoTemplate

Central class for MongoDB interaction. Thread-safe, implements `MongoOperations`.

```java
MongoTemplate template = new MongoTemplate(mongoDbFactory);
// or with a custom converter
MongoTemplate template = new MongoTemplate(mongoDbFactory, mappingMongoConverter);
```

## Insert / Save

```java
// Insert (fails if document with same _id exists)
template.insert(new Person("Bob", 33));

// Insert into specific collection
template.insert(new Person("Bob", 33), "people");

// Bulk insert
template.insert(List.of(p1, p2, p3), Person.class);

// Save (insert or update)
template.save(new Person("Bob", 33));
template.save(new Person("Bob", 33), "people");
```

## Update

```java
// Update first match
template.updateFirst(
    query(where("name").is("Joe")),
    update("age", 35),
    Person.class
);

// Update multi
template.updateMulti(
    query(where("accountType").is(Type.SAVINGS)),
    new Update().inc("balance", 50.00),
    Account.class
);

// Using fluent API
template.update(Person.class)
    .matching(query(where("name").is("Joe")))
    .apply(update("age", 35))
    .all();
```

## Update Class Methods

```java
new Update()
    .set("name", "New Name")          // $set
    .unset("deprecatedField")         // $unset
    .inc("counter", 1)               // $inc
    .push("items", "new item")        // $push
    .push("items").each("a", "b")     // $push with $each
    .pull("items", "remove item")     // $pull
    .addToSet("tags", "new tag")      // $addToSet
    .pop("items", Position.FIRST)     // $pop
    .rename("oldName", "newName")     // $rename
    .min("price", 10.0)              // $min
    .max("price", 100.0)             // $max
    .multiply("quantity", 2)         // $mul
    .currentDate("lastModified")     // $currentDate
    .setOnInsert("createdAt", Instant.now()); // $setOnInsert
```

## Upsert

```java
UpdateResult result = template.update(Person.class)
    .matching(query(where("ssn").is(1111)))
    .apply(update("address", addr))
    .upsert();
```

## Find and Modify

```java
// Return old document
Person old = template.update(Person.class)
    .matching(query(where("firstName").is("Harry")))
    .apply(update("age", 1))
    .findAndModifyValue();

// Return new document
Person newest = template.update(Person.class)
    .matching(query(where("firstName").is("Harry")))
    .apply(update("age", 1))
    .withOptions(FindAndModifyOptions.options().returnNew(true))
    .findAndModifyValue();
```

## Find and Replace

```java
Optional<Person> result = template.update(Person.class)
    .matching(query(where("firstname").is("Tom")))
    .replaceWith(new Person("Dick"))
    .withOptions(FindAndReplaceOptions.options().upsert())
    .findAndReplace();
```

## Delete

```java
template.remove(person);                          // by entity (uses _id)
template.remove(query(where("age").lt(18)), Person.class);  // by query
template.findAllAndRemove(query(where("status").is("INACTIVE")), Person.class);
```

## Fluent API (FluentMongoOperations)

```java
// Query with fluent API
List<Jedi> jedi = template.query(SWCharacter.class)
    .inCollection("star-wars")
    .as(Jedi.class)
    .matching(query(where("jedi").is(true)))
    .all();

// Single result
Person p = template.query(Person.class)
    .matching(query(where("name").is("Joe")))
    .firstValue();

// Count
long count = template.query(Person.class)
    .matching(query(where("age").gt(18)))
    .count();

// Stream
try (Stream<Person> stream = template.query(Person.class)
        .matching(query(where("age").gt(18)))
        .stream()) {
    stream.forEach(System.out::println);
}
```

## Query and Criteria DSL

```java
import static org.springframework.data.mongodb.core.query.Criteria.where;
import static org.springframework.data.mongodb.core.query.Query.query;

// Basic
query(where("name").is("Joe"))
query(where("age").gt(18))
query(where("age").gte(18).lte(65))

// Multiple criteria
query(where("name").is("Joe").and("age").gte(18))

// Or
query(new Criteria().orOperator(
    where("name").is("Joe"),
    where("name").is("Jane")
))

// Regex
query(where("name").regex("^J.*"))
query(where("name").regex(".*oe$", "i")) // case insensitive

// In / Nin
query(where("status").in("ACTIVE", "PENDING"))
query(where("status").nin("DELETED"))

// Array / List
query(where("tags").is("spring"))  // array contains element
query(where("tags").size(3))

// Exists / Type
query(where("field").exists(true))
query(where("field").type(2))  // BSON type

// Geo-spatial
query(where("location").near(new Point(-73.97, 40.78)))
query(where("location").within(new Circle(-73.97, 40.78, 100)))
query(where("location").within(new Box(new Point(0,0), new Point(100,100))))

// Text search
query(TextCriteria.forDefaultLanguage().matching("spring"))

// With options
query(where("age").gt(18)).with(Sort.by("name").ascending())
query(where("age").gt(18)).with(Pageable.ofSize(10))
query(where("age").gt(18)).limit(10).skip(20)
query(where("age").gt(18)).withHint("age_1")
query(where("age").gt(18)).collation(Collation.of("en"))
query(where("age").gt(18)).allowSecondaryReads()  // read from secondaries
```

## Optimistic Locking with @Version

```java
@Document
class Person {
    @Id String id;
    String name;
    @Version Long version;
}

Person p = template.insert(new Person("Daenerys"));   // version = 0
p.setName("Daenerys Targaryen");
template.save(p);                                      // version = 1
template.save(p);                                      // OptimisticLockingFailureException!
```

## Bulk Operations

```java
BulkWriteResult result = template.bulkOps(BulkMode.ORDERED, Person.class)
    .insert(List.of(new Person("A"), new Person("B")))
    .updateMulti(query(where("name").is("A")), update("name", "A1"))
    .remove(query(where("name").is("B")))
    .execute();
```

## Aggregation Pipeline Updates (MongoDB 4.2+)

```java
AggregationUpdate update = Aggregation.newUpdate()
    .set("average").toValue(ArithmeticOperators.valueOf("tests").avg())
    .set("grade").toValue(ConditionalOperators.switchCases(
        when(valueOf("average").greaterThanEqualToValue(90)).then("A"),
        when(valueOf("average").greaterThanEqualToValue(80)).then("B")
    ).defaultTo("F"));

template.update(Student.class).apply(update).all();
```

## Exception Translation

Spring Data MongoDB maps MongoDB exceptions to Spring's `DataAccessException` hierarchy:

| MongoDB Exception | Spring Exception |
|---|---|
| `MongoWriteException` (duplicate key) | `DuplicateKeyException` |
| `MongoNetworkException` | `DataAccessResourceFailureException` |
| `MongoTimeoutException` | `DataAccessResourceFailureException` |
| `MongoSocketException` | `DataAccessResourceFailureException` |

## Execute Callbacks (Raw Driver Access)

```java
// Access MongoCollection directly
boolean hasIndex = template.execute("geolocation", collection ->
    Streamable.of(collection.listIndexes(Document.class))
        .stream()
        .map(doc -> doc.get("name"))
        .anyMatch("location_2d"::equals)
);

// Access MongoDatabase directly
template.execute((DbCallback<Void>) db -> {
    db.runCommand(new Document("ping", 1));
    return null;
});
```

## ReactiveMongoTemplate

```java
ReactiveMongoTemplate template = new ReactiveMongoTemplate(MongoClients.create(), "database");

template.insert(new Person("Joe", 34))
    .then(template.query(Person.class)
        .matching(where("name").is("Joe"))
        .first())
    .doOnNext(System.out::println)
    .block();

// Reactive fluent API
Flux<Person> all = template.query(SWCharacter.class)
    .as(Jedi.class)
    .matching(query(where("jedi").is(true)))
    .all();
```
