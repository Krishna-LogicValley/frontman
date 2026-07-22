---
description: Analyze HTML prototypes or UI mockups before React implementation.
---

# HTML Prototype Analysis

Use this instruction only when an HTML prototype, exported HTML, or UI mockup is provided.

Skip for:

- Bug fixes
- Refactoring
- Unit testing
- Documentation
- CSS-only changes

---

## Analyze

Extract only what is required for implementation.

- Pages
- Layouts
- Shared Components
- Feature Components
- Forms
- Tables
- Navigation
- Validation Rules
- Design Tokens
- Responsive Behaviour
- Accessibility
- API Requirements (only if explicitly implied)

Do not invent business rules or backend APIs.

---

## Output

Summarize:

- Pages
- Layouts
- Shared Components
- Feature Components
- Forms
- Validation Rules
- Design Tokens
- Responsive Behaviour
- API Requirements
- Clarifications Required

---

## Implementation Rules

- Reuse existing components first.
- Reuse layouts and design tokens.
- Create new components only when reuse is not possible.

---

## Token Optimization

- Analyze only the requested page(s).
- Ignore unrelated HTML files.
- Stop once enough information is available for implementation.
