# Getting Started with Spring gRPC

Reference: Spring Boot 4 — Spring gRPC
Source: https://docs.spring.io/spring-grpc/reference/getting-started.html

## Overview

Spring gRPC provides a Spring Boot 4 compatible approach for building gRPC services. It supports both server and client roles through auto-configuration, letting you focus on protobuf schema design and service implementation.

## Dependency Management

### Core Starter

```xml
<dependency>
    <groupId>org.springframework.grpc</groupId>
    <artifactId>spring-grpc-spring-boot-starter</artifactId>
</dependency>
```

This starter brings in the gRPC runtime (`io.grpc:grpc-api`, `io.grpc:grpc-netty`, `io.grpc:grpc-protobuf`, `io.grpc:grpc-stub`), Spring gRPC auto-configuration, and Actuator/Micrometer integration.

### Optional Starters

```xml
<!-- If using Servlet-based gRPC transport -->
<dependency>
    <groupId>org.springframework.grpc</groupId>
    <artifactId>spring-grpc-server-spring-boot-starter</artifactId>
</dependency>

<!-- Client-only starter -->
<dependency>
    <groupId>org.springframework.grpc</groupId>
    <artifactId>spring-grpc-client-spring-boot-starter</artifactId>
</dependency>
```

## Protobuf Maven Plugin

```xml
<plugin>
    <groupId>com.google.protobuf.tools</groupId>
    <artifactId>protobuf-maven-plugin</artifactId>
    <version>0.6.1</version>
    <configuration>
        <protocArtifact>
            com.google.protobuf:protoc:4.28.2:exe:${os.detected.classifier}
        </protocArtifact>
        <pluginId>grpc-java</pluginId>
        <pluginArtifact>
            io.grpc:protoc-gen-grpc-java:1.67.0:exe:${os.detected.classifier}
        </pluginArtifact>
    </configuration>
    <executions>
        <execution>
            <goals><goal>compile</goal><goal>compile-custom</goal></goals>
        </execution>
    </executions>
</plugin>
```

### Gradle

```groovy
plugins {
    id 'com.google.protobuf' version '0.9.4'
}

protobuf {
    protoc { artifact = 'com.google.protobuf:protoc:4.28.2' }
    plugins {
        grpc { artifact = 'io.grpc:protoc-gen-grpc-java:1.67.0' }
    }
    generateProtoTasks {
        all()*.plugins { grpc {} }
    }
}
```

## Basic .proto File

Place in `src/main/proto/`:

```protobuf
syntax = "proto3";

package com.example;

service GreetingService {
    rpc greet (GreetRequest) returns (GreetResponse);
}

message GreetRequest {
    string name = 1;
}

message GreetResponse {
    string message = 1;
}
```

## Minimal Application

The build plugin generates `GreetingServiceGrpc` and message classes. No special annotations are needed on the main class; Spring Boot auto-configuration handles gRPC:

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class GrpcApplication {
    public static void main(String[] args) {
        SpringApplication.run(GrpcApplication.class, args);
    }
}
```

## Server Properties

```yaml
spring:
  grpc:
    server:
      port: 9090
      # InProcess (for testing):
      in-process:
        name: mytest
```

The default port is `9090`. The server auto-starts with the application.

## Next Steps

- Define services in `.proto` files and generate stubs
- Implement services with `@GrpcService`
- Configure clients with `@GrpcClient`
- See `grpc-server.md` and `grpc-client.md` for details
