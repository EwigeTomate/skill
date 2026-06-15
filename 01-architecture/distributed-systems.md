# Distributed Systems

## 1. Purpose
In a single-server setup, operations are simple and deterministic. When you scale out or split systems into microservices, you enter the realm of **Distributed Systems**. In this environment, the network is unreliable, clock drift is inevitable, and systems can fail partially.

The purpose of this guide is to demystify distributed systems mechanics (including the CAP theorem, consensus, and eventual consistency) and provide concrete strategies to ensure that our applications remain reliable, consistent, and error-tolerant when crossing server boundaries.

---

## 2. Core Principles

### I. Embrace the CAP Theorem
During a network partition (P), a system must choose between:
*   **Consistency (C)**: Returning errors until the network recovers (CP system).
*   **Availability (A)**: Accepting writes and serving stale data (AP system).
*   *Our Default*: For financial transactions, core data, and tenant accounts, we choose **Consistency (CP)**. For logging, telemetry, and analytics, we choose **Availability (AP)**.

### II. Clock Drift: Never Rely on System Time
Two servers will never agree on the exact millisecond. Never use wall-clock timestamps (`new Date()`) to order database writes or events across servers. Use incremental sequence IDs, database-generated timestamps, or logical clocks (like Vector Clocks or UUIDv7) to preserve event order.

### III. The Fallacy of the Network
Assume network calls will drop, hang, or duplicate. All outbound requests must specify a strict connect timeout and read timeout. Retry failed requests using **Exponential Backoff with Jitter** to avoid overloading downstream systems.

### IV. Single-Node Locks over Distributed Locks
Avoid distributed locking algorithms like Redis Redlock unless absolutely necessary. Instead, use PostgreSQL **Row-Level Locks** (`SELECT ... FOR UPDATE`) or **Advisory Locks** inside a transaction. They are simpler, automatically release if the transaction fails, and share the same source of truth.

---

## 3. Decision Framework

Use this decision matrix to choose your consistency model and coordination mechanism:

```mermaid
graph TD
    A["Need Coordination Across Boundaries"] --> B{"Is it a state update?"}
    B -- "Yes" --> C{"Are both resources in the same Postgres DB?"}
    C -- "Yes" --> D["Use Postgres ACID Transactions (Strong Consistency)"]
    C -- "No" --> E{"Can we tolerate eventual consistency?"}
    E -- "Yes" --> F["Use Outbox Pattern + Idempotent Consumers"]
    E -- "No" --> G["Use Saga Pattern or Postgres Advisory Locks (High Overhead)"]
    
    B -- "No (Process Coordination)" --> H["Use Postgres Advisory Locks"]
    
    style D fill:#34d399,stroke:#059669,stroke-width:2px,color:#000
    style F fill:#60a5fa,stroke:#2563eb,stroke-width:2px,color:#000
    style H fill:#a7f3d0,stroke:#059669,stroke-width:2px,color:#000
```

### Network Timeout Budget Defaults

| Network Target | Connect Timeout | Read Timeout | Max Retries |
| :--- | :--- | :--- | :--- |
| **Internal Microservices** | 500ms | 1500ms | 3 (with Jitter) |
| **Database Queries** | 1000ms | 5000ms | 0 (fail fast) |
| **External APIs (Stripe, SendGrid)**| 2000ms | 8000ms | 2 (with Outbox) |

---

## 4. Recommended Defaults

### Advisory Lock IDs Standard
PostgreSQL advisory locks require a 64-bit integer (or two 32-bit integers). We define a static hash prefix for each domain resource type to prevent ID collision.

### Correlation ID Header
All HTTP and Event payloads crossing server boundaries must propagate a correlation ID (`X-Correlation-ID`) for tracing.

---

## 5. Tradeoffs

### Strong Consistency (ACID) vs. Eventual Consistency (BASE)
*   **Strong Consistency**:
    *   *Pros*: Zero data anomalies, easy to reason about, users always see correct state.
    *   *Cons*: High database lock contention, reduces write throughput, bottlenecks availability if any part of the write chain fails.
*   **Eventual Consistency**:
    *   *Pros*: High write scalability, high fault tolerance, decouple system components.
    *   *Cons*: Extremely complex code, data anomalies can occur (e.g. negative balances), requires background reconciliation workers.

---

## 6. Anti-Patterns

1.  **Wall-Clock Sorting**: Using `created_at` timestamp field comparisons to determine which user updated a row first in two separate microservices.
    *   *Why it fails*: Clock drift will make Server B think its write happened before Server A, even if A wrote first.
2.  **Long-Lived Distributed Locks**: Locking a resource in Redis, making a slow HTTP request to Stripe, and then releasing the lock.
    *   *Why it fails*: If Stripe takes 10 seconds, all other threads blocking on the lock will exhaust the connection pool, crashing the server.
3.  **Unbounded Retries**: Retrying a failed API call in a simple `while(true)` loop without delay or limit.

---

## 7. Scaling Considerations

*   **Idempotency Keys**: Track execution history of requests. If Server A retries a request to Server B because it timed out, Server B checks if it already executed the request and returns the saved response, avoiding duplicate executions (like double-charging a card).
*   **Rate-Limiting Partition Tolerances**: Under network partitions, partition rate limiters locally to avoid consensus overhead. It is better to allow slightly more traffic than to crash the authorization gateway during a split.

---

## 8. Production Checklist

- [ ] All cross-server requests have configured timeouts (connect and read).
- [ ] Retries utilize exponential backoff with random jitter.
- [ ] Correlation IDs are propagated across all requests and logs.
- [ ] Distributed operations utilize idempotency keys.
- [ ] PostgreSQL Advisory locks are checked for automatic transaction release.
- [ ] Wall-clock timestamps are NOT used to enforce execution ordering.

---

## 9. Real-World Examples

### A. Safe Transactional Advisory Locks in PostgreSQL (TypeScript)

This class uses PostgreSQL advisory locks to implement safe mutual exclusion across processes. Because we use `pg_advisory_xact_lock`, the lock is tied to the lifecycle of the transaction and is automatically released when the transaction commits or rolls back, avoiding dead-lock orphans.

```typescript
import { Client } from 'pg';
import { dbPool } from '../core/database';
import { logger } from '../core/logger';

// Unique namespace for resource locking to prevent ID collision
const DOMAIN_LOCKED_ID = 4820194; 

export class DistributedLockManager {
  /**
   * Aquires a transactional advisory lock for a specific resource ID.
   * The lock is automatically released by Postgres when the transaction completes (Commit/Rollback).
   */
  public static async executeWithLock<T>(
    resourceId: number,
    action: (client: Client) => Promise<T>
  ): Promise<T> {
    const client = (await dbPool.connect()) as unknown as Client;
    
    try {
      await client.query('BEGIN');

      // Acquire advisory lock. This blocks until the lock is acquired.
      // We pass two 32-bit integers: domain lock namespace and the specific resource ID.
      await client.query('SELECT pg_advisory_xact_lock($1, $2)', [DOMAIN_LOCKED_ID, resourceId]);
      logger.info('Acquired advisory lock', { resourceId });

      // Execute locked logic
      const result = await action(client);

      await client.query('COMMIT');
      return result;
    } catch (error) {
      await client.query('ROLLBACK');
      logger.error('Failed executing action inside advisory lock', { resourceId, error });
      throw error;
    } finally {
      client.release();
    }
  }
}
```

### B. Outbound Request with Retries, Jitter, and Correlation ID Propagation

```typescript
import axios from 'axios';
import { logger } from '../core/logger';

interface RequestOptions {
  url: string;
  method: 'GET' | 'POST';
  data?: any;
  correlationId: string;
  maxRetries?: number;
}

export async function sendDistributedRequest(options: RequestOptions): Promise<any> {
  const maxRetries = options.maxRetries ?? 3;
  let attempt = 0;

  while (attempt < maxRetries) {
    try {
      const response = await axios({
        url: options.url,
        method: options.method,
        data: options.data,
        // Set strict connect/read timeouts
        timeout: 2000, 
        headers: {
          'Content-Type': 'application/json',
          'X-Correlation-ID': options.correlationId,
        },
      });
      return response.data;
    } catch (error: any) {
      attempt++;
      if (attempt >= maxRetries) {
        logger.error('Distributed request failed permanently after retries', {
          url: options.url,
          correlationId: options.correlationId,
          attempts: attempt,
          error: error.message,
        });
        throw error;
      }

      // Calculate Exponential Backoff with Jitter
      // formula: t = base * 2^attempt + random_jitter
      const baseDelay = 100; // ms
      const delay = baseDelay * Math.pow(2, attempt) + Math.random() * 100;
      
      logger.warn(`Request failed. Retrying in ${delay.toFixed(0)}ms...`, {
        url: options.url,
        correlationId: options.correlationId,
        attempt,
      });

      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

### C. Unique Execution Guard for Idempotent APIs

This snippet shows how to validate request processing using Redis as a lock-lease cache to guarantee idempotency.

```typescript
import { Redis } from 'ioredis';

const redis = new Redis(process.env.REDIS_URL || 'redis://localhost:6379');

export async function executeIdempotentTask<T>(
  idempotencyKey: string,
  leaseTimeSeconds: number,
  task: () => Promise<T>
): Promise<T> {
  const cacheKey = `idempotency:${idempotencyKey}`;

  // 1. Try to set the key in Redis (NX option ensures write only if key does not exist)
  const lockAcquired = await redis.set(cacheKey, 'processing', 'EX', leaseTimeSeconds, 'NX');
  
  if (!lockAcquired) {
    // If the key exists, it means the task is either currently running or completed
    const currentStatus = await redis.get(cacheKey);
    if (currentStatus === 'processing') {
      throw new Error('Task is already running. Please retry in a few seconds.');
    }
    // If completed, return the cached result
    return JSON.parse(currentStatus!) as T;
  }

  try {
    const result = await task();
    // Update Redis status with the actual JSON string result
    await redis.set(cacheKey, JSON.stringify(result), 'EX', leaseTimeSeconds * 2);
    return result;
  } catch (error) {
    // Clean up Redis lock key on failure so the user can immediately retry
    await redis.del(cacheKey);
    throw error;
  }
}
```
