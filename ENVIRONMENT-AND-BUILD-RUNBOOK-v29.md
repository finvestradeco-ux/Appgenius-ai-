# Environment and build runbook — v29

## One-time dependency setup

Run from the repository root:

```sh
npm install --no-audit --no-fund
```

The root manifest declares the web, API gateway, and Capacitor mobile packages as npm workspaces so dependency installation can be performed consistently from one place.

## Local checks and builds

```sh
npm run diagnose
npm test
npm run build:web
npm run check:gateway
```

Android requires a supported Java runtime and Android SDK. After installing dependencies and configuring `ANDROID_HOME` or `ANDROID_SDK_ROOT`:

```sh
npm run android:add --workspace appgenius-ai-mobile
npm run build:android:debug
```

A release APK/AAB additionally requires the owner's Android signing configuration. Do not distribute an unsigned or debug APK as a production release.

## Owner-provided configuration

The diagnostic intentionally does not print secret values or attempt provider connections. Production integration still requires the owner to provide `DATABASE_URL`, Supabase URL/service-role key, Razorpay API and webhook secrets, and the admin bootstrap token through the hosting provider's secret manager.

## Current limitation

The main application data layer still imports `node:sqlite`; the PostgreSQL migration script is not a PostgreSQL runtime adapter. Do not set production readiness to true or remove SQLite until every repository operation and API route has been converted to asynchronous PostgreSQL calls and tested against a real PostgreSQL service.
