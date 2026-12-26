# Phase 7 — Report, Ramadan, Polish (Wed 30)

**Goal:** the doctor page, a basic Ramadan mode, and a finished feel.
Read: [screens](../docs/07-screens-spec.md), [stories](../docs/04-user-stories.md) F11–F13.

## 7.1 Report data (core)
`report/ReportData.ts`, `report/ReportBuilder.ts`, `report/sections/*.ts`
(summary, chart, events, medicines, footer). Each section has `render(data)`
returning HTML. `report/chartSvg.ts` draws points and the 70–180 band.
Escape all user text.

## 7.2 Reports screen
`app/(tabs)/reports.tsx`, `TrendChart.tsx`, `StatsRow.tsx`,
`ShareReport.ts` (`expo-print` → `expo-sharing`). Report in English.

## 7.3 Ramadan (cut first if late)
`core/src/rules/RamadanPolicy.ts`, `planner/RamadanPlanner.ts`
(sehri, iftar, dinner, snack), `src/infra/prayer/PrayerTimes.ts`
(Aladhan by city, method 1, cache per day), `app/ramadan.tsx`.
Order: screening → warning → toggle → plan → reminders.
Auto-adjustment pauses while the mode is on.

## 7.4 Settings
Language, reminder time, consents, app and rule version, delete my data
(`functions/delete-account`, double confirm, clear local storage).

## 7.5 Read-aloud (optional)
`SpeakButton.tsx` with `expo-speech`; hide it if no Urdu voice is installed.

## 7.6 Demo data
`scripts/seed-demo.mjs`: one fictional patient, 14 days including two high
days, one low, one missed day.

## 7.7 Polish pass
- [ ] Urdu review by a native speaker, especially safety screens.
- [ ] RTL on every screen.
- [ ] Loading, empty, error, offline states.
- [ ] App icon and splash (original artwork).
- [ ] Test with one older relative; fix the top three problems.

## Done when
- [ ] 30-day PDF shares to WhatsApp and reads well on one or two pages.
- [ ] Delete removes all rows for that user.
- [ ] No hard-coded English in Urdu mode.
- [ ] Full test plan pass; no S1 or S2 bugs.
