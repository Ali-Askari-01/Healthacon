# Database Design (Postgres)

`user_id` always equals `auth.uid()`. Times are `timestamptz`; "day" means PKT.

```mermaid
erDiagram
  profiles ||--o{ readings : logs
  profiles ||--o{ medicines : takes
  profiles ||--o{ family_contacts : has
  profiles ||--o{ daily_budgets : gets
  profiles ||--o{ meal_plans : gets
  readings ||--o| followups : schedules
  family_contacts ||--o{ alerts : receives
```

## Migration 0001 — user data
```sql
create table profiles (
  id uuid primary key references auth.users on delete cascade,
  display_name text not null, age int not null check (age >= 18),
  sex text check (sex in ('male','female')),
  weight_kg numeric, height_cm numeric, years_dx int,
  activity text check (activity in ('low','medium','high')),
  language text not null default 'ur', city text default 'Karachi',
  has_kidney_disease boolean default false,
  hypo_risk_meds boolean not null default true,  -- "not sure" = true
  start_portions int not null, ramadan_mode boolean default false,
  created_at timestamptz default now());

create table medicines (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references profiles on delete cascade,
  name text not null,
  drug_class text not null check (drug_class in
    ('metformin','sulfonylurea','insulin','other')),
  units_per_dose numeric not null, doses_per_day int not null,
  units_in_pack numeric, pack_start date, reminder_times time[]);

create table readings (
  id uuid primary key,               -- created on device
  user_id uuid not null references profiles on delete cascade,
  value_mgdl int check (value_mgdl between 20 and 600),
  meter_flag text check (meter_flag in ('HI','LO')),
  tag text not null, symptoms text[] default '{}',
  source text not null check (source in ('manual','photo')),
  class text not null, rule_version text not null,
  measured_at timestamptz not null, created_at timestamptz default now(),
  check (value_mgdl is not null or meter_flag is not null));
create index on readings (user_id, measured_at desc);
```

## Migration 0002 — planning
```sql
create table food_items (
  id text primary key, name_en text not null, name_ur text not null,
  category text not null, serving_desc text not null, serving_g numeric,
  carbs_g numeric not null, carb_portions numeric not null,
  gi_level text, meal_slots text[] not null, role text not null,
  swap_ids text[] default '{}', source text not null,
  verified boolean default false);

create table daily_budgets (
  user_id uuid references profiles on delete cascade, day date,
  portions int not null, reason text not null, rule_version text not null,
  primary key (user_id, day));

create table meal_plans (
  user_id uuid references profiles on delete cascade, day date,
  meals jsonb not null, total_portions numeric not null,
  planner text not null, primary key (user_id, day));

create table food_logs (
  id uuid primary key, user_id uuid references profiles on delete cascade,
  items jsonb not null, est_portions numeric not null,
  created_at timestamptz default now());
```
Alerts, consent and audit tables are in [12](12-database-security-rls.md).

## Changes from the concept model
| Change | Reason |
|---|---|
| `drug_class`, `units_per_dose` | rule R9 and correct run-out maths |
| `followups` table | alert when a low is not rechecked |
| no `photo_url` | photos are never stored |
| no `refill_events` | run-out date is calculated |
| `meter_flag` | meters show HI / LO |
