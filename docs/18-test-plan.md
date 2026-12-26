# Test Plan

## 1. Priorities
Safety rules > data isolation > alerts > plan limits > UI.

## 2. Levels
| Level | Tool | Scope |
|---|---|---|
| Unit (API) | pytest | domain, rules, planner |
| Unit (web) | Vitest | `classify`, outbox |
| API | pytest + FastAPI TestClient with fake repos | endpoints |
| Manual | phone and laptop on the live URL | journeys, Urdu, offline |

`shared/rule-vectors.json` runs in **both** pytest and Vitest.

## 3. Boundary values (fasting)
| Value | Expected |
|---|---|
| 19, 601 | rejected |
| 53 | SEVERE_LOW |
| 54, 69 | LOW |
| 70, 130 | IN_RANGE |
| 131, 180 | ABOVE_TARGET |
| 181, 299 | HIGH |
| 300 | VERY_HIGH |
| 112 + confusion | SEVERE_LOW |
| 320 + confusion | VERY_HIGH + emergency call, no sugar step |
| 90 + sweating | LOW |
| meter LO / HI | SEVERE_LOW / VERY_HIGH |

## 4. Adjustment scenarios
| Sequence | Expected |
|---|---|
| H | no change |
| H H | −1 |
| H H H | −1 and doctor flag |
| H H H H | −2 |
| H H H H H H | stays −2 |
| H gap H | no change |
| H H then IN×5 | −1 then restored |
| H H with insulin | no change, doctor flag |
| L H H | no reduction for 7 days |
| L, L in 7 days | doctor flag |
| start 9, H×4 | not below 8 |

## 5. Planner and AI
Budgets 8–12 over 100 seeds never exceed budget · kidney flag → no plan · bad
AI JSON, unknown id or too many portions → rule planner.

## 6. Alerts
Same reading twice → one alert · low then 85 → none · low with no recheck →
alert after 30 min · two `due` calls at once → one message.

## 7. Security
No token → 401 · B using A's ids → 404 · publishable key reads no table ·
secrets absent from the browser bundle · wrong cron secret → 401.

## 8. Responsive and browser
360, 768, 1440 px · Chrome Android, Safari iPhone, desktop Chrome/Edge · RTL ·
200% zoom · keyboard only · offline reload of `/log` and `/safety` · camera
and notification permission denied.

## 9. Demo script
Open link on phone → Urdu onboarding → log 112 → plan → two seeded high days →
airplane mode, log 62 → reconnect → family Telegram → meter and plate photo →
PDF on laptop.

## 10. Exit criteria
No open safety or isolation bug; §3–§7 pass; demo passes twice.
Severity: S1 safety or privacy (now) · S2 core loop (today) · S3 cosmetic.
