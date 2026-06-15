# Security Scorecard Playbook

## 1. Purpose
This playbook defines the quantitative scoring framework for evaluating the security posture of our services. By standardizing security requirements into measurable metrics, we ensure that every deployment conforms to OWASP standards, maintains robust IAM isolation, encrypts sensitive data at rest and in transit, and produces clean audit logs.

## 2. Core Principles
* **Continuous Security Validation:** Security posture must be continuously quantified and verified at compile time, deploy time, and runtime.
* **Non-Negotiable Baselines:** A project must satisfy 100% of all Critical Security Controls to be cleared for production.
* **Traceable Identities:** All service interactions, configuration changes, and user activities must be signed and auditable.
* **Zero Trust IAM:** Run services with the absolute minimal access rights necessary. Deny wildcard IAM rules.

## 3. Decision Framework

### Security Scoring Matrix (Max 100 Points)

| Category | Evaluation Metric | Weight (Pts) | Scoring Criteria |
| :--- | :--- | :--- | :--- |
| **Data Protection** | TLS 1.3 enforced, Database encrypted at rest, secrets fetched from KMS. | 25 | Deduct 25 points if secrets are plaintext in code. |
| **Authentication** | MFA active on all entries, strong password hashing (Argon2id), secure cookies. | 20 | Deduct 15 points if cookies miss `httpOnly` or `secure`. |
| **Dependency Health**| Zero Critical or High CVEs in third-party library dependencies. | 20 | Deduct 10 points per unresolved High CVE. |
| **Infrastructure IAM**| No wildcard IAM policies, metadata service locked down, egress proxy active. | 20 | Deduct 10 points if wildcard policies (`*`) are detected. |
| **Audit & Logging** | OpenTelemetry tracer active, security events exported to SIEM, no PII leak. | 15 | Deduct 10 points if authorization errors are not logged. |

### Posture Classification
* **Secure (>= 90 pts):** Passed all baselines. Cleared for production.
* **At Risk (75-89 pts):** Basic compliance. Minor findings must be mitigated within 14 days.
* **Non-Compliant (< 75 pts):** Deployments blocked. Immediate corrective action required.

---

## 4. Recommended Defaults

### JWT Signature & Verification Strategy
Always sign JWTs using asymmetric cryptography (e.g., RS256/ES256) instead of symmetric HS256 to prevent compromise of private keys when scaling verification to other modules.
* **Algorithm:** RS256 (RSA Signature with SHA-256)
* **Token Expiration:** Access Token = 15 minutes, Refresh Token = 7 days (stored in HTTP-Only Cookie with path `/api/auth/refresh`).

---

## 5. Tradeoffs

### Asymmetric (RS256) vs. Symmetric (HS256) JWT Signing
* **Pros of Asymmetric (RS256):** Services can verify tokens using the public key without needing the private key, preventing private key propagation.
* **Cons of Asymmetric (RS256):** Significantly higher computational overhead for signing and verifying tokens compared to HS256.

---

## 6. Anti-Patterns

### Secret Exposure in Environment Dumps
Providing endpoint routes that output environment information for debugging.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Exposes server configuration and secrets
app.get('/api/debug-env', (req, res) => {
  res.json(process.env);
});
```

### Static Encryption Salts
Hardcoding salt values for password hashing or data cryptography routines, allowing pre-computation attacks (rainbow tables).
```typescript
// ❌ CRITICAL ANTI-PATTERN: Shared static salt
const hash = crypto.pbkdf2Sync(password, 'STATIC_GLOBAL_SALT', 10000, 64, 'sha512');
```

---

## 7. Scaling Considerations
* **Distributed Signature Verification:** Utilize JWKS (JSON Web Key Sets) endpoints. As the monolith splits or scales, services fetch the public key dynamically from an internal identity provider, enabling keys rotation without service redeployment.
* **Egress Firewalls:** Restrict target containers to only call whitelisted external IPs, mitigating data exfiltration during Server-Side Request Forgery (SSRF) exploits.

---

## 8. Production Checklist
- [ ] TLS 1.3 is enforced at the load balancer or reverse proxy boundary.
- [ ] Database credentials, API tokens, and encryption keys are retrieved from Secrets Manager.
- [ ] Security scanners (Gitleaks, Semgrep, Trivy) run on every push event.
- [ ] Cookies set with `httpOnly`, `secure`, and `sameSite='strict'`.
- [ ] High-entropy hashing (Argon2id or bcrypt) used for password storage.
- [ ] Unauthorized request alerts (401/403 spikes) trigger alerts in PagerDuty/Slack.
- [ ] No wildcard characters present in CORS headers or cloud IAM profiles.

---

## 9. Real-World Examples

Below is an automated security configuration check script (`verify-security-config.ts`) written in Node.js/TypeScript. It checks application configuration files for insecure settings (like disabled SSL or weak session properties) and returns a quantitative security score.

```typescript
import * as fs from 'fs';
import * as path from 'path';

interface SecurityCheck {
  id: string;
  name: string;
  penalty: number;
  verify: (files: Map<string, string>) => boolean; // returns TRUE if SECURE, FALSE if INSECURE
}

class SecurityAuditor {
  private files = new Map<string, string>();
  private checks: SecurityCheck[] = [];

  constructor() {
    this.loadConfigFiles();
    this.registerChecks();
  }

  private loadConfigFiles() {
    const filesToLoad = [
      { name: 'tsconfig.json', path: path.join(process.cwd(), 'tsconfig.json') },
      { name: '.env', path: path.join(process.cwd(), '.env') },
      { name: 'package.json', path: path.join(process.cwd(), 'package.json') },
      { name: 'server.ts', path: path.join(process.cwd(), 'src', 'server.ts') }
    ];

    filesToLoad.forEach((f) => {
      if (fs.existsSync(f.path)) {
        this.files.set(f.name, fs.readFileSync(f.path, 'utf-8'));
      }
    });
  }

  private registerChecks() {
    this.checks.push(
      {
        id: 'SEC-001',
        name: 'HTTPS Enforcement',
        penalty: 30,
        verify: (files) => {
          const serverContent = files.get('server.ts') || '';
          // Ensure HTTP is not used explicitly in production configurations
          return !serverContent.includes('http.createServer') || serverContent.includes('https.createServer') || serverContent.includes('trust proxy');
        }
      },
      {
        id: 'SEC-002',
        name: 'Secure Cookie Parameters',
        penalty: 25,
        verify: (files) => {
          const serverContent = files.get('server.ts') || '';
          if (!serverContent.includes('cookie:')) return true; // No cookies used
          return serverContent.includes('secure: true') && serverContent.includes('httpOnly: true');
        }
      },
      {
        id: 'SEC-003',
        name: 'No committed secrets in .env',
        penalty: 30,
        verify: (files) => {
          const envContent = files.get('.env') || '';
          // Look for actual keys rather than placeholders
          const hasHardcodedKeys = /DATABASE_URL=(mongodb|postgresql|mysql):\/\/[^\s]+:[^\s]+@/.test(envContent);
          return !hasHardcodedKeys;
        }
      },
      {
        id: 'SEC-004',
        name: 'Vulnerable Hashing Algorithms',
        penalty: 15,
        verify: (files) => {
          const serverContent = files.get('server.ts') || '';
          // Avoid MD5 or SHA1 for password structures
          const usesWeakHash = /createHash\('(md5|sha1)'\)/i.test(serverContent);
          return !usesWeakHash;
        }
      }
    );
  }

  public runAudit(): void {
    let score = 100;
    console.log('=== Running Security Configuration Audit ===\n');

    this.checks.forEach((check) => {
      const isSecure = check.verify(this.files);
      if (isSecure) {
        console.log(`[OK] ${check.id} - ${check.name} passed.`);
      } else {
        score -= check.penalty;
        console.log(`[FAIL] ${check.id} - ${check.name} failed! (-${check.penalty} pts)`);
      }
    });

    const finalScore = Math.max(0, score);
    console.log(`\n===========================================`);
    console.log(`SECURITY POSTURE SCORE: ${finalScore}/100`);
    console.log(`===========================================`);

    if (finalScore < 85) {
      console.error('❌ FAILED: Security configurations are non-compliant.');
      process.exit(1);
    } else {
      console.log('✅ PASSED: Core security settings verified.');
      process.exit(0);
    }
  }
}

// Run audit
if (require.main === module) {
  new SecurityAuditor().runAudit();
}
```
