# Technical Requirements Document (TRD)

## 1. Stack
| Layer | Choice |
|---|---|
| Web | Next.js 16 (App Router), TypeScript strict, Tailwind CSS |
| API | FastAPI, Python 3.12+, Pydantic v2 |
| Data and auth | Supabase Postgres + anonymous auth |
| Hosting | Vercel Hobby: one project for `web/`, one for `api/` |

## 2. Everything is free
| Need | Choice | Free limit to watch |
|---|---|---|
| Hosting web + API | Vercel Hobby | non-commercial only; 300 s per call |
| Database, auth | Supabase Free | 500 MB; pauses after 7 idle days; no backups |
| Scheduler | Supabase `pg_cron` + `pg_net` | Vercel cron is only daily, so not used |
| AI | Gemini API free tier | low daily quota; data used by Google |
| AI fallback | rule-based planner, manual entry | none |
| Family alerts | Telegram Bot API | free |
| Manual share | `wa.me`, `sms:`, `tel:` links | carrier rates |
| Reminders | Web Push (VAPID, `pywebpush`) | permission; iPhone needs home screen |
| PDF | `fpdf2` | — |
| Prayer times | Aladhan API | cache daily |
| Source, CI, keep-alive | GitHub + Actions | free minutes |
| Domain | `*.vercel.app` | no paid domain |

Backup host if Vercel fails: Render free (sleeps after 15 minutes, about one
minute to wake).

**Web libraries:** `@supabase/supabase-js`, `next-intl`, `zustand`,
`idb-keyval`, `recharts`, `vitest`.
**API libraries:** `fastapi`, `pydantic-settings`, `supabase`, `httpx`,
`pyjwt[crypto]`, `pywebpush`, `fpdf2`, `pytest`, `ruff`, `mypy`.

## 3. Browsers
Chrome on Android (primary), Safari on iPhone 16.4+, desktop Chrome and Edge.

## 4. Non-functional requirements
| Area | Requirement |
|---|---|
| Safety latency | classification and safety screen < 300 ms, offline |
| Page load | usable < 3 s on 4G |
| Offline | log, safety, cached plan, cached profile |
| AI latency | photo result < 8 s, else manual entry |
| Reliability | idempotent writes by client UUID |
| Security | every query scoped by the verified user; no secrets in browser |
| Privacy | photos never stored; no names sent to AI |
| Accessibility | [06](06-ux-design-system.md) §9 |
| Localisation | `ur` and `en` |
| Maintainability | files ≤ 200 lines; rules fully tested |

## 5. Environment variables
| Variable | Where |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_KEY` | web |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | web |
| `API_URL` | web server only (for rewrites) |
| `SUPABASE_URL`, `SUPABASE_SECRET_KEY` | api |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | api |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET` | api |
| `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | api |
| `CRON_SECRET` | api and Supabase Vault |

`NEXT_PUBLIC_*` values are visible to everyone: never put a secret there.

## 6. Constraints
- Web push and service workers need HTTPS (localhost is fine in development).
- A closed or offline browser cannot be woken for a reminder.
- Clearing browser data loses an anonymous account. Say so in settings.
