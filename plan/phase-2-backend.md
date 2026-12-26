# Phase 2 — Backend (Sun 27 morning)

**Goal:** schema, security, login, food data, and the first function.
Read: [database](../docs/11-database-design.md),
[RLS](../docs/12-database-security-rls.md), [API](../docs/13-api-spec.md),
[foods](../docs/15-food-database.md).

## 2.1 Migrations
```powershell
npx supabase init
```
Create `supabase/migrations/0001_users.sql` … `0004_rls.sql` from the docs.
Add `0005_cron.sql` in phase 6, after `daily-jobs` is deployed.
```powershell
npx supabase link --project-ref YOUR_REF
```
```powershell
npx supabase db push
```

## 2.2 Auth
- [ ] Enable anonymous sign-ins in the dashboard.
- [ ] `apps/mobile/src/infra/supabase/client.ts` with encrypted session storage.
- [ ] `AuthService.ensureSession()` signs in anonymously once.

## 2.3 Food seed
- [ ] `supabase/seed/foods.csv` — 50 rows from the food doc, plus `name_ur`,
      category, `gi_level`, `meal_slots`, role, `swap_ids`, `verified=false`.
- [ ] `scripts/seed-foods.mjs` reads CSV and upserts with the service key
      from your shell, never from a committed file.
- [ ] Export the same data to `apps/mobile/assets/foods.json` for offline.

## 2.4 Shared core in functions
- [ ] `scripts/sync-core.mjs`: delete and copy `packages/core/src` →
      `supabase/functions/_shared/core`.
- [ ] `_shared/http.ts` (JSON, errors, CORS), `_shared/auth.ts` (user from
      JWT), `_shared/db.ts` (service client).

## 2.5 First function: record-reading
```
functions/record-reading/index.ts    parse, auth, call use case
functions/_shared/usecases/RecordReading.ts
functions/_shared/repos/SupabaseReadingRepo.ts
functions/_shared/repos/SupabaseBudgetRepo.ts
```
Steps: validate → if id exists return stored result → load history 14 days →
`RuleEngine.evaluate` → insert reading, tomorrow's budget, rule events,
follow-up for lows. Alerts are added in phase 6.
```powershell
npm run sync:core
```
```powershell
npx supabase functions deploy record-reading
```

## 2.6 Verify isolation
`scripts/test-rls.mjs`: two anonymous users; B must see none of A's rows.

## Done when
- [ ] Tables and policies applied; RLS script passes.
- [ ] Food rows visible to a signed-in user.
- [ ] `record-reading` returns a correct class for 62 and 195.
- [ ] Sending the same id twice creates one row.
