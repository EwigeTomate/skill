# Background Jobs

## 1. Purpose
Background jobs allow applications to offload long-running operations (e.g., sending emails, generating PDF reports, processing video, running data syncs) from the main web request-response loop. This keeps web requests highly responsive. Poorly designed background jobs result in process memory leaks, silent job failures, server thread starvation, and duplicate processing errors. This playbook outlines how to build robust, stateless, and idempotent background workers.

---

## 2. Core Principles
* **Idempotency**: Every job must be safe to execute multiple times. If a job fails halfway through and is retried, it must not create duplicate records or execute duplicate actions (e.g., double-charging a credit card).
* **Graceful Shutdown**: Workers must listen for termination signals (`SIGTERM`, `SIGINT`) and finish active tasks within a grace period before shutting down safely.
* **Worker Isolation**: Run background workers in processes separate from the web server. A CPU-intensive job must never block the main thread serving user requests.
* **Observability**: Every job run must log its start, completion, failure, duration, and parameter payloads (excluding secrets).

---

## 3. Decision Framework

### Background Job Run Models
```mermaid
graph TD
    A[Choose Background Job Pattern] --> B{What is the execution context?}
    B -- Tiny task / Low volume --> C[In-Process Event Emitter / BullMQ locally]
    B -- Medium task / High volume --> D[Dedicated Worker Process]
    B -- Heavy CPU / Peak spikes --> E[Serverless Job Trigger / Cloud Run Jobs / AWS ECS Task]
```

| Run Model | Isolated CPU | Max Execution Time | Deployment Cost | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **In-Process Worker** | No (Shares web server thread) | Low (< 30 seconds) | Zero (Runs inside app) | Email sending, Slack webhooks |
| **Dedicated Worker** | Yes (Dedicated container/VM) | Medium (< 15 mins) | Medium (Extra running node) | SaaS report exports, database syncs |
| **Serverless Task** | Yes (Fully isolated environment) | High (Up to hours) | Low (Pay per execution second) | Heavy video rendering, ML data prep |

---

## 4. Recommended Defaults
* **Job Processor Engine**: **BullMQ** running on Redis. (See [Queues](./queues.md) for queue configurations).
* **Retry Strategy**: Exponential backoff with jitter:
  * *Retries*: 3
  * *Delay*: 5,000ms base
  * *Backoff Type*: Exponential
* **Timeouts**: Every worker task must specify a hard execution timeout (e.g., `timeout: 60000` for 60 seconds) to prevent frozen connections from locking workers indefinitely.
* **Concurrency**: Set concurrency limits per worker thread based on task type:
  * *I/O-Bound Tasks*: Concurrency = 10 to 20
  * *CPU-Bound Tasks*: Concurrency = 1 (run in separate worker threads or instances)

---

## 5. Tradeoffs

### In-Process Workers vs. Dedicated Worker Instances
* **In-Process Workers** (Web and Worker share the same Node.js runtime):
  * *Pros*: Simple deployment. One server artifact, low resource waste.
  * *Cons*: If a background job enters an infinite loop or spikes the CPU, the event loop blocks, causing web requests to time out.
* **Dedicated Worker Instances** (Separate runtime instances):
  * *Pros*: High stability. The web server remains fast under heavy background processing loads. Workers can crash/OOM without dropping web client requests.
  * *Cons*: Increases infrastructure complexity and deployment costs.

---

## 6. Anti-Patterns
* **Enqueueing Inside Database Transactions**: Enqueueing a background job inside a SQL transaction block before it commits. If the transaction rolls back, the worker will run the job but find no database record, causing a failure.
  * *Bad*: `BEGIN; INSERT INTO orders ...; ENQUEUE_JOB; COMMIT;`
  * *Good*: `BEGIN; INSERT INTO orders ...; COMMIT; ENQUEUE_JOB;`
* **Passing Large Objects as Parameters**: Storing full database records inside job arguments. If the database row changes before the worker runs, the worker processes outdated data. Pass only the record `id` and let the worker fetch fresh data.
* **Missing Error Catch blocks**: Letting job tasks crash without catching exceptions. Unhandled rejections will crash the entire node process.

---

## 7. Scaling Considerations
* **Horizontal Auto-Scaling**: Scale workers based on queue length metrics (e.g., number of waiting jobs) using Kubernetes HPA or Cloud Run CPU metrics.
* **Toxic Job Protection (Poison Pills)**: If a job crashes a worker process instantly (e.g., due to an out-of-memory error on a specific malformed image), configure the queue to route the job to a Dead Letter Queue (DLQ) after a single hard failure.
* **Database Connection Pools on Workers**: Workers executing parallel tasks open database connections. Ensure worker connection pools are scaled to match the worker concurrency.

---

## 8. Production Checklist
- [ ] Workers execute in a separate process/container from the web server.
- [ ] Every job has an explicit timeout property.
- [ ] Workers catch `SIGTERM` and `SIGINT` to execute graceful shutdowns.
- [ ] Critical operations (e.g., billing, invoicing) have idempotency check strategies.
- [ ] Background job errors are logged to Sentry or another tracking tool.

---

## 9. Real-World Examples

### 1. Idempotent Job Processor (TypeScript)
This script processes a transaction payment safely by checking a unique token constraint or checking for previous execution records:

```typescript
import { Client } from 'pg';

interface PaymentJobPayload {
  orderId: string;
  amountCents: number;
  idempotencyKey: string;
}

export async function processPaymentJob(
  dbClient: Client,
  payload: PaymentJobPayload
): Promise<void> {
  // 1. Establish database lock/check state
  // Prevent duplicate runs using a unique constraint on idempotency_key in a payment table
  try {
    await dbClient.query('BEGIN');
    
    // Check if we have already processed this transaction
    const existingPayment = await dbClient.query(
      'SELECT id, status FROM payment_transaction WHERE idempotency_key = $1',
      [payload.idempotencyKey]
    );

    if (existingPayment.rowCount > 0) {
      console.log(`[Job Idempotency Bypass] Payment already processed for key: ${payload.idempotencyKey}`);
      await dbClient.query('COMMIT');
      return;
    }

    // 2. Perform the payment API request (external integration)
    // Assume payment Gateway logic happens here...
    const paymentSuccess = true; // mock result
    
    if (!paymentSuccess) {
      throw new Error('Payment gateway declined transaction');
    }

    // 3. Record the transaction in database before commit
    await dbClient.query(
      'INSERT INTO payment_transaction (order_id, amount_cents, idempotency_key, status) VALUES ($1, $2, $3, $4)',
      [payload.orderId, payload.amountCents, payload.idempotencyKey, 'SUCCESS']
    );

    await dbClient.query('COMMIT');
  } catch (error) {
    await dbClient.query('ROLLBACK');
    throw error; // Let BullMQ retry engine handle the failure
  }
}
```

### 2. Graceful Shutdown Worker Script (TypeScript/BullMQ)
An execution script that starts workers and listens for shutdown commands.

```typescript
import { Worker, Job } from 'bullmq';
import Redis from 'ioredis';

const connection = new Redis(process.env.REDIS_URL || 'redis://127.0.0.1:6379');

const worker = new Worker(
  'email-queue',
  async (job: Job) => {
    console.log(`[Worker] Processing job ${job.id} - ${job.name}`);
    
    // Simulate email dispatch
    await new Promise((resolve) => setTimeout(resolve, 2000));
    
    console.log(`[Worker] Completed job ${job.id}`);
  },
  {
    connection,
    concurrency: 5, // Run 5 jobs concurrently
    limiter: {
      max: 10,
      duration: 1000 // Rate limit: max 10 jobs per second
    }
  }
);

// Graceful Shutdown Handler
const shutdown = async (signal: string) => {
  console.log(`[Worker] Received ${signal}. Initiating graceful shutdown...`);
  
  // Instruct worker to stop accepting new jobs, completing active ones
  await worker.close();
  
  // Close redis client connection safely
  connection.disconnect();
  
  console.log('[Worker] Graceful shutdown completed.');
  process.exit(0);
};

// Capture OS signals
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```
