# Process & Reflections

## My Approach

My first step was to explore the application manually before writing 
a single line of code. I navigated through every section — login, 
appointments, billing, and profile — using Playwright's codegen tool 
to record interactions and capture real selectors. This gave me a 
realistic picture of the app's behavior before committing to any 
test design.

I chose GitHub Wiki for test plan documentation because it's 
publicly accessible, version-controlled alongside the code, and 
requires no additional tooling for reviewers to access (I was also thinking about testrail or testlink) but went for visibility on this one.

For the automation framework I used Playwright with TypeScript and 
the Page Object Model pattern. This keeps test logic separate from 
selector definitions, making the suite easier to maintain as the UI evolves.

## Discoveries During Exploration

- The login flow uses **OAuth2 with PKCE** — navigating to `/hub/login` 
  triggers a redirect to `/patients/login?redirect_uri=...` before 
  showing the email/password form. This required a two-step `goto()` 
  in the LoginPage object.

- The app has **two visually similar buttons** on the login flow: 
  "Log In" (landing page) and "Log in" (form submit). The casing 
  difference caused locator conflicts that required `exact: true` matching.

- Billing payments are handled through **Stripe iframes**, which adds 
  complexity to automation since each card field lives in a separate 
  sandboxed iframe with dynamic names.

- Running tests in parallel triggered **rate limiting** on the staging 
  server, causing intermittent errors on the invalid password test and overall test, this is blocker on automation. 
  This was partially resolved by enforcing serial execution with 
  `test.describe.configure({ mode: 'serial' })`.
this was just a temporary solution because I also got blocked by the server for a period of time initially 15min so that delayed my worked on testing.
- The staging server applies **rate limiting** on repeated 
  login attempts, causing temporary blocks of 15+ minutes as mentioned when we go multiple time trying an incorrect sign in process.
- OAuth redirect timing is significantly slower in CI runners
  than on local machines.
- These constraints make fully automated CI runs impractical 
  against this staging environment without a dedicated test 
  account or API-level authentication bypass

**Decision:** Tests are validated locally and the CI pipeline 
is configured for manual trigger only, preventing accidental 
rate limiting during development.

## Difficulties & How I Solved Them

| Difficulty | Solution |
|---|---|
| OAuth redirect breaking locators | Used `waitForURL` + `waitFor visible` chain |
| Two buttons with similar names | Used `exact: true` on getByRole |
| `getByText` strict mode violations | Scoped to `.select-list-option` container |
| Parallel tests causing rate limiting | Enforced serial mode per describe block |
| Stripe iframes in billing | Used `contentFrame()` to access iframe content |
| Dynamic `redirect_uri` in URL | Used regex patterns instead of exact URL matching |

## What I Would Do With More Time

- Add **logout test** and session expiry validation
- Add **visual regression testing** with Playwright screenshots
- Implement **test data cleanup** — appointments created during tests 
  should be cancelled after the suite runs
- Add **API-level tests** for billing using the network tab discoveries
- Enable the **GitHub Actions CI pipeline** with proper secrets management
  for credentials
- Expand billing tests with a **Stripe test card** (4242 4242 4242 4242) 
  for a full successful payment flow, was not able to add one in the process

## Overall Reflections

The most valuable part of this exercise was the exploratory phase. 
The codegen tool revealed behaviors I wouldn't have anticipated from 
reading the product description alone — particularly the OAuth flow 
and the Stripe iframe structure. Writing the test plan before automating 
helped me stay focused on coverage rather than getting lost in 
implementation details.