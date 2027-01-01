# AppGenius AI — Production readiness status v16

Date: 2027-01-01

## Verified in this workspace

- Source contract tests: 49/49 passed.
- SQLite integration tests: passed (account, password hashing, sessions, admin bootstrap, billing, webhook idempotency, PDF catalogue/orders/entitlements, customer/support flows).
- JavaScript syntax and package JSON checks: passed.
- Supabase migration foundation is present, and its migration contract was previously checked 11/11.
- Temporary empty test file removed from the package.
- Added `scripts/production-readiness.mjs`, which checks local environment configuration without printing secret values and explicitly blocks unsafe SQLite/local-file production deployment.

## Not complete — do not launch or accept live payments yet

1. The Express app still uses synchronous `node:sqlite`; the Supabase SQL migration is not wired into the app. No PostgreSQL adapter or tested data migration exists.
2. PDF files are still written to local `PDF_STORAGE_DIR`; private Supabase Storage integration and signed download flow are not implemented.
3. npm dependencies are not installed in this workspace. A Vite production build, browser end-to-end test, and API runtime test have not been run.
4. The Capacitor Android native project and Gradle wrapper are not present; Android SDK is not configured. No APK/AAB has been built or device-tested.
5. No real Supabase project, Render service, Razorpay test account, or provider credentials are connected. No deployment or live/test payment has been performed.

## Latest repeatable checks

Run from the project root:

```bash
node tests/source-contracts.mjs
node tests/auth-store.mjs
node scripts/preflight.mjs
node scripts/production-readiness.mjs
```

The preflight currently passes 15/20 checks. Its five blockers are web dependencies, gateway dependencies, Android dependencies, Android SDK configuration, and generated Android native project/Gradle wrapper. The production readiness script is expected to remain blocked until the real integrations and external environment are complete.

## Next required access

When the code adapter and deployment setup are ready, the owner must connect/configure a Supabase project, a persistent production host, and Razorpay test credentials through provider dashboards or secure environment-variable settings. Never paste service-role keys, API secrets, passwords, or signing keystores into chat.


## Supabase integration update (v17 work)
- Implemented server-side Supabase private Storage REST adapter for PDF upload/download/delete.
- Production PDF routes now fail closed if private Supabase Storage credentials are missing; local disk is only a development fallback.
- Added mocked adapter tests and environment configuration documentation.
- Database remains SQLite. PostgreSQL repository, migration/import, and live Supabase verification remain outstanding.
