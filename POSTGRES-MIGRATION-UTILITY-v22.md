# PostgreSQL migration utility — v22

This release adds a transactional, read-only-source migration utility from the existing SQLite database to the Supabase PostgreSQL schema.

## What is included
- `appgenius-ai-free-deploy/scripts/migrate-sqlite-to-postgres.mjs`
- `pg` runtime dependency declaration.
- All nine existing application tables are copied in foreign-key-safe order.
- Transaction rollback on any error; source SQLite database is opened read-only and is never deleted or modified.
- `ON CONFLICT DO NOTHING` makes a rerun safe for rows already copied. Review conflicts and row counts before switching traffic.
- The `security_audit_events` identity sequence is advanced after copying existing IDs.

## Run in a private environment
1. Back up the SQLite database and Supabase project.
2. Apply `supabase/migrations/202701010001_appgenius_core.sql` to the target Supabase project.
3. Install the app dependencies (`npm install`) in `appgenius-ai-free-deploy`.
4. Set `DATABASE_PATH` to the source SQLite file and `DATABASE_URL` to the Supabase PostgreSQL connection string in the private environment.
5. Run `node scripts/migrate-sqlite-to-postgres.mjs` from `appgenius-ai-free-deploy`.
6. Compare source and destination row counts for every table and verify sample records and foreign keys.

## Important release limitation
This is a data migration utility, not a completed runtime database cutover. The current Express API still imports `node:sqlite` through `server/auth-store.js`. Do not set production traffic to PostgreSQL or claim PostgreSQL-backed production until the async repository/route migration is implemented and integration-tested. Keep the release gate closed. No live migration was run because no private `DATABASE_URL` or Supabase credentials were supplied.
