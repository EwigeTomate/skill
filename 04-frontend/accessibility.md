# Accessibility (a11y) Playbook

## 1. Purpose
Accessibility is not an optional feature or a post-build polish step; it is a fundamental pillar of software quality. Applications must be fully usable by individuals with visual, auditory, motor, or cognitive impairments. This playbook establishes practical standards for keyboard navigation, screen reader support, focus management, and semantic HTML structure to build digital experiences that are WCAG 2.1 AA compliant.

---

## 2. Core Principles
1. **Prefer Semantics over ARIA**: Use standard HTML elements (`<button>`, `<a>`, `<main>`, `<input>`) by default. ARIA attributes should only be used when native HTML elements cannot support the required interactive patterns.
2. **Keyboard Operability**: Every interactive component must be navigable and executable using *only* a keyboard (Tab, Shift+Tab, Enter, Space, Escape, and Arrow keys).
3. **Never Hide Focus Indicators**: A visible focus indicator (e.g., focus outline or ring) is mandatory. Never remove `:focus` or `outline-none` styles without immediately replacing them with a custom focus ring that passes contrast standards.
4. **Programmatic Association**: Visually associated labels must be explicitly linked to form inputs via the `htmlFor` attribute. Screen readers must be able to read descriptive labels for every input field.

---

## 3. Decision Framework

### Semantic Elements vs. ARIA Roles

```
Does the design require an interactive component?
├── No (It is content or layout): Use structural semantic HTML (<article>, <aside>, <nav>, <main>, etc.)
└── Yes: Does a native HTML element support this interaction (e.g. click, toggle, input)?
    ├── Yes: Use the native tag (e.g., <button> for actions, <a> for navigation, <input type="checkbox">)
    └── No: Build a custom component. You MUST add:
        ├── tabIndex="0" (to make it focusable)
        ├── role="..." (e.g. role="switch" or role="dialog")
        ├── Keyboard Event Listeners (KeyDown for Enter & Space)
        └── aria-attributes (e.g., aria-expanded, aria-controls)
```

### Quick Reference for Interactive Roles

| Desired Interaction | HTML Tag | Role | Key Requirements |
| :--- | :--- | :--- | :--- |
| Triggers a modal, form submit, or action | `<button>` | `button` | Handles Enter/Space key presses |
| Navigates to a new page or anchor | `<a>` | `link` | Must have an `href` attribute |
| Expands a drawer or dropdown menu | `<button>` | `button` | Requires `aria-expanded` and `aria-controls` |
| Group of mutually exclusive options | `<fieldset>` | `radiogroup` | Arrow key navigation between options |

---

## 4. Recommended Defaults

### Focus Ring Styling Defaults (Tailwind)
Apply a standard, highly visible focus ring class globally across all components.

```css
/* src/app/globals.css */
@layer utilities {
  .focus-ring {
    @apply focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-600 focus-visible:ring-offset-2;
  }
}
```

### Accessible Screen-Reader Utility Class (`sr-only`)
Use to hide elements visually while keeping them readable by screen readers.

```tsx
// Example of screen-reader-only labels for visual icon buttons
import { Search } from 'lucide-react';

export function SearchButton() {
  return (
    <button className="p-2 border rounded focus-ring">
      <Search className="h-5 w-5" aria-hidden="true" />
      <span className="sr-only">Search database</span>
    </button>
  );
}
```

### Skip to Main Content Link
Always place a "skip link" as the very first focusable element on every page layout to allow keyboard users to bypass long header navigation menus.

```tsx
// src/components/layout/skip-link.tsx
export function SkipLink() {
  return (
    <a
      href="#main-content"
      className="absolute left-4 top-4 z-50 -translate-y-20 bg-blue-600 px-4 py-2 text-white font-medium rounded transition-transform focus:translate-y-0 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-600"
    >
      Skip to main content
    </a>
  );
}
```

---

## 5. Tradeoffs

### Native `<dialog>` Element vs. Radix UI Dialog Primitive
* **Native `<dialog>` Pros**:
  * Zero external JavaScript or bundle size overhead.
  * Native browser focus trap, backdrop rendering, and Esc key handlers.
* **Native `<dialog>` Cons**:
  * Consistent styling of backdrops and cross-browser animations is difficult.
  * Inconsistent legacy browser support for advanced accessibility attributes inside complex dialog trees.
* **Radix UI Dialog Pros**:
  * Cross-browser consistent behavior.
  * Automatic focus return, keyboard trapping, and body scroll locking.
* **Radix UI Dialog Cons**:
  * Adds extra JavaScript dependencies to the vendor bundle.

---

## 6. Anti-Patterns
* **Using `div` with `onClick` and No Keyboard Support**: Writing `<div onClick={handleClick}>Submit</div>`. Keyboard-only users and screen readers cannot find, focus, or click this element. Use a native `<button>` instead.
* **Stripping Focus Outlines Globally**: Writing `* { outline: none; }` or `@apply outline-none` on buttons globally without replacing it with custom focus styles. This breaks keyboard usability entirely.
* **Using Color Alone to Convey Information**: Showing a green border for success and a red border for error without any text labels or icons. Colorblind users will not be able to identify the state.
* **Placeholder as Label**: Writing `<input placeholder="Enter Email" />` without an associated `<label>`. Once text is typed, the placeholder disappears, leaving users with motor or cognitive impairments without input context.

---

## 7. Scaling Considerations
* **Automated Accessibility Testing**: Integrate `axe-core` tests directly into your CI pipeline using Cypress, Playwright, or GitHub Actions. Automated checks catch up to 50% of basic a11y bugs (e.g., low contrast, missing alt tags) before merging.
* **Dynamic Content Focus Management**: When changing routes in single-page apps or reloading content inside dynamic portals, screen readers must be notified. Set the document title and dynamically move programmatic focus to new headings (`tabIndex={-1}`) to guide users.

---

## 8. Production Checklist
- [ ] Add `<a href="#main-content">Skip to content</a>` as the first focusable link in the root layout.
- [ ] Ensure every image tag has a valid `alt` attribute. If it's a decorative image, set `alt=""` and `aria-hidden="true"`.
- [ ] Confirm all form input elements have matching `<label>` elements linked via `htmlFor` and `id` properties.
- [ ] Verify that all custom interactive components (like modals or dropdowns) catch focus inside the element and return it to the trigger element when closed.
- [ ] Check color contrast ratios across all states (normal, hover, focus) using a tool like the Axe DevTools extension or WAVE. Contrast must meet at least 4.5:1 for normal text and 3:1 for large text.
- [ ] Confirm that hitting the Tab key traverses the interface in a logical, top-to-bottom, left-to-right order.

---

## 9. Real-World Examples

### 1. Upgrade a Broken `div` Component to be Fully Accessible
Upgrades a custom interactive card from a simple inaccessible `div` to a fully accessible, keyboard-operable component.

```tsx
// Inaccessible version:
// <div onClick={selectItem} className="border p-4">Item details</div>

// Accessible Version:
import * as React from 'react';

interface AccessibleCardProps {
  title: string;
  description: string;
  onSelect: () => void;
  isSelected: boolean;
}

export function AccessibleCard({ title, description, onSelect, isSelected }: AccessibleCardProps) {
  const handleKeyDown = (event: React.KeyboardEvent<HTMLDivElement>) => {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      onSelect();
    }
  };

  return (
    <div
      role="button"
      tabIndex={0} // Makes it focusable in the tab sequence
      aria-pressed={isSelected}
      onClick={onSelect}
      onKeyDown={handleKeyDown} // Captures keyboard selection (Enter/Space)
      className={`p-4 border rounded-lg cursor-pointer transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-600 focus-visible:ring-offset-2 ${
        isSelected ? 'border-blue-600 bg-blue-50' : 'border-gray-200 bg-white hover:border-gray-300'
      }`}
    >
      <h3 className="font-semibold text-gray-900">{title}</h3>
      <p className="text-sm text-gray-500 mt-1">{description}</p>
    </div>
  );
}
```

### 2. Standardized Modal Component via Radix UI Dialog Primitive
This complete component wraps Radix UI to construct a dialog modal, implementing focus-trapping, escape key closing, overlay rendering, and aria-describedby associations.

```tsx
// src/components/ui/dialog.tsx
'use client';

import * as React from 'react';
import * as DialogPrimitive from '@radix-ui/react-dialog';
import { X } from 'lucide-react';
import { cn } from '@/lib/utils';

export const Dialog = DialogPrimitive.Root;
export const DialogTrigger = DialogPrimitive.Trigger;
export const DialogPortal = DialogPrimitive.Portal;

export const DialogOverlay = React.forwardRef<
  HTMLDivElement,
  React.ComponentPropsWithoutRef<typeof DialogPrimitive.Overlay>
>(({ className, ...props }, ref) => (
  <DialogPrimitive.Overlay
    ref={ref}
    className={cn(
      'fixed inset-0 z-50 bg-black/50 backdrop-blur-sm transition-opacity duration-200 data-[state=open]:animate-fade-in data-[state=closed]:animate-fade-out',
      className
    )}
    {...props}
  />
));
DialogOverlay.displayName = DialogPrimitive.Overlay.displayName;

export const DialogContent = React.forwardRef<
  HTMLDivElement,
  React.ComponentPropsWithoutRef<typeof DialogPrimitive.Content>
>(({ className, children, ...props }, ref) => (
  <DialogPortal>
    <DialogOverlay />
    <DialogPrimitive.Content
      ref={ref}
      className={cn(
        'fixed left-[50%] top-[50%] z-50 grid w-full max-w-lg translate-x-[-50%] translate-y-[-50%] gap-4 border border-gray-200 bg-white p-6 shadow-lg duration-200 data-[state=open]:animate-zoom-in data-[state=closed]:animate-zoom-out sm:rounded-lg',
        className
      )}
      {...props}
    >
      {children}
      <DialogPrimitive.Close className="absolute right-4 top-4 rounded-sm opacity-70 ring-offset-white transition-opacity hover:opacity-100 focus:outline-none focus:ring-2 focus:ring-blue-600 focus:ring-offset-2 disabled:pointer-events-none">
        <X className="h-4 w-4" />
        <span className="sr-only">Close modal</span>
      </DialogPrimitive.Close>
    </DialogPrimitive.Content>
  </DialogPortal>
));
DialogContent.displayName = DialogPrimitive.Content.displayName;

export const DialogTitle = React.forwardRef<
  HTMLHeadingElement,
  React.ComponentPropsWithoutRef<typeof DialogPrimitive.Title>
>(({ className, ...props }, ref) => (
  <DialogPrimitive.Title
    ref={ref}
    className={cn('text-lg font-semibold leading-none tracking-tight text-gray-900', className)}
    {...props}
  />
));
DialogTitle.displayName = DialogPrimitive.Title.displayName;

export const DialogDescription = React.forwardRef<
  HTMLParagraphElement,
  React.ComponentPropsWithoutRef<typeof DialogPrimitive.Description>
>(({ className, ...props }, ref) => (
  <DialogPrimitive.Description
    ref={ref}
    className={cn('text-sm text-gray-500', className)}
    {...props}
  />
));
DialogDescription.displayName = DialogPrimitive.Description.displayName;
```
