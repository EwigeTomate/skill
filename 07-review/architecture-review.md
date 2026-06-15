# Architecture Review Playbook

## 1. Purpose
This playbook defines the process, standards, and automation for validation of the codebase architecture. In a modular monolith, maintaining clean boundaries between modules is essential to prevent spaghetti code and enable painless extraction of services if horizontal scale warrants. This document provides a framework to verify architectural compliance during design phases and code evolution.

## 2. Core Principles
* **Strict Module Boundaries:** Modules must only communicate via public interfaces (APIs, public services, or shared event buses). Direct imports of internal sub-modules (e.g., reaching into `../moduleA/src/private/`) are strictly forbidden.
* **Shared Database Isolation:** Modules must not query other modules' tables directly. Database tables belong to a specific module scope. Multi-module lookups must traverse public module client APIs.
* **Dependency Direction:** Dependencies must always point towards more stable, abstract interfaces. High-level orchestrators import low-level modules, never vice-versa.
* **No Premature Microservices:** Maintain a single deployment unit (the Modular Monolith) until scaling metrics or organizational boundaries demand extraction.

## 3. Decision Framework

```mermaid
graph TD
    A[Proposed Architectural Change] --> B{Does it introduce a new database table?}
    B -->|Yes| C[Requires Schema Design Review & Migration Impact Plan]
    B -->|No| D{Does it cross module boundaries?}
    D -->|Yes| E{Is the interaction via a public API/Contract?}
    E -->|No| F[REJECT: Enforce contract wrapper/client API]
    E -->|Yes| G[Proceed to code review]
    D -->|No| G
```

| Decision Scenario | Action / Approach | Review Level Required | Key Output Artifact |
| :--- | :--- | :--- | :--- |
| **New Core Logical Domain** | Create new isolated folder inside `/src/modules` | Principal Architecture Review | RFC (Request for Comments) Document |
| **Inter-module Querying** | Implement API Client service or publish event | Tech Lead Approval | Updated client interface specification |
| **Adding Shared Middleware** | Place inside `/src/shared/middleware` | Senior Engineer Review | Unit tests covering cross-system behavior |
| **Splitting Module to Microservice** | Extract domain logic + database migration | Executive Tech Review | Migration Plan & SLA document |

---

## 4. Recommended Defaults

### Module Folder Anatomy
A standard module inside a modular monolith must strictly follow this folder structure:
```text
src/modules/
├── order/
│   ├── api/             # Public API endpoints (routers, HTTP controllers)
│   ├── client/          # Public-facing Service interface (only entry-point for other modules)
│   ├── domain/          # Pure business logic (entities, services, value objects)
│   ├── infrastructure/  # DB queries, external SDK integration, repository implementations
│   └── index.ts         # Exports client interface ONLY (no private internals)
```

---

## 5. Tradeoffs

### Strictly Isolated Databases vs. SQL JOINs across modules
* **Pros of Isolated Databases:** Complete decoupling. Zero schema migration dependency between modules. Easing transition to microservices.
* **Cons of Isolated Databases:** Inability to use SQL JOINs for reports. Application-level sorting and stitching of objects are required, resulting in latency and N+1 querying.

### Internal Module APIs vs. In-memory Event Buses
* **Pros of Event Buses:** Decoupled execution. Emitting events doesn't block the caller. Great for asynchronous operations.
* **Cons of Event Buses:** Complexity in understanding system flow. Event tracing is more difficult; debugging async races requires advanced logging.

---

## 6. Anti-Patterns

### Cross-Module database joins
Joining tables belonging to distinct domain spaces (e.g. joining `users` and `billing_invoices` directly in a single RAW SQL string without going through the user client service).
```sql
-- ❌ CRITICAL ANTI-PATTERN: Breaks domain encapsulation
SELECT * FROM users u JOIN billing_invoices b ON u.id = b.user_id WHERE u.status = 'active';
```

### Deep Import Violations
Importing functions from private directories of other modules.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Importing from private folder structure
import { calculateTax } from '../billing/domain/private/tax-calculator';
```

---

## 7. Scaling Considerations
* **Module Compilation Checkers:** Integrate automated toolsets that enforce folder structure checks.
* **Database Schema Partitioning:** Map database tables to distinct schemas in PostgreSQL (e.g. `billing.invoices`, `ordering.orders`) rather than throwing all tables into the default `public` schema. This prepares schemas for isolation physically and logically.

---

## 8. Production Checklist
- [ ] Module schema definitions separation verified at DB level.
- [ ] Direct database access between different modules is prohibited.
- [ ] Public client services defined for all cross-module invocation.
- [ ] Configuration paths for Dependency Cruiser or custom boundary checks are committed.
- [ ] All major architectural alterations documented via an approved RFC.
- [ ] Circular dependencies between modules resolved and banned.

---

## 9. Real-World Examples

Below is a production-grade configuration file (`.dependency-cruiser.js`) designed to automatically enforce boundary rules in a Modular Monolith. Running `dependency-cruiser` in CI will fail the build if a developer violates module isolation rules.

```javascript
module.exports = {
  forbidden: [
    {
      name: 'no-cross-module-private-imports',
      severity: 'error',
      summary: 'Prevent importing from private directories of other modules.',
      from: { path: '^src/modules/([^/]+)/' },
      to: {
        path: '^src/modules/([^/]+)/',
        // Rule: Only allow importing from another module's public index.ts or client file
        pathNot: [
          '^src/modules/$1/', // Self-imports are allowed
          '^src/modules/[^/]+/index\\.ts$', // Public entry point
          '^src/modules/[^/]+/client/.*$' // Public client contracts
        ]
      }
    },
    {
      name: 'no-infrastructure-leakage',
      severity: 'error',
      summary: 'Domain logic must not import from the infrastructure layer of other modules.',
      from: { path: '^src/modules/([^/]+)/domain/' },
      to: {
        path: '^src/modules/(?!$1)/.+/infrastructure/'
      }
    },
    {
      name: 'no-circular-dependencies',
      severity: 'error',
      summary: 'Detect and prevent circular dependencies.',
      from: {},
      to: {
        circular: true
      }
    }
  ],
  options: {
    doNotFollow: {
      path: 'node_modules'
    },
    tsPreTransform: true
  }
};
```

To run this inside your workspace CI pipeline, you would execute:
```bash
npx depcruise --config .dependency-cruiser.js src
```
