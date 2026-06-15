# OWASP Top 10 Security Playbook

## 1. Purpose
This playbook defines the standards and implementation patterns for mitigating the OWASP Top 10 application security risks. In a modular monolith, security boundaries must be enforced both at the network edge and between logical modules. This document provides practical, production-grade defenses to prevent unauthorized access, data exposure, and application exploitation.

## 2. Core Principles
* **Secure by Default:** Default to denying access, restricting traffic, and sanitizing inputs. Security mechanisms must run automatically without developer intervention.
* **Defense in Depth:** Implement layers of control. Do not rely solely on network-level security; validate at the application, module, and database levels.
* **Zero Trust Module Communication:** Modules within the monolith should treat inputs from other modules as untrusted, verifying schemas and permissions.
* **Least Privilege:** Services, database connections, and users must operate with the absolute minimum permissions required to perform their functions.

## 3. Decision Framework

| OWASP Risk Category | Primary Mitigation Layer | Implementation Mechanism |
| :--- | :--- | :--- |
| **A01: Broken Access Control** | Application & Database | Role-Based Access Control (RBAC), Row-Level Security (RLS) |
| **A02: Cryptographic Failures** | Data Layer | KMS encryption, Argon2id hashing, TLS 1.3 |
| **A03: Injection** | Database & Input | Parameterized queries, Zod schema validation, ORMs |
| **A04: Insecure Design** | Architecture | Threat modeling, secure communication contracts, modular boundaries |
| **A05: Security Misconfiguration**| Infrastructure & CI/CD | Infrastructure as Code linting, automated vulnerability scans |
| **A06: Vulnerable/Outdated Comp.** | CI/CD | `npm audit`, Dependabot/Renovate, Snyk integration |
| **A07: Identification/Auth Failures**| Application | Multi-Factor Auth (MFA), secure cookies, session rotation |
| **A08: Software/Data Integrity** | Infrastructure & CI/CD | Subresource Integrity (SRI), signed commits, secure registries |
| **A09: Sec. Logging/Monitoring** | Observability | OpenTelemetry, structured logging, audit trails |
| **A10: Server-Side Request Forgery**| Network & Code | DNS filtering, egress proxies, SSRF-safe HTTP clients |

---

## 4. Recommended Defaults

### HTTP Security Headers (Helmet.js Config)
Ensure that every HTTP response includes strict security headers to prevent Cross-Site Scripting (XSS), Clickjacking, and MIME sniffing.

```typescript
import helmet from 'helmet';

export const securityHeaders = helmet({
  contentSecurityPolicy: {
    useDefaults: true,
    directives: {
      "default-src": ["'self'"],
      "script-src": ["'self'", "'trusted-cdn.com'"],
      "style-src": ["'self'", "'unsafe-inline'"],
      "img-src": ["'self'", "data:", "https://images.unsplash.com"],
      "connect-src": ["'self'", "https://api.mixpanel.com"],
      "object-src": ["'none'"],
      "upgradeInsecureRequests": [],
    },
  },
  crossOriginEmbedderPolicy: true,
  crossOriginOpenerPolicy: { policy: "same-origin" },
  crossOriginResourcePolicy: { policy: "same-origin" },
  dnsPrefetchControl: { allow: false },
  frameguard: { action: "deny" },
  hsts: {
    maxAge: 31536000, // 1 year
    includeSubDomains: true,
    preload: true,
  },
  ieNoOpen: true,
  noSniff: true,
  referrerPolicy: { policy: "strict-origin-when-cross-origin" },
  xssFilter: true,
});
```

### Cookie Configuration
All session and JWT cookies must use attributes that prevent interception and client-side access.
* `httpOnly: true` (Prevents XSS extraction)
* `secure: true` (Forces HTTPS transmission)
* `sameSite: 'strict'` or `'lax'` (Mitigates CSRF)
* `path: '/'` (Restricts scope)

---

## 5. Tradeoffs

### High Security Headers vs. Third-Party Integrations
* **Pros:** Strict CSP blocks unauthorized scripts, styles, and iframe injection.
* **Cons:** Increases configuration maintenance. External services (e.g., Stripe, HubSpot, Google Analytics) will break unless explicitly whitelisted in the CSP policy.

### Strict Input Sanitization vs. Developer Velocity
* **Pros:** Standardizing on Zod schemas prevents arbitrary parameter injection and structural mutations.
* **Cons:** Developers must write schema validation for every endpoint, increasing payload definition sizes and initial construction time.

---

## 6. Anti-Patterns

### Raw SQL String Interpolation
Building SQL queries using string templates leads to SQL injection, bypasses ORM sanitization, and exposes the database.
```typescript
// ❌ CRITICAL ANTI-PATTERN: SQL Injection Vulnerability
const query = `SELECT * FROM users WHERE email = '${req.body.email}'`;
const result = await db.query(query);
```

### Wildcard CORS Configurations
Setting Access-Control-Allow-Origin to `*` allows any third-party domain to read API responses, defeating authentication boundaries.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Exposes user data to malicious origins
app.use(cors({ origin: '*' }));
```

---

## 7. Scaling Considerations
* **Distributed Rate Limiting:** A single server can manage rate limits in memory. When scaling to multiple server instances behind a load balancer, rate limiting must be delegated to a shared Redis cluster to prevent token-bucket bypasses.
* **Database Row-Level Security (RLS):** As database size grows, implement PostgreSQL RLS policies to restrict rows based on tenant ID. This isolates data at the database engine level, defending against logical bugs in application routing.

---

## 8. Production Checklist
- [ ] Helmet.js or equivalent security headers configured on all endpoints.
- [ ] CORS limited strictly to authorized production and staging subdomains.
- [ ] CSRF tokens implemented for all state-changing endpoints (`POST`, `PUT`, `DELETE`).
- [ ] Parameterized queries enforced across all database adaptors; raw string interpolation banned.
- [ ] Database credentials restricted to the minimal schema requirements (separate read/write users).
- [ ] Automated dependency scanner (e.g., Snyk, Dependabot) runs on every Pull Request.
- [ ] Input data is parsed and validated using schema definitions (Zod/Yup/Joi) prior to business logic execution.
- [ ] Argon2id or bcrypt used for password hashing with a work factor scaling parameter set to current standards.

---

## 9. Real-World Examples

The following example is a production-grade Node.js/Express middleware stack showing input validation, CORS limits, rate-limiting with Redis, and Helmet configuration.

```typescript
import express, { Request, Response, NextFunction } from 'express';
import cors from 'cors';
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';
import Redis from 'ioredis';
import { z } from 'zod';
import { securityHeaders } from './security-headers';

const app = express();
const redisClient = new Redis(process.env.REDIS_URL || 'redis://localhost:6379');

// 1. Core security headers
app.use(securityHeaders);

// 2. Parsers
app.use(express.json({ limit: '10kb' })); // Restrict payload size to prevent DoS

// 3. CORS Configuration
const allowedOrigins = ['https://app.productiondomain.com', 'https://admin.productiondomain.com'];
app.use(cors({
  origin: (origin, callback) => {
    if (!origin || allowedOrigins.indexOf(origin) !== -1) {
      callback(null, true);
    } else {
      callback(new Error('Blocked by CORS policy'));
    }
  },
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
}));

// 4. Redis-backed Rate Limiting
const rateLimiter = rateLimit({
  store: new RedisStore({
    sendCommand: (...args: string[]) => redisClient.call(args[0], ...args.slice(1)) as Promise<any>,
  }),
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per window
  message: { error: 'Too many requests, please try again later.' },
  standardHeaders: true,
  legacyHeaders: false,
});
app.use('/api/', rateLimiter);

// 5. Input Validation Middleware (Zod)
const UserCreateSchema = z.object({
  body: z.object({
    email: z.string().email(),
    password: z.string().min(12).max(72),
    name: z.string().min(2).max(100),
  }),
});

const validateSchema = (schema: z.AnyZodObject) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    try {
      await schema.parseAsync({
        body: req.body,
        query: req.query,
        params: req.params,
      });
      next();
    } catch (error) {
      if (error instanceof z.ZodError) {
        return res.status(400).json({ error: 'Validation failed', details: error.errors });
      }
      next(error);
    }
  };
};

// Route using security middleware and validator
app.post('/api/users', validateSchema(UserCreateSchema), async (req: Request, res: Response) => {
  const { email, password, name } = req.body;
  // Execution is secure from injection, payload limit enforced, and IP rate-limited
  res.status(201).json({ message: 'User payload validated and accepted.' });
});

// Error handling middleware
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Internal server error' });
});

export default app;
```
