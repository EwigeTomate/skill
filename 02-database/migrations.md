# Database Migrations

## 1. Purpose
Database migrations manage schema updates over the lifecycle of an application. Poor migration practices cause extended production outages, table lock escalation, data corruption, and deployment failures. This playbook defines the principles and strategies for executing database migrations with zero downtime, maintaining compatibility between application code and database schemas.

---

## 2. Core Principles
* **Backward Compatibility First**: Every schema change must be backward-compatible with the immediately preceding version of the application code. This allows for blue-green deployments and safe rollback plans.
* **Separation of Concerns**: Never execute schema changes and application code updates in a single step if they depend on each other. Deploy schema changes, verify stability, and then deploy code changes.
* **Aggressive Timeouts**: Never run migrations without setting strict `lock_timeout` and `statement_timeout` parameters. Avoid letting a migration block the database connection pool.
* **Zero Locking**: Avoid operations that acquire an `ACCESS EXCLUSIVE` lock on heavily queried tables for extended periods.

---

## 3. Decision Framework

### Safe vs. Unsafe Migration Operations

| Operation | Postgres Lock Level | Downtime Risk | Safe Implementation Path |
| :--- | :--- | :--- | :--- |
| **Add Column (Nullable)** | `SHARE UPDATE EXCLUSIVE` | Low | Safe in Postgres 11+. |
| **Add Column (NOT NULL with default)** | `ACCESS EXCLUSIVE` | Medium/High | Safe in Postgres 11+ (metadata-only update). In Postgres 10 or below, requires nullable add -> backfill -> add constraint. |
| **Rename Column** | `ACCESS EXCLUSIVE` | Critical | **Never rename directly**. Use: 1. Add new column, 2. Dual-write via trigger/code, 3. Backfill, 4. Point code to new, 5. Drop old column. |
| **Drop Column** | `ACCESS EXCLUSIVE` | High | 1. Ignore column in code, 2. Make nullable, 3. Drop column or mark as unused. |
| **Add Unique Constraint** | `ACCESS EXCLUSIVE` | High | Create index using `CREATE INDEX CONCURRENTLY`, then add unique constraint using that index. |
| **Add Foreign Key** | `SHARE ROW EXCLUSIVE` | High | Add constraint using `NOT VALID`, then validate it later using `VALIDATE CONSTRAINT` (which does not block writes). |

---

## 4. Recommended Defaults

### Safe Migration Header Settings
Every migration script must configure timeouts at the start of the transaction:
```sql
-- Set local transaction configurations
SET LOCAL lock_timeout = '2s';       -- Give up if table lock cannot be acquired in 2s
SET LOCAL statement_timeout = '10s'; -- Terminate query if execution takes longer than 10s
```

### Migration Engine Recommendation
* **Node.js/TypeScript**: Use **Drizzle Migrator** or **Knex.js** for migration management, but write raw SQL for DDL changes to maintain total control over execution.
* **File Naming Convention**: Use UTC timestamps in the filename rather than incremental integers to prevent merge conflicts in collaborative teams.
  * *Format*: `YYYYMMDDHHMMSS_description.sql` (e.g., `20260615160000_add_user_status.sql`).

---

## 5. Tradeoffs

### Startup Run Migrations vs. Pipeline Run Migrations
* **Automatic Migrations on Startup** (e.g., ORM auto-migrate on boot):
  * *Pros*: Simple, fast in local development and single-container deployments.
  * *Cons*: If multiple application instances start concurrently (horizontal scaling), they will race for schema locks, causing startup crashes or deadlocks.
* **Orchestrated CD Pipeline Execution** (Recommended Default):
  * *Pros*: Guaranteed single runner execution, clean failure handling before code rolls out, environment separation.
  * *Cons*: Requires deployment orchestrator configuration (e.g., running a migration task/job before upgrading service containers).

---

## 6. Anti-Patterns
* **Adding a Column with a Dynamic Default directly to a Large Table**:
  * *Bad*: `ALTER TABLE orders ADD COLUMN calculated_tax NUMERIC DEFAULT compute_tax(subtotal);` (Locks table and computes value for every row before releasing lock).
* **Adding `NOT NULL` Constraints to Large Tables Directly**:
  * *Bad*: `ALTER TABLE user ALTER COLUMN phone SET NOT NULL;` (Requires a full table scan under an `ACCESS EXCLUSIVE` lock to check existing values).
* **Running DDL and DML in the Same Transaction**: Mixing DDL changes with large data backfills. If the backfill takes 5 minutes, all DDL locks are held for 5 minutes, blocking all application traffic.

---

## 7. Scaling Considerations

### I. Batched Data Backfills
When applying migrations that update millions of rows (e.g., populating a new column, modifying data formats, or cleaning up records), never run a single large `UPDATE` statement. Doing so will lock the entire table, saturate the Write-Ahead Log (WAL), cause replica lag, and block user requests. Instead, utilize batched data transformations:

* **Use Primary Key Cursor-Based Pagination**: Avoid `OFFSET` for pagination as it becomes progressively slower. Use index-based filtering (e.g., `WHERE id > last_seen_id LIMIT 1000`).
* **Sane Batch Sizes & Throttling**: Batch size should usually be between 1,000 and 10,000 rows depending on row size. Introduce a brief sleep interval (e.g., 50ms - 200ms) between batches to allow other application queries to be processed.
* **Avoid Long-Running Transactions**: Commit after every batch to release locks immediately.
* **Disable Triggers if Safe**: If the update does not require firing triggers (like audit logging or caching updates), consider disabling triggers temporarily for the backfill script to improve performance.

### II. Lock Queue Avoidance
In PostgreSQL, any DDL migration request that is queued waiting for an `ACCESS EXCLUSIVE` lock will block all incoming queries on that table (including read queries like `SELECT`) even before the lock is actually acquired. 
* Always set a low `lock_timeout` (e.g., `2s`).
* If the migration fails to acquire the lock, yield immediately and retry during low-traffic windows instead of piling up a queue that stalls application traffic.

---

## 8. Production Checklist
- [ ] Every DDL migration specifies `lock_timeout` and `statement_timeout`.
- [ ] Index updates use `CONCURRENTLY`.
- [ ] Large data backfills are decoupled from the schema migration and batched.
- [ ] A rollback script has been written, tested, and validated in staging.
- [ ] Foreign keys are added with `NOT VALID` and verified in a secondary step using `VALIDATE CONSTRAINT`.

---

## 9. Real-World Examples

### Step-by-Step Example: Zero-Downtime Safe Column Rename
Rename column `organization_domain` to `domain` in table `tenant`.

#### Phase 1: Create New Column and Write to Both
Migration file: `20260615160001_rename_domain_phase_1.sql`
```sql
SET statement_timeout = 5000;
SET lock_timeout = 2000;

-- 1. Create the new column as nullable
ALTER TABLE tenant ADD COLUMN domain VARCHAR(255);

-- 2. Create trigger to write updates to both columns (dual-write)
CREATE OR REPLACE FUNCTION sync_tenant_domain()
RETURNS TRIGGER AS $$
BEGIN
    NEW.domain = NEW.organization_domain;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER sync_tenant_domain_trigger
    BEFORE INSERT OR UPDATE ON tenant
    FOR EACH ROW
    EXECUTE FUNCTION sync_tenant_domain();
```

#### Phase 2: Backfill Existing Rows in Batches
Run this as a background job or CLI script, NOT in the DDL migration transaction:
```javascript
// Node.js Batched Backfill Script
import { Client } from 'pg';

async function backfill() {
  const client = new Client({ connectionString: process.env.DATABASE_URL });
  await client.connect();
  
  let lastId = 0;
  const batchSize = 1000;
  
  while (true) {
    // Select batch and update using single transactional updates to prevent lock duration
    const result = await client.query(
      'UPDATE tenant SET domain = organization_domain WHERE id > $1 AND domain IS NULL LIMIT $2 RETURNING id',
      [lastId, batchSize]
    );
    
    if (result.rowCount === 0) {
      break;
    }
    
    // Set cursor to the maximum ID processed in this batch
    lastId = Math.max(...result.rows.map(r => Number(r.id)));
    console.log(`Successfully backfilled up to tenant ID: ${lastId}`);
    
    // Throttle queries to let pgBouncer client queries pass through
    await new Promise(resolve => setTimeout(resolve, 100));
  }
  
  await client.end();
}
```

```sql
-- Alternative: PostgreSQL Native PL/pgSQL Batched Backfill (Procedure)
-- Run this directly inside psql or admin tool. Using COMMIT inside 
-- a procedure releases locks and flushes WAL after each batch.
CREATE OR REPLACE PROCEDURE backfill_tenant_domain(batch_size INT) AS $$
DECLARE
    last_id BIGINT := 0;
    updated_rows INT;
BEGIN
    LOOP
        -- Perform batched update using a subquery to utilize PK index
        UPDATE tenant
        SET domain = organization_domain
        WHERE id IN (
            SELECT id FROM tenant
            WHERE id > last_id AND domain IS NULL
            ORDER BY id ASC
            LIMIT batch_size
        );
        
        GET DIAGNOSTICS updated_rows = ROW_COUNT;
        
        IF updated_rows = 0 THEN
            EXIT;
        END IF;
        
        -- Commit transaction of the current batch immediately to release locks
        COMMIT;
        
        -- Get the next cursor
        SELECT MAX(id) INTO last_id FROM (
            SELECT id FROM tenant
            WHERE id > last_id
            ORDER BY id ASC
            LIMIT batch_size
        ) sub;
        
        RAISE NOTICE 'Backfilled batch up to tenant ID: %', last_id;
        
        -- Throttle query block to yield execution time to application queries
        PERFORM pg_sleep(0.1); 
    END LOOP;
END;
$$ LANGUAGE plpgsql;

-- Trigger the backfill execution
CALL backfill_tenant_domain(1000);
-- Clean up
DROP PROCEDURE backfill_tenant_domain(INT);
```

#### Phase 3: Finalize, Switch Code, and Cleanup
Once application code is deployed to read/write `domain` instead of `organization_domain`:
Migration file: `20260615160002_rename_domain_phase_3.sql`
```sql
SET statement_timeout = 5000;
SET lock_timeout = 2000;

-- Drop synchronization trigger and function
DROP TRIGGER IF EXISTS sync_tenant_domain_trigger ON tenant;
DROP FUNCTION IF EXISTS sync_tenant_domain();

-- Set NOT NULL validation on new column now that all rows are backfilled
ALTER TABLE tenant ALTER COLUMN domain SET NOT NULL;

-- Safe removal of old column (Wait to run this until stability is verified over days)
ALTER TABLE tenant DROP COLUMN organization_domain;
```
