# Phase 5 — Meter and Plate Photos (Tue 29 morning)

**Goal:** photo input that always asks before saving.
Read: [AI design](../docs/14-ai-design.md), [API](../docs/13-api-spec.md),
[security](../docs/17-security-privacy.md).

## 5.1 API
```
routers/photos.py          multipart, size and magic-byte check
ai/prompts/meter.py  plate.py
ai/schemas.py              MeterRead, RecognisedItem
services/analyze_meter.py  analyze_plate.py
routers/food_logs.py       repositories/food_logs.py
```
Consent check → usage limit → call provider → validate → portions from the
database. Bytes stay in memory.

## 5.2 Web
```
lib/image/resize.ts        canvas to 1024 px JPEG (drops metadata)
features/logging/PhotoButton.tsx
features/logging/ConfirmReading.tsx
app/ate/page.tsx  features/ate/{FoodInput,RecognisedList,PortionRange}.tsx
```
Use `<input type="file" accept="image/*" capture="environment">`: camera on
phones, file picker on desktop.

## 5.3 Fallbacks
AI consent off → hide photo buttons. `AI_UNAVAILABLE` or `QUOTA_EXCEEDED` →
"Please type it this time." Manual dish search needs no AI.

## 5.4 Measure
Run the evaluation set; record real accuracy in the research notes.

## Done when
- [ ] 8 of 10 meter photos read correctly, others easy to correct.
- [ ] "2 roti aur daal" matches two dishes.
- [ ] Nothing saves without confirmation.
- [ ] Works on Android Chrome and iPhone Safari.
