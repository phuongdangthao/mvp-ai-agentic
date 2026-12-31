---
name: create-test-plan
description: Create a project-level Test Plan from approved sources and the repository Test Plan template. Use for Phase 01 scheduling, coverage, execution readiness, and Gate 01 preparation.
---

# Create - Test Plan

## 1. Purpose

Create a concise, traceable Test Plan that turns the approved Test Strategy into planned coverage, owners, dates, resources, entry and exit conditions, risks, and reporting arrangements.

Use the repository template and standards:

- `Knowledge/Planning-Guidelines/test-plan-template.md`
- `Knowledge/Planning-Guidelines/test-strategy-template.md`
- `Knowledge/qc-workflow.md`
- `Knowledge/definition-of-done.md`
- `Knowledge/repository-structure.md`

The Test Plan must not add scope or change approved requirements.

## 2. Required Inputs

Before drafting, identify:

- Project or release name and version.
- Plan owner and project QC.
- Related Test Strategy with version or link.
- Approved requirement baseline or source revision.
- Planned features or requirements, test levels and test types.
- Owners, dates and availability constraints.
- Environments, builds, access, configurations and test data.
- Entry, completion and reporting criteria.
- Known risks, dependencies and open questions.

If the Test Strategy is missing or unapproved, draft only if the gap does not affect plan validity, or mark the dependency and pause affected planning. Do not invent approval or coverage.

## 3. Workflow

### Step 1: Establish the approved baseline

1. Read the current approved requirement and source baseline.
2. Record source names, links and revisions.
3. Read the related Test Strategy and record its version.
4. Identify project owner, project QC and plan owner.
5. Separate confirmed facts, assumptions, risks and open questions.

Do not use an unapproved requirement or scope change as the active plan baseline.

### Step 2: Translate strategy into coverage

For each feature or requirement:

- Record the requirement or feature identifier.
- State the key scenarios and test levels or types.
- Assign an owner or responsible role.
- Link to the relevant requirement source.

Include unit, integration, system, acceptance or specialist work only when justified and owned. For exclusions, add the reason and the approved scope decision reference.

Example:

| Feature / requirement | Planned tests | Owner / notes |
|---|---|---|
| US-1234 | Successful end-to-end purchase; payment rejection; system and acceptance testing | QC-A / depends on sandbox payment gateway |

Never invent Azure DevOps IDs or Test Case IDs. Use actual identifiers when available; otherwise use a stable descriptive draft reference and state that it is not an assigned ID.

### Step 3: Schedule work

Plan the following activities when applicable:

- Design and review.
- Automation or preparation.
- Execution.
- Triage and retest.
- Final report and Gate 05 handoff.

Record dates, owners and availability constraints. If dates are not known, leave the field unresolved and add an open question or dependency; do not fabricate commitments.

### Step 4: Identify environment and data readiness

For each environment or data need, record:

- Environment or data name.
- Required build, configuration, access and test data.
- Ready date and owner.

Classify missing inputs as blockers only for work that depends on them. Continue unaffected planning where the Definition of Done or available evidence permits.

Never include credentials or sensitive values in the plan.

### Step 5: Define start and finish criteria

Start criteria should state the minimum usable conditions:

- Approved and traceable requirements.
- Usable build.
- Required environment and configuration.
- Required access.
- Usable test data.
- Relevant open questions dispositioned.

Completion criteria should state the required outcomes:

- Planned tests run or explicitly dispositioned.
- Results and evidence reviewed.
- Defects, blockers and residual risks reported.
- Required owners and dates are known.

Do not replace explicit criteria with a percentage or target unless it is approved.

### Step 6: Record risks and open questions

Use the repository Phase 01 Open Questions register beside each source document. For wiki sources, link the register from the project documentation folder.

For each risk or question, record:

- Source link and revision.
- Impact on scope, schedule, environment or data.
- Owner.
- Next action.
- Due date or next review point.

Use `New`, `Resolved partially`, `Resolved`, or `Remove`. A Phase 01 question may be marked `Remove` only by the project QC. AI must not mark it removed or close the question register.

### Step 7: Define reporting

Identify:

- Report location and cadence.
- Coverage and result information.
- Evidence location and run conventions.
- Escalation and decision records.

Execution evidence must follow the unique-run conventions in `Knowledge/repository-structure.md`. Do not claim a run, result or evidence exists until it is verified.

### Step 8: Prepare the Gate 01 package

Include:

- Completed Test Plan.
- Related Test Strategy version.
- Approved requirement baseline or explicit gap.
- Open Questions register paths and source revisions.
- AI self-review report for the exact artifact version.
- Pending human Gate 01 decision.

Gate 01 may be marked `Approved` only by the project QC. AI may draft and review the plan, but cannot approve it.

## 4. Document Structure

Use the exact section structure in `Knowledge/Planning-Guidelines/test-plan-template.md`:

1. Plan details
2. Scope and coverage
3. Schedule and people
4. Environment and data
5. Start and finish criteria
6. Risks and open questions
7. Results and reporting
8. Gate 01 approval
9. Document history

Keep answers brief. Use `N/A` with a reason where a section does not apply. Link to existing records instead of copying source content.

## 5. Quality Checks

Before submitting the draft:

- [ ] Plan owner, project QC and Test Strategy are identified.
- [ ] Requirement baseline and source revisions are traceable.
- [ ] Scope includes only approved or explicitly pending work.
- [ ] Exclusions include reasons and decision references.
- [ ] Activities, dates and owners are practical or marked as gaps.
- [ ] Environment and data readiness is explicit.
- [ ] Start and finish criteria are observable.
- [ ] Risks and open questions have owners and next actions.
- [ ] Open Questions registers are stored beside or linked to sources.
- [ ] Reporting and evidence locations follow repository conventions.
- [ ] No credentials or sensitive data are included.
- [ ] No Azure DevOps or Test Case IDs were invented.
- [ ] Document history identifies the exact draft version.
- [ ] AI self-review reports findings and unresolved items.
- [ ] Gate 01 approval remains pending human review.

## 6. Completion Criteria

The Test Plan is complete for planning purposes when:

- It follows the repository template.
- It is consistent with the approved Test Strategy and requirement baseline.
- Scope, schedule, readiness, risks and reporting are explicit.
- Gaps and open questions are visible and owned.
- The exact draft version is ready for project QC review.

Formal Phase 01 completion is not achieved until the project QC approves the current Test Strategy and Test Plan under Gate 01.
