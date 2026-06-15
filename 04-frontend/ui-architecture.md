# UI Component Architecture Playbook

## 1. Purpose
In modern web applications, UI code changes faster than backend logic. Without a structured component architecture, frontend projects quickly degrade into "spaghetti UI" where components are highly coupled, styles bleed globally, and simple features require modifying code in multiple unrelated files. This playbook details a highly maintainable, composable, and scalable component architecture built around standard design principles (Tailwind CSS, Radix UI, TypeScript, and React).

---

## 2. Core Principles
1. **Colocate by Feature**: Keep tests, styles, mock data, and auxiliary helper functions directly in the same folder as the component using them.
2. **Single Responsibility**: A component should either handle layout (visual presentation) or logic (behavior and data flow), but rarely both in a complex way.
3. **Favor Composition over Configuration**: Instead of creating a single component with 50 configuration props (e.g., `<Button isIcon isBlue hasShadow isDisabled isLarge ... />`), decompose it into sub-components or leverage children slot pattern (e.g., `<Button><Icon /> Submit</Button>`).
4. **Strict Boundaries**: Domain components (bound to specific business data, e.g., `<UserProfileCard>`) must never be placed inside the global `components/ui/` folder, which is reserved strictly for generic UI primitives.

---

## 3. Decision Framework

### Component Placement and Type Decision Flow

```
Is this component bound to specific business/domain logic (e.g. User, Product, Project)?
├── Yes: Place in features/[feature-name]/components/
└── No: Is it a generic visual primitive (e.g. Button, Input, Modal, Tooltip)?
    ├── Yes: Place in components/ui/
    └── No: Is it a global structural component (e.g. Sidebar, Navbar, Footer)?
        └── Yes: Place in components/layout/
```

### Component Creation Guideline
When deciding whether to split a component into smaller pieces:

| Factor | Keep in Single Component | Split into Sub-Component |
| :--- | :--- | :--- |
| **State Scope** | State is shared across all parts of the UI block. | State is local to only one part (e.g., dropdown toggle). |
| **Reusability** | The markup is unique and will not be rendered elsewhere. | The markup/behavior is repeated in multiple views. |
| **File Size** | Under 150 lines of code. | Over 250 lines of code. |
| **Cognitive Load** | Easy to scan and read in under 30 seconds. | High complexity, lots of conditional branches (`{x && <Y />}`). |

---

## 4. Recommended Defaults

### Stack Standard
* **Styling**: Tailwind CSS (Utility-first CSS).
* **Component Primitives**: Radix UI (Unstyled, accessible primitives) or Radix-based wrappers via Shadcn UI.
* **Utility Helpers**: `clsx` + `tailwind-merge` for dynamic and conditional class concatenations.

### CSS Class Merger Utility (`src/lib/utils.ts`)
```typescript
import { type ClassValue, clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

/**
 * Safely merges Tailwind CSS classes without conflict.
 * e.g., cn('px-2 py-1', 'p-4') outputs 'p-4' instead of conflicting behavior.
 */
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### Base Component Template with Ref Forwarding
All low-level UI components should support standard HTML elements props and support forwarded references.

```tsx
// src/components/ui/button.tsx
import * as React from 'react';
import { Slot } from '@radix-ui/react-slot';
import { cn } from '@/lib/utils';

export interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  asChild?: boolean;
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant = 'primary', size = 'md', asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : 'button';
    
    return (
      <Comp
        className={cn(
          // Base styles
          'inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50',
          // Variant styles
          {
            'bg-blue-600 text-white hover:bg-blue-700': variant === 'primary',
            'bg-gray-100 text-gray-900 hover:bg-gray-200': variant === 'secondary',
            'border border-gray-300 bg-transparent hover:bg-gray-50': variant === 'outline',
            'hover:bg-gray-100 text-gray-700': variant === 'ghost',
          },
          // Size styles
          {
            'h-9 px-3 text-sm': size === 'sm',
            'h-10 px-4 py-2': size === 'md',
            'h-11 px-8 text-base': size === 'lg',
          },
          className
        )}
        ref={ref}
        {...props}
      />
    );
  }
);

Button.displayName = 'Button';

export { Button };
```

---

## 5. Tradeoffs

### Tailwind CSS vs. CSS Modules
* **Tailwind CSS Pros**:
  * No style context-switching; write CSS directly in components.
  * Zero runtime JS overhead for styling (static extraction).
  * Enforces a consistent layout grid and color palette design tokens out of the box.
  * Smaller CSS bundle size in production as utility classes are reused.
* **Tailwind CSS Cons**:
  * Unreadable, long class names lists if not structured carefully.
  * Requires learning custom naming structures (e.g., `flex-shrink-0` vs `shrink-0`).

### Unstyled Primitives (Radix) vs. Ready-made Styled UI Kits (MUI, Chakra)
* **Radix UI Pros**:
  * 100% control over design and CSS output. No bundle bloat from unused styles.
  * Industry-standard accessibility built-in (WAI-ARIA compliance, focus handling).
* **Radix UI Cons**:
  * Higher startup cost; you must write the baseline Tailwind styles yourself for every input, dialog, and dropdown.

---

## 6. Anti-Patterns
* **Creating a `global-components` Folder holding everything**: Putting billing cards, buttons, avatars, database helpers, and page modals into a single folder. This results in dependency rot and dead code because developers cannot tell which component is safe to delete.
* **Prop Drilling**: Passing a callback or state variable down through 6 layout layers to reach a single nested button. Use React Context, Zustand state managers, or pass components as children.
* **Inline CSS Logic**: Writing dynamic conditional styles like `style={{ color: error ? 'red' : 'black' }}`. Use Tailwind classes merged with `cn()` for performance and maintainability.
* **Mutating Props or Children**: Trying to inspect or clone children elements to dynamically inject styles or state. This breaks React optimizations and results in unpredictable rendering behavior.

---

## 7. Scaling Considerations
* **Design System Extraction**: Once your team grows beyond 10 developers or manages multiple applications, extract the `components/ui` folder into a private npm package or a Turborepo shared workspace package (`@org/ui`).
* **UI Virtualization**: When rendering dynamic tables, feeds, or lists with >1000 items, render performance drops. Implement windowing/virtualization via libraries like `react-virtuoso` or `@tanstack/react-virtual` to keep DOM sizes small.
* **Bundle Size Splitting**: Prevent loading complex UI components on pages that don't need them (e.g., interactive text editors or chart bundles). Use dynamic imports (`next/dynamic` or `React.lazy`) to code-split these heavy libraries.

---

## 8. Production Checklist
- [ ] No layout classes (like `margin`, `position-absolute`, or `width-full`) inside UI atomic primitives (`/components/ui/`). Primitives should expand to fill parent containers or accept margins via `className` merges.
- [ ] Standardized `clsx`/`tailwind-merge` (`cn` helper) implementation for all conditional rendering class blocks.
- [ ] Ref forwarding implemented on all generic inputs, buttons, and custom wrappers to ensure integrations (like React Hook Form) work correctly.
- [ ] Implement code-splitting (`next/dynamic`) on components that weigh >20kb or fetch heavy third-party vendor packages (e.g., Rich Text editors, Graph engines).
- [ ] All icons imported dynamically or from specific tree-shaken imports to prevent importing entire icon packages (e.g., import `{ Search } from 'lucide-react'` instead of full package imports).

---

## 9. Real-World Examples

### 1. Composable Card Component (Composition over Configuration)
Shows how to build a flexible visual card without overloading the root component with configuration props.

```tsx
// src/components/ui/card.tsx
import * as React from 'react';
import { cn } from '@/lib/utils';

export const Card = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div
      ref={ref}
      className={cn('rounded-lg border border-gray-200 bg-white text-gray-950 shadow-sm', className)}
      {...props}
    />
  )
);
Card.displayName = 'Card';

export const CardHeader = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div ref={ref} className={cn('flex flex-col space-y-1.5 p-6', className)} {...props} />
  )
);
CardHeader.displayName = 'CardHeader';

export const CardTitle = React.forwardRef<HTMLParagraphElement, React.HTMLAttributes<HTMLHeadingElement>>(
  ({ className, ...props }, ref) => (
    <h3 ref={ref} className={cn('text-lg font-semibold leading-none tracking-tight', className)} {...props} />
  )
);
CardTitle.displayName = 'CardTitle';

export const CardContent = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div ref={ref} className={cn('p-6 pt-0', className)} {...props} />
  )
);
CardContent.displayName = 'CardContent';
```

### 2. Domain Feature Component Using atomic primitives
This shows a user profile component inside a feature boundary. It utilizes the generic Card primitive and the Button primitive while managing its internal state.

```tsx
// src/features/users/components/profile-card.tsx
import * as React from 'react';
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card';
import { Button } from '@/components/ui/button';

interface UserProfile {
  name: string;
  email: string;
  avatarUrl?: string;
  role: string;
}

interface ProfileCardProps {
  user: UserProfile;
  onEditClick?: () => void;
}

export function ProfileCard({ user, onEditClick }: ProfileCardProps) {
  const [isFollowing, setIsFollowing] = React.useState(false);

  return (
    <Card className="max-w-sm">
      <CardHeader className="flex flex-row items-center gap-4">
        {user.avatarUrl ? (
          <img
            src={user.avatarUrl}
            alt={`${user.name}'s profile picture`}
            className="h-12 w-12 rounded-full object-cover"
          />
        ) : (
          <div className="h-12 w-12 rounded-full bg-blue-100 flex items-center justify-center font-bold text-blue-700">
            {user.name.slice(0, 2).toUpperCase()}
          </div>
        )}
        <div>
          <CardTitle className="text-base">{user.name}</CardTitle>
          <p className="text-xs text-gray-500">{user.role}</p>
        </div>
      </CardHeader>
      
      <CardContent className="space-y-4">
        <p className="text-sm text-gray-600">
          Email: <span className="text-gray-900 font-medium">{user.email}</span>
        </p>
        
        <div className="flex gap-2">
          <Button
            variant={isFollowing ? 'outline' : 'primary'}
            size="sm"
            className="flex-1"
            onClick={() => setIsFollowing(!isFollowing)}
          >
            {isFollowing ? 'Following' : 'Follow'}
          </Button>
          
          {onEditClick && (
            <Button variant="ghost" size="sm" onClick={onEditClick}>
              Edit Profile
            </Button>
          )}
        </div>
      </CardContent>
    </Card>
  );
}
```
