# Persistence and Advanced Features

## Overview

This reference covers state machine persistence (JPA, Redis, MongoDB), distributed state machines with Zookeeper, security, interceptors, context integration, recipes, and StateMachineService.

## Persisting State Machine Context

### StateMachineContext

`StateMachineContext` represents the serializable state of a state machine, including current states, extended state variables, and child regions.

### StateMachinePersister

```java
public interface StateMachinePersister<S, E, T> {
    void persist(StateMachine<S, E> stateMachine, T contextObj) throws Exception;
    StateMachine<S, E> restore(StateMachine<S, E> stateMachine, T contextObj) throws Exception;
    void persist(StateMachine<S, E> stateMachine, T contextObj, StateMachineObjectMapper<S, E> mapper) throws Exception;
    StateMachine<S, E> restore(StateMachine<S, E> stateMachine, T contextObj, StateMachineObjectMapper<S, E> mapper) throws Exception;
}
```

### Persister Example

```java
@Service
public class OrderStateMachineService {

    @Autowired
    private StateMachineFactory<States, Events> factory;

    @Autowired
    private StateMachinePersister<States, Events, Order> persister;

    public StateMachine<States, Events> start(Order order) throws Exception {
        StateMachine<States, Events> machine = factory.getStateMachine();
        machine.start();
        return persister.persist(machine, order); // saves context to order
    }

    public StateMachine<States, Events> restore(Order order) throws Exception {
        StateMachine<States, Events> machine = factory.getStateMachine();
        return persister.restore(machine, order);
    }

    public void sendEvent(Order order, Events event) throws Exception {
        StateMachine<States, Events> machine = restore(order);
        machine.sendEvent(event);
        persister.persist(machine, order);
    }
}
```

### In-Memory Persister

```java
@Bean
public StateMachinePersister<States, Events, String> inMemoryPersister() {
    return new DefaultStateMachinePersister<>(new DefaultStateMachinePersist<>());
}
```

## JPA Persistence

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.statemachine</groupId>
  <artifactId>spring-statemachine-data-jpa</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

### Repository Configuration

```java
@Configuration
@EnableStateMachineRepositories(basePackages = "com.example.statemachine")
public class JpaStateMachineConfig {
    // JPA repositories are auto-configured
}
```

### JPA Persister

```java
@Autowired
private StateMachineRuntimePersister<States, Events, String> jpaPersister;

@Bean
public StateMachinePersister<States, Events, String> persister() {
    return new JpaStateMachinePersister<>(jpaPersister);
}
```

## Redis Persistence

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.statemachine</groupId>
  <artifactId>spring-statemachine-data-redis</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

### Redis Persister

```java
@Autowired
private RedisConnectionFactory redisConnectionFactory;

@Bean
public StateMachinePersister<States, Events, String> redisPersister() {
    RedisStateMachinePersister<States, Events> persister =
        new RedisStateMachinePersister<>(
            new RedisStateMachinePersist<>(redisConnectionFactory));
    return persister;
}
```

## MongoDB Persistence

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.statemachine</groupId>
  <artifactId>spring-statemachine-data-mongodb</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

## Distributed State Machine (Zookeeper)

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.statemachine</groupId>
  <artifactId>spring-statemachine-zookeeper</artifactId>
</dependency>
```

### Zookeeper Ensemble

```java
@Bean
public ZookeeperStateMachineEnsemble<States, Events> ensemble() throws Exception {
    return new ZookeeperStateMachineEnsemble<>(
        ensembleMachine,
        "localhost:2181",
        new UriUtils.ZookeeperUriBuilder(null)
            .forEnsemble("localhost:2181")
            .build());
}

@Bean
public StateMachine<States, Events> distributedMachine(
        ZookeeperStateMachineEnsemble<States, Events> ensemble) throws Exception {
    return StateMachineBuilder.<States, Events>builder()
        .configureConfiguration()
            .withConfiguration()
                .machineId("distributedMachine")
                .and()
        .configureStates()
            .withStates()
                .initial(States.SI)
                .states(EnumSet.allOf(States.class))
                .and()
        .configureTransitions()
            .withExternal()
                .source(States.SI).target(States.S1).event(Events.E1)
                .and()
        .configureDistributed()
            .withDistributed()
                .ensemble(ensemble)
                .and()
        .build();
}
```

## Security

### Dependencies

```xml
<dependency>
  <groupId>org.springframework.statemachine</groupId>
  <artifactId>spring-statemachine-security</artifactId>
</dependency>
```

### Configuring Security

```java
@Configuration
@EnableStateMachine
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class SecurityConfig extends EnumStateMachineConfigurerAdapter<States, Events> {

    @Override
    public void configure(StateMachineConfigurationConfigurer<States, Events> config)
            throws Exception {
        config
            .withSecurity()
                .enabled(true)
                .transitionAccessDecisionManager(accessDecisionManager());
    }

    @Override
    public void configure(StateMachineTransitionConfigurer<States, Events> transitions)
            throws Exception {
        transitions
            .withExternal()
                .source(States.S1).target(States.S2)
                .event(Events.E1)
                .secured("ROLE_ADMIN", "hasRole('ROLE_USER')");
    }

    @Bean
    public AccessDecisionManager accessDecisionManager() {
        List<AccessDecisionVoter<?>> voters = Arrays.asList(
            new RoleVoter(),
            new AuthenticatedVoter());
        return new UnanimousBased(voters);
    }
}
```

### Securing Events

```java
stateMachine.sendEvent(
    MessageBuilder.withPayload(Events.E1)
        .setHeader("secure", "ROLE_ADMIN")
        .build());
```

### Securing Transitions

```java
transitions
    .withExternal()
        .source(States.S1).target(States.S2)
        .event(Events.E1)
        .secured("hasRole('ROLE_ADMIN')");
```

### Securing Actions

```java
@Bean
@Secured("ROLE_ADMIN")
public Action<States, Events> adminAction() {
    return context -> {
        // admin-only logic
    };
}
```

## StateMachineInterceptor

Interceptors provide a way to hook into the transition lifecycle.

```java
public class LoggingInterceptor extends StateMachineInterceptorAdapter<States, Events> {

    @Override
    public Message<Events> preEvent(Message<Events> message,
            StateMachine<States, Events> stateMachine) {
        System.out.println("Pre event: " + message.getPayload());
        return message; // return null to veto
    }

    @Override
    public StateContext<States, Events> preTransition(
            StateContext<States, Events> stateContext) {
        System.out.println("Pre transition: " + stateContext.getStage());
        return stateContext;
    }

    @Override
    public StateContext<States, Events> postTransition(
            StateContext<States, Events> stateContext) {
        System.out.println("Post transition: " + stateContext.getTarget().getId());
        return stateContext;
    }

    @Override
    public Exception stateMachineError(StateMachine<States, Events> stateMachine,
            Exception exception) {
        System.out.println("Error: " + exception.getMessage());
        return exception;
    }
}

// Registration
stateMachine.getStateMachineAccessor()
    .doWithAllRegions(access -> access.addStateMachineInterceptor(new LoggingInterceptor()));
```

## Context Integration (@WithStateMachine)

### Method Parameters

```java
@WithStateMachine
public class StateMachineBean {

    @OnTransition(target = "S1")
    public void onTransitionToS1() {
        // called when transitioning to S1
    }

    @OnTransition(source = "S1", target = "S2")
    public void onS1toS2(@EventHeaders Map<String, Object> headers,
                         @EventHeader("key") String key,
                         @ExtendedStateVariable("count") Integer count) {
        // method parameters from context
    }

    @OnStateChanged
    public void onStateChanged() {
        // called on any state change
    }

    @OnStateEntry(States.S1)
    public void onEntryS1() {
        // called when entering S1
    }

    @OnStateExit(States.S1)
    public void onExitS1() {
        // called when exiting S1
    }

    @OnEventNotAccepted
    public void onEventNotAccepted(Events event) {
        // called when an event is not accepted
    }

    @OnStateMachineError
    public void onError(Exception e) {
        // called on state machine error
    }

    @OnExtendedStateChanged
    public void onExtendedStateChanged(String key, Object value) {
        // called when extended state variable changes
    }
}
```

## StateMachineService

`StateMachineService` provides lifecycle management for state machine instances, particularly useful in web applications.

```java
@Service
public class OrderService {

    @Autowired
    private StateMachineService<States, Events> service;

    public StateMachine<States, Events> createNewOrder() {
        StateMachine<States, Events> machine = service.acquireStateMachine("order-" + UUID.randomUUID());
        machine.start();
        return machine;
    }

    public void releaseMachine(StateMachine<States, Events> machine) {
        service.releaseStateMachine(machine.getId());
    }
}
```

## Recipes

### Persist Recipe

```java
@Configuration
public class PersistRecipeConfig {

    @Bean
    public StateMachinePersist<States, Events, String> persist() {
        return new DefaultStateMachinePersist<>();
    }

    @Bean
    public StateMachinePersister<States, Events, String> persister(
            StateMachinePersist<States, Events, String> persist) {
        return new DefaultStateMachinePersister<>(persist);
    }
}
```

### Tasks Recipe

```java
// See spring-statemachine-recipes-common for task-based state machines
// that support sequential task execution with state machine semantics
```
