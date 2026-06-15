# Deployment Playbook: Vercel, Fly.io, and AWS ECS

## 1. Purpose
Deploying software should be a boring, non-eventful procedure. Manual deployment scripts run over SSH, untested environment states, and downtime during updates are primary causes of production incidents. This playbook outlines how to deploy applications reliably and with zero downtime using Vercel (for Next.js frontends), Fly.io (for low-latency Docker deployments), and AWS ECS (for enterprise-grade scalability).

---

## 2. Core Principles
1. **Immutable Releases**: Never edit code directly on active servers. To deploy a change, build a new container image, push it to a registry, and perform a rolling replace of the old container.
2. **Environment via Configuration**: App configurations and secrets must be injected at runtime using environment variables (standard Twelve-Factor App methodology), never hardcoded or stored in version control.
3. **Automated Health Checking**: Load balancers must never route traffic to a container until its health check endpoint returns a successful `200 OK` status, guaranteeing zero-downtime during rolling updates.
4. **Isolate Database Migrations**: Run database schema migrations as a distinct, isolated step *before* starting the new application container deployment. Never let multiple boot-up containers run migrations concurrently.

---

## 3. Decision Framework

### Choosing the Right Deployment Platform

```
Is the application a Next.js / Static Frontend?
├── Yes: Use Vercel (Zero configuration, optimized Edge CDN routing)
└── No: Is the app a Dockerized Backend / Monolith?
    ├── Does it require deep integration with AWS resources (RDS, SQS, Cognito)?
    │   ├── Yes: Use AWS ECS (Fargate) (Enterprise-grade security, IAM security context)
    │   └── No: Use Fly.io or Render (Fast deployments, simple config, global locations)
```

| Feature / Metric | Vercel | Fly.io | AWS ECS (Fargate) |
| :--- | :--- | :--- | :--- |
| **Primary Target** | Next.js, static sites | Docker containers, multi-region API | Enterprise Docker workloads |
| **Configuration** | UI-driven, zero-config | `fly.toml` configuration file | AWS Console, Terraform, CloudFormation |
| **Database Locality** | Requires external DB | Supports embedded or local Postgres | Native AWS RDS VPC routing |
| **Bandwidth Cost** | High ($40 per 100GB extra) | Moderate ($0.02 - $0.15 per GB) | Low (Standard AWS egress pricing) |

---

## 4. Recommended Defaults

### Health Check Standard
Every application must expose a lightweight `/health` or `/api/health` endpoint that checks critical dependencies (e.g. database connectivity) and returns a JSON payload:

```typescript
// Next.js App Router health check route: src/app/health/route.ts
import { db } from '@/lib/db';
import { NextResponse } from 'next/server';

export async function GET() {
  try {
    // Run quick database sanity check query
    await db.$queryRaw`SELECT 1`;
    
    return NextResponse.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
    }, { status: 200 });
  } catch (error) {
    console.error('Health check failed:', error);
    return NextResponse.json({
      status: 'unhealthy',
      error: 'Database connection failed',
    }, { status: 503 });
  }
}
```

---

## 5. Tradeoffs

### Vercel vs. Self-Hosted Next.js (on Fly/AWS)
* **Vercel Pros**:
  * Unparalleled developer experience: automatic Git branch previews, edge routing optimization, and automated SSL.
  * Node.js and Edge middleware runtime boundaries are managed seamlessly.
* **Vercel Cons**:
  * High bandwidth billing rates. Bandwidth fees can spike rapidly if serving heavy assets.
  * Serverless cold starts can degrade tail latency for API calls.
* **Self-Hosted Next.js (Docker) Pros**:
  * Predictable flat-rate pricing.
  * No cold starts. The server is always running in memory.
* **Self-Hosted Next.js (Docker) Cons**:
  * You must manage CDN caching invalidations and SSL generation manually.

---

## 6. Anti-Patterns
* **Git Pull Deployments**: SSH-ing into a server and running `git pull && npm run build`. If npm installs fail or a syntax error is pulled, the active application immediately crashes, causing downtime.
* **Hardcoded Environments**: Copying a `.env` file containing database passwords into the Docker image layer during build time. This leaks secrets to any developer with access to the container registry.
* **Running Migrations on Application Boot**: Letting the primary application container execute `prisma db push` or `sequelize db:migrate` on startup. If you auto-scale and boot 5 containers concurrently, they will execute migrations at the same time, causing table locks and database corruption.

---

## 7. Scaling Considerations
* **Blue-Green Deployments**: Always maintain two identical production targets (Blue and Green). Route live traffic to Blue. Deploy new code and run health checks on Green. Once verified, switch the load balancer traffic pointer to Green, ensuring zero user impact.
* **Connection Pooling**: When deploying applications that scale horizontally (e.g. serverless functions or container replicas), use connection poolers (like Prisma Accelerate or AWS RDS Proxy) to prevent scaling containers from exhausting database connection limits.

---

## 8. Production Checklist
- [ ] Health check endpoint `/health` validates active database and key dependency connectivity.
- [ ] Database migrations are executed as a separate build step before container deployment.
- [ ] Secrets are injected via environment variables at runtime, never compiled inside images.
- [ ] Environment variables are validated on container boot; app crashes immediately if a critical key is missing.
- [ ] Container resource allocations (CPU and memory limits) are defined.
- [ ] Fallback/Rollback mechanism is tested; rollback takes less than 2 minutes to restore the previous stable image.

---

## 9. Real-World Examples

### 1. Fly.io Configuration (`fly.toml`)
A production-ready blueprint for deploying a dockerized monolith API, specifying resources, rolling update settings, and health check routing.

```toml
# fly.toml
app = "my-monolith-api"
primary_region = "iad"

[build]
  dockerfile = "Dockerfile"

[http_service]
  internal_port = 8080
  force_https = true
  auto_start_machines = true
  auto_stop_machines = "off"
  min_machines_running = 2

  # Rolling updates: deploy new machine, verify health, then stop old machine
  [http_service.concurrency]
    type = "requests"
    hard_limit = 100
    soft_limit = 80

[[services]]
  internal_port = 8080
  protocol = "tcp"

  [[services.ports]]
    handlers = ["http"]
    port = 80

  [[services.ports]]
    handlers = ["tls", "http"]
    port = 443

  # Zero downtime configuration via HTTP health checks
  [[services.http_checks]]
    interval = "10s"
    grace_period = "15s"
    method = "get"
    path = "/health"
    protocol = "http"
    timeout = "2s"
    tls_skip_verify = false
```

### 2. Isolated Deployment Migration Script (`deploy.sh`)
This script isolates the database migrations check inside the CI/CD pipeline, halting execution if migration fails before updating the container service.

```bash
#!/usr/bin/env bash
# deploy.sh
set -eo pipefail

echo "Starting deployment sequence..."

# 1. Run migrations in a temporary container before updating the main service
echo "Executing database migrations..."
docker run --rm \
  -e DATABASE_URL="$PRODUCTION_DATABASE_URL" \
  registry.example.com/my-app:latest \
  npx prisma migrate deploy

echo "Migrations executed successfully."

# 2. Trigger rolling service update on AWS ECS
echo "Deploying new task definition to AWS ECS..."
aws ecs update-service \
  --cluster production-cluster \
  --service my-app-service \
  --force-new-deployment \
  --region us-east-1

echo "Deployment completed successfully."
```

### 3. Startup Environment Variable Validator (`src/lib/config.ts`)
Ensures the application crashes immediately on boot if vital settings are missing, preventing runtime failures.

```typescript
// src/lib/config.ts
import { z } from 'zod';

const ConfigSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']),
  DATABASE_URL: z.string().url('DATABASE_URL must be a valid connection string'),
  JWT_SECRET: z.string().min(32, 'JWT_SECRET must be at least 32 characters long'),
  REDIS_URL: z.string().url(),
});

function validateConfig() {
  const result = ConfigSchema.safeParse(process.env);

  if (!result.success) {
    console.error('❌ Invalid Environment Configuration:');
    console.error(JSON.stringify(result.error.flatten().fieldErrors, null, 2));
    // Immediately crash the boot sequence
    process.exit(1);
  }

  return result.data;
}

// Export typed configuration object
export const config = validateConfig();
```
