# Migration Operation Guide

Reference: Spring Boot 4.0.6 — Flyway and Liquibase Auto-configuration
Source: https://docs.spring.io/spring-boot/how-to/data-initialization.html

## Spring Boot Auto-configuration

### Flyway

Spring Boot auto-configures Flyway when `spring-boot-starter-flyway` is on the classpath.

```groovy
implementation 'org.springframework.boot:spring-boot-starter-flyway'
// PostgreSQL requires a database-specific module:
runtimeOnly 'org.flywaydb:flyway-database-postgresql'
```

**Default behavior:**
- Scans `classpath:db/migration` for `V<VERSION>__<NAME>.sql` scripts
- Runs `Flyway.migrate()` on startup
- Uses the `@Primary` DataSource unless `spring.flyway.url` is set

**Configuration:**

```properties
# Core settings
spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
spring.flyway.baseline-on-migrate=true
spring.flyway.baseline-version=0

# Custom DataSource (optional)
spring.flyway.url=jdbc:postgresql://localhost:5432/mydb
spring.flyway.user=flyway
spring.flyway.password=${FLYWAY_PASSWORD}

# Vendor-specific locations
spring.flyway.locations=classpath:db/migration/{vendor}
# Resolves to db/migration/postgresql for PostgreSQL
```

**Java migrations:**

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

**Customizing Flyway:**

```java
@Bean
FlywayMigrationStrategy migrationStrategy() {
    return flyway -> {
        // custom logic before/after migrate
        flyway.migrate();
    };
}

@Bean
FlywayConfigurationCustomizer customizer() {
    return config -> config
        .lockRetryCount(5)
        .ignoreMigrationPatterns(".*:pending");
}
```

**Callbacks:**

```java
@Component
@Order(1)
public class BeforeMigrateCallback implements Callback {
    @Override
    public boolean supports(Event event, Context context) {
        return event == Event.BEFORE_MIGRATE;
    }

    @Override
    public void handle(Event event, Context context) {
        // pre-migration logic
    }

    @Override
    public String getCallbackName() {
        return "beforeMigrate";
    }
}
```

**Test-specific migrations:**
Place files in `src/test/resources/db/migration/`, e.g., `V9999__test-data.sql`.

**Profile-specific migrations:**

```properties
# application-dev.properties
spring.flyway.locations=classpath:/db/migration,classpath:/dev/db/migration
```

### Liquibase

Spring Boot auto-configures Liquibase when `spring-boot-starter-liquibase` is on the classpath.

```groovy
implementation 'org.springframework.boot:spring-boot-starter-liquibase'
```

**Default behavior:**
- Reads master change log from `db/changelog/db.changelog-master.yaml`
- Supports YAML, JSON, XML, and SQL formats
- Uses the `@Primary` DataSource unless `spring.liquibase.url` is set

**Configuration:**

```properties
spring.liquibase.enabled=true
spring.liquibase.change-log=classpath:db/changelog/db.changelog-master.yaml
spring.liquibase.contexts=production

# Custom DataSource (optional)
spring.liquibase.url=jdbc:postgresql://localhost:5432/mydb
spring.liquibase.user=liquibase
spring.liquibase.password=${LIQUIBASE_PASSWORD}
```

**Customizing Liquibase:**

```java
@Bean
Customizer<Liquibase> liquibaseCustomizer() {
    return liquibase -> {
        // custom configuration
    };
}
```

**Test data with Liquibase contexts:**

```sql
--liquibase formatted sql

--changeset alice:1 context:@test
insert into project (id, name) values (1, 'Spring Boot');
```

```properties
spring.liquibase.contexts=test
```

## Deployment Strategies

### Rolling Deploy (most restrictive)

Old and new code run simultaneously. Every migration must be backward-compatible.

**Allowed operations:**
- `CREATE INDEX CONCURRENTLY` (no lock)
- `ADD CONSTRAINT ... NOT NULL` followed by `VALIDATE CONSTRAINT`
- `ADD COLUMN` (nullable, with default)
- `CREATE TABLE`
- `SET LOCAL lock_timeout` on ACCESS EXCLUSIVE ops

**Forbidden (without two-phase approach):**
- `DROP COLUMN` (old code references it)
- `DROP TABLE` (old code references it)
- `ALTER COLUMN ... SET NOT NULL` (locks + scan)
- `RENAME COLUMN` (old code uses old name)

### Blue/Green Deploy

Two environments swapped at once. Old code stops before new code starts.

**Allowed additionally:**
- Renames in a single deploy cycle
- Destructive schema changes (if no backward compat needed)
- Longer `lock_timeout` values

### Maintenance Window

Application is stopped during migration.

**Allowed additionally:**
- Any `ACCESS EXCLUSIVE` operation without timeout
- Full table rewrites
- Data backfills

## Two-Phase Migration Pattern

Used when a migration cannot be made safe for rolling deploy in a single step.

### Phase 1 (deploy 1)

Add the new schema element without removing the old one.

```sql
-- V1__add_new_column.sql
ALTER TABLE products ADD COLUMN description TEXT;
```

### Phase 2 (deploy 2, after new code is fully rolled out)

Remove the old schema element.

```sql
-- V2__drop_old_column.sql
SET LOCAL lock_timeout = '2s';
ALTER TABLE products DROP COLUMN old_description;
```

### Phase 3 (optional cleanup)

Data migration or backfill between the two phases.

```sql
-- V1_5__backfill_description.sql
UPDATE products SET description = old_description WHERE description IS NULL;
```

## Flyway Naming Convention

```
V<number>__<description>.sql
V2__add_product_description.sql
V2_1__create_index_concurrently.sql

# Undo migration (Flyway Teams/Enterprise)
U2__add_product_description.sql

# Repeatable migrations (always re-applied if checksum changes)
R__views.sql
R__functions.sql
```

**Important rules:**
- Version numbers are unique and sequential
- Use double underscore `__` before the description
- Descriptions should be human-readable
- Once applied, never modify a migration's content (only add new ones)

## Liquibase Changelog Format

### SQL format (`db/changelog/db.changelog-master.sql`)

```sql
--liquibase formatted sql

--changeset author:1
ALTER TABLE products ADD COLUMN description TEXT;
--rollback ALTER TABLE products DROP COLUMN description;

--changeset author:2
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_products_category ON products (category_id);
```

### YAML format (`db/changelog/db.changelog-master.yaml`)

```yaml
databaseChangeLog:
  - changeSet:
      id: 1
      author: developer
      changes:
        - addColumn:
            tableName: products
            columns:
              - column:
                  name: description
                  type: TEXT
      rollback:
        - dropColumn:
            tableName: products
            columnName: description

  - changeSet:
      id: 2
      author: developer
      changes:
        - createIndex:
            indexName: idx_products_category
            tableName: products
            columns:
              - column:
                  name: category_id
            concurrently: true
```

## Safe ALTER TABLE Cheat Sheet

| Operation | Safe? | Technique |
|---|---|---|
| `ADD COLUMN` (nullable) | ✅ Safe | No lock, no scan |
| `ADD COLUMN` (with DEFAULT) | ✅ Safe on PG 11+ | Only metadata change |
| `ADD COLUMN NOT NULL` | ❌ Unsafe | Requires default + two steps |
| `DROP COLUMN` | ❌ Unsafe rolling | Two-phase: mark unused, drop later |
| `RENAME COLUMN` | ⚠️ Warning | Two-phase required for rolling |
| `ALTER COLUMN SET NOT NULL` | ❌ Unsafe | Only after CHECK + VALIDATE |
| `ALTER COLUMN DROP NOT NULL` | ⚠️ Warning | Fast but queues |
| `ALTER COLUMN TYPE` | ❌ Unsafe | May rewrite entire table |
| `ADD CONSTRAINT (FK)` | ❌ Unsafe rolling | Use NOT VALID + VALIDATE |
| `DROP CONSTRAINT (FK)` | ⚠️ Warning | ACCESS EXCLUSIVE |
| `CREATE INDEX` | ❌ Unsafe | Use `CREATE INDEX CONCURRENTLY` |
| `DROP INDEX` | ⚠️ Warning | Use `DROP INDEX CONCURRENTLY` |
| `CREATE TABLE` | ✅ Safe | No impact on existing tables |
| `DROP TABLE` | ❌ Unsafe rolling | Two-phase: rename first, drop later |

## Review Checklist

For each statement in a migration, check:

1. **Does it require ACCESS EXCLUSIVE?**
   - If yes → needs `SET LOCAL lock_timeout` before it
   - Default timeout: `2s`

2. **Is there a concurrent alternative?**
   - `CREATE INDEX` → `CREATE INDEX CONCURRENTLY`
   - `DROP INDEX` → `DROP INDEX CONCURRENTLY`
   - `ADD FOREIGN KEY` → `ADD CONSTRAINT ... NOT VALID` + `VALIDATE CONSTRAINT`

3. **Will old code break if this runs?**
   - DROP COLUMN → old code crashes
   - DROP TABLE → old code crashes
   - RENAME COLUMN → old code crashes
   - ADD COLUMN NOT NULL (no default) → old inserts crash

4. **Does it scan the entire table?**
   - `SET NOT NULL` without prior CHECK → full scan under ACCESS EXCLUSIVE
   - `ADD FOREIGN KEY` without NOT VALID → full scan under SHARE ROW EXCLUSIVE
   - Default `ADD COLUMN` → no scan (metadata only on PG 11+)

5. **lock_timeout best practices:**
   - Always use `SET LOCAL lock_timeout` before ACCESS EXCLUSIVE ops
   - Keep default at `2s` — long enough for fast DDL, short enough to avoid queue cascade
   - Adjust up only if the table has known long-running transactions

## Spring Boot Actuator Flyway/Liquibase Endpoints

### Flyway endpoint

```
GET /actuator/flyway
```

Returns all applied and pending Flyway migrations:

```json
{
  "contexts": {
    "application": {
      "flywayBeans": {
        "flyway": {
          "migrations": [
            { "type": "SQL", "checksum": 12345, "version": "1", "description": "create users" },
            { "type": "SQL", "checksum": 67890, "version": "2", "description": "add products" }
          ]
        }
      }
    }
  }
}
```

### Liquibase endpoint

```
GET /actuator/liquibase
```

Returns all applied Liquibase change sets:

```json
{
  "contexts": {
    "application": {
      "liquibaseBeans": {
        "liquibase": {
          "changeSets": [
            { "author": "developer", "id": "1", "description": "create users table" }
          ]
        }
      }
    }
  }
}
```

## lock_timeout Reference

### PostgreSQL lock_timeout

```sql
-- Set lock timeout for current transaction only
SET LOCAL lock_timeout = '2s';

-- Set for entire session
SET lock_timeout = '2s';

-- Check current setting
SHOW lock_timeout;

-- Disable (wait indefinitely)
SET LOCAL lock_timeout = 0;
```

### Recommended Timeouts by Operation

| Operation | Recommended Timeout | Rationale |
|---|---|---|
| `ADD COLUMN` (metadata only) | `2s` | Very fast, no scan |
| `DROP COLUMN` | `2s` | Fast metadata change |
| `CREATE INDEX CONCURRENTLY` | N/A | No ACCESS EXCLUSIVE needed |
| `ADD CONSTRAINT NOT VALID` | `2s` | Brief lock, no scan |
| `VALIDATE CONSTRAINT` | N/A | SHARE UPDATE EXCLUSIVE |
| `ALTER COLUMN DROP NOT NULL` | `2s` | Fast, no scan |
| `DROP CONSTRAINT` | `5s` | May wait on active transactions |
| Table rename | `2s` | Fast metadata change |

## Configuring Spring Boot for Migrations

### application.yml template

```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
    baseline-version: 0
    # Fail fast on migration errors
    out-of-order: false
    validate-on-migrate: true

  jpa:
    hibernate:
      ddl-auto: validate  # Never use update/create in production
    show-sql: false

  datasource:
    hikari:
      maximum-pool-size: 20
      connection-timeout: 5000
```

### Multi-DataSource Configuration

```java
@Configuration
public class MigrationDataSourceConfig {

    @Bean
    @ConfigurationProperties("spring.flyway.datasource")
    DataSource flywayDataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

```properties
spring.flyway.datasource.url=jdbc:postgresql://localhost:5432/mydb
spring.flyway.datasource.username=migrator
spring.flyway.datasource.password=${MIGRATOR_PASSWORD}
```

## Troubleshooting

### Migration Failures

| Symptom | Likely Cause | Solution |
|---|---|---|
| `ERROR: relation "..." already exists` | Migration re-applied after rollback | Check Flyway's `flyway_schema_history` table; mark as already applied |
| `ERROR: deadlock detected` | Concurrent migrations | Ensure only one instance runs migrations; use Flyway's built-in locking |
| `ERROR: canceling statement due to lock timeout` | lock_timeout triggered | Transaction contention — retry during low traffic |
| `Validation of migration failed` | Checksum mismatch | Migration file modified after application — never edit applied migrations |
| `ERROR: duplicate key value violates unique constraint` | Data conflict | Merge data before migration or use ON CONFLICT |

### Checking Migration State

```sql
-- Flyway schema history
SELECT version, description, installed_on, success
FROM flyway_schema_history
ORDER BY installed_rank;

-- Liquibase tracking
SELECT id, author, filename, dateexecuted, orderexecuted
FROM databasechangelog
ORDER BY orderexecuted;

-- Lock table (Flyway)
SELECT * FROM flyway_schema_history WHERE type = 'LOCK';
-- Lock table (Liquibase)
SELECT * FROM databasechangeloglock;
```
