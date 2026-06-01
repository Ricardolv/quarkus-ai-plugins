# MongoDB with Panache — Imperative

## Choose a Style

Quarkus MongoDB with Panache supports two main patterns:

- **Active Record**: extend `PanacheMongoEntity` / `PanacheMongoEntityBase`
- **Repository**: implement `PanacheMongoRepository` / `PanacheMongoRepositoryBase`

Pick **Active Record** for smaller services and simpler models; pick **Repository** when you want cleaner layering and testability.

## Entity (Active Record)

```java
import io.quarkus.mongodb.panache.PanacheMongoEntity;
import io.quarkus.mongodb.panache.common.MongoEntity;

@MongoEntity(collection = "persons")
public class Person extends PanacheMongoEntity {
    public String name;
    public String status;
}
```

Common operations:

```java
Person p = new Person();
p.name = "Ana";
p.status = "Alive";
p.persist();

Person found = Person.find("name", "Ana").firstResult();
```

## Repository Pattern

```java
import io.quarkus.mongodb.panache.PanacheMongoRepository;
import io.quarkus.mongodb.panache.common.MongoEntity;
import jakarta.enterprise.context.ApplicationScoped;

@MongoEntity(collection = "persons")
public class Person {
    public String name;
    public String status;
}

@ApplicationScoped
public class PersonRepository implements PanacheMongoRepository<Person> {
}
```

Use it from services/resources:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class PersonService {

    @Inject
    PersonRepository repo;

    public void create(String name) {
        Person p = new Person();
        p.name = name;
        p.status = "Alive";
        repo.persist(p);
    }
}
```

## Queries (PanacheQL)

PanacheQL is an object-oriented query language that maps to MongoDB queries.

```java
// positional parameters
Person.find("status", "Alive").list();

// multiple fields
Person.find("status = ?1 and name = ?2", "Alive", "Ana").list();
```

When you need full MongoDB query expressiveness (operators like `$in`, `$regex`, etc.), consider dropping down to the MongoDB client for that specific query (`mongo-client.md`).

## Sorting

```java
import io.quarkus.panache.common.Sort;

Person.find("status", "Alive")
    .sort(Sort.ascending("name"))
    .list();
```

## Pagination

Use paging for large collections:

```java
import io.quarkus.panache.common.Page;

var q = Person.find("status", "Alive").page(Page.ofSize(25));
var firstPage = q.list();
var secondPage = q.nextPage().list();
```

Notes:
- Page indexes are **0-based** (`Page.of(pageIndex, pageSize)`).
- Don’t mix paging and range-based queries on the same query instance.

## Projection (DTOs)

Use projection when you don’t need the full document payload:

- Prefer modeling a dedicated DTO and projecting only required fields.
- If projection isn’t sufficient (e.g., complex transformations), use aggregation (`aggregation.md`).

## IDs and `ObjectId`

When you extend `PanacheMongoEntity`, you get a default `id` field of type `ObjectId`.

If you need a custom ID type, extend `PanacheMongoEntityBase` and define your own ID field explicitly.

## Common Pitfalls

- Using `.listAll()` on large collections (no paging) → memory spikes.
- Overusing PanacheQL for queries that naturally fit aggregation pipelines.
- Hiding persistence behind static calls everywhere → prefer repository pattern in larger codebases.
