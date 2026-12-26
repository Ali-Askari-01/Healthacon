# Screen Specifications

## Navigation map
```
(onboarding) language → consent → screening → about → body → meds → family → done
(tabs)       Home · Plan · + Log · Reports · More
(modals)     log-reading · safety · ate
More         medicines · family · ramadan · settings · delete data
```

## Home
```
┌──────────────────────────────┐
│ Assalam-o-Alaikum, Rukhsana  │
│        ◯  112 mg/dL          │
│          In range ✓          │
│  [  Log sugar  ]             │
│  ●●●●●○○○○  4 of 9 left      │
│  Breakfast   1 paratha-free… │
│  Lunch       1 roti + daal   │
│  Dinner      …               │
│  🚶 15 min walk after dinner  │
│  Your doctor's advice first  │
└──────────────────────────────┘
```
States: no reading yet, offline badge, low-in-last-24h banner, doctor flag.

## Log reading
Big number, keypad, tag chips, symptom chips, `HI` / `LO`, camera button.
Primary: "Save". Photo path: camera → spinner → "We read **112**. Correct?"
with Yes / Edit. If unreadable: keypad with a short apology.

## Safety screen (full screen, red header)
| Element | LOW | SEVERE_LOW | VERY_HIGH |
|---|---|---|---|
| Headline | Low sugar | Emergency | Very high sugar |
| Steps | Take fast sugar | Help needed now | Water; doctor today |
| Timer | 15:00 | none | none |
| Buttons | Recheck, Call family | Call 1122, Call family | Call doctor/family |
Back button is disabled until the user confirms "I am safe" or rechecks.

## Plan
Day strip (7 days). Meal cards. Each dish: name, quantity, portions, swap.
Footer: day total vs budget. Treat badge on allowed days.

## What I ate
Camera / gallery / text box. Result list with quantity steppers and a portion
range ("2–3 portions"). Button: "Add to today".

## Medicines
List with days left. Add form: name, type (metformin, sulfonylurea, insulin,
other), units per dose, doses per day, units in pack, pack start date.

## Family
Add name, relation, phone. "Send Telegram link" opens the share sheet.
Status: Waiting / Linked. Toggles: alerts, weekly summary. Alert history.

## Reports
Range chips 7 / 30. Chart. Stats row. "Share PDF".

## Ramadan
Screening → risk message → toggle mode → Sehri and Iftar cards → timings.

## Onboarding rules
- Screening asks "Do you take insulin or a sugar-lowering tablet such as
  glibenclamide or gliclazide?" Yes / No / Not sure. It cannot be skipped.
- One question group per screen with a progress bar.
- Defaults pre-selected where safe.
- "Skip" for family and medicines.

## Required states for every data screen
| State | Behaviour |
|---|---|
| Loading | skeleton, not a blank screen |
| Empty | explain and offer one action |
| Error | plain words, retry button |
| Offline | cached data with an "offline" badge |
