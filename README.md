# AppGenius AI — Web, API Gateway and Android source

This repository contains the AppGenius AI web application, Express backend, Genius API Gateway, Capacitor Android wrapper, Supabase SQL foundation, and automated checks.

## Release status

**Not production-ready.** The main Express data layer still uses Node SQLite for accounts, sessions, billing, PDF catalogue/orders, and support tickets. The Supabase SQL migration is a foundation, not a completed PostgreSQL adapter. Supabase private PDF Storage is wired through server-only REST calls, but it does not migrate the relational records.

The backend exposes:
- `GET /api/health` — liveness only.
- `GET /api/ready` — fail-closed production readiness; currently returns HTTP 503 because PostgreSQL integration is not complete and live configuration is absent.

Do not accept real payments or announce a public production launch until the PostgreSQL adapter and async route migration are implemented, the release gate passes, and live provider/deployment tests succeed.

## Local development

Web application:
```bash
cd appgenius-ai-free-deploy
cp .env.example .env
npm install
npm run dev
```

API Gateway:
```bash
cd genius-api-gateway
cp .env.example .env
npm install
npm start
```

Android wrapper (requires a successful Web build, Android SDK, Java 17, and Gradle):
```bash
cd appgenius-ai-mobile
npm install
npm run web:sync
npm run android:add
npm run android:sync
npm run android:debug
```

## Verification

From the repository root:
```bash
node tests/source-contracts.mjs
node tests/auth-store.mjs
node tests/supabase-storage.mjs
node tests/release-gate.mjs
node scripts/preflight.mjs
```

GitHub Actions workflows under `.github/workflows/` run source/database checks, attempt web and gateway builds, and can build a debug Android APK in CI. The Android APK workflow must run successfully in the connected GitHub repository before an APK can be claimed as built.

## External actions eventually required

- Supabase project URL and server-only service-role key configured as host environment variables; never put secrets in source control or chat.
- Render and GitHub repository connection for deployment.
- Razorpay test/live credentials and webhook configuration.
- Android signing credentials only when producing a signed release APK/AAB.

The release gate is intentionally fail-closed. `DATABASE_URL` alone does not switch the SQLite code to PostgreSQL.
