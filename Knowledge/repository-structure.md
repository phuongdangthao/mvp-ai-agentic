# Repository Structure

## 1. Purpose

Define the repository layout and artifact-location conventions for the
AI-QC-Framework MVP.

This document establishes where QC standards, AI instructions,
test-design artifacts, automation code, execution results and
configuration files are stored. It supports traceability between Azure
DevOps work items and repository artifacts.

The structure is intentionally lightweight. Add folders or split
projects only when the MVP demonstrates a practical need.

## 2. Repository principles

-   Keep reusable QC standards and workflow guidance separate from User
    Story-specific deliverables.
-   Keep reusable Test Case definitions in Azure DevOps; store only
    supporting design artifacts and references in the repository.
-   Keep test execution results and evidence in Git under a unique
    execution run.
-   Preserve traceability from Azure DevOps User Stories and Acceptance
    Criteria directly to Test Cases and execution records.
-   Do not store credentials, access tokens, production data or other
    secrets in the repository.
-   Use one .NET test project for the MVP. Split it into multiple
    projects only when the suite grows and there is a clear maintenance
    benefit.
-   Avoid duplicating procedures already defined in `qc-workflow.md`,
    `test-case-standards.md` and the automation guidelines.

## 3. Repository layout

The diagram shows the repository conventions and intended locations, not
an inventory of files that must already exist. Add files and folders as
the corresponding approved work is implemented; do not create empty
placeholders.

``` text
AI-QC-Framework/
├── .github/
│   ├── agents/
│   │   └── qc-orchestrator.agent.md
│   ├── instructions/
│   ├── prompts/
│   ├── skills/
│   │   ├── analyze-requirements/
│   │   │   └── SKILL.md
│   │   ├── create-test-plan/
│   │   │   └── SKILL.md
│   │   ├── create-test-strategy/
│   │   │   └── SKILL.md
│   │   └── design-test-cases/
│   │       └── SKILL.md
│   └── copilot-instructions.md
│
├── Knowledge/
│   ├── Automation-Guidelines/
│   │   ├── automation-architecture.md
│   │   └── playwright-guidelines.md
│   ├── Planning-Guidelines/
│   │   ├── test-plan-template.md
│   │   └── test-strategy-template.md
│   ├── Reporting-Guidelines/
│   │   ├── requirement-analysis-report-template.md
│   │   └── test-execution-report-template.md
│   ├── definition-of-done.md
│   ├── definition-of-ready.md
│   ├── qc-workflow.md
│   ├── test-case-standards.md
│   └── test-case-review-checklist.md
│
├── AzureDevOps/
│   └── Documentation/
│
├── TestDesign/
│   ├── RequirementAnalysis/
│   └── TestCaseReviews/
│
├── TestAutomation/
│   ├── TestAutomation.sln
│   └── TestAutomation/
│       ├── Pages/
│       │   └── Components/
│       ├── Actions/
│       ├── Tests/
│       ├── Fixtures/
│       ├── Models/
│       ├── TestData/
│       ├── Configuration/
│       └── Utilities/
│
├── TestResults/
│   └── ExecutionRuns/
│
├── Configuration/
├── .vscode/
│   └── mcp.json
├── README.md
└── .gitignore
```

### 3.1 Folder responsibilities

  -----------------------------------------------------------------------
  Folder                              Responsibility
  ----------------------------------- -----------------------------------
  `Knowledge/Planning-Guidelines/`   Reusable Phase 01 Test Strategy and
                                      Test Plan templates.

  `.github/agents/`                   Copilot agent definitions,
                                      including the QC Orchestrator.

  `.github/instructions/`             Scoped instructions for relevant
                                      file types or areas of the
                                      repository.

  `.github/prompts/`                  Reusable prompts for tasks that do
                                      not require a dedicated Skill.

  `.github/skills/`                   Reusable QC workflow Skills and
                                      their supporting resources.

  `Knowledge/`                        Approved QC standards, workflow
                                      definitions and automation
                                      guidelines.

  `AzureDevOps/Documentation/`        Repository documentation explaining
                                      the project's Azure DevOps
                                      configuration and integration
                                      conventions. Do not duplicate live
                                      work-item content here.

  `TestDesign/RequirementAnalysis/`   User Story analysis outputs,
                                      requirement notes and approved
                                      clarification references.

  `TestDesign/TestCaseReviews/`       Test Case review reports and
                                      findings for the reviewed versions.

  `TestAutomation/`                   The .NET solution and Playwright
                                      automation code.

  `TestResults/ExecutionRuns/`        Immutable, run-specific execution
                                      summaries, results and evidence.

  `Configuration/`                    Non-secret, repository-level
                                      configuration used by the workflow.

  `.vscode/`                          Workspace settings and MCP
                                      configuration for local
                                      development.
  -----------------------------------------------------------------------

**Azure DevOps Test Cases:** Test Case work items remain the source of
truth for reusable Test Case definitions. Do not create a parallel
`TestDesign/TestCases/` library unless a demonstrated requirement needs
version-controlled Test Case exports or drafts.

The workflow names review skills for Test Cases, scripts, and execution
evidence, but their corresponding `SKILL.md` definitions are not present
in the current repository. Treat those names as workflow assignments
until the skill definitions are added.

## 4. Test Design artifact organization

Organize User Story-specific design artifacts by Azure DevOps work-item
ID.

Example:

``` text
TestDesign/
├── RequirementAnalysis/
│   └── US-1234/
│       ├── requirement-analysis.md
│       └── open-questions-reference.md
└── TestCaseReviews/
    └── US-1234/
        └── test-case-review-v1.md
```

Conventions:

-   Use the Azure DevOps User Story ID in the folder name, for example
    `US-1234`.
-   Use descriptive, stable filenames in lowercase kebab-case.
-   Record the User Story ID, relevant Acceptance Criterion IDs, source
    revision and related ADO links in each artifact.
-   Record the version or revision reviewed. Do not overwrite review
    history when a new review is performed; create a new versioned
    review record or preserve the prior record in version control.
-   Do not copy the complete Azure DevOps Test Case into the repository
    as a second source of truth.
-   Store only the information needed to support analysis, requirement
    traceability and review.

The exact artifact content and review criteria are defined in
`qc-workflow.md` and `test-case-review-checklist.md`.

## 5. Test Automation solution structure

The MVP uses one solution and one test project:

``` text
TestAutomation/
├── TestAutomation.sln
└── TestAutomation/
    ├── Pages/
    │   └── Components/
    ├── Actions/
    ├── Tests/
    ├── Fixtures/
    ├── Models/
    ├── TestData/
    ├── Configuration/
    └── Utilities/
```

  -----------------------------------------------------------------------
  Folder                              Responsibility
  ----------------------------------- -----------------------------------
  `Pages/`                            Page Objects and page-level
                                      interactions.

  `Pages/Components/`                 Reusable UI components used by Page
                                      Objects.

  `Actions/`                          Reusable business or workflow
                                      actions that coordinate page
                                      operations.

  `Tests/`                            NUnit test classes mapped to
                                      approved ADO Test Cases.

  `Fixtures/`                         NUnit setup, teardown and shared
                                      test lifecycle support.

  `Models/`                           Typed models for test data,
                                      configuration or API payloads where
                                      needed.

  `TestData/`                         Non-secret test data and data
                                      files.

  `Configuration/`                    Browser, environment and test
                                      execution settings.

  `Utilities/`                        Small shared helpers that do not
                                      belong in Page Objects, Actions or
                                      Fixtures.
  -----------------------------------------------------------------------

Keep the structure simple. Do not introduce additional abstraction
layers or separate framework projects unless repeated use or maintenance
needs justify them.

## 6. Test execution run structure

Each execution must have a unique run folder. Do not overwrite a
previous run's results or evidence.

Recommended structure:

``` text
TestResults/
└── ExecutionRuns/
    └── RUN-YYYYMMDD-XXX/
        ├── execution-summary.md
        ├── test-results.json
        ├── test-results.html
        ├── screenshots/
        ├── traces/
        └── logs/
```

Example run ID: `RUN-20261229-001`.

### 6.1 Run folder contents

  -----------------------------------------------------------------------
  Item                                Purpose
  ----------------------------------- -----------------------------------
  `execution-summary.md`              Human-readable run summary: scope,
                                      environment, build, totals,
                                      outcome, notable failures, blockers
                                      and links to evidence.

  `test-results.json`                 Machine-readable individual test
                                      results and traceability data.

  `test-results.html`                 HTML report when generated by the
                                      test/reporting tooling.

  `screenshots/`                      Screenshots captured for relevant
                                      failures or checkpoints.

  `traces/`                           Playwright trace files used for
                                      investigation.

  `logs/`                             Relevant execution and diagnostic
                                      logs.
  -----------------------------------------------------------------------

Only include files that the execution actually generates. Do not create
empty placeholder files or folders for unavailable artifacts.

### 6.2 Execution record requirements

Each run summary and its structured results should identify, where
applicable:

-   Run ID and execution date/time, including timezone.
-   Azure DevOps User Story ID and relevant Acceptance Criteria.
-   Azure DevOps Test Case ID or approved draft reference.
-   Automation test name or identifier.
-   Result status: `Passed`, `Failed`, `Blocked` or `Not Run`.
-   Expected result and observed actual result.
-   Environment, application build/version and relevant configuration.
-   Tester or execution identity.
-   Failure classification: product, automation, test data or
    environment.
-   Defect reference, investigation reference or blocker disposition.
-   Repository-relative evidence paths.

A result must describe observed behavior. Do not mark a test `Passed`
because the script completed without an assertion failure if the
intended behavior was not actually verified.

### 6.3 Evidence naming

Use descriptive filenames that include the test identity and, where
useful, the step or failure context.

Examples:

``` text
screenshots/
├── TC-12345-login-invalid-password.png
└── TC-12346-checkout-payment-error.png

traces/
└── TC-12345-login-invalid-password.zip

logs/
└── execution.log
```

Use the actual Azure DevOps Test Case ID when available. Before an ID is
assigned, use the approved draft reference. Never invent an ADO ID.

### 6.4 Retention and history

-   Treat each execution run as a separate historical record.
-   Do not replace evidence from a previous run with evidence from a
    later run.
-   Keep the run summary and results linked to the relevant review
    package or User Story.
-   Follow the project's repository retention and access policies for
    large trace files and other generated artifacts.
-   If an artifact is intentionally excluded from Git due to size or
    policy, record an accessible reference and preserve the link to the
    run and test result.

## 7. Naming conventions

  ---------------------------------------------------------------------------
  Artifact                Convention              Example
  ----------------------- ----------------------- ---------------------------
  User Story folder       `US-<ADO-ID>`           `US-1234/`

  Checklist item          `CHK-<number>`          `CHK-001`

  Test Case               ADO system-assigned ID; `TC-12345`
                          draft reference before  
                          assignment              

  Execution run           `RUN-YYYYMMDD-XXX`      `RUN-20261229-001`

  Markdown files          lowercase kebab-case    `requirement-analysis.md`

  Review record           descriptive name plus   `test-case-review-v2.md`
                          revision                
  ---------------------------------------------------------------------------

Identifiers must follow the applicable project and Azure DevOps
configuration. Examples in this document are illustrative, not
preassigned IDs.

## 8. Configuration and secrets

-   Commit safe example configuration only, such as
    `appsettings.example.json`.
-   Keep local environment-specific configuration out of Git when it
    contains sensitive or machine-specific values.
-   Store credentials, tokens, passwords, connection strings and other
    secrets in an approved secret store or secure environment variables.
-   Never include secrets or sensitive personal data in test data, logs,
    screenshots, traces, reports or commit history.
-   Ensure `.gitignore` excludes local secrets, build outputs and
    temporary files while retaining intentional source artifacts.
-   The `.vscode/mcp.json` file must not contain a hard-coded personal
    access token or other credential. Use the approved secure
    authentication mechanism.

## 9. Azure DevOps and repository traceability

Use Azure DevOps as the source of truth for User Stories, Acceptance
Criteria and reusable Test Case work items. Use the repository for
version-controlled workflow guidance, test-design artifacts, automation
source code and execution records.

Maintain these traceability relationships:

``` text
Azure DevOps User Story
    └── Acceptance Criteria
          └── Azure DevOps Test Case (TC)
                └── Repository Execution Run (RUN)
                      ├── Actual result and status
                      └── Evidence references
```

For each repository artifact, include the relevant ADO work-item links
or IDs. For each execution result, retain the Test Case reference so
that a reviewer can trace the result back to the approved requirement.

Do not assume that a file's presence in Git means the corresponding
Azure DevOps work item has been created or approved. Verify ADO
operations and retain their returned IDs and links.

## 10. Document maintenance

Update this document when the repository structure changes. Keep changes
proportionate to the MVP.

A structural change must not silently move or remove historical
execution evidence or break traceability. Update affected references and
review the impact on Copilot instructions, Skills, automation
configuration and `.gitignore`.

## Document control

  -----------------------------------------------------------------------
  Field                               Value
  ----------------------------------- -----------------------------------
  Document                            Repository Structure

  Applies to                          AI-QC-Framework repository and its
                                      test artifacts

  Related documents                   `qc-workflow.md`,
                                      `test-case-review-checklist.md`,
                                      `test-case-standards.md`,
                                      `automation-architecture.md`,
                                      `playwright-guidelines.md`,
                                      `definition-of-ready.md`,
                                      `definition-of-done.md`

  Status                              Proposed
  -----------------------------------------------------------------------
