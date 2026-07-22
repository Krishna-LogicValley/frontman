---
description: >
  Defines the standard React project structure, folder organization,
  and file naming conventions for new React applications.
---

# React Folder Structure

Use this instruction only when:

- Creating a new React project.
- Scaffolding a new feature with multiple folders.
- Restructuring an existing project.

Skip this instruction for changes that do not affect the project structure.

---

# Scaffold Policy

Before implementation, ensure the required folders exist.

Minimum structure:

```
src/
├── assets/
├── components/
├── features/
├── hooks/
├── layouts/
├── pages/
├── services/
├── store/
├── types/
└── utils/
```

Create empty folders with `.gitkeep` when required.

---

# Component Structure

Every reusable component should follow:

```
ComponentName/
├── ComponentName.tsx
├── ComponentName.css
├── ComponentName.test.tsx
└── index.ts
```

Optional:

- ComponentName.types.ts
- constants.ts

---

# Page Structure

Every page should follow:

```
PageName/
├── PageNamePage.tsx
├── PageNamePage.css
└── constants.ts
```

---

# Store Structure

Use a single Zustand store.

```
store/

useAppStore.ts

featureSlice.ts
```

Create one slice per feature.

---

# Naming Conventions

| Artifact      | Convention     |
| ------------- | -------------- |
| Component     | PascalCase     |
| Page          | PascalCasePage |
| Hook          | camelCase      |
| Utility       | camelCase      |
| CSS           | PascalCase.css |
| Barrel Export | index.ts       |

---

# Implementation Rules

Always:

- Keep components reusable.
- Keep pages thin.
- Keep business logic outside components.
- Use barrel exports.
- Keep feature code together.

Never:

- Mix service logic inside components.
- Create multiple Zustand stores.
- Place page files directly under `pages/`.
- Skip CSS files for components.

---

# Verification

Before implementation verify:

- Required folders exist.
- Required component files exist.
- Required page files exist.

---

# Token Optimization

Load this instruction only when project scaffolding or folder creation is required.

Skip for:

- CSS fixes
- Existing component updates
- Existing page updates
- Bug fixes
- Refactoring
