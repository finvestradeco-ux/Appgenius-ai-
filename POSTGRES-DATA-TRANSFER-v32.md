# PostgreSQL data transfer — v32

This release adds a guarded, one-way SQLite-to-PostgreSQL transfer utility for the nine application tables in the existing Supabase schema: users, sessions, security audit events, billing subscriptions, billing webhook events, PDF products, PDF orders, support tickets, and PDF webhook events.

## Before running

1. Back up the SQLite file and PostgreSQL project.
2. Apply `supabase/migrations/202701010001_appgenius_core.sql` to the destination database.
3. Set `DATABASE_URL` to the destination PostgreSQL connection string and `SOURCE_DATABASE_PATH` to the existing SQLite file path. Use a direct PostgreSQL connection or a session-mode pooler, not a transaction pooler for long-running migration sessions.
4. Run from `appgenius-ai-free-deploy`: `node scripts/migrate-sqlite-to-postgres.mjs`.

The source database is opened read-only. The destination operation is wrapped in one PostgreSQL transaction and guarded by an advisory lock. Existing destination rows are left intact (`ON CONFLICT DO NOTHING`), making a rerun safe for rows already copied. Review the inserted/already-present counts and verify row counts before cutover. No source file is deleted.

## Important status

This is a data-transfer utility, not a completed runtime cutover. The live Express routes still call the synchronous SQLite store. Do not disable SQLite or claim PostgreSQL production readiness until the store and every route/middleware/webhook caller have been converted to async PostgreSQL operations and tested against a real database. No credentials are included in the repository.

## v33 verification hardening

The transfer utility now verifies every source row by its declared primary key after insert, rather than relying on a destination table's total row count. This detects a conflicting unique-key collision where `ON CONFLICT DO NOTHING` could otherwise skip a source row while unrelated destination rows make the total count look sufficient. This is still a source-level/tested migration utility; a real PostgreSQL rehearsal is required before production use.
