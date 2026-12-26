# Executive Summary

## Problem
- About 33 million adults in Pakistan live with diabetes (IDF 2021).
- Between short clinic visits, patients manage alone.
- Common apps are built around Western or Indian food and English.
- Test strips are paid out of pocket, so people test rarely.
- Ramadan and Eid are high-risk periods.

## Solution
**Shakar Saathi**: log sugar once a day, get a desi meal plan that adjusts
to your readings, in Urdu or English. A responsive website that can be added
to the home screen; nothing to download from a store.

| Pillar | What the user gets |
|---|---|
| Eat | Daily and weekly plan in roti, rice and daal portions |
| Safe | Instant steps for low or very high sugar, even offline |
| Family | Automatic alerts to a relative, even abroad |
| Medicine | Refill reminders before the strip runs out |
| Doctor | A clean one-page report to carry to the visit |

## Why it is different
1. Pakistani dishes and household measures, not grams.
2. Works with **one reading a day**.
3. A deterministic, versioned rule engine makes safety decisions. AI only
   reads photos, proposes meals inside the budget, and words messages.
4. Low friction for older users: big buttons, Urdu, photo input.
5. Built and hosted entirely on free tiers: the prototype costs nothing.

## Who benefits
- **Patient:** knows what to eat today without counting.
- **Family:** knows the patient is safe.
- **Doctor:** sees trends instead of memory.
- **Pharmacy (later):** keeps monthly chronic customers.

## Business (after the hackathon)
Free for patients. Revenue from pharma patient-support programmes
(brand-neutral), pharmacy subscriptions and clinic dashboards.

## Status and timeline
| Date | Milestone |
|---|---|
| 26 Dec 2026 | Documents complete, build starts |
| 31 Dec 2026 | Submission: live website, demo video, deck |
| 1–18 Jan 2027 | Clinician review, pharmacy LOI, rehearsal |
| 19 Jan 2027 | Finale at ICCBS |
| ~8–9 Feb 2027 | Ramadan (moon sighting decides): pilot window |

## What we ask for
- A diabetologist or dietitian to review rules and food data.
- One or two Karachi pharmacies and one clinic for a pilot.

## Honest limits today
- Clinical thresholds are placeholders pending review.
- Food values are partly from a Pakistan carb-counting guide, partly estimates.
- Free AI tier is suitable for a demo, not for real patient data at scale.
- Free web hosting is for non-commercial use; a paid pilot needs a new plan.
- Web reminders are less dependable than a native app's.
- Not a medical device. It never changes medicine.
