# Phase 2 — Backend (Sun 27 morning)

**Goal:** schema, auth, and the readings endpoint working live.
Read: [database](../docs/11-database-design.md),
[access rules](../docs/12-database-security-rls.md), [API](../docs/13-api-spec.md).

## 2.1 Database
Create `supabase/migrations/0001` … `0004` from the docs (0005 in phase 6).
```powershell
npx supabase init
```
```powershell
npx supabase link --project-ref YOUR_REF
```
```powershell
npx supabase db push
```
Enable anonymous sign-ins and asymmetric JWT keys.

## 2.2 API foundations
```
core/auth.py               verify JWT with JWKS (cached) → CurrentUser
core/db.py                 Supabase client with the secret key
core/dependencies.py       build repositories and services per request
repositories/base.py       UserScopedRepository(user_id)
repositories/readings.py  budgets.py  profiles.py  medicines.py
```

## 2.3 Endpoints
`routers/onboarding.py`, `profile.py`, `readings.py`, `home.py`, with
`services/record_reading.py`:
validate → if id exists return stored result → load 14 days → `RuleEngine` →
insert reading, budget, rule events, follow-up.

## 2.4 Food seed
`shared/foods.json` with 50 foods from the
[food doc](../docs/15-food-database.md) plus `name_ur`, category, `gi_level`,
`meal_slots`, role, `swap_ids`, `verified:false`.
`scripts/seed_foods.py` upserts using keys from your local `.env`.

## 2.5 Web side
`lib/supabase/client.ts`, `lib/auth/ensureSession.ts`, `lib/api/ApiClient.ts`
(adds the token, parses errors), `lib/api/types.ts`.

## 2.6 Tests
API tests with fake repositories; isolation tests from the access-rules doc.

## Done when
- [ ] Live `/api/v1/readings` returns the right class for 62 and 195.
- [ ] Same id twice → one row.
- [ ] Publishable key cannot read any table.
- [ ] Request without a token → 401.
