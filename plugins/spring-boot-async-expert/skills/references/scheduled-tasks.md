# Scheduled Tasks Reference

Reference: Spring Boot 4.0.6 — Task Execution and Scheduling
Source: https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html

## Enabling Scheduling

```java
@SpringBootApplication
@EnableScheduling
public class Application { }
```

## @Scheduled Annotation

### Fixed Rate

Executes at fixed intervals regardless of previous execution completion:

```java
@Component
public class ReportGenerator {

    private static final Logger log = LoggerFactory.getLogger(ReportGenerator.class);

    @Scheduled(fixedRate = 60_000) // every 60 seconds
    public void generateReports() {
        log.info("Generating reports at {}", Instant.now());
        reportService.generateDailyReports();
    }
}
```

### Fixed Delay

Executes with a delay after the previous execution completes:

```java
@Scheduled(fixedDelay = 30_000) // 30 seconds after previous finishes
public void cleanupOldRecords() {
    cleanupService.removeOldRecords();
}
```

### Fixed Delay with Initial Delay

```java
@Scheduled(fixedDelay = 60_000, initialDelay = 10_000)
public void delayedStartup() {
    // runs 10 seconds after startup, then every 60 seconds after completion
}
```

### Cron Expressions

```java
@Scheduled(cron = "0 0 2 * * ?") // every night at 2 AM
public void nightlyReport() {
    reportService.generateAndSendReport();
}
```

#### Cron Expression Format

```
second minute hour day-of-month month day-of-week
```

| Position | Field | Values | Special Characters |
|---|---|---|---|
| 1 | second | 0-59 | , - * / |
| 2 | minute | 0-59 | , - * / |
| 3 | hour | 0-23 | , - * / |
| 4 | day-of-month | 1-31 | , - * ? / L W |
| 5 | month | 1-12 or JAN-DEC | , - * / |
| 6 | day-of-week | 1-7 or SUN-SAT | , - * ? / L # |
| 7 | year (optional) | empty or 1970-2099 | , - * / |

#### Examples

| Expression | Meaning |
|---|---|
| `0 0 * * * ?` | Every hour |
| `0 */5 * * * ?` | Every 5 minutes |
| `0 0 8-17 * * MON-FRI` | Every hour 8 AM-5 PM weekdays |
| `0 0 0 1 * ?` | Midnight on first day of month |
| `0 0/30 9-17 * * ?` | Every 30 min between 9-17 |
| `0 0 12 ? * WED` | Every Wednesday at noon |
| `0 0 2 ? * 1#3` | Third Monday of the month at 2 AM |

#### Cron Zones

```java
@Scheduled(cron = "0 0 2 * * ?", zone = "America/New_York")
public void scheduledWithTimezone() { }
```

## Auto-configured TaskScheduler

Spring Boot auto-configures a `TaskScheduler`:

- Virtual threads enabled (`spring.threads.virtual.enabled=true`): `SimpleAsyncTaskScheduler`
- Otherwise: `ThreadPoolTaskScheduler` with 1 thread by default

### Configure the Scheduler

```properties
spring.task.scheduling.thread-name-prefix=scheduling-
spring.task.scheduling.pool.size=5
```

### Custom Scheduler Configuration

```java
@Configuration(proxyBeanMethods = false)
public class SchedulerConfig {

    @Bean
    ThreadPoolTaskScheduler taskScheduler(ThreadPoolTaskSchedulerBuilder builder) {
        return builder
            .poolSize(5)
            .threadNamePrefix("sched-")
            .awaitTerminationSeconds(30)
            .waitForTasksToCompleteOnShutdown(true)
            .build();
    }
}
```

## Error Handling in Scheduled Tasks

### Try-Catch (Recommended)

```java
@Component
public class ReportScheduler {

    private static final Logger log = LoggerFactory.getLogger(ReportScheduler.class);
    private final NotificationClient notificationClient;

    @Scheduled(cron = "0 0 2 * * ?")
    public void generateNightlyReport() {
        try {
            reportService.generateAndSendReport();
        } catch (Exception e) {
            log.error("Nightly report generation failed", e);
            notificationClient.sendAlert("Report failed: " + e.getMessage());
        }
    }
}
```

### Global ErrorHandler

```java
@Component
public class ScheduledTaskErrorHandler implements ErrorHandler {

    private static final Logger log = LoggerFactory.getLogger(ScheduledTaskErrorHandler.class);

    @Override
    public void handleError(Throwable t) {
        log.error("Scheduled task execution failed", t);
    }
}
```

## Conditional Scheduling

### Using profiles

```java
@Component
@Profile("production")
public class ProductionScheduler {

    @Scheduled(cron = "0 0 2 * * ?")
    public void productionTask() { }
}
```

### Using conditional expressions

```java
@Component
public class ConfigurableScheduler {

    @Value("${scheduler.reports.enabled:true}")
    private boolean reportsEnabled;

    @Scheduled(cron = "${scheduler.reports.cron:0 0 2 * * ?}")
    public void conditionalTask() {
        if (reportsEnabled) {
            reportService.generateAndSendReport();
        }
    }
}
```

## Programmatic Scheduling with TaskScheduler

```java
@Service
public class DynamicTaskService {

    private final TaskScheduler taskScheduler;
    private final Map<String, ScheduledFuture<?>> scheduledTasks = new ConcurrentHashMap<>();

    public DynamicTaskService(TaskScheduler taskScheduler) {
        this.taskScheduler = taskScheduler;
    }

    public void scheduleTask(String taskId, Runnable task, Instant startTime) {
        ScheduledFuture<?> future = taskScheduler.schedule(task, startTime);
        scheduledTasks.put(taskId, future);
    }

    public void scheduleRecurring(String taskId, Runnable task, Duration interval) {
        ScheduledFuture<?> future = taskScheduler.scheduleAtFixedRate(task, interval);
        scheduledTasks.put(taskId, future);
    }

    public boolean cancelTask(String taskId) {
        ScheduledFuture<?> future = scheduledTasks.remove(taskId);
        if (future != null) {
            return future.cancel(false);
        }
        return false;
    }
}
```

## Integration with Quartz

### Using Quartz Scheduler with Spring Boot

```properties
spring.quartz.job-store-type=jdbc
spring.quartz.properties.org.quartz.scheduler.instanceName=MyScheduler
```

```java
@Component
public class SampleJob extends QuartzJobBean {

    @Override
    protected void executeInternal(JobExecutionContext context) {
        // job logic
    }
}
```

## Monitoring Scheduled Tasks

### Actuator endpoint

The `/actuator/scheduledtasks` endpoint exposes all scheduled tasks:

```json
{
  "cron": [
    {
      "expression": "0 0 2 * * ?",
      "runnable": "com.example.ReportScheduler.generateNightlyReport"
    }
  ],
  "fixedRate": [],
  "fixedDelay": [
    {
      "initialDelay": 10000,
      "interval": 60000,
      "runnable": "com.example.CleanupService.cleanupOldRecords"
    }
  ]
}
```
