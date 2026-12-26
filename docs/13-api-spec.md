# API Specification (FastAPI)

Base `/api/v1`. The browser calls it on the same origin; Next.js rewrites to
the API project. Header: `Authorization: Bearer <Supabase JWT>`.
Live docs are generated at `/docs` (turn off or protect in production).

## Endpoints
| Method and path | Purpose |
|---|---|
| GET `/health` | liveness, rule version |
| POST `/onboarding` | profile, consents, medicines, first budget |
| GET, PATCH `/profile` | profile and settings |
| GET `/home` | latest reading, budget, today's plan, flags |
| POST `/readings` · GET `/readings?days=30` | log and history |
| GET `/plans?from=&days=7` · POST `/plans/generate` | plans |
| GET `/foods` | food list |
| POST `/food-logs` | what I ate |
| POST `/photos/meter` · `/photos/plate` | AI reading of images or text |
| GET, POST, PATCH, DELETE `/medicines` | medicines and refills |
| GET, POST, PATCH, DELETE `/contacts` | family |
| POST `/contacts/{id}/telegram-link` | one-time link |
| GET `/alerts` | alert history |
| POST, DELETE `/push/subscriptions` | web push |
| GET, PUT `/reminders` | reminder times |
| GET `/reports/doctor.pdf?days=30` | PDF |
| DELETE `/account` | erase everything |
| POST `/telegram/webhook` | Telegram only, secret header |
| POST `/jobs/{due\|missed-log\|weekly}` | cron only, secret header |

## Record a reading
```json
{ "id":"uuid", "valueMgdl":62, "meterFlag":null, "tag":"fasting",
  "symptoms":["sweating"], "source":"manual",
  "measuredAt":"2026-12-27T07:05:00+05:00" }
```
```json
{ "class":"LOW", "emergencyCall":false,
  "actions":["FAST_SUGAR","RECHECK_15"], "doctorFlag":false,
  "activity":{"allowed":false,"reason":"low"},
  "budget":{"day":"2026-12-28","portions":10,"reason":"LOW_GUARD"},
  "followupDueAt":"2026-12-27T07:35:00+05:00",
  "alerts":[], "ruleVersion":"0.1.0-placeholder" }
```
Same `id` again returns the stored result and sends nothing.

## Photos
`multipart/form-data` with `file` (≤ 1 MB, JPEG/PNG), or `text` for plate.
```json
{ "value":112, "unit":"mg/dL", "flag":null, "confidence":"high" }
{ "items":[{"foodId":"chapati_large","quantity":2,"confidence":"medium"}],
  "portionsMin":5, "portionsMax":6, "unmatched":[] }
```

## Errors
```json
{ "error": { "code":"VALIDATION", "message":"value out of range" } }
```
`VALIDATION` 400 · `UNAUTHORIZED` 401 · `NOT_FOUND` 404 ·
`QUOTA_EXCEEDED` 429 · `AI_UNAVAILABLE` 503 · `INTERNAL` 500

## Auth
Verify the JWT signature with the project's JWKS
(`/auth/v1/.well-known/jwks.json`), check `exp` and `aud`, take `sub` as the
user id. Enable asymmetric signing keys in the Supabase project.

## Limits per user per day
meter photos 10 · plate 10 · AI plans 3 · readings 50.
