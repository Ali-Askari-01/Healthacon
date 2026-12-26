# Test Plan

## 1. Priorities
Safety rules > data isolation > alerts > plan limits > UI.

## 2. Levels
| Level | Tool | Scope |
|---|---|---|
| Unit | Jest | `packages/core` (100% of rule branches) |
| Integration | local scripts against Supabase | functions, RLS |
| Manual | physical Android phone | journeys, Urdu, offline |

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
| 320 + confusion | VERY_HIGH + EMERGENCY_CALL, no sugar step |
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

## 5. Planner
- For budgets 8–12 across 100 seeds: totals never exceed budget.
- Treat only when flag is true. Kidney flag → no plan.
- AI returns bad JSON, unknown id or too many portions → fallback.

## 6. Alerts
- Same reading sent twice → one alert.
- Low then 85 within 15 min → no family alert.
- Low with no recheck → alert after 30 min.
- Unlinked contact → nothing sent, app shows warning.

## 7. Manual demo script
1. Fresh install, Urdu onboarding.
2. Log 112 → plan appears.
3. Log 195 two days (seeded) → budget drops with reason.
4. Airplane mode, log 62 → safety screen.
5. Online → family Telegram message arrives.
6. Photograph a meter and a plate.
7. Share the PDF.

## 8. Device checks
Small screen, font scale 1.4, RTL, notification permission denied, camera
denied, no network, slow network.

## 9. Exit criteria
No open safety or data-isolation bug. All §3–§6 pass. Demo script passes twice.

## 10. Bug severity
S1 safety or privacy (fix now) · S2 core loop broken (fix today) ·
S3 cosmetic (backlog).
