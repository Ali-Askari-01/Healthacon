# Clinical Rules Specification

**Status: PLACEHOLDER. A diabetologist or dietitian must review before any
real patient uses the app.** Units mg/dL. Version `0.1.0-placeholder`.

## 1. Classification
Symptoms are checked first, then the number.

| Condition (first match wins) | Class |
|---|---|
| value < 54, or meter "LO", or confusion / fainting / fits with value < 180 | SEVERE_LOW |
| value 54–69, or shaking / sweating / dizzy with value < 100 | LOW |
| value ≥ 300, or meter "HI" | VERY_HIGH |
| value 181–299 | HIGH |
| fasting or before meal: 70–130 | IN_RANGE |
| fasting or before meal: 131–180 | ABOVE_TARGET |
| after meal / bedtime / random: 70–180 | IN_RANGE |

Confusion / fainting / fits with value ≥ 180: class follows the number, plus
`EMERGENCY_CALL` (call 1122, **give no sugar**).
Shaking / sweating / dizzy with value ≥ 100 does not force LOW; show "recheck
and see a doctor". The `< 100` and `< 180` guards differ from the concept note
and need reviewer approval. ADA's common fasting target is 80–130.

## 2. Actions
| Class | Screen action | Family |
|---|---|---|
| SEVERE_LOW | Emergency screen. Awake and able to swallow: sugar now. Unconscious: **nothing by mouth**, call 1122 | Immediately |
| LOW | 15 g fast sugar, recheck in 15 min | If still low, or no recheck in 30 min |
| IN_RANGE | Positive message | No |
| ABOVE_TARGET | Gentle tip | No |
| HIGH | Tip; counts toward adjustment | No |
| VERY_HIGH | Drink water, contact doctor today | Immediately |

Emergency numbers: 1122 (ambulance). 115 (Edhi): verify before release.

## 3. Starting budget (portions of 15 g)
Start at 10. Male +1. Activity high +1, low −1. BMI ≥ 27.5: −1.
Clamp to **9–12** (135–180 g). Floor **8** (120 g).

Split: snacks = 2 if total ≥ 11 else 1. Base = floor((total − snacks) / 3).
Remainder goes to lunch, then breakfast.
Example: 10 → breakfast 3, lunch 3, dinner 3, snack 1.

## 4. Daily adjustment
Input: the **first fasting reading** of each PKT day.

| Rule | Trigger | Effect |
|---|---|---|
| R1 Reduce | HIGH or VERY_HIGH on 2 consecutive days | −1 portion tomorrow, low-GI swaps, post-meal walk |
| R2 Cooldown | after R1 | no further reduction until 2 more high days |
| R3 Cap | total reduction | max 2 portions, never below floor |
| R4 Doctor flag | 3+ consecutive high days, or any VERY_HIGH | flag on report |
| R5 Restore | 5 consecutive IN_RANGE days after a reduction | +1, up to start |
| R6 Low guard | any LOW or SEVERE_LOW | no reduction for 7 days |
| R7 Repeat lows | 2+ lows in 7 days | doctor flag (may be medicine) |
| R8 Treat | last 3 fasting days IN_RANGE | one small treat inside budget |
| R9 Hypo-risk medicine | on insulin or sulfonylurea | **no automatic reduction**; doctor flag instead |

A missed day breaks a streak. A new, higher-priority rule beats a lower one:
R6 > R9 > R3 > R1 > R5.

R9 is true if onboarding answer `hypoRiskMeds` is yes or "not sure", or any
medicine has class insulin or sulfonylurea. Skipping medicines never turns it off.

**Why R9 (added to the original concept):** cutting carbohydrate while the
medicine dose stays the same can cause a low. Reviewer must confirm.

## 5. Activity
- Default: 10–20 minute walk after a main meal.
- Block when latest reading < 100 or > 250, or any symptom, or a low in the
  last 24 hours.

## 6. Ramadan
Screening (not the official IDF-DAR score): insulin, sulfonylurea, severe low
in last 3 months, kidney disease, heart disease, age ≥ 65, fasting high
readings. Any "yes" → "Talk to your doctor before fasting".
- Break the fast if < 70, ≥ 300, or symptoms. (IDF says above 300; we use
  ≥ 300 as the cautious choice.)
- 70–90: recheck within 1 hour.
- Finger-prick testing is stated not to break the fast in IDF-DAR material.
- Automatic budget adjustment is paused during Ramadan.

## 7. Never
- Dose, start or stop advice. Diagnosis. Reducing food after a low.
- Letting AI output change a class, threshold or budget.

## 8. Change control
Edit `shared/rules.config.json`, raise the version, add cases to
`shared/rule-vectors.json`, record reviewer and date in `rule_versions`.
Every firing stores `rule_version`. The Python engine decides; a small
TypeScript copy of §1 runs offline in the browser and must pass the same cases.

## 9. Reviewer checklist
- [ ] Thresholds §1  - [ ] Budget table §3  - [ ] R1–R9
- [ ] Activity limits  - [ ] Ramadan screening  - [ ] Urdu safety wording
