---
description: "Use when working with TypeScript files, defining types, interfaces, enums, or API service files."
applyTo: "**/*.ts,**/*.tsx"
---

# TypeScript Standards

## Strict Mode

Enable strict mode in TypeScript configuration to enforce strict type checking and catch errors at compile-time.

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true
  }
}
```

## Types & Interfaces

- Prefer `interface` for object shapes; use `type` for unions, intersections, and aliases.
- Never use `any` — use `unknown` and narrow with type guards when the type is uncertain.
- Export types that are shared across files; keep internal types file-scoped.
- Always provide type annotations for component props and state to ensure type safety.

```tsx
type MyComponentProps = {
  name: string;
  age: number;
};

const MyComponent = ({ name, age }: MyComponentProps) => {
  return (
    <div>
      {name} is {age} years old.
    </div>
  );
};
```

## Null Safety

- Enable `strictNullChecks` in project tsconfig; always handle `null` and `undefined` explicitly.
- Use optional chaining `?.` and nullish coalescing `??` instead of `&&` chains.

## Avoid `any` Type

Avoid using `any` as much as possible. Instead, provide explicit types or use union types.

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

const handleData = (data: User[] | null): void => {
  if (!data) {
    console.log("No data available.");
    return;
  }
  data.forEach((user) => {
    console.log(`${user.name} (${user.email})`);
  });
};
```

## Use `unknown` Instead of `any`

Prefer `unknown` to enforce type narrowing before usage.

```tsx
function handle(data: unknown) {
  if (typeof data === "string") {
    console.log(data.toUpperCase());
  }
}
```

## TypeScript Utility Types

Take advantage of TypeScript utility types to simplify common type transformations:

- `Partial<T>` — All properties become optional
- `Required<T>` — All properties become required
- `Readonly<T>` — All properties become read-only
- `Pick<T, K>` — Only pick specific properties
- `Omit<T, K>` — Exclude specific properties

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

// All properties become optional
type PartialUser = Partial<User>;

// All properties become required
type RequiredUser = Required<User>;

// All properties become read-only
type ReadonlyUser = Readonly<User>;

// Only pick specific properties
type PickedUser = Pick<User, "id" | "name">;

// Exclude specific property
type UserWithoutEmail = Omit<User, "email">;
```

## Error Handling with Custom Types

Use custom types to represent different error states in asynchronous operations.

```tsx
type AsyncResult<T, E> = {
  loading: boolean;
  data: T | null;
  error: E | null;
};

type User = { id: number; name: string };

const fetchUserData = (): AsyncResult<User[], string> => {
  return { loading: false, data: null, error: null };
};
```

## Generic Components

Create generic components to enhance reusability and type safety.

```tsx
interface ListItem<T> {
  item: T;
}

const ListItemComponent: React.FC<ListItem<User>> = ({ item }) => {
  return <div>{item.name}</div>;
};
```

## Avoid Unnecessary Type Assertions

Avoid using type assertions (`as`) unless absolutely necessary. Leverage TypeScript's type inference.

```tsx
// Avoid
const result: number = calculateValue() as number;

// Prefer
const result = calculateValue(); // TypeScript infers the type
```

## Third-Party Libraries with TypeScript Support

Prefer third-party libraries that provide TypeScript support and type definitions. Ensure installed types match the library version.

```tsx
import { Button } from "third-party-library";
import { User } from "third-party-library/types";
```

## Enums

- Use `const enum` for values only used at compile time.
- Use string enums for values that appear in logs or API payloads.

```tsx
const enum Color {
  Red = "red",
  Green = "green",
  Blue = "blue",
}
```

## Functional Components & React Hooks

Prefer functional components over class components. Use React hooks (`useState`, `useEffect`) to manage state and lifecycle behavior.

```tsx
import React, { useState, useEffect } from "react";

export interface CounterProps {
  initialCount: number;
}

export const Counter = ({ initialCount }: CounterProps): JSX.Element => {
  const [count, setCount] = useState<number>(initialCount);

  useEffect(() => {
    console.log(`Count updated to: ${count}`);
  }, [count]);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
};
```

## Named Exports

Favor named exports over default exports for clarity and reusability (except for `App` component).

```tsx
// Button.tsx
export function Button() {
  return <button>Click me</button>;
}

// Usage
import { Button } from "./Button";
```

## API / Service Layer

- Place API call functions in `src/services/<domain>.service.ts`.
- Return typed response objects; never return `any` from a service function.
- Handle errors in the service layer and throw typed error objects.

```tsx
interface User {
  id: number;
  name: string;
}

export const fetchUsers = async (): Promise<User[]> => {
  // Fetch implementation
  return [];
};
```
