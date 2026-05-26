# Spring Boot Expert Plugin

A comprehensive plugin providing expert guidance for Spring Boot backend development following industry best practices.

## Overview

The Spring Boot Expert plugin equips your AI coding agent with deep expertise in Spring Boot 4.0 development, covering Spring Data JPA, Spring MVC, Spring Security, testing with JUnit 5 and Testcontainers, performance optimization, and production deployment.

## Features

- **Spring Data JPA**: Expert guidance on entities, repositories, queries, and schema management
- **Spring MVC**: Best practices for REST controllers, DTOs, validation, and exception handling
- **Spring Security**: Authentication, authorization, JWT, OAuth2, and security configuration
- **Testing Strategies**: JUnit 5, Testcontainers 2.0, Mockito, and test slice annotations
- **Performance Optimization**: Hibernate query tuning, caching, connection pooling
- **Observability**: Spring Boot Actuator, Micrometer, Prometheus integration
- **Production Deployment**: Profiles, configuration, containerization

## Usage

Once installed, the skill will be automatically invoked when you:

- Ask Spring Boot-related questions
- Request help building Spring Boot features
- Debug Spring Boot issues
- Work with JPA entities, repositories, or queries
- Need guidance on Spring Security or REST APIs
- Optimize Spring Boot performance
- Implement Spring Boot testing strategies

### Example Interactions

**Creating JPA Entities:**
```
User: "Create a JPA entity for a blog post with title, content, author, and tags"
Agent: [Invokes spring-boot-expert skill and provides entity with proper annotations, relationships, repository]
```

**Optimizing Queries:**
```
User: "This Spring Boot endpoint is slow when loading posts with comments"
Agent: [Analyzes Hibernate N+1 patterns, suggests fetch joins and entity graph optimizations]
```

**REST API Implementation:**
```
User: "Build a REST API for my Product entity with filtering and pagination"
Agent: [Creates controller, DTO, repository, and service following Spring Boot best practices]
```

**Security Review:**
```
User: "Review this Spring Security configuration for issues"
Agent: [Checks for CSRF, CORS, authentication flow vulnerabilities and provides fixes]
```

## Plugin Structure

```
spring-boot-expert/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── .codex-plugin/
│   └── plugin.json          # Codex plugin metadata
├── skills/
│   ├── SKILL.md            # Main skill instructions
│   └── references/         # Best practices documentation
└── README.md               # This file
```

## License

MIT
