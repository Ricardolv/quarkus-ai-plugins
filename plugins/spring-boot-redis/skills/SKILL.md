---
name: spring-boot-redis
description: Expert guidance for Redis data access with Spring Boot 4 and Spring Data Redis 4. Use when configuring Redis connections with Lettuce or Jedis; implementing RedisTemplate or ReactiveRedisTemplate for operations on strings, hashes, lists, sets, sorted sets, geospatial, HyperLogLog, or streams; building Redis repositories with @RedisHash, @Id, @Reference, secondary indexes, and TTL; setting up Pub/Sub messaging with RedisMessageListenerContainer; using StreamMessageListenerContainer or StreamReceiver for Redis Streams; writing Lua scripts; configuring Redis as a Spring Cache; enabling Redis transactions or pipelining; or implementing observable Redis operations with Micrometer.
---

# Spring Boot Redis

## Overview

Expert guidance for Redis data access with **Spring Boot 4** and **Spring Data Redis 4.0.5**. Covers the full Redis interaction lifecycle: connection management, template API for all data structures, repository pattern for object-hash mapping, messaging (Pub/Sub and Streams), caching, scripting, transactions, and production readiness.

**Key Capabilities:**
- RedisTemplate and ReactiveRedisTemplate for all data structures (String, Hash, List, Set, ZSet, Geo, HyperLogLog, Streams)
- RedisRepository pattern with @RedisHash, @Id, @Reference, secondary indexes, TTL
- Serialization strategies (JSON, String, JDK, custom)
- Pub/Sub messaging with RedisMessageListenerContainer
- Redis Streams with StreamMessageListenerContainer and StreamReceiver
- Lua scripting support
- Redis Cache with Spring's @Cacheable
- Transactions and pipelining
- Redis Cluster, Sentinel, and connection mode support
- Observability with Micrometer

## When to Use

**Template API:**
- "Use RedisTemplate to store and retrieve values"
- "Work with Redis hashes, lists, sets, or sorted sets"
- "Implement geospatial queries with Redis"

**Redis Repositories:**
- "Create a Redis repository for domain objects"
- "Use @RedisHash and @Id for object persistence"
- "Set up secondary indexes and TTL for Redis entities"

**Messaging:**
- "Implement Pub/Sub with Redis"
- "Use Redis Streams for message processing"
- "Set up consumer groups for stream consumption"

**Caching:**
- "Configure Redis as a Spring Cache"
- "Set TTL for cache entries"

**Advanced:**
- "Write Lua scripts for Redis"
- "Use Redis transactions or pipelining"
- "Configure Redis Cluster or Sentinel"
- "Implement reactive Redis operations"

## Instructions

### 1. Analyze the Request

Identify the task type: template operations, repository setup, messaging (Pub/Sub or Streams), caching, scripting, or advanced connectivity.

### 2. Load Relevant Reference Documentation

- **Setup and template API** → `references/template-api.md`
- **Redis repositories (object-hash mapping)** → `references/repositories.md`
- **Pub/Sub messaging** → `references/pubsub.md`
- **Redis Streams** → `references/streams.md`
- **Advanced topics** → `references/advanced-topics.md`

### 3. Implement Following Best Practices

- Prefer RedisTemplate over raw RedisConnection for type safety and serialization
- Use StringRedisTemplate when all keys/values are strings
- Use JacksonJsonRedisSerializer or GenericJacksonJsonRedisSerializer over JDK serialization in production (JDK serialization is a security risk)
- Use @RedisHash with explicit keyspace names for repository entities
- Use TTL (@TimeToLive) on repository entities to avoid stale data
- Prefer RedisMessageListenerContainer over raw subscription for thread-safe Pub/Sub
- Use StreamMessageListenerContainer for imperative or StreamReceiver for reactive stream consumption
- Always acknowledge stream messages after processing (autoAck or manual)
- Use Lua scripting for atomic multi-key operations
- Enable Redis transactions only when atomicity is required across operations
- Use pipelining for batch operations when response ordering is not critical

### 4. Validate

- Verify serializer configuration matches data types (JDK, JSON, String)
- Check that repository entities have proper @RedisHash and @Id annotations
- Confirm Pub/Sub channel/pattern names are consistent between publisher and subscriber
- Validate stream consumer group names and acknowledgment strategy
- Ensure Lua script signatures match the number of KEYS and ARGV parameters
- Verify cache TTL and eviction policies match business requirements
- Check cluster vs standalone connection configuration

## Bundled Resources

**`references/template-api.md`** - RedisTemplate and ReactiveRedisTemplate, connection factories (Lettuce, Jedis), serializers (JDK, JSON, String, custom), ValueOperations, HashOperations, ListOperations, SetOperations, ZSetOperations, GeoOperations, HyperLogLogOperations, StringRedisTemplate, key-bound operations, RedisCallback, and Spring Boot auto-configuration properties.

**`references/repositories.md`** - Redis repositories with @RedisHash, @Id, @Reference, CrudRepository, object-to-hash mapping with HashMapper (ObjectHashMapper, JacksonHashMapper), PartialUpdate, secondary indexes with @Indexed, Time-To-Live with @TimeToLive, keyspaces, Redis-specific query methods, Query by Example, projections, custom implementations, and @EnableRedisRepositories.

**`references/pubsub.md`** - Pub/Sub messaging model, publishing with convertAndSend, MessageListener interface, RedisMessageListenerContainer configuration, MessageListenerAdapter for POJO listeners, ChannelTopic and PatternTopic, reactive Pub/Sub with ReactiveRedisMessageListenerContainer, subscription management, and error handling.

**`references/streams.md`** - Redis Streams append and consume operations, StreamOperations, StreamMessageListenerContainer (imperative), StreamReceiver (reactive), consumer groups, ReadOffset strategies (latest, from, lastConsumed), acknowledgment (auto/none), ObjectRecord for object mapping, serialization, backpressure, and error handling.

**`references/advanced-topics.md`** - Redis Cache with @Cacheable and CacheManager, Lua scripting with DefaultRedisScript, Redis transactions (multi/exec/discard), pipelining, Redis Cluster configuration, Redis Sentinel, connection modes (standalone, replicated, cluster, sentinel), observability with Micrometer, and support classes (AtomicCounters, List operations).
