---
description: "Use before creating a new React app or scaffolding a React project. Defines the recommended folder structure, file organization, and naming conventions for React applications in this workspace."
---

# React Best Folder Structure

Follow this folder structure when scaffolding a new React (Vite + TypeScript) application.

## Scaffold-First Policy

For a new project, create the required folder structure before implementing feature code.

Minimum required directories under src:

- assets/
- components/
- hooks/
- layouts/
- pages/
- services/
- store/
- types/
- utils/

If a folder is intentionally not used yet, keep it as an empty directory with a .gitkeep file.

**Every component and every page MUST be scaffolded with its own `.css` file** — never create a `.tsx` without the matching `.css`, even if the file starts empty. Import the CSS file at the top of the component/page file so styles are guaranteed to load.

## Top-Level Structure

```
project-root/
├── public/                  # Static assets served as-is (favicon, robots.txt, etc.)
├── src/
│   ├── assets/              # Images, fonts, icons imported by components
│   ├── components/          # Reusable, generic UI components
│   ├── hooks/               # Custom React hooks (useXxx.ts)
│   ├── layouts/             # Page layout wrappers (e.g. MainLayout, AuthLayout)
│   ├── pages/               # Route-level page components
│   ├── services/            # API calls, external integrations
│   ├── store/               # Zustand: one slice per page/feature + root store combiner
│   │   ├── useAppStore.ts   # Root store — combines all slices via create()
│   │   ├── dashboardSlice.ts
│   │   └── <featureName>Slice.ts
│   ├── types/               # Shared TypeScript interfaces and enums
│   ├── utils/               # Pure utility/helper functions
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── .github/
│   └── instructions/
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

## Page File Convention

Each page lives in its own named folder inside `src/pages/`, containing the page component, its scoped stylesheet, and a constants file:

```
src/pages/
└── Dashboard/
    ├── DashboardPage.tsx    # Route-level page component (REQUIRED)
    ├── DashboardPage.css    # Page-scoped stylesheet (REQUIRED)
    └── constants.ts         # Page-specific constants (REQUIRED)
```

- The folder name must match the page name in `PascalCase`.
- The page component file must be named `<PageName>Page.tsx`.
- The `<PageName>Page.css` file is **required** in every page folder and must be imported at the top of `<PageName>Page.tsx` (e.g. `import "./DashboardPage.css";`).
- The `constants.ts` file is **required** in every page folder.

## Component File Convention

Each reusable component lives in its own folder:

```
src/components/
└── Button/
    ├── Button.tsx           # Component implementation (REQUIRED)
    ├── Button.css           # Component-scoped stylesheet (REQUIRED)
    ├── Button.test.tsx      # Unit test file (REQUIRED)
    ├── index.ts             # Barrel re-export (REQUIRED)
    ├── Button.types.ts      # Optional: TypeScript types for the component
    └── constants.ts         # Optional: Component-specific constants
```

- `Button.tsx`, `Button.css`, `Button.test.tsx`, and `index.ts` are **required** in every component folder — never skip any of them.
- `Button.css` must be imported at the top of `Button.tsx` (e.g. `import "./Button.css";`) even when it starts empty.
- Class names inside `Button.css` must follow **kebab-case BEM** (`block__element--modifier`) as defined in `react-standards.instructions.md`.
- Do **not** use CSS Modules (`.module.css`) or inline `style={{ ... }}` blocks — all styles belong in the scoped `.css` file.

## Naming Rules

| Artifact        | Convention                   | Example             |
| --------------- | ---------------------------- | ------------------- |
| Component files | `PascalCase.tsx`             | `FeeConfigPage.tsx` |
| Hook files      | `camelCase.ts`               | `useFeeData.ts`     |
| Utility files   | `camelCase.ts`               | `formatCurrency.ts` |
| Type files      | `camelCase.ts` or `types.ts` | `types.ts`          |
| CSS files       | `PascalCase.css`             | `Button.css`        |
| Barrel exports  | `index.ts`                   | `index.ts`          |
| Feature folders | `PascalCase`                 | `FeeConfig/`        |
| Generic folders | `camelCase`                  | `hooks/`, `utils/`  |

## Key Rules

- **Do not** place all components directly in `src/components/` — group by feature when the component is feature-specific.
- **Do not** create a single monolithic `styles.css`; use a scoped `.css` file per component.
- **Do not** use CSS Modules (`.module.css`) or inline `style={{ ... }}` blocks — always use a plain scoped `.css` file with BEM class names.
- **Do not** ship a component or page without its `.css` file, even when there are no styles yet — create an empty `<Name>.css` and still import it.
- **Do not** co-locate API/service logic inside components; move it to `src/services/`.
- **Do** create a `<ComponentName>.css` for every component and a `<PageName>Page.css` for every page — no exceptions.
- **Do** import the scoped stylesheet at the top of the component/page file (e.g. `import "./Button.css";`) so bundling picks it up.
- **Do** create a barrel `index.ts` for every component and feature folder to keep imports clean.
- **Do** barrel-export all shared utilities through `src/utils/index.ts`.
- **Do** keep `src/pages/` components thin — they orchestrate features but contain minimal logic.
- **Do** place every page inside its own `PascalCase` folder under `src/pages/` (e.g. `src/pages/Dashboard/`).
- **Do** name the page file `<PageName>Page.tsx` inside that folder (e.g. `DashboardPage.tsx`).
- **Do** include a `constants.ts` file in every page folder for page-specific constants.
- **Do not** place page files directly in `src/pages/` — every page must have its own subfolder.
- **Do** keep `src/types/` for cross-cutting shared types only; feature-specific types live inside the feature folder.
- **Do** name the route-level component `<FeatureName>Page.tsx` (e.g. `FeeConfigPage.tsx`).
- **Do** keep `store/` slices co-located by feature slice file (e.g. `store/feeConfigSlice.ts`).
- **Do** create one slice file per page/feature in `src/store/` and combine them all in `src/store/useAppStore.ts` as the single `create()` call — never create multiple stores.
- **Do** subscribe with selector functions: `useAppStore(s => s.field)` — never call `useAppStore()` without a selector.
- **Do** validate that all required scaffold folders exist before starting feature implementation.
- **Do** output a short scaffolding checklist in the implementation summary.

## MockAPI Integration

Use [MockAPI](https://mockapi.io) during development and prototyping when the real backend is not yet available.

### Setup

Store the MockAPI base URL in an environment variable. Never hard-code it:

```env
# .env.development
VITE_API_BASE_URL=https://mockapi.io/api/v1
```

```ts
// src/services/apiClient.ts
const BASE_URL = import.meta.env.VITE_API_BASE_URL;
```

### File Location

All MockAPI calls must live in `src/services/`. Name service files after the resource they manage:

```
src/services/
├── apiClient.ts        # Centralised HTTP client — BASE_URL, headers, error handling
├── caseService.ts      # Thin CRUD wrapper using apiClient for /cases
└── userService.ts      # Thin CRUD wrapper using apiClient for /users
```

> For service coding patterns, hook consumption patterns, and API rules see `react-standards.instructions.md`.

## Example: Adding a New Feature

When adding a new feature (e.g. "Invoice Management"):

1. Create `src/features/InvoiceManagement/`
2. Add `InvoiceManagementPage.tsx` as the route entry point
3. Add feature-specific components to `src/features/InvoiceManagement/components/`
4. Add feature-specific hooks to `src/features/InvoiceManagement/hooks/`
5. Export via `src/features/InvoiceManagement/index.ts`
6. Register the route in `App.tsx` pointing to `InvoiceManagementPage`
7. Add any shared types to `src/types/` only if used across multiple features
