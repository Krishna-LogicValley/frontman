---
description: "Use when optimizing React applications for performance, reducing bundle size, improving load times, or managing rendering efficiency. Covers memoization, lazy loading, bundling, and rendering optimization."
---

# React Performance Standards

## Component Granularity & Splitting Strategy

Large components with multiple responsibilities lead to heavy re-renders. Split UI into granular, memoized components with stable props.

```tsx
// Bad: Single large component re-renders everything
<Dashboard user={user} stats={stats} chartData={chartData} />

// Good: Split into memoized subcomponents
<Header user={user} />
<Stats data={stats} />
<Chart data={chartData} />
```

**Split threshold:** Extract a component when it exceeds ~150 lines, handles more than one responsibility, or when isolating it would prevent unnecessary sibling re-renders.

## Code Splitting & Lazy Loading

Split your app at the **route level** — each page becomes a separate Vite chunk loaded only when navigated to.

### Route-Level Splitting (Vite + React Router)

Wrap every page component with `React.lazy()` in `App.tsx`. Each lazy import produces a separate chunk:

```tsx
// src/App.tsx
import React, { Suspense } from "react";
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import PageLoader from "./components/PageLoader/PageLoader";

const DashboardPage = React.lazy(
  () => import("./pages/Dashboard/DashboardPage"),
);
const InvoicePage = React.lazy(() => import("./pages/Invoice/InvoicePage"));
const SettingsPage = React.lazy(() => import("./pages/Settings/SettingsPage"));

const router = createBrowserRouter([
  { path: "/", element: <DashboardPage /> },
  { path: "/invoices", element: <InvoicePage /> },
  { path: "/settings", element: <SettingsPage /> },
]);

export default function App() {
  return (
    <Suspense fallback={<PageLoader />}>
      <RouterProvider router={router} />
    </Suspense>
  );
}
```

### Lazy Sub-Sections Within a Page

Lazy-load heavy widgets (charts, data grids, rich editors) inside a page with their own `<Suspense>` boundary:

```tsx
const RevenueChart = React.lazy(
  () => import("./components/RevenueChart/RevenueChart"),
);

export function DashboardPage() {
  return (
    <main>
      <SummaryCards />
      <Suspense fallback={<ChartSkeleton />}>
        <RevenueChart />
      </Suspense>
    </main>
  );
}
```

### Vite Chunk Strategy

Keep vendor libraries in separate named chunks to maximise cache reuse:

```ts
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          react: ["react", "react-dom"],
          router: ["react-router-dom"],
          zustand: ["zustand"],
        },
      },
    },
  },
});
```

## Component Memoization — React.memo

Prevent re-rendering of functional components when props haven't changed. Useful for presentational components rendered often.

```tsx
import React from "react";

interface ButtonProps {
  label: string;
  onClick: () => void;
}

const Button: React.FC<ButtonProps> = ({ label, onClick }) => {
  console.log("Rendering Button:", label);
  return <button onClick={onClick}>{label}</button>;
};

export const MemoizedButton = React.memo(Button);

// Usage in parent
const ParentComponent = () => {
  const handleClick = () => console.log("Button clicked");
  return <MemoizedButton label="Click Me" onClick={handleClick} />;
};
```

## Value Memoization — useMemo

Memoize computed values so they're not recalculated on every render. Use when expensive calculations depend on props/state.

```tsx
import React, { useMemo, useState } from "react";

const Fibonacci = (n: number): number => {
  if (n <= 1) return n;
  return Fibonacci(n - 1) + Fibonacci(n - 2);
};

export const FibonacciComponent: React.FC = () => {
  const [count, setCount] = useState<number>(1);
  const [otherState, setOtherState] = useState<boolean>(false);

  const fibValue = useMemo(() => Fibonacci(count), [count]);

  return (
    <div>
      <p>
        Fibonacci of {count} is {fibValue}
      </p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setOtherState(!otherState)}>
        Toggle Other State
      </button>
    </div>
  );
};
```

**Note**: Fibonacci is only recalculated when `count` changes. Changing `otherState` won't trigger recalculation.

## Function Memoization — useCallback

Return a memoized version of a callback function. Use when passing callbacks to memoized child components.

```tsx
import React, { useCallback, useState } from "react";

interface CounterButtonProps {
  onIncrement: () => void;
}

const CounterButton: React.FC<CounterButtonProps> = React.memo(
  ({ onIncrement }) => {
    console.log("Rendering CounterButton");
    return <button onClick={onIncrement}>Increment</button>;
  },
);

export const Counter: React.FC = () => {
  const [count, setCount] = useState<number>(0);
  const [toggle, setToggle] = useState<boolean>(false);

  const increment = useCallback(() => {
    setCount((prev) => prev + 1);
  }, []);

  return (
    <div>
      <p>Count: {count}</p>
      <CounterButton onIncrement={increment} />
      <button onClick={() => setToggle((prev) => !prev)}>Toggle</button>
    </div>
  );
};
```

**Note**: `CounterButton` won't re-render when `toggle` changes because `increment` is memoized and doesn't change reference.

## Concurrent Rendering — React 18+

Use `startTransition()` to mark non-urgent updates and keep UI responsive during heavy operations.

```tsx
import { useState, startTransition } from "react";

function FilterList({ items }: { items: string[] }) {
  const [input, setInput] = useState("");
  const [filtered, setFiltered] = useState(items);

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    const value = e.target.value;
    setInput(value);

    // Mark filter logic as non-urgent—UI stays responsive
    startTransition(() => {
      const result = items.filter((item) => item.includes(value));
      setFiltered(result);
    });
  }

  return (
    <>
      <input value={input} onChange={handleChange} />
      <ul>
        {filtered.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
    </>
  );
}
```

## State Management — Zustand Slices

Use Zustand for all global/shared state. Each page or feature owns an **individual slice**; all slices are combined in a single root store.

### Individual Page Slice

```ts
// src/store/dashboardSlice.ts
import type { StateCreator } from "zustand";
import { statsService } from "../services/statsService";
import type { Stat } from "../types";

export interface DashboardSlice {
  stats: Stat[];
  isLoading: boolean;
  fetchStats: () => Promise<void>;
}

export const createDashboardSlice: StateCreator<DashboardSlice> = (set) => ({
  stats: [],
  isLoading: false,
  fetchStats: async () => {
    set({ isLoading: true });
    const data = await statsService.getAll();
    set({ stats: data, isLoading: false });
  },
});
```

### Root Store — Combining Slices

```ts
// src/store/useAppStore.ts
import { create } from "zustand";
import { devtools } from "zustand/middleware";
import { createDashboardSlice, type DashboardSlice } from "./dashboardSlice";
import { createInvoiceSlice, type InvoiceSlice } from "./invoiceSlice";

type AppStore = DashboardSlice & InvoiceSlice;

export const useAppStore = create<AppStore>()(
  devtools(
    (...args) => ({
      ...createDashboardSlice(...args),
      ...createInvoiceSlice(...args),
    }),
    { name: "AppStore" },
  ),
);
```

### Consuming in a Page

Subscribe with **selector functions** to prevent cross-slice re-renders:

```tsx
// src/pages/Dashboard/DashboardPage.tsx
import { useEffect } from "react";
import { useAppStore } from "../../store/useAppStore";

export function DashboardPage() {
  const stats = useAppStore((s) => s.stats);
  const isLoading = useAppStore((s) => s.isLoading);
  const fetchStats = useAppStore((s) => s.fetchStats);

  useEffect(() => {
    fetchStats();
  }, [fetchStats]);

  return isLoading ? <Spinner /> : <StatsGrid stats={stats} />;
}
```

**Rules:**

- **Do** create one slice file per page/feature in `src/store/`.
- **Do** combine all slices in `src/store/useAppStore.ts` — never create multiple `create()` stores.
- **Do** always subscribe with a selector: `useAppStore(s => s.field)` — never `useAppStore()`.
- **Do not** store UI state (modal open/close, active tab) in Zustand — use `useState`.

## Suspense for Data Fetching

Use `<Suspense>` to wait for components or data before rendering, showing a fallback meanwhile.

```tsx
<Suspense fallback={<Spinner />}>
  <UserProfile userId={123} />
</Suspense>
```

## Lazy Loading Images

Load images only when they enter the viewport.

```tsx
// Using Next.js Image component
import Image from "next/image";

<Image
  src="/large-image.jpg"
  alt="example"
  width={600}
  height={400}
  loading="lazy"
/>;
```

## Avoid Anonymous Functions in JSX

Create named handler functions to prevent unnecessary re-renders due to function reference changes.

```tsx
// Avoid
<button onClick={() => doSomething()}>Click</button>;

// Optimized
const handleClick = () => doSomething();
<button onClick={handleClick}>Click</button>;
```

## Debounce Expensive Operations

Delay execution until a set period has passed since the last call. Useful for filtering, searching, or API calls.

```tsx
import { useEffect, useState } from "react";

function useDebouncedValue<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState<T>(value);

  useEffect(() => {
    const handler = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(handler);
  }, [value, delay]);

  return debounced;
}
```

## Throttle Scroll & Resize Handlers

Use throttle to limit how often a function is called during scroll/resize events.

```tsx
import throttle from "lodash.throttle";
import { useEffect } from "react";

useEffect(() => {
  const handleScroll = throttle(() => {
    console.log("scrolling...");
  }, 200);

  window.addEventListener("scroll", handleScroll);
  return () => window.removeEventListener("scroll", handleScroll);
}, []);
```

## Optimize List Rendering

Use stable, meaningful keys and avoid unnecessary re-renders with `React.memo`.

```tsx
// Avoid: Math.random() creates new key on every render
{
  items.map((item) => <ItemComponent key={Math.random()} item={item} />);
}

// Optimized: Use stable, unique identifier
{
  items.map((item) => <ItemComponent key={item.id} item={item} />);
}
```

## Avoid Unnecessary Re-renders

- Use correct `key` props for lists
- Avoid state updates that don't change values
- Split components to isolate state changes

```tsx
// Avoid unnecessary updates
const [count, setCount] = useState(0);
setCount((prev) => (prev === 0 ? prev : 0)); // Only update if different
```

## Shared Utility Functions

Move logic that is **pure, reusable, and domain-agnostic** into `src/utils/`. Extract from components when the same logic appears in more than one place or when it obscures component intent.

**Extract to `utils/` when:**

- The function has no React dependencies (no hooks, no JSX).
- The same calculation or formatting is needed in two or more files.
- A component exceeds ~150 lines and utility logic is a significant contributor.

```ts
// src/utils/formatCurrency.ts
export function formatCurrency(amount: number, currency = "USD"): string {
  return new Intl.NumberFormat("en-US", { style: "currency", currency }).format(
    amount,
  );
}

// src/utils/truncate.ts
export function truncate(text: string, maxLength: number): string {
  return text.length > maxLength ? `${text.slice(0, maxLength)}\u2026` : text;
}

// src/utils/groupBy.ts
export function groupBy<T>(items: T[], key: keyof T): Record<string, T[]> {
  return items.reduce<Record<string, T[]>>((acc, item) => {
    const group = String(item[key]);
    (acc[group] ??= []).push(item);
    return acc;
  }, {});
}
```

Barrel-export all utilities through `src/utils/index.ts` so imports stay clean:

```ts
// src/utils/index.ts
export { formatCurrency } from "./formatCurrency";
export { truncate } from "./truncate";
export { groupBy } from "./groupBy";
```

## Preload Critical Assets

Preload fonts, stylesheets, and other above-the-fold resources.

```html
<link
  rel="preload"
  href="/fonts/Inter.woff2"
  as="font"
  type="font/woff2"
  crossorigin="anonymous"
/>
<link rel="preload" as="style" href="/styles/critical.css" />
```

## Avoid Layout Thrashing

Frequent DOM reads and writes cause reflows (layout thrashing). Separate reads from writes.

```tsx
// Avoid: Interleaving reads and writes
for (let el of elements) {
  const height = el.offsetHeight; // READ
  el.style.height = height + 10 + "px"; // WRITE
}

// Optimized: Batch reads, then batch writes
const heights = [];
for (let el of elements) {
  heights.push(el.offsetHeight); // READ all first
}
for (let i = 0; i < elements.length; i++) {
  elements[i].style.height = heights[i] + 10 + "px"; // Then WRITE
}
```

## Use requestAnimationFrame

Schedule DOM writes just before the next repaint for smooth, efficient updates.

```tsx
function animateElement(el: HTMLElement) {
  const height = el.offsetHeight; // Read
  requestAnimationFrame(() => {
    el.style.height = height + 20 + "px"; // Write
  });
}
```

## Use ResizeObserver

Avoid polling for size changes; use `ResizeObserver` instead.

```tsx
import { useEffect, useRef } from "react";

function ResizableBox() {
  const boxRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const resizeObserver = new ResizeObserver((entries) => {
      for (let entry of entries) {
        console.log("New height:", entry.contentRect.height);
      }
    });

    if (boxRef.current) {
      resizeObserver.observe(boxRef.current);
    }

    return () => resizeObserver.disconnect();
  }, []);

  return (
    <div ref={boxRef} style={{ resize: "both", overflow: "auto" }}>
      Resize me
    </div>
  );
}
```

## Optimize Repaints with CSS will-change

Use `will-change` sparingly for elements that will be transformed or animated.

```css
.animated-element {
  will-change: transform;
}
```

## Shared API Client

Centralise all HTTP logic in `src/services/apiClient.ts`. Every resource service imports from it — eliminates repeated `BASE_URL`, headers, and error-handling boilerplate.

```ts
// src/services/apiClient.ts
const BASE_URL = import.meta.env.VITE_API_BASE_URL;

async function request<T>(path: string, options: RequestInit = {}): Promise<T> {
  const response = await fetch(`${BASE_URL}${path}`, {
    headers: { "Content-Type": "application/json", ...options.headers },
    ...options,
  });
  if (!response.ok) {
    throw new Error(
      `${options.method ?? "GET"} ${path} \u2192 ${response.status}`,
    );
  }
  return response.json() as Promise<T>;
}

export const apiClient = {
  get: <T>(path: string) => request<T>(path),
  post: <T>(path: string, body: unknown) =>
    request<T>(path, { method: "POST", body: JSON.stringify(body) }),
  put: <T>(path: string, body: unknown) =>
    request<T>(path, { method: "PUT", body: JSON.stringify(body) }),
  patch: <T>(path: string, body: unknown) =>
    request<T>(path, { method: "PATCH", body: JSON.stringify(body) }),
  delete: <T>(path: string) => request<T>(path, { method: "DELETE" }),
};
```

Resource services stay thin — they only define path and types:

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

## Bundle Optimization

### Remove Unused Dependencies

Keep bundle size small by removing:

- Unused libraries
- Redundant polyfills
- Dead code

```bash
npm audit
npm prune
```

### Remove Unused CSS

Use a scoped `.css` file per component so unused styles are trivial to detect and remove — never accumulate rules in a shared global stylesheet.

### Modern Image Formats

Use AVIF and WebP instead of PNG/JPEG for better compression.

```tsx
import Image from "next/image";

<Image src="/banner.avif" width={1000} height={300} alt="Banner" />;
```

## Use a CDN for Static Assets

Host assets (images, fonts, videos) via a CDN for fast delivery and lower latency.

## Server-Side Rendering (SSR) / Static Site Generation (SSG)

Use Next.js features like `getServerSideProps` or `getStaticProps` to optimize initial load time.

```tsx
export async function getStaticProps() {
  const data = await fetchData();
  return { props: { data }, revalidate: 60 };
}
```

## Prioritize Above-the-Fold Content

Preload critical images and resources that appear on initial page load.

```tsx
import Image from "next/image";

export default function Hero() {
  return (
    <section className="hero">
      <Image
        src="/hero-banner.jpg"
        alt="Welcome banner"
        width={1200}
        height={500}
        priority // Preload this image
      />
    </section>
  );
}
```
