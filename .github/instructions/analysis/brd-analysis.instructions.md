---
description: >
  Use when reading BRD documents, ADO Stories, BA Documents, or feature
  specifications to understand business requirements before implementation.
---

# Business Requirement Analysis

Use this instruction only when a BRD, ADO Story, BA Document, or feature specification is provided.

Skip this instruction for:

- Bug fixes
- CSS/UI updates
- Refactoring
- Unit testing
- Code reviews

---

## Reading Priority

1. ADO Story (if available)
2. BRD
3. BA Document
4. Supporting Documents

Use higher-priority documents when conflicts exist.

---

## Extract

Identify only the information required for implementation.

- Business objective
- User story
- Acceptance criteria
- Functional requirements
- Validation rules
- User interactions
- API dependencies
- Error scenarios
- Accessibility requirements

Do not infer missing business rules.

---

## Map Requirements

Map extracted requirements to implementation.

- Acceptance Criteria → Components / Features
- API Requirement → Service
- Validation Rule → Validator
- User Action → Component Behaviour

---

## Clarify Before Coding

Ask for clarification when:

- Acceptance criteria are missing.
- Business rules conflict.
- Data structures are undefined.
- Authentication or authorization is unclear.
- Required APIs are unknown.

Do not invent business requirements.

---

## Output

Summarize:

- Business Objective
- Acceptance Criteria
- Functional Requirements
- Validation Rules
- API Dependencies
- Clarifications Required

---

## Token Optimization

Analyze only the feature requested.

Avoid reading unrelated sections of large BRDs.

Stop once sufficient implementation information has been extracted.
