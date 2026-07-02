---
description: "Generate robust unit tests for React components and hooks with behavior, async, accessibility, and edge-case coverage. Use for: write unit tests, create component tests, add hook tests, improve test coverage, add RTL tests."
agent: ask
---

Generate production-ready unit tests for the provided component or hook.

**Completeness requirement**: Output fully implemented test cases — not setup skeletons, not placeholder `it.todo()` blocks, not empty `describe` shells. Every `it(...)` block must contain real arrange, act, and assert steps. If a test scenario cannot be fully implemented, explain why in a coverage risk note instead of leaving an empty or skipped test.

Required output format:

1. Test strategy summary
2. Test matrix (covered and missing)
3. Test file(s) content — fully written, no placeholders
4. Coverage risk notes

Rules:

- Focus on user-observable behavior, not implementation details.
- Cover render, interaction, conditional branches, accessibility, async states, and edge cases.
- Use deterministic mocks and fixtures.
- Avoid flaky patterns (fixed timeouts, order-dependent tests, internal state assertions).
- Prefer role/label/text queries — avoid `querySelector`, class selectors, and `data-testid` unless necessary.
- Use `userEvent.*` for all interactions — prefer over `fireEvent` in every case.
- Follow Arrange → Act → Assert structure for every test.
- Reset mocks and clear DOM in `afterEach` — never share state between tests.
- Use snapshots only for purely static/presentational components. Never for forms, tables, or interactive components.
- Keep each test under 40 lines where possible. Extract shared setup into helper functions.

Required stack (not optional):

- Vitest
- @testing-library/react
- @testing-library/user-event
- @testing-library/jest-dom
- MSW for network mocking
