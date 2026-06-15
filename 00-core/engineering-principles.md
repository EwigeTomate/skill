# Engineering Principles

## 1. Purpose
Building software is relatively easy; maintaining and scaling it is hard. The purpose of this guide is to establish a shared, uncompromising engineering philosophy. It is designed to prevent "Resume-Driven Development" (RDD), premature optimization, and the needless fragmentation of systems into microservices before there is a clear organizational or technical need. 

By defining strict, pragmatic defaults, this playbook eliminates decision fatigue and ensures that all applications built under this framework remain simple, robust, secure, and cheap to run, while retaining a clear path to scale.

---

## 2. Core Principles

### I. Modular Monolith First
We build modular monoliths. We do not build microservices by default. A monolith is easier to deploy, test, refactor, and debug. Modules must have strict boundaries, communicating through defined APIs (in-memory function calls or events) rather than direct database queries across domains. 

### II. PostgreSQL as the Default Storage Engine
Before reaching for MongoDB, Elasticsearch, or a dedicated message queue, utilize PostgreSQL. Modern Postgres is a relational database, a highly efficient document store (via `JSONB`), a spatial database (via `PostGIS`), and an extremely fast queue runner (via `SKIP LOCKED` or advisory locks). Keep your state in one database until database resource limits (CPU/IOPS) are reached.

### III. Keep the Stack "Boring" and Reliable
We prioritize proven technology with large communities, excellent tooling, and simple operations:
*   **Backend & Frontend**: TypeScript, Node.js, Next.js, and Express/Fastify.
*   **Caching & State**: Redis.
*   **Infrastructure**: Docker, GitHub Actions, AWS/Hetzner, Cloudflare, Sentry, and OpenTelemetry.

### IV. Optimize for Developer Velocity and Simple Operations
A single, robust server (VPS, EC2, Render, or Fly.io) with Docker can comfortably serve millions of daily requests when properly configured. We avoid Kubernetes, service meshes, and distributed tracing until the engineering organization spans dozens of developers across multiple autonomous teams.

---

## 3. Decision Framework

Use the following decision matrix to determine when to introduce new infrastructure or architectural complexity:

| Scenario / Requirement | Recommended Approach | Justification |
| :--- | :--- | :--- |
| **New product or feature** | Modular Monolith | Keeps deployment simple, enables easy refactoring, avoids network latency. |
| **Asynchronous background tasks** | Postgres-based Queue (e.g., `pg-boss` or custom `SKIP LOCKED`) | Reuses existing DB transaction boundary; transactional safety out-of-the-box. |
| **High-throughput, low-latency queues** | Redis (BullMQ) | Higher performance than Postgres, supports rate-limiting, delay queues, and low overhead. |
| **Relational & semi-structured data** | PostgreSQL + JSONB columns | Schema flexibility where needed, combined with strict relations where critical. |
| **Text search requirements** | PostgreSQL `tsvector` / trigram indexes | Avoids maintaining an Elasticsearch cluster until advanced scoring/relevance is needed. |
| **Infrastructure scaling (CPU/Memory)** | Vertical Scale (Scale Up VPS) | Upgrading a single instance takes seconds, costs less than cluster management, and has no latency overhead. |

```mermaid
graph TD
    A["New Tech/Infra Request"] --> B{"Can Postgres/Redis do it?"}
    B -- "Yes" --> C["Use Postgres or Redis (Keep Stack Simple)"]
    B -- "No" --> D{"Is traffic > 10k req/sec OR team > 30 engineers?"}
    D -- "Yes" --> E["Evaluate Specialized Tech (ES, Kafka, K8s)"]
    D -- "No" --> F["Find standard SQL/JS solution (Postgres extension, NPM)"]
    
    style C fill:#059669,stroke:#064e3b,stroke-width:2px,color:#fff
    style E fill:#d97706,stroke:#78350f,stroke-width:2px,color:#fff
    style F fill:#4f46e5,stroke:#312e81,stroke-width:2px,color:#fff
```

---

## 4. Recommended Defaults

These are our non-negotiable tech stack defaults for starting any new project:

| Category | Default Technology | Configuration/Library Standard |
| :--- | :--- | :--- |
| **Runtime & Language** | Node.js (LTS), TypeScript | Strict TypeScript configuration (`strict: true`). |
| **Application Layer** | Next.js (App Router) or Fastify | Use Fastify for API-only backends; Next.js for full-stack apps. |
| **Primary Database** | PostgreSQL | Use Prisma or Drizzle ORM, with pool sizes tuned to CPU cores. |
| **Task Queue** | BullMQ (Redis-backed) | Ensure job idempotency. |
| **Containerization** | Docker + Docker Compose | Multi-stage Dockerfiles, non-root users. |
| **CI/CD** | GitHub Actions | Automated linting, test suite, and semantic releases. |
| **Observability** | Sentry + OpenTelemetry | Log to stdout as structured JSON. |

---

## 5. Tradeoffs

Choosing a modular monolith and a simple stack involves clear engineering decisions:

### Monolith-First Approach
*   **Pros**: Zero network overhead between domains, atomic database transactions across modules, simple CI/CD pipelines, single deployment target.
*   **Cons**: Codebase size can grow large, requires discipline to prevent tight coupling, a crash in one module can crash the entire process (mitigated by process clustering/monitors).

### Postgres-Centric Storage
*   **Pros**: Single source of truth, database backups are simple, transactions cover all writes, no synchronization lag between DB and search engines.
*   **Cons**: Complex queries can consume DB CPU, full-text search is less powerful than Elasticsearch/Algolia, scaling DB requires careful index planning.

---

## 6. Anti-Patterns

Avoid these common engineering pitfalls:

1.  **Resume-Driven Infrastructure**: Introducing Kubernetes, Kafka, or microservices to a codebase with low traffic just because they look good on a resume.
2.  **Cross-Module Database Joins**: Direct joins between tables belonging to different business domains in a modular monolith. This prevents future service extraction.
3.  **NoSQL for Relational Data**: Using MongoDB or DynamoDB for data structures that require complex relational integrity, forcing you to write slow join logic in application code.
4.  **Bypassing Database Constraints**: Putting all validation in application code instead of using `NOT NULL`, `FOREIGN KEY`, `CHECK`, and `UNIQUE` constraints in the database.

---

## 7. Scaling Considerations

A modular monolith can scale to handle massive traffic using the following path:
1.  **Vertical Scaling**: Upgrading the single node (e.g., from 4 vCPUs to 64 vCPUs on a VPS or cloud provider). This solves 90% of scaling limits instantly.
2.  **Read Replicas**: Directing read-only traffic to one or more database replicas, freeing up primary DB resources for writes.
3.  **Application Statelessness**: Ensuring no local state (like sessions or files) is stored on the server disk. Use Redis for session stores and AWS S3/Cloudflare R2 for uploads. This allows running multiple instances behind a simple Load Balancer (Nginx/HAProxy/Cloudflare).

---

## 8. Production Checklist

- [ ] Codebase is organized into clear domains/modules (no spaghetti references).
- [ ] Database queries do not join tables across different domain boundaries.
- [ ] No local state is kept on the server (sessions in Redis, media on object storage).
- [ ] Database tables have appropriate constraints (`FOREIGN KEY`, `NOT NULL`, `CHECK`).
- [ ] Dockerfiles utilize multi-stage builds and run as a non-root user.
- [ ] Monitoring and logging write structured JSON to stdout.

---

## 9. Real-World Examples

### A. Strict Modular Monolith Directory Structure
This structure ensures that boundaries are enforced at the folder level.

```text
src/
├── core/                  # Shared infrastructure (DB connection, Logger, etc.)
│   ├── database.ts
│   └── logger.ts
├── modules/               # Domain modules
│   ├── users/
│   │   ├── users.service.ts
│   │   ├── users.controller.ts
│   │   └── users.repository.ts
│   ├── orders/
│   │   ├── orders.service.ts
│   │   ├── orders.controller.ts
│   │   └── orders.repository.ts
│   └── billing/           # Communicates with orders only via events/interfaces
│       ├── billing.service.ts
│       └── billing.listener.ts
└── index.ts               # Application entry point
```

### B. Standard Docker Compose for Local & Simple VPS Deployment
A complete, production-ready starting point containing Fastify, Postgres, and Redis.

```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:postgres_secure_pass@db:5432/app_db?schema=public
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: always

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres_secure_pass
      - POSTGRES_DB=app_db
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always

  redis:
    image: redis:7-alpine
    volumes:
      - redisdata:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: always

volumes:
  pgdata:
  redisdata:
```

### C. Standard Database Connection Pool Config (TypeScript)
Properly configuring pools and timeouts ensures database safety under load.

```typescript
import { Pool } from 'pg';
import { logger } from './logger';

// Retrieve values from environment with sane production defaults
const connectionString = process.env.DATABASE_URL;
const maxConnections = parseInt(process.env.DB_POOL_MAX || '20', 10);
const idleTimeoutMillis = parseInt(process.env.DB_IDLE_TIMEOUT || '30000', 10);
const connectionTimeoutMillis = parseInt(process.env.DB_CONN_TIMEOUT || '2000', 10);

export const dbPool = new Pool({
  connectionString,
  max: maxConnections,
  idleTimeoutMillis,
  connectionTimeoutMillis,
});

dbPool.on('error', (err) => {
  logger.error('Unexpected error on idle database client', err);
});

export async function query(text: string, params?: any[]) {
  const start = Date.now();
  try {
    const res = await dbPool.query(text, params);
    const duration = Date.now() - start;
    logger.debug('Executed query', { text, duration, rows: res.rowCount });
    return res;
  } catch (error) {
    logger.error('Database query error', { text, error });
    throw error;
  }
}
```
