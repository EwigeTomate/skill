# Double-Sided Marketplace Reference Architecture Template

## 1. Purpose
This template defines the reference architecture, database schema rules, and transactional patterns for building double-sided marketplaces (buyers and sellers). Core requirements include listing management, inventory allocation safety (preventing double-buys), and split payments using platforms like Stripe Connect.

## 2. Core Principles
* **Atomic Transactions:** Purchases must be wrapped in ACID transactions. Inventory counts must be adjusted and verified in a single query database block to prevent race conditions.
* **Escrow or Split Payment Compliance:** The platform must separate processing fees before transferring funds to vendors to comply with local financial regulations.
* **Double-Sided Identity Isolation:** Users can act as both buyer and seller. Keep base profile logic unified while isolating vendor billing settings (KYC state, bank details).
* **Decoupled Search Catalog:** Store active listings in a fast index (e.g. PostgreSQL pg_trgm or OpenSearch) for low latency searches, separating checkout tables from search traffic.

## 3. Decision Framework

```mermaid
graph TD
    A[Determine Stripe Connect Model] --> B{Does the platform require custom vendor UI?}
    B -->|Yes| C[Connect Custom - High dev effort, high KYC liability]
    B -->|No| D{Do you want Stripe to handle KYC & onboarding?}
    D -->|Yes - Fastest Path| E[Connect Express - Recommended default]
    D -->|No - Minimal UI Control| F[Connect Standard - Low platform liability]
```

### Stripe Connect Option Comparison
| Option Type | KYC Liability | Onboarding UX Control | Maintenance Effort | Target Vendor Profile |
| :--- | :--- | :--- | :--- | :--- |
| **Connect Standard** | Low (Stripe managed) | Low (Stripe hosted redirect)| Low | Casual sellers, SMBs |
| **Connect Express** | Medium | Medium (Co-branded redirect) | Medium | Professionals, Gig workers |
| **Connect Custom** | High (Platform responsible)| High (Complete custom forms) | High | Enterprise-level platforms |

---

## 4. Recommended Defaults

### Marketplace Core Relational Schema (Prisma)
```prisma
model User {
  id               String        @id @default(uuid())
  email            String        @unique
  name             String
  stripeConnectId  String?       @unique // Empty for buyers, set for onboarded sellers
  listings         Listing[]     @relation("SellerListings")
  purchases        Order[]       @relation("BuyerOrders")
}

model Listing {
  id          String   @id @default(uuid())
  title       String
  description String
  priceCents  Int      // Store prices in cents to avoid floating-point issues
  inventory   Int      @default(1)
  sellerId    String
  seller      User     @relation("SellerListings", fields: [sellerId], references: [id])
  orders      Order[]
  version     Int      @default(0) // Optimistic Locking Version
}

model Order {
  id           String   @id @default(uuid())
  listingId    String
  listing      Listing  @relation(fields: [listingId], references: [id])
  buyerId      String
  buyer        User     @relation("BuyerOrders", fields: [buyerId], references: [id])
  stripeChargeId String @unique
  status       String   // "PENDING", "COMPLETED", "REFUNDED"
  amountCents  Int
  feeCents     Int
  createdAt    DateTime @default(now())
}
```

---

## 5. Tradeoffs

### Optimistic Locking vs. Pessimistic Locking
* **Pros of Optimistic Locking (`version` check):** High scalability. Does not lock database rows during checkout transactions, resulting in zero lock waits for normal checkout throughput.
* **Cons of Optimistic Locking:** If a high-volume hot item is checked out simultaneously, many transactions will fail and require retry loops at the application layer.

---

## 6. Anti-Patterns

### Floating-Point Currency Math
Storing values in floats or doubles (e.g. `price: 19.99`). This leads to cumulative precision errors during fee calculation processes. Always store currency as integer cents (e.g. `1999`).

### Direct Transfer without Platform Fee Calculation
Failing to capture application cuts at authorization time, requiring manual reconciliation or running out-of-band invoices.

---

## 7. Scaling Considerations
* **Pessimistic Inventory Reservation:** For flash-sales of highly demanded listings, use `SELECT FOR UPDATE` queries in database transactions to force immediate serialization of inventory decrements.
* **Read Replicas for Search:** Route all browse and catalog filter queries to a read-replica server database, protecting the master database from heavy query patterns.

---

## 8. Production Checklist
- [ ] Financial amounts stored in integer cents throughout database and APIs.
- [ ] Stripe Connect webhook signatures validated.
- [ ] Optimistic or pessimistic lock validations protect listing inventory from double buys.
- [ ] Platform application fee structures documented and verified.
- [ ] OAuth redirects for seller KYC onboarding validated in staging and production.
- [ ] Double-listing detection checks active in seller dashboard APIs.

---

## 9. Real-World Examples

Below is a complete Express/Prisma TypeScript handler (`checkout.ts`) that executes an atomic checkout utilizing Optimistic Locking and triggers a split payment transfer using Stripe Connect.

```typescript
import express, { Request, Response } from 'express';
import Stripe from 'stripe';
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, { apiVersion: '2023-10-16' });
const router = express.Router();

const PLATFORM_FEE_PERCENT = 0.10; // 10% platform fee

router.post('/api/checkout', async (req: Request, res: Response) => {
  const { listingId, buyerId, paymentMethodId } = req.body;

  try {
    // 1. Fetch listing and check availability
    const listing = await prisma.listing.findUnique({
      where: { id: listingId },
      include: { seller: true }
    });

    if (!listing || listing.inventory < 1) {
      return res.status(400).json({ error: 'Listing is sold out or unavailable.' });
    }

    if (!listing.seller.stripeConnectId) {
      return res.status(400).json({ error: 'Seller is not onboarded for payments.' });
    }

    // 2. Calculate Fee splits
    const totalAmount = listing.priceCents;
    const platformFee = Math.round(totalAmount * PLATFORM_FEE_PERCENT);

    // 3. Process Stripe Payment Intent with Direct Transfer configuration
    const paymentIntent = await stripe.paymentIntents.create({
      amount: totalAmount,
      currency: 'usd',
      payment_method: paymentMethodId,
      confirm: true,
      automatic_payment_methods: { enabled: true, allow_redirects: 'never' },
      application_fee_amount: platformFee,
      transfer_data: {
        destination: listing.seller.stripeConnectId, // Transferred to seller
      },
    });

    // 4. Update Database Atomically (Optimistic Locking check)
    // We update only if inventory matches original read, and version is current
    const updatedListing = await prisma.$executeRaw`
      UPDATE "Listing" 
      SET "inventory" = "inventory" - 1, "version" = "version" + 1 
      WHERE "id" = ${listingId} 
        AND "inventory" >= 1 
        AND "version" = ${listing.version}
    `;

    if (updatedListing === 0) {
      // Inventory or version modified by another transaction in parallel
      console.warn(`[Race Condition] Optimistic locking conflict for listing ${listingId}`);
      // Refund Stripe transaction to keep state consistent
      await stripe.refunds.create({ payment_intent: paymentIntent.id });
      return res.status(409).json({ error: 'Item was purchased by another user. Transaction refunded.' });
    }

    // 5. Record final order record
    const order = await prisma.order.create({
      data: {
        listingId: listingId,
        buyerId: buyerId,
        stripeChargeId: paymentIntent.id,
        status: 'COMPLETED',
        amountCents: totalAmount,
        feeCents: platformFee,
      }
    });

    res.status(201).json({ message: 'Checkout successful', order });
  } catch (error) {
    console.error('[Checkout Error] Transaction aborted:', error);
    res.status(500).json({ error: 'Checkout failed internally: ' + (error as Error).message });
  }
});

export default router;
```
