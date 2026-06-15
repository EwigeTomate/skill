# AI Agent Routing Index (`AGENT_INDEX.md`)

This index serves as the primary routing and navigation directory for AI coding agents (Claude Code, Cursor, Windsurf, Gemini, etc.). It defines **when to load**, **when to skip**, and **how to combine** the engineering guides in this playbook.

---

## 🧭 Quick Routing Matrix

When you receive a user prompt, match it against the scenarios below to find your starting points.

| User Task / Scenario | Primary Guide to Load | Secondary / Dependent Guides |
| :--- | :--- | :--- |
| **Initializing a new project** | [`00-core/project-planning.md`](./00-core/project-planning.md) | [`00-core/engineering-principles.md`](./00-core/engineering-principles.md)<br>[`08-evaluation/project-readiness-checklist.md`](./08-evaluation/project-readiness-checklist.md) |
| **Designing database schemas or tables** | [`02-database/schema-design.md`](./02-database/schema-design.md) | [`02-database/postgres-standards.md`](./02-database/postgres-standards.md)<br>[`02-database/indexing.md`](./02-database/indexing.md) |
| **Writing database migrations** | [`02-database/migrations.md`](./02-database/migrations.md) | [`02-database/postgres-standards.md`](./02-database/postgres-standards.md) |
| **Designing HTTP/REST or GraphQL APIs** | [`03-backend/api-design.md`](./03-backend/api-design.md) | [`03-backend/validation.md`](./03-backend/validation.md) |
| **Adding Authentication or Authorization** | [`03-backend/auth.md`](./03-backend/auth.md) | [`06-security/permissions.md`](./06-security/permissions.md) |
| **Implementing async background tasks** | [`03-backend/background-jobs.md`](./03-backend/background-jobs.md) | [`03-backend/queues.md`](./03-backend/queues.md) |
| **Creating a Next.js frontend page/flow** | [`04-frontend/nextjs.md`](./04-frontend/nextjs.md) | [`04-frontend/ui-architecture.md`](./04-frontend/ui-architecture.md)<br>[`04-frontend/state-management.md`](./04-frontend/state-management.md) |
| **Writing a Dockerfile or compose file** | [`05-devops/docker.md`](./05-devops/docker.md) | [`05-devops/deployment.md`](./05-devops/deployment.md) |
| **Setting up CI/CD workflows** | [`05-devops/ci-cd.md`](./05-devops/ci-cd.md) | [`06-security/secrets.md`](./06-security/secrets.md) |
| **Refactoring code or splitting services** | [`01-architecture/service-extraction.md`](./01-architecture/service-extraction.md) | [`01-architecture/modular-monolith.md`](./01-architecture/modular-monolith.md)<br>[`01-architecture/event-driven-design.md`](./01-architecture/event-driven-design.md) |
| **Evaluating architecture or security** | [`08-evaluation/architecture-scorecard.md`](./08-evaluation/architecture-scorecard.md) | [`08-evaluation/security-scorecard.md`](./08-evaluation/security-scorecard.md) |
| **Writing unit or integration tests** | [`07-review/testing-standards.md`](./07-review/testing-standards.md) | [`07-review/code-review.md`](./07-review/code-review.md) |
| **Creating reference SaaS/AI projects** | [`templates/saas-template.md`](./templates/saas-template.md) | [`templates/ai-product-template.md`](./templates/ai-product-template.md) |

---

## 🛠️ Complete Skill Registry

### 00 - Core Decision Frameworks

#### [Engineering Principles](./00-core/engineering-principles.md)
*   **Purpose**: Establishes the core philosophical foundation of the repository (Keep it Simple, Monolith-first, Postgres-centric).
*   **Load Trigger**: Load at the start of any architectural planning task to align with the core philosophy.
*   **Skip Trigger**: Skip when performing minor code edits, bug fixes, or writing scripts.
*   **Dependencies**: None.

#### [Architecture Decision Framework](./00-core/architecture-decision-framework.md)
*   **Purpose**: Formalizes the Architecture Decision Record (ADR) creation and selection of architectural patterns.
*   **Load Trigger**: Load when the user asks to choose between two structural patterns (e.g., REST vs WebSockets, SQL vs NoSQL, Monolith vs Microservices).
*   **Skip Trigger**: Skip if the architecture is already locked or if the change is a localized implementation detail.
*   **Dependencies**: [`00-core/engineering-principles.md`](./00-core/engineering-principles.md)

#### [Project Planning](./00-core/project-planning.md)
*   **Purpose**: Defines how to break down a user's prompt or epic into a technical plan (spec, design doc, phases).
*   **Load Trigger**: Load before initiating any multi-file feature implementation or starting a new repository setup.
*   **Skip Trigger**: Skip for single-file modifications or answering direct technical questions.
*   **Dependencies**: [`08-evaluation/project-readiness-checklist.md`](./08-evaluation/project-readiness-checklist.md)

---

### 01 - Architecture Patterns

#### [Modular Monolith](./01-architecture/modular-monolith.md)
*   **Purpose**: Teaches how to structure a monolithic codebase with clean module boundaries and isolated domains.
*   **Load Trigger**: Load when starting a backend project or reorganizing directory structures.
*   **Skip Trigger**: Skip if the project has already transitioned to microservices or is a small serverless utility.
*   **Dependencies**: [`00-core/engineering-principles.md`](./00-core/engineering-principles.md)

#### [Service Extraction](./01-architecture/service-extraction.md)
*   **Purpose**: Safe, zero-downtime guidelines for extracting modular monolith domains into separate services.
*   **Load Trigger**: Load when the user explicitly requests to split a monolith or spin up a new microservice.
*   **Skip Trigger**: Skip if the monolith has low traffic, low complexity, or is managed by a single developer.
*   **Dependencies**: [`01-architecture/modular-monolith.md`](./01-architecture/modular-monolith.md), [`01-architecture/event-driven-design.md`](./01-architecture/event-driven-design.md)

#### [Event-Driven Design](./01-architecture/event-driven-design.md)
*   **Purpose**: Outbox pattern, idempotency, and asynchronous messaging architectures.
*   **Load Trigger**: Load when designing integrations between different services or long-running workflows with loose coupling.
*   **Skip Trigger**: Skip for synchronous request-response loops or simple CRUD applications.
*   **Dependencies**: [`03-backend/background-jobs.md`](./03-backend/background-jobs.md), [`03-backend/queues.md`](./03-backend/queues.md)

#### [Scaling Strategy](./01-architecture/scaling-strategy.md)
*   **Purpose**: How to scale a single server to 1M+ users (vertical scaling, read replicas, database partitioning).
*   **Load Trigger**: Load when responding to "how to handle traffic spikes," load test failures, or scaling questions.
*   **Skip Trigger**: Skip for early-stage proof of concepts (< 10,000 users).
*   **Dependencies**: [`02-database/caching.md`](./02-database/caching.md), [`05-devops/deployment.md`](./05-devops/deployment.md)

#### [Distributed Systems](./01-architecture/distributed-systems.md)
*   **Purpose**: Mechanics of CAP theorem, consensus, eventual consistency, and network partitions.
*   **Load Trigger**: Load when designing multi-region architectures or writing code that crosses server boundaries.
*   **Skip Trigger**: Skip when working on single-node or single-region standard monoliths.
*   **Dependencies**: [`01-architecture/scaling-strategy.md`](./01-architecture/scaling-strategy.md)

---

### 02 - Database Engineering

#### [PostgreSQL Standards](./02-database/postgres-standards.md)
*   **Purpose**: Connection pooling, session parameters, lock management, and transaction boundaries.
*   **Load Trigger**: Load when writing raw SQL queries, configuring DB adapters (Prisma, Drizzle, pg-node), or resolving database connection bottlenecks.
*   **Skip Trigger**: Skip when using non-SQL databases (e.g. key-value stores) or in simple mock settings.
*   **Dependencies**: None.

#### [Schema Design](./02-database/schema-design.md)
*   **Purpose**: Norms for normalization, data types, naming, audit trails, and physical schema modeling.
*   **Load Trigger**: Load whenever creating or altering database tables.
*   **Skip Trigger**: Skip when updating non-schema data or writing frontend code.
*   **Dependencies**: [`02-database/postgres-standards.md`](./02-database/postgres-standards.md)

#### [Indexing](./02-database/indexing.md)
*   **Purpose**: B-Tree, GIN, Partial, Covering indexes, and query performance optimization.
*   **Load Trigger**: Load when writing queries for tables expected to grow past 50k rows, or when diagnosing slow query logs.
*   **Skip Trigger**: Skip for small lookup tables (< 1,000 rows).
*   **Dependencies**: [`02-database/postgres-standards.md`](./02-database/postgres-standards.md)

#### [Migrations](./02-database/migrations.md)
*   **Purpose**: Safe, zero-downtime schema migrations (locking hazards, backward-compatible steps).
*   **Load Trigger**: Load before writing any database migration file (SQL, Knex, Prisma, Drizzle).
*   **Skip Trigger**: Skip for initial schema bootstrapping in local-only dev environments.
*   **Dependencies**: [`02-database/schema-design.md`](./02-database/schema-design.md)

#### [Multi-Tenancy](./02-database/multi-tenancy.md)
*   **Purpose**: Database isolation strategies (Shared DB + Tenant ID vs. Schema per Tenant vs. Database per Tenant).
*   **Load Trigger**: Load when designing software meant to be sold as B2B SaaS.
*   **Skip Trigger**: Skip for B2C consumer applications with flat user hierarchies.
*   **Dependencies**: [`02-database/schema-design.md`](./02-database/schema-design.md)

#### [Caching](./02-database/caching.md)
*   **Purpose**: Cache-aside, write-through, stampede prevention, and Redis eviction policies.
*   **Load Trigger**: Load when optimizing hot data paths, session stores, or API response times.
*   **Skip Trigger**: Skip if the database can handle current request volume under 50ms without caching.
*   **Dependencies**: None.

---

### 03 - Backend Engineering

#### [API Design](./03-backend/api-design.md)
*   **Purpose**: Designing RESTful, GraphQL, or gRPC interfaces with strict error payloads, versioning, and rate-limiting.
*   **Load Trigger**: Load when creating new API routes, writing controllers, or defining external API contracts.
*   **Skip Trigger**: Skip when writing internal utilities or server-side rendered templates without API exposure.
*   **Dependencies**: [`03-backend/validation.md`](./03-backend/validation.md)

#### [Auth](./03-backend/auth.md)
*   **Purpose**: Session-based auth vs. JWT tokens, OAuth integration, and role-based permissions (RBAC).
*   **Load Trigger**: Load when implementing user authentication, tokens, API key validation, or session management.
*   **Skip Trigger**: Skip for public-only pages or basic static marketing sites.
*   **Dependencies**: [`06-security/permissions.md`](./06-security/permissions.md)

#### [Background Jobs](./03-backend/background-jobs.md)
*   **Purpose**: Running async tasks reliably (e.g. processing files, sending notifications) without blocking the HTTP loop.
*   **Load Trigger**: Load when writing logic that takes longer than 200ms to execute during a user request.
*   **Skip Trigger**: Skip for fast request-response paths.
*   **Dependencies**: [`03-backend/queues.md`](./03-backend/queues.md)

#### [Queues](./03-backend/queues.md)
*   **Purpose**: Managing message queues (Redis/BullMQ) with retry limits, concurrency limits, and dead-letter queues.
*   **Load Trigger**: Load when configuring the infrastructure for background processing.
*   **Skip Trigger**: Skip if background jobs are managed by an external serverless scheduler (e.g. Vercel Cron).
*   **Dependencies**: [`03-backend/background-jobs.md`](./03-backend/background-jobs.md)

#### [Validation](./03-backend/validation.md)
*   **Purpose**: Safe validation boundaries using Zod/Joi, sanitizing inputs, and type-safe payloads.
*   **Load Trigger**: Load when accepting user input from an API route or forms.
*   **Skip Trigger**: Skip when handling internal system types that have already been validated.
*   **Dependencies**: None.

---

### 04 - Frontend Architecture

#### [Next.js](./04-frontend/nextjs.md)
*   **Purpose**: Next.js App Router guidelines, RSC (React Server Components) vs. Client Components, data fetching, and caching.
*   **Load Trigger**: Load when writing Next.js pages, layouts, or route handlers.
*   **Skip Trigger**: Skip if the frontend is built using Vite, Astro, mobile frameworks, or static HTML.
*   **Dependencies**: [`04-frontend/ui-architecture.md`](./04-frontend/ui-architecture.md)

#### [UI Architecture](./04-frontend/ui-architecture.md)
*   **Purpose**: Design systems, atomic layout patterns, TailwindCSS conventions, and headless component integrations.
*   **Load Trigger**: Load when building visual components or layout systems.
*   **Skip Trigger**: Skip when writing headless backend microservices or API controllers.
*   **Dependencies**: None.

#### [State Management](./04-frontend/state-management.md)
*   **Purpose**: Deciding between URL state, React Context, Zustand (client state), and React Query (server state).
*   **Load Trigger**: Load when passing data across multiple non-parent/child components or managing complex UI states.
*   **Skip Trigger**: Skip for simple pages that fetch and display data in a single view.
*   **Dependencies**: [`04-frontend/nextjs.md`](./04-frontend/nextjs.md)

#### [Accessibility](./04-frontend/accessibility.md)
*   **Purpose**: WCAG 2.1 AA compliance, ARIA markup, keyboard navigation, and screen reader compatibility.
*   **Load Trigger**: Load during the final polish phase of UI components or when adding interactive elements (modals, dropdowns).
*   **Skip Trigger**: Skip for internal developer-only admin panels or pure API services.
*   **Dependencies**: [`04-frontend/ui-architecture.md`](./04-frontend/ui-architecture.md)

---

### 05 - DevOps & Deployment

#### [Docker](./05-devops/docker.md)
*   **Purpose**: Production-grade Multi-stage Dockerfiles, caching optimization, and non-root users.
*   **Load Trigger**: Load when writing or optimizing `Dockerfile` or `docker-compose.yml`.
*   **Skip Trigger**: Skip if the project runs purely on serverless platforms that do not use container files (e.g. standard Vercel deployments).
*   **Dependencies**: None.

#### [Kubernetes](./05-devops/kubernetes.md)
*   **Purpose**: When (and more importantly, *when not*) to use Kubernetes; standard configurations (Deployment, Service, HPA) if forced.
*   **Load Trigger**: Load only when deployment scale demands multi-region auto-scaling containers, or the infra team mandates it.
*   **Skip Trigger**: Skip for early-to-mid stage startups. Keep deployment to standard VPS or managed container platforms (Fly.io/ECS/Render).
*   **Dependencies**: [`05-devops/docker.md`](./05-devops/docker.md)

#### [CI/CD](./05-devops/ci-cd.md)
*   **Purpose**: GitHub Actions workflows for testing, building Docker images, security scanning, and automated deployment.
*   **Load Trigger**: Load when building or modifying files under `.github/workflows/`.
*   **Skip Trigger**: Skip for small personal projects or quick local prototypes.
*   **Dependencies**: [`06-security/secrets.md`](./06-security/secrets.md)

#### [Monitoring](./05-devops/monitoring.md)
*   **Purpose**: OpenTelemetry tracing, Prometheus metrics, Grafana dashboards, and Sentry error handling.
*   **Load Trigger**: Load when configuring system monitoring, alerts, or error reporting frameworks.
*   **Skip Trigger**: Skip if the application is not deployed in a public environment.
*   **Dependencies**: [`05-devops/logging.md`](./05-devops/logging.md)

#### [Logging](./05-devops/logging.md)
*   **Purpose**: Structured JSON logs, context injection, log levels, and request trace correlation.
*   **Load Trigger**: Load when implementing custom logger utilities or debugging distributed log tracing.
*   **Skip Trigger**: Skip if standard console outputs suffice for a local script.
*   **Dependencies**: None.

#### [Deployment](./05-devops/deployment.md)
*   **Purpose**: Blue-green, Canary, Rolling deployments, and DNS configuration (Cloudflare).
*   **Load Trigger**: Load when setting up deploy scripts or provisioning cloud instances.
*   **Skip Trigger**: Skip in local development environments.
*   **Dependencies**: [`05-devops/docker.md`](./05-devops/docker.md)

---

### 06 - Security

#### [OWASP](./06-security/owasp.md)
*   **Purpose**: Mitigations for SQL injection, XSS, CSRF, SSRF, and broken access controls.
*   **Load Trigger**: Load when building endpoints that deal with sensitive inputs or user-submitted file assets.
*   **Skip Trigger**: Skip for simple informational static content pages.
*   **Dependencies**: [`03-backend/validation.md`](./03-backend/validation.md)

#### [Secrets](./06-security/secrets.md)
*   **Purpose**: Vaults, environment file decryption, and secure runtime injection of configuration.
*   **Load Trigger**: Load when setting up environment variables, API keys, or database passwords.
*   **Skip Trigger**: Skip if the project has no third-party integrations or private databases.
*   **Dependencies**: None.

#### [Permissions](./06-security/permissions.md)
*   **Purpose**: Implementing RBAC (Role-Based Access Control) and ABAC (Attribute-Based Access Control) safely.
*   **Load Trigger**: Load when designing multi-user hierarchies or workspaces.
*   **Skip Trigger**: Skip for applications with single-tier access (e.g. personal blog).
*   **Dependencies**: [`03-backend/auth.md`](./03-backend/auth.md)

#### [Audits](./06-security/audits.md)
*   **Purpose**: Running automated static analysis (Snyk, Trivy, npm audit) and maintaining log audits.
*   **Load Trigger**: Load prior to production releases or when setting up security audit workflows in CI.
*   **Skip Trigger**: Skip for local development spikes.
*   **Dependencies**: [`05-devops/ci-cd.md`](./05-devops/ci-cd.md)

---

### 07 - Review Procedures

#### [Code Review](./07-review/code-review.md)
*   **Purpose**: Agent instructions on how to review PRs (logic errors, safety hazards, database locking).
*   **Load Trigger**: Load before submitting a PR or when reviewing code changes written by other agents/humans.
*   **Skip Trigger**: Skip for initial code generation.
*   **Dependencies**: None.

#### [Architecture Review](./07-review/architecture-review.md)
*   **Purpose**: Structured evaluation of system designs for scaling limitations and point-of-failure risks.
*   **Load Trigger**: Load during design sessions or when reviewing architecture decisions before coding.
*   **Skip Trigger**: Skip for simple bug fixes.
*   **Dependencies**: [`00-core/architecture-decision-framework.md`](./00-core/architecture-decision-framework.md)

#### [Performance Review](./07-review/performance-review.md)
*   **Purpose**: Identifying bottlenecks using Flamegraphs, query plans (EXPLAIN ANALYZE), and network waterfalls.
*   **Load Trigger**: Load when addressing user reports of slowness or high CPU usage.
*   **Skip Trigger**: Skip if application performance meets target SLA metrics (< 100ms response).
*   **Dependencies**: [`02-database/indexing.md`](./02-database/indexing.md)

#### [Testing Standards](./07-review/testing-standards.md)
*   **Purpose**: Design standards for writing unit and integration tests, mocking strategies, and containerized test setups.
*   **Load Trigger**: Load when writing tests or refactoring test configurations.
*   **Skip Trigger**: Skip when writing documentation or basic config files.
*   **Dependencies**: [`07-review/code-review.md`](./07-review/code-review.md)

---

### 08 - Evaluation & Checklists

#### [Project Readiness Checklist](./08-evaluation/project-readiness-checklist.md)
*   **Purpose**: Go/No-Go verification for new feature implementation and repository launches.
*   **Load Trigger**: Load when the user asks: "Is this codebase ready to launch?" or "Confirm readiness."
*   **Skip Trigger**: Skip during active feature iteration.
*   **Dependencies**: All review guides in `07-review/`.

#### [Architecture Scorecard](./08-evaluation/architecture-scorecard.md)
*   **Purpose**: A quantitative grading rubic (1-5 points) to score the stability and decoupling of system designs.
*   **Load Trigger**: Load when compiling a report on codebase health or presenting options to stakeholders.
*   **Skip Trigger**: Skip for MVP projects.
*   **Dependencies**: [`01-architecture/modular-monolith.md`](./01-architecture/modular-monolith.md)

#### [Security Scorecard](./08-evaluation/security-scorecard.md)
*   **Purpose**: Multi-point security assessment spanning transport, storage, authentication, and execution levels.
*   **Load Trigger**: Load when preparing for security compliance, pen tests, or production releases.
*   **Skip Trigger**: Skip during early dev spikes.
*   **Dependencies**: [`06-security/owasp.md`](./06-security/owasp.md)

#### [Deployment Readiness](./08-evaluation/deployment-readiness.md)
*   **Purpose**: Final verification of container setup, DNS, Cloudflare rules, SSL, and log forwarding.
*   **Load Trigger**: Load immediately before deploying code to production (e.g. final launch prep).
*   **Skip Trigger**: Skip for staging or local test deployments.
*   **Dependencies**: [`05-devops/deployment.md`](./05-devops/deployment.md)

---

## 📈 Recommended Agent Workflow Order

When you are given a complex task, execute your steps in this logical order:

```mermaid
graph TD
    A["00-core/project-planning<br>(Understand & Plan)"] --> B["00-core/architecture-decision-framework<br>(Design Architecture)"]
    B --> C["02-database/schema-design & indexing<br>(Design Schemas)"]
    C --> D["03-backend/api-design & auth<br>(Implement APIs)"]
    D --> E["04-frontend/nextjs & state-management<br>(Build User Interface)"]
    E --> F["05-devops/docker & ci-cd<br>(Containerize & Auto-deploy)"]
    F --> G["07-review/code-review & performance-review<br>(Verify & Optimize)"]
    G --> H["08-evaluation/project-readiness-checklist<br>(Launch Release)"]
    
    style A fill:#4f46e5,stroke:#312e81,stroke-width:2px,color:#fff
    style H fill:#059669,stroke:#064e3b,stroke-width:2px,color:#fff
```

### 1. Planning Phase (Blue)
Before writing code:
1.  Read [`00-core/project-planning.md`](./00-core/project-planning.md) to structure your research and planning.
2.  If deciding on technology or design, use [`00-core/architecture-decision-framework.md`](./00-core/architecture-decision-framework.md) to record the choices.

### 2. Design Phase
1.  Establish data storage models using [`02-database/schema-design.md`](./02-database/schema-design.md) and establish index structures with [`02-database/indexing.md`](./02-database/indexing.md).
2.  Define API contracts using [`03-backend/api-design.md`](./03-backend/api-design.md).

### 3. Implementation Phase
1.  Write database migrations following [`02-database/migrations.md`](./02-database/migrations.md).
2.  Implement business logic in backend routes, validate inputs with [`03-backend/validation.md`](./03-backend/validation.md), and handle async work with [`03-backend/background-jobs.md`](./03-backend/background-jobs.md).
3.  Implement UI features using the constraints in [`04-frontend/nextjs.md`](./04-frontend/nextjs.md) and ensure high usability with [`04-frontend/accessibility.md`](./04-frontend/accessibility.md).

### 4. Review & Deploy Phase (Green)
1.  Verify changes using [`07-review/code-review.md`](./07-review/code-review.md).
2.  Assess system readiness using [`08-evaluation/project-readiness-checklist.md`](./08-evaluation/project-readiness-checklist.md).
3.  Deploy container using [`05-devops/deployment.md`](./05-devops/deployment.md) and configure observability according to [`05-devops/monitoring.md`](./05-devops/monitoring.md).
