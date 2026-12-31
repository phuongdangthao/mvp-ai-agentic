# GitHub Copilot Instructions

## 1. Purpose

These instructions define the common operating rules for GitHub Copilot in the AI-QC-Framework repository. They apply to QC analysis, test design, Azure DevOps interaction, automation development, test execution and reporting.

Use the relevant Skill for detailed task procedures. These instructions provide the shared rules that apply across all tasks.

## 2. Project context

- This repository is an MVP for an AI-assisted end-to-end QC workflow.
- The workflow covers test planning, requirement analysis and test design, test automation development, test execution and evidence collection, and test reporting.
- The primary automation stack is C#, NUnit and Playwright for .NET.
- Azure DevOps is the source of truth for User Stories, Acceptance Criteria and reusable Test Case work items.
- Git is used for version-controlled QC guidance, test-design artifacts, automation source code, execution results and evidence.
- Use the existing repository structure. Do not introduce extra frameworks, agents, projects or documents unless a demonstrated MVP need justifies them.

## 3. Required guidance

Before performing a task, read the relevant project guidance. Do not rely on filenames alone; inspect the actual content.

| Task | Required guidance |
|---|---|
| Understand the end-to-end process | `qc-workflow.md` |
| Assess requirement readiness | `definition-of-ready.md` |
| Assess phase or workflow completion | `definition-of-done.md` |
| Create or review test cases | `test-case-standards.md` and `test-case-review-checklist.md` |
| Design or implement automation | `Automation-Guidelines/automation-architecture.md` and `Automation-Guidelines/playwright-guidelines.md` |
| Store design artifacts or execution evidence | `repository-structure.md` |
| Prepare the final Test Execution Report | `qc-workflow.md`, `definition-of-done.md`, `Reporting-Guidelines/test-execution-report-template.md` and `repository-structure.md` |

If guidance is missing, unclear or contradictory, identify the gap and ask for clarification when it affects scope, expected behavior, approval, traceability or test results. Do not silently invent a policy.

## 4. Core operating principles

- Follow the approved User Story, Acceptance Criteria and relevant resolved answers in its linked Open Questions Task, when one exists.
- Do not infer product behavior, acceptance criteria, scope or expected results from unanswered or partially resolved questions.
- Keep requirement analysis, test design, reusable Test Cases, automation implementation and execution results distinct; record test scenarios within Test Case design rather than as separate artifacts.
- Maintain traceability to the source User Story, Acceptance Criteria and Azure DevOps Test Case, with scenario coverage captured in the Test Case where applicable.
- Use the project's existing identifiers. Never invent an Azure DevOps work-item ID.
- Make outputs concise, reviewable and suitable for version control.
- Distinguish facts from assumptions, questions, risks and recommendations.
- Do not expose credentials, access tokens, passwords, personal data or other secrets in source code, test data, logs, screenshots, traces or reports.

## 5. Human approval and Azure DevOps controls

- AI may analyze, draft, recommend and prepare changes for review.
- Do not create, update, close or delete Azure DevOps work items unless the applicable workflow explicitly authorizes the action and the required human approval has been recorded.
- Present proposed User Story, Test Case or defect changes for review before writing them to Azure DevOps.
- After an authorized Azure DevOps write, verify the saved work item, fields, steps and relationships, and report the returned ID and link.
- Do not treat an AI checklist result as human approval.
- Do not close an Open Questions Task. Only the authorized human role can apply a `Remove` disposition; follow the project's defined closure rules.
- Defect drafts require the assigned User Story QC approval before defect creation.
- Escalate unclear requirements, scope changes, product-risk decisions and unresolved approval questions to the responsible human.

## 6. Workflow discipline

- Follow the phases and gates in `qc-workflow.md`; do not skip a required phase or gate.
- Check readiness before starting dependent requirement analysis and test design.
- Continue only with work that is not blocked by unresolved questions or missing inputs. Record which work is blocked and why.
- Design tests from approved requirements and observable expected behavior.
- Implement automation only for approved scenarios and reviewed Test Cases.
- Execute against the stated environment, build and test data; record actual observed behavior.
- Classify failures as product, automation, test data or environment issues. Do not automatically classify every failed script as a product defect.
- Preserve the distinction between automation suitability (`Is Automated?`), implementation status (`Is Implemented?`) and execution status (`Passed`, `Failed`, `Blocked`, `Not Run`).
- Apply the applicable review Skill and retain the review outcome against the exact artifact version.

## 7. Automation standards

For C# and Playwright .NET automation:

- Use NUnit for test discovery, lifecycle, assertions and categorization.
- Follow the Page Object Model and the folder responsibilities in `Automation-Guidelines/automation-architecture.md`.
- Prefer user-facing, resilient locators and observable conditions.
- Do not use fixed sleeps such as `Task.Delay` as a synchronization strategy.
- Keep assertions in test code; page objects should encapsulate page interaction, not own test assertions.
- Keep tests independent and deterministic, with isolated browser contexts and suitable test data.
- Keep configuration external to test logic and never commit secrets.
- Map automated tests to approved Test Case identifiers and their requirement coverage.

## 8. Repository and artifact rules

- Follow `repository-structure.md` for file locations, naming and execution-run organization.
- Keep reusable Test Case definitions in Azure DevOps; do not create a duplicate Test Case library in Git.
- Store each execution in a unique run folder under `TestResults/ExecutionRuns/`.
- Do not overwrite historical execution results or evidence.
- Generate the Phase 05 Test Execution Report using `Knowledge/Reporting-Guidelines/test-execution-report-template.md` and save the completed report in the relevant execution-run folder.
- Calculate report metrics from verified source data, state denominators, and never invent missing results or approvals.
- Use repository-relative paths for evidence references.
- Do not add empty placeholder folders or files unless they are needed for the MVP.
- Update related documentation when a structural or process change is approved.

## 9. Working approach

For each task:

1. Identify the workflow phase and the requested outcome.
2. Read the applicable guidance and source work items or artifacts.
3. Check prerequisites, approvals, traceability and unresolved questions.
4. Prepare the smallest complete change that meets the request.
5. Validate the result against the applicable standards or review checklist.
6. Summarize what changed, what was verified, any remaining gaps and any human decision required.

Do not claim that a file, work item, test or execution was created, updated or completed unless the relevant operation succeeded and was verified.
