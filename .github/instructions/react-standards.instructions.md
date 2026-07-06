---
description: "Use when writing or editing React components, pages, hooks, or utility files. Covers component structure, naming, state management, performance, accessibility, and security."
applyTo: "**/*.tsx,**/*.jsx"
---

# React Component Standards

## Naming Conventions

### Component Names

Component names should be in **PascalCase**.

```tsx
function Button() { ... }
const CaseDetailsPage = () => { ... }
```

### File and Folder Names

File and folder names should be in **PascalCase**.

```
/components
  /UserDetail
    UserDetail.jsx
    UserDetail.css
```

### Function & Event Handlers

Function and event handler names should be in **camelCase**.

```tsx
function handleClick() { ... }
function handleChange(e) { ... }
function handleSubmit(event) { ... }
```

### Props

Props names should be in **camelCase**. Use descriptive, meaningful names.

```tsx
user;
caseNumber;
caseVRM;
```

### State Variables

State variable names should be in **camelCase**. Prefix boolean state variables with `is`, `has`, or `should` to clarify intent.

```tsx
isActive;
hasError;
shouldRender;
```

State updater functions should be prefixed with `set`.

```tsx
setIsActive;
setUser;
```

### Custom Hooks

Custom hooks should be in **camelCase** and prefix with `use`.

```tsx
useFetchData;
useUserProfile;
```

### CSS Class Names

CSS class names should be in **kebab-case** using BEM (Block Element Modifier) methodology. For shared component libraries or global CSS, use project name as a prefix.

**Structure**: `block__element--modifier`

```css
.nav {
  /* Block */
}
.nav__item {
  /* Element */
}
.nav--dark {
  /* Modifier */
}
.nav-bar {
  background-color: #333;
}
.nav-bar__item--active {
  color: white;
}
```

## Structure & Best Practices

- One component per file; filename matches the exported component name.
- Place components in `src/components/<ComponentName>/<ComponentName>.tsx`.
- Place pages in `src/pages/<PageName>/<PageName>.tsx`.
- Co-locate scoped styles as `<ComponentName>.css` in the same folder and import them at the top of the component file.
- Prefer functional components over class components.
- Use named exports over default exports (except for `App.tsx`).
- Barrel-export shared utilities through `src/utils/index.ts`.

## Hooks & State

- Use `useState` for local UI state.
- Use **Zustand** for global/shared state — connect to the root store via `useAppStore(s => s.sliceProp)`.
- Use `useContext` only for values that rarely change (theme, locale, auth provider).
- Extract reusable logic into custom hooks in `src/hooks/use<Name>.ts`.
- Never call hooks conditionally or inside loops.
- Always return a cleanup function in `useEffect` when dealing with subscriptions or timers.

```tsx
useEffect(() => {
  const interval = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(interval);
}, []);
```

## Props

- Define prop types with a TypeScript `interface` named `<ComponentName>Props`.
- Destructure props in the function signature.

## Immutability

Follow the principle of immutability when updating state or props. Avoid directly mutating objects or arrays. Instead, create new copies using spread operators or immutable techniques.

```tsx
const updateItem = (index: number, newItem: Item) => {
  const updatedItems = [...items];
  updatedItems[index] = newItem;
  setItems(updatedItems);
};
```

## Conditional Rendering

Use conditional rendering techniques to control visibility and behavior based on conditions.

```tsx
const MyComponent: React.FC<Props> = ({ isLoggedIn }) => {
  return isLoggedIn ? <AuthenticatedComponent /> : <GuestComponent />;
};
```

## Performance Optimization

### Component Granularity

Split large components with multiple responsibilities into granular, memoized components with stable props.

```tsx
// Bad: Single large component
<Dashboard user={user} stats={stats} chartData={chartData} />

// Good: Split into memoized subcomponents
<Header user={user} />
<Stats data={stats} />
<Chart data={chartData} />
```

### React.memo

Prevent re-rendering of functional components if props haven't changed. Useful for presentational components rendered often.

```tsx
const Button: React.FC<ButtonProps> = ({ label, onClick }) => {
  return <button onClick={onClick}>{label}</button>;
};

export const MemoizedButton = React.memo(Button);
```

### useMemo

Memoize computed values so they're not recalculated on every render.

```tsx
const fibValue = useMemo(() => Fibonacci(count), [count]);
```

### useCallback

Return a memoized version of a callback function. Use when passing callbacks to memoized child components.

```tsx
const increment = useCallback(() => {
  setCount((prev) => prev + 1);
}, []);
```

### Lazy Loading & Code Splitting

Split your app into smaller chunks to reduce initial load time. Use `React.lazy()` for code-splitting.

```tsx
const HeavyComponent = React.lazy(() => import("./HeavyComponent"));

export default function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}
```

### Optimize List Rendering

Ensure stable, meaningful `key` props for list rendering—never use `Math.random()` or array indices.

```tsx
// Optimized
{
  items.map((item) => <ItemComponent key={item.id} item={item} />);
}
```

### Avoid Anonymous Functions in JSX

```tsx
// Avoid
<button onClick={() => doSomething()}>Click</button>;

// Optimized
const handleClick = () => doSomething();
<button onClick={handleClick}>Click</button>;
```

### Concurrent Rendering

With React 18+, use `startTransition()` to mark non-urgent updates and keep UI responsive.

```tsx
startTransition(() => {
  setFiltered(items.filter((item) => item.includes(value)));
});
```

## Accessibility

- All `<button>` and `<a>` elements must have visible text or an `aria-label`.
- Use semantic HTML (`<nav>`, `<main>`, `<section>`, `<header>`, `<footer>`).
- Form inputs must be associated with a `<label>` via `htmlFor` / `id`.
- Every interactive element must have an accessible label.

## MockAPI — Service & Hook Patterns

### Service Pattern

Each service file imports from `apiClient` and only defines paths and types — no repeated fetch boilerplate:

```ts
// src/services/caseService.ts
import { apiClient } from "./apiClient";
import type { Case, CreateCaseDto } from "../types";

export const caseService = {
  getAll: () => apiClient.get<Case[]>("/cases"),
  getById: (id: string) => apiClient.get<Case>(`/cases/${id}`),
  create: (data: CreateCaseDto) => apiClient.post<Case>("/cases", data),
  update: (id: string, data: Partial<Case>) =>
    apiClient.put<Case>(`/cases/${id}`, data),
  remove: (id: string) => apiClient.delete<void>(`/cases/${id}`),
};
```

> See `performance-standards.instructions.md` → **Shared API Client** for the full `apiClient.ts` implementation.

### Consuming in a Hook

Call service functions from a custom hook — never directly inside a component:

```ts
// src/hooks/useCases.ts
import { useEffect, useState } from "react";
import { getCases } from "../services/caseService";
import type { Case } from "../types";

export function useCases() {
  const [cases, setCases] = useState<Case[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [hasError, setHasError] = useState(false);

  useEffect(() => {
    setIsLoading(true);
    getCases()
      .then(setCases)
      .catch(() => setHasError(true))
      .finally(() => setIsLoading(false));
  }, []);

  return { cases, isLoading, hasError };
}
```

### Rules

- **Do** store the MockAPI URL in `.env.development` using a `VITE_` prefix.
- **Do** add `.env*.local` to `.gitignore` — never commit environment files.
- **Do** type all request and response shapes in `src/types/`.
- **Do** handle loading and error states for every API call.
- **Do not** call `fetch` directly inside a component or page — always go through a service + hook.
- **Do not** use the MockAPI URL in production; swap it via `.env.production` pointing to the real API.

## Security

### Avoid Direct DOM Manipulation

Don't use `document.getElementById()` or `innerHTML` as it bypasses React's virtual DOM and opens door to XSS attacks.

```tsx
// Avoid
document.getElementById("input").innerHTML = userInput;

// Optimized
const inputRef = useRef(null);
```

### Prevent Cross-Site Scripting (XSS)

When you must render HTML, use `dompurify` to sanitize content.

```tsx
import DOMPurify from "dompurify";

const SafeComponent = ({ html }: { html: string }) => (
  <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
);
```

### Inline Styles

Avoid inline styles unless absolutely necessary. Use a scoped `<ComponentName>.css` file per component with BEM class names.

## Code Comments

### Avoid Stating the Obvious

Omit comments when the name itself makes intent clear.

### Explain the "Why", Not the "What"

Comments should clarify why code is written, not what it does.

```tsx
// WHY: To ensure the user is of legal age
if (user.age >= 18) {...}
```

### Mark Code Imperfections

Use `TODO`, `NOTE`, `FIXME` to highlight areas needing improvement.

```tsx
// TODO: Improve performance
// FIXME: Incomplete error handling
```

## Example

```tsx
import "./Card.css";

interface CardProps {
  title: string;
  description: string;
}

export const Card = ({ title, description }: CardProps): JSX.Element => {
  return (
    <article className="card">
      <h2 className="card__title">{title}</h2>
      <p className="card__description">{description}</p>
    </article>
  );
};

export default React.memo(Card);
```
