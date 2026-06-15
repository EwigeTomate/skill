# Project Readiness Checklist Playbook

## 1. Purpose
This playbook defines the readiness gating process before launching a new product, core module, or service branch into production. Operating on a single solid server or scaling horizontally requires consistent checks on health metrics, rollbacks, telemetry, and boundary tests. This playbook establishes a quantitative gate to ensure production stability.

## 2. Core Principles
* **Quantitative Quality Gates:** Release decisions must not be based on subjective feelings. Use a structured scorecard; projects must score at least **85%** to proceed to production.
* **Repeatable Verification:** Readiness checks must be actionable, verifiable, and executable locally or in CI/CD pipeline automation.
* **Immutable State Checks:** Once readiness checks pass, the deployment artifact (Docker image tag, commit SHA) must be locked to prevent post-verification drifts.
* **Cross-Functional Accountability:** Product owners, database administrators, and security leads must sign off on their respective domain checks.

## 3. Decision Framework

```mermaid
graph TD
    A[Evaluate Project Score] --> B{What is the total scorecard score?}
    B -->|Score >= 90%| C[Approved for Deployment]
    B -->|80% <= Score < 90%| D[Conditional Release: Fix non-blocking issues in 7 days]
    B -->|Score < 80%| E[Blocked: Remediation required, rerun audits]
```

### Readiness Gating Thresholds
| Total Percentage | Release Category | Required Actions |
| :--- | :--- | :--- |
| **90% - 100%** | **Full Production** | Normal rollout process, zero restrictions. |
| **80% - 89%** | **Conditional Release** | Can deploy. Must log remediation tickets in backlog for completion within 1 sprint. |
| **Below 80%** | **Blocked** | Deployments locked. Review and correct failure categories, then reschedule review. |

---

## 4. Recommended Defaults

### Scorecard Weights
* **Security & Authz:** 25%
* **Observability & Logging:** 20%
* **Database & Migration Safety:** 20%
* **Failure Handling & Rollbacks:** 20%
* **Performance & Load testing:** 15%

---

## 5. Tradeoffs

### Rigid Readiness Gate vs. High Delivery Velocity
* **Pros of Rigid Gate:** Drastically reduces production incident counts and sev-1 downtime. Ensures system telemetry is present before failure occurs.
* **Cons of Rigid Gate:** Increases initial feature time-to-market. Requires developer effort to build dashboards, alerts, and runbooks prior to release.

---

## 6. Anti-Patterns

### Manual "Checkbox Racing"
Ticking off readiness checklists without performing the actual testing or verification (e.g. marking "Load Testing Completed" when only a single user run was checked).

### Post-Facto Telemetry Configuration
Deploying a product with the intent of configuring tracing, alerts, and dashboards "sometime next week" after the code goes live.

---

## 7. Scaling Considerations
* **Continuous Compliance Checking:** Instead of manual validation, run automated check scripts in the CI pipeline that parse config files, test coverage, and Docker configurations to calculate parts of the scorecard automatically.
* **Metadata Tracking:** Store a `.readiness.json` record in the repository root tracking historical readiness scores per release tag for compliance auditing.

---

## 8. Production Checklist
- [ ] Database migration scripts review completed and rollback tests executed.
- [ ] OpenTelemetry span generation and healthcheck endpoint (`/healthz`) verified.
- [ ] Load testing has validated service behavior under 150% peak expected load.
- [ ] Security scanners (Snyk, Semgrep, Gitleaks) report zero high/critical alerts.
- [ ] Logging output contains no plaintext passwords, PII, or raw secrets.
- [ ] Secrets Manager access roles and credentials configured correctly for target space.
- [ ] Incident Response Runbook documented and shared with support staff.

---

## 9. Real-World Examples

Below is a production-grade Node.js/TypeScript automation script (`verify-readiness.ts`) that verifies structural repository standards, calculates a project readiness score, and returns an exit code.

```typescript
import * as fs from 'fs';
import * as path from 'path';

interface ChecklistItem {
  name: string;
  weight: number;
  check: () => boolean;
  description: string;
}

class ReadinessValidator {
  private items: ChecklistItem[] = [];

  constructor() {
    this.registerChecks();
  }

  private registerChecks() {
    this.items.push(
      {
        name: 'Dockerfile Exists',
        weight: 15,
        description: 'Verify Docker deployment configurations are committed.',
        check: () => fs.existsSync(path.join(process.cwd(), 'Dockerfile')),
      },
      {
        name: 'Healthcheck Endpoint Present',
        weight: 15,
        description: 'Verify code implements a public health status route.',
        check: () => {
          const srcPath = path.join(process.cwd(), 'src');
          if (!fs.existsSync(srcPath)) return false;
          // Look for /healthz or /health mentions in code
          return this.searchInDirectory(srcPath, /healthz|health/);
        },
      },
      {
        name: 'OpenTelemetry Configured',
        weight: 20,
        description: 'Ensure tracing and APM instrumentation are configured.',
        check: () => {
          const traceConfig = path.join(process.cwd(), 'src', 'tracing.ts');
          return fs.existsSync(traceConfig);
        },
      },
      {
        name: 'Security Gitleaks Configuration',
        weight: 25,
        description: 'Ensure repo is protected against credentials leak.',
        check: () => {
          return fs.existsSync(path.join(process.cwd(), '.gitleaks.toml')) || 
                 fs.existsSync(path.join(process.cwd(), '.gitleaksignore'));
        },
      },
      {
        name: 'Database Migrations Directory',
        weight: 25,
        description: 'Ensure database schemas and migration records are versioned.',
        check: () => {
          return fs.existsSync(path.join(process.cwd(), 'prisma', 'migrations')) ||
                 fs.existsSync(path.join(process.cwd(), 'migrations')) ||
                 fs.existsSync(path.join(process.cwd(), 'src', 'db', 'migrations'));
        },
      }
    );
  }

  private searchInDirectory(dir: string, pattern: RegExp): boolean {
    const files = fs.readdirSync(dir);
    for (const file of files) {
      const filepath = path.join(dir, file);
      const stat = fs.statSync(filepath);
      if (stat.isDirectory()) {
        if (this.searchInDirectory(filepath, pattern)) return true;
      } else if (filepath.endsWith('.ts') || filepath.endsWith('.js')) {
        const content = fs.readFileSync(filepath, 'utf-8');
        if (pattern.test(content)) return true;
      }
    }
    return false;
  }

  public evaluate(): void {
    let totalScore = 0;
    let earnedScore = 0;

    console.log('=== Starting Quantitative Project Readiness Review ===\n');

    this.items.forEach((item) => {
      totalScore += item.weight;
      const passed = item.check();
      if (passed) {
        earnedScore += item.weight;
        console.log(`[PASS] (${item.weight}%) - ${item.name}: ${item.description}`);
      } else {
        console.log(`[FAIL] ( 0% / ${item.weight}%) - ${item.name}: ${item.description}`);
      }
    });

    const finalPercent = Math.round((earnedScore / totalScore) * 100);
    console.log(`\n======================================================`);
    console.log(`FINAL READINESS SCORE: ${finalPercent}%`);
    console.log(`======================================================`);

    if (finalPercent >= 85) {
      console.log('✅ Approved: Project matches readiness constraints.');
      process.exit(0);
    } else {
      console.error('❌ Rejected: Project score is below the 85% gate.');
      process.exit(1);
    }
  }
}

// Execute
new ReadinessValidator().evaluate();
```
