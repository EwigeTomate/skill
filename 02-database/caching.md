# Database Caching and Redis Standards

## 1. Purpose
Caching database queries decreases application latency, reduces primary database load, and improves system throughput. However, poorly implemented caching causes data inconsistency (stale state), memory exhaustion (OOM), and cascading failures due to cache stampedes. This playbook defines architectural patterns, library setups, and caching defaults centered around Redis to build resilient, fast services.

---

## 2. Core Principles
* **Single Source of Truth**: The database is the system of record. Treat the cache as a transient mirror. Never design application systems where data exists solely in the cache without persistent backing.
* **Always Set TTLs**: Every cached item must have a Time-To-Live (TTL). Never use infinite TTLs unless you have a robust, audited invalidation trigger pipeline.
* **Fail Gracefully**: Cache failures must not crash the application. If Redis goes down, the application must automatically fall back to querying the database directly.
* **Deterministic Keys**: Cache keys must follow a strict, predictable namespace convention to prevent collisions and simplify bulk invalidation.

---

## 3. Decision Framework

### Caching Pattern Decision Flow
```mermaid
graph TD
    A[Determine Caching Strategy] --> B{How critical is immediate consistency?}
    B -- Critical (Real-Time) --> C[Cache-Aside with Immediate App Invalidation]
    B -- Eventual / High Throughput Writes --> D{Is write latency the primary bottleneck?}
    D -- Yes --> E[Write-Back / Write-Behind]
    D -- No --> F[Write-Through]
    B -- Medium / Low (Read Heavy) --> G[Cache-Aside with Standard TTL]
```

| Strategy | Read Path | Write Path | Inconsistency Risk | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside** | App checks cache; if miss, reads DB and populates cache. | App updates DB; app deletes cache key. | Medium (Stale windows on update failures) | Standard Web Applications |
| **Write-Through** | App reads from cache. | App updates cache; cache updates DB synchronously. | Very Low | Read-Heavy, stable schemas |
| **Write-Back** | App reads from cache. | App updates cache; queue updates DB asynchronously. | High (Data lost if cache crashes before flush) | High-volume write streams (IoT, clickstreams) |

---

## 4. Recommended Defaults
* **Cache Provider**: **Redis** (Managed service like AWS ElastiCache, Upstash, or Redis Cloud).
* **Redis Client**: **`ioredis`** (for Node.js/TypeScript) due to its built-in support for clusters, sentinels, and reconnection handling.
* **Key Namespace Format**: `v{schema_version}:{domain}:{identifier}:{attribute}`
  * *Example*: `v1:user:10243:profile`
* **Default TTLs**:
  * *Session Tokens*: 24 Hours
  * *High-Write Entities (Orders, Balances)*: 1 to 5 Minutes
  * *Low-Write Entities (Settings, Organization Metadata)*: 1 Hour
* **Serialization**: Use standard `JSON.stringify()` / `JSON.parse()`. For ultra-high throughput environments, transition to **MessagePack** to save bandwidth and memory.

---

## 5. Tradeoffs

### Cache Invalidation: Active Invalidation vs. Short TTLs
* **Active Invalidation** (Delete/Update cache key on every DB write):
  * *Pros*: Near zero latency propagation. Extremely fresh data.
  * *Cons*: Complex application code. If a write transaction completes but the cache delete fails, the cache stays stale until TTL expires.
* **Passive Invalidation (Short TTL only - e.g., 60 seconds)**:
  * *Pros*: Simple codebase. Zero invalidation orchestration needed.
  * *Cons*: Users may view stale data for up to 60 seconds. High read rates still hit database on expiry intervals.

---

## 6. Anti-Patterns
* **Using `KEYS *`**: Running `KEYS *` to locate keys. Redis is single-threaded; `KEYS` executes a blocking full key scan, halting all other queries. Use `SCAN` instead.
* **No Cache Error Handling**: Making Redis calls without `try/catch` blocks. If Redis times out or drops a packet, it will raise unhandled promise rejections, crashing application processes.
* **Cache Stampede (Thundering Herd)**: Setting multiple keys to expire at the exact same second (e.g., midnight updates). When they expire, all concurrent requests hit the database at once, causing DB CPU exhaustion. Use random **jitter** in TTL values to spread expiration curves.

---

## 7. Scaling Considerations
* **Eviction Policies**: Configure Redis with `maxmemory-policy volatile-lru` or `allkeys-lru`. When Redis fills up, it will evict the Least Recently Used keys first instead of crashing with OOM errors.
* **Cache Stampede Mitigation**: Use a mutex lock or probabilistic early expiration for expensive database queries.
* **Redis Clustering**: As memory requirements scale beyond 64GB, partition data across a Redis Cluster using Hash Tags (e.g., `{tenant_123}:user:456`) to ensure related keys land on the same node.

---

## 8. Production Checklist
- [ ] Redis memory eviction policy is set to `volatile-lru` or `allkeys-lru`.
- [ ] Reconnection, backoff, and error handler bounds are configured on the client.
- [ ] No database operations are blocked if the cache goes down (automatic fallback to DB).
- [ ] TTL configurations include a random jitter (e.g., $TTL \pm \text{Random}(10-30\text{s})$) to prevent thundering herd.
- [ ] Monitoring checks are configured for Redis Memory Usage and Cache Hit Ratio.

---

## 9. Real-World Examples

### 1. Redis Client Configuration (`redis-client.ts`)
Production setup utilizing `ioredis` with custom retry logic and connection health flags.

```typescript
import Redis, { RedisOptions } from 'ioredis';

const redisOptions: RedisOptions = {
  host: process.env.REDIS_HOST || '127.0.0.1',
  port: parseInt(process.env.REDIS_PORT || '6379', 10),
  password: process.env.REDIS_PASSWORD || undefined,
  maxRetriesPerRequest: null, // Required by queuing systems like BullMQ
  enableReadyCheck: true,
  // Reconnection strategy with exponential backoff
  retryStrategy(times) {
    const delay = Math.min(times * 100, 3000);
    return delay;
  },
  // Keep connection alive
  keepAlive: 10000, 
  connectTimeout: 5000,
};

export const redis = new Redis(redisOptions);

// Global event handlers
redis.on('error', (err) => {
  console.error('[Redis Error] System failure:', err);
});

redis.on('connect', () => {
  console.log('[Redis] Connected to server.');
});
```

### 2. Cache-Aside Implementation Helper with Graceful Degradation and Stampede Mitigation
This class handles fetching, caching, and fallback with a distributed lock mechanism to prevent thundering herd.

```typescript
import { redis } from './redis-client';

export class CacheService {
  /**
   * Fetches data from cache, falling back to db callback on cache miss.
   * Mitigates thundering herd by using a local lock on misses.
   */
  static async getOrSet<T>(
    key: string,
    ttlSeconds: number,
    fetchFromDb: () => Promise<T>
  ): Promise<T> {
    try {
      const cached = await redis.get(key);
      if (cached) {
        return JSON.parse(cached) as T;
      }
    } catch (redisErr) {
      // Fallback: If Redis fails, log and query database directly
      console.warn(`[Cache Miss-Fallback] Redis read failed for key ${key}:`, redisErr);
    }

    // Mitigation: Prevent Thundering Herd using Redis Distributed Locks
    const lockKey = `${key}:lock`;
    const acquiredLock = await redis.set(lockKey, 'locked', 'NX', 'PX', 5000); // 5s lock

    if (acquiredLock) {
      try {
        // Fetch from actual database source
        const freshData = await fetchFromDb();
        
        // Add random jitter to TTL to prevent synchronized expiries (e.g. 10% variance)
        const jitter = Math.floor(Math.random() * (ttlSeconds * 0.1));
        const finalTtl = ttlSeconds + jitter;
        
        // Save to Redis
        await redis.set(key, JSON.stringify(freshData), 'EX', finalTtl);
        return freshData;
      } finally {
        await redis.del(lockKey);
      }
    } else {
      // Wait briefly and retry cache retrieval to get the result written by lock owner
      await new Promise(resolve => setTimeout(resolve, 150));
      return this.getOrSet(key, ttlSeconds, fetchFromDb);
    }
  }

  /**
   * Safe invalidation. Emits delete commands.
   */
  static async invalidate(key: string): Promise<void> {
    try {
      await redis.del(key);
    } catch (err) {
      console.error(`[Cache Invalidation Error] Failed to delete key ${key}:`, err);
    }
  }
}
```

### 3. Redis Configuration File (`redis.conf`)
Standard production-ready limits configuration.
```ini
# Memory Constraints
maxmemory 4gb
maxmemory-policy allkeys-lru

# Persistence Options (Tune for caching vs state storage)
# For pure caching, disable disk snapshotting to maximize throughput:
save ""
appendonly no

# TCP configurations
tcp-keepalive 300
timeout 0
```
