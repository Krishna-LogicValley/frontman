---
description: "Use when creating or updating unit tests for React/TypeScript projects. Defines minimum quality bars, required test categories, mocking rules, and coverage gates."
applyTo: "**/*.{test,spec}.{ts,tsx},**/src/components/**/*.{ts,tsx},**/src/pages/**/*.{ts,tsx},**/src/hooks/**/*.{ts,tsx}"
---

# Unit Testing Standards

## Core Principle

Write behavior-focused tests that validate user-observable outcomes, not implementation details.

## Tech Stack

- **Test runner**: Vitest
- **Component testing**: React Testing Library
- **User interactions**: @testing-library/user-event
- **Matchers**: @testing-library/jest-dom
- **Network mocking**: MSW (Mock Service Worker)

## File Co-location

Test files must live alongside the source file:

- `Button.tsx` → `Button.test.tsx`
- `useAuth.ts` → `useAuth.test.ts`
- `date.ts` → `date.test.ts`
- `user.service.ts` → `user.service.test.ts`

## Required Test Categories Per Component

Every component must cover:

1. Render behavior (default state)
2. Props variation behavior
3. User interactions (click/type/keyboard)
4. Callback/event handling
5. Conditional rendering branches
6. Accessibility basics (role/name/label)
7. Error, empty, and loading state (when applicable)

## Required Test Categories Per Hook

Every custom hook must cover:

1. Initial state
2. State transition behavior
3. Success flow
4. Error flow
5. Cleanup behavior (timers/subscriptions/request cancel)

## Required Test Categories Per Utility

Every utility/pure function must cover:

1. Normal/expected values
2. Boundary values (min, max, empty)
3. Null and undefined inputs
4. Special characters and unicode
5. Large datasets or numbers where applicable

## Required Test Categories Per API/Service (Backend)

Every service must cover:

1. Business logic correctness
2. Repository/database interaction (mocked)
3. Validation failures
4. Database/network failure handling
5. Permission and authorization checks

Every API route must cover:

- 200 Success
- 400 Validation error
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 500 Server Error

## Accessibility Testing Rules

- Interactive controls must have accessible names.
- Form controls must be associated with labels.
- Keyboard interactions must be validated for menus/dialogs/modals.

## Mocking Rules

Mock only external dependencies:

- Network requests (use MSW or service mock)
- Database / repositories
- Filesystem
- Environment variables
- Third-party SDKs
- Date/time and timers (only when timer behavior is under test)

Do NOT mock:

- Business logic
- Validation
- Pure functions
- Internal utility functions

## User Interaction Rules

Always prefer `userEvent` over `fireEvent`:

- `userEvent.click()`
- `userEvent.type()`
- `userEvent.tab()`
- `userEvent.keyboard()`

Use `fireEvent` only when `userEvent` is not supported for the specific scenario.

## Snapshot Rules

Use snapshots **only** for:

- Static, purely presentational components with no interactivity

Avoid snapshots for:

- Forms
- Tables
- Dynamic or data-driven UI
- Interactive components
- Any component with business logic

## Anti-Flaky Rules

- Do not use fixed delays like setTimeout waits in tests.
- Do not assert internal state variables.
- Do not depend on test execution order.
- Use stable selectors through role, label, and visible text.
- Reset mocks and clear DOM in `afterEach`.

## Async Testing Rules

- Assert loading first when async exists.
- Assert success/empty/error branches independently.
- Validate retries and fallback UI where implemented.
- Always use `await`, `findBy*`, or `waitFor()` — never manual delays.

## Coverage Gates

Minimum expected thresholds:

- Statements: 80%
- Branches: 80%
- Functions: 80%
- Lines: 80%

For changed files in a PR, target 90%+ coverage unless technically infeasible.
Critical business logic must target 100%.

## Test Naming

Use `it should <behavior>` format.

Examples:

- it should render default values
- it should call onSubmit with sanitized payload
- it should show retry action when request fails
- it should disable submit button while loading
- it should return null when input is undefined

## Test Completeness Rule

Every component, hook, utility, service, and API route created or modified **must have fully written tests** — not just a setup skeleton.

A test file is NOT considered complete if it contains:

- Empty `describe` or `it` blocks
- `it.todo(...)` or `xit(...)` or `test.skip(...)` entries
- `// TODO: write test` comments
- A single smoke render with no behavioral assertions
- Only a `beforeEach` setup with no actual test cases

A test file IS complete when:

- Every scenario from the required categories is implemented with full assertions
- All user interactions are simulated and outcomes verified
- All async states (loading, success, error) are asserted
- All edge cases relevant to the component are covered
- Mocks are scoped, reset in `afterEach`, and do not bleed between tests

## Completion Checklist

Before marking complete:

- All required categories are covered with real assertions (not placeholders)
- Every component and hook has a corresponding fully written test file
- No flaky test patterns used
- No skipped, empty, or TODO tests left in committed code
- No empty `describe` blocks
- Coverage gates are met or documented with reason
