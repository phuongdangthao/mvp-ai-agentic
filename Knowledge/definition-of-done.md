# Definition of Done

## 1. Purpose

Define the exit conditions for the QC workflow and prevent work from being considered complete until approved scope, evidence, traceability and quality records are complete.

This document applies the completion requirements in `qc-workflow.md` to project-wide and User Story-level work. It distinguishes workflow completion from approval:

- a phase is not complete until its required artifact, review and status records exist;
- Phases 02-04 normally complete through `Passed — AI Checklist`;
- Phase 01 and Gate 05 require explicit project QC approval;
- a User Story escalated in Phases 02-04 requires the assigned User Story QC disposition;
- Gate 05 is the final project-level completion decision.

## 2. Scope and ownership

| Role | Responsibility |
|---|---|
| Product Owner or delegated Requirement Owner | Owns product intent, provides product answers, approves requirement or scope changes through the project requirements process, and closes the User Story Open Questions Task when its closure conditions are met. |
| Project QC | Records applicable Phase 01 testing dispositions; independently approves Phase 01 deliverables and Gate 05; resolves project-level planning, strategy and reporting concerns. |
| QC assigned to the User Story | Records applicable testing dispositions, independently reviews escalated Phase 02-04 testing concerns, and approves required defect drafts. |
| Testing Team | Performs or participates in execution, records evidence and corrects or reports gaps. |
| AI Agent | Produces deliverables, runs the applicable review skill and records exact artifact, checklist and review outcomes. When authorized, it may create or update the single linked Open Questions Task and its questions, but only a human team member may mark a question `Remove`, with the reason retained; the AI Agent cannot close the Task. It does not approve Gate 01 or Gate 05. |

Human approval may not be inferred from a passing AI checklist. Passing checklists prove that the applicable automated review passed for the recorded artifact version; they do not replace required human decisions.

## 3. Completion outcomes

Record one of the following outcomes for the requested unit of work:

| Outcome | Meaning | Permitted next action |
|---|---|---|
| **Done** | Every applicable exit criterion below is satisfied and all required approvals, checklist records and evidence are complete. | Advance to the next phase or close the final deliverable. |
| **Done with approved exception** | Overall workflow completion only: Gate 05 is `Conditionally Approved`, and documented residual risks or exclusions have been accepted by the authorized stakeholder. | Close the workflow with the exception, owner and approved stakeholder disposition recorded. |
| **Not Done** | A required artifact, checklist, approval, open question disposition or evidence item is missing or unresolved. | Pause affected work and record the owner and next action. |

For an incomplete result, record the affected artifact, failed or missing criterion, required correction, responsible owner and target or next review point.

For an individual phase or User Story, use `Done` or `Not Done`; record any approved exception separately with its impact and authorization reference. A User Story may be marked `Done` independently when its applicable work and required dispositions are complete. This does not mean the overall testing workflow or project is Done; overall completion requires Gate 05 to be `Approved` or `Conditionally Approved`.

## 4. Project-wide entry and phase completion

All work must satisfy the approved Definition of Ready for any User Story used as an analysis input. Phase completion must be recorded against the exact deliverable version reviewed.

### Phase 01 - Test Planning and Strategy

Phase 01 is complete only when:

- the Test Strategy and Test Plan are complete or explicitly mark unavailable sections as gaps;
- scope, exclusions, testing levels and testing types are accurate;
- risks, assumptions, dependencies and constraints are visible;
- project Open Questions registers exist beside repository source documents or in the designated wiki documentation folder;
- the review package links the source documents and registers;
- before human review, the AI Agent provides an updated self-review report covering checks performed, findings, limitations and unresolved items;
- the project QC approves the current deliverable version.

The result must be `Approved` and retain approver, decision date/time and review comments.

### Phase 02 - Requirement Analysis and Test Design

Phase 02 is complete only when the exact deliverable version passes the Gate 02 AI review checklist or an escalated concern has been disposed of by the assigned User Story QC:

- every approved User Story Acceptance Criterion has appropriate test coverage or a documented rationale for exclusion;
- Test Cases were drafted from approved requirements using `design-test-cases` and reviewed against the Test Case Standards;
- positive, negative, boundary and relevant edge cases are considered;
- Test Cases are clear, testable and conform to `test-case-standards.md`;
- preconditions, steps and expected results are complete;
- traceability links User Stories and Acceptance Criteria directly to Test Cases;
- requirement gaps and assumptions identify an owner or disposition;
- every question affecting the approved scope is `Resolved` or has a human team member's reasoned `Remove` disposition;
- `New` and `Resolved partially` questions do not remain for affected work;
- `review-test-cases-and-traceability` passed for the exact artifact version; or
- an unresolved concern is escalated and disposed of by the assigned User Story QC in a way that satisfies the affected Gate 02 checklist item and question-status requirement.

For a routine pass, record `Passed — AI Checklist`. For an escalation, record the specific QC disposition and exact artifact version before advancing. A `New` or `Resolved partially` question affecting approved scope must remain unresolved for affected work unless it is subsequently `Resolved` or a human team member records a reasoned `Remove` disposition.

### Phase 03 - Test Automation Development

Phase 03 is complete only when:

- automation scripts implement approved Test Cases designated as suitable for automation and their expected results;
- every approved Test Case identified as suitable for automation is implemented, with `Is Implemented?` set to `Yes`;
- each Test Case not suitable for automation has `Is Automated?` set to `No` and `Is Implemented?` set to `N/A`;
- automation-framework, coding, maintainability and security conventions are followed;
- locators and assertions are reliable and meaningful;
- test data, configuration and secrets are handled safely;
- formatting, build and required smoke validation pass;
- Test Case-to-script mapping is complete;
- `review-test-scripts` passed for the exact artifact version; or
- an escalated concern is resolved through a disposition by the assigned User Story QC.

A Test Case marked `Is Implemented? = In Progress` or `No` does not satisfy Phase 03 completion when that case is designated for automation. Record the outstanding implementation as a gap and keep Phase 03 `Not Done`.

For a routine pass, record `Passed — AI Checklist`. For an escalation, record the QC disposition and artifact version before advancing.

### Phase 04 - Test Execution and Evidence Collection

Execution completion means every approved test was executed or appropriately dispositioned. A failed test does not by itself make Phase 04 incomplete; failures and resulting product risks must still be accurately assessed and reported.

Phase 04 is complete only when:

- environment, build and execution configuration are recorded;
- the approved execution scope is complete or missing tests are accurately identified as Blocked or Not Run;
- each in-scope Blocked or Not Run test has its impact assessed and an appropriate disposition recorded; a documented reason alone does not accept a coverage gap;
- if a Blocked or Not Run test leaves an accepted coverage gap or residual risk, the authorized stakeholder approves that exception before the affected phase or User Story can be marked Done;
- every execution result reflects observed behavior;
- each Failed result is supported by relevant evidence, classified as a product, automation, data or environment issue, and linked to an approved defect or a documented investigation;
- evidence supports each relevant result and is accessible through repository-relative paths or references;
- failures distinguish product defects from automation, data and environment failures;
- result traceability connects Test Case IDs to actual results and evidence;
- `review-test-execution-and-evidence` passed for the exact artifact version, or escalated concerns are resolved through dispositions by the assigned User Story QC;
- every required defect draft has explicit approval from the QC assigned to the linked User Story before an Azure DevOps defect is created;
- no affected Open Question remains `New` or `Resolved partially`; and
- if a User Story Open Questions Task exists, the PO has closed it after the above conditions are met, including resolution of escalated concerns and required defect-draft approvals; the AI Agent has not closed it.

## 5. User Story completion

A User Story is Done only when all applicable work through its involved phases is complete:

- [ ] The approved User Story and Acceptance Criteria are in the test basis.
- [ ] The active requirement or scope change, if any, is approved and recorded.
- [ ] The User Story readiness record is current for the baseline used.
- [ ] Phase 02 Test Case coverage and traceability pass or have a recorded QC escalation disposition.
- [ ] Every approved Test Case suitable for automation is implemented, with `Is Implemented?` set to Yes; each non-automatable case has `Is Automated?` set to No and `Is Implemented?` set to N/A.
- [ ] Phase 04 execution is complete or each Not Run or Blocked test has its reason, affected scope, impact assessment and disposition recorded.
- [ ] Any accepted coverage gap or residual risk caused by a Blocked or Not Run test has authorized stakeholder approval before the User Story is marked Done.
- [ ] Every execution has an actual result, status, tester, date/build and supporting evidence where applicable.
- [ ] Defect drafts are not converted into defects without the assigned QC approval.
- [ ] Open Questions affecting the User Story contain no unresolved `New` or `Resolved partially` entries.
- [ ] Any removed question retains its human reason and audit trail.
- [ ] If an Open Questions Task exists, the PO has closed it after all required answers, dispositions and approvals are complete.
- [ ] The exact artifact versions, review outcomes and required dispositions are linked to the review package.

Automation suitability and implementation status are reusable test-case fields, not proof of execution. In particular:

- `Is Automated?` means the test case is suitable for automation;
- `Is Implemented?` is Yes, In Progress or No only for an automated case;
- set `Is Implemented?` to N/A when `Is Automated?` is No;
- a test case marked `Is Automated? = Yes` must have `Is Implemented? = Yes` to satisfy Phase 03 completion;
- execution status is recorded separately in the execution record.

## 6. Defect and execution records

A defect or execution result is complete only when it contains the applicable information below.

| Record | Required minimum |
|---|---|
| Execution result | Test Case ID or distinct draft reference, status, expected result, actual result, timestamp, tester and environment/build |
| Evidence | Repository-relative path or accessible reference, correctly linked to the test and relevant step |
| Passed result | Actual result matches the approved expected result |
| Failed result | Actual result differs, sufficient evidence exists and the affected requirement and Test Case are linked |
| Blocked result | An identified blocker, impact assessment, disposition and required owner or next action are recorded; any accepted coverage gap or residual risk has authorized stakeholder approval before the affected work is Done |
| Not Run result | Scope, reason, impact assessment and disposition are explicitly recorded; any accepted coverage gap or residual risk has authorized stakeholder approval before the affected work is Done |
| Defect draft | Linked User Story, reproduction steps, impact, severity or priority proposal, evidence and responsible approver |

A defect is not complete until the assigned User Story QC explicitly approves the draft and the Azure DevOps defect, if created, retains the approval reference.

## 7. Change and rework rules

After an approved requirement or scope change:

1. Record the change in Azure DevOps through the project requirements process.
2. Update the requirement baseline and affected Acceptance Criteria.
3. Identify the earliest affected phase.
4. Update the readiness record, deliverables and traceability.
5. Re-run the matching review skill for a Phase 02-04 change.
6. Obtain project QC re-review for a Phase 01 or Phase 05 change.
7. Escalate applicable Phase 02-04 concerns to the assigned User Story QC.

The old status or approval is not reused for a changed artifact. Rework must preserve the audit trail, including:

- previous and new artifact versions;
- failed checks or review comments;
- correction actions and rerun results;
- up to two autonomous correction cycles;
- final AI or human outcome;
- affected requirements and open questions.

After two unsuccessful autonomous correction cycles, or immediately when a concern involves ambiguity, product risk or a scope decision, pause affected work and escalate it to the appropriate owner:

| Concern | Escalation |
|---|---|
| Product behavior, intent or scope ambiguity | PO or delegated Requirement Owner for the product decision; the applicable QC records the testing disposition. |
| Phase 01 planning or strategy | Project QC. |
| Phase 02-04 testing concern | QC assigned to the User Story; route product-intent decisions to the PO or delegated Requirement Owner as well. |
| Phase 05 reporting or sign-off | Project QC. |

Further correction or rework requires an explicit decision from the authorized owner. QC-directed changes follow the applicable workflow review and escalation rules; they do not authorize another autonomous correction cycle.

## 8. Minimum completion record

The completion record must contain:

- unit completed: project, User Story or phase;
- deliverable name and exact version;
- repository or work-item reference;
- User Story ID and requirement revision, when applicable;
- Acceptance Criterion IDs and revisions, where applicable;
- phase and gate identifier;
- review skill ID and version for every Phase 02-04 run;
- check results, evidence and final outcome for every review run;
- initial findings, correction attempts and rerun outcomes;
- Open Questions Task or repository register reference;
- Open Questions status snapshot;
- QC approver identity, role and decision when required;
- approved exception impact and authorization reference, when applicable;
- defect-draft approval records;
- approval or completion date/time;
- AI Agent identity/version and run reference;
- residual risks, exclusions and approved exceptions;
- links to evidence and the final report or next phase package.

## 9. Phase 05 and final sign-off

The overall workflow is Done only after Phase 05 Gate 05 is approved or conditionally approved.

Gate 05 is satisfied only when:

- execution completeness is represented accurately: every approved test was executed or appropriately dispositioned;
- resulting failures, product quality and residual risks are assessed; a failed test does not by itself make execution incomplete;
- coverage and statistics are traceable to the source execution data;
- critical defects and unresolved issues are visible;
- exit criteria are assessed against approved scope;
- exceptions and residual risks are documented;
- evidence supports the report conclusions;
- the project QC records final sign-off;
- residual risk is accepted by the authorized stakeholder when the decision is `Conditionally Approved`.

Possible final decisions follow `qc-workflow.md`:

| Decision | Definition |
|---|---|
| **Approved** | Testing is complete and agreed exit criteria are satisfied. |
| **Rejected** | Additional testing, correction or evidence is required. |
| **Conditionally Approved** | Testing is accepted with documented outstanding risks or exceptions approved by the authorized stakeholder. |

Phase 05 findings that need clarification are report risks or limitations. They must not reopen a closed User Story Open Questions Task.

## 10. Quick completion checklist

- [ ] The work used an approved and traceable requirement baseline.
- [ ] Required phase artifacts exist and match the exact reviewed versions.
- [ ] Applicable Gate 02-04 AI checklists passed or required QC escalations are disposed.
- [ ] Gate 01 and Gate 05 decisions are recorded by the project QC, including authorized stakeholder acceptance of residual risks for conditional approval.
- [ ] Defect drafts have assigned User Story QC approval before defect creation.
- [ ] Execution scope, results and evidence are complete or exceptions are explicit.
- [ ] Open Questions affecting the scope are resolved or reasoned and removed by an authorized human.
- [ ] Changed scope has been approved and earliest affected work has been re-reviewed.
- [ ] Residual risks, exclusions and exceptions have owners and stakeholder approval.
- [ ] The completion record links artifacts, review evidence, approvals and audit trail.

## Document control

| Field | Value |
|---|---|
| Document | Definition of Done |
| Applies to | Completion of phases, User Stories and the final test report |
| Related documents | `qc-workflow.md`, `definition-of-ready.md`, `test-case-standards.md` |
| Status | Proposed |
