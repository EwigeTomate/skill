# Logging Playbook: Structured JSON Logging

## 1. Purpose
In production systems, logs are not meant for human eyes to read line-by-line; they are meant to be queried and parsed by log collectors (e.g., Grafana Loki, Datadog, ELK stack, AWS CloudWatch). Text-based logs like `console.log("User logged in: " + user.id)` are difficult to query, filter, and alert on. This playbook establishes standards for structured JSON logging, standard log levels, log redaction, and context enrichment.

---

## 2. Core Principles
1. **Structured JSON in Production**: Every log entry must be output as a single line of JSON. This allows search engines to index log keys (e.g., `userId`, `requestId`) automatically for instant querying.
2. **Context Enrichment (Correlation IDs)**: Every log statement executed during a web request must contain a unique `requestId` (correlation ID) to trace database queries, service calls, and errors back to the triggering HTTP request.
3. **Redact Sensitive Information**: Never write passwords, credit card numbers, authorization tokens, or personally identifiable information (PII) to logs. Implement build-in log redaction rules.
4. **Log to Stdout**: Do not configure your application to write logs to disk files, database tables, or external APIs directly. Log to standard output (`stdout`). Let the host runner environment (e.g., Docker, Vector, Fluentbit) handle log capture, rotation, and routing.

---

## 3. Decision Framework

### Log Level Selection

| Level | Severity | When to Use | Production Handling |
| :--- | :--- | :--- | :--- |
| **FATAL** | Critical | Application is crashing or unable to boot (e.g., port already bound, database connection failure). | Immediate alerts sent to on-call engineers. |
| **ERROR** | High | A request failed due to a system exception or database timeout. | Alert triggered if count exceeds threshold. |
| **WARN** | Medium | A non-critical issue occurred that does not fail the request (e.g., fallback API used, deprecated code route). | Logged for review. |
| **INFO** | Low | Standard operational milestones (e.g., server boot, successful payment processing, user registration). | Kept for audit trails. |
| **DEBUG** | Very Low | Granular information for debugging (e.g., raw payload metadata, query execution paths). | Suppressed in production by default. |

---

## 4. Recommended Defaults

### Logging Package Standard
* **Library**: `pino` (Node.js) or standard library structured logger (`slog` in Go, `tracing` in Rust).
* **Format**: Dynamic. JSON in production; pretty-printed in development.
* **Redaction Keys**: `req.headers.authorization`, `password`, `token`, `secret`, `creditCard`.

---

## 5. Tradeoffs

### Pino vs. Winston
* **Pino Pros**:
  * **Performance**: Up to 5x faster than Winston. Writing logs in Node.js can easily block the single-threaded event loop. Pino is built specifically to minimize CPU overhead.
  * **Memory Footprint**: Extremely low memory footprint.
  * **Built-in Redaction**: Native, highly performant pattern matches for redacting secret keys.
* **Pino Cons**:
  * **Local Readability**: Out of the box, Pino JSON output is unreadable locally. Developers must pipe the output through the `pino-pretty` CLI tool.

---

## 6. Anti-Patterns
* **String Interpolation inside Logs**: Writing `logger.info(`Project ${name} created by ${user}`)`. This creates infinite distinct log message keys, preventing log indexing engines from grouping similar entries. Write: `logger.info({ projectName: name, userId: user }, "Project created")`.
* **Using `console.log()`**: Synchronous `console.log` statements in Node.js block the event loop while writing to the terminal. Under heavy load, console logs can degrade application performance by up to 50%.
* **Logging raw Exceptions without stack traces**: Writing `logger.error(error.message)`. This drops the file and line number context. Always pass the actual Error object as the first parameter: `logger.error(error, "Operation failure")`.
* **Synchronous File Writing**: Directing log packages to write to files inside the application runtime. This slows down requests and risk disk space depletion crashes.

---

## 7. Scaling Considerations
* **Asynchronous Log Shipping**: Do not let your application handle network transmissions of logs to third-party collectors. The application should write to `stdout`, and a sidecar or host daemon (like Vector, Fluentbit, or AWS CloudWatch Agent) should grab, batch, and upload the logs asynchronously.
* **Log Level Hot-Reloading**: Implement an endpoint or configuration loop to dynamically change the runtime logging level (e.g., switching from `INFO` to `DEBUG` temporarily to investigate a production bug) without restarting the container.

---

## 8. Production Checklist
- [ ] Log output format is set to raw JSON in production.
- [ ] Log levels are configurable via the `LOG_LEVEL` environment variable.
- [ ] Log redaction is active for keys representing credentials or sensitive user data.
- [ ] An HTTP middleware is active to automatically attach a `requestId` to every request log.
- [ ] Logs output to standard output (`stdout`), not to local server files.
- [ ] Stack traces are attached to all logged error events.

---

## 9. Real-World Examples

### 1. Robust Pino Logger Wrapper (`src/lib/logger.ts`)
Handles environment differences, pretty-printing, and automatic credential scrubbing.

```typescript
// src/lib/logger.ts
import pino from 'pino';

const isProduction = process.env.NODE_ENV === 'production';

// Define keys to redact from JSON output
const redactPaths = [
  'req.headers.authorization',
  'req.headers.cookie',
  'password',
  'token',
  'secret',
  'creditCard.number',
  'creditCard.cvv',
];

export const logger = pino({
  level: process.env.LOG_LEVEL || (isProduction ? 'info' : 'debug'),
  redact: {
    paths: redactPaths,
    censor: '[REDACTED]',
  },
  // Use pretty-printing only in local development
  transport: !isProduction
    ? {
        target: 'pino-pretty',
        options: {
          colorize: true,
          translateTime: 'SYS:standard',
          ignore: 'pid,hostname',
        },
      }
    : undefined,
});
```

### 2. Express Middleware for Request ID Context Propagation via AsyncLocalStorage
Ensures all logs executed during a request automatically inherit the request context.

```typescript
// src/middleware/logging-context.ts
import { Request, Response, NextFunction } from 'express';
import { AsyncLocalStorage } from 'async_hooks';
import { randomUUID } from 'crypto';
import { logger } from '../lib/logger';

// Instantiate async local storage to track context
export const loggingContext = new AsyncLocalStorage<Map<string, string>>();

export function loggingContextMiddleware(req: Request, res: Response, next: NextFunction) {
  const context = new Map<string, string>();
  
  // Extract or generate unique Request ID
  const requestId = (req.headers['x-request-id'] as string) || randomUUID();
  res.setHeader('x-request-id', requestId);

  context.set('requestId', requestId);
  
  // Optionally attach tenant/user ID if authenticated
  if (req.user?.id) {
    context.set('userId', req.user.id);
  }

  // Run downstream handlers inside the context scope
  loggingContext.run(context, () => {
    // Log incoming request details
    logger.info({
      req: {
        method: req.method,
        url: req.url,
        ip: req.ip,
      },
      requestId,
    }, 'Incoming HTTP request');

    const startTime = Date.now();

    // Log response status on completion
    res.on('finish', () => {
      const duration = Date.now() - startTime;
      logger.info({
        res: {
          statusCode: res.statusCode,
        },
        durationMs: duration,
        requestId,
      }, 'Request completed');
    });

    next();
  });
}

// Context-aware logger wrapper
export const contextLogger = {
  info: (msg: string, ...args: any[]) => {
    const store = loggingContext.getStore();
    const requestId = store?.get('requestId');
    logger.info({ requestId }, msg, ...args);
  },
  error: (err: Error, msg: string, ...args: any[]) => {
    const store = loggingContext.getStore();
    const requestId = store?.get('requestId');
    logger.error(err, { requestId }, msg, ...args);
  },
};
```
