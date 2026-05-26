# Async Executor Guide

Reference: Spring Boot 4.0.6 — Task Execution and Scheduling
Source: https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html

## Auto-configured AsyncTaskExecutor

Spring Boot auto-configures an `AsyncTaskExecutor` bean when no custom `Executor` is present.

### Virtual Threads Behavior

- If `spring.threads.virtual.enabled=true` (Java 21+): `SimpleAsyncTaskExecutor` using virtual threads
- Otherwise: `ThreadPoolTaskExecutor` with sensible defaults

### Default ThreadPoolTaskExecutor Settings

| Property | Default | Description |
|---|---|---|
| Core threads | 8 | Initial pool size |
| Max threads | unbounded | Grow/shrink according to load |
| Queue capacity | unbounded | Tasks queued before pool expands |

### Fine-tuning

```properties
spring.task.execution.pool.max-size=16
spring.task.execution.pool.queue-capacity=100
spring.task.execution.pool.keep-alive=10s
```

## Using @Async

Enable async processing:

```java
@SpringBootApplication
@EnableAsync
public class Application { }
```

Create an async service:

```java
@Service
public class NotificationService {

    @Async("taskExecutor")
    public CompletableFuture<Void> sendEmail(Long userId) {
        // background execution
        return CompletableFuture.completedFuture(null);
    }
}
```

### Important Rules

- `@Async` methods must be called from external callers (self-invocation bypasses proxy)
- Return type must be `void` or `CompletableFuture`/`Future`
- `@Async` methods must be `public`
- Transactional semantics: `@Async` and `@Transactional` can be combined, but transaction context does not propagate across threads

## Custom TaskExecutor

### Register custom executor via bean

```java
@Configuration(proxyBeanMethods = false)
public class TaskExecutorConfig {

    @Bean("taskExecutor")
    ThreadPoolTaskExecutor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("async-");
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        executor.initialize();
        return executor;
    }
}
```

### Using ThreadPoolTaskExecutorBuilder

```java
@Bean
ThreadPoolTaskExecutor taskExecutor(ThreadPoolTaskExecutorBuilder builder) {
    return builder
        .corePoolSize(5)
        .maxPoolSize(10)
        .queueCapacity(50)
        .threadNamePrefix("async-")
        .build();
}
```

### AsyncConfigurer approach

```java
@Configuration(proxyBeanMethods = false)
public class AsyncConfig implements AsyncConfigurer {

    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("custom-async-");
        executor.initialize();
        return executor;
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
            logger.error("Async error in " + method.getName(), ex);
    }
}
```

## applicationTaskExecutor

A bean named `applicationTaskExecutor` is used for:

- Spring MVC async request handling
- Spring WebFlux blocking execution
- Spring GraphQL Callable handling
- Spring WebSocket channels
- JPA bootstrap executor
- Bean background initialization

```java
@Bean("applicationTaskExecutor")
SimpleAsyncTaskExecutor applicationTaskExecutor() {
    return new SimpleAsyncTaskExecutor("app-");
}
```

### Force mode

If you need both a custom Executor and the auto-configured `AsyncTaskExecutor`:

```properties
spring.task.execution.mode=force
```

This forces the auto-configured executor for all integrations even when custom executors exist.

### Non-candidate bean

```java
@Bean(defaultCandidate = false)
@Qualifier("scheduledExecutorService")
ScheduledExecutorService scheduledExecutorService() {
    return Executors.newSingleThreadScheduledExecutor();
}
```

## Virtual Threads Configuration

```properties
spring.threads.virtual.enabled=true
```

When enabled:
- `SimpleAsyncTaskExecutor` is auto-configured instead of `ThreadPoolTaskExecutor`
- `spring.task.execution.pool.*` properties are ignored for the auto-configured executor
- `ThreadPoolTaskExecutorBuilder` creates `SimpleAsyncTaskExecutor` instances
- `SimpleAsyncTaskExecutorBuilder` is auto-configured for virtual threads

## Error Handling with @Async

### Using CompletableFuture error handling

```java
@Async
public CompletableFuture<Result> processData() {
    try {
        return CompletableFuture.completedFuture(doWork());
    } catch (Exception e) {
        return CompletableFuture.failedFuture(e);
    }
}
```

### AsyncUncaughtExceptionHandler

For `void` methods, errors must be caught via `AsyncUncaughtExceptionHandler`:

```java
@Configuration
public class AsyncConfig implements AsyncConfigurer {

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) -> {
            log.error("Async method {} threw exception", method.getName(), ex);
            notificationService.sendAlert("Async failure: " + ex.getMessage());
        };
    }
}
```

### Transactional outbox pattern

```java
@Transactional
public void registerUser(CreateUserRequest request) {
    User user = userRepository.save(new User(request.name(), request.email()));
    TransactionSynchronizationManager.registerSynchronization(
        new TransactionSynchronization() {
            @Override
            public void afterCommit() {
                notificationService.sendWelcomeEmail(user.getId());
            }
        }
    );
}
```

## Scheduled Tasks Auto-configuration

Spring Boot auto-configures a `TaskScheduler`:

- Virtual threads enabled: `SimpleAsyncTaskScheduler`
- Otherwise: `ThreadPoolTaskScheduler` (1 thread by default)

```properties
spring.task.scheduling.thread-name-prefix=scheduling-
spring.task.scheduling.pool.size=2
```
