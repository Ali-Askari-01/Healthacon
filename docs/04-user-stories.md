# User Stories and Acceptance Criteria

## F1 Onboarding and consent
As a patient I set up once so the plan fits me.
- [ ] Language is the first choice; the UI switches fully.
- [ ] Consent screen precedes any health data; refusal stops setup.
- [ ] Separate, optional consent for family sharing.
- [ ] Under 18, pregnant or type 1 → polite "not for you yet" screen.
- [ ] Kidney disease → meal plans off; logging, safety and report stay on.
- [ ] A starting budget is created and shown as portions.

## F2 Sugar logging
- [ ] Number pad entry with a tag (default: fasting before 11:00).
- [ ] Accepts 20–600 mg/dL; "HI" and "LO" buttons for meter messages.
- [ ] A value under 35 asks: "Is your meter in mmol/L?"
- [ ] Optional symptom chips.
- [ ] Saves offline and syncs later without duplicates.
- [ ] Photo: the read number is always shown for confirmation.

## F3 Safety check
- [ ] Every reading is evaluated on the device before saving to server.
- [ ] LOW and SEVERE_LOW open the safety screen in under 1 s, offline.
- [ ] Severe symptoms override the number.
- [ ] LOW starts a 15-minute timer and recheck.
- [ ] Call 1122 and call-family buttons work from the screen.

## F4 Daily plan
- [ ] Breakfast, lunch, dinner, 1–2 snacks.
- [ ] Day total never exceeds the budget.
- [ ] Each item shows dish name, household quantity and portions.
- [ ] "Swap" offers an alternative of equal or fewer portions.
- [ ] A plan appears even with no internet or AI (rule-based planner).

## F5 Weekly plan
- [ ] Seven days; same dish not on two days in a row for a main meal.
- [ ] Regenerates from tomorrow when the budget changes.
- [ ] A treat appears only when recent fasting readings are in range.

## F6 Adaptive budget
- [ ] Follows [05](05-clinical-rules-spec.md) exactly.
- [ ] The reason for any change is shown in plain words.
- [ ] Never below the floor; never above the start value.

## F7 What I ate
- [ ] Photo or text in Urdu, Roman Urdu or English.
- [ ] Shows matched dishes, quantity, portion range; all editable.
- [ ] Nothing is saved before the user confirms.

## F8 Activity
- [ ] Walk suggestion by default.
- [ ] Hidden with a reason when reading is under 100, over 250, or symptoms.

## F9 Family alerts
- [ ] Contact links via a Telegram link and must press Start.
- [ ] Severe low and very high alert at once.
- [ ] Low alerts if recheck is still low or missing after 30 minutes.
- [ ] No log for 2 days alerts once, not repeatedly.
- [ ] Weekly summary only if switched on.
- [ ] Patient sees an alert history and can switch sharing off.

## F10 Refills
- [ ] Run-out date = remaining units ÷ units per day.
- [ ] Web push reminder 3 days before; "Refilled" resets the count.

## F11 Doctor report
- [ ] 7 or 30 days; chart, min, max, average, lows, highs.
- [ ] Medicines, days logged, doctor flags, disclaimer, rule version.
- [ ] Downloads as PDF; shares with the browser share sheet where supported.

## F15 Responsive web app
- [ ] Usable at 360, 768 and 1440 px with no sideways scroll.
- [ ] Can be added to the home screen with an icon.
- [ ] After one visit, `/log` and `/safety` open offline.
- [ ] Works in Chrome (Android, desktop) and Safari (iPhone).

## F12 Ramadan (basic)
- [ ] Screening questions; high risk shows "talk to your doctor first".
- [ ] Sehri and iftar plan; reminders by city prayer times.
- [ ] Below 70 or 300 and above: "Break your fast now".
- [ ] 70–90: recheck within 1 hour.
