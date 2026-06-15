# Project Planning

## 1. Purpose
The fastest way to fail a project is to start writing code before defining success. Without a written specification, engineers default to making assumptions, resulting in scope creep, broken API contracts, database migration issues, and delayed launches. 

This guide defines our standard process for project planning, feature specification, and milestone definition. It bridges the gap between high-level business requirements and production-ready code by providing templates and planning structures that align both human engineers and AI coding agents.

---

## 2. Core Principles

### I. Specifications Before Implementation
No code (outside of a localized prototype) should be written until a written specification or design document is approved. The spec must define the API schemas, database migrations, and boundary edge cases.

### II. Incremental, Non-Breaking Deliveries
Projects must be broken down into vertical slices (milestones) that can be merged into the main branch safely. We use feature flags, backward-compatible migrations, and decoupled endpoints to prevent long-lived branch merges.

### III. Hard Boundaries on Scope
Every planning document must explicitly define what is **Out of Scope**. This is a defense mechanism against creeping complexity and ensures the team remains focused on shipping the Minimum Viable Product (MVP).

### IV. Define the Rollback Plan Upfront
Before deploying a project, we must know how to undo it. If a migration is run, we must have the rollback script. If a service is deployed, we must have the rollback version ready.

---

## 3. Decision Framework

Use the following framework to size the planning phase based on the scope of the request:

```mermaid
graph TD
    A["User Prompt / Feature Request"] --> B{"Scope Sizing"}
    B -- "< 2 Days (e.g., Add API Field)" --> C["Write simple PR description with brief spec"]
    B -- "2 - 10 Days (e.g., Add Webhooks)" --> D["Write a Feature Spec Doc"]
    B -- "> 10 Days (e.g., Multi-tenancy)" --> E["Write a full RFC/Design Doc + Phased Plan"]
    
    C --> F["Implement & Merge"]
    D --> F
    E --> G["Review meeting / ADR approval"]
    G --> F
```

### Feature Phase Selection Tree
*   **IF** the change impacts existing database tables, **THEN** require a two-phase schema migration plan (Phase 1: Add columns, Phase 2: Deprecate old columns). See [Migrations](../02-database/migrations.md).
*   **IF** the change integrates a third-party API (e.g., Stripe, Sendgrid), **THEN** require local mock/sandbox specifications and offline test definitions.
*   **IF** the feature involves background processes, **THEN** design the task payload and idempotency key constraints first.

---

## 4. Recommended Defaults

### Design Doc Template (`docs/designs/YYYY-MM-DD-feature-name.md`)
Every medium-to-large project must start with this template:

```markdown
# Design Doc: [Feature Name]

*   **Author**: [Your Name]
*   **Status**: [Draft | In Review | Approved]
*   **Target Release**: [Milestone/Date]

## 1. Executive Summary
Provide a high-level summary of the feature, the pain point it solves, and the business goals.

## 2. User Experience & Flows
Describe the user actions, UI layouts (if applicable), and system state changes.

## 3. Technical Architecture
### Data Model & Migrations
Include the raw SQL schema changes or Drizzle/Prisma schema changes. Specify all constraints.

### API Specifications
List endpoints, request headers, request bodies, and success/error responses in JSON.

### Background Job Specifications
Define task queue payloads, execution retries, and failure states.

## 4. Security & Compliance
*   **Permissions**: How is authorization enforced? (RBAC/ABAC check points).
*   **Data Isolation**: Are tenant boundaries respected?

## 5. Phased Milestones
*   **Phase 1**: Database schema & Core interfaces (No user impact, merged behind feature flag).
*   **Phase 2**: Backend API endpoints & Worker logic.
*   **Phase 3**: Frontend UI and validation integration.
*   **Phase 4**: Migration of legacy data & Feature flag activation.

## 6. Out of Scope
*   [Detail what will NOT be built during this cycle]
```

---

## 5. Tradeoffs

### Heavy Planning vs. Rapid Prototyping
*   **Upfront Planning**:
    *   *Pros*: Eliminates rewrite loops, forces developers to think through edge cases, ensures clean integration boundaries.
    *   *Cons*: Delays the start of coding, can feel overly bureaucratic for small teams, specifications may become obsolete during development if user feedback shifts.
*   **Rapid Prototyping (Spikes)**:
    *   *Pros*: Fast learning, quick UI visual feedback, discovers unknown technical hurdles.
    *   *Cons*: Often leads to messy code being pushed directly to production, lacks documentation, results in architectural inconsistency.
*   *Our Balance*: We allow "Spikes" in isolated branches to learn, but they must be discarded and replaced by a formal design document before merging.

---

## 6. Anti-Patterns

1.  **The Code-First Spec**: Writing code and then generating the design document from the finished implementation simply to pass a review.
2.  **The Big Bang Branch**: Working on a major feature for weeks in a single branch and attempting to merge thousands of lines of changes at the end.
3.  **Missing "Out of Scope" Definitions**: Allowing a 2-week project to stretch to 3 months because "as we built it, we realized we should also add feature X, Y, and Z."
4.  **Implicit Contracts**: Assuming frontend developers, backend developers, and AI agents know the exact JSON payloads without documenting them explicitly in the spec first.

---

## 7. Scaling Considerations

When scaling the planning process as the engineering team expands:
1.  **RFC Process**: Design docs should be circulated as **Request For Comments (RFC)** to other teams via pull requests. Anyone can review, comment, and suggest optimizations.
2.  **API Versioning**: When planning API changes in a scaled system, design docs must detail backward-compatibility strategies (e.g., maintaining `v1` routes while implementing `v2`).
3.  **CI Validation**: Link feature tickets to PRs and check that all planned migrations match the schema configurations in main before they are deployed.

---

## 8. Production Checklist

- [ ] Design document is written and merged to `docs/designs/`.
- [ ] Explicit database migration statements (and rollbacks) are defined.
- [ ] API contracts are documented in JSON schema format.
- [ ] Security validation points (RBAC/ABAC permissions) are specified.
- [ ] The phased milestone table is defined with clear, small PR boundaries.
- [ ] Out-of-scope boundaries are clearly outlined.
- [ ] Rollback steps are defined and tested in staging.

---

## 9. Real-World Examples

### Project Plan: Multi-Tenant Subscription System
Below is a concrete, production-grade project planning document for adding Stripe subscriptions to a SaaS application.

```markdown
# Design Doc: Multi-Tenant Subscription System

*   **Author**: Jane Developer
*   **Status**: Approved
*   **Target Release**: Q3 Sprint 2

## 1. Executive Summary
We need to restrict access to our application features based on the tenant's current subscription plan (Free, Pro, Enterprise). This requires integrating Stripe Billing, saving subscription state locally in Postgres, and enforcing middleware checks.

## 2. Technical Architecture
### Database Schema Design
We will add a `tenant_subscriptions` table linked to our `tenants` table.

```sql
CREATE TYPE subscription_status AS ENUM ('active', 'trailing', 'past_due', 'canceled', 'incomplete');

CREATE TABLE tenant_subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    stripe_subscription_id VARCHAR(255) UNIQUE NOT NULL,
    stripe_customer_id VARCHAR(255) NOT NULL,
    status subscription_status NOT NULL,
    plan_tier VARCHAR(50) NOT NULL, -- 'free', 'pro', 'enterprise'
    current_period_end TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_tenant_subscriptions_tenant_id ON tenant_subscriptions(tenant_id);
```

### API Contracts
*   **POST /api/v1/billing/checkout**: Initiates Stripe session.
    *   *Request*: `{ "planTier": "pro" }`
    *   *Response (200)*: `{ "checkoutUrl": "https://checkout.stripe.com/..." }`
*   **POST /api/v1/billing/webhook**: Stripe event processor.
    *   *Request*: Raw Stripe payload (verified via webhook signature).
    *   *Response (200)*: `{ "received": true }`

## 3. Phased Milestones

### Phase 1: Database Migration & Schema Config
*   Add `tenant_subscriptions` table.
*   Deploy migration to production. No application code changes run yet.
*   *PR Size*: +40 lines.

### Phase 2: Webhook Endpoint & Background Job
*   Create Webhook endpoint `/api/v1/billing/webhook` to process events (`customer.subscription.updated`, etc.).
*   Enqueue event payload to BullMQ for asynchronous database updates.
*   Write unit tests with mock Stripe signatures.
*   *PR Size*: +200 lines.

### Phase 3: Access Middleware & UI
*   Create Express/Fastify middleware `requireSubscription('pro')` that checks DB state.
*   Build Subscription settings page in Next.js showing current plan and update checkout button.
*   *PR Size*: +350 lines.

## 4. Out of Scope
*   Metered usage billing (we charge flat monthly/yearly rates only for this release).
*   Direct invoice PDFs served from our server (we redirect users to Stripe's Customer Portal).
```
