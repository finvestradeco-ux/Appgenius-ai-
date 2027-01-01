# AppGenius AI — Owner action checklist

These are the remaining steps that cannot be performed from the current local workspace without account access or private credentials.

- [ ] Create/choose the Supabase project and keep its URL and service-role key in a password manager/hosting secret store. Do not paste them into chat.
- [ ] Confirm the target database is empty or backed up before applying the SQL migration.
- [ ] Create/push the GitHub repository and connect it to Render.
- [ ] Add the required secrets in Render's environment settings (Supabase, Razorpay test keys/webhook secret, admin bootstrap token, AI provider key).
- [ ] Run Razorpay sandbox payment + webhook tests before any live keys are enabled.
- [ ] Provide a secure Android build/signing environment for APK/AAB generation; do not share the keystore or passwords in chat.

The PostgreSQL adapter and asynchronous data-layer migration are still engineering work, not an owner setup step. They must be implemented and tested before production release; adding `DATABASE_URL` alone does not migrate the app off SQLite.
