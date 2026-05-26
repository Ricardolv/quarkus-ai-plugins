# State Machine Configuration

## Overview

This reference covers state configuration including flat states, hierarchical states, regions, pseudo states, transition types, guards, extended state, deferred events, and scopes.

## State Configuration

### Flat States

```java
@Configuration
@EnableStateMachine
public class FlatConfig extends EnumStateMachineConfigurerAdapter<States, Events> {

    @Override
    public void configure(StateMachineStateConfigurer<States, Events> states)
            throws Exception {
        states
            .withStates()
                .initial(States.SI)
                .end(States.SF)
                .states(EnumSet.allOf(States.class));
    }
}
```

### Using Strings Instead of Enums

```java
@Configuration
@EnableStateMachine
public class StringConfig extends StateMachineConfigurerAdapter<String, String> {

    @Override
    public void configure(StateMachineStateConfigurer<String, String> states)
            throws Exception {
        states
            .withStates()
                .initial("S1")
                .end("SF")
                .states(new HashSet<>(Arrays.asList("S1", "S2", "S3", "S4")));
    }
}
```

## Hierarchical States

Use multiple `withStates()` calls with `parent()` to define sub-states.

```java
@Configuration
@EnableStateMachine
public class HierarchicalConfig extends EnumStateMachineConfigurerAdapter<States, Events> {

    @Override
    public void configure(StateMachineStateConfigurer<States, Events> states)
            throws Exception {
        states
            .withStates()
                .initial(States.S1)
                .state(States.S1)
                .and()
                .withStates()
                    .parent(States.S1)
                    .initial(States.S2)
                    .state(States.S2)
                    .state(States.S3)
                    .end(States.S4);
    }
}
```

## Regions (Orthogonal States)

Define multiple initial states within the same parent to create concurrent regions.

```java
@Configuration
@EnableStateMachine
public class RegionsConfig extends EnumStateMachineConfigurerAdapter<States2, Events> {

    @Override
    public void configure(StateMachineStateConfigurer<States2, Events> states)
            throws Exception {
        states
            .withStates()
                .initial(States2.S1)
                .state(States2.S2)
                .and()
                .withStates()
                    .parent(States2.S2)
                    .region("R1")
                    .initial(States2.S2I)
                    .state(States2.S21)
                    .end(States2.S2F)
                    .and()
                .withStates()
                    .parent(States2.S2)
                    .region("R2")
                    .initial(States2.S3I)
                    .state(States2.S31)
                    .end(States2.S3F);
    }
}
```

## Pseudo States

### Initial State

```java
states
    .withStates()
        .initial(States.SI, initialAction()) // optional initial action
        .states(EnumSet.allOf(States.class));

@Bean
public Action<States, Events> initialAction() {
    return context -> {
        // initialize extended state variables
        context.getExtendedState().getVariables().put("key", "value");
    };
}
```

### End (Terminate) State

```java
states
    .withStates()
        .initial(States.SI)
        .end(States.SF) // at most one per sub-machine or region
        .states(EnumSet.allOf(States.class));
```

### Choice State

Choice evaluates guards to decide which transition path to take (if/elseif/else).

```java
@Override
public void configure(StateMachineStateConfigurer<States, Events> states)
        throws Exception {
    states
        .withStates()
            .initial(States.SI)
            .state(States.S1)
            .choice(States.SCH);
}

@Override
public void configure(StateMachineTransitionConfigurer<States, Events> transitions)
        throws Exception {
    transitions
        .withExternal()
            .source(States.SI).target(States.SCH).event(Events.E1)
            .and()
        .withChoice()
            .source(States.SCH)
            .first(States.S1, guard1())
            .then(States.S2, guard2())
            .last(States.S3);
}
```

### Junction State

Similar to choice but all guards are evaluated when the junction is entered, without predefined ordering.

```java
states
    .withStates()
        .initial(States.SI)
        .junction(States.SJ)
        .state(States.S1);

transitions
    .withExternal()
        .source(States.SI).target(States.SJ).event(Events.E1)
        .and()
    .withJunction()
        .source(States.SJ)
        .first(States.S1, guard1())
        .then(States.S2, guard2())
        .last(States.S3);
```

### Fork State

Splits a single transition into multiple concurrent regions.

```java
states
    .withStates()
        .initial(States.SI)
        .state(States.S2)
        .fork(States.SFORK)
        .and()
    .withStates()
        .parent(States.S2)
        .initial(States.S2I)
        .state(States.S21)
        .end(States.S2F)
        .and()
    .withStates()
        .parent(States.S2)
        .initial(States.S3I)
        .state(States.S31)
        .end(States.S3F);

transitions
    .withExternal()
        .source(States.SI).target(States.SFORK).event(Events.E1)
        .and()
    .withFork()
        .source(States.SFORK)
        .target(States.S2)
        .target(States.S3);
```

### Join State

Synchronizes multiple concurrent regions into a single transition.

```java
states
    .withStates()
        .state(States.S2)
        .join(States.SJOIN)
        .state(States.S3)
        .and()
    .withStates()
        .parent(States.S2)
        .initial(States.S2I)
        .state(States.S21)
        .end(States.S2F)
        .and()
    .withStates()
        .parent(States.S2)
        .initial(States.S3I)
        .state(States.S31)
        .end(States.S3F);

transitions
    .withJoin()
        .source(States.S2)
        .target(States.SJOIN)
        .and()
    .withExternal()
        .source(States.SJOIN).target(States.S3).event(Events.E1);
```

### History State

Remembers the most recent active sub-state. SHALLOW remembers only the direct child; DEEP remembers nested sub-states.

```java
states
    .withStates()
        .initial(States.S1)
        .state(States.S2)
        .and()
        .withStates()
            .parent(States.S2)
            .initial(States.S2I)
            .state(States.S21)
            .state(States.S22)
            .history(States.SH, History.SHALLOW); // or History.DEEP

transitions
    .withHistory()
        .source(States.SH)
        .target(States.S22); // default if no history exists
```

### Entry and Exit Points

Used for submachine integration to define specific entry/exit states.

```java
states
    .withStates()
        .initial(States.SI)
        .entry(States.SENTRY)
        .exit(States.SEXIT)
        .state(States.S1);

transitions
    .withExternal()
        .source(States.SENTRY).target(States.S1).event(Events.E1)
        .and()
    .withExternal()
        .source(States.S1).target(States.SEXIT).event(Events.E2);
```

## Transition Types

### External Transition

Exits the source state and enters the target state. Both entry and exit actions are executed.

```java
transitions
    .withExternal()
        .source(States.S1).target(States.S2).event(Events.E1);
```

### Internal Transition

Stays within the same state; no exit or entry actions are executed.

```java
transitions
    .withInternal()
        .source(States.S1)
        .event(Events.E1)
        .action(action()); // action runs without re-entering state
```

### Local Transition

Similar to external but does not exit the encompassing parent state if source and target are within the same parent.

```java
transitions
    .withLocal()
        .source(States.S1).target(States.S2)
        .event(Events.E3);
```

## Guards

### Guard Interface

```java
transitions
    .withExternal()
        .source(States.S1).target(States.S2)
        .event(Events.E1)
        .guard(guard());

@Bean
public Guard<States, Events> guard() {
    return context -> {
        String key = context.getExtendedState().get("key", String.class);
        return "expected".equals(key);
    };
}
```

### SpEL Expression Guard

```java
transitions
    .withExternal()
        .source(States.S2).target(States.S3)
        .event(Events.E2)
        .guardExpression("true"); // SpEL expression must return boolean
```

### Reactive Guards

```java
@Bean
public ReactiveGuard<States, Events> reactiveGuard() {
    return context -> Mono.just(true);
}

// In configuration:
.guard(reactiveGuard())
```

## Extended State

Extended state holds runtime data that is not part of the finite state set.

```java
// Setting variables
stateMachine.getExtendedState().getVariables().put("count", 0);

// Getting variables
Integer count = stateMachine.getExtendedState().get("count", Integer.class);

// In actions
@Bean
public Action<States, Events> incrementAction() {
    return context -> {
        ExtendedState extendedState = context.getExtendedState();
        Integer count = extendedState.get("count", Integer.class);
        extendedState.getVariables().put("count", count + 1);
    };
}
```

## Deferred Events

Events that cannot be processed in the current state are deferred and stored. They are processed when a state that can handle them is entered.

```java
@Override
public void configure(StateMachineStateConfigurer<States, Events> states)
        throws Exception {
    states
        .withStates()
            .initial(States.SI)
            .state(States.S1)
            .state(States.S2)
            .and()
            .withStates()
                .parent(States.S2)
                .initial(States.S2I)
                .state(States.S21, Events.E2); // defers E2 in this state
}
```

## Scopes

Scopes provide a way to associate state machine instances with a scope (e.g., HTTP session).

```java
@Configuration
@EnableStateMachine
@WithStateMachine
public class ScopedConfig {
    // State machine is scoped to the current HTTP session
}
```

## StateMachineAccessor

Provides low-level access to modify state machine configuration at runtime.

```java
stateMachine.getStateMachineAccessor()
    .doWithAllRegions(access -> {
        access.addStateMachineInterceptor(new LoggingInterceptor());
        access.resetStateMachine(new DefaultStateMachineContext<>(
            States.S2, null, null, null));
    });
```

## Common Configuration Settings

```java
@Override
public void configure(StateMachineConfigurationConfigurer<States, Events> config)
        throws Exception {
    config
        .withConfiguration()
            .autoStartup(true)           // start machine when context refreshes
            .listener(listener())        // attach state machine listener
            .stateDoActionPolicy(StateDoActionPolicy.TIMEOUT_CANCEL)
            .stateDoActionPolicyTimeout(10, TimeUnit.SECONDS)
            .machineId("myMachine");     // unique machine identifier
}
```
