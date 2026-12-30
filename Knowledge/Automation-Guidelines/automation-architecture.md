# Automation Architecture

## 1. Purpose

Define the structure and design rules for the project's automated test framework. The framework uses **C#**, **NUnit**, **Playwright for .NET**, the **Page Object Model (POM)**, and object-oriented design principles.

The architecture should make tests readable as business behavior, keep browser mechanics reusable, and make failures diagnosable. Test code verifies approved requirements; it must not redefine product behavior or expected results.

This document is subordinate to [qc-workflow.md](../qc-workflow.md), [definition-of-done.md](../definition-of-done.md), [definition-of-ready.md](../definition-of-ready.md), [test-case-standards.md](../test-case-standards.md), and [test-checklist.md](../test-checklist.md). Where project-specific automation conventions differ, preserve the global lifecycle, traceability, approval, open-question, evidence and change-control rules.

## 2. Core principles

- Use NUnit for test discovery, lifecycle, assertions, and test categorization.
- Use Playwright .NET for browser automation and browser context isolation.
- Use POM to represent pages and meaningful page components.
- Apply OOP through clear responsibilities, encapsulation, composition, and small abstractions.
- Keep test intent in test classes and UI interaction details in page or component objects.
- Prefer explicit, user-visible behavior and resilient locators over implementation details.
- Make configuration and test data external to test logic where practical; never store secrets in source control.
- Keep each test independent, deterministic, and traceable to an approved test case or scenario.
- Treat automation as implementation of an approved scenario. Do not infer behavior from unresolved requirements or open questions.
- Keep reusable test-case fields separate from execution: `Is Automated?` means suitability, `Is Implemented?` means script status, and run status is recorded only in the execution record.

## 3. Recommended solution structure

Start with one test project for an MVP. It keeps responsibilities clear through folders rather than adding project boundaries before they provide a practical benefit. Split the framework and tests into separate projects only when the suite grows and the boundary improves reuse, build isolation or ownership.

```text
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

| Area | Responsibility |
|---|---|
| `Tests` | NUnit test cases, scenario flow, and assertions about outcomes. |
| `Fixtures` | NUnit setup and teardown, browser/context/page lifetime, and shared test infrastructure. |
| `Pages` | Page objects that expose meaningful page actions and state. |
| `Pages/Components` | Reusable UI sections with their own locators and behavior. |
| `Actions` | Reusable workflow operations that coordinate pages or components when a page object would mix unrelated flows. |
| `Configuration` | Typed configuration loading and validation. |
| `Models` | Typed test inputs and domain data objects. |
| `TestData` | Explicit, environment-independent test inputs and fixtures. |
| `Utilities` | Small cross-cutting helpers that do not own business or page behavior. |

Do not create a project or helper solely to follow the diagram. Add abstractions when they clarify ownership, reduce meaningful duplication or provide a stable boundary.

You may split the framework into multiple projects later, for example `TestAutomation.Framework` and `TestAutomation.Tests`, but keep the folder responsibilities and repository naming consistent as the solution grows.

## 4. Object responsibilities

### NUnit test classes

- Express one scenario or a small cohesive group of scenarios.
- Arrange the required data, call page/component methods, and assert observable outcomes.
- Use `[Test]`, `[TestCase]`, `[Category]`, and other NUnit attributes consistently.
- Include the Test Scenario ID and Test Case ID explicitly in test metadata or the project's traceability mechanism.
- Avoid direct locator operations and long sequences of low-level Playwright calls.

### Test identity convention

Use stable IDs from the approved test basis. Do not invent Azure DevOps or requirement IDs that conflict with system-assigned identifiers.

```csharp
[Test]
[Category("Smoke")]
[Description("TC-001 | TS-001")]
public async Task Valid_user_can_open_the_account_page()
{
}
```

- `TC-*` identifies the reusable Test Case.
- `TS-*` identifies the approved Test Scenario.
- When a test covers multiple scenarios or cases, list every controlled mapping in the traceability record instead of hiding it in the method name.
- Keep test method names readable and scenario-specific; IDs are metadata and traceability links, not replacements for clear test names.

### Page objects

- Represent one page or a meaningful UI component.
- Own locators and encapsulate interaction details.
- Expose task-oriented methods such as `SignInAsync` or `OpenOrderAsync`, with clear inputs and outcomes.
- Expose state needed by a test through meaningful methods or properties, such as `IsLoadedAsync` or `HeadingTextAsync`.
- Do not contain NUnit assertions, test-case branching, or unrelated application workflows.
- Receive dependencies such as `IPage` through constructors rather than creating browsers themselves.

### Fixtures and browser infrastructure

- Own setup and cleanup with NUnit lifecycle attributes or a deliberate base fixture.
- Create and dispose Playwright resources at the scope required by isolation and parallelism.
- Keep browser launch options, base URL, timeouts, and tracing policy in a centralized configuration boundary.
- Capture diagnostics on failure and attach them to the test result when supported by the reporting setup.
- Avoid mutable global state and shared browser pages between tests.

### Models, services, and helpers

- Use typed models for structured input and output rather than loosely coupled string collections.
- Keep API or database setup behind a service boundary; do not bury it in page objects.
- Keep helpers small and cohesive. If a helper has product-specific meaning, place it with the relevant page, component, or service.

## 5. Example flow

The following illustrates the intended separation; adapt names and APIs to the installed Playwright and NUnit versions.

```csharp
public sealed class SignInTests : UiTestBase
{
    [Test]
    [Category("Smoke")]
    [Description("TC-001 | TS-001")]
    public async Task Valid_user_can_open_the_account_page()
    {
        var signInPage = new SignInPage(Page);
        var accountPage = await signInPage.SignInAsync("standard-user", "configured-secret");

        Assert.That(await accountPage.IsLoadedAsync(), Is.True);
        Assert.That(await accountPage.HeadingTextAsync(), Is.EqualTo("Account"));
    }
}
```

The test communicates the scenario and checks the result. `SignInPage` owns the form locators and sign-in interaction; `AccountPage` owns account-page state. Credentials should come from the approved secret/configuration mechanism, never a committed literal.

## 6. NUnit lifecycle and isolation

- Prefer one fresh browser context and page per test. A browser process may be shared only when contexts remain isolated and lifecycle is reliable.
- Do not share mutable test data or authenticated state between tests unless a documented fixture explicitly guarantees isolation.
- Use asynchronous setup and teardown for Playwright resources, and always dispose resources even after a failure.
- Keep fixture setup limited to infrastructure and prerequisites. Scenario-specific actions belong in the test or a page object.
- Enable parallel execution only after confirming that test data, environment state, downloads, and artifacts are isolated.
- Use NUnit parameterization for compact variations of the same behavior. Use separate tests where setup, intent, or expected outcomes differ materially.
- Keep test identity, scenario/Test Case ID, environment/build and evidence convention stable enough for review and traceability.

## 7. Configuration and test data

- Centralize environment-specific values such as base URL, browser choice, headless mode, and timeout policy.
- Validate required configuration early and report a clear setup failure when it is absent or invalid.
- Keep secrets in environment-provided or approved secret-store values. Do not log secret values.
- Keep test data explicit, minimal, and independent. Use unique values when tests create persistent records.
- Prefer stable fixtures and supported APIs for data setup when they are part of the approved test architecture; verify the user-visible behavior through the UI when the scenario requires it.
- Use synthetic or authorized data. Never expose credentials, tokens, personal data or sensitive payloads in source, logs or artifacts.

## 8. Traceability, diagnostics, and failure handling

- Map each automated test to the approved Test Scenario, Test Case and Acceptance Criterion using the project's agreed ID convention.
- Record the exact automation artifact version and the `review-test-scripts` result used for Gate 03. A passing AI checklist records `Passed — AI Checklist`; it is not human approval.
- For every execution, keep actual result, status, tester, timestamp, environment/build, evidence and defect reference in the execution record. Do not add execution outcomes to the reusable test-case definition.
- Keep checklist outcomes and execution outcomes separate:

| Record type | Exact status |
|---|---|
| Gate 02–04 AI review | `Passed — AI Checklist` or a failed checklist result during correction |
| Gate 02–04 QC escalation disposition | Approved by the assigned QC, or a recorded corrective disposition against the exact artifact version |
| Execution result | `Passed`, `Failed`, `Blocked` or `Not Run` |

- Record test name, result, environment/build, and relevant scenario ID in execution output.
- Capture screenshots, traces, logs, or video according to the project's evidence policy; retain artifacts for failed tests and any required audit evidence.
- Preserve the original failure. Cleanup or artifact-collection errors should be reported without hiding the test's primary failure.
- Distinguish product failures from automation, test data, and environment failures in the execution record.
- Do not add retries as a substitute for fixing flaky behavior. If retries are enabled for diagnosis or infrastructure recovery, report the first failure and retry outcome clearly.

## 9. Dependency and change control

- Keep .NET, NUnit, and Microsoft.Playwright package versions managed and review upgrades for compatibility.
- Commit the lock/version management files used by the repository.
- Changes to framework conventions must preserve test traceability, isolation, and evidence requirements from the QC workflow.
- Add a new shared abstraction only when its owner, scope, and benefit are clear to maintainers.
- After an approved requirement or scope change, update the earliest affected scenario, test case and automation; re-run `review-test-scripts` for the changed automation artifact.
- Make at most two correction cycles for a Gate 03 failure. Escalate ambiguity, product risk or scope decisions immediately, and escalate unresolved failed concerns after two cycles to the QC assigned to the User Story.
- Do not alter approved requirements or scope, mark Open Questions `Resolved` or `Remove`, or infer missing product behavior. Those decisions belong to authorized human roles.

## 10. Definition of a maintainable automation change

An automation change is ready for review when:

- it implements an approved scenario and expected result;
- responsibilities follow the boundaries in this document;
- tests are isolated and use approved configuration and data practices;
- failures provide enough context to diagnose the outcome;
- relevant formatting/build/smoke checks required by the repository are complete; and
- scenario-to-script traceability is recorded;
- `Is Automated?` and `Is Implemented?` use the test-case-standard values and remain distinguishable from execution status;
- the exact artifact version and Gate 03 review outcome are linked; and
- no unresolved open question is silently used as approved behavior.

## Document control

| Field | Value |
|---|---|
| Document | Automation Architecture |
| Applies to | Automated test-framework structure and maintainability |
| Related documents | `../qc-workflow.md`, `../definition-of-done.md`, `../definition-of-ready.md`, `../test-case-standards.md`, `../test-checklist.md`, `playwright-guidelines.md` |
| Status | Proposed |
