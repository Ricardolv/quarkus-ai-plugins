---
name: spring-boot-mongodb
description: Expert guidance for MongoDB data access with Spring Boot 4 and Spring Data MongoDB 5. Use when designing MongoDB document models with @Document; implementing repository interfaces (MongoRepository, ReactiveMongoRepository); writing queries with QueryDSL, @Query, or derived query methods; using MongoTemplate and FluentMongoOperations for CRUD and aggregations; configuring MongoDB connections, auditing, transactions, change streams, GridFS, or encryption. Follows Spring Data MongoDB conventions.
---

# Spring Boot MongoDB

## Overview

Expert guidance for MongoDB data access with **Spring Boot 4** and **Spring Data MongoDB 5.0.5**. Covers the full persistence lifecycle: document mapping, repository patterns, template API, aggregation pipeline, advanced MongoDB features, and production readiness.

**Key Capabilities:**
- Document mapping with @Document, @Id, @Field, @DBRef, @DocumentReference
- MongoRepository and ReactiveMongoRepository patterns
- Derived, @Query, and @Aggregation query methods
- MongoTemplate and FluentMongoOperations API
- Aggregation Framework with typed pipeline stages
- Advanced features (change streams, transactions, GridFS, encryption, vector search)
- Auditing, lifecycle events, and optimistic locking
- Reactive MongoDB with ReactiveMongoTemplate and reactive repositories

## When to Use

**Mapping & Setup:**
- "Design a MongoDB document model for..."
- "Configure MongoDB connection with Spring Boot"
- "Set up document-to-object mapping with @Document"

**Repository Development:**
- "Create a MongoRepository for..."
- "Implement derived query methods for MongoDB"
- "Write a custom @Query for MongoDB"
- "Use projections and aggregations in repositories"

**Template API:**
- "Use MongoTemplate for CRUD operations"
- "Implement fluent queries with FluentMongoOperations"
- "Use save, insert, update, and remove operations"

**Aggregation:**
- "Build an aggregation pipeline with Spring Data MongoDB"
- "Use group, match, project, and unwind operations"
- "Implement faceted classification with buckets"

**Advanced Features:**
- "Set up change streams for real-time data"
- "Implement MongoDB transactions"
- "Configure GridFS for file storage"
- "Enable auditing and lifecycle events"
- "Use MongoDB encryption"
- "Implement vector search"

## Instructions

### 1. Analyze the Request

Identify the task type: document mapping, repository implementation, query methods, template API, aggregation, or advanced features.

### 2. Load Relevant Reference Documentation

- **Setup and connection** → `references/getting-started.md`
- **Template API (CRUD, Fluent API)** → `references/template-api.md`
- **Repositories and query methods** → `references/repositories.md`
- **Aggregation framework** → `references/aggregation.md`
- **Advanced topics** → `references/advanced-topics.md`

### 3. Implement Following Best Practices

- Use @Document on all persistent entities with explicit collection names
- Prefer String or ObjectId for @Id fields
- Use @Field to customize BSON field names and document structure
- Keep entities thin; use DTOs or Projections for API responses
- Prefer Repository interfaces over MongoTemplate for standard CRUD
- Use FluentMongoOperations for complex queries
- Enable auditing via @EnableMongoAuditing for createdAt/lastModifiedDate
- Use optimistic locking with @Version for concurrent updates
- Use @Indexed on frequently queried fields
- Use @CompoundIndex for multi-field query patterns
- Always use @Transactional for multi-document operations

### 4. Validate

- Verify document mapping annotations match expected BSON structure
- Check that repository query method names correctly derive MongoDB queries
- Ensure @Query and @Aggregation use correct MongoDB JSON syntax
- Validate aggregation pipeline stages produce expected output
- Confirm transaction boundaries are correctly defined
- Verify index definitions match query patterns
- Check reactive vs imperative API consistency

## Bundled Resources

**`references/getting-started.md`** - Project setup, dependency configuration, MongoClient/MongoDatabaseFactory creation, Spring Boot auto-configuration, connection settings (host, port, credentials, SSL), SimpleMongoClientDatabaseFactory, AbstractMongoClientConfiguration, URI-based configuration, and connection pool tuning.

**`references/template-api.md`** - MongoTemplate and ReactiveMongoTemplate, CRUD operations (insert, save, update, upsert, replace, delete), FluentMongoOperations API, Query and Criteria DSL, Update class methods, findAndModify/findAndReplace, optimistic locking with @Version, bulk operations, exception translation, and type mapping.

**`references/repositories.md`** - MongoRepository/ReactiveMongoRepository interfaces, derived query methods (findBy, And, Or, keywords), @Query annotation with JSON queries, @Aggregation for pipeline methods, SpEL in queries, full-text search, geo-spatial queries, Query by Example, projections, scrolling (offset and keyset), sorting, pagination, and custom implementations.

**`references/aggregation.md`** - Aggregation pipeline construction, TypedAggregation, supported pipeline stages ($match, $group, $project, $sort, $unwind, $lookup, $bucket, $facet, $setWindowFields, etc.), aggregation operators (group/accumulator, arithmetic, string, date, array, conditional), SpEL expressions in projections, faceted classification, sort by count, and aggregation methods on repositories.

**`references/advanced-topics.md`** - Change streams (resumable, filtering), transactions with @Transactional, GridFS for file storage, auditing with @EnableMongoAuditing, lifecycle events (beforeConvert, beforeSave, afterSave, etc.), MongoDB encryption (ClientEncryption, Queryable Encryption), vector search (Atlas Vector Search), sharding, tailable cursors, MongoDB search indexes, JSON Schema validation, AOT optimizations, and observability (Micrometer metrics and spans).
