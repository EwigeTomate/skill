# High-Concurrency Ticketing Reference Architecture Template

## 1. Purpose
This template defines the reference architecture, caching strategies, and concurrency patterns for high-throughput ticketing systems (events, sports, concerts). Ticketing platforms suffer from massive write spikes ("onsale" moments) where thousands of users compete for limited inventory. The architecture must guarantee that seats are held reliably, never double-sold, and automatically released if checkouts are not completed within a defined window.

## 2. Core Principles
* **Transient Reservations (Holds):** Lock inventory or seat maps temporarily in a fast cache (Redis) for a short window (e.g. 5-10 minutes) before committing the transaction to the database.
* **Atomic Inventory Allocation:** Utilize atomic operations (Redis Lua scripting or Postgres transaction isolation levels) to decrement seat availability counters.
* **Strict Single-Source of Truth:** Cache inventories are buffers. The persistent database (PostgreSQL) is the final ledger of ticket ownership.
* **Virtual Waiting Rooms:** Protect application processes from HTTP resource exhaustion by implementing upstream queue gateways during massive spikes.

## 3. Decision Framework

```mermaid
graph TD
    A[Evaluate Traffic Volume] --> B{Will peak traffic exceed 5,000 req/sec?}
    B -->|Yes| C[Implement Upstream Waiting Room + Redis Ticket Allocation Buffers]
    B -->|No| D{Are seats assigned or general admission?}
    D -->|Assigned| E[Postgres row locks 'SELECT FOR UPDATE' with reservation TTL]
    D -->|General| F[Optimistic Lock inventory counts]
```

| Allocation Strategy | Peak Throughput Capability | Consistency Mechanism | Operational Cost |
| :--- | :--- | :--- | :--- |
| **PostgreSQL Row Locks** | Low-Medium (< 1,000 rps) | `SELECT FOR UPDATE SKIP LOCKED` | Low (Single Database) |
| **Redis Memory Allocation** | Very High (> 15,000 rps) | Redis Lua Scripts / Transactions | Medium (Requires Redis cluster) |
| **Upstream Queue Gateways** | Unlimited | HTTP Redirect Token Buckets | High (External service SaaS costs)|

---

## 4. Recommended Defaults

### Ticketing Core Schema (Prisma)
```prisma
model Event {
  id          String   @id @default(uuid())
  title       String
  date        DateTime
  tickets     Ticket[]
  seats       Seat[]
}

model Seat {
  id          String        @id @default(uuid())
  eventId     String
  event       Event         @relation(fields: [eventId], references: [id])
  row         String
  number      Int
  status      String        // "AVAILABLE", "HELD", "SOLD"
  reservations Reservation[]
}

model Reservation {
  id         String   @id @default(uuid())
  seatId     String
  seat       Seat     @relation(fields: [seatId], references: [id])
  userId     String
  expiresAt  DateTime // Reservation timeout timestamp
  status     String   // "PENDING", "COMPLETED", "EXPIRED"
}

model Ticket {
  id          String   @id @default(uuid())
  eventId     String
  event       Event    @relation(fields: [eventId], references: [id])
  userId      String
  seatNumber  String
  purchaseRef String   @unique
}
```

---

## 5. Tradeoffs

### Redis Seat Hold Cache vs. Direct Database Locks
* **Pros of Redis Cache Holds:** Blazing-fast operations (sub-millisecond). Keeps database connection counts low during spike events.
* **Cons of Redis Cache Holds:** Risk of synchronization drift between memory states and database logs. Requires building complex cleanup tasks to handle edge-case disconnects.

---

## 6. Anti-Patterns

### Unbounded Seat Hold Timers
Allowing users to hold tickets indefinitely by just putting them in their shopping cart, blocking other users and enabling denial-of-inventory attacks.

### Relying on Cron Jobs for Hold Cleanups
Using a cron job running every 60 seconds to release expired seats. Under high concurrency, this creates massive performance spikes and allows seats to remain locked long past their true expiration window.

---

## 7. Scaling Considerations
* **PostgreSQL SKIP LOCKED:** When query seat tables for booking, use the `SKIP LOCKED` clause: `SELECT * FROM "Seat" WHERE "status" = 'AVAILABLE' LIMIT 1 FOR UPDATE SKIP LOCKED`. This prevents threads from blocking on already locked rows, speeding up concurrent ticket grabs.
* **Shard Event Inventories:** Partition inventory tracking across distinct Redis keys based on event IDs (e.g. `event:tickets:limit:<event_id>`), distributing data load over cluster nodes.

---

## 8. Production Checklist
- [ ] Redis lock timeouts configured (max 10-minute hold window).
- [ ] Database queries use `SKIP LOCKED` to prevent table-wide locking bottlenecks.
- [ ] Upstream rate-limiting and waiting room routes deployed.
- [ ] Automatic webhook/event trigger releases holds if checkout fails or times out.
- [ ] Idempotent ticket creation logic validates payment reference tokens.
- [ ] Real-time WebSocket connection state updates disabled for static seat maps to conserve network bandwidth.

---

## 9. Real-World Examples

Below is a production-grade TypeScript implementation using Redis and Express. It utilizes a Redis Lua script to atomically reserve a seat and enforce a TTL expiration without double-allocation risks.

```typescript
import express, { Request, Response } from 'express';
import Redis from 'ioredis';
import { PrismaClient } from '@prisma/client';

const redis = new Redis(process.env.REDIS_URL || 'redis://localhost:6379');
const prisma = new PrismaClient();
const router = express.Router();

// Lua Script: Checks if seat is available in Redis, and if so, locks it with a TTL.
// Keys: [seat_key]
// Args: [user_id, ttl_seconds]
const reserveSeatLua = `
  local seat_status = redis.call('get', KEYS[1])
  if not seat_status then
    redis.call('setex', KEYS[1], ARGV[2], ARGV[1])
    return 1
  else
    return 0
  end
`;

const HOLD_TTL_SECONDS = 300; // 5 minute hold time

router.post('/api/tickets/reserve', async (req: Request, res: Response) => {
  const { eventId, seatId, userId } = req.body;
  const seatKey = `event:${eventId}:seat:${seatId}:hold`;

  try {
    // 1. Run atomic Lua script to reserve seat in memory cache
    const result = await redis.eval(
      reserveSeatLua,
      1,
      seatKey,
      userId,
      HOLD_TTL_SECONDS.toString()
    );

    if (result !== 1) {
      return res.status(409).json({ error: 'Seat is already held or sold.' });
    }

    // 2. Log Reservation record in DB as PENDING
    const expiresAt = new Date(Date.now() + HOLD_TTL_SECONDS * 1000);
    const reservation = await prisma.reservation.create({
      data: {
        seatId: seatId,
        userId: userId,
        status: 'PENDING',
        expiresAt: expiresAt,
      }
    });

    res.status(201).json({
      message: 'Seat held successfully. Complete checkout within 5 minutes.',
      reservationId: reservation.id,
      expiresAt,
    });
  } catch (error) {
    console.error('[Reservation Error]:', error);
    // Cleanup Redis on error
    await redis.del(seatKey);
    res.status(500).json({ error: 'Internal reservation failure' });
  }
});

router.post('/api/tickets/purchase', async (req: Request, res: Response) => {
  const { reservationId, paymentToken } = req.body;

  try {
    const reservation = await prisma.reservation.findUnique({
      where: { id: reservationId },
      include: { seat: true }
    });

    if (!reservation || reservation.status !== 'PENDING' || reservation.expiresAt < new Date()) {
      return res.status(400).json({ error: 'Reservation has expired or is invalid.' });
    }

    // 3. Process payment...
    const paymentSuccess = true; // Assume payment SDK returned success

    if (!paymentSuccess) {
      return res.status(402).json({ error: 'Payment failed' });
    }

    // 4. Update seat status and finalize database transaction
    await prisma.$transaction([
      prisma.reservation.update({
        where: { id: reservationId },
        data: { status: 'COMPLETED' }
      }),
      prisma.seat.update({
        where: { id: reservation.seatId },
        data: { status: 'SOLD' }
      }),
      prisma.ticket.create({
        data: {
          eventId: reservation.seat.eventId,
          userId: reservation.userId,
          seatNumber: `${reservation.seat.row}-${reservation.seat.number}`,
          purchaseRef: paymentToken,
        }
      })
    ]);

    // 5. Remove Redis hold
    const seatKey = `event:${reservation.seat.eventId}:seat:${reservation.seatId}:hold`;
    await redis.del(seatKey);

    res.status(200).json({ message: 'Ticket purchased successfully.' });
  } catch (error) {
    console.error('[Purchase Confirmation Error]:', error);
    res.status(500).json({ error: 'Final purchase execution failed.' });
  }
});

export default router;
```
