# Actions, Guards, Transitions, and Triggers

## Overview

This reference covers actions (entry, exit, do), guards, triggers (event and timer), transition error handling, reactive support, and the StateContext lifecycle.

## Actions

### Action Interface

```java
@FunctionalInterface
public interface Action<S, E> {
    void execute(StateContext<S, E> context);
}
```

### Transition Actions

Actions executed when a transition fires.

```java
@Override
public void configure(StateMachineTransitionConfigurer<States, Events> transitions)
        throws Exception {
    transitions
        .withExternal()
            .source(States.S1)
            .target(States.S2)
            .event(Events.E1)
            .action(action());
}

@Bean
public Action<States, Events> action() {
    return context -> {
        // business logic
        ExtendedState extendedState = context.getExtendedState();
        extendedState.getVariables().put("processed", true);
    };
}
```

### Entry, Exit, and State (Do) Actions

```java
@Override
public void configure(StateMachineStateConfigurer<States, Events> states)
        throws Exception {
    states
        .withStates()
            .initial(States.S1, entryAction())      // initial action (runs once on start)
            .state(States.S1, entryAction(), exitAction())  // entry and exit
            .state(States.S2, doAction())                     // state (do) action
            .stateEntry(States.S3, entryAction(), errorEntryAction())
            .stateDo(States.S3, doAction(), errorDoAction())
            .stateExit(States.S3, exitAction(), errorExitAction());
}
```

- **Entry action**: runs when the state is entered
- **Exit action**: runs when the state is exited
- **Do (state) action**: runs after entry, can be cancelled on exit

### State Action Policy

```java
@Override
public void configure(StateMachineConfigurationConfigurer<States, Events> config)
        throws Exception {
    config
        .withConfiguration()
            // IMMEDIATE_CANCEL: cancel immediately when state exits
            // TIMEOUT_CANCEL: wait for completion before cancellation
            .stateDoActionPolicy(StateDoActionPolicy.TIMEOUT_CANCEL)
            .stateDoActionPolicyTimeout(10, TimeUnit.SECONDS);
}
```

Per-event timeout override:

```java
stateMachine.sendEvent(Mono.just(MessageBuilder
    .withPayload("E1")
    .setHeader(StateMachineMessageHeaders.HEADER_DO_ACTION_TIMEOUT, 5000)
    .build()))
    .subscribe();
```

### Transition Action Error Handling

```java
transitions
    .withExternal()
        .source(States.S1)
        .target(States.S2)
        .event(Events.E1)
        .action(action(), errorAction());

@Bean
public Action<States, Events> action() {
    return context -> {
        throw new RuntimeException("MyError");
    };
}

@Bean
public Action<States, Events> errorAction() {
    return context -> {
        Exception exception = context.getException();
        // handle exception
        String message = exception.getMessage(); // "MyError"
    };
}
```

### Programmatic Error Action Wrapping

```java
transitions
    .withExternal()
        .source(States.S1)
        .target(States.S2)
        .event(Events.E1)
        .action(Actions.errorCallingAction(action(), errorAction()));
```

### State Action Error Handling

```java
@Override
public void configure(StateMachineStateConfigurer<States, Events> states)
        throws Exception {
    states
        .withStates()
            .initial(States.S1)
            .stateEntry(States.S2, action(), errorAction())
            .stateDo(States.S2, action(), errorAction())
            .stateExit(States.S2, action(), errorAction())
            .state(States.S3);
}
```

### Reactive Actions

```java
@Bean
public ReactiveAction<States, Events> reactiveAction() {
    return context -> {
        return Mono.fromRunnable(() -> {
            // reactive action logic
        });
    };
}

// Reactive transition action
transitions
    .withExternal()
        .source(States.S1).target(States.S2)
        .event(Events.E1)
        .action(reactiveAction());
```

### SpEL Expressions with Actions

```java
// In configuration using expression actions
transitions
    .withExternal()
        .source(States.S1).target(States.S2)
        .event(Events.E1)
        .actionExpression("@myService.performAction()");
```

## Guards

### Guard Interface

```java
public interface Guard<S, E> {
    boolean evaluate(StateContext<S, E> context);
}
```

### Guard Examples

```java
// Bean-based guard
@Bean
public Guard<States, Events> stockAvailableGuard() {
    return context -> {
        Integer quantity = context.getExtendedState()
            .get("quantity", Integer.class);
        return quantity != null && quantity > 0;
    };
}

// Multiple guards on a single transition
transitions
    .withExternal()
        .source(States.S1).target(States.S2)
        .event(Events.E1)
        .guard(guard1())
        .guard(guard2()); // both must pass (AND logic)
```

### SpEL Expression Guards

```java
transitions
    .withExternal()
        .source(States.S2).target(States.S3)
        .event(Events.E2)
        .guardExpression("true"); // must return boolean

// Accessing beans in SpEL
transitions
    .withExternal()
        .source(States.S1).target(States.S2)
        .event(Events.E1)
        .guardExpression("@myGuardService.isAllowed()");
```

### Reactive Guards

```java
@Bean
public ReactiveGuard<States, Events> reactiveGuard() {
    return context -> Mono.fromCallable(() -> {
        // asynchronous guard evaluation
        return true;
    });
}

// Usage:
.guard(reactiveGuard())
```

## Triggers

### EventTrigger (Event-Driven)

Events are sent to the state machine via `sendEvent()`.

```java
stateMachine.sendEvent(Events.E1);
stateMachine.sendEvent(MessageBuilder.withPayload(Events.E1)
    .setHeader("correlationId", "123")
    .build());
```

### TimerTrigger (Time-Based)

```java
transitions
    .withExternal()
        .source(States.S1).target(States.S2)
        .timer(5000) // 5 seconds
        .and()
    .withExternal()
        .source(States.S2).target(States.S3)
        .timerOnce(10000); // fires once after 10 seconds
```

## StateContext

### Context Stages

`StateContext` provides access to the stage of the state machine lifecycle:

```java
public enum Stage {
    EVENT_NOT_ACCEPTED,
    EXTENDED_STATE_CHANGED,
    STATEMACHINE_ERROR,
    STATEMACHINE_EXECUTION_ERROR,
    STATEMACHINE_RESET,
    STATEMACHINE_START,
    STATEMACHINE_STOP,
    STATE_CHANGED,
    STATE_CONTEXT,
    STATE_ENTRY,
    STATE_EXIT,
    TRANSITION,
    TRANSITION_START,
    TRANSITION_END,
    BEFORE_TRANSITION,
    AFTER_TRANSITION
}
```

### Using StateContext in Actions

```java
@Bean
public Action<States, Events> loggingAction() {
    return context -> {
        Stage stage = context.getStage();
        States source = context.getSource().getId();
        States target = context.getTarget().getId();
        Events event = context.getEvent();
        Exception exception = context.getException();
        ExtendedState extendedState = context.getExtendedState();
        Message<Events> message = context.getMessage();
        StateMachine<States, Events> stateMachine = context.getStateMachine();

        System.out.printf("Stage: %s, From: %s, To: %s, Event: %s%n",
            stage, source, target, event);
    };
}
```

## StateMachineListener

### Listener Interface

```java
@Bean
public StateMachineListener<States, Events> listener() {
    return new StateMachineListenerAdapter<States, Events>() {
        @Override
        public void stateChanged(State<States, Events> from, State<States, Events> to) {
            System.out.println("Transition from " + from.getId() + " to " + to.getId());
        }

        @Override
        public void stateEntered(State<States, Events> state) {
            System.out.println("Entered state " + state.getId());
        }

        @Override
        public void stateExited(State<States, Events> state) {
            System.out.println("Exited state " + state.getId());
        }

        @Override
        public void eventNotAccepted(Message<Events> event) {
            System.out.println("Event not accepted: " + event.getPayload());
        }

        @Override
        public void transitionStarted(Transition<States, Events> transition) {
            System.out.println("Transition started");
        }

        @Override
        public void transitionEnded(Transition<States, Events> transition) {
            System.out.println("Transition ended");
        }

        @Override
        public void stateMachineError(StateMachine<States, Events> stateMachine,
                Exception exception) {
            System.out.println("Error: " + exception.getMessage());
        }
    };
}
```

## Application Context Events

```java
@Component
public class StateMachineEventListener {

    @EventListener
    public void handleStateChanged(OnStateChangedEvent<States, Events> event) {
        StateMachine<States, Events> machine = event.getStateMachine();
        System.out.println("State changed to: " + machine.getState().getId());
    }

    @EventListener
    public void handleTransition(OnTransitionEvent<States, Events> event) {
        System.out.println("Transition: " + event.getSource() + " -> " +
            event.getTarget());
    }

    @EventListener
    public void handleEventNotAccepted(OnEventNotAcceptedEvent<States, Events> event) {
        System.out.println("Event not accepted: " + event.getEvent());
    }

    @EventListener
    public void handleStateMachineError(OnStateMachineError<States, Events> event) {
        System.out.println("Error: " + event.getException().getMessage());
    }
}
```
