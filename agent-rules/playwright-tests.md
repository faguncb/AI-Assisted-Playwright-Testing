# Writing Playwright tests

## Locators
- Prefer `getByRole`, then `getByLabel`, `getByText`, `getByTestId`. Use CSS or XPath only when nothing user-facing exists, with a comment saying why.
- Narrow with chaining and `.filter({ hasText })` instead of indexes.
- Get locators from `playwright-cli` (`generate-locator`), not by guessing.

## Assertions
- Use web-first assertions that wait: `await expect(loc).toBeVisible()`, `toHaveText`, `toHaveURL`.
- Never `expect(await loc.isVisible()).toBe(true)`. It does not wait.
- Every test asserts the outcome named in the acceptance criteria. Navigating and clicking without an `expect` does not count.
- Never weaken or delete an assertion to get a pass. If the app and the test disagree, stop and report the difference.

## Structure
- Start each spec with: `// ticket: PROJ-123` and `// spec: specs/PROJ-123.md`
- Tag every test: `test('...', { tag: '@PROJ-123' }, async ({ page }) => {})`
- Use `test.step()` named after the plan's steps, so the report reads like the plan.

## Done means
- `npx playwright test --grep @PROJ-123 --repeat-each=3` passes.
- `npx tsc --noEmit` is clean, and every Playwright call is awaited.