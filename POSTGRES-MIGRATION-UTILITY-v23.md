# PostgreSQL migration utility — v23

This version hardens the one-way SQLite → Supabase PostgreSQL migration utility.

## Changes
- Keeps the SQLite source opened read-only.
- Copies all nine application tables in foreign-key-safe order inside one PostgreSQL transaction.
- Uses conflict-safe inserts for safe reruns.
- Verifies that every source row's primary key exists in the destination before commit.
- Rolls back the complete migration if any insert or verification fails.
- Advances the audit-event identity sequence after successful copy.
- Does not print database URLs, passwords, hashes, or row contents.

## Run privately
1. Back up the SQLite file and Supabase project.
2. Apply `supabase/migrations/202701010001_appgenius_core.sql`.
3. Configure `DATABASE_PATH`, `DATABASE_URL`, and `PGSSLMODE` in a private environment.
4. Run `node scripts/migrate-sqlite-to-postgres.mjs` from `appgenius-ai-free-deploy`.
5. Review the per-table source/inserted/pre-existing/verified counts.

## Release status
This is still a migration utility, not a PostgreSQL runtime adapter. `server/auth-store.js` uses `node:sqlite`, and Express routes are synchronous. Runtime cutover requires converting the complete repository and route/middleware call graph to async PostgreSQL operations, then running integration tests against a real PostgreSQL instance. Do not point production traffic at PostgreSQL or claim launch readiness until that work and live provider configuration are complete.
