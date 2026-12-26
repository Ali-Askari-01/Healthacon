# Phase 1 — Domain and Rules in Python (Sat 26)

**Goal:** the brain of the app, pure Python, fully tested.
Read: [clinical rules](../docs/05-clinical-rules-spec.md),
[domain model](../docs/10-domain-model-oop.md), [tests](../docs/18-test-plan.md).

## Files (`api/app`)
```
domain/enums.py  domain/reading.py  domain/budget.py
domain/history.py  domain/ports.py  domain/clock.py  domain/events.py
rules/config.py            Pydantic model of the JSON
rules/classifier.py
rules/activity.py
rules/adjust/<rule>.py     one file per rule R1–R9
rules/engine.py
rules/starting_budget.py
```

## 1.1 Config (`shared/rules.config.json`)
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

## 1.2 Test vectors first (`shared/rule-vectors.json`)
```json
[{ "value": 53, "tag": "fasting", "symptoms": [], "flag": null,
   "expected": "SEVERE_LOW", "emergencyCall": false }]
```
Add every row of test plan §3.
```python
@pytest.mark.parametrize("case", load_vectors())
def test_classifier(case): ...
```

## 1.3 Budget and rules
`CarbBudget.split/reduce/restore` return new objects. Rules return a verdict
(reduce, restore, block, flag); the engine applies them by priority, and a
block beats a reduction. `RuleContext` holds readings, budget history and
medicine risk.

## 1.4 Time
Inject `Clock`; a day is a PKT date; only its first fasting reading counts.

## Done when
- [ ] All vectors and adjustment scenarios pass.
- [ ] `mypy` and `ruff` clean.
- [ ] No FastAPI or Supabase import in `domain` or `rules`.
