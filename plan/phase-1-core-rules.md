# Phase 1 — Core Domain and Rules (Sat 26)

**Goal:** the brain of the app, pure TypeScript, fully tested.
Read: [clinical rules](../docs/05-clinical-rules-spec.md),
[domain model](../docs/10-domain-model-oop.md), [tests](../docs/18-test-plan.md).

## Files (packages/core/src)
```
domain/types.ts            value types and unions
domain/GlucoseReading.ts   validates in constructor
domain/CarbBudget.ts       split, reduce, restore
domain/ReadingHistory.ts   streaks, lows in 7 days
domain/errors.ts
rules/rules.config.json    every number
rules/RuleConfig.ts        zod schema + loader
rules/ReadingClassifier.ts
rules/ActivityAdvisor.ts
rules/adjust/<Rule>.ts     one file per rule R1–R9
rules/RuleEngine.ts        runs classifier then rules
rules/startingBudget.ts
ports/*.ts                 interfaces from the domain model
```

## 1.1 Config
```json
{ "version": "0.1.0-placeholder",
  "class": { "severeLow": 54, "low": 70, "targetMax": 130,
    "aboveMax": 180, "veryHigh": 300, "symptomLowBelow": 100,
    "severeSymptomLowBelow": 180 },
  "budget": { "base": 10, "min": 9, "max": 12, "floor": 8 },
  "adjust": { "highDaysToReduce": 2, "cooldownDays": 2, "maxReduction": 2,
    "restoreDays": 5, "lowGuardDays": 7, "repeatLows": 2, "treatDays": 3 },
  "activity": { "min": 100, "max": 250, "lowLookbackHours": 24 },
  "ramadan": { "breakBelow": 70, "breakAtOrAbove": 300, "recheckBelow": 90 } }
```

## 1.2 Classifier (tests first)
Order: severe → low → very high → high → tag-based range.
Write the boundary table from the test plan §3 as `it.each`.

## 1.3 CarbBudget
```ts
class CarbBudget {
  constructor(readonly portions: number, readonly start: number,
              readonly floor: number) {}
  split(): Record<'breakfast'|'lunch'|'dinner'|'snack', number>;
  reduce(n: number): CarbBudget;   // returns a new object
  restore(n: number): CarbBudget;
}
```
Test split for 8, 9, 10, 11, 12 (sum equals portions).

## 1.4 Rules
Each implements `AdjustmentRule { id; priority; apply(ctx) }`.
Engine sorts by priority; a `block` result from LowGuard or HypoRiskMeds stops
reductions; flags from all rules are merged.

## 1.5 Activity and Ramadan
`ActivityAdvisor.advise(latest, symptoms, lastLowAt)`.
`RamadanPolicy.check(value, symptoms)` and `screen(answers)`.

## 1.6 Time
All day logic takes a `Clock`; convert to PKT (UTC+5) in one helper.
Only the first fasting reading of a day counts.

## Done when
- [ ] All boundary and scenario tables pass.
- [ ] 100% branch coverage on `rules/`.
- [ ] No number from the spec appears outside the JSON.
- [ ] No import from React, Expo, Supabase or Node in `core`.
