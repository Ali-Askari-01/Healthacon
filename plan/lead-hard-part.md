# Ali Askari — The Hard Part (web)

You own the engine: deployment, Python rules and planner, API core, offline
safety and alerts.

Read: [clinical rules](../docs/05-clinical-rules-spec.md),
[domain model](../docs/10-domain-model-oop.md), [API](../docs/13-api-spec.md).

## Build order
| # | Piece | When | Unblocks |
|---|---|---|---|
| 1 | Skeleton deployed, API types, fakes | Sat | everyone |
| 2 | Vectors, Python and TS classifiers | Sat | safety screen |
| 3 | Budget and rules R1–R9 | Sun | readings API |
| 4 | Database, auth, readings and home API | Sun | all web data |
| 5 | Planner and plans API | Mon | plan page |
| 6 | Outbox and service worker | Mon | offline safety |
| 7 | Telegram, jobs, cron | Tue | family page |
| 8 | AI planner | Tue | AI weekly plan |

## Traps to avoid
**1. Deploy first.** Prove Vercel runs FastAPI, the rewrite works and
deployment protection is not blocking it, before writing features.

**2. Classifier.** `HI`/`LO` has no number. Confusion with 320 must not say
"take sugar". Both languages of code read the same vectors.

**3. Rules.** Cooldown, cap and restore need budget history. A day is a PKT
date. Vercel runs in UTC, so never use the server's local date. A block beats
a reduction. Same reading twice gives the same result.

**4. API.** User id only from the verified token. Repositories take it in the
constructor. Insert-if-absent; a repeat sends nothing. Serverless functions
keep no memory between calls: no in-process queues, caches or timers for
anything that matters.

**5. Planner.** A slot may have no fitting food: allow half quantity or a
low-carb option. Cap attempts. Seeded randomness.

**6. Offline.** A service worker can serve stale pages: version the cache and
clean old ones. Never cache `/api`. Flush the outbox one at a time.

**7. Alerts.** Insert the unique alert row before sending; await the send;
claim follow-ups with `update … returning`; check both secrets.

**8. AI.** Parse → Pydantic → ids exist → portions fit → one retry → rules.
8 second timeout. No names or ids.

## Done when
Test plan §3–7 passes, and on a phone: airplane mode, log 62, see the safety
screen, reconnect, family receives the message.

## Review rule
**Ali Abbas reviews and tests** all safety code before merge.

## If you fall behind
Hand back: AI planner (drop) → weekly and missed-log jobs (drop) → plans API
to Kashan → Telegram to Ali Abbas.

## Using an AI agent
> Read `CLAUDE.md`, `plan/lead-hard-part.md` and linked docs. Do piece 2 only.
> Write tests first. Keep every file under 200 lines.
