# Phase 4 — Budget and Meal Planning (Mon 28)

**Goal:** daily and weekly desi plans that follow the budget.
Read: [AI design](../docs/14-ai-design.md) §5–8, [foods](../docs/15-food-database.md).

## 4.1 Planner in core
```
planner/types.ts              PlanRequest, MealPlan, Meal
planner/MealPlanner.ts        interface
planner/FoodFilter.ts         slot, gi, treat, variety
planner/MealComposer.ts       staple + main + side within portions
planner/RuleBasedMealPlanner.ts
planner/PlanValidator.ts
planner/SeededRandom.ts
planner/LlmPlanParser.ts      zod + id checks
planner/LlmMealPlanner.ts     provider + validator + fallback
```
```ts
interface PlanRequest { days: number; startDay: string; portions: number;
  lowGi: boolean; treatDays: string[]; recentFoodIds: string[]; seed: string }
interface MealPlanner { plan(req: PlanRequest): Promise<MealPlan[]> }
```
Test first: 100 seeds × budgets 8–12, totals never exceed budget.

## 4.2 Offline planning in the app
`BuildPlanUseCase.ts` runs `RuleBasedMealPlanner` with `foods.json`, caches
seven days. The user sees a plan before any server call.

## 4.3 AI planning function
`functions/generate-plan/index.ts`, `_shared/ai/AiProvider.ts`,
`_shared/ai/GeminiProvider.ts`, `_shared/ai/prompts/plan.ts`,
`_shared/usage/UsageLimiter.ts`.
- REST call with header `x-goog-api-key`, JSON response mode, 8 s timeout.
- One retry on validation failure, then rules planner.
- Upsert into `meal_plans` with `planner` = `ai` or `rules`.

## 4.4 Budget on screen
- `RotiMeter.tsx`: filled from today's food logs.
- `BudgetReason.tsx`: "Sugar was high 2 days, so 1 portion less today."
- When the budget changes, regenerate from tomorrow.

## 4.5 Screens
`app/(tabs)/plan.tsx`, `DayStrip.tsx`, `MealCard.tsx`, `DishRow.tsx`,
`SwapSheet.tsx` (swaps with ≤ portions from `swap_ids`).

## 4.6 Activity tip
`ActivityTip.tsx` uses `ActivityAdvisor`; shows the reason when blocked.

## Done when
- [ ] A plan appears offline.
- [ ] With a key set, the AI plan passes validation or falls back silently.
- [ ] Two seeded high days reduce tomorrow by one portion with a reason.
- [ ] With insulin selected, no reduction and a doctor flag.
- [ ] Kidney flag hides the plan and explains why.
