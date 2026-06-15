# Authentication and Authorization

## 1. Purpose
Authentication establishes identity, and authorization controls access boundaries. Failures in authentication security lead to account takeovers, privilege escalation, credential harvesting, and regulatory compliance failures. This playbook defines production-grade standards for hashing credentials, managing user sessions, and validating tokens securely.

---

## 2. Core Principles
* **Secure by Default Cookie Policies**: Session and refresh tokens must be stored in browser cookies with the flags `HttpOnly`, `Secure`, and `SameSite=Lax` (or `SameSite=Strict`). Never store session keys in `localStorage`.
* **Standardized Password Hashing**: Passwords must be hashed using computationally expensive, salt-integrated algorithms (Argon2id or bcrypt). Never roll custom cryptographic functions.
* **Cryptographic Signing Integrity**: JWTs must use asymmetric signing keys (e.g., RS256, EdDSA) or strong, randomly generated symmetric keys (HS256) of at least 256 bits, rotated periodically.
* **Fail Closed**: If authentication validations encounter errors, system access must fail closed by default.

---

## 3. Decision Framework

### Stateful Sessions vs. Stateless JWTs
```mermaid
graph TD
    A[Choose Session Strategy] --> B{Do you need instant session revocation capability?}
    B -- Yes --> C[Stateful Sessions in Redis]
    B -- No --> D{Are you running a highly distributed API network?}
    D -- Yes --> E[Stateless JWT with short lifespan & Redis Blocklist]
    D -- No --> C
```

| Dimension | Stateful Sessions (Redis) | Stateless JWTs |
| :--- | :--- | :--- |
| **Revocation** | Instant (delete key from Redis). | Hard (tokens remain valid until TTL expires, unless checked against a blocklist). |
| **Database/Cache Load** | Every request requires a cache lookup. | Zero database lookup; validated cryptographically in memory. |
| **Payload Size** | Tiny (session ID string in cookie). | Medium (claims, signatures, metadata inside token). |
| **Security Risk** | Minimal storage risk. | Exposed to signature forgery if keys leak. |

---

## 4. Recommended Defaults
* **Password Hashing**: **Argon2id** (via `argon2` Node package).
  * *Parameters*: Time cost: 3 iterations, Memory cost: 65,536 KB, Parallelism: 4 threads.
* **JWT Algorithm**: **RS256** (RSA Signature with SHA-256) for microservices or external integrations; **HS256** for single-repo modular monoliths (ensuring secret key is $\ge 32$ bytes long).
* **Token Lifespans**:
  * *Access Token*: 15 Minutes (stored in memory or short cookie).
  * *Refresh Token*: 7 Days (stored in `HttpOnly`, `Secure`, `SameSite=Lax` cookie).
* **Cookie Flags**:
  * `HttpOnly` = true (prevents client-side JS access, mitigating XSS).
  * `Secure` = true (forces HTTPS-only delivery).
  * `SameSite` = 'Lax' (balances CSRF protection with usability).

---

## 5. Tradeoffs

### Stateful Sessions vs. Stateless JWTs
* **Stateful Sessions**:
  * *Pros*: Full control. If a user logs out, resets their password, or is banned, access is terminated immediately.
  * *Cons*: Relies heavily on Redis availability. If Redis runs out of memory or crashes, all active user sessions are invalidated, logging everyone out.
* **Stateless JWTs**:
  * *Pros*: Scale horizontally without shared memory state. Ideal for stateless serverless containers (e.g., Cloudflare Workers).
  * *Cons*: Revoking access for a compromised token before expiration requires building a blocklist, which re-introduces shared state dependencies.

---

## 6. Anti-Patterns
* **Storing JWTs in LocalStorage**: Exposes access tokens directly to Cross-Site Scripting (XSS) attacks. If an attacker injects a malicious npm dependency, they can read the token instantly.
* **Algorithm "none" Vulnerability**: Standard JWT decoders can be tricked into accepting unsigned tokens if the `alg` header parameter is set to `none`. Always enforce verification parameters.
* **Rolling Your Own Cryptography**: Attempting to implement hashing using custom node crypto scripts (e.g., `md5(password + salt)`) instead of standard libraries.

---

## 7. Scaling Considerations
* **Redis Session Store**: Configure Redis session keys with explicit TTLs matched to the session duration to prevent memory leakage. Use Redis clustering if session load scales to millions of concurrent active users.
* **JWT Blocklisting with Redis Bloom Filters**: When using JWTs, maintain a Redis-backed blocklist of revoked token IDs (`jti`). Use a Bloom filter to check blocklist status in sub-millisecond times, avoiding standard database hits.
* **Asymmetric Key Servers**: Set up an internal Identity Provider (IdP) service that exposes public verification keys via a JWKS (JSON Web Key Set) endpoint (`/.well-known/jwks.json`) to allow internal services to verify tokens without querying the database.

---

## 8. Production Checklist
- [ ] Passwords are hashed using Argon2id with recommended parameters.
- [ ] Session cookies utilize `HttpOnly`, `Secure`, and `SameSite=Lax` flags.
- [ ] JWT payloads do not contain sensitive PII (e.g., passwords, SSNs).
- [ ] Token verification logic rejects the `none` algorithm explicitly.
- [ ] CORS policies restrict origins to exact domain structures (no `Access-Control-Allow-Origin: *` in authenticated paths).

---

## 9. Real-World Examples

### 1. Argon2id Password Hashing Service (TypeScript)
```typescript
import * as argon2 from 'argon2';

export class PasswordHashingService {
  /**
   * Hashes a raw password using recommended Argon2id parameters.
   */
  static async hashPassword(password: string): Promise<string> {
    return argon2.hash(password, {
      type: argon2.argon2id,
      memoryCost: 65536, // 64 MB
      timeCost: 3,
      parallelism: 4
    });
  }

  /**
   * Verifies a raw password against an existing hash.
   */
  static async verifyPassword(hash: string, password: string): Promise<boolean> {
    try {
      return await argon2.verify(hash, password);
    } catch (err) {
      console.error('[Crypto Failure] Password verification exception:', err);
      return false;
    }
  }
}
```

### 2. JWT Generation & Verification Middleware (TypeScript)
```typescript
import { Request, Response, NextFunction } from 'express';
import * as jwt from 'jsonwebtoken';

const JWT_ACCESS_SECRET = process.env.JWT_ACCESS_SECRET || 'fallback-super-secret-key-at-least-32-bytes-long';
const ACCESS_TOKEN_EXPIRY = '15m';

export interface AuthenticatedRequest extends Request {
  user?: {
    id: string;
    tenantId: string;
    role: string;
  };
}

export class AuthService {
  /**
   * Generates a signed Access Token.
   */
  static generateAccessToken(payload: { id: string; tenantId: string; role: string }): string {
    return jwt.sign(payload, JWT_ACCESS_SECRET, {
      algorithm: 'HS256',
      expiresIn: ACCESS_TOKEN_EXPIRY,
    });
  }

  /**
   * Express middleware validating JWT tokens in Cookies.
   */
  static authenticateTokenMiddleware(
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ): void {
    const token = req.cookies?.access_token;

    if (!token) {
      res.status(401).json({ error: { code: 'UNAUTHORIZED', message: 'Access token missing' } });
      return;
    }

    try {
      const decoded = jwt.verify(token, JWT_ACCESS_SECRET, {
        algorithms: ['HS256'], // Enforce HS256 explicitly to prevent algorithm confusion attacks
      }) as any;

      req.user = {
        id: decoded.id,
        tenantId: decoded.tenantId,
        role: decoded.role,
      };

      next();
    } catch (err) {
      res.status(403).json({ error: { code: 'FORBIDDEN', message: 'Invalid or expired access token' } });
    }
  }
}
```

### 3. Redis-Backed Token Blocklist Checking
Check if a token has been explicitly revoked prior to expiry (e.g. user logged out or changed password).

```typescript
import Redis from 'ioredis';
const redis = new Redis();

/**
 * Checks if a token ID (jti) is blacklisted.
 */
export async function isTokenRevoked(jti: string): Promise<boolean> {
  const result = await redis.get(`blocklist:token:${jti}`);
  return result !== null;
}

/**
 * Revokes a token ID (jti) until its natural expiration.
 */
export async function revokeToken(jti: string, ttlSeconds: number): Promise<void> {
  // Store key with same remaining TTL as the token
  await redis.set(`blocklist:token:${jti}`, 'revoked', 'EX', ttlSeconds);
}
```
