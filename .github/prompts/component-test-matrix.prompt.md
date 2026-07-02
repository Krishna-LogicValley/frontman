---
description: "Create a complete unit-test case matrix for a React component or hook before writing tests."
agent: ask
---

Build a unit-test matrix for the target component or hook using this checklist.

## 1. Render and Props

- [ ] Renders default UI
- [ ] Renders expected variant for each critical prop
- [ ] Handles missing/optional props safely

## 2. Interaction and Events

- [ ] Click interaction updates UI or triggers callback
- [ ] Input change updates value/state
- [ ] Keyboard interaction behaves correctly
- [ ] Callback payload shape is correct

## 3. Conditional Branches

- [ ] Loading state
- [ ] Success state
- [ ] Empty state
- [ ] Error state
- [ ] Disabled/read-only state

## 4. Accessibility

- [ ] Control has accessible name
- [ ] Input has associated label
- [ ] Role-based query works as expected
- [ ] Focus management works for modal/menu/dialog

## 5. Async Behavior

- [ ] Async success flow
- [ ] Async failure flow
- [ ] Retry or recovery action works
- [ ] Cleanup on unmount (timers/subscriptions/requests)

## 6. Form Behavior (if applicable)

- [ ] Required field validation
- [ ] Invalid value error messages
- [ ] Successful submission flow
- [ ] Failed submission / server error
- [ ] Reset behavior
- [ ] Loading state during submit

## 7. Edge Cases

- [ ] Boundary values (min/max length, min/max number)
- [ ] Empty array / empty object inputs
- [ ] Null and undefined defensive behavior
- [ ] Special characters and unicode
- [ ] Duplicate values
- [ ] Large datasets or long strings
- [ ] Invalid input handling
- [ ] Regression scenario for known bug

## 8. Performance

- [ ] No unnecessary re-renders on prop unchanged
- [ ] Memoized callbacks fire only when dependencies change
- [ ] API called exactly once per action

## 9. Snapshot

- [ ] Snapshot only if component is purely static/presentational
- [ ] No snapshot for forms, tables, dynamic, or interactive components

Return:

1. Prioritized test list (P0 = must pass, P1 = high value, P2 = edge/regression)
2. Suggested test file structure
3. Missing dependencies/mocks required
