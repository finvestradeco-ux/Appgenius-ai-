# AppGenius AI — Workspace verification v27

This package adds a dependency-free root verification command so the repository's existing automated checks can be run consistently before provider credentials are supplied.

## Run checks

From this directory:

```bash
npm test
npm run preflight
npm run readiness
npm run release:gate
```

`npm test` runs source contracts, SQLite account/store behavior, mocked Supabase private storage, PostgreSQL migration utility contracts, Supabase migration schema validation, and the fail-closed release-gate test.

## Important boundaries

- Passing local tests does not mean production is deployed.
- The main application account, session, billing, PDF-order, and support repository still uses synchronous `node:sqlite`; a full PostgreSQL cutover is not implemented in this package.
- PostgreSQL runtime cutover requires converting repository functions and all calling Express routes/middleware to async operations, then running integration tests against a real PostgreSQL service. Do not disable SQLite or change the production database driver until that work passes.
- Web, gateway, and mobile dependencies could not be installed in this environment during this run. Production web build, gateway runtime smoke test, and Android APK/AAB build remain unverified.
- Android native project generation and Android SDK/JDK/signing setup are external build prerequisites.
- Live Razorpay, Supabase, AI, and hosting checks require owner-supplied credentials and service access. No secrets are included in this archive.

## Pricing and billing policy

Keep INR/USD pricing aligned and competitive. Charge users only for subscriptions; do not introduce separate add-on, usage, or feature fees without explicit owner approval.
