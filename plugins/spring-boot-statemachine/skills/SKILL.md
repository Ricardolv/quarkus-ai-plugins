---
name: spring-boot-statemachine
description: Expert guidance for building state machine applications with Spring Boot and Spring Statemachine. Use when modeling workflows, order processing, payment flows, or any finite state machine logic with @EnableStateMachine/@EnableStateMachineFactory; defining states, events, transitions, guards and actions; configuring hierarchical states and regions; persisting state machine context; monitoring with Spring Boot Actuator; or integrating state machines into web applications. Follows Spring Statemachine conventions.
---

# Spring Boot Statemachine

## Overview

Expert guidance for building state machine applications with **Spring Boot 4** and **Spring Statemachine 4.0.x**. Spring Statemachine provides a robust framework for implementing finite state machine concepts in Spring applications, supporting flat, hierarchical, and orthogonal (region-based) state models.

**Project status:** Spring Statemachine is in maintenance mode (4.0.x patch releases only). It is no longer actively developed but remains stable for production use.

**Key Capabilities:**
- Flat, hierarchical, and orthogonal (region-based) state machines
- `@EnableStateMachine` and `@EnableStateMachineFactory` annotations
- States, events, transitions (external, internal, local)
- Guards (`Guard` interface, SpEL expressions)
- Actions (`Action` interface, entry/exit/do actions)
- Triggers (`EventTrigger`, `TimerTrigger`)
- Pseudo states (initial, end, choice, junction, fork/join, entry/exit points, history)
- Extended state variables
- State machine event listeners
- Context integration with `@WithStateMachine`
- State machine interceptors
- Persistence (JPA, Redis, MongoDB, Kryo)
- Distributed state machines (Zookeeper)
- Spring Boot auto-configuration and Actuator monitoring
- Security integration
- UML modeling with Eclipse Papyrus
- Testing support
- Reactive support (Project Reactor)

## When to Use

**Setup & Configuration:**
- "Create a new state machine with Spring Boot 4"
- "Configure states, events, and transitions"
- "Set up a hierarchical state machine with sub-states"
- "Configure a state machine factory instead of a singleton"

**States & Regions:**
- "Define initial, end, choice, junction, fork, join, or history states"
- "Create orthogonal regions for concurrent state processing"
- "Use entry and exit points for submachine integration"

**Transitions & Guards:**
- "Define external, internal, or local transitions"
- "Protect transitions with guards"
- "Use SpEL expressions as guards"

**Actions:**
- "Run actions on entry, exit, or during a state"
- "Handle errors in transition actions"
- "Use reactive actions with Project Reactor"

**Events & Triggers:**
- "Send events to trigger transitions"
- "Use timer-based triggers for scheduled transitions"
- "Defer events for later processing"

**Persistence:**
- "Persist state machine context to a database"
- "Use StateMachinePersister for JPA, Redis, or MongoDB"
- "Restore state machine state across application restarts"

**Spring Boot:**
- "Monitor state machines with Actuator"
- "Auto-configure state machines with Spring Boot"
- "Integrate state machines into web controllers"

**Advanced:**
- "Set up distributed state machines with Zookeeper"
- "Secure state machines with Spring Security"
- "Use interceptors to intercept transitions"
- "Model state machines with Eclipse Papyrus UML"

## Instructions

### 1. Analyze the Request

Identify the task type: state machine setup, state/transition configuration, action/guard implementation, persistence, monitoring, testing, or advanced features.

### 2. Load Relevant Reference Documentation

- **Setup, first application, enums, dependencies** -> `references/getting-started.md`
- **State configuration, hierarchy, regions, pseudo states, transitions, guards, extended state, deferred events** -> `references/configuration.md`
- **Actions, guards, triggers, error handling, SpEL, reactive** -> `references/actions-guards-transitions.md`
- **Persistence, Spring Boot support, distributed states, security, interceptors, recipes** -> `references/persistence-advanced.md`
- **Testing, monitoring, Actuator endpoints** -> `references/testing-monitoring.md`

### 3. Implement Following Best Practices

- Use enums for type-safe states and events when possible
- Prefer `@EnableStateMachineFactory` over `@EnableStateMachine` for multi-instance scenarios
- Keep actions focused; delegate business logic to services
- Use guards to protect transitions instead of checking conditions inside actions
- Use extended state for runtime data that doesn't belong to the state machine's finite state set
- Defer events that cannot be handled in the current state
- Use `StateMachinePersister` for persistence; restore context before sending events
- Use interceptors for cross-cutting concerns (logging, auditing)
- Configure `autoStartup(true)` only for machines that should start immediately
- Use hierarchical states to reduce transition complexity
- Use regions for truly concurrent/orthogonal states
- Use `StateDoActionPolicy.TIMEOUT_CANCEL` with appropriate timeout for long-running state actions
- For web applications, use `StateMachineService` to create per-request machine instances

### 4. Validate

- Verify state machine configuration compiles and starts without errors
- Check that all states referenced in transitions are defined
- Verify initial and end states are properly configured
- Ensure actions and guards are properly registered as beans
- Check extended state variable access patterns
- Test all transition paths including error transitions
- Verify persistence round-trips correctly (persist -> restore)
- Confirm Actuator endpoints are accessible when monitoring is enabled

## Bundled Resources

**`references/getting-started.md`** - Project setup with Spring Statemachine BOM and starter, defining state/event enums, @EnableStateMachine/@EnableStateMachineFactory, EnumStateMachineConfigurerAdapter, simple state machine with initial/end states and transitions, CommandLineRunner integration, and Gradle/Maven configuration.

**`references/configuration.md`** - State configuration (flat, hierarchical, regions), pseudo states (initial, end, choice, junction, fork/join, entry/exit, history), transition types (external, internal, local), guards (Guard interface, SpEL), extended state variables, deferred events, scopes, and StateMachineAccessor.

**`references/actions-guards-transitions.md`** - Actions (Action interface, entry/exit/do actions, reactive actions), guards (Guard interface, SpEL expressions, reactive guards), triggers (EventTrigger, TimerTrigger), transition action error handling, state action error handling, and StateContext stage lifecycle.

**`references/persistence-advanced.md`** - StateMachineContext persistence, StateMachinePersister, JPA/Redis/MongoDB repository support, StateMachineRuntimePersister, distributed state machines with Zookeeper, security (securing events/transitions/actions), interceptors, context integration with @WithStateMachine, recipes (persist, tasks), and StateMachineService.

**`references/testing-monitoring.md`** - Testing support (StateMachineTestPlan, test actions/guards/transitions), monitoring with Actuator endpoints, Micrometer metrics, tracing with Spring Cloud Sleuth, and Spring Boot auto-configuration properties.
