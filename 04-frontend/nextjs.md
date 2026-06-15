# Next.js Playbook: App Router, Server Components, and Server Actions

## 1. Purpose
Next.js has evolved into the standard framework for production React applications. By combining React Server Components (RSC) with a unified routing system, it addresses the fundamental tension in web development: delivering rich, interactive client-side experiences without compromising page load speeds, SEO, or developer velocity. This playbook outlines how to build stable, secure, and fast applications using the Next.js App Router, emphasizing server-first architecture.

---

## 2. Core Principles
1. **Server-First by Default**: Every component is a Server Component (RSC) by default. Keep client interactivity limited to the leaf nodes of the component tree to minimize JavaScript shipped to the client.
2. **Colocation**: Keep routing logic, UI components, tests, and styles close together. Avoid separating code into arbitrary top-level directories unless it is a shared utility.
3. **Secure Server Actions**: Treat Server Actions as public API endpoints. Always validate inputs, verify user permissions, and wrap execution in try-catch blocks.
4. **Data Fetching at the Source**: Fetch data as close to the layout or page that needs it as possible. Next.js automatically deduplicates `fetch` requests across the same render pass.
5. **Progressive Enhancement**: Ensure forms and basic navigation function even when JavaScript is loading or disabled.

---

## 3. Decision Framework

### Server Components vs. Client Components

| Requirement / Action | Server Component (RSC) | Client Component (`'use client'`) |
| :--- | :---: | :---: |
| Fetch data from database/backend APIs directly | **Yes** | No |
| Access backend resources directly (secrets, database) | **Yes** | No |
| Keep sensitive information on the server (tokens, keys) | **Yes** | No |
| Reduce client-side JavaScript bundle | **Yes** | No |
| Use React state hook (`useState`, `useReducer`) | No | **Yes** |
| Use React lifecycle hook (`useEffect`, `useLayoutEffect`) | No | **Yes** |
| Use browser-only APIs (`window`, `localStorage`, `document`) | No | **Yes** |
| Use custom hooks that depend on state/effects | No | **Yes** |

### Data Fetching and Caching Decision Tree
```
Is the data user-specific?
├── Yes: Use Dynamic Rendering (force-dynamic or fetch with cache: 'no-store')
└── No: Is the data static and rarely changed?
    ├── Yes: Use Static Site Generation (SSG) with Build-time Fetching
    └── No: Does it change periodically?
        ├── Yes: Use Incremental Static Regeneration (ISR) with revalidate: <seconds>
        └── No: Fetch dynamically on demand
```

---

## 4. Recommended Defaults

### Next.js Configuration (`next.config.mjs`)
A secure-by-default configuration featuring strict headers, image optimizations, and build-time safety checks.

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  poweredByHeader: false,
  images: {
    formats: ['image/avif', 'image/webp'],
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.unsplash.com',
      },
    ],
  },
  logging: {
    fetches: {
      fullUrl: true,
    },
  },
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on',
          },
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=63072000; includeSubDomains; preload',
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'Referrer-Policy',
            value: 'origin-when-cross-origin',
          },
          {
            key: 'Content-Security-Policy',
            value: "default-src 'self'; script-src 'self' 'unsafe-eval' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' blob: data:; font-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none';",
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

### Folder Structure
Adopt the `src/app` standard with nested route groups and feature folders:

```
src/
├── app/
│   ├── (auth)/             # Route group for authentication
│   │   ├── login/
│   │   │   └── page.tsx
│   │   └── layout.tsx
│   ├── (dashboard)/        # Route group for core application
│   │   ├── projects/
│   │   │   ├── [id]/
│   │   │   │   ├── page.tsx
│   │   │   │   └── loading.tsx
│   │   │   └── page.tsx
│   │   └── layout.tsx
│   ├── api/                # API routes (use sparingly; prefer Server Actions)
│   │   └── webhooks/
│   │       └── route.ts
│   ├── layout.tsx
│   ├── page.tsx
│   └── error.tsx
├── components/             # Shared global UI components
│   ├── ui/                 # Atomic UI primitives (shadcn style)
│   │   ├── button.tsx
│   │   └── input.tsx
│   └── layout/
├── lib/                    # Shared utilities, database clients, SDKs
│   ├── db.ts
│   └── utils.ts
└── features/               # Domain-specific components and business logic
    └── projects/
        ├── components/
        └── services.ts
```

---

## 5. Tradeoffs

### React Server Components (RSC) vs. Traditional Client-Side Rendering (SPA)
* **RSC Pros**:
  * Negligible client bundle footprint for page layout and logic.
  * Direct access to server databases and file systems.
  * Secrets and API keys are completely protected from exposure.
  * Immediate loading of server-rendered HTML for faster First Contentful Paint (FCP).
* **RSC Pros**:
  * Negligible client bundle footprint for page layout and logic.
  * Direct access to server databases and file systems.
  * Secrets and API keys are completely protected from exposure.
  * Immediate loading of server-rendered HTML for faster First Contentful Paint (FCP).
* **RSC Cons**:
  * High conceptual complexity: Developers must manage two distinct execution contexts (Server vs. Client).
  * Data passed from Server Components to Client Components must be serializable (no functions, raw classes, or custom complex prototypes).
  * State synchronization across Server boundaries requires explicit mechanisms (search parameters or shared context wrappers).

---

## 6. Anti-Patterns
* **Using `'use client'` at the Layout or Page Level**: Demotes the entire sub-tree to client rendering, losing all performance advantages of Server Components. Keep `'use client'` restricted to leaf interactive components (e.g., `<DropdownMenu>`, `<SubmitButton>`).
* **Unprotected Server Actions**: Believing that Server Actions are internal function calls. They are exposed HTTP endpoints. Failure to perform authorization, input validation, and rate limiting creates severe security exploits.
* **Using `useEffect` for Init Data Load**: Fetching initial page data on client component mount using `fetch` or `axios` inside `useEffect`. This results in visual layout shift, slower loading, and poor SEO. Use Server Components for initial load.
* **Database Connection Leaks**: Importing database connections or client initializations directly into client files, causing builds to fail or credentials to leak. Use `import 'server-only'` in server-only modules to catch these imports at compile-time.

---

## 7. Scaling Considerations
* **Serverless Database Connections**: In serverless deployment environments (like Vercel or AWS Lambda), Next.js instances scale horizontally. Establish global pooling limits or use connection proxies (e.g., Prisma Accelerate, Supabase Connection Pooler, AWS RDS Proxy) to prevent "Too many connections" errors.
* **Static Regeneration (ISR) Storage Limits**: If using ISR with millions of dynamic pages, be aware that static files occupy disk space. Configure your server storage or utilize edge caching options to handle high-frequency cache updates.
* **Middleware Overhead**: Keep Middleware extremely light. Middleware runs on the edge for *every* request (including assets, unless filtered). Heavy cryptography, external database queries, or bloated npm libraries in `middleware.ts` will severely degrade Time to First Byte (TTFB).

---

## 8. Production Checklist
- [ ] Add `import 'server-only'` to all database clients, API wrapper files, and helper scripts intended to run only on the server.
- [ ] Configure strict Security Headers (CSP, HSTS, X-Frame-Options) in `next.config.mjs`.
- [ ] Implement global error handling boundaries via standard `error.tsx` at the root and nested layouts.
- [ ] Implement fallback dynamic loading boundaries (`loading.tsx`) or custom React `<Suspense>` boundaries.
- [ ] Setup image optimizations, specify width/height or use `fill` with `sizes` property to prevent Layout Shift.
- [ ] Validate and sanitize all inputs inside Server Actions using a validator library (e.g., `zod`).
- [ ] Add an analytics or monitoring tool (OpenTelemetry/Sentry) inside the custom `instrumentation.ts` setup.

---

## 9. Real-World Examples

### 1. Robust Server-Only Module with Compile-Time Protection
Prevents accidental imports of secret database keys in client components.

```typescript
// src/lib/db.ts
import 'server-only';
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const db =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = db;
```

### 2. Complete Server Page fetching data, handling Suspense and Actions
This shows a listing page using RSC, showing a list, containing a form that modifies database state via a Server Action.

```typescript
// src/features/projects/actions.ts
'use server';

import 'server-only';
import { db } from '@/lib/db';
import { revalidatePath } from 'next/cache';
import { z } from 'zod';

const CreateProjectSchema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters long').max(100),
  description: z.string().max(500).optional(),
});

export async function createProjectAction(prevState: any, formData: FormData) {
  // Simulate authentication check
  const userId = 'user_123'; // Replace with real auth checks (e.g., NextAuth, Kinde)
  if (!userId) {
    return { success: false, error: 'Unauthorized' };
  }

  // Validate request inputs
  const validatedFields = CreateProjectSchema.safeParse({
    name: formData.get('name'),
    description: formData.get('description'),
  });

  if (!validatedFields.success) {
    return {
      success: false,
      errors: validatedFields.error.flatten().fieldErrors,
    };
  }

  try {
    await db.project.create({
      data: {
        name: validatedFields.data.name,
        description: validatedFields.data.description,
        userId: userId,
      },
    });

    // Invalidate dashboard and project list route caches
    revalidatePath('/projects');
    
    return { success: true, errors: null };
  } catch (error) {
    console.error('Database failure writing project:', error);
    return { success: false, error: 'Internal Server Error' };
  }
}
```

```tsx
// src/features/projects/components/create-project-form.tsx
'use client';

import { useActionState } from 'react';
import { createProjectAction } from '../actions';
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button
      type="submit"
      disabled={pending}
      className="px-4 py-2 bg-blue-600 text-white rounded disabled:opacity-50"
    >
      {pending ? 'Creating...' : 'Create Project'}
    </button>
  );
}

export function CreateProjectForm() {
  // Hook usage for forms with state tracking
  const [state, formAction] = useActionState(createProjectAction, null);

  return (
    <form action={formAction} className="space-y-4 max-w-md p-4 border rounded">
      <h2 className="text-lg font-bold">New Project</h2>
      
      <div>
        <label htmlFor="name" className="block text-sm font-medium">Project Name</label>
        <input
          id="name"
          name="name"
          required
          type="text"
          className="mt-1 block w-full rounded border-gray-300 shadow-sm border p-2"
        />
        {state?.errors?.name && (
          <p className="text-red-500 text-xs mt-1">{state.errors.name[0]}</p>
        )}
      </div>

      <div>
        <label htmlFor="description" className="block text-sm font-medium">Description</label>
        <textarea
          id="description"
          name="description"
          className="mt-1 block w-full rounded border-gray-300 shadow-sm border p-2"
        />
        {state?.errors?.description && (
          <p className="text-red-500 text-xs mt-1">{state.errors.description[0]}</p>
        )}
      </div>

      {state?.error && (
        <p className="text-red-500 text-sm">{state.error}</p>
      )}

      <SubmitButton />
    </form>
  );
}
```

```tsx
// src/app/projects/page.tsx
import { db } from '@/lib/db';
import { CreateProjectForm } from '@/features/projects/components/create-project-form';
import { Suspense } from 'react';

// Force dynamic fetch logic
export const dynamic = 'force-dynamic';

async function ProjectList() {
  // Fetch data directly inside Server Component
  const projects = await db.project.findMany({
    orderBy: { createdAt: 'desc' },
  });

  if (projects.length === 0) {
    return <p className="text-gray-500">No projects found. Create one above!</p>;
  }

  return (
    <ul className="space-y-2">
      {projects.map((project) => (
        <li key={project.id} className="p-4 border rounded shadow-sm">
          <h3 className="font-semibold">{project.name}</h3>
          {project.description && <p className="text-sm text-gray-600">{project.description}</p>}
        </li>
      ))}
    </ul>
  );
}

export default function ProjectsPage() {
  return (
    <main className="container mx-auto p-8 space-y-8">
      <h1 className="text-2xl font-bold">Manage Projects</h1>
      
      <CreateProjectForm />
      
      <section className="space-y-4">
        <h2 className="text-xl font-semibold">Active Projects</h2>
        <Suspense fallback={<p className="text-gray-400 animate-pulse">Loading projects list...</p>}>
          <ProjectList />
        </Suspense>
      </section>
    </main>
  );
}
```
