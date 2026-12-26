# Phase 3 — Onboarding, Logging, Safety (Sun 27)

**Goal:** a new user sets up, logs sugar, and is protected even offline.
Read: [design](../docs/06-ux-design-system.md),
[screens](../docs/07-screens-spec.md), [stories](../docs/04-user-stories.md).

## 3.1 Design system (`src/ui`)
`theme.ts`, `Text.tsx` (font by language), `Screen.tsx`, `PrimaryButton.tsx`,
`Card.tsx`, `ChoiceTile.tsx`, `Chip.tsx`, `StatusBanner.tsx`, `Keypad.tsx`,
`ReadingRing.tsx`. Load Inter and Noto Nastaliq Urdu.

## 3.2 Languages
`src/i18n/index.ts`, `en.json`, `ur.json`. Switching to Urdu forces RTL and
asks to restart. Split JSON by feature if it nears 200 lines
(`en/onboarding.json`, …).

## 3.3 Onboarding (`app/(onboarding)/`)
language → consent → screening → about → body → medicines → family → done.
- `useOnboardingStore.ts` (zustand) holds the draft.
- `CompleteOnboarding.ts` use case: eligibility → `startingBudget` → save
  profile, consents, medicines, today's budget.
- Screening can stop the flow (under 18, pregnant, type 1). Kidney disease
  sets the flag that hides plans.

## 3.4 Logging (`src/features/logging`)
`LogReadingScreen.tsx`, `useLogReading.ts`, `RecordReadingUseCase.ts`:
1. build `GlucoseReading` (validation errors shown inline),
2. evaluate locally,
3. navigate to safety or result,
4. add to outbox, sync.

`src/infra/outbox/Outbox.ts`: `enqueue`, `flush` (on start, on reconnect,
after save); remove only on success or 400.

## 3.5 Safety screen
`SafetyScreen.tsx`, `LowSteps.tsx`, `EmergencySteps.tsx`, `HighSteps.tsx`,
`RecheckTimer.tsx`, `CallButtons.tsx` (`Linking.openURL('tel:1122')`).
- Timer stores its end time, so it survives app restart.
- Schedule a local notification at +15 minutes.
- Block hardware back until "I am safe" or a recheck.

## 3.6 Home
Greeting, `ReadingRing`, log button, `RotiMeter`, placeholder meal cards,
activity tip, disclaimer. Loading, empty, offline states.

## Done when
- [ ] Onboarding completes in both languages.
- [ ] In airplane mode, 62 opens the low screen at once and syncs later.
- [ ] 50 opens the emergency screen; "call 1122" opens the dialler.
- [ ] 320 with confusion shows call buttons and **no** sugar step.
- [ ] Font scale 1.4 does not clip buttons.
