## Fixed
- Dashboard e2e suites that opt into the 60s startup timeout now also give `afterAll` teardown the same budget, preventing the default 5s hook timeout from failing CI while `app.stop()` closes Chromium and the gateway.

## Verification
- CI `test` job on `main` (run 51982895769) failed in `web/e2e/apiKeys.test.ts` with `a beforeEach/afterEach hook timed out` after the final test; the suite now applies `SLOW` to `afterAll` in `apiKeys.test.ts` and `mobileDropdowns.test.ts`.
- `bun test e2e/` via the repository CI `test` job.
