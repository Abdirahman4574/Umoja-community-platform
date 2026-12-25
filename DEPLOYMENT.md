# Deployment Record

> Complete this document with the exact settings and actions your team actually used. Do not invent successful checks. Never paste secret values, API keys, passwords, database URIs or JWT secrets here.

## 1. Deployment details

| Item | Actual value |
|---|---|
| GitHub repository | `REPLACE_WITH_REPOSITORY_URL` |
| Default branch | `REPLACE_WITH_BRANCH` |
| Render API URL | `REPLACE_WITH_RENDER_API_URL` |
| Vercel web URL | `REPLACE_WITH_VERCEL_URL` |
| Deployment date | `YYYY-MM-DD` |
| Team / cohort | `REPLACE_WITH_TEAM_NAME` |

## 2. CI and branch protection

1. Added `.github/workflows/ci.yml` in a pull request.
2. Opened the repository's **Actions** tab and confirmed the workflow ran.
3. Confirmed the required checks passed.
4. Opened **Settings → Branches** (or repository rulesets).
5. Protected the default branch:
   - Require a pull request before merging.
   - Require the CI status check(s) to pass.
   - Require branches to be up to date where appropriate.
   - Restrict force pushes and deletion.
6. Recorded the actual rule/check names: `REPLACE_WITH_CHECK_NAMES`.

**Evidence:** `REPLACE_WITH_PULL_REQUEST_AND_ACTIONS_LINKS`

## 3. Render API deployment

1. Created a Render Web Service and connected the cohort GitHub repository.
2. Set the service root directory and build/start commands to match the actual API package.
3. Added required environment variables in the Render dashboard.
4. Generated new, unique production JWT secrets. Development secrets were not reused.
5. Set `ENABLED_MODULES` to an empty value for the first deployment.
6. Deployed and checked:

```text
https://REPLACE_WITH_API_HOST.onrender.com/api/health
```

Expected response:

```json
{"status":"ok"}
```

7. Set `WEB_URL` to the deployed Vercel origin after the web deployment was available.

### Render settings record

| Setting | Value (do not include secret values) |
|---|---|
| Service name | `REPLACE` |
| Root directory | `REPLACE` |
| Runtime | `Node` / `Docker` / `REPLACE` |
| Build command | `REPLACE` |
| Start command | `REPLACE` |
| Health-check path | `/api/health` |
| `NODE_ENV` | `production` |
| `ENABLED_MODULES` initial value | empty |
| `WEB_URL` | `REPLACE_WITH_VERCEL_ORIGIN` |
| MongoDB variable name | `REPLACE_WITH_VARIABLE_NAME` |
| JWT secret variable names | `RECORD_NAMES_ONLY` |

**Health check result and date:** `REPLACE_WITH_ACTUAL_RESULT`

## 4. Vercel web deployment and API rewrite

1. Imported the repository into Vercel.
2. Set the Root Directory to the actual web application directory.
3. Set install/build commands and output directory to match the Vite app.
4. Set `VITE_ENABLED_MODULES` to an empty value.
5. Configured the `/api/*` rewrite to the Render API.
6. Deployed and tested account registration and sign-in.
7. Confirmed requests from the web app reached the API and database.

### Vercel settings record

| Setting | Value |
|---|---|
| Project name | `REPLACE` |
| Root directory | `apps/web` (confirm actual setting) |
| Framework preset | Vite (confirm) |
| Build command | `REPLACE` |
| Output directory | `dist` (confirm) |
| `VITE_ENABLED_MODULES` initial value | empty |
| API rewrite destination | `https://REPLACE_WITH_API_HOST.onrender.com/api/:path*` |

**Registration/sign-in result and date:** `REPLACE_WITH_ACTUAL_RESULT`

## 5. Module-by-module release log

Keep the backend and frontend flags synchronized. Backend changes require the Render service to restart/redeploy; frontend changes require a Vercel redeployment so the Vite build receives the new flag.

| Release order | Module | Backend flag | Frontend flag | Live smoke test | Result / evidence |
|---:|---|---|---|---|---|
| 1 | Events | `events` | `events` | Create/view event and RSVP | `NOT RUN` |
| 2 | Learning | `learning` | `learning` | Complete course and verify profile skill | `NOT RUN` |
| 3 | Work | `work` | `work` | Post gig and inspect skills match | `NOT RUN` |
| 4 | Marketplace | `marketplace` | `marketplace` | Test purchase and seller notification | `NOT RUN` |
| 5 | Security | `security` | `security` | Anonymous report and case workflow | `NOT RUN` |

### Release procedure for each module

1. Confirm the module's tests pass on the release branch.
2. Add only that module ID to Render's `ENABLED_MODULES`.
3. Wait for the API service to restart and verify health.
4. Add the same ID to Vercel's `VITE_ENABLED_MODULES`.
5. Redeploy the web app.
6. Run the module's main live flow and its risky-rule test.
7. Record the result and evidence before enabling the next module.

**Rollback:** remove the failing module ID from both flags, redeploy/restart the affected services, verify the rest of the platform remains healthy, fix the issue on a branch, add tests, and repeat the release steps.

## 6. Paystack test configuration (Marketplace)

- Paystack account/dashboard: test mode only.
- Webhook endpoint: `https://REPLACE_WITH_API_HOST.onrender.com/REPLACE_WITH_ACTUAL_WEBHOOK_ROUTE`
- Confirm the webhook route from the Marketplace implementation; do not guess it.
- Configure the webhook signing/verification secret in Render's environment settings. Record only the variable name, never its value.
- Use the Paystack-provided test card or test M-Pesa instructions shown in the test dashboard.
- Verify webhook signature, idempotency, payment status and seller notification.
- Never use a real customer's payment details for this assignment.

**Test transaction reference (non-sensitive):** `REPLACE`
**Webhook result:** `NOT RUN`

## 7. Live ecosystem journey

| # | Action | Expected proof | Result |
|---:|---|---|---|
| 1 | New user signs up, joins a community and adds skills | Core account, membership and profile | `NOT RUN` |
| 2 | User RSVPs to a community event | Events and core notification | `NOT RUN` |
| 3 | User completes a course | Learning completion and verified skill on profile | `NOT RUN` |
| 4 | Gig poster views matches | Work ranks the user using verified skills | `NOT RUN` |
| 5 | User buys a product with test M-Pesa | Marketplace payment and seller notification | `NOT RUN` |
| 6 | User submits anonymous report and checks status in private window with case code | Reporter anonymity and case lookup | `NOT RUN` |
| 7 | Officer opens case; admin checks audit log | Role authorization and core audit entry | `NOT RUN` |

Record test date, tester role, result, and screenshot/video evidence for each step. Do not expose private case information or real personal data in screenshots.

## 8. Problems encountered and fixes

| Problem | Root cause | Fix | Evidence / PR |
|---|---|---|---|
| `REPLACE` | `REPLACE` | `REPLACE` | `REPLACE` |

## 9. Final verification

- [ ] API health endpoint returns `{"status":"ok"}`.
- [ ] Web app loads from Vercel.
- [ ] Registration and sign-in work through the rewrite.
- [ ] Database connectivity verified.
- [ ] All five named modules have passed their live smoke tests.
- [ ] Paystack test webhook verified.
- [ ] Full ecosystem journey completed.
- [ ] No secrets committed to Git.
- [ ] README, module READMEs and contribution links are complete.
