# Definition of Ready

## 1. Purpose

Define the entry conditions for Phase 02 — Requirement Analysis & Test Design, as defined in `qc-workflow.md`.

A User Story is assessed individually before Phase 02 begins. A readiness decision confirms that analysis may use a controlled, identifiable baseline. It does not approve the User Story, resolve product intent, approve testing work, or satisfy Gate 02.

## 2. Scope and ownership

The Definition of Ready applies to each approved, in-scope User Story before any Phase 02 analysis uses it.

| Role | Responsibility |
|---|---|
| Product Owner or delegated Requirement Owner | Owns product intent and approves requirement or scope changes through the project requirements process. |
| Testing Team | Performs or participates in readiness checks and reports evidence and gaps. |
| AI Agent | Retrieves and checks available evidence, proposes a readiness outcome and records the assessment and gaps according to the project's approved readiness governance, and creates or updates the approved Open Questions Task when authorized. It may not approve requirement or scope changes. |
| QC assigned to the User Story | Records testing dispositions, reviews escalated Phase 02–04 concerns, and approves required defect drafts. Routine Phase 02–04 deliverables advance when the applicable AI checklist passes. |

The AI Agent's proposed outcome is not approval of the User Story, product intent, or a requirement or scope change. Record or authorize the readiness outcome as required by the project's approved readiness governance. Readiness does not satisfy Gate 02. Gate 02 uses the AI review checklist defined in `qc-workflow.md`; it does not require routine QC approval when the checklist passes. The assigned User Story QC handles escalated concerns and required dispositions.

## 3. Entry gate

The Phase 02 entry gate is applied once per User Story and whenever an approved requirement or scope change affects its baseline.

Before analysis starts, verify all applicable entry criteria in this table:

| Area | Ready when |
|---|---|
| Approval and scope | The User Story is approved through the project requirements process, is in scope for the current project/test cycle, and has a stable work-item ID and identifiable revision. |
| Traceable baseline | The User Story and each Acceptance Criterion can be referenced by their IDs and revisions where available; otherwise, use stable references that identify the criteria in the Phase 02 work and review package. |
| Actor and outcome | The intended user or actor, desired outcome, and relevant business context are sufficiently clear to understand the request. |
| Acceptance Criteria | Acceptance Criteria are present, individually identifiable where supported, and express observable outcomes or rules that can be assessed. |
| Dependencies and references | Linked requirements, designs, API specifications, dependencies, constraints, and available environment or test-data information are identified and linked. Assess whether each missing or unavailable input is necessary to understand the approved requirement or perform the affected analysis; record its impact and block only dependent work. An optional input's absence does not by itself make the User Story Not Ready. |
| Open Questions | The linked Open Questions Task, if present, has been reviewed with all Discussion entries and its current status snapshot. Product answers and testing dispositions needed to begin affected analysis are recorded. |
| Change control | Proposed changes to approved requirements or scope have been recorded and approved through the project requirements process before the changed scope is used. |
| Source traceability | The readiness record identifies each source or reference and revision used to make the decision. |

An unresolved question or missing input blocks only the criteria or Test Cases that depend on it. Unaffected analysis may continue only after the outcome identifies the blocked work. Do not infer missing product behavior or change the baseline.

## 4. Readiness outcomes

Record one of the following outcomes against the User Story or in the Phase 02 work record before analysis begins:

| Outcome | Meaning | Permitted action |
|---|---|---|
| **Ready** | All in-scope criteria can be analyzed from the approved baseline. Any absent input is not needed to understand the approved requirements or perform the applicable analysis. | Begin full Phase 02 analysis. |
| **Ready with unaffected work only** | A question or missing required input blocks specific criteria or areas, while at least one independent area can proceed. This does not mean the entire User Story is Ready. | Identify permitted and blocked work separately. Analyze only unaffected areas; do not create finalized Test Cases for blocked areas. |
| **Not Ready** | A required approval, scope, or baseline is missing, or no meaningful analysis can proceed without a missing required input. | Pause Phase 02 analysis until the gap is addressed. If only some work is affected, use Ready with unaffected work only instead. |

For **Ready with unaffected work only**, record readiness per Acceptance Criterion or other independently analyzable work unit as **Ready for analysis** or **Blocked**, including the reason and dependency for each blocked item. The overall User Story remains partially ready, not fully Ready. For example, if AC-01 and AC-03 are independent of an unanswered rule affecting AC-02, analysis may proceed for AC-01 and AC-03, but do not finalize Test Cases for AC-02.

For every gap or unavailable input, record:

- source reference and revision;
- affected Acceptance Criterion or test-analysis area;
- impact on Phase 02 work;
- responsible owner;
- required action;
- target date or next review point, when applicable.

Product-intent, priority, and scope questions are routed to the PO or delegated Requirement Owner. Testing-impact and disposition questions are routed to the QC assigned to the User Story.

From Phase 02 onward, clarification questions must use the single linked Open Questions Task for the User Story. Question status, answers, and dispositions must follow `qc-workflow.md`.

## 5. Minimum readiness record

The readiness record must contain:

- AI assessment/proposed outcome and assessment date/time;
- authorized readiness decision and decision-maker identity/role, when authorization is required by project readiness governance;
- reviewer identity and role, if different from the person proposing or authorizing the readiness decision;
- User Story ID and requirement revision;
- Acceptance Criterion IDs and revisions in scope;
- source and approval reference;
- applicable dependencies, references, and revision or availability state;
- Open Questions Task ID and status snapshot, if present;
- gaps, affected work, impact, owner, and next action;
- QC assigned to the User Story;
- AI Agent identity/version and run reference, when AI assistance was used.

The record must remain linked to the Phase 02 review package and updated when the baseline changes.

## 6. Change control and re-assessment

After an approved requirement or scope change:

1. Record the change through the project requirements process.
2. Update the User Story and Acceptance Criterion baseline.
3. Identify the earliest affected phase and deliverable.
4. Re-assess readiness and update affected Phase 02 analysis and deliverables using the approved baseline.
5. Re-run the applicable Phase 02 analysis and review checklists against affected deliverables. Use `review-test-cases-and-traceability` when Test Cases or their requirement traceability have been created or changed. Advance only when the applicable review criteria pass; escalate concerns to the assigned User Story QC as required by `qc-workflow.md`.

The previous readiness outcome is not carried forward after an approved baseline change. An approved change does not replace the readiness check or Gate 02.

## 7. Clarification handling

Use these rules for open questions:

- `New`: awaiting product answer or testing disposition; pause affected work and continue only unaffected work.
- `Resolved partially`: more information or final QC disposition is needed; pause affected work and exclude it from a readiness outcome of Ready.
- `Resolved`: the required product answer and any applicable testing disposition are recorded; affected work may resume when all required information and approvals are available.
- `Remove`: a human team member working on the User Story has withdrawn the question and recorded the reason. The AI Agent may not mark Remove.

Do not hide a question in chat or silently assume a result. Add a new question to the one existing Open Questions Task rather than creating a duplicate Task.

## 8. Phase 02 completion and Gate 02

Meeting the entry gate permits analysis to begin but does not approve it.

After readiness, the Test Design Agent invokes `design-test-cases` with the approved Acceptance Criteria and relevant resolved Open Questions answers to draft Test Cases. Before Phase 02 advances, it runs `review-test-cases-and-traceability` against the Gate 02 AI review criteria and applicable Test Case review items in `test-case-review-checklist.md` for the exact draft versions. A passing review advances the work without routine QC approval. The assigned User Story QC reviews escalated concerns and records required testing dispositions. Gate 02 requires:

- every Acceptance Criterion has appropriate test coverage or a documented rationale for exclusion;
- every question is `Resolved` or has a human team member's reasoned `Remove` disposition;
- `New` and `Resolved partially` questions do not satisfy Gate 02;
- requirement gaps and assumptions are visible and have an owner or disposition;
- positive, negative, boundary, and relevant edge cases are considered;
- preconditions, steps, and expected results are clear and testable;
- traceability to the source User Story and Acceptance Criteria is maintained.

Record the checklist result, artifact version and any QC escalation disposition separately from the DoR outcome. If readiness or analysis exposes ambiguity or missing information, use the approved clarification process before affected work is finalized. A `New` or `Resolved partially` question affecting scope blocks only the dependent work until it is resolved or a human team member records a reasoned `Remove` disposition.

## 9. Quick checklist

This checklist summarizes the entry criteria in Section 3. It does not replace the readiness outcome or the minimum readiness record in Sections 4–5.

- [ ] The User Story has a stable ID, approved scope, and identifiable revision.
- [ ] The baseline references Acceptance Criterion IDs and revisions where available, with stable references for criteria that lack system-assigned identifiers.
- [ ] Actor, outcome, business context, and assessable Acceptance Criteria are understandable.
- [ ] Dependencies, references, environment, and test-data inputs are identified; missing inputs are assessed for necessity and impact, and only dependent work is blocked.
- [ ] The linked Open Questions Task and all Discussion entries have been reviewed, if a task exists.
- [ ] Each Acceptance Criterion or independent work area is identified as ready for analysis or blocked; blocked areas have no finalized Test Cases.
- [ ] Requirement or scope changes follow the approved change process.
- [ ] The proposed/authorized readiness outcome, evidence, gap owners, next actions, reviewer, and assigned QC are recorded as required by project governance.
- [ ] The record remains distinct from Gate 02 approval.

## Document control

| Field | Value |
|---|---|
| Document | Definition of Ready |
| Applies to | Phase 02 entry; re-applied after approved requirement or scope changes |
| Related document | `qc-workflow.md` |
| Status | Proposed |
