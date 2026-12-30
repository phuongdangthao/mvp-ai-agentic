# Test Checklist

## 1. Purpose

This document supports two distinct Phase 02 activities:

- **Test Design Checklist (Sections 2-5):** Identify what needs to be tested, organized by User Story and Acceptance Criterion, including verification points, applicable Test Case Types and coverage status.
- **Test Case Review Checklist (Sections 6-7):** Check the quality of detailed Test Cases and record the results for the reviewed versions.

Neither checklist is a substitute for detailed Test Scenarios or reusable Test Cases. Gate 02 uses the AI review checklist in [qc-workflow.md](qc-workflow.md).

## 2. Checklist fields

| Field | Required | Guidance |
|---|---|---|
| Checklist Item ID | Yes | Use a stable, unique identifier within the checklist. |
| User Story / Acceptance Criterion | Yes | Link the item to the exact source User Story and Acceptance Criterion revision or stable reference. |
| Verification Point | Yes | State the behavior, rule, condition or risk to verify without prescribing implementation steps. |
| Test Level / Type | Yes | Record the test level and Test Type separately, using values supported by the project configuration. Test levels include Unit, Integration, System and Acceptance; Test Types include Functional, UI, API, Regression, Smoke, Performance, Security, Accessibility and Compatibility. For example, System / Functional combines a level and a type. Integration may also be a Test Type if configured by the project. Negative, boundary and exception describe test conditions; record them in Coverage Type and in the scenario or steps as relevant. |
| Applicable Test Case Type | Yes | List the project-configured Test Type value(s) that apply, using the same values as the Test Type field in the Test Case Standards (for example, Functional, UI, API, Integration, Regression, Smoke, Performance, Security, Accessibility or Compatibility). The item applies only to Test Cases whose Test Type matches at least one listed value. If multiple Test Types apply, the item may be linked to multiple Test Cases. |
| Priority | Yes | Use the project priority scale and impact definitions. |
| Coverage Type | Yes | Identify positive, negative, boundary, exception, regression, integration or relevant non-functional coverage. |
| Scenario / Test Case Reference | Conditional | Link the detailed scenario and, when available, the related reusable test case. A Covered item must reference at least one detailed Test Scenario. |
| Status | Yes | Use Covered, Partial, Excluded or Blocked consistently. |
| Rationale / Disposition | Conditional | Required for Excluded or Blocked items. Record the owner and approved disposition, where applicable. |
| Open Question Reference | Conditional | Link the relevant question in the linked Open Questions Task. Do not infer behavior from unresolved questions. |

## 3. Reusable format

| Checklist Item ID | User Story / Acceptance Criterion | Verification Point | Test Level / Type | Applicable Test Case Type | Priority | Coverage Type | Scenario / Test Case Reference | Status | Rationale / Disposition | Open Question Reference |
|---|---|---|---|---|---|---|---|---|---|---|
| CHK-001 |  |  |  |  |  |  |  |  |  |  |

Use distinct identifiers for each artifact, consistent with project and Azure DevOps configuration:

| Identifier | Purpose | Example |
|---|---|---|
| CHK | Checklist item | CHK-001 |
| TS | Test Scenario | TS-001 |
| TC | Azure DevOps Test Case | System-assigned ID |

The examples do not override configured identifiers. Use a distinct draft reference before Azure DevOps assigns a Test Case ID.

## 4. Status rules

| Status | Meaning |
|---|---|
| Covered | At least one referenced detailed Test Scenario actually verifies the intended behavior and provides appropriate coverage. |
| Partial | Coverage exists but one or more identified cases, data sets or expected outcomes remain incomplete. Partial does not satisfy Gate 02. |
| Excluded | A human-authorized rationale documents why the item is not in scope or does not require testing. |
| Blocked | A missing requirement, dependency or unresolved question prevents affected coverage. Record the owner and next action. |

## 5. Completion rules

- Every Acceptance Criterion must have at least one checklist row or an explicitly documented exclusion.
- Checklist items are associated only with test cases whose Test Type matches at least one value in Applicable Test Case Type.
- When multiple Test Types apply, avoid duplicate Test Cases if one case can adequately verify the relevant aspects.
- Consider all applicable positive, negative, boundary, exception and relevant edge cases.
- Each row must preserve traceability to the source requirement. Covered items must reference at least one detailed Test Scenario that verifies the intended behavior.
- Each Excluded item must have a documented human-authorized rationale.
- Every item must have a final disposition of Covered or Excluded for the checklist to be complete. Partial and Blocked items cannot satisfy Gate 02; do not mark the checklist complete while required coverage remains Partial or Blocked.
- A `New` or `Resolved partially` question that affects scope blocks the dependent checklist item.
- Do not infer product behavior from unanswered or partially resolved questions.

Checklist completion alone does not pass Gate 02; all Gate 02 criteria and applicable escalation dispositions must also be satisfied.

## 6. Test Case Review Items

Use these items to check each detailed test case. Each item is a pass/fail review point and should be supported by the test-case content or a documented disposition.

For TC-R-010 through TC-R-015, the listed Test Case Types indicate common usage, not a strict restriction. Reviewers may apply these checks to other Test Types when relevant to the requirement or risk. `All` applies to every Test Case.

| Check ID | Test Case Review Item | Pass Criteria | Applicable Test Case Type |
|---|---|---|---|
| TC-R-001 | Clear test-case identity | The test case has a unique draft reference or system-assigned ID and a concise title that identifies the feature and primary objective or condition. A draft reference is not an Azure DevOps Test Case ID. | All |
| TC-R-002 | Traceable test basis | The test case links to the relevant User Story, Acceptance Criterion, requirement or risk. | All |
| TC-R-003 | Approved product behavior | The test case uses approved Acceptance Criteria and resolved Open Questions answers; it does not infer behavior from unresolved questions. | All |
| TC-R-004 | Appropriate test level and type | The test level/type matches the behavior and the applicable testing category. | All |
| TC-R-005 | Accurate priority | The priority reflects the impact and project priority scale. | All |
| TC-R-006 | Complete preconditions | Required state, setup, environment and dependencies are identified before execution starts. | All |
| TC-R-007 | Secure and relevant test data | Required data is specified or securely referenced, and credentials, tokens and personal data are not exposed. | All |
| TC-R-008 | Ordered actionable steps | Steps are in execution order and contain a clear action with no hidden assumptions. | All |
| TC-R-009 | Observable expected results | Every test step has a clear, observable and verifiable expected result. Expected results describe approved system behavior, not implementation assumptions. | All |
| TC-R-010 | Positive behavior coverage | Valid inputs and normal successful flows verify the intended behavior. | Functional, UI, API, Integration |
| TC-R-011 | Negative behavior coverage | Invalid inputs, unauthorized actions or rejected operations produce the required observable outcome. | Functional, UI, API, Integration, Security |
| TC-R-012 | Boundary coverage | Values at minimum, maximum, just inside and just outside boundaries are covered when relevant. | Functional, UI, API, Performance |
| TC-R-013 | Exception coverage | Expected exceptional states, failures or error paths are handled and identified in observable results. | Functional, UI, API, Integration |
| TC-R-014 | Regression coverage | Existing behavior that may be affected by the change has appropriate regression coverage when relevant. | Regression |
| TC-R-015 | Integration coverage | Interactions, data exchanges and dependencies across components or external systems are verified when relevant. | Integration |
| TC-R-016 | Single primary objective | The test case verifies one coherent objective without unrelated checks. | All |
| TC-R-017 | Independent execution | The test case is repeatable and does not depend on hidden state or another test's result where practical. | All |
| TC-R-018 | Duplicate and gap review | The test case does not duplicate existing coverage and addresses an identified requirement, risk or behavior coverage need. | All |
| TC-R-019 | Automation suitability | Is Automated? correctly states Yes or No based on suitability, not the current run method or implementation status. | All |
| TC-R-020 | Automation implementation status | Is Implemented? is Yes, In Progress or No for suitable automation, and N/A for unsuitable automation. | All |
| TC-R-021 | Execution record separation | Actual results, evidence, status, tester, date, build/version and defect reference are maintained for each execution, not in the reusable test-case definition. | All |
| TC-R-022 | Valid Test Type values | Each Test Type value is project-configured and recorded using the standard’s Test Type field. | All |
| TC-R-023 | Clear test objective | The objective states the behavior, rule, or risk being verified and agrees with the test case’s steps and expected results. | All |
| TC-R-024 | Applicable conditional fields | Preconditions, test data, and environment/configuration are documented when needed; otherwise they are left blank or marked N/A according to project configuration. | All |

## 7. Test Case Review Result

Record the result for each review item using Pass, Fail or N/A and identify the exact Test Case version or revision reviewed. For N/A, record a brief rationale in Findings / Evidence explaining why the item does not apply to the Test Case. Use the draft reference before the Azure DevOps Test Case ID is assigned, and retain the link between them after the case is saved.

| Test Case ID / Draft Reference | Version / Revision | Check ID | Result | Findings / Evidence | Reviewer | Review Date |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |
