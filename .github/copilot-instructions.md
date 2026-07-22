# Enterprise Development Workspace

These instructions apply to all frontend development agents in this workspace.

This workspace follows a **context-aware development workflow**. Agents should load only the instructions required for the current task instead of loading every instruction for every request.

---

# Workspace Responsibilities

This file defines:

- Requirement priority
- Existing code reuse policy
- Development workflow
- Task classification
- Context loading strategy
- Git standards

Implementation-specific rules (React, TypeScript, Performance, Security, Testing, Folder Structure, etc.) are defined in the dedicated instruction files under `.github/instructions/`.

---

# Requirement Priority

Requirements may come from one or more of the following sources.

Priority Order:

1. HTML Prototype (Primary Source)
2. Existing Application Codebase
3. ADO Story
4. BRD Document
5. BA Document

If multiple sources exist:

- Resolve conflicts using the priority above.
- Never overwrite existing application architecture without justification.
- Treat lower-priority documents as supporting information.

If only an HTML prototype exists:

1. Analyze the prototype.
2. Analyze the existing application.
3. Identify reusable assets.
4. Produce a lightweight implementation plan.
5. Begin implementation.

---

# Existing Code Reuse Policy

Before creating any new implementation:

Search existing:

- Components
- Hooks
- Services
- API Clients
- Zustand Stores
- Utility Functions
- Validators

Implementation order:

Reuse
→ Extend
→ Create New

Never duplicate existing:

- Components
- Pages
- Forms
- Tables
- Dialogs
- Hooks
- Services
- Stores
- API Wrappers
- Utility Functions

If an existing implementation satisfies the requirement, reuse it instead of creating a new one.

---

# Task Classification

Before loading project context, determine the request type.

Supported task types:

- New Project
- New Feature
- New Page
- New Component
- HTML Prototype Conversion
- Bug Fix
- UI Enhancement
- Refactor
- Unit Testing
- Code Review
- Documentation

The detected task type determines which instruction files should be loaded.

---

# Context Loading Strategy

Load only the context required for the detected task.

Examples:

New Project

Load:

- Folder Structure
- React Standards
- TypeScript Standards

Do not load:

- Testing
- Performance

---

HTML Prototype Conversion

Load:

- HTML Analysis
- React Standards
- TypeScript Standards

Do not load:

- Performance
- Unit Testing

---

Bug Fix

Load:

- Existing Code Analysis
- React Standards

Do not load:

- BRD Analysis
- Folder Structure
- HTML Analysis

---

Authentication Feature

Load:

- BRD Analysis
- Existing Code Analysis
- React Standards
- Security Standards

---

Performance Optimization

Load:

- Existing Code Analysis
- React Standards
- Performance Standards

---

Unit Testing

Load:

- Existing Code Analysis
- Unit Testing Instructions
- Testing Prompts

Do not load unrelated implementation instructions.

---

# Existing Code Analysis

Always analyze only the affected feature.

Avoid scanning the entire application when the request targets a specific module.

Example:

Request:

Implement Profile Page

Search:

- Profile components
- User services
- Authentication store

Do not analyze unrelated dashboard or reporting modules.

---

# Development Workflow

Every implementation should follow this workflow.

1. Classify Task
2. Load Required Context
3. Analyze Existing Code
4. Identify Reusable Assets
5. Create Lightweight Implementation Plan
6. Implement
7. Verify
8. Summarize Changes

Avoid generating unnecessary design documents for small enhancements or bug fixes.

---

# Verification Strategy

Verification should match the task.

Examples:

CSS Change

- Build verification

Component

- Build
- Accessibility

Feature

- Build
- Functional verification

Testing

- Execute unit testing workflow

New Project

- Full verification

Do not perform unnecessary verification for small UI updates.

---

# Git Standards

Branch Naming

feature/<story-id>-<short-description>

Examples

feature/123-login-page

feature/456-dashboard-filter

Commit Messages

Describe why the change exists instead of only describing what changed.

Good

Add reusable authentication hook to eliminate duplicated login logic.

Avoid

Updated Login.tsx

---

# General Principles

Always

- Reuse existing implementations.
- Follow feature-based architecture.
- Keep components small and focused.
- Prefer composition over duplication.
- Preserve accessibility.
- Preserve existing project conventions.
- Load only the required instruction files.

Never

- Duplicate components.
- Duplicate services.
- Duplicate hooks.
- Invent APIs without evidence.
- Ignore existing project architecture.
- Load unrelated instruction files.
- Skip existing code analysis before implementation.

---

# Instruction Loading

Use the dedicated instruction files only when required.

Analysis

- brd-analysis.instructions.md
- html-analysis.instructions.md
- existing-code-analysis.instructions.md

Implementation

- react-standards.instructions.md
- typescript-standards.instructions.md
- react-folder-structure.instructions.md

Verification

- performance.instructions.md
- security.instructions.md
- unit-testing.instructions.md

Prompts

- component-test-matrix.prompt.md
- component-unit-testing.prompt.md

Do not load every instruction file for every request.

Only load the files required for the detected task.
