# Multi-Tenant SaaS Reference Architecture Template

## 1. Purpose
This template defines the reference architecture, database schema patterns, and code layouts for building a multi-tenant Software-as-a-Service (SaaS) application. In a SaaS environment, ensuring tenant data isolation, secure billing/subscription sync (Stripe), and tenant context resolution are critical foundations. This template uses a single PostgreSQL database with logical tenant isolation (Row-Level Security / Tenant ID columns).

## 2. Core Principles
* **Strict Logical Tenant Isolation:** All SQL queries, cache keys, and logs must be scoped to a specific Tenant ID. Bypassing tenant filtering is a Sev-1 security incident.
* **Idempotent Webhooks:** Payment gateways (e.g., Stripe) may deliver webhooks out of order or multiple times. Webhook handlers must be strictly idempotent.
* **Graceful Subscription Gating:** Restrict feature access at the API/middleware boundary based on the active plan, rather than embedding complex subscription checking deep in business logic.
* **Single Deployment Unit:** Keep billing, user management, and core SaaS modules inside a Modular Monolith. Scale horizontal capacity via app runners (e.g., Docker, ECS) pointing to a single RDS instance.

## 3. Decision Framework

```mermaid
graph TD
    A[Choose Tenant Isolation Strategy] --> B{Is absolute data isolation legally required?}
    B -->|Yes| C[Database-Per-Tenant Strategy]
    B -->|No| D{Are tenants large enterprise clients with custom schemas?}
    D -->|Yes| E[Schema-Per-Tenant Strategy]
    D -->|No| F[Shared Database with Row-Level Security - RECOMMENDED]
```

### Tenancy Isolation Options Comparison
| Isolation Strategy | Infrastructure Cost | Operational Complexity | Migration Complexity | Isolation Level |
| :--- | :--- | :--- | :--- | :--- |
| **Shared Database & Tables (RLS)** | Low (Highly resource-efficient) | Low | Low (Single migration) | Logical |
| **Schema-Per-Tenant** | Medium | Medium | Medium (Requires loops) | Schema-level |
| **Database-Per-Tenant** | High | High | High (Distributed updates) | Physical |

---

## 4. Recommended Defaults

### SaaS Core Relational Schema (Prisma)
```prisma
model Tenant {
  id           String        @id @default(uuid())
  name         String
  slug         String        @unique
  stripeCustomerId String?   @unique
  createdAt    DateTime      @default(now())
  
  // Relations
  users        User[]
  subscription Subscription?
  projects     Project[]
}

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  tenantId  String
  tenant    Tenant   @relation(fields: [tenantId], references: [id])
  role      String   // "OWNER", "ADMIN", "MEMBER"
}

model Subscription {
  id                   String   @id @default(uuid())
  tenantId             String   @unique
  tenant               Tenant   @relation(fields: [tenantId], references: [id])
  stripeSubscriptionId String   @unique
  status               String   // "ACTIVE", "PAST_DUE", "CANCELED"
  priceId              String
  currentPeriodEnd     DateTime
}

model Project {
  id        String   @id @default(uuid())
  name      String
  tenantId  String
  tenant    Tenant   @relation(fields: [tenantId], references: [id])
}
```

---

## 5. Tradeoffs

### Shared Database with RLS vs. Separated Databases
* **Pros of Shared Database (RLS):** Minimal infrastructure cost. A single pool of DB connections can handle thousands of tenants. Cross-tenant aggregation queries are simple to execute (for internal analytics).
* **Cons of Shared Database (RLS):** Buggy query filters can expose data across tenants (mitigated by Postgres-level RLS policies). High resource usage by one tenant can degrade performance for others (noisy neighbor problem).

---

## 6. Anti-Patterns

### Unchecked Stripe Webhook Signatures
Processing payment notifications without validating webhook signing signatures, allowing attackers to spoof success payments and unlock subscriptions.

### Client-Side Plan Gating
Checking subscription access rules only in the frontend (e.g., hiding a button) while leaving the REST API endpoints completely unguarded.

---

## 7. Scaling Considerations
* **Tenant Partitioning:** For write-heavy systems, index tenant tables with a composite index: `CREATE INDEX idx_project_tenant ON projects (tenant_id, id)`. This allows rapid, isolated indexing path traversals.
* **Caching Tenant Plan Context:** Fetch and store active tenant subscription state inside a Redis string key (`tenant:plan:<id>`) with a 15-minute TTL, eliminating DB checks on every HTTP request.

---

## 8. Production Checklist
- [ ] Stripe Webhook signature verification verified in production environment variables.
- [ ] Tenant context middleware configured to validate request subdomain/headers.
- [ ] Database indexes on `tenant_id` columns present on all multi-tenant tables.
- [ ] Automated subscription gating middleware integrated into the API routing.
- [ ] Dynamic database Row-Level Security (RLS) policies tested.
- [ ] Graceful payment failure states (`past_due`, `canceled`) handle degradation pathways.

---

## 9. Real-World Examples

Below is a complete, production-grade Express routing and middleware script (`saas-server.ts`) showing tenant context resolution and Stripe webhook signature parsing.

```typescript
import express, { Request, Response, NextFunction } from 'express';
import Stripe from 'stripe';
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, { apiVersion: '2023-10-16' });
const app = express();

export interface TenantRequest extends Request {
  tenantId?: string;
  tenantSlug?: string;
}

// 1. Tenant Context Resolution Middleware
export async function tenantResolver(req: TenantRequest, res: Response, next: NextFunction) {
  // Extract tenant slug from header or domain subdomain (e.g., tenant-slug.saasapp.com)
  const tenantSlug = req.headers['x-tenant-slug'] as string;

  if (!tenantSlug) {
    return res.status(400).json({ error: 'Missing x-tenant-slug header identification.' });
  }

  try {
    const tenant = await prisma.tenant.findFirst({
      where: { slug: tenantSlug },
      select: { id: true },
    });

    if (!tenant) {
      return res.status(404).json({ error: 'Tenant workspace not found.' });
    }

    // Bind tenant context to request object
    req.tenantId = tenant.id;
    req.tenantSlug = tenantSlug;
    next();
  } catch (error) {
    next(error);
  }
}

// Apply tenant context middleware to API routes
app.use('/api/v1', tenantResolver);

// Example Multi-Tenant API Route
app.get('/api/v1/projects', async (req: TenantRequest, res: Response) => {
  const projects = await prisma.project.findMany({
    where: { tenantId: req.tenantId }, // Strict tenant isolation enforced
  });
  res.json(projects);
});

// 2. Stripe Webhook Endpoint (Must use raw body parsing)
app.post('/webhooks/stripe', express.raw({ type: 'application/json' }), async (req: Request, res: Response) => {
  const sig = req.headers['stripe-signature']!;
  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(req.body, sig, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch (err) {
    console.error(`[Stripe Webhook Error] Signature verification failed: ${(err as Error).message}`);
    return res.status(400).send(`Webhook Error: ${(err as Error).message}`);
  }

  // Handle Event
  switch (event.type) {
    case 'customer.subscription.updated':
    case 'customer.subscription.created': {
      const subscription = event.data.object as Stripe.Subscription;
      const stripeCustomerId = subscription.customer as string;

      // Find Tenant by Stripe Customer ID
      const tenant = await prisma.tenant.findUnique({ where: { stripeCustomerId } });
      if (!tenant) {
        console.error(`[Stripe Webhook] Tenant not found for customer ${stripeCustomerId}`);
        return res.status(404).send('Tenant not found');
      }

      // Sync subscription status in database (Idempotent update)
      await prisma.subscription.upsert({
        where: { tenantId: tenant.id },
        update: {
          stripeSubscriptionId: subscription.id,
          status: subscription.status.toUpperCase(),
          priceId: subscription.items.data[0].price.id,
          currentPeriodEnd: new Date(subscription.current_period_end * 1000),
        },
        create: {
          tenantId: tenant.id,
          stripeSubscriptionId: subscription.id,
          status: subscription.status.toUpperCase(),
          priceId: subscription.items.data[0].price.id,
          currentPeriodEnd: new Date(subscription.current_period_end * 1000),
        },
      });
      console.log(`[Stripe Webhook] Subscription synchronized for tenant ${tenant.id}`);
      break;
    }
    case 'customer.subscription.deleted': {
      const subscription = event.data.object as Stripe.Subscription;
      await prisma.subscription.updateMany({
        where: { stripeSubscriptionId: subscription.id },
        data: { status: 'CANCELED' },
      });
      break;
    }
  }

  res.json({ received: true });
});
```
