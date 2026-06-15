# Monitoring Playbook: OpenTelemetry and Sentry Integration

## 1. Purpose
Software breaks in production. When it does, engineers must have immediate visibility into *what* is failing, *who* is impacted, and *where* the bottleneck resides. Without automated monitoring, teams rely on customer complaints to discover bugs. This playbook establishes a standard monitoring framework separating **Errors** (managed via Sentry) from **Metrics and Traces** (managed via OpenTelemetry), ensuring complete observability without vendor lock-in.

---

## 2. Core Principles
1. **The RED Metric Framework**: Monitor service health using the RED pattern:
   * **Rate**: The number of requests processed per second.
   * **Errors**: The number of requests that fail.
   * **Duration**: The time it takes to process requests (focus on p95 and p99 latency).
2. **Vendor Neutrality (OpenTelemetry)**: Instrument your code using OpenTelemetry APIs. Do not hardcode vendor-specific monitoring SDKs (like Datadog or New Relic API calls) directly into your application code.
3. **Capture Context, Not Just Exceptions**: An error log without context is useless. Sentry logs must include user IDs, request path metadata, database query contexts, and breadcrumbs of actions preceding the crash.
4. **Active Trace Propagation**: Pass transaction IDs across system boundaries (from client to HTTP server, and to background workers) to trace request lifecycles.

---

## 3. Decision Framework

### Monitoring Tool Allocation

| Tool / System | Primary Data | Target Audience | When to Use |
| :--- | :--- | :--- | :--- |
| **Sentry** | Stack traces, JS errors, breadcrumbs, release tracking | Developers | Debugging code crashes, uncaught exceptions, frontend performance issues. |
| **OpenTelemetry (OTel)** | Distributed traces, database spans, API latency metrics | DevOps, Platform Team | Investigating latency, bottleneck analysis, CPU/RAM metrics, and cross-service calls. |

### Observability Decision Tree
```
What information do you need?
├── An unhandled exception crashed a user's session: Use Sentry
└── A specific page load is slow:
    ├── Is it due to slow database queries or API endpoints?
    │   ├── Yes: Use OpenTelemetry Tracing (Jaeger, SigNoz, Datadog)
    │   └── No: Use Sentry Web Vitals (FCP, LCP, INP)
    └── You need infrastructure metrics (CPU, Memory, Disk): Use OpenTelemetry Metrics
```

---

## 4. Recommended Defaults

### Sentry Error Tracking Defaults
* **Sample Rate**: 100% for errors, 5% to 10% for performance transactions (to control billing).
* **Ad-blocker Tunneling**: Configure a Sentry tunnel route inside Next.js to route telemetry through your primary domain, bypassing browser extensions that block error reports.
* **Sensitive Data Scrubbing**: Strip passwords, credit card numbers, and authorization headers from logs before dispatching them.

### OpenTelemetry Node.js SDK Defaults
* **Auto-Instrumentation**: Enable auto-instrumentation for standard node modules (`@opentelemetry/instrumentation-http`, `@opentelemetry/instrumentation-pg`, `@opentelemetry/instrumentation-nestjs`).

---

## 5. Tradeoffs

### OpenTelemetry vs. Proprietary SDKs (e.g., Datadog, New Relic)
* **OpenTelemetry Pros**:
  * **Zero Lock-in**: Switch backends (e.g. from Datadog to Grafana or AWS X-Ray) by changing a simple environment variable collector target without modifying a single line of application code.
  * **Open Standard**: Supported by all major players and has wide community integration.
* **OpenTelemetry Cons**:
  * **Initial Setup Cost**: You must set up and maintain a local OpenTelemetry Collector container or configure exporter credentials yourself.
  * **Documentation Density**: OTel documentation is vast and split across multiple languages, making initial integration slower than copy-pasting proprietary snippets.

---

## 6. Anti-Patterns
* **High-Cardinality Labels in Metrics**: Attaching variable IDs (such as `user_id` or `uuid`) as labels to metrics. This causes database explosion in Prometheus/Datadog, leading to slow queries and massive billing overages. Put unique IDs in *traces* or *logs*, never in *metrics*.
* **Swallowing Exceptions**: Writing try-catch blocks that silently consume errors: `catch (e) {}`. If you must catch an error, always register it: `Sentry.captureException(e)`.
* **Exhausting Sentry Quota with Debug Logs**: Logging handled exceptions or validation failures (like `InvalidPasswordError`) to Sentry as critical errors, filling up your billing tier with non-actionable noise.

---

## 7. Scaling Considerations
* **Trace Sampling**: As traffic grows, storing 100% of traces becomes expensive. Implement **head-based sampling** (sampling a percentage at request start, e.g. 5%) or **tail-based sampling** (filtering to keep 100% of errors and only 1% of successful transactions) at the OpenTelemetry Collector layer.
* **Alert Fatigue Prevention**: Do not set alerts on individual server CPU spikes or single API errors. Set alerts on **Burn Rates** and SLO violations (e.g., alert if the HTTP 5xx error rate exceeds 1% over a 5-minute window).

---

## 8. Production Checklist
- [ ] Upload source maps to Sentry during CI builds to guarantee readable stack traces.
- [ ] Connect Sentry releases with Git commits to pinpoint which commit introduced a crash.
- [ ] Configure sensitive field redaction (password, token, creditCard) in both Sentry and OpenTelemetry.
- [ ] Configure `staleTime` and HTTP client timeouts to prevent monitoring delays.
- [ ] Confirm OpenTelemetry tracing propagates correlation IDs across HTTP calls.
- [ ] Set up threshold-based Slack/Email alerts for p99 latencies exceeding 2 seconds.

---

## 9. Real-World Examples

### 1. Node.js Backend OpenTelemetry Instrumentation Setup (`src/otel.ts`)
Run this file before executing your primary server code (`node -r ./dist/otel.js dist/main.js`).

```typescript
// src/otel.ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-grpc';
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-grpc';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { Resource } from '@opentelemetry/resources';
import { SEMRESATTRS_SERVICE_NAME, SEMRESATTRS_SERVICE_VERSION } from '@opentelemetry/semantic-conventions';

// 1. Configure trace and metric exporters pointing to local/remote OTel Collector
const traceExporter = new OTLPTraceExporter({
  url: process.env.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT || 'http://localhost:4317',
});

const metricExporter = new OTLPMetricExporter({
  url: process.env.OTEL_EXPORTER_OTLP_METRICS_ENDPOINT || 'http://localhost:4317',
});

// 2. Initialize the OpenTelemetry SDK
const sdk = new NodeSDK({
  resource: new Resource({
    [SEMRESATTRS_SERVICE_NAME]: 'app-monolith',
    [SEMRESATTRS_SERVICE_VERSION]: process.env.APP_VERSION || '1.0.0',
  }),
  traceExporter,
  metricReader: new PeriodicExportingMetricReader({
    exporter: metricExporter,
    exportIntervalMillis: 60000, // Export metrics every minute
  }),
  // Auto-load drivers for HTTP, pg (Postgres), Express, etc.
  instrumentations: [
    getNodeAutoInstrumentations({
      // Fine-tune configuration parameters for http instrumentation
      '@opentelemetry/instrumentation-http': {
        ignoreIncomingPaths: ['/health', '/metrics'],
      },
    }),
  ],
});

// 3. Start SDK and handle graceful shutdown
try {
  sdk.start();
  console.log('OpenTelemetry SDK initialized successfully');
} catch (error) {
  console.error('Error initializing OpenTelemetry SDK', error);
}

process.on('SIGTERM', () => {
  sdk.shutdown()
    .then(() => console.log('SDK terminated successfully'))
    .catch((error) => console.error('Error shutting down SDK', error))
    .finally(() => process.exit(0));
});
```

### 2. Next.js Sentry Client and Server Configuration
Demonstrates secure initialization for Next.js routing integrations.

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  
  // Set tracesSampleRate to control performance monitoring cost
  tracesSampleRate: 0.05, 

  // Enable replay capture for debugging visual layouts
  replaysSessionSampleRate: 0.01,
  replaysOnErrorSampleRate: 1.0,

  // Route telemetry through internal application route to bypass adblockers
  tunnel: '/api/monitoring-tunnel',

  // Prevent logging personal identifier fields
  denyUrls: [
    /extensions\//,
    /^chrome:\/\//,
  ],
});
```

```typescript
// sentry.server.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  
  // High availability settings
  tracesSampleRate: 0.05,
  
  // Security and privacy controls
  beforeSend(event) {
    // Scrub authorization and credit card parameters manually
    if (event.request && event.request.headers) {
      delete event.request.headers['authorization'];
      delete event.request.headers['cookie'];
    }
    return event;
  },
});
```
