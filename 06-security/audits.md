# Automated Security Scanning & Audits Playbook

## 1. Purpose
This playbook defines the architecture and configuration standards for automated security auditing, vulnerability scanning, and static analysis within the CI/CD pipeline. By integrating security into the development lifecycle, we catch security flaws, exposed secrets, and outdated dependencies before they reach production.

## 2. Core Principles
* **Shift Left:** Run security checks on every pull request, not just before major releases.
* **Fail Fast, Fail Safely:** Block builds in CI/CD when high-severity or critical vulnerabilities are discovered.
* **Automated Remediation:** Use automated tools to raise pull requests for dependency upgrades.
* **Audit Trail Permanence:** Audit logs and security scanner outputs must be archived and tamper-proof to meet compliance regulations (e.g., SOC2, ISO27001).

## 3. Decision Framework

```mermaid
graph TD
    A[Code Changes Committed] --> B[Run Gitleaks Secrets Scan]
    B --> C[Run Semgrep SAST Code Scan]
    C --> D[Run npm audit / Snyk SCA Dependency Scan]
    D --> E[Build Docker Image]
    E --> F[Run Trivy Container Scan]
    F --> G[Deploy Code]
```

| Scanner Type | Phase | Focus Area | Recommended Tooling | Execution Block on Failure |
| :--- | :--- | :--- | :--- | :--- |
| **SAST (Static Analysis)** | CI (PR Build) | Code quality, SQL injection patterns, bad practices | Semgrep / SonarQube | Yes (Critical/High) |
| **SCA (Dependency Check)**| CI (Daily/PR) | Vulnerabilities in external node packages / libraries | `npm audit` / Snyk / Trivy | Yes (High/Critical) |
| **Secret Scanning** | CI (Pre-commit) | Hardcoded private keys, API keys, tokens | Gitleaks / TruffleHog | Yes (All findings) |
| **Container Scanning** | CD (Post-build) | Operating system packages, container configuration | Trivy / Anchore | Yes (High/Critical) |
| **DAST (Dynamic Analysis)**| Post-deploy | API vulnerability assessment, injection vectors | OWASP ZAP / Burp Suite | No (Report only) |

---

## 4. Recommended Defaults

### Vulnerability Remediation SLAs
Critical and High issues must have a defined remediation timeline:
* **Critical Vulnerability:** Mitigate/patch within **48 hours**.
* **High Vulnerability:** Mitigate/patch within **14 days**.
* **Medium Vulnerability:** Mitigate/patch within **30 days**.

### Custom Rule Config (Semgrep Ruleset Example)
Include standard configurations like `p/typescript` and `p/security-code-scan`.

---

## 5. Tradeoffs

### Blocking vs. Non-blocking Pipelines
* **Pros of Blocking on Failures:** Guarantees no critical CVEs or raw credentials hit the registry or production.
* **Cons of Blocking on Failures:** False positives can halt hotfixes and feature deployments, creating friction between product and security teams.

### Vendor-locked Scanners vs. Open Source Scanners
* **Pros of Open Source (Trivy, Semgrep):** Can run locally, completely free, highly customizable.
* **Cons of Open Source:** Requires managing scan results across multiple tools, writing custom scripts for unified dashboards.

---

## 6. Anti-Patterns

### Blindly Suppressing Audit Findings
Disabling rules or adding global ignore files (`.semgrepignore` or `snyk ignore`) to satisfy pipeline execution without verifying the underlying risk.
```yaml
# ❌ CRITICAL ANTI-PATTERN: Ignoring all critical warnings to pass CI
- name: Run Semgrep
  run: semgrep --config=auto --severity=error || true
```

### Delaying Dependency Updates
Allowing packages to age past multiple major versions, causing a massive refactoring overhead when security vulnerabilities force immediate upgrades.

---

## 7. Scaling Considerations
* **Caching Database Scans:** Cache dependency trees in CI runs to speed up npm/yarn audit processes.
* **Centralizing Security Dashboards:** In multi-developer environments, output SAST/SCA results in SARIF format and load them into GitHub Security Alerts or a tool like DefectDojo. This provides a single window for security triage.

---

## 8. Production Checklist
- [ ] Integrate Gitleaks checks into Git hooks and CI/CD pipelines.
- [ ] Configure `npm audit` or Yarn equivalent to run automatically on every pull request.
- [ ] Enable Semgrep or equivalent SAST scanning on pull requests.
- [ ] Implement Trivy container scans for target Docker images in release pipelines.
- [ ] Define and document triage policies for false positives.
- [ ] Schedule weekly automated dependency update runs (Dependabot/Renovate).
- [ ] Set up secure archival for all CI audit logs.

---

## 9. Real-World Examples

Below is a complete, production-ready GitHub Actions workflow file (`.github/workflows/security-scan.yml`) that runs Gitleaks, Semgrep, Dependency check, and Trivy container scanning on push and pull requests.

```yaml
name: Security Pipeline Audit

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  secret-scan:
    name: Secrets Detection
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3
        with:
          fetch-depth: 0 # Fetch all history for commit scanning

      - name: Run Gitleaks
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        # Gitleaks will return code 1 and fail the build if a secret is found

  sast-scan:
    name: Static Application Security Testing (SAST)
    runs-on: ubuntu-latest
    needs: secret-scan
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install Semgrep
        run: pip install semgrep

      - name: Run Semgrep Scans
        run: |
          semgrep scan --config=p/typescript --config=p/security-code-scan --error --exclude="node_modules"

  dependency-scan:
    name: Software Composition Analysis (SCA)
    runs-on: ubuntu-latest
    needs: secret-scan
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install Dependencies
        run: npm ci

      - name: Audit Dependencies
        # Fail build if vulnerability level is high or critical
        run: npm audit --audit-level=high

  container-scan:
    name: Container Vulnerability Scan
    runs-on: ubuntu-latest
    needs: [sast-scan, dependency-scan]
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Build Docker Image
        run: |
          docker build -t local/app:latest -f Dockerfile .

      - name: Run Trivy Scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'local/app:latest'
          format: 'table'
          exit-code: '1' # Fail action if vulnerabilities are found
          ignore-unfixed: true
          vuln-type: 'os,library'
          severity: 'CRITICAL,HIGH'
```
