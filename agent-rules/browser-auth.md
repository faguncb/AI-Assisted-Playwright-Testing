# Browser sessions and authentication
The saved session belongs to a real account. Act accordingly.

- Start every browser session with: `playwright-cli state-load playwright/.auth/user.json`
- If a page shows a login form, SSO redirect, or MFA prompt: stop, report the URL, and ask for the session to be refreshed. Never type usernames, passwords, or codes. Never try to get around MFA.
- Never print, copy, summarize, or commit anything in `playwright/.auth/` or any value read from `TEST_USER` / `TEST_PASSWORD`.
- Never put cookie-list, cookie-get, localstorage-get, or state-save output into a message, a ticket comment, or any file outside `playwright/.auth/`.
- Use named sessions (`-s=`) only with state files this repo's setup project created. Never load a state file from anywhere else.
- No destructive actions (delete, revoke, pay, email real people) unless the ticket requires it and the test created the data.
- When finished: `close` browsers the CLI launched, `detach` from browsers it attached to.