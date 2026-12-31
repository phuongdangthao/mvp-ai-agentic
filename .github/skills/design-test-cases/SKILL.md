---
name: design-test-cases
description: Design reusable Test Case drafts from approved User Stories, Acceptance Criteria, and relevant resolved Open Questions answers. Use for Phase 02 test design and follow Knowledge/test-case-standards.md.
---

# Design - Test Cases

## 1. Purpose

Design clear, traceable, reusable Test Case drafts from approved requirements. Test Case design must follow `Knowledge/test-case-standards.md`. The `Knowledge/test-case-review-checklist.md` is used afterward to review the designed cases; it is not a separate design deliverable.

## 2. Required Inputs

- Approved, in-scope User Story and its current baseline/revision.
- Acceptance Criteria and linked requirement references.
- The User Story's linked Open Questions Task, when present, including all Discussion entries and current question statuses.
- Relevant approved designs, API specifications, dependencies, test data references, and environment constraints.
- Test Case fields and configured values from the project's Azure DevOps process, when available.

Do not design finalized cases for blocked criteria. If a question is unanswered or only partially resolved and affects expected behavior, record the clarification need through the workflow's approved process and mark the affected work as blocked. Unaffected criteria may proceed.

## 3. Design Workflow

1. Confirm the User Story is approved and in scope; record its baseline and revision.
2. Read each Acceptance Criterion and relevant resolved Open Questions answers. Distinguish approved behavior from assumptions, dependencies, and unresolved questions.
3. Identify applicable positive, negative, boundary, exception, and risk-based conditions. Treat these as coverage considerations inside Test Cases, not as separate artifacts or IDs.
4. Create a focused Test Case draft for each coherent verification objective. Use a distinct draft reference for each case until Azure DevOps assigns its ID.
5. Complete the applicable Test Case fields from `Knowledge/test-case-standards.md`: test basis, objective, type, priority, preconditions, test data, environment/configuration, ordered steps, observable expected results, and automation suitability/implementation fields.
6. Cover each in-scope Acceptance Criterion with one or more cases, or record a rationale for exclusion through the approved disposition process. Split cases when combining criteria makes execution, failure diagnosis, or traceability unclear. Avoid duplicate coverage.
7. Maintain explicit traceability from each User Story and Acceptance Criterion to its Test Case draft reference. Include relevant resolved Open Questions answers as supporting test basis when applicable.
8. Identify requirement gaps, assumptions, dependencies, and blocked areas. Do not invent product behavior or convert an assumption into an expected result.
9. Hand the exact draft versions and coverage mapping to `review-test-cases-and-traceability` for review using the Gate 02 criteria and applicable case-level items in `Knowledge/test-case-review-checklist.md`.

## 4. Outputs

- Test Case drafts with distinct draft references and complete applicable fields.
- Requirement-to-Test-Case coverage mapping.
- Requirement gaps, blocked criteria, assumptions, and dependencies with owners or clarification references where known.
- A versioned handoff for the Phase 02 review skill.

Do not create or update Azure DevOps Test Case work items until the draft versions pass the applicable review and required escalations are resolved. After that review, the Phase 02 workflow creates or updates the work items, verifies saved fields, steps and relationships, and records each assigned Test Case ID-to-draft-reference mapping.

## 5. Boundaries

- Do not change User Stories, Acceptance Criteria, approved scope, or product behavior.
- Do not use unanswered or partially resolved questions as approved behavior.
- Do not invent Azure DevOps IDs or Test Case IDs.
- Do not create a separate Test Scenario artifact or scenario ID. Describe the condition in the Test Case title, objective, data, preconditions, steps, and expected results.
- Do not record execution results or evidence in the reusable Test Case definition; those belong to the execution phase.
- Do not approve the Gate 02 review or act as QC. The skill designs drafts; the named review skill checks them, and QC handles escalations and required dispositions.

## 6. Completion Criteria

Design is ready for review when:

- Every eligible Acceptance Criterion has traceable Test Case coverage or a documented exclusion rationale.
- Each case follows the Test Case Standards and describes observable, executable behavior.
- Open Questions status and approved answers are reflected accurately.
- Duplicate coverage, gaps, assumptions, and blocked areas are identified.
- Draft references and artifact versions are stable for the review handoff.
