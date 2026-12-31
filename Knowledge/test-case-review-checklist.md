# Test Case Review Checklist

## 1. Purpose

This checklist is used to review designed reusable Test Cases. Phase 02 creates Test Cases and requirement traceability as defined in [qc-workflow.md](qc-workflow.md) and [test-case-standards.md](test-case-standards.md). Apply the case-level review items in this document to the exact Test Case versions under review and record the review result. The checklist is a review instrument, not a separate test-design deliverable. A separate Test Scenario artifact is not required.

## 2. Test Case Review Items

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

## 3. Test Case Review Result

Record the result for each review item using Pass, Fail or N/A and identify the exact Test Case version or revision reviewed. For N/A, record a brief rationale in Findings / Evidence explaining why the item does not apply to the Test Case. Use the draft reference before the Azure DevOps Test Case ID is assigned, and retain the link between them after the case is saved.

| Test Case ID / Draft Reference | Version / Revision | Check ID | Result | Findings / Evidence | Reviewer | Review Date |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |
