# Phase 5 — Meter and Plate Photos (Tue 29 morning)

**Goal:** photo input that always asks before saving.
Read: [AI design](../docs/14-ai-design.md), [API](../docs/13-api-spec.md),
[security](../docs/17-security-privacy.md) §5.

## 5.1 Function
`functions/analyze-photo/index.ts`
```
_shared/ai/prompts/meter.ts
_shared/ai/prompts/plate.ts
_shared/ai/schemas.ts          MeterRead, RecognisedItem (zod)
_shared/usecases/AnalyzeMeter.ts
_shared/usecases/AnalyzePlate.ts
```
Steps: auth → usage limit → check size and MIME → call `AiProvider` →
validate → compute portions from the database → return. Never write the image.

## 5.2 App capture
`src/infra/camera/PhotoCapture.ts`: pick or take, resize to 1024 px, JPEG,
strip metadata by re-encoding, return base64.

## 5.3 Meter flow
`MeterPhotoButton.tsx` → `useMeterPhoto.ts` → `ConfirmReadingSheet.tsx`
("We read 112. Correct?"). Yes saves with `source:'photo'`; Edit opens the
keypad. mmol/L → show the converted value and confirm.

## 5.4 What I ate
`app/ate.tsx`, `FoodInput.tsx` (photo or text), `RecognisedList.tsx` with
quantity steppers, `PortionRange.tsx`, `SaveFoodLog.ts` → `food_logs`.
Manual "add dish" search works without AI.

## 5.5 Consent and fallback
If AI consent is off, hide camera buttons and keep manual entry.
On `AI_UNAVAILABLE` or `QUOTA_EXCEEDED` show: "Please type it this time."

## 5.6 Measure
Run the evaluation set; note correct reads out of total in
`docs/23-research-notes.md`.

## Done when
- [ ] 8 of 10 meter photos read correctly, the rest are safe to correct.
- [ ] "2 roti aur daal" matches two dishes.
- [ ] No save without confirmation.
- [ ] Airplane mode gives a clear manual path.
