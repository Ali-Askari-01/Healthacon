# Alerts Tables, Row Level Security and Cron

## Migration 0003 — alerts, consent, audit
```sql
create table family_contacts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references profiles on delete cascade,
  name text not null, phone text, relation text,
  telegram_chat_id bigint, link_code text unique, link_expires timestamptz,
  alerts_enabled boolean default true, weekly_enabled boolean default false);

create table followups (
  reading_id uuid primary key references readings on delete cascade,
  user_id uuid not null references profiles on delete cascade,
  due_at timestamptz not null, status text not null default 'pending');

create table alerts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references profiles on delete cascade,
  contact_id uuid references family_contacts on delete cascade,
  type text not null, dedupe_key text not null unique,
  status text not null default 'queued', created_at timestamptz default now(),
  sent_at timestamptz);

create table consents (
  user_id uuid references profiles on delete cascade,
  kind text, version text, granted boolean, at timestamptz default now(),
  primary key (user_id, kind, version));

create table rule_versions (
  version text primary key, config jsonb not null,
  reviewed_by text, reviewed_at date);

create table rule_events (
  id bigserial primary key,
  user_id uuid references profiles on delete cascade,
  reading_id uuid, rule_id text, rule_version text,
  at timestamptz default now());

create table ai_usage (
  user_id uuid references auth.users on delete cascade,
  day date, kind text, count int default 0,
  primary key (user_id, day, kind));
```

## Migration 0004 — RLS
```sql
alter table profiles enable row level security;
create policy own_profile on profiles for all
  using (id = auth.uid()) with check (id = auth.uid());

-- repeat for: medicines, family_contacts, food_logs, consents
alter table medicines enable row level security;
create policy own_rows on medicines for all
  using (user_id = auth.uid()) with check (user_id = auth.uid());

-- read-only for the user; written by functions (service role)
-- repeat for: readings, daily_budgets, meal_plans, alerts
alter table readings enable row level security;
create policy read_own on readings for select using (user_id = auth.uid());

-- server only: enable RLS and add no policy
alter table followups enable row level security;
alter table rule_events enable row level security;
alter table ai_usage enable row level security;

alter table food_items enable row level security;
create policy read_food on food_items for select to authenticated using (true);
alter table rule_versions enable row level security;
create policy read_rules on rule_versions for select to authenticated using (true);
```
Users must not set `telegram_chat_id` themselves:
```sql
revoke insert, update on family_contacts from authenticated;
grant insert (id,user_id,name,phone,relation) on family_contacts to authenticated;
grant update (name,phone,relation,alerts_enabled,weekly_enabled)
  on family_contacts to authenticated;
```

## Migration 0005 — cron
```sql
create extension if not exists pg_cron;
create extension if not exists pg_net;
-- store url and secret in Vault first, then:
select cron.schedule('followups', '*/5 * * * *', $$
  select net.http_post(
    url := (select decrypted_secret from vault.decrypted_secrets
            where name='fn_url') || '/daily-jobs',
    headers := jsonb_build_object('x-cron-secret',
      (select decrypted_secret from vault.decrypted_secrets
       where name='cron_secret')),
    body := '{"job":"followups"}'::jsonb) $$);
```
Also schedule `missed-log` at `0 15 * * *` (20:00 PKT) and `weekly` at
`0 14 * * 0` (Sunday 19:00 PKT). Cron uses UTC.

## RLS test
Sign in as user A, try to select user B's readings: expect zero rows.
