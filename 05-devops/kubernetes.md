# Kubernetes (k8s) Playbook: Why and How to Avoid It for Early-to-Mid Stages

## 1. Purpose
Kubernetes is a powerful orchestration tool designed to solve Google-scale infrastructure problems: managing thousands of microservices, dynamically allocating resources across clusters of bare-metal servers, and coordinating large, multi-disciplinary engineering organizations. However, for early-to-mid stage companies (1 to 50 engineers), adopting Kubernetes prematurely is a common architectural error. It introduces massive cognitive overhead, drives up cloud costs, and distracts engineers from building product features. This playbook explains why you should avoid Kubernetes initially and details the pragmatic alternatives that support scaling up to millions of users.

---

## 2. Core Principles
1. **Developer Velocity Over Cluster Infrastructure**: The primary constraint for early-stage companies is time-to-market. Keep your deployment model simple so that product features can be deployed in minutes by any developer.
2. **Pragmatic Scaling (Vertical First)**: A single modern Virtual Private Server (VPS) from Hetzner, AWS, or DigitalOcean can scale to 64+ vCPUs and 256GB of RAM, easily handling tens of thousands of concurrent requests when running a Modular Monolith.
3. **Stateless App Containers**: Design your applications as stateless containers. Even if you deploy to a single VM, compile your app so it *could* scale horizontally across multiple instances in the future without code changes.
4. **Outsource Complex Infrastructure**: Delegate database management (RDS, Supabase, Neon), caching (Upstash, AWS ElastiCache), and routing (Cloudflare, AWS ALB) to managed providers rather than hosting them yourself.

---

## 3. Decision Framework

### When to Adopt Kubernetes vs. Simple Deployment Models

```
Do you have a dedicated DevOps/Platform team of >= 3 engineers?
├── No: AVOID Kubernetes. Use Docker Compose, Fly.io, Vercel, or AWS ECS.
└── Yes: Do you run >= 30 distinct microservices owned by different teams?
    ├── No: AVOID Kubernetes. Use AWS ECS (Fargate) or HashiCorp Nomad.
    └── Yes: Is your monthly infrastructure spend > $20,000?
        ├── Yes: Evaluate Managed Kubernetes (EKS, GKE) ONLY. Never run self-hosted K8s control planes.
        └── No: AVOID Kubernetes. Keep infrastructure flat.
```

### Infrastructure Comparison Table

| Metric | Docker Compose / Single VM | Managed PaaS (Render, Fly.io) | AWS ECS (Fargate) | Managed Kubernetes (EKS/GKE) |
| :--- | :--- | :--- | :--- | :--- |
| **Setup Time** | < 1 hour | < 30 minutes | 1-2 days | 1-2 weeks |
| **Monthly Cost** | Very Low ($10-$100) | Low ($20-$200) | Moderate ($50-$500) | High (Starts at ~$200/mo min) |
| **Cognitive Load** | Near Zero | Near Zero | Low | Extremely High |
| **Scaling Limit** | ~1M users (Vertical) | ~10M+ users (Horizontal) | ~10M+ users (Horizontal) | Unlimited |
| **Platform Lock-in** | Zero | Low | Moderate (AWS APIs) | Low (Standard YAML) |

---

## 4. Recommended Defaults

For early-to-mid stage startups, our recommended production default is a **Single VPS Monolith** utilizing Docker Compose, backed up daily, and proxied through Caddy or Cloudflare for SSL. This setup runs on AWS EC2, Hetzner, or DigitalOcean and handles high traffic volumes for less than $50/month.

### High-Performance Single-Server Infrastructure Stack
* **Reverse Proxy**: Caddy (automatic SSL generation, static file serving, lightweight).
* **Application**: Dockerized Modular Monolith.
* **Database**: PostgreSQL (managed provider or dockerized with external volume backing).
* **Cache**: Redis.

---

## 5. Tradeoffs

### Single VM / Docker Compose vs. Kubernetes
* **Single VM Pros**:
  * **Low Maintenance**: No master nodes, ETCD backups, network plugins (Calico/Flannel), or IAM role policies to configure and patch.
  * **Ultra-Low Cost**: No control plane fees. You utilize 95% of the server's raw CPU and RAM for your application.
  * **Simple Debugging**: Logs are read via `docker compose logs`. Network traffic passes directly through standard ports.
* **Single VM Cons**:
  * **Brief Deployment Downtime**: Standard Docker Compose restarts cause 1-3 seconds of downtime unless utilizing blue-green proxy routing.
  * **Manual Failover**: If the physical host server crashes, you must spin up a new VM and attach your volume storage (mitigated by automated daily block-storage backups).

---

## 6. Anti-Patterns
* **Hosting Databases inside Kubernetes**: Attempting to host stateful services (PostgreSQL, Redis, RabbitMQ) inside K8s using complex operators (e.g., Rook-Ceph, Zalando pg-operator) before you have a full-time DB administrator.
* **Premature Microservices**: Dividing an application into 15 microservices to justify using Kubernetes. This introduces the "distributed systems tax" (latency, network failure modes, complex distributed transactions) before validating product-market fit.
* **Writing Custom Helm Charts from Day One**: Creating complex Helm chart templates with configurable variables for a single internal application. Standard, static YAML files are easier to read and maintain.

---

## 7. Scaling Considerations
* **Stateless App Design**: Keep all files, uploads, and session states out of the container's filesystem. Use AWS S3 or Cloudflare R2 for asset storage, and JWTs or Redis for session states. This allows you to scale up by deploying a second VM and placing a simple load balancer (e.g., Cloudflare, Caddy, or AWS ALB) in front.
* **Vertical Scaling Capacity**: Do not underestimate vertical scaling. A single server with 32 vCPUs and 128GB RAM running a well-indexed PostgreSQL database and a fast Node.js/Go backend can easily process 5,000 requests per second.

---

## 8. Production Checklist
- [ ] Confirm your application containers are 100% stateless (no files saved to the local container disk).
- [ ] Implement daily, automated database snapshots and store them on external object storage (S3/R2).
- [ ] Configure automatic system restarts (`restart: always` or `unless-stopped` in Compose files).
- [ ] Implement resource constraints (CPU/Memory limits) in your Docker Compose file to prevent memory leaks from crashing the host OS.
- [ ] Configure automatic host firewall rules (UFW/iptables) to block access to internal database/cache ports (5432, 6379) from the public internet.

---

## 9. Real-World Examples

### 1. Production Docker Compose Stack (`docker-compose.yml`)
A complete single-instance environment with Caddy handling SSL, PostgreSQL, Redis, and a stateless Node.js application.

```yaml
version: '3.8'

services:
  # 1. Reverse Proxy & SSL Manager
  caddy:
    image: caddy:2.7-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - app

  # 2. Application Container
  app:
    image: registry.example.com/my-monolith:v1.0.0
    restart: unless-stopped
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://app_user:secure_password@db:5432/app_prod?sslmode=disable
      - REDIS_URL=redis://cache:6379/0
      - PORT=8080
    expose:
      - "8080"
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2048M
        reservations:
          memory: 512M
    depends_on:
      - db
      - cache

  # 3. Relational Database
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      - POSTGRES_USER=app_user
      - POSTGRES_PASSWORD=secure_password
      - POSTGRES_DB=app_prod
    volumes:
      - pg_data:/var/lib/postgresql/data
    expose:
      - "5432"
    deploy:
      resources:
        limits:
          memory: 4096M

  # 4. Cache
  cache:
    image: redis:7-alpine
    restart: unless-stopped
    expose:
      - "6379"
    volumes:
      - redis_data:/data

volumes:
  caddy_data:
  caddy_config:
  pg_data:
  redis_data:
```

### 2. Matching Production `Caddyfile` for Auto-SSL
Caddy intercepts public traffic, automatically provisions an SSL certificate from Let's Encrypt, and proxies requests to the App container.

```caddyfile
# Caddyfile
api.example.com {
    # Compress traffic
    encode gzip zstd

    # Route requests to the Docker Compose service container 'app'
    reverse_proxy app:8080 {
        # Secure headers forwarded to Node/Go app
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
    }

    # Custom security headers
    header {
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "no-referrer-when-downgrade"
        Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
    }

    # Enable structured log logging
    log {
        output file /var/log/caddy/access.log {
            roll_size 10mb
            roll_keep 5
        }
        format json
    }
}
```

### 3. Server Systemd Service config (`/etc/systemd/system/docker-compose-app.service`)
Ensures your Docker Compose environment starts automatically on host boot.

```ini
[Unit]
Description=Docker Compose Application Service
Requires=docker.service
After=docker.service

[Service]
Type=simple
WorkingDirectory=/opt/app
ExecStart=/usr/bin/docker compose up
ExecStop=/usr/bin/docker compose down
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=docker-compose-app

[Install]
WantedBy=multi-user.target
```
