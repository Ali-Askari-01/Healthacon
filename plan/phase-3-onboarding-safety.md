# Phase 3 — Onboarding, Logging, Safety (Sun 27)

**Goal:** a new user sets up, logs sugar, and is protected even offline.
Read: [design](../docs/06-ux-design-system.md),
[screens](../docs/07-screens-spec.md), [stories](../docs/04-user-stories.md).

## 3.1 Design system (`web/src/ui`)
CSS variables in `globals.css`; `Button`, `Card`, `ChoiceTile`, `Chip`,
`StatusBanner`, `Keypad`, `ReadingRing`, `AppShell` (bottom bar on phones,
side bar from 1024 px). Fonts with `next/font`.

## 3.2 Languages
`next-intl` with the locale in a cookie; `messages/en/*.json`, `ur/*.json`,
one per feature; set `<html lang dir>`.

## 3.3 Onboarding (`app/start/…`)
language → consent → screening → about → body → medicines → family → done.
`useOnboardingStore.ts` keeps the draft; submit to `POST /onboarding`.
Screening can stop the flow; kidney disease hides plans.

## 3.4 Offline classifier and outbox
```
lib/rules/classify.ts        mirrors the Python classifier
lib/rules/classify.test.ts   runs shared/rule-vectors.json
lib/offline/Outbox.ts        enqueue, flush (single flight)
lib/offline/store.ts         idb-keyval wrapper
```
Remove an item only on success or a 400. Keep the browser's `measuredAt`.

## 3.5 Safety screen (`features/safety`)
`SafetyScreen`, `LowSteps`, `EmergencySteps`, `HighSteps`, `RecheckTimer`
(stores the end time), `CallButtons` (`tel:1122`).

## 3.6 Offline shell
`public/manifest.webmanifest`, icons, `public/sw.js`: precache `/log`,
`/safety` and assets; network first for pages; never cache `/api`.

## 3.7 Home
Ring, log button, roti meter, meal placeholders, activity tip, disclaimer.

## Done when
- [ ] Onboarding works in both languages at 360 and 1440 px.
- [ ] After one visit, airplane mode: log 62 → safety screen.
- [ ] 320 with confusion shows call buttons and **no** sugar step.
- [ ] Vitest passes the same vectors as pytest.
