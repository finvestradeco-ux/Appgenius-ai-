# AppGenius AI — PostgreSQL Runtime Foundation (v31)

Date: 2027-01-01

## Implemented

- Added `server/postgres-runtime.js` with lazy `pg` loading, URL/protocol validation, bounded pool settings, connection/query timeouts, TLS certificate verification by default, health check, parameterized query entry point, transaction wrapper with rollback, and graceful close.
- Added unit coverage with a fake pool for configuration rejection, health check, transaction commit, client release, shutdown, and closed-pool behavior.
- Added this test to the workspace verification runner.
- Updated the local rehearsal guide to use the explicit `PG_SSL_DISABLE=true` switch only for loopback development.

## Important boundary

This is the first PostgreSQL runtime foundation, not the full database cutover. `server/auth-store.js` still uses synchronous `node:sqlite`, and `server/index.js` still calls those functions synchronously. The new pool is not yet wired into production routes. Do not set production readiness to true or claim that users' data is being stored in PostgreSQL.

## Next required work

1. Port all auth, session, admin, subscription, PDF catalogue/order, webhook, and support operations to async parameterized PostgreSQL queries.
2. Convert all Express middleware/routes/webhooks to await those operations and propagate errors safely.
3. Add real PostgreSQL integration tests for concurrency, uniqueness, rollback, ownership, and payment idempotency.
4. Run against a disposable PostgreSQL instance, rehearse SQLite migration, compare data, then perform production cutover only with owner credentials and backup/rollback approval.

## Validation

- `node tests/postgres-runtime.mjs` — passed.
- `node --check appgenius-ai-free-deploy/server/postgres-runtime.js` — passed.
- Full workspace suite — pending execution.
