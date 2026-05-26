# MongoDB Repositories

Reference: Spring Data MongoDB 5.0.5 — Spring Boot 4.0.6
Source: https://docs.spring.io/spring-data/mongodb/reference/mongodb/repositories/repositories.html

## Repository Interfaces

| Interface | Type |
|---|---|
| `MongoRepository<T, ID>` | Imperative (extends PagingAndSortingRepository) |
| `ReactiveMongoRepository<T, ID>` | Reactive |
| `RxJava3CrudRepository<T, ID>` | Reactive (RxJava3) |

## Basic Repository

```java
@Document
public class Person {
    @Id private String id;
    private String firstname;
    private String lastname;
    private Address address;
    private Integer age;
}

public interface PersonRepository extends MongoRepository<Person, String> {
    // derived query methods
    List<Person> findByLastname(String lastname);
    Page<Person> findByFirstname(String firstname, Pageable pageable);
    Person findByShippingAddresses(Address address);
    Person findFirstByLastname(String lastname);
    Stream<Person> findAllBy();
}
```

## Derived Query Method Keywords

| Keyword | Sample | MongoDB Query |
|---|---|---|
| `After` | `findByBirthdateAfter(Date d)` | `{"birthdate" : {"$gt" : d}}` |
| `GreaterThan` | `findByAgeGreaterThan(int a)` | `{"age" : {"$gt" : a}}` |
| `GreaterThanEqual` | `findByAgeGreaterThanEqual(int a)` | `{"age" : {"$gte" : a}}` |
| `Before` | `findByBirthdateBefore(Date d)` | `{"birthdate" : {"$lt" : d}}` |
| `LessThan` | `findByAgeLessThan(int a)` | `{"age" : {"$lt" : a}}` |
| `Between` | `findByAgeBetween(int f, int t)` | `{"age" : {"$gt" : f, "$lt" : t}}` |
| `In` | `findByAgeIn(Collection ages)` | `{"age" : {"$in" : [ages]}}` |
| `NotIn` | `findByAgeNotIn(Collection ages)` | `{"age" : {"$nin" : [ages]}}` |
| `IsNotNull` | `findByFirstnameNotNull()` | `{"firstname" : {"$ne" : null}}` |
| `IsNull` | `findByFirstnameNull()` | `{"firstname" : null}` |
| `Like` | `findByFirstnameLike(String n)` | `{"firstname" : n}` (as regex) |
| `StartingWith` | `findByFirstnameStartingWith(String n)` | `{"firstname" : {"$regex" : "^..."}}` |
| `EndingWith` | `findByFirstnameEndingWith(String n)` | `{"firstname" : {"$regex" : "...$"}}` |
| `Containing` (String) | `findByFirstnameContaining(String n)` | `{"firstname" : n}` (as regex) |
| `Regex` | `findByFirstnameRegex(String n)` | `{"firstname" : {"$regex" : n}}` |
| `Not` | `findByFirstnameNot(String n)` | `{"firstname" : {"$ne" : n}}` |
| `Near` | `findByLocationNear(Point p, Distance d)` | `{"location" : {"$near" : [x,y], "$maxDistance" : d}}` |
| `Within` | `findByLocationWithin(Circle c)` | `{"location" : {"$geoWithin" : ...}}` |
| `True` | `findByActiveTrue()` | `{"active" : true}` |
| `False` | `findByActiveFalse()` | `{"active" : false}` |
| `Exists` | `findByLocationExists(boolean e)` | `{"location" : {"$exists" : e}}` |
| `IgnoreCase` | `findByUsernameIgnoreCase(String u)` | `{"username" : {"$regex" : "^u$", "$options" : "i"}}` |

## @Query Annotation

```java
public interface PersonRepository extends MongoRepository<Person, String> {

    @Query("{ 'firstname' : ?0 }")
    List<Person> findByThePersonsFirstname(String firstname);

    // With field restriction
    @Query(value = "{ 'firstname' : ?0 }", fields = "{ 'firstname' : 1, 'lastname' : 1 }")
    List<Person> findWithProjection(String firstname);

    // With count
    @Query(value = "{ 'age' : { '$gt' : ?0 } }", count = true)
    long countByAgeGreaterThan(int age);

    // With exists
    @Query(value = "{ 'email' : ?0 }", exists = true)
    boolean existsByEmail(String email);

    // With delete
    @Query(value = "{ 'status' : ?0 }", delete = true)
    long deleteByStatus(String status);

    // With sort
    @Query(value = "{ 'lastname' : ?0 }", sort = "{ 'age' : -1 }")
    List<Person> findByLastnameWithSort(String lastname);

    // With collation
    @Query(value = "{ 'name' : ?0 }", collation = "{ 'locale' : 'en', 'strength' : 2 }")
    List<Person> findByNameIgnoreCase(String name);
}
```

## SpEL Expressions in Queries

```java
public interface PersonRepository extends MongoRepository<Person, String> {

    @Query("{ 'lastname' : ?#{[0]} }")
    List<Person> findByQueryWithExpression(String param0);

    @Query("{ 'id' : ?#{ [0] ? { '$exists' : true } : [1] } }")
    List<Person> findByConditional(boolean param0, String param1);

    // Using evaluation context extension
    @Query("{ 'createdBy' : ?#{ principal } }")
    List<Person> findByCurrentUser();
}
```

## @Aggregation on Repository Methods

```java
public interface PersonRepository extends CrudRepository<Person, String> {

    @Aggregation("{ $group: { _id : '$lastname', names : { $addToSet : '$firstname' } } }")
    List<PersonAggregate> groupByLastnameAndFirstnames();

    @Aggregation(pipeline = {
        "{ '$match' : { 'lastname' : '?0' } }",
        "{ '$project' : { _id : 0, firstname : 1, lastname : 1 } }"
    })
    Stream<PersonProjection> findByLastnameProjected(String lastname);

    @Aggregation("{ $group : { _id : null, total : { $sum : '$age' } } }")
    Long sumAge();

    @Aggregation("{ $group : { _id : null, total : { $sum : '$age' } } }")
    AggregationResults<SumValue> sumAgeRaw();

    @Aggregation("{ '$project' : { '_id' : '$lastname' } }")
    List<String> findAllLastnames();

    // With pipeline output stage
    @Aggregation(pipeline = {
        "{ $group : { _id : '$author', books: { $push: '$title' } } }",
        "{ $out : 'authors' }"
    })
    void groupAndOut();
}
```

## Full-Text Search

```java
@Document
class FullTextDocument {
    @Id String id;
    @TextIndexed String title;
    @TextIndexed String content;
    @TextScore Float score;
}

interface FullTextRepository extends Repository<FullTextDocument, String> {
    List<FullTextDocument> findAllBy(TextCriteria criteria, Sort sort);
    Page<FullTextDocument> findAllBy(TextCriteria criteria, Pageable pageable);
}

TextCriteria criteria = TextCriteria.forDefaultLanguage().matchingAny("spring", "data");
List<FullTextDocument> result = repository.findAllBy(criteria, Sort.by("score"));
```

## Geo-spatial Queries

```java
public interface PersonRepository extends MongoRepository<Person, String> {

    List<Person> findByLocationNear(Point location, Distance distance);
    List<Person> findByLocationWithin(Circle circle);
    List<Person> findByLocationWithin(Box box);
    List<Person> findByLocationWithin(Polygon polygon);
    GeoResults<Person> findByLocationNear(Point location);
    GeoResults<Person> findByLocationNear(Point location, Distance distance);
}
```

## Query by Example

```java
Person probe = new Person();
probe.setFirstname("Dave");

ExampleMatcher matcher = ExampleMatcher.matching()
    .withIgnorePaths("lastname")
    .withStringMatcher(StringMatcher.ENDING);

Example<Person> example = Example.of(probe, matcher);
List<Person> result = repository.findAll(example);

// Fluent API
Page<CustomerProjection> page = repository.findBy(example,
    q -> q.as(CustomerProjection.class)
          .page(PageRequest.of(0, 20, Sort.by("lastname")))
);
```

## Projections

```java
// Interface projection
interface PersonSummary {
    String getFirstname();
    String getLastname();
}

List<PersonSummary> findByLastname(String lastname);

// DTO projection (closed)
record PersonDTO(String firstname, String lastname) {}

List<PersonDTO> findByFirstname(String firstname);
```

## Scrolling (Offset & Keyset)

```java
interface UserRepository extends Repository<User, Long> {

    Window<User> findFirst10ByLastnameOrderByFirstname(String lastname, OffsetScrollPosition position);

    Window<User> findFirst10ByLastnameOrderByFirstname(String lastname, KeysetScrollPosition position);
}

// Offset scrolling
WindowIterator<User> users = WindowIterator.of(
    pos -> repository.findFirst10ByLastnameOrderByFirstname("Doe", pos))
    .startingAt(OffsetScrollPosition.initial());

// Keyset scrolling
WindowIterator<User> users = WindowIterator.of(
    pos -> repository.findFirst10ByLastnameOrderByFirstname("Doe", pos))
    .startingAt(ScrollPosition.keyset());
```

## Sorting

```java
// Via method name
List<Person> findByFirstnameOrderByAgeDesc(String firstname);

// Via Sort parameter
List<Person> findByFirstname(String firstname, Sort sort);

// Via @Query sort attribute
@Query(sort = "{ age : -1 }")
List<Person> findByFirstname(String firstname);
```

## Custom Implementations

```java
// 1. Define fragment interface
interface CustomPersonRepository {
    List<Person> findCustomMethod(String param);
}

// 2. Implement
class CustomPersonRepositoryImpl implements CustomPersonRepository {
    @Autowired MongoTemplate template;
    public List<Person> findCustomMethod(String param) { ... }
}

// 3. Extend main repository
interface PersonRepository extends MongoRepository<Person, String>, CustomPersonRepository {}
```

## Reactive Repository

```java
public interface ReactivePersonRepository extends ReactiveMongoRepository<Person, String> {

    Flux<Person> findByFirstname(String firstname);
    Flux<Person> findByFirstname(Publisher<String> firstname);
    Mono<Person> findFirstByLastname(String lastname);
}
```
