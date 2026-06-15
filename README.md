# AI-Engineering-Playbook 📚🤖

A collection of production-grade engineering skills, architectural decision-making frameworks, and technical standards designed for both **AI coding agents** (Claude Code, Cursor, Windsurf, Anti-Gravity, Gemini CLI) and **human engineers**.

---

## 🎯 The Philosophy: Pragmatic Scale-Up

Most startups and products do not fail because they outgrew their single-node database. They fail because they built a distributed system they couldn't debug, maintain, or deploy.

This playbook rejects premature distributed systems complexity. We design systems that are **excellent on a single server** and can later scale horizontally without requiring major architectural rewrites.

### Core Stack & Choices
*   **Architecture**: Modular Monoliths (clean domains, strict interfaces) over early microservices.
*   **Database**: PostgreSQL (for transaction safety, JSONB, GIS, relational integrity) + Redis (caching, pub/sub, jobs).
*   **Language**: TypeScript / Node.js (shared types, huge ecosystem, rapid iteration).
*   **Frontend**: Next.js App Router (Server Components, optimized streaming, Vercel-native).
*   **Deployment**: Single container (Docker) deployed to fly.io, AWS ECS, or a solid VPS, behind Cloudflare.
*   **Observability**: OpenTelemetry + Sentry (instrument everything from day one).

---

## 🧭 Repository Structure

The repository is structured to allow immediate navigation. AI agents should read the [`AGENT_INDEX.md`](./AGENT_INDEX.md) first to get structured routing instructions.

```text
AI-Engineering-Playbook/
├── README.md                           # This entrypoint
├── AGENT_INDEX.md                      # AI agent routing instructions and dependencies
│
├── 00-core/                            # Core principles and planning
│   ├── engineering-principles.md       # Philosophical base
│   ├── architecture-decision-framework.md # ADRs and trade-off systems
│   └── project-planning.md             # Breakdown and scoping rules
│
├── 01-architecture/                    # System design patterns
│   ├── modular-monolith.md             # In-process separation
│   ├── service-extraction.md           # Moving to services when ready
│   ├── event-driven-design.md          # Async event architectures
│   ├── scaling-strategy.md             # Monolithic scale-up patterns
│   └── distributed-systems.md          # CAP theorem & consistency guides
│
├── 02-database/                        # Storage and performance
│   ├── postgres-standards.md           # PG locks, connections, and pools
│   ├── schema-design.md                # Naming, keys, audits, normalization
│   ├── indexing.md                     # B-Tree, GIN, write-amplification
│   ├── migrations.md                   # Zero-downtime schema migrations
│   ├── multi-tenancy.md                # Row-level vs schema vs db isolation
│   └── caching.md                      # Cache-aside, stampede, Redis policies
│
├── 03-backend/                         # Server-side execution
│   ├── api-design.md                   # REST/GraphQL, error shapes, rate-limiting
│   ├── auth.md                         # JWT vs Session, OAuth, RBAC
│   ├── background-jobs.md              # Async reliability, outbox pattern
│   ├── queues.md                       # BullMQ/Redis worker topologies
│   └── validation.md                   # Zod schema borders & defensive code
│
├── 04-frontend/                        # User interface systems
│   ├── nextjs.md                       # App router, Server Components, SSR/ISR
│   ├── ui-architecture.md              # Component architecture, Design Systems
│   ├── state-management.md             # Zustand client state vs React Query server state
│   └── accessibility.md                # WCAG 2.1 AA compliance & keyboard nav
│
├── 05-devops/                          # Infrastructure & ops
│   ├── docker.md                       # Multi-stage, non-root, cached Dockerfiles
│   ├── kubernetes.md                   # Standard configs (only when required)
│   ├── ci-cd.md                        # GitHub Actions build/test/deploy pipelines
│   ├── monitoring.md                   # OpenTelemetry dashboard specs
│   ├── logging.md                      # Structured JSON, log correlation
│   └── deployment.md                   # Blue-Green, Canary, DNS configurations
│
├── 06-security/                        # Protection systems
│   ├── owasp.md                        # Mitigation recipes for top vulnerabilities
│   ├── secrets.md                      # Runtime key injection and encryption
│   ├── permissions.md                  # Granular access control policies
│   └── audits.md                       # Automated scanning and lockfile audits
│
├── 07-review/                          # Quality assurance
│   ├── code-review.md                  # PR review guidelines for agents
│   ├── architecture-review.md          # Peer design review structures
│   └── performance-review.md           # Flamegraphs, EXPLAIN ANALYZE, profiling
│
├── 08-evaluation/                      # Scoring & checklist metrics
│   ├── project-readiness-checklist.md  # Final release verification
│   ├── architecture-scorecard.md       # Quantitative design evaluation
│   ├── security-scorecard.md           # Quantitative security health
│   └── deployment-readiness.md         # Pre-deployment environment check
│
└── templates/                          # Ready-to-go reference architectures
    ├── saas-template.md                # Subscription SaaS boilerplate layout
    ├── marketplace-template.md         # Double-sided marketplace setup
    ├── ticketing-template.md           # High-concurrency seat-locking setup
    └── ai-product-template.md          # LLM pipeline / semantic search layout
```

---

## 🤖 For AI Coding Agents: Instruction Manual

### System Prompt Injection
When you start a new task in a project using this playbook, load [`AGENT_INDEX.md`](./AGENT_INDEX.md) and keep it in your context. It defines when to read specific files and what order to follow.

### The Rule of Relative Paths
All links within this playbook use standard relative paths (e.g. `[PostgreSQL Standards](./02-database/postgres-standards.md)`). You can easily jump from file to file by resolving these links.

### No Placeholders
Every file contains production-grade configurations or code snippets. Never generate stub functions or "TODO" placeholders in the files you modify; ensure all templates are copy-pasteable.
