# Spring Boot Migration Expert Plugin

A Skill for writing, reviewing, and rewriting database migrations for Spring Boot with Flyway or Liquibase on PostgreSQL, with zero-downtime deployment safety.

## What this skill covers

- Reviewing generated migration scripts before judging safety
- Rewriting unsafe operations with PostgreSQL-aware patterns
- Using two-phase migrations for rolling deploy compatibility
- Creating indexes concurrently with Flyway/Liquibase
- Adding constraints with NOT VALID plus VALIDATE
- Handling lock_timeout and long-running migration risks
- Spring Boot 4 Flyway auto-configuration (spring-boot-starter-flyway)

## Plugin structure

```text
spring-boot-migration-expert/
├── .claude-plugin/plugin.json
├── .codex-plugin/plugin.json
├── skills/spring-boot-migration-expert/
│   ├── SKILL.md
│   └── references/
│       ├── examples.md
│       ├── operation-guide.md
│       └── postgres-locks.md
└── README.md
```

## License

MIT
