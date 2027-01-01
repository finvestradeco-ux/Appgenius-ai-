# PostgreSQL transfer verification — v33

## Change
The SQLite-to-PostgreSQL transfer utility now declares the primary key for each of the nine migrated tables and checks every source row against that key in the destination before committing. This replaces a weaker total-row-count-only check, which could be fooled by unrelated destination rows.

## Tests run
- `node --check appgenius-ai-free-deploy/scripts/migrate-sqlite-to-postgres.mjs` — passed.
- `node tests/sqlite-postgres-transfer.mjs` — 15 checks passed.
- `node scripts/verify-all.mjs` — 10/10 suites passed; 51/51 source contract checks passed.

## Not yet verified
- No real PostgreSQL/Supabase credentials or endpoint were available, so no live migration was run.
- The main Express application still uses the synchronous SQLite auth/data store. The PostgreSQL adapter is only a foundation; runtime cutover remains incomplete.
- Workspace dependencies were not installed, so a Vite production build and dependency-backed runtime tests were not performed.
- Android SDK/native project prerequisites are still absent from this environment.

Do not treat this artifact as production-ready or disable the SQLite source database.
