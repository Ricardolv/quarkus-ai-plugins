---
name: quarkus-mongodb
description: >
  Expert guidance for MongoDB data access in Quarkus 3.36.0 using MongoDB with Panache and the MongoDB client.
  Use when modeling documents with `@MongoEntity`, choosing between active record (`PanacheMongoEntity`)
  and repository (`PanacheMongoRepository`) styles, writing PanacheQL queries with sorting/pagination,
  using reactive variants (`ReactivePanacheMongoEntity` / `ReactivePanacheMongoRepository`) with `Uni`/`Multi`,
  dropping down to `MongoClient`/`ReactiveMongoClient` for BSON and aggregation pipelines, or testing with
  Dev Services / Testcontainers. Reactive-first where applicable.
---

# Quarkus MongoDB Expert

## Overview

Expert guidance for MongoDB access in **Quarkus 3.36.0**, covering:
- **MongoDB with Panache** (imperative + reactive)
- **MongoDB client** for low-level use cases (BSON, custom codecs, advanced aggregation)
- **Dev Services** and testing strategies

**Extensions (most common):**

```xml
<!-- Panache (includes both imperative + reactive Panache APIs) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-mongodb-panache</artifactId>
</dependency>
```

```xml
<!-- Low-level client (if you’re not using Panache) -->
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-mongodb-client</artifactId>
</dependency>
```

## When to Use

**Panache / document modeling:**
- "Model a MongoDB document and implement CRUD"
- "Choose between `PanacheMongoEntity` and `PanacheMongoRepository`"
- "Write a query with sorting, pagination, and projection"

**Reactive MongoDB:**
- "Use reactive MongoDB access with `Uni`/`Multi`"
- "Avoid blocking calls on the event loop"
- "Implement reactive repositories with Panache"

**MongoClient + BSON:**
- "Use the native MongoDB driver APIs"
- "Build an aggregation pipeline with `$lookup` / `$group` / `$project`"
- "Configure codec registry / custom serialization"

**Testing / local dev:**
- "Run MongoDB locally via Dev Services"
- "Write `@QuarkusTest` tests for MongoDB repositories"
- "Use Testcontainers when you need a pinned MongoDB version"

## Getting Started

### Minimal Configuration

For dev/test, **Dev Services** can start MongoDB automatically if you do **not** set a connection string.
For production, set it under `%prod.`:

```properties
%prod.quarkus.mongodb.connection-string=mongodb://user:pass@mongo:27017/mydb
%prod.quarkus.mongodb.database=mydb
```

### Minimal Panache Document

```java
import io.quarkus.mongodb.panache.common.MongoEntity;
import io.quarkus.mongodb.panache.PanacheMongoEntity;

@MongoEntity(collection = "persons")
public class Person extends PanacheMongoEntity {
    public String name;
    public String status;
}
```

## Instructions

### 1. Classify the Request

- **Panache entity (active record)** — `PanacheMongoEntity`, simple CRUD, PanacheQL
- **Panache repository** — `PanacheMongoRepository`, separation of persistence concerns
- **Reactive Panache** — `ReactivePanacheMongoEntity` / `ReactivePanacheMongoRepository`, `Uni`/`Multi`
- **MongoClient direct** — BSON, collections, codec registry, low-level operations
- **Aggregation** — pipeline stages, `$lookup`, `$group`, `$project`
- **Transactions** — multi-document transactions (replica set required)
- **Testing** — Dev Services, Testcontainers, dataset setup, avoiding config that disables Dev Services

### 2. Load Relevant Reference Files

- **Panache basics (entity vs repository, queries, paging)** → `./references/panache.md`
- **Reactive Panache patterns** → `./references/reactive-panache.md`
- **Low-level MongoClient / BSON** → `./references/mongo-client.md`
- **Aggregation pipelines** → `./references/aggregation.md`
- **Testing (Dev Services/Testcontainers)** → `./references/testing.md`

### 3. Apply Quarkus MongoDB Best Practices

- Prefer **reactive** APIs (`Reactive*` + `Uni`/`Multi`) for non-blocking services.
- For Panache entities using default IDs, use `ObjectId` and keep the default `id` field.
- Use **paging** (`Page`) on queries for large datasets instead of `.listAll()`.
- Don’t disable Dev Services accidentally in dev/test by setting `quarkus.mongodb.connection-string` without a profile prefix.

### 4. Validate Before Returning

- Verify the extension is correct (`quarkus-mongodb-panache` vs `quarkus-mongodb-client`).
- Confirm reactive vs imperative API choice matches the rest of the app (don’t mix blocking calls into reactive chains).
- Ensure the collection name is explicit (`@MongoEntity(collection = "...")`) when naming stability matters.

## References

- **[panache.md](./references/panache.md)** — entity vs repository, queries, sorting, pagination, projection
- **[reactive-panache.md](./references/reactive-panache.md)** — reactive entities/repositories, `Uni`/`Multi`, reactive paging
- **[mongo-client.md](./references/mongo-client.md)** — `MongoClient`/`ReactiveMongoClient`, BSON, codecs, collections
- **[aggregation.md](./references/aggregation.md)** — aggregation pipeline patterns, `$lookup`/`$group`/`$project`
- **[testing.md](./references/testing.md)** — `@QuarkusTest`, Dev Services MongoDB, Testcontainers

## Related Skills

- **quarkus-rest** — expose MongoDB-backed resources via REST
- **quarkus-expert** — configuration, Dev Services, testing patterns
- **quarkus-ai** — using MongoDB Atlas as a vector store (when applicable)
