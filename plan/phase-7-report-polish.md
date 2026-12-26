# Phase 7 — Report, Ramadan, Polish (Wed 30)

**Goal:** the doctor page, a basic Ramadan mode, and a finished feel.
Read: [screens](../docs/07-screens-spec.md), [stories](../docs/04-user-stories.md).

## 7.1 Report API
```
reports/data.py  builder.py
reports/sections/summary.py  chart.py  events.py  medicines.py  footer.py
routers/reports.py          GET /reports/doctor.pdf
```
`fpdf2`; draw the chart with lines and the 70–180 band. English.

## 7.2 Report page
`app/reports/page.tsx`, `TrendChart` (recharts, LTR even in Urdu), `StatsRow`,
download and `navigator.share` when files are supported.

## 7.3 Ramadan (cut first if late)
`rules/ramadan.py`, `planner/ramadan.py`, `services/prayer_times.py`
(Aladhan, method 1, cached), `app/more/ramadan`. Automatic adjustment pauses.

## 7.4 Settings
Language, reminders, consents, rule version, "Sign out and erase this device",
"Delete my data" (`DELETE /account`, double confirm).

## 7.5 Demo data
`scripts/seed_demo.py`: fictional patient, 14 days with two highs, one low,
one gap.

## 7.6 Polish
- [ ] Native-speaker Urdu review, safety screens first.
- [ ] 360 / 768 / 1440 px on every page; 200% zoom; keyboard use.
- [ ] Loading, empty, error, offline states.
- [ ] Security headers in `next.config`.
- [ ] Landing page with "Start" and a QR code.
- [ ] One older relative tries it; fix the top three problems.

## Done when
- [ ] 30-day PDF opens on phone and laptop.
- [ ] Delete removes all rows.
- [ ] No English left in Urdu mode.
- [ ] Full test plan passes; no S1 or S2 bugs.
