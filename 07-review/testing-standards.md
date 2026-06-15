# Testing Standards & Test Strategies

## 1. Purpose
This playbook defines the standards for writing unit, integration, and end-to-end (E2E) tests. A high-quality test suite guarantees feature correctness, prevents regressions under active refactoring, and ensures API security compliance, without creating operational friction or slowing down developer velocity.

---

## 2. Core Principles
* **Test Isolation**: Every test run must be completely isolated. Never share state, global database connections, or cache contexts between tests. Set up and clean up all state before and after each test case.
* **Deterministic Execution**: Tests must be deterministic. Avoid mock times using unstable timers, sleep statements (`setTimeout`), or dependencies on external networks/API endpoints.
* **Write Tests at the Correct Level**: Optimize test speed and coverage by choosing the right level (Unit vs. Integration vs. E2E).
* **Mock Externals, Validate Internals**: Mock third-party SaaS APIs (Stripe, Twilio, OpenAI). Do *not* mock the internal database, transactional boundaries, or primary message queues in integration tests.

---

## 3. Decision Framework

### When to write a Unit Test vs. Integration Test

```mermaid
graph TD
    A[New Code / Feature] --> B{Does it interact with DB, network, or filesystem?}
    B -- Yes --> C{Is it third-party or infrastructure-heavy?}
    B -- No --> D[Write Unit Test - fast, pure logic]
    C -- Yes --> E[Write Integration Test with Mocked API client / MSW]
    C -- No --> F[Write Integration Test using Testcontainers / Real Test DB]
```

| Dimension | Unit Test | Integration Test | E2E / Flow Test |
| :--- | :--- | :--- | :--- |
| **Speed** | Extremely Fast (< 10ms) | Moderate (100ms - 2s) | Slow (5s - 30s) |
| **Database** | Mocked or None | Real (Test DB or Testcontainers) | Real (Test DB) |
| **External APIs** | Mocked | Mocked (using MSW or Nock) | Mocked or Sandbox env |
| **Confidence Level**| Low (only isolated logic) | High (validates persistence & flow) | Very High (verifies full stack) |

---

## 4. Recommended Defaults

### Testing Stack
* **Runtime & Test Runner**: **Vitest** (for fast ESM-native execution) or **Jest**.
* **Integration Sandbox**: **Testcontainers** (Node.js version) to spin up ephemeral PostgreSQL and Redis instances for integration suites.
* **API Mocking**: **MSW (Mock Service Worker)** to intercept network requests at the fetch/http layer instead of mocking SDKs.

---

## 5. Tradeoffs

### DB Mocking (Prisma/Drizzle Mock) vs. Testcontainers (Real Database)
* **ORM Mocking (e.g. `jest-mock-extended`):**
  * *Pros*: Extremely fast, requires no local Docker daemon.
  * *Cons*: Frequently misses database constraint violations (`NOT NULL`, `FOREIGN KEY`), indexing issues, or database-specific JSONB query failures, leading to false confidence.
* **Testcontainers (Real Database - Recommended for persistence layers):**
  * *Pros*: Runs actual SQL queries against the target engine version (PostgreSQL 16). Catches schema, type, and transaction bugs.
  * *Cons*: Requires Docker; adds boot overhead (1-3 seconds once per test suite run).

---

## 6. Anti-Patterns
* **Using `sleep()` or `setTimeout()` to wait for Async Operations**:
  * *Bad*: `await new Promise(resolve => setTimeout(resolve, 500)); expect(job.status).toBe('done');` (Flaky on slow CI servers).
  * *Good*: Use pollers with maximum limits (e.g. `await vi.waitFor(() => expect(job.status).toBe('done'), { timeout: 2000 });`).
* **Global Test Database Pollution**: Leaving test database records behind, causing subsequent tests to fail due to duplicate key or unique constraint errors.
* **Mocking the Code Under Test**: Over-mocking internal helper functions inside the tested domain, resulting in tests checking that the mock was called rather than checking actual logical outcomes.

---

## 7. Scaling Considerations
* **Parallel Execution with Database Isolation**: When running tests in parallel, assign a unique database name or schema to each thread (e.g., `test_db_worker_1`, `test_db_worker_2`) to prevent concurrent write collisions.
* **Mock Service Worker (MSW) Centralization**: Define third-party API mocks in a single `src/test/mocks/handlers.ts` file. This centralizes external contracts (like Stripe checkout or Auth0 token requests) and makes updates easy when external APIs change.

---

## 8. Production Checklist
- [ ] Integration tests automatically provision an isolated database instance.
- [ ] External network queries are blocked by default in tests (e.g., via firewall or Mock Service Worker rules).
- [ ] Database teardown procedures truncate all tables before/after each test run.
- [ ] No hardcoded secrets or production API keys are included in test environments.
- [ ] Flaky tests are systematically isolated, debugged, and fixed (never ignored/skipped long-term).

---

## 9. Real-World Examples

### A. Database Integration Test with Testcontainers & Drizzle (TypeScript)
This script demonstrates how to set up an isolated PostgreSQL instance for testing repository database operations.

```typescript
import { afterAll, beforeAll, beforeEach, describe, expect, it } from 'vitest';
import { PostgreSqlContainer, StartedPostgreSqlContainer } from '@testcontainers/postgresql';
import { Pool } from 'pg';
import { drizzle } from 'drizzle-orm/node-postgres';
import { migrate } from 'drizzle-orm/node-postgres/migrator';
import { users } from '../src/db/schema';

describe('Users Repository Integration Test', () => {
  let container: StartedPostgreSqlContainer;
  let pool: Pool;
  let db: ReturnType<typeof drizzle>;

  beforeAll(async () => {
    // 1. Spin up ephemeral production-identical PostgreSQL container
    container = await new PostgreSqlContainer('postgres:16-alpine')
      .withDatabase('test_db')
      .withUsername('test_user')
      .withPassword('test_pass')
      .start();

    // 2. Initialize connection pool
    pool = new Pool({
      connectionString: container.getConnectionString(),
    });

    db = drizzle(pool);

    // 3. Run migrations on the container DB before executing tests
    await migrate(db, { migrationsFolder: './drizzle' });
  }, 15000); // 15s timeout for container pull/boot

  afterAll(async () => {
    await pool.end();
    await container.stop();
  });

  beforeEach(async () => {
    // Truncate tables to ensure fresh test isolation
    await pool.query('TRUNCATE TABLE users CASCADE;');
  });

  it('should successfully persist a user account', async () => {
    const newUser = {
      email: 'test@example.com',
      organizationName: 'Acme Corp',
    };

    // Insert using real database rules
    const result = await db.insert(users).values(newUser).returning();

    expect(result).toHaveLength(1);
    expect(result[0].id).toBeDefined();
    expect(result[0].email).toBe(newUser.email);
  });
});
```

### B. Mocking External API Call using MSW (Mock Service Worker)
This template shows how to mock an external billing gateway request (Stripe) during integration testing.

```typescript
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';
import { beforeAll, afterAll, afterEach, describe, expect, it } from 'vitest';
import { createBillingSession } from '../src/services/billing';

// 1. Define network interception handlers
const handlers = [
  http.post('https://api.stripe.com/v1/checkout/sessions', () => {
    return HttpResponse.json({
      id: 'cs_test_abc123',
      url: 'https://checkout.stripe.com/c/pay/cs_test_abc123',
      status: 'open',
    });
  }),
];

const server = setupServer(...handlers);

describe('Billing Service Client', () => {
  // Start interception before running tests
  beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
  
  // Clean up mock states after each test run
  afterEach(() => server.resetHandlers());
  
  // Shut down interceptor once done
  afterAll(() => server.close());

  it('should retrieve a valid checkout URL from payment gateway', async () => {
    const session = await createBillingSession({
      tenantId: 'tenant-123',
      priceId: 'price_premium',
    });

    expect(session.id).toBe('cs_test_abc123');
    expect(session.url).toContain('checkout.stripe.com');
  });
});
```
