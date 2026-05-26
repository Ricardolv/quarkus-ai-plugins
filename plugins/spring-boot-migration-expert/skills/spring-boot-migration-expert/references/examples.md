# Migration Examples Reference

Reference: Spring Boot 4.0.6 — Flyway, Liquibase, PostgreSQL Zero-Downtime Patterns
Source: https://docs.spring.io/spring-boot/how-to/data-initialization.html

## Example 1: Adding a Nullable Column

### Flyway — Safe

```sql
-- V1__add_description_to_products.sql
ALTER TABLE products ADD COLUMN description TEXT;
```

**Why it's safe:** On PostgreSQL 11+, adding a nullable column with no default is a metadata-only operation. The `ACCESS EXCLUSIVE` lock is held very briefly and only needs to wait for existing transactions to finish. New transactions see the new column immediately.

**Real-world concern:** Even though it's fast, any long-running transaction at the time of migration will cause a queue cascade. Always consider adding `SET LOCAL lock_timeout = '2s'` for protection.

### Liquibase — Safe

```yaml
# db/changelog/changelog-1.0.0.yaml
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
```

## Example 2: Adding a NOT NULL Column with Default

### Problem

```sql
-- UNSAFE: Old code inserts products without description → gets NULL → violates NOT NULL
ALTER TABLE products ADD COLUMN description TEXT NOT NULL DEFAULT '';
```

PostgreSQL 11+ marks this as NOT VALID initially. But the database will still reject old-code inserts that don't include the column because the column is NOT NULL and there is no default the old code provides.

### Safe Two-Phase Approach

**Phase 1 (deploy 1):**

```sql
-- V1__add_description_not_null.sql
ALTER TABLE products ADD COLUMN description TEXT NOT NULL DEFAULT '';
```

This is safe on PG 11+ because the metadata change is handled efficiently and the `NOT NULL` is not validated until the `VALIDATE CONSTRAINT` step (which is done automatically by PostgreSQL when it scans existing rows, OR you can manage it with a separate step).

Actually, the correct zero-downtime approach for `ADD COLUMN NOT NULL` with a default:

**Phase 1 (deploy 1) — add nullable column:**
```sql
-- V1__add_description.sql
ALTER TABLE products ADD COLUMN description TEXT;
```

**Phase 2 (in the same migration or a separate one) — backfill existing rows:**
```sql
-- V2__backfill_description.sql
UPDATE products SET description = '' WHERE description IS NULL;
```

**Phase 3 (deploy 2) — add NOT NULL constraint:**
```sql
-- V3__set_description_not_null.sql
-- Step 1: Add CHECK constraint NOT VALID (fast, no scan)
ALTER TABLE products ADD CONSTRAINT products_description_not_null
    CHECK (description IS NOT NULL) NOT VALID;

-- Step 2: Validate existing rows (SHARE UPDATE EXCLUSIVE — no blocking)
ALTER TABLE products VALIDATE CONSTRAINT products_description_not_null;

-- Step 3: Set NOT NULL using the validated constraint (fast metadata change)
ALTER TABLE products ALTER COLUMN description SET NOT NULL;

-- Step 4: Drop the CHECK constraint
ALTER TABLE products DROP CONSTRAINT products_description_not_null;
```

### Liquibase — Same Pattern

```xml
<databaseChangeLog>
  <changeSet id="3.1" author="developer">
    <sql>
      ALTER TABLE products ADD COLUMN description TEXT;
    </sql>
  </changeSet>

  <changeSet id="3.2" author="developer">
    <sql>
      UPDATE products SET description = '' WHERE description IS NULL;
    </sql>
  </changeSet>

  <changeSet id="3.3" author="developer">
    <sql>
      ALTER TABLE products ADD CONSTRAINT products_description_not_null
          CHECK (description IS NOT NULL) NOT VALID;
      ALTER TABLE products VALIDATE CONSTRAINT products_description_not_null;
      ALTER TABLE products ALTER COLUMN description SET NOT NULL;
      ALTER TABLE products DROP CONSTRAINT products_description_not_null;
    </sql>
  </changeSet>
</databaseChangeLog>
```

## Example 3: Adding a Foreign Key

### Unsafe

```sql
-- UNSAFE: Full table scan under SHARE ROW EXCLUSIVE on both tables
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
    FOREIGN KEY (customer_id) REFERENCES customers(id);
```

### Safe with NOT VALID + VALIDATE

```sql
-- V1__add_fk_not_valid.sql
SET LOCAL lock_timeout = '2s';

-- Step 1: Add constraint without validating existing rows
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
    FOREIGN KEY (customer_id) REFERENCES customers(id) NOT VALID;
```

```sql
-- V2__validate_fk.sql (separate migration, can run in same deploy)
-- SHARE UPDATE EXCLUSIVE — does not block reads or writes
ALTER TABLE orders VALIDATE CONSTRAINT fk_orders_customer;
```

### Liquibase

```yaml
databaseChangeLog:
  - changeSet:
      id: 4.1
      author: developer
      changes:
        - sql:
            sql: SET LOCAL lock_timeout = '2s'
        - addForeignKeyConstraint:
            baseTableName: orders
            baseColumnNames: customer_id
            constraintName: fk_orders_customer
            referencedTableName: customers
            referencedColumnNames: id
            validate: false
  - changeSet:
      id: 4.2
      author: developer
      changes:
        - sql:
            sql: ALTER TABLE orders VALIDATE CONSTRAINT fk_orders_customer
```

## Example 4: Creating an Index

### Unsafe

```sql
-- UNSAFE: Blocks writes on the table for the entire index build
CREATE INDEX idx_orders_created_at ON orders (created_at);
```

### Safe with CONCURRENTLY

```sql
-- V1__create_index_concurrently.sql
-- No lock_timeout needed — CREATE INDEX CONCURRENTLY takes SHARE UPDATE EXCLUSIVE
-- Does not block reads or writes
-- Does block other DDL (like ALTER TABLE) on the same table
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_created_at
ON orders (created_at);
```

**Important:** `CREATE INDEX CONCURRENTLY` cannot be run inside a transaction block in older PostgreSQL versions. Flyway and Liquibase wrap migrations in transactions by default.

**Flyway workaround:** Use a Java migration that commits the transaction first.

```java
public class V1__CreateIndexConcurrently implements JavaMigration {
    @Override
    public void migrate(Context context) throws Exception {
        var conn = context.getConnection();
        // PostgreSQL requires no transaction for CONCURRENTLY
        conn.commit();
        try (var stmt = conn.createStatement()) {
            stmt.execute("CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_created_at "
                       + "ON orders (created_at)");
        }
        conn.setAutoCommit(true); // restore Flyway connection state
    }
}
```

**Liquibase workaround:**

```yaml
databaseChangeLog:
  - changeSet:
      id: 5
      author: developer
      changes:
        - createIndex:
            indexName: idx_orders_created_at
            tableName: orders
            columns:
              - column:
                  name: created_at
            concurrently: true
```

## Example 5: Dropping a Column (Two-Phase)

### Phase 1: Mark as unused (make app stop referencing it)

```sql
-- V1__deprecate_old_description.sql
-- Tell the team to stop using old_description in code
COMMENT ON COLUMN products.old_description IS 'DEPRECATED — will be removed in V2';
```

Deploy new code that no longer references `old_description`. Wait for all instances to be updated.

### Phase 2: Drop the column (deploy 2)

```sql
-- V2__drop_old_description.sql
SET LOCAL lock_timeout = '2s';
ALTER TABLE products DROP COLUMN old_description;
```

### Liquibase — Two-Phase

```yaml
databaseChangeLog:
  - changeSet:
      id: 6.1
      author: developer
      changes:
        - sql:
            sql: COMMENT ON COLUMN products.old_description IS 'DEPRECATED — will be removed next deploy'

  - changeSet:
      id: 6.2
      author: developer
      preConditions:
        - sqlCheck:
            expectedResult: DEPRECATED — will be removed next deploy
            sql: SELECT description FROM pg_description WHERE objoid = 'products'::regclass
  # ... deployed separately
```

## Example 6: Dropping a Table (Two-Phase)

### Phase 1: Rename the table

```sql
-- V1__deprecate_legacy_reports.sql
SET LOCAL lock_timeout = '2s';
ALTER TABLE legacy_reports RENAME TO legacy_reports_deprecated;
```

Deploy code that uses the new table. Wait for all instances to be updated.

### Phase 2: Drop the old table (deploy 2)

```sql
-- V2__drop_legacy_reports.sql
SET LOCAL lock_timeout = '2s';
DROP TABLE IF EXISTS legacy_reports_deprecated;
```

## Example 7: Setting lock_timeout in Various Contexts

### Flyway SQL Migration

```sql
-- V3__alter_table_with_lock_timeout.sql
SET LOCAL lock_timeout = '2s';
ALTER TABLE products ADD COLUMN vendor_code VARCHAR(50);
```

### Flyway Java Migration

```java
public class V3__AddVendorCode implements JavaMigration {
    @Override
    public void migrate(Context context) throws Exception {
        try (var stmt = context.getConnection().createStatement()) {
            stmt.execute("SET LOCAL lock_timeout = '2s'");
            stmt.execute("ALTER TABLE products ADD COLUMN vendor_code VARCHAR(50)");
        }
    }
}
```

### Liquibase SQL Changelog

```sql
--liquibase formatted sql

--changeset developer:7
SET LOCAL lock_timeout = '2s';
ALTER TABLE products ADD COLUMN vendor_code VARCHAR(50);
--rollback ALTER TABLE products DROP COLUMN vendor_code;
```

### Liquibase XML Changelog

```xml
<changeSet id="7" author="developer">
    <sql>
        SET LOCAL lock_timeout = '2s';
        ALTER TABLE products ADD COLUMN vendor_code VARCHAR(50);
    </sql>
    <rollback>
        ALTER TABLE products DROP COLUMN vendor_code;
    </rollback>
</changeSet>
```

## Example 8: Data Migration with Backfill

Backfilling data in a large table without blocking:

```sql
-- V4__backfill_product_descriptions.sql
-- Batch update in chunks to avoid long-running transactions
DO $$
DECLARE
    batch_size INTEGER := 1000;
    updated INTEGER;
BEGIN
    LOOP
        UPDATE products
        SET description = COALESCE(description, '')
        WHERE id IN (
            SELECT id FROM products
            WHERE description IS NULL
            LIMIT batch_size
            FOR UPDATE SKIP LOCKED
        );
        GET DIAGNOSTICS updated = ROW_COUNT;
        EXIT WHEN updated = 0;
        COMMIT;
    END LOOP;
END $$;
```

## Example 9: Renaming a Column (Two-Phase)

### Phase 1: Add new column + dual-write

```sql
-- V1__add_new_name_column.sql
ALTER TABLE users ADD COLUMN new_name VARCHAR(255);
```

Deploy app code that writes to both `name` and `new_name`, reads from `new_name`.

### Phase 2: Backfill

```sql
-- V2__backfill_new_name.sql
UPDATE users SET new_name = name WHERE new_name IS NULL;
```

### Phase 3: Drop old column

```sql
-- V3__drop_old_name.sql
SET LOCAL lock_timeout = '2s';
ALTER TABLE users DROP COLUMN name;

-- Optionally rename new_name → name in a follow-up if desired
ALTER TABLE users RENAME COLUMN new_name TO name;
```

## Example 10: Adding a Unique Constraint

Adding a unique constraint safely requires handling potential duplicates.

### With index (safe for existing data)

```sql
-- V1__add_unique_index.sql
-- Remove duplicates first (if any)
DELETE FROM products a
WHERE a.id <> (SELECT MIN(b.id) FROM products b WHERE b.sku = a.sku);

-- Create unique index CONCURRENTLY
-- This will fail if duplicates remain
CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS idx_products_sku
ON products (sku);

-- Attach constraint using the existing index
ALTER TABLE products ADD CONSTRAINT uq_products_sku
    UNIQUE USING INDEX idx_products_sku;
```

**Note:** `ALTER TABLE ... ADD CONSTRAINT ... USING INDEX` takes `ACCESS EXCLUSIVE` but is very fast (metadata only).

## Example 11: Repeatable Migrations

### Flyway Repeatable (for views, functions, grants)

```sql
-- R__product_search_view.sql
CREATE OR REPLACE VIEW product_search AS
SELECT id, name, description, category_id
FROM products
WHERE active = true;
```

### Liquibase — runAlways

```yaml
databaseChangeLog:
  - changeSet:
      id: r-1
      author: developer
      runAlways: true
      changes:
        - createView:
            viewName: product_search
            replaceIfExists: true
            selectQuery: >
              SELECT id, name, description, category_id
              FROM products
              WHERE active = true
```

## Complete Migration Lifecycle

### Flyway Directory Structure

```
src/main/resources/db/migration/
├── V1__create_users.sql
├── V2__create_products.sql
├── V3__create_orders.sql
├── V4__add_description_to_products.sql
├── V5__create_index_concurrently.sql       # Java migration
├── V6__add_fk_orders_customer.sql
├── V7__validate_fk_orders_customer.sql
├── V8__add_not_null_check_description.sql
├── V9__validate_check_description.sql
├── V10__set_description_not_null.sql
├── V11__backfill_product_data.sql
├── R__product_search_view.sql               # repeatable
├── R__order_summary_view.sql                # repeatable
```

### Liquibase Directory Structure

```
src/main/resources/db/changelog/
├── db.changelog-master.yaml
├── changesets/
│   ├── 1.0.0-create-tables.yaml
│   ├── 1.1.0-add-description.yaml
│   └── 1.2.0-add-indexes.yaml
└── views/
    └── product-search-view.yaml
```

```yaml
# db.changelog-master.yaml
databaseChangeLog:
  - include:
      file: changesets/1.0.0-create-tables.yaml
  - include:
      file: changesets/1.1.0-add-description.yaml
  - include:
      file: changesets/1.2.0-add-indexes.yaml
  - include:
      file: views/product-search-view.yaml
```
