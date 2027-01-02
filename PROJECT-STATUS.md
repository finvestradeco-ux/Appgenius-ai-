
## Account UI integration update — 2027-01-01

- React UI now calls the existing account session, registration, login, logout and first-admin bootstrap endpoints.
- Admin users can request the protected summary endpoint; non-admin users are not shown the summary control.
- Static checks now cover UI wiring. These checks do not prove browser-to-server behavior.
- Latest source-contract suite: 22/22 pass. SQLite auth-store test passes. JSX transpilation and server syntax checks pass.
- Runtime build remains unverified because dependency installation timed out; do not treat this as a production deployment.


## PostgreSQL async cutover implementation — 2027-01-01

- Added `server/postgres-auth-store.js`, an async PostgreSQL implementation for all 30 account, session, admin, billing, PDF marketplace, support and analytics store methods.
- The Express route call graph now awaits database operations; async route rejections are forwarded to the JSON error middleware.
- Production startup now requires `DATABASE_URL`; SQLite is retained only as a development fallback. PostgreSQL readiness performs a real `SELECT 1` health check.
- Billing and PDF webhook event inserts use PostgreSQL conflict-safe idempotency inside transactions. First-admin bootstrap is serialized with a PostgreSQL advisory transaction lock.
- Added PostgreSQL store/schema/route contract tests. Current local verification: 11/11 suites pass; 51/51 source-contract checks passed. The PostgreSQL store contract suite now includes 50 checks.
- Not live-tested: the `pg` package could not be installed in this environment (npm install timed out), no PostgreSQL server or `DATABASE_URL` is available, and no live Razorpay/Supabase credentials were supplied. Production readiness remains blocked until those owner-side settings are configured and real database tests pass.
