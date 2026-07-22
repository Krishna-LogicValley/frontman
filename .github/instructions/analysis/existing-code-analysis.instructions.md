---
description: Analyze existing frontend code before implementation to maximize reuse and avoid duplicate components.
---

# Existing Code Analysis

Use this instruction before implementing or modifying frontend code.

Skip for:

- New Project Scaffolding
- Documentation-only updates

---

## Search Scope

Analyze only the feature related to the user's request.

Examples:

| Request   | Analyze           |
| --------- | ----------------- |
| Login     | Auth feature      |
| Dashboard | Dashboard feature |
| Profile   | User feature      |
| Settings  | Settings feature  |

Avoid repository-wide searches.

---

## Search Order

Look for existing:

1. Components
2. Hooks
3. Services
4. API Clients
5. Zustand Stores
6. Utilities
7. Validators
8. Types

Stop searching once reusable assets are found.

---

## Implementation Order

Reuse

↓

Extend

↓

Create New

Never create duplicate:

- Components
- Hooks
- Services
- Stores
- Validators
- Utilities

---

## Output

Summarize:

- Feature analyzed
- Assets reused
- Assets extended
- New assets required

---

## Token Optimization

- Analyze only the affected feature.
- Stop searching once sufficient reusable code is found.
- Expand the search only if no suitable implementation exists.
