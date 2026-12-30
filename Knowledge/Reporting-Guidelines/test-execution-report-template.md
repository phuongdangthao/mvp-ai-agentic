# Test Execution Report

> **Usage:** Copy this template into the relevant execution-run folder and complete it using verified execution results, approved scope, defect records and evidence. Remove instructional notes before publishing. Do not invent or estimate missing values; mark them as `Not available` and explain the limitation.

## 1. Report Information

| Field | Value |
|---|---|
| Project | [Project name] |
| Application / Product | [Application name] |
| Report ID | [Report identifier] |
| Execution Run ID(s) | [RUN-YYYYMMDD-XXX] |
| Report Version | [Version] |
| Reporting Period | [Start date/time – end date/time, timezone] |
| Report Prepared By | [Name / role or automation identity] |
| Report Date | [Date] |
| Source Repository / Commit | [Repository and commit SHA] |
| Test Environment | [Environment] |
| Application Build / Version | [Build or release] |

## 2. Executive Summary

### 2.1 Overall Assessment

[Summarize the testing performed, the main outcome, significant findings and whether the approved exit criteria were met.]

### 2.2 Overall Recommendation

**Proposed decision:** [Approved / Rejected / Conditionally Approved — pending project QC decision]

[Explain the recommendation. Identify any condition, limitation or residual risk that affects it.]

### 2.3 Key Findings

- [Key finding 1]
- [Key finding 2]
- [Key finding 3]

## 3. Test Scope

### 3.1 In Scope

| User Story / Requirement | Feature / Area | Acceptance Criteria | Planned Test Scenarios |
|---|---|---|---|
| [ADO ID and link] | [Feature] | [AC IDs] | [TS IDs / count] |

### 3.2 Out of Scope / Exclusions

| Item | Reason | Approval / Reference | Impact |
|---|---|---|---|
| [Item or `None`] | [Reason] | [Decision reference or N/A] | [Impact] |

### 3.3 Scope Changes

| Change | Affected Requirement / AC | Approval Reference | Testing Impact |
|---|---|---|---|
| [Change or `None`] | [IDs] | [Reference] | [Impact] |

## 4. Test Environment and Configuration

| Item | Value |
|---|---|
| Environment | [QA / UAT / Staging / other] |
| Application URL / Target | [Non-sensitive reference] |
| Build / Release | [Version] |
| Browser / Version | [Browser and version, if applicable] |
| Operating System | [OS / version] |
| Automation Stack | [C#, NUnit, Playwright versions] |
| Test Data | [Dataset or safe reference; no secrets or personal data] |
| Configuration / Feature Flags | [Relevant non-secret settings] |
| Execution Identity | [Identity or service account reference] |

## 5. Test Execution Summary

### 5.1 Results

| Status | Count | Percentage |
|---|---:|---:|
| Passed | [n] | [%] |
| Failed | [n] | [%] |
| Blocked | [n] | [%] |
| Not Run | [n] | [%] |
| **Total in execution scope** | **[n]** | **100%** |

**Calculation rule:** State the denominator used. Unless the approved project reporting convention defines otherwise, calculate each status percentage as `status count / total in-scope test cases × 100`. Counts must reconcile to the total. Do not silently exclude Blocked or Not Run cases.

### 5.2 Execution Details

| Run ID | Start / End Time | Environment / Build | Test Scope | Result Reference |
|---|---|---|---|---|
| [RUN-ID] | [Times and timezone] | [Environment / build] | [Scope] | [Relative path or link] |

### 5.3 Result Notes

[Explain reruns, skipped tests, test data or environment interruptions, and any differences between initial and final outcomes.]

## 6. Test Coverage

Report coverage using explicit denominators and the approved in-scope baseline. Do not treat execution completion as requirement coverage.

### 6.1 Requirement and Scenario Coverage

| Coverage Measure | Covered | Total In Scope | Coverage % | Exclusions / Notes |
|---|---:|---:|---:|---|
| Acceptance Criteria | [n] | [n] | [%] | [Notes] |
| Test Scenarios | [n] | [n] | [%] | [Notes] |
| Test Cases | [n] | [n] | [%] | [Notes] |

**Coverage definition:** Document what qualifies as covered for each measure. List excluded items separately with their rationale and approval reference. Identify any partially covered requirement or scenario.

### 6.2 Coverage Gaps

| User Story / AC / Scenario | Gap | Impact | Disposition / Owner |
|---|---|---|---|
| [ID] | [Gap or `None`] | [Impact] | [Disposition and owner] |

## 7. Defect Summary

### 7.1 Defects by Severity and Status

| Severity | Open | In Progress | Resolved / Closed | Total |
|---|---:|---:|---:|---:|
| Critical | [n] | [n] | [n] | [n] |
| High | [n] | [n] | [n] | [n] |
| Medium | [n] | [n] | [n] | [n] |
| Low | [n] | [n] | [n] | [n] |
| **Total** | **[n]** | **[n]** | **[n]** | **[n]** |

Use the project's configured severity and status values. If the project uses different labels, retain the configured labels and explain any grouping.

### 7.2 Defect Details

| Defect ID / Link | Summary | Severity | Status | Affected Story / AC | Evidence |
|---|---|---|---|---|---|
| [ADO ID / link or `None`] | [Summary] | [Severity] | [Status] | [IDs] | [Evidence path] |

### 7.3 Failure Classification

| Classification | Count | Notes |
|---|---:|---|
| Product issue | [n] | [Notes] |
| Automation issue | [n] | [Notes] |
| Test data issue | [n] | [Notes] |
| Environment / configuration issue | [n] | [Notes] |
| Under investigation | [n] | [Notes] |

A failed test is not automatically a product defect. Link each failure to its investigation, approved defect or documented disposition.

## 8. Failed, Blocked and Not Run Tests

| Test Case ID | Test Scenario ID | Status | Actual Result / Reason | Classification | Defect / Investigation | Evidence |
|---|---|---|---|---|---|---|
| [TC ID] | [TS ID] | [Failed / Blocked / Not Run] | [Observed result or reason] | [Classification] | [Reference] | [Path] |

[If there are no such tests, state `None` and confirm this against the execution results.]

## 9. Risks, Limitations and Outstanding Issues

| ID | Risk / Issue | Impact | Likelihood / Severity | Mitigation / Next Action | Owner | Status |
|---|---|---|---|---|---|---|
| [R-001] | [Description] | [Impact] | [Assessment] | [Action] | [Owner] | [Status] |

Include residual product risks, unresolved defects, exclusions, dependencies, environment limitations and report-data limitations. Record authorized risk acceptance where applicable.

## 10. Exit Criteria Assessment

Use the exit criteria from the approved Test Plan. Do not create new criteria during reporting.

| Exit Criterion | Approved Target / Rule | Actual Result | Assessment (Met / Not Met / Exception Approved) | Evidence / Approval |
|---|---|---|---|---|
| [Criterion] | [Target] | [Actual] | [Assessment] | [Reference] |

### 10.1 Overall Exit Criteria Outcome

[State whether all approved exit criteria are met. Identify any criterion not met and the authorized exception or residual-risk decision, if applicable.]

## 11. Evidence and References

| Evidence / Artifact | Related Run / Test | Repository-Relative Path or Link | Notes |
|---|---|---|---|
| Execution summary | [RUN-ID] | [Path] | [Notes] |
| Machine-readable results | [RUN-ID] | [Path] | [Notes] |
| HTML report | [RUN-ID] | [Path] | [If generated] |
| Screenshot / Trace / Log | [TC ID] | [Path] | [Notes] |
| Gate 02–04 review records | [Phase / artifact version] | [Path or reference] | [Notes] |
| QC escalation / defect approvals | [Story / defect] | [ADO link or path] | [Notes] |

Ensure each referenced artifact is accessible to the intended reviewers. Do not include secrets or sensitive data in evidence.

## 12. Final QC Assessment and Decision

### 12.1 QC Review Summary

[Project QC records the independent assessment of scope, completeness, coverage, defects, risks, exit criteria and evidence.]

### 12.2 Final Decision

**Decision:** [Approved / Rejected / Conditionally Approved]

**Decision rationale:** [Record the reason and any required conditions.]

| Approval Field | Value |
|---|---|
| Project QC Approver | [Name / role] |
| Decision Date / Time | [Date, time and timezone] |
| Decision | [Approved / Rejected / Conditionally Approved] |
| Conditions / Required Actions | [Details or `None`] |
| Residual Risk Acceptance | [Authorized stakeholder and reference, or N/A] |
| Approval Reference | [Record / link] |

Only the assigned project QC may record the Gate 05 QC approval. For `Conditionally Approved`, include the authorized stakeholder's explicit residual-risk acceptance and its reference. The AI-generated recommendation is not an approval.

## 13. Report Completion Checklist

- [ ] Report scope matches the approved Test Plan and requirement baseline.
- [ ] Execution counts reconcile with source results.
- [ ] Status percentages use stated denominators.
- [ ] Acceptance Criteria, Test Scenario and Test Case coverage are traceable.
- [ ] Defects and failure classifications are supported by records.
- [ ] Failed, Blocked and Not Run tests have explanations and references.
- [ ] Risks, exclusions, limitations and exceptions are visible.
- [ ] Exit criteria are assessed against the approved plan.
- [ ] Evidence links are accessible and support the conclusions.
- [ ] Phase 04 AI checklist outcomes and applicable User Story QC dispositions are referenced.
- [ ] Project QC decision and any required stakeholder risk acceptance are recorded.

## Document Control

| Field | Value |
|---|---|
| Template | Test Execution Report |
| Template Version | [Version] |
| Applies to | Phase 05 — Test Reporting & Quality Assessment |
| Related guidance | `qc-workflow.md`, `definition-of-done.md`, `repository-structure.md` |
| Status | Template |
