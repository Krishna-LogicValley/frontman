# Enterprise Development Workspace

These instructions apply to all agents in this workspace.

## Requirement Priority

Requirements may come from:

1. HTML Prototype (Primary Source)
2. Existing Application Codebase
3. ADO Story (Optional)
4. BRD Document (Optional)
5. BA Document (Optional)

Priority Order:

HTML Prototype > Existing Codebase > ADO Story > BRD > BA Document

If only an HTML Prototype is available:

- Analyze the prototype.
- Analyze the existing application.
- Identify reusable assets.
- Create a technical design.
- Proceed with implementation.

Additional documentation should be treated as supporting information.

---

## Existing Code Reuse Policy

Before creating any file:

1. Search existing components.
2. Search existing hooks.
3. Search existing services.
4. Search existing API clients.
5. Search existing Zustand stores.
6. Search existing utility functions.
7. Search existing validators.

Implementation Order:

Reuse → Extend → Create New

Never create duplicate:

- Components
- Forms
- Tables
- Dialogs
- Hooks
- Services
- API wrappers
- Utility functions

---

## General Coding Standards

- Use React Functional Components only.
- Use TypeScript.
- Follow Single Responsibility Principle.
- Follow feature-based architecture.
- Use React Query for server state.
- Use Zustand for client state.
- Use a scoped plain `.css` file per component (BEM naming) — do not use CSS Modules.

For new project creation:

- Create the required src scaffold folders before feature coding: assets, components, features, hooks, layouts, pages, services, store, types, utils.
- If a folder is intentionally unused initially, keep it with a .gitkeep file.

For HTML-to-React implementation fidelity:

- Extract and define shared design tokens (colors, typography, spacing, radii, shadows) before page-level styles.
- Match prototype layout, spacing, component states, and responsive behavior as closely as possible.
- If exact parity cannot be achieved, document the deviation and reason in the verification output.

Never:

- Use class components.
- Use any.
- Hardcode URLs.
- Hardcode secrets.
- Directly manipulate DOM.

---

## Accessibility

Every interactive element must have:

- an accessible name (use visible text, aria-label, or aria-labelledby)
- visible text when practical; for icon-only controls, provide aria-label or aria-labelledby

All images require meaningful alt text.

Preserve accessibility attributes from prototypes.

---

## Security

Always:

- Validate inputs.
- Sanitize user-generated content.
- Use DOMPurify for rendered HTML.
- Use environment variables for secrets.

Never:

- Store secrets in source code.
- Store tokens in localStorage.
- Trust client-side validation alone.

---

## Performance

Always:

- Use React.memo where beneficial.
- Use useMemo for expensive computations.
- Use useCallback for event handlers.
- Lazy load large pages.
- Avoid unnecessary re-renders.

---

## Git Standards

Branch Naming:

feature/<story-id>-<short-description>

Commit Messages:

Explain why the change exists, not only what changed.

---

## Development Workflow

1. Analyze Inputs
2. Analyze Existing Code
3. Identify Reusable Assets
4. Create Technical Design
5. Implement
6. Test
7. Review
8. Document

Never skip analysis before implementation.
