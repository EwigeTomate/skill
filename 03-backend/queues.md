# Queues and Message Routing

## 1. Purpose
Queues manage the scheduling, sequencing, rate-limiting, and delivery of asynchronous workloads. Without a robust queuing architecture, systems suffer from backend resource congestion, unmonitored backpressure, and data loss during server spikes. This playbook establishes standard practices for configuring queues, prioritizing messages, and maintaining healthy message brokers.

---

## 2. Core Principles
* **Manage Backpressure**: Build queues to buffer spikes. Rate-limit execution pipelines to prevent downstream services (like third-party APIs or primary databases) from crashing under heavy loads.
* **Configure Retention and Pruning**: Keep queues lean. Configure automated pruning limits on completed and failed jobs to prevent Redis from running out of memory.
* **Decouple Priority Paths**: Use distinct queues for different priority tiers. An emergency task (e.g., password reset email) must never wait behind millions of low-priority bulk actions (e.g., newsletter dispatches).
* **Observe Queue Health**: Monitor queue size, active workers, failure rates, and job latency (wait times). Alert immediately when wait times trend upward.

---

## 3. Decision Framework

### Queuing Strategy Selector
```mermaid
graph TD
    A[Choose Queuing Strategy] --> B{What is the task priority and scheduling requirement?}
    B -- Sequential / Standard FIFO --> C[Standard FIFO Queue]
    B -- High Priority User Actions vs Background Reports --> D[Priority Queue]
    B -- Time-delayed Execution / Reminders --> E[Delayed Queue]
    B -- Bulk Rate-Limited API Integration --> F[Rate-Limited Queue]
```

| Strategy | Performance Overhead | Best Use Case | Implementation (BullMQ) |
| :--- | :--- | :--- | :--- |
| **Standard FIFO** | Very Low | Sequential, non-urgent worker tasks (e.g., audit log flushing). | Standard queue pushes. |
| **Priority Queue** | Medium (Requires sorting/re-indexing elements) | User-facing immediate actions (e.g., SMS OTP codes). | Job options `priority` parameter. |
| **Delayed Queue** | Low | Actions scheduled in the future (e.g., subscription renewal checks). | Job options `delay` parameter. |
| **Rate-Limited Queue** | Medium (Enforces timers on Redis keys) | Interacting with third-party APIs with request quotas. | Queue worker `limiter` configuration. |

---

## 4. Recommended Defaults
* **Queuing Engine**: **BullMQ** running on Redis.
* **Job CleanUp Settings**: Automatically prune job history to conserve Redis memory:
  * *Prune Completed*: Keep last 1,000 jobs.
  * *Prune Failed*: Keep last 5,000 jobs.
* **Concurrency settings**: Always start with a worker concurrency of **5** and adjust based on CPU and Database capacity profiles.
* **Keep-alive & Heartbeats**: Set a visibility timeout (or `lockDuration` in BullMQ) to **30 seconds** to ensure failed workers release locked jobs.

---

## 5. Tradeoffs

### Redis-Backed Queues (BullMQ) vs. Dedicated Message Brokers (RabbitMQ / AWS SQS)
* **Redis/BullMQ**:
  * *Pros*: Minimal infrastructure overhead if Redis is already used for caching. Features rich job management options (delayed, priority, rate-limited, parents-children chains) and high performance.
  * *Cons*: Uses RAM for message storage, making it expensive for storing millions of large backlogged items. Relies on Redis persistence (RDB/AOF) to survive crashes.
* **RabbitMQ / AWS SQS**:
  * *Pros*: Highly scalable disk-backed storage. Handles extremely large queues cheaply.
  * *Cons*: Increased operational complexity. Lacks native support for advanced features like complex delays, priority sorting, or parent/child scheduling without substantial custom code.

---

## 6. Anti-Patterns
* **Using PostgreSQL/MySQL Tables as Queues**: Running `SELECT ... FOR UPDATE SKIP LOCKED` inside a loop on a primary database. Under high volume, this creates database lock exhaustion, index bloating, and excessive CPU cycles on polling. Use Redis or SQS.
* **Infinite Queue growth (Missing Prunes)**: Creating queues without setting `removeOnComplete` and `removeOnFail` rules. Redis will consume more memory until it reaches its limits, causing cache eviction errors and system crashes.
* **Omitting Rate Limits on Third-Party Endpoints**: Sending webhooks to target external servers at unrestricted speeds. This results in the external service rate-limiting or blocking your IP addresses.

---

## 7. Scaling Considerations
* **Queue Sharding**: If queue throughput saturates a single Redis instance, split jobs into separate physical Redis instances based on queue names (e.g., `redis-invoicing`, `redis-notifications`).
* **Tenant-Level Queuing**: To prevent a single heavy tenant from blocking the queues of all other tenants, configure dynamic tenant sub-queues or implement fair-share round-robin scheduling at the application layer.
* **Queue Latency Metrics**: Monitor the `wait` duration of jobs rather than only queue length. A long queue is fine if it is draining quickly; a slow-draining queue indicating worker starvation is the real critical metric.

---

## 8. Production Checklist
- [ ] Every queue job has automated cleanup parameters (`removeOnComplete` / `removeOnFail`) set.
- [ ] Separate queues exist for high-priority and low-priority tasks.
- [ ] Workers define explicit lock durations to prevent deadlocks from frozen processes.
- [ ] Queue depth and job latency metrics are exported to monitoring systems.
- [ ] Redis memory usage is monitored with alerts set at 80% capacity.

---

## 9. Real-World Examples

### 1. Queue Setup and Job Enqueueing (TypeScript/BullMQ)
Configuring a standard queue with different execution options (Delayed, Prioritized, and Standard):

```typescript
import { Queue } from 'bullmq';
import Redis from 'ioredis';

const connection = new Redis(process.env.REDIS_URL || 'redis://127.0.0.1:6379');

// Default job options to enforce lifecycle and pruning standards
const defaultJobOptions = {
  removeOnComplete: {
    age: 3600, // keep completed jobs for 1 hour max
    count: 1000 // keep maximum 1000 completed jobs
  },
  removeOnFail: {
    age: 24 * 3600, // keep failed jobs for 24 hours max
    count: 5000 // keep maximum 5000 failed jobs
  },
  attempts: 3,
  backoff: {
    type: 'exponential',
    delay: 5000 // 5s base
  }
};

export const notificationQueue = new Queue('notifications', {
  connection,
  defaultJobOptions
});

/**
 * Enqueue standard notification task
 */
export async function queueStandardNotification(userId: string, message: string) {
  await notificationQueue.add(
    'send-email',
    { userId, message },
    { priority: 10 } // Lower priority
  );
}

/**
 * Enqueue high-priority SMS OTP task
 */
export async function queueUrgentSMS(userId: string, code: string) {
  await notificationQueue.add(
    'send-sms',
    { userId, code },
    { 
      priority: 1, // High priority (Lower number = higher priority in BullMQ)
      attempts: 5  // Allow extra attempts for critical SMS OTPs
    }
  );
}

/**
 * Enqueue delayed notification task (Runs in 1 Hour)
 */
export async function queueDelayedEmail(userId: string, message: string) {
  await notificationQueue.add(
    'send-email',
    { userId, message },
    { delay: 3600 * 1000 } // 1 hour delay in milliseconds
  );
}
```

### 2. Queue Latency and Depth Exporter for Prometheus/Monitoring
A script to regularly query queue sizes and export statistics for monitoring dashboards:

```typescript
import { Queue } from 'bullmq';
import Redis from 'ioredis';

const connection = new Redis(process.env.REDIS_URL || 'redis://127.0.0.1:6379');
const monitorQueue = new Queue('notifications', { connection });

export async function getQueueMetrics() {
  const [activeCount, waitingCount, delayedCount, failedCount] = await Promise.all([
    monitorQueue.getActiveCount(),
    monitorQueue.getWaitingCount(),
    monitorQueue.getDelayedCount(),
    monitorQueue.getFailedCount()
  ]);

  // Read the oldest waiting job to check execution delay latency
  const waitingJobs = await monitorQueue.getWaiting(0, 1);
  let oldestJobLatencyMs = 0;
  
  if (waitingJobs.length > 0) {
    const oldestJob = waitingJobs[0];
    oldestJobLatencyMs = Date.now() - oldestJob.timestamp;
  }

  return {
    active: activeCount,
    waiting: waitingCount,
    delayed: delayedCount,
    failed: failedCount,
    oldestJobLatencyMs
  };
}

// Example logging interval:
// setInterval(async () => {
//   const metrics = await getQueueMetrics();
//   console.log(`[Queue Metrics] Active: ${metrics.active} | Waiting: ${metrics.waiting} | Latency: ${metrics.oldestJobLatencyMs}ms`);
// }, 30000);
```
