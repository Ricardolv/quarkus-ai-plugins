# MongoClient — Low-level MongoDB Access

## When to Use MongoClient

Use the low-level MongoDB client when you need:
- full BSON control (`Document`, filters, updates)
- aggregation pipelines that don’t map cleanly to PanacheQL
- custom codecs / codec registry configuration
- MongoDB driver features not covered by Panache APIs

## Dependencies

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-mongodb-client</artifactId>
</dependency>
```

If you already use `quarkus-mongodb-panache`, you usually already have the client available, but keep the dependency list explicit in app templates.

## Imperative MongoClient

```java
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoDatabase;
import io.quarkus.mongodb.MongoClient;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.bson.Document;

@ApplicationScoped
public class PersonDao {

    @Inject
    MongoClient mongoClient;

    public MongoCollection<Document> persons() {
        MongoDatabase db = mongoClient.getDatabase("mydb");
        return db.getCollection("persons");
    }
}
```

## Reactive MongoClient

```java
import io.quarkus.mongodb.reactive.ReactiveMongoClient;
import io.quarkus.mongodb.reactive.ReactiveMongoDatabase;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.bson.Document;

@ApplicationScoped
public class ReactivePersonDao {

    @Inject
    ReactiveMongoClient reactiveMongoClient;

    public ReactiveMongoDatabase db() {
        return reactiveMongoClient.getDatabase("mydb");
    }

    public io.quarkus.mongodb.reactive.ReactiveMongoCollection<Document> persons() {
        return db().getCollection("persons");
    }
}
```

## BSON Documents, Filters, Updates

For imperative APIs you’ll typically use:
- `org.bson.Document`
- `com.mongodb.client.model.Filters`
- `com.mongodb.client.model.Updates`

Example:

```java
import static com.mongodb.client.model.Filters.eq;
import static com.mongodb.client.model.Updates.set;

public void markDead(String name) {
    persons().updateOne(eq("name", name), set("status", "Dead"));
}
```

## Multiple MongoDB Clients

Quarkus supports named Mongo clients:

```properties
quarkus.mongodb.users.connection-string=mongodb://mongo:27017/users
quarkus.mongodb.inventory.connection-string=mongodb://mongo:27017/inventory
```

Inject a named client with `@MongoClientName` (when needed), or keep a single default client for most apps.

## Codec Registry (custom serialization)

If you need custom codecs (e.g., for complex types), configure a codec registry as recommended by the MongoDB driver and reference it from your collection/database usage. Prefer using POJO codecs when possible, but keep production compatibility in mind (especially under native builds).

## Common Pitfalls

- Hardcoding database name in many places → centralize it (config or a DAO helper).
- Mixing reactive and imperative client usage in the same code path.
- Building large aggregations in Java code without tests → prefer a helper method + tests (`testing.md`).
