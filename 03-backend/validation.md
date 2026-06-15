# Input Validation and Type Safety

## 1. Purpose
Input validation forms the first line of defense for application security, system stability, and data integrity. Invalid, un-sanitized, or malformed inputs cause SQL injections, Cross-Site Scripting (XSS), database type errors, and unexpected runtime exceptions. This playbook outlines standards for validating data structures at application boundaries, ensuring type safety from runtime input to compilation.

---

## 2. Core Principles
* **Validate at the Boundary**: Validate inputs immediately upon entering the application (HTTP controller, queue listener, or CLI argument parser) before executing any business logic.
* **Strict Schema Enforcement**: Do not accept arbitrary payloads. Explicitly parse inputs and strip out unrecognized keys to prevent parameter pollution and mass-assignment vulnerabilities.
* **Single Source of Truth**: Define runtime validation schemas that automatically export compile-time TypeScript types. Avoid maintaining redundant types and validation schemas.
* **Fail Fast and Describe**: Return structured, clear, and user-friendly validation error details so clients can resolve input issues without trial-and-error.

---

## 3. Decision Framework

### Input Validation Libraries

```mermaid
graph TD
    A[Choose Validation Library] --> B{What is the codebase language and target system?}
    B -- Node.js / TypeScript / Monolith --> C{Do you want type-safety from schema?}
    C -- Yes --> D[Zod]
    C -- No / Legacy --> E[Joi / Yup]
    B -- NestJS / OOP Decorators --> F[class-validator]
```

| Library | Type Safety Integration | Performance | Design Paradigm | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Zod** (Default) | Excellent (Inferred typescript types). | High | Functional schema definition. | Modern TypeScript apps. |
| **class-validator** | Good (Uses TypeScript class metadata). | Medium | OOP Decorator-based annotations. | NestJS applications. |
| **Joi** | Poor (Requires manual TS interfaces). | Very High | Imperative schema building. | Legacy JS apps, high-throughput Node.js APIs. |

---

## 4. Recommended Defaults
* **Default Library**: **Zod** (version 3+).
* **Parser Strictness**: Use `strip()` (default) or `strict()` to reject payloads containing undeclared fields.
* **Regular Expressions**: Avoid writing custom regex for complex validations (e.g., emails or URLs). Leverage Zod’s built-in methods (`z.string().email()`, `z.string().url()`) which are tested against Regular Expression Denial of Service (ReDoS) attacks.
* **Standard Schemas**: Establish standard reusable validation schemas for keys like IDs, positive integers, and timestamps.

---

## 5. Tradeoffs

### Zod Runtime Checking vs. Compile-time Types
* **Zod Schemas**:
  * *Pros*: Guarantees that data matching the schema actually exists at runtime. Eliminates the need to maintain duplicate TypeScript interfaces.
  * *Cons*: Parsing operations consume CPU cycles. High-frequency API endpoints validating huge payloads (e.g., 10MB JSON batch updates) will face CPU performance penalties.
* **Manual TypeScript Interface Assertions (`as UserInput`)**:
  * *Pros*: Zero performance overhead. Computes entirely during compile time.
  * *Cons*: Offers no safety at runtime. If a client sends a string instead of a number, it can pass through the type barrier and crash database operations later.

---

## 6. Anti-Patterns
* **Client-Only Validation**: Omitting server-side validations because the frontend already checks fields. Attackers can bypass web forms using tools like `curl` or Postman.
* **Regex Injection (ReDoS)**: Copying complex regex from the internet to validate inputs. Malformed inputs can trigger exponential execution times in the regex engine, locking up the Node.js event loop.
* **Modifying Unvalidated Requests Directly**: Mutating request parameters or reading raw request bodies (`req.body.someKey`) before passing them through a validation validator.

---

## 7. Scaling Considerations
* **Validation Schema Caching**: Instantiating Zod schemas once outside request handlers. Never declare Zod schema definitions inside route handlers, as rebuilding the schema object on every request wastes CPU cycles.
* **Validating Large Batch Payloads**: For bulk import endpoints (e.g., importing 10,000 users via CSV), stream the parsing process and validate rows sequentially rather than parsing the entire dataset in memory at once.
* **Fail-Fast vs. Accumulative Errors**: For complex nested inputs, configure schema options to capture and return all validation errors at once to avoid forcing clients to make multiple sequential API requests to fix input fields.

---

## 8. Production Checklist
- [ ] Every API controller endpoint has a matching request schema validation.
- [ ] Schema parsing automatically strips undefined fields.
- [ ] Input string fields specify maximum length bounds (`z.string().max(255)`) to prevent database storage failures and buffer overflows.
- [ ] All numeric input limits are capped (`z.number().positive().max(1000000)`).
- [ ] No un-sanitized HTML strings are accepted, mitigating Cross-Site Scripting (XSS).

---

## 9. Real-World Examples

### 1. Zod Schema Definitions (TypeScript)
Define standard reusable structures and SaaS-related schemas:

```typescript
import { z } from 'zod';

// Reusable standard schemas
export const DbIdSchema = z.string().regex(/^\d+$/, 'Must be a valid numeric sequence');
export const TenantIdSchema = z.string().uuid('Must be a valid UUIDv4');

/**
 * Schema for user registration requests
 */
export const UserRegisterSchema = z.object({
  email: z.string().email('Invalid email address format').max(255),
  password: z
    .string()
    .min(12, 'Password must be at least 12 characters long')
    .max(128, 'Password cannot exceed 128 characters')
    .regex(/[A-Z]/, 'Password must contain at least one uppercase letter')
    .regex(/[a-z]/, 'Password must contain at least one lowercase letter')
    .regex(/[0-9]/, 'Password must contain at least one number')
    .regex(/[^A-Za-z0-9]/, 'Password must contain at least one special character'),
  firstName: z.string().min(1, 'First name is required').max(50),
  lastName: z.string().min(1, 'Last name is required').max(50),
}).strict(); // Reject extra undeclared keys

// Extract TypeScript types directly from Zod schemas
export type UserRegisterInput = z.infer<typeof UserRegisterSchema>;

/**
 * Complex SaaS Invoice payload with nested array objects
 */
export const CreateInvoiceSchema = z.object({
  tenantId: TenantIdSchema,
  customerId: DbIdSchema,
  dueDate: z.string().datetime({ message: 'Must be a valid UTC ISO 8601 datetime' }),
  items: z
    .array(
      z.object({
        description: z.string().min(1).max(255),
        quantity: z.number().int().positive().max(1000),
        unitPriceCents: z.number().int().positive().max(100000000), // Max $1M
      })
    )
    .min(1, 'Invoice must contain at least one item'),
}).strict();

export type CreateInvoiceInput = z.infer<typeof CreateInvoiceSchema>;
```

### 2. Express Request Validation Middleware (TypeScript)
Integrate Zod validation directly into Express routes, feeding errors to the [API Design](./api-design.md) error handler:

```typescript
import { Request, Response, NextFunction } from 'express';
import { ZodSchema, ZodError } from 'zod';
import { AppError } from './api-design'; // Import standard error class

/**
 * Validates request components against Zod schemas.
 */
export function validateRequest(schemas: {
  body?: ZodSchema;
  query?: ZodSchema;
  params?: ZodSchema;
}) {
  return async (req: Request, res: Response, next: NextFunction): Promise<void> => {
    try {
      if (schemas.body) {
        req.body = await schemas.body.parseAsync(req.body);
      }
      if (schemas.query) {
        req.query = await schemas.query.parseAsync(req.query);
      }
      if (schemas.params) {
        req.params = await schemas.params.parseAsync(req.params);
      }
      next();
    } catch (error) {
      if (error instanceof ZodError) {
        // Map Zod errors to standardized AppError format
        const errorDetails = error.errors.map((e) => ({
          field: e.path.join('.'),
          issue: e.message,
        }));
        
        next(new AppError(422, 'VALIDATION_FAILED', 'Input validation failed.', errorDetails));
        return;
      }
      next(error);
    }
  };
}

// Example usage on a route:
// router.post(
//   '/register',
//   validateRequest({ body: UserRegisterSchema }),
//   async (req: Request, res: Response) => {
//      // Inside here, req.body is fully validated and typed as UserRegisterInput
//   }
// );
```
