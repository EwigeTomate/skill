# State Management Playbook: Zustand and TanStack Query

## 1. Purpose
State management in frontend applications is frequently over-engineered. The root issue is treating all application data the same. In reality, state falls into two categories: **Server State** (asynchronous, remote data owned by databases) and **Client State** (synchronous, local data owned by the browser UI). This playbook establishes a pragmatic state architecture using TanStack Query (React Query) for Server State and Zustand for Client State, eliminating unnecessary boilerplate and performance issues.

---

## 2. Core Principles
1. **Server State is Not Client State**: Never pull data from an API and manually save it inside a global Zustand, Redux, or Context store. Treat APIs as remote databases and use TanStack Query as the cache manager.
2. **Derive, Don't Duplicate**: Never store calculated values in state. Derive them during rendering or use `useMemo` if the derivation is computationally expensive.
3. **Use Selectors for Performance**: When consuming Zustand stores, always select the exact properties needed (e.g., `useStore(state => state.user)`) instead of the entire store object, preventing unrelated re-renders.
4. **Keep Form State Local**: Avoid sync-ing live form input keystrokes to a global store. Manage forms locally using React state or specialized libraries like React Hook Form.

---

## 3. Decision Framework

### State Management Selection Table

| State Type | Characteristics / Examples | Suggested Solution |
| :--- | :--- | :--- |
| **Server Cache** | DB records, API responses, User profile profiles | **TanStack Query** (React Query) |
| **Transient Client State** | Open/close modal toggles, dropdown selections, tabs | **Local State** (`useState`, `useReducer`) |
| **Global Client State** | Theme (light/dark), active workspace ID, shopping cart | **Zustand Store** |
| **Form Inputs** | Validations, text inputs, field arrays | **React Hook Form** |
| **Route-Driven State** | Pagination index, search filters, detail page IDs | **URL Query Parameters** (`searchParams`) |

### State Routing Logic Flow
```
Is the data loaded from a network API?
├── Yes: Use TanStack Query
└── No: Do multiple distant components need to read and update this state?
    ├── Yes: Is it read/updated based on URL?
    │   ├── Yes: Use URL Search Params (Next.js useRouter / searchParams)
    │   └── No: Use a Zustand Store
    └── No: Use local useState / React Context
```

---

## 4. Recommended Defaults

### TanStack Query Client Standard Configuration (`src/lib/query-client.ts`)
Set safe defaults for query caching and refetching behavior.

```typescript
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      // Data is considered fresh for 1 minute before refetching
      staleTime: 60 * 1000,
      // Keep unused data in memory for 5 minutes before garbage collecting
      gcTime: 5 * 60 * 1000,
      // Avoid spamming APIs on temporary network drops
      retry: (failureCount, error: any) => {
        if (error?.status === 404 || error?.status === 401) return false;
        return failureCount < 3;
      },
      refetchOnWindowFocus: true,
      refetchOnReconnect: true,
    },
    mutations: {
      onError: (error) => {
        // Log errors or trigger toast notifications globally
        console.error('Mutation failure:', error);
      },
    },
  },
});
```

### Zustand Global Client Store (`src/store/use-app-store.ts`)
A clean, modular Zustand store configuration using Devtools and Persist middleware.

```typescript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

interface ThemeSlice {
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
}

interface WorkspaceSlice {
  activeWorkspaceId: string | null;
  setActiveWorkspaceId: (id: string | null) => void;
}

// Combine slices for easier organization as the store scales
type AppState = ThemeSlice & WorkspaceSlice;

export const useAppStore = create<AppState>()(
  devtools(
    persist(
      (set) => ({
        // Theme Slice
        theme: 'light',
        setTheme: (theme) => set({ theme }, false, 'setTheme'),

        // Workspace Slice
        activeWorkspaceId: null,
        setActiveWorkspaceId: (activeWorkspaceId) => 
          set({ activeWorkspaceId }, false, 'setActiveWorkspaceId'),
      }),
      {
        name: 'app-storage', // Key name in localStorage
        partialize: (state) => ({ 
          theme: state.theme, 
          activeWorkspaceId: state.activeWorkspaceId 
        }), // Only persist specific keys
      }
    )
  )
);
```

---

## 5. Tradeoffs

### Zustand vs. React Context API
* **Zustand Pros**:
  * Precision rendering: Using selectors means a component only re-renders when the selected value changes. Context re-renders *all* consumers when any value inside changes.
  * No component nesting: Access stores via simple hook calls anywhere; no need to wrap root layouts in `<Provider>` trees.
  * Built-in middlewares: Out-of-the-box support for persistent storage (localStorage) and Redux-style DevTools.
* **Zustand Cons**:
  * External library dependency: Adds a tiny runtime library (~1.5kb).
  * Lacks standard React state context boundaries if you need instance-isolated state (Context is better for reusable UI widgets like Accordions).

### TanStack Query vs. Custom Fetch inside `useEffect`
* **TanStack Query Pros**:
  * Automated deduplication: Multiple identical hook fetches execute only one network request.
  * Real-time sync: Keeps data updated by refetching on window focus or network reconnect.
  * Built-in loading states, error boundaries, retries, and pagination tracking.
* **TanStack Query Cons**:
  * Strict caching model requires standardizing API error statuses and tracking query keys.
  * Adds extra build bundle size (~12kb).

---

## 6. Anti-Patterns
* **Manual Cache Synchronization**: Writing code like `const { data } = useQuery(...); useEffect(() => { setZustandData(data) }, [data])`. This creates duplicate state sources, resulting in split-brain UI issues. Access query cache directly via Query Hooks.
* **Missing Selectors in Zustand**: Calling `const store = useAppStore()` instead of `const activeId = useAppStore(state => state.activeWorkspaceId)`. This causes the host component to re-render whenever *any* unrelated state inside the store changes (e.g., theme changes).
* **Broad Query Key Invalidation**: Invalidation of the entire query cache (e.g., `queryClient.invalidateQueries()`) after a minor data write, causing heavy network traffic. Only target specific, nested query keys (e.g., `['projects', projectId]`).
* **Mutating Without Optimistic Updates or Invalidation**: Submitting a change using a mutation without triggering a cache invalidation. The UI will look out of sync until the user manually refreshes the page.

---

## 7. Scaling Considerations
* **Query Key Factories**: As the application grows, managing query keys as inline arrays becomes error-prone. Standardize on query key factories (a central object definition) to manage key structures safely.
* **Hydration for SSR (Next.js)**: When using Next.js App Router, prefetch data on the server using Server Components, then feed the initial state to the client side using `<HydrationBoundary>` so page rendering occurs on the server with full SEO indexing.
* **Zustand Slice Pattern**: When a Zustand store grows past 500 lines, split it into separate logical files (slices) using standard TypeScript interfaces, then combine them under a single root creator.

---

## 8. Production Checklist
- [ ] Configure `staleTime` and `gcTime` appropriately on all TanStack Query hooks; avoid defaulting to `staleTime: 0` unless real-time consistency is mandatory.
- [ ] Ensure every mutating operation (`useMutation`) triggers query invalidation (`invalidateQueries`) on the affected query keys inside its `onSuccess` block.
- [ ] Verify that all Zustand store hooks use selectors (`const field = useAppStore(s => s.field)`) to prevent render loops.
- [ ] Configure the `partialize` setting in the Zustand persistence middleware to avoid storing sensitive user data or volatile structures in `localStorage`.
- [ ] Set up global error boundary handlers to catch failed queries and prevent application crashes.

---

## 9. Real-World Examples

### 1. Unified Fetching and Mutation with Optimistic UI Updates
Demonstrates how to fetch list data and optimistically insert a item when creating a item, automatically rolling back on network failure.

```typescript
// src/features/projects/queries.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

interface Project {
  id: string;
  name: string;
}

// 1. Centralized Query Keys
export const projectKeys = {
  all: ['projects'] as const,
  lists: () => [...projectKeys.all, 'list'] as const,
  detail: (id: string) => [...projectKeys.all, 'detail', id] as const,
};

// 2. Fetch Hook
export function useProjects() {
  return useQuery<Project[]>({
    queryKey: projectKeys.lists(),
    queryFn: async () => {
      const response = await fetch('/api/projects');
      if (!response.ok) throw new Error('Network response failure');
      return response.json();
    },
  });
}

// 3. Mutation Hook with Optimistic Updates
export function useCreateProject() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (newProjectName: string) => {
      const response = await fetch('/api/projects', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name: newProjectName }),
      });
      if (!response.ok) throw new Error('Failed to create project');
      return response.json();
    },
    // Executed right before the mutation request is sent
    onMutate: async (newProjectName) => {
      // Cancel outgoing refetches (so they don't overwrite our optimistic update)
      await queryClient.cancelQueries({ queryKey: projectKeys.lists() });

      // Snapshot the previous value
      const previousProjects = queryClient.getQueryData<Project[]>(projectKeys.lists());

      // Optimistically update the list
      if (previousProjects) {
        queryClient.setQueryData<Project[]>(projectKeys.lists(), [
          ...previousProjects,
          { id: 'temp-id-' + Date.now(), name: newProjectName },
        ]);
      }

      // Return context object with snapshot value
      return { previousProjects };
    },
    // If the mutation fails, use the context returned from onMutate to roll back
    onError: (err, newProjectName, context) => {
      if (context?.previousProjects) {
        queryClient.setQueryData(projectKeys.lists(), context.previousProjects);
      }
    },
    // Always refetch or invalidate after success or error
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: projectKeys.lists() });
    },
  });
}
```

### 2. Consolidated UI Consumption
This client component consumes our React Query hooks, demonstrating simple handling of loading states, data rendering, and submission actions.

```tsx
// src/features/projects/components/project-manager.tsx
'use client';

import * as React from 'react';
import { useProjects, useCreateProject } from '../queries';
import { useAppStore } from '@/store/use-app-store';

export function ProjectManager() {
  const { data: projects, isLoading, isError } = useProjects();
  const createProjectMutation = useCreateProject();
  
  // Connect to global client store (using selector for optimal performance)
  const activeWorkspaceId = useAppStore((state) => state.activeWorkspaceId);
  const [nameInput, setNameInput] = React.useState('');

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!nameInput.trim()) return;
    createProjectMutation.mutate(nameInput, {
      onSuccess: () => {
        setNameInput('');
      },
    });
  };

  if (isLoading) return <div className="animate-pulse">Loading projects...</div>;
  if (isError) return <div className="text-red-500">Failed to load projects.</div>;

  return (
    <div className="space-y-6 p-6 border rounded-lg bg-gray-50">
      <div>
        <h2 className="text-xl font-bold">Project Manager</h2>
        <p className="text-xs text-gray-500">Workspace Context ID: {activeWorkspaceId || 'None'}</p>
      </div>

      <ul className="space-y-2">
        {projects?.map((project) => (
          <li key={project.id} className="p-3 bg-white border rounded shadow-sm flex justify-between items-center">
            <span>{project.name}</span>
            {project.id.startsWith('temp-id-') && (
              <span className="text-xs text-gray-400 italic">Adding...</span>
            )}
          </li>
        ))}
      </ul>

      <form onSubmit={handleSubmit} className="flex gap-2">
        <input
          type="text"
          value={nameInput}
          onChange={(e) => setNameInput(e.target.value)}
          placeholder="New project name"
          disabled={createProjectMutation.isPending}
          className="border p-2 rounded flex-1 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <button
          type="submit"
          disabled={createProjectMutation.isPending}
          className="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded text-sm disabled:opacity-50"
        >
          Add
        </button>
      </form>
    </div>
  );
}
```
