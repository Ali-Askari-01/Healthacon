# API Specification

Two ways to reach data:
1. **supabase-js with RLS** — profiles, medicines, family contacts, food logs
   (read/write); readings, budgets, plans, alerts, food items (read).
2. **Edge Functions** — anything needing rules, secrets or AI.

Base: `{SUPABASE_URL}/functions/v1/` · Header: `Authorization: Bearer <jwt>`

## Error shape
```json
{ "error": { "code": "VALIDATION", "message": "value out of range" } }
```
| Code | HTTP |
|---|---|
| VALIDATION | 400 |
| UNAUTHORIZED | 401 |
| QUOTA_EXCEEDED | 429 |
| AI_UNAVAILABLE | 503 |
| INTERNAL | 500 |

## POST record-reading
```json
{ "id":"uuid", "valueMgdl":62, "meterFlag":null, "tag":"fasting",
  "symptoms":["sweating"], "source":"manual",
  "measuredAt":"2026-12-27T07:05:00+05:00" }
```
```json
{ "class":"LOW", "actions":["FAST_SUGAR","RECHECK_15"],
  "doctorFlag":false, "activity":{"allowed":false,"reason":"low"},
  "budget":{"day":"2026-12-28","portions":10,"reason":"LOW_GUARD"},
  "followupDueAt":"2026-12-27T07:35:00+05:00",
  "alerts":[], "ruleVersion":"0.1.0-placeholder" }
```
Idempotent: the same `id` returns the stored result and sends no new alert.

## POST generate-plan
```json
{ "from":"2026-12-28", "days":7, "prefer":"ai" }
```
```json
{ "planner":"ai", "plans":[ { "day":"2026-12-28", "totalPortions":10,
  "meals":[ {"slot":"breakfast","items":[{"foodId":"egg_omelette","quantity":1}]} ]
} ] }
```
If AI fails or is over quota, returns `"planner":"rules"` with status 200.

## POST analyze-photo
```json
{ "kind":"meter", "imageBase64":"...", "mime":"image/jpeg" }
{ "kind":"plate", "imageBase64":null, "text":"2 roti aur daal" }
```
```json
{ "meter": { "value":112, "unit":"mg/dL", "confidence":"high" } }
{ "items":[{"foodId":"chapati_large","quantity":2,"confidence":"medium"}],
  "portionsMin":5, "portionsMax":6, "unmatched":[] }
```
Image ≤ 1 MB after resize. Nothing is stored.

## POST link-telegram
`{ "contactId":"uuid" }` →
`{ "url":"https://t.me/<bot>?start=<code>", "expiresAt":"..." }`

## POST telegram-webhook
Called by Telegram only. Verifies header
`X-Telegram-Bot-Api-Secret-Token`. `/start <code>` links the chat.
`/stop` unlinks it. JWT verification off for this function.

## POST daily-jobs
Header `x-cron-secret`. Body `{ "job":"followups"|"missed-log"|"weekly" }`.
JWT verification off.

## POST delete-account
`{ "confirm": true }` → deletes the auth user; cascades all rows.

## Rate limits per user per day
meter photos 10 · plate analyses 10 · AI plans 3 · readings 50.
