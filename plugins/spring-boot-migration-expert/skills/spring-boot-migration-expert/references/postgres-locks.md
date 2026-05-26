# PostgreSQL Lock Matrix Reference

Reference: PostgreSQL 16 — Locking and Concurrency
Source: https://www.postgresql.org/docs/16/explicit-locking.html

## Table-Level Lock Modes

PostgreSQL uses eight distinct table-level lock modes. They are listed from the least restrictive (most concurrent) to the most restrictive.

### Lock Mode Reference

| # | Lock Mode | Acquired By | Blocks |
|---|---|---|---|
| 1 | `ACCESS SHARE` | `SELECT` | `ACCESS EXCLUSIVE` only |
| 2 | `ROW SHARE` | `SELECT ... FOR UPDATE/FOR NO KEY UPDATE` | `ACCESS EXCLUSIVE` |
| 3 | `ROW EXCLUSIVE` | `INSERT`, `UPDATE`, `DELETE` | `SHARE`, `SHARE ROW EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| 4 | `SHARE UPDATE EXCLUSIVE` | `CREATE INDEX CONCURRENTLY`, `VALIDATE CONSTRAINT`, `ALTER TABLE ... ADD COLUMN` (PG 11+), `VACUUM`, `ANALYZE` | `SHARE`, `SHARE ROW EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| 5 | `SHARE` | `CREATE INDEX` (non-concurrent) | `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `SHARE ROW EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| 6 | `SHARE ROW EXCLUSIVE` | `ADD FOREIGN KEY`, `CREATE TRIGGER` | `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `SHARE`, `SHARE ROW EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| 7 | `EXCLUSIVE` | `REFRESH MATERIALIZED VIEW CONCURRENTLY` | all except `ACCESS SHARE` |
| 8 | `ACCESS EXCLUSIVE` | `DROP TABLE`, `TRUNCATE`, `DROP INDEX`, `VACUUM FULL`, `ALTER TABLE` (most forms), `LOCK TABLE` (default mode), `REFRESH MATERIALIZED VIEW` (non-concurrent), `CREATE INDEX` on unlogged table | all modes |

## Lock Conflict Matrix

| Lock mode | `ACCESS SHARE` | `ROW SHARE` | `ROW EXCL` | `SHARE UPDATE EXCL` | `SHARE` | `SHARE ROW EXCL` | `EXCL` | `ACCESS EXCL` |
|---|---|---|---|---|---|---|---|---|
| `ACCESS SHARE` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `ROW SHARE` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| `ROW EXCLUSIVE` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `SHARE UPDATE EXCLUSIVE` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `SHARE` | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| `SHARE ROW EXCLUSIVE` | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `EXCLUSIVE` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `ACCESS EXCLUSIVE` | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

Legend:
- ✅ = Compatible (no conflict — both operations can proceed concurrently)
- ❌ = Conflict (second operation must wait for first to release the lock)

## Migration Operations and Their Lock Impact

### Safe Operations (no meaningful blocking)

| Operation | Lock | Compatibility |
|---|---|---|
| `CREATE INDEX CONCURRENTLY` | `SHARE UPDATE EXCLUSIVE` | Only conflicts with `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `DROP INDEX CONCURRENTLY` | `SHARE UPDATE EXCLUSIVE` | Same as above |
| `VALIDATE CONSTRAINT` | `SHARE UPDATE EXCLUSIVE` | Safe under normal read/write load |
| `ADD COLUMN` (nullable, no default) | `ACCESS EXCLUSIVE` (but metadata only — very fast) | Brief lock, queues behind all active transactions |
| `ADD COLUMN` (with default, PG 11+) | `SHARE UPDATE EXCLUSIVE` | No blocking of reads/writes |
| `CREATE TABLE` | `ACCESS EXCLUSIVE` | Very brief, on a new object |

### Operations That Need Lock Timeout

| Operation | Lock | Risk |
|---|---|---|
| `ADD COLUMN` (nullable, no default) | `ACCESS EXCLUSIVE` | Brief but queues behind any long-running query |
| `DROP COLUMN` | `ACCESS EXCLUSIVE` | Brief but queues |
| `ALTER COLUMN DROP NOT NULL` | `ACCESS EXCLUSIVE` | Brief but queues |
| `DROP CONSTRAINT` (FK) | `ACCESS EXCLUSIVE` | Brief but queues |
| `RENAME COLUMN` | `ACCESS EXCLUSIVE` | Brief but queues |
| `RENAME TABLE` | `ACCESS EXCLUSIVE` | Brief but queues |
| `ALTER COLUMN TYPE` | `ACCESS EXCLUSIVE` | May rewrite table — long duration |
| `ALTER COLUMN SET NOT NULL` | `ACCESS EXCLUSIVE` | Scans entire table |

### Operations That Should Not Be Used in Rolling Deploys

| Operation | Problem |
|---|---|
| `CREATE INDEX` (without CONCURRENTLY) | Blocks writes for entire build time |
| `ADD FOREIGN KEY` (without NOT VALID) | Full table scan under SHARE ROW EXCLUSIVE on both tables |
| `ALTER COLUMN SET NOT NULL` (without prior CHECK) | Full table scan under ACCESS EXCLUSIVE |
| `ALTER COLUMN TYPE` (without USING clause strategy) | Table rewrite under ACCESS EXCLUSIVE |

## Understanding the Lock Wait Queue

PostgreSQL uses a FIFO (First-In-First-Out) lock wait queue. This is the most important concept for zero-downtime migration safety.

### How queue cascade works

```
Time ──►
│
│  T1: SELECT * FROM products WHERE id = 1  (ACCESS SHARE)  ← running
│  T2: SELECT * FROM products WHERE id = 2  (ACCESS SHARE)  ← running
│  T3: UPDATE products SET ...                (ROW EXCLUSIVE) ← running
│
│  M1: ALTER TABLE products ADD COLUMN x TEXT  (ACCESS EXCLUSIVE)
│      → waits behind T1, T2, T3
│
│  T4: SELECT * FROM products WHERE id = 4  (ACCESS SHARE)
│      → waits behind M1 (ACCESS EXCLUSIVE blocks ACCESS SHARE)
│  T5: SELECT * FROM products WHERE id = 5  (ACCESS SHARE)
│      → waits behind M1
│  T6: INSERT INTO products                   (ROW EXCLUSIVE)
│      → waits behind M1
│
│  ─── resume after T1, T2, T3 finish ───
│
│  M1 runs (50ms) → releases lock
│  T4, T5, T6 run (cascade released)
```

**Key insight:** Even a 50ms `ALTER TABLE` that takes `ACCESS EXCLUSIVE` will queue behind any currently running long transaction. All subsequent queries (reads and writes) will queue behind the `ALTER`. If the long transaction takes 30 seconds, ALL traffic to that table is blocked for 30+ seconds — this can easily exhaust the connection pool.

### Mitigation

1. **`SET LOCAL lock_timeout`** — the migration fails fast, preventing the queue cascade
2. **Schedule during low traffic** — fewer active transactions = shorter potential queue
3. **Kill long-running transactions** before running the migration
4. **Use concurrent alternatives** when possible (CREATE INDEX CONCURRENTLY, NOT VALID + VALIDATE)

## Lock Modes of Common Migration Operations

### ACCESS EXCLUSIVE

**Locked by:**
- Most `ALTER TABLE` variants
- `DROP TABLE`, `TRUNCATE`, `DROP INDEX`
- `VACUUM FULL`, `CLUSTER`, `REINDEX TABLE`
- `REFRESH MATERIALIZED VIEW` (non-concurrent)
- `LOCK TABLE` (no mode specified = ACCESS EXCLUSIVE)

**Blocks:** everything (all lock modes)

**Special case:** `ALTER TABLE ADD COLUMN` (nullable, no default, PG 11+) takes `ACCESS EXCLUSIVE` but:
- Only needs to wait for existing transactions to complete
- The granted lock duration is a metadata-only change — extremely fast
- After it releases, new transactions are unaffected

### SHARE UPDATE EXCLUSIVE

**Locked by:**
- `CREATE INDEX CONCURRENTLY`
- `DROP INDEX CONCURRENTLY`
- `VALIDATE CONSTRAINT`
- `ALTER TABLE ADD COLUMN` (with non-volatile DEFAULT, PG 11+)
- `ALTER TABLE ADD COLUMN` with a non-nullable default on PG 11+ (uses `SHARE UPDATE EXCLUSIVE` for the metadata change)
- `VACUUM` (without FULL)
- `ANALYZE`

**Blocks:** `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE`

**Does NOT block:** `ACCESS SHARE` (SELECT), `ROW SHARE` (SELECT FOR UPDATE), `ROW EXCLUSIVE` (INSERT/UPDATE/DELETE)

### SHARE ROW EXCLUSIVE

**Locked by:**
- `ALTER TABLE ADD FOREIGN KEY` (non-concurrent)
- `CREATE TRIGGER`

**Blocks:** Everything except `ACCESS SHARE` and `ROW SHARE`

**Note for FK operations:**
- `ADD FOREIGN KEY` takes `SHARE ROW EXCLUSIVE` on both the child table (with FK) AND the referenced table
- This blocks all writes on both tables for the duration
- The scan time depends on the size of the child table

### SHARE

**Locked by:**
- `CREATE INDEX` (non-concurrent)

**Blocks:** `ROW EXCLUSIVE` (INSERT/UPDATE/DELETE), `SHARE UPDATE EXCLUSIVE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE`

**Does NOT block:** `ACCESS SHARE` (SELECT), `ROW SHARE` (SELECT FOR UPDATE)

**Consequence:** Non-concurrent `CREATE INDEX` allows reads but blocks all writes (INSERT/UPDATE/DELETE) for the entire index build time.

## Row-Level Locks

Row-level locks do not conflict with table-level locks — they are orthogonal.

| Lock | Acquired By | Conflicts With |
|---|---|---|
| `FOR UPDATE` | `SELECT ... FOR UPDATE` | `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR KEY SHARE` on same row |
| `FOR NO KEY UPDATE` | `UPDATE`, `DELETE` | `FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR KEY SHARE` on same row |
| `FOR SHARE` | `SELECT ... FOR SHARE` | `FOR UPDATE` on same row |
| `FOR KEY SHARE` | `SELECT ... FOR KEY SHARE` | `FOR UPDATE`, `FOR NO KEY UPDATE` on same row |

## Deadlock Detection

PostgreSQL automatically detects deadlocks. When a deadlock is detected:

```
ERROR: deadlock detected
DETAIL: Process 123 waits for ShareLock on transaction 456; blocked by process 789.
Process 789 waits for ShareLock on transaction 123; blocked by process 456.
HINT: See server log for query details.
```

**Common deadlock scenarios in migrations:**

1. **Concurrent `ADD FOREIGN KEY`** on tables with circular references
2. **Migration + app code** that locks rows in different orders
3. **Two concurrent migrations** trying to `ALTER TABLE` different tables but one also has a dependent operation

**Prevention:**
- Run migrations from a single instance
- Lock tables in a consistent order
- Use `SET LOCAL lock_timeout` to fail fast on deadlocks too

## Quick Reference Card

### Migration Locking Decision Tree

```
Is the operation ACCESS EXCLUSIVE?
├── No → Is it SHARE or SHARE ROW EXCLUSIVE?
│   ├── Yes → Can it be done concurrently?
│   │   ├── CREATE INDEX → Use CREATE INDEX CONCURRENTLY
│   │   ├── ADD FK → Use NOT VALID + VALIDATE
│   │   └── Other → Evaluate if acceptable
│   └── No → Safe (SHARE UPDATE EXCLUSIVE or better)
└── Yes → Can it be avoided?
    ├── No → Add SET LOCAL lock_timeout before operation
    └── Yes → Use concurrent alternative
```

### Lock Duration vs Impact

```
┌─────────────────────────────────────────────────────────┐
│                    Lock Duration                         │
│               Brief              │     Long              │
├─────────────┬───────────────────┼───────────────────────┤
│ Blocking    │ Brief queue risk  │ Must avoid entirely   │
│             │ (lock_timeout)    │ (non-concurrent index)│
│             │                   │                       │
│ Non-blocking│ CREATE CONCURRENT │ VACUUM                │
│             │ VALIDATE          │ ANALYZE               │
└─────────────┴───────────────────┴───────────────────────┘
```
