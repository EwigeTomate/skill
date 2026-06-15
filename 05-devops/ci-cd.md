# CI/CD Playbook: Safe, Automated Pipelines with GitHub Actions

## 1. Purpose
A broken deployment pipeline is an engineering bottleneck. Software pipelines must ensure that code updates are linted, tested, compiled, and deployed consistently and securely without manual developer intervention. This playbook outlines how to construct fast, reliable, and secure CI/CD pipelines using GitHub Actions, focusing on build caching, linting, testing, and passwordless OpenID Connect (OIDC) deployment credentials.

---

## 2. Core Principles
1. **Immutable Artifacts**: Build the Docker image once and promote the *same* image tag through staging and production environments. Never compile different binaries for different targets.
2. **Fail Fast**: Order your workflow steps from fastest to slowest. Run static analysis (formatting, linting, type-checking) before executing unit and integration tests.
3. **No Persistent Credentials**: Never store long-lived cloud credentials (like AWS IAM secret keys or GCP Service Account JSON keys) inside GitHub Secrets. Use short-lived OpenID Connect (OIDC) tokens.
4. **Cache Everything**: Cache package manager dependencies (`npm`, `pnpm`, `pip`, `cargo`) and Docker build layers to keep pipeline execution times under 5 minutes.

---

## 3. Decision Framework

### Standard Pipeline Flow
```
[Git Push / PR]
       │
       ▼
┌──────────────┐
│  Lint & Type │ ──(Fail)──> [Stop Pipeline & Notify]
└──────────────┘
       │ (Pass)
       ▼
┌──────────────┐
│  Unit Tests  │ ──(Fail)──> [Stop Pipeline & Notify]
└──────────────┘
       │ (Pass)
       ▼
┌──────────────┐
│ Build Image  │ (Compiles Docker image, caches layers)
└──────────────┘
       │
       ▼
┌──────────────┐
│ Vuln Scan    │ (Runs Trivy/Snyk security checks)
└──────────────┘
       │ (Pass)
       ▼
┌──────────────┐
│  OIDC Auth   │ (Request temporary IAM credentials)
└──────────────┘
       │
       ▼
┌──────────────┐
│ Deploy Step  │ (Update VPS, ECS Task, or Fly.io target)
└──────────────┘
```

---

## 4. Recommended Defaults

### GitHub Actions Environment Specifications
* **Host Runner OS**: `ubuntu-latest` (fastest execution and lowest billing multiplier).
* **Package Manager Caching**: Always use the native caching flags in Setup actions (e.g. `actions/setup-node` with `cache: 'npm'`).
* **Docker Build Driver**: Use `docker/build-push-action` configured with the GitHub Actions cache backends (`type=gha`).

---

## 5. Tradeoffs

### Managed GitHub Actions Runners vs. Self-Hosted Runners
* **Managed Runners Pros**:
  * Zero maintenance. Operating system patches, Docker services, and runner software updates are handled by GitHub.
  * Dynamically scaled. You can run 20 builds in parallel without managing queuing systems.
* **Managed Runners Cons**:
  * High cost for teams with high-frequency test suites (metered per minute).
  * Limited hardware specs (standard runners default to 2 vCPUs and 7GB RAM).
* **Self-Hosted Runners Pros**:
  * Cost-effective for massive build counts.
  * Access to dedicated, high-performance hardware (e.g., bare-metal instances with local SSD caches).
  * Allows pipeline runners to access private VPC networks directly without SSH tunnels.
* **Self-Hosted Runners Cons**:
  * Maintenance overhead. You must manage OS patching, disk space cleanup (running `docker system prune` regularly), and security isolation.

---

## 6. Anti-Patterns
* **Failing to Cache Dependencies**: Downloading all npm packages on every single commit. This wastes time, increases network costs, and introduces dependencies on external registry uptime.
* **Storing Static Secrets**: Saving static keys inside repository secrets (e.g. `AWS_ACCESS_KEY_ID`). If these keys are leaked or compromised, they grant permanent access to the cloud environment until manually revoked. Use OIDC instead.
* **Allowing Failing Steps to Pass**: Using `continue-on-error: true` on tests or linters, which lets broken code pass into staging and production branches.
* **Deploying Tagged as `:latest`**: Deploying containers without unique tags. This makes rollback operations difficult and causes tracking confusion regarding which code version is currently live in production.

---

## 7. Scaling Considerations
* **Matrix Builds**: Test your code across multiple environments (e.g., Node.js versions 18, 20, 22) in parallel to guarantee backward compatibility.
* **Concurrency Controls**: Use `concurrency` groups in your YAML workflow files to cancel older, in-flight pipeline runs when a developer pushes new commits to the same Pull Request, preserving runner capacity.
* **Docker Buildx Cache Exporters**: Direct your build cache to GitHub’s internal caching API so that future builds only rebuild modified layers, shortening Docker image build times from minutes to seconds.

---

## 8. Production Checklist
- [ ] Concurrency controls are configured to auto-cancel stale, redundant runs on PR branches.
- [ ] No long-lived credentials (like AWS keys or GCP JSON keys) are present in Github secrets; OIDC is configured.
- [ ] All package manager steps leverage build caches.
- [ ] Linter, formatter, and type-checks are executed *before* compiling binaries or running tests.
- [ ] Docker images are built and pushed using unique Git commit SHA-based tags, not `:latest`.
- [ ] Build execution status updates are sent to a developer channel (e.g., Slack or Discord webhook) on failure.

---

## 9. Real-World Examples

### 1. Verification Pipeline (`.github/workflows/verify.yml`)
Triggers on pull requests to run format checks, linting, type testing, and unit tests.

```yaml
name: Code Verification

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]

# Cancel in-progress runs for the same branch if a new commit is pushed
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  verify:
    name: Verify Codebase
    runs-on: ubuntu-latest

    steps:
      # 1. Check out git repository
      - name: Checkout Code
        uses: actions/checkout@v4

      # 2. Setup Node.js with caching enabled
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      # 3. Install dependencies deterministically
      - name: Install Dependencies
        run: npm ci

      # 4. Check formatting (Prettier)
      - name: Check Formatting
        run: npm run format:check

      # 5. Run static code analysis (ESLint)
      - name: Lint Code
        run: npm run lint

      # 6. Verify TypeScript compilation
      - name: Type Check
        run: npm run typecheck

      # 7. Run test suite
      - name: Execute Tests
        run: npm test
```

### 2. AWS OIDC Docker Build & Deploy Pipeline (`.github/workflows/deploy.yml`)
Logs in securely to AWS via OIDC (passwordless), builds the Docker image with caching, and updates an ECS service.

```yaml
name: Build and Deploy Monolith

on:
  push:
    tags:
      - 'v*.*.*' # Triggers on version tags (e.g., v1.2.3)

# Required permissions for OIDC token retrieval and repo contents access
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    name: Build & Deploy
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      # Set up Docker Buildx for advanced cache actions
      - name: Set up Docker Buildx
        uses: actions/setup-buildx-action@v3

      # Authenticate with AWS via OIDC using temporary IAM Roles
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-ecs-deploy-role
          aws-region: us-east-1
          audience: sts.amazonaws.com

      # Authenticate Docker client with AWS ECR Registry
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      # Extract tag names and SHA reference metadata
      - name: Extract Metadata
        id: meta
        run: |
          echo "tag=${GITHUB_REF#refs/tags/}" >> $GITHUB_OUTPUT
          echo "sha_short=$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT

      # Build and Push Docker image using layer caching (gha cache exporter)
      - name: Build and Push Docker Image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ${{ steps.login-ecr.outputs.registry }}/my-app:${{ steps.meta.outputs.tag }}
            ${{ steps.login-ecr.outputs.registry }}/my-app:${{ steps.meta.outputs.sha_short }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      # Register new Task Definition and update ECS Service
      - name: Deploy to Amazon ECS
        run: |
          # Retrieve current task definition template
          aws ecs describe-task-definition \
            --task-definition my-app-task \
            --query taskDefinition > task-def.json

          # Update image tag inside task definition file
          jq '.containerDefinitions[0].image = "${{ steps.login-ecr.outputs.registry }}/my-app:${{ steps.meta.outputs.tag }}"' task-def.json > new-task-def.json

          # Register new version and trigger rolling deployment
          aws ecs register-task-definition --cli-input-json file://new-task-def.json > registered-def.json
          NEW_DEF_ARN=$(jq -r '.taskDefinition.taskDefinitionArn' registered-def.json)
          
          aws ecs update-service \
            --cluster production-cluster \
            --service my-app-service \
            --task-definition $NEW_DEF_ARN \
            --force-new-deployment
```
