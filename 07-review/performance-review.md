# Performance Review & Tracing Playbook

## 1. Purpose
This playbook defines the standards for tracking, profiling, and optimizing application latency. Ensuring fast load times and low resource usage requires a structured profiling practice. This document provides implementation blueprints for OpenTelemetry, slow query tracking, and profiling node events.

## 2. Core Principles
* **Measure, Don't Guess:** Never optimize code paths without trace files, profiling logs, or CPU/memory flame graphs.
* **Latency Budgets:** Establish clear Service Level Objectives (SLOs) for every endpoint (e.g., P95 < 200ms, P99 < 500ms).
* **Distributed Tracing by Default:** Every request must carry a trace context, allowing request correlation across databases, queues, and third-party APIs.
* **Continuous Profiling:** Collect performance profiles continuously in production with low overhead (under 1% CPU cost) to identify memory leaks and CPU bottlenecks.

## 3. Decision Framework

```mermaid
graph TD
    A[Performance Issue Detected] --> B{Is it a database query?}
    B -->|Yes| C[Analyze query plan via EXPLAIN ANALYZE & check Indexes]
    B -->|No| D{Is it a CPU block in Node.js?}
    D -->|Yes| E[Generate Flame Graph using clinic.js or inspector]
    D -->|No| F{Is it Network/API latency?}
    F -->|Yes| G[Inspect OpenTelemetry traces to identify slow HTTP hops]
```

| Issue Category | Primary Tool | Key Diagnostic Metric | Target Resolution |
| :--- | :--- | :--- | :--- |
| **Slow Database Query** | PostgreSQL `pg_stat_statements` | Mean Execution Time, Buffer Cache Hits | Add index, optimize join, rewrite query |
| **High CPU Overhead** | Node.js Inspector / Clinic.js | Event Loop Delay, Flame Graph peaks | Refactor async operations, run worker threads |
| **Memory Leaks** | Heap Snapshots / Chrome DevTools| Retained Size, Garbage Collection spikes | Clear event listeners, close connections |
| **Network Hops Latency**| OpenTelemetry / APM traces | Segment duration, span dependencies | Implement HTTP connection pool, batch calls |

---

## 4. Recommended Defaults

### Latency Budget Allocation (Standard SLA)
* **API Read Endpoints (GET):** P95 < 100ms, P99 < 300ms
* **API Write Endpoints (POST/PUT):** P95 < 250ms, P99 < 600ms
* **Database Query Latency:** Mean execution < 10ms (Index scans)

### PostgreSQL Slow Query Logs (`postgresql.conf`)
Ensure logs record queries exceeding 100ms:
```ini
log_min_duration_statement = 100 # log all queries taking longer than 100ms
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.max = 10000
pg_stat_statements.track = all
```

---

## 5. Tradeoffs

### Tracing Sampling Rates: 100% vs. Percentage Sampling
* **Pros of 100% Sampling:** Captures every single edge case, error, and slow transaction. Perfect for auditability.
* **Cons of 100% Sampling:** Huge network overhead and high storage costs. Can consume substantial CPU in high-throughput applications.

### In-Memory Cache (Redis) vs. Database Indexes
* **Pros of Caching:** Bypasses database, reducing query load and achieving microsecond response times.
* **Cons of Caching:** Introduces cache invalidation complexity, stale data risks, and increases operational complexity.

---

## 6. Anti-Patterns

### Blocking the Node.js Event Loop
Running heavy synchronous computation on the main thread, freezing the event loop for all concurrent requests.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Synchronous CPU execution blocks event loop
app.get('/api/hash', (req, res) => {
  const result = crypto.pbkdf2Sync(req.query.pass, 'salt', 100000, 64, 'sha512');
  res.json({ result: result.toString('hex') });
});
```

### Unbounded N+1 Queries
Querying relational entities sequentially within loops instead of batching queries or using subjoins.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Executes 1 + N SQL queries
const posts = await db.query('SELECT * FROM posts');
for (const post of posts) {
  post.author = await db.query('SELECT * FROM users WHERE id = $1', [post.authorId]);
}
```

---

## 7. Scaling Considerations
* **Telemetry Collector Gateway:** Do not ship traces directly from application servers to storage backends. Send telemetry locally over gRPC/UDP to an OpenTelemetry Collector agent running on the host network.
* **Database Pool Sizing:** Balance pool connections. Over-allocating connections causes high DB context switching and memory exhaust; under-allocating blocks threads waiting for connections. Formula: `max_connections = ((num_cores * 2) + effective_spindle_count)`.

---

## 8. Production Checklist
- [ ] OpenTelemetry configured and initialized before any other imports.
- [ ] Database connection pool configured with appropriate `max` and `idleTimeout` parameters.
- [ ] pg_stat_statements enabled on production PostgreSQL database.
- [ ] Event loop lag metrics exported to Prometheus/Datadog.
- [ ] Flame graph profiling tools installed and tested in development (`clinic`).
- [ ] Network request timeout limits enforced globally for all HTTP client requests.
- [ ] Auto-rejection of request bodies exceeding size restrictions configured.

---

## 9. Real-World Examples

Below is a complete, production-grade OpenTelemetry tracing configuration script (`tracing.ts`) for Node.js using the official OpenTelemetry SDK.

```typescript
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-grpc';
import { Resource } from '@opentelemetry/resources';
import { SemanticResourceAttributes } from '@opentelemetry/semantic-conventions';
import { SimpleSpanProcessor } from '@opentelemetry/sdk-trace-base';

// 1. Initialize trace exporter targeting the OpenTelemetry Collector
const traceExporter = new OTLPTraceExporter({
  url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT || 'http://localhost:4317', // gRPC endpoint
});

// 2. Define application identification metadata
const resource = new Resource({
  [SemanticResourceAttributes.SERVICE_NAME]: 'modular-monolith-api',
  [SemanticResourceAttributes.SERVICE_VERSION]: '1.2.0',
  [SemanticResourceAttributes.DEPLOYMENT_ENVIRONMENT]: process.env.NODE_ENV || 'production',
});

// 3. Configure and start OpenTelemetry SDK
export const otelSDK = new NodeSDK({
  resource: resource,
  spanProcessor: new SimpleSpanProcessor(traceExporter), // Simple for testing/low load, use BatchSpanProcessor in prod
  instrumentations: [
    getNodeAutoInstrumentations({
      // Configure built-in auto-instrumentations
      '@opentelemetry/instrumentation-express': {
        enabled: true,
      },
      '@opentelemetry/instrumentation-pg': {
        enabled: true,
        requireParentSpan: true, // Only trace DB queries when part of an active API trace
      },
      '@opentelemetry/instrumentation-http': {
        enabled: true,
        // Block tracking healthcheck calls to save storage
        ignoreOutgoingRequestHook: (request) => {
          return request.path === '/healthz' || request.path === '/metrics';
        },
      },
    }),
  ],
});

// Gracefully shutdown tracing when process terminates
process.on('SIGTERM', () => {
  otelSDK.shutdown()
    .then(() => console.log('Tracing SDK terminated successfully.'))
    .catch((error) => console.error('Error shutting down Tracing SDK', error))
    .finally(() => process.exit(0));
});

// Execution inside the boot file (index.ts):
// Must load before importing express or pg
// import { otelSDK } from './tracing';
// otelSDK.start();
```
