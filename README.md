# AppGenius AI — Web App

Hindi-friendly React + Vite + Express application and server-side account, billing, PDF marketplace, and customer-support APIs.

## Local development

1. Use Node.js 22.5 or newer (the current account store uses built-in `node:sqlite`).
2. Run `npm install`.
3. Copy `.env.example` to `.env` and configure server-side credentials only.
4. Run `npm run dev`, or `npm run build` followed by `npm start`.

## Included

- React/Vite app planner with optional AI provider integration and bounded request timeouts.
- SQLite-backed account, session, admin, billing, webhook, PDF catalogue/order, and support-ticket data.
- Server-side Supabase private PDF Storage adapter; service-role key must remain server-only.
- Razorpay subscription/PDF order verification and webhook handling scaffolding.
- Customer management, support inbox, and security audit endpoints.
- `/api/health` liveness endpoint and `/api/ready` fail-closed production readiness endpoint.

## Production status

**Not production-ready.** The primary data layer remains SQLite; setting `DATABASE_URL` does not activate PostgreSQL. The Supabase SQL migration is not yet connected to the application through a PostgreSQL repository. Supabase PDF Storage calls have mock tests, but no live Supabase project has been connected.

Before launch: implement and test PostgreSQL persistence and migration, configure persistent provider services, run a Vite build and browser/API tests, test Razorpay in sandbox, deploy to hosting, and validate Android builds. Do not accept real payments until the release gate passes.
