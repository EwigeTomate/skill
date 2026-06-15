# Architecture Decision Framework

## 1. Purpose
Engineering is the practice of balancing tradeoffs. Without a structured framework, architectural decisions are often made based on current hypes, personal preferences, or short-term convenience. This leads to architectural drift, technical debt, and team confusion when engineers try to understand *why* a particular system was built a certain way years down the line.

This guide provides a formal framework for choosing technical solutions and documenting those choices using **Architecture Decision Records (ADRs)**. It ensures all choices align with our modular monolith and simple operations philosophy.

---

## 2. Core Principles

### I. Minimally Viable Complexity (MVC)
We select the simplest tool that satisfies both functional and non-functional requirements. If a relational database can handle our queue or search requirements, we do not provision separate message brokers or search clusters.

### II. Reversibility (One-Way vs. Two-Way Doors)
*   **Two-Way Doors**: Decisions that can be easily reversed (e.g., choice of JSON parser, validation library, or modular file structure). These should be made quickly with minimal process.
*   **One-Way Doors**: Decisions that are hard or expensive to undo (e.g., choice of primary database, multi-tenant database isolation model, or breaking a monolith into separate processes). These require a formal ADR and team review.

### III. Data Safety and Consistency First
Architectures must favor strict transaction integrity and data durability. We reject eventual consistency and distributed locks unless synchronous, single-node transactional updates are physically impossible.

### IV. Documented Context over Dogma
There is no single "correct" architecture. Every choice has a cost. The goal of this framework is to explicitly document the context, alternatives, and costs chosen at a specific point in time.

---

## 3. Decision Framework

When faced with a significant architectural decision (a "One-Way Door"), follow this structured flow:

```mermaid
graph TD
    A["Identify Design Choice"] --> B{"Is it a Hard-to-Reverse decision?"}
    B -- "No (Two-Way Door)" --> C["Decide quickly, implement, and document in Code Review"]
    B -- "Yes (One-Way Door)" --> D["Write a Draft ADR"]
    D --> E["List 2-3 Viable Alternatives & Cost Matrix"]
    E --> F["Evaluate against 'Boring Stack' Defaults"]
    F --> G["Submit ADR for Team Review & Approval"]
    G --> H["Merge ADR to /docs/adr/ and begin implementation"]
    
    style C fill:#34d399,stroke:#059669,stroke-width:2px,color:#000
    style H fill:#60a5fa,stroke:#2563eb,stroke-width:2px,color:#000
```

### Architectural Evaluation Matrix

Use the table below to evaluate potential technologies:

| Criteria | Pass Condition | Fail Condition |
| :--- | :--- | :--- |
| **Operational Overhead** | Can be run inside Docker; does not require specialized SaaS or managed clusters. | Requires custom Kubernetes operators, dedicated infra teams, or complex clustering. |
| **Debuggability** | Standard stack traces, local reproduction steps, clear error codes. | Distributed state, non-deterministic execution, silent failures. |
| **Ecosystem Maturity** | Production-tested for >3 years; rich NPM/Docker community. | Alpha/Beta libraries, proprietary frameworks, low community adoption. |
| **Alignment with Defaults** | Fits into our modular monolith structure and PostgreSQL storage layer. | Forces immediate split of data layers or introduces multiple sources of truth. |

---

## 4. Recommended Defaults

### The ADR Standard
All architectural records must be kept in the repository under the `docs/adr/` directory. Files must be written in Markdown and named sequentially: `docs/adr/NNNN-title.md` (e.g., `docs/adr/0001-use-postgres-for-queues.md`).

### ADR Markdown Template
```markdown
# ADR [Number]: [Descriptive Title]

*   **Status**: [Proposed | Accepted | Superceded by ADR-XXXX | Rejected]
*   **Deciders**: [List of engineers involved]
*   **Date**: [YYYY-MM-DD]

## 1. Context and Problem Statement
What is the problem we are trying to solve? Describe the operational context, current limitations, and business drivers.

## 2. Decision Drivers
*   [e.g., High availability, low operational overhead, ease of development, cost]

## 3. Considered Options
*   **Option 1**: [Description of Option 1]
*   **Option 2**: [Description of Option 2]
*   **Option 3**: [Description of Option 3]

## 4. Decision Outcome
Chosen Option: **[Chosen Option]**, because [reasoning matching decision drivers].

### Positive Consequences
*   [What goes right?]

### Negative Consequences / Tradeoffs
*   [What becomes harder? What technical debt is incurred?]

## 5. Pros and Cons of Options

### Option 1
*   **Pros**: [List pros]
*   **Cons**: [List cons]
*   ...
```

---

## 5. Tradeoffs

### Implementing an ADR Process
*   **Pros**: Prevents architectural regression, onboarded engineers can read the history of the codebase design, aligns team expectations, reduces debates during pull request reviews.
*   **Cons**: Introduces initial friction to the design process, requires discipline to maintain, can slow down early-stage discovery if applied to "Two-Way Doors."

---

## 6. Anti-Patterns

1.  **The Silent Pivot**: Changing a core architectural pattern (e.g., shifting from relational schema to document-oriented structure in Postgres) inside a regular feature PR without notifying the team or writing an ADR.
2.  **Post-Hoc ADRs**: Writing an ADR months after a technology has already been merged to main, purely to check a compliance box.
3.  **Dogmatic Architecture**: Rejecting a tool or library because "it's not on the recommended defaults list" when it is the only viable way to satisfy a critical constraint.
4.  **Bikeshedding on Two-Way Doors**: Spending hours debating variable naming, folder layout, or minor helper libraries instead of implementing a quick prototype.

---

## 7. Scaling Considerations

As the engineering team grows from 1 to 50+ developers:
1.  **ADR Ownership**: Introduce an **Architecture Review Board (ARB)** or designate domain owners to approve ADRs, preventing decision bottlenecks.
2.  **Deprecations**: When a decision is reversed, change the status of the old ADR to `Superceded` and explicitly link it to the new ADR. Never delete old ADRs.
3.  **Templates and Linters**: Automate the creation of ADRs using CLI generators and check that no PR alters core infrastructure files without a corresponding ADR link.

---

## 8. Production Checklist

- [ ] The decision has been classified as a "One-Way Door."
- [ ] An ADR draft is created under `docs/adr/NNNN-title.md`.
- [ ] At least two alternative approaches were thoroughly analyzed.
- [ ] Operational overhead and hosting costs were estimated.
- [ ] The ADR has been reviewed and signed off by at least one other engineer.
- [ ] The status of any superceded ADRs has been updated.

---

## 9. Real-World Examples

### Concrete ADR: 0002-postgres-and-bullmq-for-tasks.md
Below is a real-world, production-grade ADR showing this framework in action.

```markdown
# ADR 0002: Use Postgres and BullMQ for Background Jobs

*   **Status**: Accepted
*   **Deciders**: Jane Doe (Lead Engineer), John Smith (Senior Architect)
*   **Date**: 2026-06-15

## 1. Context and Problem Statement
We need a background task processor to handle transactional notifications (email and SMS), PDF invoice generation, and image resizing in our modular monolith application. These tasks must be executed asynchronously to avoid blocking user HTTP request-response cycles.

## 2. Decision Drivers
*   **Operational Simplicity**: Avoid adding complex, new infrastructure to our current stack (PostgreSQL + Redis).
*   **Reliability**: Support automatic retries with exponential backoff and dead-letter queues.
*   **Transactional Integrity**: Allow scheduling jobs within the same transaction database boundary when possible (e.g., user signs up, write to DB, and queue welcome email).

## 3. Considered Options
*   **Option 1: PostgreSQL-based queue (using pg-boss)**
*   **Option 2: Redis-backed queue (using BullMQ)**
*   **Option 3: External Message Broker (RabbitMQ)**

## 4. Decision Outcome
Chosen Option: **Option 2: Redis-backed queue (using BullMQ)**. 

While Option 1 is simpler operationally because it shares the PostgreSQL instance, our workloads include image manipulation and PDF rendering, which are CPU and I/O intensive. Running these queue tables inside Postgres could cause database bloat and lock contention. 

Redis is already part of our recommended defaults for session management, and BullMQ provides native rate-limiting, job delay, and parent-child dependency tracking, which fit our requirements perfectly.

### Positive Consequences
*   Fast queue performance (sub-millisecond enqueue/dequeue).
*   Rich feature set: delayed jobs, concurrency limits, UI dashboards.
*   Does not impact Postgres CPU/IOPS under heavy traffic.

### Negative Consequences / Tradeoffs
*   Loss of dual-write transactional safety: we cannot use a single SQL transaction to write to our database and commit a job to Redis. We must use the Outbox Pattern or manual compensation if a DB write fails after the job is enqueued.

## 5. Pros and Cons of Options

### Option 1: PostgreSQL-based queue (pg-boss)
*   **Pros**: Transactional safety (commit DB changes and job schedules atomically). No additional infrastructure to run.
*   **Cons**: High database bloat due to frequent writes/deletes. Lacks granular rate-limiting features.

### Option 2: Redis-backed queue (BullMQ)
*   **Pros**: High throughput. Built-in mechanisms for rate-limiting per tenant, exponential retries, and scheduled jobs.
*   **Cons**: Requires running and maintaining a Redis instance. Risk of job loss if Redis crashes and persistence (AOF/RDB) is not configured correctly.

### Option 3: External Message Broker (RabbitMQ)
*   **Pros**: Powerful routing keys, AMQP standard compliant.
*   **Cons**: Extremely high operational overhead. Requires separate clustering, monitoring, and specialized developer training.
```
