---
name: spring-boot-migration-expert
description: >
  Write, review, and rewrite database migrations for Spring Boot with Flyway or Liquibase on PostgreSQL with zero-downtime guarantees.
  Use this skill whenever the user mentions database migrations, schema changes, or deployment safety — even if they don't say "zero downtime" explicitly.
  Trigger on: "review this migration", "is this migration safe?", "write a Flyway migration for...", "rewrite this migration to be safe",
  "how do I add a NOT NULL column / drop a column / add an index / rename a column / add a FK without downtime",
  "will this migration cause locks?", "this migration is blocking production".
  Covers: Flyway migrations, Liquibase changelogs, concurrent index creation, NOT VALID + VALIDATE constraints,
  lock_timeout, and safe DDL patterns for rolling deploys on PostgreSQL.
---

# Spring Boot Migration — Zero Downtime

## Project Configuration

Read the project's `CLAUDE.md` or `AGENTS.md` for the values below. If they are not set, use the defaults shown.

| Key | Default | Notes |
|---|---|---|
| **Migration tool** | Flyway | Flyway (default) or Liquibase; affects file naming and config |
| **Deploy strategy** | rolling deploy | Rolling deploy is the most restrictive; blue/green or maintenance-window deploys allow more operations |
| **Spring Boot version** | 4.0.x | Affects Flyway starter availability — Boot 4 requires `spring-boot-starter-flyway` |
| **Migration command** | `mvn flyway:migrate` or `gradle flywayMigrate` | e.g. `./gradlew flywayMigrate -i` |
| **Docs / wiki URL** | none | If set, append `#<anchor>` links when flagging issues in review output |

To configure this skill for your project, add a section like this to your `CLAUDE.md` or `AGENTS.md`:

```
## spring-boot-migration-expert
- Migration tool: Flyway
- Spring Boot version: 4.0.6
- Deploy strategy: rolling deploy
- Migration command: ./gradlew flywayMigrate -i
- Docs URL: https://github.com/your-org/repo/wiki/migrations
- Flyway locations: classpath:db/migration
```

---

## When to Use

- "Review this Flyway/Liquibase migration"
- "Is this migration safe?"
- "Write a migration for..."
- "Rewrite this migration to be safe"
- "How do I add a NOT NULL column / drop a column / add an index / rename a column / add a FK..."

---

## Why Zero-Downtime Migrations Matter

In a rolling deploy, the new database schema is applied first, then application instances are restarted one by one. At any moment during the deploy, old code and new code run simultaneously against the same database.

Every migration must be safe to run while the previous version of the app is still serving traffic. A migration that takes an `ACCESS EXCLUSIVE` lock on a large table blocks all reads and writes — downtime even for a few seconds on a busy table.

The problem is not just the lock itself but the **wait queue**: a fast `ALTER TABLE` that takes 50ms will queue behind any long-running transaction, and all subsequent queries queue behind the migration. On a busy table this cascades into connection pool exhaustion.

---

## How PostgreSQL Locking Works

| Lock | Acquired by | Blocks |
|---|---|---|
| `ACCESS EXCLUSIVE` | Most `ALTER TABLE`, `DROP INDEX`, `DROP CONSTRAINT` (FK) | All reads and writes |
| `SHARE ROW EXCLUSIVE` | `ADD FOREIGN KEY` (on child table + referenced table simultaneously) | Writes only (on both tables) |
| `SHARE` | `CREATE INDEX` | Writes only |
| `SHARE UPDATE EXCLUSIVE` | `CREATE INDEX CONCURRENTLY`, `VALIDATE CONSTRAINT` | Nothing meaningful — safe under traffic |

For the full conflict matrix (table-level locks × business logic operations × row-level locks) and the FIFO wait-queue explanation, load `references/postgres-locks.md`.

---

## lock_timeout

Any operation that requires `ACCESS EXCLUSIVE` should be preceded by `SET LOCAL lock_timeout`. This causes the migration to fail fast (with a clear error) instead of waiting indefinitely for the lock — preventing connection pool exhaustion from queue cascading.

### Flyway — SQL migration example:

```sql
-- V2__add_column.sql
SET LOCAL lock_timeout = '2s';
ALTER TABLE products ADD COLUMN description TEXT;
```

### Flyway — Java migration example:

```java
public class V2__AddColumn implements JavaMigration {
    @Override
    public void migrate(Context context) throws Exception {
        try (var stmt = context.getConnection().createStatement()) {
            stmt.execute("SET LOCAL lock_timeout = '2s'");
            stmt.execute("ALTER TABLE products ADD COLUMN description TEXT");
        }
    }
}
```

**Default**: `2s` — adjust up if the table is known to have long-running transactions.

---

## Key Patterns

### NOT VALID + VALIDATE (for FK and CHECK constraints)

A two-step PostgreSQL technique to add a constraint without a long lock:

1. **`ADD CONSTRAINT … NOT VALID`** — creates the constraint and enforces it on new writes immediately, but skips scanning existing rows. Takes a brief lock with no table scan.
2. **`VALIDATE CONSTRAINT`** — scans existing rows to confirm they satisfy the constraint. Takes `SHARE UPDATE EXCLUSIVE` which does not block reads or writes.

### Concurrent Index Creation

```sql
-- Flyway migration
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_products_category
ON products (category_id);
```

---

## Mode 1: Review

### Steps

1. Read the migration file in full (SQL or XML changelog).
2. Load `references/operation-guide.md`. Load `references/postgres-locks.md` when explaining why a flagged operation is unsafe.
3. For each statement produced, check it against the detection checklist below.
4. If any operation requires `ACCESS EXCLUSIVE` (flagged as error or warning), ask the user:
   > "This migration contains an `ACCESS EXCLUSIVE` operation. A `lock_timeout` should be added to fail fast. The default is `2s` — confirm or provide a custom value."
5. Output a structured report with Errors, Warnings, and Safe sections.

---

## Detection Checklist

### Errors — unsafe regardless of environment

| Migration operation | What to detect | Why it's unsafe |
|---|---|---|
| `ALTER TABLE ... ADD COLUMN ... NOT NULL` | no DEFAULT value provided | Old code inserts omit the column — no default to fall back on |
| `ALTER TABLE ... DROP COLUMN` | not separated into two-phase | Old code queries the dropped column — crashes immediately |
| `DROP TABLE` | not separated into two-phase | Old code queries the dropped table — crashes immediately |
| `CREATE INDEX` | not using `CONCURRENTLY` | `CREATE INDEX` takes `SHARE` lock — blocks writes during build |
| `DROP INDEX` | not using `CONCURRENTLY` | `DROP INDEX` takes `ACCESS EXCLUSIVE` — blocks reads and writes |
| `ADD FOREIGN KEY` | not using `NOT VALID + VALIDATE` | Full table scan under `SHARE ROW EXCLUSIVE` on both tables |
| `ALTER TABLE ... ALTER COLUMN ... SET NOT NULL` | no CHECK constraint validation first | Full table scan under `ACCESS EXCLUSIVE` |

### Warnings

| Migration operation | Issue |
|---|---|
| `ALTER TABLE ... ALTER COLUMN ... DROP NOT NULL` | Takes `ACCESS EXCLUSIVE` — fast but queues |
| `ALTER TABLE ... RENAME COLUMN` | Old code references old column name |
| `ALTER TABLE ... RENAME TO` | Old code references old table name |

---

## Structural Rules (always check)

- **Flyway**: SQL migrations in `src/main/resources/db/migration/` with naming `V<number>__<description>.sql`
- **Liquibase**: XML/YAML/JSON changelogs with `databaseChangeLog` root element
- **Two-phase migrations**: first phase adds the column/index/table, second phase (deployed separately) removes the old one
- **Java migrations**: implement `JavaMigration` interface, place in same `db/migration` location or configure custom locations
- **Rollback scripts**: always provide `U<version>__<description>.sql` (Flyway undo) or `<rollback>` block (Liquibase) when possible
