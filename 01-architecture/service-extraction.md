# Service Extraction

## 1. Purpose
Extracting a service too early leads to distributed systems complexity without any benefits. However, when an application reaches high traffic or team size scales, extracting resource-heavy or highly autonomous domains is necessary. 

The purpose of this guide is to provide a zero-downtime, safe recipe for extracting a module from our modular monolith into a standalone service. It focuses on avoiding data loss, preserving system stability, and preventing network latency issues during the transition.

---

## 2. Core Principles

### I. Decouple First, Extract Second
Do not extract code that is spaghetti. Before moving code to a new repository or container, ensure it has zero direct database joins and communicates with the rest of the monolith *exclusively* via public interfaces/events.

### II. Separate Databases, Never Share
An extracted service must have its own separate database instance or schema. Under no circumstances should two different applications write to the same database tables. Sharing a database violates encapsulation and prevents independent deployments.

### III. Phased Data Migration
Database extraction must follow a multi-step pattern:
1.  **Dual Write**: Write new data to both the monolith DB and the new service DB.
2.  **Backfill**: Sync historical data from the old DB to the new DB.
3.  **Read Transition**: Switch reads to the new service.
4.  **Deprecation**: Remove writes and tables from the monolith.

### IV. Expect and Handle Network Failures
In-memory calls are 100% reliable within process safety limits. Network calls fail. Extracted services must utilize timeouts, retries, and circuit breakers.

---

## 3. Decision Framework

Use this flowchart to determine if you should extract a module:

```mermaid
graph TD
    A["Evaluate Module Extraction"] --> B{"Is there a database CPU/IO bottleneck?"}
    B -- "Yes" --> C{"Can indexing/read-replicas fix it?"}
    C -- "No" --> D["Extract Module (Database constraint)"]
    C -- "Yes" --> E{"Is team ownership scaling past 15+ developers?"}
    
    B -- "No" --> F{"Is memory/CPU usage spikes crashing other modules?"}
    F -- "Yes" --> G["Extract Module (Compute constraint)"]
    F -- "No" --> E
    
    E -- "Yes" --> H["Extract Module (Team autonomy constraint)"]
    E -- "No" --> I["Keep Module in Monolith (Maintain Velocity)"]
    
    style D fill:#ef4444,stroke:#b91c1c,stroke-width:2px,color:#fff
    style G fill:#ef4444,stroke:#b91c1c,stroke-width:2px,color:#fff
    style H fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    style I fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff
```

### Extraction Triggers and Alternatives

| Symptom | False Cure | True Cure |
| :--- | :--- | :--- |
| **Database is slow** | Extracting the service. | Add indexes, read-replicas, or optimize SQL queries. |
| **Build/Deploy is slow** | Extracting the service. | Optimize Docker build layers, split test suites, improve CI caching. |
| **CPU spikes due to PDF/Image Processing** | Extracting the service. | Move processing to asynchronous workers (BullMQ) running on separate workers. |
| **Two teams keep breaking each other's code** | Extracting the service. | Enforce modular API boundaries and run static analysis on dependencies. |

---

## 4. Recommended Defaults

### The 6-Step Service Extraction Recipe

```text
[Step 1: Clean boundaries] -> [Step 2: Dual Write] -> [Step 3: Backfill] -> [Step 4: Verify] -> [Step 5: Cutover Reads] -> [Step 6: Deprecate]
```

1.  **Refactor Monolith**: Isolate the module within the monolith. Ensure all cross-module calls go through a single gateway interface class.
2.  **Deploy New Service**: Provision the new database and service containers. Route traffic through a gateway or proxy.
3.  **Initiate Dual-Writes**: Update the monolith gateway to write to both the local database and the new service REST API. Wrap the new service write in a `try/catch` block to ensure failures do not block the primary monolith action (shadow writes).
4.  **Run Backfill Script**: Migrate historical data using a batch script. The script must be idempotent and avoid overwhelming database write limits.
5.  **Reconcile and Verify**: Run a background checker to compare datasets in both databases. Ensure data parity.
6.  **Cutover Reads and Deprecate**: Point all read queries to the new service API. Stop dual-writing to the monolith database. Drop the old tables.

---

## 5. Tradeoffs

*   **Extraction Pros**: Isolated database scaling, independent deployments, technology stack flexibility (e.g. writing a resource-heavy module in Go/Rust), localized blast radius for failures.
*   **Extraction Cons**: High network latency (1ms vs 50ms+), loss of ACID transactions (requires Sagas or manual rollbacks), distributed tracing overhead, multiple deployment pipelines to maintain.

---

## 6. Anti-Patterns

1.  **The "Big Bang" Extract**: Spinning up a service, migrating database tables, and shifting all traffic over a single weekend.
    *   *Why it fails*: Any bug in the new code or migration script results in data corruption or extended downtime.
2.  **Shared DB Extraction**: Extracting the application code into a new container but leaving it connected directly to the monolith database.
3.  **Distributed Transactions**: Creating synchronous write loops between the monolith and the extracted service (e.g. Service A writes, calls Service B, which calls Service A to commit).

---

## 7. Scaling Considerations

*   **Circuit Breaking**: Implement a circuit breaker (e.g., using `opossum` in Node.js) on the monolith side. If the extracted service becomes unresponsive, the breaker trips, returning cached data or a graceful error instead of tying up server connections.
*   **API Versioning**: Extracted services must support semantic API versioning (`/api/v1/` vs `/api/v2/`). Monolith deployments and service deployments will run asynchronously; contracts must remain backward-compatible.

---

## 8. Production Checklist

- [ ] All cross-module SQL joins have been eliminated for the target module.
- [ ] New service database is provisioned and isolated.
- [ ] Dual-write mechanism is implemented with shadow safety error boundaries.
- [ ] Historical backfill script has been written, dry-run, and verified.
- [ ] Network timeout settings are configured (default: `< 1500ms` for internal calls).
- [ ] Circuit breaker threshold is defined (e.g., trip after 5 consecutive failures).
- [ ] API gateway routes are configured.

---

## 9. Real-World Examples

### A. Dual-Write and Shadow Execution Implementation in TypeScript

This snippet illustrates Step 3 of our recipe: writing to the monolith database and shadow-writing to the newly extracted external billing microservice.

```typescript
import axios from 'axios';
import { logger } from '../core/logger';
import { db } from '../core/database';

interface OrderPayload {
  orderId: string;
  customerId: string;
  amount: number;
}

export class OrderBillingGateway {
  private newServiceUrl = process.env.NEW_BILLING_SERVICE_URL || 'http://billing-service.internal';
  private isDualWriteEnabled = process.env.ENABLE_BILLING_DUAL_WRITE === 'true';

  public async processInvoice(payload: OrderPayload): Promise<void> {
    // 1. Write to MONOLITH database (Legacy Source of Truth)
    await db.query(
      'INSERT INTO legacy_invoices (order_id, customer_id, amount, status) VALUES ($1, $2, $3, $4)',
      [payload.orderId, payload.customerId, payload.amount, 'pending']
    );

    // 2. Dual-Write to newly extracted service API with safety guards
    if (this.isDualWriteEnabled) {
      try {
        // We set a tight timeout so the monolith API is not blocked by external slowness
        await axios.post(`${this.newServiceUrl}/api/v1/invoices`, payload, {
          timeout: 1000, 
          headers: { 'Content-Type': 'application/json' },
        });
        logger.info('Dual-write to extracted billing service successful', { orderId: payload.orderId });
      } catch (error: any) {
        // CRITICAL: We catch all errors. The legacy monolith transaction MUST still succeed!
        // We log the mismatch for the reconciliation/backfill worker to fix.
        logger.error('Dual-write to billing service failed. Scheduling reconciliation.', {
          orderId: payload.orderId,
          errorMessage: error.message,
          code: error.code
        });
        
        // Push failed sync task to BullMQ outbox for retry
        await this.enqueueReconciliationTask(payload);
      }
    }
  }

  private async enqueueReconciliationTask(payload: OrderPayload): Promise<void> {
    // Add logic here to enqueue to a reliable table or BullMQ queue to re-drive the sync
    logger.warn('Reconciliation job scheduled', { orderId: payload.orderId });
  }
}
```

### B. Opossum Circuit Breaker Wrap for Extracted Service Reads

Wrap your remote calls to protect the monolith from resource exhaustion when the external service crashes.

```typescript
import CircuitBreaker from 'opossum';
import axios from 'axios';
import { logger } from '../core/logger';

const fetchUserRemote = async (userId: string): Promise<any> => {
  const response = await axios.get(`http://user-service.internal/api/v1/users/${userId}`, { timeout: 800 });
  return response.data;
};

// Configure the Circuit Breaker
const options = {
  timeout: 1000, // If the function takes longer than 1s, trigger failure
  errorThresholdPercentage: 50, // Trip breaker if 50% of requests fail
  resetTimeout: 10000 // Attempt to heal/reset the breaker after 10s
};

const userBreaker = new CircuitBreaker(fetchUserRemote, options);

// Fallback behavior when the breaker is OPEN
userBreaker.fallback((userId: string) => {
  logger.warn('User service circuit breaker is open. Returning cached/fallback profile.', { userId });
  return {
    id: userId,
    name: 'Temporary User Profile',
    isCachedFallback: true,
  };
});

userBreaker.on('fire', (userId) => logger.debug('Circuit Breaker Fire', { userId }));
userBreaker.on('reject', () => logger.warn('Circuit Breaker OPEN - request rejected immediately'));

export async function getUserProfile(userId: string) {
  return await userBreaker.fire(userId);
}
```
