# Database Schema Design

## 1. Purpose
This playbook establishes rules for database schema design, focusing on transactional integrity, relational consistency, and performance. Poor schema design leads to orphan records, data corruption, hard-to-maintain application code, and costly table scans. Following these guidelines ensures that database structures scale gracefully from initial prototyping to high-concurrency production environments.

---

## 2. Core Principles
* **Normalize by Default**: Design tables in Third Normal Form (3NF) to minimize redundancy. Only denormalize when profiling proves a performance bottleneck.
* **Enforce Referential Integrity**: Always define foreign key constraints with explicit referential actions (`ON DELETE RESTRICT` or `ON DELETE CASCADE`). Never trust application code to maintain database consistency.
* **Reject Nulls When Possible**: Mark columns as `NOT NULL` by default. Use default values (e.g., empty string `""` or `0`) where applicable, using nullable columns only when a value is truly optional or unknown.
* **Explicit Constraints**: Use database constraints (`CHECK`, `UNIQUE`, `EXCLUDE`) to maintain business rules directly at the storage level.

---

## 3. Decision Framework

### Polymorphic Association Strategy
When a table needs to relate to multiple different types of target entities (e.g., `Comment` belongs to either `Article` or `Video`).

```mermaid
graph TD
    A[Polymorphic Relationship Needs] --> B{How many target tables?}
    B -- Few & Stable (< 4) --> C[Exclusive Foreign Keys]
    B -- Many or Dynamic --> D{Is strict referential integrity needed?}
    D -- Yes --> E[Concrete Table Inheritance / Join Tables]
    D -- No --> F[Avoid this if possible or use Polymorphic ID + Type with Application Checks]
```

| Strategy | Implementation Details | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Exclusive Foreign Keys** | Separate nullable columns for each target table + a CHECK constraint ensuring exactly one is filled. | Full referential integrity, indexes work out-of-the-box. | Requires adding columns if new target tables are added. |
| **Join Tables** | A separate join table for each relationship type (e.g., `article_comment`, `video_comment`). | Highly normalized, clean table definitions. | Requires joins across multiple tables to retrieve list. |
| **Polymorphic ID & Type** | `parent_id` (UUID/bigint) and `parent_type` (varchar) without database foreign keys. | Highly flexible, easy to implement in ORMs. | No database-level referential integrity; prone to orphan records. |

---

## 4. Recommended Defaults

### Primary Keys
* For internal-only, high-write tables: Use `BIGINT GENERATED ALWAYS AS IDENTITY`.
* For customer-facing records or distributed services: Use `UUID` generated via UUIDv7 (for sequential clustering) or UUIDv4.

### Audit Logging Schema
Every mutable table must include these three tracking columns:
* `created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL`
* `updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL`
* `updated_by BIGINT REFERENCES staff_user(id) ON DELETE RESTRICT` (nullable if actions can be system-generated)

### Soft Delete Design
Instead of standard soft-deletes via a nullable `deleted_at` timestamp on active tables (which complicates unique constraints and indexes), use:
1. **Partial Unique Indexes**: If using `deleted_at`, write indexes like:
   ```sql
   CREATE UNIQUE INDEX user_email_active_idx ON "user" (email) WHERE (deleted_at IS NULL);
   ```
2. **Archive Tables** (For highly audited models): Move deleted rows out of the active table entirely into a `{table_name}_archive` table.

---

## 5. Tradeoffs

### Normalization vs. Denormalization
* **Normalized Schema (3NF)**:
  * *Pros*: Single source of truth, minimal storage footprint, fast write paths, zero data anomalies on updates.
  * *Cons*: Requires complex multi-table joins for read operations.
* **Denormalized Schema**:
  * *Pros*: Faster read query performance by eliminating joins.
  * *Cons*: Write path requires updates to multiple tables (high risk of data drift), increased storage space, and complex application logic to handle transaction boundaries.

---

## 6. Anti-Patterns
* **Polymorphic Fields Without Constraints**: Storing references to other tables using a text type column and an ID, which breaks database integrity guarantees.
* **Storing CSV or JSON Arrays for Relationships**: Storing a string like `"1,5,82"` to reference IDs instead of creating a proper many-to-many join table. This makes joins impossible and index operations useless.
* **Database-Generated UUIDv4 in High-Write Tables**: Generating UUIDv4 in the primary key on a large table. Since UUIDv4 is completely random, index insertion locations are random, leading to frequent B-tree page splits and degraded disk performance. Use UUIDv7 or `BIGINT` instead.

---

## 7. Scaling Considerations
* **Horizontal Partitioning**: Split tables containing history or event streams by time boundaries using Postgres native range partitioning. Keep current partitions in cache.
* **Table/Index Bloat Management**: Highly updated tables suffer from Postgres MVCC write amplification. Tune autovacuum settings specifically for these tables.
* **Decoupling Heavy Read Columns**: If a table has columns that are rarely read but large (e.g., raw text content), move them to a secondary table (`article_content` linked via 1:1 to `article`) to keep the primary table size small and fitting entirely in the OS cache.

---

## 8. Production Checklist
- [ ] Every table has a primary key defined.
- [ ] Foreign keys have explicit delete strategies (`ON DELETE CASCADE` or `ON DELETE RESTRICT`).
- [ ] Columns representing currency store values as integer cents (`BIGINT`) rather than floating-point numbers (`FLOAT`/`REAL`).
- [ ] No `NULL` columns are used where empty strings or logical default values apply.
- [ ] Unique constraints are verified to account for soft-deletes (e.g., using partial unique indexes).

---

## 9. Real-World Examples

### SaaS Schema Layout with Relational Integrity
This schema shows standard conventions for multi-tenant SaaS structures: a `tenant`, a `user` with polymorphic contact records (Exclusive Foreign Keys), and an audit structure.

```sql
-- Create Tenant Table
CREATE TABLE tenant (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    domain VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Create User Table
CREATE TABLE "user" (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenant(id) ON DELETE RESTRICT,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    deleted_at TIMESTAMPTZ, -- Soft delete column
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    CONSTRAINT user_email_format CHECK (email ~* '^[A-Za-z0-9._%-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,4}$')
);

-- Partial Unique Index to ensure unique emails ONLY for active users per tenant
CREATE UNIQUE INDEX user_email_tenant_active_idx 
ON "user" (tenant_id, email) 
WHERE (deleted_at IS NULL);

-- Polymorphic Example: Exclusive Foreign Key pattern for Notifications
CREATE TABLE notification_target (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    target_type VARCHAR(20) NOT NULL CHECK (target_type IN ('USER', 'TENANT')),
    
    -- Exclusive Foreign Key references
    user_id BIGINT REFERENCES "user"(id) ON DELETE CASCADE,
    tenant_id BIGINT REFERENCES tenant(id) ON DELETE CASCADE,
    
    -- Ensure exactly one target type is set and the matching ID is filled
    CONSTRAINT check_exclusive_target CHECK (
        (target_type = 'USER' AND user_id IS NOT NULL AND tenant_id IS NULL) OR
        (target_type = 'TENANT' AND tenant_id IS NOT NULL AND user_id IS NULL)
    )
);

-- Transaction/Audit Log Table
CREATE TABLE audit_log (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenant(id) ON DELETE CASCADE,
    actor_id BIGINT REFERENCES "user"(id) ON DELETE SET NULL,
    action_name VARCHAR(100) NOT NULL,
    entity_type VARCHAR(50) NOT NULL,
    entity_id BIGINT NOT NULL,
    old_values JSONB DEFAULT '{}'::jsonb NOT NULL,
    new_values JSONB DEFAULT '{}'::jsonb NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL
);

CREATE INDEX audit_log_search_idx ON audit_log (tenant_id, entity_type, entity_id);
```

### TypeScript Matching Interface (Modular Monolith)
Use TypeScript to map this schema cleanly in your application:

```typescript
export interface Tenant {
  id: string; // mapped from BIGINT to string in JS/TS to prevent precision loss
  name: string;
  domain: string;
  createdAt: Date;
}

export interface User {
  id: string;
  tenantId: string;
  email: string;
  passwordHash: string;
  firstName: string;
  lastName: string;
  deletedAt: Date | null;
  createdAt: Date;
}

export type NotificationTargetType = 'USER' | 'TENANT';

export interface NotificationTarget {
  id: string;
  targetType: NotificationTargetType;
  userId: string | null;
  tenantId: string | null;
}

export interface AuditLog {
  id: string;
  tenantId: string;
  actorId: string | null;
  actionName: string;
  entityType: string;
  entityId: string;
  oldValues: Record<string, any>;
  newValues: Record<string, any>;
  createdAt: Date;
}
```
