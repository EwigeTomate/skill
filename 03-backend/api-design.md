# API Design Standards

## 1. Purpose
APIs serve as the contract between backend servers and frontend clients, mobile apps, or third-party developers. Poor API design results in breaking client changes, high serialization costs, poor front-end performance (due to over-fetching), and difficult debugging workflows due to non-standardized error payloads. This playbook establishes standards for building consistent, performant, and version-stable REST and GraphQL APIs.

---

## 2. Core Principles
* **Contract Stability**: Treat your API routes as public interfaces. Avoid modifications that break existing clients. Introduce new endpoints or version paths instead.
* **Standardized Errors**: Return errors in a uniform JSON format that is structured and machine-readable, allowing clients to handle error conditions cleanly.
* **Resource-Oriented REST**: Model REST endpoints around nouns (resources), utilizing standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) for operations.
* **Limit and Paginate**: Every endpoint returning lists of data must have strict default and maximum pagination boundaries. Never return unbound collections.

---

## 3. Decision Framework

### REST vs. GraphQL
```mermaid
graph TD
    A[Determine API Architecture] --> B{What is the consumer structure?}
    B -- Public / Third-Party Integration --> C[REST API]
    B -- Internal Web/Mobile App with Dynamic Views --> D{Are queries highly nested or custom per view?}
    D -- Yes --> E[GraphQL API]
    D -- No --> C
```

| Dimension | REST | GraphQL |
| :--- | :--- | :--- |
| **Caching** | Highly effective via standard HTTP headers (Varnish, CDN, browser). | Complex (requires specialized client tools like Apollo Client). |
| **Payload Payload Size** | Fixed per endpoint (may result in over-fetching). | Flexible (client requests exactly what it needs). |
| **Discovery** | OpenAPI (Swagger) specifications. | Self-documenting via Schema Introspection. |
| **Latency / Queries** | Multiple round-trips for nested relations. | Single query request using nested fields. |

### Versioning Strategy
* **URL Path Versioning** (Recommended Default for REST): Use path prefixes (e.g., `/api/v1/...`). Use this for major changes that break schema validations.
* **Header Versioning**: Use custom headers (e.g., `Accept-Version: 2026-06-15`). Ideal for high-velocity API platforms but complicates CDN caching paths.

---

## 4. Recommended Defaults

### URL Naming Conventions
* **Resources**: Use plural nouns in lowercase (e.g., `/api/v1/tenants`, `/api/v1/invoices`).
* **Actions**: Avoid verb paths. Instead of `/api/v1/getUsers`, use `GET /api/v1/users`.
* **Sub-resources**: Nest relationships logically (e.g., `GET /api/v1/tenants/:id/users`).

### HTTP Status Code Usage
* **`200 OK`**: Successful read, update, or action payload.
* **`201 Created`**: Resource created successfully.
* **`204 No Content`**: Resource deleted or modified successfully; no response payload returned.
* **`400 Bad Request`**: Malformed payload (JSON structural errors).
* **`401 Unauthorized`**: Authentication is missing or invalid.
* **`403 Forbidden`**: User is authenticated but lacks permission (Authorization failure).
* **`404 Not Found`**: Resource does not exist.
* **`422 Unprocessable Entity`**: Request format is correct, but payload validation failed.
* **`429 Too Many Requests`**: Rate limiting bounds exceeded.
* **`500 Internal Server Error`**: Unexpected system or database exception.

### Standardized Error Payload
All error responses must use this structured format:
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "The request payload has validation errors.",
    "details": [
      {
        "field": "billing_email",
        "issue": "Must be a valid email address."
      }
    ]
  }
}
```

---

## 5. Tradeoffs

### Offset Pagination vs. Cursor Pagination
* **Offset Pagination** (`LIMIT 50 OFFSET 100`):
  * *Pros*: Simple to write in SQL; allows jumping to arbitrary pages (e.g., Page 5).
  * *Cons*: Performance degrades at high offsets as Postgres must read all leading records. Inconsistent when rows are inserted/deleted during pagination (rows shift between pages).
* **Cursor Pagination** (`LIMIT 50 WHERE id > cursor`):
  * *Pros*: Constant-time lookup performance regardless of scale. Immune to pagination shifts on inserts/deletes.
  * *Cons*: Cannot jump to arbitrary pages; requires client to manage the next/previous cursor string.

---

## 6. Anti-Patterns
* **Returning HTTP 200 for Errors**: Including error payloads inside successful HTTP status responses.
  * *Bad*: `200 OK` with `{ "success": false, "error": "Not authenticated" }`
  * *Good*: `401 Unauthorized` with structured error JSON.
* **Exposing Database Columns Directly**: Serializing database models directly to API outputs without a serialization layer (Data Transfer Object / Presenter). This exposes password hashes, secret keys, or internal identity schemas.
* **Bypassing Statement Timeouts**: Letting slow queries run without an API gateway or web framework timeout, causing slow clients to hold HTTP threads indefinitely.

---

## 7. Scaling Considerations
* **Cursor-Based Pagination for Large Collections**: Enforce cursor pagination on any table growing beyond 50,000 records.
* **API Rate Limiting**: Implement a sliding-window rate limit using Redis. Apply limits based on IP for public endpoints, and authenticated `user_id`/`tenant_id` for protected APIs.
* **Response Compression**: Enable Gzip/Brotli compression at the proxy level (Cloudflare, Nginx, or AWS ALB) to minimize payload transit times.

---

## 8. Production Checklist
- [ ] Every API endpoint handles pagination (page limit and offset/cursor).
- [ ] Custom database schema objects are serialized to distinct API response objects (DTOs).
- [ ] Rate limits are applied to all routes.
- [ ] Error-handling middleware intercepts all uncaught exceptions, prevents stack trace leaks to the client, and returns a 500 error payload.
- [ ] API versioning is explicitly declared in the URL path.

---

## 9. Real-World Examples

### 1. Express Error Handling Middleware (TypeScript)
Centralized middleware to catch all unexpected errors, format them, and output standardized responses:

```typescript
import { Request, Response, NextFunction } from 'express';

export class AppError extends Error {
  constructor(
    public readonly statusCode: number,
    public readonly code: string,
    message: string,
    public readonly details: any[] = []
  ) {
    super(message);
    Object.setPrototypeOf(this, new.target.prototype);
  }
}

export function errorHandlerMiddleware(
  err: Error,
  req: Request,
  res: Response,
  next: NextFunction
): void {
  if (err instanceof AppError) {
    res.status(err.statusCode).json({
      error: {
        code: err.code,
        message: err.message,
        details: err.details,
      },
    });
    return;
  }

  // Log unexpected errors internally for alert/tracing systems (e.g. Sentry)
  console.error('[Unhandled Exception] Logging stack trace:', err);

  // Mask internal database/system logs from client
  res.status(500).json({
    error: {
      code: 'INTERNAL_SERVER_ERROR',
      message: 'An unexpected error occurred. Please contact support.',
    },
  });
}
```

### 2. Cursor Pagination Implementation Helper (SQL Builder Pattern)
A utility to generate cursor filters and build next/prev metadata links:

```typescript
import { Client } from 'pg';

interface PaginatedResult<T> {
  data: T[];
  pagination: {
    hasMore: boolean;
    nextCursor: string | null;
  };
}

export async function queryCursorPaginated<T extends { id: string }>(
  client: Client,
  options: {
    tableName: string;
    limit: number;
    cursor?: string; // Expects base64 encoded ID
  }
): Promise<PaginatedResult<T>> {
  const limit = Math.min(options.limit, 100); // Enforce max limit of 100
  let query = `SELECT * FROM ${options.tableName}`;
  const values: any[] = [];

  if (options.cursor) {
    const decodedId = Buffer.from(options.cursor, 'base64').toString('utf-8');
    query += ` WHERE id > $1`;
    values.push(decodedId);
  }

  // Add order and fetch one extra record to detect if more data exists
  query += ` ORDER BY id ASC LIMIT $${values.length + 1}`;
  values.push(limit + 1);

  const result = await client.query(query, values);
  const rows = result.rows as T[];

  const hasMore = rows.length > limit;
  const data = hasMore ? rows.slice(0, limit) : rows;
  
  const nextCursor = hasMore 
    ? Buffer.from(data[data.length - 1].id).toString('base64') 
    : null;

  return {
    data,
    pagination: {
      hasMore,
      nextCursor,
    },
  };
}
```
