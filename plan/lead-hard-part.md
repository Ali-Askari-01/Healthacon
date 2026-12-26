# Ali Askari — The Hard Part

You own the engine: safety rules, meal planner, backend, sync and alerts.
The others build screens, photos, content and tests on top of it.

Read first: [clinical rules](../docs/05-clinical-rules-spec.md),
[domain model](../docs/10-domain-model-oop.md), [API](../docs/13-api-spec.md).

## Build in this order
| # | Piece | When | Unblocks |
|---|---|---|---|
| 1 | Types, ports, fake data | Sat | everyone |
| 2 | Classifier and tests | Sat | safety screen |
| 3 | Budget and rules R1–R9 | Sun | home, record-reading |
| 4 | Database, RLS, login, `record-reading` | Sun | all app data |
| 5 | Rule-based planner and validator | Mon | plan screen |
| 6 | Offline outbox | Mon | logging |
| 7 | Telegram alerts and cron | Tue | family screen |
| 8 | AI planner (`generate-plan`) | Tue | weekly AI plan |
| 9 | Release APK | Wed | demo |

## 1. Types and ports (do tonight)
`domain/types.ts`, `ports/*.ts`, plus `fakes/` with a fake reading repo, a
fake planner and a sample `MealPlan`. Push early: this removes all waiting.
**Also tonight:** prove Deno can import `core` (`sync:core`, deploy a
hello function that uses one type and `zod`). Use `.ts` import paths and map
`zod` in the function's `deno.json`. If the JSON config will not load in both
Metro and Deno, turn it into a data-only `rules.config.ts`.

## 2. Classifier
```ts
classify(r: GlucoseReading): { readingClass: ReadingClass; emergencyCall: boolean }
```
Traps: meter `HI`/`LO` has no number · confusion with 320 must **not** say
"take sugar" · test 53/54, 69/70, 130/131, 180/181, 299/300.

## 3. Budget and rules
```ts
interface AdjustmentRule {
  readonly id: string; readonly priority: number;
  apply(ctx: RuleContext): RuleVerdict | null; // change, block or flag
}
```
`RuleContext` needs readings (14 days), **budget history** and medicines.
Without budget history you cannot do cooldown (R2), cap (R3) or restore (R5).
Traps:
- A "day" is a PKT date; only its first fasting reading counts.
- A missed day breaks a streak.
- A block (R6 low guard, R9 medicines) beats a reduction.
- Running the same reading twice must give the same result.

Done when: every row of [test plan](../docs/18-test-plan.md) §3–4 passes.

## 4. Backend
Steps in [phase 2](phase-2-backend.md). Traps:
- Take the user id from the JWT, never from the request body.
- Insert with "on conflict do nothing"; if it existed, return the stored
  result and send nothing.
- Run the RLS script with two users before anyone uses real screens.

## 5. Planner
Filter → compose (staple + curry or daal + free side) → validate.
Traps: a slot may have no food that fits (allow half quantity, then a low-carb
option) · use a seeded random generator · round in halves to avoid float
errors · never loop until "it works"; cap attempts.
Done when: 100 seeds × budgets 8–12 never exceed the budget.

## 6. Offline outbox
Traps: only one flush at a time · delete an item only on success or a 400 ·
keep the device's `measuredAt` · a reading synced hours late must show its
real time in any family message.
Done when: log 3 readings in airplane mode, reconnect, get exactly 3 rows.

## 7. Alerts
[Alerts doc](../docs/16-alerts-notifications.md) and [phase 6](phase-6-family-meds.md).
Traps: insert the alert row (unique key) **before** sending · the follow-up
job must claim rows with `update … returning` so two runs cannot double-send ·
check the webhook secret · deploy webhook and cron without JWT check.

## 8. AI planner
Parse → schema → ids exist → portions fit → one retry → rule planner.
8 second timeout. Send no names or ids.

## 9. Release
Signed APK on a second phone. Back up the keystore outside git.

## Review rule
You write the safety code, so **Ali Abbas reviews and tests it** against the
clinical table. Do not merge rules without that second pair of eyes.

## If you fall behind
This is a heavy load. Hand back in this order:
1. AI planner (the rule planner is enough for the demo) → drop or give Kashan.
2. Weekly summary and missed-log jobs → drop.
3. Outbox → Murtaza.
4. Telegram link and webhook → Ali Abbas.
Never hand off items 2 and 3 of the build order without a review.

## Using an AI agent
> Read `CLAUDE.md`, `plan/lead-hard-part.md` and the linked docs. Do piece 2
> only. Write the tests first. Keep every file under 200 lines.
