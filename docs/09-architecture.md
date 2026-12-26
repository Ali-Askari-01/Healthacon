# System Architecture

## 1. Context
```mermaid
flowchart LR
  B[Browser / PWA] -->|/api rewrite| A[FastAPI on Vercel]
  B -->|sign in only| S[Supabase Auth]
  A --> DB[(Supabase Postgres)]
  A --> G[Gemini]
  A --> T[Telegram] --> F[Family]
  A -->|web push| B
  C[pg_cron] -->|HTTPS + secret| A
```
**One data door:** the browser talks to Supabase only to sign in. All data
goes through FastAPI.

## 2. Layers (dependencies point inward)
| Layer | API | Web |
|---|---|---|
| Presentation | `routers/` | `app/`, `ui/` |
| Application | `services/` | `features/*/hooks` |
| Domain | `domain/`, `rules/`, `planner/` | `lib/rules/` |
| Infrastructure | `repositories/`, `ai/`, `alerts/` | `lib/api`, `lib/offline` |

API domain code imports no FastAPI and no Supabase.

## 3. Folder layout
```
web/
  src/app/            routes
  src/features/       onboarding, logging, safety, plan, family, reports
  src/ui/             design system
  src/lib/            api, supabase, offline, rules, push
  src/messages/       en/*.json, ur/*.json
  src/shared/         copied from /shared
  public/             manifest, icons, sw.js
api/
  app/                main.py, core, domain, rules, planner, services,
                      repositories, routers, ai, alerts, reports, data
  tests/
shared/               rules.config.json, rule-vectors.json, foods.json
supabase/migrations/
docs/  plan/  scripts/
```

## 4. Record a reading
```mermaid
sequenceDiagram
  Browser->>Browser: classify offline, show safety screen
  Browser->>API: POST /readings (client id)
  API->>Rules: evaluate with server history
  API->>DB: reading, budget, events, follow-up
  API->>Telegram: alert if required
  API-->>Browser: outcome and budget
```
The browser result is instant. The server result is authoritative.

## 5. Offline design (PWA)
- Service worker caches the app shell, `/log`, `/safety`, fonts, icons.
- IndexedDB holds the outbox, profile, budget and seven-day plan.
- Outbox flushes on load, on `online` and after a save. No reliance on
  Background Sync, which not every browser has.
- Health responses are not kept in the HTTP cache.

## 6. Shared data, one source
`scripts/sync_shared.py` copies `shared/` into `api/app/data/` and
`web/src/shared/`. Copies are committed so each Vercel project builds alone.
CI fails if a copy differs.

## 7. Decisions
| ID | Decision | Why |
|---|---|---|
| A1 | Responsive PWA, not native | team decision; one link, any device |
| A2 | Python engine is authoritative | one place for rules |
| A3 | Only the classifier repeated in TypeScript | offline safety, little duplication |
| A4 | All data through FastAPI | one security model |
| A5 | Rule-based planner first, AI second | never blank, never unsafe |
| A6 | `pg_cron` calls the API | free scheduler every 5 minutes |
| A7 | No photo storage | privacy, no cost |
| A8 | Anonymous auth | no SMS or email cost |
| A9 | Same-origin `/api` rewrite | no CORS setup |
