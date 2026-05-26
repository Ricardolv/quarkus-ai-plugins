---
name: spring-boot-async-expert
description: Expert Spring Boot asynchronous processing guidance. Use when implementing background tasks with @Async, configuring TaskExecutor, integrating Kafka or RabbitMQ, scheduling periodic jobs with @Scheduled, designing Spring Integration flows, or handling async error and retry patterns in Spring Boot 4.0. Do not use for general Spring Boot questions unrelated to async, non-Spring messaging systems, or ML/data pipeline orchestration.
---

# Spring Boot Async Expert

## Instructions

### Step 1: Classify the Request

Identify the task category from the request:

- **Async execution** — @Async methods, ThreadPoolTaskExecutor, CompletableFuture, @Async exception handling → read `references/async-executor-guide.md`
- **Kafka integration** — producers, consumers, topics, serdes, error handling, KafkaTemplate → read `references/kafka-integration.md`
- **RabbitMQ integration** — exchanges, queues, bindings, RabbitTemplate, listeners → read `references/rabbitmq-integration.md`
- **Scheduled tasks** — @Scheduled, cron expressions, fixed rate/delay, SchedulerConfig → read `references/scheduled-tasks.md`
- **Spring Integration** — integration flows, channels, gateways, transformers, routers → read `references/spring-integration.md`
- **Error handling** — retry templates, dead letter queues, error channels, recovery handlers → read `references/error-handling.md`
- **Monitoring** — Micrometer metrics, observability, health indicators for async → read `references/monitoring-async.md`

If the request spans multiple categories, read all relevant reference files before continuing.

### Step 2: Read the Reference File(s)

Read each reference file identified in Step 1. Do not proceed to implementation without reading the relevant reference.

### Step 3: Implement

Apply the patterns from the reference file. Before presenting the solution, verify:

- @Async methods are called from external callers (self-invocation bypasses proxy)
- TaskExecutor is configured with appropriate pool sizes and queue capacity
- Message payloads are serializable (use DTOs, avoid entity references)
- Error handlers and retry policies are configured for resilience
- Long-running tasks have timeouts configured

## Examples

### Basic @Async Background Task

**Request:** "Send welcome emails in the background after user registration"

```java
@Service
@Transactional
public class UserRegistrationService {

    private final UserRepository userRepository;
    private final NotificationService notificationService;

    public UserRegistrationService(UserRepository userRepository, NotificationService notificationService) {
        this.userRepository = userRepository;
        this.notificationService = notificationService;
    }

    public User register(CreateUserRequest request) {
        User user = userRepository.save(new User(request.name(), request.email()));
        // Queue async after transaction commit
        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    notificationService.sendWelcomeEmail(user.getId());
                }
            }
        );
        return user;
    }
}

@Service
public class NotificationService {

    private final JavaMailSender mailSender;

    public NotificationService(JavaMailSender mailSender) {
        this.mailSender = mailSender;
    }

    @Async("taskExecutor")
    @Retryable(
        retryFor = MailException.class,
        maxAttempts = 3,
        backoff = @Backoff(delay = 2000, multiplier = 2)
    )
    public CompletableFuture<Void> sendWelcomeEmail(Long userId) {
        User user = userRepository.findById(userId).orElseThrow();
        mailSender.send(SimpleMailMessageBuilder.builder()
            .to(user.getEmail())
            .subject("Welcome!")
            .text("Hi %s, welcome to our platform!".formatted(user.getName()))
            .build());
        return CompletableFuture.completedFuture(null);
    }
}
```

### Kafka Producer-Consumer

**Request:** "Process orders through Kafka for inventory and shipping"

```java
// Producer
@Service
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public OrderEventPublisher(KafkaTemplate<String, OrderEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    @Transactional
    public void orderCreated(Order order) {
        // Transactional outbox pattern — produce after commit
        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    OrderEvent event = new OrderEvent(order.getId(), order.getStatus());
                    kafkaTemplate.send("orders", order.getId().toString(), event);
                }
            }
        );
    }
}

// Consumer
@Component
public class OrderConsumer {

    private final InventoryService inventoryService;

    public OrderConsumer(InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }

    @KafkaListener(topics = "orders", groupId = "inventory-group")
    public void onOrderCreated(OrderEvent event, @Header(KafkaHeaders.RECEIVED_KEY) String key) {
        inventoryService.reserveInventory(event.orderId());
    }
}
```

### Scheduled Task with Error Handling

**Request:** "Run nightly report generation with error notification"

```java
@Component
public class ReportScheduler {

    private final ReportService reportService;
    private final NotificationClient notificationClient;

    private static final Logger log = LoggerFactory.getLogger(ReportScheduler.class);

    @Scheduled(cron = "0 0 2 * * ?") // every night at 2 AM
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
