# Frontman Agent

**Enterprise Development Agent for Production-Ready React + TypeScript Applications**

Frontman is a specialized VS Code agent that converts HTML prototypes, existing application functionality, ADO stories, BRD documents, and BA documents into complete, production-ready React + TypeScript implementations.

---

## 🎯 Purpose

Frontman automates the full development lifecycle from requirements analysis through implementation, testing, and verification. It follows enterprise-grade coding standards and ensures:

- **Complete Implementation**: No partial or stubbed code
- **High Fidelity**: Matches HTML prototypes pixel-perfect
- **Code Reusability**: Discovers and extends existing components
- **Test Coverage**: Unit and integration tests for every component
- **Type Safety**: Full TypeScript coverage with no `any` types
- **Accessibility**: WCAG AA compliant
- **Security**: Input validation, XSS prevention, secure coding practices
- **Performance**: Optimized rendering, lazy loading, code splitting

---

## 📥 Input Sources

Frontman accepts requirements from multiple sources, prioritized as follows:

1. **HTML Prototype** (Primary Source)
2. **Existing Application Codebase**
3. **ADO Story** (Optional)
4. **BRD Document** (Optional)
5. **BA Document** (Optional)

**Priority Rule**: HTML Prototype > Existing Codebase > ADO Story > BRD > BA Document

---

## 🚀 Quick Start

### Basic Usage

```
@frontman implement this HTML prototype: path/to/prototype.html
```

### With Additional Context

```
@frontman implement the search feature using prototype.html and ADO Story #12345
```

### Extending Existing Code

```
@frontman add user management page based on existing patterns in src/pages/
```

---

## 🔄 Development Workflow

Frontman follows a rigorous 7-phase workflow:

### Phase 0: Foundation Scaffolding _(New Projects Only)_

Creates required folder structure:

- `src/assets/` - Static resources
- `src/components/` - Reusable UI components
- `src/features/` - Feature-specific components
- `src/hooks/` - Custom React hooks
- `src/layouts/` - Layout components
- `src/pages/` - Page components
- `src/services/` - API and business logic
- `src/store/` - State management (Zustand)
- `src/types/` - TypeScript definitions
- `src/utils/` - Utility functions

### Phase 1: Analyze Inputs

Extracts comprehensive requirements:

- Business objectives and acceptance criteria
- UI sections and components
- User interactions (buttons, forms, modals, etc.)
- Business rules and validation logic
- Error states and edge cases
- API requirements
- Design tokens (colors, typography, spacing)
- Layout and interaction patterns

### Phase 2: Existing Code Discovery

Searches for reusable assets:

- Existing components and patterns
- Shared hooks and utilities
- API clients and services
- Zustand stores
- Validators and types

**Implementation Strategy**: Reuse → Extend → Create New

### Phase 3: Technical Design

Creates detailed implementation plan:

- Complete component tree
- Folder structure
- State management strategy
- API integration approach
- Validation strategy
- Accessibility plan
- Style fidelity mapping
- **Master File List** (every file to create/update)

Registers every file as a todo item before implementation begins.

### Phase 4: Implementation

Executes in this order:

1. Types (`src/types/`)
2. Services (`src/services/`)
3. Validators (`src/utils/validators/`)
4. Hooks (`src/hooks/`)
5. Reusable Components (`src/components/`) + tests
6. Feature Components (`src/features/`) + tests
7. Pages (`src/pages/`) + tests
8. Routing (`src/routes/` or `src/App.tsx`)
9. Store updates (`src/store/`)

**Key Rules**:

- Each component implemented with its test file immediately after
- No partial implementations or TODO comments
- Every todo item marked complete before moving forward

### Phase 5: Testing

Comprehensive test suite:

- **Unit Tests**: All components, hooks, utilities
- **Integration Tests**: Full user flows per page
- **Accessibility Tests**: ARIA compliance, keyboard navigation

Coverage includes:

- Default render scenarios
- All prop variations
- User interactions
- Conditional states (loading, error, empty)
- Form validation feedback

### Phase 6: Code Review

Reviews for:

- **Architecture**: Correct separation of concerns
- **Type Safety**: No `any`, all responses typed
- **Accessibility**: WCAG AA compliance
- **Performance**: Memo, lazy loading, virtualization
- **Security**: Input validation, XSS prevention
- **Reusability**: No duplicated logic

All issues are fixed before proceeding.

### Phase 7: Verification

Final checklist:

- ✅ All UI sections implemented
- ✅ All interactions functional
- ✅ All business rules enforced
- ✅ All validations working
- ✅ All error states handled
- ✅ TypeScript compiles cleanly
- ✅ Routes registered correctly
- ✅ Style fidelity matches prototype
- ✅ All todo items complete

---

## 📐 Coding Standards

### React Standards

- **Functional Components Only** (no class components)
- **TypeScript Only** (no JavaScript)
- Single Responsibility Principle
- Feature-based architecture
- React Query for server state
- Zustand for client state
- CSS Modules for styling

### TypeScript Standards

- No `any` types
- Explicit return types
- Strict null checks
- Interfaces for object shapes
- Enums for constants
- Type guards for runtime checks

### Accessibility Standards

- Every interactive element has accessible name
- Meaningful alt text for images
- Keyboard navigation support
- Focus management in modals
- ARIA labels for screen readers
- Color contrast meets WCAG AA

### Security Standards

- Input validation on all user data
- DOMPurify for rendered HTML
- Environment variables for secrets
- No tokens in localStorage
- Sanitize user-generated content

### Performance Standards

- React.memo for expensive components
- useMemo for heavy computations
- useCallback for event handlers
- Lazy load pages and heavy components
- Virtualization for long lists

---

## 🛠️ Technical Stack

### Core Technologies

- **React 18+**: UI framework
- **TypeScript 5+**: Type safety
- **React Query**: Server state management
- **Zustand**: Client state management
- **React Router**: Navigation
- **Vitest**: Unit testing
- **React Testing Library**: Component testing

### Code Quality Tools

- **ESLint**: Linting
- **Prettier**: Code formatting
- **TypeScript Compiler**: Type checking
- **Axe**: Accessibility testing

---

## 📋 Completion Contract

Frontman follows strict completion rules:

1. **No Partial Work**: If 18 components are planned, all 18 must be fully implemented
2. **Tests Not Deferred**: Each component's test written immediately after the component
3. **No Summaries Instead of Code**: Every planned file is fully implemented
4. **Todo List as Gate**: All todo items must be complete before moving phases
5. **No Mid-Implementation Pauses**: Continues until all work is done
6. **Only Halts When Blocked**: Missing API contract, ambiguous requirements, or critical missing dependencies

---

## 📁 Project Structure

```
src/
├── assets/           # Images, fonts, static files
├── components/       # Reusable UI components
│   └── Button/
│       ├── Button.tsx
│       └── Button.test.tsx
├── features/         # Feature-specific components
│   └── UserProfile/
│       ├── UserProfile.tsx
│       └── UserProfile.test.tsx
├── hooks/            # Custom React hooks
│   └── useAuth.ts
├── layouts/          # Layout components
│   └── MainLayout.tsx
├── pages/            # Page components
│   └── HomePage/
│       ├── HomePage.tsx
│       └── HomePage.test.tsx
├── services/         # API clients and business logic
│   └── api.service.ts
├── store/            # Zustand stores
│   └── authStore.ts
├── types/            # TypeScript definitions
│   └── user.types.ts
└── utils/            # Utility functions
    └── validators/
        └── email.validator.ts
```

---

## 🔍 Supporting Documentation

Frontman follows these instruction files:

- **copilot-instructions.md**: Workspace-wide standards
- **html-analysis.instructions.md**: HTML prototype analysis
- **existing-code-analysis.instructions.md**: Code discovery patterns
- **react-folder-structure.instructions.md**: Project organization
- **react-standards.instructions.md**: React best practices
- **typescript-standards.instructions.md**: TypeScript conventions
- **security-standards.instructions.md**: Security requirements
- **performance-standards.instructions.md**: Performance optimization
- **unit-testing-standards.instructions.md**: Testing guidelines
- **brd-analysis.instructions.md**: BRD document processing

---

## 🎨 HTML Prototype Fidelity

Frontman ensures visual accuracy:

1. **Extract Design Tokens**: Colors, typography, spacing, shadows, radii
2. **Define CSS Variables**: Centralized token system
3. **Match Layout**: Grid, flexbox, responsive breakpoints
4. **Preserve States**: Hover, focus, active, disabled
5. **Document Deviations**: Any implementation differences explained

---

## 🔐 Security First

Built-in security practices:

- All user inputs validated
- User-generated content sanitized
- DOMPurify for HTML rendering
- Environment variables for secrets
- No client-side credential storage
- XSS prevention by default

---

## ♿ Accessibility Built-In

WCAG AA compliance:

- Semantic HTML
- ARIA labels for all interactive elements
- Keyboard navigation support
- Focus indicators visible
- Color contrast verified
- Screen reader tested

---

## 🧪 Testing Strategy

Comprehensive coverage:

- **Unit Tests**: Every component, hook, utility
- **Integration Tests**: Full user flows
- **Accessibility Tests**: ARIA compliance
- **Type Tests**: TypeScript compilation
- **Visual Tests**: Style fidelity verification

---

## 🚫 What Frontman Does NOT Do

- Uses class components (functional only)
- Uses `any` type
- Hardcodes URLs or secrets
- Manipulates DOM directly
- Creates partial implementations
- Skips tests
- Asks "shall I continue?" mid-work

---

## 🤝 Working with Frontman

### Best Practices

1. **Provide Clear Requirements**: HTML prototype or detailed specifications
2. **Reference Existing Code**: Point to similar features to reuse patterns
3. **Trust the Process**: Frontman follows all phases automatically
4. **Review Verification Report**: Final checklist confirms completeness

### When to Use Frontman

- Converting HTML prototypes to React
- Implementing features from ADO stories
- Building new pages following existing patterns
- Creating complete feature modules
- Scaffolding new React applications

### When NOT to Use Frontman

- Quick bug fixes
- Minor text changes
- Configuration updates
- Documentation-only tasks

---

## 📊 Model Preference

- **Preferred**: Claude Sonnet 4.5 (copilot)
- **Fallback**: Auto (when preferred unavailable)

---

## 🔧 Configuration

Frontman is pre-configured with enterprise standards. No additional setup required for standard React + TypeScript projects.

For custom configurations, modify:

- `.github/copilot-instructions.md` - Workspace standards
- `.github/instructions/*.instructions.md` - Specific coding rules

---

## 📝 Git Workflow

### Branch Naming

```
feature/<story-id>-<short-description>
```

### Commit Messages

Explain **why** the change exists, not just what changed.

Example:

```
Add user search filter to improve navigation

Users reported difficulty finding accounts in large lists.
This adds a real-time search filter above the user table.
```

---

## 📞 Support

For issues or enhancements to the Frontman agent:

1. Check existing instruction files in `.github/instructions/`
2. Review the agent definition in `.github/agents/frontman.agent.md`
3. Consult the workspace standards in `.github/copilot-instructions.md`

---

## 📜 License

This agent configuration is part of your enterprise development workspace.

---

**Built with** ❤️ **for enterprise development teams**
