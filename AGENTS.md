# Test repo: staging.example.edu
Playwright end-to-end tests for [Your App]. Tests run against staging,
locally and in GitHub Actions on every pull request.

## Commands
- Refresh auth: `npx playwright test --project=setup`
- Run one ticket: `npx playwright test --grep @PROJ-123`
- Debug a failure: `PLAYWRIGHT_HTML_OPEN=never npx playwright test --debug=cli` then `playwright-cli attach`

## Ground rules
- Browser work uses `playwright-cli`. Do not use the Playwright MCP server.
- Staging only: `https://staging.example.edu`. Never open a production host.
- Before opening any browser, read `agent-rules/browser-auth.md`.
- Before writing or editing anything in `tests/`, read `agent-rules/playwright-tests.md`.
- Plans go in `specs/`, tests go in `tests/`, one of each per ticket.
- Every new test ships in a pull request with its plan. Never push to main.

## Tracker
- Tickets are GitHub Issues in this repository (GitHub MCP).
- After a run, comment on the issue: each acceptance criterion with pass/fail, the spec path, and the pull request link.
- Never close or reopen the issue. A person does that.
- Reference the issue number in the PR description (e.g., "Closes #42").