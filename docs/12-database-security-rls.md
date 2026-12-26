# Alert Tables, Access Rules and Cron

## Migration 0003 — alerts, reminders, consent, audit
```sql
create table family_contacts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references profiles on delete cascade,
  name text not null, phone text, relation text,
  telegram_chat_id bigint, link_code text unique, link_expires timestamptz,
  alerts_enabled boolean default true, weekly_enabled boolean default false);

create table push_subscriptions (
  endpoint text primary key,
  user_id uuid not null references profiles on delete cascade,
  p256dh text not null, auth_key text not null,
  created_at timestamptz default now());

create table reminders (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references profiles on delete cascade,
  kind text not null, medicine_id uuid references medicines on delete cascade,
  time_pkt time not null, enabled boolean default true, last_sent_on date);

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

## Migration 0004 — lock the direct door
The browser never queries tables. Enable RLS on **every** table and add **no
policy**, so the publishable key can read and write nothing.
```sql
do $$ declare t record; begin
  for t in select tablename from pg_tables where schemaname = 'public' loop
    execute format('alter table public.%I enable row level security', t.tablename);
  end loop;
end $$;
```
Every new table migration must enable RLS too.

FastAPI uses the secret key, which bypasses RLS, so **isolation is enforced in
repositories**: each takes the user id from the verified token.

## Migration 0005 — cron (after the API is deployed)
```sql
create extension if not exists pg_cron;
create extension if not exists pg_net;
-- first store api_url and cron_secret in Vault
select cron.schedule('due', '*/5 * * * *', $$
  select net.http_post(
    url := (select decrypted_secret from vault.decrypted_secrets
            where name='api_url') || '/api/v1/jobs/due',
    headers := jsonb_build_object('x-cron-secret',
      (select decrypted_secret from vault.decrypted_secrets
       where name='cron_secret'))) $$);
```
Also `missed-log` at `0 15 * * *` (20:00 PKT) and `weekly` at `0 14 * * 0`.
Cron uses UTC.

## Isolation tests
1. With the publishable key, `select * from readings` returns nothing.
2. User B calling every endpoint with A's ids gets 404.
