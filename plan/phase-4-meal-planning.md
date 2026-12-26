# Phase 4 — Budget and Meal Planning (Mon 28)

**Goal:** daily and weekly desi plans that follow the budget.
Read: [AI design](../docs/14-ai-design.md) §5–8, [foods](../docs/15-food-database.md).

## 4.1 Planner (`api/app/planner`)
```
models.py            PlanRequest, Meal, MealPlan
base.py              MealPlanner (abstract)
food_filter.py       slot, gi, treat, variety
composer.py          staple + main + side within portions
rule_based.py
validator.py
llm_parser.py        Pydantic + id checks
llm_planner.py       provider + validator + fallback
```
Test first: 100 seeds × budgets 8–12, totals never exceed budget. Seed with
`random.Random(f"{user_id}:{day}")`.

## 4.2 Endpoints
`routers/plans.py`, `foods.py`; `services/build_plan.py`,
`repositories/plans.py`. `GET /plans` creates a rule-based plan if none exists.
`POST /plans/generate` tries AI, else rules; stores `planner`.

## 4.3 Gemini
`ai/base.py`, `ai/gemini.py` (httpx, `x-goog-api-key`, JSON output, 8 s),
`ai/prompts/plan.py`, `services/usage_limiter.py`.

## 4.4 Web
`app/plan/page.tsx`, `features/plan/{DayStrip,MealCard,DishRow,SwapSheet}.tsx`,
`features/home/{RotiMeter,BudgetReason,ActivityTip}.tsx`. Cards in a grid on
wide screens. Save the seven-day response in IndexedDB for offline view.

## Done when
- [ ] Plan appears with no AI key set.
- [ ] Two seeded high days reduce tomorrow by one portion with a reason.
- [ ] With insulin: no reduction, doctor flag.
- [ ] Kidney flag hides the plan and says why.
- [ ] Saved plan visible offline.
