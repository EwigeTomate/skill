# Secrets Management Playbook

## 1. Purpose
This playbook defines the architecture, tools, and practices for secure secrets management. In a production environment, database credentials, API keys, encryption keys, and third-party tokens must never be hardcoded, logged, or checked into version control. This document provides developers with standard patterns to retrieve, rotate, and isolate secrets.

## 2. Core Principles
* **Zero Secrets in Code:** No configuration files with hardcoded values, credentials, or private keys may ever be committed to Git.
* **Retrieve at Runtime:** Fetch sensitive configurations from a secure, authenticated secrets manager during system bootstrap or dynamically with caching.
* **Strict Least Privilege:** Assign IAM execution roles to the application process, limiting read access to only the specific secrets needed for the active environment.
* **Automatic Rotation:** Design applications to handle temporary connections and credentials changes gracefully, enabling automated rotation.
* **Log Sanitization:** Ensure logging configurations automatically redact variables containing keys, passwords, and tokens.

## 3. Decision Framework

```mermaid
graph TD
    A[Is it local development?] -->|Yes| B[Use .env.local ignored in Git]
    A -->|No| C[Is it a Containerized Cloud VPS/Hetzner/AWS/Render?]
    C -->|Yes - Cloud Native AWS/GCP| D[AWS Secrets Manager / GCP Secret Manager]
    C -->|Yes - Independent / Bare Metal| E[HashiCorp Vault / Infisical / Doppler]
    
    D --> F[Runtime fetch with Local In-Memory Cache & TTL]
    E --> F
```

| Deployment Environment | Secret Store Choice | Access Protocol | Injection Mechanism |
| :--- | :--- | :--- | :--- |
| **Local Development** | `.env.local` (Git ignored) | Local environment variables | dotenv / dotenv-flow |
| **Hetzner / Render / Fly.io** | Doppler / Infisical / KMS | API Endpoint / Dynamic Pull | CLI injection into process environment |
| **AWS ECS / EKS / EC2** | AWS Secrets Manager / Parameter Store | IAM Task Role + SDK | In-memory configuration fetching at startup |
| **GCP Cloud Run / GKE** | GCP Secret Manager | IAM Service Account + SDK | Dynamic mounting as volumes or environment variables |

---

## 4. Recommended Defaults

### File Isolation (`.gitignore`)
Every repository must contain these lines at a minimum:
```text
# Secrets and Credentials
.env
.env.local
.env.production
.env.staging
*.pem
*.key
.secrets/
```

### Encryption & Storing Specs
* **Encryption Algorithm:** Advanced Encryption Standard (AES) with a 256-bit key length (AES-256-GCM) for data at rest inside secret stores.
* **Rotation Window:** Dynamic database credentials must rotate every 30 days. High-impact service keys (AWS IAM, SendGrid, Stripe) must rotate every 90 days.

---

## 5. Tradeoffs

### Runtime SDK Fetching vs. Environment Variable Injection (CI/CD)
* **Pros of SDK Fetching:** Secrets never touch the disk or container orchestration configuration. Reduces exposure via `env` process inspection. Allows dynamic rotation without process restarts.
* **Cons of SDK Fetching:** Slows down container startup. Adds external network and service dependency during application bootstrap. If the Secret Manager is down, the application cannot boot.

### CLI Injectors (e.g., Doppler/Infisical) vs. Native Secrets Managers
* **Pros of CLI Injectors:** Single interface across multiple clouds and local machines. Very high developer experience.
* **Cons of CLI Injectors:** Adds third-party dependency. Requires setting up extra sync connectors or agents.

---

## 6. Anti-Patterns

### Committing Production Secrets to Git
Checking in decryptable files or raw credentials to repository branches.
```bash
# ❌ CRITICAL ANTI-PATTERN: Committing env files to version control
git add .env.production
git commit -m "update database password"
```

### Logging process.env
Dumping all environment configurations during system failures or debug dumps.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Leaks secrets to stdout, files, and aggregators like Datadog or Sentry
console.log("System Config:", process.env);
```

---

## 7. Scaling Considerations
* **Caching & TTL:** To prevent API rate-limiting and billing spikes from the cloud Secret Manager (which charges per API call), applications must cache secrets locally in memory with a TTL (e.g., 5-15 minutes).
* **Graceful Failover:** In case of Secret Manager failure during a cache refresh, the system should fall back to the cached values until expiration plus a grace period (e.g., 1 hour).

---

## 8. Production Checklist
- [ ] Ensure `.env` is listed in the global and local `.gitignore` files.
- [ ] Enable KMS encryption using customer-managed keys (CMK) for Secrets Manager.
- [ ] Configure IAM roles with specific access boundaries (no wildcard `secretsmanager:*` permissions).
- [ ] Set up automated secret rotation with a Lambda/Cloud Function hook.
- [ ] Install git secrets scanning hook (e.g., `gitleaks` or `trufflehog`) in CI/CD pipeline.
- [ ] Configure application logging libraries (Winston/Pino) to strip `Authorization` headers and fields matching `/password|secret|token|key/i`.

---

## 9. Real-World Examples

Below is a production-grade TypeScript class using the AWS Secrets Manager SDK to dynamically fetch, parse, and cache database credentials and API keys with a TTL fallback.

```typescript
import { SecretsManagerClient, GetSecretValueCommand } from '@aws-sdk/client-secrets-manager';

interface AppSecrets {
  DATABASE_URL: string;
  STRIPE_SECRET_KEY: string;
  JWT_SECRET: string;
}

export class SecretsManagerService {
  private client: SecretsManagerClient;
  private secretName: string;
  private cachedSecrets: AppSecrets | null = null;
  private cacheExpiry: number = 0;
  private readonly ttlMs: number = 10 * 60 * 1000; // 10 minutes cache

  constructor(region: string, secretName: string) {
    this.client = new SecretsManagerClient({ region });
    this.secretName = secretName;
  }

  /**
   * Fetches app secrets with dynamic caching and in-memory TTL check
   */
  async getSecrets(): Promise<AppSecrets> {
    const now = Date.now();
    
    if (this.cachedSecrets && now < this.cacheExpiry) {
      return this.cachedSecrets;
    }

    try {
      console.log(`[SecretsManager] Fetching secret ${this.secretName} from AWS...`);
      const response = await this.client.send(
        new GetSecretValueCommand({ SecretId: this.secretName })
      );

      if (!response.SecretString) {
        throw new Error(`Secret ${this.secretName} returned empty payload or binary format.`);
      }

      const parsedSecrets = JSON.parse(response.SecretString) as AppSecrets;
      
      // Update cache
      this.cachedSecrets = parsedSecrets;
      this.cacheExpiry = now + this.ttlMs;

      return parsedSecrets;
    } catch (error) {
      console.error('[SecretsManager] Failed to fetch secrets from provider:', error);
      
      // Fallback: If we have an expired cache, reuse it instead of crashing the system
      if (this.cachedSecrets) {
        console.warn('[SecretsManager] Falling back to expired in-memory cache.');
        return this.cachedSecrets;
      }
      
      throw new Error(`CRITICAL: Secrets fetching failed and no fallback is available: ${(error as Error).message}`);
    }
  }

  /**
   * Clear cache for testing or manual rotation triggers
   */
  clearCache(): void {
    this.cachedSecrets = null;
    this.cacheExpiry = 0;
  }
}

// Usage in Application Bootstrap
// import { SecretsManagerService } from './SecretsManagerService';
// 
// async function bootstrap() {
//   const secretsService = new SecretsManagerService('us-east-1', 'production/monolith/config');
//   const secrets = await secretsService.getSecrets();
//   
//   // Initialize database pool
//   const dbPool = new Pool({ connectionString: secrets.DATABASE_URL });
//   
//   // Initialize Stripe
//   const stripe = new Stripe(secrets.STRIPE_SECRET_KEY);
// }
```
