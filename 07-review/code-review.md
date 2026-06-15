# Code Review Playbook

## 1. Purpose
This playbook defines the standards, tools, and processes for code reviews. Code reviews are a critical gate for maintaining codebase health, preventing security regressions, validating database migrations, and sharing architectural context. This document establishes guidelines for both human engineers and AI reviewer agents.

## 2. Core Principles
* **Automate the Mundane:** Style, formatting, imports ordering, linting, and basic tests must run in CI. Humans and AI agents must focus only on logic, architecture, security, and edge cases.
* **Keep Changes Small:** Target Pull Requests (PRs) of under **300 lines of code**. Large PRs lead to superficial reviews and missed bugs.
* **Direct and Constructive Feedback:** Focus comments on the code, not the developer. Provide concrete, actionable examples of alternative implementations.
* **Single Responsibility PRs:** Separate refactoring tasks, package updates, and feature implementations into distinct pull requests.

## 3. Decision Framework

```mermaid
graph TD
    A[Code Commit / Pull Request] --> B{Does CI Lint & Test Pass?}
    B -->|No| C[Reject PR and fix CI first]
    B -->|Yes| D{Does PR contain Schema or Migrations?}
    D -->|Yes| E[Require Database Owner approval]
    D -->|No| F{Does PR touch Security/Auth boundaries?}
    F -->|Yes| G[Require Security Specialist approval]
    F -->|No| H[Standard Peer / Agent Review]
```

| PR Attributes | Automated Gate (CI) | AI Agent Focus | Human Reviewer Focus |
| :--- | :--- | :--- | :--- |
| **Formatting & Linting** | Prettier / ESLint (Block PR) | Ignore | Ignore |
| **Test Coverage** | Jest / Vitest coverage (Block PR) | Identify missing edge cases | Validate test readability & mock isolation |
| **SQL & Database** | Schema validation | Detect missing indexes or N+1 queries | Review lock impacts and migration safety |
| **Security & Authz** | SAST Scanner (Semgrep/Gitleaks) | Check RBAC rules and validation bypass | Review logical access control intent |

---

## 4. Recommended Defaults

### GitHub Pull Request Template (`.github/pull_request_template.md`)
```markdown
## 1. Description
Briefly describe the change, the problem it solves, and the implementation rationale.

## 2. Database Changes
* [ ] Does this PR include database migrations? (If yes, link raw SQL)
* [ ] Have migration performance impacts been evaluated?

## 3. Security Checklist
* [ ] Are all inputs validated (Zod/Schema)?
* [ ] Are RBAC/ABAC authorization checks in place?
* [ ] Secrets and API keys are not committed.

## 4. Testing
Describe unit/integration tests added.
```

---

## 5. Tradeoffs

### Blocking CI on Test Coverage vs. Speed
* **Pros of High Coverage Requirements (e.g., 80%):** Guarantees code additions have tests; enforces design discipline.
* **Cons of High Coverage Requirements:** Encourages writing low-quality, superficial assertions just to satisfy the percentages, slowing down prototyping.

### Mandatory Pair Programming vs. Async Reviews
* **Pros of Async Reviews:** Allows deep, focused review times; does not interrupt active coding workflows.
* **Cons of Async Reviews:** Creates coordination bottlenecks and increases cycle times as authors wait for feedback loop iterations.

---

## 6. Anti-Patterns

### Bikeshedding
Spending excessive review cycles debating subjective styling decisions instead of concentrating on performance, reliability, and security.
```text
❌ Bad Comment: "Please use double quotes here instead of single quotes." (This should be enforced by Prettier)
```

### LGTM (Looks Good To Me) Rubber-Stamping
Approving complex PRs containing substantial logic changes within minutes without checking execution paths or test coverage.

---

## 7. Scaling Considerations
* **CODEOWNERS Rules:** Use GitHub's `CODEOWNERS` system to automatically route reviews based on folder scopes. For example, route DB updates under `src/db/` to the database engineering team.
* **AI review orchestration:** Integrate review agents into CI pipelines to comment on common pitfalls (like missing transaction wrappers or API response validation errors) before notifying human developers.

---

## 8. Production Checklist
- [ ] PR template set up and configured.
- [ ] ESLint, Prettier, and TypeScript compilation checks enforced on all PR gates.
- [ ] Branch protection rules require at least one approving review and green CI status before merge.
- [ ] Codeowner paths configured for database schemas, security middleware, and third-party SDK wrappers.
- [ ] AI Agent review scripts deployed to pre-process PRs and verify conformance.

---

## 9. Real-World Examples

Below is a production-grade Node.js/TypeScript script designed to run in a CI pipeline (e.g., as part of a GitHub Action or local pre-merge hook). It analyzes code changes in the PR using static analysis to ensure standard security validations are met.

```typescript
import * as fs from 'fs';
import * as path from 'path';

interface Violation {
  file: string;
  line: number;
  message: string;
  rule: string;
}

class CodeReviewAgent {
  private violations: Violation[] = [];

  public analyzeFile(filePath: string): void {
    if (!fs.existsSync(filePath)) return;
    const content = fs.readFileSync(filePath, 'utf-8');
    const lines = content.split('\n');

    lines.forEach((line, index) => {
      const lineNum = index + 1;
      
      // Rule 1: Prevent SQL raw interpolation
      if (line.includes('${') && (line.toLowerCase().includes('select ') || line.toLowerCase().includes('insert '))) {
        this.addViolation(filePath, lineNum, 'Potential raw SQL string interpolation. Use parameterized queries.', 'SEC-001');
      }

      // Rule 2: Prevent plain console.log in non-debug areas
      if (line.includes('console.log(') && !filePath.includes('test') && !filePath.includes('scripts')) {
        this.addViolation(filePath, lineNum, 'Avoid production console.log. Use logger.info or logger.error.', 'LOG-001');
      }

      // Rule 3: Ensure Express handlers have validation
      if (line.includes('router.post(') || line.includes('router.put(')) {
        // Look ahead for validateSchema in the same or next lines
        const block = lines.slice(index, index + 3).join(' ');
        if (!block.includes('validateSchema')) {
          this.addViolation(filePath, lineNum, 'Express mutation route detected without validation middleware (validateSchema).', 'SEC-002');
        }
      }
    });
  }

  private addViolation(file: string, line: number, message: string, rule: string): void {
    this.violations.push({ file, line, message, rule });
  }

  public report(): boolean {
    if (this.violations.length === 0) {
      console.log('✅ Automated Review passed: No patterns violated.');
      return true;
    }

    console.error('❌ Automated Review failed with the following violations:');
    this.violations.forEach((v) => {
      console.error(`[${v.rule}] ${v.file}:${v.line} - ${v.message}`);
    });
    return false;
  }
}

// Execution harness for PR changes
function run() {
  const agent = new CodeReviewAgent();
  const srcDir = path.join(process.cwd(), 'src');

  const walkSync = (dir: string): string[] => {
    let files: string[] = [];
    fs.readdirSync(dir).forEach((file) => {
      const filepath = path.join(dir, file);
      const stat = fs.statSync(filepath);
      if (stat.isDirectory()) {
        files = files.concat(walkSync(filepath));
      } else if (filepath.endsWith('.ts') || filepath.endsWith('.js')) {
        files.push(filepath);
      }
    });
    return files;
  };

  try {
    const filesToScan = walkSync(srcDir);
    filesToScan.forEach((file) => agent.analyzeFile(file));
    const passed = agent.report();
    process.exit(passed ? 0 : 1);
  } catch (error) {
    console.error('Failed to execute scan:', error);
    process.exit(1);
  }
}

// Only execute if run directly
if (require.main === module) {
  run();
}
```
