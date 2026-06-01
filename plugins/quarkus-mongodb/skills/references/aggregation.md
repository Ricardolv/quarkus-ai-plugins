# Aggregation — MongoDB with Quarkus

## When to Prefer Aggregation

Use aggregation pipelines when you need:
- joins across collections (`$lookup`)
- group-by / rollups (`$group`)
- reshape documents (`$project`)
- computed fields (`$addFields`)
- complex filters (`$match`) + sorting (`$sort`) + paging (`$skip`/`$limit`)

For simple CRUD and filters, prefer Panache queries (`panache.md` / `reactive-panache.md`).

## Imperative Aggregation with MongoClient

```java
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoCursor;
import io.quarkus.mongodb.MongoClient;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.bson.Document;

import java.util.List;

@ApplicationScoped
public class OrderAnalyticsDao {

    @Inject
    MongoClient mongoClient;

    public List<Document> totalByCustomer() {
        MongoCollection<Document> orders =
            mongoClient.getDatabase("mydb").getCollection("orders");

        List<Document> pipeline = List.of(
            new Document("$match", new Document("status", "PAID")),
            new Document("$group", new Document("_id", "$customerId")
                .append("total", new Document("$sum", "$amount"))),
            new Document("$project", new Document("_id", 0)
                .append("customerId", "$_id")
                .append("total", 1)),
            new Document("$sort", new Document("total", -1))
        );

        try (MongoCursor<Document> cursor = orders.aggregate(pipeline).iterator()) {
            return cursor.into(new java.util.ArrayList<>());
        }
    }
}
```

## $lookup Example (join-like)

Example: enrich orders with customer info.

```java
List<Document> pipeline = List.of(
    new Document("$match", new Document("status", "PAID")),
    new Document("$lookup", new Document("from", "customers")
        .append("localField", "customerId")
        .append("foreignField", "_id")
        .append("as", "customer")),
    new Document("$unwind", "$customer"),
    new Document("$project", new Document("_id", 0)
        .append("orderId", "$_id")
        .append("amount", 1)
        .append("customerName", "$customer.name"))
);
```

## Paging in Aggregation

Prefer pipeline paging when you must aggregate first:

```java
List<Document> pipeline = List.of(
    new Document("$match", new Document("status", "PAID")),
    new Document("$sort", new Document("createdAt", -1)),
    new Document("$skip", 50),
    new Document("$limit", 25)
);
```

If you don’t need aggregation, prefer Panache paging (`Page`) instead.

## Reactive Aggregation

For reactive applications, use `ReactiveMongoClient` and return `Uni<List<Document>>` / `Multi<Document>` depending on your needs.

Keep the same pipeline structure (BSON documents), but avoid blocking iteration; collect results reactively.

## Common Pitfalls

- Doing `$lookup` without indexes → can be very slow at scale.
- Forgetting `$project` → returning huge payloads unnecessarily.
- Pagination mistakes → apply `$sort` before `$skip`/`$limit` for stable paging.
