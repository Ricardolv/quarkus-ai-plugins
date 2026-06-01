# MongoDB with Panache — Reactive

## Reactive Entities and Repositories

Use reactive variants to keep I/O non-blocking:

- **Entities**: `ReactivePanacheMongoEntity` / `ReactivePanacheMongoEntityBase`
- **Repositories**: `ReactivePanacheMongoRepository` / `ReactivePanacheMongoRepositoryBase`

Reactive APIs return **Mutiny** types:
- `Uni<T>` for single results
- `Multi<T>` for streams

## Reactive Entity (Active Record)

```java
import io.quarkus.mongodb.panache.common.MongoEntity;
import io.quarkus.mongodb.panache.reactive.ReactivePanacheMongoEntity;

@MongoEntity(collection = "persons")
public class ReactivePerson extends ReactivePanacheMongoEntity {
    public String name;
    public String status;
}
```

CRUD examples:

```java
import io.smallrye.mutiny.Uni;

public Uni<ReactivePerson> create(String name) {
    ReactivePerson p = new ReactivePerson();
    p.name = name;
    p.status = "Alive";
    return p.persist();
}

public Uni<ReactivePerson> markDead(ReactivePerson person) {
    person.status = "Dead";
    return person.update();
}

public Uni<Void> delete(ReactivePerson person) {
    return person.delete();
}
```

Query examples:

```java
import io.smallrye.mutiny.Uni;
import java.util.List;

public Uni<List<ReactivePerson>> living() {
    return ReactivePerson.find("status", "Alive").list();
}

public Uni<ReactivePerson> byName(String name) {
    return ReactivePerson.find("name", name).firstResult();
}
```

## Reactive Repository Pattern

```java
import io.quarkus.mongodb.panache.reactive.ReactivePanacheMongoRepository;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class ReactivePersonRepository implements ReactivePanacheMongoRepository<ReactivePerson> {
}
```

Repository usage:

```java
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.List;

@ApplicationScoped
public class PersonService {

    @Inject
    ReactivePersonRepository repo;

    public Uni<List<ReactivePerson>> living() {
        return repo.find("status", "Alive").list();
    }
}
```

## Reactive Pagination

```java
import io.quarkus.panache.common.Page;
import io.smallrye.mutiny.Uni;
import java.util.List;

public Uni<List<ReactivePerson>> page(int pageIndex, int pageSize) {
    return ReactivePerson.find("status", "Alive")
        .page(Page.of(pageIndex, pageSize))
        .list();
}
```

## Imperative vs Reactive: Don’t Mix by Accident

- In reactive code paths, avoid calling imperative Panache methods (blocking) inside `Uni` chains.
- Prefer keeping the entire persistence layer reactive if your service is reactive (REST endpoints returning `Uni`/`Multi`).

If you must call blocking code, offload to a worker pool and document the reason.

## Common Pitfalls

- Returning `null` instead of a `Uni` → always return `Uni`/`Multi` objects.
- Calling imperative `.persist()` in a reactive flow → use `Reactive*` variants.
- Forgetting paging for large result sets → always prefer `.find(...).page(...).list()`.
