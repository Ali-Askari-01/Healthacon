# Phase 6 — Family Alerts and Medicines (Tue 29 afternoon)

**Goal:** the family is told when it matters; medicine does not run out.
Read: [alerts](../docs/16-alerts-notifications.md),
[access rules and cron](../docs/12-database-security-rls.md).

## 6.1 Alerts (`api/app/alerts`)
```
base.py  telegram.py  web_push.py
service.py        event → recipients → dedupe → send
templates.py      en + ur
routers/contacts.py  telegram.py  push.py  jobs.py
services/jobs/due.py  missed_log.py  weekly.py
```
Call the service from `record_reading`. Await sends before responding: a
serverless function may stop after the response.

## 6.2 Setup
- [ ] `setWebhook` with `secret_token`.
- [ ] VAPID keys in both Vercel projects.
- [ ] Vault secrets, migration 0005, check `cron.job`.

## 6.3 Medicines
`domain/refill.py`:
```python
run_out = pack_start + timedelta(days=int(units_in_pack //
          (units_per_dose * doses_per_day)))
remind = run_out - timedelta(days=3)
```

## 6.4 Web
`app/more/family`, `app/more/medicines`, `ContactForm`, `LinkStatus`,
`AlertHistory`, `ShareButtons` (wa.me, sms, tel), `lib/push/PushManager.ts`,
`public/sw.js` push and click handlers, `InstallHint.tsx` for iPhone,
`.ics` download fallback.

## Done when
- [ ] A second phone links and receives a severe-low message.
- [ ] Unresolved low alerts after 30 minutes (shorten delay to test).
- [ ] Recheck of 85 closes the follow-up.
- [ ] Same reading twice → one message.
- [ ] A push reminder arrives on Android Chrome.
- [ ] 30 units at 2 a day → 15 days.
