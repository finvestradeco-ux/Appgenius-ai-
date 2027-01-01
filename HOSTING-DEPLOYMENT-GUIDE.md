# AppGenius AI — Render Hosting Setup

## Blueprint
The repository-root `render.yaml` defines two Render web services:
- `appgenius-ai` — React/Vite frontend + Express API in one service.
- `genius-ai-api-gateway` — separate API gateway.

## Deploy
1. Push this project folder to a GitHub/GitLab repository.
2. In Render, choose **New → Blueprint** and connect that repository.
3. Select the repository root (the folder containing `render.yaml`).
4. Review both services. Render will ask for the values marked `sync: false`.
5. Add secrets only in Render's Environment dashboard; never commit `.env` or paste service-role/payment secrets into chat.
6. Deploy, then check `/api/health` for the app and `/health` for the gateway.
7. In Razorpay Dashboard, configure the webhook URL as `https://<app-service-domain>/api/billing/webhook` and use the same webhook secret in Render.

## Required before accepting real customers
- Set `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` and confirm the private bucket `appgenius-private-pdfs` exists.
- Set Razorpay key/secret and the six plan IDs only if subscription billing is enabled.
- Set a long random `ADMIN_BOOTSTRAP_TOKEN`; use it once to bootstrap the first admin, then rotate/remove it.
- Set `ALLOWED_ORIGIN` to the exact public app origin if a separate frontend origin is introduced.

## Important current limitation
The main application's account, session, billing and order store is still SQLite (`server/auth-store.js`). `DATABASE_URL` is currently not used as a PostgreSQL adapter. Render Free filesystems are ephemeral, so the free Blueprint is suitable for a deployment preview only; data can be lost on restart/redeploy. Supabase private PDF Storage is integrated separately, but that does **not** mean PostgreSQL data integration is complete.

Do not accept real customers or payments on the free preview until a persistent database adapter is implemented and tested. A persistent Render disk requires a paid instance; alternatively complete the Supabase PostgreSQL adapter before launch. No hosting service has been created by this package, and no external account has been connected by this deployment configuration.
