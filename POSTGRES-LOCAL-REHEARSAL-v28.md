# PostgreSQL local rehearsal (v28)

This adds a local PostgreSQL 16 service definition and a read-only schema preflight. It does **not** switch the running Express app away from SQLite; that runtime cutover remains a separate required change.

## Start a disposable local database

From the workspace root, set a strong local-only password and start the service:

```bash
export LOCAL_POSTGRES_PASSWORD='replace-with-a-local-development-password'
docker compose -f docker-compose.postgres.yml up -d
```

The database listens only on `127.0.0.1:54329`. Apply the SQL migration in `supabase/migrations/202701010001_appgenius_core.sql` using a PostgreSQL client. Then set these variables in the app's private environment (never commit them):

```bash
DATABASE_URL=postgresql://appgenius:YOUR_LOCAL_PASSWORD@127.0.0.1:54329/appgenius
PG_SSL_DISABLE=true
```

`PG_SSL_DISABLE=true` is for this loopback-only local rehearsal. Production must use verified TLS and must not disable certificate verification.

## Read-only check

```bash
cd appgenius-ai-free-deploy
npm install
npm run db:preflight
```

The check verifies connectivity and the nine required public tables. It does not modify data, run the SQLite migration, or claim the Express runtime uses PostgreSQL.

## Runtime foundation added in v31

`appgenius-ai-free-deploy/server/postgres-runtime.js` now provides a bounded `pg.Pool`, verified TLS by default, query timeouts, a `SELECT 1` health check, transaction commit/rollback handling, and graceful pool shutdown. The helper is intentionally not wired into the live application store yet: the existing Express routes still call the synchronous SQLite store. Enabling a PostgreSQL URL alone must not be mistaken for a completed data-layer cutover.

## Remaining acceptance work

- Port all synchronous `auth-store.js` operations and every Express caller to awaited PostgreSQL queries.
- Add concurrency/transaction integration tests and run them against this database.
- Verify migration counts and representative records before any production cutover.
- Keep SQLite source intact until rollback and backup have been proven.
