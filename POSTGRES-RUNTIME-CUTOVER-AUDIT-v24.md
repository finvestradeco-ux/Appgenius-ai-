# AppGenius AI — PostgreSQL Runtime Cutover Audit (v24)

Date: 2027-01-01

## Current verified state

- The Supabase PostgreSQL schema and SQLite-to-PostgreSQL migration utility exist.
- `pg` is declared in `appgenius-ai-free-deploy/package.json`.
- The production release gate correctly blocks release while the main application still imports `node:sqlite`.
- The live application data layer is still `appgenius-ai-free-deploy/server/auth-store.js`, which creates a synchronous `DatabaseSync` connection. Setting `DATABASE_URL` does not change this.
- `server/index.js` invokes this store from synchronous Express middleware, route handlers, and Razorpay webhook handlers.
- No PostgreSQL server credentials or reachable PostgreSQL test instance are available in this workspace; `pg` is not installed in local `node_modules`.

## Runtime call graph that must be migrated together

| Area | Store operations | Server integration points |
|---|---|---|
| Authentication | createUser, authenticate, createSession, getSessionUser, deleteSession | register, login, session middleware, logout |
| Admin/security | promoteFirstAdmin, recordSecurityEvent, getSecurityOverview, revokeUserSessions, getAdminSummary | bootstrap, admin summary/security, session revocation |
| Subscription billing | saveBillingSubscription, activateBillingSubscription, recordBillingWebhook | subscription create/verify and signed webhook |
| PDF catalogue | createPdfProduct, getPdfProduct, attachPdfFile, getPdfStorageKey, listPdfProducts, updatePdfProduct | admin catalogue, upload, publish, download |
| PDF orders | savePdfOrder, markPdfOrderPaid, getPdfOrder, recordPdfPaymentWebhook, hasPdfPurchase | checkout, verify, webhook, entitlement-gated download |
| Customer support | listCustomers, getCustomerProfile, createSupportTicket, listSupportTickets, getSupportTicket, updateSupportTicket, getCustomerAnalytics | customer profile/tickets and admin customer/support APIs |

## Required implementation sequence

1. Introduce a PostgreSQL pool with TLS verification, bounded pool settings, startup connection validation, and clean shutdown.
2. Port every store operation to parameterized asynchronous PostgreSQL queries. Preserve password hashing, hashed session tokens, ownership checks, and public response shapes.
3. Use explicit transactions for billing and PDF webhook idempotency. Use `INSERT ... ON CONFLICT DO NOTHING RETURNING` to distinguish duplicates, and lock/update the matching entitlement row within the same transaction.
4. Convert `requireUser` to asynchronous session lookup and convert every route/middleware caller to await store operations. Ensure errors are passed to Express error handling rather than becoming unhandled promise rejections.
5. Keep SQLite only as an explicit local/development mode if desired; production must refuse startup unless PostgreSQL is configured. Do not silently fall back to SQLite in production.
6. Add PostgreSQL integration tests for concurrent duplicate webhooks, payment ID uniqueness, first-admin race, session expiry/revocation, order ownership, amount/currency mismatch, and rollback behavior.
7. Run migration against a disposable PostgreSQL instance, compare row counts and representative records, then run payment sandbox and deployment smoke tests.

## Release blockers (not completed in this audit)

- The runtime store and Express call graph have not yet been converted to asynchronous PostgreSQL.
- No real PostgreSQL connection or integration test has been executed.
- Production Supabase credentials, Razorpay secrets, admin bootstrap token, allowed origin, hosting access, and Android signing/build environment remain owner/deployment inputs.
- Therefore this package is not production-ready and no live deployment or payment flow is claimed.

## Validation performed for this audit

- `node tests/source-contracts.mjs` — 50/50 passed.
- `node tests/auth-store.mjs` — passed against current SQLite implementation.
- `node tests/supabase-storage.mjs` — passed with mocked Supabase Storage REST.
- `node tests/postgres-migration.mjs` — passed migration utility contract checks.
- `node supabase/validate-migration.mjs` — 11/11 passed.

These checks validate the existing baseline and migration utility; they do not validate a PostgreSQL runtime cutover.
