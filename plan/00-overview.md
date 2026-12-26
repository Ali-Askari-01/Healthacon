# Implementation Plan — Overview

Start: Sat 26 Dec 2026. Submit: Thu 31 Dec 2026.

## Phases
| Phase | File | Day | Result |
|---|---|---|---|
| 0 | [Setup](phase-0-setup.md) | Sat 26 | empty app on a phone |
| 1 | [Core rules](phase-1-core-rules.md) | Sat 26 | tested rule engine |
| 2 | [Backend](phase-2-backend.md) | Sun 27 am | database, auth, food seed |
| 3 | [Logging and safety](phase-3-onboarding-safety.md) | Sun 27 | onboarding → safety screen |
| 4 | [Meal planning](phase-4-meal-planning.md) | Mon 28 | plans that adjust |
| 5 | [AI photos](phase-5-ai-photos.md) | Tue 29 am | meter and plate |
| 6 | [Family and medicine](phase-6-family-meds.md) | Tue 29 pm | alerts, reminders |
| 7 | [Report, Ramadan, polish](phase-7-report-polish.md) | Wed 30 | PDF, Urdu pass |
| 8 | [Release and pitch](phase-8-release-pitch.md) | Thu 31 | APK, video, submission |

## Rules of the road
1. Finish a phase's "Done when" list before the next.
2. Every file ≤ 200 lines.
3. Test core logic as you write it.
4. Commit after every task.
5. Build Musts first; cut in this order: read-aloud, Ramadan, plate photo,
   weekly plan, meter photo.

## Split for a team
| Person | Phases |
|---|---|
| A (logic/backend) | 1, 2, 4, 6 server |
| B (mobile/UI) | 0, 3, 6 app, 7 |
| C (content) | food data, Urdu strings, clinician contact, pitch |

Solo: go in order. After phase 1, A and B need only the interfaces in
[domain model](../docs/10-domain-model-oop.md) to work in parallel.

## Dependency map
```mermaid
flowchart LR
  P0 --> P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8
  P1 --> P3
```

## After submission
| Dates | Work |
|---|---|
| 1–7 Jan | clinician review of rules and food data; fix findings |
| 8–12 Jan | test with 3 older users; fix top issues |
| 13–16 Jan | pharmacy and clinic letters of intent |
| 17–18 Jan | rehearse live demo, record backup, wake Supabase |
| 19 Jan | finale |

## How to hand a task to an AI agent
> Read `CLAUDE.md`, then `plan/phase-N-….md` and the docs it links. Do task
> N.M only. Write tests first for core code. Keep files under 200 lines.
