# Team Work Split — Shakar Saathi (web)

Team: **Ali Askari · Ali Abbas · Murtaza · Kashan · Ali Arshad**
Stack: **Next.js · FastAPI · Supabase** · free services only.
Submit: **Thu 31 Dec 2026**. Finale: **19 Jan 2027**.
Day-by-day tasks: [team-daily-plan.md](team-daily-plan.md).

Roles are a proposal. Swap on day 1 if skills fit better, then edit this file.

## 1. Who does what
| Person | Role | Mostly | Backup |
|---|---|---|---|
| Ali Askari | Lead + Engine | Python rules, planner, API core, offline, deploy | Ali Abbas |
| Ali Abbas | Reports + Review | Python endpoints and pages: report, family, medicines | Ali Askari |
| Murtaza | Web: main flow | Next.js design, onboarding, logging, safety, home | Kashan |
| Kashan | Web + AI | photos, plan page, push notifications | Murtaza |
| Ali Arshad | Content, QA, Pitch | food data, Urdu, testing, video, deck | Ali Abbas |

Lead's detailed guide: [lead-hard-part.md](lead-hard-part.md).

## 2. Ownership (only the owner edits these)
**Ali Askari** — repo, CI, Vercel, secrets, `scripts/`, `shared/rules*`,
`supabase/`, `api/app/{core,domain,rules,planner}`, readings, home, plans,
alerts and jobs, `web/src/lib/{rules,offline,api}`, service worker.

**Ali Abbas** — `api/app/reports`, contacts and medicines routers and
repositories, refill logic, reports / family / medicines pages, safety review
and tests, Ramadan (if time).

**Murtaza** — `web/src/ui`, layout, fonts, languages, landing, onboarding,
log, safety screen, home, settings.

**Kashan** — photo endpoints and prompts, image resize, confirm reading,
"What I ate", plan page, push subscribe and install hint.

**Ali Arshad** — `shared/foods.json`, Urdu messages, manual testing on phones
and laptop, demo data, video, deck, submission, organisers and clinician.

## 3. Handoffs
| From → To | What | When |
|---|---|---|
| Askari → everyone | live skeleton, API types, fake data | Sat night |
| Askari → Murtaza | TypeScript `classify` | Sat night |
| Arshad → Askari | `foods.json` | Sun morning |
| Askari → all web work | live auth and readings API | Sun noon |
| Murtaza → Kashan, Abbas | UI components | Sun noon |
| Askari → Kashan | plans API | Mon noon |
| Askari → Abbas | rules ready for review | Sun night |
| Everyone → Arshad | features to test | from Mon |

Never wait: build against the [API spec](../docs/13-api-spec.md) with fake data.

## 4. Git rules
1. No direct push to `main`; open a pull request.
2. Branch `name/feature`. Small pull requests, two a day.
3. `git pull origin main` before starting and before pushing.
4. One message file per feature.
5. Never commit `.env` or keys.
6. No file over 200 lines.

First-time setup (after Ali Askari invites you):
```
git clone https://github.com/Ali-Askari-01/Healthacon.git
cd Healthacon
git config user.name "Your Name"
git config user.email "your-github-email"
```
Daily:
```
git checkout main
git pull
git checkout -b yourname/feature
git add .
git commit -m "feat: what you did"
git push -u origin yourname/feature
```

## 5. Daily rhythm
10:00 stand-up · 16:00 merge and test the live URL · 22:00 demo and plan.
Message format: `Done / Next / Blocked`. Stuck 45 minutes? Ask your backup.

## 6. AI coding tools
Give `CLAUDE.md`, the phase file and linked docs. One task at a time. Read
before committing. Askari writes safety code; **Abbas must approve it**.

## 7. Done means
Works on the live URL on a phone and a laptop · both languages · offline and
error states · tests pass · merged.

## 8. If we fall behind
Cut: read-aloud, Ramadan, plate photo, weekly plan, meter photo.
Never cut: safety screen, logging, daily plan, family alert, doctor report.
