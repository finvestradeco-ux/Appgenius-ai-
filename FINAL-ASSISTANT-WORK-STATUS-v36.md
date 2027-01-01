# AppGenius AI — engineering handoff v36 (2027-01-01)

## Completed in this workspace
- Re-ran the complete local verification runner: **11/11 suites passed**.
- Source-contract coverage: **51/51**; PostgreSQL async store/route contract: **50/50**; PostgreSQL runtime foundation: **13 checks**; Supabase schema: **11/11**; SQLite-to-PostgreSQL transfer contract: **15 checks**.
- Confirmed production startup selects `postgres-auth-store.js` when `DATABASE_URL` is present and refuses SQLite fallback in production. SQLite remains the local development fallback.
- Updated the production release gate and readiness report so they reflect the current PostgreSQL async store wiring rather than the older SQLite-only status.
- Confirmed JavaScript syntax for the main server, PostgreSQL store/runtime, API gateway, and Android sync script.

## Not completed / cannot be verified from this workspace
- No production `DATABASE_URL`, Supabase service credentials, Razorpay keys/webhook secret, admin bootstrap token, or production origin were supplied. Therefore no live PostgreSQL connection, real data migration, payment test, private PDF storage smoke test, or deployment was performed.
- Release gate correctly remains **BLOCKED** on seven owner-provided production settings: `DATABASE_URL`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, and `ADMIN_BOOTSTRAP_TOKEN`.
- Workspace preflight remains 15/20: web/gateway/mobile dependencies are not installed; Android SDK and generated native Gradle project are absent. Web production build and Android APK/AAB are not verified.
- AI provider key and `ALLOWED_ORIGIN` are also needed for corresponding live features/configuration.

## Owner action required to go live
1. Provide/configure the production environment values in the hosting provider's secret manager (never commit them to source control).
2. Provision PostgreSQL and run the reviewed migration/transfer against a backup, then verify row counts and application flows against the live database.
3. Configure Supabase private Storage and Razorpay test/live credentials; execute signed webhook, checkout, PDF purchase/download smoke tests.
4. Install dependencies and run web/gateway builds; generate the Capacitor Android project, configure Android SDK/signing, and test the resulting APK/AAB.
5. Deploy to hosting and verify health/readiness endpoints and browser flows.

**Release decision: NOT PRODUCTION READY.** Passing local contract tests do not establish live integration or deployment.
