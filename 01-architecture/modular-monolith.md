# Modular Monolith

## 1. Purpose
Microservices are often adopted too early. They introduce distributed transactions, network latency, serialization overhead, complex deployments, and difficult local environments. However, a traditional monolith often decays into a "big ball of mud" where everything is tightly coupled to everything else, making refactoring impossible.

A **Modular Monolith** solves both problems. It provides the deployment simplicity and development speed of a single application while enforcing strict domain boundaries. This keeps the codebase maintainable and ensures that if a module ever needs to be extracted into its own service, the extraction is trivial.

---

## 2. Core Principles

### I. Strict Domain Boundaries
A module owns its code and its database tables. No module is allowed to query another module's database tables directly. All cross-module data requests must go through a defined public API or service interface.

### II. Avoid Cross-Module Joins
Database queries (SQL `JOIN`s) must not cross module boundaries. Joining tables across domains couples the physical storage layers, making service extraction impossible without rewriting major portions of the database.

### III. Asynchronous Communication by Default
For side-effects (e.g., "when an order is created, send an invoice"), use local, in-process event emitters rather than synchronous service calls. This prevents temporal coupling and keeps modules independent.

### IV. Dependency Direction Flow
Lower-level core modules must never depend on higher-level business modules. Dependency trees must flow in one direction to avoid circular dependencies that crash Node.js runtimes.

---

## 3. Decision Framework

Use the following framework to decide how modules should communicate:

```mermaid
graph TD
    A["Module A needs to interact with Module B"] --> B{"Is it read-only data?"}
    B -- "Yes" --> C{"Is sub-second freshness critical?"}
    C -- "Yes" --> D["Call Module B's Public Service Method (In-Memory)"]
    C -- "No" --> E["Listen to Module B's Events & Cache Data locally"]
    
    B -- "No (Write/Action)" --> F{"Must it be transactional & atomic?"}
    F -- "Yes (Rare)" --> G["Call Module B's Service within DB Transaction Context"]
    F -- "No" --> H["Emit an Event & let Module B handle it asynchronously"]
    
    style D fill:#60a5fa,stroke:#2563eb,stroke-width:2px,color:#000
    style E fill:#34d399,stroke:#059669,stroke-width:2px,color:#000
    style H fill:#f43f5e,stroke:#be123c,stroke-width:2px,color:#fff
```

### Communication Pattern Selection Matrix

| Pattern | Operational Mechanics | Use Case | Latency |
| :--- | :--- | :--- | :--- |
| **In-Memory Service Call** | Class method invocation (`await bService.getData()`) | Synchronous read/write requiring immediate feedback. | < 1ms |
| **In-Process Events** | Node `EventEmitter` (`eventEmitter.emit('order.created')`) | Async side-effects within the same process. | < 2ms |
| **Out-of-Process Task Queue** | BullMQ/Redis (`queue.add('processPayment')`) | Heavy computations, third-party API calls. | 5-50ms |

---

## 4. Recommended Defaults

### Module Structure Standard
Every module inside `src/modules/[module-name]/` must adhere to this folder structure:

```text
src/modules/orders/
├── orders.module.ts       # Module wireframe & dependency injection config
├── orders.public.ts       # Public API exposed to other modules (Interfaces only)
├── services/              # Core business logic
│   └── order-processor.ts
├── repository/            # Database queries (SQL/ORM)
│   └── orders.repo.ts
└── listeners/             # Event subscribers (subscribes to other modules' events)
    └── billing.listener.ts
```

### Local Event Bus Default
We use Node.js's built-in `EventEmitter` wrapped in a type-safe class for standard in-process communication.

---

## 5. Tradeoffs

### Modular Monolith vs. Microservices
*   **Modular Monolith**:
    *   *Pros*: Single codebase, single deployment, atomic transactions across domains (when necessary), local debugging, zero network overhead.
    *   *Cons*: Single point of failure (if process crashes, all domains go down), shared resource contention (CPU/Memory/DB connections), requires developer discipline to maintain boundaries.
*   **Microservices**:
    *   *Pros*: Independent deployments, separate databases, scaling of specific resource-heavy tasks, team autonomy.
    *   *Cons*: High operational overhead, distributed transaction failures, complex local development, testing is difficult.

---

## 6. Anti-Patterns

1.  **The Cross-Module JOIN**: Writing a SQL query in the `orders` repository that joins the `users` table directly.
    *   *Why it fails*: Couples the schemas. If the `users` database schema changes, the `orders` module breaks.
2.  **Circular Module Imports**: Module A importing Module B, which imports Module A.
    *   *Why it fails*: Leads to runtime import errors and indicates a breakdown of domain boundaries.
3.  **Global Transaction Leakage**: Starting a database transaction in an HTTP controller and passing it across three different modules.
    *   *Why it fails*: Creates long-lived database locks and couples module success/failure states.

---

## 7. Scaling Considerations

To scale a modular monolith:
1.  **Separate PostgreSQL Schemas**: Group module tables into separate PostgreSQL schemas (`orders.orders` vs `users.users`) within the same database instance. This physically separates data while keeping transactions possible.
2.  **Resource Allocation**: If one module uses excessive memory (e.g., PDF generation), run separate instances of the monolith container with traffic routed only to that module's endpoints (using paths in the Load Balancer).
3.  **Database Connection Pooling**: Ensure that each module has a designated chunk of the connection pool to prevent one slow module from exhausting all database connections.

---

## 8. Production Checklist

- [ ] All database tables are prefixed with the module name or placed in separate schemas.
- [ ] No SQL queries perform joins across different module schemas.
- [ ] Direct module-to-module dependencies are declared in `*.module.ts` files.
- [ ] Circular imports are checked and eliminated using static analysis tools (e.g., `madge`).
- [ ] Async side effects are processed using `EventEmitter` or BullMQ.

---

## 9. Real-World Examples

### A. Implementing Strict Module Communication in TypeScript

We will build the interface showing how `orders` communicates with `billing` via a decoupled public service interface and events.

#### 1. The Safe Event Bus Class (`src/core/event-bus.ts`)
```typescript
import { EventEmitter } from 'events';

class TypedEventBus extends EventEmitter {
  public publish(event: string, payload: any): void {
    this.emit(event, payload);
  }

  public subscribe(event: string, listener: (payload: any) => void): void {
    this.on(event, listener);
  }
}

export const eventBus = new TypedEventBus();
```

#### 2. The Billing Public Interface (`src/modules/billing/billing.public.ts`)
This defines the ONLY methods other modules can call directly.
```typescript
export interface IBillingPublicService {
  createCustomerAccount(tenantId: string, email: string): Promise<{ accountId: string }>;
}
```

#### 3. The Orders Service (`src/modules/orders/services/order.service.ts`)
Notice that the orders service does not access the billing DB or call billing internal logic. It triggers an event.
```typescript
import { eventBus } from '../../../core/event-bus';

interface CreateOrderInput {
  tenantId: string;
  customerId: string;
  items: Array<{ productId: string; price: number }>;
}

export class OrderService {
  public async createOrder(input: CreateOrderInput): Promise<{ orderId: string }> {
    // 1. Write order to orders database table (Internal Repository call)
    const orderId = "ord_" + Math.random().toString(36).substr(2, 9);
    
    // 2. Publish event to the local event bus (Decoupled Async Communication)
    eventBus.publish('order.created', {
      orderId,
      tenantId: input.tenantId,
      customerId: input.customerId,
      totalAmount: input.items.reduce((acc, item) => acc + item.price, 0),
    });

    return { orderId };
  }
}
```

#### 4. The Billing Listener (`src/modules/billing/listeners/order-created.listener.ts`)
This listens to the order event and triggers the billing workflow asynchronously.
```typescript
import { eventBus } from '../../../core/event-bus';
import { logger } from '../../../core/logger';

export function registerBillingListeners() {
  eventBus.subscribe('order.created', async (payload: { orderId: string; totalAmount: number; tenantId: string }) => {
    logger.info('Billing processing order event', { orderId: payload.orderId });
    try {
      // Execute billing logic here (e.g., create invoice, charge credit card)
      // This runs outside the Order creation transaction!
    } catch (err) {
      logger.error('Failed to process billing for order', { orderId: payload.orderId, err });
    }
  });
}
```

### B. Safe SQL Query Design vs. Unsafe Cross-Module Join

#### ❌ Unsafe Cross-Module Join (SQL Couples Orders to Users schema)
```sql
-- Query written inside orders repository
SELECT o.id, o.total, u.email 
FROM orders o 
INNER JOIN users u ON o.user_id = u.id;
```

####  Safe Decoupled Query Design
Instead of joining, we retrieve the data via a public method in users or retrieve user IDs in a separate, isolated query.
```typescript
// Inside orders repository
export async function getOrderWithUserEmail(orderId: string, userPublicService: IUserPublicService) {
  // 1. Get order data first (orders schema only)
  const order = await db.query('SELECT id, user_id, total FROM orders WHERE id = $1', [orderId]);
  
  // 2. Fetch User email via the public user service
  const user = await userPublicService.getUserById(order.user_id);
  
  return {
    id: order.id,
    total: order.total,
    userEmail: user.email
  };
}
```
*Note: If performance requirements demand single-query JOINs at scale, this is your trigger to cache users' email addresses inside the orders domain (e.g. `order_customers` table) via user updated events, maintaining the database boundary.*
```
