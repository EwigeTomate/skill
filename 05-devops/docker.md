# Docker Playbook: Secure, Multi-Stage Containerization

## 1. Purpose
Containers are the standard unit of deployment for modern cloud-native applications. However, basic Dockerfiles frequently produce images that are bloated (often exceeding 1 GB), slow to build, and insecure (running processes as root with unpatched system vulnerabilities). This playbook outlines how to construct secure, lightweight, and performant Docker images using multi-stage builds, non-root execution contexts, and optimized layer caching.

---

## 2. Core Principles
1. **Multi-Stage Builds**: Keep compilation tools, test runners, and package managers out of the final production image. The production stage should contain *only* the minimum runtime binary or built static files.
2. **Run as Non-Root**: Never run containerized applications with root privileges. Create a dedicated system user with minimal permissions inside the container.
3. **Optimize Layer Caching**: Order Dockerfile commands from least-frequently-changed to most-frequently-changed. Copy lockfiles and install dependencies *before* copying application source code.
4. **Colocate Ignoring**: Always define a `.dockerignore` file to prevent copying local node_modules, build artifacts, git repositories, and secrets into the Docker build context.

---

## 3. Decision Framework

### Choosing the Base Image

| Base Image Category | Typical Size | Use Case | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- |
| **Alpine Linux** (`-alpine`) | ~5MB | Lightweight scripts, simple Go/Rust binaries | Minimal size, tiny attack surface | Uses `musl` libc instead of `glibc`. Can cause compatibility and performance bugs with Node.js/Python packages. |
| **Debian Slim** (`-slim`) | ~30MB | Node.js, Python, Ruby, JVM runtimes | High compatibility, uses standard `glibc` | Slightly larger than Alpine |
| **Distroless** (`distroless`) | ~20MB | High-security compiled applications (Go, Java) | Contains ONLY the app and runtime, zero shell/utilities, maximum security | Hard to debug interactively; requires remote debug wrappers |

### Base Image Choice Guide
```
Is the application a statically compiled binary (e.g. Go, Rust)?
├── Yes: Use Google Distroless Static (or scratch if zero dependencies)
└── No: Does it require a dynamic interpreter (Node.js, Python)?
    ├── Yes: Are there C-bindings or native modules compiled on install?
    │   ├── Yes: Use Debian Slim (for glibc compatibility)
    │   └── No: Alpine (if lightweight is preferred)
    └── No: Use Debian Slim
```

---

## 4. Recommended Defaults

### Standard `.dockerignore`
```ignore
# Folders
.git
.github
node_modules
.next
out
dist
build
coverage

# Environments and Secrets
.env*
*.pem
*.key
credentials.json

# System files
.DS_Store
Thumbs.db
npm-debug.log*
yarn-debug.log*
yarn-error.log*
```

---

## 5. Tradeoffs

### Alpine vs. Debian Slim for Node.js Applications
* **Alpine Pros**:
  * Smaller initial download size (~5MB base vs ~30MB base).
* **Alpine Cons**:
  * The `musl` memory allocator can be significantly slower than `glibc` (used by Debian/Ubuntu) for memory-intensive operations (such as compiling TypeScript or handling large JSON objects).
  * Node modules that wrap native C/C++ binaries (e.g., `bcrypt`, `sharp`, `prisma`) must be compiled from source on Alpine, increasing build times significantly.
* **Debian Slim Pros**:
  * Standard `glibc` execution context, matching local developer environments (like macOS/Linux).
  * Out-of-the-box support for pre-compiled native binaries, ensuring fast dependency installations.

---

## 6. Anti-Patterns
* **Running as `root` (UID 0)**: Failing to specify the `USER` command. If an attacker exploits a remote code execution vulnerability in your application, they immediately inherit root access to the host network and system namespace.
* **Using the `latest` Tag**: Specifying `FROM node:latest` or `FROM python:latest`. This makes builds non-deterministic. An upstream update can silently break compilation or introduce security flaws during standard CI runs. Always use exact version hashes or tags (e.g., `node:20.11.0-slim`).
* **Including Runtime Secrets in Build Args**: Using `ARG` or `ENV` to hardcode database passwords or API keys during build time. These values are baked into the image history and can be easily extracted by anyone with access to pull the image.
* **Installing Development Dependencies in Production**: Failing to run `npm prune --production` or equivalent dependency cleanup commands, which keeps test suites, mock engines, and dev tooling in production environments.

---

## 7. Scaling Considerations
* **Registry Cost and Latency**: Large Docker images (>500MB) slow down automated deployments. During scaling actions (auto-scaling up under traffic spikes), the container orchestration engine must pull the image. A 50MB image starts in seconds; a 1GB image can take minutes, causing downtime.
* **CI/CD Cache Actions**: Optimize build times in GitHub Actions using build cache drivers (`type=gha`, `type=registry`). This ensures layers like dependency compilation are shared across runs and not rebuilt from scratch.
* **Vulnerability Scanning**: Automatically run container scanners (e.g., Trivy or Grype) on every built image inside the CI/CD pipeline, failing builds that contain High or Critical CVEs.

---

## 8. Production Checklist
- [ ] Base image tags specify major, minor, and patch versions (no `latest` or generic `slim` tags).
- [ ] Multi-stage build is configured, separating build-time compilation from execution environments.
- [ ] Explicit `.dockerignore` file is present at the root, blocking secrets and local vendor files.
- [ ] A dedicated non-root user/group is created, and the `USER` directive is declared before the entrypoint.
- [ ] Read-only permissions are enforced where possible (`COPY --chown=node:node`).
- [ ] Production dependencies are pruned (`npm ci --only=production` or `pnpm prune`).
- [ ] Temporary files, caches (like `yarn-cache` or `apt` lists), and compiler residues are removed during the build.

---

## 9. Real-World Examples

### 1. Production-Grade Next.js Multi-Stage Dockerfile (App Router)
This configuration leverages the standalone output build feature in Next.js, yielding an image size under 100MB.

```dockerfile
# Stage 1: Dependency Installer
FROM node:20.11.0-slim AS deps
WORKDIR /app

# Install system dependencies needed for native module compilation
RUN apt-get update && apt-get install -y --no-install-recommends \
    libc6 \
    && rm -rf /var/lib/apt/lists/*

# Copy package configurations
COPY package.json package-lock.json ./
RUN npm ci

# Stage 2: Application Builder
FROM node:20.11.0-slim AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Disable telemetry during build-time
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production

# Compile application
RUN npm run build

# Stage 3: Runner Environment
FROM node:20.11.0-slim AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"
ENV NEXT_TELEMETRY_DISABLED=1

# Create non-root system user
RUN groupadd --system --gid 1001 nodejs && \
    useradd --system --uid 1001 --gid nodejs nextjs

# Copy built public assets and standalone server configurations
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

# Switch to non-root execution context
USER nextjs

EXPOSE 3000

CMD ["node", "server.js"]
```

### 2. High-Performance Node.js TypeScript API Dockerfile
Ideal for NestJS, Express, or Fastify APIs.

```dockerfile
# Stage 1: Build source
FROM node:20.11.0-slim AS builder
WORKDIR /usr/src/app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Prune dev dependencies to minimize runtime image footprint
RUN npm prune --production

# Stage 2: Runtime Runner
FROM node:20.11.0-slim AS runner
WORKDIR /usr/src/app

ENV NODE_ENV=production

# Create non-root node execution user
RUN groupadd --system --gid 1001 nodejs && \
    useradd --system --uid 1001 --gid nodejs nodejs

# Copy pruned node_modules and built javascript
COPY --from=builder --chown=nodejs:nodejs /usr/src/app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /usr/src/app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /usr/src/app/package.json ./package.json

USER nodejs

EXPOSE 8080

CMD ["node", "dist/main.js"]
```
