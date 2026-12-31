---
name: create-test-strategy
description: Design a project-level Test Strategy from approved sources using the repository Test Strategy template. Use for Phase 01 planning, scope and test-level decisions, and Gate 01 preparation.
---

# Create - Test Strategy

## 1. Purpose

Create a concise, traceable Test Strategy that describes what testing will cover, how testing will be performed, and which conditions define completion.

Use the repository template as the required document structure:

- `Knowledge/Planning-Guidelines/test-strategy-template.md`
- `Knowledge/qc-workflow.md`
- `Knowledge/definition-of-done.md`
- `Knowledge/repository-structure.md`

The Test Strategy is a project-level planning artifact. It must not change approved requirements or scope.

## 2. Required Inputs

Before drafting, identify:

- Project or product name and release.
- Business goal.
- Project owner and project QC.
- Approved source documents, including relevant revisions or links.
- Proposed in-scope features, systems, user journeys, quality needs, exclusions, dependencies, and constraints.
- Available environments, tools, access, test-data and privacy requirements.
- Schedule or delivery period.
- Known risks and open questions.

If a source is unavailable, state the gap explicitly. Do not infer an approved requirement, scope decision, target, or disposition.

## 3. Workflow

### Step 1: Establish the project baseline

1. Review the approved project sources and identify their names, links, and revisions.
2. Record the project owner and assigned project QC.
3. Separate confirmed facts, assumptions, risks, unresolved questions, and recommendations.
4. Use the existing repository test-plan and test-strategy templates only for their approved structure and prompts.

### Step 2: Define scope

Use approved business goals and source documents to define:

- Main features and user journeys.
- Systems, interfaces, integrations, and dependencies.
- In-scope quality characteristics.
- Explicit exclusions and the reason for each exclusion.
- Scope assumptions that require later confirmation.

When an exclusion affects coverage or risk, link it to an approving source or unresolved Phase 01 question. Never mark a risk as resolved or an exclusion as approved by assumption.

### Step 3: Define the testing approach

Complete the test-level and test-type table:

| Area | Expected content |
|---|---|
| Unit / component | Applicable coverage, team or tools, or `N/A` with a reason |
| Integration | Interfaces, dependencies, contract or data checks |
| System / end-to-end | Observable user journeys and system behavior |
| Acceptance | Business acceptance activities and responsible owner |
| Other | Security, performance, accessibility or specialist testing only when in scope |

Do not duplicate project detail across levels. Describe the level and method that own each significant concern.

### Step 4: Record environment, tools, data and access

Document:

- Environment purpose and owner.
- Test management, automation, CI, monitoring and evidence tools.
- Test-data source or creation, refresh, masking and privacy needs.
- Secure access arrangements.

Never include credentials, tokens, passwords or connection strings. If access to a secret is delegated to an approved secret store or environment mechanism, describe that mechanism only.

### Step 5: Define start and finish criteria

State the exact entry conditions for testing and the conditions for completion.

Use approved numeric targets only. If no target is approved, write `No numeric target set` instead of inventing a threshold.

Examples:

- `Testing starts when: the approved build is deployed, required access is available, and the test-data refresh is complete.`
- `Testing finishes when: required coverage is run or dispositioned, results are reviewed, and all blockers and residual risks are recorded.`
- `No numeric target set.`

### Step 6: Record risks and open questions

For each risk, describe:

- Risk or question.
- Impact on coverage, schedule, environment, data or decisions.
- High, medium or low impact and why.
- Response or owner.

Maintain project-level open questions in the repository Open Questions register beside each source document. For wiki sources, link the register from the project documentation folder. Use `New`, `Resolved partially`, `Resolved`, or `Remove`. Only a human project QC may mark Phase 01 a question `Remove`; AI must not.

Do not hide a question in chat or silently assume an answer.

### Step 7: Prepare the Gate 01 package

The draft must include:

- Completed Test Strategy.
- A source and revision register.
- Scope and exclusions.
- Risk and open-question records.
- Identified owner and project QC.
- An AI self-review report for the exact artifact version.
- A pending or human-dispositioned Gate 01 decision.

Gate 01 may be marked `Approved` only by the project QC. AI may prepare the package and recommend a disposition, but it cannot approve it.

## 4. Document Structure

Use the exact section structure in `Knowledge/Planning-Guidelines/test-strategy-template.md`:

1. Project overview
2. What we will test
3. How we will test
4. Environments, tools, and test data
5. When testing is complete
6. Main risks
7. Gate 01 approval
8. Document history

Keep answers brief. Use `N/A` with a reason where a section does not apply. Link to existing records instead of copying long source content.

## 5. Quality Checks

Before submitting the draft:

- [ ] Source documents and revisions are identified.
- [ ] Scope and exclusions are explicit.
- [ ] Test levels and types match the project need.
- [ ] Required tools, environments, access and test data are described.
- [ ] Entry and completion criteria are observable.
- [ ] Numeric targets are approved or marked unavailable.
- [ ] Risks, assumptions, dependencies and constraints are visible.
- [ ] Open Questions are in the repository register and status is clear.
- [ ] No credentials or sensitive data are included.
- [ ] The document history identifies draft version and pending approval.
- [ ] The AI self-review reports findings and unresolved items.
- [ ] Gate 01 approval remains pending human review.

## 6. Completion Criteria

The Test Strategy is complete for planning purposes when:

- It follows the repository template.
- It is supported by identifiable approved sources.
- Scope, approach, conditions and risks are explicit.
- Gaps and open questions are visible rather than assumed.
- The exact draft version is ready for project QC review.

Formal Phase 01 completion is not achieved until the project QC approves the current Test Strategy and linked Test Plan under Gate 01.
