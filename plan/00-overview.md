# Implementation Plan — Overview (web)

Start: Sat 26 Dec 2026. Submit: Thu 31 Dec 2026. Cost: **zero**.
Stack: Next.js · FastAPI · Supabase · Vercel free.

## Phases
| Phase | File | Day | Result |
|---|---|---|---|
| 0 | [Setup](phase-0-setup.md) | Sat 26 | live hello-world web and API |
| 1 | [Core rules](phase-1-core-rules.md) | Sat 26 | tested Python rule engine |
| 2 | [Backend](phase-2-backend.md) | Sun 27 am | database, auth, readings API |
| 3 | [Logging and safety](phase-3-onboarding-safety.md) | Sun 27 | onboarding → safety screen |
| 4 | [Meal planning](phase-4-meal-planning.md) | Mon 28 | plans that adjust |
| 5 | [AI photos](phase-5-ai-photos.md) | Tue 29 am | meter and plate |
| 6 | [Family and medicine](phase-6-family-meds.md) | Tue 29 pm | alerts, reminders |
| 7 | [Report, Ramadan, polish](phase-7-report-polish.md) | Wed 30 | PDF, Urdu, responsive pass |
| 8 | [Release and pitch](phase-8-release-pitch.md) | Thu 31 | live URL, video, submission |

## Team
[Work split](team-work-split.md) · [Daily plan](team-daily-plan.md) ·
[Lead's hard part](lead-hard-part.md)

## Rules of the road
1. Deploy from day 1; test on the live URL, on a phone.
2. Every file ≤ 200 lines.
3. Test logic as you write it.
4. Design at 360 px first.
5. Cut in this order: read-aloud, Ramadan, plate photo, weekly plan, meter photo.

## Contract first
The web and API teams work in parallel from
[the API spec](../docs/13-api-spec.md). Web uses fake responses until the
endpoint is live.

## After submission
| Dates | Work |
|---|---|
| 1–7 Jan | clinician review; fix findings |
| 8–12 Jan | test with 3 older users on their own phones |
| 13–16 Jan | pharmacy and clinic letters of intent |
| 17–18 Jan | rehearse, record backup, wake Supabase |
| 19 Jan | finale |
