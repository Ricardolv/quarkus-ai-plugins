# Getting Started with Spring Statemachine

## Overview

Spring Statemachine 4.0.1 provides a framework for building state machine applications with Spring. This reference covers project setup, basic configuration, and your first state machine.

## Dependency Setup

### Spring Statemachine BOM (Bill of Materials)

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.statemachine</groupId>
      <artifactId>spring-statemachine-bom</artifactId>
      <version>4.0.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

### Spring Boot Starter

```xml
<dependency>
  <groupId>org.springframework.statemachine</groupId>
  <artifactId>spring-statemachine-starter</artifactId>
</dependency>
```

### Gradle Setup

```groovy
ext {
  springStatemachineVersion = '4.0.1'
}

dependencies {
  implementation 'org.springframework.statemachine:spring-statemachine-starter'
  testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

dependencyManagement {
  imports {
    mavenBom "org.springframework.statemachine:spring-statemachine-bom:${springStatemachineVersion}"
  }
}
```

### Available Modules

| Module | Description |
|--------|-------------|
| `spring-statemachine-core` | Core state machine framework |
| `spring-statemachine-starter` | Spring Boot starter (includes autoconfigure) |
| `spring-statemachine-autoconfigure` | Spring Boot auto-configuration |
| `spring-statemachine-test` | Testing support |
| `spring-statemachine-data-jpa` | JPA persistence support |
| `spring-statemachine-data-redis` | Redis persistence support |
| `spring-statemachine-data-mongodb` | MongoDB persistence support |
| `spring-statemachine-kryo` | Kryo serialization support |
| `spring-statemachine-zookeeper` | Zookeeper distributed state machine |
| `spring-statemachine-recipes-common` | Common recipes |
| `spring-statemachine-uml` | Eclipse Papyrus UML modeling |
| `spring-statemachine-security` | Spring Security integration |

## Defining States and Events

### Using Enums (Type-Safe)

```java
public enum States {
    SI, S1, S2, SF
}

public enum Events {
    E1, E2
}
```

### Using Strings (Dynamic)

```java
// States and events as strings for dynamic configuration
// Use StateMachineConfigurerAdapter<String, String> instead
```

## First State Machine Application

### Spring Boot Application

```java
@SpringBootApplication
public class Application implements CommandLineRunner {

    @Autowired
    private StateMachine<States, Events> stateMachine;

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @Override
    public void run(String... args) throws Exception {
        stateMachine.sendEvent(Events.E1);
        stateMachine.sendEvent(Events.E2);
    }
}
```

### State Machine Configuration

```java
@Configuration
@EnableStateMachine
public class StateMachineConfig
        extends EnumStateMachineConfigurerAdapter<States, Events> {

    @Override
    public void configure(StateMachineConfigurationConfigurer<States, Events> config)
            throws Exception {
        config
            .withConfiguration()
                .autoStartup(true)
                .listener(listener());
    }

    @Override
    public void configure(StateMachineStateConfigurer<States, Events> states)
            throws Exception {
        states
            .withStates()
                .initial(States.SI)
                .end(States.SF)
                .states(EnumSet.allOf(States.class));
    }

    @Override
    public void configure(StateMachineTransitionConfigurer<States, Events> transitions)
            throws Exception {
        transitions
            .withExternal()
                .source(States.SI).target(States.S1).event(Events.E1)
                .and()
            .withExternal()
                .source(States.S1).target(States.S2).event(Events.E2);
    }

    @Bean
    public StateMachineListener<States, Events> listener() {
        return new StateMachineListenerAdapter<States, Events>() {
            @Override
            public void stateChanged(State<States, Events> from, State<States, Events> to) {
                System.out.println("State change to " + to.getId());
            }
        };
    }
}
```

## @EnableStateMachine vs @EnableStateMachineFactory

### @EnableStateMachine

Creates a single `StateMachine` singleton bean. Use for simple cases where only one machine instance is needed.

```java
@Configuration
@EnableStateMachine
public class Config extends EnumStateMachineConfigurerAdapter<States, Events> {
    // ...
}
```

### @EnableStateMachineFactory

Creates a `StateMachineFactory` bean for creating multiple machine instances. Use for per-request or per-entity state machines.

```java
@Configuration
@EnableStateMachineFactory
public class ConfigFactory extends EnumStateMachineConfigurerAdapter<States, Events> {
    // ...
}

// Usage:
@Autowired
private StateMachineFactory<States, Events> factory;

StateMachine<States, Events> machine = factory.getStateMachine();
machine.sendEvent(Events.E1);
```

## StateMachine Configuration via Builder (Non-Spring)

```java
StateMachine<States, Events> machine = StateMachineBuilder.<States, Events>builder()
    .configureConfiguration()
        .withConfiguration()
            .autoStartup(true)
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
        .withExternal()
            .source(States.S1).target(States.S2).event(Events.E2)
            .and()
    .build();
```

## Configuration Properties

```properties
# Spring Boot auto-configuration
spring.statemachine.enabled=true

# State machine ID (used with @EnableStateMachine)
spring.statemachine.name=myStateMachine
```

## Sending Events

```java
// Synchronous
boolean accepted = stateMachine.sendEvent(Events.E1);

// With Message headers
stateMachine.sendEvent(MessageBuilder
    .withPayload(Events.E1)
    .setHeader("key", "value")
    .build());

// Reactive
stateMachine.sendEvent(Mono.just(Events.E1)).subscribe();
```

## Getting Current State

```java
State<States, Events> currentState = stateMachine.getState();
States currentId = currentState.getId();
```
