
---
name: requirement-analysis
description: Analyze Azure DevOps User Stories and Acceptance Criteria, assess requirement readiness, identify gaps and ambiguities, and prepare a traceable requirement analysis report. Use when starting Phase 02 or reassessing requirements after an approved baseline change.
---

# Requirement Analysis Skill

## 1. Purpose

Analyze Azure DevOps User Stories and Acceptance Criteria to assess whether requirements are clear, complete, consistent, and testable.

Identify requirement gaps, ambiguities, conflicts, assumptions, dependencies, and clarification needs.

Prepare a traceable Requirement Analysis Report and propose a Definition of Ready outcome.

Do not invent, modify, or approve business requirements.

## 2. Scope

### In scope
- Retrieve User Stories and Acceptance Criteria from Azure DevOps.
- Review linked requirements and supporting documentation.
- Review the linked Open Questions Task, including all Discussion entries and current statuses.
- Analyze requirement clarity, completeness, consistency, and testability.
- Identify gaps, ambiguities, conflicts, assumptions, and dependencies.
- Assess Definition of Ready.
- Prepare a Requirement Analysis Report.

### Out of scope
- Detailed test scenario design.
- Test Case creation.
- Test automation implementation.
- Test execution.
- Product scope or requirement approval.
- Gate 02 approval.

## 3. Reference Documents

Use the following project documents as the source of QC standards:

- `Knowledge/qc-workflow.md`
- `Knowledge/definition-of-ready.md`
- `Knowledge/definition-of-done.md`
- `Knowledge/test-checklist.md`
- `Knowledge/test-case-standards.md`
- `Knowledge/Reporting-Guidelines/requirement-analysis-report-template.md`

Follow these documents when assessing requirements and preparing outputs.

## 4. Required Inputs

The user must provide an Azure DevOps User Story ID.

Retrieve the following information using Azure DevOps MCP:

- User Story ID, title, and description.
- Acceptance Criteria.
- Work Item state and revision.
- Approval and scope information, where available.
- Linked requirements and dependencies.
- Related designs, API specifications, and supporting documents.
- Linked Open Questions Task.
- All Discussion entries and current clarification statuses.

If required information cannot be retrieved, record it as a gap. Do not assume that missing information does not exist.

## 5. Analysis Workflow

### Step 1: Retrieve and verify the User Story

1. Retrieve the User Story from Azure DevOps.
2. Record its ID, title, description, Acceptance Criteria, state, revision, and relevant links.
3. Verify whether the User Story is approved and within the agreed project scope.
4. Identify missing or inaccessible information.

Do not analyze an unapproved or out-of-scope story as an approved baseline.

### Step 2: Review Open Questions

1. Retrieve the existing linked Open Questions Task.
2. Review all questions and Discussion entries.
3. Identify the latest answers and clarification status.
4. Check whether each question affects the User Story or specific Acceptance Criteria.

Use the following clarification statuses:

- New
- Resolved partially
- Resolved
- Remove

Rules:
- Do not create duplicate Open Questions Tasks.
- Do not reopen questions that are already resolved unless new evidence requires review.
- AI must not independently mark a question as Remove.
- AI must not close the Open Questions Task.
- Questions with unresolved impacts must be reflected in the readiness assessment.

### Step 3: Analyze business and functional requirements

Review the User Story and its supporting information to understand:

- Business context and objective.
- User role or actor.
- Expected business outcome.
- Functional rules and constraints.
- System behavior and expected responses.
- Dependencies and integrations.
- Data requirements and validation rules.
- Error handling and exception behavior.
- Relevant non-functional requirements.

Do not introduce requirements that are not supported by the available sources.

### Step 4: Analyze Acceptance Criteria

Analyze each Acceptance Criterion individually.

Check whether it has:

- Clear and unambiguous wording.
- A defined business rule or expected behavior.
- An observable and verifiable outcome.
- Clearly identified inputs and constraints, where applicable.
- Sufficient information to derive test conditions.
- Consistency with the User Story and other Acceptance Criteria.

Identify missing:

- Positive scenarios.
- Negative scenarios.
- Boundary conditions.
- Exception handling.
- Validation rules.
- Permission or access rules, where applicable.

Preserve the original Acceptance Criteria. Do not rewrite or change them in Azure DevOps.

### Step 5: Identify requirement findings

Classify findings using the following categories:

| Category | Description |
|---|---|
| Missing Requirement | Required business or functional information is missing. |
| Ambiguous Requirement | Wording allows multiple interpretations. |
| Conflicting Requirement | Requirements or Acceptance Criteria contradict each other. |
| Non-testable Requirement | Expected behavior cannot be objectively verified. |
| Missing Dependency | A required dependency or integration is not defined. |
| Missing Constraint | Important business or technical constraints are missing. |
| Unresolved Question | A clarification remains unresolved or partially resolved. |
| Assumption | Analysis depends on information that has not been confirmed. |

For each finding, record:

- Finding ID.
- Category.
- Source reference.
- Description.
- Affected User Story or Acceptance Criterion.
- Testing impact.
- Proposed clarification or recommendation.
- Responsible owner, if known.
- Current status.

Clearly distinguish confirmed facts from assumptions and recommendations.

### Step 6: Assess Definition of Ready

Evaluate the User Story against `Knowledge/definition-of-ready.md`.

Propose one of the following outcomes:

**Ready**
- Requirements are sufficiently clear and testable.
- No unresolved issue blocks the planned testing work.

**Ready with unaffected work only**
- Some Acceptance Criteria are ready.
- Other Acceptance Criteria are blocked by unresolved questions, missing information, or dependencies.
- Clearly identify which work can proceed and which must wait.

**Not Ready**
- Critical requirement gaps or ambiguities prevent meaningful testing.
- The User Story requires clarification before the affected testing work can proceed.

For partial readiness, assess each Acceptance Criterion separately.

Do not finalize scenarios or Test Cases for blocked requirements.

The AI assessment is a recommendation, not formal approval.

### Step 7: Prepare the Requirement Analysis Report

Use:

`Knowledge/Reporting-Guidelines/requirement-analysis-report-template.md`

Save the completed report to:

`TestDesign/RequirementAnalysis/US-<UserStoryID>/requirement-analysis.md`

The report must include:

1. Report Information.
2. User Story Overview.
3. Requirement Baseline and References.
4. Acceptance Criteria Analysis.
5. Requirement Gaps and Ambiguities.
6. Dependencies and Assumptions.
7. Open Questions Assessment.
8. Definition of Ready Assessment.
9. Readiness Outcome.
10. Recommendations and Handover to Test Design.
11. Review and Record.

Maintain traceability to the original Azure DevOps User Story and Acceptance Criteria.

### Step 8: Handover to Test Design

Provide the following information to the Test Design Skill:

- User Story ID and baseline revision.
- Acceptance Criteria ready for test design.
- Acceptance Criteria blocked from test design.
- Confirmed requirement clarifications.
- Outstanding questions.
- Dependencies and assumptions.
- Identified testing risks.
- Requirement traceability references.

Only proceed with test design for requirements that are sufficiently ready.

## 6. Azure DevOps Interaction Rules

Azure DevOps is the source of truth for User Stories, Acceptance Criteria, and clarification records.

The Skill must:

- Read the latest available User Story baseline.
- Preserve original requirement content.
- Never modify Acceptance Criteria without authorization.
- Never independently approve requirements or scope changes.
- Never mark Open Questions as Remove.
- Never close Open Questions Tasks.
- Never create duplicate clarification Tasks.
- Follow project authorization requirements before performing any write operation.

When authorization is unavailable, provide proposed changes in the report instead of modifying Azure DevOps.

## 7. Quality Checks

Before completing the analysis, verify:

- [ ] Correct User Story retrieved.
- [ ] User Story approval and scope checked.
- [ ] All Acceptance Criteria reviewed individually.
- [ ] Linked requirements and supporting documents reviewed.
- [ ] Existing Open Questions Task and Discussion entries reviewed.
- [ ] Clarification statuses assessed correctly.
- [ ] Gaps, ambiguities, conflicts, and assumptions documented.
- [ ] Dependencies and risks identified.
- [ ] Definition of Ready assessed.
- [ ] Ready and blocked work clearly separated.
- [ ] Traceability maintained.
- [ ] Requirement Analysis Report completed.

## 8. Expected Outputs

The Skill must produce:

1. Requirement Analysis Report.
2. Acceptance Criteria analysis.
3. Requirement gaps and ambiguity findings.
4. Open Questions assessment.
5. Definition of Ready assessment.
6. Proposed readiness outcome.
7. Handover information for Test Design.

## 9. Completion Criteria

Requirement Analysis is complete when:

- The available requirement baseline has been reviewed.
- Every Acceptance Criterion has been assessed.
- Relevant clarification records have been reviewed.
- Findings and dependencies are documented.
- Readiness has been assessed.
- Blocked and unaffected work are clearly identified.
- The report is saved in the agreed repository location.
- Eligible requirements are ready for handover to Test Design.

Completion of this Skill does not mean that Gate 02 has passed or that the User Story has received formal approval.