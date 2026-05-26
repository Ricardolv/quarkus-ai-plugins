# Getting Started with Spring for GraphQL

Reference: Spring Boot 4 — Spring for GraphQL 2.0.3
Source: https://docs.spring.io/spring-graphql/reference/boot-starter.html

## Overview

Spring for GraphQL provides GraphQL support for Spring Boot applications built on GraphQL Java. It's the successor of GraphQL Java Spring and is the foundation for all Spring GraphQL applications.

## Starter Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-graphql</artifactId>
</dependency>
```

This brings in `spring-graphql`, GraphQL Java, and supports both Spring MVC and WebFlux transports.

## Schema Files

Place schema files with `.graphqls` or `.gqls` extension under `src/main/resources/graphql/**`. Spring Boot auto-detects them:

```graphql
# src/main/resources/graphql/schema.graphqls
type Query {
    hello: String
}

type Mutation {
    greet(name: String!): String
}
```

## Minimal Application

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class GraphQlApplication {
    public static void main(String[] args) {
        SpringApplication.run(GraphQlApplication.class, args);
    }
}
```

## Annotated Controller

```java
import org.springframework.graphql.data.method.annotation.Argument;
import org.springframework.graphql.data.method.annotation.QueryMapping;
import org.springframework.graphql.data.method.annotation.MutationMapping;
import org.springframework.stereotype.Controller;

@Controller
public class GreetingController {

    @QueryMapping
    public String hello() {
        return "Hello, world!";
    }

    @MutationMapping
    public String greet(@Argument String name) {
        return "Hello, " + name + "!";
    }
}
```

## GraphiQL IDE

Enable GraphiQL in development:

```yaml
spring:
  graphql:
    graphiql:
      enabled: true
```

Access at `http://localhost:8080/graphiql`.

## Configuration Properties

```yaml
spring:
  graphql:
    schema:
      locations: classpath:graphql/**
      file-extensions: .graphqls,.gqls
      printer:
        enabled: true       # enable schema print endpoint
    graphiql:
      enabled: true         # enable GraphiQL IDE
    websocket:
      path: /graphql        # WebSocket endpoint path
    rsocket:
      mapping: graphql      # RSocket route mapping
    cors:
      allowed-origins: "*"
      allowed-methods: GET, POST
    schema-mapping-inspection:
      enabled: true         # validate schema mappings on startup
```

## Key Auto-Configuration

Spring Boot auto-configures:
- `AnnotatedControllerConfigurer` — detects `@Controller` beans for `DataFetcher` registration
- `BatchLoaderRegistry` — for batch loading registration
- `GraphQlSource.Builder` — loads schema files, applies RuntimeWiringConfigurer beans
- `ExecutionGraphQlService` — main service for GraphQL request execution
- Transport handlers for HTTP, and optionally WebSocket and RSocket
- Connection type definition configurer for pagination
- Cursor strategy for scrolling pagination

## Schema Inspection

Enable startup validation to detect unmapped fields and nullness mismatches:

```yaml
spring:
  graphql:
    schema-mapping-inspection:
      enabled: true
```

This logs a report of unmapped schema fields, missing DataFetcher registrations, and nullability violations.
