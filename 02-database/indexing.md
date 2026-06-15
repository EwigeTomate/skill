# Database Indexing

## 1. Purpose
Indexes are specialized data structures that enable the PostgreSQL query planner to locate records rapidly without scanning the entire table. Incorrect indexing strategies lead to slow read queries, bloated database storage, CPU spikes, and severe write path degradation. This playbook defines how to choose, create, and maintain indexes to support high-performance application queries.

---

## 2. Core Principles
* **Index for Specific Queries**: Do not index columns speculative. Build indexes only to optimize specific, high-frequency, or slow queries identified via execution plans (`EXPLAIN ANALYZE`).
* **Keep Indexes in RAM**: Ensure index sizes fit within the database's available RAM (`shared_buffers` / OS cache). If an index spills to disk, read performance drops by orders of magnitude.
* **Understand the Write Cost**: Every index on a table adds a write penalty to `INSERT`, `UPDATE`, and `DELETE` operations. Limit the number of indexes on highly mutable tables.
* **Leverage Index-Only Scans**: Structure queries and indexes so Postgres can retrieve results entirely from the index page without looking up the table row page.

---

## 3. Decision Framework

### Choosing the Correct Index Type
```mermaid
graph TD
    A[Query Filter Column Type] --> B{What is the column type/structure?}
    B -- Standard (Scalar, Text, Date) --> C{Is the table very large (>50GB) and sorted chronologically?}
    C -- Yes --> D[BRIN Index]
    C -- No --> E[B-Tree Index]
    B -- Multi-valued (JSONB, Array, TSVector) --> F[GIN Index]
    B -- Geometric / Range / Network --> G[GiST Index]
```

| Index Type | Typical Use Cases | Key Characteristics |
| :--- | :--- | :--- |
| **B-Tree** | Default index. Equality (`=`) and range queries (`<`, `>=`, `BETWEEN`). | Balanced tree. High performance for unique or high-cardinality searches. |
| **GIN (Generalized Inverted Index)** | Composite items (Arrays, JSONB documents, full-text search). | Maps components (e.g., JSON keys/values) to row IDs. High write overhead. |
| **BRIN (Block Range Index)** | Very large tables ordered physically (e.g., timestamp log tables). | Stores min/max values per range of pages. Extremely small footprint. |
| **GiST (Generalized Search Tree)** | Range overlaps, geometric points, geographic coordinates. | Useful for spatial queries (PostGIS) or interval data types. |

### Composite Index Ordering Rule (The ESR Rule)
When creating a multi-column index, place the columns in this order:
1. **E**quality: Columns queried with exact matches (`column = value`).
2. **S**ort: Columns used in `ORDER BY`.
3. **R**ange: Columns queried with inequalities (`column > value` or `LIKE`).

---

## 4. Recommended Defaults
* **Default Type**: Use B-Tree for standard scalar columns.
* **Max Indexes per Table**: Cap total indexes at **5 to 7** per table. If you need more, re-examine the schema design.
* **Soft Deletes**: Always use partial indexes that exclude soft-deleted rows:
  ```sql
  CREATE INDEX idx_active_users ON "user" (tenant_id) WHERE (deleted_at IS NULL);
  ```
* **Foreign Keys**: Always create an index on foreign key columns. Postgres does not automatically index foreign keys, which causes severe performance bottlenecks during parent record updates or deletes.

---

## 5. Tradeoffs

### Covering Indexes (`INCLUDE`) vs. Standard B-Tree Indexes
Suppose a query runs: `SELECT name, email FROM user WHERE email = 'test@example.com';`
* **Standard B-Tree Index on `(email)`**:
  * *Pros*: Small index size.
  * *Cons*: Postgres must perform a "Heap Fetch" to look up the `name` column in the physical table row.
* **Covering Index `(email) INCLUDE (name)`**:
  * *Pros*: Achieves an **Index-Only Scan**. The query is answered entirely from the index structure. No heap fetch required.
  * *Cons*: The index file is larger because it stores the payload (`name`) in the leaf nodes. Write performance on the `name` column suffers slightly.

---

## 6. Anti-Patterns
* **Indexing Low Cardinality Columns**: Indexing a boolean field (e.g., `is_active`) on its own. B-Tree indexes are ineffective when scanning values that match large percentages of the table (e.g., 50%+). Postgres will skip the index and perform a full table scan anyway.
* **Redundant Index Prefixes**: Creating an index on `(last_name, first_name)` and a separate index on `(last_name)`. The second index is completely redundant as the B-Tree can search on the left-most prefix of a composite index.
* **Unused GIN Indexes**: Overusing GIN indexes on entire JSONB columns instead of targeting specific keys. This severely degrades write operations.

---

## 7. Scaling Considerations
* **Non-Blocking Index Creation**: Never create indexes on a production system without the `CONCURRENTLY` keyword. Creating a standard index locks the table against writes.
  * *Bad*: `CREATE INDEX idx_user_email ON "user" (email);`
  * *Good*: `CREATE INDEX CONCURRENTLY idx_user_email ON "user" (email);`
* **Reindexing**: Highly active tables generate "dead index pages" over time (bloat). Schedule regular `REINDEX CONCURRENTLY` executions during off-peak hours.
* **Monitoring Index Usage**: Query system catalogs to identify and drop unused indexes that slow down write queries.

---

## 8. Production Checklist
- [ ] All production indexes are created using `CREATE INDEX CONCURRENTLY`.
- [ ] Foreign keys have matching indexes to prevent lock escalations during updates.
- [ ] Multi-column indexes follow the ESR (Equality, Sort, Range) order.
- [ ] Partial indexes are defined for queries that filter on common constants (e.g., `is_active = true` or `deleted_at IS NULL`).
- [ ] GIN indexes on JSONB fields are limited to targeted keys, or path ops indexes are used to save space.

---

## 9. Real-World Examples

### 1. Composite B-Tree Index (ESR Pattern)
Optimize this query:
```sql
SELECT id, status, created_at 
FROM order_item 
WHERE tenant_id = 42 
  AND status = 'PENDING' 
ORDER BY created_at DESC 
LIMIT 50;
```
Index:
```sql
CREATE INDEX CONCURRENTLY order_item_query_idx 
ON order_item (tenant_id, status, created_at DESC);
```

### 2. GIN Index on JSONB for Dynamic Attributes
Optimize searches inside user-defined properties stored in a JSONB settings column:
```sql
-- Target specific keys inside JSONB using jsonb_path_ops to minimize index size
CREATE INDEX CONCURRENTLY tenant_settings_gin_idx 
ON tenant_account USING gin (settings jsonb_path_ops);
```

### 3. Partial B-Tree Index for Soft Deletes
Optimize active token lookups while skipping expired/deleted tokens:
```sql
CREATE UNIQUE INDEX CONCURRENTLY session_token_active_idx 
ON session_token (token_hash) 
WHERE (expires_at > CURRENT_TIMESTAMP AND deleted_at IS NULL);
```

### 4. Admin Query: Find Unused and Redundant Indexes
Run this query to locate indexes that consume write CPU and storage but are never used:
```sql
SELECT
    schemaname || '.' || relname AS table_name,
    indexrelname AS index_name,
    pg_size_pretty(pg_relation_size(i.indexrelid)) AS index_size,
    idx_scan AS index_scans
FROM
    pg_stat_user_indexes ui
JOIN
    pg_index i ON ui.indexrelid = i.indexrelid
WHERE
    idx_scan = 0
    AND NOT indisunique -- Do not drop unique constraints
    AND NOT EXISTS (
        -- Exclude primary keys
        SELECT 1 
        FROM pg_constraint c 
        WHERE c.conindid = ui.indexrelid
    )
ORDER BY
    pg_relation_size(i.indexrelid) DESC;
```
