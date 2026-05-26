# Spring Boot REST Expert Plugin

A Spring MVC REST API skill focused on proper controller patterns, request lifecycle, exception handling, API versioning, and HTTP clients.

## What this skill covers

- Selecting the right controller pattern (@RestController, @Controller, functional endpoints)
- Request lifecycle tracing from filter to controller to response
- Choosing safe override hooks and handler method patterns
- API versioning strategies (Spring Boot 4 built-in support, URL path, header, content negotiation)
- Exception handling with @ControllerAdvice and ProblemDetail (RFC 9457)
- RestClient and HTTP Service Clients (Spring Boot 4)
- Validation with Jakarta Bean Validation
- HATEOAS with Spring HATEOAS

## Plugin structure

```
spring-boot-rest-expert/
├── .claude-plugin/plugin.json
├── .codex-plugin/plugin.json
├── skills/SKILL.md
├── skills/references/
│   ├── controller-selection-matrix.md
│   ├── lifecycle-and-handlers.md
│   ├── exception-handling.md
│   ├── api-versioning.md
│   └── http-clients.md
└── README.md
```

## License

MIT
