# Deployment Readiness Playbook

## 1. Purpose
This playbook defines the technical requirements, procedures, and scripts necessary for executing reliable, zero-downtime deployments. Whether deploying to a single solid server (Docker Compose + reverse proxy) or a clustered infrastructure, deployment steps must be idempotent, automated, and self-verifying to prevent production outages.

## 2. Core Principles
* **Build Once, Deploy Anywhere:** Compile binaries and build container images once in CI. Do not run compilation or dependency fetching in the production environment.
* **Idempotent Deployments:** Deployments must be safe to rerun if they fail halfway through.
* **Automated Health Verification:** The deployment process must query internal health routes (`/healthz`) before routing production traffic to the new instances.
* **Pre-Baked Rollback Strategy:** Every release must include an automated or single-command rollback plan that requires no debugging during an active incident.

## 3. Decision Framework

```mermaid
graph TD
    A[Deploy Script Initiated] --> B[Run DB Migrations in Isolation]
    B -->|Migration Fails| C[Abort Deployment & Alert]
    B -->|Migration Succeeds| D[Start New Container Instances]
    D --> E{Do new instances pass health checks?}
    E -->|No| F[Automatic Rollback to previous Docker image]
    E -->|Yes| G[Route traffic to new instances & shutdown old instances]
```

### Rollback Decision Grid
| Trigger Event | Detection Window | Resolution Action |
| :--- | :--- | :--- |
| **Database Migration failure** | Immediate (during run) | Abort deployment. Run rollback SQL scripts if schema was modified. |
| **Post-deploy `/healthz` failure** | 60 seconds | Stop rollout. Route traffic back to previous active container tag. |
| **HTTP 5xx Error Rate > 1%** | 5 minutes | Initiate roll back immediately. |
| **Server CPU load > 90%** | 5 minutes | Add temporary replica capacity or roll back if memory leak is suspected. |

---

## 4. Recommended Defaults

### Production Docker Container Healthcheck (`Dockerfile`)
```dockerfile
# Add healthcheck parameters inside the release container image
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:3000/healthz || exit 1
```

### Production Nginx Reverse Proxy Config Snippet (Upstream)
```nginx
upstream app_servers {
    server 127.0.0.1:3000 max_fails=3 fail_timeout=10s;
    server 127.0.0.1:3001 backup; # Failover server during rolling updates
}
```

---

## 5. Tradeoffs

### Rolling Deployments vs. Blue-Green Deployments
* **Pros of Blue-Green (Dual Servers):** Instant rollback capability by shifting traffic at the DNS or Load Balancer level. Zero risk of concurrent version mismatch.
* **Cons of Blue-Green:** Requires double the infrastructure resource footprints (e.g., maintaining two sets of servers/VMs), significantly increasing operating costs.

---

## 6. Anti-Patterns

### Building Code on Production Nodes
Running compilation tasks (`npm run build` or `npm install`) on the production VM, exhausting CPU and memory resources and blocking active client traffic.
```bash
# ❌ CRITICAL ANTI-PATTERN: Running builds on production VM
ssh production-server "cd /app && npm install && npm run build && pm2 restart app"
```

### Manual Configuration Alterations
Editing environmental variables, config files, or database rows directly on production servers without committing them to git or updating IaC structures.

---

## 7. Scaling Considerations
* **Migration Compatibility:** Schema changes must be backward-compatible (e.g., expanding fields, making columns nullable). This allows old app instances (Version N) and new app instances (Version N+1) to read/write concurrently during rolling updates.
* **Connection Draining:** Configure load balancers to slowly drain connections (e.g., 30-60 seconds) from old containers, allowing active client transactions to finish before termination.

---

## 8. Production Checklist
- [ ] Database migration script runs in isolation and is verified backward-compatible.
- [ ] Docker container image built, tagged with git commit SHA, and pushed to secure registry.
- [ ] `/healthz` endpoint returns 200 OK only when database and redis pools are connected.
- [ ] Environment variables configured in Secrets Manager prior to launching new code.
- [ ] Disk space on target production nodes verified (> 25% free space).
- [ ] Rollback script tested and functional in staging environments.
- [ ] Monitoring dashboard active and alerting thresholds checked.

---

## 9. Real-World Examples

Below is a production-grade Bash deployment script (`deploy.sh`) designed for running on a single solid VPS using Docker Compose. It pulls the image, runs migrations, verifies health, routes traffic, and rolls back automatically on failure.

```bash
#!/usr/bin/env bash

# Bash Script options: exit on errors, trace execution, fail on pipe errors
set -euo pipefail

APP_NAME="modular-monolith"
TARGET_PORT=3000
HEALTH_CHECK_URL="http://localhost:${TARGET_PORT}/healthz"
MAX_ATTEMPTS=6
WAIT_SECONDS=10

echo "=== Starting Zero-Downtime Deployment of ${APP_NAME} ==="

# 1. Pull latest image built by CI
echo "[1/4] Pulling latest production images..."
docker compose pull app

# 2. Run Database Migrations (Isolated Job)
echo "[2/4] Executing database schema migrations..."
if ! docker compose run --rm app-migration npm run db:migrate; then
  echo "❌ Error: Database migration failed. Aborting deployment."
  exit 1
fi

# 3. Start New Instance on Backup Port (e.g., Blue-Green local approach)
echo "[3/4] Starting new application container..."
# Start a secondary service block to test health
docker compose up -d app-new

# 4. Perform Health Checks
echo "[4/4] Verifying application health..."
attempt=1
success=false

while [ $attempt -le $MAX_ATTEMPTS ]; do
  echo "Attempt $attempt of $MAX_ATTEMPTS: Checking ${HEALTH_CHECK_URL}..."
  
  # Fetch HTTP status code
  status_code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 5 "${HEALTH_CHECK_URL}" || true)
  
  if [ "$status_code" -eq 200 ]; then
    success=true
    break
  fi
  
  echo "Container not ready. Retrying in ${WAIT_SECONDS}s..."
  sleep "$WAIT_SECONDS"
  attempt=$((attempt + 1))
done

if [ "$success" = true ]; then
  echo "✅ Health check passed! Promoting new container..."
  # Switch container labels/ports or reload nginx proxy
  docker compose stop app-old || true
  docker compose rename app-new app-old || true
  echo "=== Deployment Completed Successfully ==="
  exit 0
else
  echo "❌ Error: New container failed health checks. Rolling back..."
  # Stop and remove the failed new container
  docker compose stop app-new || true
  docker compose rm -f app-new || true
  echo "=== Rollback Finished ==="
  exit 1
fi
```
