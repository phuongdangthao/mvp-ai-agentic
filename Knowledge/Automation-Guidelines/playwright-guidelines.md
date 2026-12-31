# Playwright Guidelines (C# and NUnit)

## 1. Purpose and scope

These guidelines define how to write and maintain browser tests using **Microsoft.Playwright for .NET** with **NUnit**. They complement [automation-architecture.md](automation-architecture.md), which defines framework responsibilities and project structure.

The Playwright implementation must also follow [qc-workflow.md](../qc-workflow.md), [definition-of-done.md](../definition-of-done.md), [test-case-standards.md](../test-case-standards.md), and [test-case-review-checklist.md](../test-case-review-checklist.md). Scripts implement approved Test Cases and their expected results; they do not create or change product behavior, requirements or scope.

## 2. Locators

- Prefer locators that reflect the user-facing interface: `GetByRole`, `GetByLabel`, `GetByPlaceholder`, and `GetByText` when the text is a stable part of the behavior.
- Prefer accessible roles and names for controls. This also encourages an accessible application.
- Use stable test IDs when a control has no reliable user-facing locator or when the UI contract calls for a test hook.
- Avoid brittle CSS/XPath chains, generated class names, positional selectors, and selectors tied to styling or DOM structure.
- Scope locators to a page section or component when the same label appears more than once.
- Keep locator definitions in the relevant page or component object, not scattered through tests.
- Use locator filters and explicit expectations to disambiguate instead of choosing the first match without justification.

Example:

```csharp
private ILocator SaveButton => _page.GetByRole(AriaRole.Button, new() { Name = "Save" });
```

## 3. Waiting and synchronization

- Rely on Playwright's auto-waiting and web-first assertions for expected UI state.
- Do not use fixed sleeps (`Task.Delay`) to wait for the application. Wait for a specific locator state, URL, response, or other observable condition.
- Wait for the condition the test needs, such as a success message becoming visible or a button becoming enabled.
- Avoid `WaitForLoadStateAsync(LoadState.NetworkIdle)` as a universal synchronization step; applications with polling or persistent connections may never become idle.
- Use explicit navigation or response waits only when the behavior under test requires them.
- Set timeouts centrally and keep test-level overrides rare, narrow, and explained.

## 4. Assertions

- Use NUnit assertions as the standard for test outcomes. Use Playwright locator actions and explicit waits for synchronization.
- Assert observable behavior that corresponds to the approved expected result: visible content, enabled state, URL, or user-visible result.
- Keep assertions in test code so each test clearly states why it passes or fails.
- Map assertions to the approved Test Case ID and its requirement basis; do not add an expectation that is unsupported by the test basis without documenting and reviewing the gap.
- Avoid asserting implementation details such as internal class names, hidden fields, or framework state unless that is explicitly the test objective.
- Include useful assertion messages when the mismatch would otherwise be unclear.
- Avoid assertions that are weaker than the requirement, such as checking only that a page loaded when the scenario requires a completed transaction.

Example:

```csharp
Assert.That(
    await accountPage.IsLoadedAsync(),
    Is.True,
    "Account page should be displayed after successful sign-in.");
Assert.That(
    await accountPage.HeadingTextAsync(),
    Is.EqualTo("Account"),
    "The account page heading should identify the active page.");
```

## 5. Page Object Model

- Keep page and component locators private or otherwise encapsulated.
- Provide methods that express user actions and meaningful state, rather than exposing raw locators for every control.
- Keep page objects focused; compose smaller component objects for reusable menus, dialogs, tables, and navigation regions.
- Do not put test assertions, NUnit attributes, or test-specific branching in a page object.
- Do not let a page object silently perform unrelated setup or navigate through multiple unrelated workflows.
- Return a different page object when an action moves to a distinct page, or return a meaningful result model when that best fits the interaction.
- Pass `IPage` or a narrowly scoped `ILocator` into objects; page objects do not create or own the browser lifecycle.

Example:

```csharp
public sealed class SignInPage
{
    private readonly IPage _page;
    private ILocator UserName => _page.GetByLabel("User name");
    private ILocator Password => _page.GetByLabel("Password");
    private ILocator Submit => _page.GetByRole(AriaRole.Button, new() { Name = "Sign in" });

    public SignInPage(IPage page) => _page = page;

    public async Task<AccountPage> SignInAsync(string userName, string password)
    {
        await UserName.FillAsync(userName);
        await Password.FillAsync(password);
        await Submit.ClickAsync();
        return new AccountPage(_page);
    }
}
```

## 6. Browser and test lifecycle

- Use a fresh `IBrowserContext` and `IPage` per test to isolate cookies, local storage, and session state.
- Launch the browser once per fixture or worker only when each test still receives an isolated context and teardown is reliable.
- Close pages/contexts and dispose `IPlaywright` and browser resources in teardown, including when setup partially fails.
- Do not use a static shared `IPage` or share a context across parallel tests.
- Choose browser, channel, and headless settings through configuration so local and CI runs use an intentional, reproducible setup.
- Use NUnit setup/teardown at the narrowest practical scope and avoid inheritance hierarchies that obscure lifecycle behavior.
- After setup or teardown, preserve enough result context to distinguish product failures from automation, test-data and environment failures.

## 7. Forms, dialogs, and browser events

- Use Playwright's native locator actions for filling, selecting, checking, uploading, and clicking controls.
- Register event waits before the action that triggers a popup, download, navigation, or response.
- Handle dialogs explicitly when they are part of the expected behavior; otherwise configure a clear default policy to avoid hidden hangs.
- For downloads, verify the expected file and capture it using a controlled artifact path; do not rely on machine-specific download folders.
- Avoid direct JavaScript evaluation for ordinary interactions. Use it only when the behavior cannot be exercised through supported browser APIs and document why.

## 8. Network and API use

- Mock or intercept network calls only when isolation is intentional and the Test Case's purpose remains valid.
- Do not mock the system behavior that the test is meant to verify.
- For API-assisted setup, keep setup separate from UI assertions and record enough context to diagnose setup failures.
- Wait for a specific request/response when it is part of the behavior; avoid broad network-idle waits.
- Never include authorization tokens, passwords, or sensitive payloads in logs or artifacts.

## 9. Test data and environment

- Use approved environment configuration and synthetic or authorized test data.
- Create unique data for tests that write to shared systems and clean up when safe and supported.
- Make environment assumptions explicit, including base URL and required feature or account state.
- Do not hard-code secrets, personal data, or machine-specific paths in tests.
- Ensure a test failure distinguishes unavailable environment or invalid setup from an application behavior failure.

## 10. Reliability and maintainability

- Make tests independent of execution order and rerunnable from a clean state.
- Remove duplicated interaction logic through page/component objects or focused helpers, not generic wrappers that hide Playwright behavior.
- Keep methods short and name them for the user action or state they represent.
- Use asynchronous Playwright APIs consistently; do not block on `.Result` or `.Wait()`.
- Avoid broad catch blocks that swallow Playwright or assertion errors.
- Do not add automatic retries to mask unstable locators, synchronization defects, or product issues.
- Review flaky tests using traces and evidence, then fix the underlying synchronization, data, or isolation problem.
- At most two Gate 03 correction cycles are allowed for a failed script review. Escalate unresolved failed items after two cycles or immediate ambiguity, product risk and scope decisions to the QC assigned to the User Story.
- Re-run `review-test-scripts` against the exact changed artifact after an approved requirement or scope change.

## 11. Diagnostics and evidence

- On failure, retain the test name, exception, browser/OS and build/environment details required by the execution record.
- Capture a screenshot and Playwright trace for failed tests when the project configuration supports it and the artifacts do not expose sensitive data.
- Attach artifacts to the NUnit result or CI report using the team's reporting convention.
- Prefer trace artifacts for diagnosing action timelines, locator resolution, and network activity; review and redact sensitive data before sharing externally.
- Keep artifact naming unique across parallel tests and include the Test Case ID or draft reference where practical.
- Follow the repository structure and artifact naming convention defined by the project. Do not define a competing evidence location inside the automation framework.
- Record a separate execution result for every run: actual result, status (`Passed`, `Failed`, `Blocked` or `Not Run`), tester, timestamp, environment/build and repository-relative evidence reference.
- For a failed run, link the affected requirement and Test Case, retain sufficient evidence and create a defect draft only through the approved defect workflow.

## 12. Review checklist
- [ ] The test maps to an approved Test Case ID and expected result.
- [ ] Locators are user-facing or intentionally stable test IDs.
- [ ] Synchronization uses observable conditions rather than fixed delays.
- [ ] Assertions verify the required user-visible outcome.
- [ ] Page objects encapsulate UI details and do not contain test assertions.
- [ ] Browser context and test data are isolated.
- [ ] Configuration and secrets follow project policy.
- [ ] Failure diagnostics and required evidence are available.
- [ ] The test can run independently and does not rely on ordering or retries.
- [ ] `Is Automated?` and `Is Implemented?` are current in the reusable test-case record and are not confused with execution status.
- [ ] Open Questions affecting the behavior are `Resolved` or have a human reasoned `Remove` disposition; no unresolved question is assumed to be approved.
- [ ] The exact script version and `review-test-scripts` outcome are linked to the Gate 03 record.
- [ ] Any review correction or escalation is recorded against the exact artifact version.

## Document control

| Field | Value |
|---|---|
| Document | Playwright Guidelines (C# and NUnit) |
| Applies to | Browser automation implementation and review |
| Related documents | `../qc-workflow.md`, `../definition-of-done.md`, `../test-case-standards.md`, `../test-case-review-checklist.md`, `automation-architecture.md` |
| Status | Proposed |
