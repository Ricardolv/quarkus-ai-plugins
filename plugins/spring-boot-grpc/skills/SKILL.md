---
name: spring-boot-grpc
description: Expert guidance for building gRPC services with Spring Boot 4 using Spring gRPC. Use when defining protobuf schemas and generating Java stubs; implementing gRPC servers with @GrpcService; creating gRPC clients with @GrpcClient; configuring server/client interceptors; setting up SSL/TLS or Spring Security on gRPC; implementing streaming RPCs; adding health checks, reflection, or observability; or testing gRPC endpoints. Follows Spring gRPC patterns and protobuf best practices.
---

# Spring Boot gRPC

## Overview

Expert guidance for building gRPC services with **Spring Boot 4** and **Spring gRPC**. Covers the full lifecycle: protobuf schema design, server and client implementation, interceptors, security, streaming, observability, and testing.

**Key Capabilities:**
- Protobuf schema design and code generation
- gRPC server implementation with @GrpcService
- gRPC client creation with @GrpcClient
- Unary, server-streaming, client-streaming, and bidirectional streaming RPCs
- Server and client interceptors (logging, auth, metrics)
- SSL/TLS and Spring Security integration
- Health checks and reflection
- Observability (metrics, tracing)
- In-process testing

## When to Use

**Schema & Codegen:**
- "Create a protobuf schema for..."
- "Generate Java stubs from .proto files"
- "Set up the protobuf-maven-plugin or Gradle equivalent"

**Server Development:**
- "Implement a gRPC service with @GrpcService"
- "Configure a gRPC server with Netty/Servlet/InProcess transport"
- "Add gRPC interceptors for logging or authentication"

**Client Development:**
- "Create a gRPC client with @GrpcClient"
- "Use BlockingStub, reactive stubs, or ListenableFuture"
- "Configure gRPC client channels and TLS"

**Streaming:**
- "Implement a server-streaming RPC"
- "Implement a client-streaming RPC"
- "Implement a bidirectional streaming RPC"

**Security & Observability:**
- "Secure gRPC with SSL/TLS"
- "Integrate Spring Security with gRPC"
- "Add Prometheus metrics to gRPC services"
- "Set up gRPC health checks and reflection"

**Testing:**
- "Test a gRPC service with in-process transport"
- "Write integration tests for gRPC endpoints"

## Instructions

### 1. Analyze the Request

Identify the task: schema design, server implementation, client creation, security, streaming, testing, or observability.

### 2. Load Relevant Reference Documentation

- **Schema and setup** → `references/getting-started.md`
- **Server implementation** → `references/grpc-server.md`
- **Client implementation** → `references/grpc-client.md`
- **Security** → `references/grpc-server.md` (TLS, Spring Security sections)
- **Observability** → `references/observability.md`
- **Testing** → `references/testing.md`
- **Property configuration** → `references/configuration-properties.md`

### 3. Implement Following Best Practices

- Define all message types and services in `.proto` files, not in Java
- Generate stubs at build time with the protobuf plugin
- Use constructor injection for @GrpcService beans
- Keep interceptors focused on a single concern (auth, logging, metrics)
- Use `@GrpcAdvice` for centralized exception handling
- Prefer InProcess transport for tests
- Enable gRPC health and reflection in non-production environments
- Configure SSL/TLS for production gRPC endpoints

### 4. Validate

- Verify protobuf field types, numbers, and package declarations
- Check that server and client proto definitions match
- Ensure streaming RPCs handle `onError` and cancellation properly
- Confirm TLS certificates are valid and configured on both sides
- Verify health checks respond correctly per service

## Bundled Resources

**`references/getting-started.md`** - Project setup, starters, protobuf plugin configuration, build scripts, and a complete "Hello World" walkthrough.

**`references/grpc-server.md`** - @GrpcService implementation, transport types (Netty, Servlet, InProcess), server configuration properties, interceptors, exception handling with @GrpcAdvice, SSL/TLS, Spring Security integration, health checks, and gRPC reflection.

**`references/grpc-client.md`** - @GrpcClient setup, BlockingStub / reactive / ListenableFuture stubs, channel configuration, client interceptors, load balancing, SSL/TLS for clients, and connection management.

**`references/observability.md`** - Micrometer metrics, Prometheus integration, gRPC-OpenTelemetry tracing, health check service, and structured logging patterns.

**`references/testing.md`** - InProcessTransport testing, ServerInterceptor/ClientInterceptor test patterns, test slicing with @AutoConfigureInProcessTransport, and integration test examples.

**`references/configuration-properties.md`** - Complete reference for `spring.grpc.server.*` and `spring.grpc.client.*` application properties with descriptions and defaults.
