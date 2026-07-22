---
description: >
  Defines the React and TypeScript implementation standards for frontend
  development in this workspace.
---

# React Development Standards

Apply this instruction whenever implementing or modifying React code.

Skip for:

- Documentation updates
- Non-React files

---

# General Principles

Always:

- Use React Functional Components.
- Use TypeScript.
- Follow Single Responsibility Principle.
- Prefer composition over inheritance.
- Keep components small and reusable.
- Reuse existing components before creating new ones.

Never:

- Use class components.
- Use `any` unless explicitly justified.
- Manipulate the DOM directly.
- Duplicate existing functionality.

---

# Component Design

Components should:

- Have a single responsibility.
- Receive data through props.
- Keep business logic outside the UI.
- Be reusable whenever possible.

Split components when they become difficult to understand or maintain.

---

# State Management

Use the appropriate state solution:

| State Type          | Solution    |
| ------------------- | ----------- |
| Local UI State      | useState    |
| Derived State       | useMemo     |
| Shared Client State | Zustand     |
| Server State        | Axios + custom hooks/services (React Query optional) |

Avoid unnecessary global state.

---

# Hooks

Create custom hooks for reusable logic.

Hooks should:

- Start with `use`
- Have one responsibility
- Avoid unnecessary side effects

Do not duplicate existing hooks.

---

# API Integration

- Keep API logic inside `services/`.
- Use React Query only when the project already uses it or needs advanced caching.
- Prefer Axios-based service + hook patterns for most projects.
- Never call APIs directly from JSX.
- Use environment variables for API URLs.

---

# Styling

Use:

- Scoped `.css` files
- BEM naming

Avoid:

- Inline styles
- CSS Modules
- Global CSS for component styling

---

# Accessibility

Ensure:

- Interactive elements have accessible names.
- Images include meaningful `alt` text.
- Forms have associated labels.
- Keyboard navigation is preserved.

---

# Performance

Use only when beneficial:

- React.memo
- useMemo
- useCallback
- Lazy loading

Avoid premature optimization.

---

# Error Handling

Handle:

- Loading states
- Empty states
- Error states

Do not silently ignore errors.

---

# Security

Always:

- Validate user input.
- Sanitize rendered HTML.
- Use environment variables for secrets.

Never:

- Store secrets in source code.
- Trust client-side validation alone.

---

# Verification

Before completing implementation verify:

- TypeScript compiles.
- Imports are clean.
- No unused code remains.
- Accessibility is preserved.
- Existing functionality is unaffected.

---

# Token Optimization

This instruction defines implementation standards only.

Do not:

- Analyze BRDs.
- Analyze HTML prototypes.
- Analyze project structure.

Those responsibilities belong to dedicated instruction files.
