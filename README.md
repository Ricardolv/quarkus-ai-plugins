# Spring AI Plugins

[![skills.sh](https://skills.sh/b/Ricardolv/spring-ai-plugins)](https://skills.sh/Ricardolv/spring-ai-plugins)

A collection of skills and agents for AI coding agents specialized in Spring Boot backend development.

## Available Skills & Agents

### spring-boot-expert (Skill)

Comprehensive Spring Boot development guidelines from Ricardolv. Contains best practices across multiple categories for building robust Spring applications.

**Use when:**
- Building new JPA entities, repositories, or database schemas
- Implementing REST controllers and APIs
- Setting up Spring Security authentication and authorization
- Reviewing Spring Boot code for best practices
- Optimizing database queries and performance

**Categories covered:**
- Project structure and configuration
- Spring Data JPA entities and repositories
- Spring MVC REST controllers
- Spring Security integration
- Testing with JUnit 5 and Testcontainers
- Performance optimization
- Production deployment with Docker and Kubernetes

### spring-boot-async-expert (Skill)

Expert guidance for Spring Boot applications using asynchronous processing. Covers @Async, Spring for Apache Kafka, Spring for RabbitMQ, and scheduled tasks.

**Use when:**
- Creating background tasks for email, notifications, or data processing
- Configuring Kafka producers and consumers
- Setting up RabbitMQ exchanges and queues
- Implementing periodic/scheduled jobs with @Scheduled
- Monitoring and debugging async execution

**Categories covered:**
- @Async and TaskExecutor patterns (transaction.onCommit, recovery tasks)
- Spring for Apache Kafka integration
- Spring for RabbitMQ messaging
- Error handling and retry strategies
- Scheduled tasks and cron expressions
- Monitoring and observability (Micrometer, Prometheus)
- Production deployment and scaling

### spring-boot-rest-expert (Skill)

Expert guidance for Spring MVC REST API development. Focuses on choosing the correct controller pattern and handler method with Spring's request lifecycle.

**Use when:**
- Choosing between @RestController and functional endpoints
- Debugging Spring MVC request lifecycle behavior
- Identifying where to handle exceptions (@ControllerAdvice)
- Implementing API versioning (Spring Boot 4)
- Using RestClient or HTTP Service Clients

**Categories covered:**
- Controller selection matrix
- Request lifecycle and handler patterns
- Exception handling with ProblemDetail
- API versioning strategies
- HTTP clients (RestClient, HTTP Service Clients)

### spring-boot-modulith (Skill)

Modular application design with Spring Modulith 2.0. Build domain-driven Spring Boot applications with logical module separation, event-driven inter-module communication, and structural verification.

**Use when:**
- Structuring a Spring Boot app into logical application modules
- Decoupling modules with domain events and the Event Publication Registry
- Writing integration tests for individual modules with the Scenario API
- Generating architectural documentation (C4/UML diagrams and canvases)
- Setting up production observability (Actuator, Micrometer traces)

**Categories covered:**
- Application module fundamentals (simple, advanced, nested, open)
- Structural verification (cycles, API access, jMolecules rules)
- Event-driven communication (@ApplicationModuleListener, externalization)
- Integration testing (@ApplicationModuleTest, Scenario API)
- Moments Passage of Time Events
- Documentation generation (Documenter)
- Runtime support and production features

### spring-boot-migration-expert (Skill)

Zero-downtime migration guidance for Spring Boot projects on PostgreSQL with Flyway or Liquibase. Focuses on SQL-level safety during rolling deploys.

**Use when:**
- Reviewing whether a migration is safe to deploy
- Writing a migration for schema changes under live traffic
- Rewriting unsafe migration operations into staged patterns
- Reasoning about PostgreSQL locks and deploy compatibility

**Categories covered:**
- Flyway/Liquibase migration review workflow
- Concurrent index creation and removal
- NOT VALID + VALIDATE constraint strategy
- lock_timeout and RunJava safety rules
- Two-phase migration patterns

### spring-boot-grpc (Skill)

Expert guidance for building gRPC services with Spring Boot 4 using Spring gRPC. Covers protobuf schema design, server and client implementation, interceptors, security, streaming, observability, and testing.

**Use when:**
- Defining protobuf schemas and generating Java stubs
- Implementing gRPC servers with @GrpcService
- Creating gRPC clients with @GrpcClient
- Configuring Netty, Servlet, or InProcess transport
- Adding interceptors, SSL/TLS, or Spring Security to gRPC
- Implementing streaming RPCs (server, client, bidirectional)
- Setting up health checks, reflection, and metrics
- Testing gRPC endpoints with in-process transport

**Categories covered:**
- Protobuf schema design and code generation
- @GrpcService server implementation
- @GrpcClient and stub variants (blocking, reactive, future)
- Server and client interceptors
- SSL/TLS and authentication
- Unary and streaming RPCs
- Observability (metrics, health, tracing)
- In-process transport testing

### spring-boot-graphql (Skill)

Expert guidance for building GraphQL APIs with Spring Boot 4 using Spring for GraphQL. Covers schema design, annotated controllers, data integration, transports, security, client usage, testing, and observability.

### spring-boot-mongodb (Skill)

Expert guidance for MongoDB data access with Spring Boot 4 using Spring Data MongoDB 5. Covers document mapping, repository patterns, query methods, the aggregation framework, change streams, transactions, GridFS, auditing, encryption, vector search, and reactive MongoDB support.

**Use when:**
- Designing MongoDB document models with @Document annotations
- Implementing MongoRepository or ReactiveMongoRepository interfaces
- Writing derived, @Query, or @Aggregation query methods
- Using MongoTemplate and FluentMongoOperations for CRUD and complex queries
- Building aggregation pipelines (group, match, project, lookup, bucket, facet)
- Setting up change streams, transactions, or GridFS file storage
- Enabling auditing, lifecycle events, and optimistic locking
- Implementing MongoDB encryption or vector search

**Categories covered:**
- Document mapping and annotations (@Document, @Id, @Field, @DBRef, @DocumentReference)
- MongoRepository and ReactiveMongoRepository patterns
- Derived query methods, @Query, and @Aggregation
- MongoTemplate and FluentMongoOperations API
- Aggregation Framework with typed pipeline stages
- Change streams and tailable cursors
- Transactions and optimistic locking
- GridFS file storage
- Auditing and lifecycle events
- Client-side encryption and Queryable Encryption
- Vector search (Atlas Search)
- Geo-spatial queries
- Reactive MongoDB support
- Observability with Micrometer

### spring-boot-ai (Skill)

Expert guidance for AI integration with Spring Boot 4 using Spring AI 1.1.7. Covers the ChatModel and ChatClient fluent API for LLM interactions across 20+ providers (OpenAI, Anthropic, Ollama, etc.), Tool Calling with the @Tool annotation for function execution, Retrieval Augmented Generation (RAG) with VectorStore and Document ETL pipelines, the Advisor API for chat memory and cross-cutting concerns, MCP client/server support, structured output conversion to POJOs, and observability with Micrometer metrics and tracing.

**Use when:**
- Setting up AI model connections with OpenAI, Anthropic, Ollama, or other providers
- Implementing ChatClient fluent API for synchronous or streaming LLM interactions
- Defining tools with @Tool for function calling by AI models
- Building RAG pipelines with vector stores and document similarity search
- Adding chat conversation memory with MessageChatMemoryAdvisor
- Configuring MCP clients and servers for tool discovery
- Enabling observability for AI operations with Micrometer

**Categories covered:**
- ChatModel and StreamingChatModel API
- ChatClient fluent API (call, stream, content, entity, chatResponse)
- Tool Calling (@Tool, MethodToolCallback, FunctionToolCallback)
- RAG pipelines (QuestionAnswerAdvisor, RetrievalAugmentationAdvisor)
- Vector Store abstraction (PGvector, Redis, Chroma, Qdrant, etc.)
- Advisor API (MessageChatMemoryAdvisor, QuestionAnswerAdvisor, SafeGuardAdvisor)
- Model Context Protocol (MCP client/server starters)
- Observability with Micrometer (metrics, distributed tracing)
- Structured output conversion to POJOs
- Embedding, Image, and Audio model support

### spring-boot-redis (Skill)

Expert guidance for Redis data access with Spring Boot 4 using Spring Data Redis 4. Covers RedisTemplate for all data structures, Redis repositories with @RedisHash, Pub/Sub messaging, Redis Streams, Lua scripting, Redis caching, Cluster/Sentinel configurations, and reactive Redis support.

**Use when:**
- Implementing RedisTemplate or ReactiveRedisTemplate for String, Hash, List, Set, ZSet, Geo, or HyperLogLog operations
- Creating Redis repositories with @RedisHash, @Id, @Reference, and secondary indexes
- Setting up Pub/Sub messaging with RedisMessageListenerContainer
- Consuming Redis Streams with StreamMessageListenerContainer or StreamReceiver
- Writing Lua scripts for atomic multi-key operations
- Configuring Redis as a Spring Cache (@Cacheable, @CachePut, @CacheEvict)
- Using Redis transactions or pipelining for batch operations
- Configuring Redis Cluster or Sentinel for high availability

**Categories covered:**
- RedisTemplate and ReactiveRedisTemplate (all data structures)
- Redis repositories (@RedisHash, @Id, @Reference, @Indexed, @TimeToLive)
- Object-to-Hash mapping (ObjectHashMapper, JacksonHashMapper)
- PartialUpdate and secondary index management
- Pub/Sub messaging (RedisMessageListenerContainer, MessageListenerAdapter)
- Redis Streams (StreamMessageListenerContainer, StreamReceiver, consumer groups)
- Lua scripting (DefaultRedisScript)
- Redis Cache (RedisCacheManager, TTL, cache customization)
- Redis transactions and pipelining
- Redis Cluster and Sentinel configuration
- SSL/TLS connections
- Observability with Micrometer

### spring-boot-graphql (Skill)

Expert guidance for building GraphQL APIs with Spring Boot 4 using Spring for GraphQL. Covers schema design, annotated controllers, data integration, transports, security, client usage, testing, and observability.

### spring-boot-graphql-dgs (Skill)

Expert guidance for building GraphQL APIs with Netflix DGS Framework 5.x on Spring Boot 4. Covers annotation-based data fetchers (@DgsQuery, @DgsMutation, @DgsData, @DgsSubscription), code generation from GraphQL schemas with Gradle plugin, federation support (@key, @extends, @DgsEntityFetcher), data loaders for N+1 batching, custom context, extended scalars, file uploads, testing with DgsQueryExecutor, error handling with DataFetcherExceptionHandler, and observability.

**Use when:**
- Building GraphQL APIs with Netflix DGS Framework instead of Spring for GraphQL
- Generating Java types from GraphQL schema with DGS code generation plugin
- Implementing federation with @key and @extends directives
- Batching data loading with @DgsDataLoader to avoid N+1 queries
- Testing data fetchers with DgsQueryExecutor and @EnableDgsTest
- Handling errors with custom DataFetcherExceptionHandler

**Categories covered:**
- DGS Framework setup with BOM and Gradle/Maven starters
- @DgsComponent, @DgsQuery, @DgsMutation, @DgsSubscription annotations
- @DgsData with parentType and field for child data fetchers
- Schema-first code generation (generateJava, DgsConstants, Client API)
- Federation (@key, @extends, @external, @DgsEntityFetcher)
- Data loaders (BatchLoader, MappedBatchLoader, dispatch predicates)
- Custom context (DgsCustomContextBuilder)
- Testing (DgsQueryExecutor, mocking, web-layer with HttpGraphQlTester)
- Error handling (@ControllerAdvice, DataFetcherExceptionHandler)
- Extended scalars, file uploads, subscriptions, security, Relay pagination
- Observability with Micrometer metrics

### spring-boot-statemachine (Skill)

Expert guidance for building state machine applications with Spring Boot 4 using Spring Statemachine 4.0.x. Covers flat, hierarchical, and orthogonal (region-based) state machines, annotation-based configuration (@EnableStateMachine, @EnableStateMachineFactory), state/event enums, transitions (external/internal/local), guards (Guard interface, SpEL expressions), actions (entry/exit/do), pseudo states (choice, junction, fork, join, history, entry/exit points), triggers (event, timer), extended state variables, deferred events, persistence (JPA, Redis, MongoDB), distributed state machines with Zookeeper, security integration, interceptors, context integration with @WithStateMachine, testing with StateMachineTestPlan, and monitoring with Spring Boot Actuator.

**Use when:**
- Modeling order processing, payment flows, or approval workflows as state machines
- Implementing finite state machine logic with Spring Statemachine
- Defining hierarchical states with sub-states and concurrent regions
- Persisting state machine context to JPA, Redis, or MongoDB
- Scheduling timer-based transitions
- Securing state machine events and transitions with Spring Security
- Testing state machines with StateMachineTestPlan
- Monitoring state machines with Actuator endpoints

**Categories covered:**
- Project setup with BOM, starter dependencies, @EnableStateMachine / @EnableStateMachineFactory
- State configuration (flat, hierarchical, regions, pseudo states)
- Transitions (external, internal, local) and triggers (event, timer)
- Guards (Guard interface, SpEL, reactive)
- Actions (entry, exit, do, error handling, reactive)
- Extended state variables
- Deferred events and scopes
- Persistence (StateMachinePersister, JPA, Redis, MongoDB)
- Distributed state machines (Zookeeper)
- Security (securing events, transitions, actions)
- Interceptors (StateMachineInterceptor)
- Context integration (@WithStateMachine annotations)
- Testing (StateMachineTestPlan)
- Monitoring (Actuator endpoints, Micrometer metrics)

### spring-boot-security (Skill)

Expert guidance for securing Spring Boot 4 applications with Spring Security 7.0. Covers SecurityFilterChain and HttpSecurity DSL, authentication architecture, request-based and method-based authorization, OAuth2 Client and Resource Server, and reactive WebFlux security.

**Use when:**
- Configuring SecurityFilterChain with HttpSecurity for endpoint security
- Implementing form login, HTTP Basic, OAuth2, or SAML2 authentication
- Setting up method security with @PreAuthorize, @PostAuthorize, @Secured
- Protecting against CSRF, CORS, clickjacking, and session fixation
- Implementing OAuth2 Resource Server with JWT or opaque token validation
- Configuring OAuth2 Client for social login or authorized client patterns
- Securing reactive WebFlux applications with SecurityWebFilterChain
- Testing security with @WithMockUser, @WithOAuth2Login, and @WithJwt
- Setting up Spring Authorization Server

**Categories covered:**
- SecurityFilterChain and HttpSecurity DSL (multiple chains, custom filters, RequestMatcher)
- Authentication architecture (SecurityContextHolder, AuthenticationManager, AuthenticationProvider)
- Password storage (DelegatingPasswordEncoder, BCrypt, Argon2, SCrypt)
- Form login, HTTP Basic, remember-me, passkeys, anonymous, X.509
- Session management (concurrent sessions, session fixation, stateless)
- Request-based authorization (requestMatchers, roles, authorities, CORS, CSRF, headers)
- Method security (pre/post annotations, @Secured, @RolesAllowed, @PreFilter, @PostFilter)
- OAuth2 Client (login, authorization grants, authorized clients, OIDC logout)
- OAuth2 Resource Server (JWT, opaque tokens, DPoP, multitenancy)
- OAuth2 Authorization Server (registered clients, protocol endpoints)
- SAML 2.0 Service Provider (login, logout, metadata)
- Reactive WebFlux security (SecurityWebFilterChain, ServerHttpSecurity)
- Reactive OAuth2, CSRF, CORS, RSocket security
- Testing (MockMvc, WebTestClient, security annotations, CSRF testing)
- Observability (Micrometer metrics, security events, distributed tracing)
- GraalVM native image support

### spring-boot-batch (Skill)

Expert guidance for building batch processing applications with Spring Boot 4 using Spring Batch 6.0. Covers Job/Step configuration, chunk-oriented and tasklet-based processing, item readers and writers for flat files, JSON, XML, and databases, scaling with partitioning and remote chunking, and observability with Micrometer.

**Use when:**
- Creating batch jobs for file-to-database loads or data transformation
- Configuring chunk-oriented steps with ItemReader, ItemProcessor, and ItemWriter
- Reading/writing CSV, JSON, XML, or database records in batch
- Setting up skip, retry, and commit interval policies for fault tolerance
- Scaling batch processing with multi-threaded steps, partitioning, or remote chunking
- Integrating batch jobs with Spring Integration for event-driven launching
- Monitoring batch execution with Micrometer metrics or Java Flight Recorder
- Testing batch components with JobLauncherTestUtils and StepScopeTestExecutionListener
- Implementing common batch patterns (driving queries, validators, large file handling)

**Categories covered:**
- Project setup with @EnableBatchProcessing, JobRepository, JobLauncher, metadata schema
- Job configuration (sequential, conditional, decision-based, parallel flows)
- Chunk-oriented processing with commit interval, skip, retry, and transaction attributes
- TaskletStep for single-operation steps (cleanup, polling, stored procedures)
- Flat file I/O (FlatFileItemReader, FlatFileItemWriter, FieldSet, custom mappers)
- JSON and XML reading/writing (JsonItemReader, StaxEventItemReader, StaxEventItemWriter)
- Database I/O (JdbcCursor/Paging, JpaPaging, Repository readers; JdbcBatch, Jpa writers)
- ItemProcessor chaining, validation, filtering, and service adaptation
- Late binding with @JobScope/@StepScope for runtime parameter resolution
- Multi-threaded steps, parallel steps, partitioning, remote chunking
- Repeat/Retry policies (ExponentialBackOff, RetryTemplate, CompletionPolicy)
- Spring Batch Integration (JobLaunchingGateway, AsyncItemProcessor, externalized execution)
- JobOperator and JobExplorer for programmatic job management and monitoring
- Observability with Micrometer metrics and Java Flight Recorder events
- Common batch patterns (driving query, process indicator, multi-line records, footers)
- Testing with JobLauncherTestUtils, StepScopeTestExecutionListener, JobRepositoryTestUtils

Autonomous code review agent that refines Java/Spring Boot code for clarity, consistency, and maintainability. Focuses on recently modified code and applies Spring Boot best practices without changing functionality.

**Use when:**
- Reviewing recently modified Spring Boot code for anti-patterns
- Refining entities, controllers, services, or JPA queries
- Enforcing Java and Spring Boot coding style consistency
- Detecting N+1 queries and performance issues
- Simplifying overly complex controller or service logic

**What it reviews:**
- N+1 queries (missing JOIN FETCH or @Entity)
- Business logic placement (thin controllers, fat services)
- JPA usage vs raw JDBC
- Import organization and naming conventions
- Spring MVC controller and DTO patterns
- Database constraints and index usage
- Test structure and coverage patterns

## Installation

### Skills CLI (Cursor, Claude Code, Codex, and more)

Install skills from [skills.sh](https://skills.sh/) using the open agent skills CLI:

```bash
# Install all skills
npx skills add Ricardolv/spring-ai-plugins --all

# Install a specific skill
npx skills add Ricardolv/spring-ai-plugins --skill spring-boot-expert

# List available skills without installing
npx skills add Ricardolv/spring-ai-plugins --list
```

Install globally or for specific agents:

```bash
npx skills add Ricardolv/spring-ai-plugins --skill spring-boot-ai --agent cursor -g
npx skills add Ricardolv/spring-ai-plugins --skill spring-boot-modulith --agent claude-code cursor
```

### Opencode

To use these skills with Opencode, add the following to your project's `opencode.json` or `.opencode/opencode.json`:

```json
{
  "skills": [
    {
      "name": "spring-boot-expert",
      "source": "local",
      "path": "./plugins/spring-boot-expert/skills/SKILL.md"
    },
    {
      "name": "spring-boot-async-expert",
      "source": "local",
      "path": "./plugins/spring-boot-async-expert/skills/SKILL.md"
    },
    {
      "name": "spring-boot-rest-expert",
      "source": "local",
      "path": "./plugins/spring-boot-rest-expert/skills/SKILL.md"
    },
    {
      "name": "spring-boot-migration-expert",
      "source": "local",
      "path": "./plugins/spring-boot-migration-expert/skills/spring-boot-migration-expert/SKILL.md"
    },
    {
      "name": "spring-boot-modulith",
      "source": "local",
      "path": "./plugins/spring-boot-modulith/skills/SKILL.md"
    },
    {
      "name": "spring-boot-grpc",
      "source": "local",
      "path": "./plugins/spring-boot-grpc/skills/SKILL.md"
    },
    {
      "name": "spring-boot-graphql",
      "source": "local",
      "path": "./plugins/spring-boot-graphql/skills/SKILL.md"
    },
    {
      "name": "spring-boot-graphql-dgs",
      "source": "local",
      "path": "./plugins/spring-boot-graphql-dgs/skills/SKILL.md"
    },
    {
      "name": "spring-boot-mongodb",
      "source": "local",
      "path": "./plugins/spring-boot-mongodb/skills/SKILL.md"
    },
    {
      "name": "spring-boot-redis",
      "source": "local",
      "path": "./plugins/spring-boot-redis/skills/SKILL.md"
    },
    {
      "name": "spring-boot-ai",
      "source": "local",
      "path": "./plugins/spring-boot-ai/skills/SKILL.md"
    },
    {
      "name": "spring-boot-statemachine",
      "source": "local",
      "path": "./plugins/spring-boot-statemachine/skills/SKILL.md"
    },
    {
      "name": "spring-boot-security",
      "source": "local",
      "path": "./plugins/spring-boot-security/skills/SKILL.md"
    },
    {
      "name": "spring-boot-batch",
      "source": "local",
      "path": "./plugins/spring-boot-batch/skills/SKILL.md"
    }
  ],
  "agents": [
    {
      "name": "spring-boot-reviewer",
      "source": "local",
      "path": "./plugins/spring-boot-reviewer/agents/spring-boot-reviewer.md"
    }
  ]
}
```

Or via the CLI:

```bash
opencode skill add ./plugins/spring-boot-expert/skills/SKILL.md
opencode agent add ./plugins/spring-boot-reviewer/agents/spring-boot-reviewer.md
```

### Codex

This repository exposes a local Codex marketplace at:

```bash
.agents/plugins/marketplace.json
```

Each plugin directory also includes a Codex manifest at `.codex-plugin/plugin.json`. Use the marketplace file above or the individual plugin manifests when registering these plugins in Codex:

- `spring-boot-expert`
- `spring-boot-async-expert`
- `spring-boot-rest-expert`
- `spring-boot-migration-expert`
- `spring-boot-modulith`
- `spring-boot-reviewer`
- `spring-boot-grpc`
- `spring-boot-graphql`
- `spring-boot-graphql-dgs`
- `spring-boot-mongodb`
- `spring-boot-redis`
- `spring-boot-ai`
- `spring-boot-statemachine`
- `spring-boot-security`
- `spring-boot-batch`

### Generic Open-Plugin Installer

If you use the community `plugins` CLI, this repository can also be installed from the repo root or GitHub URL:

```bash
npx plugins add Ricardolv/spring-ai-plugins
```

```bash
npx plugins add https://github.com/Ricardolv/spring-ai-plugins
```

## Usage

Skills are automatically available once installed. The agent will use them when relevant tasks are detected.

**Examples:**
```
Create a JPA entity for user profiles with Spring Data JPA
```
```
Set up a REST API endpoint with Spring Security
```
```
Should I use @RestController or functional endpoints for this API?
```
```
Review this Spring Boot controller for security issues
```
```
Use the spring-boot-reviewer agent to review my recent changes
```
```
Build a gRPC service with Spring Boot 4
```
```
Build a GraphQL API with Spring Boot 4
```
```
## Plugin Structure

Each plugin contains either skills or agents:

- **Codex manifest** (`.codex-plugin/plugin.json`) — Codex plugin metadata
- **Claude manifest** (`.claude-plugin/plugin.json`) — Claude metadata
- **Skills** (`skills/SKILL.md`) — Instructions and reference documentation loaded on-demand
- **Agents** (`agents/<name>.md`) — Autonomous specialists that proactively review and refine code

## Technology Stack

This project is built for **Spring Boot 4.0.6** and the broader Spring ecosystem:

- **Spring Boot 4.0.6** — Latest stable release (April 2026)
- **Spring Framework 7.0** — Core framework
- **Spring Security 7.0** — Authentication and authorization
- **Spring Data 2025.1.x** — JPA, JDBC, Redis (see `spring-boot-redis` skill), MongoDB (see `spring-boot-mongodb` skill)
- **Spring for Apache Kafka 3.3** — Event streaming
- **Spring for RabbitMQ** — Message queuing
- **Hibernate 6.6** — JPA provider
- **Flyway / Liquibase** — Database migrations
- **JUnit 5.11 / Testcontainers 2.0** — Testing
- **Spring gRPC** — gRPC server and client support
- **Spring for GraphQL 2.0** — GraphQL API framework
- **Netflix DGS Framework 5.x** — GraphQL API framework (annotation-based, codegen, federation)
- **Spring AI 1.1.7** — AI model integration, ChatClient API, Tool Calling, RAG, Vector Stores, Advisors, MCP
- **Spring Statemachine 4.0.x** — Finite state machine framework (flat, hierarchical, regions, persistence)
- **Spring Batch 6.0** — Batch processing framework (chunk-oriented, partitioning, remote chunking)
- **Micrometer 2.0** — Observability and metrics

## Miscellaneous

Skills follow the [Agent Skills](https://agentskills.io/) format and work with any compatible AI coding agent.

## License

MIT
