# Test Case Standards

## 1. Purpose

Define consistent conventions for creating, documenting, reviewing, and maintaining test cases. Each test case should be clear, traceable, repeatable, and usable for manual execution or automation.

## 2. Scope

These standards apply to functional, integration, regression, API, UI, smoke, performance, security, accessibility, and compatibility testing, including tests that cover negative and boundary conditions. Apply the guidance according to the test objective and project context.

## 3. Quality Principles

Test cases should:

- Verify one primary objective and avoid unrelated checks.
- Be concise, unambiguous, and executable by another tester.
- Be independent where practical, with explicit preconditions and required data.
- State observable and measurable expected results.
- Be repeatable in a stated environment and configuration.
- Link to the requirement or other test basis they verify.
- Avoid exposing secrets or sensitive data in documentation.

## 4. Test Case Fields

Use the following fields for each test case. Complete conditional fields when applicable; otherwise leave them blank or enter N/A when required by the project configuration.

| Field | Required | Guidance |
|---|---|---|
| Test Case ID | System-assigned where available | Use the identifier assigned by the test management system. Do not invent a conflicting ID. |
| Test Case Title | Yes | Concise title describing the feature and primary objective or condition. |
| Requirement / Test Basis | Yes | Link or reference the User Story, requirement, risk, or other test basis. For a User Story, use its Acceptance Criteria and any relevant resolved answers in its linked Open Questions Task, when one exists, to design the test case. |
| Objective | Yes | State what behavior, rule, or risk the test verifies. |
| Test Type | Yes | Select one or more project-configured values. Common values include Functional, UI, API, Integration, Regression, Smoke, Performance, Security, Accessibility, and Compatibility. Negative and Boundary describe test conditions; include them in the scenario or steps as relevant. |
| Priority | Yes | Use the project priority scale defined in Section 7. |
| Preconditions | Conditional | List necessary state or setup before the first step. Avoid duplicating actions from the steps. |
| Test Data | Conditional | Identify input values, accounts, or data references needed to execute the case. |
| Environment / Configuration | Conditional | Specify environment, browser, device, build, feature flags, or configuration when relevant. |
| Steps and Expected Results | Yes | Provide ordered, actionable steps and an observable expected result for each relevant step. |
| Is Automated? | Yes | Set to Yes when the test case is suitable for automation; otherwise set to No. This describes suitability, not implementation status or how a particular run was executed. |
| Is Implemented? | Conditional (when Is Automated? is Yes) | Set to Yes when the automation script is complete, In Progress while implementation is underway, or No when no script has been implemented. Set to N/A when Is Automated? is No. |

## 5. Test Case Naming

Use this pattern:

`[Module/Feature] - Verify [expected outcome] when [condition/input]`

Examples:

- `Login - Verify the user is authenticated when valid credentials are submitted`
- `Login - Verify an error message is displayed when an incorrect password is submitted`
- `Checkout - Verify an address validation message is displayed when the address is omitted`

Use clear, specific wording and state an observable expected outcome and its condition or input. Keep each title focused on one primary objective. Alternative test cases and coverage are addressed elsewhere in this standard.

## 6. Preconditions, Steps, and Expected Results

Preconditions describe required state before execution, not actions the tester should perform. Keep setup minimal and identify reusable data or setup references where possible.

Each step should describe a clear action in execution order. Pair each relevant action with a result that can be observed and judged. Write expected results as direct, observable statements, preferably in the present tense, so they state the outcome used to confirm system behavior. Avoid speculative phrasing such as “should” in expected-result statements. For example, use “The system displays the login page” instead of “The system should display the login page.” Avoid subjective wording such as “works correctly.” An expected result may describe a visible UI outcome, API response, persisted state, event, or other verifiable behavior.

| Step # | Action | Expected Result |
|---:|---|---|
| 1 |  |  |
| 2 |  |  |
| 3 |  |  |

## 7. Test Data and Priority

Select test data that matches each test case's condition and objective. Across the test cases, include relevant valid, invalid, empty, and boundary data as needed for coverage. Reference approved reusable data where possible. Do not include credentials, tokens, or personal data directly in a test case; use approved secure references instead.

Use the project’s configured priority values. If the project uses a different scale, map its values to these impact definitions and record the configured value in Azure DevOps. If the project uses the following 1–4 scale, apply these definitions:

| Priority | Meaning |
|---|---|
| 1 - Critical | Failure blocks a critical business journey, causes severe impact, or presents a major risk. |
| 2 - High | Failure significantly affects an important capability or many users, but a workaround may exist. |
| 3 - Medium | Failure affects normal functionality with limited impact or a reasonable workaround. |
| 4 - Low | Failure has minor impact, affects a low-use capability, or is primarily cosmetic. |

## 8. Coverage and Traceability

Link every test case to its relevant test basis. For a test case based on a User Story, use the User Story's Acceptance Criteria and any relevant resolved answers in its linked Open Questions Task, when one exists, to design the test case. Do not treat unanswered or partially resolved questions as approved product behavior; record resulting clarification needs through the project's approved process. Review coverage to identify untested criteria and avoid unnecessary duplicate cases.

A useful traceability chain is:

`User Story (Acceptance Criteria + relevant resolved Open Questions answers, when a linked task exists) / Requirement / Risk → Test Case → Test Execution Result`

Test scenarios describe the behavior or condition a Test Case covers; they are not a separate required artifact or identifier in this workflow. Capture the scenario through the Test Case objective, title, preconditions, data, steps, and expected results. A Test Case may cover multiple related criteria when its objective and expected results remain coherent. Split it when combining criteria makes execution, failure diagnosis, or traceability unclear.

## 9. Automation and Execution Records

Is Automated? records whether the test case is suitable for automation: Yes means suitable, and No means not suitable. When Is Automated? is Yes, Is Implemented? records script status: Yes means the script is complete, In Progress means implementation is underway, and No means no script has been implemented. Set Is Implemented? to N/A when Is Automated? is No. These fields describe the reusable test case and its automation, not the outcome of a particular run.

Record actual results and evidence for each execution separately from the reusable test case definition. The Repository Structure document is the authority for storage paths and naming. Previous guidance referred to a separate Test Results and Evidence Management guideline, `results.md`, and evidence under the related Test Case ID folder; treat those conventions as unconfirmed until reconciled with the Repository Structure document. If the authority is unavailable or unclear, pause affected storage work and ask QC rather than guessing. Evidence may include screenshots, logs, reports, videos, or other artifacts needed to support the result. Use repository-relative evidence paths and ensure reviewers can access them.

| Field | Details |
|---|---|
| Actual Results |  |
| Evidence (repository-relative path or reference) |  |
| Status (Passed / Failed / Blocked / Not Run) |  |
| Tester |  |
| Execution Date |  |
| Build / Version |  |
| Defect Reference (if applicable) |  |

## 10. Review Checklist

Before submitting a test case for review, confirm:

- [ ] The title states one expected outcome and the condition or input under which it is verified.
- [ ] The test basis is linked. For a test case based on a User Story, its Acceptance Criteria and any relevant resolved answers in the linked Open Questions Task, when one exists, are used to design the test case.
- [ ] Priority and Test Type values are appropriate.
- [ ] Preconditions, data, and environment are sufficient to execute the case.
- [ ] Steps are ordered, actionable, and understandable without hidden assumptions.
- [ ] Expected results are observable and verifiable.
- [ ] The case avoids unrelated objectives and unnecessary duplication.
- [ ] Is Automated? accurately records automation suitability.
- [ ] Is Implemented? uses Yes, In Progress, or No when Is Automated? is Yes, and N/A when Is Automated? is No.
- [ ] Sensitive data is not exposed.

## 11. Azure DevOps Mapping

This standard defines the information a test case should capture. The Azure DevOps process and project configuration determine the exact fields and where each value is stored; field names and mappings may vary by project.

| Standard content | Azure DevOps location |
|---|---|
| Test Case Details, including title, objective, priority, test basis, preconditions, data, and environment | Configured Test Case work item fields. If a required item has no dedicated field, record it in the Description entry on the Summary tab. |
| Is Automated? and Is Implemented? | Configured Test Case work item fields. If no dedicated field exists, record the information in the Description entry on the Summary tab; use the values and applicability rules defined in Section 4. |
| Steps and expected results | Test Steps field, using the configured action and expected result structure |
| Execution status, actual results, tester, date, build/version, and evidence | Repository results and evidence, stored in the locations defined for the project |
| Test basis and traceability | For User Story-based test cases, use configured relationships or explicit references to the User Story, its Acceptance Criteria, and relevant resolved answers in its linked Open Questions Task, when one exists. For test cases based on another source, reference that source, such as a standalone requirement or risk. |

Use the Azure DevOps Test Case work item type for managed test cases. Populate configured mandatory fields and relationships, then verify the saved work item, steps, and links. Do not assume a custom field exists: agree the mapping with the project’s Azure DevOps configuration owner when needed. Test case definitions, including the automation fields, are maintained in Azure DevOps; execution results and evidence are stored in the repository.

## 12. AI-Generated Test Cases

When AI assists with test case design:

1. Read the approved User Story and use its Acceptance Criteria to design the test cases.
2. Retrieve the linked Open Questions Task when present and use relevant resolved answers; do not infer product behavior from unanswered or partially resolved questions.
3. Invoke the Phase 02 `design-test-cases` skill and apply the project’s test design guidance and these standards.
4. Check coverage, unclear requirements, assumptions, and potential duplicates.
5. Use a distinct draft reference for each case before Azure DevOps assigns its ID. Invoke the Phase 02 `review-test-cases-and-traceability` skill against the Gate 02 criteria and applicable case-level review items in `test-case-review-checklist.md`; record results for the exact case versions. Follow the workflow's two autonomous correction cycles and QC escalation rules; routine human approval is not required when the checklist passes.
6. After the checklist passes and any escalation is resolved, create or update Azure DevOps Test Case work items.
7. Verify the saved work items, relationships, and steps, and record each system-assigned Test Case ID-to-draft-reference mapping before handoff.

AI-generated cases must not silently resolve unclear requirements or invent product behavior. Record questions and assumptions through the project’s approved process.

## 13. Reusable Test Case Template

### Test Case Details

Complete conditional fields when applicable; otherwise leave them blank or enter N/A when required by the project configuration.

| # | Field | Details |
|---:|---|---|
| 1 | Test Case ID (system-assigned where available) |  |
| 2 | Test Case Title |  |
| 3 | Requirement / Test Basis |  |
| 4 | Objective |  |
| 5 | Test Type (select all that apply) |  |
| 6 | Priority |  |
| 7 | Preconditions |  |
| 8 | Test Data (if applicable) |  |
| 9 | Environment / Configuration (if applicable) |  |
| 10 | Is Automated? (Yes/No) |  |
| 11 | Is Implemented? (Yes / In Progress / No when Is Automated? is Yes; N/A when Is Automated? is No) |  |

### Steps and Expected Results

| Step # | Action | Expected Result |
|---:|---|---|
| 1 |  |  |
| 2 |  |  |
| 3 |  |  |

### Execution Record

Complete once per execution.

| Field | Details |
|---|---|
| Actual Results |  |
| Evidence (repository-relative path or reference) |  |
| Status (Passed / Failed / Blocked / Not Run) |  |
| Tester |  |
| Execution Date |  |
| Build / Version |  |
| Defect Reference (if applicable) |  |

