# Spring Boot Async Expert Plugin

A plugin providing expert guidance for Spring Boot applications using asynchronous processing patterns.

## What's Included

### Skill: spring-boot-async-expert

Provides expert guidance for:

- **@Async Tasks** - Patterns for async method execution with TaskExecutor configuration
- **Spring for Apache Kafka** - Producers, consumers, topic configuration, error handling
- **Spring for RabbitMQ** - Queues, exchanges, bindings, message listeners
- **Scheduled Tasks** - @Scheduled with cron, fixed rate, fixed delay
- **Spring Integration** - Enterprise integration patterns, channels, gateways
- **Error Handling** - Retry templates, dead letter queues, error channels
- **Monitoring** - Micrometer metrics, observability for async processing

## Usage

The skill is automatically invoked when Claude detects relevant triggers:

- "Create an @Async method for..."
- "Configure a Kafka consumer"
- "Set up RabbitMQ messaging"
- "Schedule a background job"
- "Handle message processing failures"
- "Monitor async task execution"

## Reference Documentation

The plugin includes comprehensive reference documentation in `skills/references/`:

| File | Topics |
|------|--------|
| `async-executor-guide.md` | @Async, TaskExecutor, CompletableFuture, error handling |
| `kafka-integration.md` | Spring for Apache Kafka, producers, consumers, serdes |
| `rabbitmq-integration.md` | Spring for RabbitMQ, exchanges, bindings, RPC |
| `scheduled-tasks.md` | @Scheduled, cron expressions, SchedulerConfig |
| `spring-integration.md` | Integration flows, channels, gateways, transformers |
| `error-handling.md` | RetryTemplate, DeadLetterPublishingRecoveryHandler |
| `monitoring-async.md` | Micrometer, metrics, observability patterns |

## Requirements

- Spring Boot 4.0.6+
- Java 17+ (Java 25 recommended)
- Kafka/RabbitMQ broker (if using messaging)

## License

MIT
