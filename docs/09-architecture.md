# System Architecture

## 1. Context
```mermaid
flowchart LR
  P[Patient app] -->|HTTPS| E[Supabase Edge Functions]
  P -->|RLS reads/writes| DB[(Postgres)]
  E --> DB
  E --> G[Gemini API]
  E --> T[Telegram Bot] --> F[Family]
  C[pg_cron] --> E
  P --> A[Aladhan prayer times]
```

## 2. Layers (dependencies point inward only)
| Layer | Contains | May depend on |
|---|---|---|
| Presentation | screens, components, hooks | Application |
| Application | use cases (`RecordReading`, `BuildPlan`) | Domain, ports |
| Domain | entities, rules, planner | nothing |
| Infrastructure | Supabase repos, AI, Telegram, storage | ports |

`packages/core` holds Domain and ports. It is pure TypeScript with no React,
Supabase or Node imports, so it runs on the phone, in Deno and in Jest.

## 3. Folder layout
```
apps/mobile/
  app/                 routes (thin screens)
  src/features/<name>/ components, hooks, use cases
  src/infra/           supabase, notifications, storage
  src/ui/              design system
  src/i18n/            en.json, ur.json
  src/container.ts     wires interfaces to implementations
packages/core/src/
  domain/  rules/  planner/  report/  ports/
supabase/
  migrations/  seed/  functions/<name>/  functions/_shared/
docs/  plan/
```

## 4. Key flow: record a reading
```mermaid
sequenceDiagram
  App->>Core: evaluate(reading, context)
  Core-->>App: outcome (class, actions)
  App->>App: show safety screen, queue reading
  App->>Fn: record-reading (client id)
  Fn->>Core: evaluate again with server history
  Fn->>DB: reading, budget, rule event, follow-up
  Fn->>Telegram: alert if required
  Fn-->>App: outcome, budget, alerts
```
The device result is shown at once. The server result is authoritative for
history, budget and alerts. Both use the same code and rule version.

## 5. Offline design
- Outbox queue in local storage; flush when online; upsert by id.
- Cache: profile, budget, 7-day plan, food list.
- If an alert cannot be sent, the screen says so and offers call and SMS.

## 6. Sharing core with Edge Functions
Deno cannot read the npm workspace directly. A script
`npm run sync:core` copies `packages/core/src` to
`supabase/functions/_shared/core` before serve or deploy. The copy is
git-ignored. Core uses relative imports with `.ts` extensions.

## 7. Decisions (ADR summary)
| ID | Decision | Why |
|---|---|---|
| A1 | One `core` package, not rules + shared | Less setup for 5 days |
| A2 | Rules run on device and server | Safety offline, trusted history |
| A3 | Rule-based planner first, AI second | Never blank, never unsafe |
| A4 | No photo storage | Privacy, zero storage cost |
| A5 | Anonymous auth | No paid SMS, no email limits |
| A6 | Telegram for automatic alerts | Only free automatic channel chosen |
| A7 | Local notifications, no push | Works offline, no FCM setup |

## 8. Scaling later
Paid AI tier with no-training terms, phone login, WhatsApp Business API,
read replicas, and a web dashboard reusing `core`.
