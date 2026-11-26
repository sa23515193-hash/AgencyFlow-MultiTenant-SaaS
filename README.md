# AgencyFlow — Multi-tenant Project Management SaaS (Frontend Demo)

A polished responsive workspace dashboard concept for a multi-tenant agency SaaS. Includes workspace switching UI, projects, team workload, deadlines, activity charts, and demo invite/create interactions.

## Run locally
Open `index.html` in a browser. No backend or build step is required.

## Deploy to GitHub Pages
1. Push this repository to GitHub.
2. Go to **Settings → Pages** and select **GitHub Actions** as source.
3. The included `.github/workflows/deploy.yml` deploys the static demo on pushes to `main`.

## Implementation notes / tradeoffs
- This is a **frontend-only demonstration** using sample data. It does not implement Laravel, tenant isolation, authentication, database persistence, or Stripe billing.
- UI interactions are illustrative and use browser-side JavaScript.
- A production implementation would use Laravel, a tenancy package or tenant-aware middleware, role-based authorization, tenant-scoped Eloquent queries, Stripe subscriptions, and server-side validation.
