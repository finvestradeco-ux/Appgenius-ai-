# AppGenius AI — Production release gate

Updated: 2027-01-01 (v21)

## Current verified state

- Source-contract checks: 50/50 passed.
- SQLite integration tests: passed for accounts, passwords, sessions, admin bootstrap, billing, webhook idempotency, PDF catalogue/orders/entitlements, customer profiles, and support tickets.
- Supabase private Storage mock tests: passed for upload/download/delete, server-only credentials, and object-key validation.
- Supabase SQL migration contract checks: 11/11 passed.
- JavaScript syntax and package JSON checks: passed.
- Production release gate test: passed by correctly blocking an incomplete release.
- `/api/health` is a liveness endpoint; `/api/ready` deliberately returns not-ready until PostgreSQL and provider requirements are met.

## Not production-ready

The running Express application still uses `node:sqlite` for users, sessions, billing, PDF metadata/orders, and support tickets. No PostgreSQL adapter or asynchronous route migration is implemented. The Supabase migration is a schema foundation only. Private PDF Storage has a server-side REST adapter and mock tests, but no live Supabase connection was available.

`node scripts/preflight.mjs` reports 15/20 checks passed. Blockers: Web dependencies, Gateway dependencies, Android dependencies, Android SDK configuration, and generated native Android project/Gradle wrapper. A web dependency installation attempt timed out in this environment. No Vite production build, browser E2E, Android APK/AAB, live Razorpay sandbox, or live hosting test is verified.

The production readiness script currently reports 0/11 checks passed because private credentials, a production environment, persistent PostgreSQL data architecture, production build, and Android release build are not available.

## Required before launch

1. Implement and test an asynchronous PostgreSQL data layer; migrate SQLite users, sessions, subscriptions, webhook events, PDF products/orders, and support tickets without losing IDs or payment state.
2. Test Supabase private Storage against a real project, with service-role credentials server-only and authorization enforced by the backend.
3. Configure hosting, HTTPS, exact allowed origins, backups, logging, and rollback. Do not use ephemeral local storage for persistent data.
4. Run real Vite/Gateway builds, browser E2E, and API/security tests. GitHub Actions workflows have been added but have not yet run in the owner's repository.
5. Test Razorpay sandbox order creation, signatures, duplicate/invalid webhooks, amount/currency mismatches, refunds and entitlement policy before live payments.
6. Configure and test AI/video providers only where required; never expose provider secrets to client assets.
7. Generate Android native project, build debug APK, test on device, then configure signing and build release APK/AAB.
8. Complete independent security review and production smoke test.

## External access required later

Do not paste passwords, service-role keys, Razorpay secrets, API keys, or signing keystores into chat. Use provider dashboards and hosting secret/environment-variable settings.
