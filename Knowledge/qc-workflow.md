# QC Workflow for AI-Assisted Testing

A QC-governed operating model using GitHub Copilot Agent, Azure DevOps and Playwright with C#

| **DOCUMENT PURPOSE** | **CORE PRINCIPLE** |
| :- | :- |
| Define an end-to-end workflow for AI-assisted test planning, test design, automation development, execution and reporting. | Requirements, including User Stories in Azure DevOps, are approved inputs. AI performs the work and bounded checklist reviews for Phases 02–04; the project-assigned QC approves project-wide Phases 01 and 05 and the User Story QC handles Phase 02–04 escalations and required approvals. |

## Contents

- [Executive summary](#executive-summary)
- [1. Objectives and design principles](#1-objectives-and-design-principles)
- [2. End-to-end workflow](#2-end-to-end-workflow)
- [3. Detailed phase definitions](#3-detailed-phase-definitions)
- [4. Roles and responsibilities](#4-roles-and-responsibilities)
- [5. Proposed Copilot Agent structure](#5-proposed-copilot-agent-structure)
- [6. QC approval gate and workflow status model](#6-qc-approval-gate-and-workflow-status-model)
- [7. Recommended technical architecture](#7-recommended-technical-architecture)
- [8. Implementation roadmap](#8-implementation-roadmap)
- [9. Success measures for the pilot](#9-success-measures-for-the-pilot)
- [10. Key governance and safety controls](#10-key-governance-and-safety-controls)
- [11. Recommended first deliverable](#11-recommended-first-deliverable)
- [Document control](#document-control)

## Executive summary

This proposal establishes a controlled testing lifecycle in which GitHub Copilot Agents support the Testing team across five phases. Approved requirements, including User Stories and Acceptance Criteria maintained in Azure DevOps, are controlled inputs to the workflow. Each phase has defined inputs and AI activities. Phases 01 and 05 require mandatory human QC approval; Phases 02–04 use the Agent to run bounded AI checklist reviews, with correction cycles and QC escalation only for unresolved concerns or decisions requiring human judgment.

**Operating principle:** AI performs the testing activities and AI checklist reviews for Phases 02–04. The QC assigned to the project approves project-wide Phase 01 planning documents and the consolidated Phase 05 final report. The QC assigned to a User Story handles escalations and required dispositions for that story's Phases 02–04.

**Operating model:** The AI Development Enabler establishes and maintains the reusable AI capability, standards, integrations and support described by this workflow. The Enabler enables the Testing team and does not replace QC as the approver or assume ownership of product requirements and risk decisions.

## 1. Objectives and design principles

- Standardize how AI is used throughout the testing lifecycle.
- Use approved requirements and artifacts as controlled inputs to downstream phases.
- Maintain traceability from approved project requirements and User Stories in the agreed work-item source to Test Cases, automation scripts, execution results and evidence.
- Work from approved requirements, including User Stories and Acceptance Criteria in Azure DevOps; the AI Agent does not create or modify product requirements or decide product scope.
- Require explicit human QC decisions at Gates 01 and 05 and for escalated Phases 02–04 items.
- Run the existing Phase 02, 03 and 04 approval criteria as AI review checklists without routine QC approval when every check passes.
- Keep human accountability for quality decisions, risk acceptance and final testing sign-off.
- Make AI outputs reviewable, versioned and reproducible wherever practical.

## 2. End-to-end workflow

### Clarification requests

- **Where to record:** In Phase 01, record questions in an `Open Questions` register beside each repository source document; for wiki sources, use the designated project documentation folder. From Phase 02 onward, when a question first arises, read the running User Story and create one linked **Open Questions** Task if none exists; otherwise add the question to the existing Task. Add all questions for that story to this Task; do not create another Open Questions Task for it. The register and Task track questions only; they do not change requirements or scope.
- **What to record:** For each question, capture its ID and status, source and revision/location, question and impact, dates and responders, PO answer, QC disposition, and affected deliverable/version. In Azure DevOps, keep each question in a separate Task Discussion entry.
- **Who decides:** The PO (or explicitly delegated Requirement Owner) confirms product intent, priority, and scope decisions. The QC assigned to the project records Phase 01 testing dispositions; from Phase 02 onward, the QC assigned to the User Story records them. A PO answer does not approve testing work or a QC gate; QC disposition does not change product scope.
- **Question status:** `New` means awaiting an answer; `Resolved partially` means more information or QC disposition is needed; `Resolved` means the product answer and QC testing disposition are recorded; `Remove` means a human team member has withdrawn the question as duplicate, invalid, or no longer applicable and recorded the reason. For Phase 01, the project-assigned QC may mark `Remove`; from Phase 02 onward, any human team member working on the User Story may do so. The AI Agent cannot mark `Remove`. The parent Azure DevOps Task starts in its `New` work-item state, separate from question statuses.
- **Pause and resume:** Pause affected work while awaiting the product answer or QC disposition; unrelated work may continue. Do not infer approval. Once both decisions are recorded, update the affected artifact/version and rerun the matching Phase 02–04 review skill. Routine QC review is not required unless the skill escalates.
- **Close and retain:** Keep the User Story's Task open through Phase 04. After Phase 04 passes its AI checklist or escalated concerns are resolved, the PO closes it only when no question is `New` or `Resolved partially` and any scope changes follow the approved process. Retain Phase 01 registers and their audit trail. Never create another Open Questions Task for the same User Story. Phase 05 findings that need clarification are recorded as report risks or limitations; do not reopen the Task.

### Work item ownership and testing scope

- Approved requirements, including User Stories and Acceptance Criteria, are maintained in Azure DevOps before they enter this testing workflow.
- The Testing Team and AI Agent consume approved, in-scope User Stories and Acceptance Criteria from Azure DevOps. They do not create or modify product requirements.
- Testing covers only approved, in-scope requirements. Non-functional testing is included only when it is explicitly in scope; record exclusions and raise unclear scope with QC.

### Scope changes

- A change to an approved requirement must be recorded in Azure DevOps and approved through the project’s requirements process before work proceeds against the changed scope.
- A deferred scope decision is a requirement change. It must be recorded in Azure DevOps and approved by the PO (or explicitly delegated Requirement Owner) through the project requirements process. The QC assigned to the User Story records the testing impact and disposition before the Open Questions Task can be closed.
- The Open Questions Task may reference the requirement-change work item, but it does not itself approve a scope change or a residual product risk.
- For a User Story change, the QC assigned to that story assesses the impact and identifies the earliest affected phase. For a project-wide scope or planning change, the QC assigned to the project does this assessment.
- The AI Agent resumes from the earliest affected phase and updates the affected deliverables.
- For a Phase 02–04 change, the Agent reruns the matching AI review skill. It advances when the checklist passes and escalates only for ambiguity, product risk, scope decisions or unresolved concerns after two correction cycles.
- For a Phase 01 or Phase 05 change, the assigned project QC re-reviews the current deliverable and records approval before progression.

### AI self-review before human review

- Before every mandatory Gate 01 or Gate 05 human review, or every Phase 02–04 QC escalation, the AI Agent reviews the deliverable and provides a review report covering checks performed, findings, limitations and unresolved items.
- **Round 1** means the initial AI-generated draft. The AI Agent includes its review report with the Round 1 submission and updates the report with each resubmission.
- The report supports QC's independent review and does not replace QC assessment or approval.

### Agentic review for Phases 02–04

- Use the corresponding named review skill against the existing phase checklist:
  - Phase 02: **Review Test Cases and Traceability** (`review-test-cases-and-traceability`) uses the Gate 02 AI review checklist.
  - Phase 03: **Review Test Scripts** (`review-test-scripts`) uses the Gate 03 AI review checklist.
  - Phase 04: **Review Test Execution and Evidence** (`review-test-execution-and-evidence`) uses the Gate 04 AI review checklist.
- The corresponding phase Agent invokes the skill after producing or updating its artifact. For Phase 02, `design-test-cases` first creates Test Case drafts; then `review-test-cases-and-traceability` reviews those drafts using the Gate 02 criteria and applicable case-level items in `test-case-review-checklist.md`.
- The Agent records the checklist version, artifact version, each check's result, supporting evidence, findings and final outcome.
- If every checklist item passes, the Agent records `Passed — AI Checklist` and advances the artifact to the next approved phase without routine QC review.
- If one or more items fail, the Agent makes corrections and reruns the checklist. **Correction cycle 1** is the first correction and rerun; **correction cycle 2** is the second correction and rerun. No third correction cycle is permitted.
- A new concern that appears during a rerun changes the artifact version but does not reset or extend the two-cycle limit for the affected concern.
- A concern that remains after two correction cycles, or any item involving ambiguity, product risk or a scope decision, pauses affected work and escalates to the QC assigned to the User Story.
- Escalation records the artifact and checklist versions, failed checks, evidence, corrections tried, unresolved question and impact. Unaffected work may continue.
- The assigned QC may approve the specific concern/disposition, request further correction, or require rework; the record captures the decision and artifact version.

### Phase 01 — Test Planning & Strategy

- Analyze project documents; prepare Test Strategy, Test Plan and risk assessment.

**Gate 01: The QC assigned to the project reviews and approves the Test Strategy, Test Plan, testing scope and project-level risks.**

### Phase 02 — Requirement Analysis & Test Design

- Invoke the Phase 02 **Design Test Cases** skill (`design-test-cases`) using approved, in-scope User Stories, Acceptance Criteria and relevant resolved answers in the linked Open Questions Task. It designs reusable Test Case drafts according to [Test Case Standards](test-case-standards.md) and maintains requirement traceability.

**Gate 02:** After design, the Test Design Agent invokes **Review Test Cases and Traceability** (`review-test-cases-and-traceability`) against the Gate 02 criteria and the applicable case-level review items in [Test Case Review Checklist](test-case-review-checklist.md). Record results against the exact draft versions. After a passing review and any resolved escalation, create or update the Azure DevOps Test Case work items and verify their assigned IDs, relationships and steps. A passing checklist advances the story without routine QC approval. The assigned QC reviews only escalated concerns or dispositions.

The Gate 02 criteria and [Test Case Review Checklist](test-case-review-checklist.md) are review instruments for the reusable Test Cases required by `test-case-standards.md`; they are not test artifacts or substitutes for the cases.

### Phase 03 — Test Automation Development

- Implement Playwright + C# scripts, reusable components and test data; build and validate.

**Gate 03:** The Automation Agent invokes **Review Test Scripts** (`review-test-scripts`) against the Gate 03 criteria checklist. A passing checklist advances the story without routine QC approval. The assigned QC reviews only escalated concerns or dispositions.

### Phase 04 — Test Execution & Evidence

- Execute approved scripts; capture results, screenshots, logs and traces; analyze failures.

**Gate 04:** The Execution Agent invokes **Review Test Execution and Evidence** (`review-test-execution-and-evidence`) against the Gate 04 criteria checklist. A passing checklist advances the story without routine QC approval. The assigned QC reviews escalated concerns and explicitly approves defect drafts before the Agent creates them in Azure DevOps.

### Phase 05 — Test Reporting & Quality Assessment

- Consolidate coverage, results, defects and risks into the final report.

**Gate 05: The QC assigned to the project reviews and approves the consolidated final quality assessment and Test Execution Report. The report uses the Phase 04 AI checklist results and evidence, plus the dispositions for any User Story escalations.**

## 3. Detailed phase definitions

### Phase 01 — Test Planning & Strategy

#### Inputs

- Business Requirement Document (BRD), Software Requirement Specification (SRS), technical design and architecture documents available in the current repository and Azure DevOps project wiki.
- Project scope, constraints, dependencies and non-functional requirements.
- The [Test Strategy template](Planning-Guidelines/test-strategy-template.md), or the approved project-specific replacement.
- The [Test Plan template](Planning-Guidelines/test-plan-template.md), or the approved project-specific replacement.

#### AI Agent activities

1. Read and analyze the supplied project documents in the current repository and Azure DevOps project wiki.
2. Identify application modules, key functionality and testing considerations.
3. Define testing scope (in scope / out of scope), test levels and test types.
4. Identify risks, assumptions, dependencies and mitigation options.
5. Prepare the Test Strategy by completing the provided template and following its sections and structure; flag any section that cannot be completed from available information.
6. Prepare the Test Plan by completing the provided template and following its sections and structure; flag any section that cannot be completed from available information.
7. Record questions arising from each source document in an `Open Questions` document alongside that document in the repository, using the clarification-request fields and statuses defined above. For wiki sources without a corresponding repository folder, use the project's designated documentation folder. Do not modify the source document.
8. Run completeness and consistency checks and list unresolved questions.

#### Expected outputs

| **Deliverable** | **Contents** |
| :- | :- |
| Test Strategy | Completed Markdown template covering the overall testing approach, levels, types, tools, standards and quality principles. |
| Test Plan | Completed Markdown template covering scope, resources, schedule, environments, responsibilities, entry/exit criteria and dependencies. |
| Risk Assessment | Testing risks, impact, likelihood and proposed mitigations. |
| Requirement / Module Analysis | Identified modules, functionality and relevant requirement sources. |
| Open Questions registers | Questions identified in repository documents and Azure DevOps wiki pages, saved alongside the source documents or in the designated documentation folder, with status, context, impact, answer/responder details and QC disposition. |

#### Gate 01 — QC approval criteria

- Scope and exclusions are accurate and agreed.
- Appropriate testing levels and types are covered.
- Risks, dependencies, assumptions and constraints are visible.
- The plan is feasible and aligned with project objectives.
- Open questions are clearly identified rather than silently assumed.
- Open Questions registers are available beside the relevant repository source documents or in the designated documentation folder for wiki sources, and linked from the review package.

### Phase 02 — Requirement Analysis & Test Design

#### Inputs

- Approved Test Strategy and Test Plan.
- Approved User Stories, descriptions, Acceptance Criteria and linked requirements supplied in the agreed work-item source (for example, Azure DevOps).
- The running User Story's linked Open Questions Task, including all Discussion entries and its current status, if present.
- Relevant designs, API specifications and dependency information.

#### AI Agent activities

1. Retrieve the approved User Stories and related work items from the agreed source; confirm they are in scope and do not create or modify the source User Stories or Acceptance Criteria.
2. Read the running User Story and retrieve its linked Open Questions Task, if present, before analysis.
3. Review existing questions and answers in the Task Discussion, apply accepted dispositions and avoid reopening or duplicating resolved questions.
4. Analyze each User Story and its Acceptance Criteria together with the retrieved open-question context.
5. Identify positive, negative, boundary and exception scenarios.
6. Flag missing, ambiguous, conflicting or non-testable Acceptance Criteria.
7. Invoke `design-test-cases` to design reusable Test Case drafts using the fields, naming, data, coverage and traceability rules in [Test Case Standards](test-case-standards.md). Use each User Story's Acceptance Criteria and relevant resolved Open Questions answers as the test basis.
8. Ensure cases cover applicable positive, negative, boundary and exception conditions; record preconditions, steps and observable expected results.
9. Check for duplicate cases, coverage gaps, unclear expected results and unresolved requirement dependencies. Do not finalize cases for blocked requirements.
10. Invoke `review-test-cases-and-traceability` against the Gate 02 AI review criteria and applicable case-level review items in [Test Case Review Checklist](test-case-review-checklist.md); record results for the exact draft versions.
11. After a passing review and any resolved escalation, create or update Azure DevOps Test Case work items, verify their relationships and steps, and record system-assigned IDs against the draft references.

#### Expected outputs

| **Deliverable** | **Contents** |
| :- | :- |
| Test Cases | Reviewed reusable Test Case drafts, then verified Azure DevOps definitions using configured fields and relationships; preserve the draft-reference-to-system-ID mapping. Follow [Test Case Standards](test-case-standards.md). |
| Requirement Traceability | Mapping between User Stories, Acceptance Criteria, relevant resolved Open Questions answers, and Test Cases, using configured relationships or explicit references. |
| Requirement Gap Report | Missing, ambiguous, conflicting or non-testable requirements. |

#### Gate 02 — AI review checklist

**Review skill:** Review Test Cases and Traceability (`review-test-cases-and-traceability`)

- Every Acceptance Criterion has appropriate test coverage or a documented rationale for exclusion.
- Every question is `Resolved` or has a human team member's reasoned `Remove` disposition. `Resolved partially` and unanswered questions do not satisfy this gate.
- Requirement gaps and assumptions are visible and have an owner or disposition.
- Positive, negative, boundary and relevant edge cases are considered.
- Preconditions, steps and expected results are clear and testable.
- Each Test Case follows `test-case-standards.md`, has a distinct draft reference until assigned an ID, and has traceability to its source User Story and Acceptance Criteria.
- Coverage mapping identifies Acceptance Criteria without a Test Case or records a reasoned exclusion.

**Outcome:** If all items pass, record `Passed — AI Checklist` and advance. Correct and rerun failed items for up to two cycles. Immediately escalate ambiguity, product risk or scope decisions; otherwise escalate unresolved failed items after two cycles.

### Phase 03 — Test Automation Development

#### Inputs

- AI-checklist-passed Test Cases. If Phase 02 was escalated, use only the corrected case version and recorded QC disposition.
- Existing automation framework, repository structure and coding standards.
- Environment configuration, test data requirements and secrets-handling rules.

#### AI Agent activities

1. Inspect the existing framework before creating or changing code.
2. Identify reusable page objects, actions, fixtures, helpers and conventions.
3. Design the automation approach and map each automated test to its Test Case ID or distinct draft reference.
4. Implement Playwright automation using C# and the agreed test framework (for example, NUnit).
5. Implement reliable locators, assertions, waits, setup and teardown.
6. Prepare or reference test data and configuration safely.
7. Run formatting, build, compile and appropriate smoke validation.
8. Review the code for maintainability, duplication, reliability and security concerns.
9. Invoke `review-test-scripts` against the Gate 03 AI review checklist and record the exact result for the artifact version.

#### Expected outputs

| **Deliverable** | **Contents** |
| :- | :- |
| Automation Scripts | Playwright + C# test code implementing approved Test Cases. |
| Reusable Components | Page objects, actions, fixtures, helpers and assertions. |
| Test Data / Configuration | Documented data requirements and safe environment configuration. |
| Automation Mapping | Test Case ID or distinct draft reference mapped to automated test name or ID. |
| Code Review / Validation Report | Build and validation results, identified issues and limitations. |

#### Gate 03 — AI review checklist

**Review skill:** Review Test Scripts (`review-test-scripts`)

- The implementation matches the approved Test Case steps and expected result.
- Locators and assertions are reliable and meaningful.
- Reusable components follow the agreed framework and coding standards.
- Test data, configuration and secrets are handled safely.
- The solution builds and passes the required initial validation.
- The mapping between Test Cases and automated tests is complete.

**Outcome:** If all items pass, record `Passed — AI Checklist` and advance. Correct and rerun failed items for up to two cycles. Immediately escalate ambiguity, product risk or scope decisions; otherwise escalate unresolved failed items after two cycles.

### Phase 04 — Test Execution & Evidence Collection

#### Inputs

- AI-checklist-passed automation scripts and Test Cases. If Phase 03 was escalated, use only the User Story QC-dispositioned corrected automation version.
- Available test environment, test accounts and approved test data.
- Execution configuration and environment readiness criteria.

#### AI Agent activities

1. Check environment readiness and record relevant environment/build information.
2. Execute the approved test suite using the agreed configuration.
3. Capture execution logs and screenshots at defined checkpoints and on failures.
4. Collect Playwright traces and other diagnostics where appropriate.
5. Compare actual results with expected results and assign execution statuses.
6. Analyze failures and distinguish potential product defects from script, data or environment issues.
7. Prepare defect drafts with reproduction steps, impact and supporting evidence, linked to the relevant User Story.
8. When required by the project, ask the PO to review the defect draft for product impact and priority; submit each defect draft to the QC assigned to that User Story for approval, and create the defect in Azure DevOps only after that QC approves it.
9. Invoke `review-test-execution-and-evidence` against the Gate 04 AI review checklist and record the exact result for the artifact version.

#### Expected outputs

| **Deliverable** | **Contents** |
| :- | :- |
| Execution Report | Test Case ID or distinct draft reference, status, expected result, actual result, timestamp and environment/build. |
| Screenshots | Visual evidence linked to the relevant test and step. |
| Execution Logs | Diagnostic logs and error details. |
| Playwright Traces | Browser actions and diagnostic information for investigation. |
| Defect / Bug Drafts | Potential issue, linked User Story, reproduction steps, impact and supporting evidence. Submit to the QC assigned to the User Story for approval; create in Azure DevOps only after approval. |
| Result Mapping | Test Case ID or distinct draft reference linked to its execution result and evidence locations. |

#### Recommended execution statuses

| **Status** | **Definition** |
| :- | :- |
| Passed | Actual result meets the approved expected result. |
| Failed | Actual result does not meet the approved expected result, with sufficient evidence. |
| Blocked | Execution cannot proceed because of an identified blocker. |
| Not Run | The test was not executed in this cycle. |

#### Gate 04 — AI review checklist

**Review skill:** Review Test Execution and Evidence (`review-test-execution-and-evidence`)

- Execution scope and completeness are clear, including tests not run.
- Results accurately reflect observed behavior.
- Failures have relevant logs, screenshots or traces where applicable.
- Potential product defects are distinguished from automation, data and environment failures.
- If an Open Questions Task exists for the User Story, it has no `New` or `Resolved partially` questions.
- Evidence is accessible, correctly linked and sufficient for review.

**Human prerequisite:** Each defect draft must be reviewed and explicitly approved by the QC assigned to the linked User Story before the Agent creates the defect in Azure DevOps. Defect-draft approval is separate from the AI checklist and does not change the two-cycle limit.

**Outcome:** Phase 04 advances only when the AI checklist passes **and** every required defect draft has the assigned QC's explicit approval. Record `Passed — AI Checklist` and the defect-approval record, then advance. Correct and rerun failed checklist items for up to two cycles. Immediately escalate ambiguity, product risk or scope decisions; otherwise escalate unresolved failed items after two cycles.

After the AI checklist passes and all required defect-draft approvals are complete, the PO closes the User Story's Open Questions Task, if one exists.

### Phase 05 — Test Reporting & Quality Assessment

#### Inputs

- AI-checklist-reviewed execution results and evidence.
- Defect information and outstanding issue status.
- Approved Test Plan, Test Strategy, coverage information and exit criteria.

#### AI Agent activities

- Consolidate execution results across the approved scope.
- Calculate execution statistics and requirement/Test Case coverage using defined denominators.
- Summarize passed, failed, blocked and not-run tests.
- Summarize defects by severity, status and affected functionality.
- Identify residual risks, exclusions and outstanding dependencies.
- Record new clarification findings as report risks or limitations; do not reopen the User Story's closed Open Questions Task.
- Assess results against the approved exit criteria.
- Generate the final Test Execution Report using the reusable [Test Execution Report template](Reporting-Guidelines/test-execution-report-template.md).
- Complete the report from verified execution data and approved project records; do not invent missing results, coverage values, defect details or approvals. State unavailable information and its impact.
- Save the completed report in the relevant `TestResults/ExecutionRuns/RUN-ID/` folder, following `repository-structure.md`.
- Submit the report and its AI self-review findings to the QC assigned to the project for Gate 05 review.

#### Expected outputs

- Test Execution Summary and coverage report.
- Defect summary and outstanding issue list.
- Evidence index or repository links.
- Outstanding risks, exclusions and exit-criteria assessment.
- Completed Test Execution Report based on `Reporting-Guidelines/test-execution-report-template.md`, stored with the relevant execution run.

#### Gate 05 — QC final sign-off

- Testing scope and execution completeness are accurately represented.
- Coverage and statistics are traceable to source data.
- Critical defects and unresolved issues are visible.
- Exit criteria are assessed and exceptions are documented.
- Evidence supports the report conclusions.
- Any residual risk is accepted by the authorized stakeholder.

#### Possible final decisions

| **Decision** | **Meaning** |
| :- | :- |
| Approved | Testing is complete and the agreed exit criteria are satisfied. |
| Rejected | Additional testing, correction or evidence is required. |
| Conditionally Approved | Testing is accepted with documented outstanding risks or exceptions approved by the authorized stakeholder. |

## 4. Roles and responsibilities

| **Role** | **Primary responsibility** | **Owner** |
| :- | :- | :- |
| QC | All QCs belong to the project. The project-level QC assignment approves project-wide Phase 01 documents and the consolidated Phase 05 final report. The QC assigned to each User Story handles escalations from that story's AI checklist reviews, records dispositions and approves defect drafts. | QC assigned to the project; QC assigned to each User Story |
| Product Owner (PO) | Owns product intent and priority; creates and maintains User Stories and Acceptance Criteria in Azure DevOps; answers product questions; decides product scope, value and priority, including prioritization when quality findings compete; approves requirement or scope changes through the project requirements process; reviews defect drafts for product impact when required; closes each User Story's Open Questions Task after Phase 04 is complete and all required defect approvals are recorded, but only when no question is `New` or `Resolved partially` and any scope changes follow the approved process. | As defined by the project |
| AI Development Enabler | Owns shared AI capability operations: reusable agents and standards, integration configuration, routine access and support, readiness reviews, versioning, measurement and continuous improvement. | As defined by the organization |
| Requirement Owner | Maintains approved User Stories and Acceptance Criteria in Azure DevOps and manages requirement changes through the approved requirements process when this role is delegated separately from the PO. | As defined by the project |
| Performer | Analyzes requirements, creates artifacts, implements automation, executes tests and prepares reports. | GitHub Copilot Agents |
| Assessor | Performs independent human review when required: project-wide Gates 01 and 05 or an escalation from a Phase 02–04 AI checklist. | QC assigned to the project for Phases 01 and 05; QC assigned to each User Story for escalations |
| Tools / Systems | Provide work-item access, source control, development, execution and evidence storage. | Azure DevOps, GitHub, VS Code, .NET and Playwright |

### AI Development Enabler responsibilities and boundaries

The AI Development Enabler owns the capability that makes the workflow usable and repeatable:

- Maintain shared Copilot instructions, agent definitions, reusable prompts, templates, coding standards and handoff contracts.
- Review shared agents, instructions, templates, integrations and tooling for reliability, security, maintainability and documented limitations; record a versioned readiness decision before release or material change.
- Configure and document authorized integrations and least-privilege access patterns. The Enabler owns integration configuration and documents the service owner; the designated platform/security owner controls credentials and secret storage.
- Handle routine access requests, onboarding, examples, tool support and troubleshooting for the Testing team and QC users.
- Maintain the automation framework, development tooling, evidence conventions and reference implementations.
- Define pilot baselines and success measures; collect adoption, support, reliability and QC feedback; review results at the end of each pilot iteration and monthly during regular use.
- Propose and record improvements, including rationale, owner and affected assets. The Enabler may release routine fixes within approved standards; changes to approval rules, access policy or testing standards require the designated project governance owner's approval. Changes affecting QC gates also require QC approval.
- Maintain release versions, change history and retirement plans for shared agents and assets. For material changes or retirement, check dependencies, notify affected teams and provide upgrade or replacement guidance; obtain project-owner approval for retirement when active teams depend on the asset.
- Escalate security, privacy or compliance concerns to the designated security/compliance owner; escalate blocked access or support issues to the project lead; escalate material integration changes or service outages to the project/technical owner.
- When a shared asset changes during active testing, identify potentially affected work and rerun the matching Phase 02–04 skill. Notify QC only when the rerun escalates or a Gate 01/05 deliverable is affected.

The Enabler does not:

- Approve any QC gate or act as the QC approver for a User Story.
- Create or modify approved requirements or Acceptance Criteria.
- Decide product scope or accept residual product risk.
- Create or close defects unless explicitly authorized as a separate project role and with the required QC approval workflow.
- Substitute Enabler review for the independent review of the QC assigned to the relevant User Story.
- Accept security, privacy, compliance or product risk on behalf of the designated authority.

**Readiness and QC approval boundary:** The Enabler's readiness review covers shared capability quality and release readiness. It does not approve a testing deliverable or satisfy a QC gate. Phases 02–04 advance through passing AI checklist reviews; the QC assigned to the User Story reviews only escalations and required approvals such as defect drafts. If a shared asset change may affect active work, the Enabler identifies it and the Agent reruns the matching skill.

**Escalation ownership:** The Enabler handles routine access and support, maintains integrations and shared agents, and routes issues beyond its authority to the designated project lead, project/technical owner or security/compliance owner. Product decisions remain with the PO and requirement process; testing gate decisions remain with QC.

### QC approval ownership

**Product decision ownership:** The PO (or explicitly delegated Requirement Owner) provides the product answer and approves product requirement or scope changes through the project requirements process. The QC assigned to the project records the testing disposition for Phase 01 questions and approves the project-wide strategy, plan and risks; the project-assigned QC also approves the consolidated Phase 05 report. For each User Story, the QC assigned to that story records testing dispositions for escalations and approves defect drafts. Passing Phase 02–04 AI checklists advance without routine QC approval. The PO's answer alone does not approve testing work or a deliverable.

**Residual product risk:** The authorized stakeholder accepts residual product risk. The PO may do so only when the project explicitly assigns that authority to the PO; PO ownership of product intent does not by itself grant risk-acceptance authority.

| **Phase / deliverable** | **Approver** |
| :- | :- |
| Phase 01: Test Strategy, Test Plan and project-level Risk Assessment | QC assigned to the project |
| Phase 02: Test Cases and requirement traceability | `review-test-cases-and-traceability`; QC assigned to the User Story only for escalation or recorded disposition |
| Phase 03: Automation scripts, components and Test Case mapping | `review-test-scripts`; QC assigned to the User Story only for escalation or recorded disposition |
| Phase 04: Execution results and evidence | `review-test-execution-and-evidence`; QC assigned to the User Story only for escalation or defect-draft approval |
| Defect / Bug draft, before creation in Azure DevOps | QC assigned to the linked User Story |
| Phase 05: Consolidated Final Test Execution Report and sign-off | QC assigned to the project for project-wide Phases 01 and 05 |

**Approval control:** An AI Agent may perform self-checks and report its validation results, but it must not act as the QC approver or approve its own deliverables.

**Multi-User-Story gate control:** Gate 01 and Gate 05 are project-wide and are approved by the QC assigned to the project; Gate 05 does not require separate final-report approval from every User Story QC. Phases 02–04 normally advance through passing AI checklists. A QC assigned to a User Story handles only escalations and required defect-draft approvals for that story. A QC may cover multiple User Stories when those assignments are recorded.

## 5. Proposed Copilot Agent structure

Use a main Testing Orchestrator Agent to coordinate specialized Agents. Start with clear responsibilities and handoff contracts. For Phases 02–04, the orchestrator unlocks the next phase after a passing AI checklist record exists and, for Phase 04, all required defect-draft approvals are complete. Affected work is paused when that review escalates to QC.

| **Agent** | **Responsibility** | **Typical handoff** |
| :- | :- | :- |
| Testing Orchestrator | Coordinates phases, checks prerequisites, tracks status and routes work for review. | Phase status, approved artifact references and next action. |
| Test Planning Agent | Analyzes project documents and drafts strategy, plan and risk assessment. | Draft strategy, plan, assumptions and open questions. |
| Test Design Agent | Invokes `design-test-cases` on approved, in-scope User Stories, then invokes `review-test-cases-and-traceability` against the Gate 02 criteria and `test-case-review-checklist.md`. | Reviewed Test Cases, requirement coverage mapping, requirement gaps and Gate 02 review record. |
| Automation Agent | Implements and validates Playwright + C# automation, and invokes `review-test-scripts` against the Gate 03 checklist. | Code changes, test mapping, build/validation results and Gate 03 review record. |
| Execution Agent | Runs approved tests, collects evidence and failure diagnostics, and invokes `review-test-execution-and-evidence` against the Gate 04 checklist. | Execution results, evidence index, defect drafts and Gate 04 review record submitted to the QC assigned to the User Story when escalated or required. |
| Reporting Agent | Consolidates results, coverage, defects and risks into a report. | Final report and exit-criteria assessment. |

These are logical responsibilities. They can be implemented as separate GitHub Copilot custom agents, with documented handoffs and shared project instructions.

The AI Development Enabler maintains these shared implementation assets, proposes changes to standards and support patterns, and provides the team with versioned agent definitions. Routine fixes within approved standards may be released by the Enabler; material changes follow the project governance and QC approval controls defined above. The Enabler's maintenance or readiness review of an agent does not constitute QC approval of any testing deliverable produced by that agent.

## 6. QC approval gate and workflow status model

| **Status** | **Meaning** | **Allowed next action** |
| :- | :- | :- |
| Not Started | Phase has not begun. | Start phase when prerequisites are met. |
| In Progress | AI is working on the phase. | Complete work and run self-checks. |
| AI Checklist Running | AI is evaluating the exact artifact version against the phase checklist. | Complete up to two correction cycles. |
| Passed — AI Checklist | Every checklist item passed. For Phase 04, all required defect-draft approvals must also be complete. | Advance without routine QC approval; retain the checklist and any required defect-approval record. |
| Escalated to QC | AI found an unresolved concern after two cycles or an immediate escalation trigger. | Pause affected work until the assigned QC disposition is recorded. |
| Pending QC Review | AI has submitted a deliverable or escalation to the assigned QC: project-level QC for Phase 01 or 05, or User Story QC for a Phase 02–04 escalation. | Wait for that assigned QC's decision; do not advance affected work. |
| Rework Required | QC rejected the deliverable and supplied feedback. | Revise and resubmit for review. |
| Waiting for QC Clarification | AI needs missing product information or a QC disposition; the Phase 01 repository register or Phase 02–04 Azure DevOps Open Questions Task remains open. | Pause affected work until the product answer and QC disposition are recorded. Then rerun the matching AI checklist; routine QC review is required only if it escalates. |
| Approved | QC approved the deliverable/version. | Unlock the next phase if all prerequisites are met. |
| Completed | Phase is closed and its approved outputs are recorded. | Retain artifacts and audit information. |

### Open Questions question statuses

| **Status** | **Meaning** | **Required next action** |
| :- | :- | :- |
| New | The question is recorded and awaiting an answer or disposition. For Phase 02 onward, the single Open Questions Task for the User Story starts in its New work-item state and stays open through Phase 04. | Keep affected work waiting or continue only unaffected work. |
| Resolved partially | An answer is recorded, but more information or a final QC disposition is required. | Obtain the remaining information and responsible QC disposition. |
| Resolved | The answer is complete and the responsible QC approved the final disposition: QC assigned to the project for Phase 01, or QC assigned to the User Story from Phase 02 onward. | Resume affected work and rerun the matching skill or, for Gate 01/05, obtain the required human review. |
| Remove | A human team member working on the User Story withdraws the question as duplicate, invalid or no longer applicable and records the reason. For Phase 01, the project-assigned QC may mark Remove. The AI Agent may not mark Remove. | Exclude it from active work; retain the reason for audit. |

### Minimum approval record

- Phase and gate identifier.
- Deliverable name, version and repository or file reference.
- For every Phase 02–04 AI run, record the review skill ID and version, artifact version, check results, evidence, corrections and final outcome.
- Maintain separate human disposition fields for escalations or defect-draft approvals: approver, decision, date/time and artifact version.
- Phase 01 Open Questions register path and source-document revision, where applicable.
- Azure DevOps User Story ID and requirement revision for every covered User Story, where applicable; for project-wide Phase 01 deliverables, record the relevant project source documents and revisions.
- Acceptance Criterion IDs and revisions affected by the deliverable, where applicable.
- QC approver identity, role and decision.
- Approval or rejection date/time.
- Review comments and required changes.
- AI Agent identity/version and relevant run reference.
- Review skill name and ID, checklist ID and version; each Phase 02–04 run must retain the invoked skill and results for every check.
- Artifact name, type and exact version reviewed at each checklist run.
- Initial findings, correction attempts, rerun results and final outcome for each of the up to two correction cycles.
- Evidence links or references supporting each checklist result.
- Escalation reason and payload when QC review is required: failed checks, evidence, corrections tried, unresolved question, ambiguity/product-risk/scope trigger and affected work.
- QC disposition, approver identity and date/time for escalations or defect-draft approvals.
- Links to validation results and supporting evidence.
- Open Questions Task ID or repository register path, with links to the User Story and affected Acceptance Criteria or artifact versions where applicable.
- Question and answer register or Task Discussion entries, responder identity, disposition and approval date/time.
- Open Questions status at submission: New, Resolved partially, Resolved or Remove.
- AI Agent's self-review report for the submitted draft; include an updated report with each resubmission and record checks performed, findings, limitations and unresolved items.
- For a defect, the linked User Story, assigned QC approver, approval decision and date/time before the Azure DevOps defect is created.

**Control rule:** Gate 01 and Gate 05 may be marked Approved only by their assigned project QC. Phases 02–04 normally advance by `Passed — AI Checklist` and do not require routine QC approval. An affected User Story escalates to its assigned QC when a checklist remains unresolved after two correction cycles or immediately when ambiguity, product risk or scope decisions are found. The orchestrator must verify the exact checklist and artifact versions before progression. For Gate 04, it must also verify every required defect-draft approval. After a requirement change, rerun the earliest affected phase's matching skill; use human review only for Gate 01, Gate 05 or an applicable Phase 02–04 escalation.

## 7. Recommended technical architecture

| **Area** | **Recommended option** | **Notes** |
| :- | :- | :- |
| AI Agent | GitHub Copilot Agent Mode / custom agents | Use specialized roles and explicit handoff instructions. |
| Agent instructions | .github/agents/\*.agent.md | Define each agent's role, allowed tools, inputs and outputs. |
| Project-wide instructions | .github/copilot-instructions.md | Store shared standards, framework conventions and safety rules. |
| Reusable prompts | .github/prompts/\*.prompt.md | Store repeatable task prompts for the team. |
| Automation | Playwright + C# | Use the existing framework and agreed patterns. |
| Test framework | NUnit (or team-approved framework) | Standardize setup, assertions, fixtures and reporting. |
| Build / validation | .NET CLI | Build, test and smoke validation. |
| Requirements | Azure DevOps Boards and REST API / suitable MCP integration | Read approved User Stories and Acceptance Criteria. Update only the approved Open Questions Task and Discussions; do not modify requirements or scope. |
| Source control | GitHub | Version scripts, instructions and reviewable artifacts. |
| Evidence | Screenshots, logs, Playwright traces | Store with stable links and test identifiers. |
| Reporting | Markdown / HTML / JSON | Keep machine-readable results alongside a human-readable report. |

**Shared asset release and lifecycle controls:** Assign each shared agent, instruction set, prompt package, template and integration configuration an owner, version, release date and change log. Record the readiness review and approver for each material release. Pin active projects to a known version and document upgrade steps. The Enabler reviews Azure DevOps and GitHub permissions at pilot start, quarterly, and after role or integration changes. The designated platform/security owner controls credentials and secret storage; never put credentials in prompts or committed files. Keep retirement records with affected projects, replacement guidance and end-of-support dates. The designated project governance or technical owner approves material shared-asset changes and retirement; QC approval is also required when QC gates or testing acceptance criteria are affected.

**Azure DevOps integration:** Copilot does not automatically gain access to an ADO organization simply because Agent Mode is enabled. The AI Development Enabler configures an authorized integration such as Azure DevOps REST APIs or a suitable MCP server, with least-privilege permissions and secure credential handling. Integration permissions must not allow Agents to create or modify approved requirements or scope.

- **Read permission:** the Agent may read approved User Stories, Acceptance Criteria, revisions and linked work items.
- **Clarification-write permission:** when needed, the Agent may create one Open Questions Task for a User Story if none exists, or add Discussion entries to the existing Task through Phase 04. It may mark a question New while it awaits an answer or Resolved partially when a response is incomplete. It may not create another task for that User Story, mark a question Resolved or Remove, or close the Task.
- **Product-answer permission:** the PO or an explicitly delegated Requirement Owner may record product answers and approve requirement or scope changes through the project requirements process. Other authorized responders may add factual information but may not make product decisions.
- **QC-disposition permission:** the QC assigned to the project records testing dispositions for Phase 01 repository questions. From Phase 02 onward, the QC assigned to the User Story records testing dispositions and may mark a question Resolved only after the product answer and testing disposition are recorded.
- **Remove permission:** any human team member working on the User Story may mark a question Remove and must record the reason. For Phase 01, the project-assigned QC may mark Remove. The AI Agent may not mark Remove.
- **Task closure permission:** after the Phase 04 AI checklist passes and all required defect-draft approvals are complete, or after escalated concerns are resolved, the PO closes the User Story's Task only when no question is New or Resolved partially and any scope changes follow the approved process. The AI Agent and QC do not close the Task. The Agent must not disposition deferred scope.

For an Azure DevOps Free setup without Azure Test Plans, an initial implementation can store Test Case definitions and reports as Markdown/JSON in the repository or as appropriately structured work items. This avoids making Azure Test Plans a prerequisite for the pilot.

## 8. Implementation roadmap

1. **Foundation:** Define workflow, agent roles, project instructions, templates, coding standards, approval rules and evidence conventions. The AI Development Enabler leads reusable capability setup and confirms governance boundaries with QC.

2. **Planning Agent:** Pilot document analysis and generation of Test Strategy, Test Plan and risk assessment.

3. **Test Design Agent:** Integrate with Azure DevOps, configure `design-test-cases` to draft Test Cases and requirement traceability according to `test-case-standards.md`, and configure `review-test-cases-and-traceability` to review them using the Gate 02 criteria and `test-case-review-checklist.md`.

4. **Automation Agent:** Generate and validate Playwright + C# scripts against the existing framework; configure `review-test-scripts`.

5. **Execution Agent:** Execute approved scripts and collect structured results and evidence; configure `review-test-execution-and-evidence`.

6. **Reporting Agent:** Generate consolidated execution, coverage, defect and risk reports.

7. **Orchestration and controls:** Connect phase handoffs; enforce human QC approvals at Gates 01 and 05, passing AI checklist records for routine Phase 02–04 advancement, and bounded QC escalation for unresolved concerns.

**AI Development Enabler implementation ownership:** The Enabler owns Foundation setup, enablement assets, integration support, reference examples, pilot training and support, with QC retaining independent approval authority. Product and project teams retain requirement ownership.

## 9. Success measures for the pilot

| **Measure** | **What to evaluate** |
| :- | :- |
| Requirement traceability | Mapped in-scope Acceptance Criteria / total in-scope Acceptance Criteria. |
| Test Case quality | Accepted Test Cases / submitted Test Cases; also report rework cycles and requirement gaps by source. |
| Automation quality | Successful builds / build attempts; Test Case-to-script mapping completion; maintainability findings; flaky executions / execution attempts. |
| Execution reliability | Repeatable executions / repeat executions attempted; and correct product-versus-test/environment classifications / total investigated failures. |
| Evidence completeness | Results with all required, accessible evidence / total results requiring evidence. |
| QC efficiency | Median human review time for Gates 01 and 05 plus QC escalations and required defect-draft approvals; also report human review cycles per deliverable. |
| Reporting accuracy | Correct report values / reported values checked against raw execution and defect data. |
| AI checklist reliability | Correctly passing or failing checklist runs / total checklist runs validated by an independent sample. |
| Correction-loop effectiveness | Checklist-passed artifacts / artifacts that required correction; also report the cycle count and escalation count. |
| Open-question resolution | Resolved questions / total questions at Gate 02, excluding human-marked Remove questions from the denominator; report New, Resolved partially and Remove counts separately. |
| Enabler adoption | Participating teams using approved patterns / total participating pilot teams. |
| Enabler support efficiency | Median time to resolve access, integration and tooling issues; report the issue count and resolution period. |
| Reusable asset quality | Successful approved changes / requested changes; also report defects, rework and issues associated with shared assets. |

Set baseline values during the pilot before defining numeric targets. Do not optimize only for the number of scripts generated; measure correctness, maintainability, evidence quality and QC effort.

The AI Development Enabler collects and reports the agreed measures and feedback at the end of each pilot iteration and monthly during regular use. Review results with the Enabler, QC lead and Testing lead; include the PO when findings affect product priorities or scope. Record improvement proposals, decisions, owners and affected assets. Routine fixes within approved standards may be released by the Enabler; material changes follow the governance and QC approval controls above.

## 10. Key governance and safety controls

- Human approval is mandatory at Gates 01 and 05 and for QC escalations; it is not routine at Gates 02–04 when the AI checklist passes.
- AI checklist review at Phases 02–04 permits at most two correction cycles. Remaining failures or ambiguity, product-risk and scope triggers require QC escalation.
- The corresponding phase agent must invoke the named Gate 02–04 review skill against the matching existing checklist: `review-test-cases-and-traceability`, `review-test-scripts`, or `review-test-execution-and-evidence`.
- The AI Development Enabler enables, standardizes and supports the Agents but does not inherit or replace QC approval authority.
- The PO owns product decisions and requirement or scope changes; QC independently determines testing disposition and retains human approval authority at Gates 01 and 05 and for Phase 02–04 escalations.
- Open Questions must be traceable to their source: Phase 01 questions to the source document and revision through a repository register; Phase 02 onward questions to the running User Story, Acceptance Criterion revision and artifact version through an Azure DevOps Task and Discussion. Unresolved questions must not be silently assumed or hidden in chat only.
- Per-question statuses must be New, Resolved partially, Resolved or Remove. Resolved partially is not sufficient for Gate 02 approval. Any human team member working on a User Story may mark Remove and must record a reason; the AI Agent may not. Phase 01 Remove is marked by the project-assigned QC. Preserve all Remove decisions in the audit trail.
- The AI Agent may create and update the Open Questions Task for clarification purposes, but may not create or change requirements, Acceptance Criteria or product scope.
- Use least-privilege access for Azure DevOps and GitHub; do not place tokens, passwords or secrets in prompts or committed files.
- Do not execute destructive tests or modify shared environments without explicit authorization and safeguards.
- Keep test data synthetic or approved for the target environment; protect personal and confidential data.
- Record source requirement versions, code revisions, environment/build details and execution timestamps.
- Do not report a test as Passed unless the observed result and required evidence support that status.
- Create an Azure DevOps defect only after the QC assigned to its linked User Story approves the defect draft. Do not close defects automatically unless the team has explicitly approved that workflow and its safeguards.
- Preserve rejected versions and QC feedback where auditability requires them.

## 11. Recommended first deliverable

Before building all Agents, create a Testing AI Operating Model package containing: (1) the five-phase workflow, (2) input/output templates for each phase, (3) Gate 01 and Gate 05 human approval checklists plus the Phase 02–04 AI checklists, (4) the three named review skill assignments, (5) correction-loop and escalation rules, (6) status and review-record definitions, (7) shared Copilot instructions and (8) a pilot based on an upstream-approved User Story with representative Test Cases.

Recommended starting point: implement the Foundation and Planning Agent first. Validate the quality of the generated Test Strategy and Test Plan with QC, then proceed phase by phase.

## Document control

| **Field** | **Value** |
| :- | :- |
| Document | AI-Assisted Testing Lifecycle — QC-Governed Operating Model |
| Audience | AI Development Enabler, QC who own User Stories and the Testing Team |
| Status | Proposed |
| Technology focus | GitHub Copilot Agent, Azure DevOps, Playwright + C# |
| Approval model | Human QC approval required at Gates 01 and 05 and for Phase 02–04 escalations; passing AI checklists advance Phases 02–04 |
| Phase 02–04 skills | `design-test-cases`, `review-test-cases-and-traceability`, `review-test-scripts`, `review-test-execution-and-evidence` |
| Capability owner | AI Development Enabler; QC approval authority remains independent |

AI-assisted testing | QC-governed workflow
