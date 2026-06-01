# Quarkus AI Plugins

A collection of skills for AI coding agents specialized in **Quarkus 3.36.0** development and migration.

## Available Skills

- `quarkus-expert` — general Quarkus architecture, CDI/Arc, configuration, Dev Services, native builds, testing
- `quarkus-rest` — Quarkus REST (RESTEasy Reactive): JAX-RS resources, Uni/Multi, REST Client Reactive, validation, OpenAPI
- `quarkus-messaging` — SmallRye Reactive Messaging: Kafka/AMQP, pipelines, DLQ/retry patterns, observability
- `quarkus-batch` — Jakarta Batch on Quarkus: jobs/steps, chunk vs batchlet, partitioning, scheduling, testing
- `quarkus-graphql` — SmallRye GraphQL: queries/mutations/subscriptions, error handling, client patterns, testing
- `quarkus-grpc` — Quarkus gRPC: protobuf generation, @GrpcService/@GrpcClient, streaming, interceptors, TLS, health/metrics
- `quarkus-mongodb` — MongoDB Panache: repository/entity patterns, reactive APIs, aggregations, Dev Services, testing
- `quarkus-redis` — RedisDataSource/reactive Redis, Pub/Sub, Streams, caching patterns, production configuration
- `quarkus-security` — OIDC/JWT, roles/permissions, deny-by-default, identity customization, security testing
- `quarkus-ai` — Quarkus LangChain4j: @RegisterAiService, tool calling, RAG/vector stores, chat memory, observability
- `quarkus-statemachine` — workflow/state machine patterns: stateful CDI beans, event-driven transitions, Temporal guidance
- `quarkus-modulith` — modular architecture: multi-module layout, CDI boundaries, Event Bus decoupling, module testing
- `quarkus-migration` — Spring Boot → Quarkus migration guidance: dependency swap, mapping, Panache, security, testing

## Installation

### Skills CLI

Install from [skills.sh](https://skills.sh/) using the open agent skills CLI:

```bash
# Install all skills
npx skills add Ricardolv/quarkus-ai-plugins --all

# Install a specific skill
npx skills add Ricardolv/quarkus-ai-plugins --skill quarkus-expert

# List available skills without installing
npx skills add Ricardolv/quarkus-ai-plugins --list
```

### Codex

This repository exposes a local Codex marketplace at:

```bash
.agents/plugins/marketplace.json
```

## Usage

Skills are automatically available once installed. The agent will use them when relevant tasks are detected.

**Examples:**
```
Create a Quarkus REST endpoint that returns Uni<List<Product>>
```
```
Secure my Quarkus API with OIDC and @RolesAllowed
```
```
Migrate a Spring Boot JPA repository to Panache
```

## Plugin Structure

Each plugin contains skills:

- **Skills** (`skills/SKILL.md`) — instructions and reference documentation loaded on-demand
- **References** (`skills/references/*.md`) — topic-focused docs the skill can load selectively

## Technology Stack

This project targets **Quarkus 3.36.0** and common Quarkus ecosystem building blocks:

- **CDI / Arc** — dependency injection and interceptors
- **Quarkus REST (RESTEasy Reactive)** — JAX-RS resources, reactive-first request handling
- **SmallRye** — GraphQL, Reactive Messaging, JWT
- **Mutiny** — `Uni` / `Multi` reactive types
- **Panache** — persistence patterns for Hibernate ORM / MongoDB Panache
- **Quarkus Dev Services** — zero-config containers in dev/test

## License

MIT
