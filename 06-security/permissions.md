# Authorization & Permissions Playbook

## 1. Purpose
This playbook defines the architecture for authenticating identity and authorizing actions (RBAC and ABAC) within the system. Enforcing permissions correctly prevents horizontal and vertical privilege escalation, secures resource ownership, and allows auditability.

## 2. Core Principles
* **Explicit Deny by Default:** If a permission, policy, or route match is not explicitly defined and granted, access must be blocked.
* **Separation of Policy and Logic:** Keep permission rules separate from business workflows. Do not hardcode "if admin" logic inside deep domain services.
* **Contextual Authorization (ABAC):** Beyond roles, validate dynamic attributes (e.g., tenant containment, resource ownership, IP range, or time of request).
* **Fail Safe:** If permission checks fail, crash or return an empty/unauthorized response rather than proceeding.

## 3. Decision Framework

```mermaid
graph TD
    A[Determine Authz Strategy] --> B{Are permissions static & based on job titles?}
    B -->|Yes| C[Use Role-Based Access Control - RBAC]
    B -->|No| D{Are permissions dynamic based on resource ownership or tenant context?}
    D -->|Yes| E[Use Attribute-Based Access Control - ABAC]
    D -->|Both| F[Hybrid Model: Roles grant base permissions, Attributes restrict scope]
```

| Authorization Model | Ideal For | Implementation Complexity | Performance Cost |
| :--- | :--- | :--- | :--- |
| **RBAC (Role-Based)** | Coarse access controls (e.g., `Admin`, `BillingManager`, `Member`). | Low | Low (cached easily) |
| **ABAC (Attribute-Based)** | Fine-grained controls (e.g., "Allow Editor to update Document if Document.status is 'Draft' AND Editor owns Document"). | High | Medium (requires database lookups) |
| **ACL (Access Control List)**| Per-resource user mappings (e.g., file sharing systems, document collaboration). | Medium | High (requires direct DB lookup per resource) |

---

## 4. Recommended Defaults

### Database Schema for Hybrid RBAC (Prisma Schema DSL)
```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  roleId    String
  role      Role     @relation(fields: [roleId], references: [id])
  projects  Project[]
}

model Role {
  id          String       @id @default(uuid())
  name        String       @unique // e.g. "ADMIN", "EDITOR", "VIEWER"
  permissions Permission[]
  users       User[]
}

model Permission {
  id          String   @id @default(uuid())
  action      String   // e.g. "read", "create", "update", "delete"
  resource    String   // e.g. "project", "billing", "user"
  roles       Role[]
}

model Project {
  id        String   @id @default(uuid())
  name      String
  ownerId   String
  owner     User     @relation(fields: [ownerId], references: [id])
}
```

---

## 5. Tradeoffs

### Hybrid RBAC/ABAC vs. Off-the-Shelf Policy Engines (e.g., Casbin, Oso, OPA)
* **Pros of Hybrid Custom Engine:** Extremely fast execution. Directly accesses internal application entities without network overhead. Easy to integrate with the local Prisma/PostgreSQL transactions.
* **Cons of Hybrid Custom Engine:** Policies are written in code rather than declarative configurations. As authorization logic grows, maintaining complex nested conditionals can clutter the codebase.

---

## 6. Anti-Patterns

### Inline Role Checks
Sprinkling checking logic directly in controllers or services makes it difficult to audit and leads to security bugs when policies change.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Hardcoded Role Check
if (user.role === 'admin' || user.id === resource.ownerId) {
  // execute business logic
}
```

### Route-Only Enforcement
Restricting access at the API route layer without checking resource boundaries inside the service. This leads to **Broken Object Level Authorization (BOLA)**.
```typescript
// ❌ CRITICAL ANTI-PATTERN: Verifies the user is logged in, but not whether they own project '123'
app.put('/api/projects/:id', ensureAuthenticated, async (req, res) => {
  await db.updateProject(req.params.id, req.body); 
});
```

---

## 7. Scaling Considerations
* **Memory Caching of RBAC:** The mapping of `User -> Role -> Permissions` rarely changes within a session. Cache this relation in Redis with a TTL of 1 hour, invalidating the cache immediately on role assignment changes.
* **Sub-query Attribute Check:** To scale ABAC checks without querying the database twice (once for the resource owner, once for the mutation), embed owner checks directly in the database update query WHERE clause (e.g., `UPDATE projects SET name = $1 WHERE id = $2 AND owner_id = $3`).

---

## 8. Production Checklist
- [ ] Implement an explicit deny-by-default middleware for all routes.
- [ ] Ensure BOLA (Broken Object Level Authorization) checks exist on all update and delete actions.
- [ ] Establish audit logs for all security access violations (unauthorized actions).
- [ ] Centralize permissions configuration in a policy registry or standard module.
- [ ] Write integration tests verifying unauthorized users receive `403 Forbidden` responses.
- [ ] Bind tenant IDs to every user context to prevent cross-tenant access.

---

## 9. Real-World Examples

Below is a production-grade custom TypeScript implementation of a hybrid RBAC + ABAC Authorization Engine designed for modular monolith endpoints.

```typescript
import { Request, Response, NextFunction } from 'express';

// 1. Definition of Roles & Actions
export type Action = 'create' | 'read' | 'update' | 'delete';
export type Resource = 'project' | 'billing' | 'user';

export interface UserContext {
  id: string;
  role: string;
  permissions: Array<{ action: Action; resource: Resource }>;
  tenantId: string;
}

export interface ResourceContext {
  resourceName: Resource;
  ownerId?: string;
  tenantId?: string;
}

// 2. Custom Rule Evaluator (ABAC Check)
export type ABACRule = (user: UserContext, resource: ResourceContext) => boolean;

export const rules: Record<string, ABACRule> = {
  // Custom ABAC rule: Only dynamic owner or admin can write
  'project:update': (user, resource) => {
    if (user.role === 'ADMIN') return true;
    return user.id === resource.ownerId && user.tenantId === resource.tenantId;
  },
  'project:delete': (user, resource) => {
    return user.role === 'ADMIN' || (user.id === resource.ownerId && user.tenantId === resource.tenantId);
  },
  'billing:read': (user, resource) => {
    return user.role === 'ADMIN' || user.role === 'BILLING_MANAGER';
  }
};

// 3. Central Permission Validator Engine
export class AuthorizationEngine {
  public static can(user: UserContext, action: Action, resource: Resource, targetResource?: ResourceContext): boolean {
    // A. Verify Base Permission Exists (RBAC)
    const hasRolePermission = user.permissions.some(
      (p) => p.action === action && p.resource === resource
    );

    if (!hasRolePermission) {
      return false;
    }

    // B. Check if dynamic attribute rules exist (ABAC)
    const ruleKey = `${resource}:${action}`;
    const rule = rules[ruleKey];
    
    if (rule && targetResource) {
      return rule(user, targetResource);
    }

    // Default to success if RBAC passes and no ABAC attributes are evaluated
    return true;
  }
}

// 4. Express Middleware Generator
export interface AuthenticatedRequest extends Request {
  user?: UserContext;
}

export const enforcePermission = (action: Action, resource: Resource, getResourceContext?: (req: Request) => Promise<ResourceContext>) => {
  return async (req: AuthenticatedRequest, res: Response, next: NextFunction) => {
    const user = req.user;

    if (!user) {
      return res.status(401).json({ error: 'Unauthenticated' });
    }

    let resourceContext: ResourceContext | undefined;
    if (getResourceContext) {
      try {
        resourceContext = await getResourceContext(req);
      } catch (err) {
        return res.status(404).json({ error: 'Target resource not found' });
      }
    }

    const isAuthorized = AuthorizationEngine.can(user, action, resource, resourceContext);

    if (!isAuthorized) {
      console.warn(`[Security Alert] User ${user.id} denied access to ${action} on ${resource}`);
      return res.status(403).json({ error: 'Forbidden' });
    }

    next();
  };
};

// 5. Example Usage in Router
// import express from 'express';
// import { enforcePermission } from './authz';
// import { projectService } from './ProjectService';
// 
// const router = express.Router();
// 
// router.put(
//   '/projects/:id',
//   enforcePermission('update', 'project', async (req) => {
//     const project = await projectService.getById(req.params.id);
//     return {
//       resourceName: 'project',
//       ownerId: project.ownerId,
//       tenantId: project.tenantId,
//     };
//   }),
//   async (req: AuthenticatedRequest, res: Response) => {
//     const updatedProject = await projectService.update(req.params.id, req.body);
//     res.json(updatedProject);
//   }
// );
```
