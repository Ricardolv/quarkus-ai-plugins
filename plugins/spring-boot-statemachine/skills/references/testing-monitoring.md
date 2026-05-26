# Testing and Monitoring

## Overview

This reference covers testing state machines with `StateMachineTestPlan`, monitoring with Spring Boot Actuator, and associated configuration.

## Testing with StateMachineTestPlan

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.statemachine</groupId>
  <artifactId>spring-statemachine-test</artifactId>
  <scope>test</scope>
</dependency>
```

### Basic Test Plan

```java
@SpringBootTest
public class StateMachineTest {

    @Autowired
    private StateMachine<States, Events> machine;

    @Test
    public void testSimpleTransition() throws Exception {
        StateMachineTestPlan<States, Events> plan =
            StateMachineTestPlanBuilder.<States, Events>builder()
                .stateMachine(machine)
                .step()
                    .expectState(States.SI)
                    .and()
                .step()
                    .sendEvent(Events.E1)
                    .expectState(States.S1)
                    .expectStateChanged(2) // initial + 1 transition
                    .and()
                .step()
                    .sendEvent(Events.E2)
                    .expectState(States.S2)
                    .expectStateChanged(3)
                    .and()
                .build();

        plan.test();
    }
}
```

### Testing with StateMachineFactory

```java
@SpringBootTest
public class StateMachineFactoryTest {

    @Autowired
    private StateMachineFactory<States, Events> factory;

    @Test
    public void testFactoryCreatedMachine() throws Exception {
        StateMachine<States, Events> machine = factory.getStateMachine();

        StateMachineTestPlan<States, Events> plan =
            StateMachineTestPlanBuilder.<States, Events>builder()
                .stateMachine(machine)
                .step()
                    .expectState(States.SI)
                    .and()
                .step()
                    .sendEvent(Events.E1)
                    .expectState(States.S1)
                    .expectStateChanged(2)
                    .expectTransition(1)
                    .and()
                .build();

        plan.test();
    }
}
```

### Testing Actions and Guards

```java
@Test
public void testActionExecution() throws Exception {
    StateMachineTestPlan<States, Events> plan =
        StateMachineTestPlanBuilder.<States, Events>builder()
            .stateMachine(machine)
            .step()
                .expectState(States.SI)
                .and()
            .step()
                .sendEvent(Events.E1)
                .expectState(States.S1)
                .expectAction(1) // expect 1 action executed
                .and()
            .build();

    plan.test();
}
```

### Testing Extended State

```java
@Test
public void testExtendedStateVariables() throws Exception {
    machine.getExtendedState().getVariables().put("count", 0);

    StateMachineTestPlan<States, Events> plan =
        StateMachineTestPlanBuilder.<States, Events>builder()
            .stateMachine(machine)
            .step()
                .sendEvent(Events.E1)
                .expectState(States.S1)
                .expectVariable("count")
                    .expected(true)
                    .and()
                .and()
            .build();

    plan.test();
}
```

### Testing Deferred Events

```java
@Test
public void testDeferredEvents() throws Exception {
    StateMachineTestPlan<States, Events> plan =
        StateMachineTestPlanBuilder.<States, Events>builder()
            .stateMachine(machine)
            .step()
                .expectState(States.SI)
                .and()
            .step()
                .sendEvent(Events.E1)
                .expectState(States.S1)
                .expectDeferred(0) // no deferred events
                .and()
            .build();

    plan.test();
}
```

### Testing with Manual Assertions

```java
@Test
public void testWithManualAssertions() throws Exception {
    machine.start();
    assertThat(machine.getState().getId()).isEqualTo(States.SI);

    boolean accepted = machine.sendEvent(Events.E1);
    assertThat(accepted).isTrue();
    assertThat(machine.getState().getId()).isEqualTo(States.S1);

    accepted = machine.sendEvent(Events.E2);
    assertThat(accepted).isTrue();
    assertThat(machine.getState().getId()).isEqualTo(States.S2);
}
```

## Monitoring with Spring Boot Actuator

### Auto-Configuration

Spring Statemachine auto-configures Actuator endpoints when `spring-statemachine-autoconfigure` is on the classpath (included via the starter).

```properties
# Enable state machine monitoring
spring.statemachine.monitoring.enabled=true
```

### Actuator Endpoints

When monitoring is enabled, the following Actuator endpoints are available:

- `/actuator/statemachine` - List all state machines
- `/actuator/statemachine/{id}` - Details for a specific machine
- `/actuator/statemachine/{id}/start` - Start a machine
- `/actuator/statemachine/{id}/stop` - Stop a machine

### Micrometer Metrics

Spring Statemachine publishes metrics via Micrometer when monitoring is enabled:

- `spring.statemachine.states` - Number of states
- `spring.statemachine.transitions` - Number of transitions
- `spring.statemachine.transitions.accepted` - Accepted transitions count
- `spring.statemachine.transitions.rejected` - Rejected transitions count
- `spring.statemachine.machine.started` - Machine start events
- `spring.statemachine.machine.stopped` - Machine stop events
- `spring.statemachine.machine.error` - Machine error events

### Custom Metrics

```java
@Bean
public StateMachineListener<States, Events> metricsListener(MeterRegistry registry) {
    Counter transitionCounter = Counter.builder("app.statemachine.transitions")
        .description("Number of state transitions")
        .register(registry);

    return new StateMachineListenerAdapter<States, Events>() {
        @Override
        public void stateChanged(State<States, Events> from, State<States, Events> to) {
            transitionCounter.increment();
        }
    };
}
```

### Tracing

When Spring Cloud Sleuth is on the classpath, state machine operations are traced with distributed tracing spans.

## Spring Boot Configuration Properties

```properties
# Enable/disable state machine auto-configuration
spring.statemachine.enabled=true

# State machine name (used with @EnableStateMachine)
spring.statemachine.name=myMachine

# Enable monitoring
spring.statemachine.monitoring.enabled=true

# Enable Actuator endpoints
management.endpoints.web.exposure.include=statemachine
management.endpoint.statemachine.enabled=true
```

## State Machine Error Handling

### Error Handling in Actions

```java
@Bean
public Action<States, Events> safeAction() {
    return context -> {
        try {
            // business logic that may throw
        } catch (Exception e) {
            context.getStateMachine()
                .sendEvent(Events.ERROR);
        }
    };
}
```

### Error Handling with Interceptors

```java
public class ErrorHandlerInterceptor extends StateMachineInterceptorAdapter<States, Events> {

    @Override
    public Exception stateMachineError(StateMachine<States, Events> stateMachine,
            Exception exception) {
        // log error, send alert, etc.
        log.error("State machine error: {}", exception.getMessage());
        return exception; // return null to suppress the error
    }
}
```

### State Machine Error Event

```java
@Component
public class ErrorEventListener {

    @EventListener
    public void handleError(OnStateMachineError<States, Events> event) {
        Exception exception = event.getException();
        StateMachine<States, Events> machine = event.getStateMachine();
        // handle error appropriately
    }
}
```
