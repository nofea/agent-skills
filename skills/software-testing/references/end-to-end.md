# End-to-end and UI tests

These are the slowest and most fragile tests, so keep them for a few journeys that would really hurt if they broke, such as signing in, paying or saving work. Test the variations lower down.

## Tools

Use what the project has. If it has nothing, propose one and ask:

| Target | Usual choice |
| --- | --- |
| Web | Playwright |
| Android | Espresso or Compose UI tests, or Maestro for whole flows |
| iOS | XCUITest, or Maestro |
| React Native, Flutter | Maestro or Detox, or Flutter's `integration_test` |
| Desktop | The UI toolkit's own test support first |
| Games | The engine's test runner, plus a headless smoke test of the shipped build |

## Writing them

- **Find elements as a user would:** by role, label or visible text. Use a test ID when there's no good label. Avoid CSS paths and positions.
- **Wait for a state, never for a fixed time.** Use assertions that retry, such as Playwright's `await expect(locator).toBeVisible()`.
- **Set up through the API,** then test one journey through the UI. Sign in once and reuse the session, except in the sign-in test.
- **Give each test its own account and data,** so tests can run in parallel.
- **Stub third parties** such as payment and email, or use their official sandbox.
- **Check the outcome,** not only the success message. Reload the page and confirm that the change was saved.
- **Cover one failure** in each critical journey, such as a declined card or a lost connection.

## Accessibility and appearance

- Add an automated accessibility check to the main screens, such as axe for the web. It finds only some of the problems, so say that manual checks are still needed.
- Use screenshot comparisons sparingly, in a fixed environment. Fonts and rendering differ between machines.

## Running and debugging

- Run headless, against a local or test build. Never run against production unless the user asks for a read-only smoke test there.
- Save a trace, screenshot and log when a test fails, and look at them before changing anything. They can contain tokens, so don't commit them.
- If a retry makes a test pass, it's [flaky](regression.md#flaky-tests). Report it that way, not as a pass.
- Stop the servers and browsers you started, and only those.
