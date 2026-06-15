# PostgreSQL Standards

## 1. Purpose
This playbook defines the standards for PostgreSQL database administration, connection management, schema design, and operational defaults. Implementing these standards ensures predictable query performance, transactional integrity, and scalable operation under load, preventing common production pitfalls such as connection exhaustion, slow serialization, and schema inconsistency.

---

## 2. Core Principles
* **Strict Schema Integrity**: Use foreign keys, check constraints, and strict data types to enforce business rules at the database level. Do not delegate core consistency rules solely to application code.
* **Connection Discipline**: Keep database connections short-lived. Always use connection pooling (both application-side and proxy-side like pgBouncer) to prevent connection spikes from degrading database performance.
* **Explicit Querying**: Avoid `SELECT *`. Always query the exact columns required by the application. This reduces network serialization costs and allows Postgres to leverage index-only scans.
* **UTC Everywhere**: All timestamps must be stored in UTC using `TIMESTAMP WITH TIME ZONE` (`timestamptz`). Never use timezone-naive timestamps.

---

## 3. Decision Framework

### Choosing Primary Key Types
```mermaid
graph TD
    A[Choose Primary Key Type] --> B{Will the table have high insert volume?}
    B -- Yes --> C{Is security/id obfuscation required?}
    B -- No --> D[Use BIGINT GENERATED ALWAYS AS IDENTITY]
    C -- Yes --> E[Use UUIDv4 or UUIDv7]
    C -- No --> D
```

| Decision Metric | BIGINT IDENTITY | UUIDv4 / UUIDv7 |
| :--- | :--- | :--- |
| **Storage Size** | 8 bytes | 16 bytes |
| **Write Locality** | Sequential, prevents index fragmentation | Random (UUIDv4) - degrades cache; sequential (UUIDv7) - good locality |
| **ID Obfuscation** | Exposed, sequential (insecure for public URLs) | Obfuscated, secure |
| **Distributed Gen** | Requires database sequence coordination | Can be safely generated in the client |

### JSONB vs. Relational Schema
* **Use Relational Schema (Structured Columns)** if the attributes are queried frequently, used in foreign key relationships, or have strict validation constraints.
* **Use JSONB** only for storing unstructured payload data (e.g., webhook history, audit logs, or user settings with highly dynamic schemas) that do not require transactional isolation between fields.

---

## 4. Recommended Defaults

### Server Configurations (16GB RAM Instance Template)
Configure these defaults in `postgresql.conf` for a production database:
```ini
# Memory Configuration
shared_buffers = 4GB                  # 25% of total RAM
work_mem = 64MB                       # Memory per-query operation (sorting/joins)
maintenance_work_mem = 512MB          # Memory for DDL and index builds
effective_cache_size = 12GB           # 75% of total RAM

# Write-Ahead Log (WAL) Optimization
wal_buffers = 16MB                    # Auto-tuned but set explicitly
checkpoint_completion_target = 0.9    # Spread writes over 90% of checkpoint interval
max_wal_size = 16GB
min_wal_size = 1GB

# Query Planner Settings
random_page_cost = 1.1                # Assumes SSD storage (default is 4.0 for HDD)
effective_io_concurrency = 200        # Assumes SSD storage
```

### Naming Conventions
* **Tables and Columns**: Always use `snake_case` and lowercase. Use singular names for tables (e.g., `user` instead of `users`, `invoice` instead of `invoices`).
* **Foreign Keys**: Reference column format: `{table_name}_id` (e.g., `user_id`).
* **Indexes**: `{table_name}_{column_name(s)}_{type}_idx` (e.g., `user_email_btree_idx`).

---

## 5. Tradeoffs

### Connection Pooling: Session Mode vs. Transaction Mode
When configuring pgBouncer:
* **Session Mode**:
  * *Pros*: Supports temporary tables, prepared statements (without workarounds), and session-level settings.
  * *Cons*: Limits maximum concurrent application clients to the exact number of backend database connections.
* **Transaction Mode** (Recommended Default):
  * *Pros*: Can scale to tens of thousands of client connections using a small pool of database connections (e.g., 50 db connections servicing 5,000 client requests).
  * *Cons*: Prepared statements require client-side fallback (or pgBouncer configuration of `track_extra_parameters`), and `LISTEN`/`NOTIFY` is not supported on shared connections.

---

## 6. Anti-Patterns
* **Using `SERIAL` Instead of `IDENTITY`**: `SERIAL` creates a sequence owned by the table, which can easily lose synchronization during migrations or backup/restore sequences.
  * *Bad*: `id SERIAL PRIMARY KEY`
  * *Good*: `id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY`
* **Using timezone-naive `timestamp`**: Storing dates without a timezone timezone-shifts data depending on the server instance locale.
  * *Bad*: `created_at TIMESTAMP WITHOUT TIME ZONE`
  * *Good*: `created_at TIMESTAMPTZ`
* **Querying with `SELECT *`**: Fetches unused columns, degrades network performance, and blocks database query optimizations.
  * *Bad*: `SELECT * FROM invoice WHERE id = 123;`
  * *Good*: `SELECT id, invoice_number, total_amount_cents FROM invoice WHERE id = 123;`

---

## 7. Scaling Considerations
* **Connection Count limits**: Postgres spawns a process per connection. Limit application pool sizes. Rule of thumb formula:
  $$\text{Max Connections} = \frac{2 \times \text{CPU Cores}}{\text{Spindle/SSD Speed}} + \text{IO Concurrency}$$
* **Read-Replica Routing**: Move intensive read operations (e.g., analytics reports, exports) to a read-replica pool while executing mutative writes on the primary node.
* **Horizontal Partitioning**: For tables exceeding 100M rows or 100GB in size, implement declarative table partitioning based on a partition key (e.g., date ranges for event log tables).

---

## 8. Production Checklist
- [ ] Timezone is explicitly set to `UTC` on the server and client connections.
- [ ] pgBouncer is configured in `transaction` mode for client-facing pools.
- [ ] Application connection pool size is capped at $1.5 \times \text{number of pgBouncer transaction limits}$.
- [ ] Row-level locking operations (`SELECT ... FOR UPDATE`) specify `NOWAIT` or `SKIP LOCKED` to prevent application thread starvation.
- [ ] Slow query logging is enabled with `log_min_duration_statement = 250` (log queries slower than 250ms).

---

## 9. Real-World Examples

### Production Schema Definition
This script defines a standard user account table utilizing standard identity types, constraints, indexes, and timezone handling.

```sql
-- Enable necessary extensions safely
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Define standard table structure
CREATE TABLE IF NOT EXISTS tenant_account (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    public_id UUID DEFAULT gen_random_uuid() NOT NULL,
    organization_name VARCHAR(255) NOT NULL,
    billing_email VARCHAR(255) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    settings JSONB DEFAULT '{}'::jsonb NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL,
    
    -- Enforce standard email format check constraint
    CONSTRAINT email_format_check CHECK (billing_email ~* '^[A-Za-z0-9._%-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,4}$')
);

-- Index creation with explicit naming
CREATE UNIQUE INDEX tenant_account_public_id_btree_idx ON tenant_account (public_id);
CREATE UNIQUE INDEX tenant_account_billing_email_btree_idx ON tenant_account (billing_email);
CREATE INDEX tenant_account_settings_gin_idx ON tenant_account USING gin (settings);

-- Auto-update updated_at timestamp trigger function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER tenant_account_updated_at_trigger
    BEFORE UPDATE ON tenant_account
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### pgBouncer Configuration (`pgbouncer.ini`)
```ini
[databases]
# Map application requests to the target physical database
production_db = host=127.0.0.1 port=5432 dbname=prod_db auth_user=postgres

[pgbouncer]
logfile = /var/log/postgresql/pgbouncer.log
pidfile = /var/run/postgresql/pgbouncer.pid
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = md5
auth_file = /etc/pgbouncer/userlist.txt

# Connection Pool Settings
pool_mode = transaction
max_client_conn = 10000
default_pool_size = 50
min_pool_size = 10
reserve_pool_size = 5
reserve_pool_timeout = 5
max_db_connections = 100
```
