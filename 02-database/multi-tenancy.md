# Database Multi-Tenancy

## 1. Purpose
Multi-tenancy defines how an application isolates data belonging to different customer organizations (tenants). Inadequate multi-tenancy design leads to cross-tenant data leaks (the ultimate security failure), resource starvation (noisy neighbors), and operational bottlenecks as the customer base scales. This playbook outlines how to structure data isolation securely, efficiently, and with minimal performance overhead.

---

## 2. Core Principles
* **Enforced Isolation**: Data isolation must be enforced at the lowest level possible (database layer or framework wrapper) to prevent developer copy-paste errors from leaking data.
* **Deterministic Resolution**: Determine the tenant context early in the request lifecycle (e.g., DNS subdomain, API key, JWT claims) and propagate it safely through all call stacks.
* **Fair Resource Allocation**: Prevent any single tenant from saturating the database CPU, connection pool, or memory (noisy neighbor management).
* **Zero-Downtime Tenant Migrations**: Design schemas so high-value tenants can be isolated or moved to dedicated database instances without altering application logic.

---

## 3. Decision Framework

### Multi-Tenancy Models

```mermaid
graph TD
    A[Choose Multi-Tenancy Model] --> B{What are the isolation and regulatory requirements?}
    B -- Hard Isolation Required / High Budget --> C[Database-per-Tenant]
    B -- Medium Isolation / Complex Schema Migration --> D[Schema-per-Tenant]
    B -- Cost Efficiency / Rapid Scale / Shared Pool --> E[Shared Database with Row-Level Security]
```

| Metric | Database-per-Tenant | Schema-per-Tenant | Shared Database (Row-Level / tenant_id) |
| :--- | :--- | :--- | :--- |
| **Data Isolation** | Complete (physical or logical DB boundary) | High (isolated namespace inside one DB) | Logical (shared tables, filtered queries) |
| **Infrastructure Cost** | High (idle resources per instance) | Medium (shared database instance resources) | Low (optimal utilization of resources) |
| **Schema Migrations** | Complex (run DDL across $N$ databases) | Complex (run DDL across $N$ schemas) | Simple (run single migration once) |
| **Max Scale Limits** | High (easily distributed across clusters) | Medium (limited by Postgres table/schema metadata counts) | High (scalable via sharding keys) |

---

## 4. Recommended Defaults
* **Default Architecture**: **Shared Database with Column-level Tenant ID + Row-Level Security (RLS)** in PostgreSQL. This provides the ideal blend of cost efficiency, easy migrations, and hard logical security.
* **Tenant Context Resolution**: Resolve tenant ID via the API gateway or authentication middleware utilizing signed JWT tokens (`tenant_id` claim) or subdomain mapping.
* **Application DB Access**: Use a dedicated application session variable (`SET LOCAL app.current_tenant_id = '...'`) within each transaction block to inform Postgres RLS policies of the active tenant context.

---

## 5. Tradeoffs

### Shared Database RLS vs. Application-Level Query Wrappers
* **PostgreSQL Row-Level Security (RLS)**:
  * *Pros*: Hard security constraint built directly into database tables. Prevents leakage even if the application developer runs a raw, unfiltered SQL query.
  * *Cons*: Adds a query planner overhead (Postgres must rewrite plans to append filter clauses). Prevents sharing cached query plans efficiently across tenants.
* **Application Query Wrappers** (e.g., ORM hooks appending `.where('tenant_id', tenantId)`):
  * *Pros*: Faster query execution since query structures are kept simple. Easy to test and mock.
  * *Cons*: Relying on application code. A single missing where clause inside a raw query or complex join results in data leakage.

---

## 6. Anti-Patterns
* **Dynamic Connection Strings Per-Tenant in Node.js**: Creating a new Postgres connection pool dynamically for every request based on the tenant's connection string. This results in connection pool exhaustion, memory leaks, and massive connection handshake latencies.
* **Dynamic Table Creation**: Creating tables named `orders_tenant_1`, `orders_tenant_2` dynamically. This is a maintenance nightmare, prevents indexing consistency, and leads to system catalog failure as the table count climbs.
* **Relying on Client-Side Tenant IDs**: Trusting a client-supplied tenant ID parameter in headers without validating that the authenticated user actually has authorization to access that tenant.

---

## 7. Scaling Considerations
* **Noisy Neighbor Isolation**: When a tenant grows too large, isolate their database calls. In the RLS shared-database model, designate a column for routing so the application connection pool can redirect the request to a separate physical database replica or instance.
* **Indexes and Sharding**: Include `tenant_id` as the leading column in composite indexes to ensure queries scan only that tenant's subset of the index pages.
* **Tenant-Aware Rate Limiting**: Implement Redis rate limiting configured on `tenant_id` to block API requests if a single tenant exceeds safe capacity parameters.

---

## 8. Production Checklist
- [ ] Every multi-tenant table has a `tenant_id` column with a foreign key constraint to the `tenant` table.
- [ ] Row-Level Security (RLS) is enabled on all tenant-specific tables.
- [ ] No database operations can bypass RLS unless explicitly executed by an admin role.
- [ ] Application middleware enforces verification of `tenant_id` in the authenticated user's JWT claims.
- [ ] Tenant-specific query rate limits are set in Redis.

---

## 9. Real-World Examples

### 1. PostgreSQL Row-Level Security (RLS) Schema Configuration
Configure Postgres to enforce tenant isolation at the database layer using local session variables:

```sql
-- Create Tenant and Table Structures
CREATE TABLE tenant (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL
);

CREATE TABLE customer_invoice (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id UUID NOT NULL REFERENCES tenant(id) ON DELETE RESTRICT,
    invoice_number VARCHAR(50) NOT NULL,
    amount_cents BIGINT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- Enable Row-Level Security on the tenant-specific table
ALTER TABLE customer_invoice ENABLE ROW LEVEL SECURITY;

-- Create Policy enforcing access based on the custom setting 'app.current_tenant_id'
-- Use NULLIF to ensure empty settings fail closed
CREATE POLICY tenant_isolation_policy ON customer_invoice
    FOR ALL
    USING (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid);
```

### 2. Node.js/TypeScript Connection Wrapper with RLS Propagation
A helper service to execute transactional queries safely while setting the tenant context in a session variable.

```typescript
import { Pool, PoolClient } from 'pg';

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 20
});

/**
 * Runs db operations inside a transaction block with Row-Level Security applied.
 */
export async function runInTenantTransaction<T>(
  tenantId: string,
  callback: (client: PoolClient) => Promise<T>
): Promise<T> {
  const client = await pool.connect();
  
  try {
    await client.query('BEGIN');
    
    // Set tenant context for this transaction session
    // This value is checked by Postgres row-level security policy
    // We sanitize tenantId using SQL parameters
    await client.query('SELECT set_config($1, $2, true)', ['app.current_tenant_id', tenantId]);
    
    const result = await callback(client);
    
    await client.query('COMMIT');
    return result;
  } catch (error) {
    await client.query('ROLLBACK');
    throw error;
  } finally {
    client.release();
  }
}

// Example usage inside an Express Controller:
// app.get('/invoices', async (req, res) => {
//   const tenantId = req.user.tenantId; // Set by JWT auth middleware
//   try {
//     const invoices = await runInTenantTransaction(tenantId, async (client) => {
//       // Developers can safely query without explicitly adding "WHERE tenant_id = ..."
//       // because Postgres RLS automatically filters rows.
//       const result = await client.query('SELECT * FROM customer_invoice');
//       return result.rows;
//     });
//     res.json(invoices);
//   } catch (err) {
//     res.status(500).json({ error: 'Database operation failed' });
//   }
// });
```
