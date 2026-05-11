# Changelog

## 2026-05-11 - Umami 3.1.0 Upgrade

### Summary

- Upgraded this fork from Umami `3.0.3` to official upstream `v3.1.0`.
- Deployed the upgraded app to Vercel Production at `https://umami.chrisl.im`.
- Migrated the production Supabase PostgreSQL database to the v3.1.0 schema.
- Preserved local deployment/env ignore rules so Vercel metadata and local env files stay out of Git.

### Repository

- Added official upstream remote: `https://github.com/umami-software/umami.git`.
- Created upgrade branch `upgrade/umami-v3.1.0`.
- Merged official tag `v3.1.0`.
- Fast-forwarded `master` to the upgraded commit and pushed `origin/master`.
- Final upgrade commit before this changelog: `c331a6268`.

### Configuration

- Confirmed Vercel Production env contains:
  - `DATABASE_URL`
  - `DIRECT_DATABASE_URL`
  - `HASH_SALT`
  - `SKIP_DB_MIGRATION`
  - `TRACKER_SCRIPT_NAME`
  - `COLLECT_API_ENDPOINT`
- Confirmed Production `DATABASE_URL` uses the Supabase pooler.
- Confirmed Production `DIRECT_DATABASE_URL` uses the direct Supabase database host.
- Added `SKIP_DB_MIGRATION=1` to Vercel Preview so branch builds do not run Prisma migrations.
- Left `APP_SECRET` unset; Umami continues to use its existing fallback behavior.

### Database

- Installed PostgreSQL 17 client locally to match Supabase PostgreSQL 17.
- Created production backup:
  - `/private/tmp/umami-prod-backup-20260511T115633Z.dump`
- Verified the backup archive is readable with `pg_restore --list`.
- Applied Prisma migrations to production Supabase using the direct database connection:
  - `15_add_share`
  - `16_boards`
  - `17_remove_duplicate_key`
  - `18_add_performance`
  - `19_add_session_replay`
- Verified Prisma migration status reports the database schema is up to date.
- Verified v3.1.0 schema objects exist:
  - `share`
  - `board`
  - `session_replay`
  - `session_replay_saved`
  - `website.replay_enabled`
  - `website.replay_config`
  - `website_event.cls`
  - `website_event.fcp`
  - `website_event.inp`
  - `website_event.lcp`
  - `website_event.ttfb`

### Deployment

- Pushed upgrade branch `origin/upgrade/umami-v3.1.0`.
- Deployed to Vercel Production.
- Removed a blocked Preview deployment after adding `SKIP_DB_MIGRATION` to Preview.
- Pushed upgraded `master`, which triggered the final Git-backed Vercel Production deployment.
- Re-pointed custom alias `umami.chrisl.im` to the final Git-backed deployment.
- Final deployment:
  - Deployment URL: `https://umami-8l7ppgob3-christopherjlim-gmailcoms-projects.vercel.app`
  - Alias: `https://umami.chrisl.im`
  - Status: Ready

### Verification

- Ran local production build successfully with database checks and migrations skipped.
- Ran Jest successfully:
  - 6 test suites passed.
  - 30 tests passed.
- Smoke-tested live production:
  - `/` returned `200`.
  - `/login` returned `200`.
  - `/api/config` returned `200`.
  - `/script.js` returned `200`.
  - `/api/heartbeat` returned `200` with `{"ok":true}`.

### Follow-Ups

- Keep the production database backup through the rollback window.
- Consider setting a stable `APP_SECRET` in a separate planned maintenance step.
- Clean up local env files if they are no longer needed; `.env` and `.env.local` reference different Supabase projects.
