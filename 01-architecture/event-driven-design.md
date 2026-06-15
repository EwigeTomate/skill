# Event-Driven Design

## 1. Purpose
In a monolith, different domains can call each other directly in memory. However, as systems grow or split into services, tight coupling makes applications fragile: if Service A fails or experiences a spike, Service B also fails.

**Event-Driven Design (EDD)** solves this by letting domains communicate asynchronously using events. The emitting domain does not know or care who is listening. This guide provides standards for event-driven systems, focusing on reliability, schema consistency, and the critical **Transactional Outbox Pattern** to guarantee that events are never lost.

---

## 2. Core Principles

### I. The Transactional Outbox Pattern
Never save data to your database and publish an event to a broker in the same API call without transaction boundaries. If the broker is down, the database write succeeds but the event is lost. If the database write fails but the event is sent, you emit ghost events. Instead, write both the domain change and the event payload to the *same* database atomically inside a single transaction. A separate worker then reads from the database and publishes to the broker.

### II. Idempotency is Mandatory
Network issues will cause brokers to deliver the same event more than once (At-Least-Once Delivery). Every event consumer must check if it has already processed an event (using a unique `event_id` or `idempotency_key`) before running its business logic.

### III. Decouple Event Payload and Schema
Events must represent meaningful business domain events (e.g., `OrderPlaced`, `UserUpgraded`), not generic database state mutations (e.g., `UserRowUpdated`). Events must adhere to a strict JSON Schema or Protobuf to prevent downstream consumers from breaking.

### IV. Exactly-Once Delivery is a Myth
Do not build systems assuming a message will be delivered exactly once. Design for At-Least-Once delivery combined with Idempotent Consumption.

---

## 3. Decision Framework

Use the following framework to choose your message delivery mechanism:

```mermaid
graph TD
    A["Need Async Message Broker"] --> B{"Do we need transactional safety?"}
    B -- "Yes" --> C["Use Transactional Outbox (Postgres Table)"]
    B -- "No" --> D{"What is the target throughput?"}
    D -- "< 5k msgs/sec" --> E["Use Redis (BullMQ / Streams)"]
    D -- "> 5k msgs/sec" --> F["Evaluate RabbitMQ or Kafka"]
    
    style C fill:#34d399,stroke:#059669,stroke-width:2px,color:#000
    style E fill:#60a5fa,stroke:#2563eb,stroke-width:2px,color:#000
    style F fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#000
```

### Event Broker Comparison Matrix

| Broker / Pattern | Latency | Transaction Safety | Idempotency Support | Sane Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL Outbox** | 10ms - 50ms | **Native (ACID)** | High (via DB constraints) | Default for all transactional event creation. |
| **Redis / BullMQ** | < 2ms | None (requires Outbox) | Native options | High-speed task execution, rate-limited integrations. |
| **RabbitMQ** | < 5ms | None | Consumer-side | Complex AMQP routing, multi-consumer fanouts. |

---

## 4. Recommended Defaults

### Outbox Table Schema (PostgreSQL)
All outbox events must be saved to this standard table layout:

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type VARCHAR(255) NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(50) DEFAULT 'pending', -- 'pending', 'published', 'failed'
    retry_count INT DEFAULT 0,
    error_message TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_outbox_events_status ON outbox_events(status) WHERE status = 'pending';
```

### Processed Messages Table (For Idempotent Consumers)
```sql
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    consumer_name VARCHAR(255) NOT NULL,
    processed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## 5. Tradeoffs

*   **EDD Pros**: High system resilience (producers are not blocked if consumers are down), scale absorption (queues buffer spikes), low temporal coupling.
*   **EDD Cons**: High complexity, eventual consistency issues, distributed tracing is difficult (requires tracing IDs passed in payloads), risk of cascade failures if consumers emit infinite event loops.

---

## 6. Anti-Patterns

1.  **Direct-Emit Dual Writes**: Saving to a database and then immediately invoking `eventEmitter.emit()` or `redis.publish()` in the handler without a transactional Outbox.
2.  **State-Carrying Database Sync**: Emitting the entire database row in an event and letting consumers overwrite their local databases with that payload.
    *   *Why it fails*: Out-of-order event delivery can cause older states to overwrite newer states.
3.  **Synchronous Event Chains**: Emitting an event, blocking the thread, and waiting for another event to arrive in response. This defeats the purpose of async event design.

---

## 7. Scaling Considerations

*   **Dead Letter Queues (DLQ)**: If a consumer fails to process a message after 3-5 retries, route the message to a `DLQ` and alert the team. Never block the entire queue.
*   **Compaction / Pruning**: Outbox tables will grow rapidly. Run a daily partition pruning or cleanup script to delete or archive processed outbox events older than 7 days.

---

## 8. Production Checklist

- [ ] Every database write that triggers a downstream event uses the Outbox Pattern.
- [ ] Consumers utilize a unique ID database constraint to ensure idempotent execution.
- [ ] Retries use exponential backoff with random jitter.
- [ ] Dead Letter Queues (DLQ) are configured for all consumers.
- [ ] An outbox pruning job is scheduled to prevent table bloat.

---

## 9. Real-World Examples

### A. Atomic Outbox Write & Poller Worker Implementation in TypeScript

This complete example implements the transactional outbox write followed by a background polling worker that fetches and publishes events.

#### 1. Order Creation writing atomically to Outbox (`src/modules/orders/order.service.ts`)
```typescript
import { Client } from 'pg';
import { dbPool } from '../../core/database';

export class OrderService {
  public async placeOrder(userId: string, amount: number): Promise<string> {
    const client = await dbPool.connect();
    
    try {
      await client.query('BEGIN');

      // 1. Insert Order
      const orderResult = await client.query(
        'INSERT INTO orders (user_id, amount, status) VALUES ($1, $2, $3) RETURNING id',
        [userId, amount, 'pending']
      );
      const orderId = orderResult.rows[0].id;

      // 2. Insert corresponding Event into Outbox atomically inside same transaction
      const eventPayload = { orderId, userId, amount };
      await client.query(
        'INSERT INTO outbox_events (event_type, payload) VALUES ($1, $2)',
        ['order.placed', JSON.stringify(eventPayload)]
      );

      await client.query('COMMIT');
      return orderId;
    } catch (error) {
      await client.query('ROLLBACK');
      throw error;
    } finally {
      client.release();
    }
  }
}
```

#### 2. Outbox Poller Worker (`src/workers/outbox-poller.ts`)
This worker runs in the background, reading pending outbox messages, publishing them (simulated), and updating status.
```typescript
import { dbPool } from '../core/database';
import { logger } from '../core/logger';

export class OutboxPoller {
  private isRunning = false;

  public start(intervalMs = 1000) {
    this.isRunning = true;
    this.pollLoop(intervalMs);
  }

  public stop() {
    this.isRunning = false;
  }

  private async pollLoop(intervalMs: number) {
    while (this.isRunning) {
      try {
        await this.processOutbox();
      } catch (err) {
        logger.error('Error in outbox polling processing loop', err);
      }
      await new Promise((resolve) => setTimeout(resolve, intervalMs));
    }
  }

  private async processOutbox() {
    const client = await dbPool.connect();
    try {
      await client.query('BEGIN');

      // Lock pending events using SKIP LOCKED to allow running multiple worker instances safely
      const result = await client.query(`
        SELECT id, event_type, payload 
        FROM outbox_events 
        WHERE status = 'pending' 
        ORDER BY created_at ASC 
        LIMIT 10 
        FOR UPDATE SKIP LOCKED
      `);

      for (const row of result.rows) {
        try {
          // Simulate publishing to a message broker (e.g., Redis Streams, BullMQ, or RabbitMQ)
          await this.publishToBroker(row.event_type, row.payload);

          // Update outbox event state to published
          await client.query(
            'UPDATE outbox_events SET status = $1, updated_at = NOW() WHERE id = $2',
            ['published', row.id]
          );
        } catch (pubError: any) {
          logger.error('Failed to publish outbox event', { id: row.id, error: pubError.message });
          
          await client.query(
            'UPDATE outbox_events SET status = $1, retry_count = retry_count + 1, error_message = $2, updated_at = NOW() WHERE id = $3',
            ['failed', pubError.message, row.id]
          );
        }
      }

      await client.query('COMMIT');
    } catch (err) {
      await client.query('ROLLBACK');
      throw err;
    } finally {
      client.release();
    }
  }

  private async publishToBroker(eventType: string, payload: any): Promise<void> {
    // Simulated broker integration
    logger.info(`Message published to broker: ${eventType}`, { payload });
  }
}
```

### B. Idempotent Message Consumer implementation
```typescript
import { dbPool } from '../core/database';
import { logger } from '../core/logger';

interface IncomingEvent {
  id: string; // The unique event ID generated by the Outbox
  type: string;
  payload: any;
}

export class OrderNotificationConsumer {
  public async handle(event: IncomingEvent): Promise<void> {
    const client = await dbPool.connect();
    
    try {
      await client.query('BEGIN');

      // 1. Attempt to insert event ID into processed_events table
      // Unique constraint prevents duplicate processing
      try {
        await client.query(
          'INSERT INTO processed_events (event_id, consumer_name) VALUES ($1, $2)',
          [event.id, 'order_notification_consumer']
        );
      } catch (err: any) {
        // PostgreSQL duplicate key code is 23505
        if (err.code === '23505') {
          logger.warn('Event already processed, skipping execution', { eventId: event.id });
          await client.query('ROLLBACK');
          return;
        }
        throw err;
      }

      // 2. Perform business logic (this runs only once)
      logger.info('Processing notification logic for event', { eventId: event.id });
      // e.g. sendEmail(event.payload.email);

      await client.query('COMMIT');
    } catch (error) {
      await client.query('ROLLBACK');
      logger.error('Consumer error handling event', { eventId: event.id, error });
      throw error;
    } finally {
      client.release();
    }
  }
}
```
