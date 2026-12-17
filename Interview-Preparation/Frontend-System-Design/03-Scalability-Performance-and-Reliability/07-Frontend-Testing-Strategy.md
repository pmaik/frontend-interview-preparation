# Frontend Testing Strategy

## Overview

A scalable testing strategy provides confidence in behavior without making every change slow or fragile. Choose tests based on risk and the type of failure they catch.

| Test | Purpose | Tools |
|---|---|---|
| Unit | Pure logic, formatting, reducers | Jest or Vitest |
| Component/integration | User behavior and API interactions | React Testing Library, MSW |
| End-to-end | Critical browser flows | Playwright or Cypress |
| Contract | API compatibility | Schema or contract tests |
| Visual/accessibility | UI regressions and semantics | Storybook, axe |

## Example: testing a report filter

Test the behavior visible to the user, not internal state or hook implementation. Mock network responses at the HTTP boundary for integration tests; cover loading, empty, success and failure states.

```tsx
// Assumes the test runner, jest-dom and user-event are configured.
render(<ReportFilters onApply={onApply} />);
const user = userEvent.setup();
await user.type(screen.getByRole('textbox', {name: /search/i}), 'sales');
await user.click(screen.getByRole('button', {name: /apply/i}));
expect(onApply).toHaveBeenCalledWith('sales');
```

## CI strategy

Run lint, type checks and fast tests on every pull request. Run critical E2E flows against a preview or test environment. Use deterministic fixtures, isolated accounts and explicit waits for observable conditions. Avoid arbitrary sleeps. Track flaky tests and fix their root causes. Coverage is a signal, not a target that guarantees correctness.

## Interview follow-ups

**What should be E2E tested?** High-value flows such as login, report creation and checkout. Keep broad edge-case coverage in faster integration tests.

**What is the difference between mocking fetch and MSW?** MSW intercepts network requests, allowing more of the real application data layer to run.

**How do you improve coverage from 65% to 80% meaningfully?** Prioritize risky untested branches and user workflows, then measure coverage alongside regression outcomes.
