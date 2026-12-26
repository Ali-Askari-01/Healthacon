# Risk Register

L = likelihood, I = impact (H/M/L).

## Safety
| Risk | L | I | Mitigation |
|---|---|---|---|
| Wrong thresholds harm a user | M | H | placeholder label, clinician review, no real patients before sign-off |
| Carb cut with insulin or sulfonylurea causes a low | M | H | rule R9 |
| OCR misreads 56 as 156 | M | H | user must confirm; large display of number |
| mmol/L entered as mg/dL | M | H | detect values under 35, ask |
| Low alert not delivered | M | H | offline screen, call buttons, delivery status |
| User treats app as a doctor | M | H | disclaimers, no dose advice |
| Wrong food values | H | M | source tags, dietitian check, ranges |

## Delivery
| Risk | L | I | Mitigation |
|---|---|---|---|
| Five days is too short | H | H | cut order in PRD; Musts first |
| Android build problems | M | H | build an empty APK on day 1 |
| Node 26 incompatibility | M | M | switch to Node 22 LTS early |
| RTL bugs | M | M | test Urdu from the first screen |
| Core sync to Deno fails | M | M | prove it in phase 2 |
| Submission format unknown | M | H | confirm with organisers by 28 Dec |

## Platform (free tier)
| Risk | L | I | Mitigation |
|---|---|---|---|
| Gemini quota exhausted on demo day | M | M | cache, fallback planner, spare key project |
| Free model renamed or removed | M | M | model id in config, adapter |
| Supabase project paused | M | H | keep-alive workflow, check before finale |
| No database backups | L | M | seed in git, dump before events |

## Product and business
| Risk | L | I | Mitigation |
|---|---|---|---|
| Families will not install Telegram | H | M | share and call fallbacks; test in pilot; paid WhatsApp later |
| Older users find it hard | M | H | usability test with 3 people before finale |
| Users stop logging | H | H | one reading a day, reminders, visible value |
| AI data terms unacceptable for patients | H | H | change tier or provider before pilot |
| Pharma sponsorship conflicts with trust | M | M | brand-neutral rule, written policy |

## Review
Re-read this list at the end of each build day; record new risks here.
