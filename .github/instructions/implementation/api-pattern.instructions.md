---
description: Standard Axios API integration pattern for React applications.
---

# Axios API Pattern

Use this instruction when implementing or modifying API communication.

Skip for:

- UI-only changes
- CSS updates
- Documentation
- Unit tests without API interaction

---

## Architecture

Component

↓

Service

↓

Axios Client

↓

Backend API

---

## Rules

Always:

- Use a shared Axios instance (`apiClient.ts`).
- Keep API calls inside `services/`.
- Use `async/await`.
- Return typed responses.
- Store API URLs in environment variables.
- Configure authentication and common error handling using Axios interceptors.

Never:

- Call Axios directly from components.
- Create multiple Axios instances.
- Hardcode API URLs.
- Duplicate service methods.
- Use `fetch()` directly in components or feature modules.

---

## Folder Structure

```
src/
└── services/
    ├── apiClient.ts
    ├── authService.ts
    ├── userService.ts
    └── dashboardService.ts
```

---

## Verification

- API logic exists only in `services/`.
- Components remain free of HTTP logic.
- Shared Axios client is reused.
