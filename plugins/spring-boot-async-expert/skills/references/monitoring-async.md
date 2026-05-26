# Monitoring Async Processing Reference

Reference: Spring Boot 4.0.6 — Metrics, Observability
Source: https://docs.spring.io/spring-boot/reference/actuator/metrics.html
Source: https://docs.spring.io/spring-boot/reference/actuator/observability.html

## Micrometer Metrics

Spring Boot Actuator provides auto-configuration for Micrometer, the application metrics facade.

### Dependencies

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus' // for Prometheus
```

### Auto-configured Metrics (relevant to async processing)

| Metric | Tags | Description |
|---|---|---|
| `spring.task.executor.active` | `name` | Active thread count |
| `spring.task.executor.completed` | `name` | Completed task count |
| `spring.task.executor.pool.core` | `name` | Core pool size |
| `spring.task.executor.pool.max` | `name` | Maximum pool size |
| `spring.task.executor.pool.size` | `name` | Current pool size |
| `spring.task.executor.queue.remaining` | `name` | Remaining queue capacity |
| `spring.task.scheduler.tasks.active` | `name` | Active scheduled tasks |
| `kafka.consumer.fetch.manager.records.lag` | `topic, partition` | Consumer lag |
| `rabbitmq.queue.messages` | `queue, vhost` | Queue depth |

### Custom Async Metrics

```java
@Component
public class AsyncMetrics {

    private final MeterRegistry meterRegistry;
    private final Counter successCounter;
    private final Counter failureCounter;
    private final Timer processingTimer;

    public AsyncMetrics(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.successCounter = Counter.builder("async.process.success")
            .description("Successful async operations")
            .register(meterRegistry);
        this.failureCounter = Counter.builder("async.process.failure")
            .description("Failed async operations")
            .register(meterRegistry);
        this.processingTimer = Timer.builder("async.process.duration")
            .description("Async processing duration")
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(meterRegistry);
    }

    @Async
    public CompletableFuture<Void> monitoredProcess() {
        return processingTimer.record(() -> {
            try {
                // business logic
                successCounter.increment();
                return CompletableFuture.completedFuture(null);
            } catch (Exception e) {
                failureCounter.increment();
                return CompletableFuture.failedFuture(e);
            }
        });
    }
}
```

## Task Executor Metrics

### Register TaskExecutor for metrics

```java
@Configuration
public class TaskExecutorMetricsConfig {

    @Bean
    public ThreadPoolTaskExecutor monitoredExecutor(
            ThreadPoolTaskExecutorBuilder builder,
            MeterRegistry meterRegistry) {
        ThreadPoolTaskExecutor executor = builder
            .corePoolSize(5)
            .maxPoolSize(10)
            .queueCapacity(50)
            .threadNamePrefix("async-exec-")
            .build();
        new ThreadPoolTaskExecutorMetrics(executor, "async.executor", meterRegistry);
        return executor;
    }
}
```

## Observability with Micrometer Observation

### ObservationRegistry

```java
@Component
public class ObservableAsyncService {

    private final ObservationRegistry observationRegistry;

    public ObservableAsyncService(ObservationRegistry observationRegistry) {
        this.observationRegistry = observationRegistry;
    }

    @Async
    public CompletableFuture<Result> processWithObservation(Order order) {
        return CompletableFuture.supplyAsync(() ->
            Observation.createNotStarted("order.process", observationRegistry)
                .lowCardinalityKeyValue("region", order.region())
                .lowCardinalityKeyValue("type", order.type().name())
                .highCardinalityKeyValue("orderId", order.id().toString())
                .observe(() -> {
                    // business logic — generates metrics + traces
                    return processOrder(order);
                })
        );
    }
}
```

### Context Propagation for @Async

When working with `@Async` methods, the observability context does not propagate across threads automatically.
Register a `ContextPropagatingTaskDecorator`:

```java
@Configuration(proxyBeanMethods = false)
class ContextPropagationConfig {

    @Bean
    ContextPropagatingTaskDecorator contextPropagatingTaskDecorator() {
        return new ContextPropagatingTaskDecorator();
    }
}
```

This must also be applied to the `TaskExecutor`:

```java
@Bean
ThreadPoolTaskExecutor taskExecutor(
        ThreadPoolTaskExecutorBuilder builder,
        ContextPropagatingTaskDecorator decorator) {
    ThreadPoolTaskExecutor executor = builder
        .corePoolSize(5)
        .maxPoolSize(10)
        .build();
    executor.setTaskDecorator(decorator);
    return executor;
}
```

### Observation Annotations

Enable annotation-based observability:

```properties
management.observations.annotations.enabled=true
```

Then use `@Observed`:

```java
@Service
public class MonitoredService {

    @Async
    @Observed(name = "async.service.call",
              contextualName = "process-data",
              lowCardinalityKeyValues = {"operation", "async-process"})
    public CompletableFuture<Data> process(Input input) {
        return CompletableFuture.completedFuture(doWork(input));
    }
}
```

## Kafka Metrics

### Consumer Lag Monitoring

```properties
management.endpoint.metrics.enabled=true
management.metrics.export.prometheus.enabled=true
spring.kafka.consumer.properties[enable.auto.commit]=true
```

### Kafka Producer/Consumer Metrics

Micrometer auto-configures Kafka metrics when `micrometer-core` is on the classpath:

```java
@Bean
public KafkaTemplate<String, Object> monitoredKafkaTemplate(
        ProducerFactory<String, Object> producerFactory,
        MeterRegistry meterRegistry) {
    KafkaTemplate<String, Object> template = new KafkaTemplate<>(producerFactory);
    template.setObservationEnabled(true); // enable Micrometer observation
    return template;
}
```

## RabbitMQ Metrics

### RabbitMQ Metrics via Micrometer

```java
@Configuration
public class RabbitMQMetricsConfig {

    @Bean
    public ConnectionFactory monitoredConnectionFactory(
            ConnectionFactory connectionFactory,
            MeterRegistry meterRegistry) {
        return new MicrometerConnectionFactory(connectionFactory, meterRegistry);
    }
}
```

### Queue Monitoring

```properties
management.metrics.export.prometheus.enabled=true
management.metrics.tags.application=${spring.application.name}
```

## Actuator Endpoints

### Enable relevant endpoints

```properties
management.endpoints.web.exposure.include=health,metrics,prometheus,scheduledtasks,integrationgraph
```

### /actuator/metrics

```
GET /actuator/metrics/spring.task.executor.active
GET /actuator/metrics/kafka.consumer.fetch.manager.records.lag
GET /actuator/metrics/rabbitmq.queue.messages
```

### /actuator/scheduledtasks

Exposes all `@Scheduled` tasks registered in the context:

```json
{
  "cron": [
    { "expression": "0 0 2 * * ?", "runnable": "com.example.ReportScheduler.nightlyReport" }
  ],
  "fixedDelay": [
    { "initialDelay": 0, "interval": 60000, "runnable": "com.example.CleanupService.cleanup" }
  ]
}
```

### /actuator/integrationgraph

Returns the full Spring Integration graph including channels and endpoints.

## Common Tags

```properties
management.observations.key-values.region=us-east-1
management.observations.key-values.stack=production
management.observations.key-values.service=order-processing
```

## Preventing Observations

```properties
management.observations.enable.denied.prefix=false
```

Or programmatically:

```java
@Component
class MyObservationPredicate implements ObservationPredicate {
    @Override
    public boolean test(String name, Observation.Context context) {
        return !name.contains("health") && !name.contains("heartbeat");
    }
}
```

## Custom Health Indicator for Async Processing

```java
@Component
public class AsyncHealthIndicator implements HealthIndicator {

    private final ThreadPoolTaskExecutor executor;

    public AsyncHealthIndicator(ThreadPoolTaskExecutor executor) {
        this.executor = executor;
    }

    @Override
    public Health health() {
        int active = executor.getActiveCount();
        int queueSize = executor.getThreadPoolExecutor().getQueue().size();

        if (active > executor.getMaxPoolSize() * 0.8) {
            return Health.unknown()
                .withDetail("activeThreads", active)
                .withDetail("queueSize", queueSize)
                .withDetail("status", "near capacity")
                .build();
        }

        return Health.up()
            .withDetail("activeThreads", active)
            .withDetail("queueSize", queueSize)
            .build();
    }
}
```

## Tracing

### Dependency

```groovy
implementation 'io.micrometer:micrometer-tracing-bridge-brave'
```

### Configuration

```properties
management.tracing.sampling.probability=1.0
```

### Custom Trace for Async Operations

```java
@Component
public class TracingAsyncService {

    private final Tracer tracer;

    public TracingAsyncService(Tracer tracer) {
        this.tracer = tracer;
    }

    @Async
    public CompletableFuture<Void> tracedProcess() {
        ScopedSpan span = tracer.startScopedSpan("async.process");
        try {
            // business logic
            return CompletableFuture.completedFuture(null);
        } catch (Exception e) {
            span.error(e);
            return CompletableFuture.failedFuture(e);
        } finally {
            span.end();
        }
    }
}
```

## Alerts Configuration

### Setting up Micrometer + Prometheus + AlertManager

```yaml
# prometheus.yml (example alert rule)
groups:
  - name: async_alerts
    rules:
      - alert: AsyncQueueFull
        expr: spring_task_executor_queue_remaining{name="taskExecutor"} < 10
        for: 5m
        labels: { severity: warning }
        annotations:
          summary: "Async task queue is nearly full"
```

```yaml
# application.yml
management:
  metrics:
    export:
      prometheus:
        enabled: true
  endpoints:
    web:
      exposure:
        include: prometheus,health,metrics
```
