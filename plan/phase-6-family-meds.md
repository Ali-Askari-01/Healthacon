# Phase 6 — Family Alerts and Medicines (Tue 29 afternoon)

**Goal:** the family is told when it matters; medicine does not run out.
Read: [alerts](../docs/16-alerts-notifications.md),
[RLS and cron](../docs/12-database-security-rls.md).

## 6.1 Telegram
```
_shared/alerts/AlertChannel.ts
_shared/alerts/TelegramChannel.ts
_shared/alerts/AlertService.ts     event → contacts → dedupe → send
_shared/alerts/templates.ts        en + ur
functions/link-telegram/index.ts
functions/telegram-webhook/index.ts
```
```powershell
npx supabase functions deploy telegram-webhook --no-verify-jwt
```
Set the webhook with `secret_token`. Then call `AlertService` from
`RecordReading`.

## 6.2 Scheduled jobs
`functions/daily-jobs/index.ts`, `_shared/jobs/FollowupJob.ts`,
`MissedLogJob.ts`, `WeeklySummaryJob.ts`.
```powershell
npx supabase functions deploy daily-jobs --no-verify-jwt
```
Add Vault secrets, run migration 0005, check `cron.job`.

## 6.3 Family screens
`app/family.tsx`, `ContactForm.tsx`, `LinkStatus.tsx`, `AlertHistory.tsx`,
`ShareAlert.ts` (wa.me, sms, tel). Show "alerts will not be sent" while
unlinked. Sharing consent is required to add a contact.

## 6.4 Medicines
`core/src/domain/RefillCalculator.ts`:
```ts
runOutDay = packStart + floor(unitsInPack / (unitsPerDose * dosesPerDay))
remindDay = runOutDay - 3
```
Skip when `unitsInPack` is empty. `app/medicines.tsx`, `MedicineForm.tsx`,
`MedicineRow.tsx`, "Refilled" resets `packStart`.

## 6.5 Local reminders
`src/infra/notifications/ReminderScheduler.ts`: `rescheduleAll()` for reading,
medicine, refill; ask permission with a plain explanation first.

## Done when
- [ ] A second phone links and receives a severe-low message.
- [ ] Unresolved low alerts after 30 minutes (test with a short delay).
- [ ] Recheck of 85 closes the follow-up with no alert.
- [ ] Same reading twice → one message.
- [ ] Refill date is correct for 30 units at 2 a day (15 days).
