# Personas and Journeys

Personas are design assumptions. Validate them with real users in the pilot.

## P1 — Ammi Rukhsana, 58, Karachi (primary)
- Type 2 for 9 years; metformin and a sulfonylurea.
- Android phone, WhatsApp voice notes, reads Urdu, weak eyesight.
- Cooks for the family; eats roti twice a day, chai with sugar.
- Frustration: "Doctor says avoid sugar. What do I cook?"
- Needs: large text, Urdu, few taps, familiar food.

## P2 — Bilal, 34, Dubai (family)
- Son of P1. Worries when she does not answer.
- Needs: an alert only when it matters, plus a weekly summary.

## P3 — Dr. Farah, physician
- Sees 60+ patients a day; a few minutes each.
- Needs: one page showing trend, lows, highs, medicines.

## P4 — Uncle Javed, 49, shop owner
- Skips breakfast, tests rarely to save strips.
- Needs: value from one reading; no long forms.

## Journey A: first day (P1 with P2's help)
| Step | Screen | Feeling to design for |
|---|---|---|
| Choose Urdu | Language | "This is for me" |
| Consent, in plain words | Consent | Trust |
| Details, one question per screen | Onboarding | Easy |
| Add medicines | Medicines | Not overwhelmed |
| Add son, send Telegram link | Family | Reassured |
| See today's plan | Home | Useful immediately |

## Journey B: normal morning
1. 7:00 web push reminder: "Subah ki sugar check karein".
2. Tap big button → type or photograph meter → confirm.
3. Result card: in range, above target or high.
4. Home shows today's meals and portions left.
5. After dinner: gentle walk suggestion.

## Journey C: low sugar (the critical one)
1. Reading 62 → safety screen takes over instantly, offline.
2. "3 tsp sugar in water, or half a glass of juice."
3. 15-minute timer on screen, plus a web push if notifications are on.
4. Recheck. If still below 70: repeat, and family is alerted.
5. If no recheck within 30 minutes: family is alerted.
6. If severe (below 54 or confused): call 1122 button, family alerted now.

## Journey D: doctor visit
1. Reports → choose 30 days → Share PDF to WhatsApp or print.
2. Doctor sees chart, lows, highs, medicines, flags.

## Journey E: refill
1. App computes run-out date from pills and daily dose.
2. Three days before: reminder to patient, optional to family.
3. Patient taps "I bought it" → count resets.

## Journey F: family on a laptop
The son opens a Telegram alert abroad and calls. No account or website visit
is needed.

## Design implications
- One primary action per screen.
- Never require typing where a tap works.
- Status is shown with colour **and** icon **and** words.
- The family member never needs an account.
- The same site must feel natural on a small phone and on a laptop.
- A family member may do onboarding for the patient.
