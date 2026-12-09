# Supabase setup — Voice-of-Store Engine

This repository is prepared for Supabase's GitHub database integration.

## Migration layout

- `supabase/migrations/20261209000100_voice_of_store_schema.sql` — the repository's consolidated Phase 2 schema, tables, helper functions, auth profile trigger, grants, and RLS policies.
- `supabase/migrations/20261209000200_voice_of_store_security_hardening.sql` — the repository's follow-up security hardening for profile/alert updates and audit-log permissions.

The older SQL files under `FULL_CODE/db/` are retained as historical/source files. **Do not run `FULL_CODE/db/supabase_migration.sql` in addition to these migrations**: it is an earlier schema version and overlaps with the consolidated Phase 2 migration. Do not run the seed scripts as part of initial schema deployment.

## Supabase GitHub integration settings

When connecting this repository in Supabase:

- Repository: `25A31A4334/voice-of-store-engine`
- Working directory: `.` (the repository root; this is the directory containing `supabase/`)
- Production branch: choose the repository's actual default/production branch in GitHub (commonly `main`, but verify before selecting).
- Automatic branching: leave disabled; it requires a paid plan and is not needed for the initial deployment.
- Deploy to production: enable only after the migration files have been committed to the selected production branch and reviewed.

Do not manually run the same migration SQL in the SQL Editor if the GitHub integration is going to apply it. Avoid applying it twice through two different deployment paths.

## Application environment variables

Set these in the backend hosting service (for example, Render), not in GitHub source code:

- `APP_MODE=supabase`
- `APP_ENV=production`
- `DEBUG=false`
- `ENABLE_DEMO_ACCOUNTS=false`
- `SUPABASE_URL=https://dkkoxiwdcgnaamhplngt.supabase.co`
- `SUPABASE_PUBLISHABLE_KEY=<the project's publishable key>`
- `SUPABASE_SERVICE_ROLE_KEY=<the project's secret/service-role key>` (backend-only; never expose to browser code or commit to GitHub)
- `SUPABASE_JWT_AUDIENCE=authenticated`
- `JWT_SECRET_KEY=<a newly generated random secret of at least 32 characters>`
- `CORS_ORIGINS=<the deployed frontend origin(s), comma-separated>`
- `GEMINI_API_KEY=<if Gemini features are enabled>`

The app's configuration accepts `SUPABASE_ANON_KEY` as a legacy alternative to `SUPABASE_PUBLISHABLE_KEY`, but use the current `SUPABASE_PUBLISHABLE_KEY` name for new deployment configuration.

Never paste the service-role/secret key, database password, or JWT secret into chat, browser JavaScript, GitHub, or a committed `.env` file. Keep them in the hosting provider's secret/environment settings.

## Before production use

1. Verify both migrations appear in Supabase's migration/deployment history and that the five expected tables exist: `stores`, `profiles`, `feedback_submissions`, `incident_alerts`, and `audit_log`.
2. Verify RLS is enabled and test customer, store-manager, and admin access with separate test accounts.
3. Do not create public demo accounts or run `FULL_CODE/db/seed_supabase.py` until the seed data and account policy have been reviewed.
4. The migrations create the schema and security policies; they do not populate the store master data or provision real admin/manager accounts.
5. The backend code must still be tested end-to-end against this specific Supabase project before declaring the integration complete.
