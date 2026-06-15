# Architecture Scorecard Playbook

## 1. Purpose
This playbook establishes a quantitative scoring framework to evaluate architectural health, module decoupling, and code complexity in a Modular Monolith. The goal is to keep the codebase clean, modular, and performant so that extracting modules into independent services remains an option without requiring code rewrites.

## 2. Core Principles
* **Decoupled domain boundaries:** Domain logic should not spill across directories. Keep tables, services, and tests local to their parent module.
* **Contract-driven integration:** Inter-module communication must traverse public, stable APIs rather than private classes or internal helper functions.
* **Database autonomy:** Modules must treat database tables as owned assets. Cross-boundary table alterations must require explicit APIs, never raw SQL joins.
* **Low cyclomatic complexity:** Maintain class and function complexity scores below targeted limits to keep logic readable and testable.

## 3. Decision Framework

### Architecture Scoring Grid (Max 100 Points)

| Category | Evaluation Metric | Weight (Pts) | Scoring Criteria |
| :--- | :--- | :--- | :--- |
| **Module Isolation** | No cross-module private folder imports. | 25 | Deduct 5 points per violation detected. |
| **Data Separation** | Zero cross-module SQL joins or direct queries. | 25 | Deduct 10 points per cross-module SQL join. |
| **Interface Quality** | Communication strictly uses defined Public Client interfaces. | 20 | Deduct 5 points for using raw DB queries or internal services. |
| **Code Simplicity** | File size < 500 lines; cyclomatic complexity < 15. | 15 | Deduct 2 points per file failing the limits. |
| **Test Coverage** | Unit + Integration coverage for core domain logic. | 15 | Score proportional to test coverage (e.g., 80% = 12pts). |

### Grade Scale
* **Grade A (>= 90 pts):** Highly decoupled, production-grade architecture. Ready to scale.
* **Grade B (80-89 pts):** Healthy architecture. Minor coupling refactors required in the next release.
* **Grade C (70-79 pts):** Technical debt building up. Refactoring sprint required before major features.
* **Grade F (< 70 pts):** Blocked. Critical architectural violations. Circular dependencies or cross-db joins present.

---

## 4. Recommended Defaults

### Module Isolation Boundary Config (`tsconfig.json` path mapping)
Use paths to explicitly separate modules, allowing easy compilation validation:
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@shared/*": ["src/shared/*"],
      "@modules/order": ["src/modules/order/index.ts"],
      "@modules/billing": ["src/modules/billing/index.ts"],
      "@modules/users": ["src/modules/users/index.ts"]
    }
  }
}
```
*Developers must only import from the index entry points defined in `paths`, never from internal paths like `@modules/order/domain/private-helper`.*

---

## 5. Tradeoffs

### Pure Module Boundaries vs. Code Duplication
* **Pros of Module Boundaries:** Prevents code rot and side effects. Ensures changes in Billing module can't break Order processing.
* **Cons of Module Boundaries:** Might require duplicating common, utility structures (e.g., simple pagination interfaces or date converters) to avoid creating artificial dependencies.

---

## 6. Anti-Patterns

### Dynamic Cross-Module Event Mutators
Emitting events from Module A that directly modify internal configurations or databases of Module B, bypassing Module B's validation pipelines.

### Shared State Variables (Global Contexts)
Storing cross-module state in global nodes or process variables instead of querying databases or passing contexts down call stacks.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Global state pollution makes modules tightly coupled
global.activeUserBillingCycle = 'monthly';
```

---

## 7. Scaling Considerations
* **Automated Dependency Linting:** Run check scripts in the PR gate. Build tools like `madge` or `dependency-cruiser` should fail builds on circular reference creation.
* **Database Schemas Mapping:** Create isolated database users per module, configuring schemas so Module A's database connection is blocked from running `SELECT` queries on Module B's tables.

---

## 8. Production Checklist
- [ ] Module schema mapping configured in database engine (PostgreSQL search paths).
- [ ] Circular dependency check script executed with zero violations.
- [ ] Internal imports conform to `@modules/name` path limits in `tsconfig.json`.
- [ ] All cross-module service dependencies injected at runtime (Dependency Injection).
- [ ] Mean class cyclomatic complexity scored below 15.
- [ ] Public API methods verified to return defined, validated response schemas.

---

## 9. Real-World Examples

Below is a production-grade TypeScript execution script using `dependency-cruiser` programmatically to detect circular dependencies and report architectural health scores.

```typescript
import { cruise, ICruiseResult } from 'dependency-cruiser';

async function auditArchitecture() {
  const options = {
    doNotFollow: 'node_modules',
    tsPreTransform: true,
    validate: true,
  };

  try {
    console.log('[Architecture Scorecard] Analyzing module imports...');
    const result = await cruise(['src'], options) as { output: ICruiseResult };
    const summary = result.output.summary;

    let totalScore = 100;
    const circularsCount = summary.circular || 0;
    const violationsCount = summary.violations ? summary.violations.length : 0;

    // Deduct 25 points per circular dependency
    const circularDeduction = circularsCount * 25;
    // Deduct 10 points per general dependency rule violation
    const violationDeduction = violationsCount * 10;

    totalScore = Math.max(0, totalScore - circularDeduction - violationDeduction);

    console.log('\n=== Architectural Audit Report ===');
    console.log(`Circular Dependencies Found: ${circularsCount}`);
    console.log(`Dependency Violations Found: ${violationsCount}`);
    console.log(`----------------------------------`);
    console.log(`ARCHITECTURAL SCORE: ${totalScore}/100`);
    console.log(`==================================`);

    if (circularsCount > 0) {
      console.error('❌ FAILED: Circular dependencies detected. You must resolve these immediately.');
      process.exit(1);
    }

    if (totalScore < 80) {
      console.error('❌ FAILED: Architectural health score is below the 80-point threshold.');
      process.exit(1);
    }

    console.log('✅ PASSED: Architecture compliance verified.');
    process.exit(0);
  } catch (error) {
    console.error('Failed to run architectural cruise audit:', error);
    process.exit(1);
  }
}

// Execute
if (require.main === module) {
  auditArchitecture();
}
```
