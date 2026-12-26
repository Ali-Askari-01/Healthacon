# Risk Register

L = likelihood, I = impact (H/M/L).

## Safety
| Risk | L | I | Mitigation |
|---|---|---|---|
| Wrong thresholds harm a user | M | H | placeholder label, clinician review, no real patients before sign-off |
| Carb cut with insulin or sulfonylurea causes a low | M | H | rule R9 |
| Meter photo misread | M | H | user must confirm |
| mmol/L entered as mg/dL | M | H | detect under 35, ask |
| Python and TypeScript classifiers drift | M | H | shared test cases in CI |
| Recheck reminder never arrives (web) | H | H | on-screen timer, family alert after 30 min |
| Low alert not delivered | M | H | offline screen, call buttons, status |
| User treats app as a doctor | M | H | disclaimers, no dose advice |
| Wrong food values | H | M | source tags, dietitian check, ranges |

## Delivery
| Risk | L | I | Mitigation |
|---|---|---|---|
| Five days is too short | H | H | cut order; Musts first |
| Team new to Python or Next.js | M | H | small tasks, examples, pair on day 1 |
| Web app not accepted as entry | L | H | ask organisers by 27 Dec |
| Vercel does not detect FastAPI | L | M | prove on day 1; `index.py` shim |
| RTL bugs | M | M | logical CSS from the first screen |
| Submission format unknown | M | H | ask by 28 Dec |

## Free-tier platform
| Risk | L | I | Mitigation |
|---|---|---|---|
| Gemini quota exhausted | M | M | cache, rule planner |
| Model renamed or removed | M | M | model id in config |
| Supabase paused | M | H | keep-alive, check before finale |
| Vercel Hobby not allowed once commercial | H | M | change plan or host before paid pilot |
| Cold start slows first request | M | L | open the site before demoing |
| No backups | L | M | seed in git, dump before events |

## Product
| Risk | L | I | Mitigation |
|---|---|---|---|
| iPhone users do not add to home screen | H | M | written steps, calendar fallback |
| Families will not install Telegram | H | M | share and call buttons; pilot feedback |
| Older users find the browser confusing | M | H | home-screen icon, family helps, test with 3 |
| Users stop logging | H | H | one reading a day, reminders |
| AI data terms unacceptable for patients | H | H | change tier or provider before pilot |

Review this list at the end of each day.
