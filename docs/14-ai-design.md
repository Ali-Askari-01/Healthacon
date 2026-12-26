# AI Design

## 1. Role of AI
AI **may**: read a meter photo, recognise dishes, propose meals inside a
budget. AI **may not**: classify a reading, set a budget, give medical advice.
Safety and tips text is fixed, translated copy, not generated.

## 2. Provider
Gemini API free tier, called only from FastAPI, behind `AiProvider`.
- Model id comes from `GEMINI_MODEL`. Free models change often: check the
  pricing page and your console limits before the demo.
- Free-tier content is used by Google to improve its products, and the terms
  say not to send personal information. So we send **no names, phone numbers,
  ids or city**, strip EXIF, and state this in the consent screen.
- Before real patients: move to a paid tier or another provider whose terms
  forbid training on the data.
- Optional second adapter: Cloudflare Workers AI (10,000 free neurons a day).

## 3. Meter reading
Prompt:
> Read the glucose value on this glucometer screen. Reply JSON only:
> {"value": number|null, "unit": "mg/dL"|"mmol/L"|null,
>  "flag": "HI"|"LO"|null, "confidence": "high"|"low"}.
> Use null if unsure. Never guess.

Checks: Pydantic schema, range, unit conversion shown to user, **user confirms**.

## 4. Food recognition
Input: photo or text, plus the list `id | name_en | name_ur | serving`.
> Match only ids from the list. Estimate quantity in the listed serving.
> Unknown dishes go in "unmatched". JSON only.

Code computes portions from the database, never from the model. Show a range
(±1 portion for medium or low confidence).

## 5. Meal planning
Input: allocation per slot, allowed food list (pre-filtered), recent dishes,
preference flags (lowGi, treatAllowed). No personal data.
Output:
```json
{ "days":[{ "day":1, "meals":[
  { "slot":"lunch", "items":[{"foodId":"x","quantity":1}] } ] }] }
```

## 6. Validation pipeline
```
response → JSON parse → Pydantic → ids exist → slot allowed → quantity step
→ meal ≤ allocation+0.5 → day ≤ budget → variety → accept
```
One retry with the failure reason, then `RuleBasedMealPlanner`.

## 7. Rule-based planner (the safety net)
1. Filter foods by slot and flags.
2. For mains pick a staple + a curry or daal that fits the allocation.
3. Add a free vegetable side.
4. Skip mains used yesterday.
5. Seeded by user and date, so results are stable.
Runs on the server. The browser caches the last seven days for offline use.

## 8. Quota care
- One call for a whole week; cache by (budget, flags, week).
- The browser resizes images to 1024 px (canvas) before upload.
- Per-user daily limits in `ai_usage`.
- 8 s timeout; on 429 or timeout use the fallback and tell the user plainly.

## 9. Evaluation set
20 meter photos (angles, glare, both units), 20 plate photos, 10 Urdu and
Roman Urdu sentences. Record accuracy in the pitch; do not claim more than
measured.

## 10. Prompt injection
User text and images are data. The model can only return schema-checked JSON
with known ids, so a malicious instruction cannot change rules or send alerts.
