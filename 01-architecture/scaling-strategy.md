# Scaling Strategy

## 1. Purpose
Scaling is frequently misunderstood. Startups often spend massive engineering resources setting up Kubernetes clusters and multi-region microservices when their traffic could easily be handled by a single $40/month virtual private server (VPS). 

This guide outlines our pragmatic scaling strategy. It details how to scale a modular monolith from 1 user to 1 million+ monthly active users (MAUs). We focus on vertical scaling first, database query and connection pool optimization second, stateless application architecture third, and horizontal scaling last.

---

## 2. Core Principles

### I. Share-Nothing, Stateless Architecture
Application servers must be 100% stateless. Never store sessions, uploaded files, or application state on the local server disk. Use Redis for session state and Object Storage (AWS S3, Cloudflare R2) for user files. Any instance must be capable of being terminated and replaced at any second.

### II. Scale Vertically (Up) Before Horizontally (Out)
Upgrading a server's resources (CPU, Memory, NVMe SSDs) is instantaneous, requires zero code changes, and is highly cost-effective. Modern hardware is incredibly powerful; a single 64-core VPS can handle tens of thousands of requests per second.

### III. The Database is Almost Always the Bottleneck
When an application slows down, it is rarely due to raw Node.js or TypeScript execution. It is almost always database lock contention, missing B-tree indexes, or connection exhaustion. Optimize SQL queries, configure proper index coverage, and utilize connection poolers (PgBouncer) before adding servers.

### IV. Read-After-Write Consistency
When introducing database read replicas to scale read traffic, ensure that if a user writes data (e.g., updates their profile), their immediate subsequent reads are routed to the Primary database, not the read-replicas, to prevent stale data display due to replication lag.

---

## 3. Decision Framework

Follow this progressive path to scale your system as traffic grows:

```mermaid
graph TD
    A["System Bottleneck / High Latency"] --> B{"Is Database CPU > 70%?"}
    B -- "Yes" --> C{"Are indexes optimized?"}
    C -- "No" --> D["Add appropriate B-Tree/GIN indexes"]
    C -- "Yes" --> E{"Are 80% of queries Reads?"}
    E -- "Yes" --> F["Add DB Read Replica & Route Read Traffic"]
    E -- "No" --> G["Vertically scale primary DB instance"]
    
    B -- "No" --> H{"Is App Server CPU > 70%?"}
    H -- "Yes" --> I{"Is App Server vertically maxed?"}
    I -- "No" --> J["Scale Up Server (Add CPU/RAM)"]
    I -- "Yes" --> K["Scale Out (Put multiple instances behind Load Balancer)"]
    
    style D fill:#34d399,stroke:#059669,stroke-width:2px,color:#000
    style F fill:#60a5fa,stroke:#2563eb,stroke-width:2px,color:#000
    style J fill:#a7f3d0,stroke:#059669,stroke-width:2px,color:#000
    style K fill:#f87171,stroke:#b91c1c,stroke-width:2px,color:#000
```

### Scaling Phase Decision Table

| Target MAU | Architecture Style | Compute Host | Database Tier | Scaling Step |
| :--- | :--- | :--- | :--- | :--- |
| **1 - 50k** | Modular Monolith | Single VPS / Render / Fly.io (2 vCPU, 4GB) | Single DB Instance (shared or local co-located) | None needed. Optimize queries. |
| **50k - 250k** | Modular Monolith | Single VPS (8 vCPU, 16GB) | Dedicated Managed Postgres (4 vCPU, 8GB) | Add Redis for hot-path caching. |
| **250k - 1M** | Stateless Monolith | 2x Load Balanced instances (4 vCPU, 8GB) | Managed Postgres + 1 Read Replica | Enable Cloudflare CDN caching for static assets. |
| **1M+** | Stateless Monolith | 4-8x Load Balanced instances | Primary DB + 2 Read Replicas + PgBouncer | Move heavy background workers to dedicated servers. |

---

## 4. Recommended Defaults

### I. Database Connection Formula
To avoid exhausting PostgreSQL connection slots, configure your application pool sizes using the standard formula:
```text
Max Pool Size = ((Num CPU Cores * 2) + Effective Spindle Count) / Number of Monolith Instances
```
*If using serverless or scaling past 4 instances, you **must** use PgBouncer in transaction mode with a max client connection cap.*

### II. Redis Eviction Default
Set Redis eviction policy to volatile-lru or allkeys-lru in `redis.conf`:
```text
maxmemory 2gb
maxmemory-policy allkeys-lru
```

### III. Sane Caching TTL Defaults
*   User Session data: 24 hours.
*   Database entity cache (e.g., Product Details): 15 minutes.
*   Configuration/Settings tables: 1 hour.

---

## 5. Tradeoffs

### Vertical vs. Horizontal Scaling
*   **Vertical Scaling (Scale Up)**:
    *   *Pros*: Zero network latency increase, simple single-instance monitoring, no distributed lock issues, immediate setup.
    *   *Cons*: Hard hardware ceiling, single point of failure (if physical VM host fails), cost scales non-linearly at the extreme high-end.
*   **Horizontal Scaling (Scale Out)**:
    *   *Pros*: High availability (redundancy), load sharing, theoretically infinite scale limit.
    *   *Cons*: High configuration overhead, requires Load Balancer, increases network complexity, introduces eventual consistency challenges.

---

## 6. Anti-Patterns

1.  **Stateful Server Files**: Saving user profile avatars directly to `public/uploads/` on the server disk.
    *   *Why it fails*: When the load balancer spawns a second server instance, users routed to instance 2 will get 404s trying to access images saved on instance 1.
2.  **Premature Microservices**: Dividing a low-traffic application into 10 separate repositories to solve "scaling."
    *   *Why it fails*: It multiplies operational overhead by 10x without resolving the bottleneck, which is usually a database issue.
3.  **Cache Stampede**: Letting 10,000 concurrent requests hit the database at the exact millisecond a cache key expires.

---

## 7. Scaling Considerations

### Read-After-Write Replication Lag
When scaling reads with database replicas, replication lag (typically 5ms to 200ms) can cause users to see stale data. For example, if a user updates their username and immediately refreshes the page, a read routed to a lagging replica will show the old username.
*   **Fix**: Set a temporary cookie or Redis token (`read_primary:userId = true`) for 2 seconds after any write operation. Have your database client routing middleware inspect this token to force routing the read request to the Primary DB.

---

## 8. Production Checklist

- [ ] Servers are stateless; local media files are uploaded directly to Object Storage (S3/R2).
- [ ] Session storage is backed by Redis (or encrypted stateless JWT/Session cookies).
- [ ] Database connection pool limits are configured per instance.
- [ ] A load balancer (Nginx/Cloudflare/ALB) is configured with healthy check endpoints.
- [ ] Redis memory limits are set with an LRU eviction policy.
- [ ] Database read-after-write routing middleware is active.

---

## 9. Real-World Examples

### A. Nginx Load Balancer Configuration for Horizontal Scaling Monoliths

Save as `/etc/nginx/nginx.conf` to balance traffic across multiple stateless instances.

```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Rate limiting zone: 10 requests per second per IP
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

    upstream monolith_servers {
        server app-node-1.internal:3000 max_fails=3 fail_timeout=10s;
        server app-node-2.internal:3000 max_fails=3 fail_timeout=10s;
        keepalive 32; # Keep-alive connections to backend servers
    }

    server {
        listen 80;
        server_name api.ourproduct.com;

        # Health check endpoint (Bypasses rate limiting)
        location /health {
            proxy_pass http://monolith_servers/health;
            proxy_http_version 1.1;
        }

        location / {
            limit_req zone=api_limit burst=20 nodelay;

            proxy_pass http://monolith_servers;
            proxy_http_version 1.1;
            
            # Preserve headers for application
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            # Timeouts
            proxy_connect_timeout 5s;
            proxy_read_timeout 60s;
            proxy_send_timeout 60s;
        }
    }
}
```

### B. Read-After-Write Consistency Routing in TypeScript

This code routes reads to either the write-primary or read-replica pool based on the user's recent write history.

```typescript
import { Pool } from 'pg';
import { Request, Response, NextFunction } from 'express';

const primaryDbPool = new Pool({ connectionString: process.env.PRIMARY_DB_URL });
const replicaDbPool = new Pool({ connectionString: process.env.REPLICA_DB_URL });

// Context carrier
export class DBContext {
  public static async executeQuery(userId: string, isRecentWrite: boolean, sql: string, params: any[]) {
    const isReadQuery = sql.trim().toUpperCase().startsWith('SELECT');
    
    // Read-after-write validation: force primary if recent write was done
    if (isReadQuery && !isRecentWrite) {
      return replicaDbPool.query(sql, params);
    }
    
    return primaryDbPool.query(sql, params);
  }
}

// Express Middleware to detect recent write
export const readAfterWriteMiddleware = (req: Request, res: Response, next: NextFunction) => {
  const userId = req.headers['x-user-id'] as string;
  const recentWriteCookie = req.cookies?.['recent_write_active'];
  
  req.isRecentWrite = !!(userId && recentWriteCookie);
  next();
};

// Route controller demonstrating the write flow
export const updateProfileController = async (req: Request, res: Response) => {
  const userId = req.headers['x-user-id'] as string;
  
  // 1. Perform write to primary
  await DBContext.executeQuery(userId, true, 'UPDATE users SET name = $1 WHERE id = $2', [req.body.name, userId]);
  
  // 2. Set recent write flag cookie expiring in 2 seconds
  res.cookie('recent_write_active', 'true', { maxAge: 2000, httpOnly: true, sameSite: 'strict' });
  res.status(200).json({ success: true });
};
```

### C. Cache-Aside Pattern with Stampede Prevention (Singleflight/Mutex)

This implementation prevents multiple concurrent cache misses from executing the same heavy database query simultaneously.

```typescript
import { Redis } from 'ioredis';
import { dbPool } from '../core/database';

const redis = new Redis(process.env.REDIS_URL || 'redis://localhost:6379');
const flightMap = new Map<string, Promise<any>>();

export async function fetchWithStampedePrevention<T>(
  cacheKey: string,
  ttlSeconds: number,
  dbQuery: () => Promise<T>
): Promise<T> {
  // 1. Try fetching from Redis
  const cachedVal = await redis.get(cacheKey);
  if (cachedVal) {
    return JSON.parse(cachedVal) as T;
  }

  // 2. If not cached, check if another thread is already querying this exact key (Singleflight pattern)
  let activePromise = flightMap.get(cacheKey);
  if (!activePromise) {
    // If no one is querying, create the execution promise
    activePromise = (async () => {
      try {
        const dbResult = await dbQuery();
        // Save to cache before returning
        await redis.setex(cacheKey, ttlSeconds, JSON.stringify(dbResult));
        return dbResult;
      } finally {
        // Always clean up the flight map
        flightMap.delete(cacheKey);
      }
    })();
    flightMap.set(cacheKey, activePromise);
  }

  return activePromise;
}

// Example Usage
async function getActiveProductDetails(productId: string) {
  return fetchWithStampedePrevention(`products:${productId}`, 300, async () => {
    const result = await dbPool.query('SELECT * FROM products WHERE id = $1 AND active = true', [productId]);
    return result.rows[0];
  });
}
```
