# Temporal — Durable Workflows in Quarkus (`quarkus-temporal`)

Temporal is a workflow engine that provides durable execution (timers, retries, state, visibility) without hand-rolling complex state machines.
In Quarkus, you can integrate it via the **Quarkiverse** extension `io.quarkiverse.temporal:quarkus-temporal`.

## Add the Extension

```xml
<dependency>
  <groupId>io.quarkiverse.temporal</groupId>
  <artifactId>quarkus-temporal</artifactId>
</dependency>
```

## Minimal Configuration

At minimum, configure a worker task queue and register workflow/activity classes:

```properties
quarkus.temporal.worker.task-queue=OrderWorkflow
quarkus.temporal.worker.workflow-classes[0]=com.example.workflow.OrderWorkflowImpl
quarkus.temporal.worker.activity-classes[0]=com.example.workflow.OrderActivitiesImpl
```

## Workflow + Activities (Java SDK shape)

### Workflow interface

```java
import io.temporal.workflow.WorkflowInterface;
import io.temporal.workflow.WorkflowMethod;
import io.temporal.workflow.SignalMethod;

@WorkflowInterface
public interface OrderWorkflow {

  @WorkflowMethod
  void process(String orderId);

  @SignalMethod
  void cancel(String reason);
}
```

### Workflow implementation (deterministic)

```java
import io.temporal.activity.ActivityOptions;
import io.temporal.workflow.Workflow;
import java.time.Duration;

public class OrderWorkflowImpl implements OrderWorkflow {

  private final OrderActivities activities =
      Workflow.newActivityStub(
          OrderActivities.class,
          ActivityOptions.newBuilder()
              .setStartToCloseTimeout(Duration.ofMinutes(2))
              .build());

  private boolean cancelled;

  @Override
  public void process(String orderId) {
    activities.reserveInventory(orderId);
    activities.chargePayment(orderId);

    // timers must be deterministic
    Workflow.sleep(Duration.ofMinutes(5));

    if (!cancelled) {
      activities.confirm(orderId);
    }
  }

  @Override
  public void cancel(String reason) {
    this.cancelled = true;
  }
}
```

### Activities (side effects allowed)

```java
import io.temporal.activity.ActivityInterface;
import io.temporal.activity.ActivityMethod;

@ActivityInterface
public interface OrderActivities {

  @ActivityMethod
  void reserveInventory(String orderId);

  @ActivityMethod
  void chargePayment(String orderId);

  @ActivityMethod
  void confirm(String orderId);
}
```

Activities are where you call external systems (DB, HTTP APIs, messaging). In Quarkus, activities are good places to use CDI injection.

## Starting a Workflow from Quarkus (inject `WorkflowClient`)

```java
import io.temporal.client.WorkflowClient;
import io.temporal.client.WorkflowOptions;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrderWorkflowStarter {

  @Inject
  WorkflowClient workflowClient;

  public void start(String orderId) {
    OrderWorkflow workflow =
        workflowClient.newWorkflowStub(
            OrderWorkflow.class,
            WorkflowOptions.newBuilder()
                .setTaskQueue("OrderWorkflow")
                .setWorkflowId(orderId)
                .build());

    WorkflowClient.start(workflow::process, orderId);
  }
}
```

## Determinism Rules (critical)

Workflow code is replayed and must be deterministic:

- **Do not** call external services in workflows (use activities)
- **Do not** use:
  - `System.currentTimeMillis()` → use `Workflow.currentTimeMillis()`
  - `UUID.randomUUID()` → use `Workflow.randomUUID()`
  - `Thread.sleep(...)` → use `Workflow.sleep(Duration)`
  - random generators / non-seeded randomness → use Temporal APIs

## When to Choose Temporal vs a CDI State Machine

- **Choose Temporal**: long-running workflows, timers, retries, durable orchestration, human-in-the-loop, exactly-once-ish progress semantics.
- **Choose CDI state machine**: short-lived workflows, strictly local transitions, simpler ops footprint.
