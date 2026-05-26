# Spring Boot Reviewer Plugin

A plugin that provides an autonomous agent for reviewing and refining Java/Spring Boot code. Focuses on clarity, consistency, and maintainability while preserving all functionality.

## Overview

The Spring Boot Reviewer agent proactively reviews recently modified Spring Boot code and applies refinements following Spring Boot best practices, Java conventions, and project-specific standards. It operates as a code review specialist — improving how code is written without changing what it does.

## Features

- **Proactive Review**: Automatically reviews code after modifications
- **Anti-Pattern Detection**: Identifies N+1 queries, business logic in controllers, missing validation, and more
- **Java & Spring Conventions**: Enforces Java and Spring Boot coding conventions
- **JPA Optimization**: Suggests fetch joins, entity graphs, proper cascade types
- **Spring MVC Best Practices**: Reviews controllers, DTOs, exception handling
- **Scoped Focus**: Reviews only recently modified code unless instructed otherwise

## Usage

Once installed, the Spring Boot Reviewer agent activates proactively after code changes. You can also invoke it explicitly:

```
Use the spring-boot-reviewer agent to review the recent changes
```

```
Ask the spring-boot-reviewer to review this controller
```

```
Review my Spring Boot code for anti-patterns
```

### What It Reviews

- Entity and JPA repository definitions (relationships, fetch strategies, indexes)
- REST controllers and DTOs
- Service layer and business logic
- Database queries and ORM usage
- Test structure and coverage patterns
- Import organization and naming conventions

### What It Does NOT Do

- Change functionality or behavior
- Introduce new features or dependencies
- Modify code outside the current scope (unless asked)

## Plugin Structure

```
spring-boot-reviewer/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── .codex-plugin/
│   └── plugin.json          # Codex plugin metadata
├── agents/
│   └── spring-boot-reviewer.md   # Agent definition
└── README.md                # This file
```

## License

MIT
