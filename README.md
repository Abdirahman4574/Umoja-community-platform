# Umoja Community Platform — Ship It

Deployment and release package for the Weekly Assignment: **Ship It**.

## Platform overview

Umoja Community is a shared community platform. The release plan connects the core platform with the listed feature modules:

| Module | Feature flag ID | Intended responsibility | SDG alignment (confirm with your team brief) |
|---|---|---|---|
| Events | `events` | Community events and RSVPs | SDG 11 — Sustainable Cities and Communities |
| Learning | `learning` | Courses, completion and verified skills | SDG 4 — Quality Education |
| Work | `work` | Gigs and skills-based matching | SDG 8 — Decent Work and Economic Growth |
| Marketplace | `marketplace` | Product listings and test payments | SDG 8 — Decent Work and Economic Growth |
| Security | `security` | Anonymous reports, case handling and audit trail | SDG 16 — Peace, Justice and Strong Institutions |

> **Assignment clarification:** the brief says “four modules” but its release sequence and ecosystem journey name five modules (Events, Learning, Work, Marketplace and Security). This package includes all five named modules. Confirm the official count and SDG mapping with your facilitator/team before final submission.

## Architecture

- API: NestJS + MongoDB (`apps/api`)
- Web: React + TypeScript + Vite (`apps/web`)
- API hosting: Render
- Web hosting: Vercel
- CI: GitHub Actions
- Payments: Paystack test mode for Marketplace

This ZIP is a deployment/documentation starter package designed to be copied into the existing monorepo. It does not contain your team's complete application source code, live deployment URLs, credentials, production secrets, or proof that a deployment has already happened.

## Repository layout expected

```text
repository-root/
├── apps/
│   ├── api/
│   └── web/
├── .github/workflows/ci.yml
├── README.md
├── DEPLOYMENT.md
├── CONTRIBUTIONS.md
└── docs/
    └── demo-checklist.md
```

The module README templates are under `module-readmes/`. Copy each one into the corresponding module folder in your actual repository.

## Feature flag IDs

Use the same IDs in the backend and frontend:

```text
events,learning,work,marketplace,security
```

Start with both backend and frontend flags empty. Enable one module at a time only after the previous module's live smoke test passes.

## Local development

Follow the actual scripts and environment variable names in your repository's `apps/api/package.json`, `apps/web/package.json`, and existing environment examples. Typical commands may look like:

```bash
# API
cd apps/api
npm install
npm run start:dev

# Web (in a second terminal)
cd apps/web
npm install
npm run dev
```

Do not assume these commands if your team's package scripts differ. Never commit `.env` files or real credentials.

## Before submission

- [ ] Replace every placeholder in `DEPLOYMENT.md` and `CONTRIBUTIONS.md`.
- [ ] Add the CI workflow and verify it passes on a pull request.
- [ ] Configure branch protection on the default branch.
- [ ] Deploy API to Render with all module flags off.
- [ ] Deploy web app to Vercel and verify the API rewrite.
- [ ] Release each module separately and record the live smoke-test result.
- [ ] Complete the ecosystem journey on the live site.
- [ ] Add real screenshots and actual pull-request links.
- [ ] Rehearse the 7-minute team demo.
