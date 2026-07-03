---
description: "Use when working with TypeScript files, defining types, interfaces, enums, or API service files."
applyTo: "**/*.ts,**/*.tsx"
---

# TypeScript Standards

> Cross-references: [react-standards.instructions.md](react-standards.instructions.md), [security-standards.instructions.md](security-standards.instructions.md), [unit-testing-standards.instructions.md](unit-testing-standards.instructions.md)

## TypeScript Configuration (tsconfig.json)

### Strict Mode

Enable strict mode to enforce strict type checking and catch errors at compile-time.

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitAny": true,
    "noImplicitThis": true
  }
}
```

### Path Aliases

Use path aliases to avoid relative import hell.

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@pages/*": ["./src/pages/*"],
      "@hooks/*": ["./src/hooks/*"],
      "@services/*": ["./src/services/*"],
      "@types/*": ["./src/types/*"],
      "@utils/*": ["./src/utils/*"]
    }
  }
}
```

```tsx
// Usage
import { Button } from "@components/Button/Button";
import { useAuth } from "@hooks/useAuth";
import { fetchUsers } from "@services/user.service";
```

### Module Resolution

```json
// tsconfig.json
{
  "compilerOptions": {
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "allowImportingTsExtensions": true,
    "isolatedModules": true
  }
}
```

### Source Maps & Declaration Files

```json
// tsconfig.json
{
  "compilerOptions": {
    "sourceMap": true, // Enable in development
    "declaration": true, // Generate .d.ts files for libraries
    "declarationMap": true // Enable jump-to-definition for .d.ts
  }
}
```

**Production**: Disable source maps via Vite config (see [security-standards.instructions.md](security-standards.instructions.md)).

## ESLint + TypeScript Integration

Install required packages:

```bash
npm install --save-dev @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

Minimal ESLint configuration:

```json
// .eslintrc.json
{
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["@typescript-eslint"],
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:@typescript-eslint/recommended-requiring-type-checking"
  ],
  "rules": {
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-unused-vars": [
      "error",
      { "argsIgnorePattern": "^_" }
    ],
    "@typescript-eslint/explicit-function-return-type": "off",
    "@typescript-eslint/no-floating-promises": "error",
    "@typescript-eslint/await-thenable": "error"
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
- Mark optional properties with `?` instead of `| undefined`.

```tsx
interface User {
  id: number;
  name: string;
  email?: string; // Optional property
}

// Safe property access
const emailDomain = user.email?.split("@")[1];

// Nullish coalescing for defaults
const displayName = user.name ?? "Anonymous";

// Avoid — verbose null checking
if (user && user.email && user.email.includes("@")) {
  // ...
}

// Prefer — concise optional chaining
if (user?.email?.includes("@")) {
  // ...
}
```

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

## Type Guards & Narrowing

### Built-in Type Guards

```tsx
// typeof guard
function formatValue(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase();
  }
  return value.toFixed(2);
}

// instanceof guard
function handleError(error: unknown) {
  if (error instanceof Error) {
    console.error(error.message);
  }
}

// Truthiness narrowing
function greet(name: string | null | undefined) {
  if (name) {
    console.log(`Hello, ${name}`);
  }
}

// in operator narrowing
type Dog = { bark: () => void };
type Cat = { meow: () => void };

function makeSound(pet: Dog | Cat) {
  if ("bark" in pet) {
    pet.bark();
  } else {
    pet.meow();
  }
}
```

### User-Defined Type Guards

Create custom type guards with `is` predicates.

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

// Type predicate function
function isUser(value: unknown): value is User {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value &&
    "name" in value &&
    "email" in value &&
    typeof (value as User).id === "number" &&
    typeof (value as User).name === "string" &&
    typeof (value as User).email === "string"
  );
}

// Usage
function processData(data: unknown) {
  if (isUser(data)) {
    // data is narrowed to User type
    console.log(data.email);
  }
}
```

### Assertion Functions

Use assertion functions to throw on invalid types.

```tsx
function assertIsUser(value: unknown): asserts value is User {
  if (!isUser(value)) {
    throw new Error("Value is not a User");
  }
}

function handleUser(data: unknown) {
  assertIsUser(data);
  // After assertion, data is User
  console.log(data.name);
}
```

## Discriminated Unions

Use discriminated unions for type-safe state management and pattern matching.

```tsx
// Define states with a discriminator property
type LoadingState = { status: "loading" };
type SuccessState<T> = { status: "success"; data: T };
type ErrorState = { status: "error"; error: string };

type AsyncState<T> = LoadingState | SuccessState<T> | ErrorState;

// Type-safe state handling
function renderUser(state: AsyncState<User>) {
  switch (state.status) {
    case "loading":
      return <Spinner />;
    case "success":
      return <UserProfile user={state.data} />;
    case "error":
      return <ErrorMessage message={state.error} />;
  }
}

// API response union
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: string };

function handleResponse(response: ApiResponse<User>) {
  if (response.success) {
    console.log(response.data.name);
  } else {
    console.error(response.error);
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
- `Record<K, T>` — Object type with keys K and values T
- `Exclude<T, U>` — Remove types from union
- `Extract<T, U>` — Extract types from union
- `NonNullable<T>` — Remove null and undefined
- `ReturnType<T>` — Get function return type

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

// Record for dictionaries
type UserMap = Record<string, User>;

// NonNullable
type MaybeUser = User | null | undefined;
type DefiniteUser = NonNullable<MaybeUser>; // User

// ReturnType
const getUser = () => ({ id: 1, name: "Alice" });
type GetUserReturn = ReturnType<typeof getUser>;
```

## Error Handling with Custom Types

### Result Pattern

Use the Result pattern for explicit success/failure handling.

```tsx
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };

// Service function
async function fetchUser(id: number): Promise<Result<User, string>> {
  try {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) {
      return { ok: false, error: "Failed to fetch user" };
    }
    const data = await response.json();
    return { ok: true, value: data };
  } catch (error) {
    return { ok: false, error: "Network error" };
  }
}

// Usage
const result = await fetchUser(1);
if (result.ok) {
  console.log(result.value.name);
} else {
  console.error(result.error);
}
```

### Custom Error Classes

```tsx
class ValidationError extends Error {
  constructor(
    message: string,
    public field: string,
    public code: string,
  ) {
    super(message);
    this.name = "ValidationError";
  }
}

class ApiError extends Error {
  constructor(
    message: string,
    public statusCode: number,
  ) {
    super(message);
    this.name = "ApiError";
  }
}

// Usage with type guard
function handleError(error: unknown) {
  if (error instanceof ValidationError) {
    console.error(`Validation failed on ${error.field}: ${error.message}`);
  } else if (error instanceof ApiError) {
    console.error(`API error ${error.statusCode}: ${error.message}`);
  } else if (error instanceof Error) {
    console.error(error.message);
  } else {
    console.error("Unknown error");
  }
}
```

### Exhaustive Type Checking

Use the `never` type to ensure all cases are handled.

```tsx
type Status = "pending" | "approved" | "rejected";

function handleStatus(status: Status): string {
  switch (status) {
    case "pending":
      return "Waiting...";
    case "approved":
      return "Success!";
    case "rejected":
      return "Failed.";
    default:
      // TypeScript error if new status added but not handled
      const exhaustive: never = status;
      throw new Error(`Unhandled status: ${exhaustive}`);
  }
}
```

## Generics

### Generic Functions

```tsx
// Basic generic function
function identity<T>(value: T): T {
  return value;
}

// Generic with constraints
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: "Alice" };
const name = getProperty(user, "name"); // string

// Multiple type parameters
function map<T, U>(items: T[], fn: (item: T) => U): U[] {
  return items.map(fn);
}
```

### Generic Components

Create generic components to enhance reusability and type safety.

```tsx
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string | number;
}

function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={keyExtractor(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

// Usage
<List
  items={users}
  renderItem={(user) => <span>{user.name}</span>}
  keyExtractor={(user) => user.id}
/>;
```

### Generic Hooks

```tsx
function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

// Usage
const [user, setUser] = useLocalStorage<User>("user", { id: 0, name: "" });
```

## Best Practices

### Avoid Unnecessary Type Assertions

Avoid using type assertions (`as`) unless absolutely necessary. Leverage TypeScript's type inference.

```tsx
// Avoid
const result: number = calculateValue() as number;

// Prefer
const result = calculateValue(); // TypeScript infers the type

// When assertions are needed (DOM elements)
const button = document.querySelector(".btn") as HTMLButtonElement;
```

### Use Const Assertions

Use `as const` to create deeply readonly, literal types.

```tsx
// Without const assertion
const colors = ["red", "green", "blue"]; // string[]

// With const assertion
const colors = ["red", "green", "blue"] as const; // readonly ["red", "green", "blue"]

type Color = (typeof colors)[number]; // "red" | "green" | "blue"

// Object const assertion
const config = {
  apiUrl: "https://api.example.com",
  timeout: 5000,
} as const;

type Config = typeof config;
// { readonly apiUrl: "https://api.example.com"; readonly timeout: 5000 }
```

### Readonly Arrays and Tuples

```tsx
// Readonly array
function processItems(items: readonly string[]) {
  // items.push("new"); // Error: Cannot modify readonly array
  return items.filter((item) => item.length > 0);
}

// Tuple types
type Point = [number, number];
type NamedPoint = [x: number, y: number];

// Readonly tuple
type ReadonlyPoint = readonly [number, number];
```

### Template Literal Types

```tsx
// String literal union
type EventName = "click" | "focus" | "blur";
type EventHandler = `on${Capitalize<EventName>}`; // "onClick" | "onFocus" | "onBlur"

// Dynamic property names
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type ApiRoute = `/api/${Lowercase<HttpMethod>}/${string}`;

const route: ApiRoute = "/api/get/users"; // Valid
```

### Index Signatures vs Record

```tsx
// Avoid — too permissive index signature
interface UserMap {
  [key: string]: User;
}

// Prefer — explicit Record type
type UserMap = Record<string, User>;

// Or — known keys with optional additional
interface KnownUsers {
  admin: User;
  guest: User;
  [key: string]: User; // Additional users
}

// Best — no index signature when keys are known
interface SpecificUsers {
  admin: User;
  guest: User;
  moderator: User;
}
```

### Avoid Non-Null Assertion (!)

Use proper null checks instead of non-null assertion operator.

```tsx
// Avoid
const value = user!.email!.toLowerCase();

// Prefer
const value = user?.email?.toLowerCase() ?? "";

// Or with explicit check
if (user && user.email) {
  const value = user.email.toLowerCase();
}
```

### Third-Party Libraries with TypeScript Support

Prefer third-party libraries that provide TypeScript support and type definitions. Ensure installed types match the library version.

```bash
# Install library with types
npm install lodash
npm install --save-dev @types/lodash
```

```tsx
import { debounce } from "lodash";
import { Button } from "third-party-library";
import type { User } from "third-party-library/types";
```

## Enums

- Use `const enum` for values only used at compile time.
- Use string enums for values that appear in logs or API payloads.
- Consider union types as an alternative to enums.

```tsx
// String enum for API values
enum Status {
  Pending = "pending",
  Approved = "approved",
  Rejected = "rejected",
}

// Const enum for internal values
const enum Color {
  Red = "red",
  Green = "green",
  Blue = "blue",
}

// Alternative: Union type (often preferred)
type StatusType = "pending" | "approved" | "rejected";

// Const assertion for value objects
const STATUS = {
  PENDING: "pending",
  APPROVED: "approved",
  REJECTED: "rejected",
} as const;

type StatusValue = (typeof STATUS)[keyof typeof STATUS];
```

## React-Specific TypeScript Patterns

### Component Props

Always define props with TypeScript interfaces or types.

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: "primary" | "secondary";
  disabled?: boolean;
}

export function Button({
  label,
  onClick,
  variant = "primary",
  disabled = false,
}: ButtonProps) {
  return (
    <button onClick={onClick} disabled={disabled} className={variant}>
      {label}
    </button>
  );
}
```

### Event Handlers

Use proper event types for event handlers.

```tsx
import { ChangeEvent, FormEvent, MouseEvent } from "react";

interface FormProps {
  onSubmit: (data: FormData) => void;
}

function LoginForm({ onSubmit }: FormProps) {
  const [email, setEmail] = useState("");

  // Input change handler
  const handleEmailChange = (e: ChangeEvent<HTMLInputElement>) => {
    setEmail(e.target.value);
  };

  // Form submit handler
  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    onSubmit({ email });
  };

  // Button click handler
  const handleClick = (e: MouseEvent<HTMLButtonElement>) => {
    console.log(e.currentTarget);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email} onChange={handleEmailChange} />
      <button onClick={handleClick}>Submit</button>
    </form>
  );
}
```

### State Typing

```tsx
import { useState } from "react";

// Primitive state
const [count, setCount] = useState<number>(0);
const [isActive, setIsActive] = useState<boolean>(false);

// Object state
interface User {
  id: number;
  name: string;
}

const [user, setUser] = useState<User | null>(null);

// Array state
const [items, setItems] = useState<string[]>([]);

// Complex state with discriminated union
type FetchState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: string };

const [state, setState] = useState<FetchState<User>>({ status: "idle" });
```

### Refs

```tsx
import { useRef } from "react";

// DOM element ref
const inputRef = useRef<HTMLInputElement>(null);

// Usage
useEffect(() => {
  inputRef.current?.focus();
}, []);

return <input ref={inputRef} type="text" />;

// Mutable value ref
const intervalRef = useRef<number | null>(null);

useEffect(() => {
  intervalRef.current = setInterval(() => console.log("tick"), 1000);
  return () => {
    if (intervalRef.current) clearInterval(intervalRef.current);
  };
}, []);
```

### Children Props

```tsx
import { ReactNode, PropsWithChildren } from "react";

// Method 1: Explicit children prop
interface CardProps {
  title: string;
  children: ReactNode;
}

function Card({ title, children }: CardProps) {
  return (
    <div>
      <h2>{title}</h2>
      {children}
    </div>
  );
}

// Method 2: PropsWithChildren helper
interface ContainerProps {
  className: string;
}

function Container({ className, children }: PropsWithChildren<ContainerProps>) {
  return <div className={className}>{children}</div>;
}

// Render prop pattern
interface DataFetcherProps<T> {
  render: (data: T) => ReactNode;
}

function DataFetcher<T>({ render }: DataFetcherProps<T>) {
  const [data, setData] = useState<T | null>(null);
  // ... fetch logic
  return <>{data && render(data)}</>;
}
```

### Context API

```tsx
import { createContext, useContext, PropsWithChildren } from "react";

// Define context value type
interface AuthContextValue {
  user: User | null;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

// Create context with undefined default
const AuthContext = createContext<AuthContextValue | undefined>(undefined);

// Provider component
function AuthProvider({ children }: PropsWithChildren) {
  const [user, setUser] = useState<User | null>(null);

  const login = async (email: string, password: string) => {
    // Login logic
  };

  const logout = () => {
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// Custom hook for consuming context
function useAuth(): AuthContextValue {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error("useAuth must be used within AuthProvider");
  }
  return context;
}

// Usage
function Profile() {
  const { user, logout } = useAuth();
  return <div>{user?.name}</div>;
}
```

### Functional Components & Hooks

Prefer functional components over class components. Use React hooks for state and lifecycle.

```tsx
import { useState, useEffect } from "react";

export interface CounterProps {
  initialCount: number;
}

export function Counter({ initialCount }: CounterProps) {
  const [count, setCount] = useState(initialCount);

  useEffect(() => {
    console.log(`Count updated to: ${count}`);
  }, [count]);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount((prev) => prev + 1)}>Increment</button>
    </div>
  );
}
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

## Declaration Files (.d.ts)

### When to Create Declaration Files

- Typing untyped third-party libraries
- Declaring global types
- Typing non-TypeScript modules (CSS, images, etc.)
- Creating library packages

### Global Type Declarations

```tsx
// src/types/global.d.ts
declare global {
  interface Window {
    analytics?: {
      track: (event: string, properties?: Record<string, unknown>) => void;
    };
  }
}

export {}; // Make this a module
```

### Module Augmentation

```tsx
// src/types/zustand.d.ts
import "zustand";

declare module "zustand" {
  interface StoreApi<T> {
    customMethod: () => void;
  }
}
```

### Typing CSS Modules

```tsx
// src/types/css-modules.d.ts
declare module "*.module.css" {
  const classes: { [key: string]: string };
  export default classes;
}
```

### Typing Assets

```tsx
// src/types/assets.d.ts
declare module "*.png" {
  const value: string;
  export default value;
}

declare module "*.svg" {
  import { FunctionComponent, SVGProps } from "react";
  const content: FunctionComponent<SVGProps<SVGSVGElement>>;
  export default content;
}
```

## API / Service Layer

- Place API call functions in `src/services/<domain>.service.ts`.
- Return typed response objects; never return `any` from a service function.
- Handle errors in the service layer and throw typed error objects.
- Define request and response types explicitly.

```tsx
// src/types/user.types.ts
export interface User {
  id: number;
  name: string;
  email: string;
}

export interface CreateUserRequest {
  name: string;
  email: string;
  password: string;
}

export interface UpdateUserRequest {
  name?: string;
  email?: string;
}

// src/services/user.service.ts
import { User, CreateUserRequest, UpdateUserRequest } from "@types/user.types";

export async function fetchUsers(): Promise<User[]> {
  const response = await fetch("/api/users");
  if (!response.ok) {
    throw new ApiError("Failed to fetch users", response.status);
  }
  return response.json();
}

export async function createUser(data: CreateUserRequest): Promise<User> {
  const response = await fetch("/api/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data),
  });
  if (!response.ok) {
    throw new ApiError("Failed to create user", response.status);
  }
  return response.json();
}

export async function updateUser(
  id: number,
  data: UpdateUserRequest,
): Promise<User> {
  const response = await fetch(`/api/users/${id}`, {
    method: "PATCH",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data),
  });
  if (!response.ok) {
    throw new ApiError("Failed to update user", response.status);
  }
  return response.json();
}
```
