# Team Work Split — Shakar Saathi

Team: **Ali Askari · Ali Abbas · Murtaza · Kashan · Ali Arshad**
Submit: **Thu 31 Dec 2026**. Finale: **19 Jan 2027**.
Day-by-day tasks: [team-daily-plan.md](team-daily-plan.md).

Roles are a starting proposal. Swap them on day 1 if someone's skills fit
another role better, then edit this file.

## 1. Who does what
| Person | Role | In one line | Backup |
|---|---|---|---|
| Ali Askari | Lead + Engine | safety rules, planner, backend, alerts | Ali Abbas |
| Ali Abbas | Reports + Review | reports, family and medicine, safety testing | Ali Askari |
| Murtaza | Mobile: main flow | design, onboarding, logging, safety | Kashan |
| Kashan | Mobile + AI photos | meter and plate photos, plan screen | Murtaza |
| Ali Arshad | Content, QA, Pitch | food data, Urdu, testing, video, deck | Ali Abbas |

Ali Askari has taken the hardest parts: see [lead-hard-part.md](lead-hard-part.md).

## 2. Ownership (only the owner edits these)
### Ali Askari
- Repo, CI, `scripts/`, `supabase/migrations/`, secrets, merging
- `packages/core/`: types, ports, rules, budget, planner
- `record-reading`, `generate-plan`, alerts, Telegram, cron, `delete-account`
- Offline outbox, release APK

### Ali Abbas
- Report builder and chart (`core/src/report/`), reports screen, PDF share
- Refill calculator, family screens, medicine screens
- Reviews and tests all safety rules; Ramadan policy (only if time)

### Murtaza
- `apps/mobile/src/ui/`, theme, fonts, i18n setup
- Onboarding, log reading, safety screens, home, settings

### Kashan
- `analyze-photo` and its prompts
- Camera, meter confirm, "What I ate", plan screen
- Local reminders

### Ali Arshad
- `supabase/seed/foods.csv` (50 dishes) and `foods.json`
- Urdu translation and proofreading
- Manual testing, demo data, video, deck, submission
- Contact organisers and a doctor or dietitian

## 3. Handoffs (who waits for whom)
| From → To | What | When |
|---|---|---|
| Askari → everyone | types, ports, fake data | Sat night |
| Askari → Murtaza | classifier (safety screen) | Sat night |
| Askari → all app work | Supabase URL, key, client | Sun noon |
| Arshad → Askari | `foods.csv` | Sun morning |
| Askari → Kashan | planner (plan screen) | Mon noon |
| Askari → Abbas | rules ready for review | Sun night |
| Murtaza → Kashan, Abbas | UI components | Sun noon |
| Everyone → Arshad | working features to test | from Mon |

Never wait idle: use the interface with fake data and swap in the real code
later.

## 4. Git rules (avoid conflicts)
1. Never push directly to `main`; open a pull request.
2. Branch name: `name/feature`, for example `murtaza/safety-screen`.
3. Small pull requests, at least two a day.
4. `git pull origin main` before starting and before pushing.
5. Text files are one per feature (`en/logging.json`, `ur/logging.json`).
6. Never commit `.env`, keys or the keystore.
7. No file over 200 lines.

First-time setup for each member (Ali Askari invites you on GitHub first):
```
git clone https://github.com/Ali-Askari-01/Healthacon.git
cd Healthacon
git config user.name "Your Name"
git config user.email "your-github-email"
```
Daily work:
```
git checkout main
git pull
git checkout -b yourname/feature
git add .
git commit -m "feat: what you did"
git push -u origin yourname/feature
```

## 5. Daily rhythm
| Time | What (15 minutes each) |
|---|---|
| 10:00 | Stand-up: done, doing, blocked |
| 16:00 | Integration: merge and run on one phone |
| 22:00 | Demo of the day, plan tomorrow |

WhatsApp message format: `Done: … / Next: … / Blocked: …`
Stuck for 45 minutes? Say so. The backup person helps.

## 6. Using AI coding tools
Give the tool `CLAUDE.md`, your phase file and the docs it links. Ask for one
task at a time. Read the code before committing. Safety code needs a second
person's review: Askari writes it and **Abbas must approve** any rule change.

## 7. Definition of done
Works on a real phone · both languages · offline and error states handled ·
tests pass for logic · merged into `main`.

## 8. If we fall behind
Cut in this order: read-aloud, Ramadan, plate photo, weekly plan, meter photo.
Never cut: safety screen, logging, daily plan, family alert, doctor report.
Ali Askari makes the final call at the 22:00 demo.
